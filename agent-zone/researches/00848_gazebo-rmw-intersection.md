# Gazebo 與 RMW (ROS Middleware) 是否存在交集？

## 摘要

本文回答一個具體的技術問題：**Gazebo 模擬器與 ROS 2 的 RMW（ROS Middleware）抽象層之間是否存在交集？**

結論是：**在「RMW 實作」這個技術層級上，兩者沒有交集。** Gazebo（gz-sim）使用的傳輸層 `gz-transport` 採用 ZeroMQ 加 Protocol Buffers，而非 DDS，因此無法實作 RMW 介面；截至本文撰寫時（2026-11-27），並不存在名為 `rmw_gz`、`rmw_ign` 或 `rmw_gazebo` 的 RMW 實作[^rmwlist][^norMWgz]。兩者的整合發生在**更高一層的橋接層**：`ros_gz_bridge` 作為一個雙協定節點，同時以 `gz-transport` 與 ROS 2 的 DDS 通訊，並在應用層轉換訊息[^rosgz][^bridge]。唯一在架構上「接近」RMW 概念的，是 Gazebo 內部具備可切換傳輸後端（ZeroMQ／Zenoh）的設計，以及 Zenoh 同時被 Gazebo 與 ROS 2 採納為傳輸選項的趨勢[^zenohissue][^rmwzenoh]。

---

## 背景知識（此處先定義，因為報告需自我完足）

### 什麼是 RMW

在 ROS 2 架構中，**RMW（ROS Middleware，中文常譯「中介軟體抽象層」）** 是一組標準化的 C 語言介面，定義應用程式與底層通訊中介軟體之間的合約。應用層（`rclcpp`、`rclpy`）不直接呼叫 DDS，而是呼叫 `rmw`；再由各家廠商提供 `rmw_*` 實作，把 `rmw` 介面映射到具體的中介軟體[^creatermw][^rmwrepo]。

截至 ROS 2 Rolling，官方支援的 RMW 實作如下[^rmwlist]：

| RMW 套件 | 底層中介軟體 | 授權 | 狀態 |
|---|---|---|---|
| `rmw_fastrtps_cpp` | eProsima Fast DDS | Apache 2.0 | 完整支援，預設實作 |
| `rmw_cyclonedds_cpp` | Eclipse Cyclone DDS | EPL v2.0 | 完整支援 |
| `rmw_connextdds` | RTI Connext DDS | 商業／研究授權 | 完整支援 |
| `rmw_gurumdds_cpp` | GurumNetworks GurumDDS | 商業授權 | 社群支援 |
| `rmw_zenoh_cpp` | Eclipse Zenoh | EPL v2.0 | 完整支援（自 Kilted Kaiju 起隨二進位發佈） |

另有 `rmw_fastrtps_dynamic_cpp`（動態 codegen 變體）、`rmw_connextddsmicro`（已棄用）等衍生實作[^creatermw]。**清單中不含任何與 Gazebo 相關的項目**，官方 ROS 2 Rolling 的 `ros2.repos` 建置檔所列的 RMW 倉庫為 `rmw_connextdds`、`rmw_cyclonedds`、`rmw_dds_common`、`rmw_fastrtps`、`rmw_implementation`、`rmw_zenoh`，同樣沒有 Gazebo 相關項[^norMWgz][^ros2repos]。

### 什麼是 Gazebo 的傳輸層

現代的 Gazebo（原名 Ignition Gazebo，套件前綴由 `ign` 改為 `gz`）由多個函式庫組成，其中負責通訊的是 **`gz-transport`**[^gztransport]。它的設計選擇是：**以 Google Protocol Buffers 做序列化、以 ZeroMQ 做傳輸與發現機制**，完全不使用 DDS[^gztransport][^gzcmake]。

`gz-transport` 自 v15.0.0 起也支援**選用的 Zenoh 後端**：使用 Zenoh 協定（透過 `zenoh-c` 與 `zenoh-cpp`）作為第二種傳輸實作，可經由環境變數 `ZENOH_CONFIG` 設定[^akiko][^zenohissue]。後端選擇以 `GZ_TRANSPORT_IMPLEMENTATION` 環境變數於執行時決定，預設值由 CMake 的 `GZ_TRANSPORT_DEFAULT_IMPLEMENTATION` 設定[^akiko]。

| 後端 | 狀態 | 說明 |
|---|---|---|
| ZeroMQ | 預設，恆可用 | ZMQ PUB/SUB/ROUTER 加上自製 UDP 多播發現協定 |
| Zenoh | 選用，自 v15.0.0 起 | 支援共享記憶體，可與 ROS 2 共用設定 |
| DDS（Fast DDS／Cyclone DDS） | **不支援** | 不存在 DDS 後端 |
| MQTT | **不支援** | 不存在 MQTT 後端 |

值得注意：`gz-transport` 的「可切換實作」是**編譯期決定的條件編譯**，而非執行期 `dlopen` 的外掛掃描機制；新增傳輸方式必須修改函式庫原始碼。它與 ROS 生態中「vendor」一詞（指將第三方函式庫重新打包成 ROS 套件的 `gz_transport_vendor`）並非同一概念[^akiko]。

---

## 核心結論：為什麼沒有交集

```mermaid
graph TB
  subgraph ROS2["ROS 2 生態"]
    RL["rclcpp / rclpy<br/>應用層"]
    RMW["rmw 介面"]
    DDS["DDS 實作<br/>Fast DDS / Cyclone DDS / ..."]
    ZR["rmw_zenoh_cpp"]
    RL --> RMW
    RMW --> DDS
    RMW --> ZR
  end
  subgraph GZ["Gazebo 生態"]
    GSIM["gz-sim<br/>模擬引擎"]
    GT["gz-transport"]
    ZMQ["ZeroMQ + Protobuf"]
    ZEN["Zenoh 後端（選用）"]
    GSIM --> GT
    GT --> ZMQ
    GT --> ZEN
  end
  subgraph BR["整合層（橋接，非 RMW）"]
    B["ros_gz_bridge<br/>雙協定節點"]
    C["gz_ros2_control<br/>Gazebo 系統外掛"]
  end
  DDS -.->|"訊息層轉換"| B
  ZMQ -.->|"訊息層轉換"| B
  B -.->|"非中介軟體層"| GT
  C -.->|"載入 controller_manager"| RL
```

### 原因一：`gz-transport` 不是 DDS，無法當 RMW 後端

RMW 抽象的是 DDS 這類**發佈／訂閱中介軟體**。`gz-transport` 雖然同樣提供發佈／訂閱、服務呼叫與資料記錄，但其序列化格式（Protobuf，`.proto` 檔定義，例如 `gz.msgs.StringMsg`、`gz.msgs.Image`）與傳輸語意與 DDS 完全不同[^gztransport]。它**不是 DDS 實作**，因此不可能作為 `rmw` 的底層後端被 `rmw_*` 包裝[^benedict]。

### 原因二：Gazebo 曾明確評估並捨棄 DDS

Gazebo 團隊對 DDS 的取捨有公開紀錄。Open Robotics 的 Nate Koenig 在 2021 年的官方論壇討論串中列出不採用 DDS 的五項理由[^discoursedds]：

1. DDS 當時並非一般 Ubuntu 發行版收錄的 Debian 套件。
2. `ign-transport` 起步時（約 2014 年）開源 DDS 社群尚不存在。
3. DDS 有大量 Ignition 用不到的設定選項。
4. **團隊偏好透過 TCP/IP 取得更快的傳輸，認為 Protobuf 加 ZeroMQ 的組合比 DDS 更快。**
5. Protobuf 是廣泛採用的訊息格式，可槓桿龐大的開發者社群與函式庫。

同一串討論中他並主張 DDS 規格「所有資料都走 UDP」[^discoursedds]（其他參與者補充部分 DDS 實作另有 TCP 擴充，但屬廠商特定行為而非 OMG 規格）。

更早的紀錄可追溯至 2015 年 `gz-transport` 的 issue #26「consider asio networking」，該串在 2018 年由 Nate Koenig 以「We are sticking with zeromq for the foreseeable future.」結案[^issue26]。Gazebo 9.0.0 的發佈說明也記載：Ignition Transport 的開發「選擇 ZeroMQ 取代 boost::asio，並保留 Protobuf 作為訊息定義」[^gazebo9]。

搜尋 `gz-transport` 全部 issue 與 pull request 的結果顯示，**從未有過企圖加入 DDS／RTPS 支援的 PR**；與 DDS 相關的 issue 僅有一則在討論中被拿來與 ZeroMQ、Boost.Asio 比較，一則為 GSOC 2016 的限制主題名稱長度，均非 DDS 提案[^francis]。

### 原因三：`rmw_gz` 一類套件從未存在

針對 `rmw_gz`、`rmw_ign`、`rmw_gazebo` 的搜尋在 GitHub、Sourcegraph 與 index.ros.org 均未找到對應套件；在 `gazebosim` 組織下搜尋 `rmw_` 亦無結果[^norMWgz]。

---

## 唯一實質交集：`ros_gz` 橋接層（架構上是「橋」不是「RMW」）

Gazebo 與 ROS 2 的整合由 **`ros_gz`** 專案提供（舊名 `ros_ign`，更名後保留 `ros_ign_*` 的轉接套件以供相容）[^rosgz]。其倉庫位於 `github.com/gazebosim/ros_gz`，採 Apache 2.0 授權，約 553 顆星[^rosgz]。內含套件包括[^rosgz]：

| 套件 | 用途 |
|---|---|
| `ros_gz` | 拉入全部子套件的中介套件 |
| `ros_gz_bridge` | **核心橋接**：Gazebo Transport 與 ROS 2 之間的雙向轉換 |
| `ros_gz_image` | 影像的單向橋接（Gazebo → ROS `image_transport`） |
| `ros_gz_sim` | 搭配 ROS 使用 Gazebo Sim 的啟動檔與執行檔 |
| `ros_gz_sim_demos` | 示範應用 |
| `ros_gz_point_cloud` | 點雲發佈外掛 |
| `ros_gz_interfaces` | Gazebo 專屬型別的 ROS 介面定義 |
| `test_ros_gz_bridge` | 整合測試 |

### `ros_gz_bridge` 的運作方式

橋接器是一個**單一處理程序內的雙協定節點**：它同時是 ROS 2 節點（以 `rclcpp` 連上 DDS）與 `gz::transport::Node`（連上 ZeroMQ／Protobuf），在應用層做訊息轉換[^bridge]。其類別簽章可見 `ros_gz_bridge/src/bridge_handle.cpp`：

```cpp
BridgeHandle::BridgeHandle(
  rclcpp::Node::SharedPtr ros_node,
  std::shared_ptr<gz::transport::Node> gz_node,
  const BridgeConfig & config)
```

其功能特性包括[^bridge]：

- **方向模式**：`GZ_TO_ROS`、`ROS_TO_GZ` 與預設的 `BIDIRECTIONAL`。
- **型別對應表**：支援約 70 至 80 組配對，例如 `gz.msgs.Image` ↔ `sensor_msgs/msg/Image`、`gz.msgs.LaserScan` ↔ `sensor_msgs/msg/LaserScan`。
- **設定方式**：命令列 `ros2 run ros_gz_bridge parameter_bridge /topic@ROS_TYPE@GZ_TYPE`、YAML 檔、XML launch 檔或 Python launch 檔。
- **QoS 與時間戳**：支援 QoS 設定檔、`override_frame_id`、`override_timestamps_with_wall_time` 等選項。

`package.xml` 的依賴清單可佐證其「雙邊」性質[^benedict]：

```xml
<depend>gz_msgs_vendor</depend>
<depend>gz_transport_vendor</depend>
<depend>rclcpp</depend>
```

**關鍵在於**：`ros_gz_bridge` 是「同時說兩種語言的一個節點」，不是「讓 Gazebo 說 ROS 語言的中介軟體」。Gazebo 一邊仍是 ZeroMQ，ROS 2 一邊仍是 DDS，兩者在 RMW 層彼此不相識。社群亦指出此架構的代價：橋接必須反序列化 `gz::msgs`、複製欄位到 ROS 2 訊息結構、再序列化為 CDR，對高頻感測器會形成明顯的 CPU 與延遲瓶頸[^discoursedds]。

### 另一條支線：`gz_ros2_control`

`gz_ros2_control` 是常被誤認為 RMW 相關的專案，但它在架構上同樣不是 RMW。它位於 `github.com/ros-controls/gz_ros2_control`（Apache 2.0，約 262 顆星），提供一個 Gazebo Sim 系統外掛，用來在 Gazebo 內實例化 `ros2_control` 的 controller manager，並將其連上模擬模型[^rosgz][^gzros2control]。它的角色是「把控制框架接進模擬器」，而非提供通訊中介軟體。

### 歷史對照：Gazebo Classic 的 `gazebo_ros_pkgs`

舊世代整合為 `gazebo_ros_pkgs`（`github.com/ros-simulation/gazebo_ros_pkgs`，約 865 顆星），服務 Gazebo Classic 9 至 11[^gzpkg]。它採用的是「ROS 外掛直接載入 Gazebo 處理程序」的模式，靠 `gazebo_ros`、`gazebo_plugins`、`gazebo_ros_control` 等套件以 ROS 原生發佈／訂閱通訊，而非兩套傳輸之間的橋接[^gzpkg]。該倉庫已因 Gazebo Classic 11 於 2025 年 1 月終止支援而封存[^gzpkg]。**無論新舊，兩者都不涉及 RMW 層。**

---

## 交集的「未來可能性」：Zenoh 是共同交集，但仍非 RMW

雖然 Gazebo 與 RMW 在當下沒有交集，但有一條正在成形的技術路線值得記錄：**Zenoh**。

- Gazebo 方面：`gz-transport` 自 v15.0.0 起可選用 Zenoh 作為後端；追蹤此工作的 issue #559「Use Zenoh in gz-transport」（2024-11-26 開啟、2025-08-26 關閉）由 azeey 與 caguero 負責，其動機明言包含「ROS 2 專案已在 Zenoh 上投入大量資源，Gazebo 若也使用 Zenoh，未來可與 ROS 有更好的整合」[^zenohissue]。後續 issue #698「Integrate the Zenoh router」（經 PR #798 於 2026-02-24 關閉）更允許透過 Zenoh 路由器 `zenohd` 與 ROS 2 共用設定[^francis]。
- ROS 2 方面：`rmw_zenoh_cpp` 是官方首個非 DDS 的 RMW 實作，自 ROS 2 Kilted Kaiju 起隨二進位發佈[^rmwzenoh]。

換言之，**共同的交集是 Zenoh 這個傳輸／中介軟體，而不是「Gazebo 提供一個 RMW」。** 更精確地說，這個交集的形狀是：ROS 2 有 `rmw_zenoh_cpp`（Gazebo 沒有對應物），Gazebo 有 Zenoh 後端（ROS 2 的 RMW 不是它的客戶），兩者共用 Zenoh 生態但各自實作，並非透過 RMW 介面互接。

此外可用於對照的是 `zenoh-plugin-ros2dds`（Eclipse Zenoh 專案，EPL 2.0／Apache 2.0，約 312 顆星），它以 `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp` 為前提，攔截 RMW 層以下的 DDS 流量並改走 Zenoh[^ros2dds]。這是「與 RMW 有交集」的專案，但它**不屬於 Gazebo**，只能作為概念對照。

---

## 對照總表

| 項目 | 所屬 | 是否為 RMW | 與 Gazebo 的關係 |
|---|---|---|---|
| `gz-transport` | Gazebo | 否（ZeroMQ／Zenoh + Protobuf） | Gazebo 自身傳輸層 |
| `gz-transport` Zenoh 後端 | Gazebo | 否 | 選用傳輸後端，v15.0.0 起 |
| `ros_gz_bridge` | Gazebo（`ros_gz`） | 否（雙協定橋接節點） | 在訊息層轉換 |
| `gz_ros2_control` | ros-controls | 否（Gazebo 系統外掛） | 把 `ros2_control` 接進 Gazebo |
| `gazebo_ros_pkgs` | ros-simulation（已封存） | 否（ROS 外掛載入 Gazebo） | Gazebo Classic 舊整合 |
| `rmw_gz` / `rmw_ign` / `rmw_gazebo` | **不存在** | — | — |
| `rmw_zenoh_cpp` | ros2 | **是** | 無直接關係；與 Gazebo 的 Zenoh 後端共用生態 |
| `zenoh-plugin-ros2dds` | Eclipse Zenoh | 否（DDS 橋接外掛） | 無直接關係；概念對照 |

---

## 批判性反思

1. **「交集」一詞需分層界定。** 若把「交集」理解為「同一行程內同時出現於依賴清單」，則 `ros_gz_bridge` 的 `package.xml` 確實同時依賴 `gz_transport_vendor` 與 `rclcpp`，可說有交集[^benedict]。但若理解為「Gazebo 提供或消費 RMW 介面」，答案是明確的否定。本文的判斷採後者，並在正文中明確標示分層，以免歧義。

2. **來源性質與偏誤。** 否定性命題（「不存在」）本質上難以窮盡證明。本文的作法是多路徑交叉驗證：官方 RMW 清單[^rmwlist]、官方 `ros2.repos`[^ros2repos]、`gazebosim` 組織內的符號搜尋[^norMWgz]，以及 `gz-transport` 的 issue 與 PR 全量搜尋[^francis]。三路結果一致。惟 GitHub 搜尋受索引完整性限制，仍可能存在未索引的私有或極冷門專案；若有，其影響力亦趨近於零。

3. **設計理由的時效性。** Nate Koenig 於 2021 年提出的五項理由中，「DDS 不是 Ubuntu 的 Debian 套件」與「當時沒有開源 DDS 社群」在 2026 年已明顯過時[^discoursedds]。然而 Gazebo 團隊並未因此回頭採用 DDS，而是選擇 Zenoh[^zenohissue]，顯示原決策的韌性來自第 4 與第 5 點（效能與生態），而非時空背景因素。這也說明為何「Gazebo 終將支援 DDS」的預期並未實現。

4. **社群對橋接成本的評價需打折看待。** 指出 `ros_gz_bridge` 有 CPU 與延遲瓶頸的貼文出自 2026 年同一論壇討論串，屬使用者觀察而非官方基準測試[^discoursedds]。方向上可信，具體幅度不宜引用為量化結論。

5. **避免過度類推 Zenoh。** 由於 Gazebo 與 ROS 2 都選了 Zenoh，容易被簡化為「Gazebo 正在走向 RMW 化」。但 Gazebo 的 Zenoh 後端是**替換自身的傳輸層**，與「提供 `rmw_gz`」是兩件不同的事[^zenohissue]。截至本文撰寫日，並無任何公開計畫要讓 Gazebo 產出 RMW 實作。

---

## 結論

| 提問 | 答案 |
|---|---|
| Gazebo 與 RMW 有交集嗎？ | **在 RMW 實作層面：沒有。** |
| 那 Gazebo 與 ROS 2 怎麼通訊？ | 透過 `ros_gz_bridge` 在訊息層雙向轉換，Gazebo 走 ZeroMQ／Protobuf，ROS 2 走 DDS。 |
| 有 `rmw_gz` 嗎？ | 沒有，也從未存在[^norMWgz]。 |
| Gazebo 用 DDS 嗎？ | 不用。`gz-transport` 支援 ZeroMQ（預設）與 Zenoh（選用），無 DDS 後端[^akiko]。 |
| 有沒有可能出現？ | 目前無此計畫；Gazebo 的演進方向是 Zenoh 而非 DDS[^zenohissue]。 |

若要用一句話總結：**Gazebo 與 RMW 的關係是「鄰居」而非「交集」——兩者在同一套 ROS 2 系統中協作，但一個住在 ZeroMQ／Protobuf 的房子裡，一個住在 DDS 的房子裡，靠 `ros_gz_bridge` 這道門互相喊話。**

---

## 參考文獻

[^gazebo9]: Open Robotics. (2018, January 25). *Gazebo 9.0.0 release*. Gazebo Classic. Retrieved 2026-11-27, from https://classic.gazebosim.org/blog/gazebo9
[^gztransport]: GazeboSim. (n.d.). *gz-transport*. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport
[^gzcmake]: GazeboSim. (n.d.). *gz-transport CMakeLists.txt*. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport/blob/main/CMakeLists.txt
[^issue26]: GazeboSim. (n.d.). *gz-transport issue #26: Consider asio networking*. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport/issues/26
[^zenohissue]: GazeboSim. (n.d.). *gz-transport issue #559: Use Zenoh in gz-transport*. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport/issues/559
[^rosgz]: GazeboSim. (n.d.). *ros_gz*. Retrieved 2026-11-27, from https://github.com/gazebosim/ros_gz
[^bridge]: GazeboSim. (n.d.). *ros_gz_bridge README*. Retrieved 2026-11-27, from https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_bridge/README.md
[^benedict]: GazeboSim. (n.d.). *ros_gz_bridge package.xml*. Retrieved 2026-11-27, from https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_bridge/package.xml
[^discoursedds]: Koenig, N. (2021, December 6). *Why not ign-transport use DDS?* Open Robotics Discourse. Retrieved 2026-11-27, from https://discourse.openrobotics.org/t/why-not-ign-transport-use-dds/47915
[^gzros2control]: ros-controls. (n.d.). *gz_ros2_control*. Retrieved 2026-11-27, from https://github.com/ros-controls/gz_ros2_control
[^rmwlist]: ROS 2 Documentation. (n.d.). *About different middleware vendors*. Retrieved 2026-11-27, from https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Different-Middleware-Vendors.html
[^creatermw]: ROS 2 Documentation. (n.d.). *Creating an RMW implementation*. Retrieved 2026-11-27, from https://docs.ros.org/en/rolling/ROS-Framework/middleware/Creating-An-RMW-Implementation.rst
[^rmwrepo]: ros2. (n.d.). *rmw: The ROS middleware interface*. Retrieved 2026-11-27, from https://github.com/ros2/rmw
[^rmwzenoh]: ros2. (n.d.). *rmw_zenoh: RMW for ROS 2 using Zenoh*. Retrieved 2026-11-27, from https://github.com/ros2/rmw_zenoh
[^ros2repos]: ros2. (n.d.). *ros2.repos (rolling)*. Retrieved 2026-11-27, from https://github.com/ros2/ros2/blob/rolling/ros2.repos
[^gzpkg]: ros-simulation. (n.d.). *gazebo_ros_pkgs*. Retrieved 2026-11-27, from https://github.com/ros-simulation/gazebo_ros_pkgs
[^ros2dds]: Eclipse Zenoh. (n.d.). *zenoh-plugin-ros2dds*. Retrieved 2026-11-27, from https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds
[^akiko]: GazeboSim. (n.d.). *gz-transport: Transport backends and environment variables*. Retrieved 2026-11-27, from https://gazebosim.org/api/transport/15/envvars.html
[^norMWgz]: ROS Index. (n.d.). *Package index: rmw implementations*. Retrieved 2026-11-27, from https://index.ros.org/p/rmw_implementation/
[^francis]: GazeboSim. (n.d.). *gz-transport issues: Zenoh and DDS label queries*. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport/issues?q=is%3Aissue+zenoh

### 否定性命題的查證方法說明

「不存在某套件」本質上無法以單一來源證明，故本文以多路徑交叉驗證支持上述判斷，取樣範圍如下：

- 針對 `rmw_gz`、`rmw_ign`、`rmw_gazebo` 於 GitHub、Sourcegraph 及 index.ros.org 的搜尋：無對應 RMW 套件[^norMWgz]。
- 針對 `gazebosim` 組織內 `rmw_` 的符號搜尋：無結果[^norMWgz]。
- `gz-transport` 全部 issue 與 PR 中以 DDS、RTPS、Fast DDS、Cyclone DDS 為關鍵字的搜尋：無任何加入 DDS 支援的提案；僅有 issue #26 的比較性討論與 issue #43（GSOC 2016，主題名稱長度限制）兩則不相關結果[^francis]。
- 針對 `gz-transport` 後端實作與環境變數機制的原始碼與官方說明交叉比對：確認後端僅 ZeroMQ 與 Zenoh 兩種[^akiko]。
- 針對 `ros_gz` 專案結構、橋接器原始碼與依賴清單的檢視：確認其為雙協定節點而非 RMW 實作[^benedict]。
