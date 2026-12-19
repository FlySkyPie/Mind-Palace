# 將 PDF 轉換為原始碼（Markdown / LaTeX）的 FOSS 解決方案調查

本文調查目前可用的自由與開源軟體（Free and Open Source Software, FOSS）方案，用以將 PDF 轉換為可編輯的「原始碼」格式，即 Markdown 或 LaTeX。調查同時涵蓋兩條技術路線：直接解析 PDF 內嵌文字層（text-layer parsing），以及針對掃描或影像型 PDF 的光學字元辨識（Optical Character Recognition, OCR）路線。文中所有工具皆為開源專案，並標註授權條款、社群活躍度（以 GitHub 星標數近似）與主要能力。

## 調查範圍與分類框架

PDF 轉原始碼的技術路線大致可分為三類：

1. **文字層解析（text-layer parsing）**：直接讀取出生數位 PDF（born-digital PDF）內嵌的文字與排版資訊，速度快、成本低，但對掃描件或複雜版面力有未逮。
2. **OCR 與版面分析管線（OCR / layout pipeline）**：先將 PDF 頁面渲染為影像，再以 OCR 引擎辨識文字並以版面模型重建順序與結構，適用於掃描件。
3. **視覺語言模型（Vision-Language Model, VLM）文件解析**：以端到端模型直接將頁面影像轉為結構化 Markdown/LaTeX，通常需要 GPU，是高精度場景的主流方向。

以下各節依此分類介紹代表性專案。

## 文字層解析與綜合管線

### Marker

Marker 由 Datalab 開發，可將 PDF、圖片、PPTX、DOCX、XLSX、HTML、EPUB 轉為 Markdown、JSON、HTML 與切塊（chunks）[^marker]。其特色是混合式架構：優先使用 PDF 文字層，遇到公式、複雜表格或掃描頁時退回 Surya VLM 處理[^marker]。授權為程式碼 Apache 2.0、模型權重採修改版 OpenRAIL-M[^marker]。星標數約 41.3k[^marker_gh]。主要模式包含 `no_ocr`、`fast`、`balanced` 與 `vllm`，可在 CPU 或 GPU 上執行[^marker]。

### MinerU

MinerU 由 OpenDataLab 開發，支援 PDF、圖片、DOCX、PPTX、XLSX、HTML、EPUB、OFD 等多種輸入，輸出 Markdown 與 JSON[^mineru]。其管線結合版面模型（PP-DocLayout 系列）、OCR、表格結構模型與公式辨識（UniMERNet）[^mineru]。授權為以 Apache 2.0 為基礎的 MinerU Open Source License[^mineru_gh]。星標數約 85.4k[^mineru_gh]。MinerU 不依賴外部 LLM，提供多種品質層級，兼具 CPU 與 GPU 執行能力[^mineru]。

### Docling

Docling 由 IBM Research 開發，支援 PDF、DOCX、PPTX、XLSX、HTML、EPUB、圖片、LaTeX 等多種格式，輸出 Markdown、HTML、JSON 與 DocTags[^docling]。其版面分析包含閱讀順序、表格結構（TableFormer）與公式辨識，並可選用 Granite Docling VLM 提升公式處理品質[^docling]。授權為 MIT，星標數約 72.2k，專案已捐贈給 LF AI & Data Foundation[^docling_gh]。

### PyMuPDF4LLM

PyMuPDF4LLM 為 PyMuPDF 的 Markdown 轉換模組，特色是輕量、無需 GPU、無需 LLM，直接從 PDF 文字層擷取文字與基本表格[^pymupdf4llm]。授權為 AGPL-3.0，星標數約 2.3k[^pymupdf4llm_gh]。注意的是，自 PyMuPDF 2.x 起，其功能已併入 PyMuPDF 本體，透過 `Document.to_markdown()` 呼叫[^pymupdf4llm]。

### Nougat

Nougat 由 Meta（Facebook Research）開發，專為學術論文設計，可將 PDF 轉為與 Mathpix Markdown 相容的 `.mmd` 檔，對 LaTeX 數學公式與表格支援良好[^nougat]。其管線是以 Donut 為基礎的視覺 Transformer，將頁面影像端到端轉為標記語言[^nougat]。授權為程式碼 MIT、模型權重 CC-BY-NC（限非商業用途）[^nougat_gh]。星標數約 10.1k，但自 2023 年後已較少維護[^nougat_gh]。

### olmOCR

olmOCR 由 Allen Institute for AI（AI2）開發，基於 Qwen2.5-VL 7B 微調，可將 PDF、PNG、JPEG 轉為乾淨的 Markdown[^olmocr]。專案鎖定大規模 PDF 處理，宣稱每百萬頁成本低於 200 美元，並附帶 olmOCR-Bench 評測集[^olmocr]。授權為 Apache 2.0，星標數約 19.9k，需 GPU 執行[^olmocr_gh]。

### GROBID

GROBID 專注於學術文獻的結構化擷取，可將 PDF 轉為 TEI XML，提取書目詮釋資料、參考文獻與全文[^grobid]。授權為 Apache 2.0，星標數約 5.3k[^grobid_gh]。需注意 GROBID 並非通用型 PDF→Markdown 轉換器，而是鎖定學術文件結構化抽取的專用工具[^grobid]。

### Surya

Surya 由 Datalab 開發，是 OCR、版面分析與表格辨識的引擎，支援 90 多種語言，並將公式以 `<math>` 標籤輸出為 KaTeX 相容的 LaTeX[^surya]。它同時也是 Marker 的底層引擎[^surya]。授權為程式碼 Apache 2.0、模型權重採修改版 OpenRAIL-M，星標數約 21.7k[^surya_gh]。Surya 亦取代了已封存的 Texify[^texify]。

## 表格與公式的專用工具

### Camelot 與 pdfplumber

Camelot 專攻 PDF 表格擷取，提供 lattice、stream、network、hybrid 與 ml 等多種解析器，可輸出 CSV、JSON、Markdown 等格式[^camelot]。授權為 MIT，星標數約 3.9k[^camelot_gh]。pdfplumber 則是低階 PDF 檢視庫，提供字元級的文字、線條與矩形存取，適合自行建構解析流程[^pdfplumber]。授權為 MIT，星標數約 11.0k[^pdfplumber_gh]。

### pix2tex（LaTeX-OCR）與 Texify

pix2tex 專注於將公式圖片轉為 LaTeX，適用於裁切後的單一公式區域，並非整頁 PDF 轉換工具[^pix2tex]。授權為 MIT，星標數約 16.7k[^pix2tex_gh]。Texify 則是 VikParuchuri 的公式 OCR 模型，已於 2025 年封存，功能遷移至 Surya[^texify]。

### pdf2htmlEX 與 pdftotext

pdf2htmlEX 將 PDF 轉為保留字型與版面的 HTML，視覺保真度高，但輸出並非 Markdown/LaTeX，需另行後處理[^pdf2htmlex]。授權為 GPL-3.0+，星標數約 5.6k[^pdf2htmlex_gh]。pdftotext 是 Poppler 專案提供的經典命令列工具，可從出生數位 PDF 擷取純文字，是許多其他工具的基礎[^poppler]。

## OCR 引擎與辨識工具

### Tesseract 與 OCRmyPDF

Tesseract 是最廣為使用的開源 OCR 引擎，支援 100 多種語言（含簡繁中文），輸出格式包含純文字、hOCR、PDF、TSV、ALTO 等[^tesseract]。授權為 Apache 2.0，星標數約 78.0k，以 CPU 執行為主[^tesseract_gh]。OCRmyPDF 建立在 Tesseract 之上，專用於為掃描 PDF 加上可搜尋的文字層，並提供 EasyOCR、PaddleOCR 外掛[^ocrmypdf]。授權為 MPL-2.0，星標數約 35.6k[^ocrmypdf_gh]。

### PaddleOCR 與 PP-Structure

PaddleOCR 由百度開發，支援 100 多種語言，其 PP-StructureV3 提供完整版面分析、閱讀順序、表格結構辨識與公式辨識（UniMERNet），可輸出 Markdown、JSON、DOCX[^paddleocr]。授權為 Apache 2.0，星標數約 94.7k[^paddleocr_gh]。PaddleOCR-VL 則是 0.9B 參數的端到端 VLM 文件解析模型，在 OmniDocBench 上表現優異[^paddleocr]。PaddleOCR 系列在中文與亞洲語系 OCR 上具有優勢[^paddleocr]。

### EasyOCR、docTR 與 RapidOCR

EasyOCR 基於 PyTorch，支援 80 多種語言（含簡繁中文），使用 CRAFT 文字偵測，操作簡易，但不具文件級版面分析[^easyocr]。授權為 Apache 2.0，星標數約 30.2k[^easyocr_gh]。docTR 由 Mindee 開發，提供版面偵測（LW-DETR）、表格結構（LynxTSR）與公式辨識（FormulaNet），可輸出 Markdown 與 JSON[^doctr]。授權為 Apache 2.0，星標數約 6.5k[^doctr_gh]。RapidOCR 將 PaddleOCR 模型轉為 ONNX，支援多語言與多平台部署，被 Docling 等專案採用[^rapidocr]。授權為 Apache 2.0，星標數約 8.9k[^rapidocr_gh]。

### GOT-OCR、Kraken 與 OCRopus

GOT-OCR2.0 是基於 Qwen 的端到端 VLM OCR 模型，可輸出格式化文字、Markdown/HTML 表格與 LaTeX 公式，需 GPU 執行[^gotocr]。授權為程式碼 Apache 2.0、資料 CC BY-NC 4.0，星標數約 8.2k[^gotocr_gh]。Kraken 專攻歷史文獻與非拉丁文字 OCR，支援可訓練的版面分析、閱讀順序與 ALTO/PageXML 輸出[^kraken]。授權為 Apache 2.0，星標數約 1.1k[^kraken_gh]。OCRopus 為早期專案，已大致停止維護，其後繼者為 Kraken[^ocropus]。

### PDF-Extract-Kit

PDF-Extract-Kit 是 MinerU 的底層模型工具箱，整合版面偵測（DocLayout-YOLO 等）、公式辨識（UniMERNet）與表格結構模型，並非一鍵式轉換器[^pdfextractkit]。授權為 AGPL-3.0，星標數約 10.1k[^pdfextractkit_gh]。

## 開放權重 VLM 文件解析模型

除專門管線外，近年亦出現多個開放權重的視覺語言模型可直接進行文件解析：

- **Qwen2.5-VL**：Apache 2.0 授權的 7B/72B VLM，是 olmOCR 等多個工具的基礎模型[^qwenvl]。
- **PaddleOCR-VL**：0.9B 參數，可與更大模型競爭[^paddleocr]。
- **DeepSeek-OCR**：3.4B 參數的開放權重 OCR 模型，多次出現在 olmOCR-bench 等評測中[^olmocr_bench]。
- **Mistral OCR**：為專有託管 API，非 FOSS，但常被作為開源方案的比較基準[^olmocr]。

## 方案比較

| 工具 | 主要輸出 | 公式（LaTeX） | 表格 | 版面分析 | 需 LLM/GPU | 授權 | 星標數（約） |
|---|---|---|---|---|---|---|---|
| Marker | Markdown、JSON、HTML | 是 | 是 | 是 | 可選 | Apache 2.0 / OpenRAIL-M | 41k |
| MinerU | Markdown、JSON | 是 | 是 | 是 | 否／可選 | Apache 2.0 衍生 | 85k |
| Docling | Markdown、HTML、JSON | 是 | 是 | 是 | 可選 | MIT | 72k |
| PyMuPDF4LLM | Markdown、JSON | 否 | 基本 | 基本 | 否 | AGPL-3.0 | 2.3k |
| Nougat | `.mmd`（Mathpix Markdown） | 是 | 是 | 是 | 需 GPU | MIT / CC-BY-NC | 10k |
| olmOCR | Markdown、JSONL | 是 | 是 | 是 | 需 GPU | Apache 2.0 | 20k |
| GROBID | TEI XML | 否 | 部分 | 是 | 否／可選 | Apache 2.0 | 5.3k |
| pix2tex | 單一公式 LaTeX | 是 | 否 | 否 | 否／可選 | MIT | 17k |
| Tesseract | TXT、hOCR、PDF | 否 | 否 | 基本 | 否 | Apache 2.0 | 78k |
| OCRmyPDF | 可搜尋 PDF | 否 | 否 | 基本 | 否 | MPL-2.0 | 36k |
| PaddleOCR | Markdown、JSON、DOCX | 是 | 是 | 是 | 否／可選 | Apache 2.0 | 95k |
| Surya | JSON、HTML | 是（KaTeX） | 是 | 是 | 需 GPU 或 CPU 替代 | Apache 2.0 / OpenRAIL-M | 22k |
| EasyOCR | 文字、JSON | 否 | 否 | 否 | 否／可選 | Apache 2.0 | 30k |
| docTR | Markdown、JSON | 是 | 是 | 是 | 否／可選 | Apache 2.0 | 6.5k |
| RapidOCR | 文字、JSON | 透過模型 | 透過模型 | 透過 PP-Structure | 否／可選 | Apache 2.0 | 8.9k |
| GOT-OCR | 格式化文字、MD、HTML | 是 | 是 | 是 | 需 GPU | Apache 2.0 | 8.2k |
| Kraken | ALTO、PageXML | 否 | 否 | 是 | 否／可選 | Apache 2.0 | 1.1k |
| pdfplumber | Python 物件、文字 | 否 | 是 | 部分 | 否 | MIT | 11k |
| Camelot | CSV、JSON、Markdown | 否 | 是 | 否 | 可選 | MIT | 3.9k |
| pdf2htmlEX | HTML | 否 | 否 | 視覺保真 | 否 | GPL-3.0 | 5.6k |

## 關鍵發現與建議

1. **整份 PDF 轉為純 `.tex` 尚無成熟 FOSS 方案**：Marker、MinerU、Docling、Nougat 等主流工具的原生輸出為 Markdown（內嵌 `$$` 或 `<math>` 的 LaTeX 公式），而非完整 `.tex` 文件[^marker][^mineru][^docling][^nougat]。若要取得完整 `.tex`，需自行以版面模型擷取各元素後重建 LaTeX 文件。
2. **最佳全用途方案**：GPU 可用時 Marker 與 MinerU 兼具速度與精度；CPU 環境可考慮 Marker 的 `fast` 模式或 PyMuPDF4LLM[^marker][^mineru][^pymupdf4llm]。
3. **學術論文與 LaTeX 公式**：Nougat（限非商業）與 MinerU 對數學公式與表格表現突出[^nougat][^mineru]。
4. **掃描件 OCR**：Tesseract 搭配 OCRmyPDF 是加入搜尋文字層的經典組合；需要版面、表格與公式時可升級至 PaddleOCR（PP-Structure）或 docTR[^tesseract][^ocrmypdf][^paddleocr][^doctr]。
5. **中文與東亞語系**：PaddleOCR 系列在中文 OCR 上具明顯優勢，Marker、MinerU 透過 VLM 亦提供多語支援[^paddleocr][^marker][^mineru]。
6. **授權注意**：Nougat 模型權重為 CC-BY-NC（限非商業）；Marker、Surya 模型權重為修改版 OpenRAIL-M；PyMuPDF4LLM 為 AGPL-3.0；PDF-Extract-Kit 為 AGPL-3.0；其餘多為 MIT 或 Apache 2.0[^nougat_gh][^marker][^surya_gh][^pymupdf4llm_gh][^pdfextractkit_gh]。

## 參考資料

[^marker]: Datalab. (n.d.). Marker. Retrieved 2026-12-18, from https://github.com/datalab-to/marker
[^marker_gh]: Datalab. (n.d.). datalab-to/marker. Retrieved 2026-12-18, from https://github.com/datalab-to/marker
[^mineru]: OpenDataLab. (n.d.). MinerU. Retrieved 2026-12-18, from https://github.com/opendatalab/MinerU
[^mineru_gh]: OpenDataLab. (n.d.). opendatalab/MinerU. Retrieved 2026-12-18, from https://github.com/opendatalab/MinerU
[^docling]: IBM Research. (n.d.). Docling. Retrieved 2026-12-18, from https://github.com/docling-project/docling
[^docling_gh]: Docling Project. (n.d.). docling-project/docling. Retrieved 2026-12-18, from https://github.com/docling-project/docling
[^pymupdf4llm]: Artifex. (n.d.). PyMuPDF4LLM. Retrieved 2026-12-18, from https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/
[^pymupdf4llm_gh]: Artifex. (n.d.). pymupdf/pymupdf4llm. Retrieved 2026-12-18, from https://github.com/pymupdf/pymupdf4llm
[^nougat]: Meta AI. (n.d.). Nougat. Retrieved 2026-12-18, from https://github.com/facebookresearch/nougat
[^nougat_gh]: Meta AI. (n.d.). facebookresearch/nougat. Retrieved 2026-12-18, from https://github.com/facebookresearch/nougat
[^olmocr]: Allen Institute for AI. (n.d.). olmOCR. Retrieved 2026-12-18, from https://github.com/allenai/olmocr
[^olmocr_gh]: Allen Institute for AI. (n.d.). allenai/olmocr. Retrieved 2026-12-18, from https://github.com/allenai/olmocr
[^olmocr_bench]: Allen Institute for AI. (n.d.). olmOCR-Bench. Retrieved 2026-12-18, from https://github.com/allenai/olmocr/tree/main/olmocr/bench
[^grobid]: GROBID. (n.d.). GROBID. Retrieved 2026-12-18, from https://github.com/grobidOrg/grobid
[^grobid_gh]: GROBID. (n.d.). grobidOrg/grobid. Retrieved 2026-12-18, from https://github.com/grobidOrg/grobid
[^surya]: Datalab. (n.d.). Surya. Retrieved 2026-12-18, from https://github.com/datalab-to/surya
[^surya_gh]: Datalab. (n.d.). datalab-to/surya. Retrieved 2026-12-18, from https://github.com/datalab-to/surya
[^texify]: VikParuchuri. (n.d.). Texify. Retrieved 2026-12-18, from https://github.com/VikParuchuri/texify
[^camelot]: Camelot. (n.d.). Camelot. Retrieved 2026-12-18, from https://github.com/camelot-dev/camelot
[^camelot_gh]: Camelot. (n.d.). camelot-dev/camelot. Retrieved 2026-12-18, from https://github.com/camelot-dev/camelot
[^pdfplumber]: Singer, J. (n.d.). pdfplumber. Retrieved 2026-12-18, from https://github.com/jsvine/pdfplumber
[^pdfplumber_gh]: Singer, J. (n.d.). jsvine/pdfplumber. Retrieved 2026-12-18, from https://github.com/jsvine/pdfplumber
[^pix2tex]: Blecher, L. (n.d.). LaTeX-OCR. Retrieved 2026-12-18, from https://github.com/lukas-blecher/LaTeX-OCR
[^pix2tex_gh]: Blecher, L. (n.d.). lukas-blecher/LaTeX-OCR. Retrieved 2026-12-18, from https://github.com/lukas-blecher/LaTeX-OCR
[^pdf2htmlex]: pdf2htmlEX. (n.d.). pdf2htmlEX. Retrieved 2026-12-18, from https://github.com/pdf2htmlEX/pdf2htmlEX
[^pdf2htmlex_gh]: pdf2htmlEX. (n.d.). pdf2htmlEX/pdf2htmlEX. Retrieved 2026-12-18, from https://github.com/pdf2htmlEX/pdf2htmlEX
[^poppler]: Poppler. (n.d.). Poppler. Retrieved 2026-12-18, from https://poppler.freedesktop.org/
[^tesseract]: Tesseract OCR. (n.d.). Tesseract. Retrieved 2026-12-18, from https://github.com/tesseract-ocr/tesseract
[^tesseract_gh]: Tesseract OCR. (n.d.). tesseract-ocr/tesseract. Retrieved 2026-12-18, from https://github.com/tesseract-ocr/tesseract
[^ocrmypdf]: OCRmyPDF. (n.d.). OCRmyPDF. Retrieved 2026-12-18, from https://github.com/ocrmypdf/OCRmyPDF
[^ocrmypdf_gh]: OCRmyPDF. (n.d.). ocrmypdf/OCRmyPDF. Retrieved 2026-12-18, from https://github.com/ocrmypdf/OCRmyPDF
[^paddleocr]: PaddlePaddle. (n.d.). PaddleOCR. Retrieved 2026-12-18, from https://github.com/PaddlePaddle/PaddleOCR
[^paddleocr_gh]: PaddlePaddle. (n.d.). PaddlePaddle/PaddleOCR. Retrieved 2026-12-18, from https://github.com/PaddlePaddle/PaddleOCR
[^easyocr]: JaidedAI. (n.d.). EasyOCR. Retrieved 2026-12-18, from https://github.com/JaidedAI/EasyOCR
[^easyocr_gh]: JaidedAI. (n.d.). JaidedAI/EasyOCR. Retrieved 2026-12-18, from https://github.com/JaidedAI/EasyOCR
[^doctr]: Mindee. (n.d.). docTR. Retrieved 2026-12-18, from https://github.com/mindee/doctr
[^doctr_gh]: Mindee. (n.d.). mindee/doctr. Retrieved 2026-12-18, from https://github.com/mindee/doctr
[^rapidocr]: RapidAI. (n.d.). RapidOCR. Retrieved 2026-12-18, from https://github.com/RapidAI/RapidOCR
[^rapidocr_gh]: RapidAI. (n.d.). RapidAI/RapidOCR. Retrieved 2026-12-18, from https://github.com/RapidAI/RapidOCR
[^gotocr]: Wei, H. (n.d.). GOT-OCR2.0. Retrieved 2026-12-18, from https://github.com/Ucas-HaoranWei/GOT-OCR2.0
[^gotocr_gh]: Wei, H. (n.d.). Ucas-HaoranWei/GOT-OCR2.0. Retrieved 2026-12-18, from https://github.com/Ucas-HaoranWei/GOT-OCR2.0
[^kraken]: Mittagessen. (n.d.). Kraken. Retrieved 2026-12-18, from https://github.com/mittagessen/kraken
[^kraken_gh]: Mittagessen. (n.d.). mittagessen/kraken. Retrieved 2026-12-18, from https://github.com/mittagessen/kraken
[^ocropus]: OCRopus. (n.d.). OCRopus. Retrieved 2026-12-18, from https://github.com/tmbdev/ocropy
[^pdfextractkit]: OpenDataLab. (n.d.). PDF-Extract-Kit. Retrieved 2026-12-18, from https://github.com/opendatalab/PDF-Extract-Kit
[^pdfextractkit_gh]: OpenDataLab. (n.d.). opendatalab/PDF-Extract-Kit. Retrieved 2026-12-18, from https://github.com/opendatalab/PDF-Extract-Kit
[^qwenvl]: Qwen Team. (n.d.). Qwen2.5-VL. Retrieved 2026-12-18, from https://github.com/QwenLM/Qwen2.5-VL
