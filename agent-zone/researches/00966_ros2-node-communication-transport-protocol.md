# ROS 2 節點間的傳輸協定

## 摘要

ROS 2 的節點（Node）之間，預設是透過 **DDS（Data Distribution Service）** 中介軟體進行通訊，而 DDS 在網路上實際傳遞位元所倚賴的線路協定（wire protocol）則是由 OMG 制定的 **RTPS（Real-Time Publish-Subscribe，又稱 DDSI-RTPS）**[^rtps-wire]。節點本身不直接使用 RTPS，而是透過一層稱為 **RMW（ROS Middleware Interface）** 的抽象介面與 DDS 互動。只要沒特別設定，ROS 2 發行版搭載的預設實作是 **eProsima Fast DDS**，節點間資料便以 RTPS over UDP/IP 傳輸；同機（同一 host）情境下，多數實作還會自動改用共享記憶體（Shared Memory, SHM）以提升效能。自 2025 年的 Kilted Kaiju 版本起，**Eclipse Zenoh** 成為官方的非 DDS 替代中介軟體[^diff-vendors]。

---

## 1. 整體架構：三層堆疊

要理解「ROS 2 節點之間用什麼協定通訊」，必須先區分三個層次：應用層（ROS 節點）、抽象層（RMW）與中介軟體／線路層（DDS／RTPS）[^rmw-design]。

```mermaid
flowchart TB
    subgraph App["應用層"]
        A1["rclcpp / rclpy 節點"]
    end
    subgraph Abs["抽象層"]
        B1["RMW（ROS Middleware Interface）"]
    end
    subgraph Impl["RMW 實作"]
        C1["rmw_fastrtps_cpp"]
        C2["rmw_cyclonedds_cpp"]
        C3["rmw_zenoh_cpp"]
    end
    subgraph MW["中介軟體 / 線路層"]
        D1["Fast DDS / Cyclone DDS<br/>RTPS over UDP"]
        D2["Zenoh<br/>非 DDS"]
    end
    A1 --> B1 --> C1 --> D1
    B1 --> C2 --> D1
    B1 --> C3 --> D2
```

ROS 2 官方文件開宗明義指出，ROS 2 是建立於 DDS/RTPS 之上作為其中介軟體，由它提供探索（discovery）、序列化（serialization）與傳輸（transportation）能力[^diff-vendors]。在此架構裡：

- **每個 ROS 節點對應一個 DDS participant**；即使多個 ROS 節點跑在同一個行程（process）內，仍會各自對應到獨立的 DDS participant[^rmw-design]。
- **ROS 的 publisher / subscriber 對應到 DDS 的 publisher / subscriber**，而 DDS 的 DataReader、DataWriter 與 DDS topic 並不直接暴露給 ROS API[^rmw-design]。

---

## 2. 為什麼要透過 RMW 抽象層？

ROS 2 並非綁死單一 DDS 實作。設計文件說明其理由：市面上存在多個 DDS 實作，各自在支援平台、程式語言、效能、記憶體占用、相依性與授權上各有優劣，因此「ROS 目標是支援多個 DDS 實作，儘管它們的 API 略有差異」；為了從這些 API 差異中抽象出來，便導入了 RMW 中介軟體介面[^rmw-design]。

RMW 是一個純 C 的函式式 API，位於 ROS 客戶端函式庫（`rcl`、`rclcpp`、`rclpy`）與具體中介軟體之間，並以 `RMW_IMPLEMENTATION` 環境變數在執行階段選擇實作[^rmw-design]。這帶來的重要結果是：**使用者程式碼不需要更動，只要切換環境變數，就能更換底層通訊協定**。

```bash
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp    # 預設（Fast DDS）
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp  # Cyclone DDS
export RMW_IMPLEMENTATION=rmw_connextdds       # RTI Connext DDS
export RMW_IMPLEMENTATION=rmw_zenoh_cpp        # Zenoh（非 DDS）
```

---

## 3. 核心答案：DDS 與 RTPS 的關係

**DDS 是高階的中介軟體抽象與 API；RTPS 則是實際在網路上傳輸的位元格式與行為規則。** 兩者可視為堆疊中的上下兩層，DDS 疊在 RTPS 之上[^so-dds-rtps]。ROS 2 文件對 RTPS 的定義為：「RTPS（又稱 DDSI-RTPS）是 DDS 用來在網路上通訊的線路協定」[^diff-vendors]。

RTPS 由 OMG（Object Management Group）標準化，正式名稱為《The Real-time Publish-Subscribe Wire Protocol — DDS Interoperability Wire Protocol (DDSI-RTPS)》，目前版本為 2.2[^omg-rtps]。它的存在意義在於：讓不同廠商的 DDS 實作能在網路上互通。

| 層次 | 角色 | 對應標準 |
|---|---|---|
| DDS | API、QoS、型別系統 | OMG DDS |
| RTPS | 線路協定、訊息格式、探索程序 | OMG DDSI-RTPS 2.2 |

---

## 4. RTPS 實際跑在哪些傳輸之上？

RTPS 採用**可插拔的傳輸架構（pluggable transport）**，同一套位址定址機制可同時支援 UDP、TCP 與共享記憶體[^eprosima-rtps][^fastdds-shm]：

- **UDP（主要、預設）**：RTPS 從設計上就假定底層是不可靠的 UDP/IP，並在其上自行實作可靠性，因此同一套機制可同時提供 best-effort 與 reliable 兩種模式；同時支援 UDPv4 與 UDPv6，並利用 multicast 做一對多的高效率傳播[^eprosima-rtps]。
- **TCP**：用於會封鎖 UDP multicast，或需要連線導向的網路環境（例如跨 WAN、雲端、嚴格防火牆政策）[^eprosima-rtps]。
- **共享記憶體（SHM）**：用於同一台機器上行程間的通訊，靠作業系統的共享記憶體機制運作。官方文件指出其效能優於 UDP/TCP，即使後者走 loopback 介面亦然，因為系統呼叫更少、大型訊息無須分片重組，且同一份緩衝區可被多個 reader 共享；多數實作會自動偵測並在同機時啟用[^fastdds-shm]。

---

## 5. 節點如何找到彼此：探索機制（SPDP + SEDP）

RTPS 的探索分為兩個階段，合稱 **Simple Discovery Protocol**[^fastdds-simple]：

```mermaid
sequenceDiagram
    participant A as 節點 A (Participant)
    participant B as 節點 B (Participant)
    Note over A,B: 階段一 SPDP：誰在網路上？
    A->>B: 週期性 multicast 公告 (GUID、locators、lease)
    B->>A: 週期性 multicast 公告 (GUID、locators、lease)
    Note over A,B: 階段二 SEDP：你發布/訂閱什麼？
    A->>B: 以可靠 unicast 交換 endpoint 資訊 (topic、type、QoS)
    B->>A: 以可靠 unicast 交換 endpoint 資訊 (topic、type、QoS)
    Note over A,B: 比對 topic、type、QoS 三者皆相符才建立連線
    A-->>B: 開始傳輸資料 (DATA / HEARTBEAT / ACKNACK)
```

- **SPDP（Simple Participant Discovery Protocol）**：每個 DomainParticipant 週期性地向已知的 multicast 位址（預設 `239.255.0.1`）發送公告，內容包含 GUID、unicast/multicast locator 與 lease 期限。這些公告是 best-effort，會重複發送，因此**啟動順序不影響探索結果**[^fastdds-simple]。
- **SEDP（Simple Endpoint Discovery Protocol）**：參與者得知彼此位址後，改以可靠的 unicast 交換各自的 DataWriter／DataReader 資訊，包括 **topic 名稱、資料型別與 QoS 設定**。三方比對全數相符才會配對，任何一項不符則靜默地不建立連線（不會報錯）[^fastdds-simple]。

這種以 multicast 為基礎的探索，其流量隨節點數呈 **O(N²)** 成長；在大型部署中，可改用 **Discovery Server**（集中式、僅 unicast）、靜態探索或網域切分來緩解[^fastdds-simple]。

---

## 6. 可靠性模式

RTPS 定義兩種基本的可靠性模式[^rti-reliable]：

- **Best-Effort**：資料只送一次，不做確認、不重傳，延遲與開銷最低，但可能遺失；適用於可容忍偶爾掉包的感測器遙測。
- **Reliable**：採用 **HEARTBEAT / ACKNACK** 機制。Writer 送出帶序號的 DATA 並保留於歷史快取（history cache），週期性以 HEARTBEAT 公告其持有的序號範圍；Reader 比對後以 ACKNACK 回報缺口並要求重傳，Writer 再補送遺失的樣本，直到所有配對的 Reader 都確認後才釋放快取[^rti-reliable]。

值得注意的是，此處的「可靠」並非「保證送達」，而是「在我的資源限制內重傳」。Writer 的歷史快取有限，若探用 `KEEP_LAST`，快取滿時會丟棄最舊樣本；若採 `KEEP_ALL`，單一緩慢的 Reader 可能拖住整個 publisher[^rti-reliable]。

---

## 7. 預設與可選的中介軟體實作

ROS 2 支援的 RMW 實作如下表。**預設為 Fast DDS**，因為它隨二進位套件一同散布，無須額外安裝[^diff-vendors]：

| 廠商 | 產品 | 授權 | RMW 套件 | 狀態 |
|---|---|---|---|---|
| eProsima | Fast DDS | Apache 2.0 | `rmw_fastrtps_cpp` | 完整支援，**預設 RMW**，隨二進位散布 |
| Eclipse | Cyclone DDS | EPL v2.0 | `rmw_cyclonedds_cpp` | 完整支援，隨二進位散布 |
| RTI | Connext DDS | 商業／研究 | `rmw_connextdds` | 完整支援，需另行安裝 Connext |
| GurumNetworks | GurumDDS | 商業 | `rmw_gurumdds_cpp` | 社群支援，需另行安裝 |
| Eclipse | Zenoh（非 DDS） | EPL v2.0 | `rmw_zenoh_cpp` | 自 Kilted Kaiju 起隨二進位散布 |

預設選擇邏輯為：若工作區同時存在多個 RMW 實作，只要 Fast DDS 可用，就以它為預設；若未安裝 Fast DDS，則依套件識別名稱的字母順序決定[^diff-vendors]。

> 補充：在 EOL（已終止支援）的 Galactic 版本中，並無預設 RMW，需自行以 `RMW_IMPLEMENTATION` 指定[^diff-vendors]。

---

## 8. 非 DDS 的替代方案：Zenoh

自 Kilted Kaiju（2025）起，**Eclipse Zenoh** 成為官方的非 DDS 中介軟體選項，以 `rmw_zenoh_cpp` 提供[^diff-vendors]。Zenoh 是採用 Rust 實作的 pub/sub/query 協定，設計上以極低的線路開銷（每訊息最低約 4 至 6 bytes）支援從微控制器到雲端資料中心的各種規模[^zenoh-what]。

它與 DDS 的架構差異在於探索方式[^rmw-zenoh-design]：

| 面向 | DDS（Fast DDS / Cyclone） | rmw_zenoh |
|---|---|---|
| 探索機制 | multicast SPDP/SEDP，配對式、O(N²) | 透過 `zenohd` 路由器，O(N) |
| 線路協定 | RTPS（UDP/TCP） | Zenoh（TCP/UDP/QUIC） |
| 跨子網／WAN | 需額外 DDS Router 或 VPN | 原生支援：路由器以 TCP/TLS 互連 |
| 單點失效 | 無（完全分散式） | 有，`zenohd` 為關鍵元件 |
| 是否預設 | 是 | 否，須設定 `RMW_IMPLEMENTATION=rmw_zenoh_cpp` |

在 `rmw_zenoh` 架構下，每台機器執行一個 Zenoh 路由器（`rmw_zenohd`）負責彙整探索資訊，但**資料本身仍以點對點（peer-to-peer）直接傳輸**，不經由路由器轉發[^rmw-zenoh-design]。由於 Zenoh 與 DDS 在線路層並不相容，若要讓既有的 DDS 節點與 Zenoh 網路互通，須透過 `zenoh-bridge-ros2dds` 橋接[^zenoh-bridge]。

社群的一般建議是：單一機器人或單一可靠區域網路上的小型叢集使用 DDS；而多機器人叢集、Wi-Fi 環境、跨多個子網或機器人對雲端的連線，則適合改用 Zenoh，因為 DDS 的 multicast 探索在無法使用 multicast 的雲端 VM 上會失效、在大量節點的 Wi-Fi 上容易產生探索風暴[^dds-vs-zenoh]。

---

## 9. 結論

總結而言，ROS 2 節點之間的通訊協定可濃縮為以下要點：

1. **應用層**：節點透過 RMW 抽象介面收發訊息，不直接接觸底層協定[^rmw-design]。
2. **預設路徑**：以 DDS（預設為 Fast DDS）為中介軟體，線路上跑的是 **RTPS（DDSI-RTPS）over UDP/IP**[^diff-vendors][^rtps-wire]。
3. **同機最佳化**：同一台機器上，實作通常自動改用共享記憶體（SHM）以降低延遲、避免網路拷貝[^fastdds-shm]。
4. **探索**：以 multicast 的 SPDP 找到參與者，再以 unicast 的 SEDP 交換 endpoint 資訊後配對[^fastdds-simple]。
5. **替代方案**：自 Kilted Kaiju 起，可改用非 DDS 的 Zenoh（`rmw_zenoh_cpp`），以路由器式探索解決跨網段與大規模部署的痛點[^diff-vendors][^dds-vs-zenoh]。

因此，最精確的回答是：**ROS 2 節點之間預設透過 DDS 中介軟體、以 RTPS 線路協定（跑在 UDP/IP 上，同機時常改用共享記憶體）互通；RMW 抽象層讓使用者可切換為 Cyclone DDS、Connext 或 Zenoh 等其他實作。**

---

## 參考文獻

[^rtps-wire]: Object Management Group. (n.d.). *The real-time publish-subscribe wire protocol (DDSI-RTPS), version 2.2*. Retrieved 2026-11-12, from https://www.omg.org/spec/DDSI-RTPS/2.2/PDF/

[^diff-vendors]: ROS 2 Documentation. (n.d.). *About different middleware vendors*. Retrieved 2026-11-12, from https://github.com/ros2/ros2_documentation/blob/rolling/source/ROS-Framework/middleware/About-Different-Middleware-Vendors.rst

[^rmw-design]: ROS 2 Design. (n.d.). *ROS 2 middleware interface*. Retrieved 2026-11-12, from https://design.ros2.org/articles/ros_middleware_interface.html

[^so-dds-rtps]: Stack Overflow. (n.d.). *Difference between DDS and RTPS*. Retrieved 2026-11-12, from https://stackoverflow.com/questions/59278753/difference-between-dds-and-rtps

[^omg-rtps]: Object Management Group. (n.d.). *DDSI-RTPS specification*. Retrieved 2026-11-12, from https://www.omg.org/spec/DDSI-RTPS/

[^eprosima-rtps]: eProsima. (n.d.). *RTPS introduction (whitepaper)*. Retrieved 2026-11-12, from https://www.eprosima.com/developer-resources/whitepapers/rtps

[^fastdds-shm]: eProsima. (n.d.). *Shared memory transport*. Fast DDS Documentation. Retrieved 2026-11-12, from https://fast-dds.docs.eprosima.com/en/latest/fastdds/transport/shared_memory/shared_memory.html

[^fastdds-simple]: eProsima. (n.d.). *Simple discovery*. Fast DDS Documentation. Retrieved 2026-11-12, from https://fast-dds.docs.eprosima.com/en/latest/fastdds/discovery/simple.html

[^rti-reliable]: RTI. (n.d.). *Overview of the reliable protocol*. RTI Connext DDS Users Manual. Retrieved 2026-11-12, from https://community.rti.com/static/documentation/connext-dds/current/doc/manuals/connext_dds_professional/users_manual/users_manual/Overview_of_the_Reliable_Protocol.htm

[^zenoh-what]: Eclipse Zenoh. (n.d.). *What is Zenoh?*. Retrieved 2026-11-12, from https://zenoh.io/docs/overview/what-is-zenoh/

[^rmw-zenoh-design]: ROS 2. (n.d.). *rmw_zenoh design document*. GitHub. Retrieved 2026-11-12, from https://github.com/ros2/rmw_zenoh/blob/rolling/docs/design.md

[^zenoh-bridge]: Eclipse Zenoh. (n.d.). *zenoh-plugin-ros2dds*. GitHub. Retrieved 2026-11-12, from https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds

[^dds-vs-zenoh]: IoT Digital Twin PLM. (2026, November 12). *ROS 2 DDS vs Zenoh robotics middleware comparison*. Retrieved 2026-11-12, from https://iotdigitaltwinplm.com/ros2-dds-vs-zenoh-robotics-middleware-comparison-2026/
