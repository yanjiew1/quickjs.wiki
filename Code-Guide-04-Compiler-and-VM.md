# 4. From JavaScript text to execution

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## The compiler and VM solve different problems

The compiler translates JavaScript source into instructions. The VM executes those instructions. There is no need to understand all opcodes before following one expression.

Use this small program as a reading example:

```js
function addOne(x) {
    return x + 1;
}
addOne(41);
```

Its result is `42`. Conceptually, the function loads its argument, pushes `1`, adds the operands, and returns. This is an explanatory instruction sequence, **not a promise of exact emitted opcode names or bytes**: optimizations and compact opcodes can change the final encoding.

```mermaid
flowchart LR
    T[Source text] --> L[Lexer: tokens]
    L --> P[Parser: syntax and initial instructions]
    P --> B[Backend: bindings, labels, optimization]
    B --> S[Stack analysis and function bytecode]
    S --> V[VM: execute instructions]
```

## Detailed walkthroughs

Continue with these four linked sections. They use actual compiler dumps and explain scope handling before following individual VM instructions.

- [4.1 Compiler passes and emitted code](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-Passes)
- [4.2 Variable scope, bindings, and closures](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope)
- [4.3 Reading bytecode and its metadata](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details)
- [4.4 Inside the virtual machine](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-VM-Execution)

## Read these files in order

1. [JS_Eval](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/eval.c#L308) is a public entry. Follow the internal evaluation setup, parse, function creation, and compile-only/execution decision.
2. [src/quickjs/compiler/lexer.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/lexer.c) recognizes tokens such as identifiers, numbers, strings, and punctuation. The shared [src/quickjs/internal/parse-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/parse-state.h) and [src/quickjs/parse-state.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/parse-state.c) support both JavaScript and JSON parsing.
3. [js_parse_program](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/parser.c#L7915) handles grammar, scopes, declarations, expressions, and statements. It emits bytecode while parsing rather than first constructing a complete standalone AST (abstract syntax tree).
4. [js_create_function](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/backend.c#L3597) finishes function compilation: resolves bindings, compiles nested functions, rewrites temporary instructions, resolves jumps, and builds runtime bytecode.
5. [compute_stack_size](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/stack-analysis.c#L87) analyzes stack use over control flow so a function's operand storage can be sized.
6. [JS_CallInternal](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/vm.c#L2431) executes calls and bytecode.

`JSFunctionDef` in [src/quickjs/compiler/compiler-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/compiler-state.h) is mutable compilation state. `JSFunctionBytecode` in [src/quickjs/internal/function.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/function.h) is the compiled function representation. A callable function object refers to that bytecode plus the captured environment. These three objects serve different lifetimes; they are not interchangeable.

## What a stack-based VM does

An **operand stack** temporarily holds values used by instructions. A simplified addition pops two operands and pushes a result. Locals and arguments have indexed storage too. The VM tracks a program counter `pc` and a stack pointer `sp`; it also creates a `JSStackFrame` so nested calls, exceptions, and debugging can find the current activation.

For addition, inspect fast cases for ordinary numbers, then follow slow cases for strings, BigInts, and object conversion. JavaScript's `+` is not just a C `+`: object conversion can execute JavaScript and throw. Helpers in `value/conversion.c`, `number.c`, `bigint.c`, and `string.c` provide the shared rules.

**Closures** are functions that retain access to surrounding bindings after the outer call returns. `JSVarRef` connects captured variables to a live stack slot or detached storage. Read `function.c` with the VM's frame-close paths to understand that transition.

## How to read opcode definitions and dispatch

[src/quickjs/opcode-defs.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/opcode-defs.h) is repeatedly included with different meanings for `DEF`. One use produces instruction identifiers; others produce metadata and dispatch entries. This C preprocessor technique keeps several generated views consistent. Read the `DEF` macro immediately before each include.

For a concrete row, `DEF(push_i32, 5, 0, 1, i32)` describes an instruction named `push_i32`, occupying five bytes, popping no values and pushing one, with an `i32` operand format. The five bytes include the opcode and its four-byte signed operand. This is how the same definition can inform instruction decoding and stack analysis.

The VM has switch and computed-goto dispatch forms. In the computed-goto form, `BREAK` advances to the next instruction through a table of labels; it is not an ordinary C `break`. Read `SWITCH`, `CASE`, and `BREAK` inside `JS_CallInternal` before stepping through handlers. This documented `main` snapshot does **not** contain a `musttail`/`preserve_none` dispatch implementation.

The backend also folds logical negation followed by a conditional jump by inverting the branch. It must retain correct label accounting and source locations. An optimization can remove an instruction while still requiring the same observable conversions and control flow.

## Follow an assignment carefully

For `obj[key()] = rhs()`, key evaluation and the established reference precede the right-hand expression. For compound assignments, fetching the old value is another observable step. The parser/backend decide what reference information survives; the VM performs later reads/writes against that reference. Do not fix order by simply delaying all lookup until the final write: getters, proxies, global environments, and abrupt completions can distinguish the two.

A useful debugging strategy is to ask separately: **was the correct instruction sequence emitted, and did the VM execute it correctly?** [src/quickjs/compiler/bytecode-dump.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/bytecode-dump.c) and [src/quickjs/bytecode-format.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/bytecode-format.c) help inspect instructions and source locations. Debug dump controls are compile-time options in this codebase; do not assume an arbitrary `qjs --dump-bytecode` flag exists.

## Reading exercise

Set a debugger breakpoint at `JS_Eval`, then `js_create_function`, then `JS_CallInternal`. Follow the example above and locate the addition handler. Next substitute a string or an object with `Symbol.toPrimitive` for the argument. Watch where the fast numeric path stops being sufficient.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-03-Objects-and-Properties) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-05-Modules-and-Bytecode)
