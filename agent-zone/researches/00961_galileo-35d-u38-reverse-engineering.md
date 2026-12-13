# 伽利略 35D-U38（USB3.1 Gen1 8 層抽取式硬碟外接盒）之逆向工程調查

## 摘要

本報告調查一個具體問題：**是否曾有任何「side project」（個人/社群的非官方專案）對「伽利略 USB3.1 Gen1 8 層抽取式硬碟外接盒（型號 35D-U38）」進行逆向工程？**

結論如下：

- **沒有找到任何專門針對 35D-U38 此一型號的逆向工程專案、拆解（teardown）、開放原始碼韌體或韌體修補工具。**[^none]
- 該產品的官方頁面並未公開其使用的 USB-to-SATA 橋接晶片或埠倍增器（port multiplier）型號，網路上亦無可靠拆解紀錄可確認其內部晶片。[^official]
- 然而，這類型多層硬碟外接盒**最常採用的晶片家族（JMicron JMS 系列與 ASMedia ASM 系列）已有大量成熟的社群逆向工程專案**，其中數個專案所處理的硬體架構與 35D-U38 高度相似（USB 橋接晶片 ＋ SATA 埠倍增器）。因此，雖然「此型號本身」未被逆向，但其**可能採用的晶片之韌體格式、刷寫協定與相容工具**在社群中是已知且有現成資源的。[^family]

換言之：針對這個確切型號，沒有 side project；但針對它「極可能使用的晶片」，存在一整個逆向工程生態系。

---

## 一、研究對象：伽利略 35D-U38

### 1.1 產品與品牌

本產品由台灣品牌 **伽利略（Galileo）** 販售，型號為 **35D-U38**。伽利略為品牌名稱，其品牌持有公司為 **明恒股份有限公司（Ming Heng Co., Ltd.）**，官方網站網域為 `galileo.com.tw`（各產品頁的頁面標題均以「…-明恒股份有限公司」結尾）。[^official]

產品頁路徑為：首頁 › 產品資訊 › 外接盒/硬碟座 › 2.5 & 3.5 吋。另存在一個早期網址 `http://galileo.com.tw/35D-U38.html`，曾於 2017-10-01 被 Wayback Machine 收錄，現已失效（404）。[^official]

### 1.2 官方規格（節錄）

依官方產品頁面所述，35D-U38 的主要規格包括：[^official]

| 項目 | 官方描述 |
|---|---|
| 介面 | USB3.1 Gen1 5Gbps 介面，8 槽獨立電源 |
| 晶片功能 | 晶片內建 UASP 穩定加速，支援 S.M.A.R.T 硬碟檢測資訊 |
| 硬碟支援 | SATA 2.5 吋硬碟/SSD、3.5 吋硬碟（3.5 吋單槽支援 22TB 以上） |
| 散熱 | 8 公分（頁面原文為「8 公分」）散熱風扇，4 段式調節 |
| 電源保護 | 自動休眠節能，短路時自動斷電安全保護 |

### 1.3 關鍵資訊缺口：晶片型號未公開

官方頁面僅以泛稱「**晶片**內建 UASP」描述，**並未指明任何 USB-to-SATA 橋接晶片或埠倍增器的型號、廠牌或料號**。[^official] 8 槽機種要在單一 USB 埠上呈現 8 顆硬碟，邏輯上必須透過 USB 橋接晶片搭配 SATA 埠倍增器（或 USB hub ＋ 多橋接晶片）來實現，但 35D-U38 究竟採用何種方案，**在公開資料中無從確認**。[^inference]

在官方網站（含產品頁、分類頁、以 `site:galileo.com.tw` 搜尋主要搜尋引擎索引）、各大台灣零售通路（PChome、momo、Yahoo、順發、AUTOBUY、原價屋、蝦皮）、2017 年封存頁面，以及拆解/論壇內容中，**均未出現任何 35D-U38 的拆解、lsusb 傾印或晶片照片**。[^official]

### 1.4 經銷商補充規格

通路（如 PChome 24h 商品編號 DRAB7M-A900GEBVI）另列出以下規格：[^retail]

| 項目 | 描述 |
|---|---|
| 電腦連接介面 | USB3.1 Gen1 (USB3.0)，相容 USB3.1 Gen2 (USB3.1) / 2.0 |
| 內接硬碟介面 | 2.5 吋／3.5 吋 SATA 及 SSD |
| 產品尺寸 | 256mm × 151mm × 314mm |
| 產品重量 | 約 5kg（不含硬碟） |
| 電源供應 | 內建國際電源輸入 AC100~240V / 50~60Hz |
| 風扇 | 8 公分 4 段式 (low-high) 轉速可調 |

驅動相容性說明（通路重述）：本產品晶片支援 UASP，需搭配 Windows 10 / 8 / 8.1 內建驅動；Windows XP / Vista / 7 需使用硬體廠商 USB 3.0 卡或晶片廠商提供之 UASP 驅動。[^retail]

### 1.5 USB ID（VID:PID）候選

**沒有任何 35D-U38 的 lsusb 或 USB 裝置報告公開發表**，因此其 VID:PID 僅能由晶片族推測。權威的 `usb.ids` 資料庫中，廠商 ID `152d` 對應「JMicron Technology Corp. / JMicron USA Technology Corp.」，相關候選為：[^usbids]

- **`152d:0567`** — JMS567 SATA 6Gb/s bridge（同族另有 `0561`、`0562`、`2590`、`3562`）
- **`152d:0578`** — JMS578 SATA 6Gb/s（同族另有 `0576`、`578e`）

實務上，若某台裝置列舉為 `152d:0567` 即為 JMS567；列舉為 `152d:0578` 即為 JMS578。Linux 核心對此類晶片的既有 quirk 為 `US_FL_BROKEN_FUA | US_FL_NO_REPORT_OPCODES`；原廠多槽 JMS567 韌體雖支援 UASP，實際常僅以 BOT（Bulk-Only Transport）模式運作。[^usbids]（此為晶片族通則，非 35D-U38 實測結果。）

### 1.6 韌體

伽利略官網**無下載/支援專區、無韌體、無驅動**可供 35D-U38 使用。[^official] 作為同晶片族之對照，Orico DS500U3（5 槽，JMS567＋JMB575）的原廠韌體版本為 **125.2.0.3**、`bcdDevice 52.03`、NVS/SPI Flash 為 FM25F01，社群曾修補出 v3 映像。[^ds500u3] 並無任何證據顯示伽利略出貨使用相同映像。

---

## 二、研究與搜尋方法

本研究透過網頁搜尋與頁面擷取工具進行，涵蓋方向包括：

1. 以型號「35D-U38」「Galileo 35D-U38」「伽利略 35D-U38」搜尋官方與第三方頁面。
2. 於 GitHub 與一般網頁搜尋「35D-U38 reverse engineering / teardown / firmware / hack」。
3. 針對同類型（4/5/8 槽）USB 硬碟外接盒常用的晶片家族（JMicron JMS567/JMS578/JMS580/JMB575、ASMedia ASM1352R/ASM1074/ASM2142 等）搜尋社群逆向工程專案。

本研究全程以 Web Search/Fetch 工具取得事實，未憑記憶作答；凡無法找到來源者，均於報告中明確標示。

---

## 三、直接針對 35D-U38 的逆向工程：無

綜合多輪搜尋結果，**未發現任何**符合以下條件的紀錄：

- 針對 35D-U38 的拆解（teardown）影片、照片或文章；
- 針對 35D-U38 的韌體分析、傾印（dump）或修補專案；
- 提及 35D-U38 或伽利略此一系列型號的 GitHub 儲存庫；
- 針對該型號的 Linux 社群驅動、論壇討論或部落格文章。[^none]

推測可能原因：此為台灣本土市場的小眾產品，網路曝光度極低，因此未吸引社群投入逆向工程。此點與後述「同晶片家族已有大量專案」形成對比，可佐證「並非技術不可行，而是此型號太冷門」。

---

## 四、晶片家族層級的既有逆向工程（與 35D-U38 架構高度相關）

雖然 35D-U38 本身未被逆向，但此類多槽外接盒常用的晶片家族已有豐富的社群成果。下圖說明此類硬碟外接盒的典型資料路徑：

```mermaid
flowchart LR
    Host[主機 USB 埠] -->|USB 3.x| Bridge[USB-to-SATA 橋接晶片<br/>例如 JMS567 / JMS578 / ASM1352R]
    Bridge -->|SATA| PM[埠倍增器<br/>例如 JMB575]
    PM --> D1[硬碟 1]
    PM --> D2[硬碟 2]
    PM --> Dn[硬碟 n]
    Firmware[8051 核心韌體<br/>儲存於 SPI Flash] -.控制.-> Bridge
```

以下依晶片家族整理最具代表性的專案（專案為社群非官方性質）。

### 4.1 JMicron JMS567 家族

| 專案 | 星數 | 內容 |
|---|---|---|
| `projectgus/jms567ctl` | 50 | JMS567 非官方刷寫工具；可讀/寫/抹除晶片 SPI Flash，傾印韌體，並記錄廠商自訂 SCSI 指令（opcode `df`/`ff`/`e0`）、NVS 區域（偏移 `0xC000`，存有 VID/PID 與 UAS 設定）及「變磚」後以 mask ROM 復原的程序。為黑箱逆向 Odroid 閉源刷寫工具而成。[^jms567ctl] |
| `9500/ds500u3-jms567-uas` | 0 | 針對 Orico DS500U3（5 槽，JMS567 ＋ JMB575）的深入逆向：以 8051 反組譯分析 64KB SPI Flash，修補 NVS 的 UAS 啟用位，修正 LUN 路由錯誤，啟用單碟 NCQ，並論證此架構下跨碟並行不可行。[^ds500u3] |
| `xx25/jms567settings` | 1 | JMS567 的 NVS 設定工具（UAS 開關、硬碟休眠計時器）。[^family] |

### 4.2 JMicron JMS578 家族

| 專案 | 星數 | 內容 |
|---|---|---|
| `hferreira23/JMS578` | 36 | JMS578 韌體映像與 Linux/Windows 更新工具集合，涵蓋 TRIM、UAS 與復原程序。[^jms578] |
| `russinnes/jMicron-JMS578-Firmware-Linux` | 30 | 修正 JMS578 外接盒在 USB 3.0/3.1 下的斷線與讀寫問題（GPL-3.0）。[^family] |
| 多個 JMS578 相關專案 | 0–3 | 包含韌體集合、救磚指南、TRIM/UAS 修補等。[^family] |

### 4.3 JMicron JMS580／JMB575（埠倍增器）家族

| 專案 | 星數 | 內容 |
|---|---|---|
| `atem32/JMicron-JMS580-JMB575-PH8057-Firmware` | 0 | 針對 JMS580 ＋ JMB575（PH8057）硬碟籠的韌體逆向，涵蓋 SMART/CK_COND 修正、ATA passthrough、8051 反組譯與 BOT 協定研究。[^family] |
| `MiSaKa100039/2.5-inch-USB-SATA-HDD-Cage` | 13 | 開放原始碼**硬體**專案：以 JMS578（橋接）＋ JMB575（埠倍增器）自製多槽 2.5 吋硬碟籠，含 KiCad 電路設計、外殼與注意事項。[^cage] |
| `xobust/qnap-tr002-research` | 0 | QNAP TR-002（JMS580/JMS562）逆向筆記與 macOS SMART 讀取工具。[^family] |

### 4.4 ASMedia 家族

| 專案 | 星數 | 內容 |
|---|---|---|
| `smx-smx/ASMTool` | 111 | ASMedia USB 控制器（ASM1x4x/2x4x/3x4x，含 ASM1074、ASM2142、ASM3142 等）的韌體傾印與工具；揭露其為客製 Intel 8051 核心、且韌體無簽章檢查。[^asmtool] |
| `CursedHardware/asmedia-firmware` | 7 | ASMedia 各晶片韌體映像蒐集（已封存）。[^family] |
| `murumlai/Asmedia_FW_Dump_Check` | 0 | 針對 ASM2142/3142 的韌體資訊讀取與 SPI Flash 傾印工具。[^family] |

### 4.5 通用工具層級

- **smartmontools** 內建多種 JMicron 與 ASMedia 專用裝置類型（例如 `-d usbjmicron[,PORT]`、`-d usbasm1352r,N`、`-d jmb39x,N`），是此類晶片最廣泛部署的開放原始碼支援。[^family]

---

## 五、綜合整理

| 調查面向 | 35D-U38 的狀態 |
|---|---|
| 官方頁面 | 有（僅中文頁）[^official] |
| USB-to-SATA 橋接晶片型號 | 未公開，無法確認[^official] |
| 埠倍增器型號 | 未公開，無法確認[^official] |
| 專屬韌體檔案 | 無公開資訊[^none] |
| 拆解/逆向工程 | 無[^none] |
| 開放原始碼專案（針對此型號） | 無[^none] |
| 同晶片家族之社群逆向工程 | 豐富（JMS567/JMS578/JMS580/JMB575、ASM1352R/ASM1074 等）[^family] |

---

## 六、關鍵來源反思

1. **型號與晶片的因果無法證實**：目前**沒有任何公開拆解**能確認 35D-U38 的實際晶片。本報告僅能指出「這類型產品常用哪些晶片」，**不能斷定** 35D-U38 一定使用其中某一款。任何將特定晶片型號直接套用於此型號的說法，都屬推測。[^inference]
2. **低星數專案的取捨**：部分最相關的專案（如 `9500/ds500u3-jms567-uas`、`atem32/...`）星數為 0。依研究準則，低星數專案通常需審慎；但本主題屬小眾領域，存在即具參考價值，故仍收錄並標註星數，提醒讀者其社群驗證程度有限。
3. **專案活躍度落差大**：`projectgus/jms567ctl`（50 星）與 `smx-smx/ASMTool`（111 星）相對成熟；多數 JMS578/JMS580 專案則非常新、星數低，內容品質未經廣泛驗證。
4. **兩個獨立搜尋路徑一致**：不同搜尋任務對「未發現針對 35D-U38 的專案」以及「同晶片家族已有逆向工程」這兩項結論互相印證，提升了結論可信度。
5. **LED 控制無現成方案**：搜尋未發現任何可透過 USB 指令控制此類外接盒指示燈的開放原始碼專案，燈號行為推測由晶片韌體與硬體自行管理。[^family]

---

## 七、結論

- 針對**伽利略 35D-U38 這個確切型號**：**沒有**任何 side project 對其進行逆向工程；亦無公開拆解或韌體分析。
- 針對**此類多槽外接盒可能採用的晶片（JMicron／ASMedia）**：**存在**大量社群逆向工程專案，涵蓋韌體傾印、UAS/NCQ 啟用、LUN 路由修正、TRIM 支援與救磚程序，並有現成工具與開放硬體設計。
- 若要進一步確認 35D-U38 的晶片：實務上可行的方法是自行拆機檢視橋接晶片與埠倍增器料號，再套用上表對應的社群專案（此屬本報告範圍外的實體作業）。

---

## 參考文獻

[^none]: 本研究多輪網路與 GitHub 搜尋之結果：以「35D-U38」、「Galileo 35D-U38」、「伽利略 35D-U38」及「reverse engineering / teardown / firmware」等關鍵詞，均未尋得任何針對此型號的逆向工程、拆解或開放原始碼專案。檢索日期 2026-12-13（未尋得可引用之單一來源，特此註明）。

[^official]: 明恒股份有限公司 (n.d.). 伽利略 USB3.1 Gen1 8層抽取式硬碟外接盒 35D-U38. Retrieved 2026-12-13, from https://www.galileo.com.tw/?list_31/183.html

  另參見官方分類頁（https://www.galileo.com.tw/?list_31/）、官方首頁（https://www.galileo.com.tw/），以及 Wayback Machine 對早期網址 `http://galileo.com.tw/35D-U38.html`（2017-10-01 收錄）之紀錄，檢索日期 2026-12-13。

[^retail]: PChome 24h 購物 (n.d.). 伽利略 USB3.1 Gen1 8層抽取式硬碟外接盒 35D-U38（商品編號 DRAB7M-A900GEBVI）. Retrieved 2026-12-13, from https://24h.pchome.com.tw/prod/DRAB7M-A900GEBVI

  另參見順發（https://isunfar.com.tw/，品名「GALILEO 伽利略 AH(35D-U38) USB3.1Gen 1 8槽外接盒」）、Yahoo 奇摩購物（https://tw.buy.yahoo.com/gdsale/）、BigGo 比價（https://biggo.com.tw/s/35D-U38/）等通路頁面，檢索日期 2026-12-13。

[^usbids]: Gowdy, S. (n.d.). USB ID Database: Vendor 152d (JMicron Technology Corp.). Retrieved 2026-12-13, from https://usb-ids.gowdy.us/read/UD/152d

  另參見 JMicron (n.d.). Download（JMS578 產品描述為 "USB 3.1 Gen 1 to SATA 6Gbps Bridge Controller"）. Retrieved 2026-12-13, from https://www.jmicron.com/download

[^family]: 本段整合自下列社群專案與工具之公開資訊，檢索日期 2026-12-13：

  - `xx25/jms567settings` — JMicron JMS567 NVS 設定工具. https://github.com/xx25/jms567settings
  - `russinnes/jMicron-JMS578-Firmware-Linux` — JMS578 韌體修正 (GPL-3.0). https://github.com/russinnes/jMicron-JMS578-Firmware-Linux
  - `atem32/JMicron-JMS580-JMB575-PH8057-Firmware` — JMS580/JMB575 韌體逆向. https://github.com/atem32/JMicron-JMS580-JMB575-PH8057-Firmware
  - `xobust/qnap-tr002-research` — QNAP TR-002 逆向 (GPL-2.0). https://github.com/xobust/qnap-tr002-research
  - `CursedHardware/asmedia-firmware` — ASMedia 韌體映像蒐集. https://github.com/CursedHardware/asmedia-firmware
  - `murumlai/Asmedia_FW_Dump_Check` — ASM2142/3142 韌體傾印. https://github.com/murumlai/Asmedia_FW_Dump_Check
  - smartmontools 專案（JMicron/ASMedia 裝置類型支援）. https://github.com/smartmontools/smartmontools

[^inference]: 本研究之推論：8 槽機種於單一 USB 埠呈現多顆硬碟，邏輯上須採 USB 橋接晶片搭配 SATA 埠倍增器或 USB hub；然 35D-U38 之實際方案未經公開拆解證實，此處僅為架構層級的合理推測。

[^jms567ctl]: Projectgus. (2024). JMS567 Flasher Tool [Computer software]. Retrieved 2026-12-13, from https://github.com/projectgus/jms567ctl

[^ds500u3]: 9500. (2026). Orico DS500U3 (JMicron JMS567 + JMB575): enabling UAS, and why it does not help much. Retrieved 2026-12-13, from https://github.com/9500/ds500u3-jms567-uas

[^jms578]: Ferreira, H. (2024). JMicro 578 Firmware. Retrieved 2026-12-13, from https://github.com/hferreira23/JMS578

[^cage]: MiSaKa100039. (2025). 2.5-inch USB-SATA HDD Cage [Computer hardware design]. Retrieved 2026-12-13, from https://github.com/MiSaKa100039/2.5-inch-USB-SATA-HDD-Cage

[^asmtool]: Smx-smx. (2025). ASMTool: Firmware dumper and various utilities for ASMedia USB Controllers [Computer software]. Retrieved 2026-12-13, from https://github.com/smx-smx/ASMTool
