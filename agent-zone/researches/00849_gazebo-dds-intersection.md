# Gazebo 與 DDS 是否存在交集？

本報告探討機器人模擬器 Gazebo 與 OMG 制定的資料分散式服務標準 DDS (Data Distribution Service) 之間是否存在關聯、整合或交會。報告以官方文件、原始碼庫與開發者社群的公開討論為依據，逐一檢驗「Gazebo 內部是否使用 DDS」、「兩者如何透過 ROS 2 接軌」、「是否存在繞過 ROS 2 的直接 DDS 整合」等問題。

**核心結論（先講結論）**：Gazebo 本身**不使用 DDS** 作為內部通訊機制，其原生傳輸層 `gz-transport` 採用 **Google Protocol Buffers 序列化 + ZeroMQ（可選 Zenoh）** 傳輸[^gztransport-readme]。兩者的交集幾乎完全發生在 **ROS 2 生態**：ROS 2 以 DDS 作為中介層，透過 `ros_gz_bridge` 之類的橋接程式與 Gazebo 交換訊息[^gazebo-ros2-integration]。**直接、不經 ROS 2 的 DDS↔Gazebo 整合確實存在，但已是停更多年的第三方專案**[^rti-gazebo-dds]。

---

## 1. 名詞界定

為避免混淆，先釐清本報告涉及的幾個實體：

| 名詞 | 說明 |
| --- | --- |
| **Gazebo Classic** | 舊世代 Gazebo（版本 1 至 11），已於 2025 年 1 月終止支援[^gazebo-classic-eol] |
| **Gazebo Sim**（前稱 **Ignition Gazebo**） | 新一代 Gazebo，以 Gazebo Harmonic、Ionic 等「發行版代號」命名[^gazebo-harmonic] |
| **gz-transport**（前稱 **ignition-transport**） | Gazebo Sim 的原生訊息傳輸函式庫，獨立於 ROS 之外的 pub/sub 系統[^gztransport-readme] |
| **DDS** | OMG (Object Management Group) 制定的發布/訂閱資料交換標準，以 RTPS (Real-Time Publish-Subscribe) 為線上交換協定[^omg-dds] |
| **DDS 實作** | Fast DDS (eProsima)、Cyclone DDS (Eclipse)、RTI Connext、OpenDDS 等[^fastdds][^cyclonedds] |
| **RMW** | ROS Middleware Interface，ROS 2 用來抽換底層 DDS 實作的抽象層[^rmw] |

---

## 2. Gazebo 內部通訊：不是 DDS

### 2.1 官方文件明載的傳輸機制

Gazebo Transport（`gz-transport`）的說明文件寫道：

> 「Gazebo Transport discovers, serializes and delivers messages to the destinations using a combination of custom code and **ZeroMQ**.」[^gztransport-readme]

較新的 API 文件更明確列出兩種中介層後端：

> 「Gazebo Transport discovers, serializes and delivers messages to the destinations using a combination of custom code and a middleware backend. **Currently, two middleware backends are available: ZeroMQ and Zenoh.**」[^gztransport-intro]

也就是說，序列化用 **Protobuf**、傳輸用 **ZeroMQ**（預設）或 **Zenoh**（後期新增），**DDS 不在清單內**[^gztransport-intro]。

### 2.2 建置系統的佐證

`gz-transport` 的 `CMakeLists.txt` 以變數 `GZ_TRANSPORT_IMPLEMENTATION_LIST` 追蹤可用的中介層實作，內容僅有 `zeromq` 與選擇性的 `zenoh`；預設後端由 `GZ_TRANSPORT_DEFAULT_IMPLEMENTATION` 設為 `zeromq`[^gztransport-cmake]。設定樣板 `config.hh.in` 僅定義 `HAVE_ZENOH`，**沒有任何 `HAVE_DDS` 之類的旗標**[^gztransport-config]。

### 2.3 後端選擇方式

使用者可在執行期以環境變數切換後端：設定 `GZ_TRANSPORT_IMPLEMENTATION=zeromq` 或 `GZ_TRANSPORT_IMPLEMENTATION=zenoh`[^gztransport-cmake]。Zenoh 後端最早於 2025 年前後導入，其追蹤議題（issue #559）在 2025 年 8 月關閉[^gztransport-zenoh-issue]。

---

## 3. 為何 Gazebo 不用 DDS？官方理由

Gazebo 維護者曾多次公開解釋這個設計選擇。在 Open Robotics 論壇的討論串「Why not ign-transport use DDS?」中，維護者 Nate Koenig 列出五點理由[^why-not-dds]：

1. **套件可用性**：「DDS was not, and maybe still is not, a debian package released in normal Ubuntu distributions.」（當時 DDS 並非 Ubuntu 標準套件）
2. **社群規模**：「There was no open-source community around DDS when ign-transport started.」（ign-transport 起步時 DDS 尚無開源社群）
3. **設定複雜度**：「DDS has a lot of configuration options that are not needed by Ignition.」
4. **效能取向**：「We'd rather have a faster transport via TCP/IP than rely on UDP. **The protobuf + zeromq setup is faster than DDS.**」
5. **生態相容性**：「Protobuf is a widely adopted message format that let's us leverage a large community of developers and libraries.」

同一討論串中，Nate Koenig 另外指出：

> 「The DDS specification does not allow for TCP/IP, everything is UDP.」[^why-not-dds-post7]

而維護者 Carlos Agüero 補充了同行程內的溝通最佳化細節：

> 「Ignition Transport doesn't use ZeroMQ with nodes within the same process. It doesn't even serialize the messages.」[^why-not-dds-post6]

在另一場關於「ROS 與 Ignition Gazebo 為何沒有收斂」的討論中，Nate Koenig 亦表示：

> 「Most of the time simulation is run self-contained on a single PC, and the features contained in DDS are not needed in this type of setup. Instead, we opted for the performance and open-source nature of **ZeroMQ and Protobuf**.」[^why-diverging]

**小結**：Gazebo 選擇 ZeroMQ + Protobuf 的理由涵蓋套件佈署便利性、效能、以及模擬情境多為單機自足的假設，而非技術上無法整合 DDS。值得留意的是，上述論點部分已被時代推移削弱——如今 Fast DDS 與 Cyclone DDS 皆已是 Ubuntu 標準套件[^fastdds][^cyclonedds]，DDS 開源社群也因 ROS 2 而大幅成長。

---

## 4. 兩者的交集：主要發生在 ROS 2

### 4.1 `ros_gz_bridge`：DDS ↔ gz-transport 的轉換層

Gazebo 與 ROS 2 整合時，DDS 才正式進入畫面。Gazebo 官方文件說明：

> 「`ros_gz_bridge` provides a network bridge which enables the exchange of messages between ROS 2 and Gazebo Transport.」[^gazebo-ros2-integration]

橋接程序的運作方式是：一方面訂閱 Gazebo Transport 的 Protobuf 訊息，另一方面以 ROS 2 的訊息型別（經 CDR 序列化）發布到 DDS 網路上，反之亦然。這意味著每一則跨越橋樑的訊息都要經歷 **Protobuf 反序列化 → 欄位複製 → CDR 序列化** 的流程。社群對此架構的副作用亦有討論：

> 「The divergence between Gazebo speaking Protobuf and ROS 2 speaking DDS/CDR created an unfortunate architectural divide. The resulting ros_gz_bridge has to deserialize gz::msgs, copy fields into ROS 2 .msg structs, and serialize into CDR—which becomes a noticeable CPU and latency bottleneck.」[^why-not-dds-post14]

### 4.2 相關套件一覽

| 套件 | 角色 | 中介層 | 序列化 |
| --- | --- | --- | --- |
| `gz-transport` | Gazebo Sim 原生傳輸 | ZeroMQ（預設）／Zenoh | Protobuf |
| `ignition-transport` | `gz-transport` 舊名 | ZeroMQ | Protobuf |
| `ros_gz`（統包） | ROS 2 ↔ Gazebo 整合 | DDS ↔ ZeroMQ | CDR ↔ Protobuf |
| `ros_gz_bridge` | 主題／服務橋接 | DDS ↔ ZeroMQ | CDR ↔ Protobuf |
| `ros_gz_image` | 影像傳輸最佳化橋接 | DDS ↔ ZeroMQ | CDR ↔ Protobuf |
| `ros_gz_sim` | 啟動檔與工具 | — | — |
| `gazebo_ros_pkgs` | Gazebo Classic ↔ ROS 外掛 | ROS 1：TCPROS；ROS 2：DDS | 依訊息型別 |
| `gz_transport_vendor` | 從 ROS 2 Jazzy 起提供的 Gazebo 傳輸套件 | ZeroMQ／Zenoh | Protobuf |

`ros_gz_bridge` 與 `gz_transport_vendor` 皆刊載於 ROS 套件索引[^ros-gz-bridge-index][^gz-transport-vendor-index]。

### 4.3 Gazebo Classic 的差異

Gazebo Classic 採用 `gazebo_ros_pkgs`，其做法是把 ROS 外掛**直接載入模擬器行程內**[^gazebo-ros-pkgs]，因此若搭配 ROS 2，外掛本身即直接使用 DDS，無需額外橋接程序。這與 Gazebo Sim 的「獨立傳輸層 + 獨立橋接程序」架構形成對比[^gazebo-classic-migration]。

---

## 5. 繞過 ROS 2 的直接 DDS 整合

若嚴格要求「不經 ROS 2」的 DDS↔Gazebo 整合，則目前僅有極少數選項，且大多已停滯：

### 5.1 RTI Gazebo DDS Plugins（已停更）

- 專案：`rticommunity/gazebo-dds-plugins`[^rti-gazebo-dds]
- **星數：27**；最後一次提交為 **2018-10-23**；授權 Apache-2.0
- 內容：為 **Gazebo Classic** 提供系統外掛，讓 DDS 應用程式直接與模擬器溝通，涵蓋 API、相機／立體相機、雷射掃描、碰撞、IMU、差速驅動、電梯等外掛
- 限制：綁定 **商用 RTI Connext DDS**，且僅支援 Gazebo Classic

此專案是目前唯一「直接、不經 ROS 2」的 DDS↔Gazebo 整合範例，但因其停更多年、依賴商業授權、且目標平台已終止支援[^gazebo-classic-eol]，實務上難以採用。

### 5.2 CoCoSim（學術研究）

CoCoSim 是一個以 **DDS 為中介層**的聯合模擬 (co-simulation) 框架，將 Gazebo（物理模擬）與 ns-3（網路模擬）整合，用於多機器人無線通訊實驗；論文發表於 2023 年 2 月，作者來自烏拉圭共和國大學[^cocosim]。[^cocosim-paper] 這是 DDS 作為 Gazebo 整合層的學術案例，但屬研究雛形，非可直接使用的產品。

### 5.3 Zenoh DDS 橋接（間接相關）

`eclipse-zenoh/zenoh-plugin-dds`（**星數 227**，持續維護中）可將 DDS 流量透明地導向 Zenoh 網路，支援 discovery 轉發、流量過濾、共享記憶體與 DDS Security[^zenoh-dds-plugin]。它本身**不是** Gazebo 外掛，而是通用 DDS 路由橋接；不過由於 Gazebo Transport 已支援 Zenoh 後端[^gztransport-intro]，此工具在概念上提供了「DDS 應用 ↔ Zenoh ↔ Gazebo」的間接路徑。須注意其 README 明言不建議 ROS 2 使用者採用（ROS 2 使用者應改用 `zenoh-plugin-ros2dds`）[^zenoh-dds-plugin]。

### 5.4 反向趨勢：繞過 DDS 以換取效能

值得注意的是，Gazebo 生態中甚至出現了**反向**的需求：`emcon_gz_hardware_interface` 是一個「DDS-bypassing hardware interface」專案，訴求在高頻模擬流量中**移除 DDS 開銷**以提升效能[^emcon]。這進一步佐證 Gazebo 社群對 DDS 的態度偏向「效能考量下能避則避」，而非積極擁抱。

### 5.5 其他

`sidharthmohannair/ardupilot-ros2-dds-starter`（**星數 6**）示範以 Micro-XRCE-DDS 連接 ArduPilot SITL 與 Gazebo，但其控制端仍依賴 ROS 2 節點與 `micro_ros_agent`，並非純粹的非 ROS 2 方案[^ardupilot-dds]。

---

## 6. 架構關係圖

```mermaid
graph LR
    subgraph GazeboSim["Gazebo Sim (Harmonic/Ionic)"]
        GZT["gz-transport<br/>Protobuf 序列化"]
        ZMQ["ZeroMQ 後端（預設）"]
        ZEN["Zenoh 後端（可選）"]
        GZT --> ZMQ
        GZT --> ZEN
    end

    subgraph ROS2["ROS 2 生態"]
        RMW["RMW 抽象層"]
        FDDS["Fast DDS（預設）"]
        CDDS["Cyclone DDS"]
        CNXT["RTI Connext"]
        RMW --> FDDS
        RMW --> CDDS
        RMW --> CNXT
    end

    BRIDGE["ros_gz_bridge<br/>CDR ↔ Protobuf 轉換"]
    ZMQ <-->|"gz 主題"| BRIDGE
    BRIDGE <-->|"ROS 2 主題"| RMW

    subgraph Classic["Gazebo Classic（已 EOL）"]
        GRP["gazebo_ros_pkgs<br/>外掛直接載入行程"]
        RTIP["RTI gazebo-dds-plugins<br/>2018 停更"]
    end
    GRP -.->|"ROS 2 時直接使用 DDS"| RMW
    RTIP -.->|"直接 DDS，不經 ROS 2"| FDDS

    classDef dead fill:#eee,stroke:#999,stroke-dasharray: 4 2
    class Classic,GRP,RTIP dead
```

圖中虛線框代表已終止支援或停更的元件。

---

## 7. 結論

**是，兩者存在交集，但交集的性質需要精確界定：**

1. **Gazebo 內部不使用 DDS。** 其原生傳輸層 `gz-transport` 以 Protobuf + ZeroMQ（可選 Zenoh）為基礎，建置系統與設定樣板皆無 DDS 旗標[^gztransport-cmake][^gztransport-config]。

2. **主要交集是 ROS 2 生態的橋接。** DDS 是 ROS 2 的中介層；透過 `ros_gz_bridge` 等套件，訊息在 DDS（CDR）與 gz-transport（Protobuf）之間往返轉換[^gazebo-ros2-integration]。這是目前實務上最主要的交會點。

3. **Gazebo Classic 與 ROS 2 的組合是例外。** 其外掛直接載入模擬器行程，因此能直接使用 DDS，無橋接程序[^gazebo-ros-pkgs]。

4. **直接、不經 ROS 2 的 DDS 整合存在但已凋零。** 唯一的實例是 2018 年後停更、依賴商用 RTI Connext 的 `gazebo-dds-plugins`[^rti-gazebo-dds]。

5. **官方曾明確拒絕 DDS。** 維護者以套件可用性、社群、效能與設定複雜度為由選擇 ZeroMQ + Protobuf[^why-not-dds]。

---

## 8. 來源批判性反思

- **時效性落差**：官方拒絕 DDS 的理由（如「DDS 不是 Ubuntu 標準套件」、「DDS 沒有開源社群」）反映的是 2015 年前後的環境；現今 Fast DDS 與 Cyclone DDS 皆已納入 Ubuntu 套件，且因 ROS 2 而擁有活躍社群[^fastdds][^cyclonedds]。因此這些理由的**說服力已被時間削弱**，但 Gazebo 團隊尚未因此改變架構決策。
- **官方文件的權威性**：`gz-transport` 的 README 與 API 文件屬一手來源，可信度高；惟 README 內容較舊（未提及 Zenoh），需與較新的 API 文件併讀[^gztransport-readme][^gztransport-intro]。
- **社群論述的立場**：Open Robotics 論壇的討論來自專案維護者本人，屬一手且具權威性，但本質上是**支持既有決策的自我陳述**，未必涵蓋所有反面論證。部分回覆（如 2026 年的事後回顧）則指出了既有架構的效能代價[^why-not-dds-post14]。
- **第三方專案的活躍度**：`gazebo-dds-plugins` 僅 27 顆星且停更逾七年[^rti-gazebo-dds]，`ardupilot-ros2-dds-starter` 僅 6 顆星[^ardupilot-dds]，兩者皆屬低活躍度專案；本報告仍予收錄，因在「直接 DDS↔Gazebo」此一冷門題目下，可選項目本就稀少。
- **術語陷阱**：Zenoh 經常與 DDS 被相提並論為「新一代 ROS 2 中介層選項」，但 Zenoh **並非 DDS 實作**，兩者不應混為一談[^gztransport-zenoh-issue]。

---

## 參考文獻

[^gztransport-readme]: GazeboSim. (n.d.). *gz-transport* [Source code repository]. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport

[^gztransport-intro]: Open Robotics. (n.d.). *Gazebo Transport: Introduction*. Retrieved 2026-11-27, from https://gazebosim.org/api/transport/15/introduction.html

[^gztransport-cmake]: GazeboSim. (n.d.). *CMakeLists.txt* [Source code]. In gz-transport. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport/blob/main/CMakeLists.txt

[^gztransport-config]: GazeboSim. (n.d.). *config.hh.in* [Source code]. In gz-transport. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport/blob/main/include/gz/transport/config.hh.in

[^gztransport-zenoh-issue]: GazeboSim. (2025-08). *Zenoh support in gz-transport* [GitHub issue #559]. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-transport/issues/559

[^gazebo-ros2-integration]: Open Robotics. (n.d.). *ROS 2 integration with Gazebo*. Retrieved 2026-11-27, from https://gazebosim.org/docs/latest/ros2_integration/

[^why-not-dds]: Koenig, N. (2021). *Why not ign-transport use DDS?* [Online forum post]. Open Robotics Discourse. Retrieved 2026-11-27, from https://discourse.openrobotics.org/t/why-not-ign-transport-use-dds/47915/3

[^why-not-dds-post6]: Agüero, C. (2021). *Why not ign-transport use DDS?* [Online forum post, #6]. Open Robotics Discourse. Retrieved 2026-11-27, from https://discourse.openrobotics.org/t/why-not-ign-transport-use-dds/47915/6

[^why-not-dds-post7]: Koenig, N. (2021). *Why not ign-transport use DDS?* [Online forum post, #7]. Open Robotics Discourse. Retrieved 2026-11-27, from https://discourse.openrobotics.org/t/why-not-ign-transport-use-dds/47915/7

[^why-not-dds-post14]: Open Robotics Discourse. (2026). *Why not ign-transport use DDS?* [Online forum post, #14]. Retrieved 2026-11-27, from https://discourse.openrobotics.org/t/why-not-ign-transport-use-dds/47915/14

[^why-diverging]: Koenig, N. (2019). *Why are ROS and Ignition Gazebo diverging, or not converging?* [Online forum post, #8]. Open Robotics Discourse. Retrieved 2026-11-27, from https://discourse.openrobotics.org/t/why-are-ros-and-ignition-gazebo-diverging-or-not-converging/9513/8

[^gazebo-classic-eol]: Open Robotics. (2025-01). *Gazebo Classic end of life*. Retrieved 2026-11-27, from https://gazebosim.org/docs/latest/migrating_gazebo_classic_ros2_packages/

[^gazebo-harmonic]: Open Robotics. (n.d.). *Gazebo Harmonic*. Retrieved 2026-11-27, from https://gazebosim.org/docs/harmonic/

[^gazebo-classic-migration]: Open Robotics. (n.d.). *Migrating Gazebo Classic ROS 2 packages*. Retrieved 2026-11-27, from https://gazebosim.org/docs/latest/migrating_gazebo_classic_ros2_packages/

[^gazebo-ros-pkgs]: Open Source Robotics Foundation. (n.d.). *gazebo_ros_pkgs*. Retrieved 2026-11-27, from https://wiki.ros.org/gazebo_ros_pkgs

[^omg-dds]: Object Management Group. (n.d.). *Data Distribution Service (DDS)*. Retrieved 2026-11-27, from https://www.omg.org/omg-dds-portal/

[^fastdds]: eProsima. (n.d.). *Fast DDS* [Source code repository]. Retrieved 2026-11-27, from https://github.com/eProsima/Fast-DDS

[^cyclonedds]: Eclipse Foundation. (n.d.). *Eclipse Cyclone DDS* [Source code repository]. Retrieved 2026-11-27, from https://github.com/eclipse-cyclonedds/cyclonedds

[^rmw]: Open Robotics. (n.d.). *ROS Middleware Interface (RMW)*. Retrieved 2026-11-27, from https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Different-Middleware-Vendors.html

[^ros-gz-bridge-index]: ROS Index. (n.d.). *ros_gz_bridge*. Retrieved 2026-11-27, from https://index.ros.org/p/ros_gz_bridge/

[^gz-transport-vendor-index]: ROS Index. (n.d.). *gz_transport_vendor*. Retrieved 2026-11-27, from https://index.ros.org/p/gz_transport_vendor/

[^rti-gazebo-dds]: RTI Community. (2018-10-23). *gazebo-dds-plugins* [Source code repository]. Retrieved 2026-11-27, from https://github.com/rticommunity/gazebo-dds-plugins

[^cocosim]: Universidad de la República. (n.d.). *CoCoSim homepage*. Retrieved 2026-11-27, from https://cocosim.pages.fing.edu.uy/homepage/en/

[^cocosim-paper]: CoCoSim authors. (2023-02). *CoCoSim: A co-simulation framework for Gazebo and ns-3 using DDS*. Retrieved 2026-11-27, from https://link.springer.com/chapter/10.1007/978-3-031-26236-4_22

[^zenoh-dds-plugin]: Eclipse Zenoh. (n.d.). *zenoh-plugin-dds* [Source code repository]. Retrieved 2026-11-27, from https://github.com/eclipse-zenoh/zenoh-plugin-dds

[^emcon]: Open Robotics Discourse. (n.d.). *Release: emcon_gz_hardware_interface, a DDS-bypassing hardware interface for Gazebo Harmonic*. Retrieved 2026-11-27, from https://discourse.openrobotics.org/t/release-emcon-gz-hardware-interface-a-dds-bypassing-hardware-interface-for-gazebo-harmonic/54549

[^ardupilot-dds]: Mohannair, S. (2025). *ardupilot-ros2-dds-starter* [Source code repository]. Retrieved 2026-11-27, from https://github.com/sidharthmohannair/ardupilot-ros2-dds-starter
