# fex/highball

FEX for a runtime with `FEX_SERIES=highball`, from
[highball-engine](https://github.com/gauthierpiarrette/highball-engine) `fex/` at `2eedc50`, unchanged:

- `0001` to `0033`, Highball's series for FEX 2610 (`fex/patches/` there, whose README explains each
  one). They pair with Wine's `patches/wine-11.18-fex` 0022 to 0052, and the same patches in
  `patches/wine-11.21-highball`. MIT, like FEX.
- `fexunixlib_darwin.cpp`, the unix helper FEX's Windows DLLs load from the ntdll.so directory, with
  BSD calls and hardware TSO through `thread_set_x86_64_compat`. It replaces FEX's own
  `Source/Windows/UnixLib` (and `fex/0001-macos-hardware-tso.patch`): `0019` and `0023` add calls
  (`AliasWrite`, `ZeroPages`) that only this helper has. MIT.

With `0018` hardware TSO is on in every thread. Hadron turned it off by default because Ubisoft
Connect deadlocked with it (6bb8d87); Highball runs Microsoft Flight Simulator 2024 with it on.
The switches for programs that rewrite their own code (`HB_FEX_*`) are off unless a game sets them.

## Ours (squark), on top of Highball's series

Measured on squark's `tools/wasm-bench` FBW A380X systems benchmark (Rust to WebAssembly, wasm2c, x64),
the stand-in for the WebAssembly gauges of Microsoft Flight Simulator's add-on aircraft. `0034` is
Highball's (12/23, as it is upstream): the one writer of a code buffer that `0033` left outside `HB_FEX_MAPJIT=1`'s
write window; ours start at `0035`. With `HB_FEX_MAPJIT=1` (Wine `0052`, FEX `0033`) the code buffers are MAP_JIT memory
and a translation costs no page faults: the A380X's 24 instruments run their first 300 frames in 4.7 s instead of 7.8
and load in 14.7 s instead of 20.8 (squark records 25.89). Every new writer of a code buffer has to sit between
`HbJitWrite(true)` and `HbJitWrite(false)`, and nothing in between may run translated code.

- `0035`: the entry of a block a call returns to stores the block header but skips the suspend check;
  the callee's entry made one. -1% host instructions.
- `0036`: `ExitFunctionEC` keeps the JIT's FPCR for memcpy, memmove and memset of Wine's builtin
  ucrtbase, msvcrt and ntdll (no floating-point arithmetic in their ARM64EC code), saving the two FPCR
  writes of each such call. -5% cycles on the benchmark.
- `0037`: `SQUARK_FEX_ABI_FLAGS=<path piece>;...` treats flags as dead across calls and returns in the
  listed modules (compiler output only, never a protected executable). Off without the variable.
  -3.6% instructions with the benchmark listed.
- `0038`: LEA with a 32-bit destination uses 32-bit adds. -2% instructions.
- `0039`: entry points no longer store the block header (`CPUState::InlineJITBlockHeader`); each code buffer keeps
  its block starts and the fault, suspend and self-modifying-code paths find the block from the host PC. On the TFDi
  MD-11 WebAssembly replay (squark `md11-bench`, x64 build without wasm2c's per-call depth count) -6% cycles per
  frame (9.96M -> 9.37M), A380X -1.7%. `SQUARK_FEX_ENTRY_HEADER=1` brings the store back. squark's
  `tools/fault-test` checks the RIP of faults in entry, return and loop blocks.
- `0040`: an erased block's entry points exit to the dispatcher. Each entry point starts with a nop that
  `GuestToHostMap::Erase` turns into a branch to an exit stub at the end of the unit (store RIP, clear the L1 slot,
  dispatcher), and reinstatement turns back; the dispatcher enters a unit it has just compiled past the nop. Host
  code that still led into an erased block (call-return predictions, L1 slots, links) ran the old translation after
  the guest rewrote it: JavaScriptCore's JIT asserted in about one run in twenty (Bun 1.4.4 x64), and squark's
  `tools/smc-subpage` S9 (a callee rewrites the instruction its call returns to, another thread writes the page) got
  the old value in a third of the calls; both none with it. `SQUARK_FEX_STALE_EXIT=0` turns it off.
- `0041`: `HB_FEX_SMC_HOT_MAXINST` (Highball's cap for units on pages a write fault invalidated, 64 in the MSFS recipe)
  no longer caps units in a JIT engine's code pool, a private executable reservation of 256 MB or more such as
  JavaScriptCore's 1 GB one (Coherent GT's gauges, Bun). The pool's pages are written now and then, so nearly all of
  JavaScriptCore's code ran as small units ending at every call. Bun 1.4.4 with the A380X gauges: PFD -9% instructions,
  -15% cycles per frame, the 24 gauges 4.31 -> 3.94 ms per frame (median of three); WebAssembly benchmarks and
  Highball's SMC tests unchanged. `SQUARK_FEX_HOT_JITPOOLS=1` caps pools again.

- `0042`: `SQUARK_FEX_EC_STATS=<Windows path>` counts which native functions x64 code calls through `ExitFunctionEC`,
  per thread (a ring the exits write, a worker that rewrites the file every 5 s with the 400 most frequent
  {thread, target} pairs and their images). For measuring only; off without the variable.
- `0043`: x64 code calls listed native functions without FPCR leaving the JIT's mode. `ExitFunctionEC` wrote FPCR on
  the way out (to drop AH, NEP and the trap enables) and the dispatcher wrote it back on the way in; on Apple cores
  each write waits for everything in flight. The list is `FPCRNeutralTable.inc`, generated by `../fpcrscan.py` from
  the same build's ntdll, kernelbase, kernel32, ucrtbase and msvcrt when the runtime is built (`build-wine.sh`, before
  FEX compiles): every function from which nothing reachable does floating-point data processing, writes FPCR or
  makes an indirect call it can't follow. Paths end where Wine patch 0070 drops the JIT's bits (syscall and unix call
  dispatchers, debug output, the ARM64EC syscall wrappers) and at FEX's own exports, which drop them first thing now.
  An image is used only when its name, TimeDateStamp and `.text` size match the build scanned. The targets sit in a
  hash set of 32768 slots instead of 0036's list of 16. `SQUARK_FEX_FPCR_TABLE=0` leaves the table out. Per x64 call
  under FEX: `GetLastError` 26.3 -> 4.7 ns, `TlsGetValue` 26.2 -> 4.6 ns, `EnterCriticalSection` +
  `LeaveCriticalSection` 59.8 -> 13.6 ns, `AcquireSRWLockShared` + `ReleaseSRWLockShared` 70.8 -> 25.0 ns; the table
  covers 54 % of Microsoft Flight Simulator's exits in the cockpit (72 % of the main thread's).
  0043 needs Wine patch 0070 in the same runtime.
  Since 11/8 the table also covers vkd3d-proton's d3d12core and d3d12 (`HADRON_FPCR_SCAN_EXTRA`, the unstripped DLLs of
  the build squark's `tools/hadron/build-runtime.sh` puts in the runtime): its COM methods (functions its data points
  at) are the candidates, its Vulkan calls and debug output end a path (squark `patches/vkd3d-proton/0004` drops the
  JIT's bits there), the descriptor copy's copy-template calls go to their fixed set of targets, the CRT's `_assert`
  ends a path. 365 more functions, `CopyDescriptorsSimple`, `CreateConstantBufferView` and
  `SetGraphicsRootDescriptorTable` among them: about 34 % of the simulator's exits in the cockpit went into d3d12core
  (squark records 25.79).
- `0044`: the C runtime's scalar math functions keep the JIT's FPCR too. After 0043 the two FPCR writes per call
  that were left on the simulator's main thread (5.9 % of its time) were `cos`, `atan2`, `fmod`, `powf`, `acos`,
  `modf`, `sin`, `log`, `pow`, `tanf`, `exp`: about 256,000 calls a second. Scalar arithmetic gives the same low lane
  with or without AH and NEP, with one exception that `../fpcrscan.py` had to learn the hard way: AH makes `fabs`
  and `fneg` leave a NaN alone, compilers build `0x7fff...` as `fneg` of all-ones, and a negative NaN that keeps its
  sign can miss an exponent check (`log`, `cbrt`, `_copysign`, `hypot` came out different). So the second class of the
  table (an RVA with bit 0 set) is only the exports of ucrtbase and msvcrt named in `SCALAR_ALLOW`, found through
  the image's ARM64EC export view and redirection table (ucrtbase's `exp` is `MSVCRT_exp`, its `sqrt` a wrapper),
  when nothing they reach does vector floating-point arithmetic or looks above the low lane of a register a scalar
  instruction wrote (`Scan.taint`), and only functions squark-private's `tools/msfs-harness/mods/x64shape/mathsweep.c`
  found equal in value, NaN count and errno with and without the JIT's bits. 43 in ucrtbase, 32 in msvcrt; `log`,
  `cbrt`, `_copysign`, `hypot`, `fabs`, `atanf`, `atan2f`, `sinh`, `cosh`, `tanh` stay out. `ExitFunctionEC` reads FPCR
  for a marked target and switches as before when a trap enable is armed. `SQUARK_FEX_FPCR_SCALAR=0` leaves the
  class out. Per x64 call in a loop: `cos` 30.4 -> 6.9 ns, `sin` 30.6 -> 8.0, `atan2` 36.8 -> 9.1, `fmod` 28.2 -> 7.8,
  `powf` 41.7 -> 7.6, `acos` 47.4 -> 11.0, `sqrt` 25.9 -> 5.6, `floor` 25.9 -> 5.5. A NaN the function makes itself
  (`acos(2)`) is now negative, as on x86. Needs Wine patch 0073 (`math_error` drops the bits before the matherr
  handler). After a change to Wine's math code, the compiler or `SCALAR_ALLOW`: run `mathsweep.c` on the new runtime
  with `SQUARK_FEX_FPCR_SCALAR=0` and without, and compare with `mathcmp.py` (squark records 25.81).
  `fpcrscan.py` also takes the CRT's `_amsg_exit` (fatal runtime error: message, then `_exit(255)`) as the end of a
  path now. `msvcrt_get_thread_data` calls it when a thread's data cannot be allocated, which had kept everything
  that touches errno or the locale off the list: 380 more functions of ucrtbase and 187 of msvcrt (`_errno`,
  `calloc`, `rand`, `isalpha`, `isdigit`, `isspace`, `strtok`, ...). The table: 4864 -> 5514 functions.
  One exception to "the same low lane": with MXCSR's FTZ set and DAZ clear, AH makes FZ flush only results, while
  without AH FZ flushes denormal inputs too. So under FTZ alone a denormal argument used to be read as zero and is now
  read the way x86 reads it with DAZ clear; a denormal result is still flushed to zero (that half was not measured
  against x86). `sqrt(4.9e-324)` 0 -> 2.2e-162, `_logb` of a denormal -inf -> -1024, the bits of `log10` and
  `pow(x, 0.5)` now those of macOS's libm with FZ off. 16 of ucrtbase's functions and 11 of msvcrt's give other
  values in mathsweep's `ftzonly` mode, some with another errno count; every other mode is unchanged. Jason accepted
  this on 11/23; `mathcmp.py` fails when the list of differing functions is not exactly those (squark records 25.87).
  Since 11/23 (squark records 25.87) a fence is checked, not taken by name: a function named in `fpcrscan.py`'s
  `FENCES` or `ASSERTS` ends a path only when its own body drops the bits (`mrs`, the 0x9f06 mask, `msr fpcr`) on
  every path from its entry, or when it is an import thunk to such a function; the walk stops at the `mrs`, so the
  code before it is checked too. A build without Wine's 0070, 0073 or 0074 gets no fences from them: on the 11/15
  DLLs without 0074, ucrtbase 1111 -> 731 and msvcrt 515 -> 330. `_amsg_exit`, `_assert` and `_wassert` are fences
  through Wine patch 0074. The scan also reads an ARM64X image's ARM64EC import lists and exports now (ntdll's
  `__chkstk_arm64ec`, the stack probe of EC functions with big frames, only exists there), and a lane load
  (`ld1 { v0.s }[1]`) keeps what a register's other lanes were marked with. The table on 11/23: 5385 functions
  (ntdll 1758, kernelbase 868, kernel32 898, ucrtbase 974 with 43 scalar, msvcrt 514 with 32, d3d12core 371,
  d3d12 2). The 166 functions ucrtbase lost and msvcrt's 3 are copies in the images' ARM64 view, which x64 code in an
  ARM64EC process never calls (their `_amsg_exit` has no drop: 0074 is for ARM64EC); 40 functions are new, the ones
  a call through an import only the ARM64EC view lists kept out: `__chkstk_arm64ec` (`fwrite`, `fputs`, `fflush`,
  `fseek`, `perror`, `_write`, ...) and ntdll's `RtlGetEnabledExtendedFeatures`, `RtlLocateExtendedFeature`, ...
  (kernelbase's XState functions, `Wow64GetThreadContext`).
  Council round 2 (same day): a drop must be the one shape the compiler makes of Wine's code (`mrs xF`; optionally
  `tst xF` with 0x9f06 and a `b.eq` past the `msr`; `and` with ~0x9f06 or `bic` with 0x9f06; `msr fpcr` of that
  result) and the body may not write FPCR anywhere else, so a drop with the `and` missing, the branch inverted, the
  read value written back unchanged, or the caller's value put back before a return is no fence. Council round 3: nothing but integer register moves (`mov xA, xB` or `#imm`) may come between the `mrs` and the `msr`, so another flag-setting instruction before the `b.eq` (`cmp`, `adds`), a floating-point one run with the JIT's bits, or a load overwriting a mask (`ldp`'s second destination, a written-back base) is no fence either; before the `mrs`, any instruction but a store forgets every register it names and a store its written-back base. The 30 drops of this build are as before and the table byte for byte the same. Exports and imports
  resolve to the ARM64EC view's function first (by the CHPE code map): the ARM64 view's export of a name can be other
  code (ntdll's `_setjmpex`: ARM64 code at one RVA, the EC one at another with an indirect call it can't follow, which
  kept ucrtbase's and msvcrt's `_setjmp` and `_setjmpex` on the list through their imports), and the table holds no
  ARM64 view functions any more (FEX only ever looks up the EC function an x64 call reaches). 5385 -> 3983 entries,
  every one of the 1402 removed an ARM64 view function; the ARM64EC entries are the same (ntdll 1383, kernelbase 831,
  kernel32 319, ucrtbase 609 with 43 scalar, msvcrt 468 with 32, d3d12core 371, d3d12 2).
- `0045`: a return whose call-return stack prediction holds falls through to its `ret`. The L1 lookup for the other
  case (eight instructions) sat between the compare and the `ret`, and every return branched over it; it is now
  emitted after the unit's code, the same instructions ending in the same `ret`. `SQUARK_FEX_RET_LOOKUP_INLINE=1`
  puts it back. With `0046`, the first two steps against translated code that is slow because it is large, not
  because of its instructions: x64shape's `foot_direct` (squark-private `tools/msfs-harness`: N small functions
  called directly in a fixed shuffled order) takes 2.2 ns a call with 16 functions and 12.9 ns with 65,536, 94 % of
  the pipeline's slots lost to instruction delivery, three quarters of that instruction cache latency (Instruments'
  CPU Counters, squark records 25.82). Alone, ns per call: 4,096 functions 3.19 -> 2.58, 65,536 13.31 -> 12.14,
  16,384 unchanged.
- `0046`: 0040's stale exits live outside their unit. They were 52 bytes per entry point after the unit's code,
  and every call's return site is an entry point: 104 of the 409 bytes `foot_direct` had per call, 182 of which
  run. `CompileCode` emits them behind the unit and copies them to an exit area of the thread's in the same code
  buffer (64 KB at a time from the buffer's allocator, `ClaimStaleExitSpace`; the unit is allocated again if
  claiming the space moved the thread to a new buffer); `SetStaleEntry` takes an exit before the entry as well as
  after. The areas are not blocks: a host PC there is in no block, nothing in a stub faults. Their pages are never
  executed: with 65,536 functions the code buffer's executable pages go from 25.6 MB to 19.8 MB.
  `SQUARK_FEX_STALE_EXIT_INLINE=1` keeps the stubs in the unit. `foot_direct`, installed runtime -> 0045 and 0046,
  ns per call: 1,024 functions 2.40 -> 2.30, 4,096 3.11 -> 2.47, 16,384 4.72 -> 3.88, 65,536 12.91 -> 9.41;
  `tools/smc-subpage` 0 stale of 32,800 calls (2,728 with `SQUARK_FEX_STALE_EXIT=0`). Still in the unit, for a later
  step: the link thunks (40 bytes per call site), the block header, tail and RIP entries (about 70 bytes per
  unit).
- `0047`: a unit whose entry is in a JIT engine's code pool (0041's test) stops where this thread's code buffer
  already has a live entry point: a fall-through ends the block before it, a branch target or a call's return address
  there is left out of the unit. Such a call still pushes a call-ret entry, for a linked branch to that address right
  after the call, so the return stays predicted. JavaScriptCore's code has an entry point at every call's return and
  inline cache stubs jump back into functions; each unit used to decode on to `MaxInstPerBlock` from each of them.
  The A380X's SystemsHost cold (Bun, 300 frames): pool instructions translated 78.3 M -> 1.33 M, code buffer clears
  10 -> 2, the 300 frames 24.5-29.6 s -> 1.64-1.68 s, longest frame 6.1-6.9 s -> 332-365 ms (squark records 25.84).
  `SQUARK_FEX_JITPOOL_JOIN=0` decodes as before; `=2` joins in any writable code (measuring only). The cost after
  the gauges have settled, three interleaved rounds of the 24 gauges against `=0` on the same DLL (a busy machine):
  the sum of frame medians 3.638 -> 3.884 ms (1.068), most of it in ExtrasHost, SystemsHost, an RMP and EWD;
  SystemsHost's last 100 of 1,200 frames 0.29 -> 0.38 ms. All 23 gauges cold, 300 frames: 42.5 -> 14.9 s (squark
  records 25.87).
- `0048`: a unit's stale exits stay within branch range of its entries. 0046's exit areas are 64 KB, taken from the
  thread's code buffer, and an entry reaches its exit with a `b` (+-128 MB); `SetStaleEntry` leaves the entry a nop
  when the exit is out of range, and the erased unit then runs. Shared code buffers are at most 128 MB, so this only
  happens in a private buffer bigger than that (Highball's `HB_FEX_PRIVATE_CHURN` with `HB_FEX_PRIVATE_MB` over 128,
  filled by one thread). `ClaimStaleExitSpace` takes the unit's place and claims the next area next to it when the
  current one is out of reach; it never fires in a buffer of 128 MB or less. A test build with a 256 KB branch range
  and 2 MB areas: `tools/smc-subpage` S9 3,031 stale calls of 10,000 without the check, 0 with it (squark records
  25.87).
- `0049`: 0047's `JoinsLiveEntry` returns at once when the unit's entry is known not to be in a JIT pool, instead of
  looking the address up in the shared lookup cache under its lock for every later instruction of that unit (squark
  records 25.87).
- `0050`: a reservation without a commit is not executable memory (FEX `ba800514b`, 11/16, on the paths Highball's series
  rewrote; ARM64EC and WoW64). JavaScriptCore reserves its whole JIT pool PAGE_EXECUTE_READWRITE and commits it as it
  grows. The decoder looked past the end of the committed part, the read faulted inside the compile, and
  `HandleRWXAccessViolation` waited exclusive for the `CodeInvalidationMutex` the compile held shared: a deadlock of the
  thread with itself that stops every other thread too. The A380X's instruments hung in about 1 load of 80, squark's
  `tools/decode-end/decodeend.exe` every time; none after (squark records 25.90).
- `0051`: `CreateNewCodeBlockAtEnd` finds the last IR block from the one it appended last instead of walking the list from
  the current block each time, which grew with the square of a unit's branches (15 % of a cockpit stall). FEX's main has
  the same walk (12/23). squark's `tools/jit-forward`, a 354 KB function run for the first time: 3.23 -> 1.96 s.
- `0052`: units that start on a JIT pool page (0041's test) that is new or was written lately stop after 128 instructions;
  pages not written for 1 s have their short units dropped once, at a compile, and are translated again at full length
  (at most 8 pages every 25 ms, waiting longer each time a page is written again). A baseline JIT without an interpreter
  below it, Coherent GT's JavaScriptCore, runs a new function with every inline cache unlinked: each rewrites its code
  and returns, and the return address was translated on for 5,000 instructions of which the next one left a few dozen.
  In the A380X's cockpit that stopped the simulator for 3.3 and 1.4 s at a time. `tools/jit-forward` with 0051: 1.96 s ->
  75 ms. `SQUARK_FEX_JITPOOL_COLD=0` turns it off, `SQUARK_FEX_JITPOOL_COLD_INST` (128) and
  `SQUARK_FEX_JITPOOL_QUIET_MS` (1000) set the length and the wait. The table is in `ContextImpl` (`SqPoolPage`), the
  settling in `Module.cpp`'s `PreCompile`, where no lock of the emulator's is held.
- `0053`: code that one thread rewrites while others translate it is never left translated from its old bytes. Pages are
  entered in the map and write-protected under one lock, a unit in writable memory is compared with memory after that
  whoever protected its pages, a block that replaces another one at its address keeps it in the map (`Replaced`) so that
  an erase marks both stale, and `ExitFunctionLink` looks its target up again under the lock it links with. squark's
  `tools/jit-forward/jitstress.exe` (four readers, one writer) got old values in 99 % of the runs before, also with every
  switch of this series off, and none in 113 million after. Erasing the replaced block instead cost the A380X's
  instruments 20 % of their load time: large units keep having entry points where small ones start (squark records
  25.93).
- `0054`: crash diagnostics for Wine's ntdll's second-chance handler. `ContextImpl` records a lock-free 4096-entry ring
  of JIT-pool page events (write fault on code, skipped unchanged SMC store, retire, reinstate, 0052 settle, cold
  compile, recompile) and `libarm64ecfex.dll` exports `SqDiagEventsForPage` and `SqDiagAuditBlocks`; the audit recomputes
  every registered block's `CodeHash` from its guest `Ranges` (masking the low bit, checking readability with
  NtQueryVirtualMemory via `SqDiagRangeReadableFn`) and reports blocks/hashed/matches/mismatches/unreadable/nohash/locked
  plus up to 8 mismatch records. `SQUARK_FEX_TEST_SKIP_INVALIDATE=1` is a test-only switch that unprotects the page with
  the raw `NtProtectVirtualMemory` and skips invalidation: the old block stays and returns stale bytes, so the audit
  reports a mismatch (verified in an isolated runtime: normal self-modifying call returns the new value with
  mismatches=0; switch on returns the old value with mismatches=1; jitstress, smcsub S1-S9 and icaba configurations pass,
  jitforward unchanged at 78.9 ms first run / 6.3 us steady). Wine patch 0076 reads the ring and audit from ntdll.

Measured on Apple M5 Max: the call/return path of call-dense code is bound by its stores and the memory-ordering
flushes around them, not by instruction count, so 0035-0038 cut instructions without cutting cycles there.

Wine loads FEX from the prefix's `C:\windows\system32\xtajit64.dll`, not from the runtime's
`lib/wine/aarch64-windows`: a prefix made with an older runtime keeps its old FEX until that copy is
replaced.
