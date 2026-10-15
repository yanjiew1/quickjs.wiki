# Code Guide

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## What this guide is for

This is an introduction for a developer who has **never read this project** and wants to understand, contribute to, or maintain it. You do not need prior knowledge of QuickJS's architecture. Some familiarity with JavaScript and basic C helps; the guide explains the project-specific structures, macros, and ownership conventions before relying on them.

A JavaScript engine is a program that accepts JavaScript and makes it run. Here, the engine is written mainly in C. The `qjs` command is an application built around the engine; the engine can also be linked into another application. The C application supplying files, timers, and other outside services is called the **host** or **embedder**.

This guide follows the modular source tree of **this repository**. It is not a file map for Bellard's single-file engine or QuickJS-NG. Similar function names do not imply identical file locations or implementations.

## Start with one complete journey

When you run `./qjs example.js`, the program roughly follows this path:

1. The command-line application creates an engine runtime and a context.
2. It reads source text and asks the engine to evaluate it.
3. The lexer recognizes tokens; the parser recognizes language constructs and emits instructions.
4. The compiler backend resolves names and jumps and builds executable bytecode.
5. The virtual machine executes the instructions, calling object, conversion, and built-in helpers as needed.
6. The host runs pending asynchronous jobs and event handlers, then releases resources.

Each chapter opens up part of that journey. Read Chapters 1–4 in order first. Chapters 5–8 explain subsystems you can revisit when a change touches them. Chapter 9 shows how to make a first contribution safely.

## Chapters

1. [Architecture and first steps](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-01-Architecture)
2. [Runtime, values, and memory](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-02-Runtime-and-Memory)
3. [Objects and properties](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-03-Objects-and-Properties)
4. [From JavaScript text to execution](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM)
   - [4.1 Compiler passes and emitted code](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-Passes)
   - [4.2 Variable scope, bindings, and closures](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope)
   - [4.3 Reading bytecode and its metadata](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details)
   - [4.4 Inside the virtual machine](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-VM-Execution)
5. [Modules and serialized bytecode](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-05-Modules-and-Bytecode)
6. [Built-ins, iterators, and asynchronous work](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-06-Builtins-and-Async)
7. [RegExp, Unicode, and support libraries](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-07-RegExp-and-Unicode)
8. [Embedding, host services, and realms](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-08-Embedding-and-Realms)
9. [Testing, debugging, and contributing](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-09-Tests-and-Contributing)

## A small vocabulary

| Term | Meaning in this project |
| --- | --- |
| Runtime | An engine instance containing shared allocation, atoms, classes, and job state. |
| Context / realm | An execution environment with its own globals and intrinsic objects inside a runtime. The C `JSContext` is the main handle for it. |
| Value | A JavaScript value represented by the C type `JSValue`; it may contain an immediate value or refer to managed storage. |
| Atom | An interned name represented by an engine identifier; used heavily for property and variable names. |
| Shape | Metadata describing an object's prototype and property names/attributes. Property values are stored separately. |
| Bytecode | Engine instructions produced from source and executed by the VM. It is not native machine code. |
| Intrinsic / built-in | Standard objects and functions such as `Array`, `Math`, and `Promise`. |
| Translation unit (TU) | A `.c` file after its included headers have been expanded by the C preprocessor. |
| Ownership | Responsibility for eventually releasing a value, buffer, context, atom, or other resource. |

## Scope and how to use source links

The documented baseline is `main` at **9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54**, reviewed on **2026-10-15**. Source links are pinned to that commit, so they remain useful after later edits. Search by the named function when reading a newer revision. These pages describe implementation behavior, not a promise of complete ECMAScript conformance.

The separate `temporal` and `intl` branches are outside this baseline. Do not assume their implementations, backends, or build options exist on `main` just because a CI command passes an unused variable with a similar name. The regular project manual, [doc/quickjs.texi](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/doc/quickjs.texi), complements this guide with command-line and embedding reference material.

## Suggested reading by task

- **First contribution:** Chapters 1, 2, and 9; then the chapter covering the affected subsystem.
- **Wrong JavaScript result:** Chapters 3, 4, and 6; follow the earliest step where behavior differs.
- **Crash or leak:** Chapter 2, then the resource owner's chapter; check exception cleanup as well as success.
- **Embedding or event-loop integration:** Chapters 2, 5, and 8.
- **Performance change:** Chapter 9, with Chapter 4 for bytecode/dispatch and Chapter 7 for RegExp.

---

[Guide contents](https://github.com/yanjiew1/quickjs/wiki/Code-Guide) · [Next chapter](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-01-Architecture)
