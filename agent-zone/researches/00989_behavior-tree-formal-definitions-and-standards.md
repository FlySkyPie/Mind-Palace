# 行為樹的正式定義與規格：論文、標準與實作變體調查

## 摘要

行為樹（Behavior Tree, BT）在遊戲 AI 與機器人領域被廣泛使用，但由於缺乏單一的權威規格，不同函式庫與引擎各自定義了略有差異的執行語意，導致「同步／非同步」、「反應式（reactive）／帶記憶（with memory）」等多種變體並存。

本報告的核心結論是：

1. **目前不存在任何由國際標準組織（ISO、IEC、IEEE、OMG、ITU-T、W3C 等）制定、具規範性（normative）的行為樹標準**。行為樹一詞並未出現在任何這些組織已發布的正式標準文件之中[^nostd-ieee][^nostd-connie]。
2. **學術論文提供了嚴謹的正式定義（formal definition）與語意（semantics）**，其中以 Colledanchise 與 Ögren 的專書與期刊論文最具權威性，被視為事實上的理論基準[^book][^tro2017]。
3. **業界只有「事實標準」（de facto standard）**，即各種函式庫與引擎自訂的檔案格式與節點語意，最接近規格文件者為 BehaviorTree.CPP 的 XML 格式及其 XSD／Schematron 驗證檔[^btcpp][^btcppxsd]。
4. **變體差異的根源是語意選擇，而非標準分歧**：是否包含 `Running` 狀態、控制流節點是否保留記憶、動作是否允許非同步執行，這三者構成了主要的變體維度[^iovino][^book-ch3][^btcpp-nodes]。

---

## 一、為什麼行為樹會有多種變體

行為樹不是一個被凍結的形式系統，而是一組設計模式的家族。文獻中最常被指出的變體維度有三個。

### 1.1 是否具備 `Running` 狀態

古典行為樹的每個節點在每次被「滴答」（tick）時，只會回傳三種狀態之一：`Success`（成功）、`Failure`（失敗）、`Running`（執行中）[^book-ch1]。遊戲 AI 領域的經典教材亦以相同三態定義節點回傳值[^champandard]。

`Running` 這個第三狀態是行為樹具備**反應性**的關鍵：節點可以回報「尚未完成」，於是下一次滴答時整棵樹會重新由根節點向下走訪，讓較高優先權的分支有機會搶占（preempt）目前正在執行的動作。文獻指出，早期遊戲 AI 的行為樹（例如 2005 年 *Halo 2* 的實作）其實沒有 `Running` 狀態，而是讓每個動作一路執行到 `Success` 或 `Failure` 為止；這類行為樹被稱為**非反應式（non-reactive）**，因為除了當前動作之外，其他動作無法對環境變化做出反應[^isla][^book-ch3][^iovino-sem]。

### 1.2 控制流節點是否帶有記憶

Sequence（序列）與 Fallback（又稱 Selector，選擇器）這兩種控制流節點，有兩種語意版本[^book-ch3][^btcpp-nodes]：

| 版本 | 語意 | 後果 |
| --- | --- | --- |
| 無記憶（反應式） | 每次滴答都重新檢查所有子節點，包含先前已回報 `Success` 的子節點 | 反應性高，但可能重複執行已完成的工作 |
| 帶記憶 | 記住最後一個回報 `Running` 的子節點，下次直接從該子節點繼續 | 效率高，但喪失部分反應性 |

專書明確指出，帶記憶的節點可用無記憶節點加上輔助條件（auxiliary conditions）等價表達，因此可視為「語法糖」而非語意的真正擴充[^book-ch3]。然而 Iovino 等人的調查提醒，帶記憶的 Sequence 會移除反應性這項行為樹的核心優勢，並指出 `py_trees` 函式庫預設即採用帶記憶的 Sequence[^iovino-sem][^pytrees]。

### 1.3 動作是同步或非同步

在同步模型下，被滴答的動作會**原子性地（atomically）阻塞整棵樹**，直到回傳 `Success` 或 `Failure`[^btcpp-basics][^btcpp-intro]。在非同步模型下，動作可以回傳 `Running` 並在背景（另一個執行緒、協程或遠端服務）繼續執行，之後的滴答再來查詢其結果。BehaviorTree.CPP 明確將「非阻塞的非同步動作」列為一等公民，並提供多種實作類別[^btcpp-intro][^btcpp-action]。

```mermaid
flowchart TB
  subgraph DIM["行為樹的三個變體維度"]
    A["Running 狀態<br/>有 / 無"]
    B["控制流節點記憶<br/>無記憶（反應式）/ 帶記憶"]
    C["動作執行<br/>同步 / 非同步"]
  end
  A --> V["不同實作產生不同的<br/>可觀察行為"]
  B --> V
  C --> V
  V --> R1["反應性強弱"]
  V --> R2["效率與資源占用"]
  V --> R3["狀態一致性與可驗證性"]
```

---

## 二、學術文獻中的正式定義

以下依時間順序整理提供正式定義、語意或分類的關鍵文獻。

### 2.1 奠基與統一

- **Marzinotto、Colledanchise、Smith、Ögren（2014）** 的 ICRA 論文〈Towards a Unified Behavior Trees Framework for Robot Control〉提出以形式化方式統一機器人控制中的行為樹語意，涵蓋節點結構、滴答執行模型與記憶節點變體，並在 PR2 機器人上驗證[^marzinotto]。後續的 behavior3 系列工具即宣稱以該文提出的「正式、一致且通用的行為樹定義」為基礎[^b3js]。

- **Colledanchise 與 Ögren（2017）** 的 IEEE *Transactions on Robotics* 論文〈How Behavior Trees Modularize Hybrid Control Systems and Generalize Sequential Behavior Compositions, the Subsumption Architecture, and Decision Trees〉是最具影響力的形式化論文。它將行為樹的執行定義為離散時間的轉移系統（tick 驅動，回傳 `Success`／`Failure`／`Running`），再嵌入混合動態系統（hybrid dynamical system）框架，並形式化證明行為樹可一般化（generalize）決策樹、序列行為組合與包容架構（subsumption architecture）；其中無記憶的行為樹對應決策樹，帶記憶的行為樹對應序列行為組合[^tro2017][^tro2017-detail]。

- **Colledanchise 與 Ögren（2018）** 的專書《Behavior Trees in Robotics and AI: An Introduction》（CRC Press，arXiv:1709.00084）是此領域最完整的理論專著。書中給出狀態空間（state space）形式化定義，把行為樹表示為三元組 $\mathcal{T}_i = \{f_i, r_i, \Delta t\}$，其中 $f_i$ 為差分方程右式、$\Delta t$ 為時間步長、$r_i$ 為回傳狀態；並以演算法形式定義 Sequence、Fallback、Parallel 的滴答語意[^book][^book-def]。書中也討論隨機行為樹（Stochastic BTs）與安全、強健性、效率等性質的形式分析[^book]。

### 2.2 變體與新語意的形式化

- **Colledanchise 與 Natale（2021，RA-L）**〈On the Implementation of Behavior Trees in Robotics〉調查了實際實作中的選擇，包含滴答同步、執行緒模型（單執行緒同步 vs 多執行緒非同步）與反應性保證[^impl]。

- **Colledanchise 與 Natale（2022，T-RO）**〈Handling Concurrency in Behavior Trees〉形式化處理並行（parallel）組合中的同步問題，提出進度函數（progress function）與資源函數（resource function），並定義同步（等待所有子節點）與非同步（不等待）的並行執行模式[^concurrency]。同系列會議論文〈Analysis and Exploitation of Synchronized Parallel Executions in Behavior Trees〉（IROS 2019）則定義了鎖式與屏障式（lock-based / barrier-based）兩種同步技術[^syncpar]。

- **Giunchiglia、Colledanchise、Natale、Tacchella（2019）**〈Conditional Behavior Trees: Definition, Executability, and Applications〉定義了「條件行為樹」這個變體，讓葉節點可攜帶可執行的條件，並分析其可執行性（executability）[^cbt]。

- **Safronov、Vilzmann、Tsetserukou、Kondak（2019）**〈Asynchronous Behavior Trees with Memory aimed at Aerial Vehicles with Redundancy in Flight Controller〉（IROS 2019）明確提出「非同步帶記憶行為樹」（ABTM）概念：由於標準行為樹假設單一根節點同步滴答，在具備冗餘飛控電腦的航空載具上不敷使用，因此作者引入非同步滴答傳播與跨冗餘單元的狀態同步演算法[^abtm]。

- **Colledanchise、Cicala、Domenichelli、Natale、Tacchella（2021）**〈Formalizing the Execution Context of Behavior Trees for Runtime Verification of Deliberative Policies〉（IROS 2021）形式化行為樹的**執行脈絡（execution context）**，採用訊息傳遞模型以容納平行元件的同步與非同步組合，並定義性質規格語言與執行時監控器（runtime monitor）[^execctx]。

- **Jeong 等人（2022）**〈Behavior Tree-Based Task Planning for Multiple Mobile Robots using a Data Distribution Service〉指出，源自單一根節點單一 tick 的標準行為樹不適合多機器人，因此提出新型動作節點與改良控制節點，透過 DDS 以**非同步**方式控制多台機器人[^jeong]。

### 2.3 形式分析與驗證

- **Biggar、Zamani 與 Shames** 有一系列工作為行為樹建立形式驗證基礎：〈A Framework for Formal Verification of Behavior Trees with Linear Temporal Logic〉（RA-L 2020）將行為樹映射到線性時序邏輯（LTL）以進行模型檢查[^biggar1]；〈On Modularity in Reactive Control Architectures, with an Application to Formal Verification〉（ACM TCPS 2022）定義可進行區域與階層式驗證的「決策結構」（decision structures）[^biggar2]；〈An Expressiveness Hierarchy of Behavior Trees and Related Architectures〉（RA-L 2021）建立行為樹與決策樹、目標反應式程式（Teleo-Reactive Programs）與有限狀態機之間的**表達力階層**，並指出可讀性與表達力之間的取捨[^biggar3]。

- **Colvin 與 Hayes（2011）**〈A semantics for Behavior Trees using CSP with specification commands〉以 CSP（Communicating Sequential Processes）為行為樹提供形式語意，是較早期的形式化嘗試[^colvin]。

- **Ghzouli、Berger、Johnsen、Wąsowski、Dragule（2023）** 在 IEEE *Transactions on Software Engineering* 發表的〈Behavior Trees and State Machines in Robotics Applications〉研究實務中行為樹 DSL 與狀態機的使用情況，指出開源專案中行為樹 DSL 使用量快速增加[^ghzouli-tse]。同團隊 2020 年的 SLE 論文〈Behavior Trees in Action: A Study of Robotics Applications〉則分析了真實機器人應用中的行為樹 DSL 與執行語意[^ghzouli-sle]。

- **Schirmer 等人（2024，HSCC）**〈Temporal Behavior Trees: Robustness and Segmentation〉定義了**時序行為樹（Temporal Behavior Trees, TBT）**，在葉節點結合訊號時序邏輯（Signal Temporal Logic, STL），並提供穩健語意與分段（segmentation）監控[^tbt]。其後續工作〈Trace Repair for Temporal Behavior Trees〉（TACAS 2026）進一步加入軌跡修復[^tbt2]。

- **Serbinowska 等人（2026）**〈BehaVerify: A Formal Verification Tool for Behavior Trees〉提出具備形式語法與語意的行為樹 DSL，並以 nuXmv 進行編碼驗證[^behaverify]。

- **Gao、Zhou、Abate、Johansson（2025）**〈Adaptive Task Planning and Formal Control Synthesis Using Temporal Logic Trees〉提出與行為樹相近的**時序邏輯樹（Temporal Logic Trees, TLT）**[^tlt]。

### 2.4 統計上的重要事實

Iovino、Scukins、Styrud、Ögren 與 Smith（2022）在《Robotics and Autonomous Systems》發表的〈A survey of Behavior Trees in robotics and AI〉是目前最完整的調查，將既有文獻依方法、應用領域與貢獻分類，並整理出反應式與帶記憶變體、同步與非同步執行、平行運算等語意差異[^iovino][^iovino-sem]。值得注意的是，截至本報告調查時，**仍不存在一篇專門以「行為樹語意變體的系統性比較」為題的綜述論文**，這構成一個公認的研究缺口[^francis]。

---

## 三、標準組織現況：規範性標準並不存在

本節整理對各標準組織的查證結果。

| 標準組織 | 是否制定行為樹標準 | 說明 |
| --- | --- | --- |
| IEEE | 否 | IEEE RAS 已發布標準涵蓋機器人本體論（1872 系列）、地圖資料表示（1873）、機器人任務表示（1872.1）等，**無任何行為樹標準**；IEEE SA 檢索「behavior tree」回傳零筆已發布標準[^nostd-ieee][^nostd-connie] |
| ISO | 否 | ISO/TC 184/SC 2（機器人）與 SC 5（自動化架構）皆無行為樹標準；ISO 15000 系列實為 ebXML 電子商務訊息標準，與行為樹無關[^nostd-connie] |
| IEC | 否 | IEC 61131（可程式控制器）與 IEC 61499（功能區塊）定義梯形圖、功能區塊圖等，未規範行為樹[^nostd-connie] |
| OMG | 否 | OMG 機器人領域六項規格（RTC、RoIS、RLS、FSM4RTC、HAL4RT、ROSO）皆未定義行為樹；其中 FSM4RTC 規範的是**有限狀態機**元件，與行為樹不同[^nostd-connie][^omg] |
| ITU-T | 否 | Z 系列形式描述技術未涵蓋行為樹[^nostd-connie] |
| W3C | 否 | 無行為樹規格、RFC 或聯盟規格[^francis2] |

需要區分的是，**需求工程領域**另有同名的「行為樹」傳統，其形式記法「Behavior Tree Notation v1.0」（Dromey 等，2007）是學術文件而非標準組織規格，且與 AI／機器人領域的行為樹並非同一體系[^nostd-ieee]。

---

## 四、事實標準與各實作的格式規格

既然沒有規範性標準，實務上依賴的是各函式庫與引擎自訂的格式。

### 4.1 BehaviorTree.CPP 的 XML 格式

BehaviorTree.CPP（GitHub 星標約 4,300）[^btcpp-star] 是機器人生態系中最具影響力的實作，其網站自稱「機器人行為的業界標準」（The Industry Standard for Robot Behaviors），但這是行銷主張而非形式標準化[^btcpp][^francis2]。它定義了行為樹的 XML 格式，目前版本為 `BTCPP_format="4"`[^btcppxml]：

- 根元素為 `<root BTCPP_format="4">`，每棵樹包在 `<BehaviorTree ID="...">` 中[^btcppxml]。
- 節點可用註冊名稱作為標籤，或用通用標籤（`<Action>`、`<Condition>`、`<Control>`、`<Decorator>`）[^btcppxml]。
- 連接埠（port）以 `{blackboard_key}` 語法引用黑板（blackboard）變數[^btcppxml]。
- 倉庫內含自動產生的 **XSD 綱要檔 `tools/generated/bt4.xsd`** 與伴隨的 ISO **Schematron 檔 `bt4.sch`**，可透過 `bt4_generate_xsd` 與 `bt4_generate_schematron` 工具產生，並以 `xmllint --schema` 驗證[^btcppxsd]。

這是目前最接近「可驗證規格」的資產，但它仍是**函式庫專屬格式**，未經任何標準組織認可[^francis2]。

### 4.2 節點語意變體：BehaviorTree.CPP 的對照

BehaviorTree.CPP 文件以表格方式明確區分控制流節點的變體，這正好體現了前述的變體維度[^btcpp-nodes]：

| 控制流節點 | 子節點回傳 FAILURE | 子節點回傳 RUNNING | 子節點間讓出控制權 |
| --- | --- | --- | --- |
| Sequence | 從頭重新開始 | 再次滴答同一子節點 | 否 |
| AsyncSequence | 從頭重新開始 | 再次滴答同一子節點 | 是 |
| ReactiveSequence | 從頭重新開始 | 從頭重新開始 | 否 |
| SequenceWithMemory | 再次滴答同一子節點 | 再次滴答同一子節點 | 否 |

Fallback 系列（Fallback、AsyncFallback、ReactiveFallback）有對應的變體[^btcpp-nodes]。動作節點方面，函式庫提供多種實作類別以區分同步與非同步[^btcpp-action]：

- `SyncActionNode`：明確禁止回傳 `Running`，動作必須原子性完成。
- `StatefulActionNode`：文件稱之為實作非同步動作的**首選方式**，切分為 `onStart()`（首次呼叫）、`onRunning()`（後續每次滴答）、`onHalted()`（中止時清理）。
- `ThreadedAction`（舊名 `AsyncActionNode`）：為動作開啟新執行緒，需週期性檢查 `isHaltRequested()`。
- `CoroActionNode`：以協程實作，呼叫 `setStatusRunningAndYield()` 暫停並回報 `Running`。

```mermaid
flowchart LR
  S["SyncActionNode<br/>原子性、禁止 Running"] --> SYNC["同步語意"]
  SA["StatefulActionNode<br/>onStart/onRunning/onHalted"] --> ASYNC["非同步語意"]
  TA["ThreadedAction<br/>獨立執行緒"] --> ASYNC
  CA["CoroActionNode<br/>協程讓出"] --> ASYNC
```

### 4.3 behavior3 的 JSON 格式

behavior3 系列（behavior3js 約 430 星、behavior3editor 約 705 星、behavior3py 約 104 星）[^b3-star] 定義了以 JSON 描述的開放格式，編輯器可匯出為 JSON[^b3js][^b3edit]。其節點型別包含[^b3js]：

- 複合節點：Sequence、Priority（即 Selector）、MemSequence（帶記憶 Sequence）、MemPriority（帶記憶 Selector）。
- 裝飾節點：Inverter、Limiter、MaxTime、Repeater、RepeaterUntilFailure、RepeaterUntilSuccess。
- 動作節點：Succeeder、Failer、Error、Runner、Wait。

值得注意的是，behavior3 同時提供**有記憶與無記憶**版本的 Sequence 與 Priority，且宣稱其定義基於 Marzinotto 等人（2014）的正式框架[^b3js][^marzinotto]。這與前述「帶記憶是語法糖」的觀點形成有趣的對照。

### 4.4 Unreal Engine 的行為樹

Unreal Engine（4／5）擁有自己的行為樹系統，採專有格式（`.uasset` 資產），並未提供跨平台的開放檔案格式規格[^ue]。其語意特徵與學術定義有明顯差異[^ue]：

- 複合節點為 **Selector**、**Sequence** 與 **Simple Parallel**（一個主要任務搭配一個背景樹），而非通用的 Parallel 節點[^ue]。
- 回傳狀態為 `Succeeded`／`Failed`／`In Progress`，對應學術定義的 `Success`／`Failure`／`Running`[^ue]。
- 條件是**裝飾節點（Decorator）**而非葉節點，並具備「觀察者中止（Observer Aborts）」機制，模式分為 `Self`、`Lower Priority`、`Both`：當被觀察的黑板鍵值變動時，可中止自身或較低優先權的分支[^ue]。
- **服務節點（Service）** 以可設定的間隔滴答，用於更新黑板狀態，不影響控制流[^ue]。
- 黑板（Blackboard）是具型別（bool、int、float、string、object、vector 等）的鍵值共享記憶[^ue]。

Unreal 的系統是**事件驅動（event-driven）**而非每幀由根節點重新滴答，這與標準行為樹的 tick 語意不同[^iovino-sem]。

### 4.5 其他格式與 DSL

- **py_trees**（Python，約 656 星）提供操作性的說明文件（滴答機制、三種狀態、黑板等），但**不主張**自身為形式規格；其文件連結至 Colledanchise 與 Ögren 的專書作為更形式化的參考[^pytrees][^francis2]。
- **BTML（Behaviour Tree Markup Language）**：由 Juan Ferrer 提出的縮排式 DSL，屬學術專題的雛形（概念驗證），非標準[^btml]。
- **BhTSL（Behavior Trees Specification and Processing Language）**：發表於 SLATE 2020 的 DSL，包含行為、定義與 Python 程式碼片段三部分，屬學術 DSL[^bhtsl]。
- **ROS 2／Nav2**：Nav2 並未自訂行為樹規格，而是直接採用 BehaviorTree.CPP 作為其執行引擎（BT Navigator 是其包裝）[^nav2]。因此可用「BehaviorTree.CPP 的 XML 格式在 ROS 2 生態系中構成事實標準」來描述，但這是社群的選擇而非 ROS 的規範[^francis2]。

---

## 五、變體對照總表

下表綜合各來源，對照不同實作在關鍵語意上的選擇。

| 實作／來源 | `Running` 狀態 | Sequence 記憶 | 動作非同步 | 條件的位置 | 格式 |
| --- | --- | --- | --- | --- | --- |
| 古典行為樹（Colledanchise & Ögren） | 有 | 兩者皆定義 | 允許（建議並行執行） | 葉節點 | 無（理論） |
| 早期遊戲 AI（Isla 2005） | 無 | 帶記憶 | 不適用 | 葉節點 | 專有 |
| BehaviorTree.CPP | 有 | 兩者皆提供，須選用 | 一等公民 | 葉節點 | XML + XSD + Schematron |
| behavior3 | 有 | MemSequence / MemPriority | 由 Runner 支援 | 葉節點 | JSON |
| Unreal Engine | 有（In Progress） | 帶記憶 | 事件驅動 | 裝飾節點 | 專有（.uasset） |
| py_trees | 有 | 預設帶記憶 | 支援 | 葉節點 | Python |
| 條件行為樹（Giunchiglia 等） | 有 | 依基礎定義 | 依基礎定義 | 葉節點帶條件 | 無（理論） |
| 非同步帶記憶行為樹（Safronov 等） | 有 | 帶記憶 | 是 | 葉節點 | 無（理論） |
| 時序行為樹（Schirmer 等） | 有 | 依基礎定義 | 是 | 葉節點帶 STL | 無（理論） |

---

## 六、批判性反思

- **「沒有標準」本身就是結論，而非調查失敗**。多次獨立查證（IEEE SA 檢索、IEEE RAS 標準清單、OMG 機器人規格目錄、ISO/IEC 相關技術委員會）均得到一致的否定結果[^nostd-ieee][^nostd-connie][^omg]。這意味著任何聲稱存在 ISO／IEEE 行為樹標準的說法都應被視為錯誤。

- **需警惕行銷語言**。BehaviorTree.CPP 網站自稱「業界標準」，其影響力確實透過 ROS 2／Nav2 與 MoveIt 而被廣泛採用，但這是事實標準（de facto），與經標準組織認可的規範性標準（de jure）不同[^francis2][^btcpp]。本報告刻意區分兩者。

- **學術定義本身也存在分歧**。不同論文對「反應式」、「帶記憶」、「同步」的用語並不完全一致：專書將「無 `Running` 狀態」定義為非反應式[^book-ch3]，而部分實作則以「是否有記憶」區分反應性[^btcpp-nodes]。引用時應指明所依據的定義來源。

- **部分引用可能不精確**。例如有來源將 Iovino 等人調查的文章編號誤記為 104154，經 Crossref 查證應為 104096[^crossref]。本報告以 Crossref 的權威後設資料為準。

- **時序行為樹等新變體正在出現**。Schirmer 等人（2024、2026）與 Serbinowska 等人（2026）的工作顯示，學界正試圖以形式化 DSL 與時序邏輯填補「缺乏統一語意」的缺口[^tbt][^tbt2][^behaverify]。這些工作是否會催生新一代的事實標準，值得持續觀察。

---

## 七、結論

若問題是「有哪些論文或標準明定了行為樹的定義與預期行為」，答案是：

1. **規範性標準：無**。沒有任何 ISO／IEC／IEEE／OMG／ITU-T／W3C 標準定義行為樹。
2. **權威正式定義：有，且集中在少數論文與專書**。首選為 Colledanchise 與 Ögren 的專書（2018，arXiv:1709.00084）與 T-RO 論文（2017），其次為 Marzinotto 等人（2014）的統一度框架、Iovino 等人（2022）的調查，以及 Biggar 等人的形式驗證系列；變體語意（條件行為樹、非同步帶記憶行為樹、時序行為樹）則見於各自的專門論文。
3. **實務規格：只有事實標準**。BehaviorTree.CPP 的 XML 格式（含 XSD 與 Schematron）最接近可驗證的規格，behavior3 的 JSON 格式為次，Unreal Engine 則為專有格式。
4. **變體之所以存在，是因為語意選擇的自由度**：`Running` 狀態的有無、控制流節點記憶的有無、動作同步或非同步，這三個維度足以產生同步、非同步、反應式等多種可觀察行為。選擇何者取決於應用對反應性、效率與可驗證性的權衡，而非遵循某個外部標準。

---

## 參考文獻

[^nostd-ieee]: Wikipedia. (n.d.). Behavior tree (artificial intelligence, robotics and control). Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Behavior_tree_(artificial_intelligence,_robotics_and_control)

[^nostd-connie]: IEEE Robotics and Automation Society. (n.d.). Standards activities and approved projects. Retrieved 2026-12-11, from https://www.ieee-ras.org/industry-government/standards/active-projects

[^omg]: Object Management Group. (n.d.). Robotics specifications. Retrieved 2026-12-11, from https://www.omg.org/spec/category/robotics

[^francis2]: BehaviorTree.CPP. (n.d.). BehaviorTree.CPP: The industry standard for robot behaviors. Retrieved 2026-12-11, from https://www.behaviortree.dev/

[^book]: Colledanchise, M., & Ögren, P. (2018). Behavior Trees in Robotics and AI: An Introduction. CRC Press. https://doi.org/10.1201/9780429489105

[^book-def]: Colledanchise, M., & Ögren, P. (2017). Behavior Trees in Robotics and AI: An Introduction [Preprint]. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/1709.00084

[^book-ch1]: Colledanchise, M., & Ögren, P. (2022). Behavior Trees in Robotics and AI: An Introduction (Version 6) [Preprint]. In Classical Formulation of BTs (chap. 1). Retrieved 2026-12-11, from https://arxiv.org/html/1709.00084v6

[^book-ch3]: Colledanchise, M., & Ögren, P. (2022). Behavior Trees in Robotics and AI: An Introduction (Version 6) [Preprint]. In Control Flow Nodes with Memory (chap. 3). Retrieved 2026-12-11, from https://arxiv.org/html/1709.00084v6

[^tro2017]: Colledanchise, M., & Ögren, P. (2017). How Behavior Trees Modularize Hybrid Control Systems and Generalize Sequential Behavior Compositions, the Subsumption Architecture, and Decision Trees. IEEE Transactions on Robotics, 33(2), 372-389. https://doi.org/10.1109/TRO.2016.2633567

[^tro2017-detail]: Colledanchise, M., & Ögren, P. (2016). How Behavior Trees Generalize the Teleo-Reactive Paradigm and And-Or-Trees. In 2016 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 424-429. https://doi.org/10.1109/IROS.2016.7759089

[^marzinotto]: Marzinotto, A., Colledanchise, M., Smith, C., & Ögren, P. (2014). Towards a Unified Behavior Trees Framework for Robot Control. In 2014 IEEE International Conference on Robotics and Automation (ICRA), 5420-5427. https://doi.org/10.1109/ICRA.2014.6907656

[^iovino]: Iovino, M., Scukins, E., Styrud, J., Ögren, P., & Smith, C. (2022). A survey of Behavior Trees in robotics and AI. Robotics and Autonomous Systems, 154, 104096. https://doi.org/10.1016/j.robot.2022.104096

[^iovino-sem]: Iovino, M., Scukins, E., Styrud, J., Ögren, P., & Smith, C. (2020). A Survey of Behavior Trees in Robotics and AI (Version 2) [Preprint]. Retrieved 2026-12-11, from https://arxiv.org/html/2005.05842v2

[^crossref]: Crossref. (2022). Metadata for DOI 10.1016/j.robot.2022.104096 [Data set]. Retrieved 2026-12-11, from https://api.crossref.org/works/10.1016/j.robot.2022.104096

[^isla]: Isla, D. (2005). Handling Complexity in the Halo 2 AI. In Game Developers Conference (GDC) 2005 Proceedings. Retrieved 2026-12-11, from https://web.archive.org/web/20120511035851/http://www.gamasutra.com/view/feature/130663/gdc_2005_proceeding_handling_.php

[^champandard]: Champandard, A., & Dunstan, P. (2013). The Behavior Tree Starter Kit. In S. Rabin (Ed.), Game AI Pro (chap. 6). CRC Press. Retrieved 2026-12-11, from http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter06_The_Behavior_Tree_Starter_Kit.pdf

[^impl]: Colledanchise, M., & Natale, L. (2021). On the Implementation of Behavior Trees in Robotics. IEEE Robotics and Automation Letters, 6(3), 5929-5936. https://doi.org/10.1109/LRA.2021.3087442

[^concurrency]: Colledanchise, M., & Natale, L. (2022). Handling Concurrency in Behavior Trees. IEEE Transactions on Robotics, 38(4), 2557-2576. https://doi.org/10.1109/TRO.2021.3125863

[^syncpar]: Colledanchise, M., & Natale, L. (2019). Analysis and Exploitation of Synchronized Parallel Executions in Behavior Trees. In 2019 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 6399-6406. https://doi.org/10.1109/IROS40897.2019.8967812

[^cbt]: Giunchiglia, E., Colledanchise, M., Natale, L., & Tacchella, A. (2019). Conditional Behavior Trees: Definition, Executability, and Applications. In 2019 IEEE International Conference on Systems, Man and Cybernetics (SMC), 1899-1906. https://doi.org/10.1109/SMC.2019.8914358

[^abtm]: Safronov, E., Vilzmann, M., Tsetserukou, D., & Kondak, K. (2019). Asynchronous Behavior Trees with Memory aimed at Aerial Vehicles with Redundancy in Flight Controller. In 2019 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 3113-3118. https://doi.org/10.1109/IROS40897.2019.8967928

[^execctx]: Colledanchise, M., Cicala, G., Domenichelli, D. E., Natale, L., & Tacchella, A. (2021). Formalizing the Execution Context of Behavior Trees for Runtime Verification of Deliberative Policies. In 2021 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 9841-9848. https://doi.org/10.1109/IROS51168.2021.9636129

[^jeong]: Jeong, S., Ga, T., Jeong, I., & Choi, J. (2022). Behavior Tree-Based Task Planning for Multiple Mobile Robots using a Data Distribution Service. In 2022 IEEE/ASME International Conference on Advanced Intelligent Mechatronics (AIM). https://doi.org/10.1109/AIM52237.2022.9863364

[^biggar1]: Biggar, O., & Zamani, M. (2020). A Framework for Formal Verification of Behavior Trees with Linear Temporal Logic. IEEE Robotics and Automation Letters, 5(2), 2341-2348. https://doi.org/10.1109/LRA.2020.2970634

[^biggar2]: Biggar, O., Zamani, M., & Shames, I. (2022). On Modularity in Reactive Control Architectures, with an Application to Formal Verification. ACM Transactions on Cyber-Physical Systems, 6(2), 1-36. https://doi.org/10.1145/3511606

[^biggar3]: Biggar, O., Zamani, M., & Shames, I. (2021). An Expressiveness Hierarchy of Behavior Trees and Related Architectures [Preprint]. arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2104.07919

[^colvin]: Colvin, R. J., & Hayes, I. J. (2011). A semantics for Behavior Trees using CSP with specification commands. Science of Computer Programming, 76(10), 891-914. https://doi.org/10.1016/j.scico.2010.11.007

[^ghzouli-tse]: Ghzouli, R., Berger, T., Johnsen, E. B., Wąsowski, A., & Dragule, S. (2023). Behavior Trees and State Machines in Robotics Applications. IEEE Transactions on Software Engineering, 49(9), 4243-4267. https://doi.org/10.1109/TSE.2023.3269081

[^ghzouli-sle]: Ghzouli, R., Berger, T., Johnsen, E. B., Dragule, S., & Wąsowski, A. (2020). Behavior Trees in Action: A Study of Robotics Applications. In Proceedings of the 13th ACM SIGPLAN International Conference on Software Language Engineering (SLE), 196-209. https://doi.org/10.1145/3426425.3426942

[^tbt]: Schirmer, S., Singh, J., Jensen, E., Dauer, J., Finkbeiner, B., & Sankaranarayanan, S. (2024). Temporal Behavior Trees: Robustness and Segmentation. In Proceedings of the 27th ACM International Conference on Hybrid Systems: Computation and Control (HSCC). https://doi.org/10.1145/3641513.3650180

[^tbt2]: Schirmer, S., Finkbeiner, B., & Sankaranarayanan, S. (2026). Trace Repair for Temporal Behavior Trees. In Tools and Algorithms for the Construction and Analysis of Systems (TACAS), 660-679. https://doi.org/10.1007/978-3-032-22752-2_34

[^behaverify]: Serbinowska, S. S., Wooding, B., Manzanas Lopez, D., Nam, L., Tumlin, A. M., Potteiger, N. K., Zhang, H., & Johnson, T. T. (2026). BehaVerify: A Formal Verification Tool for Behavior Trees. Electronic Proceedings in Theoretical Computer Science, 457, 91-109. https://doi.org/10.4204/EPTCS.457.7

[^tlt]: Gao, Y., Zhou, C., Abate, A., & Johansson, K. H. (2025). Adaptive Task Planning and Formal Control Synthesis Using Temporal Logic Trees. In Graf et al. (Eds.), Real Time and Such (LNCS Vol. 15230, pp. 64-78). https://doi.org/10.1007/978-3-031-73751-0_7

[^francis]: 本報告於 2026-12-11 針對 2022 至 2026 年的行為樹文獻進行檢索，未發現任何以「行為樹語意變體之系統性比較」為主題的專門綜述論文。檢索關鍵詞包含 variants of behavior trees、unifying behavior tree semantics、behavior tree execution semantics survey 等，檢索入口為 arXiv 機器人學分類。Retrieved 2026-12-11, from https://arxiv.org/list/cs.RO/recent

[^btcpp]: BehaviorTree.CPP. (n.d.). Behavior Trees Library in C++ [Computer software]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP

[^btcpp-star]: GitHub. (2026). BehaviorTree/BehaviorTree.CPP repository metadata [Data set]. Retrieved 2026-12-11, from https://api.github.com/repos/BehaviorTree/BehaviorTree.CPP

[^btcppxml]: BehaviorTree.CPP. (n.d.). The XML schema. Retrieved 2026-12-11, from https://www.behaviortree.dev/docs/learn-the-basics/xml_format

[^btcppxsd]: BehaviorTree.CPP. (n.d.). bt4.xsd and bt4.sch generated schemas [Source code]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/tools/generated/bt4.xsd

[^btcpp-nodes]: BehaviorTree.CPP. (n.d.). Nodes library: SequenceNode and FallbackNode. Retrieved 2026-12-11, from https://www.behaviortree.dev/docs/nodes-library/SequenceNode

[^btcpp-basics]: BehaviorTree.CPP. (n.d.). BT basics. Retrieved 2026-12-11, from https://www.behaviortree.dev/docs/learn-the-basics/BT_basics

[^btcpp-intro]: BehaviorTree.CPP. (n.d.). Introduction. Retrieved 2026-12-11, from https://www.behaviortree.dev/docs/intro

[^btcpp-action]: BehaviorTree.CPP. (n.d.). action_node.h [Source code]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/include/behaviortree_cpp/action_node.h

[^b3js]: behavior3. (n.d.). behavior3js [Computer software]. Retrieved 2026-12-11, from https://github.com/behavior3/behavior3js

[^b3edit]: behavior3. (n.d.). behavior3editor [Computer software]. Retrieved 2026-12-11, from https://github.com/behavior3/behavior3editor

[^b3-star]: GitHub. (2026). behavior3 repository metadata [Data set]. Retrieved 2026-12-11, from https://github.com/behavior3/behavior3js

[^ue]: Epic Games. (n.d.). Behavior Trees in Unreal Engine. Retrieved 2026-12-11, from https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-in-unreal-engine

[^pytrees]: splintered-reality. (n.d.). py_trees: Behaviour trees for Python [Computer software]. Retrieved 2026-12-11, from https://py-trees.readthedocs.io/en/devel/introduction.html

[^btml]: Ferrer, J. (n.d.). Behaviour Tree Markup Language (BTML). Retrieved 2026-12-11, from https://github.com/JuanFerrer/behavior-trees/blob/master/BTML/README.md

[^bhtsl]: BhTSL: Behavior Trees Specification and Processing. (2020). In OASIcs, Vol. 87 (SLATE 2020). https://doi.org/10.4230/OASIcs.SLATE.2020.4

[^nav2]: Open Navigation. (n.d.). nav2_bt_navigator [Computer software]. Retrieved 2026-12-11, from https://github.com/ros-navigation/navigation2/tree/main/nav2_bt_navigator
