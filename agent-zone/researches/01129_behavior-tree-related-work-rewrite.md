# 行為樹（Behavior Trees, BTs）研究脈絡與文獻地圖：以 Marzinotto 等人（2014）Related Work 掃描的領域為題

**報告日期：** 2027-01-01  
**主題：** 行為樹從遊戲 AI 起源、經機器人形式化，到 2026 年的規劃、學習、驗證、安全與多代理研究；並說明如何以這張地圖重述 Marzinotto 等人（2014）的 Related Work

---

## 摘要

行為樹（Behavior Trees, BTs）是一種以樹狀階層組織「任務切換邏輯」的計畫表示與執行框架。它約在 2000 年代中期於遊戲產業成形，最早公開紀錄為 Isla（2005）的〈Handling Complexity in the Halo 2 AI〉，其核心是以優先順序列表（prioritized list）取代傳統有限狀態機（FSM）的狀態轉移邏輯[^isla]。2012 年 Ögren 首度將 BT 引入機器人控制領域，主張 BT 較 FSM 更具模組性[^ogren2012]；2014 年 Marzinotto、Colledanchise、Smith 與 Ögren 的〈Towards a Unified Behavior Trees Framework for Robot Control〉則完成了 BT 與受控混合動力系統（Controlled Hybrid Dynamical Systems, CHDS）的等價性分析，並以十一項準則比較當時 13 篇 BT 文獻，指出領域在「非阻塞動作」「模組性」「無限執行」「多父節點」四項上高度分歧[^unified]。該文是後續「統一行為樹框架」的核心基石[^citationcounts]。

本報告不逐句改寫原論文的 Related Work，而是把該節所掃描的議題當成一個研究主題來綜述：先交代 BT 的歷史與問題意識（第 1、2 節），再重建 2014 年比較框架的準則與其判讀（第 3 節），接著整理形式化路線與 2014 年後的五條研究線（第 4、5 節），最後盤點開放挑戰並給出重述該 Related Work 的建議結構（第 6、7 節）。

---

## 1. 問題定位：BT 為何需要「統一框架」

### 1.1 BT 的基本構想

BT 是一棵由 Root 發起、週期性以 tick 驅動的樹。內部節點包含 Selector、Sequence、Parallel、Decorator 等控制流節點，葉節點為 Action 與 Condition；動作回傳 Success、Failure 或 Running，條件只回傳 Success 或 Failure[^unified][^book]。與 FSM 最關鍵的差異在於：**狀態轉移邏輯不再散落於各個狀態內部，而是集中在樹的階層結構中**，這讓使用者能以「子樹嵌入子樹」的方式組合行為，而不必逐一改動狀態轉接[^iovino]。

### 1.2 統一行為樹為什麼重要

2014 年的原文明確指出，現有 BT 文獻「缺乏機器人與控制應用所需的數學嚴謹度與一致性」：各篇論文在節點語意、子樹是否可重用、是否容許多父節點、是否支援執行期改樹等基本問題上互不相容，因此需要一個「更精確且更簡潔（accurate and compact）」的描述框架[^unified]。這不只是學術潔癖的問題：沒有統一語意，就無法比較不同 BT 系統、無法證明等價性，也無法在 ROS 這類工程平台上正確排程非同步動作。

---

## 2. 歷史脈絡：從遊戲 AI 到機器人控制

### 2.1 遊戲產業的起源（2005－2008）

BT 的原型出自 Bungie 的《Halo 2》AI。Isla（2005）將其架構描述為「行為 DAG」：以優先順序列表決定「往下找第一個可執行的行為」，並加入行為脈衝（impulse）、行為標籤（tagging）與刺激行為（stimulus）等動態機制[^isla]。值得注意的是，Isla 自己將它視為階層有限狀態機（HFSM）的一種變體，而非全新的形式體系——這也解釋了為什麼後續比較研究總是把 BT 與 HFSM 放在同一軸上討論[^isla][^book]。

### 2.2 進入機器人（2012－2014）

Ögren（2012）在 AIAA Guidance, Navigation, and Control Conference 發表第一個以 BT 為主題的機器人控制論文，論證 BT 能提升無人機控制系統的模組性[^ogren2012]。接著 KTH（瑞典皇家理工學院）團隊在 2014 年密集產出：Marzinotto 等人（2014）建立統一的 BT 框架與 CHDS 等價性[^unified]；Colledanchise、Marzinotto 與 Ögren（2014）建立隨機行為樹（Stochastic BTs）的效能分析[^stochastic]。2017 年 Colledanchise 與 Ögren 在 IEEE Transactions on Robotics 上證明 BT 如何模組化混合控制系統，並推廣 sequential behavior compositions、subsumption architecture 與 decision trees[^tro2017]；2019 年他們把整套理論整理為專書 *Behavior Trees in Robotics and AI: An Introduction*[^book]。

### 2.3 起源脈絡中容易被忽略的兩件事

第一，BT 與古典機器人架構有近親關係：Brooks（1986）的子吸收架構（subsumption architecture）以「高優先權層覆蓋低優先權層」運作，與 BT 的 Fallback 邏輯同源，且 Colledanchise 與 Ögren（2017）已證明 BT 可推廣它[^brooks][^tro2017]；Nilsson（1994）的 teleo-reactive 程式同樣是先條件後動作的優先規則序列，也被證明是 BT 的特例[^nilsson][^tro2017]。第二，BT 與 SOAR 這類古典認知架構並無直接承接關係，文獻上更常以 HFSM、行為基底（behavior-based）系統作為對照[^book]。

---

## 3. 2014 年的比較基準：十一項準則

Marzinotto 等人（2014）以 11 項準則比較 13 篇 BT 出版物，準則可歸納為四群（表 1）。原表 II 的逐格判讀今日已無法完全復現，但其結論清楚：多數研究屬遊戲導向；在真正影響機器人控制的前述四項上分歧最大；且當時沒有任何一篇同時涵蓋 Table I 的所有面向（除了作者刻意留給 Top Layer 的 planning integration）。

**表 1：Marzinotto 等人（2014）比較準則的分群重整**

| 群組 | 原編號 | 準則 | 判讀重點 |
|---|---|---|---|
| 形式化與執行語意 | §2 | 非阻塞動作（non-blocking actions） | 動作是否會阻塞 tick 流程 |
| 形式化與執行語意 | §3 | 模組性（modularity） | 子樹能否嵌入他樹而維持行為正確 |
| 形式化與執行語意 | §10 | 無限執行（infinite execution） | BT 是否預期永久運行 |
| 形式化與執行語意 | §11 | 單一父節點（multiple parents） | 嚴格樹 vs. 允許節點多父 |
| 規劃與架構 | §1 | 規劃整合（planning integration） | 是否具自動生成與維護 BT 的機制（Top Layer） |
| 規劃與架構 | §4 | 動態樹（dynamic tree） | 是否可於執行期修改 |
| 實體與代理 | §5 | 虛擬世界（virtual world） | 是否在模擬環境實現 |
| 實體與代理 | §6 | 真實世界（real world） | 是否在實體機器人上實現 |
| 實體與代理 | §7 | 多代理（multi-agent） | 單一結構是否同時控制多個代理 |
| 工程可複用 | §8 | 全域變數（global variables） | 是否依賴共享 blackboard |
| 工程可複用 | §9 | BT 函式庫（BT library） | 是否提供可查詢的行為資料庫 |

*依 Marzinotto 等人（2014）Table I 重述與分群[^unified]。*

**表 2：依原 Table II 整理的關鍵分歧（判讀摘要）**

| 準則 | 2014 年的分歧程度 | 2014 年後發展 |
|---|---|---|
| §11 單一父節點 | 極高（僅 1/13 支持多父） | 主流實作仍採嚴格樹；子樹重用改由「Action 層」而非「控制流層」處理[^unified] |
| §10 無限執行 | 高（7/13 支持） | 「有結局任務」與「永久監控」兩種用法並存，成為設計取捨而非缺陷 |
| §2 非阻塞動作 | 高（7/13 支持） | 已成為現代 BT 函式庫的預設設計[^btcpp][^pytrees] |
| §1 規劃整合 | 低（僅 3/13 支持） | 2024 年後以 LLM 與規劃器自動生成 BT 的研究陸續出現[^lio][^btgenbot][^hbtp] |

*判讀依 Marzinotto 等人（2014）Table II[^unified]；後續發展見各註腳。*

---

## 4. 形式化路線：等價性、推廣關係與程序語意

### 4.1 BT ↔ CHDS 的雙向等價

Marzinotto 等人（2014）的核心貢獻之一，是定義連續時間 BT（無限 tick 頻率、零傳播時間、零執行時間），並證明在特定 jump policy（sequential prioritized jump policy）下，任一 CHDS 都可轉換為等價的 BT；反向則受限於 CHDS 無法表達「執行期重接邊」、「同時執行多個離散狀態」與部分 Decorator 行為，因此僅含 Root、Selector、Sequence、Action、Condition 的 BT 才有等價 CHDS[^unified]。這個結果讓 BT 不再只是「遊戲 AI 的啟發式」，而是有明確表達能力邊界（包含哪些節點就會超出 CHDS 表達範圍）的框架。

### 4.2 推廣既有架構

Colledanchise 與 Ögren（2017）進一步以狀態空間形式化 BT，證明 BT 可推廣子吸收架構、teleo-reactive 程式、決策樹與順序行為合成，並提供有限時間穩定（FTS）與安全性的判準[^tro2017]。這補上了 2014 年原文只能「論證」而未能「證明」的部分。

### 4.3 程序語意路線

與 CHDS 等價路線並行的，是以程序演算刻畫 BT 語意的嘗試：Colvin 與 Hayes（2011）以 CSP 加上 specification commands 給出 BT 的形式語意[^colvin]。相較之下，CHDS 等價著重「控制系統意義上的表達能力」，CSP 路線著重「並發行為與規格的可驗證性」，兩者互補[^unified][^colvin]。

---

## 5. 2014 年後的五條研究線

### 5.1 規劃與自動生成

2014 年的比較把「§1 planning integration」列為唯一未被任何系統全數滿足的準則，原文也明言 Top Layer（自動生成與更新計畫）不在其貢獻內[^unified]。此後兩條技術路線補上這塊：**符號規劃路線**以 BT 擴展（BT expansion）把 STRIPS 式規劃轉為 BT，並追求 soundness 與 completeness；**語言模型路線**則以 LLM 直接生成 BT。代表工作包括 Izzo、Bardaro 與 Matteucci（IROS 2024）的 BTGenBot（以 7B 等級的輕量 LLM 微調後生成 BT）[^btgenbot]、Ao 等人（ICRA 2025）的 LLM-as-BT-Planner[^lio]，以及 Cai 等人（2024）的 HBTP（以 LLM 產生啟發式路徑來引導 BT 規劃展開）[^hbtp]。整體趨勢是把 LLM 當成「猜測與排序」的來源，再以符號規劃器保證正確性。

### 5.2 學習與強化學習

學習路線有兩種典型作法。第一種是**把 RL 放進葉節點**：Pereira 與 Engel（2015）以選項（options）框架把學習型 Action 節點嵌入 BT[^pereira]；Kartašev 與 Ögren（2024, RA-L）則在動作切換邊界以價值函數估計改善學習控制器的效能[^kartasev]。第二種是**學習 BT 結構本身**：以基因規劃或文法演化搜尋控制流節點的排列與組合（延伸自 2014 年以前的演化 BT 研究）[^iovino]。Iovino 等人（2022）的綜述把「學習與 BT 的結合」列為主要開放挑戰，指出如何在保有 BT 模組性與可解釋性的前提下導入學習仍未有共識[^iovino]。

### 5.3 驗證、模型檢查與安全

安全路線以控制屏障函數（Control Barrier Functions, CBFs）與 BT 的組合為代表：Özkahraman 與 Ögren（CDC 2020）展示如何以 CBF 保證同時性的安全約束（避碰、連線維持），再由 BT 負責序列任務合成[^cbf]。驗證路線則把 BT 語意翻譯為可模型檢查的形式：Ingrand（2025）把 BT 編碼為 Fiacre/TTS 以進行 LTL/CTL 模型檢查[^ingrand]；Serbinowska 等人（FMAS 2024）形式化「有狀態的 BT」並以 nuXmv 檢查時序邏輯規格[^serbinowska]。這條線回應了 2014 年原文只能給出等價性而未能給出可自動驗證流程的缺口。

### 5.4 多代理與合作

2014 年原文以 Decorator~ 擴充處理多代理同步：各代理的同步 Decorator 廣播自身識別，待可用代理數達 n_req 才解除屏障、執行子樹[^unified]。此後多代理 BT 沿著（a）併發與同步語意的形式化、（b）以拍賣機制分配任務再以 BT 演化執行策略兩條路走，例如 Wen 等人（2024）以兩層架構結合拍賣式任務分配與文法演化生成的執行 BT[^wen]。Iovino 等人（2022）亦將多代理 BTs 置於「基礎理論」一節獨立討論[^iovino]。

### 5.5 工具鏈與產業採用

工程生態方面，BehaviorTree.CPP 以 4.4k GitHub 星數成為事實標準，提供 XML 定義、非同步動作、blackboard 類型化資料流與 plugin 機制[^btcpp]；py_trees 提供 Python 對應實作（約 660 星）[^pytrees]；Nav2（ROS 2 導航堆疊，約 5.3k 星）以 BT 作為其任務執行範式，整個導航行為流程由 XML 樹定義、無需重新編譯即可更換[^nav2]。視覺化編輯器 Groot 已停止維護（897 星），由 Groot2 接替[^groot]。這些數字一方面印證了 2014 年「BT 會成為 middle layer 主流表示法」的預期，另一方面也顯示工程實作與 2014 年形式化之間存在落差（例如多數實作並未區分 Action/Condition 子集之語意，也不強制 CHDS 等價所需條件）[^unified][^btcpp]。

---

## 6. 開放挑戰

| 挑戰 | 內容 | 相關文獻 |
|---|---|---|
| 可解釋性（Explainability） | BT 對人可讀，但缺乏形式化的解釋生成方法 | Iovino 等人（2022）[^iovino] |
| 安全性保證（Safe AI） | 如何以形式工具保證 BT 控制器不違反安全約束 | Özkahraman & Ögren（2020）[^cbf]；Ingrand（2025）[^ingrand] |
| 人機互動（HRI） | BT 作為人與機器人之間的任務溝通媒介 | Iovino 等人（2022）[^iovino] |
| 學習與 BT 的整合 | 維持模組性與可驗證性的混合學習架構 | Kartašev & Ögren（2024）[^kartasev]；Iovino 等人（2022）[^iovino] |
| 自動生成與規劃 | LLM 生成的 BT 如何保證正確、可驗證 | BTGenBot[^btgenbot]；HBTP[^hbtp] |
| 工程實務落差 | 文獻中的形式語意與 ROS 生態實作不一致 | Ghzouli 等人（2026）實務研究[^ghzouli] |

---

## 7. 若要重述原 Related Work：建議的結構

若目標是把 Marzinotto 等人（2014）的 Section II 放進現代論文，建議以本報告的架構替代原本的單一比較表，順序如下：

1. **歷史段**：BT 起源於遊戲 AI（Isla 2005），2012 年進入機器人（Ögren 2012），2014 年起被形式化（Marzinotto 等人 2014；Colledanchise 等人 2014），2017 年獲推廣證明（Colledanchise & Ögren 2017）。
2. **比較段**：保留十一準則，但依「形式化與執行語意／規劃與架構／實體與代理／工程可複用」四群組織；逐格數值不重製，只保留分歧結論（表 2）。
3. **形式化定位段**：說明 BT 與 CHDS、CSP 語意、subsumption、teleo-reactive 的關係。
4. **後續發展段**：以五條研究線（規劃／學習／驗證安全／多代理／工具鏈）補上 2014 年後的脈絡。
5. **開放挑戰段**：以 Iovino 等人（2022）列出的四項挑戰作為論文貢獻的落點。

如此一來，Related Work 不再只是「整理過去十三篇」，而是「以歷史為證、以準則為尺、以當代研究線為座標」的論證架構。

---

## 8. 探討：來源批判與限制

1. **原 Table II 無從驗證**：該表是作者們 2014 年的主觀判讀，缺乏明示的判準；故本報告只引用其分歧結論，不重製 13 × 11 數值矩陣，並在表 2 中以「判讀摘要」呈現。
2. **原論文的 Bibliography 未逐一補齊**：其 Table II 引用的 [1]－[13] 多為 2014 年前的會議論文與技術報告，部分無 DOI 或線上版本已失效；本報告只採用能查得永久連結或 DOI 的來源，其餘不以臆測補足[^unified]。
3. **2026 年的實務研究仍待同儕審查確認**：Ghzouli 等人（2026）的產業實務訪談研究為最新動態，引用時應保留其預印本身分（見註腳）[^ghzouli]。

---

## 9. 參考文獻

[^unified]: Marzinotto, A., Colledanchise, M., Smith, C., & Ögren, P. (2014). Towards a unified behavior trees framework for robot control. In *2014 IEEE International Conference on Robotics and Automation (ICRA)* (pp. 5420–5427). IEEE. https://doi.org/10.1109/ICRA.2014.6907656

[^isla]: Isla, D. (2005-03-11). *Handling complexity in the Halo 2 AI* [Conference presentation]. Game Developers Conference 2005. https://web.archive.org/web/20120511035851/http://www.gamasutra.com/view/feature/130663/gdc_2005_proceeding_handling_.php

[^ogren2012]: Ögren, P. (2012). Increasing modularity of UAV control systems using computer game behavior trees. In *AIAA Guidance, Navigation, and Control Conference*. American Institute of Aeronautics and Astronautics. https://www.csc.kth.se/~petter/Publications/ogren2012bt.pdf

[^stochastic]: Colledanchise, M., Marzinotto, A., & Ögren, P. (2014). Performance analysis of stochastic behavior trees. In *2014 IEEE International Conference on Robotics and Automation (ICRA)* (pp. 3265–3272). IEEE. https://doi.org/10.1109/ICRA.2014.6907328

[^tro2017]: Colledanchise, M., & Ögren, P. (2017). How behavior trees modularize hybrid control systems and generalize sequential behavior compositions, the subsumption architecture, and decision trees. *IEEE Transactions on Robotics*, *33*(2), 372–389. https://doi.org/10.1109/TRO.2016.2633567

[^book]: Colledanchise, M., & Ögren, P. (2019). *Behavior trees in robotics and AI: An introduction*. CRC Press. https://doi.org/10.1201/9780429489105

[^iovino]: Iovino, M., Scukins, E., Styrud, J., Ögren, P., & Smith, C. (2022). A survey of Behavior Trees in robotics and AI. *Robotics and Autonomous Systems*, *154*, Article 104096. https://doi.org/10.1016/j.robot.2022.104096

[^brooks]: Brooks, R. (1986). A robust layered control system for a mobile robot. *IEEE Journal on Robotics and Automation*, *2*(1), 14–23. https://doi.org/10.1109/JRA.1986.1087032

[^nilsson]: Nilsson, N. J. (1994). Teleo-reactive programs for agent control. *Journal of Artificial Intelligence Research*, *1*, 139–158. https://doi.org/10.1613/jair.30

[^colvin]: Colvin, R. J., & Hayes, I. J. (2011). A semantics for Behavior Trees using CSP with specification commands. *Science of Computer Programming*, *76*(10), 891–914. https://doi.org/10.1016/j.scico.2010.11.007

[^citationcounts]: OpenAlex. (n.d.). *Towards a unified behavior trees framework for robot control* (Work W2171246729). Retrieved 2027-01-01, from https://api.openalex.org/works/doi:10.1109/ICRA.2014.6907656

[^cbf]: Özkahraman, Ö., & Ögren, P. (2020). Combining control barrier functions and behavior trees for multi-agent underwater coverage missions. In *2020 59th IEEE Conference on Decision and Control (CDC)* (pp. 5275–5282). IEEE. https://doi.org/10.1109/CDC42340.2020.9304151

[^ingrand]: Ingrand, F. (2025). *A formal implementation of behavior trees to act in robotics* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2502.11904

[^serbinowska]: Serbinowska, S. S., Robinette, P., Karsai, G., & Johnson, T. T. (2024). Formalizing stateful behavior trees. In *Proceedings of the 6th International Workshop on Formal Methods for Autonomous Systems (FMAS 2024)* (EPTCS 411, pp. 201–218). https://doi.org/10.4204/EPTCS.411.14

[^pereira]: Pereira, R. de P., & Engel, P. M. (2015). *A framework for constrained and adaptive behavior-based agents* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.1506.02312

[^kartasev]: Kartašev, M., & Ögren, P. (2024). Improving the performance of learned controllers in behavior trees using value function estimates at switching boundaries. *IEEE Robotics and Automation Letters*, *9*(5), 4647–4654. https://doi.org/10.1109/LRA.2024.3382477

[^btgenbot]: Izzo, R. A., Bardaro, G., & Matteucci, M. (2024). BTGenBot: Behavior tree generation for robotic tasks with lightweight LLMs. In *2024 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*. IEEE. https://doi.org/10.1109/IROS58592.2024.10802304

[^lio]: Ao, J., Wu, F., Wu, Y., Swikir, A., & Haddadin, S. (2025). *LLM-as-BT-Planner: Leveraging LLMs for behavior tree generation in robot task planning* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2409.10444

[^hbtp]: Cai, Y., Chen, X., Mao, Y., Li, M., Yang, S., Yang, W., & Wang, J. (2024). *HBTP: Heuristic behavior tree planning with large language model reasoning* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2406.00965

[^wen]: Wen, S., Wu, W., Li, N., Wang, J., Yang, S., Ben, C., & Yang, W. (2024). Auction-based behavior tree evolution for heterogeneous multi-agent systems. *Applied Sciences*, *14*(17), Article 7896. https://doi.org/10.3390/app14177896

[^btcpp]: BehaviorTree. (n.d.). *BehaviorTree.CPP* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/BehaviorTree/BehaviorTree.CPP

[^pytrees]: Stonier, D., & Castro, S. (n.d.). *py_trees* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/splintered-reality/py_trees

[^nav2]: ROS Navigation. (n.d.). *navigation2* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/ros-navigation/navigation2

[^groot]: BehaviorTree. (n.d.). *Groot2* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/BehaviorTree/Groot2

[^ghzouli]: Ghzouli, R., et al. (2026). *Behavior trees for robotic systems: An empirical study on practices and experiences* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2609.22404
