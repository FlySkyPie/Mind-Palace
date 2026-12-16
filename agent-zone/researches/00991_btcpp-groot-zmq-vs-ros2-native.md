# 為什麼 BehaviorTree.CPP 選擇專有協定（ZeroMQ）與 Groot 通訊，而不用 ROS 2 原生機制？

> 檢索日期：2026-12-11。本文為獨立文件，所有背景知識均於文內說明。

---

## 摘要

BehaviorTree.CPP（以下簡稱 BT.CPP）在與其視覺化工具 Groot（v1）與 Groot2 溝通即時除錯資訊時，採用的是**自製的 ZeroMQ（以下簡稱 ZMQ）協定**：一個 TCP 上的請求／回應（REQ/REP）通訊埠（預設 1667）加上一個發布（PUB）通訊埠（預設 1668），而非 ROS／ROS 2 原生的 topic、service 或 action。

核心原因並非「技術上做不到」，而是**架構第一原則的選擇**：

1. **BT.CPP 本體被明確定義為「ROS-agnostic」**——它同時服務 ROS 1、ROS 2 與完全沒有 ROS 的場景（遊戲 AI、嵌入式、SmartSoft 等），因此其觀測／除錯通道不能綁定在 DDS 之上[^rosagnostic]。
2. **Groot 的互動模式是「有狀態、雙向」的**：不只是讀取狀態，還要能動態插入中斷點、注入故障、替換節點，這與 ROS 2 topic 的單向 pub/sub 模型不符，用 service 實作則較笨重[^groot2-tutorial]。
3. **ZMQ 是極輕量、零設定的行程間通訊（IPC）**，不需要 DDS 的探索（discovery）機制、IDL 編譯與 QoS 設定；狀態是直接寫入記憶體緩衝區，效率遠高於經由 DDS 序列化[^groot2pub-h]。
4. **除錯通道與執行中介層刻意解耦**：讓同一套協定能同時對應 BT.CPP 3.x／4.x，以及 ROS 1、ROS 2、非 ROS 三種執行環境[^groot-readme][^cmake]。

但這項選擇也付出了代價，且**官方從未留下任何一份正式解釋該設計決策的文件**——專案的 Q&A 討論中有人直接問「是否有文件說明為何選用 ZeroMQ？」，至今未獲維護者回答[^disc785]。實務上 Nav2 更曾因為 ZMQ 連線在動態切換行為樹時的問題，而移除了 live monitoring 功能[^nav2-3770]。

---

## 1. 背景：BehaviorTree.CPP 與 Groot 是什麼

- **BehaviorTree.CPP** 是一套 C++ 的行為樹（Behavior Tree）函式庫，主要用於機器人決策（deliberation），也可用於遊戲 AI 或取代有限狀態機[^btcpp-readme]。GitHub 上約 **4.3k stars**[^btcpp-gh]。
- **Groot（v1）** 是搭配 BT.CPP 的圖形化行為樹編輯器與即時監控工具，原始碼公開，約 **896 stars**[^groot-gh]。
- **Groot2** 是新一代 GUI，為**專有商業軟體**：GitHub 上的 `BehaviorTree/Groot2` 倉庫僅發布 release notes、changelog 與 issue tracker，不含原始碼，約 **64 stars**[^groot2-gh][^groot2-page]。它提供免費（監控上限 20 個節點、無中斷點／故障注入）與 PRO（浮動授權，€590／年）兩級方案[^groot2-page]。

BT.CPP 官網對自身定位的原文是：

> "The main library is ROS-agnostic, but we provide seamless ROS2 integration."
> （主函式庫與 ROS 無關，但我們提供無縫的 ROS 2 整合。）[^rosagnostic]

而 README 亦寫道：

> "Even if our main use-case is robotics, you can use this library to build AI for games, or to replace Finite State Machines."
> （即使主要用途是機器人，你也可以用它打造遊戲 AI，或取代有限狀態機。）[^btcpp-readme]

---

## 2. 這條「專有協定」實際上長什麼樣

### 2.1 傳輸層與通訊埠

BT.CPP 的 `Groot2Publisher` 類別原始碼註解寫得非常直白：

> "An inter-process communication mechanism allows the two processes to communicate through a TCP port. The user should provide the port to be used in the constructor. The publisher binds two ports: server_port and server_port + 1."
> （一個行程間通訊機制讓兩個行程透過 TCP 埠溝通。使用者在建構時提供要用的埠。此發布器會綁定兩個埠：server_port 與 server_port + 1。）[^groot2pub-h]

它繼承自 `StatusChangeLogger`，並建立兩個 ZMQ socket[^groot2pub-cpp]：

| Socket | ZMQ 型別 | 用途 | 預設埠 |
|---|---|---|---|
| `server` | `ZMQ_REP` | 請求／回應：取得整棵樹、節點狀態、黑板、hook 操作 | 1667 |
| `publisher` | `ZMQ_PUB` | 發布中斷點觸發通知與心跳 | 1668（= server_port + 1） |

建構子簽章如下[^groot2pub-h]：

```cpp
// 監聽所有網路介面
Groot2Publisher(const BT::Tree& tree, unsigned server_port = 1667);

// 可指定綁定介面（如 "127.0.0.1"、"eth0"、"*"）
Groot2Publisher(const BT::Tree& tree, unsigned server_port,
                const std::string& bind_address);
```

### 2.2 協定格式：自製二進位標頭，不是 Protobuf

`groot2_protocol.h` 開頭的註解說明了訊息格式：

> "All the messages exchange with the BT executor are multipart ZMQ request-replies. The first part of the request and the reply have fixed size... The request and reply must have the same value of the fields: request_id, request_type, protocol_id."
> （所有與 BT 執行器交換的訊息都是 multipart 的 ZMQ 請求／回應。請求與回應的第一部分為固定長度……雙方必須在 request_id、request_type、protocol_id 三個欄位上一致。）[^groot2proto-h]

- **請求標頭 6 bytes**：`uint32_t unique_id` + `uint8_t protocol` + `uint8_t type`
- **回應標頭 22 bytes**：再加上 16 bytes 的 `TreeUniqueUUID`
- **協定版本**：`kProtocolID = 2`
- **負載**：黑板與 hook 以 JSON（經 nlohmann/json）序列化[^groot2proto-h]

請求類型枚舉（節錄）[^groot2proto-h]：

| 枚舉值 | 字元 | 意義 |
|---|---|---|
| `FULLTREE` | `T` | 取得整棵樹的 XML 定義 |
| `STATUS` | `S` | 取得所有節點狀態 |
| `BLACKBOARD` | `B` | 取得黑板內容 |
| `HOOK_INSERT` / `HOOK_REMOVE` | `I` / `R` | 插入／移除 hook（中斷點） |
| `BREAKPOINT_REACHED` | `N` | 通知 Groot 已到達中斷點 |
| `BREAKPOINT_UNLOCK` | `U` | 由 Groot 解除中斷點 |
| `TOGGLE_RECORDING` / `GET_TRANSITIONS` | `r` / `t` | 開始／停止錄製、取得狀態轉移 |

### 2.3 互動流程

```mermaid
sequenceDiagram
    participant BT as "BT.CPP 執行器 (Groot2Publisher)"
    participant G as "Groot2 GUI"

    Note over BT,G: 傳輸：TCP 上的 ZeroMQ（無認證）
    G->>BT: ZMQ_REQ  FULLTREE（埠 1667）
    BT-->>G: 樹狀結構 XML + TreeNodesModel
    loop 週期性輪詢
        G->>BT: ZMQ_REQ  STATUS / BLACKBOARD
        BT-->>G: 節點狀態緩衝區 / 黑板 JSON
    end
    G->>BT: ZMQ_REQ  HOOK_INSERT（設定中斷點）
    Note over BT: 節點被 tick 時觸發 hook
    BT-)G: ZMQ_PUB  BREAKPOINT_REACHED（埠 1668）
    G->>BT: ZMQ_REQ  BREAKPOINT_UNLOCK（替換該節點回傳值）
```

值得注意的實作細節：狀態並非逐一序列化，而是先配置好緩衝區，再以**直接記憶體寫入**更新（`status_buffermap` 對應節點 UID 到緩衝區位移），hook 被觸發時才透過 PUB socket 送出通知[^groot2pub-cpp]。

---

## 3. 為什麼不用 ROS 2 原生機制？六個關鍵原因

### 3.1 ROS-agnostic 是第一原則（架構決定論）

這是最根本的原因。BT.CPP 的核心函式庫**完全不依賴 ROS**，Groot 發布器被編譯在核心函式庫內（由 CMake 選項 `BTCPP_GROOT_INTERFACE` 控制，預設為 `ON`），而不是放在 ROS 2 的橋接層[^cmake]：

```cmake
option(BTCPP_GROOT_INTERFACE "Add Groot2 connection. Requires ZeroMQ" ON)
```

換言之，若監控改用 DDS topic，就等於強迫所有使用者——包含遊戲、嵌入式與非 ROS 專案——都必須引入整套 ROS 2 middleware。這與專案定位直接衝突[^rosagnostic]。想完全移除 ZMQ 依賴時，只要 `cmake -DBTCPP_GROOT_INTERFACE=OFF` 即可[^cmake]。

### 3.2 ZMQ 是輕量、零設定的 IPC，DDS 是重量級 middleware

ZMQ 是一套「訊息 socket 函式庫」，不是完整的 middleware：沒有探索協定、沒有 IDL 編譯器、沒有 DDS domain participant、沒有複雜的 QoS 設定。相較之下，ROS 2 的 DDS 具備自動探索與豐富 QoS，這些對「本機除錯通道」而言是過度的[^groot2pub-h][^groot2pub-cpp]。諷刺的是，DDS 探索本身正是 BT.CPP 在 ROS 2 下的一項已知效能痛點：維護者曾在 issue 中表示「很多 Action Client 的樹建立起來很慢，原因就是 DDS（探索）」[^issue550]。

### 3.3 需要雙向、有狀態的互動式除錯

ROS 2 topic 是單向的 pub/sub。Groot 需要的不只是讀取，還包括**反向控制**：插入中斷點、注入故障、執行期替換節點。官方教學明列 `Groot2Publisher` 的能力[^groot2-tutorial]：

> - Sends the entire tree structure to Groot2...
> - Periodically updates the status of the individual Nodes (RUNNING, SUCCESS, FAILURE, IDLE).
> - Sends the value of the blackboard(s)...
> - **Allows Groot2 to insert breakpoints, perform a Node substitution or fault injection.**

ZMQ 的 REQ/REP 加 PUB 混合模式，天生就能同時承載「讀」與「寫回」兩種語意，比用 ROS 2 service 為每個操作各開一個介面來得直接。

### 3.4 效能：直接記憶體寫入 vs. DDS 序列化

節點狀態存放在預先配置的位元組陣列中，以指標直接寫入（`*(_p->status_buffermap.at(node.UID())) = status;`）[^groot2pub-cpp]。若走 DDS topic，每次更新都得經過型別支援（type support）與序列化堆疊，對高頻狀態輪詢而言並不划算。

### 3.5 跨中介層與跨版本的相容性

同一套 ZMQ 協定可同時服務 BT.CPP 3.x（ROS 1 時代）與 4.x[^groot2-3x4x]、ROS 1、ROS 2 以及完全無 ROS 的環境。維護者也直接闡明過這種解耦哲學，例如在 Groot2 issue 中回應「是否能把中斷點寫進 XML」時說：「I am not sure about this. The idea is that your executor should be agnostic and don't know beforehand about Groot.」（我不確定。我的想法是，你的執行器應該保持中立，不該事先知道 Groot 的存在。）[^groot2-issue21]

### 3.6 除錯通道與商業產品的耦合考量

Groot2 GUI 是專有商業軟體[^groot2-page]。把監控協定設計成與 ROS 無關的獨立態樣，使這個 GUI 產品能跨作業系統（Windows x86_64、Linux x86_64、Linux aarch64 AppImage）與跨中介層銷售，不受限於任何機器人 middleware 生態[^groot2-page]。

---

## 4. 批判性反思：這些理由的另一面

一份誠實的報告不能只列舉支持論點。以下幾點是這個設計的代價與反證。

### 4.1 官方從未留下正式的設計決策文件

BT.CPP 的 Q&A 討論 #785 標題即為〈zeromq〉，內文直接問：

> "Is there documentation about the design decision to use zeromq? Is it an optional dependency? Where is zeromq used?"[^disc785]

**維護者並未回答**；唯一的回覆來自另一位社群成員，說明 ZMQ 是連接 Groot 所需、但可透過編譯選項關閉[^disc785]。這意味著：本文歸納的原因，部分是**從程式碼與架構反推**，而非維護者的明文宣告。讀者應據此調整對「官方理由」的信任程度。

### 4.2 ZMQ 的單一實例限制曾造成實務痛點

Nav2 曾嘗試在 ROS 2 中整合 Groot，但遭遇問題。Nav2 維護者 Steve Macenski 在 Groot 相關 issue 中表示：

> "This is a known issue with Groot, that it only allows a single instance per process. I'd welcome a PR to help resolve this..."[^nav2-2406]

以及後續：

> "We have dropped live groot BT monitoring some time ago due to challenges with dynamically switching BTs with the zeromq connection. It is not a feature we have anymore in Humble/Iron/Rolling."[^nav2-3770]

換言之，ZMQ 通道在「動態切換行為樹」這個情境下相當脆弱，最終導致 Nav2 移除了該功能。這正是「自製協定」相對「原生機制」所承擔的維護成本。

### 4.3 安全性是明顯弱點

`Groot2Publisher` 標頭本身即發出警告：

> "SECURITY: the protocol has no authentication. Any client that can reach these ports can read the tree and its blackboards, and can insert hooks (breakpoints) that replace the result of a node, changing how the tree executes. Do not expose them to untrusted networks; use the bind_address argument to restrict the interface they listen on."[^groot2pub-h]

後續專案補上了 `bind_address` 建構子[^pr1251]，並修補了 `HOOK_INSERT` 處理器的越界讀取[^pr1170]與巢狀 JSON 造成的堆疊溢位[^pr1274]。DDS／ROS 2 原生生態提供較成熟的網路隔離、DDS Security 與權限模型，這是自製協定難以比擬的。

### 4.4 「無法用 rosbag 記錄」是社群公認的取捨

在 Robotics Stack Exchange 的一則問答中，提問者關切 Groot 如何連接運行中的行為樹，回答者 Carl D 指出：

> "For the second question, either Groot needs to be ported to ROS2, or we need to add the ZeroMQ publisher to the navigation 2 behavior tree. I would personally rather see Groot ported to ROS2, because I believe it would be beneficial to be able to capture the behavior tree messages in a Rosbag."[^se94813]

最終採行的是「加入 ZMQ 發布器」這條路[^se94813]，代價就是行為樹訊息無法直接進入 ROS 2 的記錄工具鏈。

### 4.5 開源與專有的張力

BT.CPP 本體與 Groot（v1）原始碼公開，但 Groot2 GUI 為專有軟體[^groot2-gh][^groot2-page]。協定由開源函式庫實作、卻主要服務一個商業 GUI，這種安排使得「為何不用標準機制」的討論，本質上不只關乎技術，也關乎產品策略。

---

## 5. 對照表：自製 ZMQ 協定 vs. ROS 2 原生機制

| 面向 | 自製 ZMQ 協定（現行） | 假設改用 ROS 2 topic／service |
|---|---|---|
| 依賴 | 核心函式庫僅需 ZMQ，可完全關閉[^cmake] | 所有使用者被迫引入 ROS 2／DDS 堆疊 |
| 適用範圍 | ROS 1、ROS 2、無 ROS[^rosagnostic] | 僅 ROS 2 |
| 設定複雜度 | 指定一個通訊埠即可[^groot2pub-h] | 需 DDS domain、QoS、topic 命名等 |
| 雙向控制 | REQ/REP 天然支援中斷點、故障注入[^groot2-tutorial] | topic 單向；需另開 service 或 action |
| 效能 | 直接記憶體寫入緩衝區[^groot2pub-cpp] | 需型別支援與序列化；DDS 探索有成本[^issue550] |
| 工具鏈整合 | 無法直接進 rosbag[^se94813] | 可直接被 rosbag / `ros2 topic echo` 觀測 |
| 安全性 | 無認證，須手動限制綁定介面[^groot2pub-h][^pr1251] | 可搭配 DDS Security、網路隔離 |
| 生態相容 | 同一協定跨 BT.CPP 3.x／4.x[^groot2-3x4x] | 需隨 ROS 發行版更新 |
| 動態切換行為樹 | 已知脆弱，Nav2 因此移除功能[^nav2-3770] | 機制本身較中立，但仍需自行設計 |

---

## 6. 結論

BehaviorTree.CPP 不用 ROS 2 原生機制與 Groot 通訊，**不是因為做不到，而是因為不想被單一中介層綁死**。它的核心取捨是：

1. **可攜性優先於生態整合**：以 ZMQ 這個輕量 IPC 換取對 ROS 1、ROS 2 與非 ROS 場景的通用性[^rosagnostic][^cmake]。
2. **互動式除錯的雙向性**：中斷點、故障注入、節點替換需要反向控制通道，ZMQ 的 REQ/REP + PUB 剛好契合[^groot2-tutorial]。
3. **追求極簡與低負擔**：不引入 DDS 的探索、IDL 與 QoS 複雜度[^groot2pub-h][^issue550]。

代價則是：安全性薄弱[^groot2pub-h]、無法直接進 rosbag[^se94813]、以及動態切換行為樹時的脆弱性[^nav2-3770]。

最後必須強調：**維護者從未正式書面說明這項設計決策**（討論 #785 的提問至今未獲回答[^disc785]），因此本文的因果歸納部分是基於程式碼、官方教學與社群討論的合理推論，而非官方立場的轉述。

---

## 參考文獻

[^rosagnostic]: BehaviorTree. (n.d.). *BehaviorTree.CPP — Make your robot smarter*. Retrieved 2026-12-11, from https://www.behaviortree.dev/

[^btcpp-readme]: BehaviorTree. (n.d.). *README.md — BehaviorTree/BehaviorTree.CPP*. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/README.md

[^btcpp-gh]: BehaviorTree. (n.d.). *BehaviorTree/BehaviorTree.CPP* [Computer software]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP

[^groot-gh]: BehaviorTree. (n.d.). *BehaviorTree/Groot* [Computer software]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/Groot

[^groot2-gh]: BehaviorTree. (n.d.). *BehaviorTree/Groot2* [Computer software]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/Groot2

[^groot-readme]: BehaviorTree. (n.d.). *README.md — BehaviorTree/Groot*. Retrieved 2026-12-11, from https://github.com/BehaviorTree/Groot/blob/master/README.md

[^groot2-page]: BehaviorTree. (n.d.). *Groot2 — Behavior Tree Editor and Monitor*. Retrieved 2026-12-11, from https://www.behaviortree.dev/groot

[^groot2pub-h]: BehaviorTree. (n.d.). *groot2_publisher.h — BehaviorTree/BehaviorTree.CPP*. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/include/behaviortree_cpp/loggers/groot2_publisher.h

[^groot2proto-h]: BehaviorTree. (n.d.). *groot2_protocol.h — BehaviorTree/BehaviorTree.CPP*. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/include/behaviortree_cpp/loggers/groot2_protocol.h

[^groot2pub-cpp]: BehaviorTree. (n.d.). *groot2_publisher.cpp — BehaviorTree/BehaviorTree.CPP*. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/src/loggers/groot2_publisher.cpp

[^groot2-tutorial]: BehaviorTree. (n.d.). *Groot2 Integration — BehaviorTree.CPP Tutorials*. Retrieved 2026-12-11, from https://www.behaviortree.dev/docs/tutorial-basics/tutorial_11_groot2

[^cmake]: BehaviorTree. (n.d.). *CMakeLists.txt — BehaviorTree/BehaviorTree.CPP*. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/blob/master/CMakeLists.txt

[^disc785]: VWY-github, & nerudaj. (2024, March 14). *zeromq* [Online discussion post]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/discussions/785

[^groot2-issue21]: Faconti, D. (2023, June 21). *Groot2 publisher connection requires tree instance and compile breakpoints* [Issue comment]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/Groot2/issues/21

[^groot2-3x4x]: BehaviorTree. (n.d.). *Groot2 — Compatible with both BT.CPP 3 and 4*. Retrieved 2026-12-11, from https://www.behaviortree.dev/groot

[^issue550]: Faconti, D. (2023, April 18). *Performance optimisations for big trees* [Issue comment]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/issues/550

[^pr1251]: Faconti, D. (2026, October 24). *Groot2Publisher: add a constructor that takes the bind address* [Pull request]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/pull/1251

[^pr1170]: BehaviorTree. (2026, July 16). *fix out-of-bounds read in Groot2 hook insert handler* [Pull request]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/pull/1170

[^pr1274]: BehaviorTree. (2026, October 31). *fix stack overflow on nested JSON in JsonToInteger and fromJson* [Pull request]. Retrieved 2026-12-11, from https://github.com/BehaviorTree/BehaviorTree.CPP/pull/1274

[^nav2-2406]: Macenski, S. (2021, June 14). *ROS Galactic groot monitoring* [Issue comment]. Retrieved 2026-12-11, from https://github.com/ros-navigation/navigation2/issues/2406

[^nav2-3770]: Macenski, S. (2023, August 23). *Issues with Monitoring using Groot in ROS2 Navigation* [Issue comment]. Retrieved 2026-12-11, from https://github.com/ros-navigation/navigation2/issues/3770

[^nav2-docs]: Nav2. (n.d.). *Configuring the BT Navigator*. Retrieved 2026-12-11, from https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_bt_navigator/

[^se94813]: Jorge, Carl D., & denuwan. (2020, February 20). *Groot: how finds models? how connects to running BT?* [Online forum post]. Retrieved 2026-12-11, from https://robotics.stackexchange.com/questions/94813/groot-how-finds-models-how-connects-to-running-bt
