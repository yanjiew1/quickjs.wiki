# 9. 測試、除錯與貢獻流程

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-09-Tests-and-Contributing)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## 先提出一個小而可觀察的主張

第一次貢獻，可以從「這個 conversion 發生在錯的 callback 之後」、「這個 allocation failure 洩漏了一份 owned value」或「這個指令能在不改變結果下移除」開始。先寫最小 reproducer，不要一開始就同時修改許多子系統。Test 要證明規則，不是複述 implementation。

Correctness 修改要把目前 ECMAScript algorithm 與實作一起讀。Algorithm 名稱與 stable anchors 比章節編號更適合作為長期參考；也要區分標準語言行為、host APIs、GC heuristic，以及本身不正確的測試。

## 認識不同測試層

| 測試層 | 協助確認什麼 | 從哪裡開始 |
| --- | --- | --- |
| Repository JS tests | 可觀察的 language／built-in／host 行為 | [tests/test_language.js](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_language.js)、[tests/test_builtin.js](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_builtin.js)、[tests/test_std.js](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_std.js)。 |
| Realm tests | Cross-realm identity 與 lifetime | [tests/test_realm.js](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_realm.js)、[tests/test_iterator_realms.js](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_iterator_realms.js)。 |
| Repository C tests | Embedding contracts、allocation failure、低層狀態 | [tests/test_api.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_api.c)、[tests/test_allocator.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_allocator.c)、[tests/test_unicode_oom.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_unicode_oom.c)。 |
| Test262 | 大型外部測試集的標準相容性 | [tools/run-test262.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tools/run-test262.c)、[test262.conf](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/test262.conf)、[tests/test262.patch](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test262.patch)。 |
| Fuzz support | Parser/runtime 壓力、cleanup、timeout | [fuzz/README](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/fuzz/README)、[tests/test_fuzz_allocations.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_fuzz_allocations.c)。 |
| Benchmarks | 執行成本的變化 | [tools/benchmarks/README.md](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tools/benchmarks/README.md)、[tests/microbench.js](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/microbench.js)。 |

`make test` 整合 native tests、JS tests、命令列／compiler tests、RegExp tests、build-dependency checks 與 harness checks，和外部完整 Test262 suite 不同。JS 能表達的 defect 優先寫 JS test；若主張的核心是精準 allocation failure、C callback contract 或無法從 JS 觀察的狀態，就使用 native test。

## 實際的本地驗證路線

選 toolchain 前先看 Makefile 的 sanitizer 選項。以下是支援的 combined configuration 之一：

```sh
make -j4 CONFIG_ASAN=y CONFIG_UBSAN=y CONFIG_LTO= all test
```

請使用乾淨且對應配置的 build checkout。Sanitizer 只能偵測特定類型的錯誤；一次通過不能證明所有 error paths 都安全。ASan 檢查部分記憶體存取與生命週期錯誤，UBSan 檢查選定的 undefined behavior，MSan 檢查使用未初始化資料，三者的覆蓋範圍不同。

最近的 GC regression test 就是一個例子：從已含 properties 的 shape 建立 object，要提供已初始化的 property values。Fixture 漏掉初始化時，ASan／UBSan 沒發現，但 hosted MSan 找到了。測試失敗時，也要檢查 fixture 是否遵守 internal contract，而不只是看 production code。

本專案目前的協作驗證方式，是在本地執行 combined ASan＋UBSan repository tests，把完整 Test262 與其 sanitizer variants 放到 GitHub Actions。下面的 runner 指令是供維護者理解工具，不是要求重跑已完成的每份 hosted result。

## Test262 pinning、parallelism 與 timing

`make test2-bootstrap` 準備指定版本的外部 suite 並套用本專案 patches。**它會 reset 已存在的 Test262 checkout**；先把自己的修改保存在別處。請讀 Makefile 的 `TEST262_COMMIT` 與兩份 patch files，不要把任意 upstream checkout 當成等價測試集。

```sh
make test2 TEST262_THREADS=4 TEST262_TIMING_LOG=test262_timings.jsonl
python3 tools/ci/report_test262_timings.py test262_timings.jsonl \
  --csv test262_timings.csv --markdown test262_timings.md
```

Worker count 預設使用可用 processors。Runner 的 `-T` 控制平行執行；每項測試的 timing 與 progress logs 能區分 slow test 與卡住的 process。某些 repo tests 也借用 `run-test262` 執行，不代表正在跑完整外部 corpus。

解讀 passed 前，要看 exclusions、feature skips 與 expected error baseline。如果相關 test 根本沒被選進來，沒有報錯不是符合標準的證據。不要只為了隱藏新 defect，就更新 expected-error list 或新增 skip。

## 應該檢查哪個 CI workflow

- [.github/workflows/ci.yml](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/.github/workflows/ci.yml)：一般 Linux、LTO、32-bit、Windows 與 macOS。
- [.github/workflows/ci-sanitizers.yml](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/.github/workflows/ci-sanitizers.yml)：GCC／Clang ASan、UBSan、MSan 與 macOS sanitizer coverage；Linux jobs 包含 Test262。
- [.github/workflows/ci-qemu.yml](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/.github/workflows/ci-qemu.yml)：另外分出的較慢 emulated／platform coverage。
- [.github/workflows/benchmarks.yml](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/.github/workflows/benchmarks.yml)：parent 與 candidate 的參考性效能報告。

要看失敗的 **step 與確切 commit**，不只是整個 workflow 的紅綠燈。確定改寫 commit 時，取消舊 commit 尚未完成的 runs，避免有效工作一直排在後面；取代共用 history 以前，保存必要的 history backup。

## 效能量測不要偷偷改了比較問題

Benchmark tooling 以相同 frozen workloads 比較 candidate 與 immediate parent，採用 `-O2`、non-LTO，每個 case 都有新的 JS process。報告包含各項分數、aggregate、samples 與觀察到的硬體／軟體環境。例行 CI 以 25 commits 的頻率及較早遇到的 likely-impact changes 選擇執行；手動執行能要求多 rounds；Zoo 略過 zlib。

Geometric mean 用來摘要多項 speed ratios，不表示每個 case 都變快。Shared hosted runners 有雜訊，要看 paired raw samples、compiler 差異、workload 行為與 source／assembly，再判斷 slowdown 原因。無關位置的修改也可能改變 binary layout。增加 `inline` 不一定變快，還有 call overhead、code size、instruction cache 與 compiler heuristics 的取捨。不要拿 sanitizer build 宣稱一般 build 的 throughput。

## 一份能邊閱讀邊使用的貢獻清單

1. 依第 1 至 8 章，找到受影響規則與資料的 owner。
2. 加入針對真實 defect、會在有限時間結束的 focused test。
3. 追正常、例外與 allocation-failure paths 的 owned values。
4. 單一 TU 的 helper／state 留在該 TU；有真實 caller 需求時才共用宣告。
5. 有意識地維持 public API／ABI compatibility；不要只用 symbol prefix 判斷公開性。
6. 執行相關 repo tests，檢視 exact-commit CI；涉及效能時，再檢視量測證據。
7. Commit 說明原本問題、修改的規則、test coverage 及參考來源；每個 commit 維持可檢視的單一重點，附上專案要求的 sign-off。

練習時，可以從一個失敗的 JS test 開始，沿著 `qjs`、evaluation、VM，走到負責的 helper，停在第一個被破壞的 invariant。這就是導讀的目標：讓你能理解程式，並為一個小修改提出清楚的理由與有說服力的測試。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-08-Embedding-and-Realms-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW)
