# 將 PDF 轉換為純文字的自由開源軟體方案調查

## 摘要

本報告調查可將 PDF 檔案轉換為純文字（plain text）的自由與開源軟體（FOSS）方案，涵蓋命令列工具、函式庫與 OCR 流程，並整理各方案的授權條款、主要功能、限制與社群指標，供不同使用情境選擇。

## 背景

PDF（Portable Document Format）為常見的文件格式，但其文字層可能不存在（掃描影像 PDF），或以複雜的字型編碼與版面結構呈現，因此需要不同的擷取策略：數位原生 PDF 可直接解析文字層，掃描 PDF 則需光學字元辨識（OCR）。以下依工具類型整理主要 FOSS 方案。

## 命令列工具

### Poppler：`pdftotext`

Poppler 為 freedesktop.org 維護的 PDF 程式庫，`pdftotext` 是其中 `poppler-utils` 套件所提供的命令列工具[^poppler]。其授權為 GPL v2 或 GPL v3（雙授權）[^poppler-license]，最新穩定版為 26.12.0（2026-12-03 發布）[^poppler-releases]。

主要功能與選項包括：保留版面配置的 `-layout`、依內容串流順序輸出的 `-raw`、輸出包含邊界框資訊的 `-bbox`、`-bbox-layout` 與 `-tsv`、指定頁面範圍的 `-f`／`-l`、處理連字號的 `-remove-hyphens`、輸出連結網址的 `-urls`，以及支援密碼保護 PDF 的 `-opw`／`-upw`；亦可從標準輸入讀取並輸出至標準輸出，便於與其他命令管線組合[^pdftotext-man]。

限制方面：`pdftotext` 不具備 OCR 能力，掃描版 PDF 無法擷取文字；若 PDF 內字型編碼嚴重損毀，除 OCR 外沒有辦法擷取文字；此外 Poppler 不支援 PDF JavaScript，且其 GPL 授權具有傳染性——連結 Poppler 的程式亦須以 GPL 授權釋出[^poppler]。複雜多欄版面與表格的輸出品質可能不理想[^pdftotext-man]。

### MuPDF：`mutool`

MuPDF 為 Artifex Software 開發的 C 語言 PDF 引擎，授權為 AGPL v3（或向 Artifex 取得商業授權），GitHub 約 3,100 顆星[^mupdf]。其命令列工具 `mutool` 提供多個子命令，其中 `mutool draw -F txt` 可擷取文字，亦可處理 XPS、EPUB、CBZ、FB2、SVG 等格式並支援 JavaScript 腳本（`mutool run`）與密碼保護 PDF[^mupdf-tools]。主要限制為 AGPL 授權對商業使用較嚴格，且本身無內建 OCR，需搭配 Tesseract 等工具[^mupdf]。

### Ghostscript

Ghostscript 為完整的 PostScript／PDF 解譯器，授權為 AGPL v3（或商業授權），GitHub 鏡像倉庫約 326 顆星[^ghostscript]。可透過 `txtwrite` 裝置輸出純文字（`gs -sDEVICE=txtwrite`），但文字擷取並非其主要用途，其主要價值在於渲染（rasterization）、格式轉換與壓縮[^ghostscript]。適合在掃描 PDF 的 OCR 流程中先將頁面渲染為影像[^tesseract]。

## 函式庫與 API

### Apache Tika

Apache Tika 以 Apache License 2.0 釋出，GitHub 約 4,200 顆星[^tika]。它可偵測並擷取超過 1,000 種檔案格式的文字與中繼資料，PDF 解析建立於 Apache PDFBox 之上；提供 Java API、命令列（`tika-app`）與 REST 伺服器模式，並在 v4.x 起預設輸出 Markdown 格式[^tika]。其優點是跨格式統一 API 與行程隔離的容錯解析，缺點是需 JVM、資源占用較高、對單純 PDF 轉文字而言較為笨重[^tika]。

### PyMuPDF（fitz）

PyMuPDF 為 MuPDF 的 Python 綁定，授權為 AGPL v3 或商業授權，GitHub 約 11,400 顆星[^pymupdf]。由於使用 C 引擎，速度較純 Python 方案快約 10–50 倍；支援純文字、dict、HTML、XML、Markdown、JSON 等輸出，內建表格偵測（`find_tables()`）與 Tesseract／RapidOCR 的 OCR 整合，並可擷取頁面影像與進行 PDF 編輯[^pymupdf]。主要限制為 AGPL 授權對專有商業軟體不友善，且不支援多執行緒（需改用多行程）[^pymupdf]。

### pdfminer.six

pdfminer.six 以 MIT 授權釋出，GitHub 約 7,100 顆星[^pdfminer]。它為純 Python 實作，支援 PDF-1.7 規格、CJK 語言與垂直書寫、RC4／AES 加密、AcroForm 表單與標籤內容擷取，並提供 `pdf2txt.py` 等命令列工具[^pdfminer]。限制為速度較慢（較 MuPDF 慢 10–50 倍）、無內建表格擷取與 OCR，亦不支援 PDF 產生或修改[^pdfminer]。

### pdfplumber

pdfplumber 以 MIT 授權釋出，建構於 pdfminer.six 之上，GitHub 約 11,000 顆星[^pdfplumber]。它提供每個字元、線段、矩形與影像的細粒度存取，並具備強大的表格擷取能力（`find_tables()`／`extract_tables()`，多種策略可選）與視覺化除錯功能（`to_image()`）[^pdfplumber]。限制為純 Python 速度較慢、無 OCR、不支援 PDF 產生或修改，較適合機器產生的 PDF 而非掃描件[^pdfplumber]。

## 掃描件處理：Tesseract OCR

Tesseract 以 Apache License 2.0 釋出，GitHub 約 78,000 顆星[^tesseract]。其第 4 版以後採用 LSTM 神經網路 OCR 引擎，支援 100 種以上語言，可輸出純文字、hOCR、PDF、TSV、ALTO、PAGE 等格式[^tesseract]。Tesseract 無法直接處理 PDF，需先以 Ghostscript 或 MuPDF 將 PDF 頁面渲染為影像，再進行 OCR，典型流程為「Ghostscript／MuPDF → 頁面影像 → Tesseract → 文字」[^tesseract]。

## 方案比較

| 工具 | 語言 | 授權 | GitHub 星數（約） | 主要用途 | 主要限制 |
|---|---|---|---|---|---|
| `pdftotext`（Poppler） | C++ | GPL v2／v3 | 無官方 GitHub（GitLab） | 快速命令列文字擷取 | 無 OCR、無表格擷取 |
| `mutool`（MuPDF） | C | AGPL v3 | 3,100 | 快速命令列多格式轉換 | AGPL、無內建 OCR |
| Ghostscript | C | AGPL v3 | 326（鏡像） | 渲染、轉換、壓縮 | 文字擷取非主要用途 |
| Apache Tika | Java | Apache 2.0 | 4,200 | 跨格式管線、RAG | 需 JVM、較慢 |
| PyMuPDF（fitz） | Python／C | AGPL v3 | 11,400 | 高速 Python PDF 擷取 | AGPL、不支援多執行緒 |
| pdfminer.six | Python | MIT | 7,100 | 字元級細節存取 | 慢、無表格與 OCR |
| pdfplumber | Python | MIT | 11,000 | 表格擷取與除錯 | 慢、無 OCR |
| Tesseract | C++ | Apache 2.0 | 78,000 | 掃描件 OCR | 需搭配影像化管線 |

## 結論與建議

- 一般數位原生 PDF、追求快速簡單的純文字轉換：使用 `pdftotext`（Poppler），若需保留版面可加上 `-layout`[^pdftotext-man]。
- 需要 Python 生態系與高速批次處理：使用 PyMuPDF，但須注意其 AGPL 授權條款[^pymupdf]。
- 需要寬鬆授權（MIT）與細粒度字元存取：使用 pdfminer.six；若以表格擷取為核心需求則選 pdfplumber[^pdfminer][^pdfplumber]。
- 需要跨多種檔案格式的統一解析（如知識庫或 RAG 管線）：使用 Apache Tika[^tika]。
- 掃描影像 PDF：先以 Ghostscript／MuPDF 渲染頁面為影像，再以 Tesseract 進行 OCR[^tesseract]。

## 參考文獻

[^poppler]: Poppler. (n.d.). *Poppler*. Retrieved 2026-12-18, from https://poppler.freedesktop.org/

[^poppler-license]: Poppler. (n.d.). *Poppler* [Source code]. Retrieved 2026-12-18, from https://gitlab.freedesktop.org/poppler/poppler

[^poppler-releases]: Poppler. (2026, December 3). *Poppler 26.12.0*. Retrieved 2026-12-18, from https://poppler.freedesktop.org/releases.html

[^pdftotext-man]: Arch Linux. (n.d.). *pdftotext(1) — Arch manual pages*. Retrieved 2026-12-18, from https://man.archlinux.org/man/extra/poppler/pdftotext.1.en

[^mupdf]: Artifex Software. (n.d.). *mupdf*. Retrieved 2026-12-18, from https://github.com/ArtifexSoftware/mupdf

[^mupdf-tools]: Artifex Software. (n.d.). *mutool*. In *MuPDF documentation*. Retrieved 2026-12-18, from https://mupdf.readthedocs.io/en/latest/tools/mutool.html

[^ghostscript]: Artifex Software. (n.d.). *ghostpdl*. Retrieved 2026-12-18, from https://github.com/ArtifexSoftware/ghostpdl

[^tika]: Apache Software Foundation. (n.d.). *Apache Tika*. Retrieved 2026-12-18, from https://tika.apache.org/

[^pymupdf]: PyMuPDF. (n.d.). *PyMuPDF*. Retrieved 2026-12-18, from https://github.com/pymupdf/PyMuPDF

[^pdfminer]: pdfminer.six. (n.d.). *pdfminer.six*. Retrieved 2026-12-18, from https://github.com/pdfminer/pdfminer.six

[^pdfplumber]: pdfplumber. (n.d.). *pdfplumber*. Retrieved 2026-12-18, from https://github.com/jsvine/pdfplumber

[^tesseract]: Tesseract OCR. (n.d.). *Tesseract OCR*. Retrieved 2026-12-18, from https://github.com/tesseract-ocr/tesseract
