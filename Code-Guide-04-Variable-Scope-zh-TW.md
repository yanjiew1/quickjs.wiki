# 4.2 變數 scope、binding 與 closure

[第 4 章概覽](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## 名稱、binding 與值不同

`let count = 0` 中，`count` 是名稱，declaration 建立一個 **binding（繫結）**，`0` 則是初始值。Scope 決定某個來源位置的名稱指向哪個 binding。Closure 保留對 binding 的存取，所以能看到後續寫入；不是建立函式當下，把那個值複製一份就結束。

要分別理解兩件事：compiler 把名稱解析成 storage／lookup 操作，runtime 則依正確的 initialization 與 mutation 規則維持那些 bindings。一般 local-variable read 不需要每次都建立、走訪一條通用 scope-object chain。

## Compiler 的 scope records

搭配 [src/quickjs/compiler/compiler-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/compiler-state.h) 與 [push_scope](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/parser.c#L423) 閱讀：

| Record／field | 意義 |
| --- | --- |
| `JSVarScope.parent` | 同一函式 scope table 中，外層 scope 的 index。 |
| `JSVarScope.first` | 從這個 scope 可見的 variable-link chain 起點。 |
| `JSVarDef.var_name` | 宣告名稱的 atom。 |
| `JSVarDef.scope_level` | 宣告的 scope-table index，不單純等於大括號的巢狀深度。 |
| `JSVarDef.scope_next` | Variable records 間的連結，binding resolution 前會重建。 |
| `is_lexical`、`is_const`、`is_captured`、`var_kind` | Binding 規則與 storage／capture 需求。 |
| `JSFunctionDef.parent_scope_level` | Nested function 建立位置所在的外層來源 scope。 |

Scope 0 用於函式的 var／argument bookkeeping；需要 parameter-expression 環境時，特殊的 `ARG_SCOPE_INDEX` 為 1。其他 scope IDs 隨 parsing 分配，不是 ECMAScript 各種 environment 類型的統一編號；每個函式都有自己的 table。

`push_scope` 記錄 parent 並產生 `enter_scope`，`pop_scope` 產生 `leave_scope` 並回到外層 parse scope，`close_scopes` 則產生 control-flow exits 所需的退出操作。這些都是 compiler 操作：C parser 呼叫 `pop_scope`，不代表正在執行 JavaScript cleanup。

## Shadowing 如何選到另一個 slot

```js
function shadow(x) {
    let answer;
    { let x = 20; answer = x; }
    return [answer, x];
}
shadow(1); // [20, 1]
```

內層 `x` 與 argument `x` 的名稱 atom 相同，但 binding records 不同。內層 read 解析成 local slot，最後的 read 解析成 argument slot；scope links 避免同名時選錯 declaration。

[resolve_scope_var](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/backend.c#L537) 先處理可見的 local scopes、適用的 function arguments／vars 與特殊 bindings，再依保存的 `parent_scope_level` 追外層 functions，同時處理 dynamic environments 與 global／module cases。最後的 instruction family 告訴你執行時走哪一條路：

| Instruction family | Runtime storage／行為 |
| --- | --- |
| `get_arg`、`put_arg` 與 compact variants | 按 index 讀寫 argument slots。 |
| `get_loc`、`put_loc`、`set_loc` | 按 index 讀寫 local slots；`put` 消耗 stack value，`set` 保留 expression result。 |
| `get_var_ref`、`put_var_ref` 與 checked forms | 透過 captured variable references 存取共用 binding cells。 |
| Global／reference／`with` families | Global environment 規則或 dynamic object-backed lookup。 |

因此，優化後的 local read 不必每次 hash 名稱，或走訪所有 enclosing scopes。

## Initialization：let／const 不只是 undefined slots

VM 最初把一般 local storage 設為 `JS_UNDEFINED`；binding resolution 會把需要的 lexical scope entry 展開成 `set_loc_uninitialized` 等操作。內部的 `JS_UNINITIALIZED` sentinel 用來區分「還沒初始化」與 JS 的一般值 `undefined`。

`get_loc_check`、`get_var_ref_check` 等 checked reads 遇到 sentinel 會丟出 ReferenceError，這就是 **temporal dead zone（暫時性死區）**。內層 lexical declaration 即使尚未執行 initializer，也已遮蔽外層同名 binding。`const` 另有後續寫入限制；初始化與一般 assignment 不同。但不能假設每個 lexical read 都使用 checked opcode，compiler 能在有依據時選擇更直接的形式。

```js
function beforeInit() {
    try { return value; }
    catch (e) { return e instanceof ReferenceError; }
    let value = 1;
}
beforeInit(); // true
```

即使例子的 initializer 不會執行，compiler 仍能看到 declaration。若用 JS `undefined` 取代 `JS_UNINITIALIZED`，就會抹掉語言中可觀察的差異。

## Closure 保留 cell，不是整條 C stack

```js
function makeCounter(start) {
    let count = start;
    return function next() { return ++count; };
}
const counter = makeCounter(0);
[counter(), counter()]; // [1, 2]
```

Child function 的 metadata 記錄它捕捉 parent local `count`。`JSClosureVar.closure_type` 區分 parent 的 local、argument、已有的 closure reference，以及 global／module cases。Closure object 持有 `JSVarRef *` cells 陣列；捕捉同一個 live binding 的多個 closures，會共用 cell。

實作在 VM：[get_var_ref](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/vm.c#L1950) 起初讓 cell 的 `pvalue` 指向 argument／local slot。普通 frame 退出時，[close_var_refs](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/vm.c#L2395) 關閉仍存活的 captured references；`close_var_ref` 把目前的值保存進 cell，讓 `pvalue` 改指向 cell 擁有的儲存空間。因此原 stack frame 消失後，cell 仍可存活。這裡的 detached 指 variable reference，與 ArrayBuffer detachment 不同。

實際 dump 中，`makeCounter` 的 `var_ref_count` 是 1；child `next` 則有一個 **closure variable**，但 `var_ref_count` 為 0。兩個 counts 描述不同陣列：本 frame 內被捕捉 slots 所需的 cells，以及本函式從外面收到的 references。

## 離開 block 與進入下一次 iteration

```js
const readers = [];
for (let i = 0; i < 3; i++) readers.push(() => i);
readers.map(f => f()); // [0, 1, 2]
```

Captured lexical bindings 可能在整個函式 return 以前就需要關閉。Backend 會在相關 scope exits 產生 `close_loc`；VM 的 `close_lexical_var` 分離舊 cell，並清除 frame 中的 cell entry。即使 compiler storage slot 被重用，後來的 binding instance 也可以取得新 cell。Loop lowering 會把必要轉換放在適合的位置，維持 per-iteration semantics。若讓所有 callbacks 永遠指向同一個持續變動的 `i`，就會錯誤地反覆讀到最後的 loop 值。

## Globals、modules、eval 與 with

Script global `var` 與 global lexical declaration 使用 global environment 的不同部分。[src/quickjs/global-environment.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/global-environment.c) 實作共用規則，`ctx->global_obj` 與 `ctx->global_var_obj` 參與表示它們。下面必須當 script 執行，不是 module：

```js
var guideObjectBinding = 1;
let guideLexicalBinding = 2;
[globalThis.guideObjectBinding,
 'guideLexicalBinding' in globalThis,
 guideLexicalBinding]; // [1, false, 2]
```

Module declarations／imports 有 module 擁有的 binding 關係與 live imports，不只是 script global object 上多幾個 properties。

Direct `eval` 可以存取外層 bindings。`add_eval_variables` 安排 capture metadata，必要時使用 dynamic environment objects；direct-eval compilation 則以 `add_closure_variables` 匯入 caller 可見的 bindings。`with` 會進行 object-backed lookup，也要考慮 `Symbol.unscopables`，因此 compiler 必須保留相應 tests，不能把所有 identifier 綁死在普通 slot。Strict code 不允許 `with`。

Default parameter expressions 可能需要與 body 分開的 environment：計算 parameter 時建立的 closure，不應錯誤看到只屬於 body 的 `var`。特殊 argument scope、`ARG_SCOPE_END`、parameter-copy records 與 `has_parameter_expressions` 路徑處理這個區分。Catch parameters、class／private-name contexts 也有自己的 scope 規則，不能全部簡化成「一個名稱對應一個 function-wide slot」。

**原始碼閱讀註記：**先前 `JSClosureVar.var_idx` 註解提到不存在的 `is_local` field，這次已改為指向 `closure_type`。解讀 index 時，請搭配目前的 enum 與 VM 建立 closure 的 switch。

---

[上一節](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-Passes-zh-TW) · [第 4 章概覽](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW) · [下一節](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details-zh-TW)
