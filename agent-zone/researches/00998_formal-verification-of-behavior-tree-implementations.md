# 如何對行為樹實作進行形式化證明：以 behavior3js 為例

## 摘要

本報告回答一個具體的工程與研究問題：**給定一個現成的行為樹（Behavior Tree, BT）實作，例如 `behavior3/behavior3js`，要如何對它進行形式化證明（formal verification / formal proof）？**

核心結論是：**無法直接對一段 JavaScript 原始碼「證明」其行為，必須先為它建立一個數學語意（semantics），再把該語意轉譯進某個可判定的形式系統（模型檢驗器、定理證明器或 SMT 求解器），最後對形式化的性質（temporal logic 規格或 Hoare 式前後條件）進行驗證。** 對 behavior3js 而言，由於它是一個帶有共享黑板（Blackboard）、並且支援跨 tick 持續狀態（RUNNING）的 *stateful* 行為樹，最務實且已有成熟工具支撐的路線是：**抽取樹結構 → 定義逐 tick 的狀態轉移語意 → 轉譯為 nuXmv（SMV）模型 → 以 LTL/CTL 規格進行模型檢驗**，此即 BehaVerify 工具鏈所採用的方法。本報告亦整理其他路線（CSP、BIP、time automata、Fiacre/Tina、線性 Horn 子句、Coq 定理證明、執行期驗證），並提出一套針對 behavior3js 的具體落地流程與陷阱清單。

本報告為獨立文件，所有背景知識均收錄於本文內。

---

## 1. 問題界定：什麼叫做「對行為樹做形式化證明」

在一般軟體工程語境下，「形式化證明」可以指下列任一強度層次：

| 層次 | 目標 | 典型技術 |
|---|---|---|
| L0 測試 | 對有限輸入觀察行為是否如預期 | 單元測試、隨機測試 |
| L1 差分測試 | 兩份實作在相同輸入下行為一致 | differential testing、等價編碼比對 |
| L2 有界檢驗 | 在有限步數/有限狀態內窮舉反例 | bounded model checking（BMC）、SMT |
| L3 全狀態模型檢驗 | 對所有可達狀態驗證時序邏輯性質 | nuXmv、SPIN、UPPAAL、FDR |
| L4 演繹式證明 | 以公理系統推導出性質恆真 | Coq、Isabelle/HOL、HOL4 |

行為樹本身「只是資料結構加遍歷演算法」，真正的困難在於：**它的行為是離散時間的（每 tick 一次）、帶狀態的（RUNNING 會跨 tick 保留）、且依賴外部環境（黑板與感測器）**。因此要證明行為樹的性質，等同於證明一個 **離散時間、帶狀態的轉移系統（transition system）** 的性質，而這正是模型檢驗與時序邏輯的標準應用場景。

一個關鍵的語意學事實是：**行為樹與有限狀態機（FSA）在表達力上可以互相轉換**，Colledanchise 與 Ögren 證明行為樹可一般化（generalize）順序行為組合、包容架構（subsumption architecture）與決策樹[^colledanchise2017tor]，而 Serbinowska 等人進一步指出帶狀態行為樹（stateful BT）在允許無界輔助變數時是圖靈完備的，但其「有限化」的次類別恰等價於有限狀態自動機[^serbinowska2024]。這一點是後續所有模型檢驗方法的理論基礎：**只要能說明你的行為樹落在有限狀態次類別，就能用有限狀態模型檢驗器做完全驗證。**

---

## 2. behavior3js 的技術剖析

### 2.1 專案概況

`behavior3/behavior3js` 是 Behavior3 生態系的官方 JavaScript 實作，由 Renato de Pontes Pereira 建立，採用 MIT 授權。它是一個用於遊戲與代理（agent）AI 的行為樹函式庫，設計上允許「單一樹實例控制多個代理」，亦即樹本身無狀態，所有狀態存放於黑板[^b3js]。其 GitHub 專案約有 430 顆星、114 個 fork，最後一次程式碼提交為 2018 年 10 月 21 日，版本號 0.2.2[^b3js]。同一生態系尚有視覺化編輯器 `behavior3editor`（約 705 星）[^b3editor]、Python 移植 `behavior3py`（約 104 星）[^b3py]，以及社群維護的 Go 移植 `magicsea/behavior3go`（約 299 星）[^b3go]。

需要留意的是，該函式庫的 README 明確表示其節點設計「基於 Marzinotto 等人 (2014) 提出的行為樹形式定義」[^b3js][^marzinotto2014]。Marzinotto 等人的論文是機器人領域被廣泛引用的行為樹統一框架，定義了 Sequence、Selector、Parallel 等節點在含 RUNNING 狀態下的語意[^marzinotto2014]。這是把「程式碼」與「形式語意」接軌的第一把鑰匙。

### 2.2 執行生命週期

所有節點繼承自 `BaseNode`，其核心方法 `_execute(tick)` 定義了五階段生命週期[^b3js]：

```mermaid
flowchart TD
    A["_execute(tick)"] --> B["_enter(tick)"]
    B --> C{"節點是否已 open？"}
    C -- "否" --> D["_open(tick)"]
    C -- "是（上個 tick 回傳 RUNNING）" --> E
    D --> E["_tick(tick) → 回傳 status"]
    E --> F{"status == RUNNING？"}
    F -- "是" --> G["不關閉，保持 open"]
    F -- "否" --> H["_close(tick)"]
    G --> I["_exit(tick)"]
    H --> I
    I --> J["回傳 status"]
```

其中「是否已 open」由黑板中的 `isOpen` 旗標追蹤：若某節點上一個 tick 回傳 `RUNNING`，則本 tick 會跳過 `_open`，直接進入 `_tick`，這就是「記憶節點」得以跨 tick 續行的機制[^b3js]。此外 `BehaviorTree.tick()` 會在整棵樹走訪結束後，把所有「上一 tick 開啟、但本 tick 未被重新訪問」的節點強制關閉（資料結構為 `tick._openNodes`），這是保證狀態一致性的關鍵[^b3js]。

### 2.3 回傳狀態

狀態常數定義於 `src/constants.js`[^b3js]：

| 常數 | 值 | 意義 |
|---|---|---|
| `SUCCESS` | 1 | 任務成功 |
| `FAILURE` | 2 | 任務失敗 |
| `RUNNING` | 3 | 執行中，跨 tick 保留開啟狀態 |
| `ERROR` | 4 | 發生錯誤 |

注意 **`ERROR` 是 behavior3js 相對非標準的第四種狀態**，多數行為樹形式化文獻只考慮 SUCCESS/FAILURE/RUNNING 三態[^colledanchise2018]。這在形式化時必須明確定義 ERROR 的傳播規則，否則語意模型會與實作不一致。

### 2.4 節點目錄

behavior3js 內建節點可分四類[^b3js]：

- **合成節點（Composite，多子節點）**：`Sequence`、`Priority`（即傳統 Selector / Fallback）、`MemSequence`、`MemPriority`。其中 `Sequence` 依序執行，遇到非 SUCCESS 立即回傳；`Priority` 依序執行，遇到非 FAILURE 立即回傳；Mem 版本會記住上次執行到的子節點索引（存於黑板 `runningChild`），下次從該點續行[^b3js]。
- **裝飾節點（Decorator，單子節點）**：`Inverter`、`Limiter`、`MaxTime`、`Repeater`、`RepeatUntilFailure`、`RepeatUntilSuccess`。
- **動作節點（Action，葉節點）**：`Succeeder`、`Failer`、`Error`、`Runner`、`Wait`。
- **條件節點（Condition）**：核心僅提供基底類別，無內建條件節點，需使用者自訂[^b3js]。

一個重要事實：**behavior3js 標準庫中沒有 `Parallel` 節點**，也沒有隨機選擇節點[^b3js]。這與許多行為樹文獻默認的節點集合不同，形式化時必須以實作實際支援的節點集合為準。

### 2.5 黑板（Blackboard）

黑板提供三層記憶體範圍[^b3js]：

| 呼叫方式 | 範圍 |
|---|---|
| `set(key, value)` | 全域，跨所有樹共享 |
| `set(key, value, treeId)` | 單樹共享 |
| `set(key, value, treeId, nodeId)` | 單節點單樹私有 |

這三層範圍加上每個節點在記憶體中儲存的 `isOpen`、`runningChild`、計數器等，構成了行為樹的全部狀態空間。**形式化的狀態集合（state space）就是這些黑板變數的笛卡爾積加上各節點的開啟狀態**，這也直接決定了模型檢驗的可擴充性。

### 2.6 JSON 序列化格式

行為樹可透過 `BehaviorTree.load(data, names)` 從 JSON 載入，或以 `dump()` 匯出。JSON 結構包含 `root`（根節點 ID）與 `nodes`（節點表），合成節點用 `children` 陣列列出子節點，裝飾節點用 `child` 指向唯一子節點，`properties` 作為節點建構參數，自訂節點由第二個參數 `names` 解析[^b3js]。這份 JSON 是後續「抽取樹結構」步驟的天然輸入。

---

## 3. 為何需要形式化：行為樹的典型缺陷

實務上，行為樹的 bug 往往不是單一節點的錯，而是**組合語意**的錯：節點順序放錯導致永遠到不了某分支、記憶節點導致狀態殘留、RUNNING 與環境更新時序錯位、裝飾節點的迴圈上限與失敗語意不符預期。這類問題很難靠單元測試覆蓋，因為它們是「跨狀態、跨 tick 的時序性質」。這正是模型檢驗（以 LTL/CTL 描述時序性質並窮舉反例）能發揮價值之處，也是學界發展出 BehaVerify 等工具的動機[^serbinowska2022][^serbinowska2026]。

---

## 4. 形式化的方法光譜

### 4.1 行為樹的語意基礎

在動手驗證之前，必須先選定一套語意。文獻上有三條主要路線：

1. **操作語意（operational semantics）與指稱語意（denotational semantics）**：Martens 等人以線性邏輯（linear logic）為原子行為建立型別系統與操作語意，是首個對行為樹做語言設計層次形式化的作品[^martens2018]。
2. **CSP 語意**：Colvin 與 Hayes 以 CSP（Communicating Sequential Processes）加上 specification commands 為行為樹定義語意，是較早期的奠基工作[^colvin2011]。
3. **逐 tick 狀態轉移語意**：將行為樹視為離散時間的轉移系統，每個 tick 對應一次狀態轉移，這是模型檢驗方法的核心[^biggar2020][^serbinowska2024]。

### 4.2 路線一：模型檢驗（最成熟）

模型檢驗的思路是把行為樹「編譯」成某個模型檢驗器的輸入語言，再用時序邏輯規格去驗證。

- **nuXmv / nuSMV（BehaVerify）**：BehaVerify 是此路線的代表工具，由 Vanderbilt 大學 VeriVITAL 實驗室開發，MIT 授權，約 34 顆星[^behaverify]。它提供一個 DSL（`.tree` 檔）同時描述行為樹、環境、規格，再轉譯為 nuXmv 的 SMV 模型[^serbinowska2022][^serbinowska2026]。其關鍵技術是「fastforwarding」編碼：**讓 SMV 的一次轉移等同於行為樹的一個完整 tick**，把每個黑板變數展開成 `_stage_0 ... _stage_n`（SSA 風格），並把確定性的中間階段收斂為 `DEFINE`（不佔狀態）；同時移除節點狀態變數、對不可達子樹做 trimming[^behaverify]。此編碼與 tick 層級語意是 **bisimilar** 的，因此不改變規格語意，LTL 的 `X`（next）仍代表「下一個 tick」，且 bisimulation 保留完整 CTL*[^serbinowska2022]。在基準測試中，此編碼可處理 2,055 節點的行為樹，且狀態空間隨變數與其定義域成長，而非隨節點數成長[^behaverify]。
- **UPPAAL（timed automata）**：Matheu 等人提出 BT2Automata，把行為樹轉為時間自動機，用於 UPPAAL 的模型檢驗與 falsification[^matheu2025]。
- **Fiacre / Tina**：Ingrand 把行為樹轉為 Fiacre 語言（編譯為時間轉移系統），以 Tina 做離線 LTL/CTL 模型檢驗，並以 Hippo 做執行期驗證[^ingrand2025]。
- **BIP**：Wang 等人把每個行為樹節點編碼為一個 BIP（Behavior-Interaction-Priority）元件（延伸有限狀態自動機），把樹的邊編碼為互動，並附上正確性證明[^wang2024]。
- **CSP / FDR**：Hong 等人把候選行為樹轉為 CSP 模型，以 FDR 驗證器檢查，並結合蒙地卡羅樹搜尋（MCTS）進行由 LTL 規格引導的行為樹合成[^hong2023]。

### 4.3 路線二：SMT 與線性 Horn 子句

Henn 等人提出把行為樹結構、葉節點動作與安全性質編碼為**線性限制 Horn 子句（Linear Constrained Horn Clauses, CHC）**，交由 Z3 等 SMT 求解器求解，達成自動化的安全性質驗證[^henn2022]。其開源工具為 ArcadeBT[^arcadebt]。此路線適合驗證「不變式（invariant）」型的性質，且不需要完整展開狀態空間。

### 4.4 路線三：定理證明

把行為樹放進 Coq、Isabelle/HOL 等互動式定理證明器，可以對任意（含無界）狀態的行為樹做演繹式證明。目前沒有直接針對行為樹的成熟 Coq 函式庫，最接近的基礎建設是 **Interaction Trees（ITrees）**：一套在 Coq 中表示遞迴與帶副作用程式的框架，可用來為行為樹這類反應式控制結構建立完全機械化的語意[^xia2020]。此路線強度最高（L4），但人力成本也最高，通常只用於安全關鍵、狀態無界的場景。

### 4.5 路線四：執行期驗證與執行期監控

若無法在設計期窮舉所有環境，可在執行期掛上監控器（monitor）。Colledanchise 等人形式化了行為樹的「執行情境」（以訊息傳遞模型描述同步/非同步組合），並由此自動生成執行期監控器[^colledanchise2021]。BehaVerify 亦支援把 LTL 公式編譯為執行期監控器，並帶觸發動作（contingency monitor）[^behaverify]。此路線可視為設計期證明的互補：**設計期證明覆蓋所有可能環境，執行期監控覆蓋模型假設之外的意外。**

### 4.6 路線五：驗證引導的合成（verification-guided synthesis）

反過來，也可以「由性質合成行為樹」：Colledanchise 等人提出由規格合成「正確建構（correct-by-construction）」的行為樹[^colledanchise2017synthesis]，Hong 等人則以 CSP 驗證回饋引導 MCTS 搜尋行為樹結構[^hong2023]。若目的是「產出可證明正確的行為樹」，此路線比「事後驗證既有樹」更根本。

```mermaid
flowchart LR
    BT["行為樹實作<br/>(如 behavior3js)"] --> SEM["建立形式語意<br/>(操作/指稱/CSP/tick 轉移)"]
    SEM --> MODEL["轉譯為形式模型"]
    MODEL --> M1["nuXmv / SMV"]
    MODEL --> M2["UPPAAL 時間自動機"]
    MODEL --> M3["Fiacre / Tina"]
    MODEL --> M4["BIP"]
    MODEL --> M5["CSP / FDR"]
    MODEL --> M6["CHC / SMT (Z3)"]
    MODEL --> M7["Coq / ITrees"]
    M1 --> V["以 LTL/CTL 規格驗證"]
    M2 --> V
    M3 --> V
    M4 --> V
    M5 --> V
    M6 --> V
    M7 --> V
    V --> R["反例或證明"]
    R --> RV["執行期監控器<br/>(互補)"]
```

---

## 5. 針對 behavior3js 的落地流程

以下提出一套把 behavior3js 實際接上形式化驗證的具體步驟。此流程綜合前述文獻方法，並針對 behavior3js 的實作特性調整。

### 步驟 1：抽取中間表示（IR）

利用 `BehaviorTree.dump()` 匯出 JSON[^b3js]，將其解析為一棵型別化的中間樹。此階段需完成：

- 確認樹中僅使用實作支援的節點集合（見 §2.4），因為**沒有 Parallel 節點**，任何聲稱含平行節點的規格都與實作不符。
- 展開自訂節點（透過 `load` 的第二參數 `names`）[^b3js]。
- 靜態檢查樹結構：裝飾節點必須恰有一子、合成節點子節點數符合定義、`root` 必須存在。

### 步驟 2：定義逐 tick 狀態轉移語意

這是整個流程的核心。需要形式化定義：

1. **狀態集合** `Σ`：所有黑板變數（三層範圍）的賦值，加上每個節點的 `isOpen` 旗標與記憶索引（如 `runningChild`）所構成的笛卡爾積。若變數定義域為有限，則 `Σ` 有限，可用 BDD 為基礎的模型檢驗；若有無界整數/實數，則需改用 SMT 為基礎的檢驗器，且 CTL 不保證可判定[^behaverify]。
2. **轉移函數** `tick_T : Σ → Σ × Status`：模擬 `_execute` 的五階段生命週期與 §2.2 的強制關閉邏輯[^b3js]。特別注意 RUNNING 節點會跳過 `_open`，因此轉移函數必須帶「上一個 tick 的開啟集合」作為輸入的一部分。
3. **狀態常數與傳播規則**：明確定義 SUCCESS/FAILURE/RUNNING/ERROR 四態如何沿樹向上傳播（尤其 ERROR 是 behavior3js 特有，須明確定義）[^b3js]。
4. **環境模型**：定義黑板中「非行為樹控制」的部分如何逐 tick 更新（對應 BehaVerify 的 `env` 與 `environment_update` 概念）[^behaverify]。

### 步驟 3：轉譯為 nuXmv（SMV）模型

沿用 BehaVerify 的 fastforwarding 思路[^behaverify]：

- 對每個黑板變數 `x` 產生 `x_stage_0 ... x_stage_n`。
- 以 `next(x_stage_0) := x_stage_n` 連結 tick 邊界。
- 把確定性的中間階段寫成 `DEFINE`（零狀態成本）。
- 對每節點產生 `DEFINE` 表示其活動狀態與回傳狀態，而非為每個節點配置獨立狀態變數。
- 對由 `tick_prerequisite` 與祖先守衛判定為不可達的子樹做 trimming（此為 sound 但 incomplete 的優化）。

### 步驟 4：撰寫 LTL/CTL 規格

以時序邏輯描述你真正想證明的性質。對應到行為樹，常見的性質模式包括：

| 性質類型 | LTL / CTL 表述（概念式） |
|---|---|
| 安全性：永不進入危險狀態 | `G ¬danger` / `AG ¬danger` |
| 活性：終將達成目標 | `F goal` / `AF goal` |
| 反應性：事件觸發後必回應 | `G (trigger → F response)` |
| 公平性：某分支若持續可行則終被執行 | `G F enabled → G F executed` |
| 節點活性：某節點終將成功 | `(success, node)` 搭配 `AF` 等[^behaverify] |

BehaVerify 的規格語言支援 `INVARSPEC`、`LTLSPEC`、`CTLSPEC`，並提供節點層級述詞如 `(active, node)`、`(success, node)`、`(running, node)`、`(failure, node)`，以及階段化變數引用與 `(state node)` 等[^behaverify]。經驗上，若有純狀態不變式，優先用 `INVARSPEC`，因為模型檢驗器檢查不變式遠比檢查一般時序性質有效率[^behaverify]。

### 步驟 5：執行並解讀結果

執行 nuXmv 檢驗，解讀兩種結果：

- **反例（counterexample）**：模型檢驗器會給出一條違反規格的行為軌跡（trace），可據此修正行為樹或規格。實務上 CTL 通常較 LTL 快，但反例較難讀[^behaverify]。
- **證明**：若規格為真，則在所有可達狀態下性質成立；需注意此保證相對於環境模型（nondeterminism 被建模為最壞情況，而非機率分布）[^behaverify]。

### 步驟 6：以差分測試驗證語意忠實度

形式化模型「是否忠實反映 JavaScript 實作」本身也是一個必須驗證的命題。BehaVerify 採用差分測試（differential testing）：同一份 IR 同時生成 Python、Haskell、nuXmv、C++ 等多個後端，讓可執行的後端與模型檢驗結果互相對照[^behaverify]。對 behavior3js 而言，可直接在 Node.js 上執行原始實作，與生成模型在相同輸入序列下比對逐 tick 的回傳狀態，作為語意正確性的經驗證據。

```mermaid
sequenceDiagram
    participant JS as behavior3js (Node.js)
    participant IR as 中間表示
    participant SMV as nuXmv 模型
    participant MC as 模型檢驗器
    JS->>IR: dump() JSON 與自訂節點
    IR->>SMV: fastforwarding 轉譯
    IR->>JS: 生成可執行對照模型
    MC->>SMV: LTL/CTL 規格
    SMV-->>MC: 反例 / 證明
    JS-->>IR: 逐 tick 狀態 (差分測試)
    IR-->>SMV: 語意一致性比對
```

---

## 6. 具體範例：一個可驗證的小型行為樹

考慮一個行為樹：根為 `Priority`，子節點為「序列：檢查電量充足 → 執行任務」與「後備節點：充電」。想要證明的性質是：**若電量終將充足，則終將執行任務**。

對應行為樹（JSON 概念式）[^b3js]：

```json
{
  "root": "n1",
  "nodes": {
    "n1": { "name": "Priority", "children": ["n2", "n5"] },
    "n2": { "name": "Sequence", "children": ["n3", "n4"] },
    "n3": { "name": "CheckBattery", "properties": { "threshold": 20 } },
    "n4": { "name": "DoTask" },
    "n5": { "name": "Charge" }
  }
}
```

對應 LTL 規格（概念式）：

```text
-- 安全性：永不執行任務且同時電量不足
LTLSPEC G (do_task -> battery_ok)

-- 活性：若電量終將充足，則終將執行任務
LTLSPEC (G F battery_ok) -> (G F do_task)
```

將此樹轉為 SMV 後，即可用 nuXmv 檢查上述兩條規格：第一條為安全性（理應成立），第二條為活性（需視環境公平性假設而可能失敗，失敗時會給出反例軌跡）。此範例展示了「同一棵樹，用時序邏輯描述不同性質，交由模型檢驗器窮舉反例」的完整循環。

---

## 7. 陷阱與挑戰

針對 behavior3js 做形式化時，以下陷阱最容易導致「模型證明通過、實作卻出錯」：

1. **ERROR 第四態**：behavior3js 有 `ERROR = 4` 狀態，多數形式化文獻只考慮三態，若模型忽略 ERROR，則某些分支的傳播語意會失真[^b3js][^colledanchise2018]。
2. **RUNNING 與強制關閉**：`BehaviorTree.tick()` 會在走訪後強制關閉「上個 tick 開啟、本 tick 未訪問」的節點[^b3js]。此邏輯是許多 bug 的來源，形式轉移函數必須精確重現它。
3. **MemSequence / MemPriority 的隱藏狀態**：記憶節點把 `runningChild` 存於黑板[^b3js]，這使得看似「無狀態」的合成節點實際上帶狀態，直接影響狀態空間大小。
4. **黑板三層範圍**：全域、單樹、單節點三種範圍[^b3js]在形式化時若未區分，會錯誤合併本應獨立的狀態。
5. **`MaxTime` 與 `Wait` 的真實時間**：這兩個節點依賴毫秒級實際時間[^b3js]，而典型模型檢驗器是離散時間的。若要精確建模，需引入時間自動機（如 UPPAAL）[^matheu2025]或以 tick 計數器近似（BehaVerify 預設節點瞬時完成、長時間運算須回傳 RUNNING）[^behaverify]。
6. **無平行節點**：behavior3js 標準庫無 `Parallel`[^b3js]，任何含平行語意的規格需先確認實作是否支援，或改用生態系其他實作。
7. **JavaScript 副作用**：葉節點是任意 JS 函式，可能有 I/O 副作用。形式化前必須以抽象模型（如 BehaVerify 的 action/environment 區分）界定副作用邊界，否則無法保證健全性[^behaverify]。
8. **非確定性的語意方向**：環境的隨機性若建模為非確定性（nondeterminism），模型檢驗的結論是「最壞情況」保證，而非機率保證[^behaverify]。若要機率性質，需改用 PRISM 等機率模型檢驗器。
9. **版本漂移**：behavior3js 最後提交於 2018 年[^b3js]，若你的專案 fork 後修改過節點語意，必須以你的 fork 為形式化對象，而非上游版本。
10. **子樹重用不攤提驗證成本**：BehaVerify 會在生成 IR 時展開所有子樹，模型是「整棵樹一次驗證」，沒有 assume-guarantee 或 per-subtree 契約機制[^behaverify]。因此驗證成本無法靠「先驗證子樹再替換」來分攤。

---

## 8. 工具比較

| 工具 / 路線 | 目標形式系統 | 可驗證性質 | 適合對象 | 相對弱點 |
|---|---|---|---|---|
| BehaVerify | nuXmv (SMV) | INVAR / LTL / CTL | 有限狀態、含黑板的行為樹 | 整樹一次驗證、無子樹契約[^behaverify] |
| BT2Automata | UPPAAL 時間自動機 | 時序性質、falsification | 含時間約束的行為樹 | 工具較新[^matheu2025] |
| 行為樹 → Fiacre | Tina | LTL / CTL、執行期驗證 | 機器人系統 | 需學習 Fiacre[^ingrand2025] |
| BT → BIP | BIP + nuXmv | 元件式性質 | 元件化系統 | 轉譯較重[^wang2024] |
| BT → CSP | FDR 驗證器 | CSP refinement | 合成導向 | 主要用於合成[^hong2023] |
| CHC / ArcadeBT | Z3 (SMT) | 不變式、安全性 | 無界狀態 | 不適用一般時序性質[^henn2022] |
| ITrees in Coq | Coq | 任意性質（演繹式） | 安全關鍵、無界狀態 | 人力成本高[^xia2020] |
| 執行期監控 | 監控器 | 執行期安全性 | 模型假設之外的意外 | 非設計期證明[^colledanchise2021] |

---

## 9. 建議的實務流程

綜合以上，對 behavior3js 這類實作，建議採分層策略：

1. **先做差分測試（L1）**：以 `dump()` 匯出樹，於 Node.js 與生成模型間做逐 tick 比對，確保語意理解正確。這是所有後續工作的地基。
2. **以 BehaVerify 式編碼做全狀態模型檢驗（L3）**：針對有限狀態子集，將樹轉為 nuXmv，驗證安全性與活性。此路線工具最成熟（文獻累積最多）。
3. **對含時間約束的節點補以時間自動機（如 UPPAAL）**：處理 `Wait`、`MaxTime`。
4. **對無界狀態或安全關鍵子系統，考慮 CHC/SMT 或 Coq 演繹式證明（L2/L4）**。
5. **在執行期部署監控器（互補）**：覆蓋環境模型假設之外的意外。
6. **若目標是產出可證明正確的樹，改用驗證引導的合成路線**。

---

## 10. 批判性反思

- **來源權威性**：本報告引用的語言語意與模型檢驗方法，主要來自 IEEE（RA-L、IROS、ICRA、TRO）、Springer（SEFM、FMICS、FACS、SETTA）、ACM（POPL、HSCC）與 EPTCS 等經同儕審查的會議與期刊，可信度高。BehaVerify 為較新的工具，其 2026 年論文屬 EPTCS（會議論文集），並有 2022 年 SEFM 論文與開源程式碼相互佐證，可信度中等偏高。
- **時效性**：行為樹形式化在 2020 年後快速發展（Biggar 2020、Henn 2022、Wang 2024、Ingrand 2025、Matheu 2025、BehaVerify 2022/2026），本報告已納入最新成果。behavior3js 本身自 2018 年後未再更新[^b3js]，其語意相對穩定。
- **佐證與衝突**：行為樹可一般化 FSA 與決策樹，此結論同時有 Colledanchise 等人 2014/2017 與 Serbinowska 等人 2024 的相互印證[^colledanchise2017tor][^serbinowska2024]。帶狀態行為樹的圖靈完備性由 Serbinowska 等人證明，屬單一研究群結論，尚待更廣泛複驗[^serbinowska2024]。
- **偏誤風險**：BehaVerify 的量化比較（可處理 2,055 節點、狀態空間隨變數而非節點成長）來自其自身論文[^behaverify]，屬自我評估，應保留態度。本文引用的 GitHub 星數為快照值，會隨時間變動。
- **限制誠實揭露**：本報告未能找到直接以 Coq/Isabelle 機械化行為樹的專文，ITrees 為最接近的基礎建設，屬間接關聯[^xia2020]。此外，多份 2026 年 arXiv 編號的來源（如 BehaVerify 2026 全文）年代極新，若尚未正式定稿，細節可能變動。

---

## 11. 結論

要對 behavior3js 進行形式化證明，關鍵不在於「對 JavaScript 碼本身證明」，而在於建立一條 **實作 → 語意 → 形式模型 → 規格 → 驗證器** 的完整鏈路。行為樹可轉換為有限狀態系統的性質，使得模型檢驗成為最務實的路線，而 BehaVerify 的 fastforwarding 編碼正是針對「帶黑板、帶跨 tick 狀態的行為樹」所設計的成熟方案。實務上應以差分測試確保語意忠實度、以 nuXmv 做有限狀態的 LTL/CTL 檢驗、以時間自動機處理時間節點、以執行期監控覆蓋模型假設之外的情況。對 behavior3js 特有的 ERROR 第四態、RUNNING 強制關閉、記憶節點隱藏狀態與黑板三層範圍，於語意定義階段必須格外謹慎，否則「證明通過」與「實作正確」之間仍會有落差。

---

## 參考文獻

[^b3js]: behavior3. (2018, October 21). *behavior3js* [Computer software]. Retrieved 2026-11-12, from https://github.com/behavior3/behavior3js

[^b3editor]: behavior3. (n.d.). *behavior3editor* [Computer software]. Retrieved 2026-11-12, from https://github.com/behavior3/behavior3editor

[^b3py]: behavior3. (n.d.). *behavior3py* [Computer software]. Retrieved 2026-11-12, from https://github.com/behavior3/behavior3py

[^b3go]: magicsea. (n.d.). *behavior3go* [Computer software]. Retrieved 2026-11-12, from https://github.com/magicsea/behavior3go

[^marzinotto2014]: Marzinotto, A., Colledanchise, M., Smith, C., & Ögren, P. (2014). Towards a unified behavior trees framework for robot control. *2014 IEEE International Conference on Robotics and Automation (ICRA)*, 5420-5427. https://doi.org/10.1109/ICRA.2014.6907656

[^colledanchise2018]: Colledanchise, M., & Ögren, P. (2018). *Behavior trees in robotics and AI: An introduction*. CRC Press. Retrieved 2026-11-12, from https://arxiv.org/abs/1709.00084

[^colledanchise2017tor]: Colledanchise, M., & Ögren, P. (2017). How behavior trees modularize hybrid control systems and generalize sequential behavior compositions, the subsumption architecture, and decision trees. *IEEE Transactions on Robotics, 33*(2), 372-389. https://doi.org/10.1109/TRO.2016.2633567

[^colledanchise2017synthesis]: Colledanchise, M., Murray, R. M., & Ögren, P. (2017). Synthesis of correct-by-construction behavior trees. *2017 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 6039-6046. https://doi.org/10.1109/IROS.2017.8206502

[^colledanchise2021]: Colledanchise, M., Cicala, G., Domenichelli, D. E., Natale, L., & Tacchella, A. (2021). Formalizing the execution context of behavior trees for runtime verification of deliberative policies. *2021 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*. https://doi.org/10.1109/IROS51168.2021.9636129

[^colvin2011]: Colvin, R. J., & Hayes, I. J. (2011). A semantics for behavior trees using CSP with specification commands. *Science of Computer Programming, 76*(10), 891-914. https://doi.org/10.1016/j.scico.2010.11.007

[^martens2018]: Martens, C., Butler, E., & Osborn, J. C. (2018). A resourceful reframing of behavior trees. *arXiv*. Retrieved 2026-11-12, from https://arxiv.org/abs/1803.09099

[^biggar2020]: Biggar, O., & Zamani, M. (2020). A framework for formal verification of behavior trees with linear temporal logic. *IEEE Robotics and Automation Letters, 5*(2), 2341-2348. https://doi.org/10.1109/LRA.2020.2970634

[^biggar2021]: Biggar, O., Zamani, M., & Shames, I. (2021). An expressiveness hierarchy of behavior trees and related architectures. *IEEE Robotics and Automation Letters, 6*(3), 5397-5404. https://doi.org/10.1109/LRA.2021.3074883

[^serbinowska2022]: Serbinowska, S. S., & Johnson, T. T. (2022). BehaVerify: Verifying temporal logic specifications for behavior trees. *Software Engineering and Formal Methods (SEFM 2022), Lecture Notes in Computer Science, 13550*, 307-323. https://doi.org/10.1007/978-3-031-17108-6_19

[^serbinowska2024]: Serbinowska, S. S., Robinette, P., Karsai, G., & Johnson, T. T. (2024). Formalizing stateful behavior trees. *Formal Methods for Autonomous Systems (FMAS 2024), EPTCS, 411*, 201-218. https://doi.org/10.4204/EPTCS.411.14

[^serbinowska2026]: Serbinowska, S. S., Wooding, B., Manzanas Lopez, D., Nam, L., Tumlin, A. M., Potteiger, N. K., Zhang, H., & Johnson, T. T. (2026). BehaVerify: A formal verification tool for behavior trees. *Formal Methods for Autonomous Systems (FMAS 2026), EPTCS, 457*, 91-109. https://doi.org/10.4204/EPTCS.457.7

[^behaverify]: verivital. (2026). *BehaVerify* [Computer software]. Retrieved 2026-11-12, from https://github.com/verivital/behaverify

[^henn2022]: Henn, T., Völker, M., Kowalewski, S., Trinh, M., Petrovic, O., & Brecher, C. (2022). Verification of behavior trees using linear constrained Horn clauses. *Formal Methods for Industrial Critical Systems (FMICS 2022), Lecture Notes in Computer Science, 13487*, 211-225. https://doi.org/10.1007/978-3-031-15008-1_14

[^arcadebt]: embedded-software-laboratory. (n.d.). *ArcadeBT* [Computer software]. Retrieved 2026-11-12, from https://github.com/embedded-software-laboratory/ArcadeBT

[^wang2024]: Wang, Q., Dai, H., Zhao, Y., Zhang, M., & Bliudze, S. (2024). Enabling behaviour tree verification via a translation to BIP. *Formal Aspects of Component Software (FACS 2024), Lecture Notes in Computer Science, 15189*, 3-20. https://doi.org/10.1007/978-3-031-71261-6_1

[^hong2023]: Hong, W., Chen, Z., Li, M., Li, Y., Huang, P., & Wang, J. (2024). Formal verification based synthesis for behavior trees. *Theoretical Aspects of Software Engineering (SETTA 2023), Lecture Notes in Computer Science, 14464*, 72-91. https://doi.org/10.1007/978-981-99-8664-4_5

[^ingrand2025]: Ingrand, F. (2025). A formal implementation of behavior trees to act in robotics. *arXiv*. Retrieved 2026-11-12, from https://arxiv.org/abs/2502.11904

[^matheu2025]: Matheu, R., Puranic, A. G., Baras, J. S., & Belta, C. (2025). BT2Automata: Expressing behavior trees as automata for formal control synthesis. *Proceedings of the 28th ACM International Conference on Hybrid Systems: Computation and Control (HSCC '25)*. https://doi.org/10.1145/3716863.3718042

[^xia2020]: Xia, L., Zakowski, Y., He, P., Hur, C.-K., Malecha, G., Pierce, B. C., & Zdancewic, S. (2020). Interaction trees: Representing recursive and impure programs in Coq. *Proceedings of the ACM on Programming Languages, 4*(POPL), Article 51. https://doi.org/10.1145/3371119
