# Plan: conformance int-int loads cmd/bni once per shard (a bni fork server)

Status: DONE (binate `4471e3aaa`, 2026-12-26, work-3; user: "yes, go ahead"): `bni --serve`, and the
conformance int-int runner sending every test through it.  The lane's shard count (30) is to be set
from CI's times, under claude-todo.md's slow-lanes entry.  DECIDED 2026-12-24: option (a), with the
package initializers run in each child, as a fresh process runs them (user: "30 shards, then fork
server (Recommended)", then "Now, inits per child (Recommended)").  Was PROPOSED, design and cost
for a decision (2026-12-07, work-3; user: "3: yes", asked to write up the design and its cost
first).

## The problem

The conformance `builder-comp-int-int` lane runs each test as a fresh process
(`conformance/runners/builder-comp-int-int.sh`):

    bni -I <roots> -L <roots> -main-dir cmd/bni -- -I <roots> -L <roots> -main-file <test>.bn

The compiled (outer) bni parses, checks, IR-generates and VM-lowers cmd/bni and every package it
imports (interp, vm, irgen, check, types, parser, ...), runs their package initializers, then runs
the inner bni's `main`, which loads the test program into a VM of its own (nested in the outer
one) and runs it.  The first part is the same for every test, and it is nearly all of each test's
cost.  Measured 2026-12-07 on this Mac (bni compiled -O2 by gen1 from binate `f50034f7b`, user CPU,
two rounds; wall time ran ~2.6x user, the machine being busy):

| run | user CPU |
|---|---|
| outer bni loads cmd/bni, inner bni prints `--version` | 4.75-4.83 s |
| int-int `001_hello` | 5.19-5.30 s |
| int-int `052_refcount` | 5.25-5.26 s |
| single-VM (`builder-comp-int`) `001_hello` / `052_refcount` | 0.03-0.04 s |

So loading cmd/bni is ~91% of a small int-int test; the test's own share (the inner bni loading and
running it in the nested VM) is ~0.4-0.5 s.

CI (conformance run 47716702624, the lane at 18 shards): ~6,800 tests at 5-8 s each, ~716 test
minutes per run, plus 5.5-9.6 minutes of compiler builds per shard.  binate `dd4ede4c8` spread
that over 24 shards (~22-37 min of tests a shard, ~47 at most with the builds); it does not
reduce it.

## Options

(a) **Fork server (recommended).**  The outer bni loads cmd/bni once, then serves requests: for
    each test it forks, and the child runs the inner bni's `main` with that test's argv and
    stdout / stderr redirected to a file, then exits with the program's status; the parent waits
    and reports the status.  Every test runs in a pristine copy of the loaded VM -- the isolation
    a fresh process gives today -- so a test that exits, aborts, crashes or leaves state behind
    affects only its own child.

(b) In-process batch: the inner bni runs the tests one after another in one process.  The outer
    VM's package state (the inner bni's globals: type interning, caches, registries) would carry
    from test to test, `os.Exit` in a test would end the batch, a crash would take the remaining
    tests with it, and the outputs would need framing on one stdout.  Each of those is a way for
    the lane to report something other than what a fresh run reports.

(c) Save the outer VM's lowered program to disk and reload it per test.  Every lowered structure
    (VMFunc, vtables, the extern bindings, the heap the package initializers built) would need a
    serialized form; far larger than (a), and the reload still costs per test.

## Design of (a)

1. **`bni --serve`** (cmd/bni, a new file `serve.bn`).  With `--serve`, `runProgram` loads the
   program as today (`LoadProgram`), then instead of running it reads requests from stdin until
   EOF, one per line, tab-separated: the output file, then the program's argv tail (what follows
   `--` today).  For each request it forks (`pkg/std/os/sys.Fork`):
   - the child points fds 1 and 2 at one open file description of the output file (a `Dup2`
     added to `pkg/std/os/sys`, a libc wrapper beside `Fork` / `Waitpid` -- cmd/bni is built by
     bnc, not the BUILDER, so it may use the tree's stdlib -- or, without it, both opened with
     O_APPEND), so the two streams interleave in write order as `2>&1` gives today, installs the
     argv (`setProgramArgs`), runs
     `RunMain` and exits as `runProgram` does (1 on a run error, else the program's own exit);
   - the parent `Waitpid`s and writes one reply line: the exit code, or `signal <n>`.
   The package initializers could run once in the parent (`Init`, then only `main` per child)
   rather than in each child; whether that is safe for every package cmd/bni imports (no
   initializer may depend on argv or open a file) is to be checked, and it is a further saving
   only if the initializers are a noticeable part of a test's time.
2. **The runner** (`conformance/runners/builder-comp-int-int.sh`, the `runner_setup` /
   `runner_exec` / `runner_cleanup` interface run.sh already calls): `runner_setup` starts
   `bni --serve -I ... -L ... -main-dir cmd/bni` on two FIFOs (POSIX sh: `mkfifo`, `exec 3>req
   4<rep`); `runner_exec` writes the test's request, reads the reply, prints the output file and
   returns the code;
   `runner_cleanup` closes the request FIFO, which ends the server.  A server that dies is
   restarted for the next test, so one crash cannot fail the rest of the shard.
3. **Tests**: an e2e script for `bni --serve`: two requests' outputs land in their own files; a
   program's exit code and an abort (signal) come back as replies; a crashing request does not
   stop the server; the argv each program sees is its own.
4. **CI**: re-measure the lane after the change, and pick its shard count from that (a separate,
   one-line change; the user's call, as before).

Hosts: the runner runs on macOS and Linux (CI), both of which have fork; bni's other modes are
unchanged, and `--serve` is a host-side test-harness mode, not part of running a program.

## Cost

- cmd/bni `--serve`: about 150-200 lines (request parsing, fork / redirect / wait, the reply),
  plus `Dup2` in `pkg/std/os/sys` (a few lines and a test) if close + open is not enough.
- The runner: about 60 lines of sh, replacing the per-test command.
- The e2e script: about 100 lines.
- Effect, from the measurement above: each test drops from ~5.2 s of user CPU to ~0.5 s plus a
  fork (copying the loaded process's page tables; not measured), and each shard pays the ~4.8 s
  load once.  On CI's numbers (its runners 1-1.5x this Mac) that takes the lane's ~716 test
  minutes to something like 60-90,
  so a handful of shards instead of 24 -- to be confirmed by measuring the server itself.

## Open questions for the user

- Option (a), and whether to run the package initializers in the parent (above).
