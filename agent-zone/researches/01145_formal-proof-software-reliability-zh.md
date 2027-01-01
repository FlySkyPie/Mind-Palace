# 形式化證明如何改善軟體可靠性：通俗解釋

## 摘要

形式化證明（formal proof）在軟體領域的典型形態是「形式化驗證」（formal verification）：把程式應該滿足的條件寫成精確的數學規格（specification），再用數學論證（多半由電腦檢查）證明程式對**所有可能的輸入與執行路徑**都符合該規格[^fv-wiki]。它之所以能改善可靠性，核心原因是它回答的問題和測試不同：測試只能在一組抽樣的輸入上找錯，證明則處理「全部輸入」上的性質[^dijkstra]。代價是規格撰寫、證明撰寫與維護成本很高，而且證明保證的是「程式符合規格」，不是「規格符合真實世界需求」[^sel4-faq]。因此實務上分成兩個層次：少數高安全需求系統做完整證明（如 seL4 微核心、CompCert 編譯器），多數團隊使用輕量級形式化方法（模型檢視、型別系統、SMT 求解）在設計階段抓錯[^aws-cacm]。

---

## 1. 形式化證明在證明什麼

形式化驗證的骨架只有三件事[^fv-wiki]：

1. **規格（Specification）**：用數學語言寫出「這個程式應該做什麼」與「不該做什麼」。例如「這個函式對所有整數輸入都會回傳不小於輸入的值，且不會發生溢位」。
2. **程式（Implementation）**：實際的原始碼或可執行碼。
3. **證明（Proof）**：證明「程式滿足規格」的數學論證。論證由證明助手（如 Isabelle/HOL、Coq/Rocq）或自動求解器（SAT/SMT、模型檢視器）逐步檢查，確保沒有邏輯漏洞[^fv-wiki]。

關鍵字是「所有」。「對某些輸入正確」叫做測試通過；「對所有輸入正確」才叫做證明。Dijkstra 在 1970 年的《Notes on Structured Programming》裡把這個落差講得最直白：

> 「程式測試可以用來顯示程式的錯誤存在，但絕不可能顯示錯誤不存在。」[^dijkstra]

原因是可測試的輸入與狀態組合是指數成長的：n 個布林變數就有 2^n 種狀態，系統愈併發、愈分散，可達狀態數愈「天文級」，窮舉測試在物理上不可能[^model-checking][^aws-cacm]。

另外要區分兩個常被混用的詞：**驗證（verification）**問「有沒有把東西做對（符合規格）」；**確認（validation）**問「有沒有做對的東西（符合使用者需求）」[^boehm]。形式化證明主要強化前者；後者要靠需求工程與人判斷。一個系統可以通過形式化驗證，卻仍然不是使用者要的東西。

---

## 2. 三條主要技術路線

形式化方法不是單一技術，而是涵蓋不同自動化程度的工具鏈[^fv-wiki]：

| 路線 | 做法 | 自動化程度 | 適用場合 | 代表工具 |
|---|---|---|---|---|
| 模型檢視（model checking） | 將系統化為有限狀態模型，窮舉探索所有狀態是否違反性質 | 高，多半全自動 | 併發、分散式協定的設計 | TLA+/TLC、SPIN、NuSMV |
| 演繹驗證／定理證明（deductive verification） | 由程式與規格產生「證明義務」，交給證明助手或 SMT 求解器逐一證明 | 中，需人工引導 | 核心演算法、核心、編譯器 | Isabelle/HOL、Coq/Rocq、Dafny、F* |
| 輕量級方法：型別系統、抽象詮釋、靜態分析 | 用型別或抽象模型自動推導性質（如記憶體安全、無資料競爭） | 全自動 | 日常開發 | Rust 借用檢查器、SPARK、各類靜態分析器 |

三條路線的共同點：都把「正確性」變成可被機器檢查的數學命題，而不是靠人眼審查與抽樣測試的信心。差別在於適用規模與成本：模型檢視抓設計錯誤很划算，演繹驗證能做到「程式碼層級、無任何未明確行為」的保證，但需要專職的證明工程師[^aws-cacm][^sel4-proofs]。

下圖是完整驗證流程的骨架：

```mermaid
flowchart LR
    A["需求與設計"] --> B["形式化規格<br/>（應做什麼）"]
    C["實作程式碼"] --> D["證明義務<br/>（程式滿足規格的條件）"]
    B --> D
    D --> E{"證明助手 / SMT 求解器<br/>/ 模型檢視器"}
    E -->|通過| F["數學上保證：<br/>所有輸入都符合規格"]
    E -->|反例| G["錯誤路徑<br/>（進入除錯或改設計）"]
    G --> C
    G --> B
```

---

## 3. 它如何改善軟體可靠性

「改善可靠性」不是抽象口號，可以拆成六個具體機制。

### 3.1 把「可能有錯」變成「不可能有這類錯」

功能正確性證明一旦成立，會自動蘊含一大票常見缺陷不存在。以 seL4 為例，官方列出其功能正確性證明（在假設成立的前提下）直接推論出[^sel4-implications]：

- 沒有緩衝區溢位（buffer overflow）
- 沒有空指標解引用（null pointer dereference）
- 沒有型別錯誤的指標使用
- 沒有記憶體洩漏，也沒有「已釋放但仍被使用」的記憶體
- 沒有算術溢位與除零等異常
- 沒有未定義行為（undefined behavior）

換句話說，一整類 C 語言最致命的缺陷類別被一次性排除，而不是靠 fuzzer 一個一個碰運氣抓到。

### 3.2 抓得到「設計層」而非只是「實作層」的錯誤

很多最危險的錯誤不是程式碼寫錯，而是**設計本身在某個罕見交錯情況下就會出錯**；程式碼忠實地實作了錯誤的設計[^aws-cacm]。測試難以覆蓋這種情況，因為需要特定的事件順序。

AWS 的經驗是代表性證據。他們用 TLA+ 對 DynamoDB 的複製機制建模，模型檢視器找到一個可能導致資料遺失的缺陷，而

> 「最短的錯誤軌跡包含 35 個高階步驟」[^aws-cacm]

這個缺陷「穿過了廣泛的設計審查、程式碼審查與測試都未被發現」[^aws-cacm]。同一個團隊另外還有一個演算法，缺陷「穿過了多次設計與程式碼審查，且是在數個月測試之後才浮現」，而用 TLA+ 建模後，「TLC 模型檢視器在幾秒內就找到了」[^aws-cacm]。這說明形式化方法的價值不只在「更嚴格」，而在於它覆蓋的是測試根本到不了的狀態空間。

### 3.3 把隱含假設攤在陽光下，逼出邊界情況

寫規格本身就是一種除錯。AWS 的文章明白指出：「寫規格會找到錯誤」；而且許多參加者在兩到三週內就能學會 TLA+ 並產出有用的結果[^aws-cacm]。原因很簡單：非正式文件可以含糊帶過「大致上保證一致性」，形式化規格不行，必須把每個狀態、每個轉移、每個失敗假設寫清楚。許多矛盾與遺漏會在「寫到寫不出來」的那一刻暴露。

### 3.4 縮小「必須信任的東西」

要相信一個系統可靠，最後一定有一組東西是你選擇相信的（trusted computing base）。形式化證明的一大貢獻，是**明確列出並縮小**這組東西。以 seL4 為例，官方文件明列哪些部分**沒有**被證明、只能假設正確[^sel4-assumptions]：

- 約 340 行組譯碼（ARM 架構）
- 約 1,200 行開機程式碼
- 硬體本身行為正確
- DMA 裝置不存在或不會亂改記憶體
- 保密性證明不涵蓋計時側通道（timing channel）

另外，在 ARM 與 RISC-V 上 seL4 做到「二元碼正確性」證明：編譯器與連結器的輸出也被驗證，因此**不需要信任編譯器**[^sel4-proofs]。相對地，一般系統的信任基礎是「整包工具鏈 + 作業系統 + 驅動程式 + 硬體」，範圍大得多。把信任基礎從「數百萬行程式碼」壓到「數百行組譯 + 硬體」，是可靠性工程上非常實際的進展。

```mermaid
flowchart TB
    subgraph T1["一般系統的信任基礎"]
        A1["應用程式 + 函式庫"]
        A2["作業系統核心"]
        A3["編譯器與工具鏈"]
        A4["驅動程式與 DMA 裝置"]
        A5["硬體"]
        A1 --> A2 --> A3 --> A4 --> A5
    end
    subgraph T2["seL4 已驗證組態的信任基礎"]
        B1["規格與證明（機器檢查）"]
        B2["約 340 行組譯 + 約 1,200 行開機碼"]
        B3["硬體（假設）"]
        B1 --> B2 --> B3
    end
```

### 3.5 早期發現，成本最低

形式化方法通常在**設計與規格階段**就介入，而這正是修錯最便宜的時候。Bowen 在〈Seven Myths of Formal Methods〉中整理了常見誤解，其中一項就是「形式化方法太貴」；他的反駁是成本前移但總成本下降：錯誤在規格階段被發現，遠比在測試或保固期才發現便宜[^bowen]。AWS 的資料也支持這點：他們不是先寫完程式再驗證，而是「把 TLA+ 當成設計工具」，並且在模型檢視通過後，才敢做原本不敢做的效能最佳化（例如移除鎖或放寬訊息順序限制）[^aws-cacm]。

### 3.6 可靠與效能不一定衝突

一個常見誤解是「驗證過的系統一定比較慢」。實例顯示未必如此：

- seL4 的原始目標是「效能損失不超過 10%」，結果它不僅達標，官方宣稱在多數 IPC 基準上比同類微核心快 2 到 10 倍[^sel4-perf]。
- CompCert 的生成碼品質大約是 GCC 最佳化等級 -O1 的九成左右，比 GCC -O3 慢一些，但差距隨版本縮小[^compcert-manual]。
- 加密函式庫 HACL* 的 Curve25519 實作在 Firefox NSS 中反而比原本未驗證的版本快約 20%[^hacl-firefox]。

所以形式化是一種工程紀律，不是效能稅；有時因為規格迫使設計簡化，結果還更快。

---

## 4. 實例與規模：這些保證值多少錢

| 案例 | 驗證了什麼 | 關鍵數字與結果 |
|---|---|---|
| **seL4 微核心** | 功能正確性、二元碼正確性、完整性、機密性、可用性、系統初始化 | 核心約 10,000–16,000 行 C（依架構）；官方事實表列約 110 萬行證明[^sel4-proofs][^sel4-factsheet]；自 2009 年功能正確性證明完成以來「已驗證程式碼中沒有功能正確性缺陷」超過 15 年[^sel4-proofs] |
| **CompCert C 編譯器** | 編譯器核心段落與剖析器的語意保持（semantic preservation） | 2011 年 Csmith 隨機測試研究中，CompCert 是唯一「無法被找出錯誤碼」的編譯器，作者投入約六個 CPU 年的嘗試[^csmith]；2026 年 3 月，CompCert 通過 ATR 42/72 客機新世代多功能電腦（MFC_NG）的適航認證，首次可用於主張 DO-178C、DO-333、DO-330 的符合性[^compcert-news] |
| **AWS 的設計層驗證** | DynamoDB、S3、EBS 等分散式系統的設計模型 | TLA+ 模型檢視找到需 35 步才能重現的資料遺失缺陷；截至論文撰寫時，Amazon 工程師已將 TLA+ 用於 10 個大型複雜系統[^aws-cacm] |
| **AWS Zelkova** | IAM/S3 存取政策是否比參照政策更寬鬆 | 用 SMT 求解器把政策化為邏輯式並證明；服務規模達「每天十億次 SMT 查詢」[^aws-billion]；並已用規格與證明替換處理每秒十億次 API 呼叫的授權引擎[^aws-decade] |
| **HACL* 驗證密碼學** | 記憶體安全、功能正確、秘密獨立（抗側通道） | 自 Firefox 57（2017 年 11 月）起進入 NSS；是第一個採用形式化驗證密碼原語的主流瀏覽器[^hacl-firefox] |
| **IronFleet** | 分散式系統的安全性與活性 | 對 Paxos 複本狀態機庫與租約式分片鍵值儲存各證明其安全性規格與活性需求，且效能與參考實作相當；作者的目標是「把分散式系統的標準從『已測試』提升到『正確』」[^ironfleet] |

這些數字放在一起看，可以得到一個務實結論：**完整形式化證明目前只在「錯誤代價極高」與「規模可控」的系統上可行**（核心、編譯器、密碼原語、關鍵協定），但它回報的是「整類缺陷不存在」這種測試買不到的性質。

---

## 5. 代價、限制與常見誤解

只談好處會失真。形式化證明改善可靠性，但有明確邊界。

### 5.1 證明保證的是「程式符合規格」，不是「規格正確」

這是最重要的限制。seL4 的官方 FAQ 自己就說：若問「seL4 有沒有 bug」，答案取決於你對 bug 的定義——「在形式化驗證的意義下（程式實作規格），答案是沒有，但有證明假設的前提」；「對一般軟體使用者而言，答案可能是『有』，因為仍可能有硬體 bug 或未滿足的證明假設」[^sel4-faq]。形式化驗證是「相對於規格」的保證[^fv-wiki]，規格寫漏了、寫錯了，證明照樣通過。

### 5.2 證明有假設，假設之外不保證

如前節所列，seL4 明確假設：約 340 行組譯碼、約 1,200 行開機碼、硬體正常、DMA 裝置不亂來、且不含計時側通道[^sel4-assumptions]。這些假設在真實攻擊面中往往是關鍵（例如 DMA 與側通道），所以「已證明」不等於「安全」；seL4 官方也強調，核心被驗證不會自動讓整個系統安全[^sel4-faq]。

### 5.3 成本高、維護難

- **規格與證明的人力本身是主要成本。** seL4 的證明規模（約 110 萬行）遠大於程式碼規模（約 1–1.6 萬行）[^sel4-factsheet]，這樣的比例只有少數計畫負擔得起。
- **改一行程式可能要改一串證明。** 證明會綁定程式結構與不變量，維護必須持續投入。
- **規模化目前不現實。** 把這套做法套到數千萬行的通用作業系統，目前沒有可行路徑[^sel4-faq]。
- **需要方法論與訓練。** 演繹驗證要求使用者理解「為什麼系統正確」，而不只是把它交給工具[^fv-wiki]；即使是模型檢視，也得先學會寫規格（AWS 的經驗是兩到三週上手）[^aws-cacm]。

### 5.4 常見誤解（節錄 Bowen 的整理）

Bowen 在 1990 年的〈Seven Myths of Formal Methods〉中反駁了幾個流傳很廣的說法，今天仍然適用[^bowen]：

| 誤解 | 較準確的說法 |
|---|---|
| 「形式化方法可以保證軟體完美無錯」 | 只能保證實作符合規格；規格本身可能錯，證明工具也可能有錯 |
| 「只適合安全關鍵系統」 | 設計規格與模型檢視對一般商業軟體也有回報，尤其是併發與分散式系統 |
| 「需要數學家才學得會」 | 許多規格語言（如 TLA+）對工程師是可學習的；AWS 的實例證明兩到三週可上手 |
| 「太貴」 | 成本前移，但錯誤在規格階段修正通常比在測試或上線後便宜 |
| 「使用者無法參與」 | 形式化規格迫使需求精確化，可再轉譯成使用者看得懂的摘要與原型 |
| 「可以事後補做」 | 最大價值在設計階段；從既有程式碼反推規格難度高且收益小 |
| 「有現代工具就不需要了」 | 現代工具（模型檢視器、SMT 求解器、靜態分析器）本身就是形式化方法的產物 |

### 5.5 對來源的批判性提醒

本文引用的許多亮眼數字來自**專案官方網站與廠商部落格**（例如 seL4 的「15 年零缺陷」、AWS 的「每天十億次 SMT 查詢」、Mozilla 的「快 20%」）。這類來源的好處是第一手且常有同儕審查論文對應；限制是**倖存者偏差**與**範圍界定的模糊**：官方說「沒有功能正確性缺陷」，其意義是「沒有違反規格且落在證明假設內」的缺陷[^sel4-faq]，不等於「系統沒有可利用漏洞」。CompCert 的 Csmith 結果來自獨立學術團隊的隨機測試[^csmith]，AWS 的案例有 CACM 同儕審查文章[^aws-cacm]，這些是可信度較高的部分；至於行銷性質的效能與成本比較，應視為廠商宣稱而非中立量測。

---

## 6. 輕量級形式化方法：多數團隊的實務落點

完整證明成本太高，所以實務上多數團隊採用「輕量級形式化方法（lightweight formal methods）」：不追求證明整個系統，而是用形式化的工具在**關鍵設計**上取得「不可能有這類錯」的保證[^aws-cacm]。常見做法包括：

- **模型檢視規格（TLA+、Alloy）**：只對最難的併發或分散式部分建模、檢查性質。這是 AWS 的做法：不是驗證全部程式碼，而是驗證「哪個設計會壞」[^aws-cacm]。
- **型別系統**：Rust 的借用檢查器以仿射型別在編譯期保證記憶體安全與無資料競爭；這是「輕量級形式化」嵌入日常語言的典型[^fv-wiki]。
- **自動化驗證語言（Dafny、F*）**：把前置條件、後置條件、迴圈不變量寫在程式裡，由 SMT 求解器自動檢查，編譯器就像型別檢查器一樣回報錯誤[^fv-wiki]。
- **合約式設計與靜態分析**：斷言、不變量、抽象詮釋（abstract interpretation）可以在全自動、可終止的前提下排除整類缺陷，代價是有誤報[^fv-wiki]。
- **受驗證的元件替換**：直接使用已被驗證的函式庫（如 HACL* 密碼學[^hacl-firefox]）而不自己重寫，把驗證成本外部化。

這些做法的共同特徵是：**投資報酬率高、可漸進導入、可與原有測試並存**。它們不取代測試，而是把測試從「證明沒有 bug」的重擔中解放出來，讓測試專注在需求與整合層面[^aws-cacm]。

---

## 7. 什麼時候值得用

用一個簡單判斷表收束：

| 情境 | 建議 |
|---|---|
| 錯誤會造成傷亡、重大財務或國安損失（飛控、醫療、核能、核心） | 完整形式化驗證／高保證流程，值得投入 |
| 併發、分散式、共識、授權、加密等「狀態爆炸、測試難以覆蓋」的設計 | 模型檢視規格或 SMT 驗證，投報率高 |
| 所有程式碼 | 先用型別系統、靜態分析、合約與不變量，成本低而覆蓋廣 |
| 需求本身不穩定、規格還說不清 | 先做需求工程與確認（validation），形式化只會把錯的規格證得更牢 |
| 每日迭代、低風險的商業功能 | 測試與程式碼審查為主，形式化方法的效益不足以負擔成本 |

---

## 8. 結論

形式化證明改善軟體可靠性的方式，可以濃縮成四句話：

1. **它改變了問題的範圍**：從「我測過的輸入都對」變成「所有輸入都對」[^dijkstra]。
2. **它排除整類缺陷而非個別缺陷**：seL4 的功能正確性證明直接推出沒有緩衝區溢位、空指標、記憶體洩漏與未定義行為[^sel4-implications]。
3. **它抓的是設計層的罕見交錯**：AWS 的 35 步錯誤軌跡穿過了所有傳統審查與測試[^aws-cacm]。
4. **它把「需要相信的東西」講清楚並縮小**：明確列出未證明的假設，甚至不信任編譯器[^sel4-assumptions][^sel4-proofs]。

但它是「相對於規格的保證」，不是萬靈丹：規格錯誤、硬體與側通道假設、以及高昂的維護成本，都限定了它的適用範圍[^sel4-faq]。務實的結論是——**完整證明留給最關鍵的少量程式碼；輕量級形式化方法（模型檢視、型別系統、SMT）則是任何團隊都能用來提升可靠性的常規工具**。

---

## 參考文獻

[^fv-wiki]: Wikipedia. (n.d.). *Formal verification*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Formal_verification

[^dijkstra]: Dijkstra, E. W. (1970). *Notes on structured programming* (EWD249). Technische Hogeschool Eindhoven. https://www.cs.utexas.edu/users/EWD/transcriptions/EWD02xx/EWD249/EWD249.html

[^boehm]: Boehm, B. W. (1984). Verifying and validating software requirements and design specifications. *IEEE Software*, *1*(1), 75–88. https://doi.org/10.1109/MS.1984.233702

[^model-checking]: Wikipedia. (n.d.). *Model checking*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Model_checking

[^bowen]: Bowen, J. P. (1990). Seven myths of formal methods. *IEEE Software*, *7*(2), 66–72. https://doi.org/10.1109/52.75207

[^sel4-proofs]: seL4 Foundation. (n.d.). *Proofs*. Retrieved 2027-01-01, from https://sel4.systems/Verification/proofs.html

[^sel4-assumptions]: seL4 Foundation. (n.d.). *Assumptions*. Retrieved 2027-01-01, from https://sel4.systems/Verification/assumptions.html

[^sel4-implications]: seL4 Foundation. (n.d.). *Implications*. Retrieved 2027-01-01, from https://sel4.systems/Verification/implications.html

[^sel4-factsheet]: seL4 Foundation. (n.d.). *Fact sheet*. Retrieved 2027-01-01, from https://sel4.systems/About/fact-sheet.html

[^sel4-faq]: seL4 Foundation. (n.d.). *FAQ*. Retrieved 2027-01-01, from https://sel4.systems/About/FAQ.html

[^sel4-perf]: seL4 Foundation. (n.d.). *Performance*. Retrieved 2027-01-01, from https://sel4.systems/performance.html

[^compcert-manual]: Leroy, X., Blazy, S., Kästner, D., Schommer, B., Pister, M., & Ferdinand, C. (n.d.). *CompCert C: A trustworthy compiler*. Retrieved 2027-01-01, from https://compcert.org/man/manual001.html

[^compcert-news]: Leroy, X. (2026, March). *News*. CompCert. https://compcert.org/

[^csmith]: Yang, X., Chen, Y., Eide, E., & Regehr, J. (2011). Finding and understanding bugs in C compilers. In *Proceedings of the 32nd ACM SIGPLAN Conference on Programming Language Design and Implementation* (pp. 283–294). https://doi.org/10.1145/1993498.1993532

[^aws-cacm]: Newcombe, C., Rath, T., Zhang, F., Munteanu, B., Brooker, M., & Deardeuff, M. (2015). How Amazon Web Services uses formal methods. *Communications of the ACM*, *58*(4), 66–73. https://doi.org/10.1145/2699417

[^aws-billion]: Rungta, N. (2024). *A billion SMT queries a day* [Invited paper]. Amazon Science. https://www.amazon.science/publications/a-billion-smt-queries-a-day

[^aws-decade]: Cook, B. (2026, August 11). *A decade of mathematical certainty: Reflections on the Automated Reasoning Group*. Amazon Science. https://www.amazon.science/blog/a-decade-of-mathematical-certainty-reflections-on-the-automated-reasoning-group

[^hacl-firefox]: Mozilla Security Blog. (2017, September 13). *Verified cryptography for Firefox 57*. https://blog.mozilla.org/security/2017/09/13/verified-cryptography-firefox-57/

[^ironfleet]: Microsoft Research. (n.d.). *IronFleet: Proving practical distributed systems correct*. Retrieved 2027-01-01, from https://www.microsoft.com/en-us/research/publication/ironfleet-proving-practical-distributed-systems-correct/
