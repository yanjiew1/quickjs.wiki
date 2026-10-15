# 3. 物件與屬性

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-03-Objects-and-Properties)

原始碼基準: [`main` @ 64bf879f](https://github.com/yanjiew1/quickjs/tree/64bf879f422f6a0355a22751d22fe60f13b3f660) · 2026-10-15

## 一個物件包含 metadata 與 values

以 `const point = { x: 1, y: 2 }` 為例，引擎需要表示物件本身、`x` 與 `y` 兩個名稱、它們的 attributes，以及 `1`、`2` 兩個值。這些資料刻意分開存放。

打開 [src/quickjs/internal/object.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/internal/object.h)，先看 `JSObject`、`JSShape`、`JSShapeProperty` 與 `JSProperty`：

| 結構 | 回答什麼問題 |
| --- | --- |
| `JSObject` | 物件屬於哪個 class？用哪個 shape 與 value storage？是否為 exotic object 或 fast array？ |
| `JSShape` | Prototype 和 property layout 是什麼？配置了多少 slots？ |
| `JSShapeProperty` | 某個 slot 的名稱與 descriptor flags 是什麼？ |
| `JSProperty` | Slot 裡放一般 value、getter/setter、variable reference，還是 lazy initialization record？ |

**Prototype** 是找不到 own property 時，還可能繼續查詢的另一個物件。**Descriptor** 描述 writable、enumerable、configurable 或 getter/setter 等特性。**Shape** 讓可共用的 layout metadata 共用；修改 layout 可能需要先準備獨立、可寫的 shape。

Property array 不是永遠都能當成一般 `JSValue` 陣列來讀：裡面是 `JSProperty` unions。解讀 slot 前要先看 shape 上對應的 descriptor flags。

## 名稱如何變成 atom

[src/quickjs/atom.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/atom.c) 管理 interned names：同一個名稱可以重複使用同一個引擎識別碼，避免每次比對完整文字。有些小型非負整數索引名稱有特殊編碼，所以 atom 也不單純是 string pointer。預先定義的 built-in 名稱來自 [src/quickjs/atom-defs.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/atom-defs.h)。

Atom references 同樣有生命週期。名稱從 parse state 移到 bytecode 或物件 metadata 時，要追誰 duplicate、誰 release。

## 追一次 property read

`point.x` 的概念流程如下：

1. 取得 base value `point` 與 property key `x`。
2. 檢查是否存在合適的 own property，並正確解讀 descriptor。
3. 若不存在，依規則繼續查 prototype chain。
4. 若遇到 getter 或特殊物件行為，用正確 receiver 呼叫它。
5. 回傳 owned result，或傳遞 pending exception。

[src/quickjs/object.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/object.c) 是核心 property 機制的 owner；VM 也可能先使用專門的快速路徑，再呼叫一般 helper。[src/quickjs/builtins/proxy.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/proxy.c) 處理 Proxy traps，所以讀取 Proxy property 不等於直接讀一個普通記憶體 slot。Array 與 TypedArray 的數值索引存取也有專門行為。

`point.x = rhs()` 還要保留左邊已建立的 reference，再執行右邊。`rhs()` 可能修改物件、descriptor 或 global binding，因此經過這種呼叫以後，不能假設先前 cached slot pointer 仍安全。VM 的 `js_get_reference_base`、`js_get_reference_value_slot` 與 `js_get_reference_atom` 參與這個區分；第 4 章會連結到 compiler。

## 同名檔案，不同責任

| 檔案 | 負責什麼 |
| --- | --- |
| [src/quickjs/object.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/object.c) | 一般物件儲存、shape、property access 與 mutation 機制。 |
| [src/quickjs/builtins/object.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/object.c) | `Object` constructor、prototype/static methods 與 global-object callbacks。 |
| [src/quickjs/function.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/function.c) | Bytecode function／closure 支援，以及 bound function 呼叫與生命週期。 |
| [src/quickjs/c-function.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/c-function.c) | Native C function 物件、callback calling convention 與 function data。 |
| [src/quickjs/builtins/function.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/function.c) | JavaScript 可見的 `Function` family 行為。 |
| [src/quickjs/bigint.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/bigint.c) | BigInt 儲存與算術支援。 |
| [src/quickjs/builtins/bigint.c](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/bigint.c) | JavaScript 可見的 BigInt 建構與 methods。 |

Constructor 是 JavaScript 中負責建立或初始化 instance 的函式。Class ID 是引擎內部用來 dispatch 的識別碼，不等於 JavaScript 的 `class` 宣告。

## JSObject 裡為什麼有 opaque pointers

像 `struct JSArrayBuffer *array_buffer` 只儲存 pointer。C 在這裡不需要完整的 struct definition；完整定義可以由該 feature 的 [src/quickjs/builtins/array-buffer.h](https://github.com/yanjiew1/quickjs/blob/64bf879f422f6a0355a22751d22fe60f13b3f660/src/quickjs/builtins/array-buffer.h) 擁有。`struct Name *` 本身就能引入或使用 structure tag，不一定需要另外一行 typedef 或 forward declaration。

但若欄位直接**內嵌結構本體**，compiler 就需要完整 layout。因此「所有 built-in 型別都搬出 object.h」不能當成機械式規則，要看實際 field access 與 layout 需求。有真正跨模組使用需求的核心結構，仍應共用。

## 第一次修改物件相關程式

在 `builtins/object.c` 找 method entry table，追一個 callback 如何呼叫 core object helper，再到 `tests/test_builtin.js` 找相關測試。記錄哪一層擁有 **JavaScript 規則**、哪一層擁有**儲存操作**。若多個 API 共用同一條 descriptor 規則，修正通常應放在共用機制；單一 constructor 的參數規則，則應放在該 constructor。

---

[上一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-02-Runtime-and-Memory-zh-TW) · [導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW)
