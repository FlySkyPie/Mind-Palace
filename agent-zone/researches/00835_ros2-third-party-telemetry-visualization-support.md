# ROS 2 體系對第三方程式遙測與視覺化的支援設計

## 摘要

本報告探討一個具體問題：**在 ROS 2（Robot Operating System 2）體系中，若存在一個不屬於 ROS 2 生態的第三方程式，想要對系統進行遙測（telemetry，泛指狀態蒐集、數據記錄、效能監控）或視覺化（visualization，泛指圖形化呈現感測器與狀態資料），ROS 2 的架構本身是否提供了相應的設計來支援這種用例？**

結論是肯定的，而且支援並非事後補丁，而是**架構層級的設計決策**。ROS 2 自設計之初即以 DDS（Data Distribution Service，資料分散式服務）作為底層中介軟體，並透過 RMW（ROS Middleware，ROS 中介軟體介面）抽象層解耦，使得「ROS 2 節點」與「非 ROS 2 程式」在網路層面可以互為對等節點[^rosondds][^rmw]。在此基礎之上，ROS 2 社群另外提供多層次的整合管道：從最底層的原生 DDS 訂閱、中層的 WebSocket 橋接器（rosbridge_suite、foxglove_bridge）、外掛式 GUI 擴充（RViz2、rqt）、記錄與離線分析格式（rosbag2、MCAP），到工業與廣域網路互通方案（Zenoh、Integration Service、OPC UA）。這些管道共同構成了本報告所稱的「第三方遙測與視覺化支援體系」。

本報告先回顧 ROS 2 的架構設計，再逐一說明各層支援機制，最後以表格比較其適用場景與取捨，並針對實際導入給出建議。

---

## 1. 問題背景與範圍界定

### 1.1 什麼是「第三方程式」

在本報告語境中，「第三方程式」指**不是以 ROS 2 客戶端函式庫（rclcpp、rclpy 等）撰寫、也不被編譯為 ROS 2 節點**的軟體，例如：

- 以 Python、JavaScript、Rust 撰寫的獨立儀表板或監控程式
- 工業 SCADA（Supervisory Control and Data Acquisition，監督控制與資料擷取）系統
- 既有的資料庫、時序資料庫或可觀測性平台
- 瀏覽器中的網頁應用程式

這些程式的共同需求是：**取得 ROS 2 系統中的資料（遙測），或把資料畫出來（視覺化），但不想被綁死在 ROS 2 的程式框架上。**

### 1.2 遙測與視覺化在此語境下的意涵

- **遙測**：週期性擷取主題（topic）上的訊息、記錄封包與時間戳、量測頻率／頻寬／延遲、收集診斷（diagnostics）與追蹤（tracing）事件。
- **視覺化**：將上述資料以圖表、3D 場景、儀表板、時間軸等形式呈現，供人判讀。

兩者的技術前提相同：**必須先能「連上」ROS 2 的資料流，並且能「解讀」其資料格式。** 因此本報告的核心，即是探討 ROS 2 在「連線」與「解讀」兩件事上提供了哪些設計。

---

## 2. ROS 2 的架構設計回顧

### 2.1 分層架構與 RMW 抽象層

ROS 2 的軟體堆疊可分為數層[^rmw]：

```mermaid
flowchart TB
    A["使用者程式<br/>(rclcpp / rclpy / 第三方)"]
    B["ROS 客戶端函式庫<br/>(rcl)"]
    C["中介軟體介面 RMW<br/>(rmw)"]
    D1["DDS 適配層 1"]
    D2["DDS 適配層 2"]
    D3["DDS 適配層 3"]
    E1["DDS 實作 1<br/>(Fast DDS)"]
    E2["DDS 實作 2<br/>(Cyclone DDS)"]
    E3["DDS 實作 3<br/>(RTI Connext)"]
    A --> B --> C
    C --> D1 --> E1
    C --> D2 --> E2
    C --> D3 --> E3
```

關鍵在於 **RMW 抽象層**：它定義了一組 C 語言函式介面，讓 ROS 2 上層不必綁定特定 DDS 廠商[^rmw]。執行時透過環境變數 `RMW_IMPLEMENTATION` 選擇實作[^rosondds]。這個設計的直接後果是：**ROS 2 在網路上傳輸的內容就是標準的 DDS／RTPS 流量**，任何講 DDS 的程式都能與之溝通。

### 2.2 節點、主題、服務與動作

ROS 2 的計算單元是**節點（node）**，節點是「ROS 2 圖（graph）的參與者」[^aboutnodes]。節點之間有三種通訊樣式[^interfaces]：

| 樣式 | 語意 | 底層 |
|---|---|---|
| 主題（Topic） | 單向、非同步發布／訂閱 | DDS Topic + DataWriter/DataReader |
| 服務（Service） | 請求／回應，雙向 | 可靠 DDS 發布訂閱 + 約定 |
| 動作（Action） | 長時間任務，含進度回饋、可取消 | 由 3 個服務 + 2 個主題組合而成 |

其中**主題是遙測與視覺化最主要的資料來源**，因為感測器資料與狀態幾乎都以主題形式週期性發布。

### 2.3 QoS：資料流可被外部程式精確匹配的關鍵

QoS（Quality of Service，服務品質）是 ROS 2 用來調整通訊行為的機制，直接對應 DDS 的 QoS[^qos]。主要政策包括：

| 政策 | 選項 | 意義 |
|---|---|---|
| Reliability | Reliable / Best effort | 保證送達 vs. 低延遲優先 |
| Durability | Transient local / Volatile | 保留給晚加入者 vs. 不保留 |
| History / Depth | Keep last(N) / Keep all | 樣本儲存策略 |
| Deadline | 時間長度 | 兩次發布的最大間隔 |
| Lifespan | 時間長度 | 訊息有效期限 |
| Liveliness / Lease | 自動 / 手動 | 發布者存活偵測 |

**相容性模型**是重點：訂閱方「請求（request）」一組最低 QoS，發布方「提供（offer）」一組最高 QoS，只有在每一項政策都滿足 request ≤ offer 時連線才會成立；不相容時**不會報錯，只會靜默地不連線**[^qos]。

這對第三方程式有兩個直接意涵：

1. **好消息**：外部程式只要正確設定 QoS，就能與 ROS 2 節點建立標準 DDS 連線。
2. **陷阱**：若 QoS 不匹配，外部程式會「連上了卻收不到資料」，且不會有明顯錯誤。例如 ROS 2 發布方用 Best effort，外部訂閱方若要求 Reliable 就會失敗。

### 2.4 Domain ID 與探索機制

**Domain ID** 是 ROS 2 的網路隔離單位，對應 DDS Domain ID，由環境變數 `ROS_DOMAIN_ID` 指定，預設為 0[^domainid]。同網域節點才會互相探索與通訊。跨平台安全範圍一般建議 0–101[^domainid]。每個 DDS participant 佔用 2 個 UDP 埠，因此單機執行過多程序可能造成埠衝突[^domainid]。

**探索（discovery）** 方面，ROS 2 採用 DDS 的分散式探索，**沒有中央 master**（與 ROS 1 不同）[^discovery]。可透過環境變數調整範圍[^discovery2]：

- `ROS_AUTOMATIC_DISCOVERY_RANGE`：`SUBNET`（預設）、`LOCALHOST`、`OFF`
- `ROS_STATIC_PEERS`：以逗號分隔的 IP 清單，繞過 multicast 直接點對點
- Fast DDS Discovery Server：集中式探索伺服器，適用於不支援 multicast 的網路或大規模系統

**這對第三方程式非常重要**：外部程式只要能加入同一個 domain、通過同樣的探索機制被發現，就成為 ROS 2 圖中的一個對等節點，不需要任何 ROS 2 安裝。

---

## 3. 支援第三方程式遙測與視覺化的機制

ROS 2 對第三方程式提供的支援可歸納為六條路徑，依「耦合程度」由低到高排列如下。

```mermaid
flowchart LR
    subgraph L1["低耦合 / 無 ROS 依賴"]
        A["原生 DDS 訂閱"]
        B["MCAP 離線檔案"]
    end
    subgraph L2["中耦合 / 橋接器"]
        C["rosbridge_suite"]
        D["foxglove_bridge"]
    end
    subgraph L3["高耦合 / 程序內外掛"]
        E["RViz2 / rqt 外掛"]
        F["Zenoh / 工業協定橋接"]
    end
    L1 --> L2 --> L3
```

### 3.1 途徑 A：原生 DDS／RTPS 訂閱（最底層、零 ROS 依賴）

因為 ROS 2 線路上就是標準 DDS／RTPS，**非 ROS 程式可以直接使用原生 DDS 函式庫訂閱 ROS 2 主題**[^rosondds]。設計文件明確表達了這個意圖：

> ROS 2 would provide a ROS 1 like interface on top of DDS which hides much of the complexity of DDS for the majority of ROS users, but then separately provides access to the underlying DDS implementation for users that have extreme use cases or need to integrate with other, existing DDS systems.[^rosondds]

實作要點：

1. 用任一 DDS 實作（eProsima Fast DDS、Eclipse Cyclone DDS、RTI Connext）建立 DomainParticipant，加入相同的 **Domain ID**。
2. **主題名稱對應**：ROS 2 的 `/camera/image_raw` 對應到同名 DDS Topic。
3. **型別對應**：ROS `.msg` 會被轉為 DDS IDL，需理解其 IDL 表示，或使用動態型別探索。
4. **QoS 匹配**：如 2.3 節所述，必須設定相容的 QoS。
5. **CDR 反序列化**：ROS 2 使用 OMG CDR 序列化，需以 Fast CDR 或由 IDL 產生的程式碼解碼。

ROS 2 官方 demo 套件 `demo_nodes_cpp_native` 示範如何在 ROS 2 程式內取得原生 DDS 控制代碼；非 ROS 程式則更單純，只使用 DDS API[^rosondds]。

- **優點**：零 ROS 依賴、效能最佳、無中介程序。
- **缺點**：需自行處理 IDL 與 CDR，實作門檻最高；型別變更時需重新產生程式碼。

### 3.2 途徑 B：WebSocket 橋接器

若第三方程式是網頁或桌面 GUI，最實務的做法是透過橋接器，把 ROS 2 的資料轉為 Web 友善的協定。

#### 3.2.1 rosbridge_suite

`rosbridge_suite` 是 ROS 2 的 meta-package，提供**以 JSON 為基礎的 API**，讓任何客戶端（瀏覽器、行動 App、桌面程式）能發布／訂閱主題、呼叫服務與操作動作，而無需成為原生 ROS 節點[^rosbridge]。套件包含：

| 套件 | 功能 |
|---|---|
| `rosbridge_library` | 接收 JSON 字串並控制 ROS 發布／訂閱／服務 |
| `rosbridge_server` | 提供 WebSocket 伺服器，預設埠 **9090**[^port9090] |
| `rosapi` | 取得 meta 資訊（主題清單、參數等）的服務 |

協定規格為 **v2.1.0**，定義於倉庫的 `ROSBRIDGE_PROTOCOL.md`[^rosproto]。訊息為含 `op` 欄位的 JSON 物件，可選 `id` 做請求回應配對，且**與傳輸層無關**。支援的操作分三類：

- 主題：`advertise`、`unadvertise`、`publish`、`subscribe`、`unsubscribe`
- 服務：`advertise_service`、`call_service`、`service_response`
- 動作：`advertise_action`、`send_action_goal`、`cancel_action_goal`、`action_feedback`、`action_result`

v2.1.0 起支援顯式 QoS 欄位（`history`、`depth`、`reliability`、`durability`、`deadline`、`lifespan`）[^rosproto]。資料編碼除 JSON 外，另有 Base64（縮減位元組陣列約 60%）、CBOR、CBOR-RAW 與實驗性 PNG[^rosproto]。大型訊息可透過 `fragment` 分片重組[^rosproto]。

官方列出的客戶端函式庫包含[^rosbridge]：

| 客戶端 | 語言 | 倉庫 |
|---|---|---|
| roslibjs | JavaScript | https://github.com/RobotWebTools/roslibjs |
| jrosbridge | Java | https://github.com/WPI-RAIL/jrosbridge |
| roslibpy | Python | https://github.com/gramaziokohler/roslibpy |
| roslibrust | Rust | https://github.com/Carter12s/roslibrust |

採用 rosbridge 的視覺化工具包含 Webviz、Foxglove Studio、Lichtblick、ROSboard，以及 Robot Web Tools 旗下的 ros2djs（2D）與 ros3djs（3D）[^rosbridge]。

倉庫狀態：**約 1.3k stars**、595 forks，協定 v2.1.0，支援 Humble／Jazzy／Rolling，品質等級 Quality Level 3，BSD-3-Clause 授權[^rosbridge]。

#### 3.2.2 foxglove_bridge

`foxglove_bridge` 是**以 C++ 撰寫的高效能 WebSocket 橋接器**，目的在低延遲、低資源佔用[^foxglovebridge]。ROS 2 版本位於 `foxglove-sdk` monorepo 的 `ros/src/foxglove_bridge`，預設埠 **8765**[^port8765]。

它採用 **Foxglove WebSocket 協定**（子協定 `foxglove.websocket.v1`），規格原位於 `foxglove/ws-protocol`，但該倉庫已於 **2025-08-05 封存**，官方改推 Foxglove SDK[^wsproto]。協定在握手後由伺服器送出 Server Info 宣告能力，之後以 JSON 文字訊息做控制（訂閱、廣告、參數、服務呼叫、連線圖、資產取得），以二進位訊息傳資料酬載[^wsproto]。

伺服器可宣告的能力包括 `clientPublish`、`parameters`、`parametersSubscribe`、`time`、`services`、`connectionGraph`、`assets`[^wsproto]。支援的 schema 格式涵蓋 ROS 2 `.msg`、ROS 2 `.idl`、Protobuf、FlatBuffers、JSON、OMG IDL[^foxglovebridge]。

**foxglove_bridge 與 rosbridge 的比較**[^foxglovebridge]：

| 面向 | foxglove_bridge | rosbridge |
|---|---|---|
| 實作語言 | C++ | Python |
| 效能 | 高，低負擔 | 高頻主題與大訊息時受限 |
| Schema 格式 | JSON、Protobuf、FlatBuffers、ROS 2 `.msg`／`.idl`、OMG IDL | 僅 ROS msg |
| 圖形內省 | 支援 | 不支援 |
| 參數 | 取得／設定／訂閱 | 不支援 |
| 服務 | 完整支援 | 有限 |
| 客戶端發布 | 支援 | 不支援 |
| 資產取得 | 支援（URDF、mesh） | 不支援 |
| 預設埠 | 8765 | 9090 |

Foxglove 官方明確建議**不要再使用 rosbridge**，理由是 foxglove_bridge 更快、能力更廣[^foxglovebridge]。

### 3.3 途徑 C：程序內外掛擴充（RViz2、rqt）

若第三方程式本身希望「寄生」在 ROS 2 既有 GUI 之內，ROS 2 提供了外掛架構。

#### 3.3.1 RViz2 外掛

RViz2 基於 ROS 2 的 **pluginlib** 動態載入機制，可在執行期載入／卸載擴充類別[^rvizplugin]。五種擴充點：

| 外掛類型 | 基底類別 | 用途 |
|---|---|---|
| Display | `rviz_common::Display` 或 `RosTopicDisplay<MsgT>` | 新增 3D 視覺化型別 |
| Panel | `rviz_common::Panel` | 新增可停靠的 Qt 面板 |
| Tool | `rviz_common::Tool` | 新增滑鼠／鍵盤互動工具 |
| View Controller | `rviz_common::ViewController` | 自訂攝影機控制 |
| Frame Transformer | `rviz_common::transformation::FrameTransformer` | 自訂座標轉換後端 |

機制要點[^rvizplugin]：

1. 定義基底類別（如 `rviz_common::Display`）。
2. 實作衍生類別，並以 `PLUGINLIB_EXPORT_CLASS` 註冊。
3. 提供 `plugin_description.xml` 描述檔。
4. 於 CMakeLists.txt 使用 `pluginlib_export_plugin_description_file()` 使其可被探索。

對遙測／視覺化外掛特別實用的是 **Panel**：開發者可在面板內自行建立 ROS 2 訂閱者、發布者或服務客戶端，等於在 RViz 中嵌入自訂監控介面[^rvizplugin]。Display 外掛若繼承 `RosTopicDisplay<MessageType>`，只需覆寫 `processMessage()` 即可回應主題訊息，並透過 `scene_node_` 掛載 Ogre 場景物件[^rvizplugin]。

官方教學[^rvizplugin]：

- 自訂 Display：`https://docs.ros.org/en/rolling/Tutorials/Intermediate/RViz/RViz-Custom-Display/RViz-Custom-Display.html`
- 自訂 Panel：`https://docs.ros.org/en/rolling/Tutorials/Intermediate/RViz/RViz-Custom-Panel/RViz-Custom-Panel.html`
- 開發指南原始檔：`https://github.com/ros2/rviz/blob/rolling/docs/plugin_development.md`

#### 3.3.2 rqt 外掛

rqt 是以 Qt 為基礎的 GUI 框架，所有工具都以**外掛**形式存在，可停靠於單一視窗或獨立執行[^rqt]。外掛可用 Python（繼承 `rqt_gui_py::Plugin`）或 C++（繼承 `rqt_gui_cpp::Plugin`）撰寫[^rqt]。

必要檔案包含[^rqt]：

1. `plugin.xml`：定義外掛類別、型別、描述、圖示與函式庫路徑。
2. 原始碼：實作類別。
3. `package.xml`：宣告相依（Python 外掛需 `rqt_gui_py`）。

生命週期方法包含 `__init__(context)`（以 `context.add_widget()` 註冊 widget）、`shutdown_plugin()`、`save_settings()`／`restore_settings()`[^rqt]。官方文件位於 `https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-RQt.html`[^rqt]。

### 3.4 途徑 D：記錄與離線分析（rosbag2、MCAP）

遙測的另一種形態是**先把資料記下來，之後再用第三方程式分析**。ROS 2 的 `rosbag2` 正是為此設計，而且**本身就是外掛架構**。

#### 3.4.1 rosbag2 的外掛架構

rosbag2 將儲存、序列化與壓縮三者分離為獨立外掛系統[^rosbag2]：

1. **儲存外掛**（`rosbag2_storage`）：提供底層儲存格式，例如 SQLite3 的 `.db3` 或 MCAP 的 `.mcap`。
2. **序列化格式轉換外掛**：在不同中介軟體序列化格式間轉換（例如 CDR）。
3. **壓縮外掛**：透過 `--compression-mode` 與 `--compression-format` 啟用（如 zstd）。

核心介面為 `ReadOnlyInterface` 與 `ReadWriteInterface`（後者繼承前者）[^rosbag2]。自訂儲存外掛的步驟為：繼承 `rosbag2_storage::storage_interfaces::ReadWriteInterface`、以 `PLUGINLIB_EXPORT_CLASS` 匯出、提供 `plugin_description.xml`、於 CMakeLists.txt 使用 `pluginlib_export_plugin_description_file()`[^rosbag2]。`--storage-config-file` 可傳入外掛專屬設定檔[^rosbag2]。

#### 3.4.2 預設儲存格式：MCAP

**MCAP 已成為 rosbag2 的預設儲存外掛**。`rosbag2_storage` 的 `default_storage_id.cpp` 在 rolling 分支回傳 `"mcap"`[^mcapdefault]；README 亦載明「provides two storage plugins, `mcap` and `sqlite3`. The default is `mcap`」[^rosbag2]。改動來自 2022-12-22 的提交「rosbag2_storage: set MCAP as default plugin (#1160)」[^mcapcommit]。時間線[^mcapcommit]：

- Humble Hawksbill（2022-05 發布）仍以 sqlite3 為預設。
- 該提交於 2022-12 進入 rolling。
- Iron Irwini（2023-05 發布）是第一個帶有此變更的正式發行版。

MCAP 是 Foxglove 發起的**開源、與序列化無關的檔案格式**，用於儲存多模態機器人資料，具備以下特性[^mcap]：

- **列導向、僅附加（append-only）**：降低磁碟 I/O，且非正常關機時不易損毀。
- **與序列化無關**：可存 Protobuf、CDR、JSON、FlatBuffers、CBOR 等。
- **自包含**：訊息 schema 與資料一同儲存，確保未來仍可解讀。
- **可高效定位**：可選索引，低頻寬連線下也能快速讀取。
- **可選壓縮**：LZ4 或 Zstandard。
- **可選 CRC 校驗**。

支援的訊息編碼包含 `ros1`、`cdr`、`protobuf`、`flatbuffer`、`capnproto`、`cbor`、`msgpack`、`json`；schema 編碼包含 `protobuf`、`flatbuffer`、`capnproto`、`ros1msg`、`ros2msg`、`ros2idl`、`omgidl`、`jsonschema`[^mcap]。原生讀寫函式庫涵蓋 C++、Go、Python、Rust、Swift、TypeScript[^mcap]。

MCAP 是**第三方工具最友善的介面**：因為 schema 內嵌且格式公開，外部工具無需 ROS 2 工作空間即可解碼自訂訊息。

#### 3.4.3 第三方程式讀取 bag 的途徑

以下途徑**皆不需要完整 ROS 2 安裝**[^rosbag2]：

1. **直接以 SQLite 讀取 `.db3`**：`.db3` 就是標準 SQLite 資料庫，任何 SQLite 函式庫皆可讀。社群工具 `rosbag-inspect` 即以 Python 標準函式庫讀取 `.db3` 與 `.mcap`[^rosbag2]。
2. **MCAP 自包含**：可用 `mcap` CLI（`mcap convert`、`mcap inspect`、`mcap echo`）直接讀取[^mcap]。
3. **`mcap-ros2-support`**：Foxglove 提供的獨立 Python 函式庫，可在無 ROS 2 環境下讀取 MCAP 中的 ROS 2 訊息[^rosbag2]。
4. **`rosbags`（ternaris）**：符合 rosbag2 規格的獨立 Python 實作，支援 sqlite3 與 mcap 儲存、cdr 序列化、zstd 壓縮[^rosbags]。
5. **MATLAB**：`ros2bagreader` 物件支援 sqlite3（DB3）與 MCAP[^rosbag2]。
6. **`mcap convert`**：可將 `.db3` 轉為 `.mcap`（Iron 之後內嵌定義者）[^rosbag2]。

#### 3.4.4 對外部系統記錄與回放

`ros2 bag record` 與 `ros2 bag play` 本身是在 ROS 2 圖內運作，**沒有內建直接從非 ROS 系統記錄的機制**[^rosbag2]。但可用以下方式達成：

- `--static-topics-path`：提供 YAML 指定主題與型別，即使發布者尚未出現也能建立訂閱[^rosbag2]。
- **C++ `Writer` API**：可程式化寫入任意序列化訊息；儲存層「ROS-independent and contains only data structures and interfaces」，可直接以 `rosbag2_storage` 寫入二進位訊息與 metadata[^rosbag2]。
- `--qos-profile-overrides-path`：以 YAML 覆寫每主題的 QoS，用於處理非預設 QoS（如 `TRANSIENT_LOCAL`）或不相容情境[^rosbag2]。
- **Composable node**：`rosbag2_transport::Player` 與 `Recorder` 可在 composable container 中以 `use_intra_process_comms: true` 執行，程序內通訊繞過 DDS，提升吞吐量[^rosbag2]。

`rosbag2_cpp` 提供 `Writer`／`Reader` 類別（`open`、`create_topic`、`write`、`read_next`、`set_filter`、`seek` 等）；`rosbag2_py` 以 pybind11 提供 `SequentialReader`（`read_next_ext()` 回傳 topic_name、序列化資料、接收與發送時間戳）[^rosbag2]。

### 3.5 途徑 E：診斷與追蹤（可觀測性）

若「遙測」指的不是資料本身，而是**系統健康狀態與效能**，ROS 2 提供以下機制。

#### 3.5.1 診斷（diagnostics）

`ros/diagnostics` 倉庫提供[^diagnostics]：

- **`diagnostic_updater`**：發布診斷資訊到 `/diagnostics` 主題的基底類別。核心類別為 `DiagnosticStatusWrapper`（簡化訊息建構）、`Updater`（週期性收集與發布）、`DiagnosedPublisher`（自我診斷發布頻率）。參數含 `diagnostic_updater.period`（預設 1.0 秒）與 `use_fqn`[^diagnostics]。
- **`diagnostic_aggregator`**：訂閱 `/diagnostics` 的原始訊息，在 `/diagnostics_agg` 以 1 Hz 重新發布彙整後的結果。採**外掛架構**，分析器繼承 `diagnostic_aggregator::Analyzer`，內建 `GenericAnalyzer`（以 startswith／contains 匹配）與 `AnalyzerGroup`（巢狀分組），以 YAML 設定[^diagnostics]。

視覺化可用 `rqt_robot_monitor`（彙整後）與 `rqt_runtime_monitor`（原始）[^diagnostics]。

因為彙整結果是發布在**標準 ROS 2 主題**上，任何第三方程式都能用前述途徑 A／B 訂閱，或將 `diagnostic_remote_logging`（同倉庫內的工具）轉送到外部系統（如 InfluxDB）[^diagnostics]。

#### 3.5.2 追蹤（tracing）

`ros2_tracing` 以 **LTTng** 提供低負擔的執行期追蹤，自 Iron Irwini 起內建於 ROS 2 二進位發行版[^tracing]。主要套件包含 `tracetools`（instrumentation 與 tracepoint）、`tracetools_launch`（launch 檔中的 `Trace` action）、`tracetools_read`、`tracetools_trace`、`ros2trace`（提供 `ros2 trace` CLI）、`lttngpy`[^tracing]。

使用方式包含 CLI（`ros2 trace`，子命令 `start`、`pause`、`resume`、`stop`、`record_snapshot`）、launch 檔 `Trace` action，以及 **snapshot 模式**（記憶體中的「飛行記錄器」，只在事件發生時擷取）與 **dual session 模式**（一個 snapshot 抓初始化、一個正常抓執行期）[^tracing]。可用 `TRACETOOLS_RUNTIME_DISABLE=1` 停用，或以 `-DTRACETOOLS_DISABLED=ON` 完全移除[^tracing]。

分析工具為 `tracetools_analysis`（Python API + Jupyter）、Eclipse Trace Compass ROS 2 外掛，以及 `babeltrace` CLI[^tracing]。由於追蹤資料為標準 CTF 格式，第三方分析工具可直接消費。

#### 3.5.3 ros2doctor

`ros2doctor`（`ros2cli` 的一部分）檢查 ROS 2 設定與執行中系統的潛在問題，類似 ROS 1 的 `roswtf`[^doctor]。命令包含 `ros2 doctor`、`--report`、`--report-fail`、`--include-warnings`[^doctor]。檢查項目涵蓋平台與發行版、網路設定與連通性、環境變數、發布／訂閱不匹配、主題連通性、**QoS 相容性**、RMW 設定、套件版本[^doctor]。報告分區包含 ACTION LIST、ROS ENVIRONMENT、NETWORK CONFIGURATION、PACKAGE VERSIONS、PLATFORM INFORMATION、QOS COMPATIBILITY LIST、RMW MIDDLEWARE、ROS 2 INFORMATION、SERVICE LIST、TOPIC LIST[^doctor]。可透過 Python entry point（`ros2doctor.checks`、`ros2doctor.report`）擴充自訂檢查[^doctor]。

**注意**：經查證，**並不存在**名為 `ros2_telemetry_collection` 的官方 ROS 2 套件；該名稱查無 GitHub 倉庫與 index.ros.org 頁面[^diagnostics]。相近的社群專案有 `ros2_data_collection`（將資料送往 API 與儀表板）、`ros-opentelemetry`（OpenTelemetry 整合）與 `diagnostic_remote_logging`[^diagnostics]。此外，`ros2 daemon` 是 CLI 工具的 DDS 探索資訊快取服務，**不是**遙測 daemon[^diagnostics]。

#### 3.5.4 命令列遙測工具

`ros2cli` 內建的主題工具是輕量遙測的基礎[^plotjuggler]：

| 命令 | 用途 |
|---|---|
| `ros2 topic echo <topic>` | 即時列印訊息內容 |
| `ros2 topic hz <topic>` | 報告發布頻率（平均、最小、最大、標準差） |
| `ros2 topic bw <topic>` | 量測主題頻寬 |

這些工具適合除錯、腳本化與快速檢查，無需 GUI[^plotjuggler]。

### 3.6 途徑 F：工業與廣域網路互通

當第三方程式位於**不同網路、跨越 WAN，或使用工業協定**時，需要額外的橋接方案。

#### 3.6.1 Eclipse Zenoh

`zenoh-bridge-ros2dds` 是可執行檔，將 ROS 2 通訊（走 DDS）橋接到 Zenoh。它與 `zenoh-plugin-ros2dds`（供 Zenoh router `zenohd` 載入的動態函式庫）出自同一倉庫[^zenohbridge]。其價值在於[^zenohbridge]：

- 改善 ROS 圖整合（跨橋接仍可見所有主題／服務／動作）
- 更好的 ROS 工具支援（`ros2`、`rviz2` 等）
- 透過 namespace 設定輕鬆達成多機器人部署
- 相較原生 DDS，更適合無線連線與頻寬利用
- 易與 Zenoh 原生應用整合

典型部署為機器人端與監控主機各跑一個 bridge，由 Zenoh 負責互連[^zenohbridge]。倉庫位於 `https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds`，約 **312 stars**[^zenohbridge]；上層的 `eclipse-zenoh/zenoh` 約 **3.4k stars**[^stars]。

#### 3.6.2 eProsima Integration Service

Integration Service 是多協定訊息橋接器，源自 Open Robotics 與 eProsima 的合作，透過共同的中介表示語言（OMG DDS xTypes）讓不同中介軟體協定互通，以單一 YAML 設定[^is]。

核心為 xTypes 語言，各協定以 **System Handle** 外掛接入，現有 Fast DDS、ROS 1、ROS 2、FIWARE、WebSocket（client／server）[^is]。**注意：並無內建 OPC UA System Handle**，因此無法以單一工具直接橋接 ROS 2 與 OPC UA[^is]。文檔中的典型用例包含 ROS 2 ↔ ROS 1、ROS 2 ↔ DDS、ROS 2 ↔ WebSocket、ROS 2 ↔ FIWARE、服務伺服器多協定橋接、Domain ID 重映射、WAN／TCP 通道[^is]。倉庫 `https://github.com/eProsima/Integration-Service`，約 **74 stars**；ROS 2 System Handle 子倉庫約 **15 stars**[^is]。

#### 3.6.3 eProsima DDS Router

DDS Router 是連接**分散式 DDS 網路**的終端應用，讓不同地理位置的 DDS 發布／訂閱者經 **WAN／TCP** 溝通，如同同處 LAN[^ddsrouter]。特性包含 WAN over TCP、分散式（中間節點可自動探索新實體）、**零拷貝轉發**（不做資料內省，效率極高）、主題允許清單、動態主題探索、QoS 保留[^ddsrouter]。

限制：**它只橋接 DDS ↔ DDS**，不轉譯 OPC UA、Modbus 等工業協定[^ddsrouter]。倉庫 `https://github.com/eProsima/DDS-Router`，約 **87 stars**[^ddsrouter]。

#### 3.6.4 OPC UA 橋接

若需連接工業 SCADA（通常講 OPC UA）與 ROS 2[^opcua]：

- **`Mariunil/ros2-opcua`**：基於 open62541 的 OPC UA PubSub 實作，提供獨立的 OPC UA 節點與 **ROS 2 hybrid nodes**（同一程序內結合 ROS 2 訂閱者／發布者與 OPC UA 發布者／訂閱者），可直接作為 OPC UA ↔ ROS 2 閘道。支援 Client/Server 與 PubSub（UDP）。開發於 Stage 5 後停止（語意建模、加密、TSN 等未實作）。約 **22 stars**。
- **`jpfr/ros2ua`**：極早期的最小橋接（4 commits、3 stars），不宜用於生產。
- **`open62541/open62541`**：OPC UA 的 C99 標準實作（MPLv2），約 **3.3k stars**，是上述兩者的底層函式庫。

#### 3.6.5 PlotJuggler

PlotJuggler 是開源的多模態時序資料視覺化平台（4.x），支援拖放資料、疊圖比較、訊號分析（濾波、FFT、積分、Lua/Python 轉換），以及 2D 圖、影像／視訊（H.264/H.265/AV1）、WebRTC、3D 點雲、mesh、URDF 模型、佔據柵格；以 WebGL2 加速，亦可於瀏覽器經 WebAssembly 執行[^plotjuggler]。

其 ROS 2 支援透過外掛 `data_stream_ros2`（官方外掛倉庫 `pj-official-plugins`），亦可透過 `data_load_mcap` 讀取 MCAP[^plotjuggler]。該外掛採**雙層架構**處理不同 ROS 2 發行版 ABI 不相容的問題[^plotjuggler]：

1. **代理層** `libros2_stream_plugin.so`：不依賴 `rclcpp`，只用 `<dlfcn.h>`；啟動時偵測已安裝的 ROS 2 發行版（經 `ROS_DISTRO`、RoboStack 環境或 `/opt/ros/*`），再 `dlopen` 對應的每發行版二進位。
2. **各發行版內層** `libros2_stream_plugin-<distro>.pjros2`：以特定發行版的 `rclcpp` 編譯。

支援發行版（linux-x86_64 與 linux-arm64）為 Humble、Jazzy、Kilted、Lyrical、Rolling，另含 RoboStack（conda）版本[^plotjuggler]。安裝 ROS 2 並非必要，未偵測到時外掛只是不啟用[^plotjuggler]。主倉庫約 **6.3k stars**[^plotjuggler]。

此外 `rqt_plot` 提供輕量的即時 2D 繪圖外掛[^plotjuggler]。

---

## 4. 綜合比較

### 4.1 各途徑對照

| 途徑 | 第三方程式需 ROS 依賴？ | 即時性 | 實作門檻 | 適用場景 |
|---|---|---|---|---|
| A. 原生 DDS 訂閱 | 否（只需 DDS 函式庫） | 最佳 | 高（IDL/CDR） | 高效能、深度整合、既有 DDS 系統 |
| B1. rosbridge | 否 | 中（Python 瓶頸） | 低 | 網頁／行動／桌面 GUI、快速原型 |
| B2. foxglove_bridge | 否 | 高 | 低 | 高效能視覺化、Foxglove／Lichtblick |
| C. RViz2／rqt 外掛 | 是（編譯期） | 高 | 中 | 擴充既有 ROS GUI |
| D. rosbag2／MCAP | 否（讀檔時） | 離線 | 低 | 事後分析、長期保存、法規留痕 |
| E. diagnostics／tracing | 否（訂閱主題） | 高 | 低至中 | 系統健康、效能剖析 |
| F1. Zenoh | 否（Zenoh 原生） | 高 | 中 | 多機器人、WAN、無線 |
| F2. Integration Service | 否 | 中 | 中 | 多協定整合（DDS/WebSocket/FIWARE） |
| F3. DDS Router | 否 | 高 | 低 | DDS 跨 WAN、零拷貝轉發 |
| F4. OPC UA 橋接 | 否 | 中 | 中 | 工業 SCADA 整合 |
| F5. PlotJuggler | 否（外掛內建） | 高 | 極低 | 時序資料視覺化、離線回放 |

### 4.2 決策流程

```mermaid
flowchart TD
    S["第三方程式需求"] --> Q1{"需要即時嗎？"}
    Q1 -->|否，可離線| D["使用 rosbag2 記錄<br/>以 MCAP 讀取"]
    Q1 -->|是| Q2{"是網頁／GUI 嗎？"}
    Q2 -->|是| Q3{"要求高效能？"}
    Q3 -->|是| FB["foxglove_bridge"]
    Q3 -->|否，求簡單| RB["rosbridge_suite"]
    Q2 -->|否，是既有程式| Q4{"跨網路／工業協定？"}
    Q4 -->|否| DDS["原生 DDS 訂閱"]
    Q4 -->|是| Q5{"何種協定？"}
    Q5 -->|DDS 跨 WAN| DR["DDS Router"]
    Q5 -->|OPC UA| OPC["ros2-opcua"]
    Q5 -->|多協定| IS["Integration Service"]
    Q5 -->|無線／多機器人| ZN["zenoh-bridge-ros2dds"]
```

---

## 5. 設計意涵與建議

### 5.1 ROS 2 的設計哲學：分層開放

ROS 2 對第三方程式友善並非偶然，而是三個明確設計決策的結果：

1. **選擇 DDS 作為底層**：使 ROS 2 的線路協定成為開放標準，任何 DDS 程式都是潛在對等節點[^rosondds]。
2. **引入 RMW 抽象層**：允許更換 DDS 實作，同時也意味著「不透過 RMW 也能連上」[^rmw]。
3. **明確開放底層存取**：設計文件直接聲明要為「有極端用例或需與既有 DDS 系統整合」的使用者保留原生 DDS 存取[^rosondds]。

### 5.2 實務建議

- **首選 MCAP 作為交換格式**：它自包含、與序列化無關、多語言函式庫齊全，是第三方離線分析最省事的介面[^mcap]。
- **網頁視覺化優先選 foxglove_bridge**：官方已建議以它取代 rosbridge；但若客戶端只支援 rosbridge JSON 協定（如既有 roslibjs 應用），rosbridge 仍是唯一選擇[^foxglovebridge]。
- **務必驗證 QoS 相容性**：這是最常見的「連上卻收不到資料」原因，建議以 `ros2 doctor --report` 的 QOS COMPATIBILITY LIST 分區先行檢查[^qos][^doctor]。
- **避免在單機執行過多 DDS participant**：每個 participant 佔 2 個 UDP 埠，超過約 120 個程序可能埠衝突[^domainid]。
- **跨網段先考慮 discovery 設定**：調整 `ROS_AUTOMATIC_DISCOVERY_RANGE` 或使用 `ROS_STATIC_PEERS`，而非貿然引入額外橋接[^discovery2]。
- **需要遙測平台整合時**：`diagnostic_remote_logging` 可將診斷轉送到外部時序資料庫[^diagnostics]。

### 5.3 風險與限制

- **rosbridge 效能瓶頸**：Python 實作在高頻主題與大訊息下表現受限[^foxglovebridge]。
- **ws-protocol 已封存**：Foxglove 的協定倉庫於 2025-08-05 封存，長期應關注 Foxglove SDK 的演進[^wsproto]。
- **工業橋接成熟度不足**：`ros2-opcua` 僅約 22 stars 且開發已停於 Stage 5；`ros2ua` 僅 4 commits。工業級部署需自行評估維護風險[^opcua]。
- **Integration Service 無 OPC UA handle**：無法以單一 eProsima 工具直接橋接 ROS 2 與 OPC UA[^is]。
- **官方無遙測 daemon**：查證後確認不存在官方 `ros2_telemetry_collection`；相關能力需由社群專案或自行組合[^diagnostics]。

---

## 6. 結論

ROS 2 對「第三方程式進行遙測或視覺化」的支援是**架構層級的、多層次的、且持續演進的**。其根本原因在於選擇 DDS 作為中介軟體並以 RMW 抽象層解耦，使 ROS 2 圖在網路層面成為一個開放系統，非 ROS 程式可以 DDS 對等節點的身分直接參與。

在此基礎上，ROS 2 生態提供了完整的整合階梯：

- **最底層**：原生 DDS／RTPS 訂閱，零 ROS 依賴。
- **橋接層**：rosbridge_suite（JSON／WebSocket，通用但效能受限）與 foxglove_bridge（高效能、多 schema）。
- **擴充層**：RViz2 與 rqt 的 pluginlib 外掛架構，讓第三方以程序內外掛形式擴充既有 GUI。
- **記錄層**：rosbag2 的外掛化儲存架構，以及自 Iron Irwini 起成為預設的 MCAP 格式，為離線分析提供自包含、多語言可讀的交換格式。
- **可觀測層**：diagnostics 與 ros2_tracing，將系統健康與效能資料也變成可被第三方訂閱的標準主題與 CTF 追蹤檔。
- **互通層**：Zenoh、Integration Service、DDS Router 與 OPC UA 橋接，處理跨 WAN、跨協定與工業整合。

因此，對於「ROS 2 是否有相關設計支援第三方程式遙測與視覺化」這個問題，答案是：**有，而且是從協定標準、抽象介面、外掛機制到檔案格式的多重設計共同支撐**。實務上選擇哪條途徑，取決於第三方程式所在的位置（同機、同網段、跨 WAN）、協定偏好（DDS、WebSocket、JSON、OPC UA）、即時性要求，以及對效能與維護成本的取捨。

---

## 參考文獻

[^rosondds]: Woodall, W. (2019-07). *ROS on DDS*. ROS 2 Design. Retrieved 2026-11-27, from https://design.ros2.org/articles/ros_on_dds.html

[^rmw]: Thomas, D. (2017-09). *ROS 2 middleware interface*. ROS 2 Design. Retrieved 2026-11-27, from https://design.ros2.org/articles/ros_middleware_interface.html

[^aboutnodes]: Open Robotics. (n.d.). *About nodes*. ROS 2 Documentation. Retrieved 2026-11-27, from https://docs.ros.org/en/jazzy/Concepts/Basic/About-Nodes.html

[^interfaces]: Open Robotics. (n.d.). *Interfaces, topics, services, actions*. ROS 2 Documentation. Retrieved 2026-11-27, from https://github.com/ros2/ros2_documentation/blob/rolling/source/ROS-Framework/Interfaces-Topics-Services-Actions.rst

[^qos]: Open Robotics. (n.d.). *Quality of Service settings*. ROS 2 Documentation. Retrieved 2026-11-27, from https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html

[^domainid]: Open Robotics. (n.d.). *About domain ID*. ROS 2 Documentation. Retrieved 2026-11-27, from https://github.com/ros2/ros2_documentation/blob/rolling/source/ROS-Framework/nodes/About-Domain-ID.rst

[^discovery]: Open Robotics. (n.d.). *Discovery*. ROS 2 Documentation. Retrieved 2026-11-27, from https://docs.ros.org/en/jazzy/Concepts/Basic/About-Discovery.html

[^discovery2]: Open Robotics. (n.d.). *Improved dynamic discovery*. ROS 2 Documentation. Retrieved 2026-11-27, from https://github.com/ros2/ros2_documentation/blob/rolling/source/Developer-Tools/Introspection-and-analysis/Improved-Dynamic-Discovery.rst

[^rosbridge]: Robot Web Tools. (n.d.). *rosbridge_suite*. GitHub. Retrieved 2026-11-27, from https://github.com/RobotWebTools/rosbridge_suite

[^rosproto]: Robot Web Tools. (n.d.). *ROSBRIDGE_PROTOCOL.md*. GitHub. Retrieved 2026-11-27, from https://github.com/RobotWebTools/rosbridge_suite/blob/ros2/ROSBRIDGE_PROTOCOL.md

[^port9090]: Robot Web Tools. (n.d.). *rosbridge_websocket_launch.xml*. GitHub. Retrieved 2026-11-27, from https://github.com/RobotWebTools/rosbridge_suite/blob/ros2/rosbridge_server/launch/rosbridge_websocket_launch.xml

[^foxglovebridge]: Foxglove. (n.d.). *foxglove_bridge README*. GitHub. Retrieved 2026-11-27, from https://github.com/foxglove/foxglove-sdk/blob/main/ros/src/foxglove_bridge/README.md

[^port8765]: Foxglove. (n.d.). *foxglove_bridge configuration*. GitHub. Retrieved 2026-11-27, from https://github.com/foxglove/foxglove-sdk/blob/main/ros/src/foxglove_bridge/README.md

[^wsproto]: Foxglove. (2025-08-05). *ws-protocol*. GitHub. Retrieved 2026-11-27, from https://github.com/foxglove/ws-protocol

[^rvizplugin]: Open Robotics. (n.d.). *RViz plugin development*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rviz/blob/rolling/docs/plugin_development.md

[^rqt]: Open Robotics. (n.d.). *Overview and usage of RQt*. ROS 2 Documentation. Retrieved 2026-11-27, from https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-RQt.html

[^rosbag2]: Open Robotics. (n.d.). *rosbag2*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rosbag2

[^mcapdefault]: Open Robotics. (n.d.). *default_storage_id.cpp*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rosbag2/blob/rolling/rosbag2_storage/src/rosbag2_storage/default_storage_id.cpp

[^mcapcommit]: Open Robotics. (2022-12-22). *rosbag2_storage: set MCAP as default plugin (#1160)*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rosbag2/commit/c488567db9b8c317fcafbbc4cc925308c562381a

[^mcap]: Foxglove. (n.d.). *MCAP*. Retrieved 2026-11-27, from https://mcap.dev

[^rosbags]: ternaris. (n.d.). *rosbag2 support*. rosbags documentation. Retrieved 2026-11-27, from https://ternaris.gitlab.io/rosbags/topics/rosbag2.html

[^diagnostics]: Open Robotics. (n.d.). *diagnostics*. GitHub. Retrieved 2026-11-27, from https://github.com/ros/diagnostics

[^tracing]: Open Robotics. (n.d.). *ros2_tracing*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/ros2_tracing

[^doctor]: Open Robotics. (n.d.). *ros2doctor*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/ros2cli/tree/humble/ros2doctor

[^zenohbridge]: Eclipse Zenoh. (n.d.). *zenoh-plugin-ros2dds*. GitHub. Retrieved 2026-11-27, from https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds

[^stars]: GitHub. (n.d.). *Repository star counts*. Retrieved 2026-11-27, from https://github.com/eclipse-zenoh/zenoh

[^is]: eProsima. (n.d.). *Integration Service*. GitHub. Retrieved 2026-11-27, from https://github.com/eProsima/Integration-Service

[^ddsrouter]: eProsima. (n.d.). *DDS Router*. GitHub. Retrieved 2026-11-27, from https://github.com/eProsima/DDS-Router

[^opcua]: Mariunil. (n.d.). *ros2-opcua*. GitHub. Retrieved 2026-11-27, from https://github.com/Mariunil/ros2-opcua

[^plotjuggler]: PlotJuggler. (n.d.). *PlotJuggler*. GitHub. Retrieved 2026-11-27, from https://github.com/PlotJuggler/PlotJuggler
