# 嵌入式 Linux 常見的處理序間通訊（IPC）機制調查

## 摘要

嵌入式 Linux 的處理序間通訊（Inter-Process Communication, IPC）並不存在單一「標準答案」，而是依 **資料量、延遲、即時性、是否跨核心（MCU/DSP）、是否跨網路、資源預算** 等因素分層選用。整體而言，實務上最常見的基礎機制是 **Unix domain sockets（AF_UNIX）**、**共享記憶體（shared memory）**、**管線／FIFO（pipes/FIFOs）** 與 **POSIX message queues**；與核心及系統服務互動時高度依賴 **Netlink** 與 **D-Bus**；多媒體／零拷貝管線使用 **DMA-BUF**；而與 SoC 上另一個即時核心（Cortex-M、DSP）通訊時則使用 **RPMsg／OpenAMP（virtio vring + mailbox 中斷）**。在網路與 IoT 場景，則常見 **MQTT**、**ZeroMQ**、**Zenoh** 等高階函式庫，但這些並非狹義的「本機 IPC」，成本與用途各異[^ipc-overview][^embedded-ipc]。

---

## 一、機制分類總覽

```mermaid
flowchart TD
    A["嵌入式 Linux IPC"] --> B["核心／本機原語"]
    A --> C["系統服務／核心介面"]
    A --> D["零拷貝硬體緩衝"]
    A --> E["跨核心 AMP"]
    A --> F["高階訊息中介層"]

    B --> B1["Unix domain sockets"]
    B --> B2["Pipes / FIFOs"]
    B --> B3["POSIX message queues"]
    B --> B4["Shared memory (shm / memfd)"]
    B --> B5["Signals"]
    B --> B6["Network sockets (TCP/UDP)"]

    C --> C1["Netlink (AF_NETLINK)"]
    C --> C2["D-Bus (system / session bus)"]

    D --> D1["DMA-BUF"]
    D --> D2["dma-heaps (/dev/dma_heap)"]

    E --> E1["RPMsg"]
    E --> E2["OpenAMP / remoteproc"]
    E --> E3["virtio vring + mailbox IRQ"]

    F --> F1["ZeroMQ"]
    F --> F2["MQTT"]
    F --> F3["Zenoh"]
    F --> F4["ROS 2 / DDS"]
```

---

## 二、核心與本機 IPC 原語

### 2.1 Unix domain sockets（AF_UNIX）

Unix domain sockets 是嵌入式 Linux 上最通用的本機 IPC「主力」。它可完全繞過網路堆疊、延遲低（約 1–3 µs 等級），並支援三種型別：

- `SOCK_STREAM`：位元組流，行為類似 TCP，但需要應用層自行切分訊息。
- `SOCK_DGRAM`：訊息導向、可靠且保留訊息邊界，但僅支援點對點。
- `SOCK_SEQPACKET`：兼具連線導向與訊息邊界，不同於串流模式，常被視為綜合兩者優點的最佳折衷[^unix-sockets][^embedded-ipc]。

此外，AF_UNIX 支援透過 `SCM_RIGHTS` 傳遞檔案描述符（file descriptor passing）、透過 `SO_PEERCRED` 取得對端身分認證資訊，且可與 `epoll`／`select`／`poll` 整合。這些特性使其成為 D-Bus、systemd 等許多系統服務的底層傳輸[^dbus][^unix-sockets]。

### 2.2 Pipes 與 FIFOs（named pipes）

匿名管線由 `pipe()` 建立，通常用於父子程序或 shell 流程；FIFO 由 `mkfifo()` 建立，會在檔案系統中留下具名節點。其特性與限制如下：

- 單向位元組流，雙向需兩條管線。
- 核心負責流控（緩衝區預設約 64 KB，可用 `fcntl(F_SETPIPE_SZ)` 調整）。
- 不保留訊息邊界，需應用層自行框架化（framing）。
- 多程序擴充性差：N 個程序兩兩通訊需要 N(N−1) 條 FIFO[^pipes][^embedded-ipc]。

適用於父程序與子程序間的簡單串流、shell 資料管線、簡單生產者—消費者模式。

### 2.3 POSIX message queues（mqueue）

POSIX 訊息佇列由核心管理離散訊息，支援優先權排序與非同步通知（`mq_notify()`），並可整合 `select()/poll()/epoll()`。介面包含 `mq_open()`、`mq_send()`、`mq_receive()`、`mq_unlink()` 等[^mq-overview]。

主要限制：
- 預設單筆訊息大小上限約 8 KB（可調整），不適合大幅串流。
- 佇列在核心中以不可交換（non-swappable）的記憶體配置，需注意資源佔用[^mq-overview][^embedded-ipc]。

常見於小型命令／事件傳遞、需要優先權的即時控制訊息。

### 2.4 System V IPC（legacy）

System V 訊息佇列（`msgget`／`msgsnd`／`msgrcv`）、共享記憶體（`shmget`）與號誌（`semget`）屬於較早的 API。其缺點包含固定訊息大小、缺乏通知機制、以整數 key 識別，一般建議新設計改用 POSIX 版本[^sysv][^embedded-ipc]。

### 2.5 共享記憶體（shared memory）

共享記憶體是多個程序映射同一塊實體記憶體，資料零拷貝傳遞，可提供最低延遲與最高吞吐量。常用 API：

- POSIX：`shm_open()` + `mmap()`（通常掛載於 `/dev/shm`，tmpfs）。
- `memfd_create()` + `mmap()`：匿名、可傳遞 fd 的記憶體物件。
- 共享記憶體**必須**自行同步，例如跨程序 mutex（`PTHREAD_PROCESS_SHARED`）、POSIX semaphore 或基於 atomic 的 lock-free ring buffer；若使用 robust mutex，可避免某程序崩潰後造成整組死鎖[^shared-memory][^embedded-ipc]。

適用於相機影像、音訊、感測器的大量資料緩衝與高頻串流。

### 2.6 Signals

訊號僅攜帶一個整數（訊號編號），不支援資料酬載、不排隊（同訊號可能被合併），且訊號處理常式只能呼叫 async-signal-safe 的函式。實務上適合用於停止／重載等簡單通知（`SIGTERM`、`SIGHUP`、`SIGCHLD`），不作為一般資料 IPC[^embedded-ipc]。

### 2.7 Network sockets（TCP／UDP）

TCP／UDP 套接字用於跨網段通訊，對純本機 IPC 而言屬於過度設計：需承擔完整 TCP/IP 堆疊開銷、延遲較高，且不支援 fd 傳遞[^embedded-ipc][^socket-7]。但在「本機＋遠端一致 API」或裝置對外連線時仍十分常用。

### 2.8 Netlink（AF_NETLINK）

Netlink 是**核心與使用者空間**之間的 socket 式 IPC，自 Linux 2.2 起提供，訊息為資料報導向、全雙工、支援單播與多播。訊息採 `nlmsghdr` 加上 TLV（Type-Length-Value）屬性，具良好的可擴充性[^netlink-7][^kernel-netlink]。

重要的 Netlink family 包含：
- `NETLINK_ROUTE`（rtnetlink）：網路介面、路由、位址等，`ip`、`ss`、`tc`、`iw` 等工具皆走此介面。
- `NETLINK_KOBJECT_UEVENT`：核心 uevent，供 udev／systemd 偵測裝置熱插拔。
- `NETLINK_GENERIC`：Generic Netlink，動態多工器，新子系統常用。
- `NETLINK_AUDIT`、`NETLINK_CRYPTO`、`NETLINK_NETFILTER` 等[^netlink-7]。

對嵌入式 Linux 而言，Netlink 的重要性在於網路設定、裝置熱插拔、無線（cfg80211/mac80211）與核心事件通知；相較 D-Bus，其核心通訊路徑開銷更低[^kernel-netlink][^netlink-7]。

### 2.9 D-Bus

D-Bus 是建立於 Unix domain sockets 之上的高階訊息匯流排，由 `dbus-daemon` 或 `dbus-broker` 協調訊息路由，支援方法呼叫、訊號（事件）、屬性與服務探索[^dbus]。

- 系統匯流排（system bus）：NetworkManager、BlueZ、systemd 服務等。
- 會話匯流排（session bus）：使用者桌面應用。

其代價約為每訊息 100 µs 等級的序列化開銷，daemon 佔用數 MB 記憶體，且需經過「發送端 → daemon → 接收端」的雙重情境切換，因此不適合高頻串流與大量資料傳輸[^dbus][^dbus-vs]。

在嵌入式 Linux 上，只要系統採用 systemd、BlueZ 或 NetworkManager，D-Bus 幾乎是不可避免的基礎設施。systemd 提供自己的 `sd-bus` 實作，BlueZ 與 NetworkManager 的公開 API 本身即為 D-Bus API[^dbus][^bluez][^nm-dbus]。

---

## 三、零拷貝硬體緩衝：DMA-BUF 與 dma-heaps

### 3.1 DMA-BUF

DMA-BUF 是 Linux 核心用以**跨同步裝置驅動程式與子系統共享緩衝區**並同步非同步硬體存取的框架。其核心原語包含：

- **dma-buf**：代表共享緩衝區，透過檔案描述符暴露給使用者空間，可在程序與裝置間傳遞。
- **dma-fence**：表示某項非同步硬體操作完成（例如 GPU 渲染完成）。
- **dma-resv**：管理一組 dma-fence，支援隱式同步[^dmabuf]。

其模型為 exporter／importer：V4L2 相機驅動 allocate 並 export 為 fd，DRM/GPU 或顯示控制器 importer 端以 `dma_buf_get()`／`attach()` 匯入，全程零拷貝。使用者空間可透過 `mmap()`、`poll()` 與 `DMA_BUF_IOCTL_SYNC` 進行 CPU 存取[^dmabuf]。

### 3.2 DMA-BUF Heaps

DMA-BUF Heaps 是使用者空間配置 dma-buf 的標準 API（取代 Android ION）。可用的 heap 包含 `system`（虛擬連續、可快取）、`system_cc_shared`（機密運算用）與 `default_cma_region`（實體連續，需 CMA 區域）。裝置樹中的 `shared-dma-pool` 保留記憶體亦可建立具名 heap[^dmabuf-heaps]。

使用者流程為開啟 `/dev/dma_heap/<heap>`，呼叫 `DMA_HEAP_IOC_ALLOC` ioctl 取得 dma-buf fd，再分享給 GPU、顯示或相機子系統。libcamera、GBM、Wayland compositor、V4L2 codec 管線均廣為使用[^dmabuf-heaps]。

```mermaid
flowchart LR
    CAM["V4L2 相機驅動"] -->|"allocate via dma-heap"| DB["DMA-BUF fd"]
    DB -->|"fd passing"| USER["使用者空間 libcamera / PipeWire"]
    USER -->|"import fd"| GPU["GPU / DRM"]
    USER -->|"import fd"| DISP["顯示控制器"]
    DB -.->|"dma-fence 同步"| SYNC["同步狀態"]
```

---

## 四、跨核心（AMP）通訊：RPMsg 與 OpenAMP

許多嵌入式 SoC 同時包含應用核心（Cortex-A，跑 Linux）與即時核心（Cortex-M、DSP，跑 RTOS 或 bare-metal），此即**非對稱多處理（Asymmetric Multiprocessing, AMP）**。Linux 端以 **remoteproc** 管理遠端核心的生命週期（載入韌體、開機、關機），以 **RPMsg** 提供訊息通訊，兩者由 **OpenAMP** 專案統一[^remoteproc][^openamp]。

- **remoteproc**：解析 ELF 韌體與 resource table（`RSC_CARVEOUT`、`RSC_VDEV` 等），並提供 `start()`／`stop()`／`kick()` 等平台回呼[^remoteproc]。
- **RPMsg**：以 virtio 為基礎的訊息匯流排。訊息頭包含 src／dst 位址、長度與 flags，預設緩衝約 512 bytes（可透過 feature bit 調整）。通道（channel）以名稱與位址識別，端點（endpoint）則提供 RX callback；動態通道透過 name service announcement 建立[^rpmsg][^openamp-rpmsg]。
- **virtio vring**：共享記憶體上的單寫單讀環形緩衝，每個方向各一個 virtqueue（VRING0 接收、VRING1 傳送）。因為是單寫單讀結構，不需要跨核心硬體鎖[^openamp-vring]。
- **mailbox 中斷**：寫入端在 available ring 更新後，透過 `kick()` 觸發跨核心中斷通知對端；對端處理完畢後更新 used ring，並可選擇反向 kick。是否中斷可由旗標位元控制[^remoteproc][^openamp-vring]。

OpenAMP 提供與 Linux 核心 API 對應的 RTOS／bare-metal 實作（含 libmetal 硬體抽象層、proxy 服務與 RPC 服務），使同一份韌體可在多環境重用[^openamp]。

```mermaid
sequenceDiagram
    participant L as Linux 應用核心
    participant V as 共享記憶體 vring
    participant M as 遠端 MCU（OpenAMP）
    L->>V: 寫入 RPMsg 標頭與酬載、更新 available ring
    L->>M: kick() → mailbox 中斷
    M->>V: 讀取 available ring、處理訊息
    M->>V: 歸還緩衝區、更新 used ring
    M-->>L: 選擇性中斷通知
```

---

## 五、高階訊息與中介層

### 5.1 ZeroMQ

ZeroMQ 是高效能、非同步的訊息函式庫，提供 `inproc`（執行緒間）、`ipc`（本機，底層為 Unix domain sockets）與 `tcp`（跨機）等傳輸，支援 PUB/SUB、PUSH/PULL、REQ/REP、PAIR 等模式，且**不需要 broker**。其核心為 C++98，可靜態連結、足跡小，適合資源受限的嵌入式 Linux[^zmq-ipc][^zmq-github]。GitHub 專案 `zeromq/libzmq` 約 11.1k stars（擷取於 2026-12-25）[^zmq-github]。

相較 D-Bus，ZeroMQ 提供的是「積木」而非完整規範；開發者需自行定義訊息 schema，但也因此更具彈性[^zmq-ipc]。

### 5.2 MQTT

MQTT 是輕量級 publish-subscribe 協定（ISO/IEC 20922），透過 TCP 運作（1883 明文、8883 TLS），需搭配 broker（如 Mosquitto）。支援 QoS 0／1／2、retained message 與 last-will[^mqtt]。在嵌入式 Linux 上，MQTT 多用於**裝置對外或跨裝置的遙測與控制**，而非單板內的本地 IPC；本機用途通常改用 socket、D-Bus 或 ZeroMQ，以免承擔 broker 與 TCP 的額外開銷[^mqtt][^embedded-ipc]。

### 5.3 Zenoh

Zenoh 是 Eclipse 基金會下的 pub/sub、store/query 與 compute 協定，最小線路開銷約 5 bytes，可運行於 OSI Layer 2，並提供純 C 實作 `zenoh-pico` 以支援 Zephyr、FreeRTOS、ESP-IDF、STM32 等受限環境[^zenoh-github]。`eclipse-zenoh/zenoh` 約 3,400 stars、`zenoh-pico` 約 302 stars（擷取於 2026-12-25）[^zenoh-github]。Zenoh 定位偏向**跨裝置／分散式資料流**，可與 D-Bus 互補：D-Bus 負責本機系統服務，Zenoh 負責跨系統資料交換[^zenoh-github]。

### 5.4 ROS 2 與 DDS

在機器人與自駕領域，ROS 2 以 DDS（Data Distribution Service）作為預設中介層，透過 `rmw` 介面抽象。Zenoh 亦提供 `zenoh-plugin-ros2dds` 橋接外掛（約 317 stars，擷取於 2026-12-25），可將 ROS 2 的 topics／services／actions 改走 Zenoh[^zenoh-github]。此類中介層通常屬於「系統層級」而非通用嵌入式 IPC，但在機器人裝置上十分常見。

---

## 六、綜合比較

| 機制 | 方向 | 資料模型 | 延遲／吞吐 | 同步 | 適用場景 |
|---|---|---|---|---|---|
| Pipes／FIFOs | 單向 | 位元組流 | 低／中 | 核心內建 | 父子程序串流、shell 管線 |
| POSIX message queues | 雙向 | 離散訊息（優先權） | 中／中 | 內建 | 小型控制訊息、即時事件 |
| SysV IPC | 雙向 | 訊息／共享記憶體 | 中 | 部分內建 | 僅既有遺留系統 |
| 共享記憶體 | 雙向 | 原始位元組 | 極低／極高（零拷貝） | 需自行同步 | 相機、音訊、感測器大量資料 |
| Unix domain sockets | 雙向 | 串流／資料報／封包 | 低／高 | 內建 | 通用本機 IPC（預設首選） |
| TCP／UDP sockets | 雙向 | 串流／資料報 | 較高 | 內建 | 跨機通訊 |
| Signals | 單向 | 整數 | 極低 | 非同步 | 程序通知（停止、重載） |
| Netlink | 雙向 | 訊息＋TLV | 低 | 內建 | 核心—使用者空間、網路、熱插拔 |
| D-Bus | 雙向 | 型別化訊息 | 約 100 µs | 內建 | 系統服務 API（BlueZ、NetworkManager） |
| DMA-BUF | 傳 fd | 共享緩衝區 | 極低（零拷貝） | dma-fence | 相機→GPU→顯示管線 |
| RPMsg／OpenAMP | 雙向 | 訊息（vring） | 低 | vring + 中斷 | Linux ↔ MCU／DSP |
| ZeroMQ | 雙向 | 多種模式 | 低／高 | 內建 | 無 broker 的彈性訊息 |
| MQTT | Pub/Sub | topic 訊息 | 中 | broker | IoT 遙測、雲端連線 |
| Zenoh | Pub/Sub | 鍵值／查詢 | 低 | 內建 | 跨裝置分散式資料流 |

---

## 七、選型決策指南

| 情境 | 建議機制 |
|---|---|
| 通用本機服務間通訊（預設選擇） | Unix domain sockets（`SOCK_SEQPACKET` 或 `SOCK_STREAM`） |
| 大量影像／音訊緩衝零拷貝 | 共享記憶體、DMA-BUF／dma-heaps |
| 相機→GPU→顯示的整條管線 | DMA-BUF（以 fd 傳遞 + dma-fence 同步） |
| 小型即時控制訊息（含優先權） | POSIX message queues |
| 父程序—子程序串流 | pipe／FIFO |
| 核心與使用者空間、網路設定、熱插拔 | Netlink |
| 與 BlueZ、NetworkManager、systemd 整合 | D-Bus |
| Linux 與 MCU／DSP 通訊 | RPMsg／OpenAMP（remoteproc + virtio vring） |
| 無 broker、需 pub/sub 或 pipeline 模式 | ZeroMQ（`ipc://`、`inproc://`） |
| 裝置對外／雲端遙測 | MQTT |
| 跨裝置、低開銷分散式資料流 | Zenoh |
| 簡單停止／重載通知 | Signals |

---

## 八、嵌入式實務考量

1. **資源限制**：單板記憶體、CPU 有限時，D-Bus daemon 與 MQTT broker 的常駐開銷需納入評估；Unix domain sockets、Netlink、共享記憶體等核心原語開銷相對較低[^embedded-ipc][^dbus-vs]。
2. **即時性**：硬即時需求下，共享記憶體搭配 lock-free ring buffer、POSIX message queues 或 RPMsg 較可預期；D-Bus、MQTT 等經由 daemon／broker 的路徑會引入不確定延遲[^embedded-ipc][^dbus]。
3. **安全性**：Unix domain sockets 可用 `SO_PEERCRED` 驗證對端；D-Bus 可透過政策檔限制服務間通訊；Netlink 與核心驅動則需注意權限邊界[^unix-sockets][^dbus]。
4. **崩潰隔離**：共享記憶體需 robust mutex 或逾時機制，避免單一程序失效拖垮共享群組；DMA-BUF 需正確處理 fence 生命週期[^shared-memory][^dmabuf]。
5. **工具鏈生態**：Yocto 等建置系統已內建 D-Bus、libnl、libzmq 等配方；選擇主流機制可降低整合成本[^dbus][^netlink-7]。

---

## 參考文獻

[^ipc-overview]: Inter-process communication. (n.d.). In *Wikipedia*. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/Inter-process_communication

[^embedded-ipc]: Embedded Interview Lab. (n.d.). *Linux IPC mechanisms*. Retrieved 2026-12-25, from https://embeddedinterviewlab.com/topics/linux-ipc/

[^unix-sockets]: Linux Programmer's Manual. (n.d.). *unix(7) — UNIX domain sockets*. man7.org. Retrieved 2026-12-25, from https://man7.org/linux/man-pages/man7/unix.7.html

[^pipes]: Linux Programmer's Manual. (n.d.). *pipe(7) — overview of pipes and FIFOs*. man7.org. Retrieved 2026-12-25, from https://man7.org/linux/man-pages/man7/pipe.7.html

[^mq-overview]: Linux Programmer's Manual. (n.d.). *mq_overview(7) — overview of POSIX message queues*. man7.org. Retrieved 2026-12-25, from https://man7.org/linux/man-pages/man7/mq_overview.7.html

[^sysv]: LinuxVox. (n.d.). *Are message queues obsolete in Linux?* Retrieved 2026-12-25, from https://linuxvox.com/blog/are-message-queues-obsolete-in-linux/

[^shared-memory]: Shared memory (interprocess communication). (n.d.). In *Wikipedia*. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/Shared_memory_(interprocess_communication)

[^socket-7]: Linux Programmer's Manual. (n.d.). *socket(7) — Linux socket interface*. man7.org. Retrieved 2026-12-25, from https://man7.org/linux/man-pages/man7/socket.7.html

[^netlink-7]: Linux Programmer's Manual. (n.d.). *netlink(7) — Linux netlink socket*. man7.org. Retrieved 2026-12-25, from https://man7.org/linux/man-pages/man7/netlink.7.html

[^kernel-netlink]: The Linux Kernel Documentation. (n.d.). *Netlink*. Retrieved 2026-12-25, from https://www.kernel.org/doc/html/latest/userspace-api/netlink/intro.html

[^dbus]: D-Bus. (n.d.). In *Wikipedia*. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/D-Bus

[^dbus-vs]: toorun. (n.d.). *D-Bus vs gRPC vs MQTT: a practical guide*. Retrieved 2026-12-25, from https://toorun.dev/posts/dbus-vs-grpc-vs-mqtt-practical-guide/

[^bluez]: BlueZ. (n.d.). *BlueZ — official Linux Bluetooth protocol stack* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/bluez/bluez

[^nm-dbus]: NetworkManager. (n.d.). *NetworkManager D-Bus API reference*. Retrieved 2026-12-25, from https://networkmanager.dev/docs/api/latest/spec.html

[^dmabuf]: The Linux Kernel Documentation. (n.d.). *Buffer sharing and synchronization (dma-buf)*. Retrieved 2026-12-25, from https://docs.kernel.org/driver-api/dma-buf.html

[^dmabuf-heaps]: The Linux Kernel Documentation. (n.d.). *Allocating dma-buf using heaps*. Retrieved 2026-12-25, from https://docs.kernel.org/userspace-api/dma-buf-heaps.html

[^remoteproc]: The Linux Kernel Documentation. (n.d.). *Remote Processor Framework (remoteproc)*. Retrieved 2026-12-25, from https://www.kernel.org/doc/html/latest/staging/remoteproc.html

[^rpmsg]: The Linux Kernel Documentation. (n.d.). *RPMsg framework*. Retrieved 2026-12-25, from https://www.kernel.org/doc/html/latest/staging/rpmsg.html

[^openamp]: OpenAMP Project. (n.d.). *OpenAMP documentation*. Retrieved 2026-12-25, from https://openamp.readthedocs.io/en/latest/

[^openamp-rpmsg]: OpenAMP Project. (n.d.). *RPMsg protocol details*. Retrieved 2026-12-25, from https://openamp.readthedocs.io/en/latest/protocol_details/rpmsg_protocol.html

[^openamp-vring]: OpenAMP Project. (n.d.). *RPMsg protocol layers: shared memory, vrings, interrupts*. Retrieved 2026-12-25, from https://openamp.readthedocs.io/en/latest/protocol_details/rpmsg_protocol.html

[^zmq-ipc]: ZeroMQ. (n.d.). *zmq_ipc(7) — 0MQ local inter-process communication transport*. Retrieved 2026-12-25, from https://libzmq.readthedocs.io/en/latest/zmq_ipc.html

[^zmq-github]: ZeroMQ. (n.d.). *libzmq* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/zeromq/libzmq

[^mqtt]: MQTT. (n.d.). In *Wikipedia*. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/MQTT

[^zenoh-github]: Eclipse Zenoh. (n.d.). *zenoh* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/eclipse-zenoh/zenoh
