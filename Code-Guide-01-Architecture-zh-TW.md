# 1. 架構與第一步

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-01-Architecture)

原始碼基準: [`main` @ 64bf879f](https://github.com/yanjiew1/quickjs/tree/64bf879f422f6a0355a22751d22fe60f13b3f660) · 2026-10-15

## 從能執行的程式開始

這個 repository 不只產生一個 JavaScript 執行檔。`qjs` 是命令列 host；`qjsc` 把 JavaScript 編成可嵌入的 bytecode／C 輸出，也可以建立執行檔；`libquickjs.a` 是供 C 應用程式連結的 archive；`run-test262` 則是另一個測試應用程式。Archive 是一組編譯好的 object files，本身不是獨立執行中的 process。

先打開 [tools/qjs.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/qjs.c)，不用先讀完所有選項，而是依序追這條短路徑：

1. `main` 選擇設定、建立 runtime，安排 host setup。
2. `JS_NewCustomContext` 建立 context，註冊 host modules。
3. [eval_file](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/qjs.c#L83) 讀入 source buffer，選擇 script／module evaluation flags。
4. [eval_buf](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/qjs.c#L49) 呼叫 `JS_Eval`。對 module，先只編譯而不執行，設定 `import.meta`，再透過 `JS_EvalFunction` 執行並等待結果。
5. Evaluation 後，`main` 呼叫 `js_std_loop`，最後 cleanup。

因此同一應用程式會同時出現兩種 evaluation APIs：先編譯 module，讓 host 在 body 執行前有機會提供 metadata。接著再讀 [include/quickjs.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/include/quickjs.h)，看看應用程式能要求引擎做哪些事。

## 各層的責任

```mermaid
flowchart TD
    H[Host：qjs 或自己的 C 程式] --> A[公開引擎 API]
    H --> L[Host 服務：std、os、worker、event loop]
    L --> A
    A --> C[Compiler 與 module 機制]
    C --> V[Bytecode VM]
    V --> B[Built-ins 與核心值／物件操作]
    C --> B
    B --> S[配置、GC、atom、字串與支援函式庫]
```

這是協助閱讀的概念圖，不是完整的依賴圖。例如 VM 執行 JavaScript 時，遇到 `eval` 還可能重新進入 compiler。

| 位置 | 責任 | 閱讀時先問什麼 |
| --- | --- | --- |
| [include/quickjs.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/include/quickjs.h) | 公開的引擎型別與 C API | Embedder 可以呼叫什麼？ |
| [include/quickjs-libc.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/include/quickjs-libc.h) | 公開的 host helper API | 如何把命令列環境使用的服務接到引擎？ |
| [src/quickjs/runtime.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/runtime.c) 與 `internal/` | 生命週期、共用狀態及內部介面 | 狀態屬於哪個 runtime 或 context？ |
| [src/quickjs/compiler/parser.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/compiler/parser.c) 與 `compiler/` | 從原始碼產生 bytecode | 這種語法會產生什麼指令？ |
| [src/quickjs/vm.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/vm.c) | 執行 bytecode | 這個指令執行時做了什麼？ |
| [src/quickjs/builtins/intrinsics.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/intrinsics.c) 與 `builtins/` | JavaScript 看得見的標準行為及安裝流程 | 這個操作屬於哪個 constructor 或 method？ |
| [src/quickjs-libc/host.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs-libc/host.c) 與相鄰檔案 | 檔案、host modules、event loop、workers | 這是語言規則，還是 host 提供的能力？ |
| [src/regexp/libregexp.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/regexp/libregexp.h)、[src/unicode/libunicode.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/unicode/libunicode.h) | 正規表示式引擎與 Unicode 支援 | 這個演算法能否獨立於 JS 物件理解？ |
| [Makefile](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/Makefile)、[tests/test_language.js](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_language.js)、[tools/run-test262.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/run-test262.c) | 建置與驗證 | 哪些操作實際測到了這份實作？ |

只有 `include/` 內的 headers 是這裡的 public header surface。`src/` 內的 headers，包括 `libunicode.h` 與 `libregexp.h`，都是 private interfaces。不過 private 不代表 C linkage 一定是 `static`：被兩個 `.c` 檔呼叫的函式，需要能跨 TU 使用的介面。

## 先建置並執行小例子

在支援的 Unix 類開發環境，準備 C compiler、make 與 Python 後，可以從來源 repository 執行：

```sh
make -j4
./qjs -e 'print(1 + 2)'
make test
```

不要在 Wiki repository 執行這些指令。平台所需套件與 compiler 選項可能不同，請搭配 Makefile 開頭和該平台的 CI job。例子中的 `print` 是命令列 host 提供的函式，不是 ECMAScript 的一部分。

Makefile 的 `QUICKJS_SRCS` 是很實用的模組清單。它轉換成 `QUICKJS_OBJS`，例如 `.obj/src/quickjs/builtins/object.o`。Object file 保留原始碼目錄結構，因此不同目錄的 `object.c` 不會撞名。Sanitizer／configuration 版本也使用各自的 object 目錄組件；dependency files 則追蹤引用的 headers。

切換 compiler 或 sanitizer 選項時，不要假設舊產物一定都會正確重建；實驗不同配置時，優先使用另一份乾淨 checkout。`make clean` 會刪除建置產物，請在自己的開發 checkout 有意識地使用。

## 看懂這裡常見的 C 寫法

- `JS_` 通常是引擎或 API 操作，`js_` 通常是內部 helper。但 prefix 只是提示；是否公開仍要看 public header。
- `static` 把函式或變數限制在單一 TU。Private header 的宣告常是因為另一個 TU 真正需要使用。
- `static inline` 讓 caller 的 compiler 看得到 helper body，不保證產物完全沒有 function call。`force_inline`、`no_inline` 則是更強的 compiler-specific 指示。
- `JS_VALUE_GET_TAG(v)` 這類 macro 由前處理器展開，不是一般函式呼叫。推論資料表示法或參數行為以前，先看定義。
- `goto fail`、`goto exception` 通常把 cleanup 集中到同一處。判斷暫存值 ownership 以前，記得讀這些 label。
- `__exception` 是內部錯誤回傳函式的註記；要看實際 return convention 與 caller 判斷方式，不是 C++ exception。

## 第一個閱讀練習

在 `runtime.c` 搜尋 `JS_NewContext`，辨認 runtime 參數，以及安裝 intrinsic groups 的呼叫。選一個呼叫追到 `builtins/`。你已經走過生命週期與語言功能之間的邊界：runtime 建立環境，各 built-in owner 提供標準物件。下一章會解釋它正在建立哪些資料。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-02-Runtime-and-Memory-zh-TW)
