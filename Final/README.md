# Final 學習心得報告（01–12）

## 課程資訊
- 課程：計算機結構
- 學生：陳宇霆（111410506）
- 學校：金門大學 資訊工程學系
- 主題：Nand2Tetris（從邏輯閘到作業系統）

---

## 總覽

這學期的 01–12 章作業，是沿著 Nand2Tetris 的路線，從最底層的布林邏輯一路往上做到組合語言、虛擬機、編譯器與作業系統。一路做下來最大的感受是：原本課本上很抽象的「電腦怎麼運作」，其實可以被拆成一層一層可實作、可測試的模組。每一章都建立在前一章的成果上，也讓我比較能理解 abstraction（抽象化）在系統設計裡的重要性。

以前我對電腦的理解比較像是分散的知識點：數位邏輯是一門課、組合語言是一門課、編譯器和作業系統又是另外的主題。但透過這套作業，我第一次把這些東西接在同一條線上。從一個 Nand 閘開始，最後竟然能跑 Jack 程式、使用自己實作的 OS API，這種「自己把系統蓋起來」的感覺很特別，也讓我更能體會課堂上講的理論不是只有考試用途，而是真的可以拿來做出一個可運作的系統。

---

## 各章學習心得

### 01：布林邏輯（Boolean Logic）
第 1 章用 Nand 當基本元件，組出 Not、And、Or、Xor、Mux、DMux 以及 16-bit / 多路版本（如 Not16、And16、Mux16、Mux4Way16、Mux8Way16、DMux4Way、DMux8Way、Or8Way）。

- **學到的重點**：Nand 具有功能完備性，可以組合出所有基本邏輯閘；很多看起來複雜的元件，其實只是重複利用小元件。
- **實作感想**：雖然邏輯不算複雜，但這章讓我重新熟悉 HDL 的寫法，也體會到硬體描述跟一般程式設計不太一樣，重點是「連線關係」而不是一步一步執行。
- **遇到的問題**：Debug 時最常遇到的是線路命名、輸入輸出接反，或是位元寬度對應錯誤。必須很仔細看 `.cmp` 與 `.out` 的差異，才能找出是哪一條線接錯。

### 02：布林算術（Boolean Arithmetic）
第 2 章實作 HalfAdder、FullAdder、Add16、Inc16、ALU。這章把第 1 章的邏輯閘拿來做真正的運算。

- **學到的重點**：加法器可以由半加器/全加器一路往上組成；ALU 不需要為每個功能都做一套獨立電路，而是透過 `zx/nx/zy/ny/f/no` 等控制位元去組合出不同運算。
- **實作感想**：特別是 ALU 的控制位元設計，讓我理解 CPU 為什麼可以用少數控制訊號組合出多種運算。也比較能看懂教科書上 ALU truth table / control bits 的意義，不再只是背表格。
- **遇到的問題**：ALU 的條件很多，容易漏掉某個控制位元的先後順序（例如先 zero 再 negate）。這章讓我學到看規格表時要非常精確。

### 03：循序邏輯（Sequential Logic）
第 3 章進入有「記憶」能力的電路，包括 Bit、Register、RAM8、RAM64、RAM512、RAM4K、RAM16K、PC（分成 a/b 兩部分）。

- **學到的重點**：組合電路只看當下輸入，但循序電路會記住上一個時間點的結果；DFF/Bit 是記憶的基礎，Register 是一組 Bit，RAM 則是大量 Register 加上位址選擇。
- **實作感想**：做 RAM 的時候能明顯感受到，用小模組逐層組裝（Register → RAM8 → RAM64 → ... → RAM16K）比一次想很大的電路容易很多。PC 也讓我看到程式計數器其實就是「可載入、可加一、可重設」的暫存器。
- **遇到的問題**：一開始比較不習慣 clock/tick-tock 的概念，後來透過測試腳本觀察輸出變化，才比較理解「什麼時候值會被存起來」。

### 04：機器語言（Machine Language）
第 4 章開始寫 Hack assembly，完成 Mult（乘法）與 Fill（螢幕 I/O）等程式。

- **學到的重點**：Hack 機器語言只有 A-instruction 和 C-instruction，但已經足夠表達運算、記憶體存取與流程控制。
- **實作感想**：這章很直接地讓我感受到高階語言背後其實很「原始」：迴圈要自己用 label 和 jump 拼出來，變數只是記憶體位置，乘法也要用 repeated addition 自己實作。
- **遇到的問題**：Fill 程式要同時處理鍵盤輸入與螢幕記憶體區段，讓我第一次把「記憶體映射 I/O」連到實際效果，知道鍵盤（KBD）與螢幕（SCREEN）其實就是讀寫特定記憶體位址。

### 05：電腦架構（Computer Architecture）
第 5 章把 CPU、Memory、Computer 接起來，讓 Hack 電腦真的能跑程式。

- **學到的重點**：CPU 要負責指令解碼、決定 ALU 控制訊號、決定是否寫入 A/D/M、以及根據 jump bits 更新 PC；Memory 則要把 RAM、Screen、Keyboard 對應到同一個位址空間。
- **實作感想**：這章是前面硬體部分的總整合。做這章時最有成就感，因為前面做的 ALU、Register、PC 終於在完整電腦裡被用起來。當 Computer 執行 Add/Max/Rect 程式通過測試時，真的會有「我把一台電腦接起來了」的感覺。
- **遇到的問題**：最難的是 CPU 的 control logic，A 指令和 C 指令的處理方式不同，jump 條件也要和 ALU 輸出（zr/ng）對起來。只要一個控制訊號接錯，整個程式行為就會亂掉。

### 06：組譯器（Assembler）
第 6 章實作 Hack Assembler（也練習了反組譯器），將 `.asm` 轉成 `.hack` 機器碼。

- **學到的重點**：組譯器不只是文字替換，還要處理符號（symbol）、標籤（label）與變數位址配置。
- **實作感想**：這章讓我理解組譯器的兩階段處理（first pass 掃描 label 建 symbol table、second pass 產生機器碼），也更清楚 A-instruction / C-instruction 的編碼格式。自己做出 Assembler 後，再回頭看第 4 章手寫的 asm，就知道原來這些工作可以自動化。
- **遇到的問題**：符號表的處理要很小心，像預定義符號（R0-R15、SCREEN、KBD、SP/LCL/ARG/THIS/THAT）和使用者自訂 label/variable 的規則不同。實際比對輸出檔時，也會發現一個 bit 錯掉就會造成整個程式錯誤。

### 07：VM 翻譯器（Part I：Stack Arithmetic / Memory Access）
第 7 章開始進入 VM 層，實作 stack arithmetic 與 memory access 指令的翻譯（如 SimpleAdd、StackTest、BasicTest、PointerTest、StaticTest）。

- **學到的重點**：Stack machine 的計算模型很單純，但很適合作為中間表示（IR）；`push/pop` 搭配不同 memory segment（local/argument/this/that/temp/pointer/static/constant）可以對應到高階語言的變數存取。
- **實作感想**：像 `add`、`eq`、`gt`、`lt` 這種指令表面簡單，但翻譯成 Hack assembly 時要自己操作 SP、比較結果與跳轉標籤。這章讓我開始體會到為什麼中間層（VM）能讓高階語言與底層硬體解耦。
- **遇到的問題**：`eq/gt/lt` 的實作要特別注意 label 不能重複，否則同一種比較指令出現多次時會跳錯位置。static 變數要用檔名區分，也是一個容易漏掉的細節。

### 08：VM 翻譯器（Part II：Program Flow / Function Calls）
第 8 章延伸到 `label/goto/if-goto`、`function/call/return` 與 bootstrap，測試包含 BasicLoop、FibonacciSeries、SimpleFunction、NestedCall、FibonacciElement、StaticsTest。

- **學到的重點**：函式呼叫不是魔法，而是一套固定的 calling convention；bootstrap 程式負責初始化 SP 並呼叫 `Sys.init`，讓整個程式有一致的起點。
- **實作感想**：這章是我覺得最燒腦的部分之一，尤其是 function call 的 calling convention：要保存 return address、LCL/ARG/THIS/THAT，還要正確恢復 caller 的 frame。做完後對遞迴、函式呼叫在底層怎麼實現有更實際的理解。
- **遇到的問題**：NestedCall / FibonacciElement 這類測試一旦 stack frame 有一個位置算錯，程式就會整個壞掉，而且錯誤不一定立刻出現，常常要回頭追蹤每一步 push/pop 才找得到原因。

### 09：高階語言（Jack / 應用程式）
第 9 章用 Jack 語言寫小程式，熟悉物件、方法、陣列與事件迴圈等寫法。資料夾中也包含 Square、Pong、Average 等範例，以及我自己做的 MyGame（DodgeGame）。

- **學到的重點**：Jack 雖然語法簡單，但已經有 class、constructor、method、function、array、do/let/if/while/return 等高階語言基本元素。
- **實作感想**：實作自己的 DodgeGame 時，要把鍵盤輸入、畫面更新、物件移動與遊戲邏輯串起來，會更實際感受到「程式結構設計」的重要性。這章讓我站在「使用自己打造的系統」的角度寫程式，會更注意語言與 OS 提供的 API 有哪些限制。
- **遇到的問題**：Jack 沒有像現代語言那麼方便的除錯工具，很多時候要靠輸出或模擬器行為判斷問題；而且記憶體/物件管理要自己注意，否則程式容易出錯。

### 10：編譯器（Part I：語法分析）
第 10 章的重點是 tokenizer 與語法分析，把 Jack 原始碼拆成 token 並依照文法建立結構。

- **學到的重點**：編譯器前端的核心是把原始碼從「字串」變成有結構的語法資訊；tokenizer 負責切詞，parser 負責依文法規則理解程式結構。
- **實作感想**：這章讓我把以前學過的「文法、遞迴下降」概念用在實際專案上。比起只看理論，真的自己處理 expression、term、statement 的巢狀結構後，才比較理解編譯器前端在做什麼。
- **遇到的問題**：Jack 文法中有些地方要往前看一個 token 才能判斷（例如 identifier 後面是 `[`、`(`、`.` 還是一般變數），這讓我更理解 tokenizer 的設計不能只會一直往前吃。

### 11：編譯器（Part II：程式碼產生）
第 11 章把語法分析延伸到 VM code generation，處理 symbol table、變數範圍（static/field/argument/local）、物件方法呼叫、陣列存取與控制流程標籤。實作上有編譯器模組（JackCompiler / JackTokenizer / SymbolTable / VMWriter / CompilationEngine），並測試了 Seven、Average、ComplexArrays、ConvertToBin、Square、Pong 等程式。

- **學到的重點**：編譯器不只要「看懂程式」，還要把語意正確地翻譯成目標指令；symbol table 是連接變數名稱與記憶體 segment/index 的關鍵。
- **實作感想**：當 `.jack` 能編譯成 `.vm` 並在模擬器上跑起來時，會很有把整條工具鏈串起來的感覺。這章也讓我理解為什麼編譯器要分很多模組，各自負責詞法、符號表、輸出與語法/語意處理。
- **遇到的問題**：這章很考驗細心程度，例如 method 要先把 `this` 設好（`push argument 0` → `pop pointer 0`）、物件方法呼叫要多傳一個 object reference、字串常數要用 `String.new` 和 `appendChar` 建立、陣列 assignment 要避免位址被覆蓋等。

### 12：作業系統（Jack OS）
第 12 章實作 Jack OS 的核心模組（Math、Memory、Array、Screen、Output、Keyboard、String、Sys）。

- **學到的重點**：作業系統提供的 API 其實是建立在更底層能力上的抽象；很多常用功能（乘除法、字串、螢幕輸出、鍵盤輸入、記憶體配置）都需要自己設計資料結構與演算法。
- **實作感想**：這章讓我看到 OS 不一定是遙遠的黑盒子，也可以用高階語言在受限平台上實作出基本功能。像 Memory 的 heap 配置、Screen 的點陣繪圖、Output 的字型輸出、Keyboard 的忙等讀取，都讓我理解「平常理所當然的 API」背後其實有很多細節與取捨。
- **遇到的問題**：OS 模組之間有依賴關係（例如 `Output` 會用到 `String/Memory`，`Screen` 會用到 `Math`），初始化順序和邊界條件都要注意。另外在受限的 Hack 平台上，效率與正確性之間也需要取捨，例如 `Math.multiply` 採固定 16 次迴圈、`Sys.wait` 只能用忙等迴圈。

---

## 遇到的困難與解決方式

| 困難 | 實際情況 | 解決方式 |
|---|---|---|
| HDL / 控制訊號容易接錯 | 01、02、05 常因一個 bit 或一條線接錯導致測試失敗 | 對照 `.cmp` / `.out`，把模組拆小逐一測試，先確認小元件正確再組大元件 |
| 組語流程不直覺 | 04 的迴圈、條件跳轉沒有高階語法可用 | 先用虛擬碼寫出流程，再轉成 label + jump；用 CPU Emulator 單步觀察 |
| VM function call 很難除錯 | 08 的 NestedCall / FibonacciElement 只要 stack frame 錯一格就壞掉 | 依照 calling convention 一步步追蹤 SP/LCL/ARG/return address 的變化，確認每個 push/pop 順序 |
| 編譯器細節多 | 11 容易漏掉 `this`、object reference、array address 暫存等語意 | 把每種語法對應到固定 VM pattern，並用已知測試程式（如 Seven/Square/Pong）驗證 |
| OS 模組互相依賴 | 12 的 Output/Screen/Math/Memory 彼此有依賴，初始化順序錯了會出問題 | 依照 `Sys.init` 的順序理解依賴關係，先測試底層模組（Math/Memory）再測試上層模組 |

---

## 這門課帶給我的能力

1. **系統化拆解問題的能力**：學會把大問題拆成可測試的小模組，而不是一次想完整個系統。
2. **看規格實作的能力**：Nand2Tetris 每章都有明確規格，讓我練習依照 API/行為定義去實作，而不是憑感覺寫。
3. **除錯與驗證能力**：透過 `.tst/.cmp/.out`、模擬器單步執行、比對輸出檔，養成定位問題的耐心。
4. **跨層理解能力**：能從硬體訊號一路連到 VM 指令、編譯器輸出與 OS API，理解同一個功能在不同層次的表示方式。
5. **閱讀與整理技術文件的能力**：每個專案需要理解規格、輸入輸出與測試方式，也讓我更習慣寫 README/報告整理成果。

---

## 整體收穫與反思

1. **抽象化分層很重要**：每一層只要把介面定義好，就能在上面繼續往上蓋。這也是 Nand2Tetris 最有價值的地方。
2. **測試與比對是關鍵**：很多章節都靠 `.tst/.cmp/.out` 驗證，錯一個位元或 stack 順序就會失敗，讓我養成更仔細除錯的習慣。
3. **從硬體到軟體的連結變清楚**：以前覺得 CPU、組語、編譯器、OS 是分開的科目，做完這系列後比較能把它們連成一條完整路徑。
4. **實作比單純閱讀更有感**：很多概念（像 calling convention、記憶體映射 I/O、compiler code generation）只有真的寫過、錯過、修過，才會真正理解。
5. **底層知識對寫程式有幫助**：即使未來主要寫高階語言，理解 stack、記憶體、編譯與系統呼叫的底層機制，也能幫助我在遇到效能、bug 或系統問題時更快找到方向。

整體來說，01–12 的作業讓我不是只「知道電腦有這些層次」，而是實際走過一遍從邏輯閘到作業系統的建構過程。雖然過程中常常卡在小錯誤，但完成後對計算機系統的整體架構更有信心，也更知道之後要往系統軟體或硬體方向深入時，每一層在負責什麼。這門課最讓我印象深刻的是：複雜的電腦系統，其實是由很多看似簡單但設計嚴謹的層次所組成的。只要願意一步一步拆解與驗證，就能真的理解它。