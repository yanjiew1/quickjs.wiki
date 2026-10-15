# 程式碼導讀

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [English](https://github.com/yanjiew1/quickjs/wiki/Code-Guide)

原始碼基準: [`main` @ 9c00c24a](https://github.com/yanjiew1/quickjs/tree/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54) · 2026-10-15

## 這份導讀是給誰看的

這是一份寫給**完全沒讀過本專案程式碼**、想瞭解它並參與貢獻或維護的開發者的入門文件。不需要先知道 QuickJS 的架構；具備一些 JavaScript 與基礎 C 語言知識會比較容易閱讀。本專案特有的資料結構、巨集與資源 ownership，會先解釋，再用來說明程式。

JavaScript 引擎是一個接收 JavaScript 並讓它執行的程式。這裡的引擎主要用 C 撰寫。`qjs` 是使用引擎的命令列應用程式；引擎也可以連結進其他應用程式。提供檔案、計時器等外部服務的 C 應用程式，稱為 **host（宿主）**或 **embedder（嵌入者）**。

這份文件說明的是**本 repository 的模組化版本**，不是 Bellard 原版單一大檔的檔案地圖，也不是 QuickJS-NG 的原始碼地圖。即使函式同名，所在位置與實作也可能不同。

## 先看一次完整旅程

執行 `./qjs example.js` 時，大致會經過下列步驟：

1. 命令列應用程式建立引擎的 runtime 與 context。
2. 讀入原始碼文字，要求引擎進行求值。
3. lexer 辨認 token；parser 辨認語法結構並產生初步指令。
4. compiler backend 解析名稱與跳躍位置，建立可執行的 bytecode。
5. VM 執行指令，依需要呼叫物件、型別轉換與內建物件的 helper。
6. host 執行待處理的非同步 jobs 與事件，最後釋放資源。

後面的章節會逐步展開這條路徑。第一次建議依序閱讀第 1 至 4 章，再依正在修改的功能回頭查第 5 至 8 章。第 9 章則介紹如何開始一個可以驗證的小型修改。

## 章節

1. [架構與第一步](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-01-Architecture-zh-TW)
2. [Runtime、值與記憶體](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-02-Runtime-and-Memory-zh-TW)
3. [物件與屬性](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-03-Objects-and-Properties-zh-TW)
4. [從 JavaScript 文字到執行](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-and-VM-zh-TW)
   - [4.1 Compiler passes 與指令產生](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Compiler-Passes-zh-TW)
   - [4.2 變數 scope、binding 與 closure](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Variable-Scope-zh-TW)
   - [4.3 讀懂 bytecode 與 metadata](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-Bytecode-Details-zh-TW)
   - [4.4 VM 內部執行流程](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-04-VM-Execution-zh-TW)
5. [模組與位元組碼序列化](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-05-Modules-and-Bytecode-zh-TW)
6. [內建物件、迭代器與非同步工作](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-06-Builtins-and-Async-zh-TW)
7. [RegExp、Unicode 與支援函式庫](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-07-RegExp-and-Unicode-zh-TW)
8. [嵌入、宿主服務與 realm](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-08-Embedding-and-Realms-zh-TW)
9. [測試、除錯與貢獻流程](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-09-Tests-and-Contributing-zh-TW)

## 先認識幾個名詞

| 名詞 | 在本專案中的意思 |
| --- | --- |
| Runtime | 一個引擎執行個體，包含共用的配置器、atom、class 與 job 狀態。 |
| Context / realm | 同一 runtime 中，具有自己 globals 與 intrinsic objects 的執行環境；C 端主要透過 `JSContext` 操作。 |
| Value | 以 C 型別 `JSValue` 表示的 JavaScript 值，可以直接包含資料，也可以指向引擎管理的儲存空間。 |
| Atom | 被 intern 的名稱，以引擎識別碼表示；屬性名稱與變數名稱大量使用它。 |
| Shape | 物件 prototype、屬性名稱及屬性旗標的 metadata；實際屬性值另外儲存。 |
| Bytecode（位元組碼） | 由原始碼產生、交給 VM 執行的引擎指令，不是 CPU 原生機器碼。 |
| Intrinsic / built-in | `Array`、`Math`、`Promise` 等標準物件與函式。 |
| Translation unit（TU，編譯單元） | 一個 `.c` 檔經過前處理、展開所引用 header 後的編譯單位。 |
| Ownership | 誰負責最終釋放某個值、buffer、context、atom 或其他資源。 |

## 文件範圍與原始碼連結

本導讀以 `main` 的 **9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54** 為基準，檢視日期為 **2026-10-15**。原始碼連結固定到這個 commit，避免後續修改讓連結指向不同實作；閱讀新版時，可以用文中提供的函式名稱搜尋。這是實作導讀，不代表對完整 ECMAScript 相容性的保證。

另外的 `temporal` 與 `intl` branches 不在這個基準的說明範圍內。不能只因 CI 傳入同名但未使用的變數，就認為 `main` 具有那些實作、backend 或建置選項。專案原有手冊 [doc/quickjs.texi](https://github.com/yanjiew1/quickjs/blob/9c00c24a4c4cb47dc8ce586a8447d37e30fe3b54/doc/quickjs.texi) 則可搭配查詢命令列與 embedding API 的使用方式。

## 依工作選擇閱讀路線

- **第一次貢獻：**先讀第 1、2、9 章，再讀修改對象的章節。
- **JavaScript 結果錯誤：**讀第 3、4、6 章，找出行為最早發生差異的位置。
- **Crash 或 memory leak：**先讀第 2 章與資源所屬模組，成功及例外路徑都要檢查。
- **嵌入或事件迴圈整合：**讀第 2、5、8 章。
- **效能修改：**讀第 9 章；bytecode 與 dispatch 搭配第 4 章，RegExp 搭配第 7 章。

---

[導讀目錄](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-zh-TW) · [下一章](https://github.com/yanjiew1/quickjs/wiki/Code-Guide-01-Architecture-zh-TW)
