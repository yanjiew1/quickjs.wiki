# 5. Modules and serialized bytecode

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-05-Modules-and-Bytecode-zh-TW)

Source baseline: [`main` @ 64bf879f](https://github.com/yanjiew1/quickjs/tree/64bf879f422f6a0355a22751d22fe60f13b3f660) · 2026-10-15

## A module is more than a source file

A JavaScript module records imports, exports, local bindings, dependencies, and evaluation state. Importing it is not just reading text and immediately executing it. Separate these stages: parsing module syntax, resolving/loading dependencies, linking bindings, and evaluating bodies.

For example:

```js
// counter.js
export let count = 0;
export function increment() { count++; }
```

```js
// main.js
import { count, increment } from './counter.js';
increment();
// count observes the exported binding's updated value.
```

An import is a **live binding**, not a one-time copy. The engine must preserve the binding relationship, including through dependency cycles.

## Follow ownership across the layers

| Layer | Source | Responsibility |
| --- | --- | --- |
| Syntax | [src/quickjs/compiler/parser.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/compiler/parser.c) | Recognize import/export declarations and create compilation records. |
| Module records and linking | [src/quickjs/module.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/module.c) and [src/quickjs/internal/module.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/internal/module.h) | Names, exports, namespace objects, loader hooks, dependencies, and binding connections. |
| Evaluation | [src/quickjs/module-evaluation.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/module-evaluation.c) | Traverse dependencies, execute bodies, and track asynchronous evaluation. |
| Host loading | [src/quickjs-libc/module-loader.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs-libc/module-loader.c) | Obtain modules from the host environment, including file/native/JSON loading paths. |

The engine handles JavaScript module semantics. The host decides where module content comes from. Public hooks such as `JS_SetModuleLoaderFunc`, `JS_SetModuleLoaderFunc2`, and `JS_SetModuleNormalizeFunc2` let an embedder supply policy. Look at the actual typedefs in `include/quickjs.h` before writing a callback, especially for import attributes.

A **namespace object** exposes a module's exports through the language's special property rules. It is not an ordinary copied object. Read `js_module_ns_*` helpers in `module.c` if namespace access behaves unexpectedly.

## Asynchronous module evaluation

A module can pause for top-level `await`; importing modules may have to wait for it. [js_evaluate_module](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/module-evaluation.c#L397) and its dependency traversal track that state and propagate fulfillment or rejection. Do not mark a module fully evaluated merely because its synchronous prefix has run.

Promise jobs and the host event loop connect this subsystem to Chapters 6 and 8. A host that never executes pending jobs cannot expect asynchronous module work to finish.

## Bytecode in memory versus bytecode on disk

There are two different concerns:

- [src/quickjs/bytecode-format.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/bytecode-format.c) and [src/quickjs/internal/bytecode.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/internal/bytecode.h) describe/use instruction metadata, compact integer encoding helpers, source-position lookup, and byte swapping of instruction operands.
- [src/quickjs/serialization/writer.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/serialization/writer.c) and [src/quickjs/serialization/reader.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/serialization/reader.c) implement `JS_WriteObject` and `JS_ReadObject`: how a graph of supported values, functions, and modules is serialized and reconstructed.

[src/quickjs/serialization/format.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/serialization/format.h) defines serialization tags and `BC_VERSION` (13 at this baseline). This is a versioned engine format, not a standardized JavaScript interchange format.

The compact integer helpers named `leb128` store seven data bits per byte with a continuation flag; signed variants encode signed values. They are used to save space for variable-sized integers. They do not themselves parse JavaScript numbers.

The writer has a byte-swapped output option and the reader handles corresponding endianness differences. That capability does **not** imply compatibility with every other QuickJS version, architecture, or feature configuration. Changes to opcode layouts and serialized records require deliberate format compatibility review. Treat executable bytecode as trusted engine input; do not mistake version checks for a security verifier for arbitrary uploaded bytecode.

## Where qjsc fits

[tools/qjsc.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/qjsc.c) compiles source through the engine and emits data/C integration or drives executable production. The resulting program still includes the engine needed to execute that bytecode; `qjsc` is not a general JavaScript-to-native optimizing compiler.

For a loading failure, first determine whether it is a source parse error, host lookup problem, link error, evaluation rejection, or serialization mismatch. This classification usually tells you which owner to read before touching the others.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-06-Builtins-and-Async)
