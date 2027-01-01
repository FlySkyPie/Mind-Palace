# Node\* 擴充：Behavior Trees 的「記憶」機制（Marzinotto 等，2014，第 IV 節）之研究報告

## 摘要

本報告以研究簡報方式，整理 Marzinotto、Colledanchise、Smith 與 Ögren 於 ICRA 2014 發表的論文《Towards a Unified Behavior Trees Framework for Robot Control》第 IV 節「The Node\* Extension」的論證結構：作者為何主張傳統的 Selector 與 Sequence 節點不足以表示某些計畫、其形式化理由為何、Selector\* 與 Sequence\* 如何以單一「run-index」變數實作記憶，以及該設計在後續文獻與主流實作中的定位與評價[^paper]。本報告同時指出該節論述與論文第 VII-B 節、第 X 節之間的一項張力，並以實作現況（BehaviorTree.CPP、py_trees、原作者 ROS 函式庫）檢驗其影響。

## 1. 閱讀此節之前需要的最小背景

論文把 Behavior Tree（BT）定義為有向無環圖，節點分為控制流節點（Selector、Sequence、Parallel、Decorator）與葉節點（Action、Condition）[^paper]。Root 以固定頻率 $f_{tick}$ 產生名為 tick 的致能訊號，tick 依各節點演算法沿樹傳遞；抵達葉節點時，Action 執行一個週期，回傳 Success、Failure 或 Running 三種狀態之一，Condition 只回傳 Success 或 Failure。

Action 的狀態空間被三個子集切分：Success 子集 $S_n$、Failure 子集 $F_n$、Running 子集 $R_n$，且 $S_n \cup F_n \cup R_n \supseteq X_n$。Action 被 tick 時，檢查當前狀態 $X_n(t)$ 落在哪個子集來決定回傳值；落在 $R_n$ 時才執行控制律 $U_n(t) = \gamma_n(X_n(t))$，亦即「仍在執行中」[^paper]。

Node\* 擴充只涉及控制流中的兩種節點，因此需要記住它們的基本行為：

- **Sequence**：依序 tick 子節點，只要子節點回傳 Success 就繼續往下；遇到 Running 或 Failure 就向上回傳該狀態。全部子節點皆 Success 時回傳 Success。
- **Selector**：依序 tick 子節點，只要子節點回傳 Failure 就繼續往下（換下一個嘗試）；遇到 Running 或 Success 就向上回傳。全部子節點皆 Failure 時回傳 Failure。

兩者的共同關鍵是**每次被 tick 都從第 1 個子節點重新開始**。

## 2. 第 IV 節的問題意識：無記憶合成節點的不足

### 2.1 動機命題

該節開門見山的主張是：前述節點演算法「不足以表示那些需要『記住』某個 Action、Condition 或子樹是否已經成功或失敗的計畫」[^paper]。

### 2.2 反例：兩個 fully-actuated Action 造成的無窮迴圈

作者以一個含兩個 Action 的 Sequence 節點建構反例，並註明這兩個 Action 為 fully-actuated，即對應函數 $\mu : U \to X$ 為雙射（控制訊號與狀態空間存在一對一對應）[^paper]。在此假設下，只要兩個 Action 的狀態子集重疊（$X_1 \cap X_2 \neq \varnothing$），就表示至少有一個狀態變數被兩個 Action 同時控制。作者指出，依子集定義的不同，這可能導致**不可滿足（unsatisfiable）的 BT**：Action 2 執行 $r_3^{(A_2)}$，把某個狀態分量 $X[1]$ 往下壓，導致 $X(t) \notin S_1$；於是下一次 tick 時 Action 1 不再處於 Success，Sequence 必須重新 tick Action 1，Action 1 執行 $r_4^{(A_1)}$、$r_2^{(A_1)}$ 把 $X[1]$ 拉回來；兩個 Action 因而交替執行，形成無窮迴圈，Sequence 永遠無法完成[^paper]。

```mermaid
stateDiagram-v2
    [*] --> A1執行中
    A1執行中: Action 1 位於 S1 (Sequence 通過)
    A1執行中 --> A2執行中: tick 前進到 Action 2
    A2執行中 --> A1執行中: r3(A2) 使 X1 離開 S1，Sequence 重 tick Action 1
    A2執行中: Action 2 執行 r3(A2)
    note right of A2執行中
        Action 1 重新執行 r2(A1)、r4(A1)
        又把 X1 拉回 S1，於是再次前進到 Action 2
        形成無盡循環，Sequence 永不出現 Success
    end note
```

圖說：此為論文第 IV-A 節所述循環的概念示意。原文未給狀態轉移圖，本圖僅重述其文字敘述的兩個狀態交替[^paper]。

### 2.3 形式化的不足之處

作者把上述現象一般化為一組「成立條件」：在 Sequence 節點中，第 $j$ 個子節點 $A_j$ 要在時刻 $t_k$ 被 tick，必須滿足

$$\{X_1(t_k) \in S_1 \land \dots \land X_{j-1}(t_k) \in S_{j-1}\}_{t_k \in \mathbb{R}_+}$$

而在 Selector 節點中，$A_j$ 要被 tick，必須滿足

$$\{X_1(t_k) \in F_1 \land \dots \land X_{j-1}(t_k) \in F_{j-1}\}_{t_k \in \mathbb{R}_+}$$

意思是：前置子節點的條件必須在**每一個** tick 時刻同時成立，才能讓後面的子節點被執行[^paper]。

作者對此採取的是「雙面評價」而非一味否定：這種行為在某些場合是**想要的**，因為它等於要求「某一組 Action 上必須持續保證某個性質」；但在其他場合，設計者需要的是「記住哪些節點已經回傳 Success 或 Failure，使它們在下一輪不再被 tick（檢查）」[^paper]。這正是 Node\* 的適用範圍定義：**從「持續驗證不變式」切換到「一次性完成清單」**。

### 2.4 為何沒有 Parallel\*

作者明確指出 Parallel 節點沒有這個問題，因此不存在 Parallel\*[^paper]。理由可由其行為推得：Parallel 每個 tick 都依序 tick 全部子節點，並依成功數 $\geq S$、失敗數 $\geq F$ 的參數決定回傳值，其語意本來就不依賴「前一輪誰 Running」來決定下一輪 tick 誰，故不需要記憶體。

## 3. Node\* 的機制：以 run-index 取代節點狀態記錄

### 3.1 設計選擇

該節標題為「Node\* Extended Algorithms」，其核心設計決策寫得很清楚：與其追蹤並儲存「哪些子節點已回傳 Success 或 Failure」，不如**只存一個變數，指向最近一次回傳 Running 的子節點**；這個變數在 Selector 或 Sequence 回傳終止狀態（Success 或 Failure）時重設[^paper]。

此設計的樸素替代方案是為每個子節點維護一個布林旗標，O(N) 空間與逐項掃描；run-index 方案把它壓縮為單一指標，且因 BT 的執行語意是「前綴已完成、後綴未開始」，單一指標即足以重建全部所需狀態。

### 3.2 演算法

論文以演算法 8、9 給出形式化版本[^paper]：

```text
Algorithm 8: Selector*
1  for i ← run-index to N do
2      state ← Tick(child(i))
3      if state = Running then
4          run-index ← i
5          return Running
6      if state = Success then
7          run-index ← 1
8          return Success
9      end
10 end
11 run-index ← 1
12 return Failure
```

```text
Algorithm 9: Sequence*
1  for i ← run-index to N do
2      state ← Tick(child(i))
3      if state = Running then
4          run-index ← i
5          return Running
6      if state = Failure then
7          run-index ← 1
8          return Failure
9      end
10 end
11 run-index ← 1
12 return Success
```

兩者與原版演算法 1、2 的差異僅在第 1 行的迴圈起點（`run-index` 而非 1），與第 4、7 行寫回 `run-index` 的動作；另外第 11 行在「全部子節點皆通過」的最終回傳前也補了一次重置。值得注意的是：**重置只發生在回傳終止狀態時**（Success 或 Failure），Running 狀態下只記錄、不重置。

```mermaid
flowchart TD
    T["Sequence* 被 tick"] --> L["i ← run-index"]
    L --> C["state ← Tick(child(i))"]
    C --> R{"state = Running?"}
    R -- 是 --> W1["run-index ← i"] --> RET1["return Running"]
    R -- 否 --> F{"state = Failure?"}
    F -- 是 --> W2["run-index ← 1"] --> RET2["return Failure"]
    F -- 否 --> NX{"i < N?"}
    NX -- 是 --> I["i ← i + 1"] --> C
    NX -- 否 --> W3["run-index ← 1"] --> RET3["return Success"]
```

圖說：Sequence\* 的流程圖，由論文演算法 9 改繪[^paper]。Selector\* 僅需交換 Failure 與 Success 的角色[^paper]。

### 3.3 行為對照

以三個子節點 $C_1, C_2, C_3$ 為例，假設某一輪中 $C_1$ 回傳 Success、$C_2$ 回傳 Running：

| 節點 | 下一輪首個被 tick 的子節點 | 是否重複檢查 $C_1$ | 何時清除記憶 |
|---|---|---|---|
| Sequence | $C_1$ | 是 | 無記憶可清 |
| Sequence\* | $C_2$ | 否 | 回傳 Success 或 Failure 時 |

需強調的一項推論：由於 $C_1$ 不再被檢查，Sequence\* **放棄了對 $C_1$ 條件的持續驗證**；若 $C_1$ 所代表的條件在後續 tick 中不再成立，樹不會察覺。此點在第 5 節的後續文獻中被明確指出[^book]。

## 4. Node\* 在論文整體框架中的位置

第 IV 節並非孤立的語法補充，它在後文被賦予兩項理論角色：

1. **與 CHDS 的等價性**：論文第 VII-B 節說明，含 Decorator、Selector\*、Sequence\*、Parallel 的 BT 無法翻譯成 Controlled Hybrid Dynamical System（CHDS），因為 CHDS 缺少「在執行期重新接線（rewiring）離散狀態之間的邊」的能力，即缺乏動態邊[^paper]。Selector\* 與 Sequence\* 所需要的正是這種動態邊，因為它們會依 Running 狀態改變下一輪的檢查順序。
2. **表達能力的主張**：論文第 X 節據此主張 BT 擁有「更大的可表示計畫集合」，理由是 Parallel、Selector\*、Sequence\* 在 CHDS 中沒有對應物[^paper]。

這兩點合起來，使第 IV 節從「工程上的方便」上升為「表達能力上的實質擴充」。

## 5. 後續文獻如何處理 Node\*

### 5.1 官方教材的定位：syntactic sugar 與非反應性

共同作者 Colledanchise 與 Ögren 於 2018 年的教科書《Behavior Trees in Robotics and AI: An Introduction》第 3.2 節「Control Flow Nodes with Memory」延續了 2014 年論文的符號（以 `*` 標記），說明記憶節點「總是記得某個子節點是否曾回傳 Success 或 Failure，避免在整個 Sequence 或 Fallback 結束前重複執行該子節點」，並指出「當父節點回傳 Success 或 Failure 時記憶被清除」[^book]。此敘述與演算法 8、9 的重置時機一致。

但該書同時提出兩項對 2014 年框架的實質修正：

- **可化簡為語法糖**：書中明確主張「以記憶節點執行的每一次行為，都能用帶輔助條件的無記憶 BT 得到，因此記憶節點可視為 syntactic sugar」[^book]。
- **反應性的代價**：書中把「只有記憶節點」的 BT 視為非反應式 BT，並直言「反應性是 BT 的核心優勢之一，因此非反應式 BT 用途有限」，並在第 18 節建議僅在「沒有意外事件會撤銷該子樹執行成果」的場合使用記憶節點，例如物件不會滑落的工業機械臂[^book]。

值得指出的張力：若記憶節點只是語法糖，則第 VII-B 節「Selector\* 使 BT 無法翻譯為 CHDS」的論斷需要重新表述，因為糖化版本改以「輔助條件 + 述詞變數」實現記憶，而那些輔助變數本身即構成 CHDS 難以表達的狀態。兩種說法可以相容，但前提是把「可化簡」的基準限定在 **BT 內部的可化簡**（相對於 BT 語法），而不是 **跨模型的等價**（相對於 CHDS）。論文第 VII-B 節的原始論證採用的是後者，教科書的「syntactic sugar」採用的是前者；忽略這個基準差異，就會把兩個看似衝突的結論並置。

### 5.2 實作層的對應

| 名稱 | 發源地 | 語意 | 現行對應實作 |
|---|---|---|---|
| Sequence\* | 本論文 | 回傳 Running 後，下一輪從該子節點續跑 | BehaviorTree.CPP 的 `SequenceWithMemory`；py_trees 的 `Sequence(memory=True)` |
| Selector\* | 本論文 | 同上，適用於「嘗試替代方案」語意 | BehaviorTree.CPP 的 `ReactiveFallback` 與 `Fallback` 之辨；py_trees 的 `Selector(memory=True)` |
| Sequence（無記憶） | 論文第 III 節 | 每輪從第 1 個子節點重跑 | BehaviorTree.CPP 的 `ReactiveSequence` |

BehaviorTree.CPP 官方文件以兩種語彙區分此事：子節點回傳 FAILURE 時，「Restart」表示整串從第 1 個子節點重來，「Tick again」表示下次 tick 仍 tick 同一個子節點、已成功的兄弟節點不再被 tick；`SequenceWithMemory` 在子節點 FAILURE 與 RUNNING 兩種情況下皆為「Tick again」，其用途是「不想再 tick 那些已回傳 SUCCESS 的子節點」[^btcpp][^btcppfb]。

但兩者並非逐字等價，比對時須留意：論文演算法 9 在子節點 Failure 時回傳 Failure **並重置 `run-index`**，故下一輪仍從第 1 個子節點開始（等同 BT.CPP 語彙中的「Restart」）；而 BT.CPP 的 `SequenceWithMemory` 在子節點 Failure 時是「Tick again」，會停留在失敗的子節點重試，直到它成功或整串被重新觸發。亦即同一「有記憶」標籤下存在兩種強度不同的記憶：**記憶「下一個要跑誰」**（論文版，記憶於終止時清除）與**記憶「已成功過誰」**（BT.CPP 版，記憶於整串重新啟動前不清除）。

py_trees 則把記憶做成顯式建構參數 `memory`：Sequence 的文件寫道，設為有記憶時「若前一次 tick 有子節點回傳 Running，便直接前往該子節點，跳過所有前置子節點」，並評述「有記憶適合穿越一長串執行中的任務；無記憶適合在前面放置希望每輪都被檢查的條件守衛」；Selector 設為有記憶時「一旦某個優先權被鎖定，它會執行到完成，只有在樹中他處有更高優先權將它中斷時才會被打斷」[^pytrees]。這正是論文第 IV-A 節「雙面評價」的工程化版本。

### 5.3 原始函式庫與引用概況

論文提到的 `www.github.com/almc` 對應倉庫為 `almc/behavior_trees`（GPL-2.0），其節點列舉包含 `SELECTOR_STAR` 與 `SEQUENCE_STAR`，與論文第 IV 節的命名一致[^almc]。該倉庫約 21 顆星、40 次提交，屬 ROS 1 時代的存檔狀態，遠遜於其後繼者 BehaviorTree.CPP 的規模，顯示 Node\* 語意已被吸收進主流函式庫的命名體系（`SequenceWithMemory`）而非以原星號命名流通。

論文本身的影響力可查證：2014 年 ICRA 論文 DOI 為 `10.1109/ICRA.2014.6907656`，OpenAlex 紀錄的被引用次數為 303（該索引快照標示日期為 2026-12-25），Crossref 統計為 166，OpenAlex 並標示其領域正規化引用影響力 FWCI 為 8.66[^openalex][^crossref]。兩項計數差異反映資料庫涵蓋範圍不同，宜採較保守的詮釋：此論文屬高被引文獻。

## 6. 批判性評析

1. **反例的強度**：第 IV-A 節的不可滿足性論證依賴三項前提——兩個 Action 皆 fully-actuated、狀態子集重疊、且子集定義使二者互相干擾。作者自己也說明了 $X_1 \cap X_2 \neq \varnothing$ 只是必要條件而非充分條件[^paper]。此外 fully-actuated 假設（$\mu : U \to X$ 為雙射）在真實機器人上通常不成立，論證能否外推至 under-actuated 系統，該節未給出判準。因此該節展示的是「可能性存在」，不是「一般情形下會發生」；採用 range-based 而非布林子集的實作，其失穩風險需另行評估。
2. **記憶與反應性的取捨表述不對稱**：論文著重在「避免重複檢查」的效率與可表示性收益，未在第 IV 節量化失去反應性的代價；這一半的論證要到 2018 年教科書才被補上，且書中的結論傾向於把記憶節點限縮為特例工具[^book]。
3. **跨模型論斷的範圍**：第 VII-B 節以「CHDS 無動態邊」否證 Selector\* 的可翻譯性，這個結論的效力取決於論文第 VI 節所給的 CHDS 定義（靜態邊集、單一離散狀態、離散狀態由 guard 決定跳轉）；若放寬定義，讓離散狀態可攜帶歷史相依的守衛條件，該否證的邊界會移動。論文未討論此點，讀者宜把它理解為「在其所採定義下成立」的結果。
4. **單一指標的隱含假設**：以單一 run-index 重建「前綴已完成」的狀態，隱含假設子節點的完成狀態是單調的（不會從 Success 變回未完成）。演算法 8 在子節點 Success 時直接回傳並重置，故 Selector\* 並不需要記錄「哪些節點失敗過」；這使 Selector\* 與 Sequence\* 的「記憶」其實是不對稱的，與 2018 年教科書「記得每個子節點 Success 或 Failure」的概括式描述略有落差[^book]。
5. **工程可驗證性**：Node\* 的行為高度依賴 `run-index` 的重置時機，而重置散落在三個 return 分支；此類狀態機錯誤在實作中容易發生（例如僅在終止狀態之一重置）。主流函式庫改以「上次成功索引加明確的 restart / tick-again 語義」表達，反而降低了這類錯誤的機率[^btcpp]。

## 7. 結論

第 IV 節的實質貢獻可歸納為三項：（a）以具體反例與形式條件證明「每輪從頭 tick」的無記憶合成節點在狀態子集重疊時可能永不出現終止狀態；（b）提出以單一 run-index 變數實現的 Selector\* 與 Sequence\*，並明確規定記憶在終止狀態時清除；（c）指出 Parallel 不需此擴充，以及此擴充使 BT 超出 CHDS 的表達範圍。後續文獻一方面接受其語意並在 BehaviorTree.CPP、py_trees 等實作中落地，另一方面把它重新定位為僅適用於環境可預測場合的「語法糖」，並提醒反應性的流失。使用此擴充時，應繼承的判斷原則是：**只有在「已完成子樹的成果不會被撤銷」時才啟用記憶**。

## 參考文獻

[^paper]: Marzinotto, A., Colledanchise, M., Smith, C., & Ögren, P. (2014). Towards a unified behavior trees framework for robot control. *2014 IEEE International Conference on Robotics and Automation (ICRA)*, 5420–5427. https://doi.org/10.1109/ICRA.2014.6907656

[^book]: Colledanchise, M., & Ögren, P. (2018). *Behavior trees in robotics and AI: An introduction*. arXiv. https://arxiv.org/abs/1709.00084

[^btcpp]: BehaviorTree.CPP. (n.d.). *SequenceNode*. Retrieved 2027-01-01, from https://www.behaviortree.dev/docs/nodes-library/SequenceNode/

[^btcppfb]: BehaviorTree.CPP. (n.d.). *FallbackNode*. Retrieved 2027-01-01, from https://www.behaviortree.dev/docs/nodes-library/FallbackNode/

[^pytrees]: py_trees. (n.d.). *Composites*. Retrieved 2027-01-01, from https://py-trees.readthedocs.io/en/devel/composites.html

[^almc]: Marzinotto, A. (n.d.). *behavior_trees: Behavior Trees library for the Robot Operating System* [Unversioned repository]. GitHub. Retrieved 2027-01-01, from https://github.com/almc/behavior_trees

[^openalex]: OpenAlex. (n.d.). *Towards a unified behavior trees framework for robot control* [Data set]. Retrieved 2027-01-01, from https://api.openalex.org/works/doi:10.1109/ICRA.2014.6907656

[^crossref]: Crossref. (n.d.). *Works: 10.1109/ICRA.2014.6907656* [Data set]. Retrieved 2027-01-01, from https://api.crossref.org/works/10.1109/ICRA.2014.6907656
