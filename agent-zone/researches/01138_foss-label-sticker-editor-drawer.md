# FOSS 標籤／貼紙編輯與繪製解決方案調查

## 摘要

本報告調查可自由使用、修改與散布的開源（FOSS）標籤與貼紙編輯、設計、列印軟體。依使用情境可分為四類：(1) 通用桌面標籤設計工具，以 gLabels 系列為代表；(2) 瀏覽器端標籤編輯器；(3) 各品牌熱敏標籤印表機的開源協定工具與編輯器；(4) 以向量繪圖或桌面排版方式製作貼紙的通用設計軟體（Inkscape、Penpot、Scribus 等）。報告最後依需求類型提供選擇建議。

## 範圍與分類

```mermaid
flowchart TD
    A["FOSS 標籤／貼紙工具"] --> B["通用桌面標籤設計"]
    A --> C["瀏覽器端編輯器"]
    A --> D["熱敏標籤印表機專用"]
    A --> E["向量／版面設計（貼紙用）"]
    B --> B1["gLabels-qt / gLabels Plus"]
    C --> C1["web-label-editor 等"]
    D --> D1["brother_ql / Labelle / NiimPrintX / Phomymo"]
    E --> E1["Inkscape / Penpot / Scribus / Graphite"]
```

## 1. 通用桌面標籤設計工具

### gLabels 系列

gLabels 是自由軟體社群中最具代表性的標籤與名片設計程式，內建大量雷射／噴墨標籤紙與名片紙產品模板，支援條碼、CSV 合併列印，可輸出 PDF 或直接列印；主程式授權為 GPL-3.0 或後續版本，內附的 glbarcode++ 為 LGPL-3.0，模板資料庫為 MIT/X[^glabels]。

- **gLabels-qt（gLabels 4）**：以 Qt6 與 C++ 完全重寫的下一代版本，新增使用者自訂變數、連續捲筒標籤支援、新 UI 與批次列印工具 `glabels-batch`，支援 Linux、Windows、macOS[^glabelsqt]。GitHub 上約 518 顆星，GPL-3.0；截至目前尚未發布官方穩定版，最新開發快照為 `3.99-master650`（2026-11-30 發布）[^glabelsqt][^glabels]。傳統 GTK 版 gLabels 3.4.1 自 2018 年起停止維護[^glabels]。
- **gLabels Plus**：由 Usman Saif 維護的 gLabels-qt 衍生版本，提供 Linux／Windows／macOS 安裝包，主打 1,800 多個模板、CSV／TSV／JSON 合併列印、24 種熱敏捲筒條碼標籤預設、專案管理、曲面文字、深色模式，以及透過 Claude 對話輔助設計標籤（v5.1.4 起）[^glabelsplus]。最新版本 v5.1.8（2026-12-31 發布），授權 GPL-3.0[^glabelsplus]。此專案 GitHub 星數為 0，但提交紀錄活躍（693 次提交），屬於新興的活躍衍生專案，採用前應自行評估[^glabelsplus]。

**適用情境**：Avery 等整張標籤紙、地址標籤、商品標籤、名片、CD 標籤；需要 CSV 合併列印與條碼者。

### 其他桌面方案

- **Inkscape**：通用向量圖形編輯器（GPL-2.0+），可精確以 mm 定位、使用參考線與貼齊、支援條碼與 QR 擴充、可輸出 SVG 與 PDF，常用於設計貼紙刀模線與標籤版面[^inkscape]。搭配社群擴充 **inkscape-label-guides**（17 星，GPL-2.0），可產生約 100 種 Avery 等標籤紙模板的參考線與外框[^inkguides]。
- **Penpot**：開放原始碼設計與原型平台（64,000 星，MPL-2.0），SVG 原生、可自架、支援即時協作與外掛，適合以向量方式繪製貼紙版面與刀模線[^penpot]。
- **Graphite**：以 Rust 撰寫的 2D 向量圖形編輯器（28,500 星，Apache-2.0／MIT），具節點式程序化圖形功能，可用於製作印刷用向量貼紙[^graphite]。
- **Scribus**：專業桌面排版軟體（GPL），支援 CMYK、出血與裁切標記，適合把多張貼紙排版成印刷用 PDF[^scribus]。

## 2. 瀏覽器端標籤編輯器

瀏覽器端工具不需安裝，多為純前端、可離線使用，但成熟度差異大，多數專案星數很低。

| 專案 | 星數 | 授權 | 特點 |
|---|---|---|---|
| web-label-editor | 2 | GPL-3.0-or-later | 透過 WebUSB／Web Serial 直接驅動 DYMO 與 Brother QL／P-touch；支援 QR、Data Matrix、Code 128、EAN-13；CSV／JSON／Markdown 合併列印與 `{{n}}` 計數器；PWA 可離線；僅 Chromium 可列印[^web-label-editor] |
| label-designer（Witrotype3） | 1 | MIT | Next.js 製作；8 種 Avery 模板（5160 等）；mm 精確與 DPI 設定；CSV 匯入與 PDF 匯出仍在開發藍圖中[^label-designer] |
| avery-label-generator | 0 | MIT | 專用於 Avery 5160，CSV 上傳、即時預覽、jsPDF 產生 PDF；無拖曳設計與條碼[^avery] |
| luomus/label-designer | 20 | MIT | Angular 函式庫，可嵌入自訂的標籤設計器；無內建 Avery 模板與合併列印[^luomus] |

## 3. 熱敏標籤印表機專用開源工具

這類工具直接與印表機通訊協定對接，通常不需原廠驅動，涵蓋函式庫、CLI、GUI 與網頁編輯器。

| 專案 | 星數 | 授權 | 支援印表機 | 編輯介面與特點 |
|---|---|---|---|---|
| brother_ql | 733 | GPL-3.0 | Brother QL 全系列（QL-500 至 QL-1115NWB） | Python 函式庫與 CLI，繞過驅動直接送出 raster 指令，支援 USB、網路、Linux kernel 後端，v0.9.4（2019-01-13）為最新標籤版[^brotherql] |
| brother_ql_web | 328 | GPL-3.0 | Brother QL 系列 | 提供 `/labeldesigner` 網頁編輯器與 REST API、Docker 映像[^brotherqlweb] |
| Labelle | 197 | Apache-2.0 | DYMO LabelManager PC／280／420P、LabelPoint 350、Wireless PnP | CLI、PyQt6 GUI（節點式排版、文字／QR／條碼／圖片）、批次模式；另有標籤為 Labelle Web 的瀏覽器介面[^labelle] |
| NiimPrintX | 549 | GPL-3.0 | Niimbot D11、B21、B1、D110、B18 | Python CLI 與 Tkinter GUI，可調密度、旋轉、偏移[^niimprintx] |
| Phomymo | 227 | MIT | Phomemo 26 款型號（P12、M02、T02、D30、M220 等） | 純 HTML/JS 瀏覽器編輯器，Web Bluetooth／WebUSB 直印；支援圖層、群組、復原、CSV 批量、`{{欄位}}` 變數與 `[[date]]` 運算式，可匯出 PDF／PNG、JSON 設計檔[^phomymo] |
| thermoprint | 69 | MIT | Marklife P15／P12／P7 等 L11 協定印表機 | React + Konva.js 網頁編輯器、CLI 與核心函式庫；可擴充裝置設定檔[^thermoprint] |
| fichero-printer | 334 | MIT | Fichero D11s／AiYin D11s | Python CLI + Svelte 5／Fabric.js 網頁編輯器，Web Bluetooth；含完整 BLE 協定文件[^fichero] |
| OwnYourNiimbot | 14 | MIT | Niimbot 69 款型號 | Electron 桌面應用，離線、571 個符號、570 套模板、Excel／CSV 批次列印（每批最多 10,000 張）、序號與日期、PDF 頁面列印、22 種語言、可選本機 MCP 伺服器供 AI 助理操作[^ownyourniimbot] |

## 4. 綜合比較

| 工具 | 類型 | 整張標籤紙 | 熱敏滾筒 | 合併列印 | 條碼／QR | 授權 |
|---|---|---|---|---|---|---|
| gLabels-qt／Plus | 桌面 GUI | 是 | 是（Plus 有預設） | 是 | 是 | GPL-3.0 |
| Inkscape + label-guides | 向量編輯器 | 是（模板） | 需自訂 | 否（需腳本） | 擴充 | GPL-2.0 |
| web-label-editor | 瀏覽器 | 否 | 是（WebUSB） | 是 | 是 | GPL-3.0 |
| Phomymo | 瀏覽器 | 否 | 是（Phomemo） | 是 | 是 | MIT |
| brother_ql_web | 瀏覽器／伺服器 | 否 | 是（Brother QL） | 否 | 部分 | GPL-3.0 |
| Labelle | GUI／CLI／Web | 否 | 是（DYMO） | 批次 | 是 | Apache-2.0 |
| NiimPrintX | CLI／GUI | 否 | 是（Niimbot） | 否 | 匯入圖片 | GPL-3.0 |
| Penpot | 網頁設計 | 是（自排） | 否 | 否 | 否 | MPL-2.0 |

## 5. 建議

- **整張標籤紙、需 CSV 合併列印**：首選 gLabels Plus（有跨平台安裝包與活躍更新）或 gLabels-qt（上游、社群較大但無官方發行版）[^glabelsplus][^glabelsqt]。
- **貼紙美術與印刷刀模線**：以 Inkscape（搭配 inkscape-label-guides 與條碼擴充）或 Penpot 設計；要處理 CMYK、出血與裁切標記則轉用 Scribus 排版後輸出 PDF[^inkscape][^inkguides][^penpot][^scribus]。
- **自製或改造成本最低的網頁編輯器**：可參考 Phomymo（MIT，完整功能與 CSV 批次）與 fichero-printer（MIT，Svelte + Fabric.js）的架構[^phomymo][^fichero]；通用網頁方案 web-label-editor 功能完整但僅 2 星且僅 Chromium 可列印，需評估維護風險[^web-label-editor]。
- **依印表機品牌選擇**：Brother QL 用 brother_ql／brother_ql_web[^brotherql][^brotherqlweb]；DYMO 用 Labelle[^labelle]；Niimbot 用 OwnYourNiimbot（功能最完整）或 NiimPrintX[^ownyourniimbot][^niimprintx]；Phomemo 用 Phomymo[^phomymo]。

## 來源批判與限制

多數瀏覽器端與小型熱敏印表機專案星數極低（0–20 星），代表社群規模小、維護風險高；本報告已標註星數供評估。gLabels-qt 雖有 518 星但尚無官方穩定版，文件與發行資訊以官網與 GitHub 為準。gLabels Plus 雖功能豐富且已發布 v5.1.8，但星數為 0，屬新興衍生專案，其功能敘述來自其 GitHub 說明與發布頁，未經獨立第三方驗證。Star 數為擷取當下（2027-01-01）的數值，會隨時間變動。各工具實際支援的印表機韌體版本可能與說明不同，採用前應先測試[^brotherql][^labelle][^phomymo]。

## 參考文獻

[^glabels]: gLabels. (n.d.). *gLabels*. Retrieved 2027-01-01, from https://glabels.org/

[^glabelsqt]: Evins, J. (n.d.). *glabels-qt*. GitHub. Retrieved 2027-01-01, from https://github.com/j-evins/glabels-qt

[^glabelsplus]: Saif, U. (n.d.). *gLabels-plus*. GitHub. Retrieved 2027-01-01, from https://github.com/usmansaif/gLabels-plus

[^brotherql]: Klaus, P. (n.d.). *brother_ql*. GitHub. Retrieved 2027-01-01, from https://github.com/pklaus/brother_ql

[^brotherqlweb]: Klaus, P. (n.d.). *brother_ql_web*. GitHub. Retrieved 2027-01-01, from https://github.com/pklaus/brother_ql_web

[^labelle]: Labelle contributors. (n.d.). *Labelle*. GitHub. Retrieved 2027-01-01, from https://github.com/labelle-org/labelle

[^niimprintx]: labbots. (n.d.). *NiimPrintX*. GitHub. Retrieved 2027-01-01, from https://github.com/labbots/NiimPrintX

[^phomymo]: transcriptionstream. (n.d.). *Phomymo*. GitHub. Retrieved 2027-01-01, from https://github.com/transcriptionstream/phomymo

[^thermoprint]: tomLadder. (n.d.). *thermoprint*. GitHub. Retrieved 2027-01-01, from https://github.com/tomLadder/thermoprint

[^fichero]: 0xMH. (n.d.). *fichero-printer*. GitHub. Retrieved 2027-01-01, from https://github.com/0xMH/fichero-printer

[^ownyourniimbot]: JakeSmithQUT. (n.d.). *OwnYourNiimbot*. GitHub. Retrieved 2027-01-01, from https://github.com/JakeSmithQUT/OwnYourNiimbot

[^inkscape]: Inkscape Project. (n.d.). *Inkscape*. Retrieved 2027-01-01, from https://inkscape.org/

[^inkguides]: Beard, J. (n.d.). *inkscape-label-guides*. GitHub. Retrieved 2027-01-01, from https://github.com/johnbeard/inkscape-label-guides

[^penpot]: Penpot. (n.d.). *Penpot*. GitHub. Retrieved 2027-01-01, from https://github.com/penpot/penpot

[^graphite]: GraphiteEditor. (n.d.). *Graphite*. GitHub. Retrieved 2027-01-01, from https://github.com/GraphiteEditor/Graphite

[^scribus]: Scribus project. (n.d.). *Scribus*. GitHub. Retrieved 2027-01-01, from https://github.com/scribusproject/scribus

[^web-label-editor]: mofosyne. (n.d.). *web-label-editor*. GitHub. Retrieved 2027-01-01, from https://github.com/mofosyne/web-label-editor

[^label-designer]: Witrotype3. (n.d.). *label-designer*. GitHub. Retrieved 2027-01-01, from https://github.com/Witrotype3/label-designer

[^avery]: bhsimon97. (n.d.). *avery-label-generator*. GitHub. Retrieved 2027-01-01, from https://github.com/bhsimon97/avery-label-generator

[^luomus]: luomus. (n.d.). *label-designer*. GitHub. Retrieved 2027-01-01, from https://github.com/luomus/label-designer
