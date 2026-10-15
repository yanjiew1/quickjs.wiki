# 8. 嵌入、宿主服務與 realm

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-08-Embedding-and-Realms)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## Host 是另一個應用層

Host 提供語言本身不要求的能力，例如讀檔、載入 native modules、計時器、OS 操作與 workers。本專案的 `std` 與 `os` 是 host modules，不是 ECMAScript built-ins。

搭配 [include/quickjs-libc.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/include/quickjs-libc.h) 閱讀：

| 檔案 | 角色 |
| --- | --- |
| [src/quickjs-libc/host.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/host.c) | 共用 host setup、錯誤報告與 binary-evaluation helpers。 |
| [src/quickjs-libc/std.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/std.c) | Standard I/O、script evaluation、GC helper 與 realm creation。 |
| [src/quickjs-libc/os.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/os.c) | OS-facing functions 與相關 host state。 |
| [src/quickjs-libc/event-loop.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/event-loop.c) | Pending jobs、timers、handlers 與 polling integration。 |
| [src/quickjs-libc/module-loader.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/module-loader.c) | Host module normalization／loading 與 import metadata setup。 |
| [src/quickjs-libc/worker.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/worker.c) | Worker lifecycle 與 message transport。 |

## 最小的 engine embedding

下例不使用 `std`、`os` 或 event loop，只求值同步 expression 並讀取結果：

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

實作要求 source buffer 在 `source[input_len]` 有 terminating zero。每個取得 ownership 的資源，都要使用相對應 API 釋放。平台的 linking requirements 可參考手冊與 Makefile；只是執行這段同步 expression，不必把所有 host services 都接進應用程式。

在一般、未啟用 sanitizer 的 Linux build，把 C 範例存成來源 repository 的 `example.c`，可這樣連結：

```sh
cc -Iinclude example.c libquickjs.a -lm -lpthread -ldl -o example
./example
```

會印出 `3`。使用其他配置時，要讓 sanitizer／linker 選項與函式庫一致；不同平台所需 libraries 也可能不同。

## 非同步工作需要 host 參與

`JS_ExecutePendingJob(rt, &ctx)` 執行一個 pending engine job，回報是否執行了工作，或發生 exception。真正的 host 決定何時呼叫它，以及如何等待更多工作。Host library 的 `js_std_loop` 把這件事與 handlers、native waiting 整合。忽略 errors、timers 與 wakeups 的 busy loop，不能當作完整 event loop。

Worker messages 透過 serialization／transfer 在 runtime 環境間傳送，不會讓任意 object pointer 突然變成可安全共用。SharedArrayBuffer 有專門的 sharing support。除錯 worker shutdown 時，要分別追 native queues、host transport 與 runtime-owned cleanup。

## std.createRealm：同一 runtime 的另一組 globals

**Realm** 有自己的 global environment 與 intrinsic objects。[js_std_createRealm](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/std.c#L606) 在同一 runtime 建立新 context，再回傳含 `global`、`evalScript` 與 `createRealm` 的物件。

```js
import * as std from 'std';

const other = std.createRealm();
other.evalScript('globalThis.answer = 42');
std.puts(String(other.global.answer) + '\n');
std.puts(String(other.evalScript('Array') === Array) + '\n'); // false
```

用 `./qjs -m example.js` 執行。另一個 realm 的 intrinsic `Array` 與 caller 的不同。`evalScript` 這個 native function 會保留建立它的 context，因此即使把 method 取出來，仍在原 realm 求值。[tests/test_realm.js](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_realm.js) 有行為與生命週期範例。不要假設新 realm 自動收到 caller 的 host globals 或 imported bindings；realm 也不等於安全 sandbox 或另一個 OS process。

`std.gc()` 可以要求 GC，但不能收掉仍被 strong reference 持有的物件，也不能保證任意 finalization timing。Realm 與 GC helpers 讓不少可觀察的生命週期測試可以用 JS 撰寫；精準 allocation failure 與底層 ABI 測試仍可能需要 C。

## Interrupts 是 runtime state

Embedder 可以安裝 interrupt callback；VM 會 polling，RegExp adapter 也參與 timeout checks。`std.evalScript` 暫時整合 SIGINT：最外層呼叫保存 host handler 與 opaque argument，執行期間串接 handler，離開時恢復，包括 exceptional exits。Host 要求的 uncatchable cancellation，不能與供 REPL 轉換處理的互動式 SIGINT 混為一談。

修改這部分時，搭配 [src/quickjs-libc/thread.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs-libc/thread.h) 與 `std.c`。Host library 也把 runtime opaque state 用來放 thread state；使用這些 helpers 的 embedder 要遵守 setup／ownership 規約，不要任意覆寫該 slot。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-07-RegExp-and-Unicode-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-09-Tests-and-Contributing-zh-TW)
