# 4.1 Compiler passes and emitted code

[Chapter 4 overview](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-Passes-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## Start with the distinction between reading and running

When you enter `addOne(41)`, the parser does not execute the addition. It produces a description of what must happen later. The VM runs that description when the function is called. Keep three representations separate:

| Representation | Lifetime and purpose |
| --- | --- |
| `JSParseState` | Current source position, current token, and the function being parsed. |
| `JSFunctionDef` | Mutable compiler state: declarations, scopes, instructions, labels, constants, and nested functions. |
| `JSFunctionBytecode` plus function object | Final executable instructions and metadata, with a callable object carrying captured references. |

Source landmarks: [src/quickjs/internal/parse-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/parse-state.h), [src/quickjs/compiler/compiler-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/compiler-state.h), [src/quickjs/internal/function.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/function.h).

## 1. Set up evaluation

Follow [JS_EvalInternal2](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/eval.c#L78). It initializes parse state, chooses script/module/direct-eval rules, creates a top-level `JSFunctionDef`, establishes a body scope, parses, and calls `js_create_function`. `JS_EVAL_FLAG_COMPILE_ONLY` returns the compiled representation without running the body. `JS_EvalFunction` later turns it into an executable closure or follows the module linking/evaluation path.

The top-level script itself is compiled as an internal evaluation function. This is why a dump of a program containing `addOne` usually shows both `addOne` and `<eval>`: one implements the declared function; the other installs it and executes top-level statements.

## 2. Read tokens and recognize syntax

[next_token](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/lexer.c#L510) advances the current token. A token combines a kind with data such as an identifier atom or literal value. The parser asks what token is current, consumes it, and dispatches to routines for statements and expressions.

[js_parse_expr_binary](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/parser.c#L4187) handles binary operators by precedence levels. For `a + b * c`, the multiplication must be emitted so its result is available to addition. Parentheses and recursive calls control grouping; assignment, conditional expressions, and short-circuit operators have additional parsing/lowering paths. This is not simply a scan that emits operators in the order they appear in the text.

The parser emits initial instructions through helpers such as `emit_op`, `emit_atom`, `emit_label`, and `emit_goto`. `emit_op` can also choose strict variants for class code. Byte buffers are `DynBuf`s: writes can record a sticky allocation error rather than return a separate error from every emission. Follow the enclosing error checks and cleanup when reasoning about failure.

## 3. Preserve information that cannot be decided yet

Suppose the source is:

```js
function addOne(x) {
    return x + 1;
}
addOne(41);
```

An excerpt from the **actual pass-1 dump** for `addOne` is shown below. Source-position markers are omitted here and in the next excerpt:

```text
enter_scope 1
scope_get_var x,1
push_i32 1
add
return
```

`scope_get_var x,1` says “read the name x starting at compiler scope 1.” It is not yet a final VM instruction saying which argument or local slot to read. A later declaration or a captured outer binding can affect resolution, so the compiler keeps names and scope IDs until it has enough information.

The function's `vars`, `args`, `scopes`, and `closure_var` arrays describe bindings. Its `label_slots` describe unresolved branch destinations. Its `cpool` holds constants, including compiled nested functions. Chapter 4.2 explains the binding records in detail.

## 4. Resolve bindings, then labels and compact forms

Read [js_create_function](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/backend.c#L3597) in this order:

1. Prepare declaration/parameter bookkeeping and rebuild scope links.
2. Arrange bindings that direct `eval` may access, and global/module bindings where needed.
3. Recursively compile child functions. A child can mark a parent's variable as captured, so child compilation matters to the parent's final metadata.
4. Run `resolve_variables` to replace name/scope operations with argument, local, closure, global, or dynamic-lookup operations. It also expands scope entry/exit work and performs some optimizations.
5. Run `resolve_labels` to perform further peephole optimization, resolve destinations, choose compact encodings, and construct source-position information.
6. Run stack analysis and allocate the final `JSFunctionBytecode` storage, transferring owned constants, names, and debug information.

The actual pass-2 excerpt for `addOne` is:

```text
get_arg 0: x
push_i32 1
add
return
```

The final sequence is:

```text
get_arg0 0: x
push_1 1
add
return
```

The compact forms encode the small argument index or constant in the opcode itself. Removing compiler-only markers and shortening instructions changes byte offsets, so label resolution must use the new layout rather than old source-buffer positions.

For `if (!x) return 1`, pass 1 contains `lnot` followed by `if_false`. Binding resolution folds the pair to `if_true`; the final stream can use `if_true8`. The value is still tested with JavaScript truthiness. This local transformation does not permit skipping side effects or moving a lookup across a call.

## 5. Check stack use over control flow

[compute_stack_size](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/stack-analysis.c#L87) explores reachable instruction positions using a worklist. For each position it records operand depth and active catch state. It checks underflow, incompatible depths/catch states at joins, instruction bounds, and the configured stack-size limit. Call instructions need operand-dependent argument counts; conditional branches have more than one successor.

The result is the function's maximum operand-stack depth, not its total C stack usage and not a proof that arbitrary external bytecode is safe. `addOne` needs depth 2. The VM also needs argument, local, and variable-reference storage.

**Source-reading note:** an earlier comment called the exploration “breadth-first”; it has now been corrected. The implementation uses a LIFO worklist, popping `pc_stack[--pc_stack_len]`. Follow the actual push/pop behavior when tracing visitation order. This wording issue does not itself show an incorrect computed depth.

## Reproduce a dump

In a separate development checkout, enable `DUMP_BYTECODE` in `src/quickjs/internal/base.h`. It is a bit mask: `1` final instructions, `2` pass 2, `4` pass 1, `16` hexadecimal bytes, `32` position-table details, and `64` stack analysis. Use `7` for the three compilation stages. Rebuild all affected engine TUs consistently: dumping adds a name field to `JSOpCode`, so a newly compiled dumper cannot use an old incompatible opcode table. Then run the small source file; ordinary `qjs` has no dedicated runtime switch for enabling this code.

The excerpts here were captured from the pinned source with `DUMP_BYTECODE=7`, ASan+UBSan, and short opcodes enabled. They are real instruction sequences; source annotations and surrounding `<eval>` output are intentionally omitted for readability. See Chapter 4.3 for diagnostic-build limitations found during this walkthrough.

---

[Chapter 4 overview](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM) · [Next detail](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope)
