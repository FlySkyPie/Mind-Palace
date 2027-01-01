# PLDM（Platform Level Data Model）平台層級資料模型研究報告

## 摘要

PLDM（Platform Level Data Model，平台層級資料模型）是由 DMTF（Distributed Management Task Force）旗下 PMCI（Platform Management Communications Infrastructure）工作群組制定的一套平台管理標準[^pmci]。它定義了一套與傳輸層無關的資料模型與命令／回應訊息格式，讓系統內部的管理控制器（如 BMC）與受管裝置（如主機 BIOS、CPLD、加速器、記憶體模組）之間，能在作業系統尚未啟動或無法運作的情況下，進行監控、控制、韌體更新、BIOS 設定與庫存資料存取[^pmci]。PLDM 通常架構在 MCTP（Management Component Transport Protocol）之上傳輸[^pldm-mctp]，是現代伺服器 BMC 韌體（特別是 OpenBMC）的核心元件之一[^openbmc-pldm]。

本報告說明 PLDM 的定位、架構、訊息類型、規範家族、傳輸綁定、實際應用（OpenBMC 與 Linux 核心），並整理其與 IPMI、Redfish 的關係及資料來源的批判性反思。

---

## 一、PLDM 的定義與定位

DMTF 的 PMCI 工作群組開發三項核心技術：NC-SI（Network Controller Sideband Interface）、MCTP 與 PLDM，目的是提供「一套完整、通用的架構，以改善管理子系統元件之間的溝通」，並在作業系統狀態之外（開機中、載入作業系統前、或作業系統無法運作時）仍可監控與控制系統[^pmci]。

PLDM 本身是這套架構中的**資料模型與訊息層**：它定義了「管理控制器與受管裝置之間交換平台管理資訊的基礎協定與資料模型」[^pldm-base]。其核心特徵包括：

- **與傳輸層無關（transport-independent）**：PLDM 訊息透過 MCTP 傳送，而 MCTP 可綁定到 PCIe VDM、SMBus/I2C、USB、I3C 等多種實體傳輸[^pmci-mctp]。
- **可擴充的模組化規範家族**：基礎訊息、平台監控、韌體更新、BIOS 設定、FRU 資料、檔案傳輸等各自有獨立規範[^pmci]。
- **請求者／回應者（Requester／Responder）角色模型**：由一端發起命令，另一端回應[^openbmc-pldm-flow]。

> 值得注意的是，截至查證時間，英文維基百科**沒有**名為「Platform Level Data Model」的獨立條目；PLDM 僅出現在 DMTF 條目的標準列表中[^wikipedia-dmtf]。因此本報告的一手依據以 DMTF 官方規範與 OpenBMC 文件為主。

---

## 二、架構分層

PLDM 位於管理應用與傳輸層之間，整體堆疊如下：

```mermaid
flowchart TB
    A["管理應用（Management Applications）<br/>BMC 服務、pldmd、工具"]
    B["PLDM<br/>資料模型與訊息格式"]
    C["MCTP<br/>傳輸協定（DSP0236）"]
    D1["PCIe VDM（DSP0238）"]
    D2["SMBus/I2C（DSP0237）"]
    D3["USB（DSP0283）"]
    D4["I3C（DSP0233）"]
    A --> B --> C
    C --> D1
    C --> D2
    C --> D3
    C --> D4
```

MCTP 的實體傳輸綁定規範包含：PCIe VDM（DSP0238）、SMBus/I2C（DSP0237）、USB（DSP0283）、I3C（DSP0233）、PCIe-MI（DSP0291）、PCC（DSP0292）、MMBI（DSP0284）等[^pmci-mctp]。PLDM 與 MCTP 之間的綁定則由 DSP0241 定義[^pldm-mctp]。

---

## 三、訊息結構與 PLDM 類型

PLDM 訊息由固定標頭（版本、類型、命令、實例 ID 等欄位）加上各類型專屬的酬載組成[^pldm-base]。每種「PLDM 類型（PLDM Type）」代表一類命令集，並對應到個別的規範文件。PMCI 工作群組頁面列出的現行 PLDM 規範如下[^pmci-specs]：

| 類型 | PLDM Type Code | 規範 | 最新版本 | 日期 |
|------|----------------|------|----------|------|
| Base（基礎） | 0x00 | DSP0240 PLDM Base Specification | 1.2.1 | 2026-09-14 |
| Platform Monitoring and Control | 0x02 | DSP0248 | 1.4.0 | 2026-10-12 |
| BIOS Control and Configuration | 0x03 | DSP0247 | 1.0.0 | 2009-04-23 |
| FRU Data | 0x04 | DSP0257 | 2.0.0 | 2025-05-19 |
| Firmware Update | 0x05 | DSP0267 | 1.3.0 | 2023-12-13 |
| Redfish Device Enablement | 0x07 | DSP0218 | 1.2.0 | 2024-08-05 |
| File Transfer | 0x0E | DSP0242 | 1.0.1 | 2026-02-20 |

輔助規範還包括：

- **DSP0245 PLDM IDs and Codes**（1.4.0，2024-05-22）：集中登錄類型代碼、命令碼與廠商 ID[^pmci-specs]。
- **DSP0249 PLDM State Set**（1.4.0，2025-10-22）：標準化狀態列舉（如啟用／停用、健康狀態）[^pmci-specs]。
- **DSP0251 PLDM Platform Descriptor Record（PDR）**（1.0.0，2026-10-12）：描述平台能力、感測器與組態，供執行期探索[^pmci-specs]。
- **DSP0246 PLDM for SMBIOS Transfer**（1.0.1，2009-12-11）[^pmci-specs]。

> 資料修正說明：PLDM 的 FRU 規範是 **DSP0257**，而非 DSP0255；DSP0255 實際上是「CDM Implementation Requirements」[^dsp0257]。此外，SMBus/I2C 的傳輸綁定屬於 MCTP 的 DSP0237，不是 DSP0241；DSP0241 才是 PLDM 對 MCTP 的綁定規範[^pldm-mctp]。

---

## 四、主要 PLDM 類型的功能

### 4.1 Base（DSP0240）

定義 PLDM 的基礎協定、訊息標頭與通用命令（例如版本查詢、TID 取得、廠商名稱查詢等）[^pldm-base]。所有其他 PLDM 類型都建立在這個基礎之上。

### 4.2 Platform Monitoring and Control（DSP0248）

定義感測器監控（溫度、電壓、風扇轉速、功率等）與平台資源控制（電源狀態、LED 等）的命令與資料模型[^pmci-specs]。OpenBMC 的 `pldmd` 以 PDR 實作此類型[^openbmc-pldm-flow]。

### 4.3 Firmware Update（DSP0267）

定義韌體更新的狀態與資料結構，涵蓋查詢裝置資訊、傳輸韌體映像、驗證與啟用等流程[^pmci-specs]。Linux 核心的 `pldmfw` 函式庫即依據此規範實作，其更新流程為：解析檔案 → 掃描裝置記錄 → 傳送套件資料 → 傳送元件資料 → 燒錄元件映像 → 完成更新[^kernel-pldmfw]。

### 4.4 BIOS Control and Configuration（DSP0247）

定義 BIOS 屬性的列舉、讀取與設定，讓 BMC 能從遠端管理 BIOS 組態[^pmci-specs]。

### 4.5 FRU Data（DSP0257）

定義現場可替換單元（Field Replaceable Unit）庫存資料（料號、序號、製造商等）的存取命令與資料模型[^pmci-specs]。

### 4.6 Redfish Device Enablement（DSP0218）

作為 PLDM 與 Redfish 之間的橋樑，讓 Redfish 能探索並管理以 PLDM 為「機箱內」協定的裝置[^pmci-specs]。

### 4.7 其他與開發中規範

PLDM 家族也包含 NIC 建模（DSP2054）、加速器建模（DSP2061）、CXL 記憶體建模（DSP2067）等白皮書[^pmci-specs]。開發中的項目包括 PLDM for SoC Modeling（DSP2070，目標 2027 Q1）、PLDM Bulk Telemetry Modeling（DSP2091）、PLDM Crash Dump Modeling（DSP2092）、PLDM Watchdog Timer Modeling（DSP2093）與 PLDM RAS API Modeling（DSP2094）[^pmci-specs]。

---

## 五、PLDM 與 MCTP

PLDM 訊息通常搭載於 MCTP 之上。DSP0241《PLDM Over MCTP Binding Specification》（1.0.0，2009-04-23）定義了 PLDM 訊息如何封裝於 MCTP 封包中[^pldm-mctp]。MCTP 本身由 DSP0236 定義，負責在各種實體傳輸上提供統一的端點定址與封包傳遞[^kernel-mctp]。

在 Linux 核心中，`net/mctp/` 提供 MCTP 協定支援，並以 `AF_MCTP` 通訊端介面供使用者空間使用；核心文件範例即展示 `MCTP_TYPE_PLDM` 訊息類型[^kernel-mctp]。

---

## 六、實際應用

### 6.1 OpenBMC

OpenBMC 是現代伺服器 BMC 的主要開源韌體發行版，PLDM 為其關鍵元件[^openbmc-pldm]。OpenBMC 提供：

- **`pldmd`（PLDM 常駐程式）**：負責接收來自底層 MCTP 傳輸的 PLDM 請求，或代替本機請求端應用程式向遠端 PLDM 裝置發送請求[^openbmc-pldm-flow]。
- **`pldmtool`**：命令列工具。
- **`libpldm`**：輕量 C 函式庫，提供各 PLDM 命令的編碼／解碼 API，例如 `encode_foo_req()`／`decode_foo_resp()` 供請求端使用，`decode_foo_req()`／`encode_foo_resp()` 供回應端使用[^libpldm]。

`pldmd` 支援的 PLDM 類型包括 base、FRU、Firmware update、Platform Monitoring and Control 與 BIOS Control and Configuration[^openbmc-pldm]。

### 6.2 GitHub 專案活躍度

依技能規範記錄 GitHub 星數以供參考：

| 專案 | 星數 | Fork 數 | 授權 | 備註 |
|------|------|---------|------|------|
| openbmc/pldm | 66 | 68 | Apache 2.0 | 無版本標籤，持續在主分支開發[^openbmc-pldm] |
| openbmc/libpldm | 16 | 36 | Apache 2.0 | 最新版本 v0.19.0（2026-12-19）[^libpldm] |

兩個專案的星數偏低（< 100），但 PLDM 屬於高度專業的伺服器管理領域，實際採用者以伺服器廠商與 BMC 韌體團隊為主，且 `pldm` 與 `libpldm` 是 DMTF 規範的官方開源參考實作之一，仍具高度參考價值。

### 6.3 Linux 核心

Linux 核心包含：

- **MCTP 支援**：`net/mctp/` 提供 MCTP 協定與 socket 介面[^kernel-mctp]。
- **PLDM Firmware Flash Update Library（`pldmfw`）**：實作 PLDM 韌體檔案格式的解析與更新流程，供裝置驅動程式使用[^kernel-pldmfw]。核心文件說明 PLDM 韌體檔案的結構：套件標頭、裝置記錄、元件資訊、標頭 CRC 與元件映像[^kernel-pldmf-file]。

---

## 七、與 IPMI、Redfish 的關係

```mermaid
flowchart LR
    subgraph outside["機箱外（遠端管理）"]
        R["Redfish API<br/>RESTful 遠端管理"]
    end
    subgraph inside["機箱內（平台內部管理）"]
        B["BMC"]
        P["PLDM<br/>資料模型"]
        M["MCTP<br/>傳輸"]
        D["受管裝置<br/>BIOS / CPLD / 感測器 / 加速器"]
    end
    R -.->|"管理介面"| B
    B --> P --> M --> D
    D --> M --> P --> B
    R -.->|"DSP0218 Redfish Device Enablement"| P
```

- **PMCI 與 Redfish**：DMTF 指出 PMCI 工作群組制定的是「平台內部（intra-platform）」管理標準，與 Redfish API 等標準互補[^pmci]。PLDM for Redfish Device Enablement（DSP0218）則讓 Redfish 得以管理使用 PLDM 的裝置[^pmci-specs]。
- **PMCI 與 IPMI**：PMCI 頁面本身未直接提及 IPMI；本報告查證到的資料亦未提供 DMTF 官方對兩者取代關係的明確聲明，因此僅能說 PLDM／MCTP 是較新世代的機箱內管理架構，與既有 IPMI 屬於不同的標準體系。此點屬推論性描述，尚待查閱 PMCI Architecture White Paper（DSP2015）原文進一步確認[^pmci-dsp2015]。

---

## 八、批判性反思

1. **來源權威性**：本報告主要事實均取自 DMTF 官方規範頁面與 OpenBMC、Linux 核心的官方文件，權威性高。然而部分規範的「最新版本與日期」取自 DMTF 頁面彙整資訊，實際使用前仍應以各 DSP 文件本體為準。
2. **時效性**：PLDM 規範持續演進，多項規範於 2026 年更新（如 DSP0240 1.2.1、DSP0248 1.4.0、DSP0251 1.0.0）[^pmci-specs]，讀者須注意版本差異。
3. **涵蓋範圍限制**：本報告未能取得 DSP0240 規範 PDF 正文（抓取時編碼錯誤），因此訊息標頭欄位與 TID 細節僅以二手描述呈現，未逐欄位驗證[^pldm-base]。此外，PLDM 標準的歷史沿革（2009 年首版規範至今的演變）亦缺乏一手文獻佐證。
4. **廠商中立性**：OpenBMC 相關資料來自開源專案文件，可能偏重 OpenBMC 生態；其他 BMC 廠商（如 AMI、Phoenix）的 PLDM 實作未納入本報告。
5. **低星數專案考量**：`pldm` 與 `libpldm` 星數雖低，但屬專業領域的參考實作，已在報告中附上脈絡說明。

---

## 參考文獻

[^pmci]: DMTF. (n.d.). *PMCI (Platform Management Communications Infrastructure)*. Retrieved 2027-01-01, from https://www.dmtf.org/standards/pmci
[^pldm-base]: DMTF. (2026-09-14). *PLDM Base Specification* (Version 1.2.1, DSP0240). https://www.dmtf.org/sites/default/files/standards/documents/DSP0240_1.2.1.pdf
[^pldm-mctp]: DMTF. (2009-04-23). *PLDM Over MCTP Binding Specification* (Version 1.0.0, DSP0241). https://www.dmtf.org/sites/default/files/standards/documents/DSP0241_1.0.0.pdf
[^pmci-mctp]: DMTF. (2026-09-07). *MCTP Base Specification* (Version 1.4.0, DSP0236). https://www.dmtf.org/dsp/DSP0236
[^pmci-specs]: DMTF. (n.d.). *PMCI (Platform Management Communications Infrastructure)* [Specifications list]. Retrieved 2027-01-01, from https://www.dmtf.org/standards/pmci
[^dsp0257]: DMTF. (2025-05-19). *PLDM for FRU Data Specification* (Version 2.0.0, DSP0257). https://www.dmtf.org/sites/default/files/standards/documents/DSP0257_2.0.0.pdf
[^openbmc-pldm]: OpenBMC. (n.d.). *pldm: PLDM (Platform Level Data Model)* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/openbmc/pldm
[^openbmc-pldm-flow]: OpenBMC. (n.d.). *PLDM code flows* [Computer software documentation]. GitHub. Retrieved 2027-01-01, from https://raw.githubusercontent.com/openbmc/pldm/master/docs/code_flows.md
[^libpldm]: OpenBMC. (2026-12-19). *libpldm* (Version 0.19.0) [Computer software]. GitHub. https://github.com/openbmc/libpldm
[^kernel-mctp]: The Linux Kernel documentation. (n.d.). *Management Component Transport Protocol (MCTP)*. Retrieved 2027-01-01, from https://docs.kernel.org/networking/mctp.html
[^kernel-pldmfw]: The Linux Kernel documentation. (n.d.). *PLDM Firmware Flash Update Library*. Retrieved 2027-01-01, from https://docs.kernel.org/driver-api/pldmfw/index.html
[^kernel-pldmf-file]: The Linux Kernel documentation. (n.d.). *PLDM Firmware file format overview*. Retrieved 2027-01-01, from https://docs.kernel.org/driver-api/pldmfw/file-format.html
[^wikipedia-dmtf]: Distributed Management Task Force. (n.d.). In *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Distributed_Management_Task_Force
[^pmci-dsp2015]: DMTF. (2025-06-06). *PMCI Architecture White Paper* (Version 2.3.0, DSP2015). https://www.dmtf.org/sites/default/files/standards/documents/DSP2015_2.3.0.pdf
