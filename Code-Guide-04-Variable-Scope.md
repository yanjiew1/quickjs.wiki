# 4.2 Variable scope, bindings, and closures

[Chapter 4 overview](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## A name, a binding, and a value are different

In `let count = 0`, `count` is a name, the declaration creates a **binding**, and `0` is its initial value. A scope determines which binding a name refers to at a particular source location. A closure retains access to a binding, so later writes can be observed; it does not merely copy the value present when the function was created.

There are two jobs to understand: the compiler resolves names into storage/lookup operations, and the runtime keeps the selected bindings alive with the right initialization and mutation rules. It does not construct a generic scope-object chain for every ordinary local-variable read.

## Compiler scope records

Read [src/quickjs/compiler/compiler-state.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/compiler-state.h) next to [push_scope](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/parser.c#L423):

| Record / field | Meaning |
| --- | --- |
| `JSVarScope.parent` | Index of an enclosing scope within this function's scope table. |
| `JSVarScope.first` | Start of a variable-link chain visible from that scope. |
| `JSVarDef.var_name` | Atom identifying the declared name. |
| `JSVarDef.scope_level` | The declaration's scope-table index; not simply its brace nesting depth. |
| `JSVarDef.scope_next` | Link between variable records, rebuilt before binding resolution. |
| `is_lexical`, `is_const`, `is_captured`, `var_kind` | Binding rules and storage/capture requirements. |
| `JSFunctionDef.parent_scope_level` | Enclosing source scope where a nested function was created. |

Scope 0 is the function's var/argument bookkeeping scope. `ARG_SCOPE_INDEX` is 1 for the special parameter-expression scope where that machinery is needed. Other scope IDs are allocated as parsing proceeds; they are not a universal numbering system for ECMAScript environment types. Each function has its own table.

`push_scope` records a parent and emits `enter_scope`. `pop_scope` emits `leave_scope` and restores the enclosing parse scope. `close_scopes` emits exit operations needed for control-flow exits. These are compiler operations: a C parser call to `pop_scope` does not itself run JavaScript cleanup.

## Example: shadowing chooses a different slot

```js
function shadow(x) {
    let answer;
    { let x = 20; answer = x; }
    return [answer, x];
}
shadow(1); // [20, 1]
```

The inner `x` and argument `x` have the same name atom but different binding records. The inner read resolves to a local slot; the final read resolves to the argument slot. Scope links prevent the name match from accidentally selecting the wrong declaration.

[resolve_scope_var](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/compiler/backend.c#L537) begins with visible local scopes, considers applicable function arguments/vars and special bindings, then follows enclosing functions starting at each saved `parent_scope_level`. It also handles dynamic environments and global/module cases. The resulting instruction family tells you the access path:

| Instruction family | Runtime storage / behavior |
| --- | --- |
| `get_arg`, `put_arg`, compact variants | Indexed argument slots. |
| `get_loc`, `put_loc`, `set_loc` | Indexed local slots. `put` consumes the stack value; `set` retains an expression result. |
| `get_var_ref`, `put_var_ref` and checked forms | Shared binding cells through captured variable references. |
| Global/reference/`with` families | Global environment rules or dynamic object-backed lookup. |

An optimized local read therefore need not hash the variable name or walk all enclosing scopes on every execution.

## Initialization: let/const are not just undefined slots

The VM initially sets ordinary local storage to `JS_UNDEFINED`. Binding resolution expands lexical scope entry into operations such as `set_loc_uninitialized` where required. The internal `JS_UNINITIALIZED` sentinel distinguishes “not initialized yet” from the ordinary JS value `undefined`.

Checked reads such as `get_loc_check` and `get_var_ref_check` raise a ReferenceError when they encounter that sentinel. This is the **temporal dead zone**: an inner lexical declaration shadows an outer name even before its initializer runs. `const` adds restrictions on later writes; initialization and ordinary assignment are different operations. Do not assume every lexical read uses a checked opcode: compilation can choose a more direct form when justified.

```js
function beforeInit() {
    try { return value; }
    catch (e) { return e instanceof ReferenceError; }
    let value = 1;
}
beforeInit(); // true
```

The declaration is still visible to compilation even though the initializer is unreachable in this example. Replacing `JS_UNINITIALIZED` with JS `undefined` would erase an observable language distinction.

## Closures retain cells, not the whole C stack

```js
function makeCounter(start) {
    let count = start;
    return function next() { return ++count; };
}
const counter = makeCounter(0);
[counter(), counter()]; // [1, 2]
```

The child function's compiler metadata says it captures `count` from a parent local. `JSClosureVar.closure_type` distinguishes a parent's local, argument, existing closure reference, and global/module cases. A closure object holds an array of `JSVarRef *` cells; several closures over the same live binding reuse the cell.

The implementation is in the VM: [get_var_ref](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/vm.c#L1950) initially points a cell's `pvalue` at an argument/local slot. On ordinary frame exit, [close_var_refs](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/vm.c#L2395) detaches live captured references: `close_var_ref` preserves the current value in the cell and redirects `pvalue` to that owned storage. The cell can then outlive the original stack frame. “Detached” here concerns a variable reference, not ArrayBuffer detachment.

In the actual dump, `makeCounter` has `var_ref_count: 1`, while its child `next` has one **closure variable** and `var_ref_count: 0`. These counts describe different arrays: cells for this frame's own captured slots versus references this function receives from outside.

## Leaving a block and entering another iteration

```js
const readers = [];
for (let i = 0; i < 3; i++) readers.push(() => i);
readers.map(f => f()); // [0, 1, 2]
```

Captured lexical bindings may need closing before the surrounding function returns. The backend emits `close_loc` for relevant scope exits; the VM's `close_lexical_var` detaches the old cell and clears the frame's cell entry. A later binding instance can then acquire a new cell even if compiler storage slots are reused. Loop lowering places the required transitions for per-iteration semantics. Simply making all callbacks point at one changing `i` would incorrectly produce the final loop value repeatedly.

## Globals, modules, eval, and with

Script global `var` and global lexical declarations use different parts of the global environment. [src/quickjs/global-environment.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/global-environment.c) implements shared rules; `ctx->global_obj` and `ctx->global_var_obj` participate in representing them. This example must be evaluated as a script, not a module:

```js
var guideObjectBinding = 1;
let guideLexicalBinding = 2;
[globalThis.guideObjectBinding,
 'guideLexicalBinding' in globalThis,
 guideLexicalBinding]; // [1, false, 2]
```

Module declarations/imports have module-owned binding relationships and live imports; they are not simply additional properties on the script global object.

Direct `eval` can access surrounding bindings. `add_eval_variables` arranges capture metadata and, where needed, dynamic environment objects; direct-eval compilation imports the caller's available bindings with `add_closure_variables`. `with` performs object-backed lookup, including `Symbol.unscopables`, so compilation must preserve tests rather than bind every identifier to a fixed ordinary slot. Strict code disallows `with`.

Default parameter expressions can require a separate environment from the body: a closure created while evaluating a parameter must not accidentally see a body-only `var`. The special argument scope, `ARG_SCOPE_END`, parameter-copy records, and `has_parameter_expressions` paths address that separation. Catch parameters and class/private-name contexts add further scope rules; do not reduce all declarations to “one name, one function-wide slot.”

**Source-reading note:** the earlier `JSClosureVar.var_idx` comment referred to the removed `is_local` field. It now points to `closure_type`. Interpret the index through the current `closure_type` enum and the VM's closure-construction switch.

---

[Previous detail](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-Passes) · [Chapter 4 overview](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM) · [Next detail](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details)
