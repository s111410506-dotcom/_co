# 專案 12：Jack 作業系統（OS）設計與運作原理

本資料夾是 Nand2Tetris **Project 12** 的實作與測試。目標是在 Hack 平台上用 **Jack 語言** 寫一套小型作業系統，提供數學運算、字串、陣列、記憶體管理、螢幕繪圖、文字輸出與鍵盤輸入。

Jack → JackCompiler → VM → VM Translator → ASM → Assembler → Hack 機器碼。OS 本身也是 Jack 程式，會和應用程式一起編譯執行。

---

## 1. 啟動流程

VM bootstrap 先設 `SP = 256`，再呼叫 `Sys.init`：

```jack
Memory.init → Math.init → Screen.init → Output.init → Keyboard.init
→ Main.main → Sys.halt
```

順序有意義：`Memory` 先建立 heap，其他模組才能配置物件；`Output` 依賴 `String`／`Array`／`Memory`；`Keyboard` 的輸入會回顯到 `Output`；`Main.main` 結束後用 `Sys.halt` 停在無窮迴圈。

---

## 2. 記憶體地圖

| 位址 | 用途 |
|---|---|
| `0–15` | CPU 暫存器 `R0–R15` |
| `16–255` | VM static |
| `256–2047` | VM stack，`SP` 初始 256 |
| `2048–16383` | OS heap，由 `Memory.alloc` 管理 |
| `16384–24575` | 螢幕，512×256 像素，1 bit/pixel，32 word/列 |
| `24576` | 鍵盤輸入 |
| `24577–32767` | 未使用 |

---

## 3. 模組職責

| 模組 | 職責 |
|---|---|
| `Math` | 乘法、除法、平方根、abs/max/min |
| `String` | 字元陣列、字串與整數轉換 |
| `Array` | 包裝 `Memory.alloc`／`deAlloc` |
| `Memory` | RAM 讀寫與 heap 配置 |
| `Screen` | 像素、線、矩形、圓形繪圖 |
| `Output` | 字元點陣輸出與游標管理 |
| `Keyboard` | 按鍵讀取與輸入輔助 |
| `Sys` | 初始化、停止、延遲、錯誤 |

---

## 4. 設計與運作原理

### `Math`

- `init` 建立 `twoToThe[0..15] = 1,2,4,...`，最後一個在 16 位元有號整數中是 `-32768`，但仍可當位元遮罩。
- `bit(x,j)` 用 `x & twoToThe[j]` 判斷第 j 位是否為 1。
- `multiply`：掃描 `y` 的 16 個位元，若為 1 就累加 `x << j`；固定 16 次迴圈，正負數都適用。
- `divide`：遞迴倍增。先求 `q = divide(x, 2y)`，再由 `2q`、`2q+1` 組出商，最後處理正負號。
- `sqrt`：從 `2^7` 往下逐位試探，若 `(y + 2^j)^2 <= x` 且未溢位就保留該位元，得到 `floor(sqrt(x))`。
- `abs/max/min` 直接比較。

### `String`

- 欄位：`str`（Array）、`length`、`maxLen`。
- `new(maxLength)` 配置字元陣列；`new(0)` 會改成容量 1。
- `appendChar` 只在容量未滿時寫入；`eraseLastChar` 只把 `length` 減一。
- `intValue` 處理開頭 `-`（ASCII 45），逐字元把 `'0'`（48）～`'9'` 轉成數值，遇到非數字就停止。
- `setInt` 先處理負號，再用 `setIntHelper` 遞迴除以 10，由高位到低位附加字元。
- 特殊字元：`newLine = 128`、`backSpace = 129`、`doubleQuote = 34`。

### `Array`

`Array.new(size)` 呼叫 `Memory.alloc(size)`，`dispose()` 呼叫 `Memory.deAlloc(this)`。Jack 的 `a[i]` 本質是「基底位址 + i」，沒有垃圾回收，必須自行釋放。

> ⚠️ 根目錄 `Array.jack` 目前是空殼，完整實作在 `ArrayTest/Array.jack`。

### `Memory`

- `ram = 0`，所以 `ram[address]` 就是 `RAM[address]`；`peek`／`poke` 不檢查邊界。
- 第一個空閒區塊從 2048 開始：`next = 0`、`length = 14334`（16384−2048−2）。
- 空閒區塊 header 有兩個 word：`[next][length]`，payload 從 `block+2` 開始。
- `alloc(size)` 走訪 free list，找 `length >= size + 2` 的區塊：
  - 剛好夠大：從列表移除，回傳 `curr + 2`。
  - 有剩餘：從尾端切出，大小寫在 `block[-1]`，原長度減 `size + 2`。
- `deAlloc(o)` 用 `o - 2` 找回 header，頭插回 free list；不合併相鄰區塊。
- 限制：不做碎片合併、不檢查重複釋放、不初始化記憶體；切塊邊界與剩餘區塊相差 2 個 word，值得再驗證。

### `Screen`

- 像素 `(x,y)` 的位址：`16384 + y*32 + x/16`，bit 為 `x & 15`。
- `color = true` 用 OR 設位元（黑），`false` 用 AND NOT 清位元（白）。
- `clearScreen` 把 8192 個螢幕 word 清為 0。
- `drawLine`：水平／垂直有快速路徑；一般斜線用 `diff` 累積誤差決定往 x 或 y 前進，概念接近 Bresenham/DDA。
- `drawRectangle` 逐列畫水平線，因此是**實心矩形**。
- `drawCircle` 對每個 `dy` 算 `dx = sqrt(r² − dy²)`，畫水平掃描線；`r > 181` 直接回傳以避免溢位。

### `Output`

- 字元大小 8×11 像素，螢幕可容納 64×23 個字元。
- 文字座標轉成螢幕位址：`16384 + cursorY*352 + cursorX/2`；偶數 X 寫低 byte，奇數 X 寫高 byte。
- `printChar` 取字元的 11 列點陣，逐列寫入，列間距 32 word。
- `printString` 逐字元呼叫 `printChar`；`printInt` 先用 `String.setInt` 轉字串再輸出。
- `println` 換行，到第 22 列後回到第 0 列，不捲動畫面。
- `backSpace` 往回移一格、印空白蓋掉、再移回前一格。
- ⚠️ 目前缺少 `initMap`、`create`、`getMap`，但 `init` 與 `printChar` 會呼叫它們，字元輸出無法完整運作。

### `Keyboard`

- `keyPressed()` 直接讀 `Memory.peek(24576)`；0 表示沒按鍵。
- `readChar()` 等待按下、記錄按鍵、等待放開，再回顯字元。
- `readLine(message)` 輸出提示、建立 `String.new(64)`，逐字元讀取；Enter 回傳，Backspace 刪除最後一字元。
- `readInt(message)` 呼叫 `readLine` 後用 `String.intValue` 轉整數。
- 使用忙等（busy waiting），會佔用 CPU。

### `Sys`

- `init`：依序初始化所有模組，呼叫 `Main.main`，最後 `halt`。
- `halt`：無窮迴圈。
- `wait(duration)`：兩層空迴圈延遲；沒有硬體計時器，時間不精確。
- `error(code)`：印出 `ERR<code>` 後停止。

---

## 5. 模組合作範例

- `Output.printInt` → `String.setInt` → `String.appendChar` → `Output.printChar` → `getMap` → `Memory.poke`。
- `Screen.drawCircle` → `Math.sqrt` → `Screen.drawLine` → `Screen.drawPixel` → `Memory.poke`。
- `Keyboard.readInt` → `readLine` → `readChar` → `Memory.peek(24576)`／`Output.printChar` → `String.intValue`。

---

## 6. 測試與驗證

各測試資料夾含 `Main.jack`、OS 類別副本、`Main.vm`、`.tst`／`.cmp`，部分附預期畫面。

| 測試 | 驗證重點 | 預期結果 |
|---|---|---|
| [`MathTest`](MathTest/) | 乘除、sqrt、abs/max/min | `6, -180, -18000, -18000, 0, 3, -3000, 0, 3, 181, 123, 123, 27, 32767` |
| [`ArrayTest`](ArrayTest/) | 配置、寫入、釋放、重用 | `RAM[8000..8003] = 222, 122, 100, 10` |
| [`MemoryTest`](MemoryTest/) | `peek/poke`、不重疊、重用 | `RAM[8000..8005] = 333, 334, 222, 122, 100, 10` |
| [`ScreenTest`](ScreenTest/) | 線、矩形、圓、顏色 | [`ScreenTestOutput.gif`](ScreenTest/ScreenTestOutput.gif) |
| [`OutputTest`](OutputTest/) | 字元集、游標、換行、退格 | [`OutputTestOutput.gif`](OutputTest/OutputTestOutput.gif) |
| [`StringTest`](StringTest/) | 字串操作與整數轉換 | [`StringTestOutput.gif`](StringTest/StringTestOutput.gif) |
| [`KeyboardTest`](KeyboardTest/) | 按鍵、回顯、讀行、讀整數 | [`KeyboardTestOutput.png`](KeyboardTest/KeyboardTestOutput.png) |
| [`SysTest`](SysTest/) | `Sys.wait(2000)` | 約 2 秒後印出訊息 |

`MemoryTest/MemoryDiag/README.html` 說明如何用 `RAM[17000]` 定位配置或釋放失敗的步驟。

---

## 7. 目前狀態與限制

| 模組 | 狀態 |
|---|---|
| `Math`、`String`、`Screen`、`Keyboard`、`Sys` | 已實作 |
| `Memory` | 可用，但未合併碎片，切塊邊界需再確認 |
| `Array` | 根目錄空殼，完整版在 `ArrayTest/Array.jack` |
| `Output` | 缺 `initMap`／`create`／`getMap` |

其他限制：

1. `Math.divide` 未處理除以 0，極大除數可能溢位。
2. `String.setInt` 無法處理 `-32768`；`intValue` 無溢位檢查。
3. `Memory.deAlloc` 不檢查重複釋放，也不初始化記憶體。
4. `Output.println` 不捲動畫面。
5. `Sys.wait` 不是精確計時。

---

## 8. 結論

這份 OS 展示了硬體抽象、軟體補足硬體不足、heap 管理與分層依賴等核心概念。目前大部分模組已具備；補回 `Array` 與 `Output` 的缺口後，即可完整支援 Project 12 的測試。

## 9. 參考

- [Nand2Tetris Project 12](https://www.nand2tetris.org/project12)
- 《The Elements of Computing Systems》第 12 章
