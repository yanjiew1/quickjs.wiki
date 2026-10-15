# 7. RegExp, Unicode, and support libraries

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-07-RegExp-and-Unicode-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## One regular expression crosses three layers

For `/a+/i.test('AA')`, JavaScript code creates a RegExp object and calls its `test` method. That method eventually asks a separate regular-expression engine to execute compiled matching instructions. Case-insensitive matching consults character rules from the Unicode support layer.

| Layer | Files | Understand this first |
| --- | --- | --- |
| JavaScript adapter | [src/quickjs/builtins/regexp.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/builtins/regexp.c) | Constructors, flags, `lastIndex`, result objects, and JavaScript-visible operations. |
| Pattern compiler | [src/regexp/compile.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/regexp/compile.c) | Parse a pattern and produce RegExp bytecode. |
| Matcher | [src/regexp/exec.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/regexp/exec.c) | Execute matching instructions with captures and backtracking. |
| Unicode support | [src/unicode/libunicode.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/unicode/libunicode.c) | Character properties, normalization, and case-conversion support. |

These matching instructions are **not** JavaScript VM bytecode. Their definitions are in [src/regexp/libregexp-opcode.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/regexp/libregexp-opcode.h), not `src/quickjs/opcode-defs.h`.

## Follow compile and execution separately

[src/regexp/libregexp.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/regexp/libregexp.h) describes `lre_compile` and `lre_exec`. The compiler returns allocated bytecode or failure and an error diagnostic. The matcher consumes that bytecode, the subject representation, positions, capture storage, and an opaque embedding argument.

The library calls host-supplied hooks such as `lre_realloc`, `lre_check_stack_overflow`, and `lre_check_timeout`. “Opaque” means the library passes that pointer through without deciding its application's type. The engine adapter uses it to connect allocation limits and interruption to QuickJS. Standalone tests supply their own hooks.

A **capture** records where a group matched. **Backtracking** tries another saved matching path after one alternative fails. This can make some patterns expensive even when the input is short. Examine the matcher's saved stack, timeout polling, and error returns when investigating a long-running expression.

The matcher retains switch and computed-goto dispatch through `RE_EXEC_CASE` and `RE_EXEC_NEXT`. The dispatch macro's meaning changes between configurations. Handler bodies are shared in the source; read the macros before interpreting an apparent `break` or jump.

## Unicode storage is not the same as Unicode algorithms

An 8-bit engine string is a compact storage choice for code units that fit; a wide engine string stores 16-bit units. This is separate from decoding UTF-8 files, recognizing a Unicode property, or folding case. JavaScript string length counts UTF-16 code units, so one supplementary character can occupy two units. RegExp Unicode modes affect how matching interprets those units.

The engine also supports ropes: concatenations can be stored as a tree of string pieces until an operation needs a flatter representation. Read [src/quickjs/internal/string.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/string.h) and [src/quickjs/string.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/string.c); do not treat every string-valued `JSValue` as a flat `JSString *`.

## Case mapping and case folding answer different questions

Uppercasing/lowercasing produces mapped text. Case folding selects representatives for case-insensitive comparisons. The RegExp **Canonicalize** behavior also depends on Unicode versus legacy matching mode.

[lre_canonicalize](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/unicode/libunicode.h#L123) handles ASCII inline and delegates non-ASCII work to `lre_canonicalize_slow` in `libunicode.c`. Keeping a small frequent path at the caller while centralizing the larger table-based path is a concrete fast/slow split in this tree. It does not mean uppercase conversion, lowercase conversion, and folding are interchangeable.

## Generated tables and their owner

[tools/unicode_gen.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tools/unicode_gen.c) turns Unicode input data into generated tables such as [src/unicode/libunicode-table.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/unicode/libunicode-table.h). The runtime looks up range/type information and decodes the selected representation; it does not open a Unicode text file for each character. Different encodings compact common mapping patterns and exceptions.

The table header contains definitions, not merely an API. Including it from many TUs can duplicate static tables. The single owner `libunicode.c` is therefore an intentional boundary. Do not split that file mechanically without a plan for table ownership and generated-data dependencies.

Other support code has similarly specific roles: [src/dtoa/dtoa.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/dtoa/dtoa.c) handles floating-point text conversion, [src/cutils/cutils.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/cutils/cutils.c) supplies dynamic buffers and common utilities, and `libwait` handles native waiting rather than JavaScript syntax.

## Reading exercise

Follow a Unicode-aware case-insensitive RegExp from `builtins/regexp.c` to the pattern compiler and matcher, then to `lre_canonicalize`. Identify which layer owns a JS result array, which owns matching bytecode, and which owns immutable lookup tables. The answer tells you where to add a regression test or fix a cleanup path.

---

[Previous chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-06-Builtins-and-Async) · [Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-08-Embedding-and-Realms)
