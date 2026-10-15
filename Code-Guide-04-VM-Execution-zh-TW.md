# 4.4 VM 內部執行流程

[第 4 章概覽](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-VM-Execution)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## 從 function call 進入，不是孤立的 opcode runner

[JS_CallInternal](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/vm.c#L2431) 是共通 call entry。它 polling interrupts、檢查 target 是否為 object，再決定如何呼叫。一般 bytecode function 進入 instruction loop；其他 callable classes 透過 class call hook 分流：native C function 到 `c-function.c`，bound function 到 `function.c`，generator／async cases 則有自己的 state 路徑。

Caller 的 context 不一定就是函式的 realm。Bytecode function 會選擇 `ctx = b->realm`，這也是不能把兩個 realms 的 intrinsics 當成可互換的原因。

## 建立一次呼叫的 activation frame

**Activation** 是函式的一次執行。普通 bytecode 路徑建立 `JSStackFrame`，連到 `rt->current_stack_frame`，檢查 C-stack budget 並準備儲存空間。概念 layout 如下：

```text
local_buf
  [需要時才複製的 argument slots]
  [local variable slots]
stack_buf
  [operand stack capacity：b->stack_size 個 values]
  [本 frame 內 captured slots 的 references]
```

`arg_buf` 也可能直接參考既有的 argument buffer；缺少的 arguments 可能需要補 `undefined`，public `JS_Call` 則透過 call flags 要求 copied arguments。不要假設每次呼叫都複製所有 arguments，也不要把 `stack_size` 當成包含 arguments 與 locals 的總數。

`sf->arg_buf` 與 `sf->var_buf` 指出 stored bindings，`sf->var_refs` 追蹤被 child closures 捕捉的 slots 所需 cells；區域變數 `var_refs` 則是另一個陣列，放目前函式從外層環境收到的 references。

一般 local 起初是 `JS_UNDEFINED`，接著 emitted lexical-initialization instructions 在需要的位置建立 temporal-dead-zone state。`sp` 初始指向 `stack_buf`，`pc` 初始指向 `b->byte_code_buf`。

## 把 pc 與 sp 看成移動中的 cursor

Dispatch 以 `*pc++` 消耗 opcode，handler 接著讀 operands，適當前進 `pc`。`sp` 通常指向 live operands 頂端的下一格，所以 `sp[-1]` 是 top value，`sp[-2]` 是它下面那個值。

以 `addOne(41)` 追第 4.3 節的四個真實 instructions：

1. `get_arg0` 把 argument slot 0 duplicate 到 `*sp++`。Slot 仍由 frame 擁有；有需要時，operand 取得自己的一份 reference。
2. `push_1` 建立 immediate integer，增加 `sp`。
3. `add` 讀 `sp[-2]` 與 `sp[-1]`，把結果寫回較低的 slot，減少 `sp`，只留一個結果。
4. `return` 以 `*--sp` 取得 `ret_val`，進入共用 completion path。結果移交給 caller，不再當成剩餘 operand 一起釋放。

Immediate integers 不需要 reference counting；strings 與 objects 的相同 stack 操作，還要遵守 ownership。只減少 `sp`，卻沒有釋放或移交移除的值，可能造成 leak；沒有 duplicate 就釋放仍被別處使用的 value，可能造成 use-after-free。

## 加法展示 fast path 與 slow path

`OP_add` 依序處理數種情況：

- 兩個 tagged integers：使用較寬的整數中介值相加，能保留 tagged integer 就保留，必要時產生 floating-point JS Number。
- 相容的 floating-point／integer operands：執行 floating-point addition。
- 兩個 strings：透過 string owner 串接。
- 其他組合：保存目前 bytecode position，呼叫處理完整 conversions 與 errors 的 `js_add_slow`。

Slow 指一般語意路徑，不代表錯誤。有 `Symbol.toPrimitive` 的 object，能在 conversion 期間執行任意 JavaScript；Number 與 BigInt 混用可能 throw，而不是自動轉型。因此 helper call 前後，都需要正確的 frame state、exception propagation 與 value lifetimes。

這也說明效能修改為什麼要看 workload：消除 helper call 可能增加 code size；numeric fast path 也無法單獨解釋 callback-heavy case 的成本。

## Dispatch 是 C 的實作選擇

Switch 配置把 `CASE(OP_add)` 展開成 C `case`，`BREAK` 離開 switch，讓 loop 取下一個 instruction。Computed-goto 配置把 `CASE` 展開成 label，`BREAK` 透過 label table 直接進入下一個 instruction；兩者共用 handler source。

請先讀 `JS_CallInternal` 內的巨集定義；把 `BREAK` 當一般 C keyword，在其中一種配置會得到錯誤的 control-flow 模型。RegExp 有另一個獨立 VM 與 dispatch macros。

內部的 `tail_call`、`tail_call_method` opcodes，不代表這個 build 有 C `musttail` dispatch，或實作了全部 ECMAScript Proper Tail Calls；它們是不同的設計問題。

## Calls、exceptions 與 reentry

Call instructions 從 operand stack 辨認 callee、receiver、arguments 與 call mode。遇到 stack trace 或 nested execution 需要的位置，VM 先在 `sf->cur_pc` 記錄 return position。Compiler 決定 operand arrangement，call handler 則必須在成功與失敗時正確消耗它。

到了 `exception` label，VM 可以加入帶 source coordinates 的 backtrace，unwind operands，辨認內部 catch markers。找到 catch 時，把 pending thrown value 移到 operand stack，再跳進對應 handler。Host 的 uncatchable cancellation 則繞過普通 JS catch。Finally／unwind 行為與 compiler 產生的指令協調，不是由 C 本身的 exception 機制完成。

普通 completion 會先關閉 live captured slots，再釋放剩餘 owned values，恢復 previous frame 並回傳結果。Generator／async suspension 則保存可 resume 的狀態與 `pc`／`sp`；其 cleanup 與生命週期不同於一般使用 C stack 的路徑。

## Debugger 檢查順序

暫停在一個 instruction 時，先辨認：

1. `b->byte_code_buf` 與 `pc`：dispatch 是否已消耗這個 opcode？
2. Operand width 與下一個有效 instruction boundary。
3. `stack_buf`、`sp`，以及 `sp` 以下的 live values。
4. `arg_buf`／`var_buf`／`var_refs`：目前在存取 argument、local，還是 captured binding？
5. `ctx` 與 `b->realm`：哪個環境提供 intrinsics 與 globals？
6. Handler 前後，以及各種 exits 的 ownership，包括 exceptions。

Compiler 與 execution 的分層也能協助定位錯誤：slot index 不對，先看 binding resolution；讀取正確 slot 但 stack mutation 不對，先看 handler。即使 emitted sequence 正確，也可能暴露 helper 的 coercion 或 cleanup 問題。

---

[上一節](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details-zh-TW) · [第 4 章概覽](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW)
