# 4.3 讀懂 bytecode 與 metadata

[第 4 章概覽](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## 指令是 bytes，不是原始碼行

Bytecode 是 byte stream。一個 instruction 先有一個 byte 的 opcode，後面可能接 operands。VM 要知道該 opcode 的 format 與 size，才能找到下一個 instruction；不能假設每次只前進一個 byte。

[src/quickjs/opcode-defs.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/opcode-defs.h) 是共用定義清單。[src/quickjs/internal/bytecode.h](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/internal/bytecode.h) 用它建立 `OP_*` identifiers 並定義 `JSOpCode`；[src/quickjs/bytecode-format.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/bytecode-format.c) 則產生描述 sizes、stack effects 與 operand formats 的 `opcode_info`。啟用 dump 時，entry 另外包含可列印的名稱。

例如 `DEF(push_i32, 5, 0, 1, i32)` 表示五個 bytes 的指令：一個 opcode 加四個 bytes 的 signed integer operand，不 pop value、push 一個 value。`get_arg0` 則把 argument index 編進 opcode，不需要額外的 index operand。

Dumper 可能印出 `get_arg0 0: x` 或 `push_1 1`；顯示的 `0`、名稱與 `1` 是解釋資訊，不一定代表 stream 裡還有那些額外 bytes。

## 實際擷取的四個 bytes 函式

以下程式使用指定來源版本與預設 short opcodes：

```js
function addOne(x) { return x + 1; }
```

真正的 function body bytes 是 `da bf 9b 28`。以下用 `x = 41` 的呼叫示範解碼，stack 由底到頂列出：

| Byte offset | Hex | Instruction | 執行後的 stack |
| ---: | --- | --- | --- |
| 0 | `da` | `get_arg0` | `[41]` |
| 1 | `bf` | `push_1` | `[41, 1]` |
| 2 | `9b` | `add` | `[42]` |
| 3 | `28` | `return` | `[]`，把 `42` 移交為 return value。 |

這些 bytes 直接從函式的 `JSFunctionBytecode.byte_code_buf` 取得，分析出的 `stack_size` 為 2；不包含外層 script 指令與其他 function metadata。不要把這些 opcode 數值寫死在 embedder，後續版本或配置可能改變 encoding。

## Relative branch 要先確認起算點

使用這個函式：

```js
function choose(x) {
    if (!x) return 1;
    return x + 1;
}
```

最終 bytes 是 `da f4 03 bf 28 da bf 9b 28`：

| Offset | Instruction／bytes | 意義 |
| ---: | --- | --- |
| 0 | `get_arg0` | Push `x`。 |
| 1–2 | `if_true8`，operand 為 `03` | Pop condition；truthy 時跳躍。 |
| 3 | `push_1` | Falsy 路徑的 return value。 |
| 4 | `return` | 回傳 1。 |
| 5 | `get_arg0` | Truthy 路徑開始。 |
| 6 | `push_1` | Push 1。 |
| 7 | `add` | 計算 `x + 1`。 |
| 8 | `return` | 回傳結果。 |

進入 conditional handler 時，dispatch 已消耗 opcode，因此 `pc` 指向 offset 2 的 **operand**。Signed displacement 3 得到 target `2 + 3 = 5`；不是從 opcode address，也不是從整個 instruction 結束處起算。Dumper 顯示解析後的目的地 `5`，不是只印 raw operand `3`。

兩個 bytes 的 conditional、三個 bytes 的 `goto16` 與五個 bytes 的 general jumps，也提醒我們要區分 instruction byte length 與 displacement width。向後的 signed displacement 可以實作 loops；計算位置前，先讀具體 handler 與 backend relocation code。

## 指令 stream 周圍還有哪些資料

`JSFunctionBytecode` 不只包含 opcodes：

| Metadata | 為什麼需要 |
| --- | --- |
| `arg_count`、`var_count` | Argument／local storage 需求。 |
| `stack_size` | Stack analysis 求得的最大 operand depth。 |
| `cpool` | 不方便直接放進 instruction operands 的值，也包含 child function bytecode。 |
| `closure_var`、`closure_var_count` | 本函式如何從外層取得 bindings。 |
| `vardefs`、`var_ref_count` | Variable metadata，以及本 frame 被捕捉變數所需的 cells。 |
| `realm` | 編譯函式使用哪個 context 的 intrinsics／global environment。 |
| Debug source 與 `pc2line` | 把 instruction positions 對應回 source coordinates。 |

Atom operand 對應引擎的 interned-name 機制；constant-pool operand 則是本函式 pool 的 index，兩者都不是把任意 C pointer 塞進 instruction。Function object 另外提供第 4.2 節的 runtime captured-reference array。

## Temporary opcodes 與 source coordinates

Compiler 的 temporary instructions 包含 scope／name operations、labels 與 `line_num` markers，不是每個都會留在 VM stream。這個設計讓 temporary opcode numbers 與 compact opcode numbers 重疊，所以 metadata 的選擇依 compilation stage 而異；`short_opcode_info` 處理相應 mapping。把 pass-1 buffer 當成最終 compact bytecode 解碼，可能得到完全錯誤的結果。

雖然歷史名稱叫 `OP_line_num`，`emit_source_pos` 寫進去的其實是 **source buffer 的 byte offset**。因此 pass dump 的 `line_num 32` 不一定代表人看的第 32 行。Backend 把 source positions 轉成最終壓縮的 `pc2line` 資料；[find_line_num](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/bytecode-format.c#L193) 再為 diagnostics 還原 source line 與 column。

Source position 不等於 branch destination。改寫指令時，兩者都可能變動，優化後必須各自保持一致。

## Serialization 是另一層格式

前面的 raw function bytes 不是完整 `JS_WriteObject` 輸出。[src/quickjs/serialization/writer.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/serialization/writer.c) 寫入 atoms、constants、function metadata 與 bytecode records，[src/quickjs/serialization/reader.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/src/quickjs/serialization/reader.c) 再重建；serialization version 在 `serialization/format.h`。

`bc_byte_swap` 依格式轉換需要調整的 multi-byte instruction operands，以處理 endianness；沒有 operand 的 compact single-byte instruction 不需要交換。但這不表示所有引擎版本或 feature configurations 都互通，也不表示未信任的可執行 bytecode 已被驗證成安全的來源程式。第 5 章說明 module／serialization 的邊界。

## 製作本頁時發現的 diagnostic 問題

原基準的 `dump_byte_code` 配置 label-marker array 後，沒有檢查失敗就使用它；以受控 allocation failure，已在 ASan 重現 NULL dereference。一般 build 不會編入這條 dump-only 路徑。這次修正移植 QuickJS-NG 的 optional-label fallback，再改用 non-throwing allocation，避免覆寫原本的 exception；native regression 測試 failure 與 recovery，也檢查完整 dump-enabled build。

GCC 14 另外警告 `line_num` 可能未初始化，讓 dump-enabled build 在 `CONFIG_WERROR=y` 下失敗。不過原本 read 由 bytecode record 存在與否保護，單憑 warning 不能證明 runtime 有未初始化讀取；這次已明確初始化 baseline。這些是 diagnostic-path 修正，不改變 JavaScript bytecode semantics。

受控測試在 [tests/test_bytecode_dump.c](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/tests/test_bytecode_dump.c)。2026-10-15 檢查時，原版 QuickJS `84e723f1` 仍沒有 allocation guard，QuickJS-NG `9b061718` 則保留 [Charlie Gordon 的修改](https://github.com/quickjs-ng/quickjs/commit/5797f2a7167f6178b48932c0002282f787746b6d) 加入的 fallback。本地修正也保護 exception state，不只是避免 crash。

---

[上一節](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope-zh-TW) · [第 4 章概覽](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW) · [下一節](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-VM-Execution-zh-TW)
