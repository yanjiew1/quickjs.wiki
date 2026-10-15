# 8. Embedding, host services, and realms

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-08-Embedding-and-Realms-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## The host is a separate application layer

A host supplies capabilities the language itself does not require: reading files, importing native modules, running timers, interacting with the OS, or spawning workers. `std` and `os` are host modules provided by this project; they are not ECMAScript built-ins.

Read [include/quickjs-libc.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/include/quickjs-libc.h) with this map:

| File | Role |
| --- | --- |
| [src/quickjs-libc/host.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/host.c) | Shared host setup, error reporting, and binary-evaluation helpers. |
| [src/quickjs-libc/std.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/std.c) | Standard I/O utilities, script evaluation, GC helper, and realm creation. |
| [src/quickjs-libc/os.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/os.c) | OS-facing functions and associated host state. |
| [src/quickjs-libc/event-loop.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/event-loop.c) | Pending jobs, timers, handlers, and polling integration. |
| [src/quickjs-libc/module-loader.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/module-loader.c) | Host module normalization/loading and import metadata setup. |
| [src/quickjs-libc/worker.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/worker.c) | Worker lifecycle and message transport. |

## A minimal engine embedding

This example deliberately uses no `std`, `os`, or event loop. It evaluates a synchronous expression and reads the result:

```c
#include <stdio.h>
#include <string.h>
#include "quickjs.h"

int main(void)
{
    JSRuntime *rt = JS_NewRuntime();
    JSContext *ctx;
    JSValue value;
    int status = 1;
    const char *text;
    const char *source = "1 + 2";

    if (!rt)
        return 1;
    ctx = JS_NewContext(rt);
    if (!ctx) {
        JS_FreeRuntime(rt);
        return 1;
    }
    value = JS_Eval(ctx, source, strlen(source), "example.js",
                    JS_EVAL_TYPE_GLOBAL);
    if (JS_IsException(value)) {
        JSValue error = JS_GetException(ctx);
        fputs("evaluation failed\n", stderr);
        JS_FreeValue(ctx, error);
    } else {
        text = JS_ToCString(ctx, value);
        if (text) {
            puts(text);
            JS_FreeCString(ctx, text);
            status = 0;
        } else {
            JSValue error = JS_GetException(ctx);
            JS_FreeValue(ctx, error);
        }
    }
    JS_FreeValue(ctx, value);
    JS_FreeContext(ctx);
    JS_FreeRuntime(rt);
    return status;
}
```

The source buffer must have a terminating zero at `source[input_len]`, as documented in the implementation. Each returned owned resource is released with its matching API. The public manual and Makefile show platform-specific linking requirements; the engine API does not require linking in all host services just to evaluate this expression.

For a normal, non-sanitized Linux build, save the C example as `example.c` in the source repository and link it like this:

```sh
cc -Iinclude example.c libquickjs.a -lm -lpthread -ldl -o example
./example
```

It prints `3`. Match sanitizer/linker options to the library if using a different build configuration; platform library requirements may differ.

## Asynchronous work needs host participation

`JS_ExecutePendingJob(rt, &ctx)` executes one pending engine job and reports whether work ran or an exception occurred. A real host decides when to call it and how to wait for more work. `js_std_loop` in the host library integrates this with handlers and native waiting. A tight loop that ignores errors, timers, or wakeups is not a substitute for an event loop.

Worker messages are serialized/transferred between runtime environments; they do not make arbitrary object pointers safe to share. SharedArrayBuffers use dedicated sharing support. When debugging worker shutdown, follow native queues, host transport, and runtime-owned cleanup separately.

## std.createRealm: separate globals in one runtime

A **realm** has its own global environment and intrinsic objects. [js_std_createRealm](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/std.c#L606) creates a new context in the same runtime and returns an object containing `global`, `evalScript`, and `createRealm`.

```js
import * as std from 'std';

const other = std.createRealm();
other.evalScript('globalThis.answer = 42');
std.puts(String(other.global.answer) + '\n');
std.puts(String(other.evalScript('Array') === Array) + '\n'); // false
```

Run as a module with `./qjs -m example.js`. The new realm's intrinsic `Array` is distinct from the caller's. The `evalScript` native function retains its creation context, so an extracted method still evaluates in that realm. Read [tests/test_realm.js](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_realm.js) for behavioral and lifetime examples. Do not assume the new realm automatically receives the caller's host globals or imported bindings. A realm is also not a security sandbox or a separate OS process.

`std.gc()` requests collection, but cannot collect an object still strongly reachable or guarantee arbitrary finalization timing. Realm and GC helpers make many observable lifetime tests possible in JS; deterministic allocation failure and low-level ABI tests can still require C.

## Interrupts are runtime state

Embedders can install an interrupt callback. The VM polls it, and the RegExp adapter participates in timeout checks. `std.evalScript` temporarily integrates SIGINT handling: at the outermost call it saves the host handler and opaque argument, chains the handler while evaluating, and restores them afterward, including exceptional exits. A host-requested uncatchable cancellation must not be confused with an interactive SIGINT converted for the REPL.

Read [src/quickjs-libc/thread.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/thread.h) and `std.c` when changing this behavior. The host library also uses runtime opaque state for its own thread state; an embedder using these helpers must follow their setup and ownership conventions rather than overwriting that slot casually.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-07-RegExp-and-Unicode) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-09-Tests-and-Contributing)
