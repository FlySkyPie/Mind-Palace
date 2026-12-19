# TLA+（Temporal Logic of Actions）是什麼？

TLA+ 是由電腦科學家 Leslie Lamport 設計的形式規格語言（formal specification language）；名稱中的 TLA 是「Temporal Logic of Actions」（時序邏輯的動作）的縮寫，TLA+ 是建構在其上的語言與工具集[^wiki-tla][^lamport-tla]。Lamport 是 2013 年 ACM 圖靈獎得主，他用簡單數學來精確描述程式與系統，尤其是並行（concurrent）與分散式（distributed）系統[^wiki-tla][^lamport-tla]。

TLA+ 的目的不是取代程式碼，而是讓工程師在寫程式之前，以數學方式寫下系統設計的藍圖，並用工具檢查設計是否存在錯誤[^wiki-tla][^lamport-tla]。Lamport 自己的說法是：TLA+ 是一種「用來對程式與系統建模的高階語言」，可用來消除那些難以在程式碼中發現、且修正成本高昂的根本設計錯誤[^lamport-tla]。

## 歷史與版本

- **TLA** 這套時序邏輯最早由 Lamport 在 1994 年的論文《The Temporal Logic of Actions》中提出[^wiki-tla]。
- **TLA+** 規格語言於 1999 年 4 月 23 日首度出現，源自論文《Specifying Concurrent Systems with TLA+》[^wiki-tla]。
- **PlusCal** 是 2009 年推出的演算法描述語言，會自動轉譯成 TLA+，適合用來描述循序演算法與並行演算法[^wiki-tla][^lamport-pluscal]。
- **TLA+2** 是目前的語言版本，Wikipedia 記載其於 2014 年 1 月 15 日宣布，新增語言建構並大幅強化內建證明系統的支援[^wiki-tla]。Lamport 的 TLA+2 頁面則說明 TLA+2 是現行版本，舊版 TLA+1 即《Specifying Systems》一書所描述的語言，其最大特色是新增撰寫證明的語言建構[^lamport-tla2]（另有 Lamport 的版本指南指出 TLA+2 約在 2006 年釋出，與 Wikipedia 的宣布日期有出入）[^lamport-tla2]。
- **TLA+ Foundation** 於 2023 年 4 月 21 日由 Linux Foundation 宣布成立，創始成員包含 AWS、Oracle 與 Microsoft，負責推動 TLA+ 的採用與語言演進[^lf-press][^tla-foundation]。

## 核心理論與語義

TLA+ 的理論基礎是 Zermelo–Fraenkel 集合論與線性時序邏輯（linear-time temporal logic）[^wiki-tla]。其基本模型如下：

- **狀態（state）**：變數與其值的指派[^wiki-tla]。
- **行為（behavior）**：一連串狀態構成的序列[^wiki-tla]。
- **步（step）**：兩個相鄰狀態組成的配對[^wiki-tla]。
- **停滯步（stuttering step）**：變數未發生改變的一步[^wiki-tla]。
- **下一步關係（next-state relation）**：描述任一步中變數如何改變[^wiki-tla]。

TLA+ 把系統性質分成兩類：

- **安全性（safety）**：壞事不會發生（bad things don't happen），以集合論定義[^wiki-tla]。
- **活性（liveness）**：好事終將發生（good things eventually happen），以時序邏輯定義[^wiki-tla]。

常見的時序運算子包括：`□P`（P 永遠成立）、`◊P`（P 終將成立）、`[][Next]_vars`（每一步皆為 Next 步或停滯步），以及 `WF`／`SF`（弱公平性與強公平性）[^wiki-tla]。TLA+ 也提供集合論運算子、一階邏輯、`CHOOSE`（Hilbert 的 ε 運算子）、函式、記錄、序列，以及 `FiniteSets`、`Sequences`、`Bags`、`Naturals`、`Integers`、`Reals`、`RealTime`、`TLC` 等標準模組[^wiki-tla]。

### 範例：一位元時鐘

Wikipedia 提供的最小範例是一個只有 0 與 1 兩個狀態的時鐘[^wiki-tla]：

```tla
VARIABLE clock

Init == clock \in {0, 1}

Tick == IF clock = 0 THEN clock' = 1 ELSE clock' = 0

Spec == Init /\ [][Tick]_<<clock>>
```

加上弱公平性以要求時鐘持續前進：

```tla
Spec == Init /\ [][Tick]_<<clock>> /\ WF_<<clock>>(Tick)
```

其中 `Init` 描述初始狀態，`Tick` 描述下一步關係，`Spec` 則是完整的系統規格[^wiki-tla]。

## 工具生態系

TLA+ 的驗證工具主要有以下幾類：

```mermaid
flowchart LR
    A["PlusCal 演算法"] -->|"轉譯"| B["TLA+ 規格"]
    B --> C["TLC 模型檢查器"]
    B --> D["Apalache 符號模型檢查器"]
    B --> E["TLAPS 證明系統"]
    B --> F["TLA+ Toolbox / VS Code 擴充"]
    C --> G["安全性驗證"]
    D --> G
    E --> H["形式化證明"]
```

- **TLC 模型檢查器**：由 Yuan Yu 於 1999 年撰寫，會建立 TLA+ 規格的有限狀態模型，從初始狀態出發對所有定義的狀態轉移做廣度優先搜尋（breadth-first search），以檢查不變性（invariance）性質；1999 年曾用來找出 Compaq 多處理器快取一致性協定的錯誤[^wiki-tla][^tla-tools]。TLC 可作為命令列工具，也可搭配 TLA+ Toolbox 使用[^wiki-tla]。
- **PlusCal**：Lamport 於 2009 年推出的演算法語言，定位是取代虛擬碼（pseudocode），提供精確且可測試的演算法描述，並自動轉譯為 TLA+[^wiki-tla][^lamport-pluscal]。
- **Apalache**：符號模型檢查器（symbolic model checker），把 TLA+ 轉譯為 Microsoft Z3 等 SMT 求解器支援的邏輯，支援有界模型檢查（驗證長度至多 k 的所有執行）與歸納性檢查（驗證所有長度的所有執行）[^apalache]。
- **TLAPS（TLA+ Proof System）**：由微軟研究院與 INRIA 聯合中心發展，可機械化檢查以 TLA+ 撰寫的階層式證明，後端證明器包含 Isabelle、Zenon 與 SMT 求解器（論文以 CVC3 為預設，並可改用其他 SMT 求解器）；已用於證明 Byzantine Paxos、Memoir 安全架構與 Pastry 分散式雜湊表的查詢與加入協定[^wiki-tla][^tlaps]。
- **TLA+ Toolbox**：Eclipse 為基礎的 IDE，整合 SANY 語法分析器、LaTeX 轉譯器、PlusCal 轉譯器、TLC 與 TLAPS[^tla-tools]。此工具已不再積極維護，官方建議改用持續維護的 Visual Studio Code 擴充功能，或從命令列執行 TLC[^tla-release]。

## 入門教材

- **《Specifying Systems》**：Lamport 於 2002 年由 Addison-Wesley 出版的完整教科書，書名為《Specifying Systems: The TLA+ Language and Tools for Hardware and Software Engineers》，共 364 頁（含 17 頁索引）[^lamport-book][^wiki-tla]。微軟研究院的介紹指出，多數人只需閱讀第一部（前 7 章、約 83 頁）即可掌握撰寫規格所需的大部分知識[^lamport-book]。此書提供免費 PDF 下載[^lamport-book]。
- **TLA+ 影片課程**：Lamport 架設的 10 講影片課程，從「Introduction to TLA+」到「Implementation with Refinement」，假設學習者僅具備基本程式概念，被官方推薦為初學者最佳的入門方式[^lamport-video]。

## 產業採用案例

### Amazon Web Services（AWS）

AWS 自 2011 年起使用形式規格與模型檢查來解決關鍵系統中困難的設計問題[^amazon-cacm][^wiki-tla]。TLA+ 曾用於 10 個大型真實系統；TLC 模型檢查在 DynamoDB、S3、EBS 與一個內部分散式鎖管理器中都找出過錯誤，部分錯誤的最短狀態追蹤（trace）長達 35 步[^wiki-tla]。其中 DynamoDB 的錯誤若在特定故障與復原步驟交錯下，可能導致資料遺失[^amazon-cacm]。

《Why Amazon Chose TLA+》的作者 Chris Newcombe 表示，在每個案例中 TLA+ 都帶來顯著價值，無論是避免細微但嚴重的錯誤進入生產環境，或是讓團隊在不妨犧牲正確性的前提下進行積極的效能最佳化[^amazon-why]。AWS 的經驗也顯示，從入門到資深工程師都能在兩到三週內從零學會 TLA+ 並得到有用結果，有時甚至利用週末與晚間自學[^amazon-cacm]。

### Microsoft Azure 與其他

- **Azure Cosmos DB**：微軟全球分散式資料庫 Cosmos DB 的工程團隊大量依賴 TLA+ 以數學方式規格化分散式演算法與協定，並以模型檢查驗證設計決策、處理並行與故障帶來的邊界情況[^cosmos-tla]。
- **Xbox 360**：在微軟，撰寫 TLA+ 規格的過程中發現了 Xbox 360 記憶體模組中的關鍵錯誤[^wiki-tla]。
- **其他**：Altreonic NV 曾用 TLA+ 對 OpenComRTOS 進行模型檢查[^wiki-tla]。

## 採用時的限制與考量

- **狀態空間規模**：TLC 以廣度優先搜尋所有可達狀態，規格規模越大，狀態空間成長越快；Apalache 的有界模型檢查只涵蓋長度至多 k 的執行，歸納性檢查則需找出足夠強的歸納不變量[^wiki-tla][^apalache]。
- **學習曲線**：TLA+ 以簡單數學為基礎，但需要工程師熟悉集合論與時序邏輯的思考方式；AWS 的經驗顯示正式訓練下約需兩到三週學習[^amazon-cacm]。
- **規格與實作的對應**：TLA+ 描述的是高於程式碼層次的設計；若要連結到實際實作，需要另外建立實作對應（refinement），影片課程最後一講即以此為主題[^wiki-tla][^lamport-video]。
- **工具維護**：TLA+ Toolbox 已不再積極維護，專案建議改用持續維護的 VS Code 擴充功能[^tla-release]。

## 總結

TLA+ 是一套以集合論與線性時序邏輯為基礎的形式規格語言，讓工程師在寫程式前以數學精確描述並行與分散式系統的設計，並透過 TLC、Apalache、TLAPS 等工具檢查安全性與活性。它由 Leslie Lamport 於 1999 年推出、2014 年推出 TLA+2，並在 AWS、Microsoft Azure 等大型系統中實際找出過難以測試發現的設計錯誤，於 2023 年成立 TLA+ Foundation 持續推動語言與工具發展。

---

## 參考資料

[^wiki-tla]: TLA+. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/TLA%2B

[^lamport-tla]: Lamport, L. (n.d.). TLA+. Retrieved 2026-12-18, from https://lamport.azurewebsites.net/tla/tla.html

[^lamport-tla2]: Lamport, L. (n.d.). TLA+ version 2. Retrieved 2026-12-18, from https://lamport.azurewebsites.net/tla/tla2.html

[^lf-press]: Linux Foundation. (2023, April 21). Linux Foundation launches TLA+ Foundation to promote adoption and development of TLA+ programming language. Retrieved 2026-12-18, from https://www.linuxfoundation.org/press/linux-foundation-launches-tlafoundation

[^tla-foundation]: TLA+ Foundation. (n.d.). TLA+ Foundation. Retrieved 2026-12-18, from https://foundation.tlapl.us/

[^lamport-book]: Lamport, L. (2002). Specifying systems: The TLA+ language and tools for hardware and software engineers. Addison-Wesley. Retrieved 2026-12-18, from https://lamport.azurewebsites.net/tla/book.html

[^lamport-video]: Lamport, L. (n.d.). TLA+ video course. Retrieved 2026-12-18, from https://lamport.azurewebsites.net/video/videos.html

[^lamport-pluscal]: Lamport, L. (2009, January 2). The PlusCal algorithm language. Retrieved 2026-12-18, from https://www.microsoft.com/en-us/research/publication/pluscal-algorithm-language/

[^tla-tools]: tlaplus. (n.d.). TLA+ and TLC tools. GitHub. Retrieved 2026-12-18, from https://github.com/tlaplus/tlaplus

[^tla-release]: tlaplus. (2026, December 16). TLA+ Toolbox v1.8.0 release notes. GitHub. Retrieved 2026-12-18, from https://github.com/tlaplus/tlaplus/releases/tag/v1.8.0

[^apalache]: Apalache. (n.d.). Apalache: Symbolic model checker for TLA+. Retrieved 2026-12-18, from https://apalache-mc.org/

[^tlaps]: Cousineau, D., Doligez, D., Lamport, L., Merz, S., Ricketts, D., & Vanzetto, H. (2012, August 29). TLA+ proofs. In Formal Methods (FM 2012), LNCS vol. 7436, pp. 147-154. Springer. Retrieved 2026-12-18, from https://arxiv.org/abs/1208.5933

[^amazon-cacm]: Newcombe, C., Rath, T., Zhang, F., Munteanu, B., Brooker, M., & Deardeuff, M. (2015). How Amazon Web Services uses formal methods. Communications of the ACM, 58(4), 66-73. Retrieved 2026-12-18, from https://www.amazon.science/publications/how-amazon-web-services-uses-formal-methods

[^amazon-why]: Newcombe, C. (2014). Why Amazon chose TLA+. In Y. Ait Ameur & K.-D. Schewe (Eds.), Abstract state machines, alloy, B, TLA, VDM, and Z (LNCS vol. 8477, pp. 25-39). Springer. Retrieved 2026-12-18, from https://link.springer.com/chapter/10.1007/978-3-662-43652-3_3

[^cosmos-tla]: Microsoft. (n.d.). Azure Cosmos TLA+. GitHub. Retrieved 2026-12-18, from https://github.com/Azure/azure-cosmos-tla
