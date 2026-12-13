# Eclipse Zenoh 介紹

## 摘要

Eclipse Zenoh 是一套由 Eclipse 基金會託管的開源通訊協定（protocol），目標是用單一抽象同時涵蓋「移動中的資料（data in motion）」、「靜止的資料（data at rest）」與「運算（computations）」三種情境[^overview]。它以 Rust 為主要實作語言，並提供 C、C++、Python、Java、Kotlin、TypeScript、Go 等多語言綁定[^overview]。Zenoh 的設計宗旨在於去除傳統物聯網（IoT）與機器人領域中「協定動物園」的碎片化問題，讓同一套協定從微控制器（microcontroller）一路延伸到資料中心[^whatis]。本報告說明其命名與歷史、架構與核心概念、傳輸層、周邊生態，以及在 ROS 2 與產業中的應用，並附上來源評估。

## 一、名稱與定位

Zenoh 的發音為 /zeno/，名稱具有雙重意涵[^whatis]：

- **哲學層面**：向古希臘哲學家埃利亞的芝諾（Zeno of Elea，以運動與無限的悖論著稱）與季蒂昂的芝諾（Zeno of Citium，斯多噶學派創始人，強調極簡與紀律）致敬。
- **縮寫層面**：**Z**ero **E**ndpoint **N**etwork **O**verhead **H**andover，意指在各層級都追求「零不必要開銷」。

Zenoh 自我定位為「零開銷網路協定」，試圖統一移動中的資料、靜止的資料與運算，同時保留極高的時間與空間效率[^gh]。傳統上，發布/訂閱（pub/sub）解決了移動中資料的「位置透明性（location transparency）」，但對「地理分散的儲存查詢」卻沒有對應抽象；Zenoh 主張把這個缺口補上，讓應用程式查詢一個鍵值表達式（key expression）時，無須知道資料實際位於何處[^whatis]。

## 二、歷史與治理

| 時間 | 事件 |
|------|------|
| 2019-12-05 | Angelo Corsaro 向 Eclipse 基金會提出 `iot.zenoh` 專案提案[^proposal] |
| 2021-09-30 | 首個 Eclipse 版本 0.5.0（Aithusa），為第一個以 Rust 重寫的版本[^timeline] |
| 2024-10-21 | 1.0.0（Firesong）發布，API 與協定正式穩定[^firesong] |
| 2026-04 | 1.9.0（Longwang）引入 Regions 架構與 QUIC 串流多工[^timeline] |
| 2026-10-28 | 最新穩定版 1.10.2 發布[^releases] |

Zenoh 是 Eclipse IoT 傘下的 **iot.zenoh** 專案，目前狀態為「Incubating（孵化中）」[^eclipse]。原始版本以 OCaml 撰寫，2020 年 1 月起改以 Rust 重寫[^timeline]。專案領導人（project leads）為 Angelo Corsaro 與 Yong He，主要提交者多隸屬於 ZettaScale Technology[^proposal]。

**授權**：Zenoh 採雙授權，允許在 **Eclipse Public License 2.0（EPL-2.0）或 Apache License 2.0** 之間擇一[^license]。這種寬鬆授權有利於商業採用。

**商業主體**：ZettaScale Technology 是 Zenoh 的創造者與主要商業推手。該公司於 2022 年 5 月從 ADLINK Technology 分拆成立，創辦人 Angelo Corsaro 兼任執行長與技術長，也是 Zenoh 協定的發明者[^zetta]。ZettaScale 同時維護 Eclipse Cyclone DDS，並提供 Zenoh 的商業版本與技術支援[^zetta]。

## 三、架構與節點角色

Zenoh 網路是一張由節點構成的圖（graph of nodes），每個節點扮演三種角色之一：

```mermaid
graph TD
    subgraph 路由骨幹["Router 骨幹 (zenohd)"]
        R1["Router 1"]
        R2["Router 2"]
        R1 <-->|"TCP / TLS / QUIC"| R2
    end
    C1["Client A<br/>僅連一條連線"] --> R1
    C2["Client B<br/>僅連一條連線"] --> R1
    P1["Peer 1"] <--> R1
    P2["Peer 2"] <--> P1
    C3["Client C"] --> R2
    P1 <-.->|"多播探索 224.0.0.224:7446"| P2
```

- **Router（`zenohd`）**：獨立常駐程式，主動在各 session 之間路由訊息，維護網域內所有鍵值表達式的路由表，並可載入外掛（plugin）；多個 Router 可組成叢集以提供備援與負載分散[^roles]。
- **Peer**：直接與其他 Peer 或 Router 相連，參與區域網路上的同儕探索，會轉發訊息給相鄰節點，但不維護全域路由表[^roles]。
- **Client**：僅連接「一個」Router 或 Peer，將所有路由工作委由其連接點處理，資源足跡最小，適合微控制器與 `no-std` 環境[^roles]。

三種部署型態可在執行期組合：**對等（peer-to-peer）**、**代理（brokered）**、**路由（routed）**[^whatis]。Zenoh 1.9.x 進一步引入 **Regions（區域）** 概念，支援可嵌套的子區域與自訂閘道關係，讓網路階層可深至洲際規模[^whatis]。此外，Zenoh 1.0.0 引入的 **Interest Protocol** 改變了路由行為：訂閱者、查詢者與存活（liveliness）宣告不再被傳播到處，只發布到最近的 Router，大幅改善可擴充性[^firesong]。

## 四、核心概念

### 4.1 鍵值表達式（Key Expressions）

Zenoh 以斜線分隔的路徑字串統一命名所有資源，並支援萬用字元[^keyexpr]：

| 表達式 | 含義 |
|--------|------|
| `sensors/room1/temperature` | 精確資源 |
| `sensors/*/temperature` | 單層萬用字元（`*` 代表一個段落） |
| `sensors/**/temperature` | 多層萬用字元（`**` 代表任意層數） |
| `**/temperature` | 任意位置的溫度資源 |

Router 會對鍵值表達式做交集（intersection）與包含（inclusion）判斷，以便高效比對發布與訂閱[^whatis]。

### 4.2 發布/訂閱（Publish / Subscribe）

發布者宣告要產生資料的鍵值表達式，訂閱者宣告有興趣的鍵值表達式（可含萬用字元），Router 依交集進行比對[^pubsub]。訊息支援可靠（Reliable）與盡力而為（BestEffort）等可靠度層級、分片（fragmentation）與線路層批次（batching）[^whatis]。接收到的 `Sample` 包含 `key_expr`、`payload`、`encoding`、`timestamp` 與 `kind`（Put/Delete）[^whatis]。

### 4.3 查詢與查詢者（Query / Queryables）

- **Queryable** 是應用程式宣告的處理器，負責回應符合某鍵值表達式的 `get()` 請求，這是 Zenoh 對「靜止的資料」與「遠端運算」的抽象[^queryables]。
- **Get** 由請求方送出查詢，Router 將其扇出（fan out）至所有符合的 Queryable，並以非同步方式收集回覆[^queryables]。
- Queryable 可回傳快取值（如同儲存）、即時運算結果（如同 RPC 服務），或再扇出至其他 Zenoh 資源[^queryables]。
- 支援 **consolidation**（如 `ConsolidationMode::Latest`），避免回傳過時資料[^queryables]。

這種設計刻意模糊了「從儲存取值」與「即時運算」的界線[^whatis]。

### 4.4 儲存（Storages）

**Storage** 是 Zenoh Router 的外掛，負責持久化發布資料，並在未來的 `get()` 請求中回應該資料，全程具備位置透明性[^storages]。常見後端包括[^plugins]：

- `memory`（內建）
- `rocksdb`（持久化鍵值）
- `influxdb`（時序資料庫）
- `s3`（AWS S3 / MinIO 等相容物件儲存）
- 檔案系統（每個鍵值存成檔案）

## 五、傳輸層

Zenoh 支援多種連結（link），並可依可靠度與優先序標記（`?rel=`、`?prio=`）進行多重連結選擇[^firesong][^transport]：

| 傳輸 | 方案（scheme） | 說明 |
|------|---------------|------|
| TCP | `tcp/` | 可靠、連線導向單播（預設） |
| UDP | `udp/` | 單播或多播；盡力而為 |
| TLS | `tls/` | TCP over TLS，支援伺服器端驗證與 mTLS 雙向驗證 |
| QUIC | `quic/` | 基於 UDP、已加密、支援串流多工、不可靠資料包與混合可靠度 |
| WebSocket | `ws/` | 供瀏覽器/Node.js（zenoh-ts）使用 |
| Unix Domain Socket | `unix/` | 本機行程間通訊 |
| Serial | `serial/` | 嵌入式/受限連結（UART、RS-232 等） |
| VSock | `vsock/` | 虛擬機通訊 |
| 共享記憶體 | `shared-memory` 特性 | 主機內零複製（zero-copy）通訊 |

**多播探索**：Zenoh 使用 UDP 多播進行自動探索，多播群組為 **224.0.0.224**，UDP 連接埠 **7446**；若環境不支援多播，可改用 **gossip scouting**，由節點代為轉發已探索到的節點資訊[^scouting]。單播連結（TCP、TLS、QUIC、UDP 單播）採 INIT/OPEN 握手；多播連結則以週期性 JOIN 訊息公告[^transport]。

**開銷**：Zenoh 每則訊息僅需約 **4–6 位元組**的線路開銷，適合低功耗廣域網路（LPWAN）與 LowPAN[^whatis]。

## 六、Zenoh-Pico：面向受限裝置的實作

**Zenoh-Pico** 是 Zenoh 針對微控制器等受限裝置的實作，以原生 C 撰寫，與 Rust 主實作相容，提供大部分功能的輕量版本[^pico]。其最小實作在 Atmel 8 位元微控制器上僅需約 **300 位元組**足跡[^pico]。

支援的平台與框架包括[^pico]：

| (RT)OS / 框架 | 傳輸 | 資料連結層 |
|---------------|------|-----------|
| Zephyr（3.7+） | UDP、TCP | WiFi、Ethernet、Thread、Serial |
| Arduino（ESP32） | UDP、TCP | WiFi、Ethernet、Bluetooth、Serial |
| ESP-IDF（ESP32） | UDP、TCP | WiFi、Ethernet、Serial |
| MbedOS | UDP、TCP | WiFi、Ethernet、Serial |
| FreeRTOS-Plus-TCP | UDP、TCP | Ethernet |
| OpenCR（ROBOTIS） | UDP、TCP | WiFi |
| Raspberry Pi Pico W / 2 W | UDP、TCP | WiFi、Serial、USB (CDC) |
| STM32 ThreadX | 透過 UART/Serial | Serial |

相較於 Rust 主實作，Zenoh-Pico **不具備**共享記憶體傳輸、動態外掛系統、內建 REST API、完整 AdvancedPublisher/AdvancedSubscriber 與部分運算鏈能力，較偏向用戶端函式庫角色[^pico]。

## 七、生態系與外掛

Zenoh 的核心生態包含多個橋接與外掛[^plugins]：

- **`zenoh-plugin-ros2dds` / `zenoh-bridge-ros2dds`**：ROS 2 over DDS 的專用橋接，較通用 DDS 外掛有更好的 ROS 圖整合、ROS 工具鏈（`ros2`、`rviz2`）支援、橋接層命名空間設定，並將 ROS 服務/動作對應到 Zenoh Queryable[^ros2dds]。
- **`zenoh-plugin-dds`**：通用 DDS 橋接，透明地將 DDS 流量路由於 Zenoh 之上，可用於跨傳輸橋接 DDS 系統、將 DDS 擴展至雲端[^plugins]。
- **`zenoh-plugin-rest`**：以 HTTP 暴露 Zenoh REST API（預設埠 8000），讓非原生應用（如 `curl`、網頁程式）進行 pub/sub 與 get/put[^plugins]。
- **`zenoh-plugin-storage-manager`**：載入各儲存後端（RocksDB、InfluxDB、S3、檔案系統、記憶體）[^plugins]。
- **`zenoh-plugin-mqtt` / `zenoh-bridge-mqtt`**：以 MQTT broker 角色（支援 MQTT v3/v5）接受 MQTT 用戶端，並將 MQTT 主題對應到 Zenoh 鍵值表達式[^plugins]。
- **`zenoh-plugin-webserver`**：實作 HTTP 伺服器，將 URL 對應到 Zenoh 鍵，從地理分散的儲存提供網頁資源[^plugins]。

多語言 API 涵蓋 Rust（參考實作）、C（`zenoh-c`）、C++、Python、Kotlin、Java、TypeScript、Go 與 Zenoh-Pico（純 C）[^overview]。

## 八、與 ROS 2 / DDS 的關係

`rmw_zenoh` 是 ROS 2 的官方中介軟體（RMW）實作，以 Zenoh 取代預設的 DDS 傳輸層，是 ROS 2 社群經評估與投票後選出的第一個非 DDS 中介軟體[^rmw]。

| 面向 | DDS | rmw_zenoh |
|------|-----|-----------|
| 探索機制 | 多播為主的 SPDP/SEDP，O(n²) | 經由輕量 Router（`rmw_zenohd`），O(n)[^rmw] |
| 線路協定 | RTPS | Zenoh（TCP、QUIC、WebSocket、UDP）[^rmw] |
| 封包開銷 | 約 30–60 位元組標頭 | 約 4–8 位元組（壓縮主題 ID）[^rmw] |
| 多播依賴 | 預設探索需要 | 不需，可在停用多播的網路運作[^rmw] |
| 跨子網/廣域 | 需 VPN、Discovery Server 或橋接 | Router 之間原生以 TCP/TLS 互連[^rmw] |

在 ROS 2 發行版中的狀態[^rmw]：

- **Jazzy Jalisco**：官方支援，提供二進位套件。
- **Kilted Kaiju（2025-05 起）**：`rmw_zenoh` 首次達到 **Tier 1** 地位，即在所有 Tier 1 平台上每日建置與測試，並支援 SROS2 安全機制。
- **Rolling**：持續開發。
- 須注意：**rmw_zenoh 尚未成為任何發行版的預設 RMW**，Fast DDS 仍為預設；需以 `export RMW_IMPLEMENTATION=rmw_zenoh_cpp` 明確選用[^rmw]。

對機器人應用的主要好處包括：在 Wi-Fi 與行動網路上更可靠（採單播、由 Router 重試）、不依賴多播、內建跨子網與廣域連線、可擴充至數十台以上的機隊、更低開銷，以及共享記憶體最佳化（如 4K 影像等大負載的透明零複製傳輸）[^rmw]。既有 C++/Python 程式碼無須修改即可切換[^rmw]。

## 九、產業採用與效能

Zenoh 為 Eclipse **Software Defined Vehicle** 與 **IoT** 工作小組成員，並被用於 **Indy Autonomous Challenge（IAC）**的車聯萬物（V2X）通訊，亦與 TurtleBot3 及 OpenCR 開發板整合[^timeline]。公開文件中記錄的效能數據包括：8 位元組負載下每秒超過 420 萬則訊息、1 MB 負載下超過 51 Gb/s 吞吐量，以及低至約 15 µs（背壓下）甚至約 7 µs（低延遲設定/Unix 管線傳輸）的延遲[^timeline]。

## 十、GitHub 星數

| 專案 | 星數（擷取時） |
|------|---------------|
| [eclipse-zenoh/zenoh](https://github.com/eclipse-zenoh/zenoh) | 約 3.4k[^gh] |
| [ros2/rmw_zenoh](https://github.com/ros2/rmw_zenoh) | 約 515[^rmw] |
| [eclipse-zenoh/zenoh-plugin-ros2dds](https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds) | 約 314[^ros2dds] |
| [eclipse-zenoh/zenoh-pico](https://github.com/eclipse-zenoh/zenoh-pico) | 約 299[^pico] |

## 十一、來源評估

- **官方文件與規格**（zenoh.io、spec.zenoh.io、GitHub 官方 repo）為第一手且權威的來源，可信度最高，本報告的架構與 API 描述主要依據此類來源[^overview][^roles][^gh]。
- **專案部落格與發布說明**（如 Firesong、Longwang 發布文）具官方性質，但帶有推廣色彩，其效能數字與「優於 DDS」等比較性主張應保守看待[^firesong][^timeline]。
- **第三方比較文章**（如 DDS 與 Zenoh 的效能、Wi-Fi 可靠度比較）內容與官方說法一致，但多為二手整理，部分數字無法於官方來源逐一佐證，已在內文標示其性質[^rmw]。
- **時效性**：Zenoh 版本迭代快速（2024 年 1.0 至 2026 年 10 月已推進至 1.10.2），特定版本功能與 ROS 2 發行版支援狀態可能隨時變動，讀者宜以官方最新公告為準[^releases]。

## 參考文獻

[^overview]: Eclipse Zenoh. (n.d.). *Overview*. Retrieved 2026-12-11, from https://zenoh.io/docs/overview/

[^whatis]: Eclipse Zenoh. (n.d.). *What is Zenoh?* Retrieved 2026-12-11, from https://zenoh.io/docs/overview/what-is-zenoh/

[^gh]: Eclipse Zenoh. (n.d.). *eclipse-zenoh/zenoh* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/eclipse-zenoh/zenoh

[^proposal]: Eclipse Foundation. (2019, December 5). *Eclipse Zenoh proposal*. Retrieved 2026-12-11, from https://projects.eclipse.org/proposals/eclipse-zenoh

[^eclipse]: Eclipse Foundation. (n.d.). *Eclipse Zenoh (iot.zenoh)*. Retrieved 2026-12-11, from https://projects.eclipse.org/projects/iot.zenoh

[^timeline]: Eclipse Zenoh. (n.d.). *Blog*. Retrieved 2026-12-11, from https://zenoh.io/blog/

[^firesong]: Corsaro, A. (2024, October 21). *Zenoh 1.0.0 Firesong*. Eclipse Zenoh. Retrieved 2026-12-11, from https://zenoh.io/blog/2024-10-21-zenoh-firesong/

[^releases]: Eclipse Zenoh. (n.d.). *Releases*. GitHub. Retrieved 2026-12-11, from https://github.com/eclipse-zenoh/zenoh/releases

[^license]: Eclipse Zenoh. (n.d.). *NOTICE*. GitHub. Retrieved 2026-12-11, from https://github.com/eclipse-zenoh/zenoh/blob/main/NOTICE.md

[^zetta]: ZettaScale Technology. (n.d.). *About*. Retrieved 2026-12-11, from https://www.zettascale.tech/about/

[^roles]: Eclipse Zenoh. (n.d.). *Architecture: Node roles*. Zenoh protocol specification v1.0.0. Retrieved 2026-12-11, from https://spec.zenoh.io/spec/1.0.0/architecture/roles.html

[^transport]: Eclipse Zenoh. (n.d.). *Transport*. Zenoh protocol specification v1.0.0. Retrieved 2026-12-11, from https://spec.zenoh.io/spec/1.0.0/transport/index.html

[^scouting]: Eclipse Zenoh. (n.d.). *Deployment*. Retrieved 2026-12-11, from https://zenoh.io/docs/getting-started/deployment/

[^keyexpr]: Corsaro, A. (n.d.). *Key expressions*. The Zenoh Book. Retrieved 2026-12-11, from https://corsaro.me/zenoh/book/core-concepts/key-expressions/

[^pubsub]: Corsaro, A. (n.d.). *Pub/Sub*. The Zenoh Book. Retrieved 2026-12-11, from https://corsaro.me/zenoh/book/core-concepts/pub-sub/

[^queryables]: Corsaro, A. (n.d.). *Queryables & replies*. The Zenoh Book. Retrieved 2026-12-11, from https://corsaro.me/zenoh/book/core-concepts/queryables/

[^storages]: Corsaro, A. (n.d.). *Storages*. The Zenoh Book. Retrieved 2026-12-11, from https://corsaro.me/zenoh/book/core-concepts/storages/

[^pico]: Eclipse Zenoh. (n.d.). *zenoh-pico* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/eclipse-zenoh/zenoh-pico

[^rmw]: ROS 2. (n.d.). *rmw_zenoh* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/ros2/rmw_zenoh

[^ros2dds]: Eclipse Zenoh. (n.d.). *zenoh-plugin-ros2dds* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds

[^plugins]: Eclipse Zenoh. (n.d.). *Plugins*. GitHub. Retrieved 2026-12-11, from https://github.com/eclipse-zenoh/zenoh/tree/main/plugins
