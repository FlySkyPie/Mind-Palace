# TSC（鼎翰科技）標籤印表機與 FOSS 生態系調查

## 摘要

TSC Auto ID Technology（鼎翰科技，TPEX:3611）是台灣最大的條碼印表機製造商，自 1991 年起發展熱感式標籤印表機，旗下產品涵蓋桌上型、工業型、行動型與 RFID／無底紙等系列，原生使用 TSPL／TSPL2 指令語言，並以 TSPL-EZ／TSPL-EZD 韌體相容 ZPL、EPL、CPCL、ESC/POS[^tscprofile][^teseries]。本報告整理 TSC 產品線與指令語言，並調查可搭配 TSC 印表機的 FOSS 軟體、函式庫、CUPS 驅動與標籤編輯器。此生態系以小型專案為主（多數 GitHub 星數 0–12），官方僅提供基本 Linux CUPS 驅動與 Windows 管理工具[^tscdl]。若需要成熟桌面編輯器，TSC 官方搭配 BarTender UltraLite，或可採用支援 TSPL 的第三方編輯器（LabelPrint Studio、LL Studio）。

## 公司與產品線

TSC 成立於 1991 年，2007 年正式獨立，2016 年併購 Printronix 熱感事業，2023 年併購波蘭標籤廠 MGN，2024 年併購 Bluebird，累計售出超過 500 萬台印表機，客戶遍及 130 多國[^tscprofile][^stockanalysis]。

```mermaid
flowchart TD
    TSC["TSC Auto ID"] --> D["桌上型"]
    TSC --> I["工業型"]
    TSC --> M["行動型"]
    TSC --> O["其他"]
    D --> D1["2 吋：TDP-225 / TTP-225 / DH / TH"]
    D --> D2["4 吋：TTP-244CE / TE200 / TC / DA / TX"]
    I --> I1["MB / MH / MX / 8 吋 TTP-286MT 等"]
    M --> M1["Alpha-2R / Alpha-3R / TDM / RE310"]
    O --> O1["RFID / 無底紙 / 彩色 / 驗證系統"]
```

主要桌上型型號與規格：

| 系列 | 型號範例 | 解析度 | 最高速度 | 連線 | 指令語言 |
|---|---|---|---|---|---|
| TTP-244CE | TTP-244CE | 203 dpi | 4 ips | USB、序列埠、並列埠、乙太網路 | TSPL（相容 ZPL／EPL）[^ttpseries] |
| TE 系列 | TE200、TE210、TE241、TE300 | 203／300 dpi | 6 ips（203 dpi） | TE200 僅 USB；TE210 加乙太網路與序列埠；TE241 加 Wi-Fi／藍牙 | TSPL-EZD[^teseries] |
| TDP 系列 | TDP-225、TDP-225W、TDP-324 | 203／300 dpi | 依型號 | — | TSPL，直熱式，常用於醫療腕帶[^tdpseries] |
| 工業型 | MB、MH、MX、TTP-286MT／384MT | 203–600 dpi | 依型號 | 依型號 | 支援 RFID 選項、8 吋寬幅[^ind] |
| 行動型 | Alpha-2R、Alpha-3R、Alpha-40L、TDM-30、RE310 | 203 dpi | 依型號 | USB、藍牙（MFi）、Wireless | RE310 使用 TSPL-EZC，可切換 EPL2／ZPL2／CPCL／ESC/POS[^mobile] |

產品線完整資料見 TSC 官網各分類頁[^tscprofile][^ind][^mobile]。

## 指令語言與官方軟體

### 指令語言

- **TSPL／TSPL2**：TSC 原生標籤指令語言，提供 SIZE、GAP、CLS、TEXT、BARCODE、PRINT 等可讀指令[^teseries][^labelcodes]。TSPL2 是強化版，與 TSPL 不完全相同[^labelcodes]。
- **TSPL-EZ**：相容與模擬層，依型號可包含 EPL2、ZPL2、CPCL[^labelcodes]。
- **TSPL-EZD**：可客製化韌體，可接收並轉譯他廠印表機指令，支援多數主流語言，TE 系列即採用此韌體[^teseries][^customfw]。
- **TSPL-EZC**：見於 RE310 等型號，支援 EPL2、ZPL2、CPCL、ESC/POS[^mobile]。

### 官方軟體與開發資源

TSC 官方提供 Windows／macOS／Linux 驅動、韌體、手冊、SDK 與標籤軟體之下載入口（網站為 JavaScript 動態頁面）[^tscdl]。官方生態含：

| 軟體 | 用途 |
|---|---|
| TSC Console | 桌上型設定、校正、韌體更新、字型管理[^teseries] |
| TSC Console Web | 網頁遠端機群管理，Linux 支援 Ubuntu 22.04 以上 x86_64，透過乙太網路／Wi-Fi（port 3007）[^teseries][^tscdl] |
| TSC CloudConnect | 雲端列印[^tscprofile] |
| BarTender UltraLite | 隨機搭配的標籤設計軟體（Seagull Scientific 免費版）[^tscdl] |
| TSPL／TSPL2 Programming Manual 3.0 | 官方指令手冊[^teseries] |
| SDK | 下載頁面上的 SDK 資源類型[^tscdl] |

Linux 支援以基本 CUPS 驅動為主，進階狀態監控與設定仍需 Windows 工具；無底紙或嵌入式 Linux 可直送原始 TSPL2 指令（USB 或 TCP 9100）[^tscdl]。官方未明確認證 Raspberry Pi，但因支援 Linux 且 TSPL 可透過網路埠 9100 或序列埠傳送，社群多以此方式整合[^tscdl]。

## 支援 TSC／TSPL 的 FOSS 軟體

以下專案取自 GitHub 搜尋與各專案頁面；星數為擷取當日（2027-01-01）數值，多數專案星數極低，採用前需自行評估維護與安全風險。

### Python 函式庫與 CLI

| 專案 | 星數 | 授權 | 特點 |
|---|---|---|---|
| TSPLLight（devincii-io/tspllightlib） | 0 | MIT | 涵蓋 TSPL／TSPL2 指令的建構器、內建瀏覽器視覺化標籤設計器、CSV／模板變數、Floyd-Steinberg 抖色、TCP 9100 與非同步傳輸；支援 TSC、Godex、iDPRT、Munbyn、Rongta 等[^tspllight] |
| pytsc（buganini/pytsc） | 0 | MIT | 類似 brother_ql 的 API 與 Click CLI；PyUSB、序列埠、CUPS 後端；影像轉 TSPL、203／300 dpi 型號設定檔、BAR 模式[^pytsc] |
| tsclib（PyPI） | — | MIT | 封裝 TSC 官方 tsclibnet.dll（.NET），可查狀態、印條碼與文字、送原始指令；需 .NET Runtime，以 Windows 為主[^tsclib] |
| xp-p3301b-sdk | 0 | — | XPrinter XP-P3301B 的 TSPL SDK[^xpsdk] |
| fast-printer | 0 | — | Windows 上以 tkinter 拖放 PDF 直印 TSPL 標籤機[^fastprinter] |

### Node.js／TypeScript 函式庫與編輯器

| 專案 | 星數 | 授權 | 特點 |
|---|---|---|---|
| label-printer（Yenovi-Org） | 4 | — | 語言無關的標籤建構器，輸出 TSPL 與 ZPL；瀏覽器 WebUSB、Node USB 與 mDNS 自動探索、語言自動偵測、TTF 上傳、SVG 支援[^labelprinter] |
| @thermal-label/tspl-core | 0 | MIT | 純 TSPL II 協定編碼器，以官方手冊為準，輸出 Uint8Array，不綁定執行環境；以 bitmap 輸入為主[^tsplcore] |
| retail-print-kit | 1 | MIT | ESC/POS、Star、ZPL、TSPL、EZPL 一體；模板資料綁定、網頁視覺化設計器與 `<rpk-label-designer>` 元件、CLI、無印表機預覽[^retailprint] |
| LabelForge（Finnfj） | 4 | MIT | 瀏覽器端標籤設計器，針對 MarkLife P50 等 TSPL-like 協定印表機，Web Bluetooth 直印、70 個圖示、模擬抖色預覽[^labelforge] |
| LabelForge Pro／Tagmint | 0 | — | Electron 桌面版，支援 ZPL II、TSPL2、EPL2、EZPL、ESC/POS、SBPL、DPL、CPCL 與 PDF；TCP 9100 串流、CUPS raw 列印[^labelforgepro] |

### 桌面與網頁標籤設計應用程式

| 專案 | 星數 | 授權 | 特點 |
|---|---|---|---|
| LabelPrint Studio（a-Arani） | 12 | MIT | Windows 10／11；主要採直接 TSPL 列印（203／300 dpi、GAP／黑標感測），相容 TSC TE200／TE210／TTP-244 Pro／TTP-247／DA200；支援條碼、QR、序號、CSV／Excel、Word／PowerPoint 匯入、照片抖色、印表機控制（進紙、校正、切刀）、列印歷史、10 種語言[^labelprint] |
| LL Studio（p2labelstudio） | 4 | AGPL-3.0 | Rust（egui）跨平台；可原生開啟 BarTender .btw 與 Weida .wdfx；輸出 TSPL／ZPL／ESC-POS；285 套模板、資料合併、藍牙／USB／網路列印、自架同步伺服器[^llstudio] |
| gLabels 系列 | 518（上游） | GPL-3.0 | 通用標籤設計器，支援 CSV 合併與條碼，但無內建 TSC／TSPL 印表機預設；gLabels Plus 有 24 種熱敏捲筒條碼預設[^glabels][^glabelsplus] |

註：LL Studio 的 TSPL 支援與 LabelPrint Studio 的 TSC 型號相容清單係依各專案 README 說明，尚未在實際 TSC 機台上獨立驗證[^labelprint][^llstudio]。

### CUPS 驅動與過濾器（Linux／macOS）

| 專案 | 星數 | 授權 | 目標裝置／說明 |
|---|---|---|---|
| raster-tspl-rs | 7 | MPL-2.0 | Rust 撰寫的 CUPS 過濾器與 PPD，將 CUPS raster 轉 TSPL，以 iDPRT SP420 為例[^rastertsplrs] |
| raster-tspl-arm | 0 | MIT | ARM CUPS 過濾器（Apple Silicon、Raspberry Pi），供 COMER／Kuaimai 機型，支援 LZO 壓縮[^rasterarm] |
| munbyn-tspl-filter | 0 | MIT | Munbyn ITPP130 的通用二進位 CUPS 過濾器[^munbynfilter] |
| y43bt-label | 0 | — | VEVOR Y43BT 4×6 的完整驅動堆疊（Python CUPS filter＋PPD、密度／速度校正）[^y43bt] |
| printer-driver-besteasy-g42s | 0 | MIT | BESTEASY BE-G42S 的 CUPS raster→TSPL 過濾器[^besteasy] |
| munbyn-print | 1 | — | 免驅動 TSPL over USB（pyusb）、Flask 網頁介面、PDF 服務，另含 ARM64 CUPS 過濾器與 BLE 列印[^munbynprint] |

這些 CUPS 過濾器多以特定第三方 TSPL 機型為目標，非專為 TSC 機型撰寫；連線 TSC 印表機通常可直接使用 CUPS raw 佇列搭配 9100 埠，或使用官方驅動[^tscdl][^rastertsplrs]。

## 建議

- **Windows 桌面編輯與列印 TSC**：官方 BarTender UltraLite[^tscdl]；若需 FOSS，可評估 LabelPrint Studio（MIT、直接 TSPL、支援 TSC 多款桌上型），但需注意其僅支援 Windows 且星數 12[^labelprint]。
- **Linux／macOS 使用者**：官方提供基本 CUPS 驅動[^tscdl]；程式化列印可用 pytsc（Python）或 label-printer／@thermal-label/tspl-core（TypeScript）直接產生 TSPL[^pytsc][^labelprinter][^tsplcore]。若需視覺化設計，LL Studio 支援 TSPL 與跨平台，但為 AGPL-3.0[^llstudio]。
- **自行開發**：以官方 TSPL／TSPL2 Programming Manual 3.0 為指令依據[^teseries]，搭配 label-printer 或 @thermal-label/tspl-core 的協定編碼；影像處理可參考 pytsc 與 TSPLlight 的抖色與點陣轉換實作[^pytsc][^tspllight]。
- **通用標籤設計**：gLabels 適合整張標籤紙與 CSV 合併，但沒有 TSC 專屬預設；gLabels Plus 提供熱敏捲筒條碼預設，可作為替代方案[^glabels][^glabelsplus]。

## 來源批判與限制

TSC 官方下載入口為動態網頁，無法以純文字擷取具體檔案清單；本報告關於驅動與工具的敘述來自官方下載頁結構說明、TE 系列 FAQ 與產品頁，實際可下載項目與版本須於瀏覽器確認[^tscdl][^teseries]。TSC 官方未明確推出或認證 Raspberry Pi 方案，本報告僅根據其 Linux 與 TCP 9100 支援推論可行做法[^tscdl]。GitHub 上支援 TSPL 的專案多為個人或小型團隊維護，星數普遍低於 15 顆，且部分授權欄位未標明；讀者應檢視原始碼與授權後再採用。各專案宣稱的 TSC 型號相容性（如 LabelPrint Studio 的 TSC 清單）來自其 README，未經本報告實機驗證[^labelprint]。星數與版本為 2027-01-01 擷取值。

## 參考文獻

[^tscprofile]: TSC Auto ID Technology. (n.d.). *Company profile*. Retrieved 2027-01-01, from https://usca.tscprinters.com/en/company-profile

[^stockanalysis]: StockAnalysis. (n.d.). *TSC Auto ID Technology Co., Ltd. (TPEX:3611) company profile*. Retrieved 2027-01-01, from https://stockanalysis.com/quote/tpex/3611/company/

[^teseries]: TSC Auto ID Technology. (n.d.). *TE series 4-inch performance desktop printers*. Retrieved 2027-01-01, from https://apac.tscprinters.com/en/products/te-series-4-inch-performance-desktop-printers

[^ttpseries]: TSC Auto ID Technology. (n.d.). *TTP-244CE desktop printer*. Retrieved 2027-01-01, from https://usca.tscprinters.com/en/products/desktop

[^tdpseries]: TSC Auto ID Technology. (n.d.). *TDP-225 series*. Retrieved 2027-01-01, from https://usca.tscprinters.com/en/products/desktop

[^ind]: TSC Auto ID Technology. (n.d.). *Industrial printers*. Retrieved 2027-01-01, from https://usca.tscprinters.com/en/products/industrial

[^mobile]: TSC Auto ID Technology. (n.d.). *Mobile printers*. Retrieved 2027-01-01, from https://usca.tscprinters.com/en/products/mobile

[^labelcodes]: Labelcodes. (n.d.). *Thermal printer languages: TSPL, ZPL, EPL, CPCL*. Retrieved 2027-01-01, from https://labelcodes.com/blog/thermal-printer-languages/

[^customfw]: TSC Auto ID Technology. (n.d.). *TSPL-EZD customizable firmware*. Retrieved 2027-01-01, from https://info.tscprinters.com/customizable-firmware

[^tscdl]: TSC Auto ID Technology. (n.d.). *Downloads*. Retrieved 2027-01-01, from https://usca.tscprinters.com/en/downloads

[^tspllight]: devincii-io. (n.d.). *tspllightlib*. GitHub. Retrieved 2027-01-01, from https://github.com/devincii-io/tspllightlib

[^pytsc]: buganini. (n.d.). *pytsc*. GitHub. Retrieved 2027-01-01, from https://github.com/buganini/pytsc

[^tsclib]: tsclib. (n.d.). *tsclib*. PyPI. Retrieved 2027-01-01, from https://pypi.org/project/tsclib/

[^xpsdk]: skymiku39. (n.d.). *xp-p3301b-sdk*. GitHub. Retrieved 2027-01-01, from https://github.com/skymiku39/xp-p3301b-sdk

[^fastprinter]: AbsoluteTangentYT. (n.d.). *fast-printer*. GitHub. Retrieved 2027-01-01, from https://github.com/AbsoluteTangentYT/fast-printer

[^labelprinter]: Yenovi-Org. (n.d.). *label-printer*. GitHub. Retrieved 2027-01-01, from https://github.com/Yenovi-Org/label-printer

[^tsplcore]: thermal-label. (n.d.). *tspl-core*. GitHub. Retrieved 2027-01-01, from https://github.com/thermal-label/tspl-core

[^retailprint]: arka162. (n.d.). *retail-print-kit*. GitHub. Retrieved 2027-01-01, from https://github.com/arka162/retail-print-kit

[^labelforge]: Finnfj. (n.d.). *labelforge*. GitHub. Retrieved 2027-01-01, from https://github.com/Finnfj/labelforge

[^labelforgepro]: ulabs-tech. (n.d.). *labelforge-pro*. GitHub. Retrieved 2027-01-01, from https://github.com/ulabs-tech/labelforge-pro

[^labelprint]: a-Arani. (n.d.). *labelprint-studio*. GitHub. Retrieved 2027-01-01, from https://github.com/a-Arani/labelprint-studio

[^llstudio]: p2labelstudio. (n.d.). *ll-studio*. GitHub. Retrieved 2027-01-01, from https://github.com/p2labelstudio/ll-studio

[^glabels]: gLabels. (n.d.). *gLabels*. Retrieved 2027-01-01, from https://glabels.org/

[^glabelsplus]: Saif, U. (n.d.). *gLabels-plus*. GitHub. Retrieved 2027-01-01, from https://github.com/usmansaif/gLabels-plus

[^rastertsplrs]: cbiffle. (n.d.). *raster-tspl-rs*. GitHub. Retrieved 2027-01-01, from https://github.com/cbiffle/raster-tspl-rs

[^rasterarm]: samwiseg0. (n.d.). *raster-tspl-arm*. GitHub. Retrieved 2027-01-01, from https://github.com/samwiseg0/raster-tspl-arm

[^munbynfilter]: adamhf. (n.d.). *munbyn-tspl-filter*. GitHub. Retrieved 2027-01-01, from https://github.com/adamhf/munbyn-tspl-filter

[^y43bt]: ZeroXClem. (n.d.). *y43bt-label*. GitHub. Retrieved 2027-01-01, from https://github.com/ZeroXClem/y43bt-label

[^besteasy]: sebuh-infsol. (n.d.). *printer-driver-besteasy-g42s*. GitHub. Retrieved 2027-01-01, from https://github.com/sebuh-infsol/printer-driver-besteasy-g42s

[^munbynprint]: m0n01d. (n.d.). *munbyn-print*. GitHub. Retrieved 2027-01-01, from https://github.com/m0n01d/munbyn-print
