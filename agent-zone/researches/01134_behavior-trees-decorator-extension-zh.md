# 多代理行為樹的同步擴充：Marzinotto 等人（2014）第 V 節「Decorator~ Extension」研究報告

**報告編號：** 01134  
**產出日期：** 2027-01-01  
**語言：** 繁體中文（台灣）

## 摘要

本報告以 Marzinotto、Colledanchise、Smith 與 Ögren 於 2014 年 IEEE ICRA 發表的論文《Towards a Unified Behavior Trees Framework for Robot Control》第 V 節「The Decorator~ Extension」為核心，重構該節的問題意識、設計取捨與演算法，並把它放回行為樹（Behavior Tree, BT）多代理研究的脈絡中評述[^bt14]。第 V 節處理的是：當多個代理各自持有獨立的 BT 時，如何在不把整組行為塞進單一大樹的前提下，讓部分子樹在足夠數量的代理同時就緒時一起執行[^bt14]。作者提出名為 Decorator~ 的同步裝飾器：節點每次被 tick 時廣播自身代理名稱，統計最近仍有效的就緒代理數 $n_{now}$，僅在 $n_{now} \ge n_{req}$ 時才 tick 其子樹，否則回傳 NotTicked；就緒數不足時形成的「障礙（barrier）」會在門檻未達成時擋住 tick，達成時暫時解除[^bt14]。

本報告的主要判讀是：Decorator~ 在設計原則上具有高度價值，它把多代理協調邏輯從執行邏輯中分離，讓非協作行為只要套上一層裝飾器即可變成協作行為；然而其形式語意並不完整。最關鍵的缺口在於：第 III 節的控制流演算法只檢查 Success、Failure、Running 三種回傳值，未定義 NotTicked 在 Selector、Sequence、Selector\*、Sequence\*、Parallel 中的處理方式，而 Decorator~ 卻會把 NotTicked 當成回傳值傳給父節點；這使得同步條件未滿足時，Sequence 可能逕行跳過該子樹，Sequence\* 更可能因 run-index 前移而長期略過同步閘門[^bt14]。此外，障礙僅是每個 tick 重新評估的閘門，並非跨時間的原子屏障；$n_{req}$、代理身分、任務 ID、時間戳有效窗與訊息延遲皆無形式定義；第 VII 節的 BT 與受控混合動力系統（CHDS）等價性論證也明確把 Decorator 排除在可翻譯節點之外[^bt14]。第 V 節因此可視為多代理 BT 同步的早期概念先驅，其障礙概念後來被吸收進同步平行節點（synchronized parallel node）與分散式 BT 架構，但原始的 Decorator~ 本身並未成為主流形式化的一部分[^sync19][^concurrency22]。

## 1. 文獻定位與第 V 節的問題位置

### 1.1 論文與章節結構

該論文發表於 2014 年 IEEE International Conference on Robotics and Automation（ICRA），頁碼 5420–5427，DOI 為 10.1109/ICRA.2014.6907656，作者來自瑞典皇家理工學院（KTH）[^bt14]。論文主張既有 BT 文獻缺乏機器人控制所需的數學嚴謹性與一致性，因此先回顧並比較當時 13 篇 BT 出版物，再提出統一框架，並建立 BT 與受控混合動力系統（Controlled Hybrid Dynamical Systems, CHDS）之間的等價概念[^bt14]。其列出的主要貢獻包括：更精確且精簡的 BT 框架、Action 與 Condition 子集合、Node\* 與 Decorator~ 兩種節點延伸的形式化與動機、以及 BT 與 CHDS 的等價性[^bt14]。

第 V 節位於這個架構的中段：第 III 節先定義 BT 的圖論結構、tick 執行模型、Selector、Sequence、Parallel、Decorator 與 Action／Condition 的 Success、Failure、Running 子集合；第 IV 節用 Node\* 解決「記住哪個子節點曾回傳 Success 或 Failure」的問題；第 V 節則針對多代理，提出 Decorator~；第 VI、VII 節才進入 CHDS 定義與 BT／CHDS 等價性論證[^bt14]。值得一提的是，第 VII 節在討論 BT 轉 CHDS 時明言：Decorator、Selector\*、Sequence\* 與 Parallel 的存在會阻礙翻譯，因為 CHDS 缺乏對應功能，而 Decorator 需逐案處理[^bt14]。這表示第 V 節的多代理同步機制，並未被納入該論文核心的等價性結果之中。

Crossref、OpenAlex 與 Semantic Scholar 的數位中介資料顯示，此論文累積約 166、303、229 筆被引用紀錄（擷取於 2027-01-01，各來源索引範圍與更新時間不同）[^crossref][^openalex][^s2]。這說明它在 BT 機器人研究中有穩定影響力，但影響力主要來自統一定義、子集合與等價性，並非來自 Decorator~ 本身；後續文獻對 Decorator~ 的直接引用相當有限。

### 1.2 第 V 節要解決的問題

第 V 節開宗明義指出：到目前為止的 BT 節點演算法，無法表示「兩個或更多代理必須透過同步彼此 BT 的某些部分，共同完成一項任務」的計畫[^bt14]。這個問題可拆成兩層：

1. **組織層**：多代理系統應使用一棵包含所有代理動作的大 BT，還是每個代理各自運行獨立的 BT？
2. **同步層**：若使用獨立 BT，這些彼此分離的樹要如何得知對方也準備好合作，並在同一時間進入協作子樹？

第 V 節的貢獻，主要是第二層的機制設計；第一層則是作者用來排除替代方案的論證。

## 2. 問題意識：獨立行為樹之間如何協作

### 2.1 兩種多代理 BT 組織方式

原文比較了兩種控制多代理的 BT 組織方式[^bt14]：

- **單一大 BT**：把所有代理的 Action 都放進同一棵 BT。優點是所有代理可在同一個結構內同步；缺點是代理數量一多，樹會變得龐大而難以管理。
- **分離的獨立 BT**：每個代理各自運行自己的 BT。優點是每棵樹較小、較容易理解與擴充；缺點是顯而易見，即獨立樹之間如何同步以產生合作行為並不明確。

作者明確表示，第一種方案對其用途不可行，因此專注於第二種方案[^bt14]。這個選擇也符合 BT 作為「模組化計畫表示」的核心主張：若多代理必須靠單一巨型樹才能協作，BT 相對於其他架構的模組化優勢就會被抵銷。

### 2.2 為何選擇裝飾器而非新控制流節點

針對分離式 BT 的同步，原文明列兩條路線[^bt14]：

1. **新增具有同步能力的控制流節點**：例如定義新的 Selector、Sequence 變體，使其在執行時考量其他代理的狀態。
2. **設計特殊的 Decorator 節點**：其唯一目的是讓其子樹取得同步能力。

作者偏好第二條路線，理由是：這能讓多代理特性與執行邏輯保持分離；非協作行為只要放到同步 Decorator 底下，就能變成協作行為，而不必改寫控制流語意[^bt14]。這是一個在軟體設計上相當清楚的「關注點分離」論證：同步是附加在子樹外層的性質，而不是內含於 Selector 或 Sequence 的行為。

從設計角度來看，這項取捨也有代價：Decorator~ 改變了「節點在何時被 tick、以及回傳什麼」的既有規則，因此必須在父節點的控制流語意中獲得對應的解釋。原文第 V 節提供了這個新節點的演算法，但沒有同步修訂第 III 節控制流節點的演算法，這正是後續形式語意缺口的主要來源。

## 3. Decorator~ 的設計與執行演算法

### 3.1 通訊、門檻與時間有效性

原文明定以下機制[^bt14]：

- 當 Decorator~ 被啟用時，它會把所屬代理的名稱（原文稱「依情境決定」）廣播給共享同一協作任務的其他 Decorator~ 節點，表示自己已準備好參與。
- 節點持續追蹤「已經廣播且訊息仍有效」的代理，記其數量為 $n_{now}$；任務需要的代理數為 $n_{req}$。
- 當 tick 抵達節點但其他代理仍忙於自身 BT 中較高優先的任務時（$n_{now} < n_{req}$），Decorator~ 不 tick 其子樹，直接回傳。
- 當 $n_{now} \ge n_{req}$ 時，同步 Decorator 加在 tick 上的障礙會暫時解除，允許子樹執行；原文註腳進一步補充：若在任何時間點再次出現 $n_{now} < n_{req}$，障礙會重新擋住 tick[^bt14]。
- 這需要像 ROS 這類具訊息傳遞能力的軟體基礎設施，也需要機制讓每個 Decorator~ 追蹤「哪些代理、多少代理」已廣播；時間戳用來確認訊息夠新、仍屬有效。

因此，Decorator~ 是一種以**就緒代理計數與訊息時效**為基礎的進入閘門：它不是等待某個動作完成，而是等待足夠數量的同任務節點在時間窗內表示就緒。原文直接以「障礙（barrier）」稱呼這個機制[^bt14]。

### 3.2 演算法逐步解析

原文 Algorithm 10 給出 Decorator~ 的完整控制邏輯[^bt14]：

```text
Broadcast(agent, ID)
if n_now ≥ n_req then
    state_t ← Tick(child)
    state ← state_t
else
    state ← NotTicked
end
Update(agents, n_now)
return state
```

逐步解讀如下：

1. **廣播**：每次被 tick 都先廣播自身代理與識別資訊，讓其他節點得知本節點處於就緒狀態。
2. **門檻檢查**：以目前累積的 $n_{now}$ 與 $n_{req}$ 比較，決定是否進入子樹。
3. **進入子樹**：若足夠，則 tick 唯一子節點，把子節點回傳的 `state_t` 直接當成自身回傳值。
4. **不進入子樹**：若不足，則回傳 `NotTicked`。
5. **更新狀態**：最後呼叫 `Update(agents, n_now)` 更新代理集合與計數，再回傳結果。

值得注意的是，`Broadcast` 在門檻檢查之前、`Update` 在決策之後，因此本節點本次所使用的 $n_{now}$ 反映的是先前累積的狀態，可能與本 tick 剛收到的訊息之間存在一個 tick 的延遲。原文未討論這一點，但它在高頻 tick 或代理快速來去的情境下會影響同步時機。

### 3.3 與一般 Decorator 模板的關係

第 III 節已為一般 Decorator 定義了演算法模板 Algorithm 11[^bt14]：

```text
PreFunc(vars)
if Condition(vars) then
    state_t ← Tick(child)
    state ← φ₁(vars, state_t)
else
    state ← φ₂(vars)
PostFunc(vars, state)
return state
```

Decorator~ 可看成這個模板的一種特化：其前置條件是「$n_{now} \ge n_{req}$」，成立時 tick 子樹並保留子樹狀態，不成立時則走替代分支[^bt14]。不過原文並沒有明確把 `φ₂` 對應為 `NotTicked`，而是為 Decorator~ 另列 Algorithm 10；這使得 Decorator~ 究竟是「Decorator 模板的一個實例」還是「具備獨立回傳語意的新節點」，在形式上略顯模糊。

### 3.4 執行流程示意

下圖依 Algorithm 10 繪出 Decorator~ 的決策流程：

```mermaid
flowchart TD
    S["Decorator~ 被 tick"] --> BC["Broadcast(agent, ID)"]
    BC --> C{"n_now ≥ n_req ?"}
    C -- "是" --> T["state_t ← Tick(child)"]
    T --> ST["state ← state_t"]
    C -- "否" --> NT["state ← NotTicked"]
    ST --> U["Update(agents, n_now)"]
    NT --> U
    U --> R["return state"]
```

下圖以兩個代理（$n_{req}=2$）為例，示意同步流程；圖中訊息匯流排代表 ROS 等訊息傳遞基礎設施：

```mermaid
sequenceDiagram
    participant A as 代理 A 的 Decorator~
    participant B as 代理 B 的 Decorator~
    participant BUS as 訊息通道
    Note over A,B: n_req = 2，兩者共享同一任務 ID
    A->>BUS: Broadcast(A, ID)
    B->>BUS: Broadcast(B, ID)
    BUS-->>A: 更新代理集合與 n_now
    BUS-->>B: 更新代理集合與 n_now
    alt n_now ≥ n_req
        A->>A: Tick(child) → state_t
        B->>B: Tick(child) → state_t
        A-->>BUS: 回傳 state_t
        B-->>BUS: 回傳 state_t
    else n_now < n_req
        A->>A: state ← NotTicked
        B->>B: state ← NotTicked
    end
```

## 4. 設計貢獻與優點

儘管後續形式語意有缺口，Decorator~ 作為設計提案仍具下列優點：

1. **附加式整合**：既有 BT 不必改寫控制流結構，只要把想協作的子樹包在 Decorator~ 底下即可。原文強調「非協作行為透過放置於同步 Decorator 之下就能變成協作」[^bt14]。
2. **關注點分離**：多代理通訊與同步邏輯集中在單一裝飾器，不汙染 Sequence、Selector 等控制流節點，符合 BT 把狀態轉移邏輯集中於樹狀階層的原始精神[^bt14]。
3. **可調的參與門檻**：$n_{req}$ 允許指定「至少要有幾個代理」才觸發協作，比固定要求所有代理都到齊更有彈性[^bt14]。
4. **與優先權排程相容**：代理可以先執行自身 BT 中較高優先的任務，忙完後才參與合作；同步 Decorator 在等待期間只是不 tick 子樹，不會強迫代理中斷高優先任務[^bt14]。
5. **保持樹的規模**：相較於把多個代理的動作全塞進單一大樹，這種方式讓每棵 BT 維持較小、較易理解與擴充的規模[^bt14]。

從統一行為樹框架的整體視角看，Decorator~ 補上了第 III 節基本 BT 所缺乏的「跨樹同步」維度，而且是唯一以獨立節點型態處理多代理的提案；Selector\* 與 Sequence\* 處理的是單棵樹內的記憶問題，Parallel 處理的是單一代理內部的子節點並行，皆不是跨代理同步[^bt14]。

## 5. 形式語意與批判性評述

### 5.1 NotTicked 未納入控制流語意（核心缺口）

這是第 V 節最嚴重、也最容易被忽略的問題。第 III 節定義 Action 的回傳值為 Success、Failure、Running 三種，Condition 為 Success 或 Failure；`NotTicked` 被描述為「未被 tick 的節點」所設定的特殊節點狀態[^bt14]。然而 Decorator~ 在共識不足時，是把 `NotTicked` 當作**回傳值**傳給父節點（Algorithm 10），於是第 III 節的控制流演算法就必須回答：「當子節點回傳 NotTicked 時，Selector、Sequence、Sequence\* 該如何處理？」

檢視原文演算法可知，這個問題完全沒有被定義[^bt14]：

- **Selector（Algorithm 1）與 Selector\*（Algorithm 8）**：只判斷 `Running` 與 `Success`，其餘情況皆繼續迴圈，最後回傳 Failure。因此 NotTicked 會被當成「尚未成功」，Selector 會繼續嘗試下一個子節點，若全數未成功則回傳 Failure。
- **Sequence（Algorithm 2）與 Sequence\*（Algorithm 9）**：只判斷 `Running` 與 `Failure`，其餘情況皆繼續迴圈。因此 NotTicked 會被當成「尚未失敗」，Sequence 會直接前往下一個子節點。
- **Parallel（Algorithm 3）**：只統計 Success 與 Failure 的數量，NotTicked 不計入任一門檻；若門檻未達成，結果將是 Running。

這使得「障礙」在父節點層級並沒有被真正尊重：在 Sequence 中，若 Decorator~ 因 $n_{now}<n_{req}$ 回傳 NotTicked，父節點會把它視為未失敗而繼續執行後續子節點，導致協作子樹被跳過、整個 Sequence 仍可能回傳 Success。在 Selector 中，則可能在所有子節點都失敗後回傳 Failure，使「等待合作」被誤讀為「任務失敗」。這與第 V 節「tick 被障礙擋住」的直覺描述不一致。

更嚴重的是與 Node\* 的交互。若把 Decorator~ 放在 Sequence\* 的第一個子節點，而第二個子節點回傳 Running，Algorithm 9 會把 `run-index` 設為 2；下一次 tick 直接從第 2 個子節點開始，Decorator~ 便不再被 tick、其同步閘門也就形同不存在，直到第二個子節點成功或失敗、`run-index` 重置為 1 才恢復檢查[^bt14]。原文第 IV 節發展 Node\* 的動機是記住哪個子節點曾 Running，但作者未分析 Node\* 與 Decorator~ 並用時的這種跳過行為。

### 5.2 障礙只是「每個 tick 重新評估」，並非原子屏障

原文雖以 barrier 稱之，但其實作是每個 tick 重新檢查 $n_{now} \ge n_{req}$，且註腳明言 $n_{now}<n_{req}$ 時障礙會重新擋住 tick[^bt14]。這帶來以下後果：

- **非原子性**：各代理的 tick 相位、訊息傳遞延遲與節點被父樹呼叫的時間都不同；即使某一時刻 $n_{now} \ge n_{req}$，下一個 tick 可能已有代理被自身 BT 的高優先任務召回。原文未保證所有參與代理在同一個 tick 內一起進入子樹，也未保證一旦進入後會持續同步。
- **交叉中斷與狀態不對稱**：某代理的子樹可能已執行數個 tick 並累積了內部狀態，另一代理卻因門檻下降而暫停；當門檻再次滿足時，兩者的子樹進度並不一致。Decorator~ 演算法只控制「是否 tick 子樹」，並不重設或同步子樹內部狀態。
- **活性（liveness）問題**：若參與代理永遠無法在同一時窗內同時就緒，或者某代理離開、故障，Decorator~ 會永遠回傳 NotTicked。原文沒有逾時、失敗回傳或降級機制，也沒有說明父節點應如何處理無限期 NotTicked。
- **死結與巢狀協作**：若同一代理的 BT 含有多個互相等待的同步節點，或一個協作子樹內部又包含需要其他代理的巢狀 Decorator~，就緒集合的組合條件會變得複雜；原文未分析此類情形，也未定義鎖順序或公平性。

換言之，它比較像是「每個 tick 的就緒法定人數檢查閘門」，而不是並行程式設計中要求所有參與者先抵達、再一起放行的典型屏障。

### 5.3 通訊、時間戳與時序假設

Decorator~ 依賴外部訊息傳遞基礎設施與時間戳，但原文未給出任何通訊模型的形式假設[^bt14]：

- **可靠性**：未說明訊息遺失、延遲、重送、亂序、網路分割或節點故障時的行為。若使用 ROS 的發布／訂閱機制，這些都是實務上必須處理的情況。
- **時間窗**：原文只說時間戳用來確保訊息「夠新」，但沒有定義有效窗長度、時鐘偏移容忍度，或「夠新」的判定演算法。
- **計數時序**：`Broadcast` 在判斷前、`Update` 在判斷後；且原文未明說 $n_{now}$ 是否計入自己。這會造成不同節點對同一時刻的就緒集合有不同認知，進而可能讓部分節點先進入子樹、部分節點仍回傳 NotTicked。
- **群組感知**：節點必須知道「哪些其他 Decorator~ 屬於同一協作任務」才能過濾與計數；原文僅以「同一協作任務」帶過，未定義任務 ID 的建立、發現或成員加入／離開協定。

在缺乏這些假設的情況下，Decorator~ 的正確性只能依賴實作細節；同一個演算法在不同網路條件或不同 tick 頻率下，可能產生完全不同的協作行為。

### 5.4 身分、任務識別與超額代理

原文表示廣播的代理名稱是「依情境決定」[^bt14]，但未定義：

- **代理身分的唯一性**：同名、同一代理執行多棵 BT、同一代理同時出現在不同任務中時如何處理。
- **任務歸屬**：多個協作任務同時存在時，哪些廣播應納入同一個 $n_{now}$。
- **超額參與**：當 $n_{now} > n_{req}$ 時，演算法僅判斷 `n_now ≥ n_req`，因此所有被 tick 且看到足夠人數的節點都會進入子樹；原文未說明是否應限制參加者數目、是否要選出代表、或超額代理的加入是否會改變協作語意。若不同節點看到的訊息集合不同，甚至可能出現「A 與 B 進入、C 被排除」的不對稱組合，而沒有任何機制保證參與者共識一致。

此外，`Decorator~` 的波浪號記號在原文中沒有被正式定義；它只是用來區分「同步用的 Decorator」與第 III 節的一般 Decorator，Naming 的模糊也增加了閱讀與實作時的歧義[^bt14]。

### 5.5 與 CHDS 等價性論證的斷裂

第 VII 節的 BT 轉 CHDS 論證，明確把 Decorator 排除在可翻譯節點之外，原文指出 Decorator 需逐案處理；第 V 節的 Decorator~ 自然也在這個排除範圍內[^bt14]。這帶來兩個結果：

1. **多代理同步沒有控制理論語意**：第 V 節只給出分散式演算法，沒有像 Action 子集合或 CHDS 守衛條件那樣的形式模型；因此無法套用該論文第 VII 節的等價性框架，去證明 Decorator~ 所產生的軌跡與某個 CHDS 或某種多人控制系統一致。
2. **「統一框架」的涵蓋範圍有限**：論文的核心賣點是 BT 與 CHDS 的雙向等價，但多代理同步恰好落在等價性之外。這並非致命缺點（作者已誠實標示），但讀者若期待「統一框架」已包含多代理的形式保證，將會失望。

### 5.6 缺乏實證與可擴展性分析

論文第 IX 節的系統展示是單一 NAO 人形機器人的抓取任務，屬於單代理、開迴路動作排程的示範，未包含兩個以上代理使用 Decorator~ 的實驗[^bt14]。因此第 V 節的提案在該論文中沒有實證支撐：既沒有量測同步延遲、訊息開銷與錯過合作機會的比率，也沒有測試 $n_{req}$、代理數量或網路品質變化下的行為。從演算法可見，每個參與節點在每個 tick 都需廣播並維護代理集合，其通訊與狀態開銷會隨參與節點數量成長；但原文未做複雜度或可擴展性分析[^bt14]。

### 5.7 與其他節點延伸的互動未討論

第 IV 節的 Node\* 是為了記住哪個子節點曾回傳 Running；第 V 節的 Decorator~ 則會回傳 NotTicked。兩者互動（如 5.1 所述 Sequence\* 的 run-index 跳過問題）未被分析[^bt14]。此外，Decorator~ 與 Parallel 的組合、與第 III 節 Decorator 模板的組合、以及協作子樹內再使用 Node\* 的情形，皆缺乏討論。對於一個以「統一框架」自我定位的論文而言，這些未分析的交互會削弱其完整性。

## 6. 後續研究脈絡

### 6.1 同團隊的多機器人延伸

Marzinotto 等人（2014）之後，同一研究群的 Colledanchise、Marzinotto、Dimarogonas 與 Ögren 於 2015 年提出預印本《Adaptive Fault Tolerant Execution of Multi-Robot Missions using Behavior Trees》，並於 2016 年 ISR 會議發表〈The Advantages of using Behavior Trees in Multi-robot Systems〉[^arxiv1502][^isr16]。這兩篇從單一機器人的 BT 出發，把 BT 延伸到多機器人系統，重點放在：利用 BT 內建 fallback 達成容錯、以平行任務執行提升效能、分析機器人發生輕微故障或重大故障時任務效能的變化[^arxiv1502][^isr16]。它們延續了 2014 年論文的多機器人關注，但處理的是「由單機 BT 推廣到多機」的容錯與平行化，而非以 Decorator~ 作為跨樹屏障的核心機制。

### 6.2 專書與同步平行節點

Colledanchise 與 Ögren 的專書《Behavior Trees in Robotics and AI: An Introduction》在 2018 年出版，是 BT 理論的標準參考書之一[^book18]。不過，以 arXiv 公開版（v6）全文核對，該書第 4 章「Extensions of Behavior Trees」討論的是 Utility BTs、Stochastic BTs、BT 的暫時修改（styles、hinted BTs）與動態擴展，該章並未出現 Decorator~、同步裝飾器或多代理同步的內容，也未把 Decorator~ 列為標準延伸[^bookarxiv]。2017 年的 IEEE T-RO 論文〈How Behavior Trees Modularize Hybrid Control Systems and Generalize Sequential Behavior Compositions, the Subsumption Architecture, and Decision Trees〉主要處理單代理 BT 的模組化與混成控制系統的推廣，同樣不是多代理同步[^tro17]。這顯示第 V 節的 Decorator~ 並未被納入後續教科書化的 BT 形式體系，至少未被該專書的公開版本收錄；出版版是否另有增補，閱讀時仍可再核對，但就公開全文而言，其缺席是明顯的。

真正承接「障礙同步」概念的是 Colledanchise 與 Natale 於 2019 年 IROS 發表的〈Analysis and Exploitation of Synchronized Parallel Executions in Behavior Trees〉[^sync19]。該文針對平行組合的並行問題，定義兩種同步技術：

- **絕對同步平行節點（absolute synchronized parallel node）**：以預先定義的進度障礙集合 $\mathcal{B}$ 為準；當某子節點的進度抵達或超過障礙值時，它便停止接收 tick，直到所有其他子節點也抵達該障礙。
- **相對同步平行節點（relative synchronized parallel node）**：以門檻 $\Delta \in [0,1]$ 為準；若某子節點的進度領先最落後子節點超過 $\Delta$，便停止接收 tick，避免任一動作超前太多。

該文明確引用並行程序設計中的 barrier 文獻來支撐第一種技術，並以 R1 機器人進行統計實驗[^sync19]。從概念上看，這是把 Marzinotto 等人（2014）的障礙想法從「Decorator 節點」移轉到「平行節點變體」：不再是裝飾一個子樹等待其他代理，而是讓同一個 Parallel 節點內的多個子樹依進度彼此對齊。值得注意的是，該文的參考文獻並未直接引用 Decorator~，而是引用同團隊 2016 年的多機器人 BT 論文來連結多機器人應用脈絡；這也側面印證了 Decorator~ 在正式文獻鏈中並未成為一個被反覆引用的原生節點[^sync19]。

其後，Colledanchise 與 Natale（2022）在 IEEE Transactions on Robotics 發表〈Handling Concurrency in Behavior Trees〉，進一步針對 BT 的並行問題定義新節點並提出執行效能評估方法[^concurrency22]。這一系列工作把「同步」正式化為 BT 節點語意與並行效能量測的一部分，而不是像第 V 節那樣只以演算法描述一個附加裝飾器。

### 6.3 分散式、安全與知識導向的多代理 BT

2019 年之後，多代理 BT 研究沿幾條不同路線展開：

- **分散式 BT 架構**：Heppner 等人（2023）在 CASE 會議提出〈Distributed Behavior Trees for Heterogeneous Robot Teams〉，讓 BT 子樹可分配給異質機器人團隊執行，並提供成本計算、子樹分配與資料接線等功能[^heppner23]。這是把多代理 BT 從「同一棵樹的同步」推向「跨機器人分配子樹」的架構層次。
- **資料分散式服務與任務規劃**：Jeong 等人（2022）以資料分散式服務（DDS）連結多台行動機器人的 BT 任務規劃，並加入非同步控制動作與故障恢復[^dds22]。
- **知識轉移**：Oruganti Venkata、Parasuraman 與 Pidaparti（2022）的 KT-BT 讓多機器人系統透過行為樹交換知識，使用查詢與回應條件流程，而不是以屏障等待代理同時就緒[^ktbt]。
- **控制障礙函數與安全**：Özkahraman 與 Ögren（2020）結合控制障礙函數（CBF）與 BT，用於多代理水下覆蓋任務，以 CBF 提供碰撞避免與連通性維持等安全保證[^cbf20]。
- **形式語意與非同步執行**：Martens、Butler 與 Osborn（2018）以線性邏輯為 BT 提供操作語意，並明確把「代理之間的同步協調」列為設計目標[^martens18]；Safronov 等人（2019）則提出具記憶的非同步 BT，以處理飛行控制器冗餘中的狀態同步問題[^safronov19]。

這些路線與 Decorator~ 的關係各不相同：分散式 BT 與 DDS 架構處理的是更廣的系統整合；KT-BT 與 CBF 路線提供的是同步之外的其他協調機制；線性邏輯與非同步 BT 則是形式語意與執行模型的重新奠基。

### 6.4 當代趨勢：從固定屏障到黑板旗標與 LLM 協調

近期研究顯示「同步」概念並未消失，而是以不同形式重新出現。Tsutsumi 等人（2026）以 LLM 生成多台工程機械的 BT，並採用「旗標式同步（flag-based synchronization）」，透過全域黑板（global blackboard）讓不同機具以旗標交換就緒狀態，這可視為 Decorator~ 式屏障概念在新一代系統中的實作變形[^flag26]。Wang 等人（2025）的 LLM-HBT 框架則透過中央協調者同步同儕之間的 BT，在失敗時重新分配子任務並重新同步[^llmhbt]；Zeng、Wang 與 Li（2026）的 EmboTeam 以團隊層級的平行行為樹與黑板式同步來協調異質機器人[^emboteam]。與 2014 年的 Decorator~ 相比，這些工作不再把同步寫成固定的裝飾器演算法，而是把同步狀態放在可共享的黑板或協調者中，並由規劃或學習機制動態決定何時同步。

另一方面，Iovino 等人（2020）的 BT 綜述整理了多機器人與平行組合的同步技術，但在結論列出的四項開放挑戰是：可解釋 AI、人機互動、安全自主、學習與 BT 的結合，並未把多代理同步單獨列為一項開放挑戰[^survey20]。這反映多代理 BT 雖有實作與應用，但其形式語意與通用協調模型仍未成為 BT 理論的核心議題；第 V 節所開闢的題目，至今仍有一定程度的「被實作吸收、但未被理論統一」的狀態。

### 6.5 脈絡對照表

| 年份 | 代表工作 | 同步或協調機制 | 與 Decorator~ 的關係 |
|---|---|---|---|
| 2014 | Marzinotto 等人，ICRA 2014 | 廣播代理名稱、$n_{req}$ 門檻、障礙閘門（Decorator~） | 原始提案，演算法 10[^bt14] |
| 2015、2016 | Colledanchise 等人，arXiv、ISR 2016 | 多機器人 BT、容錯 fallback、平行任務 | 同團隊延伸，重點不同[^arxiv1502][^isr16] |
| 2018 | Colledanchise、Ögren，專書 | 未收錄 Decorator~ 或同步裝飾器 | 未進入標準形式體系[^bookarxiv] |
| 2019 | Colledanchise、Natale，IROS 2019 | 絕對／相對同步平行節點（障礙與進度差） | 障礙想法移入 Parallel 節點[^sync19] |
| 2022 | Colledanchise、Natale，T-RO 2022 | BT 並行語意與效能量測 | 正式化並行同步[^concurrency22] |
| 2022、2023 | Jeong 等人；Heppner 等人 | DDS 協調；分散式子樹分配 | 分散式架構路線[^dds22][^heppner23] |
| 2022 | Oruganti Venkata 等人，KT-BT | 查詢／知識傳遞 | 非屏障的協調路線[^ktbt] |
| 2020 | Özkahraman、Ögren，CDC 2020 | 控制障礙函數提供安全約束 | 安全保證路線[^cbf20] |
| 2026 | Tsutsumi 等人；Wang 等人；Zeng 等人 | 黑板旗標同步；中央協調者；團隊平行樹 | 屏障概念以黑板／旗標再現[^flag26][^llmhbt][^emboteam] |

## 7. 結論與研究建議

第 V 節在多代理 BT 研究中的定位，可以用三句話概括：

1. **問題選得準確**：它明確指出獨立 BT 之間的同步是 BT 邁向多代理控制必須解決的問題，並提出以外部裝飾器封裝協作能力的最小侵入式路線[^bt14]。
2. **設計原則有價值**：把同步放在 Decorator 而非新控制流節點，成功維持了 BT 的模組性與關注點分離；$n_{req}$ 門檻、就緒廣播與時間戳有效窗，構成了一套直覺且易實作的合作觸發機制[^bt14]。
3. **形式語意未完成**：NotTicked 沒有被納入控制流節點語意，障礙的暫時性也未形式化，通訊假設完全留給實作；更關鍵的是，第 VII 節的等價性論證明確排除了 Decorator，因此 Decorator~ 不具備與 CHDS 等價的控制理論基礎[^bt14]。後續文獻把障礙概念移入同步平行節點、分散式 BT 與黑板架構，可以看作對這些缺口的不同回應[^sync19][^concurrency22][^heppner23]。

對今日的研究者與實作者，本報告建議如下：

- **若要引用第 V 節**：適合引用其設計動機、裝飾器式同步的提出，以及多代理 BT 中「以就緒集合觸發子樹」的早期形式化；不宜把它當成具備完整安全性與活性保證的同步語意規範。
- **若要實作類似機制**：應先定義 NotTicked 在父節點中的語意（例如是否需要新增第四種回傳狀態、或讓 Decorator~ 在門檻不足時回傳 Failure 並由 Fallback 處理），否則它很容易在 Sequence 中被忽略、在 Sequence\* 中被跳過[^bt14]。
- **若要延伸理論**：可研究方向包括： Decorator~ 的形式操作語意、$n_{req}$ 變動與動態隊友加入／離開下的活性條件、多個巢狀協作節點的死結避免、與 Node\* 記憶機制的相容性、以及分散式環境中的共識與容錯。這些問題在後續的同步平行節點與分散式 BT 文獻中已有部分處理，但仍值得以第 V 節的廣播—障礙模型為對象做系統性比較[^sync19][^concurrency22][^heppner23]。
- **若要評估實務可用性**：需補上原論文缺少的實證，例如不同代理數、訊息延遲、tick 頻率下同步成功率、子樹進度不一致的程度、以及障礙造成任務延遲或飢餓的量化分析。

整體而言，第 V 節不是一篇已完成的多代理 BT 理論，而是一個清楚、具啟發性且可實作的起點。它把「合作」化約為「足夠多的同任務節點在時間窗內同時就緒」，這個化約後來被證明在工程上可行，卻也暴露出 BT 若要成為多代理控制的正規表示法，仍需要在回傳語意、並行模型與通訊假設上補上更多形式基礎。

[^bt14]: Marzinotto, A., Colledanchise, M., Smith, C., & Ögren, P. (2014). Towards a unified behavior trees framework for robot control. In *2014 IEEE International Conference on Robotics and Automation (ICRA)* (pp. 5420–5427). IEEE. https://doi.org/10.1109/ICRA.2014.6907656

[^crossref]: Crossref. (n.d.). *Works metadata for DOI 10.1109/ICRA.2014.6907656* [Data set]. Retrieved 2027-01-01, from https://api.crossref.org/works/10.1109/ICRA.2014.6907656

[^openalex]: OpenAlex. (n.d.). *Works record for DOI 10.1109/ICRA.2014.6907656* [Data set]. Retrieved 2027-01-01, from https://api.openalex.org/works/doi:10.1109/ICRA.2014.6907656

[^s2]: Semantic Scholar. (n.d.). *Paper metadata for DOI 10.1109/ICRA.2014.6907656* [Data set]. Retrieved 2027-01-01, from https://api.semanticscholar.org/graph/v1/paper/DOI:10.1109/ICRA.2014.6907656

[^book18]: Colledanchise, M., & Ögren, P. (2018). *Behavior trees in robotics and AI: An introduction*. CRC Press. https://doi.org/10.1201/9780429489105

[^bookarxiv]: Colledanchise, M., & Ögren, P. (2022). *Behavior trees in robotics and AI: An introduction* (Version 6) [Preprint]. arXiv. https://arxiv.org/abs/1709.00084

[^tro17]: Colledanchise, M., & Ögren, P. (2017). How behavior trees modularize hybrid control systems and generalize sequential behavior compositions, the subsumption architecture, and decision trees. *IEEE Transactions on Robotics*, *33*(2), 372–389. https://doi.org/10.1109/TRO.2016.2633567

[^sync19]: Colledanchise, M., & Natale, L. (2019). Analysis and exploitation of synchronized parallel executions in behavior trees. In *2019 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*. IEEE. https://doi.org/10.1109/IROS40897.2019.8967812

[^concurrency22]: Colledanchise, M., & Natale, L. (2022). Handling concurrency in behavior trees. *IEEE Transactions on Robotics*, *38*(4), 2557–2576. https://doi.org/10.1109/TRO.2021.3125863

[^isr16]: Colledanchise, M., Marzinotto, A., Dimarogonas, D. V., & Ögren, P. (2016). The advantages of using behavior trees in multi-robot systems. In *Proceedings of ISR 2016: 47th International Symposium on Robotics* (pp. 1–8). VDE. https://ieeexplore.ieee.org/document/7558452/

[^arxiv1502]: Colledanchise, M., Marzinotto, A., Dimarogonas, D. V., & Ögren, P. (2015). *Adaptive fault tolerant execution of multi-robot missions using behavior trees* [Preprint]. arXiv. https://arxiv.org/abs/1502.02960

[^survey20]: Iovino, M., Scukins, E., Styrud, J., Ögren, P., & Smith, C. (2020). *A survey of behavior trees in robotics and AI* [Preprint]. arXiv. https://arxiv.org/abs/2005.05842

[^heppner23]: Heppner, G., Berg, N., Oberacker, D., Spielbauer, N., Roennau, A., & Dillmann, R. (2023). Distributed behavior trees for heterogeneous robot teams. In *2023 IEEE 19th International Conference on Automation Science and Engineering (CASE)*. IEEE. https://doi.org/10.1109/CASE56687.2023.10260300

[^ktbt]: Oruganti Venkata, S. S., Parasuraman, R., & Pidaparti, R. (2022). *KT-BT: A framework for knowledge transfer through behavior trees in multi-robot systems* [Preprint]. arXiv. https://arxiv.org/abs/2209.02886

[^dds22]: Jeong, S., Ga, T., Jeong, I., & Choi, J. (2022). *Behavior tree-based task planning for multiple mobile robots using a data distribution service* [Preprint]. arXiv. https://arxiv.org/abs/2201.10918

[^cbf20]: Özkahraman, Ö., & Ögren, P. (2020). *Combining control barrier functions and behavior trees for multi-agent underwater coverage missions* [Preprint]. arXiv. https://arxiv.org/abs/2008.09427

[^martens18]: Martens, C., Butler, E., & Osborn, J. C. (2018). *A resourceful reframing of behavior trees* [Preprint]. arXiv. https://arxiv.org/abs/1803.09099

[^safronov19]: Safronov, E., Vilzmann, M., Tsetserukou, D., & Kondak, K. (2019). *Asynchronous behavior trees with memory aimed at aerial vehicles with redundancy in flight controller* [Preprint]. arXiv. https://arxiv.org/abs/1907.00253

[^flag26]: Tsutsumi, A., Itsuka, T., Kasahara, Y., Akinari, K., Sato, K., Takakura, S., & Kurazume, R. (2026). *Coordinated control of multiple construction machines using LLM-generated behavior trees with flag-based synchronization* [Preprint]. arXiv. https://arxiv.org/abs/2602.01041

[^llmhbt]: Wang, C., Sun, J., Zhang, Y., Zhang, M., & Wu, C. (2025). *LLM-HBT: Dynamic behavior tree construction for adaptive coordination in heterogeneous robots* [Preprint]. arXiv. https://arxiv.org/abs/2510.09963

[^emboteam]: Zeng, H., Wang, M., & Li, P. (2026). *EmboTeam: Asymmetric state grounding for heterogeneous multi-robot collaboration* [Preprint]. arXiv. https://arxiv.org/abs/2601.11063
