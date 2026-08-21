# faultcache implementation plan

Design rationale and empirical findings behind these items live in
`.github/copilot-notes/faultcache-zerocopy-design.md`-equivalent session
memory; this file is just the actionable checklist.

## 0. Fault-handling: client/server resolver — fork (Linux) or spawn (cross-platform)

**Merged with the former "spawn-based resolver" plan (2026-08-14).** An
eager per-pool `fork()` (needed so a pool can accept new regions created
after the resolver process exists) means a new region's `fill_chunk`/
`user_data` closure lives in memory the child never saw — the child's
address space is a snapshot taken before that region (or any region)
existed, so this is exactly the same "can't cross the process boundary"
problem spawn already has. Conclusion: there is no unified `Pool` type for
this mode either way — fork and spawn are just two **launch mechanisms**
for the same client/server split, chosen per-pool. Fork's only remaining
advantage over spawn is skipping process/interpreter startup cost (COW
clone of an already-running process vs. fresh exec).

- [x] Client/server C API split (shared by both launch mechanisms): the
      **server role** is the user's own separate process/script — it runs
      the resolve loop against locally-defined `fill_chunk`-equivalent
      logic; no closure/parameter serialization crosses the boundary at
      all. The **client role** just mmaps the shared region and touches it
      normally, fully delegating resolution to whatever server the user
      wired up.
      Done: `fc_region_create_remote()` (client) + `fc_server_t`/
      `fc_server_create()`/`fc_server_run()`/`fc_server_stop()`/
      `fc_server_destroy()` (server) in `include/faultcache/faultcache_remote.h`,
      implemented in `src/faultcache.c` (client half) and the new
      `src/faultcache_server.c` (server half). `fc_server_run()` is scoped
      to one already-connected `SOCK_SEQPACKET` fd (not listen/accept) —
      fanning out to multiple clients is left to the caller (one call per
      accepted connection, e.g. per thread/process), which keeps the
      library's scope narrow.
- [x] **Descriptor + factory parameterization** (resolved 2026-08-14): no
      code (closures/function pointers) crosses the process boundary,
      only caller-defined opaque **descriptor bytes** attached per region.
      The server is constructed with one
      `fc_region_factory_fn_t factory(descriptor_size, descriptor,
      &fill_chunk, &user_data)`. A named-registry pattern (client sends a
      name + param bytes, server looks up by name) is just convenience
      sugar over the same descriptor mechanism, not a distinct design —
      not implemented separately. The handoff includes a synchronous
      ack/nack reply byte, so a factory that rejects a descriptor fails
      the client's `fc_region_create_remote()` call immediately
      (`errno = ECONNREFUSED`) instead of silently breaking later faults.
- [x] **Descriptor = region identity, not just a factory parameter**
      (refined 2026-08-14, user-proposed): within one `fc_server_t`, the
      descriptor bytes ARE the region's key. The factory is called only
      the FIRST time a descriptor is seen; every later handoff of the
      SAME descriptor (from that client again, or a different one)
      attaches a new mapping to the SAME server-side `fc_server_region`
      instead of creating another one and re-deriving its content — a
      natural, dependency-free mechanism for sharing resolved content
      across client processes with no separate "same region?" API. A
      region now tracks a list of `fc_server_mapping`s (one per attached
      client: its `uffd` + base address) and one shared
      `resolved[]`/`content` cache; `fill_chunk` runs at most once per
      chunk no matter how many mappings fault on it, in whatever order.
      `fc_server_t` gained an internal mutex guarding region
      lookup/creation and the resolved/content cache, since several
      `fc_server_run()` calls (one per connection, e.g. one per thread)
      legitimately share one `fc_server_t` now. NOTE: this dedups the
      resolution WORK and its cached result, not the physical pages —
      each client mapping still gets its own physical copy via its own
      `UFFDIO_COPY`; true zero-duplicate physical-page sharing across
      clients would need `UFFDIO_CONTINUE`/`UFFDIO_REGISTER_MODE_MINOR` on
      a shmem-backed mapping (the `memfd_create()` backing already
      qualifies) — flagged as a distinct, deeper follow-up, not done.
      Verified via `test/test_remote_shared.c`: two connections handing
      off the same descriptor, checked via a fork-inherited pipe counter
      that `fill_chunk` fires exactly `nchunks` times total (not
      `2*nchunks`), both connections still read back correct content;
      passes under ASan/UBSan (confirms the added locking is race-free).
- [x] **Chunk layout moved entirely to the server's factory, plus a
      user_data destructor** (refined 2026-08-15, user-proposed): the
      client no longer declares `nchunks`/`chunk_sizes` to
      `fc_region_create_remote()` at all — it only supplies the
      descriptor. This removes the client/server layout-agreement
      invariant outright (there is nothing left to disagree about: the
      factory is the sole authority on a descriptor's shape), and matches
      cases where the layout genuinely can't be known without
      opening/parsing what the descriptor refers to (e.g. a descriptor
      naming a zip file whose manifest lists payload entries, one chunk
      each — ordinary logic inside the factory, nothing
      faultcache-specific). Consequently region creation is now two
      blocking round trips over the same connection instead of one:
      *resolve* (client sends only the descriptor; server calls the
      factory if new, replies with the chunk layout or a rejection) then
      *attach* (client, now knowing the total size, creates its local
      memfd/mmap/uffd mapping and sends its uffd + base address,
      re-stating the descriptor so the server can find the region
      resolve() just settled). Neither round trip touches the fault path.
      `fc_region_factory_fn_t` also gained an `out_destroy_user_data`
      out-param (`fc_region_destroy_fn_t`, may be left NULL): called on
      `user_data` once it's no longer needed, fixing a real gap — before
      this, a region's `user_data` (e.g. something the factory
      `malloc()`'d) was never released even at `fc_server_destroy()`.
      Currently only invoked at `fc_server_destroy()` time (still no
      mid-life region teardown — see the mapping-cleanup item below).
      Verified via `test/test_remote_destroy.c`: a factory-`malloc()`'d
      `user_data` is freed exactly once, only at `fc_server_destroy()`,
      never earlier or twice (checked with ASan/UBSan too). `test_remote.c`
      / `test_remote_shared.c` updated to have their factories return
      `chunk_sizes` instead of taking them from the client.
- [x] **Factory-provided rejection message** (2026-08-15, user-proposed):
      `fc_region_factory_fn_t` gained a final `out_error` out-param — on
      rejection (returning -1) the factory may set it to a `malloc()`'d,
      human-readable string explaining why; ownership transfers to the
      library. Relayed to the client over the wire (the resolve response
      gained an `error_len` + trailing message, sent only on rejection;
      chunk sizes are sent only on acceptance — never both) and surfaced
      through a new `fc_region_create_remote()` out-param, also named
      `out_error` (pass NULL if uninterested): always set on return, NULL
      if the call succeeded or no message was available, otherwise a
      `malloc()`'d string the caller must `free()`. The library also
      synthesizes its own message ("factory returned an invalid chunk
      layout") when the factory succeeds but the layout it returned is
      invalid, so that path isn't silent either. Caught and fixed a real
      UBSan-only bug while wiring this up: adding `error_len` grew
      `fc_resolve_resp_hdr` from 8 to 12 bytes, so the client's old
      `(const uint64_t *)(reply_buf + sizeof(resp))` cast-and-index over
      the chunk-sizes trailer became a misaligned load (offset 12 isn't
      8-aligned) — fixed by `memcpy()`-ing each `uint64_t` out by value
      instead of indexing a wider-aligned pointer over a raw buffer.
      Verified via new `test/test_remote_reject.c`: a rejected descriptor
      fails `fc_region_create_remote()` with `errno == ECONNREFUSED` and
      the exact factory-provided message comes back to the client; passes
      under ASan/UBSan (confirms the misaligned-load fix and no leaks).
- [x] **Factory error reporting folded into its return value** (2026-08-15,
      user-proposed): `fc_region_factory_fn_t` changed from `int` + a
      separate `out_error` out-param to returning `char *` directly — NULL
      means success (all out params set), a non-NULL `malloc()`'d string
      means rejection (that string itself is the message; ownership
      transfers to the library, same as before). One signal instead of
      two for the same information; `fc_region_create_remote()`'s own
      `out_error` out-param is unchanged since its return value already
      means something else (the region address). All four remote test
      factories and `faultcache_server.c`'s `create_region()` updated
      accordingly; all tests still green under both plain and ASan/UBSan
      builds.
- [x] **`factory_user_data`** (2026-08-15, user-proposed): `fc_server_create()`
      gained a `void *factory_user_data` param, stored on `fc_server_t` and
      passed through unchanged as `fc_region_factory_fn_t`'s final
      argument on every call -- one server-wide value shared by every
      invocation, motivated by language bindings (e.g. Python/ctypes)
      wanting a single shared C trampoline function instead of generating
      one per registered callback/context pair.
- [x] **Split `fc_pool_t`/region API into separate local/remote types**
      (2026-08-16, user-proposed): the single `fc_pool_t` type and its
      region calls were silently a union of two unrelated APIs -- a
      region could come from either a local pool (chunk_sizes/fill_chunk
      supplied directly) or a remote pool (resolved via a server and a
      descriptor), with no compile-time distinction between the two.
      Split into `fc_local_pool_t`/`fc_local_region_t` (faultcache.h:
      `fc_local_pool_create/destroy`, `fc_local_region_create/destroy/
      size`, `fc_local_region_debug_stats`) and `fc_remote_pool_t`/
      `fc_remote_region_t` (faultcache_remote.h: `fc_remote_pool_create/
      destroy`, `fc_remote_region_create/destroy/size`), passing the
      wrong pool type to either family is now a compile error rather
      than a documentation-only convention. Internally, both wrap a
      single shared `struct fc_pool_impl` (mutex + region list --
      identical bookkeeping either way) in `src/faultcache.c`, behind two
      distinct outer struct tags purely for type safety, avoiding
      duplicating that logic. All 9 test files, the compressed-chunks
      example, and the Python ctypes bindings updated to the new names;
      all tests green under both plain and ASan/UBSan builds.
- [x] Backing memory: `memfd_create()` + `MAP_SHARED` (not
      `MAP_ANONYMOUS|MAP_PRIVATE`) so both processes' page tables see the
      same physical pages. Done in `src/faultcache.c` (`fc_region_create`);
      existing single-process test suite (incl. ASan/UBSan build) passes
      unchanged.
- [x] Client registers `uffd` on its own mapping (registration is tied to
      the registering process's `mm`) and hands the fd to the server via
      `SCM_RIGHTS`/`sendmsg` over a Unix domain socket, alongside the
      region's base address — same handoff shape regardless of how the
      server process was launched.
      Done: two `SOCK_SEQPACKET` messages per region (resolve, then
      attach — see the chunk-layout item above; structs in
      `src/faultcache_wire.h`, internal/not installed), the attach one
      carrying the `uffd` fd as `SCM_RIGHTS` ancillary data; confirmed
      the server never needs its own mapping of the region —
      `UFFDIO_COPY`'s `dst` is resolved against the `mm` that registered
      the range, not against whichever process calls `ioctl()`, so a
      numeric `base` address in the attach message is enough. Verified
      end-to-end (real `fork()` + `socketpair(AF_UNIX, SOCK_SEQPACKET)`,
      real cross-process fault resolution) in `test/test_remote.c`,
      passing under both the plain and ASan/UBSan builds.
- [x] Move `struct fc_pool` / `struct fc_region` allocation from `malloc`
      to `mmap(MAP_SHARED|MAP_ANONYMOUS)`, `pool->lock` to a
      `PTHREAD_PROCESS_SHARED` mutex — needed for the client side to track
      multiple regions/handoffs safely regardless of launch mechanism.
      Done (`shared_alloc`/`shared_free` helpers in `src/faultcache.c`);
      still a single-process pool for now, no fork/spawn/SCM_RIGHTS yet.

### 0.1 fork()-specific (Linux only)
- [ ] Server launched via `fork()` from the client process (eager — before
      other threads exist, classic fork+threads hazard) purely as a
      cheaper-startup alternative to spawn; still goes through the same
      `SCM_RIGHTS` handoff as spawn, NOT direct closure inheritance.
- [ ] Child lifecycle: shutdown pipe/eventfd, `waitpid()` reaping in the
      parent, `prctl(PR_SET_PDEATHSIG, SIGKILL)` in the child.
- [ ] Decide + implement crash policy: what happens to in-flight/future
      faults on a pool whose resolver died unexpectedly (lean toward
      "fatal", matching existing `test_write_is_fatal` philosophy).

### 0.2 spawn()-specific (cross-platform, incl. Windows)
- [ ] Windows: `CreateFileMapping`/`MapViewOfFile` for shared memory, named
      Mutex/Event for cross-process locking (no `PTHREAD_PROCESS_SHARED`).
- [ ] Document that the picklable-callback / no-closures constraint simply
      doesn't apply here (by design — server owns its own logic locally).

### 0.3 Shared follow-up
- [ ] Python bindings: revisit `_FillChunkFn` trampoline wiring in
      `python/faultcache/__init__.py` for the client role (no cross-process
      callback marshalling needed there either — client never resolves).
- [x] First end-to-end test: `test/test_remote.c` (`fork()`-as-test-harness
      only — the design itself doesn't require fork, see 0.1/0.2). Covers
      one client, one region, one server, clean shutdown via EOF.
- [x] Descriptor-based sharing test: `test/test_remote_shared.c` — two
      connections, same descriptor, confirms exactly one `fill_chunk`
      call per chunk (not one per connection) via a fork-inherited pipe
      counter, and correct content on both sides. Passes under ASan/UBSan.
- [x] Destructor test: `test/test_remote_destroy.c` — a factory-`malloc()`'d
      `user_data` is freed by `destroy_user_data` exactly once, only at
      `fc_server_destroy()`, never earlier or twice. Passes under
      ASan/UBSan (would catch a leak or a double-free).
- [x] Rejection-message test: `test/test_remote_reject.c` — a rejected
      descriptor fails `fc_region_create_remote()` with
      `errno == ECONNREFUSED` and relays the factory's exact `out_error`
      message to the caller. Passes under ASan/UBSan.
- [ ] More tests: multiple *distinct* regions handed off over the same
      connection, resolve/attach protocol violations (e.g. an attach for a
      descriptor never resolved on that connection), clean client/server
      teardown for real fork/spawn lifecycles (no zombies; resolver-crash
      handling — still open, see 0.1's crash-policy item; also: a mapping
      is never removed from its region today, even after the owning
      client tears its region down — a long-lived server will accumulate
      dead mappings/uffds until restarted, AND `destroy_user_data` will keep
      being deferred to `fc_server_destroy()` rather than firing as soon
      as a region's last client actually disconnects).
- [ ] Consider factoring out the page/chunk-boundary math and the
      resolve-fault-as-a-group logic (`page_floor`/`page_ceil`/
      `find_chunk`/the straddling-page loop) shared verbatim right now
      between `src/faultcache.c` and `src/faultcache_server.c` into a
      common internal header, to avoid the two copies drifting apart.
- [ ] Deeper sharing follow-up: true physical-page dedup across client
      mappings of the same descriptor (today only the resolution work +
      its cached bytes are shared; each mapping still gets its own
      physical copy via its own `UFFDIO_COPY`) via
      `UFFDIO_CONTINUE`/`UFFDIO_REGISTER_MODE_MINOR` on the existing
      shmem-backed (`memfd_create()`) mapping.
- [ ] Update `include/faultcache/faultcache.h` docs + repo memory once
      this lands.

## 1. Fault-handling: inline SIGSEGV (Linux) / VEH (Windows) self-service

Core reentrancy mechanism and the mprotect/mremap atomicity fix are already
empirically validated (single-thread, multi-thread racing, GIL-held and
GIL-released paths) — remaining work is turning the prototype into a real
backend.

- [x] `mprotect(PROT_NONE)` the not-yet-resolved chunk range instead of
      registering it with `uffd`.
      Done (2026-08): `fc_region_create()` now does a plain
      `mmap(PROT_NONE, MAP_PRIVATE|MAP_ANONYMOUS)` reserve — no
      memfd/uffd at all for `fc_pool_t` (still used by
      `fc_client_pool_t`, unaffected, for cross-process sharing).
- [x] Install `sigaction(SIGSEGV, SA_SIGINFO)` handler (per-process, or
      chained with any existing handler faulthandler/others installed —
      needs investigation).
      Done (2026-08): one process-wide handler installed lazily via
      `pthread_once` in `src/faultcache-sigsegv.c`. Minimal
      correctness-only chaining: the previous disposition is saved and
      restored/invoked for any address that isn't a known pending chunk
      of a live region (required by test-readonly.c/test-unmap.c, which
      expect a real crash) — full interop semantics with e.g. Python's
      `faulthandler` settled in the lifecycle item below.
- [x] Resolve via scratch-page + `mremap(MREMAP_MAYMOVE|MREMAP_FIXED)`, NOT
      in-place `mprotect`+`memmove` (proven racy).
      Done (2026-08): `resolve_fault_locked()` in
      `src/faultcache-sigsegv.c` implements exactly this.
- [x] Add per-chunk dedup lock (`resolved` set) to avoid redundant/racy
      concurrent resolution when multiple threads fault on the same chunk.
      Done (2026-08), coarse-grained: reuses the pool's own
      `pthread_mutex_t lock` (same as the pre-existing debug-stats
      convention) held across the *entire* resolve of one chunk-group,
      rather than a separate per-region/per-chunk lock. A known
      serialization tradeoff for this first pass.
- [x] Test nested/recursive faults (resolving one chunk touches another
      unresolved page while already inside the handler).
      Done (2026-08-20): without `SA_NODEFER`, `SIGSEGV` was auto-blocked
      for the thread's duration of `segv_handler()`, so a synchronous
      fault raised while already inside it (e.g. `fill_chunk()` touching
      another not-yet-resolved page) couldn't be delivered back to us at
      all -- the kernel forced the signal's default disposition instead,
      killing the process with a raw, undiagnosed `SIGSEGV` (confirmed
      empirically with a standalone repro before fixing; NOT the
      self-deadlock originally assumed here, since a blocked synchronous
      fault can't just re-enter a handler waiting on a lock). Fixed by
      adding `SA_NODEFER` plus a new per-thread `static __thread bool
      g_resolving_fault` flag, set/cleared around
      `resolve_fault_locked()`: `segv_handler()` now checks it first,
      before any lock attempt, and calls `fc_misuse()` (clear message +
      default `abort()`) instead of proceeding into the lock-acquisition
      path. Deliberately does NOT attempt real reentrant support (would
      need recursive mutexes plus careful handling of legitimately
      overlapping page-groups) -- this is the minimal, well-scoped fix
      consistent with the project's "let genuine misuse crash loudly"
      philosophy; also deliberately not worth supporting for its own sake,
      since the realistic trigger (see below) is layering faultcache in
      two levels, and merging both derivation steps into one fill_chunk is
      simpler and faster than layering two caches anyway. Verified via a
      new death test, `test_nested_fault_across_regions_is_fatal` in
      `test/test-misuse.c` -- an outer region's fill_chunk touching an
      inner, still-unresolved region (two separate pools, mimicking a
      two-layer cache), simpler and more representative than same-region
      chunk-boundary juggling (fork+waitpid+`WIFSIGNALED`+`WTERMSIG ==
      SIGABRT`, since the hook+`longjmp` pattern would skip the outer
      frame's `pthread_mutex_unlock()`s and corrupt `g_pools_lock`/
      `pool->lock` for the rest of the process); passes under plain,
      ASan/UBSan, and coverage builds (the new `fc_misuse()`-then-abort
      lines needed their own
      `GCOVR_EXCL_START`/`STOP`, category 2, since gcov never observes
      lines reached only inside a signal-terminated forked child).
- [x] Chaining on genuine non-faultcache SIGSEGV: preserve and invoke the
      previously-installed handler/disposition for addresses outside live
      unresolved regions (incl. SA_SIGINFO path), rather than swallowing
      crashes. Verified by `test_segv_chains_to_prior_siginfo_handler`.
- [x] Uninstall/restore semantics with `faulthandler`/other SIGSEGV
      consumers: define and implement lifecycle behavior when faultcache
      pools come/go (e.g. what happens when the last pool is destroyed,
      and if another subsystem installs/replaces SIGSEGV handlers after
      faultcache).
      Done (2026-08-21). Three halves, all documented in
      `include/faultcache/faultcache.h` and `src/faultcache-sigsegv.c`.

      The design criterion, which four successive attempts were measured
      against: an app using libs A, B (both on faultcache) and C (own
      SIGSEGV handler) must be able to arrive at a working arrangement
      **without modifying any of the three**; only secondarily should it
      get early diagnostics. Anything that requires faultcache to be last,
      or C to be first, fails it — a requirement not everyone can satisfy
      simultaneously is not a protocol.

      *Teardown:* the handler is never uninstalled, not even when the last
      pool is destroyed. Restoring the old disposition there would be
      unsafe — another thread can be inside `segv_handler()` at that
      moment and there's no way to find out, so the restore could drop a
      fault already in flight. Costs nothing: with no live regions every
      fault falls through to the same chain-to-`g_old_action` tail.

      *Arming:* an explicit, idempotent, thread-safe `fc_init()`
      (`pthread_once`), which libraries call from their own init;
      `fc_region_create()` refuses with `fc_misuse()` if it was never
      called (`test_region_create_without_init`). This is what makes the
      A/B/C case solvable: `c_init(); a_init(); b_init();` puts faultcache
      on top of C, and nothing in that line mentions faultcache — A's and
      B's users don't have to know about a transitive dependency. Arming
      lazily at first pool/region instead would make the ordering lever
      useless, since the install would then happen inside A's *operation*,
      after all inits, and on whichever thread got there first.

      *Coexistence:* faultcache chains down to whoever held SIGSEGV when
      `fc_init()` first ran, and — this is the fix to the mirror flaw —
      does **not** uninstall itself to do it. The old code restored
      `g_old_action` before calling it, which permanently removed us; a
      cooperating handler that resolves its own fault and returns (lazy
      mapper, JIT, GC write barrier) would then resume into dead regions.
      Restoring is only correct for a `SIG_DFL`/`SIG_IGN` disposition,
      where returning is precisely what lets the kernel act.
      `test_chaining_keeps_us_installed` is load-bearing: reinstating the
      restore makes it hang in an infinite fault loop.

      Silent re-arming on every create was implemented first and removed,
      because it makes the *well-behaved* case worse: if library X saved
      our handler and chains to it correctly, re-arming captures X as our
      `g_old_action`, and a genuine fault ping-pongs us→X→us→X until the
      stack runs out instead of producing a crash report. Verified with a
      standalone probe (two mutually-chaining handlers + a NULL store):
      with the re-arm the fault recursed until a depth guard fired;
      without it the same setup died with a plain SIGSEGV.

      What replaced it is `fc_rearm_handler()`, explicit, for the cases
      init order genuinely cannot fix: a library that arms lazily
      (`faulthandler.enable()`, a crash reporter on first use), an init
      that must run after yours, a `dlopen()`ed plugin. It re-runs
      `install_handler()`, which declines to capture itself as
      `g_old_action`. The ping-pong it reintroduces is bounded by a
      `__thread bool g_chaining`: reaching the chain tail twice for one
      fault means the chain loops, so it ends at `SIG_DFL` — a crash,
      which is what an unhandled fault should be.

      Who may call it: whoever brings the conflict into the process. It
      is only visible where both sides sit in the same dependency set,
      and either side can arrive transitively — a library depending on
      faultcache and on something that arms SIGSEGV repairs it itself
      rather than documenting two transitive dependencies for its users,
      while if one library brings each side, only the application above
      them sees both. Corollary: don't re-arm speculatively; if you can't
      name the handler you're displacing, the conflict isn't yours and
      whoever owns it is calling this too. (An earlier "application only"
      rule was wrong — it pushed a library's own faulthandler.enable()
      onto users who can't see it.)

      Testing lesson worth keeping: the first version of
      `test_rearm_chain_cycle_still_crashes` asserted only
      `WTERMSIG == SIGSEGV`, and passed with the guard *deleted* — the
      unbounded recursion exhausts the stack, which is itself a SIGSEGV.
      The observable that separates guard from no-guard is recursion
      *depth*, so the test now counts handler entries in a
      `MAP_SHARED` page that outlives the child and asserts exactly 1.
      Always run the negative control and check that it actually fails.
      Other tests: `test_segv_chains_to_prior_siginfo_handler` (also
      asserts lazy resolution still works with a foreign handler
      underneath), `test_segv_chains_to_prior_plain_handler` (the
      non-`SA_SIGINFO` branch), `test_rearm_takes_the_top_back`.

      Python side: `import faultcache` calls `fc_init()` — import time is
      the binding's library init, so import order is the lever — and
      `faultcache.rearm_handler()` is exposed for
      `faulthandler.enable()`-after-import.
- [x] Python callback reentrancy hardening: explicitly mitigate/test the
      low-probability but real path where `fill_chunk`-time Python activity
      (e.g. weakref/finalizer code reached via GC) indirectly touches
      unresolved faultcache memory and triggers nested faults; avoid relying
      on global caller discipline alone.
      Deterministic reproducer landed first (2026-08-20):
      `test_gc_during_fill_touching_region_is_fatal` in
      `test/test_python_bindings.py`. Puts a `__del__` that reads an
      unresolved region on *cyclic* garbage (refcounting can never free it,
      only the cyclic collector), calls `gc.collect()` to zero gen0's
      counter so nothing collects it too early, then allocates 3x the gen0
      threshold inside `fill_chunk` -- forcing a collection on the faulting
      thread while still inside the SIGSEGV handler. Child dies with
      SIGABRT and faultcache's own nested-fault diagnostic; 25/25 runs
      reproduced. Negative control (identical setup, no allocation in
      `fill_chunk`) exits cleanly, proving the crash is attributable to the
      collector rather than anything else. Now inverted and renamed
      `test_gc_is_suppressed_during_fill`: it asserts a clean exit, that the
      collector is re-enabled afterwards, and that the cycle really was
      collectable (so it can't pass by going stale).
      Approach taken (2026-08-20): suppress the *cyclic* collector around
      the fill via `PyGC_Disable()`/`PyGC_Enable()` (present in 3.12.3,
      restore the previous state, incl. on the error path -- it's a
      process-global flag, not per-thread). This does NOT stop refcount-zero
      `__del__`/`weakref.finalize` from firing (verified on 3.12.3: both run
      with GC disabled) and CPython offers no way to defer those -- but that
      residual case is qualitatively different and acceptable: it fires
      deterministically at the callback's own DECREF and only for objects the
      callback itself dropped the last reference to, so it's reproducible,
      testable, and fairly attributable to the callback author. Cyclic GC is
      the unbounded/nondeterministic half, and that's the half this removes.
      Note also that GC on a *different* thread is harmless (it blocks on
      pool->lock or resolves normally); only same-thread reentrancy is fatal,
      and same-thread GC only triggers on allocation.
      Requires moving the bindings from ctypes to a real C extension: the
      ctypes trampoline allocates the argument tuple, converted args and the
      memoryview *before* any Python statement of ours runs, so a
      `PyGC_Disable()` written in Python can never be first. In a C extension
      it is the first real operation after PyGILState_Ensure. (Preallocating
      the memoryview per region is NOT needed for correctness, contrary to an
      earlier note here: with the collector already disabled, allocating
      inside the handler cannot trigger one. Building it fresh per call via
      `PyMemoryView_FromMemory` is also strictly safer -- see the retained-
      buffer item below.) Same rewrite also fixes the `view()` refcounting gap
      (a real bf_getbuffer/bf_releasebuffer exporter, impossible from ctypes
      -- see the zero-copy section below), so the two problems share one
      solution. Scope decision (2026-08-20): do a MINIMAL shim wrapping only
      the fill callback, not a full C rewrite. Verified by compile probe that
      everything the shim needs (`PyGILState_*`, `PyGC_*`,
      `PyMemoryView_FromMemory`, `PyErr_WriteUnraisable`, `PyCapsule_New`,
      `PyObject_CallFunctionObjArgs`) is available under
      `Py_LIMITED_API 0x030A0000`, so the shim can ship as one abi3 binary
      for all Python >= 3.10; a full C `Region` with the buffer protocol
      cannot (`PyBuffer_FillInfo` is absent from the limited API, and the
      `bf_getbuffer` slot is only usable via `PyType_FromSpec` from 3.12),
      which would force either per-version wheels or dropping 3.10/3.11.
      Make the extension mandatory for `import faultcache` rather than a
      silent ctypes fallback -- the fallback is precisely the unsafe path.
      LANDED 2026-08-20: `python/_faultcache_shim.c` (+ `python/meson.build`,
      built as `_faultcache.abi3.so`). It exposes one function,
      `make_filler(callable) -> (capsule, fill_chunk_addr, user_data_addr)`;
      `Region.__init__` passes the two addresses straight to
      `fc_region_create` and keeps the capsule alive. `PyGC_Disable()` is
      depth-counted rather than saved/restored per call, because a fill may
      release the GIL and let another thread start its own fill while the
      flag is process-global. One wrinkle: `PyBUF_WRITE` is only *visible*
      under `Py_LIMITED_API >= 3.11` even though its only consumer
      (`PyMemoryView_FromMemory`) is stable since 3.3, so the shim defines
      it itself at the 3.10 level. Verified load-bearing by rebuilding with
      `PyGC_Disable()` removed: the GC test fails again.
      The residual refcount half is pinned by a third test,
      `test_refcount_finalizer_during_fill_touching_region_is_fatal`: a
      `__del__` reached by dropping the last reference *inside* `fill_chunk`
      still aborts, with faultcache's own diagnostic rather than silently.
      The callback contract is documented on `Region`'s docstring, and
      states the strict *sufficient* rule (fill_chunk must not drop the last
      reference to anything but its own locals) rather than only the
      underlying one (must not read an unresolved region), since the
      underlying one is not something a caller can check locally.
      Not applicable: `Py_BEGIN_CRITICAL_SECTION` (3.13 free-threading) is a
      per-object lock, unrelated to reentrancy/finalizer suppression.
      Also considered and rejected: `pthread_sigmask()` around the fill --
      a genuine OS-level critical section, but only against *asynchronous*
      signals; synchronous SIGSEGV can't be blocked (see the SA_NODEFER
      finding above). And releasing `pool->lock` across `fill_chunk` so
      cross-chunk nested faults resolve instead of aborting: it narrows the
      fatal window to same-chunk collisions but doesn't remove the
      dependency on unrelated code, and trades a deterministic abort for a
      rare nondeterministic one, which is worse to debug. Its only real
      merit is that the remaining fatal case would then be a genuine
      circular dependency (bytes needed to produce those same bytes), where
      aborting is the semantically correct answer rather than an
      implementation limit.
- [x] Retained fill_chunk buffer is a use-after-unmap (found 2026-08-20).
      The buffer handed to `fill_chunk` points into the scratch mapping that
      `resolve_fault_locked()` then `mremap()`s into place, which unmaps the
      source. The ctypes trampoline left that memoryview usable after the
      callback returned, so retaining it dereferenced an unmapped address
      (verified: SIGSEGV, no diagnostic) -- and since the buffer is writable,
      the address can later be recycled by an unrelated `mmap`, turning this
      into silent memory corruption rather than a crash. Fixed with the shim
      above: the memoryview is built per call and `release()`d once
      `fill_chunk` returns, so a retained buffer raises `ValueError`.
      Covered by `test_fill_buffer_is_invalidated_after_fill_returns`.
- [ ] Free-threaded Python: blocked upstream, revisit when CPython has a
      story for it. Tried 2026-08-20 as a `continue-on-error` CI lane on
      3.14t; it fails at the first include:
      `python3.14t/Python.h:52:4: error: #error "The limited API is not
      currently supported in the free-threaded build"`. So this isn't about
      `Py_mod_gil` or the shim's own thread-safety at all - the whole abi3
      approach is unavailable there, and supporting free-threading would
      mean version-specific wheels for `t` builds. Not worth it until
      CPython settles how stable-ABI compatibility works under
      free-threading. The lane is removed from `.github/workflows/ci.yml`
      and from `PYTHONS` in `scripts/ci.py`; `python/meson.build` detects
      `Py_GIL_DISABLED` and skips the shim with a warning rather than
      letting that `#error` show up as a compile failure.
- [ ] Python API: explicit `Pool(mode=...)`, no silent default; make a
      specific mode mandatory on Windows once that's supported.

### 1.2 Windows
- [ ] Windows VEH equivalent: `VirtualAlloc2(MEM_RESERVE_PLACEHOLDER)` +
      `MapViewOfFile3` for the atomic-install step (untested, no Windows
      box yet) instead of `mremap`.

## Zero-copy `Region.view()`

- [x] Done (2026-08-17): `Region.view(start, stop, step=1)` implemented
      in `python/faultcache/__init__.py` via
      `(ctypes.c_uint8 * n).from_address(addr)` wrapped in a `memoryview`
      (cast to `'B'`, then sliced) — **not** via
      `PyMemoryView_FromBuffer`/a hand-built `Py_buffer` as originally
      planned. Discovered while implementing: CPython's
      `PyMemoryView_FromBuffer()` unconditionally sets
      `mbuf->master.obj = NULL` right after copying the struct (see
      `Objects/memoryobject.c`) — any `obj` field passed in is silently
      discarded, so it provides **no** real reference-counting/ownership
      tie back to the exporting object. A prototype that did
      `Py_IncRef(self)` + set `buf.obj = id(self)` was a real,
      permanent reference leak with zero lifetime-safety benefit (the
      resulting memoryview held no reference to the Region at all). Only
      a genuine C-level `bf_getbuffer`/`bf_releasebuffer` buffer-protocol
      exporter (impossible to define from pure ctypes) gets real
      refcounting via `PyObject_GetBuffer`; that's how stdlib `mmap`
      does it and why `mmap.close()` can safely refuse while views are
      exported. No eager `madvise(MADV_POPULATE_READ)` pre-population
      step was implemented (or is needed): under the mprotect+SIGSEGV
      backend, `madvise()` against a still-`PROT_NONE` page fails at the
      kernel `get_user_pages()` level (`-EFAULT`) without ever raising a
      real fault, so it can't reach our userspace handler anyway — and
      the GIL-deadlock motivation that justified eager population under
      the old userfaultfd backend doesn't apply here, since resolution
      now happens synchronously on the same thread that touches the
      memory, GIL held or not.
- [x] Done (2026-08-17): `__getitem__` unchanged, still returns `bytes`
      copies (matches stdlib `mmap` convention).
- [x] Done (2026-08-17): safety net for the "no real refcounting"
      limitation above — `Region` tracks outstanding `view()` results via
      `weakref.finalize()` (`self._view_count`); `close()` raises
      `BufferError` while any are alive. Because `weakref.finalize()`
      holds a strong reference to its callback (a bound method closing
      over `self`) until the tracked object is collected, this also
      prevents the Region's own GC-triggered `__del__`/`close()` from
      firing while a `view()` result is still reachable. Documented
      remaining gap: further slicing of a `view()` result (e.g.
      `region.view()[10:20]`) creates additional aliases that are NOT
      separately tracked (memoryview slicing shares the exporter's
      buffer via the low-level `mbuf`, not the parent Python object, so
      it doesn't keep the original `view()` return value's refcount up)
      — callers must keep either the original `view()` result or the
      `Region` itself referenced while using any further slice.
- [x] Done (2026-08-17): tests added in `test/test_python_bindings.py` —
      `test_view_zero_copy` (correctness incl. step != 1 across a
      chunk-group boundary, verified against `debug_stats()`),
      `test_view_lifetime_tracking` (weakref-based: Region survives GC
      while a view is outstanding, collected once the view is dropped),
      `test_view_blocks_close` (`close()` raises `BufferError` while a
      view is outstanding, succeeds after it's dropped). Full suite
      (`meson test -C build` and `-C build-asan`) green (11/10).

## `fc_region_t` opaque handle + O(1) region destroy (groundwork for LRU)

Prerequisite groundwork for region-level bookkeeping the LRU work below will
need (e.g. per-region size/generation accounting), done ahead of it as a
self-contained API change.

- [x] Done (2026-08-17): `fc_region_t` is now an opaque `struct fc_region`
      handle (`fc_region_create()` returns `fc_region_t *`, no longer the
      mapping's base address itself). Added `const void *fc_region_base(const
      fc_region_t *)` to fetch the mapped address explicitly; doesn't need
      the pool and never fails. `fc_region_destroy()`/`fc_region_size()`/
      `fc_region_debug_stats()` all now take the handle directly.
- [x] Done (2026-08-17): pool -> region tracking is now an intrusive
      circular doubly-linked list with a sentinel node embedded in
      `struct fc_pool` (`pool->regions`, only `.next`/`.prev` used on the
      sentinel itself) — `fc_region_destroy()` unlinks in O(1) given the
      handle directly, no more scanning the list by address. Each region
      also carries a `pool` back-pointer, checked on
      destroy/size/debug_stats to reject a handle passed to the wrong
      pool (same `EINVAL` contract as the old scan-based lookup, just
      O(1) instead of O(n)). The SIGSEGV fault path
      (`find_region_locked()`) still scans linearly — it only has a
      faulting address, not a handle, so there's no way around a scan
      there regardless of list shape (an interval tree would help if this
      ever shows up as hot; not done, not needed yet).
- [x] Done (2026-08-17): renamed the client/server backend's internal,
      differently-shaped `struct fc_region` (in `src/faultcache.c`) to
      `struct fc_client_region` to avoid a same-tag-different-layout
      collision now that `struct fc_region` is a real, header-forward-
      declared opaque type owned by `src/faultcache-sigsegv.c`.
- [x] Done (2026-08-17): updated all callers (`test/test-basic.c`,
      `test-boundary.c`, `test-multi-chunk.c`, `test-readonly.c`,
      `test-unmap.c`, `examples/compressed_chunks/main.c`,
      `python/faultcache/__init__.py`) to hold the opaque handle
      separately from the base address obtained via `fc_region_base()`.
      `test-unmap.c` dropped its post-destroy `fc_region_size() == 0`
      check (querying a freed handle isn't meaningful any more with O(1)
      direct-pointer destroy; the existing fork()+access-after-destroy
      check already proves the mapping is gone). Python bindings: `Region`
      now keeps `self._region` (opaque handle, used for
      destroy/size/debug_stats) separate from `self._addr` (int base
      address from `fc_region_base()`, used for `view()`/`__getitem__`).
      Full suite (`meson test -C build` and `-C build-asan`) green
      (11/10).

## LRU (generational, mprotect-based promotion)

Core idea: chunks live in generations ordered by recency. The current
(youngest) generation accumulates newly-touched chunks until it reaches a
fixed byte-size threshold, then seals and a new current generation starts.
The most recent generations are "active" (normal protection, no
interception); older-but-still-resident generations are `mprotect(PROT_NONE)`.
Touching a protected chunk faults, promotes just that chunk into the current
generation (bookkeeping move only — content is already correct, no
copy/mremap needed, just a protection-bit restore), and retries. When the
pool's total budget would be exceeded, the oldest generation is evicted
(freed) wholesale; a later access to an evicted chunk is a genuine
missing-page fault, fully re-derived via whichever mode (0/1) the pool
uses.

Key insight: promotion/demotion faults are plain protection faults
(`PROT_NONE`), never missing-page faults, so `uffd` (used by mode 0's client
for derivation) never observes them. LRU therefore needs its OWN
always-installed, in-process `SIGSEGV` handler regardless of mode — mode 1
can share its existing derivation handler; mode 0 needs a new,
mode-independent handler purely for promotion (no derivation/mremap
concerns here, just toggling protection).

- [ ] Granularity: generation membership/protection can't be finer than "the
      set of chunks sharing a physical page" (chunks pack contiguously and
      can straddle a page boundary, per existing `page_floor`/`page_ceil`
      logic in `src/faultcache.c`) — chunks sharing a page must be
      promoted/protected together; decide whether generation tracking is
      keyed per-chunk with page-sharing resolved at protect/promote time, or
      per-page directly.
- [ ] Precompute, per region, which pages are "exclusive" (touched by
      exactly one chunk) vs "shared" (touched by >1 chunk) — reuse the
      existing `page_floor`/`page_ceil` chunk-range expansion logic.
- [ ] Separate promotion path for shared pages: when a fault touches a page
      shared by multiple chunks, group-promote ALL chunks overlapping that
      page together (not just the one that faulted) before unprotecting it
      — unprotecting the page inherently exposes every chunk on it, so
      protection state must never claim a chunk is still "cold" while its
      page is actually readable.
- [ ] Opportunistic eager unprotect when a chunk spans multiple pages: also
      promote+unprotect its OTHER pages that are exclusive to it (cheap,
      no side effects); for its other pages that are shared, only
      eagerly unprotect them if ALL chunks sharing that page are already
      active — otherwise leave them protected and defer to a future fault
      (handled by the group-promotion path above).
- [ ] Demotion asymmetry: a shared page can only be re-protected
      (`PROT_NONE`) once ALL chunks overlapping it have aged out of the
      active window — a shared page's effective age is the YOUNGEST of its
      overlapping chunks' ages, so a young chunk can keep an old neighbor
      pinned active longer than its own generation would suggest. Document
      this as expected behavior, not a bug.
- [ ] Design generation bookkeeping in `struct fc_region`/`fc_pool`:
      per-chunk generation tag, current-generation byte counter, fixed
      per-generation byte-size threshold (starting point for tuning, not
      necessarily 25% — needs experimentation).
- [ ] Install always-on `SIGSEGV` handler for promotion/demotion in BOTH
      modes (0 and 1), independent of whichever handler (if any) each mode
      already installs for missing-page derivation.
- [ ] Active/inactive split policy: lean
      toward a fixed per-generation byte size, targeting a percentage of
      total cache size that stays inactive/protected; exact ratio/count
      needs lab experimentation, not a hardcoded default yet.
- [ ] On promotion fault: move only the faulting chunk (not the whole
      generation) into the current generation's membership; restore the
      region's original protection (PROT_READ vs PROT_READ|PROT_WRITE, per
      the region's declared access mode — don't blanket-assume PROT_READ)
      for the affected page(s); retry.
- [ ] Dedup/locking: per-chunk (or per-page, per granularity decision above)
      lock to avoid concurrent double-promotion when multiple threads race
      on the same chunk — mirrors mode 1's dedup lock.
- [ ] On oldest-generation eviction: `madvise(MADV_DONTNEED)` (or `munmap`,
      depending on region layout) its member chunks' pages, remove
      bookkeeping.
- [ ] Tests: promotion under concurrent multi-threaded access to a shared
      chunk/page, generation rotation correctness, eviction +
      re-derivation round-trip, interaction with zero-copy `view()`
      (a view holding a slice across an eviction is the same TOCTOU class
      noted above — mode 1 fixes it structurally, mode 0 does not).
- [ ] Update `include/faultcache/faultcache.h` docs (currently says
      eviction "just tracks" — needs updating once implemented) + repo
      memory.

### Dynamic cache sizing via PSI (separate, later phase, Linux-only)

- [ ] Background monitor reading `/proc/pressure/memory` (or per-cgroup
      `memory.pressure`) alongside the pool's own internal fault-rate
      counter.
- [ ] Grow policy: high internal fault rate + low system memory pressure +
      under a configured max budget → raise total cache budget.
- [ ] Shrink policy: rising system memory pressure + low internal
      activity → lower budget, evict old generations more aggressively,
      down to a floor of roughly 3 generations' worth of size.
- [ ] Hysteresis/cooldown to avoid grow/shrink oscillation.
- [ ] No-op / feature-detect on non-Linux (PSI is Linux-specific,
      kernel >= 4.20).

### Sequencing note
- Core generational LRU builds on mode 1's `mprotect`+`SIGSEGV` plumbing
  (shared code/patterns), even though promotion itself skips the
  mremap-atomicity trick — content is already correct, only permission
  bits change.
- PSI-based dynamic sizing is a separate, later, Linux-only phase on top
  of the core scheme.

## Granularity

- [ ] Review tests: check that e.g. pages that overlap multiple chunks are covered

## Sequencing notes

- Do 0 (client/server, fork launch first, spawn/Windows launch later) —
  fork gets the cheap Linux case working first; spawn is the same design,
  just a different launch mechanism, added once cross-platform/Windows
  support is actually needed.
- Then zero-copy `view()` — maximizes ability to write tests in Python
  quickly, so pull it forward ahead of the other fault-handling modes
  rather than doing it in parallel/last.
- Then 1 (inline) — most universal, fixes eviction-TOCTOU for free; the
  nested-fault and faulthandler-interaction gaps it depended on are now
  closed.
- Then LRU — builds on mode 1's `mprotect`+`SIGSEGV` plumbing.
- PSI-based dynamic sizing is a separate, later, Linux-only phase on top
  of the core LRU scheme.
- Windows port requires windows host and should be implemented across the board as a separate late phase
