# 可挑選 PDF 特定頁面的自由與開源軟體（FOSS）調查

## 摘要

本報告整理可從單一 PDF 檔案中挑選、擷取或拆分特定頁面的自由與開源軟體（Free and Open Source Software, FOSS）方案，涵蓋桌面圖形介面（GUI）、命令列（CLI）、自架網頁服務與程式庫（library）四類。所有工具均能達成「只保留指定頁面並另存新 PDF」的核心需求；差異主要在於授權條款、操作介面、跨平台性、頁碼語法彈性，以及是否提供視覺化縮圖挑選。

## 一、需求定義

「從 PDF 挑頁」通常包含以下操作：

- 依頁碼或頁碼區間（如 `1,3,5-8`）擷取頁面為新 PDF。
- 以視覺化縮圖勾選頁面並匯出。
- 將 PDF 拆分為每頁一檔或定期分檔。
- 合併多個來源 PDF 時，各自指定要取的頁碼。

以下工具皆至少支援其中一項核心擷取功能。

## 二、桌面 GUI 工具

### PDF Arranger

- 定位：輕量級 GTK3 桌面應用，是 pikepdf 的前端圖形介面[^arranger]。
- 挑頁方式：以縮圖顯示所有頁面，可點選或拖曳選取，右鍵匯出所選頁面為新 PDF，亦可合併、分割、旋轉、裁切與搬移頁面[^arranger]。
- 授權：GPL-3.0[^arranger]。
- 特性：支援 Linux、Windows、macOS（透過 Flathub/Snap 等管道），適合日常離線使用[^arranger]。

### PDFsam Basic

- 定位：Java 桌面應用，專注於分割與合併 PDF[^pdfsam]。
- 挑頁方式：內建「Extract pages」工具，輸入頁碼或區間（如 `1-5,7,10-12`）即可輸出僅含指定頁面的單一 PDF；另有依頁碼、書籤階層或檔案大小分割的模式[^pdfsam]。
- 授權：AGPL-3.0（Basic 版為開源；Visual 與 Enhanced 為專有版本）[^pdfsam]。
- 特性：跨平台（Windows、macOS、Linux），完全離線執行[^pdfsam]。

### Okular

- 定位：KDE 文件檢視器，附帶基本 PDF 匯出功能[^okular]。
- 挑頁方式：透過「File → Export As → Export as PDF」選擇頁碼範圍（如 `1-5,7,9-12`），也可在縮圖側欄選取頁面[^okular]。
- 授權：GPL-2.0 或更新版本[^okular]。
- 限制：主要作為檢視器，頁面操作能力不如專門的 PDF 工具。

### LibreOffice Draw

- 定位：LibreOffice 套件中的繪圖模組，可開啟 PDF 進行編輯[^lo]。
- 挑頁方式：開啟 PDF 後於投影片面板以 Ctrl+click 選取不連續頁面，複製到新文件再匯出為 PDF[^lo]。
- 授權：MPL-2.0（核心程式庫另有 LGPLv3+）[^lo]。
- 限制：複雜或大型 PDF 匯入時可能出現版面失真。

### Stirling-PDF（桌面版與自架版）

- 定位：GitHub 上星數最高的 PDF 應用（約 99.2k stars），提供網頁介面、桌面客戶端與 REST API[^stirling-repo]。
- 挑頁方式：
  - 「Extract Pages」工具將指定的頁面複製到新 PDF，支援 `1,3,5-8` 與 `2n-1`（奇數頁）等表達式[^stirling-tools]。
  - 「Remove Pages」刪除指定頁面。
  - 「Split」可依頁碼、書籤章節、頁數、檔案大小等拆分[^stirling-tools]。
  - 頁面編輯器（PDF Multi Tool）提供縮圖式視覺化旋轉、重排、刪除與插入空白頁[^stirling-tools]。
- 授權：開源核心（open-core）模式，核心程式碼為 MIT，部分目錄（如 `app/proprietary/`、`engine/`、前端編輯器專有目錄）採專有授權[^stirling-repo]。
- 部署：可用 Docker 自架於 `http://localhost:8080`，資料不出內網[^stirling-repo]。

## 三、命令列（CLI）工具

命令列工具適合自動化、腳本化批次處理，且多數為純本地執行、無需圖形環境。

### qpdf

- 定位：內容保留式（content-preserving）的 PDF 轉換器，提供 CLI 與 C++ 程式庫[^qpdf-cli]。
- 挑頁語法（`--pages`）[^qpdf-cli]：
  - 單頁：`1`、`3`。
  - 區間：`1-5`、`7-3`（遞減可反轉頁序）。
  - 由尾端計數：`r1` 為最後一頁、`z` 為最後一頁別名、`r3-r1` 為最後三頁。
  - 不連續頁：`1,6,4`。
  - 奇偶頁：`1-20:even`、`5,7-9,12:odd`。
  - 排除：`1-10,x3-4`（qpdf 11.7.1 起支援）。
  - 多檔案合併挑頁：`--empty --pages a.pdf 1-5 b.pdf 6-4 -- out.pdf`。
  - 拆頁：`qpdf --split-pages in.pdf %d-out`（每頁一檔）、`--split-pages=2`（每兩頁一檔）。
- 範例：

```bash
qpdf in.pdf --pages . 1,3,5-9 -- out.pdf
qpdf --split-pages in.pdf page-%d.pdf
```

- 授權：Apache-2.0[^qpdf-cli]。
- 平台：Linux、macOS、Windows，跨平台建置[^qpdf-cli]。

### mutool（MuPDF）

- 定位：MuPDF 專案提供的命令列工具組，亦為 PyMuPDF 的底層引擎[^mupdf]。
- 挑頁方式：
  - `mutool clean input.pdf output.pdf 1,3,7-12` 只保留列出的頁面[^mutool-clean]。
  - `mutool merge -o out.pdf a.pdf 1-3 b.pdf 2-5` 從多檔合併指定頁面[^mutool-merge]。
  - 頁碼以逗號分隔，支援範圍與 `N`（最後一頁）[^mutool-clean]。
- 限制：不支援反轉區間與奇偶頁語法[^mutool-clean]。
- 授權：AGPL-3.0（另有商業授權）[^mupdf]。

### pdfseparate（Poppler）

- 定位：Poppler 專案隨附的拆分工具[^poppler]。
- 挑頁方式：`-f N` 與 `-l N` 指定首尾頁，輸出檔名須含 `%d` 佔位符[^pdfseparate]。
- 範例：`pdfseparate -f 3 -l 7 input.pdf output-%d.pdf`。
- 限制：僅支援連續區間，且必定拆為多檔，無法直接合併成單一挑頁 PDF[^pdfseparate]。
- 授權：GPL-2.0 或更新版本[^poppler]。

### Ghostscript

- 定位：歷史悠久的 PDF/PostScript 解譯與轉換工具[^gs]。
- 挑頁方式：`-dFirstPage=N`、`-dLastPage=N` 或 `-sPageList=`；`PageList` 支援 `1,3,5,7-12`、`even`、`odd` 及行尾 `-`（其餘全部頁面）[^gs]。
- 範例：`gs -sDEVICE=pdfwrite -dNOPAUSE -dBATCH -sPageList=1,3,5,7-12 -sOutputFile=out.pdf in.pdf`。
- 限制：頁面須依遞增順序，不支援反轉[^gs]。
- 授權：AGPL-3.0（另有商業授權）[^gs]。

### pdftk

- 定位：經典 PDF 萬用工具，`cat` 操作可挑頁[^pdftk]。
- 挑頁語法：`pdftk in.pdf cat 1-5 output out.pdf`；支援 `1 3 5-7` 不連續頁、`1-5even` / `1-5odd`、`end` 最後一頁、`end-1` 反轉，以及 `A`、`B` 多輸入檔[^pdftk]。
- 授權：GPL-2.0（原版）；現由 pdftk-java 分支持續維護[^pdftk]。

### cpdf（Coherent PDF）

- 定位：商業級 PDF 命令列工具，原始碼以 AGPL 釋出[^cpdf]。
- 挑頁語法：`cpdf in.pdf 1-3,6 -o out.pdf`；支援 `~1`（由尾端計數）、`odd`/`even`、`NOT 1-5`（排除）、`end-1` 反轉、`portrait`/`landscape` 依方向篩選，以及 `-merge` 與 `-split`[^cpdf]。
- 授權：AGPL-3.0（另有商業授權）[^cpdf]。

## 四、程式庫（Library）方案

適合開發者嵌入自有系統或以程式批次處理。

| 程式庫 | 語言 | 授權 | GitHub 星數 | 挑頁能力 |
|---|---|---|---|---|
| PyMuPDF | Python（MuPDF C 引擎） | AGPL-3.0（另有商業） | 約 11.4k[^pymupdf] | 分割、合併、插入／刪除／重排頁面 |
| pypdf | Python（純 Python） | BSD | 約 10.3k[^pypdf] | 分割、合併、裁切、轉換頁面，無編譯依賴 |
| pikepdf | Python（qpdf 綁定） | MPL-2.0 | 約 2.8k[^pikepdf] | 合併、分割、旋轉、重排頁面 |
| Apache PDFBox | Java | Apache-2.0 | 約 3.1k[^pdfbox] | 建立、操作、擷取 PDF 內容，含 CLI 工具 |
| Sejda SDK | Java | AGPL-3.0 | 約 554[^sejda] | 分割、合併、擷取頁面（PDFsam 的底層引擎） |

## 五、綜合比較

| 工具 | 類型 | 授權 | 視覺化挑頁 | 頁碼語法彈性 | 授權要點 |
|---|---|---|---|---|---|
| PDF Arranger | GUI | GPL-3.0 | 是（縮圖） | 縮圖選取 | 完全開源 |
| PDFsam Basic | GUI | AGPL-3.0 | 否（輸入頁碼） | `1-5,7,10-12` | Basic 版開源 |
| Okular | GUI | GPL-2.0+ | 是（縮圖側欄） | 匯出對話框輸入 | 完全開源 |
| LibreOffice Draw | GUI | MPL-2.0 | 是（投影片面板） | 視覺化選取 | 完全開源 |
| Stirling-PDF | Web/桌面 | MIT 核心＋部分專有 | 有（頁面編輯器） | `1,3,5-8`、`2n-1` | 開源核心（open-core） |
| qpdf | CLI | Apache-2.0 | 否 | 最完整（含排除、奇偶、反轉） | 寬鬆授權，易嵌入 |
| mutool | CLI | AGPL-3.0 | 否 | 中等（不支援反轉） | 注意 AGPL |
| pdfseparate | CLI | GPL-2.0+ | 否 | 僅連續區間 | 注意 GPL |
| Ghostscript | CLI | AGPL-3.0 | 否 | 中等（含奇偶） | 注意 AGPL |
| pdftk | CLI | GPL-2.0 | 否 | 中等（含奇偶、反轉） | 注意 GPL |
| cpdf | CLI | AGPL-3.0 | 否 | 豐富（含排除、方向篩選） | 注意 AGPL |
| pypdf | 程式庫 | BSD | 否 | 由程式控制 | 寬鬆授權 |
| pikepdf | 程式庫 | MPL-2.0 | 否 | 由程式控制 | 檔案層級 copyleft |

## 六、選型建議

- 一般桌面使用者、偏好視覺化縮圖挑頁：**PDF Arranger** 或 **Stirling-PDF**。前者最輕量，後者功能最完整且可自架[^arranger][^stirling-repo]。
- 需要輸入頁碼區間、不想要縮圖：**PDFsam Basic** 的 Extract pages 直覺且跨平台[^pdfsam]。
- 腳本自動化或伺服器批次處理：**qpdf** 的 Apache-2.0 授權對商業環境最友善，頁碼語法也最彈性[^qpdf-cli]。
- 已經在用 MuPDF 生態：**mutool** 或 Python 端的 **PyMuPDF**，但須留意 AGPL-3.0[^mupdf][^pymupdf]。
- 開發嵌入 Python 應用且要寬鬆授權：**pypdf**（BSD）適合簡單分割，**pikepdf**（MPL-2.0）效能更好且基於 qpdf[^pypdf][^pikepdf]。

## 參考資料

[^arranger]: pdfarranger. (n.d.). *pdfarranger: Small python-gtk application, which helps the user to merge or split PDF documents and rotate, crop and rearrange their pages using an interactive and intuitive graphical interface*. GitHub. Retrieved 2026-12-18, from https://github.com/pdfarranger/pdfarranger

[^pdfsam]: Torakiki. (n.d.). *PDFsam: PDF Split And Merge*. GitHub. Retrieved 2026-12-18, from https://github.com/torakiki/pdfsam

[^okular]: KDE. (n.d.). *Okular - the universal document viewer*. Retrieved 2026-12-18, from https://okular.kde.org

[^lo]: The Document Foundation. (n.d.). *LibreOffice Draw*. Retrieved 2026-12-18, from https://www.libreoffice.org

[^stirling-repo]: Stirling-Tools. (n.d.). *Stirling-PDF: #1 PDF application on GitHub*. GitHub. Retrieved 2026-12-18, from https://github.com/Stirling-Tools/Stirling-PDF

[^stirling-tools]: Stirling-Tools. (n.d.). *Page operations guides*. Stirling PDF Documentation. Retrieved 2026-12-18, from https://docs.stirlingpdf.com/Tools/Guides/Page-Operations/

[^qpdf-cli]: Berkenbilt, J., & Holger, M. (n.d.). *qpdf command-line interface*. qpdf Documentation. Retrieved 2026-12-18, from https://qpdf.readthedocs.io/en/stable/cli.html

[^mupdf]: Artifex Software. (n.d.). *MuPDF: PDF, XPS, EPUB and CBZ viewer and parser/rendering library*. GitHub. Retrieved 2026-12-18, from https://github.com/ArtifexSoftware/mupdf

[^mutool-clean]: Artifex Software. (n.d.). *mutool clean*. MuPDF Documentation. Retrieved 2026-12-18, from https://mupdf.readthedocs.io/en/latest/tools/mutool-clean.html

[^mutool-merge]: Artifex Software. (n.d.). *mutool merge*. MuPDF Documentation. Retrieved 2026-12-18, from https://mupdf.readthedocs.io/en/latest/tools/mutool-merge.html

[^poppler]: Poppler. (n.d.). *Poppler: PDF rendering library*. Retrieved 2026-12-18, from https://poppler.freedesktop.org

[^pdfseparate]: Poppler. (n.d.). *pdfseparate manual page*. Arch Linux Manual Pages. Retrieved 2026-12-18, from https://man.archlinux.org/man/pdfseparate.1

[^gs]: Artifex Software. (n.d.). *Ghostscript documentation: Use*. Retrieved 2026-12-18, from https://www.ghostscript.com/docs/9.54.0/Use.htm

[^pdftk]: PDF Labs. (n.d.). *pdftk: The PDF toolkit*. Retrieved 2026-12-18, from https://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/

[^cpdf]: Whitington, J. (n.d.). *cpdf manual*. Coherent PDF. Retrieved 2026-12-18, from https://coherentpdf.com/cpdfmanual/

[^pymupdf]: PyMuPDF. (n.d.). *PyMuPDF: Python bindings for MuPDF*. GitHub. Retrieved 2026-12-18, from https://github.com/pymupdf/PyMuPDF

[^pypdf]: py-pdf. (n.d.). *pypdf: A pure-python PDF library capable of splitting, merging, cropping, and transforming PDF files*. GitHub. Retrieved 2026-12-18, from https://github.com/py-pdf/pypdf

[^pikepdf]: pikepdf. (n.d.). *pikepdf: A Python library for reading and writing PDF, powered by qpdf*. GitHub. Retrieved 2026-12-18, from https://github.com/pikepdf/pikepdf

[^pdfbox]: Apache Software Foundation. (n.d.). *Apache PDFBox: A Java PDF library*. GitHub. Retrieved 2026-12-18, from https://github.com/apache/pdfbox

[^sejda]: Torakiki. (n.d.). *Sejda SDK: Task-oriented Java PDF manipulation SDK*. GitHub. Retrieved 2026-12-18, from https://github.com/torakiki/sejda
