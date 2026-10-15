# 9. Testing, debugging, and contributing

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-09-Tests-and-Contributing-zh-TW)

Source baseline: [`main` @ 64bf879f](https://github.com/yanjiew1/quickjs/tree/64bf879f422f6a0355a22751d22fe60f13b3f660) · 2026-10-15

## Make a small, observable claim first

A useful first contribution starts with a concrete statement: “this conversion occurs after the wrong callback,” “this allocation failure leaks an owned value,” or “this instruction can be removed while preserving the result.” Write a minimal reproducer before editing several subsystems. A test should demonstrate the rule, not merely repeat the implementation.

For a correctness change, read the relevant current ECMAScript algorithm and the implementation together. Algorithm names and stable anchors are more durable than section numbers. Distinguish standard language behavior from host APIs, implementation GC heuristics, and invalid tests.

## Know the test layers

| Test layer | What it helps establish | Where to begin |
| --- | --- | --- |
| JS repository tests | Observable language/built-in/host behavior | [tests/test_language.js](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_language.js), [tests/test_builtin.js](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_builtin.js), [tests/test_std.js](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_std.js) |
| Realm tests | Cross-realm identity and lifetime behavior | [tests/test_realm.js](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_realm.js), [tests/test_iterator_realms.js](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_iterator_realms.js) |
| C repository tests | Embedding contracts, allocation failures, low-level state | [tests/test_api.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_api.c), [tests/test_allocator.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_allocator.c), [tests/test_unicode_oom.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_unicode_oom.c) |
| Test262 | Standard conformance over a large external corpus | [tools/run-test262.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/run-test262.c), [test262.conf](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/test262.conf), [tests/test262.patch](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test262.patch) |
| Fuzz support | Parser/runtime stress, cleanup, timeouts | [fuzz/README](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/fuzz/README), [tests/test_fuzz_allocations.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_fuzz_allocations.c) |
| Benchmarks | Changes in execution cost | [tools/benchmarks/README.md](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/benchmarks/README.md), [tests/microbench.js](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/microbench.js) |

`make test` collects native tests, JS tests, command-line/compiler tests, RegExp tests, build-dependency checks, and harness checks. It is different from the external full Test262 suite. Add a JS test when JS can express the defect; use a native test when exact allocation failures, C callback contracts, or inaccessible engine state are central to the claim.

## A practical local validation path

Read the Makefile's sanitizer options before selecting a toolchain. One supported combined configuration is:

```sh
make -j4 CONFIG_ASAN=y CONFIG_UBSAN=y CONFIG_LTO= all test
```

Use a clean build checkout for that configuration. A sanitizer detects certain classes of misuse; a passing run does not prove every error path is safe. ASan checks memory access and lifetime violations, UBSan checks selected undefined behavior, and MSan checks use of uninitialized data. Their coverage differs.

A recent GC regression test illustrates why this matters: creating an object from a populated shape requires supplying initialized property values. An ASan/UBSan run alone did not expose the fixture's uninitialized values; hosted MSan did. When a test fails, check the test's use of internal contracts as well as the production code.

For this project's current workflow, local validation uses combined ASan+UBSan repository tests; full Test262 and its sanitizer variants run in GitHub Actions. The commands below explain the runner for maintainers, not a requirement to rerun every hosted result locally.

## Test262 pinning, parallelism, and timing

`make test2-bootstrap` prepares the pinned external suite and applies this repository's patches. **It resets an existing Test262 checkout**, so keep personal edits elsewhere before running it. Read `TEST262_COMMIT` and both patch files in the Makefile rather than assuming an arbitrary upstream checkout is equivalent.

```sh
make test2 TEST262_THREADS=4 TEST262_TIMING_LOG=test262_timings.jsonl
python3 tools/ci/report_test262_timings.py test262_timings.jsonl \
  --csv test262_timings.csv --markdown test262_timings.md
```

The worker count defaults to available processors. The runner's `-T` option controls parallel execution; per-case timing and progress logs help distinguish a slow test from a stuck process. A shell test runner also uses `run-test262` for some repository tests, which does not mean it is running the full external corpus.

Read exclusions, feature skips, and the expected error baseline before interpreting “passed.” A missing failure is not evidence of conformance if the relevant test was never selected. Do not update an expected-error list or add a skip merely to hide a new defect.

## Which CI workflow to inspect

- [.github/workflows/ci.yml](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/.github/workflows/ci.yml): regular Linux, LTO, 32-bit, Windows, and macOS jobs.
- [.github/workflows/ci-sanitizers.yml](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/.github/workflows/ci-sanitizers.yml): GCC/Clang ASan and UBSan, MSan, and macOS sanitizer coverage; Linux jobs include Test262.
- [.github/workflows/ci-qemu.yml](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/.github/workflows/ci-qemu.yml): separate slower emulated/platform coverage.
- [.github/workflows/benchmarks.yml](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/.github/workflows/benchmarks.yml): informational parent-versus-candidate performance reports.

Read the failing **step and exact commit**, not only the workflow's overall red/green state. If rewriting a commit, cancel its obsolete pending runs so valid work is not stuck behind them. Keep required history backups before replacing shared history.

## Measure performance without changing the question

The benchmark tooling compares a candidate to its immediate parent with identical frozen workloads, `-O2`, no LTO, and fresh JS processes per case. Reports include individual scores, aggregates, samples, and observed hardware/software. Routine CI selection follows a 25-commit cadence and earlier likely-impact changes; manual runs can request multiple rounds. Zoo excludes zlib.

A geometric mean summarizes speed ratios across cases; it does not mean every case improved. Shared hosted runners are noisy. Check raw paired samples, compiler differences, workload behavior, and source/assembly before attributing a slowdown. A change in unrelated code can affect binary layout. More `inline` is not automatically faster: call overhead, code size, instruction cache, and compiler heuristics all matter. Never use sanitizer builds to claim normal-build throughput.

## A contribution checklist you can apply while reading

1. Find the owner of the affected rule and its data, using Chapters 1–8.
2. Add a focused test that fails for the actual defect, with finite runtime.
3. Trace owned values through normal, exceptional, and allocation-failure paths.
4. Keep TU-local helpers/state local; share declarations only when a real caller needs them.
5. Preserve public API/ABI compatibility intentionally; do not infer privacy from a symbol prefix.
6. Run the relevant repo tests; inspect exact-commit CI and performance evidence where relevant.
7. Make the commit explain the original problem, the changed rule, test coverage, and sources/provenance. Keep one reviewable concern per commit and include the project's sign-off.

For navigation practice, take a failing JS test and follow it from `qjs` into evaluation, the VM, and its owning helper. Stop at the first violated invariant. That skill is the goal of this guide: understanding the code well enough to make a small change with a clear reason and a convincing test.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-08-Embedding-and-Realms) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide)
