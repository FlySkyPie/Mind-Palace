# USB 節點能否提供 VID:PID 之外的資訊？——論 USB 的靜態描述元與即時遙測能力

## 摘要

USB 裝置在連上主機時會經過「列舉」(enumeration) 流程，主機透過一連串控制傳輸 (control transfer) 向裝置索取**描述元 (descriptor)**，藉此得知裝置身分，例如廠商識別碼與產品識別碼 (`idVendor`/`idProduct`，即俗稱的 VID:PID)、裝置版本號 (`bcdDevice`)、裝置類別碼 (class code) 以及字串描述元中的製造商、產品與序號[^msdesc]。

然而，描述元本質上是裝置在出廠時燒錄於韌體中的**靜態能力宣告 (capability declaration)**，用來回答「這是什麼裝置、它會做什麼」，而非「它現在正在做什麼」[^nut]。因此，一個節點的「即時溫度」這類隨時間變動的遙測 (telemetry) 資料，**不能**直接塞進標準描述元欄位中回報給主機[^amy]。

不過這並不代表 USB 無法傳遞溫度等遙測。答案是：**描述元本身只提供靜態後設資料，但 USB 在此之上還定義了多種機制可以承載即時遙測**，包括 HID 感測器用法頁 (Sensors Page)、HID 電源裝置用法頁、USB Power Delivery (USB-PD) 的訊息與廠商自訂訊息 (VDM)、Diagnostic 類別、Vendor Specific 類別、CDC 序列埠，以及 USB 3.0 除錯能力 (DbC) 等。本報告將逐一說明這些機制的原理、可傳遞的資料種類，以及溫度遙測的實務實作方式。

---

## 一、背景：USB 的資訊傳遞分成兩個層次

要回答「USB 能否提供更多資訊」，必須先釐清 USB 協定在資訊傳遞上其實分成兩個截然不同的層次，如圖 1 所示。

```mermaid
flowchart TB
    subgraph L1["第一層：靜態能力宣告 (列舉時讀取一次)"]
        A1["裝置描述元<br/>VID:PID / bcdDevice / class"]
        A2["字串描述元<br/>製造商 / 產品 / 序號"]
        A3["BOS 描述元<br/>平台 / PD / 電池 / 韌體狀態等能力"]
        A4["HID 報告描述元<br/>自我描述資料格式藍圖"]
    end
    subgraph L2["第二層：即時資料交換 (運行期間持續)"]
        B1["類別專屬請求"]
        B2["中斷 / 批次 / 等時端點"]
        B3["HID 輸入報告 (Input Report)"]
        B4["USB-PD 訊息 / VDM"]
    end
    L1 -->|"描述元定義了資料的意義與格式"| L2
    L2 -->|"承載實際的感測值、狀態、遙測"| C["主機端應用程式"]
```

圖 1：USB 的兩層資訊模型——靜態描述元定義「格式與能力」，即時端點傳輸「當下的值」。

### 1.1 第一層：描述元是靜態能力宣告

USB 描述元具有階層式結構，在裝置首次連接或開機時由主機透過 `Get_Descriptor` 標準請求讀取一次，之後由作業系統快取 (cache)[^xochitl]。主要描述元包括[^nut][^msdesc]：

| 描述元 | 型別碼 | 提供的能力資訊 |
|---|---|---|
| 裝置描述元 (Device) | 0x01 | `bcdUSB`、`bDeviceClass`/`SubClass`/`Protocol`、`bMaxPacketSize0`、`idVendor`、`idProduct`、`bcdDevice`、三個字串索引、`bNumConfigurations` |
| 設定描述元 (Configuration) | 0x02 | `wTotalLength`、`bNumInterfaces`、`bmAttributes` (自供電/遠端喚醒)、`bMaxPower` |
| 介面描述元 (Interface) | 0x04 | `bInterfaceClass`/`SubClass`/`Protocol`、`bNumEndpoints`、替代設定 |
| 端點描述元 (Endpoint) | 0x05 | 端點位址、傳輸型別 (控制/等時/批次/中斷)、`wMaxPacketSize`、`bInterval` |
| 字串描述元 (String) | 0x03 | Unicode 人類可讀文字 (語言清單、製造商、產品、序號) |
| BOS 描述元 (Binary Device Object Store) | 根描述元 | 一組「裝置能力描述元」，見第 2.1 節 |

這裡有兩個關鍵限制：

1. **描述元是靜態的、不會隨執行期狀態改變。** 以設定描述元的 `bMaxPower` 為例，它宣告的是裝置「最多可能」抽取的電流 (以 2 mA 為單位)，而**不是**它「當下正在」抽取多少[^nut]。若主機要知道裝置現在實際消耗多少功率，必須透過其他即時觀測手段 (如協定分析儀、ETW 事件追蹤、LTSSM 狀態機觀察) 取得[^amy]。
2. **描述元欄位格式固定、語意受限。** 每個描述元欄位都有 USB-IF 明確定義的位置與意義，廠商無法自由地在其中安插「當前溫度」這種自訂欄位。

### 1.2 第二層：端點與類別協定才是即時資料的載具

真正承載即時資料的，是端點 (endpoint) 上的傳輸，以及各裝置類別 (class) 定義的資料格式。可以用一個比喻理解：**描述元是「資料表結構定義 (schema)」，類別協定的報告 (report) 才是「資料列 (rows)」**[^xochitl]。HID 鍵盤的報告描述元告訴主機「第 1 個位元組是修飾鍵、其後是鍵碼」，而實際的按鍵狀態則透過中斷端點的輸入報告持續傳送[^xochitl]。

---

## 二、超越 VID:PID：描述元本身還能提供的靜態資訊

在討論「即時遙測」之前，先回答一個較狹義的問題：**除了 VID:PID，描述元本身能不能提供更多資訊？** 答案是可以，主要透過 BOS 描述元與字串描述元。

### 2.1 BOS 描述元 (Binary Device Object Store)

當裝置描述元的 `bcdUSB` 大於 0x0200 時，主機可向裝置索取 BOS 描述元。BOS 是一個「根描述元」，內含一組**裝置能力描述元 (Device Capability Descriptor)**，每個能力描述元以 `bDevCapabilityType` 標示型別[^bos]。USB-IF 註冊的能力型別包括[^bos]：

| 型別碼 | 能力名稱 | 可提供之資訊 |
|---|---|---|
| 0x01 | Wireless USB | 無線 USB 裝置層能力 |
| 0x02 | USB 2.0 Extension | 支援的協定擴充 (如 LPM) |
| 0x03 | SuperSpeed USB | 超高速裝置層能力 |
| 0x04 | Instance unique ID | 跨作業模式的唯一識別 |
| 0x05 | Platform / OS-specific | 平台 (作業系統) 專屬能力 |
| 0x06 | PD Capabilities | 電源傳遞能力 |
| 0x07 | Battery Information | 電池資訊 |
| 0x08 / 0x09 | Consumer / Provider characteristics of a port | 連接埠特性 |
| 0x0A | SuperSpeed Plus USB | 更高速裝置層能力 |
| 0x0B | Precision Time Measurement (PTM) | 精確時間量測能力 |
| 0x0D / 0x0F | Billboard / Billboard Ex | 告示板 (供使用者理解 Alt Mode 提示) |
| 0x0E | Authentication Capability | 認證能力 |
| 0x10 | Configuration Summary | 設定摘要 |
| 0x11 | Firmware Status | 韌體狀態 |
| 0x13 | USB 3 Gen T Capability (USB4) | USB4 能力 |

由此可見，BOS 讓裝置能宣告遠比 VID:PID 豐富的**靜態**後設資訊，例如「我支援哪些電源傳遞能力」「我有電池」「我的韌體狀態」或「我支援精確時間量測」。每個能力描述元都有共通表頭，並以 `bDevCapabilityType` 區分型別。其中 Configuration Summary (0x10) 與 Firmware Status (0x11) 屬於較新、可攜帶較結構化靜態資訊的能力型別。但同樣地，這些仍是能力宣告，而非即時的溫度讀值。

其中 **Platform/OS-specific 能力 (0x05)** 值得注意：它允許裝置向特定作業系統回報專屬的登錄機碼與描述元，這是一種可承載較結構化靜態中繼資料 (metadata) 的擴充點[^bos]。

### 2.2 字串描述元：任意 Unicode 文字

字串描述元 (型別 0x03) 可攜帶任意 Unicode 文字，且支援多語言 (透過語言 ID 陣列)。裝置描述元的 `iManufacturer`、`iProduct`、`iSerialNumber` 三個索引指回對應字串描述元，介面與設定描述元也可各自帶有字串索引[^nut]。這讓裝置能提供人類可讀的型號、韌體版本描述等資訊，但同樣是靜態文字，並非動態遙測。

> **批判性反思**：BOS 能力型別清單在不同來源中可能略有差異 (例如某些來源將 0x08/0x09 描述為連接埠消费者/提供者特性)。本報告以 USB-IF 官方 BOS Descriptor Types 頁面為主要依據，並以 Microsoft 與 Microchip 的開發文件交叉佐證[^bos]。部分能力型別 (如 0x13) 屬較新的 USB4 規範，支援度依裝置而異。

---

## 三、即時遙測：USB 如何傳遞溫度等動態資料

既然標準描述元無法直接攜帶即時遙測，USB 生態系提供了下列多種機制。可將它們歸納為圖 2 的分類。

```mermaid
flowchart LR
    Q["需求：讓 USB 節點回報<br/>即時溫度 / 遙測"]
    Q --> S1["標準化感測語意<br/>(HID Sensors / Power Device)"]
    Q --> S2["電源通道遙測<br/>(USB-PD / Type-C)"]
    Q --> S3["通用資料通道<br/>(CDC / HID 自訂報告)"]
    Q --> S4["除錯與管理通道<br/>(Diagnostic / MCTP / DbC)"]
    Q --> S5["廠商自訂通道<br/>(Vendor Specific 0xFF)"]
    Q --> S6["醫療遙測<br/>(Personal Healthcare 0x0F)"]
```

圖 2：USB 傳遞即時遙測的六大途徑分類。

### 3.1 途徑一：HID 感測器用法頁 (Sensors Page 0x20)

USB HID (Human Interface Device) 類別雖名為「人機介面」，但其規範從設計之初即以「可擴充、自我描述、讓通用軟體應用程式可解析」為目標[^hid]。HID 用法表 (HID Usage Tables) 以「用法頁 (Usage Page)」分組，其中 **Sensors Page (0x20)** 定義了完整的感測器分類，與環境感測直接相關的用法包括[^hid][^kernhid]：

| 用法 ID | 名稱 |
|---|---|
| 0x30 | Environmental (環境) 群組 |
| 0x31 | Environmental: Atmospheric Pressure (大氣壓力) |
| 0x32 | Environmental: Humidity (濕度) |
| **0x33** | **Environmental: Temperature (溫度)** |
| 0x37 | Environmental: Heat Index (熱指數) |
| 0x38 | Environmental: Surface Temperature (表面溫度) |
| 0x433 | 資料欄位：相對濕度 |
| **0x434** | **資料欄位：溫度** |
| 0x943 | 單位：攝氏度 |
| 0x942 | 單位：克耳文 |
| 0x958 | 單位：百分比 |

這意味著**任何 USB 溫度感測器都可以用 HID 標準自我描述為一個溫度裝置**：在報告描述元中宣告用法頁 0x20、集合用法 0x33，並以資料欄位用法 0x434 回報數值，單位為攝氏度 (0x943)[^hid]。規範中亦定義了標準的感測器屬性，例如最小回報間隔 (0x304)、回報間隔 (0x30E)、精度 (0x312)、解析度 (0x313)、最大值/最小值 (0x314/0x315)、取樣率 (0x317) 與感測器狀態 (0x303)[^hid]。

其最大優勢在於**免安裝專屬驅動**：作業系統既有的 HID 驅動會解析報告描述元，並將資料導向感測器框架。以 Linux 核心為例，`hid-sensor-hub` 框架會解析報告描述元、辨識所有感測器，並為每個用法註冊對應的多功能裝置 (如溫度感測器 `HID-SENSOR-200033`)[^kernhid]。

> USB-IF 在感測器用法規範中指出，標準化 HID 感測器用法「可讓 (但非強制) 感測器硬體廠商在 USB 邊界上提供一致的隨插即用介面，從而使部分作業系統能納入可跨廠商重複使用的通用驅動程式」[^hid]。

### 3.2 途徑二：HID 電源裝置用法頁 (Power Device Page 0x84)

USB-IF 的 HID 電源裝置用法表 (HID Power Device Usage Tables) 保留了 0x84–0x87 用法頁供電源裝置使用，主要針對不斷電系統 (UPS) 與電源模組 (電池系統、電源轉換器、插座系統等)[^pdc]。與遙測相關的用法包括[^pdc]：

| 用法 ID | 名稱 |
|---|---|
| 0x30 | Voltage (電壓) |
| 0x31 | Current (電流) |
| 0x32 | Frequency (頻率) |
| 0x33 | Apparent Power (視在功率) |
| 0x34 | Active Power (實功率) |
| 0x35 | Percent Load (負載百分比) |
| **0x36** | **Temperature (溫度)** |
| 0x37 | Humidity (濕度) |
| 0x38 | BadCount (錯誤計數) |
| 0x60–0x73 | 狀態旗標 (含 OverTemperature 過溫、Overload 過載等) |

因此，一台 HID 電源裝置 (如 UPS) 可直接透過其 HID 報告描述元回報**溫度 (0x36)、電壓、電流、頻率、功率、濕度**以及過載、過溫等狀態旗標[^pdc]。這是「用標準且免驅動的方式回報電源節點溫度」的典型範例。

### 3.3 途徑三：USB Power Delivery 與 Type-C 的電源通道遙測

USB Power Delivery (USB-PD) 是運行於 Type-C 連接線配置通道 (Configuration Channel, CC) 上的通訊協定，可協商由 5 V 至高達 48 V 的電源契約，並支援可程式電源 (PPS) 等精細電壓調整[^renesas]。

**電壓、電流、溫度都是 PD 規範內的遙測項目：**

- PD 控制器晶片可回報要求與供應的電壓、正在抽取的電流、溫度讀值、電池/充電狀態、告警與故障狀態，以及作用中電源契約的變更。這些資訊可透過內部暫存器 (經 I2C/SMBus 存取) 及 PD 訊息讀取[^laptopjudge]。
- USB-PD 規範強制要求**過壓保護 (OVP)、過流保護 (OCP) 與過溫保護 (OTP)**，並提供偵測這三項參數異常並在損害或起火前停止或調整運作的能力[^renesas]。

**廠商自訂訊息 (Vendor Defined Message, VDM)：**

VDM 是 USB-PD 的核心擴充機制，分為兩類[^vdm]：

- **結構化 VDM (Structured VDM, VDM_Type = 1)**：由 USB-IF 或標準組織 (如 VESA) 定義。其表頭包含 16 位廠商識別碼 (VID)、指令 (Command)、指令型別 (Initiator/Resp_ACK/Resp_NAK/Resp_BUSY) 與版本，並可攜帶廠商資料物件 (VDO) 酬載[^lecroy]。
- **非結構化 VDM (Unstructured VDM, VDM_Type = 0)**：完全由廠商自訂的專有酬載，表頭含 15 位非結構化資料欄位，語意由廠商決定，常需簽署保密協定[^vdm]。

實務上，非結構化 VDM 被用於韌體更新 (如 Apple DFU)、超過 100 W 的延伸電源 (Dell 130 W、Lenovo 135 W)、以及診斷與遙測 (將裝置切換至診斷模式、要求日誌、啟用自我測試等)[^vdm]。

**Type-C 連接線自身能否回報溫度？** 這需要小心區分幾個層次。支援 USB 3.1 Gen 2 以上或 3 A/5 A 電源傳輸的 Type-C 線纜必須內含 **eMarker** 晶片，透過 CC 通道回應 **Discover Identity** 指令 (一種結構化 VDM)，回報廠商識別碼 (VID)、產品碼 (PID)、最大電流額定 (3 A / 5 A)、支援的最高資料速率、線纜型別 (被動銅線/主動/光纖)、線長與連接器性別等資訊[^wikiusbc][^alejandra]。然而，**Discover Identity 的標準欄位並不包含線纜溫度**[^alejandra]。

USB-IF 另發布《USB Active Cable Thermal Compliance Test Specification》，針對**主動式線纜**定義熱合規測試方法與溫升上限，但這是驗證用規範，並未要求線纜在執行期即時回報溫度；被動式銅線則沒有標準化的溫度感測要求[^alejandra]。USB-PD 規範中與溫度相關的條款 (如依裝置溫度限制供電) 亦屬**裝置端 (電源/受電端) 的熱管理**，而非線纜/連接器的溫度感測[^alejandra]。

> **批判性反思**：部分二手來源 (如維基百科) 曾暗示延伸電源範圍 (EPR) 線纜「必須具備溫度監控能力」[^joakim]，但依 USB-IF 官方文件，標準並未把「線纜即時回報自身溫度」列為 eMarker 資料欄位或強制功能[^alejandra]。較嚴謹的結論是：**目前 USB 標準中並沒有「線纜即時回報自身溫度」的通用機制**；若廠商要實現此功能，須自行以 VDM 等方式擴充。

**需注意的限制**：一般作業系統的 USB 堆疊並不對應用程式暴露原始 PD 封包；要傳送或觀察任意 PD 訊息，通常需要專用硬體，例如具 CC 線路存取能力的分析儀 (如 Total Phase USB PD Analyzer 透過 INA231 ADC 量測 Vbus 電壓與電流，或 Acroname USBHub3c)[^totalphase][^vdm]。

補充一點：在 USB-PD 之外，較早期的 **USB Battery Charging (BC 1.2)** 規範定義了標準下行埠 (SDP)、充電下行埠 (CDP)、專用充電埠 (DCP) 三種埠型與其供電上限 (CDP/DCP 可達 1.5 A)，並以 D+/D- 電壓準位偵測埠型。它本身不是遙測協定，但說明「供電能力」也是透過描述元之外、由硬體層偵測得知的資訊[^bc12]。

另外，**USB Authentication Specification (俗稱 C-AUTH, Rev 1.0)** 定義了以 X.509 憑證、P-256 橢圓曲線密碼學為基礎的相互認證框架，讓主機可驗證充電器/裝置/線纜是否通過 USB-IF 合規測試；對應的裝置能力即為 BOS 中的 Authentication Capability (0x0E)。這是「描述元之外、可承載密碼學後設資訊」的另一例證，但同樣屬靜態/一次性交換，而非持續遙測[^alejandra]。

### 3.4 途徑四：Diagnostic 類別 (0xDC) 與 MCTP over USB (0x14)

USB-IF 定義的基底類別中，有兩個特別與遙測/管理資料相關[^classes]：

- **Diagnostic Device (0xDC)**：可同時用於裝置與介面描述元。USB-IF 明確將其描述為用於除錯與追蹤：「追蹤 (Trace) 是一種除錯形式，使處理器或系統活動得以即時對外呈現，或儲存後再取回，供應用程式開發者、應用程式或專門觀察系統活動的外部設備檢視」；並定義 Dfx (Design for Debug/Test)、DvC (Device Capability) 等子類別與 GDB 遠端除錯等協定[^classes]。這是 USB-IF 官方為「串流自訂除錯/監控資料」所提供的正規類別。
- **MCTP over USB Protocol Endpoint (0x14)**：對應 DMTF 的 MCTP (Management Component Transport Protocol)，用於資料中心環境的管理/控制資料傳輸[^classes]。

此外，**USB 3.0 除錯能力 (Debug Capability, DbC)** 是 xHCI 主控器的一項功能 (規範第 7.6 節)，可在目標 (被除錯系統) 與除錯主機之間提供等效於極高效能全雙工序列連結的通道。DbC 裝置對主機而言是一個標準 USB 裝置，會經過完整列舉，之後即可透過序列介面 (`/dev/ttyDBC0`、`/dev/ttyUSB`) 串流早期開機日誌或核心除錯訊息[^dbc]。傳統 DbC 使用特殊 A-A 線纜，僅走 SuperSpeed 資料對，且不連接 VBUS 與舊式 D+/D-，讓除錯主機的 xHCI 直接與目標的 xHCI 通訊，可用於串流追蹤/遙測資料、崩潰分析與開機期除錯，完全不需目標端作業系統或驅動[^joakim]。

Type-C 時代，此能力演化為 **Debug Accessory Mode (DAM)**：當測試系統透過 CC 腳位訊號要求目標進入除錯模式後，連接器的 14 個訊號腳位會被釋出，用於直接暴露 JTAG 等除錯訊號，數位電路則與連接器斷開；此設計讓嵌入式裝置無須開殼即可存取測試存取埠 (TAP)[^joakim]。

### 3.5 途徑五：通用資料通道——CDC 序列埠與自訂 HID 報告

若只是要傳遞任意遙測資料且不想實作專用驅動，最實用的兩個選擇是[^classes]：

- **CDC (Communications Device Class, 0x02) + CDC Data (0x0A)**：呈現為虛擬序列埠 (COM/ttyACM)，作業系統內建驅動即可建立位元組串流，非常適合序列遙測。
- **HID (0x03) 自訂報告**：以中斷端點的輸入報告承載任意資料，免驅動、可輪詢。

兩者都可承載任意格式的遙測字串或二進位資料。以溫度感測器為例，一個 MCU 可作為橋接器，週期性讀取 I2C/SMBus 溫度暫存器，再包裝成 CDC 序列資料或 HID 輸入報告送給主機[^xochitl]。

### 3.6 途徑六：廠商自訂類別 (Vendor Specific, 0xFF) 與醫療遙測 (0x0F)

- **Vendor Specific (0xFF)**：USB-IF 定義為「供廠商自由使用」的類別，子類別與協定值皆由廠商自訂，可承載任意資料 (含任意形式的遙測)，但需自備主機端驅動程式[^classes]。這是彈性最大、也是最常見於自訂遙測裝置的選擇。
- **Personal Healthcare (0x0F)**：對應《Personal Healthcare Device Class Specification》，資料格式遵循 ISO/IEEE 11073 醫療裝置通訊標準。它**僅能承載結構化的健康遙測** (如體溫、血壓、血氧)，而非任意資料；且依 USB-IF 規定應僅用於介面描述元[^classes]。

---

## 四、實務焦點：一個 USB 節點的「溫度」如何傳到主機

回到使用者問題的核心——「該節點的溫度」這類遙測。總結可用下列幾種實務路徑：

```mermaid
flowchart TB
    T["節點上的溫度感測器<br/>(晶片內部 / 板載 / SMBus 感測器)"]
    T --> M1["HID Sensors Page 0x20<br/>用法 0x33 / 資料欄位 0x434"]
    T --> M2["HID Power Device 0x84<br/>用法 0x36"]
    T --> M3["USB-PD OTP / VDM<br/>(電源鏈路通道)"]
    T --> M4["MCU 橋接 → CDC 序列埠<br/>或自訂 HID 報告"]
    T --> M5["Linux hwmon 框架<br/>→ tempN_input"]
    M1 --> H["作業系統既有驅動<br/>免裝專屬驅動"]
    M2 --> H
    M4 --> H2["應用程式讀取<br/>ttyACM / HID report"]
    M5 --> H3["lm-sensors / sysfs"]
```

圖 3：USB 節點回報溫度的實務路徑。

### 4.1 以 Linux 生態系為例

Linux 核心的 **hwmon 子系統**是標準化的硬體監控框架，透過 sysfs 暴露感測資料。每個溫度通道以 `temp<N>_<item>` 命名，常見屬性包括 `temp<N>_input` (量測值，單位為毫度 C)、`temp<N>_max`、`temp<N>_crit`、`temp<N>_alarm` 等[^hwmon]。

任何裝置 (包含經 USB 連接者) 只要能提供對應核心驅動並呼叫 `hwmon_device_register_with_info()` 註冊，即可讓使用者空間工具 (如 lm-sensors 的 `sensors`) 讀取[^hwmon]。實例包括：

- **PC Sensor TEMPer 系列 USB 溫度棒**：以 USB HID 呈現，已有社群核心模組 (`temper`) 將其溫度值註冊到 hwmon[^hwmon]。
- **AMD PROM21 xHCI 溫度感測器**：透過 xHCI 主控器 PCI MMIO 中的廠商專屬索引/資料暫存器對讀取溫度，並以獨立的 `prom21-hwmon` 驅動註冊到 hwmon，展示了 USB 主控器本身也能回報溫度[^hwmon]。

### 4.2 以 SMBus/I2C 感測器橋接為例

主機板上許多溫度感測器位於 SMBus/I2C 匯流排上[^xochitl]。若要讓它們以 USB 節點形式對外呈現遙測，常見架構為：

1. 一個 MCU (如 FTDI 橋接晶片、Raspberry Pi Pico、ESP32、STM32) 同時扮演 SMBus/I2C 主控器與 USB 裝置；
2. MCU 週期性以 SMBus Read Word 等協定讀取溫度暫存器；
3. 將數值包裝為 HID 輸入報告、CDC 序列資料或自訂類別的批次端點資料送給主機[^xochitl]。

---

## 五、結論與重點整理

針對「USB 除了 VID:PID，能否提供更多資訊，乃至於節點溫度遙測」這個問題，結論如下：

1. **描述元層次是靜態能力宣告。** 描述元在列舉時讀取一次並被作業系統快取，回答的是「這是什麼、能做什麼」，而非「現在狀態如何」；標準描述元欄位格式固定，無法直接塞入即時溫度[^nut][^xochitl]。
2. **描述元本身仍可提供遠多於 VID:PID 的靜態資訊。** 透過 BOS 描述元 (PD 能力、電池資訊、韌體狀態、認證能力、平台專屬能力等) 與字串描述元，裝置可宣告豐富的靜態後設資料[^bos]。
3. **即時溫度遙測必須經由類別協定或端點傳輸，而非描述元。** 可行途徑包括：
   - **HID Sensors Page (0x20)**：標準化環境感測用法，溫度為 0x33、資料欄位 0x434、單位攝氏 0x943，免專屬驅動[^hid][^kernhid]。
   - **HID Power Device Page (0x84)**：電源節點可用用法 0x36 回報溫度，並帶過溫旗標[^pdc]。
   - **USB-PD / Type-C**：電源鏈路上可取得電壓、電流、溫度 (OTP 強制實作)，並可透過結構化/非結構化 VDM 傳遞廠商自訂遙測；但需專用硬體存取 CC 線路[^renesas][^laptopjudge][^vdm][^totalphase]。
   - **Diagnostic (0xDC)、MCTP over USB (0x14)、USB 3.0 DbC**：官方定義的除錯/追蹤/管理通道[^classes][^dbc]。
   - **CDC (0x02/0x0A) 序列埠、自訂 HID 報告、Vendor Specific (0xFF)**：通用資料通道，彈性最大[^classes][^xochitl]。
   - **Personal Healthcare (0x0F)**：結構化健康遙測 (含體溫)，遵循 ISO/IEEE 11073[^classes]。
4. **實務上，回報節點溫度最「正規且免驅動」的做法是 HID 感測器用法；最通用、彈性最大的做法是 CDC 序列埠或 Vendor Specific 類別。** 在 Linux 上還可透過 hwmon 框架把 USB 感測值整合為標準的 `tempN_input` 節點[^hwmon]。

換言之，**USB 不能靠描述元「直接」回報即時溫度，但 USB 協定整體絕對支援節點溫度等遙測**，只是必須選用合適的類別協定與端點機制來承載。

---

## 參考資料

[^msdesc]: Microsoft. (n.d.). Standard USB descriptors. Retrieved 2026-12-13, from https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/standard-usb-descriptors

[^nut]: BeyondLogic. (n.d.). USB in a nutShell — Chapter 5: USB descriptors. Retrieved 2026-12-13, from https://beyondlogic.org/usbnutshell/usb5.shtml

[^amy]: Total Phase. (2020, August). What is enumeration and why are USB descriptors important? Retrieved 2026-12-13, from https://www.totalphase.com/blog/2020/08/what-is-enumeration-why-usb-descriptors-important/

[^xochitl]: Linux Kernel Documentation. (n.d.). USB host-side API (usb.rst) and USB HID gadget driver. Retrieved 2026-12-13, from https://github.com/torvalds/linux/blob/master/Documentation/driver-api/usb/usb.rst

[^bos]: USB Implementers Forum. (n.d.). BOS descriptor types. Retrieved 2026-12-13, from https://www.usb.org/bos-descriptor-types

[^hid]: USB Implementers Forum. (2026, January 27). HID usage tables 1.7. Retrieved 2026-12-13, from https://www.usb.org/document-library/hid-usage-tables-17

[^kernhid]: Linux Kernel Documentation. (n.d.). HID sensors framework. Retrieved 2026-12-13, from https://docs.kernel.org/hid/hid-sensor.html

[^pdc]: USB Implementers Forum. (n.d.). Universal serial bus usage tables for HID power devices (Release 1.1). Retrieved 2026-12-13, from https://www.usb.org/sites/default/files/pdcv11.pdf

[^renesas]: Renesas. (n.d.). USB Power Delivery — Safety implementation (OVP/OCP/OTP) and USB PD technology. Retrieved 2026-12-13, from https://www.renesas.com/en/support/engineer-school/usb-power-delivery-04

[^laptopjudge]: LaptopJudge. (n.d.). What is USB-C Power Delivery telemetry? Retrieved 2026-12-13, from https://laptopjudge.com/what-is-usb-c-power-delivery-telemetry/

[^vdm]: Acroname. (n.d.). Sending vendor defined messages (VDMs) with USBHub3c. Retrieved 2026-12-13, from https://acroname.com/blog/sending-vendor-defined-messages-vdms-usbhub3c

[^lecroy]: Teledyne LeCroy. (n.d.). USB protocol suite manuals — PD VDM decoding manual. Retrieved 2026-12-13, from https://manuals.teledynelecroy.com/usb-protocol-suite-manuals/v10.50/pd-vdm-decoding-manual

[^totalphase]: Total Phase. (n.d.). Voltage and current measurements with USB PD analyzer. Retrieved 2026-12-13, from https://www.totalphase.com/support/articles/218960907-voltage-and-current-measurements-with-usb-pd-analyzer

[^wikiusbc]: Wikipedia. (n.d.). USB-C — eMarker and Debug Accessory Mode. Retrieved 2026-12-13, from https://en.wikipedia.org/wiki/USB-C

[^joakim]: Wikipedia. (n.d.). USB hardware — USB Power Delivery and Extended Power Range (EPR). Retrieved 2026-12-13, from https://en.wikipedia.org/wiki/USB_hardware

[^alejandra]: USB Implementers Forum. (2019, February 11). USB authentication specification rev. 1.0 (ECN and errata through 2019-01-07). Retrieved 2026-12-13, from https://www.usb.org/document-library/usb-authentication-specification-rev-10-ecn-and-errata-through-january-7-2019

[^classes]: USB Implementers Forum. (2023, September 22). Defined class codes. Retrieved 2026-12-13, from https://www.usb.org/defined-class-codes

[^dbc]: Linux Kernel Documentation. (n.d.). USB3 debug port. Retrieved 2026-12-13, from https://docs.kernel.org/driver-api/usb/usb3-debug-port.html

[^hwmon]: Linux Kernel Documentation. (n.d.). Hardware monitoring (hwmon) — Sysfs interface and kernel API. Retrieved 2026-12-13, from https://www.kernel.org/doc/html/latest/hwmon/index.html

[^bc12]: USB Implementers Forum. (2010, December 7). Battery charging specification, revision 1.2. Retrieved 2026-12-13, from https://www.usb.org/document-library/battery-charging-v12-spec-and-adopters-agreement
