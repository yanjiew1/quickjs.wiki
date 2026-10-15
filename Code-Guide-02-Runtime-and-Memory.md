# 2. Runtime, values, and memory

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-02-Runtime-and-Memory-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## Three things to distinguish first

`JSRuntime *rt` is an engine instance. `JSContext *ctx` is an execution environment within that runtime. `JSValue v` is a value handled by the engine. They are not interchangeable: creating another context gives you new globals and intrinsics, while still sharing the runtime's allocator, atom table, and job machinery.

Read [src/quickjs/internal/runtime.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/runtime.h) next to [JS_NewRuntime2](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/runtime.c#L117) and [JS_NewContext](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/runtime.c#L623). The structure shows the state; the creation and destruction paths explain its ownership. `JS_NewContextRaw` installs the minimum environment, and `JS_NewContext` adds the usual intrinsic groups. Partial initialization can fail, so cleanup must also work before the entire environment exists.

A runtime is not a general-purpose concurrently callable engine handle. The Worker host support creates separate runtimes; sharing raw `JSValue` objects between independent runtimes is not how worker messages work.

## How a JavaScript value becomes C data

The public header defines tags for numbers, objects, strings, symbols, and internal values. Some values fit directly in a `JSValue`; others refer to managed storage. The representation differs across build targets, so inspect `JS_VALUE_GET_TAG`, `JS_VALUE_GET_PTR`, and the `JSValue` definitions rather than assuming a fixed layout.

Reference counting means keeping a count of owned references to managed storage. A borrowed reference permits use without transferring responsibility for releasing the owner's reference. For a reference-counted value, `JS_DupValue` keeps an additional owned reference and `JS_FreeValue` releases one. A C assignment alone does not add a reference:

```c
JSValue a = JS_NewObject(ctx);   /* owned reference, or JS_EXCEPTION */
/* After checking a for exception: */
JSValue b = JS_DupValue(ctx, a); /* another owned reference */
JS_FreeValue(ctx, a);
JS_FreeValue(ctx, b);
```

`JSValueConst` communicates borrowing: a function receiving it ordinarily must not consume the caller's reference. The exact typedef is configuration-dependent; the ownership convention matters even when the C compiler does not enforce it.

Useful ownership cases:

| Operation | What the caller must understand |
| --- | --- |
| `JS_GetPropertyStr` | Returns an owned result or an exception sentinel. |
| `JS_SetPropertyStr` | Consumes the supplied value, including on failure; duplicate it first if you must retain your reference. |
| `JS_ToCString` / `JS_FreeCString` | The conversion result has its own lifetime; release it with the matching API. |
| `JS_GetException` | Takes the pending exception value; the caller must release that value. |
| `JS_DupContext` / `JS_FreeContext` | Manage references to the context itself, separately from arbitrary JS values. |

## Exceptions are explicit control flow

`JS_EXCEPTION` is a sentinel telling the caller to take the exceptional path. The actual thrown value is stored as pending runtime exception state and retrieved through the context API. Returning the sentinel without setting an exception, or treating it as a normal object, breaks the protocol. Some APIs instead return `NULL` or a negative integer; inspect the signature and caller.

For each allocation or conversion, read the success and error branches together. A conversion may execute user JavaScript through getters or coercion methods. This means code can reenter the engine before the current C function returns.

## Read a small real helper

Open [JS_ToPrimitiveFree](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/value/conversion.c#L37). Its first branch is:

```c
if (JS_VALUE_GET_TAG(val) != JS_TAG_OBJECT)
    return val;
```

A primitive is a non-object JS value, such as a number or string. The branch says that an already primitive input needs no object conversion. The rest of the function looks up `Symbol.toPrimitive` or ordinary conversion methods and may call JavaScript. Its `Free` suffix means it consumes the input owned reference; inspect all returns and the shared `exception` label to see how that contract is maintained.

The `value/` directory groups operations over values: `conversion.c` implements conversions, `compare.c` comparison rules, and `print.c` diagnostic output. They are shared engine semantics, while a particular Number or String prototype method belongs under `builtins/`.

## Reference counting and cycle collection

Reference counting can release an object as soon as its last strong reference disappears, but cannot alone reclaim a cycle such as `o.self = o`. [JS_RunGCInternal](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/gc.c#L521) coordinates cycle collection. At a high level, the collector subtracts references contributed by GC-managed children, identifies objects kept alive from outside the candidate cycles, and releases unreachable cycles. This is a reading model; follow `gc_decref`, `gc_scan`, and `gc_free_cycles` for the actual bookkeeping.

Native classes with JS-valued fields need both cleanup and tracing. Their **finalizer** releases owned resources; their **mark callback** tells cycle collection which managed children they reference. A finalizer alone cannot describe reachability. See the class registration in `runtime.c`, the class API in `include/quickjs.h`, and the owning implementation's callbacks.

## Why the allocator is a separate concern

[src/quickjs/allocator.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/allocator.c) owns allocator operations; [src/quickjs/internal/allocator-types.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/allocator-types.h) defines allocator state and block headers; [src/quickjs/internal/allocator-inlines.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/allocator-inlines.h) exposes selected fast paths to engine callers. This fork keeps reference-count metadata immediately before the payload in the allocator header. Do not assume older QuickJS diagrams placing all metadata inside each payload match this tree.

The small-block allocator groups allocations into arenas; larger requests use a separate path. ASan builds deliberately use the large-block path so the sanitizer can observe individual allocations. Therefore sanitizer timing is not representative of the normal allocator's performance.

[JS_NewObjectFromShape](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/object.c#L746) calls `js_trigger_gc` before object storage is allocated. The estimate includes both the object header and upcoming property capacity; the allocations themselves remain separate. The explicit comment explains why a property-heavy object must not be judged by header size alone.

## Reading exercise: follow a lifetime

Follow an object from `JS_NewObject` through property installation to `JS_FreeValue`. Then add a self-reference and examine `JS_RunGC`. At each step, write down the owned references. For a failure investigation, ask: **which references have already transferred, and which still need releasing?** This question is more reliable than counting `JS_FreeValue` calls in isolation.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-01-Architecture) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-03-Objects-and-Properties)
