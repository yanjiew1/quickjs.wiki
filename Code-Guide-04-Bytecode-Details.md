# 4.3 Reading bytecode and its metadata

[Chapter 4 overview](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM) · [繁體中文](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details-zh-TW)

Source baseline: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## Instructions are bytes, not source lines

Bytecode is a byte stream. An instruction begins with a one-byte opcode and may be followed by operands. To find the next instruction, the VM must know that opcode's format and size; advancing one byte per instruction is wrong when operands are present.

[src/quickjs/opcode-defs.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/opcode-defs.h) is the shared definition list. [src/quickjs/internal/bytecode.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/bytecode.h) uses it to construct `OP_*` identifiers and defines `JSOpCode`. [src/quickjs/bytecode-format.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/bytecode-format.c) constructs `opcode_info`, which describes sizes, stack effects, and operand formats. With dumping enabled, entries also carry a printable name.

For example, `DEF(push_i32, 5, 0, 1, i32)` means a five-byte instruction: one opcode plus a four-byte signed integer operand. It pops zero values and pushes one. For `get_arg0`, the argument index is already encoded in the opcode, so the instruction needs no separate index operand.

The dumper may print `get_arg0 0: x` or `push_1 1`. The displayed `0`, name, and `1` explain the instruction; they are not necessarily extra bytes in the stream.

## A measured four-byte function

For the pinned source and its default short opcodes:

```js
function addOne(x) { return x + 1; }
```

The actual function body bytes are `da bf 9b 28`. This table decodes them; the stack is shown bottom to top for a call with `x = 41`:

| Byte offset | Hex | Instruction | Stack afterward |
| ---: | --- | --- | --- |
| 0 | `da` | `get_arg0` | `[41]` |
| 1 | `bf` | `push_1` | `[41, 1]` |
| 2 | `9b` | `add` | `[42]` |
| 3 | `28` | `return` | `[]`; transfers `42` as the return value |

These bytes were extracted from the function's `JSFunctionBytecode.byte_code_buf`, and its computed `stack_size` was 2. They exclude the enclosing script's instructions and all function metadata. Do not hardcode these opcode numbers into an embedder: a future revision or configuration can change the encoding.

## Relative branches: identify the origin precisely

Use this function:

```js
function choose(x) {
    if (!x) return 1;
    return x + 1;
}
```

Its final bytes are `da f4 03 bf 28 da bf 9b 28`:

| Offset | Instruction / bytes | Meaning |
| ---: | --- | --- |
| 0 | `get_arg0` | Push `x`. |
| 1–2 | `if_true8`, operand `03` | Pop the condition; jump if it is truthy. |
| 3 | `push_1` | Falsy path's return value. |
| 4 | `return` | Return 1. |
| 5 | `get_arg0` | Truthy path begins. |
| 6 | `push_1` | Push 1. |
| 7 | `add` | Compute `x + 1`. |
| 8 | `return` | Return the result. |

At the conditional handler's entry, `pc` points to the **operand** at offset 2, because dispatch has consumed the opcode. Its signed displacement 3 produces target `2 + 3 = 5`. The origin is not the opcode address or the address after the whole instruction. The dumper displays the resolved destination `5`, not merely the raw operand `3`.

The two-byte conditional, three-byte `goto16`, and five-byte general jumps make it important to distinguish an instruction's byte length from the displacement's width. Signed backward displacements implement loops. Read the concrete handler and backend relocation code before doing offset arithmetic.

## What surrounds the instruction stream

A `JSFunctionBytecode` record contains more than opcodes:

| Metadata | Why it is needed |
| --- | --- |
| `arg_count`, `var_count` | Argument/local storage requirements. |
| `stack_size` | Maximum operand depth found by stack analysis. |
| `cpool` | Values that do not fit conveniently into instruction operands, including child function bytecode. |
| `closure_var`, `closure_var_count` | How this function receives bindings from outside. |
| `vardefs`, `var_ref_count` | Variable metadata and cells needed for this frame's captured variables. |
| `realm` | Context whose intrinsics/global environment the compiled function uses. |
| Debug source and `pc2line` | Mapping instruction positions to source coordinates. |

An atom operand refers to the engine's interned-name machinery; a constant-pool operand indexes this function's pool. Neither is an arbitrary C pointer encoded into the instruction. The function object supplies the runtime captured-reference array described in Chapter 4.2.

## Temporary opcodes and source coordinates

The compiler's temporary instructions include scope/name operations, labels, and `line_num` markers. They do not all survive into the VM stream. Temporary opcode numbers overlap compact opcode numbers in this design, so the metadata selection depends on the compilation stage; `short_opcode_info` handles the relevant mapping. Decoding a pass-1 buffer as final compact bytecode can produce nonsense.

Despite its historical name, `OP_line_num` is emitted by `emit_source_pos` with a **byte offset into the source buffer**. In a pass dump, `line_num 32` need not mean human line 32. The backend transforms source positions into the final compressed `pc2line` data; [find_line_num](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/bytecode-format.c#L193) recovers source line and column information for diagnostics.

Source positions are not branch destinations. Both can change when instructions are rewritten, and both must remain consistent after an optimization.

## Serialization is another format layer

The raw function bytes above are not a complete `JS_WriteObject` output. [src/quickjs/serialization/writer.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/serialization/writer.c) writes records containing atoms, constants, function metadata, and bytecode; [src/quickjs/serialization/reader.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/serialization/reader.c) reconstructs them. The serialization version lives in `serialization/format.h`.

`bc_byte_swap` changes the appropriate multi-byte instruction operands for endianness conversion. Compact one-byte instructions need no operand swapping. This mechanism does not make every engine revision or feature configuration mutually compatible, nor does it turn untrusted executable bytecode into verified source code. Chapter 5 covers the module/serialization boundary.

## Diagnostic issues found while preparing this page

The original baseline's `dump_byte_code` allocated a label-marker array and then used it without checking failure. A controlled allocation failure reproduced a NULL dereference under ASan. The normal build compiles this dump-only path out. The fix adapts QuickJS-NG's optional-label fallback and uses non-throwing allocation so diagnostics preserve an existing exception. A native regression covers failure and recovery; a full dump-enabled build was also checked.

GCC 14 additionally warned that `line_num` might be uninitialized, preventing a dump-enabled build with `CONFIG_WERROR=y`. Its reads were guarded by the presence of a bytecode record, so that warning alone did not prove a runtime uninitialized read. The baseline is now initialized explicitly. These are diagnostic-path fixes, not changes to JavaScript bytecode semantics.

The controlled test is [tests/test_bytecode_dump.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_bytecode_dump.c). On 2026-10-15, upstream QuickJS `84e723f1` still lacked the allocation guard, while QuickJS-NG `9b061718` retained the fallback introduced by [Charlie Gordon’s change](https://github.com/quickjs-ng/quickjs/commit/5797f2a7167f6178b48932c0002282f787746b6d). The local repair also preserves exception state rather than merely avoiding the crash.

---

[Previous detail](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope) · [Chapter 4 overview](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM) · [Next detail](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-VM-Execution)
