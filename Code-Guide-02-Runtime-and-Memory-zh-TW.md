# 2. Runtime、值與記憶體

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-02-Runtime-and-Memory)

原始碼基準: [`main` @ 64bf879f](https://github.com/yanjiew1/quickjs/tree/64bf879f422f6a0355a22751d22fe60f13b3f660) · 2026-10-15

## 先區分三種東西

`JSRuntime *rt` 是引擎執行個體，`JSContext *ctx` 是其中的一個執行環境，`JSValue v` 則是引擎處理的一個值。三者不能互換：建立另一個 context 會得到新的 globals 與 intrinsics，但仍共用 runtime 的 allocator、atom table 與 job 機制。

搭配閱讀 [src/quickjs/internal/runtime.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/internal/runtime.h)、[JS_NewRuntime2](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/runtime.c#L117) 與 [JS_NewContext](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/runtime.c#L623)。結構定義說明有哪些狀態，建立與銷毀路徑則說明 ownership。`JS_NewContextRaw` 安裝最小環境，`JS_NewContext` 再加入一般的 intrinsic groups。初始化可能半途失敗，所以 cleanup 也要能處理尚未完整建立的環境。

Runtime 不是可以隨意從多個 threads 並行呼叫的共用引擎 handle。Worker host 支援會建立不同 runtimes；傳遞 worker message 不是直接共用任意 `JSValue`。

## JavaScript 值如何變成 C 資料

Public header 定義 number、object、string、symbol 及內部值的 tags。有些值直接放進 `JSValue`，有些值則參考引擎管理的儲存空間。不同 target 的表示法不同，不要假設固定 layout；先讀 `JS_VALUE_GET_TAG`、`JS_VALUE_GET_PTR` 與 `JSValue` 定義。

Reference counting 是計算受管理儲存空間目前有幾份 owned references；借用 reference 則允許使用，但沒有接手釋放 owner 那份 reference 的責任。對有 reference count 的值，`JS_DupValue` 增加一份 owned reference，`JS_FreeValue` 釋放一份。單純 C assignment 不會增加 reference：

```c
JSValue a = JS_NewObject(ctx);   /* owned reference，或 JS_EXCEPTION */
/* 確認 a 不是 exception 以後： */
JSValue b = JS_DupValue(ctx, a); /* 另一份 owned reference */
JS_FreeValue(ctx, a);
JS_FreeValue(ctx, b);
```

`JSValueConst` 表達的是借用：收到它的函式通常不能消耗 caller 的 reference。實際 typedef 隨配置而異；即使 C compiler 沒有強制這個限制，ownership 規約仍然重要。

| 操作 | Caller 要注意什麼 |
| --- | --- |
| `JS_GetPropertyStr` | 回傳 owned result 或 exception sentinel。 |
| `JS_SetPropertyStr` | 會消耗傳入的 value，包括失敗時；若 caller 還要保留一份，先 duplicate。 |
| `JS_ToCString`／`JS_FreeCString` | 轉換結果有自己的生命週期，必須用相對應 API 釋放。 |
| `JS_GetException` | 取走 pending exception value，caller 接著負責釋放它。 |
| `JS_DupContext`／`JS_FreeContext` | 管理 context 自身的 references，與任意 JS value 的 references 不同。 |

## Exception 是明確的控制流程

`JS_EXCEPTION` 是通知 caller 走例外路徑的 sentinel。真正被 throw 的值放在 runtime 的 pending exception 狀態，再透過 context API 取得。只回傳 sentinel 卻沒有設定 exception，或把 sentinel 當一般物件使用，都會破壞規約。其他 API 可能改以 `NULL` 或負整數表示失敗；請看 signature 與 caller。

每個配置或轉換操作，都要把成功與失敗分支一起讀。有些轉換會透過 getter 或 coercion method 執行使用者 JavaScript，所以當前 C 函式還沒 return，引擎就可能被重新進入。

## 讀一個真正的小 helper

打開 [JS_ToPrimitiveFree](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/value/conversion.c#L37)，第一個分支是：

```c
if (JS_VALUE_GET_TAG(val) != JS_TAG_OBJECT)
    return val;
```

Primitive 是 number、string 等非物件的 JS 值。這個分支表示已經是 primitive 的 input，不需要再做 object conversion。函式其餘部分尋找 `Symbol.toPrimitive` 或一般 conversion methods，可能呼叫 JavaScript。名稱後綴 `Free` 表示它消耗傳入的 owned reference；請看所有 return 與共用 `exception` label，瞭解如何維持這個規約。

`value/` 目錄把值上的操作放在一起：`conversion.c` 處理轉換，`compare.c` 處理比較規則，`print.c` 提供 diagnostic output。它們是共用的引擎語意；個別 Number 或 String prototype method 則屬於 `builtins/`。

## Reference counting 與 cycle collection

Reference counting 能在最後一份 strong reference 消失時釋放物件，但無法單獨回收 `o.self = o` 這種 cycle。[JS_RunGCInternal](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/gc.c#L521) 協調 cycle collection。概念上，collector 先扣除 GC-managed children 提供的 references，再辨認哪些物件仍被候選 cycle 以外的 references 保持存活，最後釋放無法到達的 cycles。實際 bookkeeping 請追 `gc_decref`、`gc_scan` 與 `gc_free_cycles`。

含有 JS-valued fields 的 native class，需要 cleanup，也需要 tracing。**Finalizer** 釋放自己擁有的資源；**mark callback** 告訴 cycle collector 它參考了哪些 managed children。只有 finalizer 不足以描述可達性。可以搭配 `runtime.c` 的 class registration、`include/quickjs.h` 的 class API，以及該模組的 callbacks 閱讀。

## Allocator 為什麼另外分層

[src/quickjs/allocator.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/allocator.c) 負責配置操作，[src/quickjs/internal/allocator-types.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/internal/allocator-types.h) 定義配置器狀態與 block headers，[src/quickjs/internal/allocator-inlines.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/internal/allocator-inlines.h) 則把部分 fast paths 暴露給引擎 caller。本版本把 reference-count metadata 放在 payload 前方的 allocator header；舊版 QuickJS 圖解若把 metadata 全畫在 payload 內，不能直接套用。

小配置會分組放進 arenas，較大的配置走另一條路。ASan build 刻意讓配置走 large-block 路徑，讓 sanitizer 看得到個別配置。因此 sanitizer 的時間不能代表一般 allocator 的效能。

[JS_NewObjectFromShape](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/object.c#L746) 在真正配置物件前呼叫 `js_trigger_gc`。預估包含 object header 與即將配置的 property capacity，但實際上仍是分開配置。旁邊的註解說明：不能只看 header，就判定一個含有大量 properties 的物件符合預算。

## 閱讀練習：追一次生命週期

從 `JS_NewObject` 開始，追到設定 property 與 `JS_FreeValue`；再加入 self-reference，看看 `JS_RunGC` 做什麼。每一步都列出 owned references。檢查失敗路徑時，先問：**哪些 references 已經移交，哪些還需要由自己釋放？** 這比單純計算 `JS_FreeValue` 出現幾次可靠。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-01-Architecture-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-03-Objects-and-Properties-zh-TW)
