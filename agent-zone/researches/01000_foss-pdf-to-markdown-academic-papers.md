# 將 PDF（特別是學術論文）轉為純文字／Markdown 的自由開源軟體調查

## 摘要

本報告調查可將 PDF 文件（特別強調學術論文：含 LaTeX 數學式、表格、多欄排版、參考文獻）轉換為純文字或 Markdown 的自由開源（FOSS, Free and Open Source Software）工具。2024 至 2025 年間此領域出現明顯的世代交替：由傳統「管線式 OCR」（分別以獨立模型處理版面、文字、表格、數學）轉向「端對端視覺語言模型（VLM, Vision Language Model）」，能在單次推論中處理整頁內容。本報告依「商業可用性」、「數學式支援」、「多欄與表格處理」、「是否需 GPU」等維度比較主流工具，並針對不同使用情境給出建議。

---

## 1. 背景：為何 PDF 轉 Markdown 是難題

學術論文 PDF 的結構並非為機器可讀而設計。其挑戰包含：

- **數學式**：公式在 PDF 中可能以向量圖形或嵌入字型呈現，需重建為 LaTeX[^marker]。
- **多欄排版**：正文常為雙欄，需正確判定閱讀順序。
- **表格**：跨欄、跨列（colspan/rowspan）的結構需還原。
- **參考文獻**：書目欄位（作者、期刊、DOI）需結構化擷取。

因此，不同工具在「純文字擷取」與「結構化 Markdown」之間有極大差異。下列工具依其定位分成三類：**管線式解析器**、**VLM 解析器**、**純文字擷取器**。

```mermaid
graph TD
    A[PDF 學術論文] --> B{工具類型}
    B --> C[管線式解析器<br/>Marker / MinerU / Docling]
    B --> D[VLM 解析器<br/>olmOCR / Surya / Dolphin / Nougat]
    B --> E[純文字擷取器<br/>pdftotext / pdfplumber / PyMuPDF4LLM]
    C --> F[Markdown + LaTeX]
    D --> F
    E --> G[純文字 無數學式]
```

---

## 2. 管線式解析器

### 2.1 Marker（Datalab）

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/datalab-to/marker [^marker] |
| 星數 | 約 41.3k[^marker] |
| 授權 | 程式碼 Apache 2.0；模型權重為修改版 OpenRAIL-M（研究／個人／年營收低於 500 萬美元之新創免費）[^marker] |
| 語言 | Python |
| GPU | 非必要（有 CPU 模式） |

**特點**：採用混合架構，乾淨文字走快速 CPU 管線，複雜頁面（數學式、CJK、掃描頁）才路由至 Surya 2.5 VLM。提供四種模式：`no_ocr`（CPU，57 頁/秒）、`fast`（CPU/MPS，23.6 頁/秒）、`balanced`（GPU+CPU 混合，16.9 頁/秒）、`vllm`（全 GPU，4.5 頁/秒）[^marker]。

**學術論文適用性**：極佳。原生支援行內 LaTeX 數學式、表格、參考文獻；在 olmOCR-bench 上達 85.6、OmniParseBench 上達 80.5（balanced 模式）[^marker]。

**限制**：模型權重對大型企業有非商業限制；GPU 推論需透過 Docker 部署。

### 2.2 MinerU（OpenDataLab／上海 AI 實驗室）

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/opendatalab/MinerU [^mineru] |
| 星數 | 約 85.3k[^mineru] |
| 授權 | MinerU Open Source License（Apache 2.0 加上額外條款：月活躍用戶 > 1 億或營收 > 2000 萬美元需商業授權）[^mineru] |
| 語言 | Python |
| GPU | 非必要（支援 CUDA 與 CPU ONNX） |

**特點**：文件解析器中星數最高者之一，自設計之初即針對 LLM／Agent／RAG 工作流。支援公式辨識、表格辨識、版面偵測、OCR，並修正 LaTeX 分隔符配對（如 `\left`/`\right`）[^mineru]。輸出格式含 Markdown、JSON、LaTeX。支援 Python SDK、HTTP API、WebUI、Docker。

**學術論文適用性**：極佳，對中英混合文件尤強。惟管線模式速度較慢（約 0.54 頁/秒）[^mineru]。

**限制**：授權含額外商業條款；相依套件較重。

### 2.3 Docling（IBM Research／LF AI & Data）

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/docling-project/docling [^docling] |
| 星數 | 約 72.1k[^docling] |
| 授權 | **MIT（完全寬鬆，含商用）**[^docling] |
| 語言 | Python |
| GPU | 非必要 |

**特點**：支援 25 種以上格式（PDF、DOCX、PPTX、XLSX、HTML、EPUB、LaTeX、Apple Pages 等），採統一的 `DoclingDocument` 表示法，並整合 LangChain、LlamaIndex、Crew AI、Haystack，支援 MCP server[^docling]。

**學術論文適用性**：良好。支援公式偵測與表格結構還原，但基準測試分數低於 Marker 與 MinerU（olmOCR-bench 約 50.3 vs Marker 的 76.0）[^marker]。

**限制**：速度較 Marker 慢（約 2.1 頁/秒）[^marker]；數學式處理不如 Nougat 或 Marker 精緻。

---

## 3. VLM 解析器（視覺語言模型）

### 3.1 olmOCR（Allen AI／AI2）

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/allenai/olmocr [^olmocr] |
| 星數 | 約 19.9k[^olmocr] |
| 授權 | **Apache 2.0（程式碼、模型、資料集全開放）**[^olmocr] |
| 語言 | Python |
| GPU | **必要**（7B 模型，需 12GB 以上 VRAM）[^olmocr] |

**特點**：以微調後的 Qwen2.5-VL-7B 為基礎，並以「單元測試獎勵」進行強化學習（GRPO）訓練：系統會渲染 LaTeX 並檢查視覺元素位置、驗證表格儲存格內容、檢查閱讀順序[^olmocr]。在 olmOCR-bench 上達 82.4（v0.4.0），arXiv 數學項達 84.9、多欄項達 83.7[^marker]。轉換成本約每百萬頁低於 200 美元[^olmocr]。

**學術論文適用性**：極佳，尤其在全開放授權中數學式品質最佳。

**限制**：表格擷取分數（47.7）低於 Marker／MinerU[^marker]；以英文為主；為大量批次處理設計，非單檔用途。

### 3.2 Surya（Datalab）

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/datalab-to/surya [^surya] |
| 星數 | 約 21.7k[^surya] |
| 授權 | 程式碼 Apache 2.0；模型權重修改版 OpenRAIL-M[^surya] |
| 語言 | Python |
| GPU | 建議（CPU/Apple Silicon 可透過 llama.cpp） |

**特點**：689M 參數 VLM，支援 90 種以上語言 OCR、版面分析、閱讀順序、表格辨識，並將行內數學以 KaTeX 相容 LaTeX 輸出於 `<math>...` 標籤中[^surya]。它同時是 Marker 的 VLM 後端。

**學術論文適用性**：極佳，具明確的 `Equation` 標籤偵測能力。

### 3.3 Nougat（Meta／Facebook Research）

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/facebookresearch/nougat [^nougat] |
| 星數 | 約 10.1k[^nougat] |
| 授權 | 程式碼 MIT；模型權重 **CC-BY-NC（禁止商用）**[^nougat] |
| 語言 | Python |
| GPU | 必要 |

**特點**：專為學術文件設計的視覺 Transformer（基於 Donut），以 arXiv 與 PMC 論文訓練，輸出 `.mmd`（Mathpix Markdown）格式[^nougat]。數學式與表格品質優異。

**限制**：**已停止維護**（最後重大更新為 2023 年）；僅支援英文／拉丁語系（中日俄文無效）；模型權重禁止商用；在非 arXiv 文件上常產生 `[MISSING_PAGE]` 錯誤[^nougat]。

### 3.4 Dolphin（ByteDance）

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/bytedance/Dolphin [^dolphin] |
| 星數 | 約 9.1k[^dolphin] |
| 授權 | MIT[^dolphin] |
| 語言 | Python |
| GPU | 必要（支援 vLLM、TensorRT-LLM） |

**特點**：文件影像解析 VLM（Dolphin-v2，3B 參數），採「先分析後解析」兩階段方法，輸出結構化 JSON 與 Markdown，具專用公式／程式碼解析，公式 CDM 分數達 87.63，在 OmniDocBench 上名列前茅[^dolphin]。

**學術論文適用性**：極佳，具完整閱讀順序預測與多欄處理。

### 3.5 其他值得注意的 VLM

| 工具 | 星數 | 授權 | 備註 |
|---|---|---|---|
| **PaddleOCR**（Baidu） | 約 94.6k[^paddle] | Apache 2.0[^paddle] | PP-StructureV3 支援 Markdown/JSON 輸出，100+ 語言，CJK 尤強；依賴 PaddlePaddle 框架 |
| **Chandra**（Datalab） | 約 3k+[^chandra] | Apache 2.0（程式碼） | Datalab 最精確的託管模型 |

---

## 4. 純文字擷取器（輕量、但無數學式）

### 4.1 PyMuPDF4LLM

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/pymupdf/pymupdf4llm [^pymupdf4llm] |
| 星數 | 約 2.3k[^pymupdf4llm] |
| 授權 | **AGPL-3.0**[^pymupdf4llm] |
| GPU | 不需要 |

**特點**：PyMuPDF 的輕量擴充，將 PDF 頁面轉為 Markdown／JSON／TXT，具基本版面分析與 LLM 分塊支援[^pymupdf4llm]。速度極快，適合數位原生 PDF。

**限制**：**不支援 LaTeX 數學式**；無 OCR；AGPL 授權對部分商用情境較嚴格[^pymupdf4llm]。

### 4.2 pdfplumber

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/jsvine/pdfplumber [^pdfplumber] |
| 星數 | 約 11.0k[^pdfplumber] |
| 授權 | **MIT**[^pdfplumber] |
| GPU | 不需要 |

**特點**：字元層級 PDF 解析，表格擷取能力強，可視覺化除錯（渲染邊界框）[^pdfplumber]。

**限制**：無 OCR、無數學式、無進階版面分析；僅適用機器生成（非掃描）PDF[^pdfplumber]。

### 4.3 Unstructured.io

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/Unstructured-IO/unstructured [^unstructured] |
| 星數 | 約 16.0k[^unstructured] |
| 授權 | Apache 2.0[^unstructured] |
| GPU | 選用（部分策略用 Tesseract，CPU 即可） |

**特點**：開源 ETL 工具，支援 65 種以上檔案類型，提供 `partition()` 自動偵測、分塊、嵌入與連接器，專為 RAG 管線設計[^unstructured]。

**限制**：**無原生 LaTeX／數學支援**；表格擷取較專門工具基本；開源版本準確度低於其付費 Transform API[^unstructured]。

### 4.4 microsoft/markitdown

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/microsoft/markitdown [^markitdown] |
| 星數 | 約 202.5k[^markitdown] |
| 授權 | MIT[^markitdown] |
| GPU | 不需要 |

**特點**：星數最高的通用轉換工具，支援 PDF、Office、HTML、EPUB、圖片、音訊等轉 Markdown[^markitdown]。

**限制**：內建 PDF 轉換器僅擷取純文字，**不處理數學式與版面**；多欄處理需仰賴選用的 Azure Document Intelligence（付費雲端）[^markitdown]。

### 4.5 命令列工具

| 工具 | 授權 | 備註 |
|---|---|---|
| **poppler（pdftotext）** | GPL-2.0+[^poppler] | 輸出線性純文字，無版面保留、無數學式，僅適合簡單擷取 |
| **LibreOffice** | MPL-2.0[^libreoffice] | 以 `--convert-to` 無頭模式轉檔；數學式若在 PDF 中為圖形則會遺失 |
| **pdfminer.six** | MIT[^pdfminer] | pdfplumber 的底層，較低階的建構積木 |

---

## 5. 參考文獻專用工具：GROBID

| 項目 | 內容 |
|---|---|
| GitHub | https://github.com/grobidOrg/grobid [^grobid] |
| 星數 | 約 5.3k[^grobid] |
| 授權 | Apache 2.0[^grobid] |
| 語言 | **Java** |
| GPU | 不需要 |

**特點**：學術 PDF 的書目資訊擷取黃金標準，可擷取標題、作者、機構、摘要、參考文獻、引用脈絡等，輸出 TEI/XML[^grobid]。被 Semantic Scholar、ResearchGate、HAL、scite.ai、CERN 採用，產能達每秒 10.6 份 PDF[^grobid]。

**限制**：**不是 Markdown 轉換器**，輸出為 TEI XML；無 LaTeX 數學式支援；以 Java 開發[^grobid]。建議與 VLM 工具併用（以 GROBID 的 XML 補足 Marker 的 Markdown 參考文獻結構）。

---

## 6. 綜合比較

### 6.1 功能對照

| 工具 | 星數 | 授權 | LaTeX 數學式 | 表格 | 多欄 | 參考文獻 | GPU | 定位 |
|---|---|---|---|---|---|---|---|---|
| **Marker** | 41.3k | Apache 2.0 + OpenRAIL-M | 極佳 | 極佳 | 極佳 | 良好 | 選用 | 全能首選 |
| **MinerU** | 85.3k | Apache 2.0 + 額外條款 | 極佳 | 極佳 | 良好 | 良好 | 選用 | RAG／CJK |
| **Docling** | 72.1k | **MIT** | 良好 | 極佳 | 良好 | 良好 | 選用 | 商用寬鬆、多格式 |
| **olmOCR** | 19.9k | **Apache 2.0** | 極佳 | 良好 | 極佳 | 良好 | 必要 | 全開放 VLM |
| **Nougat** | 10.1k | MIT + CC-BY-NC | 極佳 | 良好 | 尚可 | 尚可 | 必要 | 已停止維護 |
| **Dolphin** | 9.1k | MIT | 極佳 | 極佳 | 極佳 | 良好 | 必要 | 高效能 VLM |
| **Surya** | 21.7k | Apache 2.0 + OpenRAIL-M | 良好 | 極佳 | 極佳 | 良好 | 建議 | 版面分析引擎 |
| **PaddleOCR** | 94.6k | Apache 2.0 | 極佳 | 極佳 | 極佳 | 尚可 | 選用 | CJK、多語言 |
| **GROBID** | 5.3k | Apache 2.0 | 無 | 尚可 | 尚可 | **極佳** | 不需 | 書目擷取專用 |
| **PyMuPDF4LLM** | 2.3k | AGPL-3.0 | 無 | 基本 | 尚可 | 無 | 不需 | 快速、輕量 |
| **pdfplumber** | 11.0k | MIT | 無 | 良好 | 基本 | 無 | 不需 | 表格擷取 |
| **markitdown** | 202.5k | MIT | 無 | 基本 | 基本 | 無 | 不需 | 通用轉檔 |

> 星數為撰寫期間（2026-12-18）之近似值，會隨時間變動。

### 6.2 基準測試分數（olmOCR-bench，取自 Marker 2 部落格，2025-11）

| 工具／模式 | 總分 | arXiv 數學 | 表格 | 多欄 |
|---|---|---|---|---|
| Marker balanced | 76.0 | 83.9 | 73.4 | 76.6 |
| Marker fast | 66.6 | 23.4 | 69.0 | 76.0 |
| MinerU pipeline | 72.7 | — | — | — |
| Docling | 50.3 | — | — | — |
| olmOCR v0.4.0 | **82.4** | 84.9 | 47.7 | 83.7 |
| Chandra（Datalab 託管） | 85.8 | — | — | — |

[^benchmark]: 不同基準採不同指標；Marker 2 使用 OmniParseBench（16,288 項測試）與 olmOCR-bench（1,403 份 PDF），各項分數不宜直接跨方法比較。

```mermaid
xychart-beta
    title "olmOCR-bench 總分比較"
    x-axis ["Docling", "Marker fast", "MinerU", "Marker balanced", "olmOCR v0.4", "Chandra"]
    y-axis "分數" 0 --> 90
    bar [50.3, 66.6, 72.7, 76.0, 82.4, 85.8]
```

---

## 7. 依使用情境的建議

| 使用情境 | 建議工具 |
|---|---|
| **學術 PDF 轉 Markdown 最佳整體** | **Marker**（balanced 模式） |
| **數學式最佳（完全開放授權）** | **olmOCR** |
| **中英混合學術論文** | **MinerU** 或 **PaddleOCR** |
| **需 MIT 商用授權** | **Docling** |
| **參考文獻／書目擷取** | **GROBID**（與 Marker/olmOCR 併用） |
| **純 CPU、快速、輕量** | **Marker fast 模式** 或 **PyMuPDF4LLM** |
| **退化掃描頁最高準確度** | **Marker vllm 模式** 或 **Chandra**（託管） |
| **大量批次處理** | **olmOCR**（S3 工作佇列） |
| **低成本／API 導向** | **Zerox**[^zerox]（MIT，呼叫 GPT-4o／Gemini 等） |

**推薦組合**：對單篇學術論文，建議以 **Marker（balanced 模式）** 產出 Markdown 與 LaTeX 數學式，再以 **GROBID** 補強參考文獻的結構化欄位。

---

## 8. 來源批判性反思

- **基準分數的可比性**：各工具多使用自建或不同版本的基準（olmOCR-bench、OmniParseBench、OmniDocBench），分數受測試集與指標定義影響，跨工具比較需謹慎[^benchmark]。
- **星數的侷限**：星數反映關注度而非品質。例如 markitdown 星數極高（202.5k），但其 PDF 數學式與版面處理能力遠不如星數較低的 Marker[^markitdown][^marker]。反之，GROBID 星數較低（5.3k），卻在書目擷取領域是公認標準[^grobid]。
- **授權陷阱**：多數高效能工具（Marker、MinerU、Surya、Nougat）的**程式碼**寬鬆，但**模型權重**帶商業限制。若需完全商用自由，應優先考慮 **Docling（MIT）** 或 **olmOCR（Apache 2.0）**[^docling][^olmocr]。
- **維護狀態**：Nougat 已停止維護，雖仍可用但不建議新專案採用[^nougat]。
- **趨勢**：2025 年後，端對端 VLM 架構（olmOCR、Dolphin、Chandra）在準確度上已超越傳統管線，但計算成本較高；管線式工具（Marker）則以混合架構在速度與準確度間取得平衡[^marker]。

---

## 附註

[^marker]: Datalab. (n.d.). *Marker: Convert PDF to markdown with high accuracy*. GitHub. Retrieved 2026-12-18, from https://github.com/datalab-to/marker

[^mineru]: OpenDataLab. (n.d.). *MinerU: A high-quality tool for converting documents to markdown*. GitHub. Retrieved 2026-12-18, from https://github.com/opendatalab/MinerU

[^docling]: Docling Project. (n.d.). *Docling: Get your documents ready for gen AI*. GitHub. Retrieved 2026-12-18, from https://github.com/docling-project/docling

[^olmocr]: Allen Institute for AI. (n.d.). *olmOCR: Toolkit for linearizing PDFs for LLM datasets and training*. GitHub. Retrieved 2026-12-18, from https://github.com/allenai/olmocr

[^surya]: Datalab. (n.d.). *Surya: OCR, layout analysis, reading order, table recognition in 90+ languages*. GitHub. Retrieved 2026-12-18, from https://github.com/datalab-to/surya

[^nougat]: Meta Research. (n.d.). *Nougat: Neural Optical Understanding for Academic Documents*. GitHub. Retrieved 2026-12-18, from https://github.com/facebookresearch/nougat

[^dolphin]: ByteDance. (n.d.). *Dolphin: A document image parsing model*. GitHub. Retrieved 2026-12-18, from https://github.com/bytedance/Dolphin

[^paddle]: PaddlePaddle. (n.d.). *PaddleOCR: Awesome multilingual OCR toolkits*. GitHub. Retrieved 2026-12-18, from https://github.com/PaddlePaddle/PaddleOCR

[^chandra]: Datalab. (n.d.). *Chandra OCR*. Retrieved 2026-12-18, from https://www.datalab.to/

[^grobid]: GrobidOrg. (n.d.). *GROBID: A machine learning software for extracting information from scholarly documents*. GitHub. Retrieved 2026-12-18, from https://github.com/grobidOrg/grobid

[^pymupdf4llm]: Artifex Software. (n.d.). *PyMuPDF4LLM: Convert PDF to Markdown for LLM and RAG*. GitHub. Retrieved 2026-12-18, from https://github.com/pymupdf/pymupdf4llm

[^pdfplumber]: Singer-Vine, J. (n.d.). *pdfplumber: Plumb a PDF for detailed information about each text character*. GitHub. Retrieved 2026-12-18, from https://github.com/jsvine/pdfplumber

[^unstructured]: Unstructured.IO. (n.d.). *Unstructured: Open source libraries for ingesting and pre-processing documents*. GitHub. Retrieved 2026-12-18, from https://github.com/Unstructured-IO/unstructured

[^markitdown]: Microsoft. (n.d.). *MarkItDown: Python tool for converting files and office documents to Markdown*. GitHub. Retrieved 2026-12-18, from https://github.com/microsoft/markitdown

[^poppler]: Freedesktop.org. (n.d.). *Poppler: PDF rendering library*. Retrieved 2026-12-18, from https://poppler.freedesktop.org/

[^libreoffice]: The Document Foundation. (n.d.). *LibreOffice*. Retrieved 2026-12-18, from https://www.libreoffice.org/

[^pdfminer]: pdfminer.six contributors. (n.d.). *pdfminer.six: Community maintained fork of PDFMiner using only Python*. GitHub. Retrieved 2026-12-18, from https://github.com/pdfminer/pdfminer.six

[^zerox]: Omni AI. (n.d.). *Zerox: Convert documents to markdown using vision models*. GitHub. Retrieved 2026-12-18, from https://github.com/getomni-ai/zerox
