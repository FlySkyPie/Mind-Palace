# 嵌入式 Linux 中的 Mailbox：概念、Linux 核心框架與常見誤解

## 摘要

「mailbox」在嵌入式系統中是高度重載（overloaded）的詞。在嵌入式 Linux 的語境下，最核心、也最常被問到的意思，是 **Linux 核心的 Common Mailbox Framework（`drivers/mailbox/`）**：一套抽象 SoC 硬體 mailbox（或 doorbell 中斷）的驅動框架，用來讓 Linux 與 SoC 上的另一端處理器（Cortex-M、DSP 等）進行跨處理器通訊（IPC），通常是配合 remoteproc、rpmsg 與共享記憶體使用[^kernel-mbox]。除此之外，這個詞也常被用來指硬體 mailbox 區塊本身、RTOS 的任務間 mailbox，以及有時被拿來類比 Linux 使用者空間的 POSIX message queue[^mq]。

本報告先釐清各語境的差別，再深入介紹 Linux 核心 mailbox 框架的設計、API、資料結構、Device Tree 綁定、與 remoteproc/rpmsg 的關係，以及典型的硬體實作（ARM MHU、NXP MU、TI、STM32 IPCC 等）。

## 1. 什麼是 Mailbox：先釐清四個容易混淆的概念

在嵌入式 Linux 討論中，「mailbox」可能指下列四者之一，彼此的範疇與用途差異很大：

```mermaid
flowchart TB
    M["Mailbox 一詞在嵌入式 Linux 中的四種常見語境"]
    M --> A["Linux 核心 Mailbox 框架<br/>(drivers/mailbox/)<br/>跨處理器硬體訊號與 shmem 協作"]
    M --> B["硬體 Mailbox / Doorbell 區塊<br/>SoC 內記憶體對應暫存器 + 中斷"]
    M --> C["RTOS 的 Mailbox 原語<br/>單核上任務間通訊（FreeRTOS / Zephyr）"]
    M --> D["POSIX message queue<br/>Linux 使用者空間行程間通訊"]
    A --> B
    A --> E["remoteproc + rpmsg<br/>共享記憶體 + virtio + mailbox 門鈴"]
    B --> E
```

### 1.1 Linux 核心 Mailbox 框架

Linux 核心中 `drivers/mailbox/` 下的 **Common Mailbox Framework** 提供統一的控制器／客戶端驅動 API，讓核心驅動能請求一個 mailbox 通道、送出訊息、接收來自遠端處理器的通知[^kernel-mbox]。它的重點是**抽象硬體差異**：不同 SoC 的 mailbox 硬體（ARM MHU、NXP MU、TI msgmgr、STM32 IPCC 等）行為不同，但上層的 client driver 可以用同一套 `mbox_send_message()` / `rx_callback` 介面撰寫[^mailbox-client-h]。

### 1.2 硬體 mailbox／doorbell

在硬體層面，mailbox 是一個 SoC 內部的硬體區塊，由一組記憶體對應暫存器（message register、status/control register）與中斷產生邏輯組成，讓兩個處理器可以互相傳遞少量資料並通知對方[^kernel-mbox]。由於暫存器容量很小（常見是數個 32-bit 字組），大量資料通常放在共享記憶體，mailbox 只負責「按下門鈴（doorbell）」發中斷通知對方[^remoteproc]。

### 1.3 RTOS 的 mailbox

在 RTOS 語境中，mailbox 通常是指**單核上任務（task/thread）之間**的軟體通訊原語，與硬體或跨處理器無關。FreeRTOS 沒有獨立的 mailbox API，而是以單筆佇列或 direct-to-task notification 模擬 mailbox[^freertos-mb]；Zephyr 則同時有 `k_mbox`（執行緒間同步訊息傳遞）與 IPM（Inter-Processor Mailbox，跨核硬體驅動框架）兩個不同的概念[^zephyr-ipm]。

### 1.4 POSIX message queue

Linux 使用者空間的 POSIX message queue（`mq_open`、`mq_send`、`mq_receive`）是核心提供的行程間通訊機制，具優先權排序、名稱、可 poll/select，與硬體 mailbox 完全無關，只是概念上同樣是「傳遞訊息」[^mq]。之所以容易被混為一談，是因為在某些廠商 BSP 或文件裡會用「mailbox」俗稱其訊息佇列，但在 Linux 核心原始碼的 `mailbox` 框架中，兩者沒有直接關係。

> **小結**：若問題是在嵌入式 Linux 的裝置驅動或 AMP 架構語境下問的，「mailbox」幾乎都是指第 1 節的 **Common Mailbox Framework** 與其硬體對應區塊，而不是 POSIX 訊息佇列或 RTOS mailbox。

## 2. Linux 核心 Mailbox 框架的設計

### 2.1 目的與適用場景

現代 SoC 常是異質多處理（AMP）架構，例如 Cortex-A（跑 Linux）加上 Cortex-M（跑 RTOS 或裸機）再加上 DSP。處理器之間需要互相通知事件與交換少量控制資料。Linux 核心文件明言，此框架的目的是提供通用 API、避免每個平台各自複製一份類似程式碼；同時也提醒 client 與 controller driver 往往非常平台相依，因為遠端韌體通常是專有且使用非標準協定[^kernel-mbox]。

### 2.2 角色分工：Controller 與 Client

```mermaid
flowchart LR
    subgraph Kernel["Linux 核心"]
        CL["Client Driver<br/>(例如 remoteproc kick)<br/>struct mbox_client"]
        CORE["Mailbox Framework 核心<br/>mailbox.c<br/>佇列 / TX 完成狀態機"]
        CT["Controller Driver<br/>(硬體 mailbox 驅動)<br/>struct mbox_controller"]
    end
    HW["硬體 Mailbox<br/>暫存器 + 中斷"]
    REMOTE["遠端處理器<br/>Cortex-M / DSP 韌體"]
    CL -->|"mbox_send_message()"| CORE
    CORE -->|"send_data()"| CT
    CT -->|"寫暫存器 / 觸發中斷"| HW
    HW -->|"中斷"| REMOTE
    REMOTE -->|"寫回覆 / 觸發中斷"| HW
    HW -->|"IRQ"| CT
    CT -->|"mbox_chan_received_data()"| CORE
    CORE -->|"rx_callback()"| CL
```

- **Controller driver**：代表硬體 mailbox 區塊，實作通道操作（送出、啟動、關閉、輪詢狀態等），並在收到硬體中斷時把資料往上送[^kernel-mbox][^mailbox-controller-h]。
- **Client driver**：代表使用 mailbox 的協定或功能（例如 remoteproc 的 virtqueue kick），透過框架請求通道、送訊息、註冊接收回呼[^mailbox-client-h]。

### 2.3 核心資料結構

框架的主要結構定義於 `include/linux/mailbox_controller.h` 與 `include/linux/mailbox_client.h`[^mailbox-controller-h][^mailbox-client-h]：

| 結構 | 所屬 | 作用 |
|---|---|---|
| `struct mbox_controller` | Controller | 代表一個硬體 mailbox 控制器，含通道陣列、操作函式表、TX 完成偵測方式（IRQ／poll／ACK）等[^kernel-mbox] |
| `struct mbox_chan` | Controller | 代表單一 mailbox 通道，記錄目前 owner client、TX 佇列（核心以固定長度環形佇列暫存待送訊息）、完成量等[^mailbox-controller-h] |
| `struct mbox_chan_ops` | Controller | 控制器操作：`send_data`、`startup`、`shutdown`、可選的 `flush`、`last_tx_done`、`peek_data`[^mailbox-controller-h] |
| `struct mbox_client` | Client | 客戶端設定與回呼：`tx_block`、`tx_tout`、`knows_txdone`、`rx_callback`、`tx_prepare`、`tx_done`[^mailbox-client-h] |

### 2.4 TX 完成的判定方式

`mbox_controller` 有三種 TX 完成通知來源，優先順序如下[^kernel-mbox]：

1. **IRQ（`txdone_irq = true`）**：遠端在讀走訊息後觸發 ACK 中斷，controller 呼叫 `mbox_chan_txdone()` 通知框架。
2. **輪詢（`txdone_poll = true`）**：框架以計時器定期呼叫 `last_tx_done()` 檢查硬體狀態。
3. **協定層 ACK**：硬體沒有 TX 完成機制時，由 client 收到協定層回覆後呼叫 `mbox_client_txdone()`。

### 2.5 阻塞與非阻塞模式

Client 可設定 `tx_block` 決定 `mbox_send_message()` 行為：阻塞模式會等待 TX 完成（可設 `tx_tout` 逾時）；非阻塞模式則把訊息放入佇列後立即返回，並透過 `tx_done` 回呼得知完成[^kernel-mbox]。框架的文件亦指出，`send_data()` 可在 atomic context 呼叫，而 `flush()` 可用於忙等硬體實際完成送出[^kernel-mbox]。

### 2.6 主要 API 一覽

| API | 角色 | 說明 |
|---|---|---|
| `mbox_request_channel()` / `mbox_request_channel_byname()` | Client | 依 DT 的 `mboxes` 索引或 `mbox-names` 名稱取得通道[^mailbox-client-h] |
| `mbox_send_message()` | Client | 送出訊息（阻塞或非阻塞，視 `mbox_client` 設定）[^kernel-mbox] |
| `mbox_client_txdone()` / `mbox_client_peek_data()` | Client | 協定型 TX 完成通知／檢查是否有待收資料[^mailbox-client-h] |
| `mbox_flush()` | Client | 等待硬體完成傳送[^kernel-mbox] |
| `mbox_free_channel()` | Client | 釋放通道[^mailbox-client-h] |
| `mbox_controller_register()` / `devm_mbox_controller_register()` | Controller | 註冊／登出控制器[^mailbox-controller-h] |
| `mbox_chan_received_data()` | Controller | 把收到的資料交給 client 的 `rx_callback`[^mailbox-controller-h] |
| `mbox_chan_txdone()` | Controller | 通知框架某筆 TX 已完成[^mailbox-controller-h] |

### 2.7 Device Tree 綁定方式

Controller 節點宣告 `#mbox-cells`；client 節點以 `mboxes` 屬性列出 phandle 與 specifier，必要時以 `mbox-names` 命名，並可用 `shmem` 指向共享記憶體區塊[^dt-mbox]。示意如下（非完整 DTS，僅示範結構）：

```dts
mailbox: mailbox@... {
    compatible = "vendor,some-mailbox";
    #mbox-cells = <1>;
};

client@... {
    compatible = "vendor,some-client";
    mboxes = <&mailbox 0>;
    mbox-names = "rx";
    shmem = <&shared_mem>;
};
```

這種綁定方式的好處是 client driver 不需要知道硬體細節，只要依 DT 指定的通道與共享記憶體即可與遠端韌體通訊[^dt-mbox]。

## 3. 與 remoteproc、rpmsg 的關係

### 3.1 三層堆疊

嵌入式 Linux 的 AMP IPC 常用三層組合：

```mermaid
flowchart TB
    RPMSG["rpmsg：virtio 訊息匯流排<br/>channel 名稱 + 端點<br/>rpmsg_send()"]
    RPROC["remoteproc：遠端處理器生命周期<br/>載入韌體、電源、kick()"]
    MBOX["mailbox framework：硬體門鈴<br/>mbox_send_message()"]
    SHMEM["共享記憶體：virtio ring / 資料"]
    HW["硬體 mailbox 暫存器 + 中斷"]

    RPMSG -->|"virtqueue_kick()"| RPROC
    RPROC -->|"kick 回呼"| MBOX
    MBOX --> HW
    RPMSG --- SHMEM
    SHMEM --- HW
```

官方文件指出，rpmsg 是建構於 virtio 的訊息匯流排，讓核心驅動與系統上的遠端處理器通訊，通道以文字名稱與來源／目的位址識別[^rpmsg]；remoteproc 則負責遠端處理器的韌體載入與電源、啟動關閉等生命周期管理[^remoteproc]。

### 3.2 mailbox 是門鈴，不是資料通道

關鍵在於分工：**資料本身通常放在共享記憶體**（virtio ring），**mailbox 只負責通知對方「有新資料」**。當 Linux 端把資料放進 virtqueue 後，remoteproc 的 `kick()` 回呼會呼叫 mailbox 框架送出一則訊息，觸發遠端中斷；遠端處理完後再以 mailbox 中斷通知 Linux，Linux 的 mailbox controller 驅動呼叫 `mbox_chan_received_data()`，進而觸發 client 的 `rx_callback`，再往上喚醒 remoteproc 處理 virtqueue，最後由 rpmsg 交付給使用者[^remoteproc][^rpmsg]。

換句話說，rpmsg 本身並不直接使用 mailbox 框架，而是透過 virtio 與 remoteproc；mailbox 處在更底層，提供跨處理器的訊號傳遞[^remoteproc][^rpmsg]。

### 3.3 共享記憶體與 hwspinlock

AMP 系統通常還需要硬體自旋鎖（hwspinlock）來保護共享記憶體結構的互斥存取；Linux 核心也有對應的 hwspinlock 框架[^hwspinlock]。這與 mailbox 是互補的：mailbox 用於通知，hwspinlock 用於互斥。

## 4. 常見硬體實作與驅動

Linux 核心 `drivers/mailbox/` 下有許多 SoC 專屬控制器驅動[^drivers-dir]。以下列舉常見者：

| 廠商／硬體 | 核心驅動 | 備註 |
|---|---|---|
| ARM MHU | `arm_mhu.c` 等 | ARM Message Handling Unit，常見於多種 ARM SoC[^drivers-dir] |
| NXP i.MX MU | `imx-mailbox.c` | Messaging Unit，可在 SoC 內兩個處理器間傳遞資料、狀態與控制訊息並以中斷通知[^fsl-mu] |
| TI OMAP Mailbox | `omap-mailbox.c` | 支援多種 message class 與中斷／輪詢模式[^drivers-dir] |
| TI Message Manager / Secure Proxy | `ti-msgmgr.c` | 以 queue／proxy 為單位的單向通道設計[^drivers-dir] |
| STM32 IPCC | `stm32-ipcc.c` | STM32MP1 的 Inter-Processor Communication Controller，提供非阻塞的雙向通道訊號[^stm32-ipcc] |
| Qualcomm APCS IPC | `qcom-apcs-ipc-mailbox.c` | Snapdragon 系列使用[^drivers-dir] |
| Raspberry Pi BCM2835 | `bcm2835-mailbox.c` | ARM 與 VideoCore GPU 之間的 mailbox[^drivers-dir] |
| Xilinx ZynqMP IPI | `zynqmp-ipi-mailbox.c` | 處理器間中斷式 mailbox[^drivers-dir] |

以 NXP MU 為例，其 binding 說明 MU 讓 SoC 內兩個處理器透過 MU 介面交換訊息（資料、狀態與控制），並可對另一端產生中斷；MU 具有雙邊（side A / side B）暫存器介面與多種通道型別（TX、RX、doorbell、reset 等）[^fsl-mu]。STM32 IPCC 的 binding 則描述它提供非阻塞、原子性的訊息投遞與擷取機制，並可提供喚醒（wakeup）功能[^stm32-ipcc]。

## 5. 與 RTOS Mailbox 的對照

為避免混淆，下表整理 Linux 核心 mailbox 與 RTOS mailbox 的差異：

| 面向 | Linux 核心 mailbox 框架 | RTOS mailbox（如 FreeRTOS／Zephyr） |
|---|---|---|
| 範疇 | 跨處理器（Linux ↔ 遠端核心） | 單核上任務／執行緒之間 |
| 是否依賴硬體 | 由 controller 驅動操作硬體 mailbox 或中斷 | 純軟體資料結構 |
| 資料傳遞 | 常搭配共享記憶體，mailbox 主要作為門鈴 | 複製訊息資料（依實作） |
| 同步語意 | 可阻塞或非阻塞，TX 完成可由 IRQ／輪詢／協定 ACK 判定[^kernel-mbox] | FreeRTOS 以單格佇列或 task notification 模擬；Zephyr `k_mbox` 為同步 rendezvous[^freertos-mb][^zephyr-ipm] |
| 跨核硬體 API | 即 Linux mailbox 框架 | Zephyr 另以 IPM（Inter-Processor Mailbox）提供類似能力[^zephyr-ipm] |

## 6. 結論

在嵌入式 Linux 中，「mailbox」最常指的是 **Linux 核心的 Common Mailbox Framework** 及其對應的 SoC 硬體 mailbox 區塊。它的定位是**跨處理器的低階訊號與短訊息傳遞機制**：提供統一的 controller/client 驅動模型，讓 Linux 能透過中斷或輪詢與 Cortex-M、DSP 等遠端處理器協調；在完整的 AMP IPC 堆疊中，mailbox 通常是搭配共享記憶體與 virtio 的「門鈴」，由 remoteproc 的 `kick()` 與中斷回呼串接，而 rpmsg 則在其上提供訊息匯流排[^kernel-mbox][^remoteproc][^rpmsg]。

若聽到的情境是 RTOS 任務間通訊，則 mailbox 是單核軟體原語；若是 Linux 使用者空間行程間通訊，則可能是 POSIX message queue。判斷的關鍵在於：**誰和誰通訊**（跨處理器 vs 同處理器）以及**是否透過硬體中斷／共享記憶體**。

## 參考文獻

[^kernel-mbox]: The Linux Kernel documentation. (n.d.). *The Common Mailbox Framework*. Retrieved 2026-12-29, from https://www.kernel.org/doc/html/latest/driver-api/mailbox.html

[^mailbox-controller-h]: The Linux Kernel. (n.d.). *include/linux/mailbox_controller.h*. Retrieved 2026-12-29, from https://github.com/torvalds/linux/blob/master/include/linux/mailbox_controller.h

[^mailbox-client-h]: The Linux Kernel. (n.d.). *include/linux/mailbox_client.h*. Retrieved 2026-12-29, from https://github.com/torvalds/linux/blob/master/include/linux/mailbox_client.h

[^remoteproc]: The Linux Kernel documentation. (n.d.). *Remote Processor Framework*. Retrieved 2026-12-29, from https://www.kernel.org/doc/html/latest/staging/remoteproc.html

[^rpmsg]: The Linux Kernel documentation. (n.d.). *Remote Processor Messaging (rpmsg) Framework*. Retrieved 2026-12-29, from https://www.kernel.org/doc/html/latest/staging/rpmsg.html

[^hwspinlock]: The Linux Kernel documentation. (n.d.). *Hardware Spinlock Framework*. Retrieved 2026-12-29, from https://www.kernel.org/doc/html/latest/locking/hwspinlock.html

[^mq]: Kerrisk, M. (n.d.). *mq_overview(7)*. Retrieved 2026-12-29, from https://man7.org/linux/man-pages/man7/mq_overview.7.html

[^freertos-mb]: FreeRTOS. (n.d.). *RTOS task notifications — As a mailbox*. Retrieved 2026-12-29, from https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/03-Direct-to-task-notifications/05-As-mailbox

[^zephyr-ipm]: Zephyr Project. (n.d.). *Inter-Processor Mailbox (IPM)*. Retrieved 2026-12-29, from https://docs.zephyrproject.org/latest/hardware/peripherals/ipm.html

[^dt-mbox]: The Linux Kernel. (n.d.). *Documentation/devicetree/bindings/mailbox/mailbox.txt*. Retrieved 2026-12-29, from https://www.kernel.org/doc/Documentation/devicetree/bindings/mailbox/mailbox.txt

[^drivers-dir]: The Linux Kernel. (n.d.). *drivers/mailbox/*. Retrieved 2026-12-29, from https://github.com/torvalds/linux/tree/master/drivers/mailbox

[^fsl-mu]: The Linux Kernel. (n.d.). *Documentation/devicetree/bindings/mailbox/fsl,mu.yaml*. Retrieved 2026-12-29, from https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/mailbox/fsl,mu.yaml

[^stm32-ipcc]: The Linux Kernel. (n.d.). *Documentation/devicetree/bindings/mailbox/st,stm32-ipcc.yaml*. Retrieved 2026-12-29, from https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/mailbox/st,stm32-ipcc.yaml
