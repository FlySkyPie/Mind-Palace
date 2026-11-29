# PlotJuggler 如何與 ROS 2 整合：外掛架構、通訊協定與相依程式庫

## 摘要

PlotJuggler 本身**不是**一個 ROS 應用程式，而是一個通用的時間序列視覺化工具；ROS 2 支援是以「外掛（plugin）」形式存在，並且在較新的版本中已被移出主專案，改由獨立儲存庫維護[^pj-readme][^ros-plugins-readme]。與 ROS 2 的整合可分成三條路徑：(1) 透過 `rclcpp` 直接訂閱即時 ROS 2 主題（走 DDS/RMW）；(2) 透過 `rosbag2` 程式庫讀取離線 bag 檔（序列化格式為 CDR）；(3) 透過 WebSocket 橋接器（`plotjuggler_bridge`）在不需 DDS 的環境中取得資料[^ros-plugins-src-cmake][^pj-bridge]。本報告整理其外掛清單、使用的協定、相依的程式庫／SDK，以及各 ROS 2 發行版（distro）的支援狀況。

---

## 1. 背景：PlotJuggler 的版本與外掛體系

PlotJuggler 專案已從個人帳號 `facontidavide` 轉移到 `PlotJuggler` 組織之下，主儲存庫目前約有 6,350 顆星、839 個 fork，授權為 MPL-2.0[^pj-api]。它採用外掛式架構，外掛分為五類：DataSource（檔案載入與網路串流）、MessageParser（位元組解碼）、Toolbox、Widget、Deprecated[^pj-official-plugins]。

ROS 相關外掛的存放位置在版本演進中發生過變動：

| 世代 | 執行檔 | ROS 外掛所在儲存庫 | 備註 |
| --- | --- | --- | --- |
| PlotJuggler 3.x | `plotjuggler` | `PlotJuggler/plotjuggler-ros-plugins` | 以 ament/colcon 建置，apt 套件 `ros-${ROS_DISTRO}-plotjuggler-ros`[^ros-plugins-readme] |
| PlotJuggler 4.x | `plotjuggler4` | `PlotJuggler/pj-official-plugins`（目錄 `data_stream_ros2`） | 核心與 ROS 解耦，改用 `plotjuggler_sdk` 與外掛市集[^pj-building][^pj-official-plugins] |

主儲存庫 `PlotJuggler/PlotJuggler` 的根目錄已不再包含任何 ROS 專屬目錄，ROS 支援完全由外部外掛提供[^pj-contents][^pj-building]。

### 1.1 ROS 2 外掛清單（PJ3 世代）

`plotjuggler-ros-plugins` 的 `src/CMakeLists.txt` 會建置三個共享函式庫，安裝到 `lib/${PROJECT_NAME}`[^ros-plugins-src-cmake]：

| 外掛類別 | Qt 外掛 IID | 介面顯示名稱 | 功能 |
| --- | --- | --- | --- |
| `DataLoadROS2` | `facontidavide.PlotJuggler3.ROS2DataLoader` | `DataLoad ROS2 bags` | 讀取離線 rosbag2 檔 |
| `DataStreamROS2` | `facontidavide.PlotJuggler3.ROS2DataStreamer` | `ROS2 Topic Subscriber` | 即時訂閱 ROS 2 主題 |
| `TopicPublisherROS2` | `facontidavide.PlotJuggler3.StatePublisher` | `ROS2 Topic Re-Publisher` | 將 bag 內容重新發布回 ROS 2（類似 `rosbag play`） |

此外 README 另列兩個僅支援 ROS 1 的外掛：`Logs/rosout` 視覺化與舊版 Re-publisher[^ros-plugins-readme]。

### 1.2 PJ4 世代的外掛架構（proxy / distro 兩層）

`pj-official-plugins` 中的 `data_stream_ros2` 改採「兩層式」設計，以解決同一份二進位檔無法同時連結多個 ROS 2 發行版的問題[^pj-official-plugins]：

- **proxy 層**（`proxy/src/`）：外掛載入入口，**不連結任何 ROS 程式庫**，僅使用 `<dlfcn.h>`、`<filesystem>`、`<cstdlib>`；執行時偵測環境中的 ROS 2 發行版，再 `dlopen` 對應的內部二進位檔。
- **distro 層**（`distro/src/`）：真正連結 `rclcpp` 的訂閱實作，產出形如 `libros2_stream_plugin-<distro>.pjros2` 的檔案。

```mermaid
flowchart TB
    subgraph PJ["PlotJuggler 應用程式"]
        UI["外掛市集 / Streaming 對話框"]
    end
    subgraph Proxy["data_stream_ros2 proxy 層（不連結 ROS）"]
        Detect["偵測 ROS_DISTRO / RoboStack / /opt/ros/*"]
        DL["dlopen 對應 distro 二進位"]
    end
    subgraph Distro["distro 層（連結 rclcpp）"]
        Sub["GenericSubscription"]
        Intro["rosidl_typesupport_introspection_cpp"]
    end
    subgraph MW["ROS 2 中介層"]
        RMW["rmw（RMW 抽象層）"]
        DDS["DDS 實作：Fast DDS / Cyclone DDS / Connext"]
    end
    UI --> Detect --> DL --> Sub
    Sub --> RMW --> DDS
    Intro -.解碼訊息結構.- Sub
```

---

## 2. 三種與 ROS 2 的連接方式

### 2.1 即時訂閱：`DataStreamROS2`

此路徑不依賴任何 bag 檔，直接以 `rclcpp` 建立名為 `plotjuggler` 的節點，並使用**型別抹除（type-erased）**的 `rclcpp::GenericSubscription` 訂閱主題，因此不需在編譯期產生對應的訊息標頭檔[^ros-plugins-datastream]。

- **節點與執行器**：使用 `rclcpp::Context`、`rclcpp::executors::MultiThreadedExecutor` 與 `std::shared_ptr<rclcpp::Node>`。
- **主題探索**：呼叫 `_node->get_topic_names_and_types()` 取得主題與型別清單，並以 `QTimer` **每秒刷新一次**，供使用者於對話框勾選。
- **QoS 自動匹配**：透過 `_node->get_publishers_info_by_topic(topic_name)` 檢視發布端端點，再由 `adapt_request_to_offers()` 推導訂閱 QoS；若全部端點為 RELIABLE 則採 `reliable()`，否則採 `best_effort()`；durability 同理在 `transient_local()` 與 `volatile()` 之間選擇。此函式係改寫自 `rosbag2_transport`[^ros-plugins-datastream]。
- **建立訂閱**：`_node->create_generic_subscription(topic_name, topic_type, detected_qos, bound_callback)`，直接接收序列化訊息。

### 2.2 離線讀取：`DataLoadROS2`（rosbag2）

此路徑使用 `rosbag2` 程式庫讀取磁碟上的 bag[^ros-plugins-dataload]：

- 引入標頭：`rosbag2_cpp/reader.hpp`、`rosbag2_storage/storage_options.hpp`、`rosbag2_transport/reader_writer_factory.hpp`。
- 以 `rosbag2_storage::MetadataIo::read_metadata()` 讀取 bag 目錄中的 `metadata.yaml`，取得 `storage_identifier`，再交給 `rosbag2_transport::ReaderWriterFactory::make_reader()` 建立讀取器；因此**同時支援 sqlite3（`.db3`）與 mcap 兩種儲存外掛**，差別只在 metadata 所宣告的儲存外掛[^ros-plugins-dataload][^rosbag2-storage]。
- 相容性處理：外掛的 `compatibleFileExtensions()` 僅回傳 `yaml`，意即使用者要開啟的是 bag 目錄中的 `metadata.yaml`，而非 `.db3` 或 `.mcap` 檔本身[^ros-plugins-dataload]。
- 序列化格式：設定 `converterOptions.input_serialization_format = "cdr"`，輸出則用 `rmw_get_serialization_format()`[^ros-plugins-dataload]。
- 反序列化與欄位展開：使用 `rosbag2_cpp::types/introspection_message.hpp` 與 `rosidl_typesupport_introspection_cpp` 在執行期反射訊息結構，因此不需為每個訊息型別編譯程式碼[^ros-plugins-dataload]。
- 時間戳差異：Jazzy 之後（`RCLCPP_VERSION_GTE(28, 0, 0)`）欄位由 `time_stamp` 改名為 `send_timestamp`，外掛以條件編譯處理[^ros-plugins-dataload]。

### 2.3 重新發布：`TopicPublisherROS2`

此路徑讓 PlotJuggler 能像 `rosbag play` 一樣，把已載入 bag 中的序列化訊息重新發布回 ROS 2 主題[^ros-plugins-src-cmake]：

- 自行實作 `GenericPublisher`（繼承 `rclcpp::PublisherBase`），以 `rcl_publish_serialized_message()` 發布原始序列化資料[^ros-plugins-generic-pub]。
- 針對 `/tf` 與 `/tf_static` 另用 `tf2_ros::TransformBroadcaster` 與 `tf2_ros::StaticTransformBroadcaster` 處理[^ros-plugins-generic-pub]。
- 訊息來源為 `DataLoadROS2` 存放在 `user_defined["plotjuggler::rosbag2_cpp::consecutive_messages"]` 的原始 `SerializedBagMessage` 序列[^ros-plugins-generic-pub]。

### 2.4 替代路徑：WebSocket 橋接（`plotjuggler_bridge`）

若用戶端不具備 DDS 環境，可改用 `plotjuggler_bridge`（別名 `pj_bridge`），它提供三種後端：`pj_bridge_ros2`（以 `rclcpp` 連接 ROS 2 Humble/Jazzy/Kilted/Lyrical）、`pj_bridge_fastdds`（獨立使用 eProsima Fast DDS，不需 ROS 2）、`pj_bridge_rti`（RTI Connext DDS，建置預設關閉）[^pj-bridge]。PlotJuggler 端則以 `data_stream_pj_bridge`（WebSocket）外掛接收[^pj-official-plugins]。

```mermaid
flowchart LR
    A["ROS 2 節點 / 發布者"] -->|"DDS / RTPS"| B["rmw 中介層"]
    B --> C["rclcpp"]
    C --> D1["DataStreamROS2<br/>即時訂閱"]
    C --> D2["TopicPublisherROS2<br/>重新發布"]
    E["rosbag2 檔<br/>.db3 / .mcap + metadata.yaml"] -->|"rosbag2_cpp"| D3["DataLoadROS2"]
    A -.->|"DDS 或 Fast DDS"| F["plotjuggler_bridge"]
    F -->|"WebSocket"| G["data_stream_pj_bridge"]
```

---

## 3. 使用的通訊協定

PlotJuggler 與 ROS 2 之間並不存在自訂的私有協定；它沿用 ROS 2 標準堆疊，因此涉及的協定如下[^ros-middleware][^ros-dds-design]：

| 層級 | 協定 | 說明 |
| --- | --- | --- |
| 中介軟體抽象層 | **RMW**（ROS Middleware Interface） | `rclcpp` 之下、DDS 之上的 C 語言抽象 API，負責節點、發布／訂閱、QoS 相容性檢查[^ros-middleware] |
| 網路傳輸 | **DDS / RTPS** | 由所選 RMW 實作決定；預設為 eProsima Fast DDS（`rmw_fastrtps_cpp`），亦支援 Eclipse Cyclone DDS（`rmw_cyclonedds_cpp`）與 RTI Connext（`rmw_connextdds`）[^ros-middleware] |
| 訊息序列化 | **CDR**（Common Data Representation） | DDS 規範的標準序列化格式，由 eProsima Fast CDR 實作；rosbag2 亦以 CDR 儲存[^rosbag2-storage][^fastcdr] |
| 檔案容器 | **rosbag2 儲存外掛：sqlite3 / mcap** | Humble 預設 `sqlite3`；Jazzy 之後預設 `mcap`；兩者皆以 `metadata.yaml` 描述[^rosbag2-storage] |
| 替代傳輸 | **WebSocket** | `plotjuggler_bridge` 將 DDS 資料轉為 WebSocket，供 `data_stream_pj_bridge` 外掛消費[^pj-bridge] |

值得注意的是，PlotJuggler 本身還有其他非 ROS 的串流協定（MQTT、ZeroMQ、UDP、WebRTC、Lab Streaming Layer），以及 JSON、CBOR、BSON、MessagePack、Protobuf、Apache Arrow 等序列化格式；這些與 ROS 2 整合無關，但說明其架構是「傳輸層」與「解碼層」分離的設計[^pj-readme][^pj-official-plugins]。

---

## 4. 相依的程式庫與 SDK

### 4.1 PJ3 世代（`plotjuggler-ros-plugins`）

根目錄 `CMakeLists.txt` 的 `find_package` 需求如下[^ros-plugins-cmake]：

```cmake
find_package(rclcpp REQUIRED)
find_package(rcpputils REQUIRED)
find_package(rosbag2_transport REQUIRED)
find_package(Boost REQUIRED)
find_package(tf2_msgs REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(plotjuggler REQUIRED)
```

`package.xml` 宣告的相依（版本 2.3.1，使用 `ament_cmake`）[^ros-plugins-package-xml]：

```xml
<depend>rclcpp</depend>
<depend>rcpputils</depend>
<depend>rosbag2_transport</depend>
<depend>plotjuggler</depend>
<depend>plotjuggler_msgs</depend>
<depend>tf2_ros</depend>
<depend>tf2_msgs</depend>
<depend>qtbase5-dev</depend>
<depend>libqt5-svg-dev</depend>
<depend>libqt5-websockets-dev</depend>
<depend>boost</depend>
<depend>fmt</depend>
```

各程式庫的角色整理：

| 程式庫 / SDK | 角色 | 使用者 |
| --- | --- | --- |
| `rclcpp` | ROS 2 C++ 客戶端程式庫（節點、訂閱、發布） | 三個外掛 |
| `rcpputils` | C++ 工具（型別支援的共享函式庫載入） | 三個外掛 |
| `rosbag2_transport` | bag 讀寫工廠 | `DataLoadROS2` |
| `rosbag2_cpp` | `Reader`、`SerializedBagMessage` 等 API | `DataLoadROS2`、`TopicPublisherROS2` |
| `rosbag2_storage` | 儲存選項與 metadata I/O | `DataLoadROS2` |
| `tf2_ros` / `tf2_msgs` | TF 轉換廣播 | `TopicPublisherROS2` |
| `rosidl_typesupport_introspection_cpp` | 執行期訊息結構反射 | `ros2_parser` |
| `rosidl_typesupport_cpp` | 型別支援控制代碼 | `ros2_parser`、`generic_publisher` |
| `rmw` | 中介層抽象（序列化格式、反序列化） | 三個外掛 |
| `Qt5`（Widgets、Xml、Svg、WebSockets） | GUI 與外掛系統 | 三個外掛 |
| `fmt` | 字串格式化 | `ros2_parser` |
| `Boost`（spirit::qi） | 字串轉數值解析 | `parser_configuration` |
| `plotjuggler`（基礎程式庫） | 外掛介面 `DataLoader`／`DataStreamer`／`StatePublisher` | 三個外掛 |

### 4.2 PJ4 世代（`pj-official-plugins/data_stream_ros2`）

`distro` 層連結的目標為[^pj-official-plugins]：

```cmake
target_link_libraries(ros2_stream_plugin_distro
  PRIVATE
    plotjuggler_sdk::plugin_sdk
    nlohmann_json::nlohmann_json
    rclcpp::rclcpp
    rosidl_typesupport_cpp::rosidl_typesupport_cpp
    rosidl_typesupport_introspection_cpp::rosidl_typesupport_introspection_cpp
    pj_always_included
)
```

`distro/package.xml` 宣告 `<depend>rclcpp</depend>`、`<depend>rosidl_typesupport_cpp</depend>`、`<depend>rosidl_typesupport_introspection_cpp</depend>`、`<depend>nlohmann-json-dev</depend>`[^pj-official-plugins]。`conanfile.py` 明確註記 `rclcpp` 等 ROS 程式庫來自 ROS overlay 映像（`osrf/ros`）而非 Conan[^pj-official-plugins]。

換言之，**PJ4 的 ROS 外掛 SDK 由 `plotjuggler_sdk` 與 ROS 2 官方程式庫組成，兩者以 `dlopen` 分層隔離**；PJ3 則是把外掛直接編譯進 colcon 工作空間並相依 `plotjuggler` 基礎程式庫[^pj-building][^pj-official-plugins]。

---

## 5. 發行版支援與版本相容性

`plotjuggler-ros-plugins` 自 2.3 版起僅支援 ROS 2（README 敘述為「ROS2 (Humble or older)」，但 CI 實際上涵蓋更新的發行版）[^ros-plugins-readme]。CI 工作流程檔包括 `.github/workflows/ros-humble.yaml`、`ros-jazzy.yaml`、`ros-rolling.yaml`；程式碼中的相容性包裝檔註解則載明「截至 2026-01 為止支援 Kilted、Jazzy、Humble，待 Humble 於 2027-07 EOL 後再評估移除」[^ros-plugins-src-cmake]。

`pj-official-plugins` 的 `data_stream_ros2` README 列出更完整的矩陣（linux-x86_64 與 linux-arm64 皆支援）[^pj-official-plugins]：

| 發行版（Ubuntu 基底） | linux-x86_64 | linux-arm64 |
| --- | --- | --- |
| humble（22.04） | 支援 | 支援 |
| jazzy（24.04） | 支援 | 支援 |
| kilted（24.04） | 支援 | 支援 |
| lyrical（26.04） | 支援 | 支援 |
| rolling（26.04） | 支援 | 支援 |

相容性常見痛點在於 `rclcpp` API 的演進，外掛以 `RCLCPP_VERSION_GTE` 條件編譯處理，例如 `rclcpp::get_message_typesupport_handle`（Jazzy，rclcpp 28.x 起）與 `rclcpp::get_typesupport_handle`（Humble／Iron）的差異，以及 `rclcpp::PublisherBase` 在建構子新增事件回呼參數（rclcpp 17.x 起）[^ros-plugins-src-cmake]。

---

## 6. 安裝與使用（實務）

在 ROS 2 環境中，安裝單一套件即可取得 PlotJuggler 與其 ROS 外掛[^ros-plugins-readme][^ros-index]：

```bash
sudo apt install ros-${ROS_DISTRO}-plotjuggler-ros
source /opt/ros/${ROS_DISTRO}/setup.bash
ros2 run plotjuggler plotjuggler
```

- 即時資料：於 Streaming 區塊選擇 **`ROS2 Topic Subscriber`**，勾選主題後開始訂閱[^ros-industrial]。
- 離線資料：以 **Open data file** 開啟 bag 目錄中的 **`metadata.yaml`**，由 **`DataLoad ROS2 bags`** 載入；儲存外掛可為 `sqlite3`（`.db3`）或 `mcap`[^ros-plugins-dataload][^rosbag2-storage]。
- 回放：`TopicPublisherROS2` 可將 bag 內容重新發布，效果類似 `rosbag play`[^ros-plugins-src-cmake]。

Jazzy 對應的套件版本為 `plotjuggler_ros` 2.3.1 與 `plotjuggler` 3.17.2[^ros-index]。

---

## 7. 來源評估與限制

- **來源權威性**：本報告主要事實取自 PlotJuggler 官方儲存庫的原始碼與 README，以及 ROS 2 官方文件，屬第一手或官方來源；部落格（如 Foxglove 關於 MCAP 支援）僅用於補充版本沿革，未作為關鍵技術論斷的唯二依據[^foxglove-mcap]。
- **時效性**：PlotJuggler 正處於 PJ3 轉 PJ4 的過渡期（PJ4 於 2026-11 發布 4.2.1），外掛的存放位置與架構正在變動；本報告同時呈現兩個世代，以避免讀者依單一版本的印象推論[^pj-api][^pj-building]。
- **未能直接驗證的部分**：本報告未實際編譯或執行上述外掛，程式碼行為係依原始碼與官方文件描述；`pj-official-plugins` 與 `data_stream_ros2` 儲存庫星數極低（約 7 顆星），其成熟度應以官方主專案與 apt 套件的發布紀錄為主要可信度依據[^pj-official-plugins][^pj-api]。
- **未涵蓋範圍**：ROS 1 支援、`rosout` 視覺化外掛、以及 PJ4 外掛市集的安裝機制細節，本報告未深入探討。

---

## 參考文獻

[^pj-readme]: PlotJuggler. (n.d.). *PlotJuggler: The Time Series Visualization Tool that you deserve* [README]. Retrieved 2026-11-27, from https://github.com/PlotJuggler/PlotJuggler

[^pj-api]: GitHub. (n.d.). *PlotJuggler/PlotJuggler repository metadata* [Data file]. Retrieved 2026-11-27, from https://api.github.com/repos/PlotJuggler/PlotJuggler

[^pj-contents]: GitHub. (n.d.). *Contents of PlotJuggler/PlotJuggler* [Data file]. Retrieved 2026-11-27, from https://api.github.com/repos/PlotJuggler/PlotJuggler/contents

[^pj-building]: PlotJuggler. (n.d.). *BUILDING.md* [Source code documentation]. Retrieved 2026-11-27, from https://raw.githubusercontent.com/PlotJuggler/PlotJuggler/main/docs/BUILDING.md

[^ros-plugins-readme]: PlotJuggler. (n.d.). *ROS plugins for PlotJuggler* [README]. Retrieved 2026-11-27, from https://github.com/PlotJuggler/plotjuggler-ros-plugins

[^ros-plugins-cmake]: PlotJuggler. (n.d.). *CMakeLists.txt* [Source code]. Retrieved 2026-11-27, from https://raw.githubusercontent.com/PlotJuggler/plotjuggler-ros-plugins/main/CMakeLists.txt

[^ros-plugins-package-xml]: PlotJuggler. (n.d.). *package.xml* [Source code]. Retrieved 2026-11-27, from https://raw.githubusercontent.com/PlotJuggler/plotjuggler-ros-plugins/main/package.xml

[^ros-plugins-src-cmake]: PlotJuggler. (n.d.). *src/CMakeLists.txt* [Source code]. Retrieved 2026-11-27, from https://raw.githubusercontent.com/PlotJuggler/plotjuggler-ros-plugins/main/src/CMakeLists.txt

[^ros-plugins-datastream]: PlotJuggler. (n.d.). *src/DataStreamROS2/datastream_ros2.cpp* [Source code]. Retrieved 2026-11-27, from https://raw.githubusercontent.com/PlotJuggler/plotjuggler-ros-plugins/main/src/DataStreamROS2/datastream_ros2.cpp

[^ros-plugins-dataload]: PlotJuggler. (n.d.). *src/DataLoadROS2/dataload_ros2.cpp* [Source code]. Retrieved 2026-11-27, from https://raw.githubusercontent.com/PlotJuggler/plotjuggler-ros-plugins/main/src/DataLoadROS2/dataload_ros2.cpp

[^ros-plugins-generic-pub]: PlotJuggler. (n.d.). *src/TopicPublisherROS2/generic_publisher.h* [Source code]. Retrieved 2026-11-27, from https://raw.githubusercontent.com/PlotJuggler/plotjuggler-ros-plugins/main/src/TopicPublisherROS2/generic_publisher.h

[^pj-official-plugins]: PlotJuggler. (n.d.). *data_stream_ros2* [README, CMakeLists.txt, package.xml, conanfile.py]. Retrieved 2026-11-27, from https://github.com/PlotJuggler/pj-official-plugins/tree/main/data_stream_ros2

[^pj-bridge]: PlotJuggler. (n.d.). *plotjuggler_bridge* [README]. Retrieved 2026-11-27, from https://github.com/PlotJuggler/plotjuggler_bridge

[^ros-middleware]: ROS 2 Documentation. (n.d.). *About different middleware vendors*. Retrieved 2026-11-27, from https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Different-Middleware-Vendors.html

[^ros-dds-design]: Open Source Robotics Foundation. (n.d.). *ROS on DDS* [Design article]. Retrieved 2026-11-27, from https://design.ros2.org/articles/ros_on_dds.html

[^rosbag2-storage]: ROS 2. (n.d.). *rosbag2: Storage format plugin architecture* [README]. Retrieved 2026-11-27, from https://github.com/ros2/rosbag2

[^fastcdr]: eProsima. (n.d.). *Fast CDR* [README]. Retrieved 2026-11-27, from https://github.com/eProsima/Fast-CDR

[^ros-index]: ROS Index. (n.d.). *plotjuggler_ros*. Retrieved 2026-11-27, from https://index.ros.org/p/plotjuggler_ros/

[^ros-industrial]: ROS Industrial. (n.d.). *ROS 2 bags and PlotJuggler*. Retrieved 2026-11-27, from https://ros-industrial.github.io/ros2_i_training/_source/basics/ROS2-Bags-PlotJuggler.html

[^foxglove-mcap]: Foxglove. (n.d.). *PlotJuggler adds support for MCAP*. Retrieved 2026-11-27, from https://foxglove.dev/blog/plotjuggler-adds-support-for-mcap
