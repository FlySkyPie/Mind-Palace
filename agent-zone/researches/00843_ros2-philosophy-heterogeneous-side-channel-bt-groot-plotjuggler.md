# ROS 2 設計哲學下的異質側通道爭議：以 BehaviorTree.CPP/Groot2 的 ZeroMQ 協定與 PlotJuggler 為例

## 摘要

本文探討一個常見的 ROS 2 使用者困惑：ROS 2 本身已經提供雙向通訊機制（service 與 action）、以及錄製與重播機制（rosbag2），那麼當一個被引入的套件（例如 BehaviorTree.CPP 與其 Groot2 監看工具）竟額外使用一套非 DDS 的專有傳輸協定（ZeroMQ over TCP）時，是否違反了 ROS 2 的設計哲學？這種「需要維護或支援一個異質系統」的架構問題與額外成本，有沒有在社群中被討論與重視？

**核心結論：這個問題不但被討論過，而且是被「最高規格」討論過。** ROS 2 的官方設計文件 `design.ros2.org` 中，**專門有一篇文章就是在權衡「要不要用 ZeroMQ 之類的元件庫來打造中介軟體」**，最後的結論是改採 DDS 加上 RMW（ROS Middleware Interface）抽象層[^why_ros2][^ros_on_zmq][^ros_on_dds]。換言之，這個問題在 ROS 2 誕生之前就被反覆思辨過，並且已經有了明確的架構性答案。

至於 BehaviorTree.CPP（以下簡稱 BT.CPP）的 Groot2 ZeroMQ 協定，社群的態度則較為分歧但相對務實：**它被普遍視為「開發期的除錯側通道（debugging side channel）」，而不是「生產環境的執行路徑」**。同時，社群已經自發地長出多條「走 ROS 2 方式」的替代路徑（例如直接訂閱 Nav2 的 `/behavior_tree_log` 主題的工具），這正是對「異質系統成本」的一種集體回應。

---

## 1. 問題的正式陳述

作為一個 ROS 2 使用者，合理的預期是：

1. ROS 2 已有**雙向傳輸**機制（service、action），足以承載請求—回應式的互動。
2. ROS 2 已有**錄製與重播**機制（rosbag2 的 `.db3`/MCAP），足以支援事後分析。
3. 因此，一個「良好公民」的 ROS 2 套件應該透過 RMW（也就是 DDS）曝露其狀態，使其能被 `ros2 topic list`、`ros2 bag record`、RViz、Foxglove、PlotJuggler、SROS2 等既有工具看見。

若某個套件另闢蹊徑，用一套專有的 ZeroMQ 協定傳遞狀態，就會產生：

- **工具鏈斷裂**：通用工具看不到該資訊。
- **發現機制失效**：使用者必須手動知道主機 IP 與埠號。
- **安全性缺口**：繞過 SROS2 的憑證體系。
- **維護成本**：系統中多出一套需要理解、部署與除錯的異質元件。

以下將分別從「設計哲學層」、「生態實務層」與「個案層」三個層次回答「這有沒有被討論與重視」。

---

## 2. 設計哲學層：這正是 ROS 2 誕生的核心辯論

### 2.1 官方設計文件早已權衡過 ZeroMQ 路線

ROS 2 的設計文件 `design.ros2.org` 中有一篇名為 **〈ROS on ZeroMQ and Friends〉** 的文章，其主題**就是**「是否該用 ZeroMQ 加 Protocol Buffers 等元件庫，自行拼裝一套中介軟體」[^ros_on_zmq]。該文由 OSRF 的 William Woodall 撰寫，逐項列出了自建中介軟體的成本：

- **發現（discovery）極難**：以 Zeroconf（Avahi/Bonjour）為基礎的實驗，在同時增減約二十個節點時，「通常在至少一台電腦上出現狀態不一致」；遠端機器會出現「殭屍節點（zombie nodes）」，且不同機器看到的殭屍清單還不一致[^ros_on_zmq]。
- **黏著程式碼（glue code）負擔沉重**：即使有 ZeroMQ、Protobuf 這類成熟元件，「仍有相當多的黏著軟體必須存在」，用以整合發現、傳輸與序列化[^ros_on_zmq]。
- **即時性不佳**：文中直指「ZeroMQ 依賴 TCP 或 PGM 這類可靠傳輸，因此不適合軟即時（soft real-time）場景」[^ros_on_zmq]。
- **缺乏可驗證的規格**：自建中介軟體必須自行撰寫治理文件，「這絕非小事，其工程成本幾乎可與初版實作的成本相匹敵」[^ros_on_zmq]。

該文的結論（原文）如下：

> "Even though it would be a lot of work to implement a middleware using component libraries like ZeroMQ and Protobuf, the result would likely be a finely tuned and well understood piece of software. This path would most likely give the most control over the middleware to the ROS community. In exchange for the creative control over the middleware comes the responsibility to document its behavior and design to the point that it can be verified and reproduced. This is a non-trivial task which ROS 1 did not do very well... It would be of paramount importance that this new middleware be well defined, which is not a trivial task and almost certainly rivals the engineering cost of the initial implementation."[^ros_on_zmq]

也就是說，**「要不要用 ZeroMQ」這個問題，在 ROS 2 定案之前就被以專文形式正面討論，並被判定為成本過高**。

### 2.2 最終選擇：DDS 加上一層抽象（RMW）

與上述文章成對的另一篇 **〈ROS on DDS〉**，說明了最終的取捨[^ros_on_dds]：

- **重用既有中介軟體**是核心目標：「使用像 DDS 這樣端到端的中介軟體，好處是需維護的程式碼少得多，而且其行為與精確規格早已凝結成文件」[^ros_on_dds]。
- **DDS 應是實作細節**：「目標是讓 DDS 成為 ROS 2 的實作細節。這意味著所有 DDS 專屬的 API 與訊息定義都必須被隱藏起來」[^ros_on_dds]。
- **廠商中立**：「本提案的目標之一是讓 ROS 2 對 DDS 廠商保持中立」，使用者只需重新編譯即可換用不同實作[^ros_on_dds]。
- **誠實承認文化衝突**：「採用一套端到端中介軟體，某種程度上也等於採用該中介軟體的理念與文化，這不該被輕率看待」；文中甚至直言「DDS 社群在精神上與 ROS 社群有極大差異，這是依賴 DDS 最令人擔憂的問題之一」[^ros_on_dds]。

而 **〈ROS 2 middleware interface〉** 一文則定義了 RMW 抽象層，並確立了兩個關鍵原則[^rmw_interface]：

- **零負擔抽象**：「任何你沒用到的功能，你都不需為它付出代價。這意味著，支援不同中介軟體實作，既不應造成建置期也不應造成執行期的額外負擔」[^rmw_interface]。
- **不曝露中介軟體細節**：「ROS 客戶端函式庫不應向使用者曝露任何 DDS 實作細節」[^rmw_interface]。

**小結**：在設計哲學層，ROS 2 的立場非常清楚——**異質傳輸若要存在，必須「透過 RMW 抽象層」或「作為橋接層」存在，而不是作為繞過 RMW 的側通道**。這正是回答本問題最關鍵的依據。

### 2.3 RMW 是「正規的擴充點」

值得注意的是，RMW 抽象層的存在，本身就是為了讓「非 DDS 傳輸」有正規的容身之處。設計文件明言：

> 「雖然 ROS 2 只打算支援基於 DDS 的中介軟體實作，但它可以努力讓中介軟體介面不帶 DDS 專屬概念，以便使用不同中介軟體來實作該介面。把數個互不相關、分別提供發現、序列化與發布／訂閱功能的函式庫綁在一起來實作該介面，也是可行的。」[^rmw_interface]

這項預留，後來具體實現為 **Zenoh** 的 RMW 實作。**rmw_zenoh_cpp** 已成為官方 Tier-1 的 RMW 實作之一（在 ROS 2 Kilted 之後）[^rmw_zenoh_tier1]，其效能評測顯示吞吐量可達 Cyclone DDS 的 2 至 4 倍，且多機情境下延遲更低[^zenoh_bench]。

換言之：**「想要非 DDS 的傳輸」在 ROS 2 裡是合法的，但正規做法是做成一套 RMW 實作（如 rmw_zenoh），而不是在應用層開一個側通道。** 這是本問題在架構上最重要的分水嶺。

---

## 3. 生態實務層：社群如何處理「異質系統」

### 3.1 存在多種「受控的橋接」範例

ROS 2 生態中確實存在多個非 DDS 的傳輸，但它們的定位都是**橋接層**，而且都建立在 RMW 之上或作為 RMW 的替代品，而非取代 ROS 圖（ROS graph）的可觀測性：

| 方案 | 傳輸 | 定位 | 是否繞過 RMW |
| --- | --- | --- | --- |
| **rosbridge_suite** | WebSocket／TCP（JSON） | 讓瀏覽器（roslibjs）、Python、Java 等非 ROS 客戶端存取 ROS | 否，架在 RMW 之上[^rosbridge] |
| **micro-ROS** | Micro XRCE-DDS | 讓微控制器接入 DDS，透過 Agent 轉譯 | 否，屬 RMW 實作[^microros] |
| **rmw_zenoh_cpp** | Zenoh | 以 Zenoh 取代 DDS 作為底層，仍走 RMW API | 否，就是 RMW 實作[^rmw_zenoh_tier1] |
| **zenoh-plugin-ros2dds** | Zenoh 橋接 | 把 DDS 流量轉到 Zenoh，供 WAN／多機使用 | 否，為橋接外掛[^zenoh_ros2dds] |
| **plotjuggler_bridge / foxglove_bridge** | WebSocket | 把 DDS 流量轉給瀏覽器工具 | 否，為橋接服務[^pj_bridge] |
| **Groot2Publisher（BT.CPP）** | ZeroMQ over TCP | 直接把樹狀態與黑板送給 Groot2 IDE | **是**，完全不經 RMW[^groot2_publisher_h] |

從這張表可以看出：**Groot2 的 ZeroMQ 通道是這個生態中少見的「完全繞過 RMW」的案例**。這也正是它之所以引發架構爭議的原因。

### 3.2 PlotJuggler 個案的實證：社群其實「沒有」要求它支援 Groot 協定

使用者提出的具體例子是：像 PlotJuggler 這樣基於 DDS 的儀表板，若要額外支援 BT.CPP 的專有協定，會造成架構問題與額外成本。

實證調查結果如下：

- **PlotJuggler 主儲存庫**（約 6,350 stars）**完全沒有任何**與 `behaviortree` 或 `groot` 相關的 issue 或 PR（搜尋結果為 0 筆）[^plotjuggler_repo]。
- **PlotJuggler 官方外掛儲存庫**（`pj-official-plugins`）同樣**沒有**相關 issue[^pj_official]。
- PlotJuggler 的外掛架構（PlotJuggler 4 的 `plotjuggler_sdk`）採「資料來源（DataSource）」與「訊息解析器（MessageParser）」解耦的設計：`data_stream_zmq` 是把位元組串流交給解析器，而解析器需自行理解該串流的編碼（例如 `json`、`protobuf`、`cdr`）[^pj_sdk]。
- 因此，**若真要用 PlotJuggler 看 Groot2 的資料，仍然必須另外寫一個理解 Groot 協定的解析器外掛**；而事實上**沒有人做，也沒有人要求**。
- 相對地，PlotJuggler 已有 `data_stream_ros2` 外掛，可直接訂閱任何 ROS 2 主題[^pj_official]。

**這個實證非常重要**：它說明瞭「架構問題與額外成本」在實務上是**如何被迴避的**——不是靠儀表板去支援專有協定，而是靠**在 ROS 2 這一側把狀態發布成原生主題**，讓所有既有工具（PlotJuggler、Foxglove、rosbag2）自然就能消費。

### 3.3 BT.CPP 生態內的摩擦確實存在

另一方面，ZMQ 側通道在 BT.CPP 生態內確實造成了一些可被記錄的摩擦：

- **建置與連結問題**：BT.CPP 的 `PublisherZMQ`（v3 舊版）在 v4 已被移除，但標頭檔仍留在公開 API 中，導致使用者花費大量時間排查連結錯誤；維護者回應「這個類別在 4.x 已不支援，應該整個移除」[^btcpp_issue622]。
- **`colcon build` 與 ZMQ 連結衝突**：在 ROS 2 的建置環境中，使用者回報 `undefined reference to zmq_ctx_term`，原因是 CMake 連結到錯誤的 `libzmq.so`[^btcpp_issue857]。
- **連線困惑**：使用者回報 Groot 無法連上節點，錯誤為 `was not able to connect to "tcp://localhost:1666"`，顯示固定埠號的模型對使用者並不直覺[^btcpp_issue403]。
- **生命週期問題**：`Groot2Publisher` 綁定於特定樹實例，若架構會動態替換行為樹，每次換樹都會斷線；此為 Groot2 issue #21，維護者表示「執行期頻繁換樹並非推薦用法」，但承諾考慮改善（至今仍開放）[^groot_issue21]。
- **多樹共用埠被拒**：請求讓多棵樹共用同一埠的 issue #44 被標記為 **wontfix**，維護者回應「目前不在規劃中」[^groot_issue44]。
- **缺乏 ROS 原生 logger**：BehaviorTree.ROS2 的 issue #83 明確指出「沒有給 ROS 2 的 `StatusChangeLogger`」，使用者指出官方有 stdout、檔案、資料庫等 logger，**就是沒有 ROS 2 主題版**，最後自己寫了一個；**該 issue 至今無人回應**[^btros2_issue83]。

**這最後一點尤其關鍵**：它證明「ROS 2 使用者期待有原生主題介面」的訴求**確實存在**，只是官方尚未補上這個缺口。

---

## 4. 個案層：社群自發長出的「ROS 2 方式」替代方案

當官方缺口存在時，社群的實際反應是最有力的證據。以下幾個專案都選擇**走 ROS 2 方式**，而不是要求工具支援 Groot 協定：

### 4.1 py_trees_ros：純 ROS 原生的對照組

`py_trees_ros`（約 235 stars）是一套完全 ROS 原生的行為樹函式庫，它的做法可作為「如果不走專有協定，會長成什麼樣」的最佳對照[^pytrees_ros]：

- 預設把樹的快照發布到 **`~/snapshots`** 主題，型別為 `py_trees_ros_interfaces/msg/BehaviourTree`，QoS 為 **latched**（晚加入的訂閱者能立刻拿到最新狀態）[^pytrees_msg]。
- 訊息內容包含完整樹結構：每個行為的 `name`、`class_name`、`own_id`、`parent_id`、`child_ids`、`type`、`status`、`is_active`、`blackbox_level`、`blackboard_access` 等[^pytrees_behavior_msg]。
- 提供 `~/snapshot_streams/open`、`close`、`reconfigure` 等服務，讓使用者動態開關快照串流[^pytrees_ros]。
- 預設 `snapshot_period` 為無限大，亦即**只在樹狀態改變時才發布**，對 rosbag 記錄非常友善[^pytrees_ros]。
- 視覺化工具 `py_trees_ros_viewer`（約 50 stars）是一個 Qt + JavaScript 的混合應用，**透過 ROS 2 訂閱快照主題**來渲染樹，並支援時間軸倒帶、黑板檢視與活動檢視[^pytrees_viewer]。
- 由於快照就是標準 ROS 2 主題，**它天然可被 Foxglove、rqt、rosbag2 消費**。

（附帶一提：舊的 `rqt_py_trees` 是 ROS 1 專用且已停止維護，ROS 2 的官方建議就是改用 `py_trees_ros_viewer`[^rqt_py_trees]。）

### 4.2 boschresearch/bt_tools：直接訂閱 Nav2 的 `/behavior_tree_log`

Bosch Research 開源的 `bt_tools`（約 33 stars，Apache-2.0）是一組 ROS 2 工具，其設計完美體現了「走 ROS 2 方式」[^bt_tools]：

- 離線分析工具 `bt_view` 讀取 **`.fbl`**（FlatBuffers 二進位日誌）與 `.xml` 檔，產生節點執行次數、回傳狀態分布等統計圖[^bt_tools]。
- 即時監看工具 `bt_live` **直接訂閱 ROS 2 主題 `/behavior_tree_log`**（型別 `nav2_msgs/msg/BehaviorTreeLog`），再透過 Django + Server-Sent Events 推送到瀏覽器[^bt_tools]。
- **整個專案完全不使用 ZMQ**[^bt_tools]。

這說明：只要有 ROS 2 原生主題，社群就能自己長出監看工具，**完全不需要儀表板去理解 Groot 的專有協定**。

### 4.3 BTick：同時支援 Groot2 協定與 Nav2 ROS 2 主題

2026 年出現的 **BTick** 是一個開源（Apache-2.0）的行為樹監看與執行期控制工具，由 `btick`（C++ 客戶端函式庫，約 9 stars）與 `btick_app`（視覺化應用，約 18 stars）兩個儲存庫組成[^btick_repo][^btick_app]。它同時支援三種模式：

- **原生 BTick 協定（走 ROS 2 主題）**：發布 `/btick/tree_discovery`、`/btick/tree_transitions`、`/btick/command_out`，並訂閱 `/btick/command_in`，全部使用 `std_msgs/msg/String`（JSON 內容）；提供完整的中斷點、單步、強制狀態、故障／延遲注入、即時黑板與埠（port）編輯能力[^btick_app]。
- **Groot2 協定（ZMQ over TCP，埠 1667/1668）**：僅支援監看與以中斷點為主的控制，**不支援**黑板寫入、埠編輯或延遲注入[^btick_app]。
- **Nav2 ROS 2 主題整合（被動）**：訂閱 `/behavior_tree_log`（`nav2_msgs/msg/BehaviorTreeLog`），為唯讀觀察者[^btick_app]。

它透過 ROS Discourse 於 2026 年 10 月與 11 月兩度公告[^btick][^btick_release]。有使用者在 370 個節點的行為樹上測試，並回報在樹過大或開啟過多瀏覽器分頁時效能會下降[^btick]。

值得注意的是，**它的存在本身就是對「單一 ZMQ 側通道不足」的市場回應**：BTick 把「走 ROS 2 主題」的做法提升為第一級（甚至功能最完整）的協定，並把 Groot2 協定降級為相容模式，這正是「能用 ROS 2 主題就盡量用 ROS 2 主題」的具體體現。

### 4.4 其他替代路徑

- **Foxglove 面板**：`polymathrobotics/foxglove_extensions` 的 behavior-tree 面板（約 10 stars）直接訂閱 `nav2_msgs/msg/BehaviorTreeLog`，在瀏覽器中上色顯示節點狀態；它同時也可載入 `std_msgs/msg/String` 上的樹 XML[^foxglove_ext]。
- **Groot1Publisher**：有使用者在 2026 年打造了讓 BT.CPP v4 的樹能在舊版 Groot 1 中監看的橋接器，並稱其為 `Groot2Publisher` 的「直接替代品」[^groot1publisher]。
- **瀏覽器版編輯器**：有開發者釋出免費開源的瀏覽器版 BT.CPP 編輯器，並明言「它的定位是補充 Groot2，而非取代它」[^browser_editor]。

---

## 5. 架構成本的技術剖析

若把「異質側通道」的成本具體拆解，可歸納為下表：

| 面向 | ROS 2 原生（DDS/RMW） | Groot2 的 ZeroMQ 側通道 |
| --- | --- | --- |
| **發現** | 自動發現（DDS discovery），無需知道對方位址 | 需手動指定 IP 與埠（預設 1667/1668）[^groot2_publisher_h] |
| **工具鏈** | `ros2 topic list/echo`、`ros2 bag record`、RViz、Foxglove、PlotJuggler 皆可見 | 通用工具完全看不到[^plotjuggler_repo] |
| **錄製／重播** | rosbag2 原生支援 | 需另用 `.btlog`／`.json`，與系統錄製分離[^bt_tutorial11] |
| **安全性** | 可搭配 SROS2（認證、加密、存取控制） | 協定**無任何認證**，官方明確警告不可暴露於不受信任網路[^groot2_publisher_h] |
| **QoS** | 可協商可靠性、耐久性、歷史深度 | 無 QoS 概念 |
| **雙向互動** | service／action 可雙向 | ZMQ 請求—回應可雙向（中斷點、節點替換、錯誤注入）[^groot2_publisher_h] |
| **跨語言／無 ROS 環境** | 需 ROS 2 執行環境 | 可在完全沒有 ROS 的環境運作[^btcpp_repo] |
| **建置相依** | 隨 ROS 2 發行版 | 需額外連結 ZMQ，曾出現連結與符號問題[^btcpp_issue857][^btcpp_issue622] |
| **生命週期** | 節點與主題由 ROS 圖管理 | 綁定樹實例，換樹即斷線；多樹同埠不被支援[^groot_issue21][^groot_issue44] |

---

## 6. 為什麼 BT.CPP 仍選擇這條路？（設計者的正當理由）

公平地說，BT.CPP 的選擇並非疏漏，而是刻意的設計取捨：

1. **BT.CPP 是 ROS-agnostic 的函式庫**：它的目標客群包含遊戲、嵌入式系統、以及非 ROS 的工具鏈。若把監看機制綁死於 DDS，就會失去這些場景[^btcpp_repo][^bt_ros2_doc]。
2. **雙向互動無法用單向主題達成**：Groot2 的黑板檢視、中斷點、節點替換與錯誤注入，全都依賴 ZMQ 的請求—回應模式；純粹的 ROS 2 主題是單向的，無法回寫指令給執行中的樹[^groot2_publisher_h]。
3. **與 ROS 2 哲學其實不衝突**：BT.CPP 從未宣稱自己是「ROS 2 套件」；它是第三方函式庫，ROS 2 的 Nav2 與官方 BehaviorTree.ROS2 才是它的**使用者**。依照 ROS 2 的設計哲學，**責任在於「把它包進 ROS 2 的那一層」，而不是函式庫本身**。

而 Nav2 與官方 BehaviorTree.ROS2 實際上**已經在做這件事**：它們額外提供了 ROS 2 原生主題 `/behavior_tree_log`（型別 `nav2_msgs/msg/BehaviorTreeLog`）[^nav2_config_btn]，這正是「DDS 負責分散式可觀測性、ZMQ 負責深度互動除錯」的雙軌設計。

---

## 7. 若你要「完全遵守 ROS 2 哲學」，有哪些正規選項

```mermaid
flowchart TD
    Start{"需要行為樹監看<br/>且想遵守 ROS 2 哲學？"}
    Start --> Q1{"需要中斷點、黑板編輯、<br/>錯誤注入等雙向互動？"}
    Q1 -->|是| A1["保留 Groot2 + ZMQ<br/>但僅限開發期、綁定 127.0.0.1<br/>並同時發布 ROS 2 主題"]
    Q1 -->|否| Q2{"能否更換行為樹函式庫？"}
    Q2 -->|能| A2["改用 py_trees_ros<br/>原生 /snapshots 主題<br/>+ py_trees_ros_viewer"]
    Q2 -->|不能| Q3{"是否為 Nav2 生態？"}
    Q3 -->|是| A3["訂閱 /behavior_tree_log<br/>搭配 bt_tools 或 BTick<br/>或訂製 Foxglove 面板"]
    Q3 -->|否| A4["自行實作<br/>BT::StatusChangeLogger 子類別<br/>發布 ROS 2 主題"]
    A1 --> End["最務實：雙軌並行<br/>DDS 為生產路徑、ZMQ 為除錯路徑"]
    A2 --> End
    A3 --> End
    A4 --> End
```

具體建議如下：

1. **生產環境與記錄**：一律以 ROS 2 主題（如 `/behavior_tree_log`）為準，讓 rosbag2、Foxglove、PlotJuggler 等既有工具自然可見。
2. **實作缺口**：由於官方 BehaviorTree.ROS2 的 issue #83「缺乏 ROS 2 `StatusChangeLogger`」至今無人回應[^btros2_issue83]，**自行實作一個發布 ROS 2 主題的 logger 是社群目前最需要的貢獻**。
3. **深度除錯**：Groot2 的 ZMQ 通道保留為**開發期、單機**用途，並以 `bind_address` 限制為 `127.0.0.1`；Nav2 已透過 `enable_groot_monitoring`（預設 `false`）體現了此原則[^nav2_config_btn]。
4. **若真需要非 DDS 傳輸**：正規做法是實作或採用一套 **RMW**（如 `rmw_zenoh_cpp`），而非在應用層開側通道[^rmw_zenoh_tier1]。
5. **若要整合進既有儀表板**：**在 ROS 2 這一側發布原生主題**，而不是要求儀表板支援專有協定——這正是社群（bt_tools、BTick、Foxglove 面板）已經在做的事[^bt_tools][^btick][^foxglove_ext]。

---

## 8. 結論

回答最初的提問：**「異質側通道造成架構問題與額外成本」這件事，有沒有被討論或重視？**

**有，而且是在三個層次上都被正視：**

1. **設計哲學層**：ROS 2 官方設計文件 `design.ros2.org` 專門以〈ROS on ZeroMQ and Friends〉一文權衡過此事，並以「發現困難、黏著程式碼龐大、不適合軟即時、缺乏可驗證規格」為由，選擇了 DDS 加上 RMW 抽象層的路線[^ros_on_zmq][^ros_on_dds][^rmw_interface]。RMW 正是為「非 DDS 傳輸」預留的正規擴充點，日後也具體實現為 `rmw_zenoh_cpp`[^rmw_zenoh_tier1]。

2. **生態實務層**：社群以「橋接層」與「RMW 實作」兩種方式吸納異質傳輸（rosbridge、micro-ROS、zenoh 橋接、plotjuggler/foxglove bridge）[^rosbridge][^microros][^zenoh_ros2dds][^pj_bridge]。同時，你舉的 PlotJuggler 個案經過實證調查顯示：**社群從未要求 PlotJuggler 支援 Groot 協定**（相關 issue／PR 為 0 筆）[^plotjuggler_repo][^pj_official]，而是選擇在 ROS 2 端發布原生主題。

3. **個案層**：BT.CPP 的 ZMQ 側通道確實造成了可被記錄的摩擦（ZMQ 連結問題、`PublisherZMQ` 被移除、連線困惑、換樹斷線、多樹同埠 wontfix、官方缺 ROS 2 logger）[^btcpp_issue857][^btcpp_issue622][^btcpp_issue403][^groot_issue21][^groot_issue44][^btros2_issue83]。而社群的回應不是「要求改寫成 DDS」，而是自發長出多條「走 ROS 2 方式」的替代路徑：`py_trees_ros` 的原生 `/snapshots`[^pytrees_ros]、Bosch 的 `bt_tools` 直接訂閱 `/behavior_tree_log`[^bt_tools]、BTick 的 Nav2 主題模式[^btick]、以及 Foxglove 面板[^foxglove_ext]。

**然而，也要誠實指出：社群的主流態度是「容忍」而非「修正」。** 沒有任何公開討論串明確主張 BT.CPP 應把監看機制從 ZMQ 改成 DDS；維護者的立場是「BT.CPP 是 ROS-agnostic 的，ZMQ 是刻意的設計」，而使用者的立場則是「只要能在 ROS 2 這一側拿到主題就好」。這種「各退一步」的默契，正是目前生態的實際樣貌。

因此，作為 ROS 2 使用者的實務結論是：**把 Groot2 的 ZeroMQ 通道視為「開發期的選用除錯工具」，把 ROS 2 主題視為「生產與記錄的唯一真實來源」**；若需要工具支援，正確的方向是補上 ROS 2 端的原生主題發布器（這正是官方尚未填補的缺口），而不是要求通用儀表板去理解一套專有協定。

---

## 參考文獻

[^why_ros2]: Gerkey, B. (2022). Why ROS 2? *ROS 2 Design*. Retrieved 2026-11-27, from https://design.ros2.org/articles/why_ros2.html

[^ros_on_zmq]: Woodall, W. (2019). ROS on ZeroMQ and Friends. *ROS 2 Design*. Retrieved 2026-11-27, from https://design.ros2.org/articles/ros_with_zeromq.html

[^ros_on_dds]: Woodall, W. (2019). ROS on DDS. *ROS 2 Design*. Retrieved 2026-11-27, from https://design.ros2.org/articles/ros_on_dds.html

[^rmw_interface]: Thomas, D. (2017). ROS 2 middleware interface. *ROS 2 Design*. Retrieved 2026-11-27, from https://design.ros2.org/articles/ros_middleware_interface.html

[^changes_ros2]: Thomas, D. (2017). Changes between ROS 1 and ROS 2. *ROS 2 Design*. Retrieved 2026-11-27, from https://design.ros2.org/articles/changes.html

[^rmw_zenoh_tier1]: ros2. (n.d.). *Items to get rmw_zenoh to Tier-1 status* (Issue #265) [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw_zenoh/issues/265

[^zenoh_bench]: Zenoh. (2023, March 21). Comparing the Performance of Zenoh, MQTT, Kafka, and DDS. Retrieved 2026-11-27, from https://www.zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/

[^zenoh_ros2dds]: Eclipse Zenoh. (n.d.). *zenoh-plugin-ros2dds* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds

[^rosbridge]: RobotWebTools. (n.d.). *rosbridge_suite* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/RobotWebTools/rosbridge_suite

[^microros]: micro-ROS. (n.d.). *RMW implementation using Micro XRCE-DDS middleware* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/micro-ROS/rmw_microxrcedds

[^plotjuggler_repo]: PlotJuggler. (n.d.). *PlotJuggler* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/PlotJuggler/PlotJuggler

[^pj_official]: PlotJuggler. (n.d.). *pj-official-plugins* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/PlotJuggler/pj-official-plugins

[^pj_sdk]: PlotJuggler. (n.d.). *plotjuggler_sdk architecture* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/PlotJuggler/plotjuggler_sdk/blob/main/pj_plugins/docs/ARCHITECTURE.md

[^pj_bridge]: PlotJuggler. (n.d.). *plotjuggler_bridge* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/PlotJuggler/plotjuggler_bridge

[^groot2_publisher_h]: BehaviorTree.CPP. (n.d.). *groot2_publisher.h* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/include/behaviortree_cpp/loggers/groot2_publisher.h

[^bt_tutorial11]: BehaviorTree. (n.d.). *Tutorial 11: Groot2 real-time monitoring*. Retrieved 2026-11-27, from https://www.behaviortree.dev/docs/tutorial-basics/tutorial_11_groot2

[^btcpp_repo]: BehaviorTree. (n.d.). *BehaviorTree.CPP* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP

[^bt_ros2_doc]: BehaviorTree. (n.d.). *ROS 2 integration*. Retrieved 2026-11-27, from https://www.behaviortree.dev/docs/ros2_integration

[^btcpp_issue622]: BehaviorTree.CPP. (2023). *PublisherZMQ is never built* (Issue #622) [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP/issues/622

[^btcpp_issue857]: BehaviorTree.CPP. (2024). *Error compiling library with colcon build: undefined reference to zmq_ctx_term* (Issue #857) [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP/issues/857

[^btcpp_issue403]: BehaviorTree.CPP. (2022). *The Groot is not able to make connection with ROS!* (Issue #403) [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.CPP/issues/403

[^btros2_issue83]: BehaviorTree.ROS2. (2024). *No StatusChangeLogger for ROS2* (Issue #83) [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/BehaviorTree.ROS2/issues/83

[^groot_issue21]: Groot2. (2023). *Groot2 publisher connection requires tree instance and compile breakpoints* (Issue #21) [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/Groot2/issues/21

[^groot_issue44]: Groot2. (2024). *Feature request: multiple tree publishing on the same port* (Issue #44, wontfix) [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/BehaviorTree/Groot2/issues/44

[^nav2_config_btn]: Nav2. (n.d.). *Configuring the BT Navigator* (Rolling). Retrieved 2026-11-27, from https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_bt_navigator/

[^bt_tools]: Robert Bosch GmbH. (n.d.). *bt_tools* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/boschresearch/bt_tools

[^btick]: Fathey, S. (2026, October). BTick: an open-source tool for Behavior Tree monitoring and runtime control in ROS 2. *ROS Discourse*. Retrieved 2026-11-27, from https://discourse.ros.org/t/btick-an-open-source-tool-for-behavior-tree-monitoring-and-runtime-control-in-ros-2/59220

[^btick_release]: Fathey, S. (2026, November 23). [Release Announcement] BTick – New Release for ROS2. *ROS Discourse*. Retrieved 2026-11-27, from https://discourse.ros.org/t/release-announcement-btick-new-release-for-ros2/60178

[^btick_repo]: Fathey, S. (n.d.). *btick* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/SherifFathey/btick

[^btick_app]: Fathey, S. (n.d.). *btick_app* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/SherifFathey/btick_app

[^foxglove_ext]: Polymath Robotics. (n.d.). *foxglove_extensions: behavior-tree panel* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/polymathrobotics/foxglove_extensions

[^groot1publisher]: Kumar, V. (2026, March). Groot1Publisher: Visualize and Monitor BehaviorTree v4 trees in Groot 1. *ROS Discourse*. Retrieved 2026-11-27, from https://discourse.ros.org/t/groot1publisher-visualize-and-monitor-behaviortree-v4-trees-in-groot-1/52994

[^browser_editor]: Hoskins, A. (2026, November). Browser-based BehaviorTree.CPP editor with Nav2 import/export. *ROS Discourse*. Retrieved 2026-11-27, from https://discourse.ros.org/t/browser-based-behaviortree-cpp-editor-with-nav2-import-export-free-open-source/59508

[^pytrees_ros]: Stonier, D., & Castro, S. (n.d.). *py_trees_ros* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/splintered-reality/py_trees_ros

[^pytrees_msg]: splintered-reality. (n.d.). *BehaviourTree.msg* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/splintered-reality/py_trees_ros_interfaces/blob/devel/msg/BehaviourTree.msg

[^pytrees_behavior_msg]: splintered-reality. (n.d.). *Behaviour.msg* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/splintered-reality/py_trees_ros_interfaces/blob/devel/msg/Behaviour.msg

[^pytrees_viewer]: Stonier, D. (n.d.). *py_trees_ros_viewer* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/splintered-reality/py_trees_ros_viewer

[^rqt_py_trees]: stonier. (n.d.). *rqt_py_trees* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/stonier/rqt_py_trees
