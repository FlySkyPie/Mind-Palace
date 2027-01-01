# 行為樹的形式化與執行語意：Marzinotto 等人（2014）第 III 節研究報告

**報告編號：** 01132  
**產出日期：** 2027-01-01  
**語言：** 繁體中文（台灣）

## 摘要

本報告以 Marzinotto、Colledanchise、Smith 與 Ögren 於 2014 年 IEEE ICRA 發表的論文《Towards a Unified Behavior Trees Framework for Robot Control》第 III 節「Behavior Trees」為對象，整理該節如何以統一的數學語言描述行為樹（Behavior Tree, BT）[^bt14]。第 III 節的核心內容有四項：以有向無環圖（DAG）界定 BT 的結構與節點組成；以 tick 為核心的週期執行模型與各節點類型的行為；節點回傳 Success、Failure、Running 狀態的規則；以及 Action 與 Condition 的狀態子集合（state subsets）定義，並以子集合交集容納遲滯（hysteresis）[^bt14]。本報告除重述與詮釋原文外，亦對照後續行為樹專書與期刊論文的形式化[^book18][^tro17]，並指出第 III 節在術語精確性、子集合交集語意與同步模型假設上的不足。

## 1. 文獻定位與第 III 節的角色

該論文為 ICRA 2014 會議論文，頁碼 5420–5427，DOI 為 10.1109/ICRA.2014.6907656，作者來自瑞典皇家理工學院（KTH）[^bt14]。論文指出，既有行為樹文獻缺乏機器人與控制應用所需的數學嚴謹性與一致性，因此採取兩步途徑：先回顧並比較既有行為樹文獻，再提出統一的 BT 框架以及 BT 與受控混合動力系統（CHDS）之間的等價概念[^bt14]。

論文列出的主要貢獻包括：更精確且精簡的 BT 框架、Action 與 Condition 子集合的引入、Node\\* 與 Decorator~ 兩種節點延伸的形式化與動機、以及 BT 與 CHDS 的等價性[^bt14]。其中前兩項即由第 III 節直接提供；後續第 IV 節（Node\\*）、第 V 節（Decorator~）與第 VII 節（等價性）的論證，均建立在本節的節點定義、執行模型與子集合語意之上[^bt14]。

此論文並列於後續行為樹專書的參考文獻之中；該專書與 2017 年 IEEE Transactions on Robotics 論文進一步以狀態空間與回傳狀態函數重述行為樹，並證明行為樹可模組化混合控制系統、涵蓋序列行為組合、包容架構（subsumption architecture）與決策樹[^book18][^tro17]。Crossref 的 DOI 中介資料顯示此論文有約 166 筆被引用紀錄（擷取於 2027-01-01）[^crossref]。

## 2. 圖論定義

第 III 節對 BT 的結構定義可歸納如下[^bt14]：

- BT 是一個有向無環圖 $\mathcal{G}(\mathcal{V}, \mathcal{E})$，具有 $|\mathcal{V}|$ 個節點與 $|\mathcal{E}|$ 條邊。
- 對於一對相連節點，出邊端點稱為父節點（parent），入邊端點稱為子節點（child）。
- 沒有子節點的節點稱為葉節點（leaf）；唯一沒有父節點的節點稱為 Root。
- 除 Root 以外，每個節點皆為六種型態之一：四種非葉（控制流）節點（Selector、Sequence、Parallel、Decorator），以及兩種葉（執行）節點（Action、Condition）。

原文同時指出，此定義不同於傳統圖論中的樹[^bondy]：參照 Johansson 與 Dell'Acqua 的作法，除 Root 與其唯一子節點外，任何節點都允許擁有多個父節點，以便重複使用子樹而無須複製[^bt14]。不過作者隨即表示，為提升可讀性，實務上主張禁止多重父節點，並將子樹重用改在執行節點的層級進行[^bt14]。

依標準圖論術語，樹是連通且無環的無向圖，DAG 是不含任何有向環的有向圖；支根樹（arborescence）要求每個非根節點恰有一個父節點，而 polytree 則是底層無向圖為樹的 DAG[^tree][^dag][^poly]。因此，當多重父節點被允許時，第 III 節所定義的 BT 精確而言是具唯一來源的根有向無環圖，而非嚴格的支根樹；若保留作者自己建議的「禁止多重父節點」，則結構才回復為支根樹。此術語寬鬆之處將於第 9 節進一步評述。

## 3. 節點類型

原文表 III 列出七種節點類型（七列中將 Root 也列為一類），其成功、失敗與執行中條件整理如下表[^bt14]。表中 Ch 表示子節點（children），N 為子節點數，S、F ∈ ℕ 為 Parallel 節點的參數。

| 節點類型 | 符號 | 成功條件 | 失敗條件 | 執行中條件 |
|---|---|---|---|---|
| Root | ∅ | 整棵樹為 S | 整棵樹為 F | 整棵樹為 R |
| Selector | ? | 1 個子節點為 S | N 個子節點皆為 F | 1 個子節點為 R |
| Sequence | → | N 個子節點皆為 S | 1 個子節點為 F | 1 個子節點為 R |
| Parallel | ⇒ | ≥ S 個子節點為 S | ≥ F 個子節點為 F | 其他情況 |
| Decorator | δ | 依實作而定 | 依實作而定 | 依實作而定 |
| Action n | ◇ | Xₙ(t) ∈ Sₙ | Xₙ(t) ∈ Fₙ | Xₙ(t) ∈ Rₙ |
| Condition n | ○ | Xₙ(t) ∈ Sₙ | Xₙ(t) ∈ Fₙ | 永不 |

```mermaid
flowchart TD
    R["Root（唯一無父節點）"] --> ALL["其餘非 Root 節點"]
    ALL --> CF["控制流節點（非葉）"]
    ALL --> EX["執行節點（葉）"]
    CF --> SEL["Selector（?）"]
    CF --> SEQ["Sequence（→）"]
    CF --> PAR["Parallel（⇒）"]
    CF --> DEC["Decorator（δ）"]
    EX --> ACT["Action（◇）"]
    EX --> CON["Condition（○）"]
```

原文正文稱除 Root 外有「六種」節點，而表 III 標題與內容列為「七種」，差異僅來自是否把 Root 併入計數；Root 在演算法上只是一條轉接（Algorithm 7：回傳 `Tick(child(0))`）[^bt14]。

## 4. tick 執行模型

第 III 節的執行模型以 tick 為核心[^bt14]：

1. Root 以頻率 $f_{tick}$ 週期性地產生啟用訊號，稱為 tick，並依各節點的演算法沿分支傳遞。
2. tick 抵達葉節點時，該節點執行 Action 或 Condition 的一個週期。Action 可以改變系統組態，回傳 Success、Failure 或 Running 三種狀態之一；Condition 不能改變系統組態，僅回傳 Success 或 Failure。
3. 回傳狀態沿樹向上（並可能再向下）傳遞，可能因此觸發其他葉節點及其回傳狀態，直到某一狀態回到 Root。
4. 未被 tick 的節點，其節點狀態設為 NotTicked。BT 在送出下一個 tick 前等待，以維持 $f_{tick}$ 固定。
5. $f_{tick}$ 與控制器的控制頻率 $f_{control}$ 無關；兩者以非同步方式運作。

```mermaid
flowchart TD
    A["Root 週期性送出 tick（頻率 f_tick）"] --> B["依各節點演算法向下傳遞 tick"]
    B --> C{"到達葉節點？"}
    C -- "是" --> D["Action 或 Condition 執行一個週期"]
    D --> E["回傳 Success / Failure / Running"]
    E --> F["狀態沿父節點逐層傳回"]
    F --> G{"狀態抵達 Root？"}
    G -- "是" --> H["等待 1 / f_tick"]
    H --> A
    C -- "否" --> B
    G -- "否" --> F
    I["未被 tick 的節點"] --> J["節點狀態設為 NotTicked"]
```

主迴圈可改寫自原文 Algorithm 4 如下[^bt14]：

```text
initialize(agent)
BT.parse(agent)
while active = true do
    state ← Tick(Root)
    sleep(1 / f_tick)
BT.delete(agent)
return 0
```

詮釋上，第 III 節採用的是一個概念性的同步模型：一次 `Tick(Root)` 呼叫會在該次呼叫內完成整棵樹的遍歷，葉節點根據當下的 $X_n(t)$ 回傳狀態，必要時再執行一次離散控制步 $\gamma_n$。至於實際控制迴圈與 tick 的時序分離，留待第 VIII 節的 client/server 實作才有完整交代[^bt14]。

## 5. 控制流節點的行為

### 5.1 Selector 與 Sequence

Selector 在啟用時，依序 tick 其子節點，只要子節點持續回傳 Failure 就繼續嘗試，直到有子節點回傳 Running 或 Success；若找不到 Running 或 Success 的子節點，則回傳 Failure，否則依第一個非失敗子節點的狀態回傳 Running 或 Success[^bt14]。原文 Algorithm 1 的邏輯為[^bt14]：

```text
for i ← 1 to N do
    state ← Tick(child(i))
    if state = Running then return Running
    if state = Success then return Success
end
return Failure
```

Sequence 的行為對偶：依序 tick 子節點，只要子節點持續回傳 Success 就繼續，直到有子節點回傳 Running 或 Failure；若找不到 Running 或失敗的子節點則回傳 Success，否則依第一個非成功子節點的狀態回傳 Running 或 Failure[^bt14]。

兩者都以短路（short-circuit）方式遍歷：一旦有子節點回傳 Running，該次 tick 即停止往下嘗試，並在下一個 tick 再進行相應的處理（此處節點不保留「上次執行到哪裡」的概念，見第 IV 節 Node\* 的動機）[^bt14]。

### 5.2 Parallel

Parallel 在啟用時，依序 tick 其所有子節點；若回傳 Success 的子節點數 ≥ S，則回傳 Success；若回傳 Failure 的子節點數 ≥ F，則回傳 Failure；否則回傳 Running[^bt14]。原文 Algorithm 3 如下[^bt14]：

```text
for i ← 1 to N do
    state_i ← Tick(child(i))
if count(state_i = Success) ≥ S then return Success
if count(state_i = Failure) ≥ F then return Failure
else return Running
```

名稱中的「平行」指的是同一個 tick 內所有子節點都收到 tick，而非同時執行多個執行緒；在抽象模型中，子節點的 tick 仍為依序呼叫，真正的並行性只出現在實作端[^bt14]。

### 5.3 Decorator

Decorator 在啟用時，先檢查內部變數上的條件，再決定是否 tick 其唯一子節點，並以函數 φ₁ 或 φ₂ 決定回傳狀態[^bt14]。原文 Algorithm 11 提供了模板[^bt14]：

```text
PreFunc(vars)
if Condition(vars) then
    state_t ← Tick(child)
    state ← φ1(vars, state_t)
else
    state ← φ2(vars)
PostFunc(vars, state)
return state
```

其成功／失敗／執行中條件依所選模板而定，故表 III 以「依實作而定」表示[^bt14]。

## 6. Action 與 Condition 的狀態子集合

### 6.1 子集合的定義與「覆蓋而不互斥」

Action 節點依賴三個子集合 $\{S_n, F_n, R_n\}$，用於原文 Algorithm 5；Condition 節點依賴兩個子集合 $\{S_n, F_n\}$，用於 Algorithm 6。原文以 Action 為主進行說明，因 Condition 較為單純[^bt14]。

這些子集合定義在 Action 的狀態空間 $X_n$ 上（$X_n(t)$ 在該空間取值），並滿足以下性質[^bt14]：

- Action n：$S_n \cup F_n \cup R_n \supseteq X_n$
- Condition n：$S_n \cup F_n \supseteq X_n$

原文指出，可以更嚴格地要求兩兩不交集（$S_n \cap F_n = S_n \cap R_n = F_n \cap R_n = \emptyset$），但允許子集合交集可使用遲滯，例如由 $R_n$ 切換至 $S_n$ 的閾值不必等於由 $S_n$ 切換至 $R_n$ 的閾值[^bt14]。若子集合本身皆為 $X_n$ 的子集，則聯合包含（$\supseteq$）實際上即表示聯合等於 $X_n$，也就是每個可能的狀態都至少落在一種回傳狀態之中。

Action 的判定邏輯（Algorithm 5）為[^bt14]：

```text
if X_n(t) ∈ S_n then return Success
if X_n(t) ∈ F_n then return Failure
if X_n(t) ∈ R_n then
    U_n(t) ← γ_n(X_n(t))
    return Running
```

其中 $\gamma_n : X_n \to U_n$ 是離散控制步，僅在狀態落入 $R_n$ 時執行；Condition 的 Algorithm 6 與此相同，但省略 $R_n$ 分支與控制步，因此永不回傳 Running[^bt14]。

### 6.2 交集語意與判定順序

由 Algorithm 5 的 `if` 順序可見，當一個狀態同時屬於多個子集合時，實際的回傳結果依序為 Success 優先於 Failure、Failure 優先於 Running[^bt14]。這是一種以檢查順序決定的優先語意（prevalence）。論文引言亦提到，實作層面曾分析子集合交集的兩種解析方式：prevalence 與 hysteresis[^bt14]。

不過，第 III 節本身只規定了子集合的聯合覆蓋性質，並未定義節點如何記得前一次回傳狀態；在 Algorithm 5 為無記憶的條件判斷下，若 $X_n$ 僅為純量且子集合固定，固定優先順序的檢測方式本身不會產生非對稱的切入／切出閾值。因此，「交集可實現遲滯」的實際機制（例如把控制器內部狀態納入 $X_n$，或由實作保留前次節點狀態）超出了第 III 節形式定義的範圍，必須依賴實作說明。這是本節在語意完整性上最值得留意的一點。

### 6.3 自動駕駛範例

原文以圖 2 的模組化自動駕駛 BT 與圖 3 的 Action 子集合說明上述概念[^bt14]。此 BT 由一個 Sequence 節點排程三個 Driver 動作，各自的控制器 $\gamma_n(X_n(t)) = U_n(t)$ 試圖與前車維持適當距離[^bt14]。圖 3 以綠、紅、黃三色分別表示 S、F、R 子集合，藍點表示在 $t = 1/f_{tick}, \ldots, 5/f_{tick}$ 的 $X(t)$，實線箭頭表示由該 Action 控制器造成的轉移，虛線箭頭表示由其他控制器造成的轉移[^bt14]。

原文以「回傳狀態／動作標籤／時間步」定義記法（例如 $r_1^n$），並展示兩個事件序列，對應 BT 的上、下分支[^bt14]。依原文文字之描述，兩情境皆先由 Normal Driver 執行兩個控制步（$r_1^n, r_2^n$）：

| 分支 | 起始階段 | 接手動作 | 後續描述 |
|---|---|---|---|
| 上分支 | Normal Driver 執行 $r_1^n$、$r_2^n$ | Cruise Driver | 執行 $r_3^c$、$r_4^c$，並於第五個控制步以 Success 結束（$s_5^c$） |
| 下分支 | Normal Driver 執行 $r_1^n$、$r_2^n$ | Emergency Driver | 以兩個控制步（$r_3^e$、$r_4^e$）處理突發狀況 |

此例的意義在於：同一組 S/F/R 子集合與控制器，能夠支撐不同分支之間的控制權交替，顯示狀態子集合不僅是節點回傳值的判定條件，也是行為之間切換與驗證的介面[^bt14]。

## 7. 模組化與巢狀組裝

第 III 節將「模組化」定義為：一個 BT 若可被更高階層的 BT 直接當作單一 Action 使用，即為模組化；原文並指出模組化是由 BT 的邏輯（控制流節點的配置與子集合的定義）所強制[^bt14]。在組合兩個 BT 之前，必須先移除被組合子樹的 Root，以避免出現多個 tick 來源[^bt14]。

論文結論補上一條較形式化的判準：若 BT 的控制流節點與子集合的安排使得它所代表的目標能在有限時間內回傳 Success 或 Failure，且中間狀態時 Root 收到 Running，則該 BT 為模組化[^bt14]。這個概念也解釋了第 III 節結構定義的直接應用價值：模組化使得行為可以像積木一樣由子樹組裝，而不必重新設計整體控制流程[^bt14]。

## 8. 與後續形式化文獻的對照

後續行為樹文獻在第 III 節的基礎上做了更完整的狀態空間形式化。Colledanchise 與 Ögren 的專書將 BT 定義為三元組 $\mathcal{T}_i = \{f_i, r_i, \Delta t\}$，其中 $f_i : \mathbb{R}^n \to \mathbb{R}^n$ 為系統動態、$\Delta t$ 為時間步、$r_i : \mathbb{R}^n \to \{\mathcal{R}, \mathcal{S}, \mathcal{F}\}$ 為回傳狀態函數，並將狀態空間劃分為 Running、Success、Failure 三個區域；再以 Sequence、Fallback、Parallel 的組合定義遞迴建構行為樹[^book18]。2017 年的 T-RO 論文則從混合控制系統角度證明行為樹的模組化與表達能力[^tro17]。

具體對照如下：

- **命名**：第 III 節的「Selector」在後續專書與多數實作中改稱「Fallback」，語意相同（依序嘗試子節點，任一成功即成功）[^bt14][^book18]。
- **Root 的地位**：第 III 節把 Root 列為樹的頂點，並在表 III 中給出一列條件；後續專書則把 Root 視為最上層、恰有一個子節點的節點，而不再把它列為與控制流／執行節點並列的類型[^bt14][^book18]。
- **S/F/R 概念**：第 III 節以 Action 的狀態子集合 $S_n, F_n, R_n$ 表示回傳狀態；後續專書則以回傳狀態函數對狀態空間的分區（$R_i, S_i, F_i$）呈現，概念上一脈相承，但後者對執行動態（$x_{k+1} = f_i(x_k)$）有明確的遞迴描述[^bt14][^book18]。
- **Parallel 的參數化**：第 III 節以獨立的 S、F 兩個門檻參數決定成功與失敗；後續專書常以「M 個子節點成功即成功、超過 N−M 個失敗則失敗」的單一門檻形式陳述[^bt14][^book18]。

整體而言，第 III 節提供的是概念清晰、便於實作的節點層級框架；後續文獻則補上以狀態空間為核心的封閉式定義，使行為樹得以被放在控制理論與混合系統的脈絡中分析[^bt14][^book18][^tro17]。

## 9. 批判性評述

### 9.1 術語與圖論精確性

第 III 節將 BT 定義為有向無環圖，卻同時以「樹」稱之，並允許節點有多個父節點。依照標準定義，樹為連通無環的無向圖，支根樹要求每個非根節點恰有一個父節點，DAG 則僅要求無有向環[^tree][^dag][^poly]。更進一步說，若允許多重父節點，像「Root → A、Root → B、A → C、B → C」這種匯聚結構的底層無向圖便已含環，因而既不屬於支根樹，也不屬於 polytree。此處作者雖明確意識到差異並引用傳統圖論，也立即以「禁止多重父節點」的建議回到樹的結構，但定義段落中同時保留「允許」與「禁止」兩種說法，對嚴謹的形式化而言仍有模糊之處[^bt14]。

### 9.2 節點類型與參數細節

- 正文說除 Root 外有六種節點型態，表 III 卻列出七列並標示為「七種節點類型」；兩者僅計數口徑不同，但對照閱讀時容易混淆[^bt14]。
- Parallel 的門檻 S、F 僅被描述為 ℕ 中的節點參數，未說明其與子節點數 N 的約束關係，也未處理 S、F 同時被滿足時的情形；只有 Algorithm 3 的 `if` 順序隱含 Success 優先[^bt14]。
- `NotTicked` 是節點狀態之一，卻不在 Success／Failure／Running 的回傳狀態表中；原文未正式定義「節點狀態」與「回傳狀態」的區別，僅以一句話帶過[^bt14]。
- Decorator 的條件與 φ 函數需求依實作而定，故其形式語意只能由 Template 演算法補充，第 III 節本身未給出單一固定的語意[^bt14]。

### 9.3 子集合交集與「遲滯」的語意缺口

如前所述，第 III 節只要求子集合聯合覆蓋 $X_n$，而 Algorithm 5 的 `if` 順序把交集解析為 S > F > R 的優先順序。在節點不儲存前次狀態的條件下，這並不足以推出原文所舉的「不同方向切換閾值」的遲滯效果；若要真正實現遲滯，需依賴 $X_n$ 中包含某種內部狀態，或由實作層維護前一次回傳結果[^bt14]。論文引言承諾在實作章節分析 prevalence 與 hysteresis 兩種交集解析方式，但第 III 節作為「統一框架」的定義章節並未把這項選擇寫入形式語意，呈現出定義與實作之間的一道縫隙[^bt14]。

### 9.4 同步抽象模型與非同步實作

第 III 節以一次 tick 呼叫完成整個樹的遍歷、葉節點當下判定 $X_n(t) \in S_n/F_n/R_n$，並執行離散控制步，這是一個同步的抽象模型；但同一節又指出 $f_{tick}$ 與 $f_{control}$ 無關且非同步[^bt14]。真正的執行架構（client 端以 $f_{tick}$ 產生 tick、server 端以 $f_{control}$ 執行控制器、透過 ROS actionlib 通訊）要到第 VIII 節才出現[^bt14]。因此，若把第 III 節的定義直接用於形式驗證，須自行補上「狀態判定時刻與控制更新時刻」的時序假設，否則理論模型與實作行為之間可能不一致。

### 9.5 來源評估

第 III 節屬於經同儕審查的會議論文內容，其定義為技術性陳述而非實證結果；可信度主要來自後續文獻的採用與再形式化[^book18][^tro17]。不過該節發表於 2014 年，若干術語（例如 Selector 與 Fallback、Root 是否單獨成類）在後續專書中已有不同的慣例，閱讀時應以較新的標準形式化為參考。Crossref 的引用計數為動態資料，本報告以擷取日期標註[^crossref]。圖論術語方面，本報告交叉核對了維基百科條目與 Bondy 與 Murty 的經典教科書，作為標準定義的佐證[^tree][^bondy]。

## 10. 結論

第 III 節的價值在於把行為樹從遊戲 AI 的實作慣例提升為可討論的數學對象：以有向無環圖與唯一 Root 界定結構，以 tick 與 Success／Failure／Running 狀態界定執行，並以 Action 與 Condition 的狀態子集合把「動作何時算成功、失敗或仍在進行」寫成明確的條件[^bt14]。此框架雖在圖論術語、子集合交集語意與同步假設上仍有可商榷之處，但它提供的節點算術（Selector、Sequence、Parallel、Decorator 與葉節點）與模組化觀念，直接支撐了後續的 Node\\*、Decorator~ 延伸以及 BT 與 CHDS 等價性的討論[^bt14]。對今日的讀者而言，若需引用行為樹的標準形式定義，2017 年期刊論文與 2018 年專書提供更完整的狀態空間版本[^tro17][^book18]；而第 III 節則適合用來理解此形式化體系的原始設計動機與術語來源。

[^bt14]: Marzinotto, A., Colledanchise, M., Smith, C., & Ögren, P. (2014). Towards a unified behavior trees framework for robot control. In *2014 IEEE International Conference on Robotics and Automation (ICRA)* (pp. 5420–5427). IEEE. https://doi.org/10.1109/ICRA.2014.6907656

[^book18]: Colledanchise, M., & Ögren, P. (2018). *Behavior trees in robotics and AI: An introduction*. CRC Press. https://doi.org/10.1201/9780429489105

[^tro17]: Colledanchise, M., & Ögren, P. (2017). How behavior trees modularize hybrid control systems and generalize sequential behavior compositions, the subsumption architecture, and decision trees. *IEEE Transactions on Robotics*, *33*(2), 372–389. https://doi.org/10.1109/TRO.2016.2633567

[^tree]: Tree (graph theory). (n.d.). In *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Tree_(graph_theory)

[^dag]: Directed acyclic graph. (n.d.). In *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Directed_acyclic_graph

[^poly]: Polytree. (n.d.). In *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Polytree

[^bondy]: Bondy, J. A., & Murty, U. S. R. (1976). *Graph theory with applications*. North-Holland.

[^crossref]: Crossref. (n.d.). *Cited-by metadata for DOI 10.1109/ICRA.2014.6907656* [Data set]. Retrieved 2027-01-01, from https://api.crossref.org/works/10.1109/ICRA.2014.6907656
