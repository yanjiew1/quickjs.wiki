# 4. 從 JavaScript 文字到執行

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## Compiler 與 VM 解決不同問題

Compiler 把 JavaScript 文字轉成指令，VM 再執行那些指令。追一個小運算式，不必先讀懂所有 opcodes。

先用這段程式作為閱讀範例：

```js
function addOne(x) {
    return x + 1;
}
addOne(41);
```

結果是 `42`。概念上，函式先載入 argument、推入 `1`、把兩者相加，再回傳。這是用來理解的指令順序，**不是對實際 opcode 名稱或 bytes 的保證**；優化與 compact opcodes 都可能改變最後編碼。

```mermaid
flowchart LR
    T[原始碼文字] --> L[Lexer：tokens]
    L --> P[Parser：語法與初步指令]
    P --> B[Backend：bindings、labels、優化]
    B --> S[Stack analysis 與 function bytecode]
    S --> V[VM：執行指令]
```

## 詳細導讀

接著可閱讀以下四節，以實際 compiler dumps 說明 scope 如何處理，再逐步追 VM instructions。

- [4.1 Compiler passes 與指令產生](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-Passes-zh-TW)
- [4.2 變數 scope、binding 與 closure](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope-zh-TW)
- [4.3 讀懂 bytecode 與 metadata](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details-zh-TW)
- [4.4 VM 內部執行流程](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-VM-Execution-zh-TW)

## 建議依這個順序讀

1. [JS_Eval](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/eval.c#L308) 是 public entry。追內部的 evaluation setup、parse、建立 function，以及 compile-only／直接執行的分流。
2. [src/quickjs/compiler/lexer.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/lexer.c) 辨認 identifier、number、string、標點等 tokens。[src/quickjs/internal/parse-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/parse-state.h) 與 [src/quickjs/parse-state.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/parse-state.c) 是 JavaScript 與 JSON parser 共用的支援。
3. [js_parse_program](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/parser.c#L7915) 處理文法、scope、declaration、expression 與 statement。它在 parsing 時直接產生 bytecode，不是先建立一棵完整、獨立的 AST（抽象語法樹）。
4. [js_create_function](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/backend.c#L3597) 完成 function compilation：解析 bindings、編譯 nested functions、改寫暫時指令、解析 jumps，並建立 runtime bytecode。
5. [compute_stack_size](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/stack-analysis.c#L87) 沿 control flow 分析 stack 用量，讓函式可以配置足夠的 operand storage。
6. [JS_CallInternal](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/vm.c#L2431) 執行函式呼叫與 bytecode。

[src/quickjs/compiler/compiler-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/compiler-state.h) 的 `JSFunctionDef` 是可變的 compilation state；[src/quickjs/internal/function.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/function.h) 的 `JSFunctionBytecode` 是編譯後的函式表示法；真正能呼叫的 function object，則參考 bytecode 與捕捉到的環境。它們的用途與生命週期不同，不能混為一談。

## Stack-based VM 在做什麼

**Operand stack** 暫存指令使用的值。簡化的 addition 會取出兩個 operands，再放入結果。Arguments 與 local variables 也有按 index 存取的空間。VM 追蹤 program counter `pc` 與 stack pointer `sp`，並建立 `JSStackFrame`，讓 nested calls、exceptions 與除錯功能找到當前執行狀態。

讀加法時，先看普通 number 的 fast cases，再追 string、BigInt 與 object conversion 的 slow cases。JavaScript 的 `+` 不只是 C 的 `+`：object conversion 能執行 JavaScript，也能 throw。`value/conversion.c`、`number.c`、`bigint.c` 與 `string.c` 提供其中共用的規則。

**Closure** 是在外層呼叫結束後，仍能存取外層 binding 的函式。`JSVarRef` 讓 captured variable 參考活著的 stack slot，或已分離的儲存空間。搭配 `function.c` 與 VM 的 frame-close 路徑，能看懂這個轉換。

## Opcode definitions 與 dispatch 怎麼讀

[src/quickjs/opcode-defs.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/opcode-defs.h) 會在不同 `DEF` 定義下被重複 include。有時用來產生 instruction identifiers，有時產生 metadata 或 dispatch entries。這種 C preprocessor 寫法讓多種衍生資料保持一致；每次都要先看 include 前的 `DEF`。

例如 `DEF(push_i32, 5, 0, 1, i32)` 這一列，表示 instruction 名為 `push_i32`，占五個 bytes，不 pop value、push 一個 value，operand format 是 `i32`。五個 bytes 包含 opcode 與四個 bytes 的 signed operand。這樣，同一份定義就能同時提供 instruction decoding 與 stack analysis 所需資訊。

VM 保留 switch 與 computed-goto 兩種 dispatch。Computed-goto 版本的 `BREAK` 會透過 label table 進入下一個 instruction，不是一般 C `break`。先讀 `JS_CallInternal` 裡的 `SWITCH`、`CASE` 與 `BREAK`，再讀 handler。本導讀記錄的 `main` snapshot **沒有** `musttail`／`preserve_none` dispatch 實作。

Backend 也會把 logical negation 接 conditional jump 的情況，轉成相反方向的 branch；但 label accounting 與 source locations 仍要正確。移除一個 instruction，不代表可以改變可觀察的 conversion 或 control flow。

## Assignment 要分步看

`obj[key()] = rhs()` 會先計算 key 並建立 reference，再處理右邊；compound assignment 還有讀取舊值的可觀察步驟。Parser/backend 決定保留哪些 reference information，VM 再依這份 reference 執行讀寫。不能為了修順序，就把所有 lookup 延到最後一次 write：getter、Proxy、global environment 與 abrupt completion 都可能看出差異。

實用的除錯切法是分別問：**產生的 instruction sequence 是否正確？VM 是否正確執行它？** [src/quickjs/compiler/bytecode-dump.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/bytecode-dump.c) 與 [src/quickjs/bytecode-format.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/bytecode-format.c) 可協助查看指令與 source locations。這裡的 debug dump controls 是 compile-time options，不要假設有任意的 `qjs --dump-bytecode` 選項。

## 閱讀練習

在 debugger 對 `JS_Eval`、`js_create_function` 與 `JS_CallInternal` 設 breakpoint，追前面的程式並找到 addition handler。再把 argument 改成 string，或有 `Symbol.toPrimitive` 的 object，觀察哪一步開始不能只靠 numeric fast path。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-03-Objects-and-Properties-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-05-Modules-and-Bytecode-zh-TW)
