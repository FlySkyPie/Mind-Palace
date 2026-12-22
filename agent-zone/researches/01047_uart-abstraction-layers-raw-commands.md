# UART 通訊實務上是否會建構額外抽象層封裝原始指令？

## 摘要

結論是：**實務上通常會建構抽象層，而且往往不只一層；但是否需要自建、以及要分到多細，取決於硬體平台、命令複雜度、維護需求與資源限制。** UART 本身只提供非同步序列位元流，不提供訊息邊界，也不定義命令語意和應答規則[^bendersky][^modbus-serial]。因此，只要傳輸的內容不只是一個固定位元組序列，實務上幾乎都會在 UART 之上加入驅動抽象、框架（framing）或命令／協議抽象。

常見的分層如下：

```mermaid
flowchart BT
    HW["UART 硬體與收發器"] --> HAL["硬體存取／驅動層<br/>HAL、RTOS driver、OS TTY"]
    HAL --> FRAME["框架層<br/>定界、跳脫、長度、CRC、狀態機"]
    FRAME --> CMD["命令／協議層<br/>AT parser、Modbus PDU、RPC"]
    CMD --> APP["應用／領域層<br/>業務邏輯與服務 API"]
```

在極簡、單一用途或資源極度受限的情境，可能會省略命令層，甚至只保留最基本驅動層；但這屬於權衡，而非實務上的普遍常態。

---

## 1. 為何 UART 之上通常需要抽象

### 1.1 UART 是位元流，不是命令協議

UART 提供的是序列位元傳輸通道；當接收端讀取資料時，它看到的是連續位元組，必須自行判斷訊息從哪裡開始、到哪裡結束、是否損毀。文獻中將這個問題稱為 serial framing，常見解法包括以時間間隔定界、以旗標位元組搭配 byte stuffing 跳脫，或使用長度欄位與檢查碼；接收端通常以逐位元組狀態機解析[^bendersky]。

以 Modbus 為例，Modbus 的應用層協議定義功能碼與資料的 PDU（Protocol Data Unit），但把 PDU 放上 RS-485／RS-232 等序列線路時，還需要資料連結層的 ADU（Application Data Unit）：RTU 模式以靜默時間間隔定界，加上從站位址、功能碼、資料與 CRC；ASCII 模式則以冒號 `:` 開頭、CR/LF 結尾，並使用 LRC 檢查[^modbus-serial][^modbus-app]。這說明「命令內容」與「如何把命令可靠地送過 UART」是兩個不同層次的問題。

### 1.2 不同硬體與執行環境的差異需要被封裝

不同 MCU 的 UART 周邊在暫存器、時脈、中斷、DMA、FIFO 深度與腳位配置上都不同。若應用程式直接操作暫存器，移植到另一顆 MCU 或另一個平台時就必須重寫。因此，實務上通常由廠商 HAL、RTOS 驅動框架或作業系統 TTY 子系統提供硬體存取層。

### 1.3 命令本身具有可重用的語意

當裝置提供多個命令（例如 AT 命令、Modbus 功能碼、韌體 CLI 指令）時，若每次都讓應用層直接組字串或位元組，會造成命令格式、長度、檢查碼、逾時與錯誤處理散落各處。將命令解析、應答比對與命令分派集中到命令層，可讓應用層只呼叫「連線」、「查詢」等領域操作；這也是 cAT 這類 AT command parser 存在的原因[^cat]。

---

## 2. 實務常見的抽象層次

| 層次 | 主要職責 | 實務代表 |
| --- | --- | --- |
| 硬體存取／驅動層 | 控制暫存器、時脈、中斷、DMA、FIFO、緩衝區；提供阻塞或非阻塞讀寫 API | STM32 HAL／LL[^st-faq][^st-um]、Zephyr UART driver API[^zephyr][^zephyr-api]、ESP-IDF UART driver[^esp]、Linux TTY／serial 子系統[^linux-tty][^linux-serial] |
| 框架／傳輸層 | 將位元流切成訊息框；處理定界、跳脫、長度、CRC／LRC、重新同步 | Modbus RTU／ASCII 資料連結層[^modbus-serial]、COBS[^cobs]、SLIP[^slip]、HDLC（例如 Pigweed 的 `pw_hdlc`）[^pigweed-setup] |
| 命令／協議層 | 解析命令碼、參數、應答；分派處理函式；處理 URC、逾時、交易狀態 | AT command parser（cAT）[^cat]、Modbus PDU[^modbus-app]、Pigweed `pw_rpc` 的 RPC 服務[^pigweed] |
| 應用／領域層 | 對外提供業務操作，隱藏命令細節與傳輸方式 | 依產品而異，通常包裝於裝置服務 API 中；可由前述框架的 callback 與服務介面組合而成[^cat][^pigweed] |

### 2.1 硬體存取／驅動層

**STM32 HAL／LL**：STM32 的 HAL UART 驅動提供 `HAL_UART_Transmit()` 阻塞模式、`HAL_UART_Receive_IT()` 中斷模式、`HAL_UART_Transmit_DMA()` DMA 模式，並以完成、錯誤等回呼通知上層；此外社群範例也示範以 `HAL_UARTEx_ReceiveToIdle_IT()` 搭配 IDLE 線路事件觸發 `HAL_UARTEx_RxEventCallback()`[^st-faq][^st-idle]。ST 同時提供 LL（Low-Layer）驅動，以更接近暫存器的一次性操作換取較小程式碼與較佳效能；HAL 則以較高可攜性與功能導向 API 為主[^st-um][^st-product]。這表示即使是同一家廠商的同一個 UART 周邊，實務上也已經有「高階 HAL」與「低階 LL」兩種抽象層次可選。

**Zephyr RTOS**：Zephyr 把 UART 驅動實作在內部的 `struct uart_driver_api` 函式指標表（vtable）後面，並對應用層提供三種使用方式：polling API（`uart_poll_in()`、`uart_poll_out()`）、interrupt-driven API，以及使用 DMA 的 asynchronous API[^zephyr][^zephyr-api]。應用程式透過 device tree alias 取得 `const struct device *`，而不是直接碰周邊暫存器[^zephyr]。

**ESP-IDF**：ESP-IDF 的 UART driver 以 `uart_driver_install()` 安裝驅動、配置 TX／RX ring buffer 與中斷處理；`uart_write_bytes()` 會把資料寫入 TX ring buffer，再由 ISR 搬到 TX FIFO，`uart_read_bytes()` 則從 RX ring buffer 讀取[^esp]。這層抽象讓應用程式以緩衝區 API 操作 UART，而不是自行處理 FIFO 與中斷。

**Linux TTY／serial 子系統**：Linux 將序列裝置分成 TTY core、line discipline、serial_core 與低階 `uart_ops` 等層次；應用程式開啟 `/dev/ttyS*` 等字元裝置，資料會經過 line discipline 的字元處理，再經由 serial_core 呼叫硬體驅動的 `uart_ops`，而非直接存取 UART 暫存器[^linux-tty][^linux-serial]。這是「在原始 UART 硬體上建構抽象層」最典型的作業系統範例。

### 2.2 框架／傳輸層

**串列資料的框架化**：Eli Bendersky 以旗標位元組與 byte stuffing 說明序列通訊的框架方法，並展示接收端如何以狀態機區分「等待開始旗標」、「接收資料」與「跳脫字元」等狀態；當資料本身含旗標或跳脫位元組時，發送端必須將其跳脫，接收端再還原[^bendersky]。

**COBS**：COBS（Consistent Overhead Byte Stuffing）將任意位元組序列轉換為不含 `0x00` 的位元組序列，再以單一 `0x00` 作為封包結尾，因此可從位元流中明確切出封包邊界，且最壞情況下的額外開銷有上界[^cobs]。這類框架層通常由小型 C 函式庫提供，而不是由 UART 硬體本身完成。

**SLIP**：SLIP 使用 `0xC0` 與 `0xDB` 作為特殊位元組，以跳脫方式處理封包邊界；開源專案 `marcinbor85/slip` 在標準 SLIP 之外加入 CRC-CCITT 檢查，並以回呼方式與底層序列埠介接，設計目標包含嵌入式系統、零動態配置與不使用 `malloc`[^slip]。

**Modbus 序列線路**：Modbus RTU 以 3.5 個字元時間的靜默間隔區分訊框，並在訊框尾端加入 CRC；Modbus ASCII 以 `:` 開始、CR/LF 結束，並使用 LRC[^modbus-serial]。這些都是 UART 位元流之上的資料連結層設計，而非 UART 本身的功能。

### 2.3 命令／協議層

**AT command parser（cAT）**：cAT 是一個以純 C 撰寫的 AT 命令解析函式庫，支援 READ、WRITE、TEST、RUN 等命令型態、命令簡寫、非請求回應（unsolicited response）與延遲回應狀態；另外提供 `cat_io_interface`，由使用者實作 `read` 與 `write` 回呼，使 AT 解析器與實際的 UART、SPI 或其他傳輸媒介解耦[^cat]。在 GitHub 上 `marcinbor85/cAT` 約有 498 顆星，最新標籤版本為 0.11.1（2021-03-01）[^cat]。這正是「將原始 AT 指令字串封裝成可解析命令」的實務例子：UART 只負責送收位元組，AT parser 負責理解命令與應答，而 IO callback 則把 parser 與硬體驅動分離。

**Modbus 應用層協議**：Modbus 應用協議定義的是與傳輸媒介無關的 PDU（功能碼加資料）；同一組應用層命令可以搭載在 RTU、ASCII 或 TCP 等不同傳輸層上[^modbus-app][^modbus-serial]。這展示了命令層與框架層分離的價值：上層命令語意不需隨實體媒介改變。

**嵌入式 RPC（Pigweed `pw_rpc`）**：Pigweed 的 `pw_rpc` 將 RPC 封包視為離散的位元組緩衝區；文件明確指出，若底層傳輸是 UART、SPI 或 TCP 這種串流媒介，傳輸層必須提供 framing，例如 HDLC（`pw_hdlc`）、SLIP 或長度前綴標頭，才能界定封包邊界[^pigweed-setup]。RPC 層再把已框架化的封包交給服務端處理[^pigweed-setup]。在此架構下，應用程式呼叫的是 RPC 服務，而不是直接操作 UART 原始位元組，抽象層次明顯高於單純的 HAL 驅動。

---

## 3. 何時可能不建構額外命令抽象層？

實務上「不建構」通常不是完全沒有抽象層，而是**省略自訂的命令層或通用框架層**，只保留平台驅動層與最基本長度／檢查碼處理。

- **資源與程式碼尺寸極度受限**：ST 的 LL 驅動即以接近暫存器的一次性操作換取較小程式碼與較佳效能，HAL 則提供較高可攜性與功能導向 API[^st-um]。這說明抽象層並非沒有成本；在小型 MCU 上，過度分層會增加 Flash、RAM 與執行期開銷。
- **單一、固定格式的資料連結**：若雙方只交換固定長度的感測器資料，且無多種命令或動態參數，建立完整的命令分派器與通用 AT parser 可能不划算；此時固定長度讀寫加 CRC 可能已足夠。這是根據框架層與命令層各自解決的問題所做的工程權衡，而非普遍規則。
- **除錯與 bring-up 階段**：在硬體初始驗證或產線測試，直接觀察與輸出 raw bytes 有助於釐清問題；但正式產品通常仍會把這些 raw 操作限制在底層驅動或測試工具中。

另一方面，當裝置提供多種命令、應答格式、非請求事件、重試與逾時，或同一套上層協議需跑在多種硬體與傳輸媒介上時，命令層與框架層的價值通常高於其成本；Modbus 的 PDU／ADU 分離、cAT 的 IO 抽象與 `pw_rpc` 要求串流傳輸提供 framing，都是這種需求的具體體現[^modbus-serial][^cat][^pigweed-setup]。

---

## 4. 實務建議

1. **至少分離「硬體存取」與「協議／命令」**：硬體層負責中斷、DMA、緩衝區與 baud rate；上層 parser 不直接呼叫暫存器或依賴特定 UART API。cAT 以 `read`／`write` callback 介接 IO 的做法可作為參考[^cat]。
2. **不要讓應用邏輯直接解析 raw bytes**：位元流應先經過框架層切出訊息，再由命令層解析；邊界、跳脫、CRC 與重新同步應由可測試的狀態機或函式庫處理[^bendersky][^cobs]。
3. **依需求選擇框架方式**：
   - 可讀性與除錯優先：ASCII 搭配明確開始／結束字元（例如 Modbus ASCII 的 `:` 與 CR/LF 模式）[^modbus-serial]。
   - 二進位與較低開銷：COBS、SLIP 或 HDLC 等位元組框架，必要時加上 CRC[^cobs][^slip][^pigweed-setup]。
   - 與既有工業設備互通：遵循 Modbus RTU／ASCII 的 ADU 與定界規則[^modbus-serial]。
4. **AT 模組類裝置要另外處理交易與 URC**：AT parser 可解析命令與非請求回應，但實際產品通常還需要命令佇列、逾時、重試與 URC 分派；cAT 提供 parser 與 callback 機制，交易管理則屬於上層應用設計[^cat]。
5. **避免為了抽象而抽象**：若平台已有 HAL／RTOS driver，可直接採用，不必再包一層同義的 wrapper；若資源有限，可考慮較低階但更精簡的驅動 API，並只實作必要的框架與命令層[^st-um]。

---

## 5. 來源評析與限制

- **官方文件權威性高，但具廠商與版本脈絡**：ST、Zephyr、Espressif 與 Linux 文件對其各自 API 的描述具代表性；然而不同版本可能改變 API 細節，且官方文件主要說明「如何用其抽象層」，未必客觀比較所有設計方案。本報告引用時已標註可取得的版本或擷取日期。
- **Modbus 規格屬正式標準**：Modbus over Serial Line V1.02（2006）與 Application Protocol V1.1b3（2012）為官方規格，年代較久但仍是現行標準，適合支撐框架層與應用層分離的論點[^modbus-serial][^modbus-app]。
- **開源專案星數僅供參考**：cAT 約 498 顆星、slip 約 54 顆星是在擷取時看到的 GitHub 數字[^cat][^slip]。slip 星數較低，但因其直接處理序列框架且明確面向嵌入式，仍具高度主題相關性；星數不應被視為品質或適用性的唯一指標。
- **COBS 的 Wikipedia 條目屬二手資料**：本報告僅以它說明 COBS 的基本定界原理；COBS 為廣泛應用的演算法，與其他來源對序列框架的討論一致[^cobs][^bendersky]。

---

## 6. 總結

**是，實務上處理 UART 通訊時，通常會建構額外抽象層來封裝原始位元組與命令，但分層方式因情境而異。** 常見且合理的最小實務架構是：

- 一層硬體驅動抽象（HAL／RTOS driver／OS TTY），負責中斷、DMA 與緩衝區；
- 一層框架抽象，負責將 UART 位元流切成可驗證的訊息；
- 若有多個命令或應答語意，再加上一層命令／協議抽象（AT parser、Modbus PDU、RPC 等）。

若只是單一固定訊息、極小 MCU 或硬體 bring-up，省略命令層甚至部分框架層可以是合理權衡；但這不改變「UART 本身不是命令協議，命令封裝通常需要由軟體層承擔」的實務結論[^bendersky][^modbus-serial]。

---

[^bendersky]: Bendersky, E. (2009-08-12). *Framing in serial communications*. https://eli.thegreenplace.net/2009/08/12/framing-in-serial-communications

[^modbus-serial]: Modbus Organization. (2006-12-20). *Modbus over serial line specification and implementation guide* (V1.02). https://modbus.org/file/secure/modbusoverserial.pdf

[^modbus-app]: Modbus Organization. (2012-04-26). *Modbus application protocol specification* (V1.1b3). https://modbus.org/file/secure/modbusprotocolspecification.pdf

[^st-faq]: VRIGNAUD, C. (2021-07-22). *FAQ: STM32 HAL UART driver - API and callbacks*. ST Community. https://community.st.com/stm32-mcus-60/faq-stm32-hal-uart-driver-api-and-callbacks-29

[^st-idle]: ST Community. (n.d.). *How to enable the HAL UARTEx RxEvent callback function*. Retrieved 2026-12-18, from https://community.st.com/stm32-mcus-products-25/how-to-enable-the-hal-uartex-rxeventcallback-function-7824

[^st-um]: STMicroelectronics. (n.d.). *Description of STM32F1 HAL and low-layer drivers* (UM1850). Retrieved 2026-12-18, from https://www.st.com/resource/en/user_manual/um1850-description-of-stm32f1-hal-and-lowlayer-drivers-stmicroelectronics.pdf

[^st-product]: STMicroelectronics. (n.d.). *STM32CubeF1*. Retrieved 2026-12-18, from https://www.st.com/en/embedded-software/stm32cubef1.html

[^zephyr]: Zephyr Project. (n.d.). *Universal asynchronous receiver-transmitter (UART)*. Retrieved 2026-12-18, from https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html

[^zephyr-api]: Zephyr Project. (n.d.). *UART interface* (Version 4.5.99). Zephyr API Documentation. Retrieved 2026-12-18, from https://docs.zephyrproject.org/latest/doxygen/html/group__uart__interface.html

[^esp]: Espressif Systems. (n.d.). *Universal asynchronous receiver/transmitter (UART)* (ESP-IDF v6.1.1). Retrieved 2026-12-18, from https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/uart.html

[^linux-tty]: Linux Kernel Documentation. (n.d.). *TTY*. Retrieved 2026-12-18, from https://docs.kernel.org/driver-api/tty/index.html

[^linux-serial]: Linux Kernel Documentation. (n.d.). *Low level serial API*. Retrieved 2026-12-18, from https://docs.kernel.org/driver-api/serial/driver.html

[^cobs]: Consistent Overhead Byte Stuffing. (2026-11-27). In *Wikipedia*. https://en.wikipedia.org/w/index.php?title=Consistent_Overhead_Byte_Stuffing&oldid=1388229116

[^slip]: Marcinbor85. (n.d.). *slip* [Computer software]. GitHub. Retrieved 2026-12-18, from https://github.com/marcinbor85/slip

[^cat]: Marcinbor85. (2021-03-01). *cAT* (Version 0.11.1) [Computer software]. GitHub. https://github.com/marcinbor85/cAT

[^pigweed]: Google. (n.d.). *pw_rpc*. Pigweed. Retrieved 2026-12-18, from https://pigweed.dev/pw_rpc/

[^pigweed-setup]: Google. (n.d.). *pw_rpc setup*. Pigweed. Retrieved 2026-12-18, from https://pigweed.dev/pw_rpc/setup.html
