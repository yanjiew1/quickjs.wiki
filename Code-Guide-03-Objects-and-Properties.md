# 3. Objects and properties

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-03-Objects-and-Properties-zh-TW)

Source baseline: [`main` @ 64bf879f](https://github.com/yanjiew1/quickjs/tree/64bf879f422f6a0355a22751d22fe60f13b3f660) · 2026-10-15

## An object has metadata and values

Consider `const point = { x: 1, y: 2 }`. The engine needs to represent the object, the names `x` and `y`, their attributes, and the values `1` and `2`. Those pieces are deliberately separated.

Read [src/quickjs/internal/object.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/internal/object.h) for `JSObject`, `JSShape`, `JSShapeProperty`, and `JSProperty`:

| Structure | What it answers |
| --- | --- |
| `JSObject` | What class is this object? Which shape and value storage does it use? Is it exotic or a fast array? |
| `JSShape` | What prototype and property layout does it have? How many slots exist? |
| `JSShapeProperty` | What name and descriptor flags belong to one property slot? |
| `JSProperty` | Does this slot hold a normal value, accessor pair, variable reference, or lazy initialization record? |

A **prototype** is another object consulted when a property is absent locally. A **descriptor** records properties such as writable, enumerable, configurable, or getter/setter behavior. A **shape** allows layout metadata to be shared where valid; changing a layout may require preparing a separate writable shape.

The property array is not always an array of ordinary `JSValue`s: it contains `JSProperty` unions. Check the shape's descriptor flags before interpreting a slot.

## Names become atoms

[src/quickjs/atom.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/atom.c) manages interned names: repeated uses of a name can refer to one engine identifier instead of comparing full text each time. Some small nonnegative index names have a special encoded representation, so an atom is not simply a pointer to a string. Static built-in names come from [src/quickjs/atom-defs.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/atom-defs.h).

Atom references also have lifetimes. When moving a name between parse state, bytecode, and object metadata, find which layer duplicates it and which releases it.

## Walk through a property read

For `point.x`, the conceptual path is:

1. Obtain the base value `point` and the property key `x`.
2. Check for a suitable own property and interpret its descriptor correctly.
3. If absent, follow the prototype chain as required.
4. If a getter or special object behavior is involved, call it with the proper receiver.
5. Return an owned result or propagate the pending exception.

[src/quickjs/object.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/object.c) implements the core property machinery. The VM may use a specialized path before calling general helpers. [src/quickjs/builtins/proxy.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/proxy.c) handles Proxy traps; a property read on a Proxy is not equivalent to reading an ordinary memory slot. Numeric indexed access to arrays and TypedArrays also has dedicated behavior.

For `point.x = rhs()`, the engine must additionally preserve the reference established on the left while evaluating the right. User code can modify objects, descriptors, or global bindings during `rhs()`. A cached slot pointer is not automatically safe after such a call. The VM's `js_get_reference_base`, `js_get_reference_value_slot`, and `js_get_reference_atom` support this distinction. Chapter 4 connects it to compilation.

## Same name, different layer

| File | Owns |
| --- | --- |
| [src/quickjs/object.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/object.c) | General object storage, shapes, property access and mutation mechanisms. |
| [src/quickjs/builtins/object.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/object.c) | `Object` constructor/prototype/static methods and global-object callbacks. |
| [src/quickjs/function.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/function.c) | Bytecode-function/closure support and bound-function calling/lifetimes. |
| [src/quickjs/c-function.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/c-function.c) | Native C function objects, callback calling conventions, native function data. |
| [src/quickjs/builtins/function.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/function.c) | JavaScript-visible `Function` family behavior. |
| [src/quickjs/bigint.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/bigint.c) | BigInt storage and arithmetic support. |
| [src/quickjs/builtins/bigint.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/bigint.c) | JavaScript-visible BigInt construction and methods. |

A constructor is the JavaScript function creating or initializing instances. A class ID is an internal dispatch identifier; it is not the same thing as a JavaScript `class` declaration.

## Why there are opaque pointers in JSObject

A union member such as `struct JSArrayBuffer *array_buffer` stores only a pointer. C permits that pointer without a complete structure definition at this location. The full definition belongs with the feature, such as [src/quickjs/builtins/array-buffer.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/array-buffer.h). `struct Name *` already introduces/uses the structure tag; it does not always need a separate typedef or forward-declaration line.

A structure stored **by value** needs its complete layout. This is why “move all built-in types out of object.h” cannot be a purely mechanical rule. Follow actual field access and layout requirements. Shared core structures remain shared when multiple owners genuinely inspect them.

## A first object-related contribution

Find the method entry table in `builtins/object.c`, follow one callback into core object helpers, and find a corresponding test in `tests/test_builtin.js`. Write down which layer owns the **JavaScript rule** and which owns the **storage operation**. A correction to descriptor rules usually belongs in the shared mechanism if many APIs depend on it; a particular constructor's argument rules belong with that constructor.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-02-Runtime-and-Memory) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM)
