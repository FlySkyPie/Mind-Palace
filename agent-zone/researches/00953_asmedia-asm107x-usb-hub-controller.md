# ASMedia ASM107x USB 集線器控制器介紹

## 摘要

ASMedia（祥碩科技）的 **ASM107x** 是一系列 USB 集線器控制器（USB Hub Controller）的總稱，其中最核心、最廣為使用的型號是 **ASM1074**。它是一顆 USB 3.2 Gen1（即舊稱 USB 3.0，5 Gbps）的 **四埠集線器控制器**，將一個上游（Upstream）USB 埠擴展為四個下游（Downstream）USB 埠[^asm1074-page][^asm-5g-list]。此晶片內建 ASMedia 自行設計的 SuperSpeed USB 3.0 與 USB 2.0 PHY，是主機板後方 I/O、筆電、入門級 USB Hub 與工控主機板常用的擴充方案[^asm1074-page]。

需要特別注意的是：**「ASM107x」並非單一產品編號，而是涵蓋 ASM1074 及其衍生步進（stepping）的泛稱**。經過查證，ASMedia 官方「5G Hub」分類下僅列出 **ASM1074** 一個型號，並不存在 ASM1075、ASM1076 或 ASM1074C 等型號[^asm-5g-list]。

---

## 一、產品定位與家族脈絡

ASMedia 的 USB Hub 控制器依速度分為三個世代[^asm-5g-list][^asm-2074][^asm-3074][^asm-3074c]：

```mermaid
graph LR
    A["5G Hub<br/>ASM1074<br/>USB3.2 Gen1 (5Gbps)"] --> B["10G Hub<br/>ASM2074<br/>USB3.2 Gen2x1 (10Gbps)"]
    B --> C["20G Hub<br/>ASM3074 / ASM3074C<br/>USB3.2 Gen2x2 (20Gbps)"]
```

- **ASM1074**：5 Gbps 世代，四埠，成熟且成本最低[^asm1074-page]
- **ASM2074**：10 Gbps 世代，四埠[^asm-2074]
- **ASM3074 / ASM3074C**：20 Gbps 世代，上游內建 Type-C CC 邏輯[^asm-3074][^asm-3074c]

換言之，若把「ASM107x」理解為 5 Gbps 世代的代名詞，它對應的正是 ASM1074 這個唯一型號[^asm-5g-list]。

### ASMedia Hub 控制器家族比較

| 型號 | 類別 | 上游速度 | 下游埠數 | 下游速度 | Type-C CC 邏輯 |
|---|---|---|---|---|---|
| **ASM1074** | 5G Hub | USB3.2 Gen1（5 Gbps） | 4 | USB3.2 Gen1（5 Gbps） | 無 |
| **ASM2074** | 10G Hub | USB3.2 Gen2x1（10 Gbps） | 4 | USB3.2 Gen2x1（10 Gbps） | 未標示 |
| **ASM3074** | 20G Hub | USB3.2 Gen2x2（20 Gbps） | 4 | USB3.2 Gen2x1（10 Gbps） | 上游內建 |
| **ASM3074C** | 20G Hub | USB3.2 Gen2x2（20 Gbps） | 4 | 可配置：1×Gen2x2 + 2×Gen2x1 + 1×USB2.0，或 4×Gen2x1 | 上游內建、下游可配置 |

[^asm1074-page][^asm-2074][^asm-3074][^asm-3074c]

---

## 二、ASM1074 詳細規格

以下規格以 ASMedia 官方產品頁與第三方彙整資料為依據[^asm1074-page][^asm1074-ds4u][^asm1074-retro]。

### 核心描述

> 官方原文：「The ASM1074, the four downstream ports USB3.2 Gen1 Hub Controller, highly integrated with ASMedia SuperSpeed USB3.0 and USB2.0 self-design PHYs, enables high speed PHY interface up to 5Gbps, following Universal Serial Bus 3.0 Revision 1.0 Specification.」[^asm1074-page]

### 埠數與速度

| 項目 | 規格 |
|---|---|
| 上游埠（Upstream） | 1 埠，支援 SuperSpeed（5 Gbps）、High-Speed（480 Mbps）、Full-Speed（12 Mbps） |
| 下游埠（Downstream） | **4 埠**，支援 SuperSpeed（5 Gbps）、High-Speed、Full-Speed、Low-Speed（1.5 Mbps） |

[^asm1074-page]

### 協定與相容性

- 符合 **Universal Serial Bus 3.0 Revision 1.0** 規範（即 USB 3.2 Gen1）[^asm1074-page]
- 支援 **UASP（USB Attached SCSI Protocol）Revision 1.0**[^asm-5g-list]
- USB 2.0 採用 **MTT（Multiple Transaction Translator）** 架構[^asm1074-page]
- 支援 SuperSpeed Link Power Management（LPM）與 USB 2.0 LPM[^asm-5g-list]

### 充電支援（Battery Charging）

- 符合 **Battery Charging Specification Revision 1.2（BC 1.2）**[^asm1074-page]
- 支援 **DCP（Dedicated Charge Port，專用充電埠）**[^asm1074-page]
- 具備自動電池充電偵測（Automatic Battery Charge Detection）[^asm1074-page]
- 系統運作中或進入暫停（suspend）狀態時皆可為行動裝置充電[^asm1074-page]
- **不支援 USB Power Delivery（USB PD）** 協定[^asm1074-page]

### 電源規格

| 項目 | 規格 |
|---|---|
| 電源模式 | 支援自供電（Self-power）與匯流排供電（Bus-power） |
| 電源類型 | 自動偵測、動態切換 |
| I/O 電源 | 3.3 V ± 0.3 V |
| 核心電源 | 1.05 V ± 0.05 V |
| 內建穩壓 | 整合 5 V 轉 3.3 V 線性穩壓器（LDO） |
| 最大功耗 | 約 1.5 W |

[^asm1074-page][^asm-eccn]

### 封裝與時脈

| 項目 | 規格 |
|---|---|
| 封裝 | **88-pin QFN（QFN-88L）** |
| 尺寸 | **10 × 10 mm²** |
| 環保 | Green Package、符合 RoHS |
| 時脈輸入 | 晶振模式 20 / 25 / 30 MHz；外部時脈 48 MHz |

[^asm1074-page]

### 其他功能

- 內建 **8-bit RISC 微處理器**[^asm1074-page]
- 支援 **SPI Flash** 客製化韌體[^asm1074-page]
- 支援 **I²C EEPROM** 客製化設定[^asm1074-page]
- 可透過上游埠上傳（upload）韌體與設定[^asm1074-page]
- 每埠支援 **埠電源切換（Port Power Switching）** 與 **過電流保護（Over-Current Protection）**[^asm1074-page]
- 電源切換模式可選 **Individual（獨立）** 或 **Gang（群組）**[^asm1074-page]
- 提供多組 GPIO 供 LED 應用使用[^asm1074-page]

---

## 三、USB 命名混淆釐清

由於 USB-IF 多次更名，ASM1074 常被標示為不同名稱，實際上皆指同一顆 5 Gbps 晶片[^asm1074-page]：

```mermaid
graph TD
    A["USB 3.2 Gen1"] --- B["USB 3.1 Gen1"] --- C["USB 3.0"] --- D["5 Gbps"]
```

- **ASM1074 僅支援 5 Gbps**，不支援 USB 3.1 Gen2（10 Gbps）[^asm1074-page]
- 官方產品頁同時以「USB3.2 Gen1 Hub Controller」與「USB3.0 HUB Controller」描述同一顆晶片[^asm1074-page]

---

## 四、USB Type-C 支援性

**ASM1074 不支援 USB Type-C 原生連接器。** 依據其官方規格[^asm1074-page][^asm-2074][^asm-3074]：

- 封裝為標準 USB 3.0 訊號（Type-A 形式），**不含 CC（Configuration Channel）腳位**
- 功能列表中未提及 Type-C 替代模式（Alternate Mode）或 eMarker
- Type-C 連接需靠外部 CC 邏輯控制器達成
- 相較之下，較新的 **ASM3074 / ASM3074C** 才內建上游 CC 邏輯，其中 ASM3074C 的下游還可配置一個 20 Gbps 的 Type-C 埠[^asm-3074][^asm-3074c]

---

## 五、常見應用與搭載產品

ASM1074 常見於需要擴充多個 USB 3.x 埠、但成本敏感的場合[^asm1074-page][^asm-eccn][^linux-hw]：

- **主機板後方 I/O**：例如 ASUS ROG Maximus Z890 Extreme 的 4 個後方 USB 3.2 Gen1 埠即由 ASM1074 實作[^asm-eccn]
- **筆電**：Dell XPS 17 9700、HP ZBook Firefly、Microsoft Surface Pro、部分 ASUS ROG 系列機型[^linux-hw]
- **桌上型主機板**：以 ASUS（ROG Maximus、ROG STRIX、TUF Gaming、PRIME、X99 系列等）最為普遍，其次為 ASRock、MSI，另有 Gigabyte、EVGA 等[^linux-hw]
- **工控／嵌入式主機板**與**入門級 USB Hub**[^asm1074-page]
- **DIY 板卡**：如搭配 Raspberry Pi Compute Module 4 的自製擴充板

### 部署規模

依 Linux 硬體資料庫統計，ASM1074 的普及度極高[^linux-hw]：

| 介面 ID | 回報系統數 |
|---|---|
| `174c:2074`（High-Speed） | 約 6,915 套 |
| `174c:3074`（SuperSpeed） | 約 6,810 套 |

由於兩者多為同一顆晶片的兩個介面、常成對出現於同一台電腦，實際不重複系統數約落在 **7,000～8,000 套**；此資料庫在該晶片項目的子系統標示為「ASUS Tek. / ASM107x」[^linux-hw]。

### USB 裝置識別碼（VID:PID）

在作業系統中，ASM1074 通常會呈現為兩個介面（USB 2.0 與 USB 3.0 各一）[^linux-hw]：

| 介面 | 裝置名稱字串 | VID:PID |
|---|---|---|
| High-Speed（USB 2.0） | ASMedia Technology ASM1074 High-Speed hub | `174c:2074` |
| SuperSpeed（USB 3.0） | ASMedia Technology ASM1074 SuperSpeed hub | `174c:3074` |

其中 `174c` 為 ASMedia 向 USB-IF 註冊的廠商 ID；部分 HP 機型則以 HP 的廠商 ID `103c`（如 `103c:2074`、`103c:3074`）呈現同一顆晶片[^linux-hw]。

### 競品與替代方案

在設計替換時，常見的對應晶片包括[^ti-e2e]：

- VIA VL812
- TI TUSB8041 / TUSB8042A
- Microchip USB5534
- Genesys Logic GL3520

其中 TI 工程師在論壇中曾將 **TUSB8041** 列為 ASM1074 的替代選項[^ti-e2e]。

---

## 六、來源評估與批判性反思

- **官方一手資料優先**：本報告主要規格以 ASMedia 官方產品頁為準，權威性高[^asm1074-page]。
- **型號存疑處已查證**：網路部分資料會以「ASM1075／ASM1076」泛稱，但官方 5G Hub 分類頁僅列 ASM1074，故本報告採信官方、否定這些型號的存在[^asm-5g-list]。
- **第三方彙整僅作交叉比對**：datasheet4u、The Retro Web、ECCN 設計文等屬二手來源，用於補足封裝與功耗數字，並與官方交叉驗證[^asm1074-ds4u][^asm1074-retro][^asm-eccn]。
- **時效性提醒**：ASMedia 已推出 10G／20G 世代的 ASM2074、ASM3074 系列，ASM1074 屬成熟（偏舊）產品；新設計需評估是否改採較新世代[^asm-2074][^asm-3074]。
- **無法取得之資料**：官方完整 datasheet PDF 未在官方頁直接公開，本報告未取得其內容，相關電氣細節以官方產品頁與二手彙整為依據。

---

## 參考文獻

[^asm1074-page]: ASMedia Technology Inc. (n.d.). *ASM1074 USB3.2 Gen1 Hub Controller*. Retrieved 2026-11-12, from https://www.asmedia.com.tw/product/3EeyQa9SXazjBHPB/1C8Yq95SX9YT1zy8.html

[^asm-5g-list]: ASMedia Technology Inc. (n.d.). *5G Hub — USB Controller Products List*. Retrieved 2026-11-12, from https://www.asmedia.com.tw/products-list/d8cyq6FXzaUH8XJa/1C8Yq95SX9YT1zy8.html

[^asm-2074]: ASMedia Technology Inc. (n.d.). *ASM2074 USB3.2 Gen2x1 Hub Controller*. Retrieved 2026-11-12, from https://www.asmedia.com.tw/product/5c8Zz1AHR6xr8iHA/47fzzEAhrbxg2UU4.html

[^asm-3074]: ASMedia Technology Inc. (n.d.). *ASM3074 USB3.2 Gen2x2 Hub Controller*. Retrieved 2026-11-12, from https://www.asmedia.com.tw/product/5DAzZFAhr7yxbGW9/4A4zZe3hr6XhFMiA.html

[^asm-3074c]: ASMedia Technology Inc. (n.d.). *ASM3074C USB3.2 Gen2x2 Hub Controller*. Retrieved 2026-11-12, from https://www.asmedia.com.tw/product/55BZZb0Hr6YgaYic/4A4zZe3hr6XhFMiA.html

[^asm1074-ds4u]: Datasheet4U. (n.d.). *ASM1074 Datasheet — ASMedia USB 3.0 4-Port Hub Controller*. Retrieved 2026-11-12, from https://datasheet4u.com/datasheets/ASMedia/ASM1074/1563444

[^asm1074-retro]: The Retro Web. (n.d.). *ASM1074 — Chips*. Retrieved 2026-11-12, from https://theretroweb.com/chips/5692

[^asm-eccn]: ECCN Design. (2026, October 8). *USB Hub 控制器選型指南：ASM1074 / ASM2074 / ASM3074 / ASM3074C 比較*. Retrieved 2026-11-12, from https://design.eccn.com/design_2026100814295832.htm

[^linux-hw]: Linux Hardware Database. (n.d.). *ASMedia Technology ASM1074 High-Speed hub — usb:174c-2074*. Retrieved 2026-11-12, from https://linux-hardware.org/?id=usb:174c-2074

[^ti-e2e]: Texas Instruments E2E Community. (n.d.). *TUSB8042A as ASM1074 replacement*. Retrieved 2026-11-12, from https://e2e.ti.com/support/interface-group/interface/f/interface-forum/1309168/tusb8042a-asm1074-replacement
