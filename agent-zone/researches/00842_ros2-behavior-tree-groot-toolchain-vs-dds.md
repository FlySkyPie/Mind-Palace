# ROS 2 與 BehaviorTree.CPP 並用時的資訊傳遞策略：走 ROS 2 的 DDS 路線，還是沿用 BehaviorTree.CPP 的 Groot 工具鏈？

## 摘要

當一個機器人系統同時採用 ROS 2 與 BehaviorTree.CPP（以下簡稱 BT.CPP）時，行為樹（Behavior Tree, BT）的執行狀態、黑板的內容、以及節點狀態轉移等資訊，究竟應該透過 ROS 2 的 DDS（Data Distribution Service）分散式架構傳遞，或者繼續沿用 BT.CPP 自有的 Groot/Groot2 工具鏈？

本報告的核心結論是：**這不是二選一的問題，而是分層處理（layered handling）的問題**。業界主流作法（以 Nav2 與官方 BehaviorTree.ROS2 為代表）採取「雙軌並行」：

1. **行為樹與外部世界的互動**（呼叫規劃器、控制器、服務）走 ROS 2 的 action/service/topic，也就是「ROS 2 的方式」。
2. **行為樹內部的可觀測性（introspection）** 保留 BT.CPP 自有的 ZeroMQ 協定，交由 Groot2 即時監看與離線回放。
3. **額外再以 ROS 2 主題（topic）重新曝露一份「給 DDS 世界看的」精簡狀態**，供記錄、遠端監看與第三方工具使用。

換言之，**兩者互補而非互斥**：Groot2 的協定無法被 DDS 取代（因為它需要雙向互動能力），而 DDS 也無法被 Groot2 取代（因為它需要分散式、可發現、可安全化的傳輸）。

---

## 1. 背景：兩套系統各自的資訊模型

要回答這個問題，必須先理解兩邊「資訊」的定義不同。

### 1.1 BehaviorTree.CPP 與 Groot 的協定

BT.CPP 是一套與 ROS 無關（ROS-agnostic）的 C++ 行為樹函式庫[^btcpp_repo]。它自有一套與 Groot2 圖形化 IDE 溝通的機制，稱為 **Groot2Publisher**。

- **傳輸層**：使用 ZeroMQ（ZMQ）與 `cppzmq` 綁定，**不是** DDS[^bt_tutorial11]。
- **兩個通訊埠**：`Groot2Publisher` 會綁定兩個相鄰的 TCP 埠：
  - `server_port`（預設 **1667**），使用 `ZMQ_REP` 請求—回應模式。
  - `server_port + 1`（預設 **1668**），使用 `ZMQ_PUB` 發布模式，用於推送中斷點（breakpoint）通知[^groot2_publisher_h]。
- **資料格式**：自訂的二進位協定，定義於 `groot2_protocol.h`。樹的結構以 XML 字串傳送；節點狀態以「`uint16_t` UID + `uint8_t` 狀態位元組」的緊湊格式傳送；黑板（blackboard）資料則以 **MessagePack** 序列化[^groot2_protocol_h]。
- **雙向能力**：Groot2 不只是「看」，還能「介入」——它可以插入中斷點、替換節點、注入錯誤（fault injection）、以及在執行期修改節點行為[^bt_tutorial11]。
- **離線回放**：BT.CPP 提供 `FileLogger2`，將狀態轉移寫入 `.btlog` 檔（格式為：XML 大小 + XML + 首個時間戳 + 每筆 9 位元組的轉移記錄），另有 `MinitraceLogger` 輸出 `minitrace.json`，兩者皆可由 Groot2 的 Replay 模式回放[^bt_tutorial11]。
- **啟用方式**：透過 CMake 選項 `BTCPP_GROOT_INTERFACE` 控制，**預設為 ON**[^groot2_publisher_h]。
- **安全性警告**：官方標頭檔明確警告此協定「沒有任何認證機制，任何能觸及這些埠的客戶端都能讀取樹與黑板，並能插入會替換節點結果的鉤子（hooks）」，因此不應暴露於不受信任的網路[^groot2_publisher_h]。

Groot2 本身是**閉源軟體**：其 GitHub 儲存庫僅存放版本公告與變更紀錄，不含原始碼（約 63 stars）[^groot2_repo]。免費版可完整編輯行為樹，但 Monitor 與 Log Visualizer 模式**限制在 20 個節點以內**；PRO 版（浮動授權，每年 €590）才解鎖無限節點、黑板視覺化、互動式中斷點與錯誤注入[^groot2_pricing]。

### 1.2 ROS 2 的 DDS 架構

ROS 2 以 DDS 為底層中介軟體，具備節點自動發現（discovery）、豐富的 QoS 策略、型別化介面（`.msg`／`.srv`／`.action`）、以及可與 SROS2 結合的安全性機制[^ros2_dds]。它的優點是「分散式透明」：任何節點只要能連上 DDS 網域，就能訂閱資訊，無須知道發布者的 IP 或埠號。

這兩套模型的本質差異可以整理如下：

| 面向 | Groot/Groot2（BT.CPP 原生） | ROS 2 DDS 方式 |
| --- | --- | --- |
| 傳輸 | ZeroMQ over TCP（固定埠） | DDS（自動發現、可路由） |
| 方向 | 雙向（可中斷、注入、替換節點） | 多為單向（topic）／請求—回應（service/action） |
| 資料 | 完整樹 XML + 黑板 + 狀態 + 轉移記錄 | 需自訂訊息型別，通常是狀態的「子集」 |
| 安全性 | 無認證（明文 TCP） | 可搭配 SROS2（認證、加密） |
| 依賴 ROS | 否 | 是 |
| 生態工具 | Groot2（閉源、部分功能付費） | rosbag2、Foxglove、rqt、PlotJuggler 等 |

---

## 2. 業界實際做法：以 Nav2 與 BehaviorTree.ROS2 為例

### 2.1 Nav2：雙軌並行的最佳範例

ROS 2 生態中最具代表性的行為樹應用是 **Nav2**（導航框架）。其 `bt_navigator` 節點以 `nav2_behavior_tree` 套件包裝 BT.CPP，行為樹作為「決策層」，對外呼叫規劃器、控制器等 action server[^nav2_bt_navigator]。

Nav2 **同時**提供了兩條資訊通道：

**(A) ROS 2 方式（DDS 可見）**：`RosTopicLogger` 是一個 `BT::StatusChangeLogger` 的子類別，會把節點狀態變化發布到 `/behavior_tree_log` 主題上，訊息型別為 `nav2_msgs/msg/BehaviorTreeLog`，內含 `BehaviorTreeStatusChange[]` 陣列；每個項目包含 `timestamp`、`node_name`、`uid`、`previous_status`、`current_status`（值為 IDLE、RUNNING、SUCCESS 或 FAILURE）[^nav2_bt_log][^nav2_button_log_msg]。相關參數包括：

- `bt_log_idle_transitions`（預設 `true`）：是否把「無狀態變化」的 tick 也記錄下來；設為 `false` 可只記錄真正的狀態轉移，以降低主題與主控台雜訊[^nav2_config_btn]。
- `bt_loop_duration`（預設 `10` 毫秒）：每次 BT 執行的迭代週期[^nav2_config_btn]。

**(B) BT.CPP 原生方式（ZMQ，非 DDS）**：Nav2 另外支援透過 `BT::Groot2Publisher` 進行 Groot2 監看，由參數控制：

- `<navigator>.enable_groot_monitoring`（布林，**預設 `false`**，需手動開啟）[^nav2_config_btn]。
- `<navigator>.groot_server_port`：官方文件記載 `navigate_to_pose` 預設 1667、`navigate_through_poses` 預設 1669；程式碼中兩者的預設值皆為 1669[^nav2_config_btn][^nav2_groot_tutorial]。

Groot2 要能顯示 Nav2 的樹，還必須**匯入節點調色盤（palette）** `nav2_behavior_tree/nav2_tree_nodes.xml`，因為 Groot2 出廠時只認得 BT.CPP 的內建節點，不認得 Nav2 自訂的 `ComputePathToPose`、`FollowPath`、`IsStuck`、`Spin` 等節點[^nav2_groot_tutorial]。

**關鍵觀察**：Nav2 把「可觀測性」一分為二——Groot2 的 ZMQ 通道保留完整功能（黑板、中斷點），而 `/behavior_tree_log` 這條 DDS 主題則提供精簡、可被任何 ROS 2 工具消費的狀態流。這正是「不是二選一」的直接證據。

值得補充的是：`bt_navigator` 上確實存在一個 `get_state` 服務，但它屬於 ROS 2 標準的**生命週期節點**服務（型別 `lifecycle_msgs/srv/GetState`），回報的是節點生命週期狀態（unconfigured／inactive／active），**與行為樹的節點狀態無關**[^nav2_lifecycle]。

### 2.2 BehaviorTree.ROS2：官方 ROS 2 封裝

BT.CPP 官方維護的 ROS 2 封裝是 **[BehaviorTree.ROS2](https://github.com/BehaviorTree/BehaviorTree.ROS2)** 單一儲存庫（monorepo，約 349 stars，Apache-2.0），內含 `behaviortree_ros2`、`btcpp_ros2_interfaces`、`btcpp_ros2_samples` 三個套件[^btros2_repo]。它提供的包裝類別包括：

- `BT::RosActionNode<ActionT>`：包裝 `rclcpp_action` 客戶端（官方推薦，因為其 API 為非同步且可中止，正好對應 `TreeNode::halt()`）。
- `BT::RosServiceNode<ServiceT>`：包裝服務客戶端。
- `BT::RosTopicPubNode<TopicT>` 與 `BT::RosTopicSubNode<TopicT>`：包裝主題發布／訂閱。
- `BT::TreeExecutionServer`：把行為樹執行迴圈包進一個 ROS 2 action server，使用 `btcpp_ros2_interfaces/action/ExecuteTree.action`，並提供 `btcpp_ros2_interfaces/srv/GetTrees.srv` 查詢[^btros2_wrappers][^btros2_exec].

值得注意的是：其 `TreeExecutionServer` 的文件明白寫著「**Groot2 publisher 會預設被掛上（will be attached by default）**」，並以參數 `groot2_port`（預設 1667）設定埠號[^btros2_exec]。換言之，即使是「ROS 2 原生封裝」，監看管道依然是 ZMQ，而非 DDS。其 `RosLogger` 只透過 `RCLCPP_DEBUG` 輸出，**並不會**把樹狀態發布到主題上[^btros2_wrappers]。

此外，目前**並不存在**任何維護中的、把 Groot2 的 ZMQ 協定橋接到 ROS 2 主題的專門套件（例如 `groot_ros2`、`ros2_groot_bridge` 之類的儲存庫皆不存在）[^btros2_wrappers]。

### 2.3 反例：Open-RMF 根本不用行為樹

作為對照，Open Robotics 的 **Open-RMF**（多機器人協調框架）**完全沒有**使用行為樹或 BT.CPP：它採用「任務即階段序列（sequential phases）」的架構，以 `rmf_task`／`rmf_task_sequence` 定義任務，由 `rmf_fleet_adapter` 執行，並以 ROS 2 主題發布狀態（如 `/fleet_states`、`task_state_update`、`task_log_update`）[^rmf_ros2][^rmf_task]。這說明「是否用行為樹」本身就是架構選擇；一旦選了行為樹，就得面對本報告探討的資訊傳遞問題。

---

## 3. 為什麼不能單純「改用 DDS」？

從技術上看，直接把 Groot2 的功能改用 DDS 重做，會遇到以下根本障礙：

1. **雙向互動能力**：Groot2 的中斷點、節點替換、錯誤注入，依賴 ZMQ 的請求—回應模式。純粹的 ROS 2 主題是單向的，無法回寫指令給執行中的樹[^groot2_publisher_h]。
2. **黑板內容的型別複雜度**：黑板可含任意 C++ 型別，BT.CPP 以 MessagePack 加上 JSON 中介表示來處理；要在 DDS 上等價傳遞，得為每個型別定義 `.msg` 並註冊轉換器[^groot2_protocol_h]。
3. **相依性倒置**：BT.CPP 的設計目標是「不依賴 ROS」。若把監看機制綁死於 DDS，就會失去在非 ROS 環境（如純 C++ 嵌入式、遊戲、工具鏈）重用的能力[^btcpp_repo][^bt_ros2_doc]。
4. **效能與延遲**：ZMQ 是點對點直連，沒有 DDS 的發現機制與 QoS 協商開銷；對高頻 tick 的狀態串流而言較輕量。

---

## 4. 為什麼也不能單純「只用 Groot2」？

反過來說，在 ROS 2 的分散式架構下，單靠 Groot2 的 ZMQ 通道也有明顯缺陷：

1. **無法自動發現**：你必須知道機器人的 IP 與埠號，並自行處理防火牆；DDS 則可自動發現[^ros2_dds]。
2. **安全性不足**：Groot2 協定無認證，暴露在網路上等於讓任何人讀取黑板並改寫樹的執行結果。Nav2 之所以把 `enable_groot_monitoring` **預設為 `false`**，正是這個原因[^groot2_publisher_h][^nav2_config_btn]。
3. **缺乏生態工具整合**：rosbag2 無法原生錄製 ZMQ 串流，但可輕鬆錄製 `/behavior_tree_log` 主題[^btlog_tools]。第三方工具（Foxglove、PlotJuggler、Grafana 等）也以 DDS 為前提。
4. **樹實例綁定問題**：`Groot2Publisher` 綁定於特定樹實例；若架構會動態替換行為樹，每次換樹都得重建 publisher，Groot2 連線會中斷。此為官方議題 #21 所討論，且維護者回應「執行期頻繁換樹並非推薦用法」[^groot_issue21]。多樹共用同一埠的請求（議題 #44）亦被標記為 wontfix[^groot_issue44]。

---

## 5. 實務建議與整合架構

### 5.1 分層原則

| 資訊種類 | 建議通道 | 理由 |
| --- | --- | --- |
| 行為樹呼叫外部功能（規劃、控制、感知） | ROS 2 action（`RosActionNode`），其次 service | 非同步、可中止、可與 `halt()` 對應[^bt_ros2_doc] |
| 節點狀態轉移、事件流（給記錄／監控／第三方工具） | ROS 2 topic（自訂 `BehaviorTreeLog` 型別） | 可被 rosbag2 錄製、可跨機器訂閱、可搭配 Foxglove/PlotJuggler[^btlog_tools] |
| 黑板內容、即時除錯、中斷點、錯誤注入 | Groot2（ZMQ），並以 `bind_address` 限制介面 | 需雙向互動，DDS 無法等價取代[^groot2_publisher_h] |
| 離線回放與事後分析 | `.btlog` / `minitrace.json`（Groot2 Replay）或 rosbag2 | 兩者互補，前者保留樹語意，後者保留系統全貌[^bt_tutorial11][^btlog_tools] |

### 5.2 建議架構

```mermaid
flowchart TB
    subgraph Robot["機器人端（ROS 2 Domain）"]
        BT["BT.CPP 執行器<br/>（Task Planner 節點）"]
        BL["RosTopicLogger 子類別<br/>發布 tree state"]
        GP["Groot2Publisher<br/>ZeroMQ 1667/1668"]
        BT --- BL
        BT --- GP
    end

    subgraph DDS["DDS 網域（自動發現）"]
        T1["/behavior_tree_log<br/>nav2_msgs/BehaviorTreeLog"]
        T2["/tf, /odom, ..."]
        BL --> T1
    end

    subgraph Tools["監看與分析"]
        R2["rosbag2 錄製"]
        FG["Foxglove 面板"]
        PX["PlotJuggler"]
        G2["Groot2 Monitor"]
    end

    T1 --> R2
    T1 --> FG
    T2 --> PX
    GP -.->|ZMQ over TCP| G2

    R2 -.->|離線回放| G2
```

設計要點：

1. **在 BT.CPP 端自訂一個 `StatusChangeLogger` 子類別**（模仿 Nav2 的 `RosTopicLogger`），把狀態轉移打包成 ROS 2 訊息發布。這是「ROS 2 方式」的落地點，也是整個架構中最關鍵的一環。
2. **保留 `Groot2Publisher` 作為高階除錯通道**，但務必：
   - 以 `bind_address` 參數限制只綁定特定網卡或 `127.0.0.1`；
   - 透過參數（如 `enable_groot_monitoring`）預設關閉，需要時才開啟；
   - 若需遠端監看，改用 SSH 通道或 VPN 轉送 1667/1668 埠，而非直接暴露。
3. **用 rosbag2 錄製樹狀態主題**，即可在事後以 Groot2 的 Replay 模式（若已有 `.btlog`）或 Foxglove 等工具進行時間軸分析[^btlog_tools]。
4. **第三方視覺化**可考慮 `polymathrobotics/foxglove_extensions` 的 behavior-tree 面板（約 10 stars），它直接訂閱 `nav2_msgs/msg/BehaviorTreeLog`，在瀏覽器中即時上色顯示節點狀態[^btlog_tools]。注意這是社群專案，star 數偏低，採用前應自行評估。

### 5.3 決策速查

```mermaid
flowchart TD
    Q1{"需要即時分析黑板內容、<br/>下中斷點或注入錯誤？"} 
    Q1 -->|是| A1["保留 Groot2 + ZMQ<br/>（限制 bind_address）"]
    Q1 -->|否| Q2{"需要跨機器／跨網域<br/>監看或長期記錄？"}
    Q2 -->|是| A2["實作 ROS 2 topic 發布器<br/>（StatusChangeLogger 子類別）"]
    Q2 -->|否| A3["單機開發期可只用 Groot2<br/>或甚至只印 stdout log"]
    A1 --> A4["最佳實務：兩者並行<br/>＋SSH/VPN 保護 ZMQ 埠"]
    A2 --> A4
```

---

## 6. 安全性考量

在 ROS 2 的分散式環境中，這點尤其重要：

- Groot2 協定**沒有任何認證**，任何能連上該埠的客戶端都能讀取樹與黑板，並能插入會改變執行結果的鉤子[^groot2_publisher_h]。
- BT.CPP 的維護者提供了私下的安全漏洞揭露管道（`dfaconti@aurynrobotics.com`），顯示此類風險已被官方認知[^groot_discussion999]。
- Nav2 的因應方式是**預設關閉** Groot2 監看（`enable_groot_monitoring: false`），且**未**透出 `bind_address` 參數，因此一旦開啟，ZMQ 會綁定所有網路介面[^nav2_config_btn][^nav2_groot_tutorial]。
- 相對地，走 DDS 的狀態主題可受益於 SROS2 的認證與加密，並可透過 QoS 控制（可靠性、歷史深度、耐久性）[^ros2_dds][^nav2_config_btn]。

因此，若系統部署於開放或半開放的網路（例如無線網路覆蓋的工廠、戶外機器人），**「ROS 2 方式」應作為主要通道，「Groot2 方式」僅在受控環境下開啟**。

---

## 7. 結論

回答最初的問題：**兩者都要用，但要分層。**

1. **行為樹與周邊元件的互動**：一律走 ROS 2（action 優先，service 次之），這是「ROS 2 的方式」，符合官方 ros2_integration 文件的建議架構（一個集中的 Coordinator／Task Planner 節點 + 服務導向的其他元件）[^bt_ros2_doc]。
2. **行為樹內部狀態的對外曝露**：實作一個 `StatusChangeLogger` 子類別，把狀態轉移發布為 ROS 2 主題（可參考 Nav2 的 `nav2_msgs/msg/BehaviorTreeLog` 設計），讓資訊進入 DDS 生態，可被 rosbag2、Foxglove 等工具消費。
3. **深度除錯與黑板檢視**：保留 BT.CPP 原生的 Groot2 + ZMQ 通道，但務必限制綁定介面並預設關閉，以降低未認證存取的風險。

這正是 Nav2 與官方 BehaviorTree.ROS2 已經在做的事：**DDS 負責「分散式可觀測性」，ZMQ 負責「深度互動式除錯」**。Groot2 的協定無法被 DDS 取代（雙向互動能力），DDS 也無法被 Groot2 取代（分散式發現與安全性），因此最務實的答案是同時保有兩者，並以參數與網路邊界管理其風險。

---

## 參考文獻

[^btcpp_repo]: BehaviorTree. (n.d.). *BehaviorTree.CPP* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP

[^bt_tutorial11]: BehaviorTree. (n.d.). *Tutorial 11: Groot2 real-time monitoring*. Retrieved 2026-11-27, from https://www.behaviortree.dev/docs/tutorial-basics/tutorial_11_groot2

[^groot2_publisher_h]: BehaviorTree.CPP. (n.d.). *groot2_publisher.h* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/include/behaviortree_cpp/loggers/groot2_publisher.h

[^groot2_protocol_h]: BehaviorTree.CPP. (n.d.). *groot2_protocol.h* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/include/behaviortree_cpp/loggers/groot2_protocol.h

[^groot2_repo]: BehaviorTree. (n.d.). *Groot2* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/Groot2

[^groot2_pricing]: BehaviorTree. (n.d.). *Groot: The ultimate Behavior Tree IDE*. Retrieved 2026-11-27, from https://www.behaviortree.dev/groot/

[^bt_ros2_doc]: BehaviorTree. (n.d.). *ROS 2 integration*. Retrieved 2026-11-27, from https://www.behaviortree.dev/docs/ros2_integration

[^btros2_repo]: BehaviorTree. (n.d.). *BehaviorTree.ROS2* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.ROS2

[^btros2_wrappers]: BehaviorTree.ROS2. (n.d.). *ROS behavior wrappers*. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.ROS2/blob/humble/behaviortree_ros2/ros_behavior_wrappers.md

[^btros2_exec]: BehaviorTree.ROS2. (n.d.). *TreeExecutionServer*. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.ROS2/blob/humble/behaviortree_ros2/tree_execution_server.md

[^nav2_bt_navigator]: Navigation2. (n.d.). *nav2_bt_navigator* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros-navigation/navigation2/tree/main/nav2_bt_navigator

[^nav2_bt_log]: Navigation2. (n.d.). *ros_topic_logger.hpp* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros-navigation/navigation2/blob/main/nav2_behavior_tree/include/nav2_behavior_tree/ros_topic_logger.hpp

[^nav2_button_log_msg]: Navigation2. (n.d.). *BehaviorTreeLog.msg and BehaviorTreeStatusChange.msg* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros-navigation/navigation2/blob/main/nav2_msgs/msg/BehaviorTreeLog.msg

[^nav2_config_btn]: Nav2. (n.d.). *Configuring the BT Navigator* (Rolling). Retrieved 2026-11-27, from https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_bt_navigator/

[^nav2_groot_tutorial]: Nav2. (n.d.). *Using Groot2* (Rolling tutorials). Retrieved 2026-11-27, from https://docs.nav2.org/rolling/tutorials/general_tutorials/groot_tutorials/groot2/groot2/

[^nav2_lifecycle]: ROS 2. (n.d.). *Managed nodes / lifecycle_msgs*. Retrieved 2026-11-27, from https://github.com/ros-navigation/navigation2/tree/main/nav2_ros_common

[^ros2_dds]: Open Robotics. (n.d.). *ROS 2 middleware and DDS*. Retrieved 2026-11-27, from https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Different-Middleware-Vendors.html

[^btlog_tools]: Polymath Robotics. (n.d.). *foxglove_extensions: behavior-tree panel* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/polymathrobotics/foxglove_extensions

[^groot_issue21]: BehaviorTree. (n.d.). *Groot2 publisher connection requires tree instance* (Issue #21). GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/Groot2/issues/21

[^groot_issue44]: BehaviorTree. (n.d.). *Multiple tree publishing on same port* (Issue #44, wontfix). GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/Groot2/issues/44

[^groot_discussion999]: BehaviorTree. (n.d.). *Disclosing security vulnerabilities* (Discussion #999). GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP/discussions/999

[^rmf_ros2]: Open-RMF. (n.d.). *rmf_ros2* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/open-rmf/rmf_ros2

[^rmf_task]: Open-RMF. (n.d.). *rmf_task* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/open-rmf/rmf_task
