# 4.4 Inside the virtual machine

[Chapter 4 overview](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-VM-Execution-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## Enter through a call, not through a standalone opcode runner

[JS_CallInternal](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/vm.c#L2431) handles the common call entry. It polls interrupts, checks whether the target is an object, and decides how to invoke it. Ordinary bytecode functions enter the instruction loop. Other callable classes dispatch through their class call hook: native C functions go to `c-function.c`, bound functions to `function.c`, and generator/async cases have their own state paths.

The caller's context is not necessarily the function's realm. For a bytecode function, execution selects `ctx = b->realm`; this is one reason two realms' intrinsics must not be treated as interchangeable.

## Build one activation frame

An **activation** is one running invocation of a function. The ordinary bytecode path creates a `JSStackFrame` linked through `rt->current_stack_frame`, checks the C-stack budget, and prepares storage. The conceptual layout is:

```text
local_buf
  [copied argument slots, if needed]
  [local variable slots]
stack_buf
  [operand stack capacity: b->stack_size values]
  [references for captured slots in this frame]
```

`arg_buf` may instead refer to an existing argument buffer. Missing arguments can require padding with `undefined`; public `JS_Call` requests copied arguments through its call flags. Do not assume every call copies every argument, or that `stack_size` includes arguments and locals.

`sf->arg_buf` and `sf->var_buf` identify stored bindings. `sf->var_refs` tracks cells for slots captured by child closures. The local `var_refs` variable is a different array: references the running function receives from its enclosing environment.

Ordinary locals start as `JS_UNDEFINED`; emitted lexical-initialization instructions establish temporal-dead-zone state where required. `sp` starts at `stack_buf`, and `pc` starts at `b->byte_code_buf`.

## Read pc and sp as moving cursors

Dispatch consumes an opcode with `*pc++`. A handler then reads its operands and advances `pc` appropriately. `sp` normally points one past the top live operand, so `sp[-1]` is the top value and `sp[-2]` is the value beneath it.

For `addOne(41)`, follow the four real instructions from Chapter 4.3:

1. `get_arg0` duplicates argument slot 0 into `*sp++`. The slot remains owned by its frame while the operand acquires its own reference where needed.
2. `push_1` constructs an immediate integer and increments `sp`.
3. `add` reads `sp[-2]` and `sp[-1]`, stores the result in the lower slot, and decrements `sp` to leave one result.
4. `return` takes `*--sp` as `ret_val` and enters the common completion path. The result is transferred to the caller, not freed as another remaining operand.

For immediate integers reference counting is not needed. For strings and objects, the same stack transformations must also obey ownership rules. Blindly decrementing `sp` without releasing or transferring the removed value can leak it; releasing a value retained elsewhere without duplicating it can cause use-after-free.

## Addition illustrates fast and slow paths

The `OP_add` handler checks several cases:

- Two tagged integers: add using a wider integer intermediate, preserving a tagged integer when possible and using a floating-point JS Number when necessary.
- Compatible floating-point/integer operands: produce floating-point addition.
- Two strings: concatenate through the string owner.
- Other combinations: save the current bytecode position and call `js_add_slow`, which handles the required conversions and errors.

“Slow” means the general semantic path, not an error. An object with `Symbol.toPrimitive` may execute arbitrary JavaScript during conversion. Mixing Number and BigInt can throw rather than silently convert. The handler therefore needs correct frame state, exception propagation, and value lifetimes around helper calls.

This is also why a performance change must consider workloads: eliminating a helper call can increase code size, and a numeric fast path does not explain the cost of a callback-heavy case.

## Dispatch is a C implementation choice

In the switch configuration, `CASE(OP_add)` becomes a C `case`, and `BREAK` leaves that switch so the loop fetches another instruction. In computed-goto configuration, `CASE` becomes a label and `BREAK` dispatches directly through a label table. Both forms share handler source.

Read these macro definitions inside `JS_CallInternal`; reading `BREAK` as an ordinary C keyword gives the wrong control-flow model in one configuration. RegExp has a separate VM and separate dispatch macros.

Internal opcodes named `tail_call` and `tail_call_method` do not mean that this build implements a C `musttail` dispatch or all ECMAScript Proper Tail Calls. They are distinct design questions.

## Calls, exceptions, and reentry

Call instructions identify the callee, receiver, arguments, and appropriate call mode from the operand stack. The VM records a return position in `sf->cur_pc` before operations where stack traces or nested execution need it. The bytecode compiler chooses the operand arrangement; a call handler must consume exactly that arrangement on success and failure.

At the `exception` label, the VM can add source-aware backtrace information, unwind operands, and recognize internal catch markers. A matching catch transfers the pending thrown value onto the operand stack and jumps to its handler. An uncatchable host cancellation bypasses ordinary JS catch handling. Finally/unwind logic is coordinated with compiler-emitted instructions; it is not implemented by C's own exception mechanism.

At ordinary completion, live captured slots are closed before their frame storage disappears, remaining owned values are released, the previous frame is restored, and the result returns. Generator/async suspension instead preserves resumable state and saved `pc`/`sp`; its cleanup/lifetime differs from the ordinary C-stack-backed path.

## A debugger checklist

At a paused instruction, identify:

1. `b->byte_code_buf` and `pc`: has dispatch already consumed this opcode?
2. The instruction's operand width and the next valid instruction boundary.
3. `stack_buf`, `sp`, and the live values below `sp`.
4. `arg_buf` / `var_buf` / `var_refs`: is this an argument, local, or captured binding?
5. `ctx` and `b->realm`: which environment supplies intrinsics and globals?
6. Ownership before the handler and after each possible exit, including exceptions.

The division between compilation and execution is useful when debugging: an unexpected slot index points toward binding resolution; a correct slot read with a wrong stack mutation points toward the handler. A correct emitted sequence can still expose a helper's coercion or cleanup defect.

---

[Previous detail](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details) · [Chapter 4 overview](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM)
