# 專案 12：Jack 作業系統（OS）設計與運作原理

本資料夾是 Nand2Tetris **Project 12：Building the Operating System** 的實作與測試。  
這個專案用 **Jack 語言** 在 Hack 平台上實作一套小型 OS，提供陣列、字串、數學運算、記憶體配置、螢幕繪圖、字元輸出與鍵盤輸入等功能。

Jack 程式的執行鏈：

```text
Jack 原始碼 → JackCompiler → VM 指令 → VM Translator → Hack 組合語言 → Hack 機器碼
```

OS 本身也是 Jack 程式，編譯後與應用程式一起執行，扮演應用程式與硬體之間的抽象層。

---

## 1. 整體架構與啟動流程

### 模組依賴關係

```text
Sys
├── Memory
├── Math
├── Screen ── Math / Memory
├── Output ── String / Array / Memory
├── Keyboard ── Output / String
└── Main
```

| 模組 | 職責 |
|---|---|
| `Memory` | `peek`、`poke`、`alloc`、`deAlloc` |
| `Array` | 包裝 `Memory.alloc`，支援 `a[i]` |
| `String` | 字元陣列、字串與整數轉換 |
| `Math` | 乘法、除法、平方根、絕對值、最大／最小值 |
| `Screen` | 像素、線、矩形、圓形 |
| `Output` | 字元點陣、游標、換行、退格 |
| `Keyboard` | 按鍵、單字元、單行、整數輸入 |
| `Sys` | 初始化、停止、等待、錯誤處理 |

### `Sys.init` 啟動順序

[`Sys.jack`](Sys.jack) 的 `Sys.init` 是 OS 進入點。VM Translator 的 bootstrap 會設定 `SP = 256`，再呼叫 `Sys.init`：

```text
Memory.init → Math.init → Screen.init → Output.init
→ Keyboard.init → Main.main → Sys.halt
```

順序有意義：`Memory` 必須最先初始化，因為其他模組會使用 `Array.new`／`Memory.alloc`；`Main.main` 返回後由 `Sys.halt` 進入無窮迴圈，避免 CPU 繼續執行未定義內容。

---

## 2. Hack 記憶體地圖

| 位址範圍 | 用途 |
|---|---|
| `0–15` | CPU 暫存器 `R0–R15` |
| `16–255` | VM 靜態變數 |
| `256–2047` | VM 堆疊，`SP` 初始為 256 |
| `2048–16383` | OS heap，由 `Memory.alloc` 管理 |
| `16384–24575` | 螢幕記憶體（512×256，1 bit/pixel） |
| `24576` | 鍵盤記憶體映射 |
| `24577–32767` | 未使用 |

`Memory.init` 把 heap 起點設在 **2048**，避免動態配置覆蓋 VM 堆疊與靜態變數。

---

## 3. 各模組設計

### 3.1 `Math`：用整數運算補足硬體

原始碼：[`Math.jack`](Math.jack)、測試：[`MathTest/`](MathTest/)

Hack CPU 沒有乘、除、平方根指令，因此 `Math` 以軟體實作：

- **`init`**：建立 `twoToThe[0..15]`，內容為 `1, 2, 4, ..., 32768` 的位元遮罩。
- **`bit(x, j)`**：用 `x & twoToThe[j]` 判斷第 `j` 位是否為 1。
- **`multiply(x, y)`**：移位相加。掃描 `y` 的 16 個位元，若第 `j` 位為 1，就把 `x × 2^j` 加到總和；固定 16 次迴圈。
- **`divide(x, y)`**：遞迴倍增除法。先求 `divide(x, 2y)` 的商 `q`，再依餘數決定商為 `2q` 或 `2q+1`，最後依正負號調整。
- **`sqrt(x)`**：從 `2^7` 開始逐位嘗試，若 `(y + 2^j)^2 <= x` 且平方值為正，就保留該位元，最後得到 `floor(sqrt(x))`。
- **`abs`、`max`、`min`**：基本比較與絕對值。

`sqrt(32767) = 181`；`182^2` 已超過 16 位元有號整數上限。

### 3.2 `String`：以字元陣列實作字串

原始碼：[`String.jack`](String.jack)、測試：[`StringTest/`](StringTest/)

欄位：

```text
str    : Array，儲存字元
length : 目前長度
maxLen : 最大容量
```

- `new(maxLength)`：配置字元陣列；`maxLength = 0` 時調整為 1。
- `dispose()`：釋放內部陣列與物件本身。
- `appendChar`、`eraseLastChar`：附加／刪除尾端字元。
- `charAt`、`setCharAt`、`length`：基本存取。
- `intValue()`：處理開頭 `'-'`，逐字元把 ASCII 數字轉成整數，遇到非數字停止。
- `setInt(val)`：先清空長度，負數附加 `'-'`，再用遞迴除以 10 依序輸出各位數。
- `newLine()`、`backSpace()`、`doubleQuote()`：分別回傳 `128`、`129`、`34`，與 `Output`／`Keyboard` 約定一致。

`setInt` 無法安全處理 `-32768`，因為取負值時會溢位。

### 3.3 `Array`：陣列與 heap 的橋樑

原始碼：[`Array.jack`](Array.jack)、測試：[`ArrayTest/`](ArrayTest/)

```text
Array.new(size)  → Memory.alloc(size)
Array.dispose()  → Memory.deAlloc(this)
```

Jack 沒有垃圾回收，程式必須自行呼叫 `dispose()`，否則會造成記憶體洩漏。

> ⚠️ 根目錄的 `Array.jack` 目前是空殼；完整實作在 [`ArrayTest/Array.jack`](ArrayTest/Array.jack)。若要編譯根目錄的完整 OS，需先補回。

### 3.4 `Memory`：free list 記憶體配置器

原始碼：[`Memory.jack`](Memory.jack)、測試：[`MemoryTest/`](MemoryTest/)

- `ram = 0`，因此 `ram[address]` 等同 `RAM[address]`；`peek`／`poke` 直接讀寫記憶體。
- heap 從 `2048` 開始，初始化為一個空閒區塊：

```text
freeList → [ next = 0 ][ length = 14334 ][ payload ... ]
```

空閒區塊 header 有兩個 word：`next`（下一個空閒區塊）與 `length`（可用 word 數）。

**`alloc(size)`**

1. 走訪 free list，尋找 `curr[1] >= size + 2` 的區塊。
2. 剛好夠大：從 free list 移除，長度改為 `size`，回傳 `curr + 2`。
3. 還有剩餘：從尾端切出 `size` 個 word，將大小記在 `block[-1]`，並把原區塊長度減去 `size + 2`。
4. 找不到空間時回傳 `null`。

**`deAlloc(o)`**

由 `o - 2` 找回 header，把區塊以「頭插法」放回 free list：

```text
block = o - 2
block[0] = freeList
freeList = block
```

限制：不做相鄰區塊合併、不檢查重複釋放、不初始化配置內容；切塊邊界也可再檢查，大量配置時可能出現重疊或浪費。

### 3.5 `Screen`：直接操作螢幕記憶體

原始碼：[`Screen.jack`](Screen.jack)、測試：[`ScreenTest/`](ScreenTest/)

螢幕映射在 `16384–24575`，每列 32 個 word，每個 word 16 個像素。

像素位址：

```text
addr = 16384 + y * 32 + x / 16
bit  = x & 15
```

- `init`：建立 16 個位元遮罩，預設顏色為黑。
- `clearScreen`：把 8192 個螢幕 word 寫成 0。
- `setColor`：切換黑／白。
- `drawPixel`：用 OR 設定位元、用 AND NOT 清除位元。
- `drawLine`：水平與垂直線走快速路徑；斜線用 `diff` 累積誤差，決定往 x 或 y 前進。
- `drawRectangle`：逐列畫水平線，因此是實心矩形。
- `drawCircle`：對每個 `dy` 計算 `dx = sqrt(r² - dy²)`，畫水平掃描線填滿圓形。`r > 181` 時直接返回，避免 `r²` 溢位。

### 3.6 `Output`：字元點陣與文字游標

原始碼：[`Output.jack`](Output.jack)、測試：[`OutputTest/`](OutputTest/)

每個字元是 **8×11 像素**，螢幕可容納 64 個字元 × 23 列。

文字位址：

```text
addr = 16384 + cursorY * 352 + cursorX / 2
```

- 每列文字高 11 像素，每像素列 32 個 word，因此 `11 × 32 = 352`。
- 每個 word 放兩個 8 像素寬的字元；偶數 `cursorX` 寫低 8 位元，奇數寫高 8 位元。
- `printChar` 把字元點陣的 11 列依序寫入螢幕，寫完後游標右移；到 64 自動換行。
- `printString` 逐字元呼叫 `printChar`。
- `printInt` 用 `String.new(6)` 轉成字串後輸出。
- `println` 換列；超過第 22 列回到第 0 列，**不捲動畫面**。
- `backSpace` 把游標倒退、印空白蓋掉字元，再退回前一格。

> ⚠️ 目前 `Output.jack` 缺少 `initMap`、`create`、`getMap`。`init` 會呼叫 `initMap`，`printChar` 會呼叫 `getMap`，因此字元輸出尚未完整。需補回這三個函式才能通過 `OutputTest`。

### 3.7 `Keyboard`：記憶體映射輸入

原始碼：[`Keyboard.jack`](Keyboard.jack)、測試：[`KeyboardTest/`](KeyboardTest/)

鍵盤映射在 `24576`：沒按鍵時為 0，有按鍵時為 ASCII 碼（Enter = 128、Backspace = 129）。

- `keyPressed()`：直接讀取 `Memory.peek(24576)`。
- `readChar()`：等待按鍵 → 取得按鍵 → 等待放開 → 回顯字元。
- `readLine(message)`：先印提示，建立容量 64 的字串，逐字元讀取；Enter 換行回傳，Backspace 刪除最後一字，其他字元附加。
- `readInt(message)`：讀一整行後交給 `String.intValue()`。

這是忙等（busy waiting）輸入，實作簡單但會佔用 CPU。

### 3.8 `Sys`：系統服務

原始碼：[`Sys.jack`](Sys.jack)、測試：[`SysTest/`](SysTest/)

- `init()`：依序初始化各模組，呼叫 `Main.main`，最後 `halt`。
- `halt()`：`while (true) {}`，程式結束後停在無窮迴圈。
- `wait(duration)`：以雙層忙等迴圈延遲；內層固定 50 次，實際時間取決於 CPU 與模擬器速度。
- `error(code)`：輸出 `ERR` 與錯誤碼後停止系統。

---

## 4. 測試與預期結果

| 測試 | 驗證重點 | 預期結果 |
|---|---|---|
| [`MathTest/`](MathTest/) | 乘、除、平方根、max/min/abs | `6, -180, -18000, -18000, 0, 3, -3000, 0, 3, 181, 123, 123, 27, 32767` |
| [`ArrayTest/`](ArrayTest/) | 配置、寫入、釋放、重用 | `RAM[8000..8003] = 222, 122, 100, 10` |
| [`MemoryTest/`](MemoryTest/) | `peek`／`poke`、配置不重疊、釋放後重用 | `RAM[8000..8005] = 333, 334, 222, 122, 100, 10` |
| [`ScreenTest/`](ScreenTest/) | 線、矩形、圓形、顏色 | [預期畫面](ScreenTest/ScreenTestOutput.gif) |
| [`OutputTest/`](OutputTest/) | 字元集、游標、換行、退格 | [預期畫面](OutputTest/OutputTestOutput.gif) |
| [`StringTest/`](StringTest/) | 字串操作與整數轉換 | [預期畫面](StringTest/StringTestOutput.gif) |
| [`KeyboardTest/`](KeyboardTest/) | 按鍵、單字元、單行、整數輸入 | [互動式畫面](KeyboardTest/KeyboardTestOutput.png) |
| [`SysTest/`](SysTest/) | `Sys.wait` 約 2 秒延遲 | 按下按鍵後約 2 秒顯示訊息 |

`MemoryTest/README.txt` 也提供錯誤診斷，例如：

- `RAM[8003] = 123`：`b` 與 `a` 拿到相同位址。
- `RAM[8004] = 101`／`110`／`111`：`c` 與 `a`／`b` 重疊。
- `RAM[8005] = 11`：新配置的 `b` 與 `c` 重疊。

`MemoryTest/MemoryDiag/` 會用 `RAM[17000]` 記錄測試步驟，方便定位失敗位置。

---

## 5. 完成度與已知限制

| 模組 | 狀態 | 說明 |
|---|---|---|
| `Math` | ✅ 完成 | 乘、除、平方根、abs/max/min |
| `String` | ✅ 完成 | 字串操作與整數轉換 |
| `Array` | ⚠️ 待補 | 根目錄是空殼，完整版在 `ArrayTest/Array.jack` |
| `Memory` | ✅ 可用 | free list；未做碎片合併，切塊邊界可再檢查 |
| `Screen` | ✅ 完成 | 像素、線、矩形、圓形 |
| `Output` | ⚠️ 待補 | 缺 `initMap`、`create`、`getMap` |
| `Keyboard` | ✅ 完成 | 按鍵、單行、整數輸入 |
| `Sys` | ✅ 完成 | 初始化、halt、wait、error |

其他限制：

- `Math.divide` 未處理除以 0，極大除數可能溢位。
- `Math.sqrt` 只支援非負整數。
- `String.setInt` 無法處理 `-32768`；`intValue` 沒有溢位檢查。
- `Memory` 不做碎片合併，也不檢查重複釋放。
- `Output.println` 不捲動畫面，超過第 22 列會回到第 0 列。
- `Sys.wait` 不是精確計時。

---

## 6. 結論

這個專案展示了幾個重要的系統程式設計概念：

- 用記憶體映射包裝硬體：`Memory.peek/poke`、`Screen.drawPixel`、`Keyboard.keyPressed`。
- 用軟體補足硬體不足：Hack 沒有乘除法，`Math` 以移位與遞迴實作。
- 用 free list 管理動態記憶體，支撐 `Array`、`String` 等物件。
- 以抽象層疊加：`Output → String → Array → Memory`。
- 用 `.tst`／`.cmp` 測試驗證各模組行為。

目前主要待補項目是根目錄的 `Array` 實作，以及 `Output` 的 `initMap`／`create`／`getMap`。補齊後即可完整支撐 Project 12 的測試。

---

## 7. 參考資料

- [Nand2Tetris Project 12](https://www.nand2tetris.org/project12)
- 《The Elements of Computing Systems》第 12 章：Operating System
- 各測試資料夾內的 `.tst`、`.cmp` 與 `README`
