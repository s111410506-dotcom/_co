# 專案 12：Jack 作業系統（OS）設計與運作原理

本資料夾是 Nand2Tetris 課程 **Project 12：Building the Operating System** 的實作與測試。  
這個專案不使用現成的 C 函式庫，而是用 **Jack 語言** 在 Hack 平台上實作一套小型作業系統，讓上層的 Jack 程式可以使用陣列、字串、數學運算、記憶體配置、螢幕繪圖、字元輸出與鍵盤輸入等功能。

Jack 程式的執行鏈如下：

```text
Jack 原始碼
   │  JackCompiler
   ▼
VM 指令（.vm）
   │  VM Translator
   ▼
Hack 組合語言（.asm）
   │  Assembler
   ▼
Hack 機器碼（.hack）
   │
   ▼
Hack CPU + 記憶體映射 I/O
```

作業系統本身也是 Jack 程式，編譯後會和應用程式一起被載入執行。它扮演的角色類似一般電腦的「執行環境」：提供基本資料結構、記憶體管理與週邊裝置的抽象層。

---

## 1. 整體架構與啟動流程

### 1.1 模組依賴關係

```text
                    ┌─────────────┐
                    │     Sys     │  啟動、停止、等待、錯誤
                    └──────┬──────┘
                           │
        ┌──────────┬───────┼────────┬──────────┐
        ▼          ▼       ▼        ▼          ▼
     Memory      Math    Screen   Output    Keyboard
        │          │       │        │          │
        │          └───────┤        │          │
        │                  ▼        ▼          ▼
        │               Array ← String ←──────┘
        │                  │
        └──────────────────┘
```

- **Memory**：所有動態配置的基礎，提供 `peek`、`poke`、`alloc`、`deAlloc`。
- **Array**：包裝 `Memory.alloc`，讓 Jack 可以用 `a[i]` 語法存取陣列。
- **String**：以 `Array` 儲存字元，提供字串與整數之間的轉換。
- **Math**：提供乘法、除法、平方根、絕對值、最大／最小值。
- **Screen**：直接操作螢幕記憶體，提供像素、線、矩形、圓形繪圖。
- **Output**：把字元點陣圖寫入螢幕，維護文字游標。
- **Keyboard**：讀取鍵盤記憶體映射，提供按鍵、單字元、單行與整數輸入。
- **Sys**：負責初始化各模組、呼叫 `Main.main`，並提供 `halt`、`wait`、`error`。

### 1.2 系統啟動：`Sys.init`

[`Sys.jack`](Sys.jack) 的 `Sys.init` 是整個 OS 的進入點。VM Translator 產生的 bootstrap 程式會把 `SP` 設為 256，然後呼叫 `Sys.init`：

```jack
function void init() {
    do Memory.init();
    do Math.init();
    do Screen.init();
    do Output.init();
    do Keyboard.init();
    do Main.main();
    do Sys.halt();
    return;
}
```

初始化順序有其實際考量：

1. **Memory 最先**：後面所有模組都會使用 `Array.new` 或 `Memory.alloc`。
2. **Math**：建立 `twoToThe` 查表陣列，供乘法、平方根等運算使用。
3. **Screen**：建立像素遮罩表，並設定預設顏色。
4. **Output**：建立字元點陣表與游標狀態。
5. **Keyboard**：鍵盤本身不需要額外硬體初始化，但仍保留介面。
6. **Main.main**：執行使用者程式。
7. **Sys.halt**：`Main.main` 返回後進入無窮迴圈，避免 CPU 繼續執行未定義的指令。

---

## 2. Hack 平台的記憶體地圖

Hack 的資料記憶體位址是 15 位元（0–32767），其中不同區段有固定用途：

| 位址範圍 | 大小 | 用途 |
|---|---:|---|
| `0–15` | 16 words | CPU 暫存器 `R0–R15` |
| `16–255` | 240 words | VM 靜態變數（static） |
| `256–2047` | 1792 words | VM 堆疊（stack），`SP` 初始為 256 |
| `2048–16383` | 14336 words | OS 堆積區（heap），由 `Memory.alloc` 管理 |
| `16384–24575` | 8192 words | 螢幕記憶體（512 × 256 像素，1 bit/pixel） |
| `24576` | 1 word | 鍵盤記憶體映射 |
| `24577–32767` | — | 未使用 |

[`Memory.jack`](Memory.jack) 把 heap 的起點設在 **2048**，因此 OS 的動態配置不會覆蓋 VM 堆疊與靜態變數。

---

## 3. 各模組的設計與運作原理

### 3.1 `Math`：以整數運算實作數學函式

原始碼：[`Math.jack`](Math.jack)  
測試：[`MathTest/`](MathTest/)

Hack CPU 只有加法、位元運算與比較，沒有乘法、除法、平方根指令，因此這些運算都必須由軟體實作。

#### 查表：`twoToThe`

```jack
static Array twoToThe;

function void init() {
    var int i, val;
    let twoToThe = Array.new(16);
    let i = 0;
    let val = 1;
    while (i < 16) {
        let twoToThe[i] = val;
        let val = val + val;
        let i = i + 1;
    }
    return;
}
```

`twoToThe[j]` 依序是 `1, 2, 4, ..., 32768`。在 16 位元有號整數中，最後一個會溢位成 `-32768`，但它的位元模式仍然是「只有第 15 位為 1」，所以可以直接當成遮罩使用。

#### `bit(x, j)`：取出第 j 個位元

```jack
function boolean bit(int x, int j) {
    return ~((x & twoToThe[j]) = 0);
}
```

利用 AND 遮罩判斷某一位是否為 1。

#### `multiply(x, y)`：移位相加

```jack
let sum = 0;
let shiftedX = x;
let j = 0;
while (j < 16) {
    if (Math.bit(y, j)) {
        let sum = sum + shiftedX;
    }
    let shiftedX = shiftedX + shiftedX;
    let j = j + 1;
}
return sum;
```

這是「俄羅斯農夫乘法」的位元版本：

- 掃描 `y` 的 16 個位元。
- 若第 `j` 位為 1，就把 `x × 2^j` 加到總和。
- `shiftedX` 每次左移一位（等同乘以 2）。

因為採用 16 位元二補數的模組化加法，這個做法對正數與負數都能得到正確的低 16 位元結果。時間複雜度固定為 16 次迴圈。

#### `divide(x, y)`：遞迴倍增除法

```jack
let q = Math.divide(x, y + y);
if ((x - (2 * q * y)) < y) {
    let res = q + q;
} else {
    let res = q + q + 1;
}
```

概念是把除數不斷加倍，先求出「除以 `2y`」的商 `q`，再遞迴地組出「除以 `y`」的商：

- 若 `y > x`，商為 0。
- 若 `2qy` 與 `x` 的差小於 `y`，商為 `2q`。
- 否則商為 `2q + 1`。

最後依照 `x`、`y` 的正負號決定結果正負。這是典型的「以乘法換取除法」策略，但程式沒有處理 `y = 0` 與極端溢位情況。

#### `sqrt(x)`：逐步逼近的整數平方根

```jack
let j = 7;
while (~(j < 0)) {
    let temp = y + twoToThe[j];
    let tempSq = temp * temp;
    if (~(tempSq > x) & (tempSq > 0)) {
        let y = temp;
    }
    let j = j - 1;
}
return y;
```

從最高的位元 `2^7 = 128` 開始，依序嘗試把位元加進答案 `y`：

- 計算 `(y + 2^j)^2`。
- 若不大於 `x`，且平方值為正（避免溢位變成負數），就保留這個位元。
- 最後得到 `floor(sqrt(x))`。

`sqrt(32767)` 的結果是 `181`；`182^2 = 33124` 已經超過 16 位元有號整數上限。

#### 其他函式

| 函式 | 功能 |
|---|---|
| `abs(x)` | 回傳絕對值 |
| `max(a, b)` | 回傳較大值 |
| `min(a, b)` | 回傳較小值 |

---

### 3.2 `String`：以字元陣列實作可變長度字串

原始碼：[`String.jack`](String.jack)  
測試：[`StringTest/`](StringTest/)

`String` 不是 Jack 的內建型別，而是 OS 提供的一個類別。它的欄位如下：

```jack
field Array str;    // 實際儲存字元的陣列
field int length;   // 目前長度
field int maxLen;   // 最大容量
```

#### 建立與銷毀

```jack
constructor String new(int maxLength) {
    if (maxLength = 0) {
        let maxLength = 1;
    }
    let str = Array.new(maxLength);
    let length = 0;
    let maxLen = maxLength;
    return this;
}

method void dispose() {
    do str.dispose();
    do Memory.deAlloc(this);
    return;
}
```

- `new(0)` 會被調整成容量 1，避免建立長度為 0 的陣列。
- `dispose` 先釋放內部字元陣列，再釋放 `String` 物件本身。

#### 常用操作

| 方法 | 說明 |
|---|---|
| `length()` | 回傳目前字串長度 |
| `charAt(j)` | 取得第 `j` 個字元 |
| `setCharAt(j, c)` | 設定第 `j` 個字元 |
| `appendChar(c)` | 在尾端附加字元；超過容量時忽略 |
| `eraseLastChar()` | 長度減一，達到「刪除最後一個字元」的效果 |

`appendChar` 只更新 `length`，不會清除被刪除位置後面的舊資料；因為之後的讀取都以 `length` 為準，所以不影響正確性。

#### `intValue()`：字串轉整數

```jack
if ((length > 0) & (str[0] = 45)) {  // 45 是 '-'
    let neg = true;
    let i = 1;
}

while (i < length) {
    let d = str[i] - 48;             // '0' 的 ASCII 是 48
    if ((d < 0) | (d > 9)) {
        if (neg) { return -val; }
        return val;
    }
    let val = (val * 10) + d;
    let i = i + 1;
}
```

- 先判斷開頭是否有負號 `'-'`。
- 逐字元把 ASCII 數字轉成數值。
- 遇到非數字字元就停止，回傳目前已解析的前綴。
- 沒有處理超過 16 位元範圍的溢位。

#### `setInt(val)`：整數轉字串

```jack
method void setInt(int val) {
    let length = 0;
    if (val < 0) {
        do appendChar(45);   // '-'
        let val = -val;
    }
    do setIntHelper(val);
    return;
}
```

`setIntHelper` 利用遞迴與除以 10 依序取出最高位到最低位：

```jack
let lastDigit = val - ((val / 10) * 10);
let c = lastDigit + 48;
if (val < 10) {
    do appendChar(c);
} else {
    do setIntHelper(val / 10);
    do appendChar(c);
}
```

例如 `12345` 會先遞迴到 `1`，再依序附加 `2`、`3`、`4`、`5`。  
要注意的是，`-32768` 取負值後仍會溢位，因此實務上只能安全處理到 `-32767`。

#### 特殊字元

| 函式 | 回傳值 | 用途 |
|---|---:|---|
| `newLine()` | `128` | 換行 |
| `backSpace()` | `129` | 退格 |
| `doubleQuote()` | `34` | 雙引號 `"` |

這三個值必須和 `Output`、`Keyboard` 的約定一致。

---

### 3.3 `Array`：陣列與動態記憶體的橋樑

原始碼（根目錄）：[`Array.jack`](Array.jack)  
可用實作：[`ArrayTest/Array.jack`](ArrayTest/Array.jack)  
測試：[`ArrayTest/`](ArrayTest/)

Jack 的陣列本質上是一塊連續記憶體，`a[i]` 會編譯成「基底位址 + i」的記憶體存取。`Array` 類別的工作就是把這塊記憶體配置出來：

```jack
class Array {
    function Array new(int size) {
        return Memory.alloc(size);
    }

    method void dispose() {
        do Memory.deAlloc(this);
        return;
    }
}
```

- `Array.new(size)` 向 `Memory.alloc` 要求 `size` 個 word。
- `dispose()` 把陣列還給 heap。
- Jack 沒有垃圾回收，程式必須自行呼叫 `dispose`，否則會發生記憶體洩漏。

> ⚠️ 目前根目錄的 [`Array.jack`](Array.jack) 只有空殼，完整實作放在 [`ArrayTest/Array.jack`](ArrayTest/Array.jack)。若要編譯根目錄的完整 OS，必須先把這份實作補回 `12/Array.jack`。

---

### 3.4 `Memory`：heap 與 free list

原始碼：[`Memory.jack`](Memory.jack)  
測試：[`MemoryTest/`](MemoryTest/)  
診斷工具：[`MemoryTest/MemoryDiag/`](MemoryTest/MemoryDiag/)

`Memory` 是整個 OS 最核心的模組。它直接面對 Hack 的 RAM，並在上面實作一個簡單的 **free list allocator**。

#### 直接記憶體存取

```jack
static Array ram;

function void init() {
    let ram = 0;
    ...
}

function int peek(int address) {
    return ram[address];
}

function void poke(int address, int value) {
    let ram[address] = value;
    return;
}
```

這裡把整數 `0` 當成陣列基底位址，因此 `ram[address]` 就等同於 `RAM[address]`。`peek`、`poke` 不做任何邊界檢查，呼叫者必須自己確保位址合法。

#### free list 的資料結構

`Memory.init` 在 heap 起點建立第一個空閒區塊：

```jack
let freeList = 2048;
let freeList[0] = 0;      // next
let freeList[1] = 14334;  // length
```

每個空閒區塊的開頭有兩個 word 的 header：

```text
freeList ──► ┌──────────────┐
             │ next = 0     │  block[0]：下一個空閒區塊，0 代表結束
             ├──────────────┤
             │ length=14334 │  block[1]：可用 payload 的 word 數
             ├──────────────┤
             │ payload[0]   │  block[2]
             │ payload[1]   │
             │ ...          │
             └──────────────┘
```

heap 範圍是 `2048–16383`，共 14336 個 word；扣掉 2 個 header word 後，payload 長度為 `14334`。因此 `freeList[1]` 記錄的是「header 之後還可用的 word 數」。

#### `alloc(size)`：從 free list 找空間

```jack
let prev = null;
let curr = freeList;

while (~(curr = null)) {
    if (~(curr[1] < (size + 2))) {
        if (curr[1] > (size + 2)) {
            let block = curr + curr[1] - size;
            let block[-1] = size;
            let curr[1] = curr[1] - size - 2;
            return block;
        } else {
            // 剛好夠大：從 free list 移除，整塊配置
            if (prev = null) {
                let freeList = curr[0];
            } else {
                let prev[0] = curr[0];
            }
            let curr[1] = size;
            return curr + 2;
        }
    }
    let prev = curr;
    let curr = curr[0];
}
return null;
```

配置策略：

1. 從 `freeList` 頭開始走訪每個空閒區塊。
2. 程式要求 `curr[1] >= size + 2`。若 `curr[1]` 是 payload 長度，這個條件比實際所需的 `size` 多了 2 個 word，屬於比較保守的檢查。
3. **剛好夠大**（`curr[1] == size + 2`）：把整個區塊從 free list 移除，將 header 長度改寫成 `size`，回傳 `curr + 2`（payload 起點）。
4. **還有剩餘**（`curr[1] > size + 2`）：從區塊尾端切出 `size` 個 word，把大小記在 `block[-1]`，並把原區塊長度減去 `size + 2`。
5. 找不到足夠空間時回傳 `null`。

已配置區塊的 header 配置如下：

```text
block-2 ┌──────────────┐
        │ next         │  只有變成空閒區塊時才有意義
block-1 ├──────────────┤
        │ size         │  配置時由 alloc 寫入
block   ├──────────────┤
        │ payload[0]   │  ← 回傳給呼叫者的指標
        │ ...          │
        └──────────────┘
```

#### `deAlloc(o)`：把區塊還回 free list

```jack
method void deAlloc(Array o) {
    var Array block;
    let block = o - 2;
    let block[0] = freeList;
    let freeList = block;
    return;
}
```

`deAlloc` 只做「頭插法」：

1. 由物件指標 `o` 回推 header 起點 `o - 2`。
2. 把該區塊的 `next` 指向目前的 `freeList`。
3. 讓 `freeList` 指向這個區塊。

這個實作簡單有效，但有幾個限制：

- **不做相鄰區塊合併（coalescing）**：長期配置／釋放後可能產生許多碎片。
- **不檢查重複釋放**：對同一個指標呼叫兩次 `deAlloc` 會破壞 free list。
- **切塊邊界**：目前的切塊公式把新區塊放在尾端，再以 `block[-1]` 記錄大小；與標準做法相比，header 與剩餘 free block 的邊界少了 2 個 word 的處理，大量配置時可能出現重疊或浪費，值得再驗證。
- **不初始化記憶體**：`alloc` 回傳的內容是舊資料，程式不能假設它為 0。

#### 配置範例

`ArrayTest/Main.jack` 的流程：

```jack
let a = Array.new(3);       // 配置 3 words
let a[2] = 222;
let b = Array.new(3);       // 再配置 3 words
let b[1] = a[2] - 100;      // 122
let c = Array.new(500);     // 配置 500 words
let c[499] = a[2] - b[1];   // 100
do a.dispose();
do b.dispose();
let b = Array.new(3);       // 應該重複利用剛釋放的空間
let b[0] = c[499] - 90;     // 10
```

這正是 free list 配置器要通過的情境：**不同配置不能重疊**，而且**釋放後的空間要能被再次使用**。

---

### 3.5 `Screen`：直接操作螢幕記憶體

原始碼：[`Screen.jack`](Screen.jack)  
測試：[`ScreenTest/`](ScreenTest/)

Hack 的螢幕是 **512 × 256 像素、每像素 1 bit**，映射在 `16384–24575`。每個 word 有 16 個像素，因此每一列需要 `512 / 16 = 32` 個 word。

#### 像素位址計算

```jack
let addr = 16384 + (y * 32) + (x / 16);
let bit = x & 15;
let val = Memory.peek(addr);

if (color) {
    let val = val | twoToThe[bit];
} else {
    let val = val & (~twoToThe[bit]);
}
do Memory.poke(addr, val);
```

- `16384` 是螢幕基底位址。
- `y * 32` 跳到第 `y` 列。
- `x / 16` 跳到該列中的第幾個 word。
- `x & 15` 取得該 word 內的第幾個 bit。
- `color = true` 時用 OR 把位元設為 1（黑點）；`false` 時用 AND NOT 清為 0（白點）。

#### 初始化與清屏

```jack
function void init() {
    let color = true;
    let twoToThe = Array.new(16);
    ...
}

function void clearScreen() {
    var int i;
    let i = 16384;
    while (i < 24576) {
        do Memory.poke(i, 0);
        let i = i + 1;
    }
}
```

`twoToThe` 是 16 個位元遮罩，供 `drawPixel` 快速設定位元。`clearScreen` 把 8192 個螢幕 word 全部寫成 0。

#### `drawLine(x1, y1, x2, y2)`

```jack
let dx = Math.abs(x2 - x1);
let dy = Math.abs(y2 - y1);
...
if (dy = 0) { /* 水平線快速路徑 */ }
if (dx = 0) { /* 垂直線快速路徑 */ }

while ((~(a > dx)) & (~(b > dy))) {
    do Screen.drawPixel(x1 + (a * stepX), y1 + (b * stepY));
    if (diff < 0) {
        let a = a + 1;
        let diff = diff + dy;
    } else {
        let b = b + 1;
        let diff = diff - dx;
    }
}
```

- 先處理水平線與垂直線，避免不必要的誤差累積。
- 一般斜線使用 `diff` 累積誤差，決定下一個像素要往 x 方向還是 y 方向前進。
- `stepX`、`stepY` 負責處理線段方向（可能遞增或遞減）。
- 這是整數版本的直線演算法，概念上接近 Bresenham／DDA，但初始誤差與邊界處理和標準 Bresenham 略有不同，因此在某些斜率下像素分佈可能不是最對稱的。

#### `drawRectangle(x1, y1, x2, y2)`

```jack
while (~(y1 > y2)) {
    do Screen.drawLine(x1, y1, x2, y1);
    let y1 = y1 + 1;
}
```

由 `y1` 到 `y2` 逐列畫水平線，因此畫出來的是**實心矩形**，不是只有邊框。測試程式利用這個特性：先畫滿整個房子，再用白色矩形「挖」出門和窗戶。

#### `drawCircle(x, y, r)`

```jack
if (r > 181) {
    return;
}
let dy = -r;
while (~(dy > r)) {
    let dx = Math.sqrt((r * r) - (dy * dy));
    do Screen.drawLine(x - dx, y + dy, x + dx, y + dy);
    let dy = dy + 1;
}
```

對圓的每一個垂直位移 `dy`，算出水平半徑 `dx = sqrt(r² - dy²)`，再畫一條從 `x - dx` 到 `x + dx` 的水平線。這是「水平掃描線」版本的圓形填充。

`r > 181` 的限制是為了避免 `r * r` 超過 16 位元有號整數範圍（`182² = 33124 > 32767`）。

---

### 3.6 `Output`：字元點陣與文字游標

原始碼：[`Output.jack`](Output.jack)  
測試：[`OutputTest/`](OutputTest/)

`Output` 把「字元」轉成「螢幕上的點陣圖」，並維護目前游標位置。

#### 文字網格

Hack 螢幕可容納：

- 每個字元 **8 × 11 像素**。
- 橫向 `512 / 8 = 64` 個字元。
- 縱向 `256 / 11 ≈ 23` 列（程式使用 23 列，`cursorY = 0–22`）。

因此文字座標 `(cursorX, cursorY)` 對應的螢幕位址是：

```jack
let addr = 16384 + (cursorY * 352) + (cursorX / 2);
```

- `cursorY * 352`：每列文字高 11 像素，每像素列 32 個 word，所以 `11 × 32 = 352`。
- `cursorX / 2`：每個 word 放兩個 8 像素寬的字元。

#### 字元寫入：`printChar`

```jack
let map = Output.getMap(c);
let addr = 16384 + (cursorY * 352) + (cursorX / 2);
let row = 0;

while (row < 11) {
    let val = Memory.peek(addr);
    if ((cursorX & 1) = 0) {
        let val = (val & (-256)) | (map[row] & 255);
    } else {
        let val = (val & 255) | (map[row] * 256);
    }
    do Memory.poke(addr, val);
    let addr = addr + 32;
    let row = row + 1;
}
```

- `map` 是一個長度 11 的陣列，每個元素代表該字元某一列的 8 位元點陣。
- 偶數 `cursorX` 寫入 word 的低 8 位元；奇數 `cursorX` 寫入高 8 位元。
- 每寫完一列，位址加 32，跳到下一個螢幕像素列。
- 寫完後 `cursorX` 加一；若到達 64，自動換行。

特殊字元：

```jack
if (c = 128) { do Output.println(); return; }  // newLine
if (c = 129) { do Output.backSpace(); return; } // backSpace
```

#### 字串與整數輸出

```jack
function void printString(String s) {
    var int i, len;
    let i = 0;
    let len = s.length();
    while (i < len) {
        do Output.printChar(s.charAt(i));
        let i = i + 1;
    }
}

function void printInt(int i) {
    var String s;
    let s = String.new(6);
    do s.setInt(i);
    do Output.printString(s);
    do s.dispose();
}
```

`printInt` 先建立一個容量 6 的 `String`（足以容納 `-32767`），把整數轉成字串後輸出，最後釋放暫存字串。

#### 換行與退格

```jack
function void println() {
    let cursorX = 0;
    let cursorY = cursorY + 1;
    if (cursorY = 23) {
        let cursorY = 0;
    }
}
```

`println` 把游標移到下一列；若超過第 22 列就回到第 0 列。**它不會捲動畫面**，所以舊內容會留在螢幕上。

`backSpace` 會把游標往回移一格、印一個空白蓋掉原字元，再把游標移回前一格。若目前在第 0 行第 0 列，則只會原地印空白。

#### ⚠️ 目前缺少 `initMap`、`create`、`getMap`

`Output.init` 會呼叫 `Output.initMap()`，`printChar` 會呼叫 `Output.getMap(c)`，但這兩個函式目前不在檔案中，`create` 也沒有實作。檔案裡只留下註解：

```jack
// ⚠️ 請保留你原本檔案中完整的 initMap() 與 create() 函式實作
```

因此，**目前的 `Output.jack` 無法單獨完成字元輸出**。依照 Nand2Tetris 的設計，這三個函式的職責應該是：

- `create(a, b, ..., k)`：接收 11 個列點陣值，建立並回傳長度 11 的 `Array`。
- `initMap()`：為 ASCII 32–126 的每個字元呼叫 `create`，存入 `charMaps[c]`。
- `getMap(c)`：回傳 `charMaps[c]`；若字元沒有對應點陣，通常回傳空白字元的點陣。

補回這三個函式後，`OutputTest` 才能完整顯示所有可列印字元。

---

### 3.7 `Keyboard`：記憶體映射輸入

原始碼：[`Keyboard.jack`](Keyboard.jack)  
測試：[`KeyboardTest/`](KeyboardTest/)

Hack 鍵盤映射在位址 `24576`。沒有按鍵時值為 0；有按鍵時值是該鍵的 ASCII 碼（Enter 為 128、Backspace 為 129）。

#### `keyPressed`

```jack
function char keyPressed() {
    return Memory.peek(24576);
}
```

直接讀取鍵盤記憶體，不會阻塞。

#### `readChar`

```jack
function char readChar() {
    var char key;
    while (Keyboard.keyPressed() = 0) {}
    let key = Keyboard.keyPressed();
    while (~(Keyboard.keyPressed() = 0)) {}
    do Output.printChar(key);
    return key;
}
```

流程：

1. **等待按下**：只要 `keyPressed()` 為 0 就持續迴圈。
2. **取得按鍵**：讀取目前按鍵值。
3. **等待放開**：若按鍵仍被按住就繼續等待，避免一次按鍵被重複讀取。
4. **回顯**：把字元印到螢幕上。

這是典型的「忙等（busy waiting）」輸入，會佔用 CPU，但實作簡單。

#### `readLine(message)`

```jack
do Output.printString(message);
let line = String.new(64);
while (true) {
    let c = Keyboard.readChar();
    if (c = String.newLine()) {
        do Output.println();
        return line;
    }
    if (c = String.backSpace()) {
        do line.eraseLastChar();
    } else {
        let line = line.appendChar(c);
    }
}
```

- 先輸出提示訊息。
- 建立容量 64 的字串。
- 逐字元讀取：
  - 遇到 Enter（128）：換行並回傳字串。
  - 遇到 Backspace（129）：刪除最後一個字元。
  - 其他字元：附加到字串尾端。

因為 `readChar` 已經負責回顯，使用者可以看到自己輸入的字元；Backspace 也會透過 `Output.backSpace` 在畫面上倒退。

#### `readInt(message)`

```jack
function int readInt(String message) {
    var String line;
    let line = Keyboard.readLine(message);
    return line.intValue();
}
```

先讀一整行，再交給 `String.intValue` 解析成整數。

---

### 3.8 `Sys`：系統服務

原始碼：[`Sys.jack`](Sys.jack)  
測試：[`SysTest/`](SysTest/)

#### `halt`

```jack
function void halt() {
    while (true) {}
}
```

進入無窮迴圈。Hack 平台沒有作業系統可以「返回」，所以程式結束後只能停在這裡。

#### `wait(duration)`

```jack
function void wait(int duration) {
    var int i, j;
    if (duration < 0) {
        do Sys.error(1);
    }
    let i = 0;
    while (i < duration) {
        let j = 0;
        while (j < 50) {
            let j = j + 1;
        }
        let i = i + 1;
    }
}
```

Hack 沒有計時器中斷，因此只能使用**忙等迴圈**來延遲。內層固定跑 50 次，外層跑 `duration` 次。實際延遲時間取決於 CPU 時脈與模擬器速度，並不是精確的毫秒；測試程式以 `Sys.wait(2000)` 來驗證「大約 2 秒」。

`duration < 0` 時會呼叫 `Sys.error(1)`。

#### `error(errorCode)`

```jack
function void error(int errorCode) {
    do Output.printString("ERR");
    do Output.printInt(errorCode);
    do Sys.halt();
}
```

在螢幕上印出 `ERR` 與錯誤碼，然後停止系統。這是最小化的錯誤處理機制，沒有例外處理或恢復功能。

---

## 4. 模組合作範例

### 4.1 `Output.printInt(-12345)`

```text
Output.printInt
  └─ String.new(6)              // 向 Memory.alloc 取得字串物件
  └─ String.setInt(-12345)
       └─ String.appendChar('-')
       └─ String.setIntHelper(12345)
            └─ 遞迴除以 10，依序附加 '1' '2' '3' '4' '5'
  └─ Output.printString
       └─ Output.printChar × 6
            └─ Output.getMap(c)   // 取得 11×8 點陣
            └─ Memory.peek/poke   // 寫入螢幕記憶體
  └─ String.dispose
       └─ Array.dispose
            └─ Memory.deAlloc
```

這個例子展示了 OS 各層的依賴關係：`Output` 依賴 `String`，`String` 依賴 `Array`，`Array` 依賴 `Memory`。

### 4.2 `Screen.drawCircle`

```text
Screen.drawCircle
  └─ Math.sqrt(r² - dy²)   // 計算每個水平掃描線的半徑
  └─ Screen.drawLine       // 畫水平線
       └─ Screen.drawPixel
            └─ Memory.peek / poke
```

### 4.3 `Keyboard.readInt`

```text
Keyboard.readInt
  └─ Keyboard.readLine
       └─ Keyboard.readChar
            └─ Memory.peek(24576)   // 鍵盤記憶體映射
            └─ Output.printChar     // 回顯
       └─ String.appendChar / eraseLastChar
  └─ String.intValue
```

---

## 5. 測試與驗證

每個測試資料夾都包含：

- `Main.jack`：測試程式。
- 被測 OS 類別的 `.jack` 副本。
- `Main.vm`：編譯後的 VM 檔。
- `.tst` / `.cmp`：VM Simulator 測試腳本與預期輸出。
- 部分測試附有預期畫面圖檔。

| 測試 | 目錄 | 驗證重點 | 預期結果 |
|---|---|---|---|
| MathTest | [`MathTest/`](MathTest/) | 乘法、除法、平方根、最大／最小、絕對值 | 14 個值：`6, -180, -18000, -18000, 0, 3, -3000, 0, 3, 181, 123, 123, 27, 32767` |
| ArrayTest | [`ArrayTest/`](ArrayTest/) | 陣列配置、寫入、釋放、重複利用 | `RAM[8000..8003] = 222, 122, 100, 10` |
| MemoryTest | [`MemoryTest/`](MemoryTest/) | `peek`／`poke`、配置不重疊、釋放後可重用 | `RAM[8000..8005] = 333, 334, 222, 122, 100, 10` |
| ScreenTest | [`ScreenTest/`](ScreenTest/) | 直線、矩形、圓形、顏色切換 | 預期畫面：[`ScreenTestOutput.gif`](ScreenTest/ScreenTestOutput.gif) |
| OutputTest | [`OutputTest/`](OutputTest/) | 字元集、游標移動、換行、退格、整數輸出 | 預期畫面：[`OutputTestOutput.gif`](OutputTest/OutputTestOutput.gif) |
| StringTest | [`StringTest/`](StringTest/) | `appendChar`、`setInt`、`intValue`、`charAt`、`eraseLastChar` | 預期畫面：[`StringTestOutput.gif`](StringTest/StringTestOutput.gif) |
| KeyboardTest | [`KeyboardTest/`](KeyboardTest/) | `keyPressed`、`readChar`、`readLine`、`readInt`、回顯與退格 | 互動式測試，預期畫面：[`KeyboardTestOutput.png`](KeyboardTest/KeyboardTestOutput.png) |
| SysTest | [`SysTest/`](SysTest/) | `Sys.wait` 的延遲效果 | 按下按鍵後約 2 秒顯示下一行訊息 |

### 5.1 MathTest 的預期輸出

[`MathTest/MathTest.cmp`](MathTest/MathTest.cmp)：

```text
|RAM[8000]|RAM[8001]|RAM[8002]|RAM[8003]|RAM[8004]|RAM[8005]|RAM[8006]|RAM[8007]|RAM[8008]|RAM[8009]|RAM[8010]|RAM[8011]|RAM[8012]|RAM[8013]|
|       6 |    -180 |  -18000 |  -18000 |       0 |       3 |   -3000 |       0 |       3 |     181 |     123 |     123 |      27 |   32767 |
```

### 5.2 ArrayTest 的預期輸出

[`ArrayTest/ArrayTest.cmp`](ArrayTest/ArrayTest.cmp)：

```text
|RAM[8000]|RAM[8001]|RAM[8002]|RAM[8003]|
|     222 |     122 |     100 |      10 |
```

### 5.3 MemoryTest 的預期輸出

[`MemoryTest/MemoryTest.cmp`](MemoryTest/MemoryTest.cmp)：

```text
|RAM[8000]|RAM[8001]|RAM[8002]|RAM[8003]|RAM[8004]|RAM[8005]|
|     333 |     334 |     222 |     122 |     100 |      10 |
```

`MemoryTest/README.txt` 也說明了幾種常見錯誤的診斷方式：

- `RAM[8003] = 123`：`b = a`，兩次配置拿到相同位址。
- `RAM[8004] = 101`：`c = a`。
- `RAM[8004] = 110`：`c = b`。
- `RAM[8004] = 111`：`c` 同時等於 `a` 和 `b`。
- `RAM[8005] = 11`：新配置的 `b` 與 `c` 重疊。

[`MemoryTest/MemoryDiag/`](MemoryTest/MemoryDiag/) 更進一步用 `RAM[17000]` 記錄測試步驟，方便定位是 `peek`／`poke`、`alloc`、`deAlloc` 還是區塊重用出了問題。

---

## 6. 目前完成度與待補事項

| 模組 | 根目錄檔案 | 狀態 | 說明 |
|---|---|---|---|
| `Math` | [`Math.jack`](Math.jack) | ✅ 完成 | 乘法、除法、平方根、abs/max/min 均已實作 |
| `String` | [`String.jack`](String.jack) | ✅ 完成 | 基本字串操作與整數轉換 |
| `Array` | [`Array.jack`](Array.jack) | ⚠️ 待補 | 根目錄是空殼；完整版在 [`ArrayTest/Array.jack`](ArrayTest/Array.jack) |
| `Memory` | [`Memory.jack`](Memory.jack) | ✅ 可用 | free list 配置器；未做碎片合併，切塊邊界可再檢查 |
| `Screen` | [`Screen.jack`](Screen.jack) | ✅ 完成 | 像素、線、矩形、圓形 |
| `Output` | [`Output.jack`](Output.jack) | ⚠️ 待補 | 缺少 `initMap`、`create`、`getMap`，字元輸出無法運作 |
| `Keyboard` | [`Keyboard.jack`](Keyboard.jack) | ✅ 完成 | `keyPressed`、`readChar`、`readLine`、`readInt` |
| `Sys` | [`Sys.jack`](Sys.jack) | ✅ 完成 | 初始化、`halt`、`wait`、`error` |

### 其他已知限制

1. **`Math.divide` 沒有處理除以 0**：`y = 0` 會造成無窮遞迴。
2. **`Math.divide` 對極大除數可能溢位**：`y + y` 超過 16 位元範圍時，遞迴結果可能不正確。
3. **`Math.sqrt` 只支援非負整數**：負數輸入沒有明確定義。
4. **`String.setInt` 無法處理 `-32768`**：取負值時會溢位。
5. **`String.intValue` 沒有溢位檢查**：超過 32767 的字串會得到錯誤數值。
6. **`Memory` 不做碎片合併**：長時間執行大量配置／釋放後，可能找不到足夠的連續空間。
7. **`Output.println` 不捲動畫面**：超過第 22 列會回到第 0 列，舊內容仍留在螢幕上。
8. **`Sys.wait` 不是精確計時**：延遲長度取決於 CPU 速度與模擬器設定。

---

## 7. 結論

這份 Project 12 以 Jack 語言實作了一套可運作的最小作業系統，展示了幾個重要的系統程式設計概念：

- **把硬體記憶體映射包裝成高階 API**：`Memory.peek`／`poke`、`Screen.drawPixel`、`Keyboard.keyPressed`。
- **用軟體補足硬體不足**：Hack CPU 沒有乘除法，`Math` 用移位與遞迴實作。
- **動態記憶體管理**：以 free list 實作 `alloc`／`deAlloc`，支撐 `Array`、`String` 等物件。
- **抽象層的疊加**：`Output` 依賴 `String`，`String` 依賴 `Array`，`Array` 依賴 `Memory`。
- **以測試驅動驗證**：透過 `.tst`／`.cmp` 檢查數學運算、記憶體配置、螢幕繪圖與輸入輸出。

目前 `Math`、`String`、`Memory`、`Screen`、`Keyboard`、`Sys` 的核心邏輯都已具備；只要補回根目錄的 `Array` 實作，以及 `Output` 的 `initMap`／`create`／`getMap`，這套 OS 就能完整支撐所有 Project 12 的測試程式。

---

## 8. 參考資料

- [Nand2Tetris Project 12](https://www.nand2tetris.org/project12)
- 《The Elements of Computing Systems》第 12 章：Operating System
- 各測試資料夾內的 `.tst`、`.cmp` 與 `README` 說明
