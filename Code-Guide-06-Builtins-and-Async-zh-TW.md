# 6. 內建物件、迭代器與非同步工作

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-06-Builtins-and-Async)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## 這裡的 built-in 是什麼

`Array`、`Math`、`JSON` 與 `Promise` 是 JavaScript 看得見的 objects/functions，主要由 `src/quickjs/builtins/` 的 C 程式實作。檔案中常見三種東西：native callback、描述名稱／attributes／arity 的 method table，以及把 methods 裝到 constructor 或 prototype 的 initialization code。Arity 指函式對外宣告的參數數量。

先讀 [src/quickjs/builtins/math.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/math.c)，找 function table 與一個 arithmetic callback。再比較 [src/quickjs/builtins/array.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/array.c)：Array methods 除了儲存，還要處理 property lookup、holes、lengths、callbacks 與 exceptions。規格上很短的演算法，可能需要不少 C cleanup code。

[src/quickjs/builtins/intrinsics.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/intrinsics.c) 安裝基礎群組，`JS_NewContext` 再呼叫各別 intrinsic initializer。Constructors 與 prototypes 會互相依賴，所以安裝順序重要。

## 從可見功能找到 owner

| 功能 | 從哪裡開始讀 |
| --- | --- |
| Number、Boolean、Math、BigInt | `builtins/number.c`、`boolean.c`、`math.c`、`bigint.c`；數值的底層表示法在 core files。 |
| Arrays 與從非同步來源建立 Array | [src/quickjs/builtins/array.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/array.c)、[src/quickjs/builtins/array-from-async.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/array-from-async.c)。 |
| Strings | Methods 在 [src/quickjs/builtins/string.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/string.c)，儲存與 ropes 在 core `string.c`。 |
| JSON | Parsing 在 [src/quickjs/builtins/json.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/json.c)，轉成 JSON 文字在 [src/quickjs/builtins/json-stringify.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/json-stringify.c)。 |
| Map／Set／WeakMap／WeakSet | [src/quickjs/builtins/collections.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/collections.c)。 |
| WeakRef 與 FinalizationRegistry | [src/quickjs/builtins/weakref.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/weakref.c)、[src/quickjs/builtins/finalization-registry.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/finalization-registry.c)。 |
| ArrayBuffer、typed views、DataView | [src/quickjs/builtins/array-buffer.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/array-buffer.c)、[src/quickjs/builtins/typed-array.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/typed-array.c)、[src/quickjs/builtins/data-view.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/data-view.c)。 |
| Promises 與 async functions | [src/quickjs/builtins/promise.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/promise.c)、[src/quickjs/builtins/async.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/async.c)。 |
| Iterator helpers | [src/quickjs/builtins/iterator.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/iterator.c)；共用 protocol 在 [src/quickjs/iterator-protocol.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/iterator-protocol.c)。 |
| Resource management | [src/quickjs/builtins/resource-management.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/resource-management.c)、[src/quickjs/builtins/async-resource-management.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/async-resource-management.c) 與 core [src/quickjs/disposal.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/disposal.c)。 |

分檔不代表完全獨立。例如 weak collections、WeakRef 與 FinalizationRegistry 仍透過 GC 與 weak-reference infrastructure 互相連接。邊界在於誰擁有各自的 JavaScript 行為，不是禁止使用任何共用機制。

## 把演算法讀成可觀察動作的順序

以 `Array.prototype.map` 為例，先找 receiver check、取得 length、驗證 callback、建立結果、indexed reads、callback invocations、寫入及 exceptional cleanup。每個 conversion 或 property access 都可能執行使用者程式，維持順序是語言實作的一部分，不只是程式風格。

Native callback 通常收到 `ctx`、`this_val`、`argc` 與 `argv`；某些 calling conventions 會多帶小型的 magic selector 或 captured data。`argc` 表示實際提供幾個 arguments，`argv` 的 values 原則上是借用，除非另外說明；不能當成新取得的 owned values 直接釋放。

## Buffer 與 view 是不同物件

ArrayBuffer 擁有或參考 byte storage。TypedArray 描述有型別的 view，包含 offset 與 length；DataView 提供明確的 byte-oriented access。多個 views 可以指向同一個 buffer。**Detached** 代表 buffer 已失去 backing store；resizable buffer 還可能讓 view 暫時變成 **out of bounds**。

追 element access 前，先讀 feature headers 的 `JSArrayBuffer` 與 `JSTypedArray`。這個版本以 NULL view backing pointer 表示 detached／out-of-bounds TypedArray，其餘有效 views，包括有效空 view，都用 non-NULL pointer。但這不代表可以省略每個 method 在正確時間點應做的 length、index、detachment 與 resize checks；callback 可能在先前驗證之後改變 buffer。

`Atomics` 又加入 synchronization 與 coercion-order 問題。[src/quickjs/builtins/atomics.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/atomics.c) 使用 [src/libwait/wait-queue.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/libwait/wait-queue.c) 的 native waiting 與 [src/quickjs/native-jobs.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/native-jobs.c) 的 runtime integration。Queue library 處理 native wait bookkeeping，引擎層再把 completion 接到 JS contexts 與 promise jobs。

## Promise reaction 不會立刻執行

```js
const seen = [];
Promise.resolve().then(() => seen.push('job'));
seen.push('synchronous');
```

同步 statement 先執行，排入 queue 的 reaction 後執行。`JS_Eval` return 不代表 host 已清空 jobs。可以追 `runtime.c` 的 `JS_EnqueueJob` 與 `JS_ExecutePendingJob`，再搭配第 8 章的 host loop。

Generator 與 async function 暫停時要保留 execution state。[src/quickjs/generator.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/generator.c) 管理 generator support，VM resume saved frame，而不是每次都當作全新的普通呼叫。追 async leak 時，除了 suspended frame 擁有的值，也要看哪些 promise/job references 讓 frame 保持存活。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-05-Modules-and-Bytecode-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-07-RegExp-and-Unicode-zh-TW)
