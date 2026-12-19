# Marker 安裝與使用指南：將 PDF 轉換為文字

## 1. 簡介

Marker 是由 Datalab 開發的開源文件轉換工具，能將 PDF、圖片、PPTX、DOCX、XLSX、HTML、EPUB 等格式轉換為結構化的 Markdown、JSON、HTML 或 Chunks 輸出[^readme]。GitHub 專案目前約有 41.3k 星[^github]，PyPI 套件名稱為 `marker-pdf`，最新版本為 2.2.1（2026-11-27 發布）[^pypi]。

其核心採用混合式流程：以處理程序內執行的 ONNX 模型（Indra OCR）搭配 GPU 加速的 Surya 2.5 VLM 進行 OCR 辨識，可保留表格、方程式（LaTeX）、圖片與程式碼區塊等版面結構[^readme]。

主要功能一覽：

| 功能 | 說明 |
|---|---|
| 輸入格式 | PDF、圖片、PPTX、DOCX、XLSX、HTML、EPUB |
| 輸出格式 | Markdown、JSON、HTML、Chunks（適合 RAG） |
| 語系支援 | 多語系（透過 Surya VLM） |
| 表格與表單 | 匯出為 HTML 表格、表單、方程式、行內數學式 |
| 圖片擷取 | 自動擷取並儲存文件中圖片 |
| 雜訊移除 | 移除頁首頁尾等版面雜訊 |
| LLM 增強 | 可選用 `--use_llm` 提升準確率 |
| 互動介面 | 內建網頁檢視器 `marker_gui` 與 API 伺服器 `marker_server` |

## 2. 系統需求

- **Python**：`>=3.10, <4`[^pypi]
- **PyTorch**：需另外依照 https://pytorch.org/get-started/locally/ 安裝[^readme]
- **硬體後端**：
  - **NVIDIA GPU**：需安裝 Docker 與 NVIDIA Container Toolkit，供 Surya VLM 推論伺服器（vLLM 後端）使用[^readme]
  - **CPU / Apple Silicon**：需 `llama-server` 執行檔（macOS 可用 `brew install llama.cpp`，其他平台自行下載 llama.cpp 發行檔）[^readme]
  - **純 CPU 模式**：使用 `--mode fast` 或 `--mode no_ocr` 時完全以處理程序內的 ONNX 模型執行，不需外部伺服器，也不需 GPU[^readme]

## 3. 安裝步驟

### 3.1 基礎安裝（PDF、圖片）

```bash
pip install marker-pdf
```

### 3.2 完整安裝（加入 PPTX、DOCX、XLSX、HTML、EPUB 支援）

```bash
pip install marker-pdf[full]
```

### 3.3 使用 uv 安裝（較快）

```bash
uv pip install marker-pdf[full]
```

### 3.4 推論後端前置安裝

NVIDIA GPU：

- 安裝 Docker 與 NVIDIA Container Toolkit[^readme]

CPU / Apple Silicon：

```bash
brew install llama.cpp
# 或從 https://github.com/ggml-org/llama.cpp/releases 下載發行檔
```

Surya 會於首次使用時自動啟動推論伺服器；也可透過環境變數指定既有伺服器[^readme]：

```bash
export SURYA_INFERENCE_URL=http://host:port/v1
```

## 4. 命令列使用

### 4.1 基本轉換

轉換單一檔案：

```bash
marker_single /path/to/file.pdf --output_dir ./output
```

批次轉換整個資料夾：

```bash
marker /path/to/input/folder --output_dir ./output
```

輸出到 stdout（不落地儲存）：

```bash
marker_single /path/to/file.pdf --stdout
```

### 4.2 指定輸出格式

```bash
marker_single /path/to/file.pdf --output_format markdown
marker_single /path/to/file.pdf --output_format json
marker_single /path/to/file.pdf --output_format html
marker_single /path/to/file.pdf --output_format chunks
```

### 4.3 頁面範圍

```bash
marker_single /path/to/file.pdf --page_range "0,5-10,20"
```

### 4.4 完整安裝後的批次轉換範例

```bash
marker ./docs --workers 4 --skip_existing --output_dir ./out
```

常用批次參數[^readme]：

| 參數 | 說明 |
|---|---|
| `--workers N` | 轉換工作數 |
| `--skip_existing` | 已有輸出的檔案略過（可續傳） |
| `--max_files N` | 最多轉換檔案數 |
| `--num_chunks N`、`--chunk_idx N` | 將檔案分片給多台機器處理 |
| `--disable_multiprocessing` | 單一處理程序模式 |

### 4.5 轉換模式

| 模式 | 硬體 | 吞吐量 | 適用情境 |
|---|---|---|---|
| `--mode no_ocr` | 純 CPU | 57.0 頁/秒 | 僅有文字圖層的數位 PDF，追求最高速度 |
| `--mode fast`（CPU/MPS 預設） | CPU / MPS | 23.6 頁/秒 | 筆電、CI、無 GPU 環境 |
| `--mode balanced`（GPU 預設） | GPU + CPU | 16.9 頁/秒 | 混合型正式工作負載 |
| `--mode vllm` | GPU | 4.5 頁/秒 | 劣化掃描檔或手寫內容的最高精度 |

### 4.6 OCR 相關選項

- `--force_ocr`：強制對所有頁面進行 OCR[^readme]
- `--disable_ocr`：不呼叫 VLM，僅擷取 PDF 文字圖層[^readme]
- `--strip_existing_ocr`：移除既有 OCR 文字，改用 Surya 重新辨識[^readme]

### 4.7 圖片與頁首頁尾處理

- `--disable_image_extraction`：不擷取 PDF 內的圖片[^readme]
- `--keep_headers_footers`：保留頁首頁尾，不移除[^readme]

### 4.8 其他常用選項

| 選項 | 說明 |
|---|---|
| `--use_llm` | 使用 LLM 提升準確率 |
| `--llm_service` | 指定 LLM 服務（預設 Gemini） |
| `--redo_inline_math` | 最高品質行內數學式（需搭配 `--use_llm`） |
| `--paginate_output` | 輸出含頁碼分隔標記 |
| `--debug` | 除錯模式，儲存版面圖與除錯 JSON |
| `--config_json PATH` | 載入 JSON 設定檔 |
| `--processors TEXT` | 覆寫預設處理器（逗號分隔模組路徑） |
| `--converter_cls` | 指定轉換器，如 `marker.converters.pdf.PdfConverter` 或 `marker.converters.table.TableConverter` |
| `--keep_server` | 指令結束後保留推論伺服器 |

### 4.9 LLM 增強服務

| 服務 | CLI 參數 | 必要設定 |
|---|---|---|
| Gemini（預設） | `--use_llm` | `--gemini_api_key` 或 `GOOGLE_API_KEY` |
| Google Vertex | `--llm_service=marker.services.vertex.GoogleVertexService` | `--vertex_project_id` |
| Ollama | `--llm_service=marker.services.ollama.OllamaService` | `--ollama_base_url`、`--ollama_model` |
| Claude | `--llm_service=marker.services.claude.ClaudeService` | `--claude_api_key`、`--claude_model_name` |
| OpenAI | `--llm_service=marker.services.openai.OpenAIService` | `--openai_api_key`、`--openai_model`、`--openai_base_url` |
| Azure OpenAI | `--llm_service=marker.services.azure_openai.AzureOpenAIService` | `--azure_endpoint`、`--azure_api_key`、`--deployment_name` |
| OpenRouter | `--llm_service=marker.services.openrouter.OpenRouterService` | `--openrouter_api_key`、`--openrouter_model`、`--openrouter_base_url` |

### 4.10 互動介面與 API 伺服器

```bash
# 網頁檢視器
marker_gui --port 8000

# API 伺服器
pip install -U uvicorn fastapi python-multipart
marker_server --port 8001
```

## 5. Python API 使用

### 5.1 基本轉換

```python
from marker.converters.pdf import PdfConverter
from marker.models import create_model_dict
from marker.output import text_from_rendered

converter = PdfConverter(
    artifact_dict=create_model_dict(),
)
rendered = converter("FILEPATH")
text, _, images = text_from_rendered(rendered)
```

### 5.2 自訂設定

```python
from marker.converters.pdf import PdfConverter
from marker.models import create_model_dict
from marker.config.parser import ConfigParser

config = {"output_format": "json"}
config_parser = ConfigParser(config)

converter = PdfConverter(
    config=config_parser.generate_config_dict(),
    artifact_dict=create_model_dict(),
    processor_list=config_parser.get_processors(),
    renderer=config_parser.get_renderer(),
    llm_service=config_parser.get_llm_service()
)
rendered = converter("FILEPATH")
```

### 5.3 擷取特定區塊類型（例如表單）

```python
from marker.converters.pdf import PdfConverter
from marker.models import create_model_dict
from marker.schema import BlockTypes

converter = PdfConverter(artifact_dict=create_model_dict())
document = converter.build_document("FILEPATH")
forms = document.contained_blocks((BlockTypes.Form,))
```

### 5.4 表格轉換器與 OCR 轉換器

```python
from marker.converters.table import TableConverter
from marker.models import create_model_dict
from marker.output import text_from_rendered

converter = TableConverter(artifact_dict=create_model_dict())
rendered = converter("FILEPATH")
text, _, images = text_from_rendered(rendered)
```

```python
from marker.converters.ocr import OCRConverter
from marker.models import create_model_dict

converter = OCRConverter(artifact_dict=create_model_dict())
rendered = converter("FILEPATH")
```

## 6. 輸出格式說明

- **Markdown**：圖片連結（圖片儲存於同目錄）、格式化表格、以 `$$` 包覆的 LaTeX 方程式、以三重反引號包覆的程式碼、註腳上標[^readme]
- **HTML**：以 `<img>` 顯示圖片、以 `<math>` 顯示方程式、以 `<pre>` 顯示程式碼[^readme]
- **JSON**：樹狀結構，頁面 → 區塊階層；區塊包含 `id`、`block_type`、`html`、`polygon`、`children`、`section_hierarchy`、`images`（base64）等鍵[^readme]
- **Chunks**：扁平清單，每個區塊含完整 HTML，適合 RAG 切塊[^readme]
- **Metadata**：所有格式皆含 `table_of_contents` 與 `page_stats`[^readme]

## 7. 環境變數

| 變數 | 說明 |
|---|---|
| `SURYA_INFERENCE_URL` | 指向已啟動的推論伺服器，如 `http://host:port/v1` |
| `SURYA_INFERENCE_BACKEND` | `vllm`（NVIDIA GPU）或 `llamacpp`（CPU / Apple Silicon） |
| `SURYA_INFERENCE_PARALLEL` | 對伺服器的並行請求數（預設自動調整） |
| `SURYA_INFERENCE_KEEP_ALIVE` | 指令間保持伺服器存活 |
| `VLLM_GPUS` | VLM 伺服器使用的 GPU 編號 |
| `TORCH_DEVICE` | 強制小型本地模型使用指定 torch 裝置 |
| `GOOGLE_API_KEY` | Gemini API 金鑰（`--use_llm` 預設服務） |
| `OPENROUTER_API_KEY` | OpenRouter API 金鑰 |

## 8. 授權條款

- **程式碼知財**：Apache 2.0，允許商業使用[^readme]
- **模型權重**：Modified AI Pubs Open Rail-M，研究與個人使用免費；新創公司資金或營收未達 500 萬美元可免費使用，超過則需購買商業授權[^readme]

## 9. 決策流程示意

```mermaid
flowchart TD
    A[開始：安裝 marker-pdf] --> B{是否需要處理非 PDF 格式？}
    B -- 是 --> C[pip install marker-pdf full]
    B -- 否 --> D[pip install marker-pdf]
    C --> E{是否有 NVIDIA GPU？}
    D --> E
    E -- 是 --> F[安裝 Docker 與 NVIDIA Container Toolkit]
    E -- 否 --> G{是否需高精度 OCR？}
    G -- 否，純文字 PDF --> H[使用 --mode no_ocr]
    G -- 是 --> I[安裝 llama.cpp 提供 llama-server]
    F --> J[使用 --mode balanced 或 --mode vllm]
    I --> K[使用 --mode fast]
    H --> L[執行 marker_single 或 marker]
    J --> L
    K --> L
    L --> M[取得 Markdown / JSON / HTML / Chunks]
```

## 參考資料

[^github]: Datalab. (n.d.). *marker* [GitHub repository]. Retrieved 2026-12-18, from https://github.com/datalab-to/marker

[^readme]: Datalab. (n.d.). *marker README* [README file]. Retrieved 2026-12-18, from https://raw.githubusercontent.com/datalab-to/marker/master/README.md

[^pypi]: Datalab. (2026-11-27). *marker-pdf 2.2.1* [Python Package Index]. Retrieved 2026-12-18, from https://pypi.org/project/marker-pdf/
