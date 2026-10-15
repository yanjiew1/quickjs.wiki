# 4.1 Compiler passes 與指令產生

[第 4 章概覽](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-Passes)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## 先區分「讀懂語法」與「真正執行」

輸入 `addOne(41)` 時，parser 不會立刻執行加法，而是先產生「之後應該怎麼做」的指令，再由 VM 執行。先分清楚三種表示法：

| 表示法 | 生命週期與用途 |
| --- | --- |
| `JSParseState` | 目前原始碼位置、token，以及正在解析的函式。 |
| `JSFunctionDef` | 可變的 compiler state，保存 declarations、scopes、指令、labels、constants 與 nested functions。 |
| `JSFunctionBytecode` 加上 function object | 最終可執行指令與 metadata；可呼叫的物件另帶 captured references。 |

原始碼位置：[src/quickjs/internal/parse-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/parse-state.h)、[src/quickjs/compiler/compiler-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/compiler-state.h)、[src/quickjs/internal/function.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/function.h)。

## 1. 建立 evaluation 環境

追 [JS_EvalInternal2](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/eval.c#L78)：它初始化 parse state，選擇 script／module／direct eval 規則，建立最外層 `JSFunctionDef` 與 body scope，解析後呼叫 `js_create_function`。`JS_EVAL_FLAG_COMPILE_ONLY` 讓它回傳編譯結果，不執行 body；之後 `JS_EvalFunction` 才建立可執行 closure，或走 module linking／evaluation 路徑。

最外層 script 本身也會編成內部 evaluation function，所以包含 `addOne` 的程式，dump 常同時有 `addOne` 與 `<eval>`：前者實作宣告的函式，後者安裝它並執行頂層 statements。

## 2. 讀 token、辨認語法

[next_token](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/lexer.c#L510) 前進到下一個 token。Token 包含種類，也可能帶 identifier atom 或 literal value。Parser 檢查目前 token、消耗它，再交給 statement 或 expression 的解析函式。

[js_parse_expr_binary](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/parser.c#L4187) 依 precedence levels 處理 binary operators。例如 `a + b * c` 必須先讓乘法結果可供加法使用；不是按文字出現順序依次執行 operators。Parentheses 與遞迴控制 grouping，assignment、conditional expression 與 short-circuit operators 也有各自的 parsing／lowering 路徑。

Parser 透過 `emit_op`、`emit_atom`、`emit_label`、`emit_goto` 等 helpers 產生初步指令；`emit_op` 還可能替 class code 選 strict variants。Byte buffer 使用 `DynBuf`，寫入失敗可以記在 sticky error 狀態，不一定每次 emission 都獨立回傳 error。分析失敗路徑時，要連同外層檢查與 cleanup 一起追。

## 3. 保存現在還不能決定的資訊

以下列程式為例：

```js
function addOne(x) {
    return x + 1;
}
addOne(41);
```

以下是 `addOne` **實際 pass-1 dump 的節錄**，為了閱讀，這裡與下一個節錄都省略 source-position markers：

```text
enter_scope 1
scope_get_var x,1
push_i32 1
add
return
```

`scope_get_var x,1` 表示「從 compiler scope 1 開始找名稱 x」。它還不是指定 argument 或 local slot 的最終 VM 指令。後續 declaration 或 captured outer binding 可能影響解析，因此 compiler 會暫時保留名稱與 scope ID。

`vars`、`args`、`scopes`、`closure_var` arrays 描述 bindings；`label_slots` 描述尚未解析的 branch destinations；`cpool` 保存 constants，也包含編譯後的 nested functions。第 4.2 節會詳細解釋 binding records。

## 4. 先解析 bindings，再解析 labels 與精簡編碼

依序閱讀 [js_create_function](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/backend.c#L3597)：

1. 準備 declaration／parameter bookkeeping，重建 scope links。
2. 安排 direct `eval` 可能存取的 bindings，以及需要的 global／module bindings。
3. 遞迴編譯 child functions。Child 能把 parent 的變數標為 captured，因此這一步會影響 parent 最後的 metadata。
4. `resolve_variables` 把名稱／scope 操作換成 argument、local、closure、global 或 dynamic lookup 操作，也展開 scope entry／exit，並做部分優化。
5. `resolve_labels` 做更多 peephole optimization、解析 destinations、選擇 compact encodings，建立 source-position information。
6. 分析 stack，配置最終 `JSFunctionBytecode`，移交 constants、names 與 debug information 的 ownership。

同一函式實際的 pass-2 節錄為：

```text
get_arg 0: x
push_i32 1
add
return
```

最終指令為：

```text
get_arg0 0: x
push_1 1
add
return
```

Compact forms 把小型 argument index 或 constant 直接編進 opcode。刪掉 compiler-only markers、縮短指令後，byte offsets 也變了，label resolution 必須使用新的 layout，不能沿用舊位置。

`if (!x) return 1` 在 pass 1 有 `lnot` 接 `if_false`，binding resolution 會把它們合成 `if_true`，最終可能再使用 `if_true8`。它仍依 JavaScript truthiness 判斷；這種局部轉換不能任意省略 side effects，或把 lookup 移過一個呼叫。

## 5. 沿 control flow 檢查 stack

[compute_stack_size](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/stack-analysis.c#L87) 使用 worklist 探索可到達的指令位置，記錄各位置的 operand depth 與 active catch state，檢查 underflow、不同路徑交會時 depth／catch state 是否一致、指令範圍及 stack-size limit。Call 要考慮 operand 指定的 argument count；conditional branch 則有多個 successor。

結果是函式需要的最大 operand-stack depth，不是全部 C stack 用量，也不是任意外部 bytecode 的安全證明。`addOne` 需要深度 2，但 VM 還需要 arguments、locals 與 variable-reference storage。

**原始碼閱讀註記：**先前註解把它叫做 breadth-first，但實際以 `pc_stack[--pc_stack_len]` 取出工作，屬於 LIFO worklist。這次已修正註解；追 visitation order 時，仍應以真正的 push／pop 為準。原本的措辭問題本身不表示深度計算錯誤。

## 如何重現 dump

在另一份 development checkout 的 `src/quickjs/internal/base.h` 開啟 `DUMP_BYTECODE`。這是 bit mask：`1` 為最終指令、`2` 為 pass 2、`4` 為 pass 1、`16` 顯示 hex bytes、`32` 顯示 position-table details、`64` 顯示 stack analysis。使用 `7` 可看三個 compilation stages。要一致地重建受影響的 engine TUs：dump 會在 `JSOpCode` 加入 name field，新編譯的 dumper 不能搭配舊 layout 的 opcode table。接著執行小型來源檔；一般 `qjs` 沒有用來啟用這段程式的專屬 runtime switch。

這裡的節錄是在指定來源版本以 `DUMP_BYTECODE=7`、ASan＋UBSan 與 short opcodes 擷取；是真正的指令序列，只是為了閱讀省略 source annotations 與外層 `<eval>` 輸出。第 4.3 節另說明這次製作文件時發現的 diagnostic-build 問題。

---

[第 4 章概覽](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW) · [下一節](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope-zh-TW)
