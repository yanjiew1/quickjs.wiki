# 7. RegExp、Unicode 與支援函式庫

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-07-RegExp-and-Unicode)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## 一個正規表示式會跨過三層

`/a+/i.test('AA')` 先建立 RegExp object，再呼叫 `test`。Method 最後會要求另一套正規表示式引擎，執行編譯後的 matching instructions。Case-insensitive matching 也需要 Unicode support 提供字元規則。

| 層次 | 檔案 | 先理解什麼 |
| --- | --- | --- |
| JavaScript adapter | [src/quickjs/builtins/regexp.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/regexp.c) | Constructors、flags、`lastIndex`、result objects 與 JavaScript 可見的操作。 |
| Pattern compiler | [src/regexp/compile.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/regexp/compile.c) | 解析 pattern 並產生 RegExp bytecode。 |
| Matcher | [src/regexp/exec.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/regexp/exec.c) | 執行 matching instructions，管理 captures 與 backtracking。 |
| Unicode support | [src/unicode/libunicode.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/unicode/libunicode.c) | Character properties、normalization 與 case conversion 支援。 |

這套 matching instructions **不是** JavaScript VM bytecode。定義在 [src/regexp/libregexp-opcode.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/regexp/libregexp-opcode.h)，不是 `src/quickjs/opcode-defs.h`。

## 分開追 compile 與 execution

[src/regexp/libregexp.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/regexp/libregexp.h) 定義 `lre_compile` 與 `lre_exec` 介面。Compiler 回傳配置好的 bytecode，或回報失敗與錯誤診斷。Matcher 接收 bytecode、subject representation、位置、capture storage，以及 opaque embedding argument。

函式庫會呼叫使用者提供的 `lre_realloc`、`lre_check_stack_overflow` 與 `lre_check_timeout`。Opaque 表示函式庫只是傳遞 pointer，不決定它在應用程式中的型別。QuickJS adapter 用它接上配置限制與中斷；獨立測試則提供自己的 hooks。

**Capture** 記錄 group 匹配到的位置；**backtracking** 是某條路徑失敗後，回頭嘗試先前保存的另一條匹配路徑。因此某些 patterns 即使 input 很短，也可能很慢。調查久跑的 expression 時，要看 matcher 保存的 stack、timeout polling 與 error returns。

Matcher 透過 `RE_EXEC_CASE`、`RE_EXEC_NEXT` 保留 switch 與 computed-goto dispatch。同一份 handler body 在不同配置下共用；解讀 `break` 或 jump 前，先讀巨集的實際展開方式。

## Unicode 儲存方式與 Unicode 演算法是不同概念

引擎的 8-bit string 是能容納這些 code units 時的精簡儲存選擇；wide string 使用 16-bit units。這與解碼 UTF-8 檔案、查 Unicode property 或 case folding 是不同問題。JavaScript string length 計算 UTF-16 code units，所以一個 supplementary character 可以占兩個 units。RegExp Unicode modes 則影響 matching 如何解讀這些 units。

引擎也支援 ropes：concatenation 可以先存成字串片段的樹，等某個操作需要時再產生較平坦的表示法。閱讀 [src/quickjs/internal/string.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/string.h) 與 [src/quickjs/string.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/string.c) 時，不要把所有 string-valued `JSValue` 都直接視為 flat `JSString *`。

## Case mapping 與 case folding 問的問題不同

轉大寫／小寫是產生 mapping 後的文字；case folding 則為大小寫不敏感比較選擇代表形式。RegExp 的 **Canonicalize** 行為，也依 Unicode 或 legacy matching mode 而不同。

[lre_canonicalize](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/unicode/libunicode.h#L123) 在 caller inline 處理 ASCII，其餘字元交給 `libunicode.c` 的 `lre_canonicalize_slow`。這是本專案具體的 fast/slow split：讓常見短路徑留在 caller，把較大的 table-based 路徑集中在 owner。但這不表示 uppercase、lowercase 與 folding 可以互換。

## Generated tables 由誰擁有

[tools/unicode_gen.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tools/unicode_gen.c) 把 Unicode input data 轉成 [src/unicode/libunicode-table.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/unicode/libunicode-table.h) 等 generated tables。執行時查 range/type information，再解碼對應表示法，不是每查一個字元就開 Unicode 文字檔。不同 table encodings 用來壓縮常見 mapping patterns 與 exceptions。

Table header 包含 definitions，不只是 API。若許多 TUs 都 include 它，可能產生重複的 static tables。因此讓單一 `libunicode.c` 擁有它，是刻意的模組邊界；沒有 table ownership 與 generated-data dependency 計畫以前，不應機械式拆分。

其他 support code 也有各自責任：[src/dtoa/dtoa.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/dtoa/dtoa.c) 處理浮點數與文字的轉換，[src/cutils/cutils.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/cutils/cutils.c) 提供 dynamic buffers 等共用工具，`libwait` 處理 native waiting，不處理 JavaScript syntax。

## 閱讀練習

從 `builtins/regexp.c` 追一個 Unicode-aware case-insensitive RegExp，走到 pattern compiler、matcher，再到 `lre_canonicalize`。辨認哪一層擁有 JS result array、matching bytecode，以及 immutable lookup tables。答案也會告訴你，regression test 與 cleanup fix 應該放在哪一層。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-06-Builtins-and-Async-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-08-Embedding-and-Realms-zh-TW)
