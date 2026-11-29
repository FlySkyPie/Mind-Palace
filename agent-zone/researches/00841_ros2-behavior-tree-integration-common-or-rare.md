# ROS 2 與行為樹 (Behavior Tree) 整合：常見還是罕見？

## 摘要

**結論先講：在「任務層級編排 (task orchestration)」這個範疇，ROS 2 與行為樹的整合是主流、常見的做法，甚至可說是事實標準 (de facto standard)；但行為樹並不是 ROS 2 核心 (core) 的一部分，而是由第三方生態系提供。**

換句話說，這個問題的答案取決於你如何界定「整合」：

| 界定方式 | 答案 | 理由 |
|---|---|---|
| 行為樹是否為 ROS 2 核心／中介層的原生功能？ | **罕見／不存在** | ROS 2 核心與官方文件完全沒有行為樹設計[^ros2design][^ros2docs] |
| 行為樹是否為 ROS 2 生態系主流任務編排機制？ | **非常常見** | Nav2 預設即用行為樹[^nav2bt]，生態系有多個成熟函式庫[^btcpp][^pytrees] |
| 行為樹是否為 ROS 2 專案中的通用萬用解法？ | **不是，視層級而定** | 低階驅動、節點生命週期仍以 FSM／lifecycle 為主[^ros2design] |

---

## 1. 問題的界定：先分清「核心」與「生態系」

要回答「常不常見」，必須先區分兩個層次。

### 1.1 ROS 2 核心不含行為樹

ROS 2 核心指的是由 `ros2` 組織維護的套件，例如客戶端函式庫 `rclcpp`、`rclpy`、中介層 `rmw` 等。經查核：

- ROS 2 的設計文件庫 `ros2/design` 的 `articles/` 目錄中，**沒有任何一篇與行為樹相關的設計文章**。該目錄收錄的是 `actions.md`、`node_lifecycle.md`、`qos.md`、`serialization.md` 等主題，唯獨沒有行為樹[^ros2design]。
- 官方 ROS 2 文件的主題涵蓋節點、主題、服務、動作 (actions)、參數、中介層、執行器 (executors) 等概念，**並未將行為樹列為核心概念**。

因此，若問題的意思是「行為樹是否是 ROS 2 標準中介層的一部分」，答案是**否**。行為樹是建構在 ROS 2 之上的應用層框架，而非 ROS 2 本身。

### 1.2 行為樹由第三方生態系提供

行為樹在 ROS 2 上的實作，主要由兩個第三方函式庫承擔：

- **BehaviorTree.CPP**：C++17 的行為樹函式庫，作者為 Davide Faconti 與 Michele Colledanchise，採 MIT 授權。其官網自稱是「ROS 2 生態系中最廣泛使用的機器人決策 (deliberation) 函式庫」[^btcpp]。
- **py_trees**：Python 實作的行為樹函式庫，主打快速開發中型決策引擎[^pytrees]。

其中 BehaviorTree.CPP 以 `behaviortree_cpp` 套件形式發布於 ROS 套件索引 (ROS Index)，目前已針對 Humble、Jazzy、Kilted、Rolling 等發行版釋出 4.x 版本[^rosindex]。

---

## 2. Nav2：行為樹是預設的任務編排機制

ROS 2 生態系中最大、最具代表性的行為樹使用者，是官方導航堆疊 **Nav2 (Navigation2)**。這是「常見」最強的證據。

Nav2 的 `nav2_bt_navigator` 套件以行為樹實作 `NavigateToPose` 與 `NavigateThroughPoses` 兩個任務介面，並且**明確採用 BehaviorTree.CPP V4** 作為行為樹函式庫[^nav2bt]：

> "For this project, we use BehaviorTree CPP V4 as the behavior tree library. We create node plugins which can be constructed into a tree, inside the BT Navigator."[^nav2bt]

其運作架構如下：

```mermaid
flowchart TD
    A["ROS 2 呼叫端<br/>發送 NavigateToPose goal"] --> B["nav2_bt_navigator<br/>(動作伺服器)"]
    B --> C["載入 XML 行為樹描述<br/>default_nav_to_pose_bt_xml"]
    C --> D["BehaviorTreeEngine<br/>(BehaviorTree.CPP V4)"]
    D --> E["行為樹節點 (BT 葉節點)"]
    E --> F["Planner Server"]
    E --> G["Controller Server"]
    E --> H["Behavior Server<br/>(Spin / Backup 等復原行為)"]
    E --> I["Smoother / Route Server"]
    D --> J["Groot2 即時視覺化監控"]
```

行為樹節點本身是外掛 (plugin)，每個節點透過 ROS 2 動作／服務呼叫對應的獨立伺服器。Nav2 提供一個 C++ 樣板類別 `BtActionNode`，讓開發者能輕易地把任意 ROS 2 動作包裝成行為樹節點，並以 XML 定義行為樹（`BTCPP_format="4"`）[^nav2bt]。

### 2.1 Nav2 為何選擇行為樹？

Nav2 官方文件說明了選擇行為樹的理由[^nav2bt]：

1. **可擴充性與可理解性**：相較於「可能有數十個狀態與數百個轉移」的有限狀態機 (FSM)，行為樹可重複使用基本原語 (primitives)。
2. **形式驗證性**：行為樹提供的形式結構可被驗證與證明正確性，且將應用邏輯集中於樹、任務伺服器彼此獨立，有利於形式分析。
3. **產業普及度與使用者需求**：文件直言「Behavior Trees were selected due to popularity across the robotics and related industries and by largely user demand.」
4. **子樹可組合性**：BehaviorTree.CPP V4 載入子樹 (subtree) 的能力，讓 Nav2 的行為樹可以嵌入更高階的行為樹中（例如足球機器人把 Nav2 的行為樹當成「走向球」節點）。

### 2.2 替代方案：FSM 與 HFSM

Nav2 文件同時承認存在其他設計方式，主要是**階層式有限狀態機 (Hierarchical FSM, HFSM)**，並表示理論上未來可提供 `nav2_hfsm_navigator` 套件——但目前並不存在，行為樹仍是唯一實作[^nav2bt]。

---

## 3. 生態系採用的廣度

除 Nav2 之外，多個重要 ROS 2 子系統與函式庫都採用行為樹：

| 專案 | 角色 | 行為樹使用情形 | 來源 |
|---|---|---|---|
| **Nav2** | 官方導航堆疊 | 核心任務編排機制 | [^nav2bt] |
| **PlanSys2** | ROS 2 規劃系統 (PDDL) | 以行為樹實作 PDDL 動作執行 | [^plansys2] |
| **Aerostack2 (as2_behavior_tree)** | 無人機框架 | 以行為樹編排任務 | [^rosindex] |
| **husarion_ugv_manager** | 商用 UGV 平台 | 以行為樹管理任務 | [^rosindex] |
| **BehaviorTree.ROS2** | ROS 2 整合包 | 提供動作／服務／主題的包裝器 | [^btros2] |
| **MoveIt Pro** | 商用機械手臂平台 | 以行為樹為任務程式設計範式 | [^moveitpro] |

### 3.1 GitHub 熱度指標

依專案規則，以下列出 GitHub 星數作為社群關注度的參考：

| 專案 | 星數 | 說明 |
|---|---|---|
| `BehaviorTree/BehaviorTree.CPP` | 約 4.3k | C++ 行為樹函式庫，ROS 2 生態系事實標準[^btcpp] |
| `ros-navigation/navigation2` | 約 5.1k | 官方 ROS 2 導航堆疊（內含行為樹）[^nav2gh] |
| `splintered-reality/py_trees` | 約 655 | Python 行為樹實作[^pytrees] |
| `BehaviorTree/BehaviorTree.ROS2` | 約 349 | BehaviorTree.CPP 的 ROS 2 包裝器[^btros2] |

星數顯示，行為樹相關專案在 ROS 2 生態系中具有相當高的關注度，並非冷門小眾工具。

---

## 4. 實證研究數據

若需要「有多少人真的在用」的量化證據，目前最完整的來源是一篇針對機器人行為樹實務的實證研究（Ghzouli 等，2026）。該研究以 34 位有效受訪的機器人實務工作者為樣本（67.6% 來自產業界，29.4% 來自學術界），調查行為樹的使用現況[^ghzouli]。

關鍵數據如下：

| 行為樹函式庫 | 使用比例 | 最有經驗的比例 |
|---|---|---|
| **BehaviorTree.CPP** | **79.4%** | **67.8%** |
| **py_trees** | **47.1%** | 29.4% |
| 自行開發工具 | 14.7% | — |
| SkiROS2 | 11.8% | — |
| ros_bt_py | 2.9% | — |

該研究其他值得注意的發現[^ghzouli]：

- **79% 的受訪者同意行為樹提升了對決策邏輯的理解**，是該研究中同意度最高的陳述；57% 表示行為樹改善了團隊溝通，0% 表示變差。
- **架構模式**：最常見的是「整個行為樹執行封裝在單一 ROS 節點內」(54.8%)，以及「每個行為樹動作節點對應一個獨立 ROS 節點」(74%)；選擇原因前三名為易用性、所用工具（ROS 版本、Nav2、PlanSys2）、關注點分離與模組化。
- **痛點**：**61% 的受訪者認為行為樹函式庫關於 ROS 整合的文件不完整**，是同意度第二高的陳述；其他挑戰包括除錯困難、跨語言整合、模型粒度拿捏，以及**行為樹的可擴充性評價分歧**（僅 48% 同意行為樹能隨專案複雜度有效擴充，19% 不同意）。
- 該研究聚焦於 ROS 系統，其中行動研究部分使用 ROS 2。

> **方法論提醒**：此研究的樣本數僅 34 人，且受訪者本身即為行為樹使用者（研究聚焦於已採用者），因此 79.4% 這類比例反映的是「行為樹使用者群體內的偏好」，而非「全體 ROS 2 開發者的採用率」。此為本研究的主要限制[^ghzouli]。

---

## 5. 工業與商用案例

行為樹並非僅止於學術或開源專案。商用平台 **MoveIt Pro**（PickNik，現隸屬 Qualcomm）即以行為樹作為其任務程式設計的核心範式，提供超過 600 個預建行為 (Behaviors)[^moveitpro]。其公開的客戶案例包括：

- **NASA 詹森太空中心 (JSC)**：用於 Artemis 計畫的自主月球貨物搬運展示，以行為樹執行艙門操作、工作檯操作與貨物轉移袋處理[^pickniknasa]。
- **CleanBotix "Rosie"**：食品加工廠自主清潔機器人，採用行為樹為基礎的任務系統來錄製與重播清潔軌跡[^picknikclean]。
- **Hivebotics "Abluo"**：工業浴室清潔移動操作機器人（部署於亞洲與歐洲機場），使用行為樹；官方稱節省約 10 個月開發時間[^picknikhive]。
- **Rapid Robotics "3Pro"**：雙臂工業人形機器人，以行為樹組織數百個 AI 技能，執行取放、堆棧與包裝等任務[^picknikrapid]。

此外，任何使用 Nav2 的商用自主移動機器人 (AMR/AGV)，實際上都在使用行為樹進行任務編排。

### 5.1 重要區分：MoveIt Pro vs. MoveIt2

需要特別澄清一個常見誤解。BehaviorTree.CPP 官網把 "MoveIt" 列為使用者，但實際上：

- **MoveIt Pro**（PickNik／Qualcomm 的商用產品）**確實以行為樹為核心**，其文件有專門的 "Concepts > Behavior Trees" 頁面，桌面應用提供行為樹編輯器與除錯器[^moveitpro][^picknikdocs]。
- **MoveIt2（開源版）本身的程式碼與文件中沒有任何行為樹**：整個 `moveit/moveit2` 儲存庫搜尋 "behaviortree" 為零筆結果，`moveit_ros/` 下沒有行為樹套件，其概念文件也未列出行為樹[^moveit2oss]。

換言之，行為樹在機械手臂領域主要出現在**商用上層框架**，而非開源 MoveIt2 的核心。

---

## 6. 什麼情況下行為樹是「罕見」的？

為避免過度推論，以下情境中行為樹**並不常見**，且通常不是首選：

1. **低階硬體驅動與裝置狀態**：馬達、感測器驅動的初始化／待機／啟動／錯誤等狀態，通常以簡單 FSM 或 `rclcpp_lifecycle` 的生命週期狀態機處理，而非行為樹。
2. **即時控制迴圈 (real-time control loop)**：控制層 (controller) 通常直接實作控制律，不經過行為樹；行為樹負責的是其上層的任務編排。
3. **極簡任務**：若任務只是線性的「動作 A → 動作 B」，引入行為樹與 XML 定義反而增加複雜度。
4. **ROS 2 核心本身**：如前所述，ROS 2 核心與官方文件中完全沒有行為樹。

### 6.1 逐個子系統查核：多數 ROS 2 子系統並不使用行為樹

為避免只挑選「支持結論」的案例，以下逐一查核主要 ROS 2 子系統（皆以程式碼搜尋與套件清單為依據）：

| 子系統 | 是否使用行為樹 | 依據 |
|---|---|---|
| **Nav2** | ✅ 是 | 內含 `nav2_behavior_tree`、`nav2_bt_navigator`，直接依賴 `behaviortree_cpp`[^nav2bt] |
| **MoveIt Pro**（商用） | ✅ 是 | 文件有行為樹概念頁、內建編輯器／除錯器[^picknikdocs] |
| **MoveIt2**（開源） | ❌ 否 | 儲存庫內零行為樹程式碼、零依賴[^moveit2oss] |
| **MoveIt Task Constructor (MTC)** | ❌ 否 | 使用自有的 stage／container 階層式範式[^mtc] |
| **ros2_control** | ❌ 否 | 即時控制框架，架構層級低於行為樹[^ros2control] |
| **Space ROS** | ❌ 否 | 套件清單與 repos 檔中無任何行為樹套件[^spaceros] |

這張表是判斷「常見或罕見」的關鍵：**行為樹在「任務編排」這一層很常見，但在 ROS 2 的其他層級（即時控制、硬體介面、動作規劃核心、太空安全關鍵框架）則幾乎不存在。** 因此不能說行為樹是「ROS 2 的通用機制」。

值得注意的是，Nav2 文件本身也留有退路，明言若社群有意願，未來可提供以 HFSM 實作的導航器套件[^nav2bt]，顯示行為樹的「標準地位」在某種程度上是被需求推動的選擇，而非技術上唯一解。

---

## 7. 綜合結論

回到原始問題：**ROS 2 與行為樹的整合，是常見還是罕見？**

- 就**任務層級編排**而言：**非常常見，已是事實標準**。Nav2 預設使用行為樹，PlanSys2、Aerostack2、MoveIt Pro 等亦採用，且有商用太空、清潔、製造、物流等多領域案例。
- 就**ROS 2 核心與中介層**而言：**完全不存在**。行為樹純屬第三方生態系，官方文件甚至沒有專門頁面。
- 就**開發者採用率**而言：在小規模實證樣本中，行為樹使用者高度集中於 BehaviorTree.CPP (79.4%)，但此數據不宜外推為全體 ROS 2 開發者的採用率。
- 就**其他 ROS 2 子系統**而言：MoveIt2（開源）、MoveIt Task Constructor、ros2_control、Space ROS 皆**不使用**行為樹[^moveit2oss][^mtc][^ros2control][^spaceros]。行為樹集中在「任務編排」單一層級，並非 ROS 2 的通用機制。

因此，最精確的答案是：**「在 ROS 2 的任務編排層是可預期的常見做法；但若期待它是 ROS 2 的原生／萬用功能，則會落空。」**

---

## 8. 批判性來源反思

- **官方文件 vs. 第三方文件**：Nav2 文件與 BehaviorTree.CPP 官網在描述行為樹時帶有推廣性質（例如「產業標準」、「最廣泛使用」等措辭），本報告已盡量以可查證的架構事實（套件依賴、設計文章清單、發布狀態）交叉驗證[^btcpp][^nav2bt][^ros2design]。
- **樣本代表性**：主要量化來源的研究樣本僅 34 人，且為行為樹使用者，存在選擇偏誤，已於第 4 節標註其限制[^ghzouli]。
- **廠商案例的可信度**：第 5 節的工業案例多來自 PickNik 自家行銷頁面，屬於廠商自述，未經第三方獨立驗證，讀者應審慎看待[^moveitpro]。
- **版本時效性**：星數與發布資訊會隨時間變動，本報告所列數值為 2026-11-27 擷取當時的快照。

---

## 參考文獻

[^ros2design]: ROS 2 Design. (n.d.). *Articles*. Retrieved 2026-11-27, from https://github.com/ros2/design/tree/gh-pages/articles

[^ros2docs]: ROS 2 Documentation. (n.d.). *ROS 2 Documentation: Rolling*. Retrieved 2026-11-27, from https://docs.ros.org/en/rolling/

[^nav2bt]: Nav2. (n.d.). *Behavior Trees*. Retrieved 2026-11-27, from https://docs.nav2.org/rolling/getting_started/navigation_concepts/behavior_trees/

[^nav2gh]: ros-navigation. (n.d.). *navigation2: ROS 2 Navigation Framework and System*. Retrieved 2026-11-27, from https://github.com/ros-navigation/navigation2

[^btcpp]: Faconti, D., & Colledanchise, M. (n.d.). *BehaviorTree.CPP: The most widely used Robot Deliberation library in the ROS2 ecosystem*. Retrieved 2026-11-27, from https://www.behaviortree.dev/

[^btros2]: BehaviorTree. (n.d.). *BehaviorTree.ROS2: BehaviorTree.CPP utilities to work with ROS2*. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.ROS2

[^pytrees]: splintered-reality. (n.d.). *py_trees: Python implementation of behaviour trees*. Retrieved 2026-11-27, from https://github.com/splintered-reality/py_trees

[^rosindex]: Open Robotics. (n.d.). *behaviortree_cpp*. ROS Index. Retrieved 2026-11-27, from https://index.ros.org/p/behaviortree_cpp/

[^ghzouli]: Ghzouli, R., et al. (2026). *Behavior Trees for Robotic Systems: An Empirical Study on Practices and Experiences*. arXiv. Retrieved 2026-11-27, from https://arxiv.org/abs/2609.22404

[^moveitpro]: PickNik Robotics. (n.d.). *MoveIt Pro*. Retrieved 2026-11-27, from https://picknik.ai/pro/

[^pickniknasa]: PickNik Robotics. (n.d.). *Case Study: NASA Johnson Space Center*. Retrieved 2026-11-27, from https://picknik.ai/case-study-nasa-jsc/

[^picknikclean]: PickNik Robotics. (n.d.). *Case Study: CleanBotix*. Retrieved 2026-11-27, from https://picknik.ai/case-study-cleanbotix/

[^picknikhive]: PickNik Robotics. (n.d.). *Case Study: Hivebotics*. Retrieved 2026-11-27, from https://picknik.ai/case-study-hivebotics/

[^picknikrapid]: PickNik Robotics. (n.d.). *Case Study: Rapid Robotics*. Retrieved 2026-11-27, from https://picknik.ai/case-study-rapid-robotics/

[^plansys2]: PlanSys2. (n.d.). *Implementing PDDL actions with Behavior Trees*. Retrieved 2026-11-27, from https://plansys2.github.io/4.0.0/tutorials/docs/bt_actions.html

[^picknikdocs]: PickNik Robotics. (n.d.). *MoveIt Pro Documentation: Behavior Trees*. Retrieved 2026-11-27, from https://docs.picknik.ai/

[^moveit2oss]: moveit. (n.d.). *MoveIt 2 (moveit2)*. Retrieved 2026-11-27, from https://github.com/moveit/moveit2

[^mtc]: moveit. (n.d.). *MoveIt Task Constructor*. Retrieved 2026-11-27, from https://github.com/moveit/moveit_task_constructor

[^ros2control]: ros-controls. (n.d.). *ROS 2 Control*. Retrieved 2026-11-27, from https://control.ros.org/rolling/index.html

[^spaceros]: Space ROS. (n.d.). *Space ROS*. Retrieved 2026-11-27, from https://github.com/space-ros/space-ros
