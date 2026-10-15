# 5. 模組與位元組碼序列化

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-05-Modules-and-Bytecode)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## Module 不只是一個來源檔

JavaScript module 記錄 imports、exports、local bindings、dependencies 與 evaluation state。Import 它不等於讀入文字後立刻執行。要分清楚解析 module syntax、解析／載入 dependencies、link bindings，以及執行 bodies 這幾個階段。

例如：

```js
// counter.js
export let count = 0;
export function increment() { count++; }
```

```js
// main.js
import { count, increment } from './counter.js';
increment();
// count 會觀察到 exported binding 更新後的值。
```

Import 是 **live binding**，不是當下值的一次性 copy。即使 dependencies 形成 cycle，引擎也必須維持 binding 關係。

## 追各層 ownership

| 層次 | 原始碼 | 責任 |
| --- | --- | --- |
| 語法 | [src/quickjs/compiler/parser.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/parser.c) | 辨認 import/export declarations，建立 compilation records。 |
| Module records 與 linking | [src/quickjs/module.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/module.c)、[src/quickjs/internal/module.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/module.h) | 名稱、exports、namespace objects、loader hooks、dependencies 與 bindings 的連結。 |
| Evaluation | [src/quickjs/module-evaluation.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/module-evaluation.c) | 走訪 dependencies、執行 bodies、追蹤 async evaluation。 |
| Host loading | [src/quickjs-libc/module-loader.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/module-loader.c) | 從 host 取得 modules，包括檔案、native 與 JSON 載入路徑。 |

引擎負責 JavaScript module semantics，host 決定 module content 從哪裡來。`JS_SetModuleLoaderFunc`、`JS_SetModuleLoaderFunc2` 與 `JS_SetModuleNormalizeFunc2` 等 public hooks 讓 embedder 提供策略。撰寫 callback 以前先讀 `include/quickjs.h` 的實際 typedef，尤其是處理 import attributes 的介面。

**Namespace object** 依語言的特殊 property 規則暴露 module exports，不是複製出來的普通 object。若 namespace access 行為異常，從 `module.c` 的 `js_module_ns_*` helpers 開始看。

## 非同步 module evaluation

Module 遇到 top-level `await` 可以暫停，import 它的 modules 可能也要等待。[js_evaluate_module](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/module-evaluation.c#L397) 與 dependency traversal 追蹤這些狀態，傳遞 fulfillment 或 rejection。不能只因 synchronous prefix 執行完，就把 module 標為全部 evaluated。

Promise jobs 與 host event loop 把這一層接到第 6、8 章。若 host 從不執行 pending jobs，非同步 module 工作就無法正常完成。

## 記憶體中的 bytecode，與序列化的 bytecode

這裡有兩種不同責任：

- [src/quickjs/bytecode-format.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/bytecode-format.c) 與 [src/quickjs/internal/bytecode.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/bytecode.h) 處理或描述 instruction metadata、compact integer helpers、source-position lookup，以及 instruction operands 的 byte swapping。
- [src/quickjs/serialization/writer.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/serialization/writer.c) 與 [src/quickjs/serialization/reader.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/serialization/reader.c) 實作 `JS_WriteObject`、`JS_ReadObject`，負責把支援的 value/function/module graph 寫出或重建。

[src/quickjs/serialization/format.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/serialization/format.h) 定義 serialization tags 與 `BC_VERSION`，本基準為 13。這是有版本的引擎格式，不是標準化的 JavaScript 交換格式。

名稱含 `leb128` 的 helpers，每個 byte 放七個 data bits，另留 continuation flag；signed 版本用來表示帶正負號的值。它們讓整數使用可變長度的儲存空間，不是負責解析 JavaScript number literal。

Writer 支援 byte-swapped output，reader 能處理相對應的 endianness 差異。但這**不代表**所有 QuickJS 版本、架構或 feature configurations 都相容。修改 opcode layout 或 serialized record 時，要明確檢視 format compatibility。可執行 bytecode 應視為可信任的引擎輸入；version check 不是任意上傳 bytecode 的安全驗證器。

## qjsc 在哪裡參與

[tools/qjsc.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tools/qjsc.c) 透過引擎編譯來源碼，產生資料／C integration，或驅動建立執行檔。輸出程式仍需要引擎來執行這些 bytecode；`qjsc` 不是一般的 JavaScript-to-native optimizing compiler。

遇到 loading failure 時，先區分 source parse error、host lookup 問題、link error、evaluation rejection，或 serialization mismatch。通常這個分類就能告訴你應該先讀哪個 owner，而不需要同時改所有層。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-06-Builtins-and-Async-zh-TW)
