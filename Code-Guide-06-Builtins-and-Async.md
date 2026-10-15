# 6. Built-ins, iterators, and asynchronous work

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-06-Builtins-and-Async-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## What “built-in” means here

`Array`, `Math`, `JSON`, and `Promise` are objects/functions visible to JavaScript. Their behavior is implemented largely in C under `src/quickjs/builtins/`. A file often contains a native callback, a method table describing names/attributes/arity (declared parameter count), and initialization code that attaches those methods to constructors or prototypes.

Start with [src/quickjs/builtins/math.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/math.c). Find its function table and one arithmetic callback. Then compare [src/quickjs/builtins/array.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/array.c): array methods must handle property lookup, holes, lengths, callbacks, and exceptions as well as storage. A short standard algorithm can require substantial C cleanup code.

[src/quickjs/builtins/intrinsics.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/intrinsics.c) installs shared foundational groups, and `JS_NewContext` calls the individual intrinsic initializers. Installation order matters because constructors and prototypes depend on each other.

## A map from visible feature to owner

| Feature | Start reading |
| --- | --- |
| Number, Boolean, Math, BigInt | `builtins/number.c`, `boolean.c`, `math.c`, `bigint.c`; numeric representation lives in core files. |
| Arrays and array creation from async sources | [src/quickjs/builtins/array.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/array.c), [src/quickjs/builtins/array-from-async.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/array-from-async.c) |
| Strings | [src/quickjs/builtins/string.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/string.c) for methods; core `string.c` for storage and ropes. |
| JSON | [src/quickjs/builtins/json.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/json.c) for parsing; [src/quickjs/builtins/json-stringify.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/json-stringify.c) for serialization to text. |
| Map/Set/WeakMap/WeakSet | [src/quickjs/builtins/collections.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/collections.c) |
| WeakRef and FinalizationRegistry | [src/quickjs/builtins/weakref.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/weakref.c), [src/quickjs/builtins/finalization-registry.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/finalization-registry.c) |
| ArrayBuffer, typed views, DataView | [src/quickjs/builtins/array-buffer.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/array-buffer.c), [src/quickjs/builtins/typed-array.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/typed-array.c), [src/quickjs/builtins/data-view.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/data-view.c) |
| Promises and async functions | [src/quickjs/builtins/promise.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/promise.c), [src/quickjs/builtins/async.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/async.c) |
| Iterator helpers | [src/quickjs/builtins/iterator.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/iterator.c); core protocol support in [src/quickjs/iterator-protocol.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/iterator-protocol.c). |
| Resource management | [src/quickjs/builtins/resource-management.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/resource-management.c), [src/quickjs/builtins/async-resource-management.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/async-resource-management.c), and core [src/quickjs/disposal.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/disposal.c). |

Separate files do not imply complete independence. Weak collection handling and WeakRef/FinalizationRegistry meet through GC and weak-reference infrastructure. The distinction is ownership of their JavaScript behavior, not an absence of shared machinery.

## Read an algorithm as a sequence of observable actions

For a method such as `Array.prototype.map`, identify the receiver check, length acquisition, callback validation, result creation, indexed reads, callback invocations, writes, and exceptional cleanup. Each conversion or property access may run user code. Keeping this order is part of implementing the language, not just a coding preference.

A native callback normally receives `ctx`, `this_val`, `argc`, and `argv`; some calling conventions add a small “magic” selector or captured data. `argc` tells you how many arguments were provided, and `argv` values are borrowed unless documented otherwise. Do not release them as though they were newly returned values.

## Buffers and views are different objects

An ArrayBuffer owns or refers to byte storage. A TypedArray describes a typed view with an offset and length; a DataView provides explicit byte-oriented access. Multiple views can refer to the same buffer. A **detached** buffer has lost its backing store; a resizable buffer can also make a view temporarily **out of bounds**.

Read `JSArrayBuffer` and `JSTypedArray` in the feature headers before following element access. This tree uses NULL view backing pointers for detached/out-of-bounds TypedArrays and non-NULL pointers for valid views, including valid empty views. That pointer convention does not remove the need for length, index, detachment, and resize checks at the correct point in each method. A callback can change the buffer after an earlier validation.

`Atomics` adds synchronization and coercion-order concerns. [src/quickjs/builtins/atomics.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/atomics.c) uses native waiting infrastructure in [src/libwait/wait-queue.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/libwait/wait-queue.c) and runtime integration in [src/quickjs/native-jobs.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/native-jobs.c). The queue library handles native wait bookkeeping; the engine layer connects completions to JS contexts and promise jobs.

## A Promise reaction does not run immediately

```js
const seen = [];
Promise.resolve().then(() => seen.push('job'));
seen.push('synchronous');
```

The synchronous statement runs before the queued reaction. `JS_Eval` returning does not mean the host has drained all jobs. Follow `JS_EnqueueJob` and `JS_ExecutePendingJob` in `runtime.c`; then follow the host loop in Chapter 8.

Generators and async functions preserve execution state when suspending. [src/quickjs/generator.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/generator.c) manages generator support; the VM resumes saved frames rather than treating every resume as a fresh ordinary call. When debugging an async leak, inspect both the suspended frame's owned values and the promise/job references keeping it alive.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-05-Modules-and-Bytecode) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-07-RegExp-and-Unicode)
