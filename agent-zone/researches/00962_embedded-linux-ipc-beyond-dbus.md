# 現代 Linux 中，除了 D-Bus 以外還有哪些較成熟或可靠的 IPC 模式被應用於嵌入式系統？

## 摘要

D-Bus 是 Linux 桌機與一般伺服器環境最常見的高階行程間通訊（IPC）機制，但它在嵌入式系統上有若干為人熟知的缺點：記憶體佔用偏高、依賴 XML 解析、每次呼叫涉及多次訊息複製與情境切換（context switch），且因為是使用者空間常駐守護行程，無法在開機早期（early boot）使用[^dbus_overhead][^openwrt_ubus]。因此，嵌入式領域長期存在多種替代或互補的 IPC 模式。

本報告將這些機制區分為三類：(1) **核心原生（kernel-native）IPC 原語**，如 Unix domain socket、共享記憶體、FIFO、訊息佇列、訊號、eventfd、futex、Netlink；(2) **輕量使用者空間中介軟體／匯流排**，如 OpenWrt 的 ubus、D-Bus 的高效能重實作 dbus-broker、以及 Android Binder；(3) **跨網路或跨節點的訊息框架**，如 MQTT、gRPC、ZeroMQ、SOME/IP、Zenoh。報告逐一說明其成熟度、嵌入式適用情境與代表性專案，最後提供選型比較與批判性反思。

---

## 1. 背景：為何要在 D-Bus 之外尋找替代方案

D-Bus 本身設計良好且已被廣泛採用，Lennart Poettering 曾指出：「D-Bus 很棒。如果你在做 Linux 專案且需要本機 IPC，它應該是你的首選……因為少有替代方案能涵蓋相似功能。」[^sd_bus]。然而在嵌入式情境下，其成本結構成為關鍵限制：

- **每次呼叫的高開銷**：一場 2014 年的演講分析指出，一次 D-Bus 呼叫／回傳涉及約十次訊息複製、四次訊息驗證與四次情境切換，適合控制類任務，但不利於承載大量資料[^lwn_kdbus]。
- **佔用空間**：參考實作 libdbus 與 dbus-daemon 引入 expat XML 解析器等相依，並非以 ROM/RAM 受限為前提設計。OpenWrt 官方文件直言：「D-Bus 過於臃腫，其 C API 非常難用且需要大量樣板程式碼。」[^openwrt_ubus]
- **開機可用性**：D-Bus 為使用者空間守護行程，無法用於開機極早期階段；曾試圖以核心實作 kdbus 解決，但最終未被主線核心接納[^lwn_kdbus]。
- **比對的本質線性**：dbus-broker 文件指出，匯流排上每則訊息原則上都必須與每個 match 規則比對，當 peer 安裝大量 match 時可能造成非預期的效能下降[^dbusbroker_scalability]。

這些限制，加上嵌入式系統本身多樣化的需求（即時性、跨網路、極小佔用），催生了下列替代與互補機制。

---

## 2. 機制分類總覽

```mermaid
graph LR
    A[嵌入式 Linux IPC 機制] --> B[核心原生 IPC 原語]
    A --> C[使用者空間中介軟體/匯流排]
    A --> D[跨網路/跨節點訊息框架]

    B --> B1[Unix domain socket]
    B --> B2[共享記憶體 POSIX/System V]
    B --> B3[FIFO 命名管道]
    B --> B4[訊息佇列 POSIX/System V]
    B --> B5[訊號 signal]
    B --> B6[eventfd]
    B --> B7[futex]
    B --> B8[Netlink]

    C --> C1[ubus OpenWrt]
    C --> C2[dbus-broker]
    C --> C3[Android Binder]

    D --> D1[MQTT Mosquitto/Paho/NanoMQ]
    D --> D2[gRPC]
    D --> D3[ZeroMQ]
    D --> D4[SOME/IP vsomeip]
    D --> D5[Zenoh]
```

---

## 3. 核心原生 IPC 原語

### 3.1 Unix Domain Socket（UDS）

`AF_UNIX`（亦稱 `AF_LOCAL`）是 POSIX 標準的本機 socket 家族，用於在同一台機器上的行程間高效率通訊[^unix7]。它支援 `SOCK_STREAM`（可靠的位元組流）、`SOCK_DGRAM`（保留訊息邊界且在本機可靠）與 `SOCK_SEQPACKET`（連線導向、有序）。Linux 另提供**抽象命名空間（abstract namespace）**，位址不綁定於檔案系統，當所有開啟參照都關閉時自動消失[^unix7]。此外支援透過輔助資料傳遞檔案描述子與憑證（`SCM_RIGHTS`、`SCM_CREDENTIALS`），man 頁明確指出：「UNIX domain socket 支援以輔助資料在行程間傳遞檔案描述子或行程憑證。」[^unix7]

- **成熟度**：極高，自 1980 年代即為 POSIX 標準。
- **嵌入式典型用途**：D-Bus 與 ubus 的底層傳輸、systemd 的 `sd_notify()` 通知協定、一般本機 client-server 守護行程通訊。
- **優點**：無需額外守護行程，核心層級傳輸，延遲與開銷極低。
- **缺點**：沒有內建服務探索、發布／訂閱或型別系統，需自行設計協定框架。

### 3.2 共享記憶體（POSIX 與 System V）

多個行程將同一實體記憶體頁映射進各自位址空間（POSIX 用 `shm_open` + `mmap`，System V 用 `shmget`/`shmat`），初始化後即達成零複製（zero-copy）資料共享，是延遲最低的 IPC 形式[^shm]。

- **成熟度**：極高，兩套 API 皆已完整標準化。
- **嵌入式典型用途**：影像幀、感測器陣列、大量緩衝區的高吞吐交換；X11/Wayland 合成器共享繪圖表面；GStreamer、PipeWire 等相機／多媒體管線；Android 的 ashmem 機制。
- **優點**：效能最高，CPU 開銷極小。
- **缺點**：**沒有內建同步機制與訊息邊界**，必須自行以號誌（semaphore）、互斥鎖或 eventfd 搭配，否則易產生競態與死鎖。POSIX 版本因具備較佳的自動清理語意（最後一個 unlink 即移除），一般較 System V 版本受偏好[^shm]。

### 3.3 FIFO／命名管道

`mkfifo()` 建立的命名管道以檔案形式存在於檔案系統，一個行程寫入、另一個讀取，資料經由核心緩衝區流動，為單向（可用兩條管道達成雙向）[^namedpipe]。

- **成熟度**：極高，POSIX 標準。
- **嵌入式典型用途**：shell 腳本管線串接（如日誌工具）、開機階段各 stage 間的簡單資料傳遞、精簡的生產者—消費者模式。
- **優點**：佔用極低，實作簡單。
- **缺點**：無訊息邊界、無探索、為單向流。

### 3.4 訊息佇列（POSIX 與 System V）

POSIX 訊息佇列（`mq_open`/`mq_send`/`mq_receive`，Linux 2.6.6 起）與較古老的 System V 訊息佇列（`msgget`/`msgsnd`/`msgrcv`）提供具型別與優先權的訊息傳遞[^mq_overview][^sysvipc]。

| 面向 | POSIX mq | System V mq |
|---|---|---|
| 命名 | `/somename`（類檔案路徑） | 整數 key（`ftok()`） |
| 優先權 | 數值優先權（0–32767） | 以訊息型別 long 表示 |
| 非同步通知 | `mq_notify()` | 無原生非同步通知 |
| 事件迴圈整合 | 可搭配 `select`/`poll`/`epoll` | 需輪詢 |
| 清理 | `mq_unlink` 移除 | `ipcrm` 或 `msgctl(IPC_RMID)` |

- **成熟度**：兩者皆成熟，System V 版本自 1990 年代初即存在。
- **嵌入式典型用途**：具優先權的可靠命令／事件傳遞、即時控制系統中的行程間訊息。
- **優點**：比 D-Bus 輕量，具優先權與（POSIX 版）事件通知能力。
- **缺點**：訊息大小固定、無發布／訂閱、無 RPC、無探索。

### 3.5 訊號（Signals）

自 Unix V1（1971）即存在的非同步通知機制，約有 30 種標準訊號。訊號本身僅攜帶編號、幾乎不含資料（POSIX 即時訊號擴充提供有限的排隊資料）[^signal]。

- **成熟度**：極高。
- **嵌入式典型用途**：行程生命週期管理（`SIGTERM`、`SIGKILL`）、設定重載（`SIGHUP`）、逾時處理（`SIGALRM`）；BusyBox `init` 與 systemd 皆以訊號進行看門狗與通知協定。
- **優點**：開銷極低、延遲極低。
- **缺點**：無資料承載能力、易產生競態，不適合作為通用 IPC。

### 3.6 eventfd

Linux 專屬，建立一個可透過檔案描述子存取的 64 位元無號計數器，可寫入遞增、讀取原子重置或遞減；可與 `select`/`poll`/`epoll` 整合，較 pipe 更輕量[^eventfd]。

- **成熟度**：成熟，Linux 2.6.22（2007）加入，語意於 2.6.30 定案。
- **嵌入式典型用途**：執行緒／行程間輕量事件喚醒、整合 epoll 事件迴圈、io_uring 的核心到使用者事件通知（`io_uring_register_eventfd`），並被 glibc 的 POSIX 訊息佇列實作內部採用。
- **優點**：延遲與開銷極低。
- **缺點**：僅為事件訊號，非通用資料通道；Linux 專屬。

### 3.7 futex（Fast Userspace Mutex）

Linux 專屬的核心同步原語，基本操作為 `WAIT(addr, val)`（若位址值等於 val 則睡眠）與 `WAKE(addr, num)`（喚醒 num 個等待者）。由於多數鎖操作鮮少競爭，可用使用者空間原子整數避開系統呼叫，僅在真正競爭時才進入核心[^futex]。

- **成熟度**：成熟，Linux 2.5.7（2002）加入，後被 OpenBSD、Windows（WaitOnAddress）、macOS/iOS、Fuchsia 等以類似形式實作。
- **嵌入式典型用途**：glibc/musl 中所有 POSIX 互斥鎖、條件變數、號誌的基礎；多執行緒嵌入式應用；`futex_waitv`（Linux 5.16）可等待多個位址。
- **優點**：延遲與開銷極低。
- **缺點**：屬執行緒／同步層級原語，非訊息傳遞機制。

### 3.8 Netlink

`AF_NETLINK` 是 Linux 專屬的 socket 家族，主要用於**核心與使用者空間之間**的通訊，使用 datagram 形式訊息[^netlink7]。子協定包括 `NETLINK_ROUTE`（路由與 IP 設定）、`NETLINK_AUDIT`、`NETLINK_FIREWALL`、`NETLINK_NFLOG`、`NETLINK_GENERIC`、`NETLINK_KOBJECT_UEVENT`（udev 裝置事件）等[^netlink7]。

- **成熟度**：成熟，socket 介面自 Linux 2.2（1999）起。
- **嵌入式典型用途**：網路介面設定（iproute2 的 `ip`、`ss`、`bridge` 皆使用 Netlink）、路由與防火牆管理、udev 硬體熱插拔事件、稽核日誌、eBPF 程式管理。
- **優點**：直接與核心子系統溝通、無需守護行程。
- **缺點**：man 頁明確指出「Netlink 不是可靠協定……在記憶體不足或其他錯誤時可能丟棄訊息」[^netlink7]；設計上非供使用者空間彼此通訊，不適合作為應用層通用 IPC。

---

## 4. 使用者空間中介軟體／匯流排

### 4.1 ubus（OpenWrt Micro Bus）

ubus 是 OpenWrt 專為資源受限路由器開發的輕量系統訊息／RPC 匯流排。OpenWrt 官方說明：「為了在 OpenWrt 中提供各種守護行程與應用程式之間的通訊，開發了一個名為 ubus 的專案……每個守護行程在特定命名空間下註冊一組路徑，每個路徑可提供多個程序與任意數量引數。」[^openwrt_ubus][^ubus_wiki]

架構元件：

- **`ubusd`**：中央 broker 守護行程，監聽 Unix domain socket（預設 `/var/run/ubus/ubus.sock`），維護已註冊物件並路由訊息[^ubus_source]。
- **`libubus`**：客戶端函式庫，實作線路協定並整合 libubox 的 `uloop` 事件迴圈。
- **輔助工具**：`ubus` CLI、Lua binding、JSON-RPC 橋接（`uhttpd-mod-ubus`）與 `rpcd`（負責 ACL 與 session）[^openwrt_ubus]。

關鍵設計：

- **星狀（broker）拓撲**：所有行程只連到 `ubusd`，連線數等於行程數，而非伺服器 × 客戶端的網狀連結。
- **線路協定**：Unix socket 承載 **TLV（type-length-value）** 訊息，使用 libubox 的 blob/blobmsg 二進位格式，而非 D-Bus 式 marshalling[^openwrt_ubus]。
- **物件／路徑／方法／簽章**：物件以點分路徑註冊（如 `network.interface.wan`、`system`、`uci`），客戶端以 `LOOKUP` 取得物件 ID 與方法簽章，等同 D-Bus introspection 但內建於協定中。
- **三種訊息模式**：一對一 `invoke` 呼叫／回覆、物件 `subscribe`/`notify` 訂閱、以及以字串事件樣式的廣播（`ubus send`/`ubus listen`）。
- **檔案描述子傳遞**：透過 `SCM_RIGHTS`[^ubus_source]。
- **內建 ACL 與監控**：`ubusd_acl.c` 依使用者／群組強制權限；`ubus monitor` 可窺看匯流排全部流量。
- **資料表示**：內部為 blobmsg，CLI 與 HTTP 橋接轉為 JSON，使 shell 腳本「無需額外功夫」即可取得 JSON 進出[^openwrt_ubus]。

OpenWrt 為何選擇自製 ubus 而非 D-Bus，官方 FAQ 給出最直接的一手比較：

> 「D-Bus 過於臃腫，其 C API 非常難用且需要大量樣板程式碼。事實上其純 C API 之難用，連官方 API 文件都寫道：『若你直接使用此低階 API，你正在自找麻煩。』ubus 極小，且具有易於從一般 C 程式碼使用、並自動讓所有匯出 API 也能被 shell 腳本取用的優點。」[^openwrt_ubus]

- **成熟度**：在 OpenWrt 生態系中屬生產級，自 changeset r28499（約 2011 年）納入。
- **嵌入式典型用途**：路由器／CPE 的控制平面——`network`（netifd）、`system`/`service`（procd）、`uci`/`session`/`file`（rpcd）、`iwinfo`/`hostapd.*`、`log`、`mdns` 等；LuCI 網頁介面透過 `/ubus` JSON-RPC 與其溝通。
- **GitHub 星數**：`openwrt/ubus` 鏡像僅約 **37 stars**，這是因為它只是鏡像，多數開發與回報發生在郵件列表與 Bugzilla；權威來源為 `git.openwrt.org/project/ubus.git`[^ubus_github]。低星數不代表不成熟，而是反映其開發模式。
- **限制**：與 D-Bus 線路不相容，第三方依賴 D-Bus 的軟體需經 OpenWrt 專屬橋接。

### 4.2 dbus-broker（D-Bus 的高效能重實作）

dbus-broker 是 D-Bus 參考實作的 drop-in 替代品，目標是「在保持與 D-Bus 參考實作相容的同時，提供高效能與高可靠度」[^dbusbroker_wiki]。它以 C 與 Rust 撰寫，運用現代核心特性（memfd、kcmp 等）與 `log(n)` 查找映射、有效率的管線化，無需核心補丁即可改善效能[^dbusbroker_wiki][^arch_dbus]。

- **成熟度**：成熟，已成為 Fedora 等發行版的預設 D-Bus 實作。
- **嵌入式典型用途**：以 systemd 為基礎、IPC 負載較重的嵌入式系統；需要開機期間可靠訊息匯流排的場景。
- **限制**：需求 `glibc >= 2.16`、`linux kernel >= 4.17`、`rust >= 1.84`，對極受限裝置仍偏重[^dbusbroker_wiki]。

### 4.3 Android Binder（OpenBinder）

Binder 是 Android 系統貫穿全系統的核心 IPC。伺服器註冊「節點（node，即介面）」，客戶端透過「代理（proxy）」呼叫，核心驅動在行程位址空間之間複製交易資料，實現透明的跨行程函式呼叫；使用者空間透過對核心驅動檔案描述子的 `ioctl` 操作[^binder_android][^openbinder_wiki]。

- **成熟度**：極高，部署於每一台 Android 裝置；核心端驅動於 Linux 3.19（2015）併入主線。
- **嵌入式典型用途**：Android 上所有 IPC——應用程式與系統伺服器、HAL、守護行程（如 `installd` 與 `artd`）、相機伺服器與相機 HAL 之間。
- **優點**：延遲極低，具透明跨行程呼叫能力。
- **限制**：與 Android／Linux 綁定，非通用 Linux 桌面標準。

---

## 5. 跨網路／跨節點訊息框架

### 5.1 MQTT（Mosquitto / Paho / NanoMQ）

MQTT 是 OASIS 標準（v5.0），v3.1.1 亦為 ISO 標準（ISO/IEC 20922），原始設計針對低頻寬、高延遲的衛星 SCADA 管線。3.1.1 規格自述：「MQTT 是一種 client-server 發布／訂閱訊息傳輸協定。它輕量、開放、簡單且易於實作，這些特性使其非常適合諸如機器對機器（M2M）與物聯網（IoT）等受限環境。」[^mqtt_hivemq]

- **Eclipse Mosquitto**：最廣為部署的開源 MQTT broker，實作 v5.0/v3.1.1/v3.1，屬 Eclipse 基金會，十餘年生產使用，適合「從低功耗單板電腦到完整伺服器」[^mosquitto]。行程可在同一板子上透過 127.0.0.1 發布／訂閱，將 broker 當成本機訊息匯流排。
- **Eclipse Paho**：對應的客戶端函式庫專案，涵蓋 C、C++、Java、Python、Go、JavaScript、Lua 等語言；C 客戶端以極小佔用為目標[^paho]。
- **NanoMQ**：由 EMQ 開發、專為 IoT Edge 的超輕量 broker，主打軟體定義車輛（SDV）、自主機器人與工業 IIoT；官方聲稱開機記憶體佔用 **低於 200 KB**、大量吞吐可達每秒百萬訊息等級，並以 actor 模型支援多核 SMP[^nanomq]。

- **成熟度**：極高（Mosquitto/Paho 十餘年，NanoMQ 較新但已生產級）。
- **嵌入式典型用途**：感測器遙測上雲、裝置管理／OTA 訊號、M2M 通訊、IIoT 閘道；OpenWrt 與 Yocto 皆收錄 mosquitto 套件。
- **限制**：需要 TCP 堆疊與 broker；對單板純本機 IPC 而言，TCP loopback 的核心開銷高於 Unix socket，屬過重。

### 5.2 gRPC

gRPC 是高效能開源 RPC 框架，以 **Protocol Buffers** 為介面定義與序列化格式，底層使用 **HTTP/2**，支援雙向串流、可插拔認證、追蹤與負載平衡；現為 CNCF 專案[^grpc]。首版約 2015 年。

- **成熟度**：成熟（1.x 自 2017 起穩定）。
- **嵌入式典型用途**：Linux 閘道內部的服務間通訊（如相機管線行程與 ML 推論服務之間以串流 RPC 溝通）；u-bmc（開源 BMC）以其取代 IPMI；Android Automotive 部分服務層。
- **優點**：強型別契約、雙向串流、原生請求—回應，補足 MQTT 缺乏的 RPC 語意。
- **限制**：相較 MQTT 為**較重**的堆疊，HTTP/2 較原始 TCP 複雜，需 `protoc` 程式碼產生；完整 gRPC-C/C++ 核心可達數 MB，適合 Raspberry Pi 等級以上的閘道，不適合深度嵌入式 MCU[^grpc]。

### 5.3 ZeroMQ（ØMQ）

ZeroMQ 是無 broker 的訊息函式庫，以 socket 抽象提供多種模式：REQ/REP、PUB/SUB、PUSH/PULL（pipeline）、PAIR；傳輸涵蓋 TCP、PGM 多播、**IPC（Unix domain socket）**、**inproc（行程內執行緒）**，使用 ZMTP 線路協定[^zeromq]。首版 2007 年，目前在 4.3.x 系列。

- **成熟度**：成熟。
- **嵌入式典型用途**：邊緣／霧運算訊息路由、車內資料分散（感測器融合）、多行程嵌入式控制系統、Yocto 系統內的發布／訂閱；亦見於醫療與工業自動化裝置。
- **優點**：無需 broker、模式豐富、`inproc` 延遲極低。
- **限制**：需自行處理部分可靠性與拓撲語意。

### 5.4 SOME/IP 與 vsomeip

SOME/IP（Scalable service-Oriented MiddlewarE over IP）是 AUTOSAR 標準化的車用中介軟體協定，設計用於 IP 化車內網路，支援遠端程序呼叫、事件與欄位存取，可從相機、感測器等小裝置一路延伸到車機；序列化採簡潔的 TLV 方案，服務探索由 SOME/IP-SD 負責[^someip]。開源實作為 **vsomeip**（由 BMW 發起，現由 COVESA 維護）[^vsomeip_github]。

- **成熟度**：車用生產級。
- **嵌入式典型用途**：以 IP 通訊取代 CAN、MOST、FlexRay；AUTOSAR Classic 與 Adaptive 服務通訊；車內相機／感測器資料傳輸。
- **GitHub 星數**：`COVESA/vsomeip` 約 1,500 stars[^vsomeip_github]。

### 5.5 Zenoh（新興）

Eclipse Zenoh 是「零開銷（zero overhead）」的發布／訂閱／查詢／運算協定，以 Rust 撰寫（另有純 C 的 zenoh-pico）。其線路額外開銷僅 **5 bytes**，佔用可低至 **300 bytes**（Atmel 8 位元 MCU），可在 OSI 第二層運行而無需 TCP/IP 堆疊；同時支援發布／訂閱、查詢／回覆（類 RPC）與地理分散式儲存，且無需中央 broker（點對點）[^zenoh]。

- **成熟度**：新興／逐步成熟（v1.5.x），協定與 Rust 實作穩定，各語言 binding 仍在活躍開發。
- **嵌入式典型用途**：極受限裝置、機器人（ROS2）、自駕車／SDV 即時控制迴路、LPWAN；被視為可能以單一協定同時取代 MQTT + gRPC 的候選。
- **GitHub 星數**：`eclipse-zenoh/zenoh` 約 3,400 stars[^zenoh_github]。

### 5.6 補充：kdbus（已終止）

kdbus 是 2014 年由 Lennart Poettering 與 Greg Kroah-Hartman 提出的核心級 D-Bus 實作，以字元裝置與 memfd 達成零複製訊息、以 Bloom filter 達成高效率廣播，但因安全性顧慮與範疇爭議**未被主線核心接納**，核心端程式碼於 2016 年移除；其構想隨後由使用者空間的 dbus-broker 延續[^lwn_kdbus][^dbusbroker_wiki]。此案例說明「以核心實作解決 D-Bus 開銷」的路線在實務上未能成立，使用者空間輕量匯流排（ubus）與高效能重實作（dbus-broker）成為現實選項。

---

## 6. 綜合比較

| 機制 | 類型 | 需要守護行程／broker | 佔用 | 延遲 | 跨網路 | 嵌入式最佳場景 |
|---|---|---|---|---|---|---|
| Unix domain socket | 核心原語 | 否 | 極低 | 低 | 否 | 本機點對點、簡單訊息 |
| 共享記憶體 | 核心原語 | 否 | 極低 | 最低 | 否 | 高吞吐（影像、感測器陣列） |
| FIFO | 核心原語 | 否 | 極低 | 中 | 否 | shell 管線、開機階段串接 |
| POSIX 訊息佇列 | 核心原語 | 否 | 低 | 低 | 否 | 具優先權的簡單訊息 |
| 訊號 | 核心原語 | 否 | 極低 | 極低 | 否 | 生命週期、設定重載 |
| eventfd | 核心原語 | 否 | 極低 | 極低 | 否 | 事件喚醒、epoll 整合 |
| futex | 核心原語 | 否 | 極低 | 極低 | 否 | 執行緒同步（POSIX 鎖基礎） |
| Netlink | 核心原語 | 否 | 低 | 低 | 否 | 僅核心—使用者通訊 |
| ubus | 輕量匯流排 | 是（ubusd） | 極低 | 低 | 否（HTTP 橋接可延伸） | OpenWrt／極受限裝置 |
| dbus-broker | 匯流排 | 是 | 中 | 低 | 否 | systemd 型高效能匯流排 |
| Android Binder | 核心驅動 IPC | 否（核心） | 中 | 極低 | 否 | Android／Linux 全系統 IPC |
| MQTT | 跨網路框架 | 是（broker） | 客戶端低 | 中—高 | 是 | IoT／裝置上雲 |
| gRPC | 跨網路框架 | 否 | 較高 | 中 | 是 | 閘道內服務間 RPC、串流 |
| ZeroMQ | 訊息函式庫 | 否 | 中 | 低（inproc 最低） | 是 | 邊緣訊息路由、車內分散 |
| SOME/IP | 車用中介軟體 | 否 | 中 | 低（LAN） | 是 | 車內 IP 網路、AUTOSAR |
| Zenoh | 跨網路框架 | 否（可選 router） | 極低（可至 300 B） | 極低 | 是 | 機器人、極受限裝置、SDV |

```mermaid
flowchart TD
    Start[需求：嵌入式 Linux 行程間通訊] --> Q1{僅本機，或需跨網路?}
    Q1 -->|僅本機| Q2{需要 RPC/探索/發布訂閱?}
    Q1 -->|需跨網路| Net[跨網路框架]
    Q2 -->|否, 只要高效能資料| SHM[共享記憶體 + eventfd/號誌]
    Q2 -->|否, 只要簡單訊息| Q3{需要訊息邊界或優先權?}
    Q3 -->|是| MQ[POSIX 訊息佇列 或 Unix domain socket]
    Q3 -->|否| FIFO[FIFO / 訊號]
    Q2 -->|是| Q4{資源是否極受限?}
    Q4 -->|是, 如路由器| Ubus[ubus 或自訂 Unix socket 協定]
    Q4 -->|否, 有 systemd| Q5{是否已有 D-Bus 相依?}
    Q5 -->|是| Broker[dbus-broker / sd-bus]
    Q5 -->|否| Ubus
    Net --> NQ{拓撲與語意需求?}
    NQ -->|多對多發布訂閱| MQTT[MQTT: Mosquitto/NanoMQ]
    NQ -->|服務間 RPC/串流| GRPC[gRPC]
    NQ -->|車用 AUTOSAR| SOMEIP[SOME/IP vsomeip]
    NQ -->|極低開銷/機器人| ZENOH[Zenoh]
```

---

## 7. 選型建議

1. **最受限裝置（路由器，16–32 MB RAM）**：簡單 IPC 用**原生 Unix domain socket**；需要結構化 RPC／發布訂閱則用 **ubus**。避免 D-Bus。
2. **中等資源裝置（64–128 MB 以上，Raspberry Pi 等級）**：若需要服務啟動、introspection、型別化方法與訊號，**D-Bus 完全可行**；可搭配 **dbus-broker** 或 **sd-bus** 以改善效能。
3. **高吞吐資料（相機串流、大量感測器日誌）**：**共享記憶體**（POSIX `shm_open` + `mmap`）搭配 **eventfd** 或號誌作為訊號機制。
4. **簡單命令／事件訊息**：**POSIX 訊息佇列**在簡單性與結構化之間取得良好平衡。
5. **核心通訊**：**Netlink** 是標準且唯一恰當的選擇，但不可當作應用層通用 IPC。
6. **裝置上網／IoT 連線**：**MQTT** 是業界標準；即使只用於本機，其訊息模式也更適合延伸至裝置邊界之外。
7. **閘道內服務間 RPC／串流**：**gRPC** 補足 MQTT 缺乏的強型別請求—回應與雙向串流。
8. **前瞻性機器人／極受限專案**：**Zenoh** 以 5 bytes 線路開銷與 300 bytes MCU 佔用，將發布訂閱、RPC、儲存與查詢整合於單一協定，是最值得關注的新興選項。

---

## 8. 批判性反思

- **來源權威性與偏誤**：本報告大量引用 OpenWrt 官方文件對 D-Bus 的批評（「臃腫」「難用」），此為專案方為其自製 ubus 背書的說法，具立場偏誤；D-Bus 的擁護者（如 Poettering）則主張它仍是本機 IPC 首選[^openwrt_ubus][^sd_bus]。讀者應理解二者皆為利益相關方。相對地，kernel man pages（`unix(7)`、`netlink(7)`、`mq_overview(7)`）屬規範性來源，可信度最高。
- **時效性**：kdbus 已於 2016 年終止，屬歷史資訊；dbus-broker、Zenoh、NanoMQ 等仍在演進，版本與效能數字（如 NanoMQ 的「每秒百萬訊息」「10 倍 Mosquitto」）多為廠商自述 benchmark，未經獨立第三方複驗，宜審慎看待[^nanomq]。
- **數字佐證的落差**：`openwrt/ubus` 僅約 37 stars，但這反映其為鏡像而非活躍度；反之 Zenoh 約 3,400 stars 屬活躍專案。星數不能單獨作為成熟度判準，須結合部署規模與標準化狀態。
- **未證實之斷言**：部分效能與佔用數字（共享記憶體「零複製」、eventfd「較 pipe 更輕量」）在概念上正確且廣為接受，但缺乏單一權威量化來源；本報告以「概念上正確」表述而非精確數字。
- **覆蓋範圍限制**：本報告未深入探討 TIPC（Transparent Inter-Process Communication）、DDS、nanomsg/NNG 等亦見於嵌入式領域的機制，亦未涵蓋即時核心（如 PREEMPT_RT）對 IPC 延遲的影響；這些可為後續研究主題。

---

## 參考文獻

[^dbus_overhead]: freedesktop.org. (n.d.). *D-Bus*. Retrieved 2026-11-12, from https://www.freedesktop.org/wiki/Software/dbus/
[^sd_bus]: Poettering, L. (2015, September 15). *The new sd-bus API of systemd*. Retrieved 2026-11-12, from https://0pointer.net/blog/the-new-sd-bus-api-of-systemd.html
[^lwn_kdbus]: Edge, J. (2014, February 5). *The unveiling of kdbus*. LWN.net. Retrieved 2026-11-12, from https://lwn.net/Articles/580194/
[^openwrt_ubus]: OpenWrt Project. (n.d.). *ubus (OpenWrt micro bus architecture)*. Retrieved 2026-11-12, from https://web.archive.org/web/20250118092123/https://openwrt.org/docs/techref/ubus
[^dbusbroker_scalability]: bus1 Project. (n.d.). *Scalability*. dbus-broker wiki. Retrieved 2026-11-12, from https://github.com/bus1/dbus-broker/wiki/Scalability
[^dbusbroker_wiki]: bus1 Project. (n.d.). *dbus-broker*. Retrieved 2026-11-12, from https://github.com/bus1/dbus-broker/wiki
[^unix7]: Linux man-pages project. (n.d.). *unix(7) — Linux manual page*. Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man7/unix.7.html
[^shm]: Wikipedia contributors. (n.d.). *Shared memory*. Wikipedia. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Shared_memory
[^namedpipe]: Wikipedia contributors. (n.d.). *Named pipe*. Wikipedia. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Named_pipe
[^mq_overview]: Linux man-pages project. (n.d.). *mq_overview(7) — Linux manual page*. Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man7/mq_overview.7.html
[^sysvipc]: Linux man-pages project. (n.d.). *sysvipc(7) — Linux manual page*. Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man7/sysvipc.7.html
[^signal]: Wikipedia contributors. (n.d.). *Signal (IPC)*. Wikipedia. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Signal_%28IPC%29
[^eventfd]: Linux man-pages project. (n.d.). *eventfd(2) — Linux manual page*. Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man2/eventfd.2.html
[^futex]: Wikipedia contributors. (n.d.). *Futex*. Wikipedia. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Futex
[^netlink7]: Linux man-pages project. (n.d.). *netlink(7) — Linux manual page*. Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man7/netlink.7.html
[^ubus_wiki]: OpenWrt Project. (n.d.). *ubus (guide for developers)*. Retrieved 2026-11-12, from https://web.archive.org/web/20241209223037/https://openwrt.org/docs/guide-developer/ubus
[^ubus_source]: OpenWrt Project. (n.d.). *ubus source code (ubusmsg.h, ubusd_proto.c, ubusd_main.c)*. Retrieved 2026-11-12, from https://github.com/openwrt/ubus
[^ubus_github]: OpenWrt Project. (n.d.). *openwrt/ubus* [Computer software]. GitHub. Retrieved 2026-11-12, from https://github.com/openwrt/ubus
[^arch_dbus]: ArchWiki contributors. (n.d.). *D-Bus*. ArchWiki. Retrieved 2026-11-12, from https://wiki.archlinux.org/title/D-Bus
[^binder_android]: Android Open Source Project. (n.d.). *Binder overview*. Retrieved 2026-11-12, from https://source.android.com/docs/core/architecture/ipc/binder-overview
[^openbinder_wiki]: Wikipedia contributors. (n.d.). *OpenBinder*. Wikipedia. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/OpenBinder
[^mqtt_hivemq]: HiveMQ. (n.d.). *MQTT essentials*. Retrieved 2026-11-12, from https://www.hivemq.com/mqtt-essentials/
[^mosquitto]: Eclipse Foundation. (n.d.). *Eclipse Mosquitto*. Retrieved 2026-11-12, from https://mosquitto.org/
[^paho]: Eclipse Foundation. (n.d.). *Eclipse Paho*. Retrieved 2026-11-12, from https://eclipse.dev/paho/
[^nanomq]: EMQ Technologies. (n.d.). *NanoMQ — ultra-lightweight MQTT broker for IoT edge*. Retrieved 2026-11-12, from https://nanomq.io/
[^grpc]: gRPC Authors. (n.d.). *Introduction to gRPC*. Retrieved 2026-11-12, from https://grpc.io/docs/what-is-grpc/introduction/
[^zeromq]: Wikipedia contributors. (n.d.). *ZeroMQ*. Wikipedia. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/ZeroMQ
[^someip]: COVESA. (n.d.). *SOME/IP*. Retrieved 2026-11-12, from https://some-ip.com/
[^vsomeip_github]: COVESA. (n.d.). *COVESA/vsomeip* [Computer software]. GitHub. Retrieved 2026-11-12, from https://github.com/COVESA/vsomeip
[^zenoh]: ZettaScale / Eclipse Foundation. (n.d.). *Eclipse Zenoh*. Retrieved 2026-11-12, from https://zenoh.io/
[^zenoh_github]: Eclipse Foundation. (n.d.). *eclipse-zenoh/zenoh* [Computer software]. GitHub. Retrieved 2026-11-12, from https://github.com/eclipse-zenoh/zenoh
