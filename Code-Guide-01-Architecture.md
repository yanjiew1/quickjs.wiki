# 1. Architecture and first steps

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-01-Architecture-zh-TW)

Source baseline: [`main` @ 64bf879f](https://github.com/yanjiew1/quickjs/tree/64bf879f422f6a0355a22751d22fe60f13b3f660) · 2026-10-15

## Begin with the program you can run

The repository builds more than a JavaScript executable. `qjs` is the command-line host, `qjsc` turns JavaScript into embedded bytecode/C output and can build executables, and `libquickjs.a` is an archive that a C application can link. `run-test262` is a separate testing application. An archive is a collection of compiled object files, not an independent running process.

Start by opening [tools/qjs.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/qjs.c). Follow this short trail before reading its options:

1. `main` chooses settings, creates the runtime, and arranges host setup.
2. `JS_NewCustomContext` creates a context and registers host modules.
3. [eval_file](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/qjs.c#L83) reads a source buffer and chooses script/module evaluation flags.
4. [eval_buf](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/qjs.c#L49) calls `JS_Eval`. For modules it first compiles without running, sets `import.meta`, then executes through `JS_EvalFunction` and awaits the result.
5. After evaluation, `main` calls `js_std_loop`, then performs cleanup.

This explains why you may see two evaluation APIs in one application: compiling a module first gives the host a chance to provide metadata before its body runs. Then open [include/quickjs.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/include/quickjs.h) to see what the application can ask the engine to do.

## The layers and why they exist

```mermaid
flowchart TD
    H[Host application: qjs or your C program] --> A[Public engine API]
    H --> L[Optional host services: std, os, workers, event loop]
    L --> A
    A --> C[Compiler and module machinery]
    C --> V[Bytecode VM]
    V --> B[Built-ins and core value/object operations]
    C --> B
    B --> S[Allocation, GC, atoms, strings, support libraries]
```

This is a reading model, not a complete dependency graph. For example, `eval` can enter the compiler while the VM is already running JavaScript.

| Location | Responsibility | First question to ask |
| --- | --- | --- |
| [include/quickjs.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/include/quickjs.h) | Public engine types and C API | What can an embedder call? |
| [include/quickjs-libc.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/include/quickjs-libc.h) | Public host helper API | How do CLI-style services attach to the engine? |
| [src/quickjs/runtime.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/runtime.c) and `internal/` | Lifecycle and shared engine state/interfaces | Which runtime or context owns this state? |
| [src/quickjs/compiler/parser.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/compiler/parser.c) and `compiler/` | Source-to-bytecode compilation | What gets emitted for this language construct? |
| [src/quickjs/vm.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/vm.c) | Bytecode execution | What does this instruction do at run time? |
| [src/quickjs/builtins/intrinsics.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/intrinsics.c) and `builtins/` | JavaScript-visible standard behavior and its installation | Which constructor or method owns this operation? |
| [src/quickjs-libc/host.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs-libc/host.c) and its neighboring files | Files, host modules, event loop, workers | Is this language semantics or a host service? |
| [src/regexp/libregexp.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/regexp/libregexp.h), [src/unicode/libunicode.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/unicode/libunicode.h) | RegExp engine and Unicode support | Can this algorithm be understood without JS objects? |
| [Makefile](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/Makefile), [tests/test_language.js](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tests/test_language.js), [tools/run-test262.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/tools/run-test262.c) | Build and validation | How is the implementation exercised? |

Only headers under `include/` are the public header surface here. Headers under `src/` are private interfaces, including `libunicode.h` and `libregexp.h`. “Private” does not automatically mean a function has C `static` linkage: a function used by two `.c` files needs an interface between those files.

## Build once, then read a small example

On a supported Unix-like development machine with a C compiler, make, and Python available:

```sh
make -j4
./qjs -e 'print(1 + 2)'
make test
```

These are commands to run from the source repository, not the Wiki repository. Platform dependencies and compiler options vary; inspect the beginning of the Makefile and the matching CI job for your platform. `print` in this example is supplied by the command-line host, not by ECMAScript itself.

The source list `QUICKJS_SRCS` in the Makefile is a useful architectural inventory. It becomes `QUICKJS_OBJS`, with paths such as `.obj/src/quickjs/builtins/object.o`. Preserving the source directory structure allows `object.c` in different directories without object-file name collisions. Sanitizer/configuration variants add their own object-directory components. Dependency files track included headers.

Do not switch compiler or sanitizer flags and assume all existing products will be rebuilt correctly. Prefer a separate clean checkout for experiments with different configurations. `make clean` removes build products, so use it deliberately in your own development checkout.

## Learn to read the C conventions

- `JS_` often names an engine/API operation; `js_` often names an internal helper. The prefix is a clue, not an access-control rule: check whether it is declared in a public header.
- `static` limits a C function or variable to one TU. A private header declaration often exists because another TU needs it.
- `static inline` gives the compiler a helper body at its callers. It does not guarantee the generated program has no call. `force_inline` and `no_inline` express stronger compiler-specific choices.
- A macro such as `JS_VALUE_GET_TAG(v)` is expanded by the preprocessor; it is not an ordinary function call. Read the definition before assuming representation or argument behavior.
- `goto fail` and `goto exception` usually centralize cleanup. Read those labels before deciding who owns a temporary value.
- `__exception` annotates internal error-returning routines; follow the actual return convention and caller checks. It is not C++ exception handling.

## A first reading exercise

Search `JS_NewContext` in `runtime.c`. Identify the runtime argument and the calls that install intrinsic groups. Follow one call into `builtins/`. You have just crossed the lifecycle-to-language boundary: the runtime creates an environment; the built-in owner supplies that environment's standard objects. Chapter 2 explains the data it is creating.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-02-Runtime-and-Memory)
