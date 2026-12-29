# LiteParse 安裝與使用指南

## 摘要

LiteParse 是 LlamaIndex（run-llama）推出的獨立開源 PDF 解析工具，以 Rust 撰寫，強調「快速、輕量」的純本地解析：透過 PDFium 擷取文字與版面，提供精確的文字邊界框（bounding boxes），並支援 Markdown、JSON、純文字與頁面截圖輸出，不需要雲端或 LLM 服務即可運作[^repo]。專案在 GitHub 上約有 13.8k 星、995 個 fork，核心授權為 Apache 2.0[^repo]。目前最新版本為 2.26.0（2026-12-17 發布），Python、Node.js、Rust 與 WASM 套件同步釋出[^releases]。

對於複雜文件（密集表格、多欄版面、圖表、手寫或掃描檔），官方建議改用其兄弟產品 LlamaParse（雲端服務）[^repo]。

## 專案定位與功能

- **快速文字解析**：透過 PDFium 做空間文字解析，每頁約 2–5 毫秒[^repo]。
- **彈性 OCR 系統**：
  - 內建 Tesseract，免額外設定，隨函式庫一起提供[^repo]。
  - OCRia-nano（需另行下載）：LiteParse 自有的輕量 CPU 模型，包含行偵測器、腳本路由器、四個 `h=48` 辨識器，以及具軸向表格注意力的多模態 LayoutNet；以 `lit models pull ocria-nano` 取得[^repo]。其論文標題標示為 8.1M 參數模型[^arxiv]。
  - HTTP OCR 伺服器：可接入 EasyOCR、PaddleOCR 或自訂服務[^repo]。
- **複雜度偵測**：用低成本方式先判斷文件是否需要 OCR 或更重的解析[^repo]。
- **截圖產生**：輸出高品質頁面 PNG，供 LLM agent 使用[^repo]。
- **多種輸出格式**：Markdown、JSON、Text，皆可附邊界框；Markdown 支援標題、表格、清單、圖片與連結[^repo]。
- **多語言介面**：Rust、Node.js/TypeScript、Python，以及瀏覽器（WASM）[^repo]。
- **Worker Pool 模式**（Python 與 Node.js）：常駐 worker 行程做真正平行處理，並可設定單次解析逾時[^repo]。
- **跨平台**：Linux、macOS（Intel/ARM）、Windows[^repo]。
- **進階擷取**：書籤大綱、向量圖形、標記式 PDF 結構樹、版面區塊分類、註解與 AcroForm 表單欄位、內嵌圖片、文件中繼資料[^repo]。

## 授權與版本

- 核心函式庫：**Apache 2.0**[^repo]。
- OCRia-nano 模型權重：另行以 **modified OpenRAIL** 授權釋出，非 Apache 2.0[^modelcard]。
- 版本對照（2.26.0，2026-12-17）[^releases][^pypi][^npm][^npmwasm]：

| 套件 | 版本 |
|---|---|
| Crates 與 CLI | crates-v2.26.0 |
| Python（PyPI） | liteparse 2.26.0 |
| Node.js（npm） | @llamaindex/liteparse 2.26.0 |
| WASM（npm） | @llamaindex/liteparse-wasm 2.26.0 |

OCRia-nano 模型版本為 v1.5.2（於 v2.26.0 更新）[^releases]。

## 安裝方式

### Node.js / TypeScript（全域 CLI）

```bash
npm i -g @llamaindex/liteparse
```

### Python（全域 CLI 與函式庫）

```bash
pip install liteparse
```

Python 需求：Python >= 3.10，無執行期 PyPI 相依套件（原生二進位檔自帶）[^pypi]。

### Rust（CLI 與函式庫）

```bash
cargo install liteparse    # CLI
cargo add liteparse        # 函式庫相依
```

### 瀏覽器（WASM）

```bash
npm i @llamaindex/liteparse-wasm
```

WASM 套件**不包含** `lit` CLI[^repo]。

### Agent Skill

```bash
npx skills add run-llama/llamaparse-agent-skills --skill liteparse
```

### 系統相依

- **LibreOffice**：用於轉換 Office 文件（DOCX、PPTX、XLSX 等）。macOS 可 `brew install --cask libreoffice`，Ubuntu 可 `apt-get install libreoffice`，Windows 可 `choco install libreoffice-fresh`[^docs_getting][^repo]。
- 自 v2.8.0 起，轉換圖片不再需要 ImageMagick[^repo]。

## 支援的輸入與輸出

### 輸入格式

| 類型 | 處理方式 |
|---|---|
| PDF | 原生（PDFium） |
| DOCX、DOC、DOCM、ODT、RTF、PAGES | LibreOffice 轉換 |
| PPTX、PPT、PPTM、ODP、KEY | LibreOffice 轉換 |
| XLSX、XLS、XLSM、ODS、CSV、TSV、NUMBERS | LibreOffice 轉換 |
| PNG、JPG、JPEG、GIF、BMP、TIFF、WEBP、SVG | 原生（Rust 圖片套件與 resvg/usvg） |

### 輸出格式

| 格式 | 說明 |
|---|---|
| Text | 保留版面的原始文字 |
| JSON | 結構化文字加邊界框，可選擇性附加擷取資訊 |
| Markdown | 結構化 Markdown（標題、表格、清單、圖片、連結） |
| Screenshots（PNG） | 高品質頁面點陣圖 |

JSON 輸出一定會包含 `outline` 陣列（已解析的 PDF 書籤，1-based `level`、`title`、0-based `page_index`，可選 `y_pdf`）[^repo]。

## 架構與處理流程

專案為 Rust workspace[^repo]：

```
crates/
├── liteparse/          # 核心函式庫與 CLI 執行檔
├── liteparse-napi/     # Node.js 繫結（napi-rs）
├── liteparse-python/   # Python 繫結（PyO3）
├── liteparse-wasm/     # WASM 繫結（wasm-bindgen）
├── pdfium/             # PDFium Rust 包裝
└── pdfium-sys/         # PDFium FFI 繫結
packages/
├── node/               # npm 套件（TS 包裝 + 原生二進位）
├── python/             # PyPI 套件（Python 包裝 + 原生二進位）
└── wasm/               # WASM npm 套件
```

處理管線如下[^repo]：

```mermaid
flowchart LR
  A[輸入檔] --> B{類型}
  B -->|PDF| C[PDFium 原生擷取]
  B -->|Office 文件| D[LibreOffice 轉換]
  B -->|圖片| E[Rust 圖片/reSVG 轉換]
  D --> C
  E --> C
  C --> F[選擇性 OCR]
  F --> G[原生文字 + OCR 合併]
  G --> H[格線投影與版面重建]
  H --> I[輸出：JSON / Text / Markdown / Screenshots]
  I --> J[語言繫結：Node.js / Python / WASM / CLI]
```

## CLI 使用

無論用 npm、pip 或 cargo 安裝，CLI 都相同，執行檔為 `lit`[^cliref]。

### `lit parse`：解析單一文件

```bash
lit parse [OPTIONS] <file>

# 基本解析
lit parse document.pdf

# 解析為 Markdown
lit parse document.pdf --format markdown -o output.md

# 解析為含邊界框的 JSON
lit parse document.pdf --format json -o output.json

# 指定頁面
lit parse document.pdf --target-pages "1-5,10,15-20"

# 停用 OCR
lit parse document.pdf --no-ocr

# 在 JSON 中擷取向常圖形
lit parse document.pdf --format json --extract-vector-graphics

# 擷取文字中繼資料
lit parse document.pdf --format json --extract-text-metadata

# 擷取註解
lit parse document.pdf --format json --extract-annotations

# 擷取 AcroForm 欄位
lit parse document.pdf --format json --extract-form-fields

# 擷取版面區塊（含邊界框）
lit parse document.pdf --format json --extract-blocks

# 擷取標記式 PDF 結構樹
lit parse document.pdf --format json --extract-structure-tree

# 將內嵌圖片輸出到磁碟
lit parse document.pdf --format markdown --image-mode embed --extract-images --image-output-dir ./images

# 透過 stdin 解析遠端 PDF
curl -sL https://example.com/report.pdf | lit parse -

# 擷取文件中繼資料（日期、PDF 版本、XMP）
lit parse document.pdf --format json --extract-document-metadata

# 擷取每頁內容邊界
lit parse document.pdf --format json --extract-content-bounds

# 擷取 XFA 表單封包
lit parse document.pdf --format json --extract-xfa-packets

# 在 JSON 中加入複雜度訊號
lit parse document.pdf --format json --complexity

# 使用 OCRia-nano
lit models pull ocria-nano
lit parse scan.pdf

# 單次改用 Tesseract
lit parse scan.pdf --ocr-backend tesseract
```

### `lit parse` 常用選項

| 選項 | 說明 | 預設值 |
|---|---|---|
| `-o, --output <file>` | 輸出檔案路徑 | stdout |
| `--format <format>` | 輸出格式：`json`、`text`、`markdown` | `text` |
| `--no-ocr` | 停用 OCR | — |
| `--ocr-language <lang>` | OCR 語言（Tesseract 格式） | `eng` |
| `--ocr-server-url <url>` | HTTP OCR 伺服器 URL | — |
| `--ocr-backend <engine>` | 內建 OCR：`tesseract` 或 `ocria-nano` | 已下載 ocria-nano 則用它，否則用 tesseract |
| `--tessdata-path <path>` | tessdata 目錄路徑 | — |
| `--max-pages <n>` | 最大解析頁數 | `1000` |
| `--target-pages <pages>` | 指定頁面（如 `"1-5,10,15-20"`） | 全部 |
| `--dpi <dpi>` | 渲染 DPI | ocria-nano 為 `250`，否則 `150` |
| `--table-model <file>` | 表格／版面模型權重檔 | 已安裝 ocria-nano 套件中的 |
| `--image-mode <mode>` | Markdown 圖片處理：`off`、`placeholder`、`embed` | `placeholder` |
| `--image-output-dir <dir>` | 寫出擷取圖片；需搭配 `--extract-images` | — |
| `--extract-images` | 擷取內嵌圖片位元組與中繼資料 | off |
| `--extract-vector-graphics` | 含頁面向量圖形與合併的水平／垂直線 | off |
| `--extract-text-metadata` | 含豐富 PDF 文字中繼資料 | off |
| `--extract-annotations` | 含 PDF 註解 | off |
| `--extract-form-fields` | 含 AcroForm 元件欄位與值 | off |
| `--extract-structure-tree` | 含標記式 PDF 邏輯結構 | off |
| `--extract-blocks` | 含分類後的版面區塊與邊界框 | off |
| `--extract-content-bounds` | 加入每頁內容邊界框 | off |
| `--extract-xfa-packets` | 加入原始 XFA 封包 | off |
| `--no-links` | 連結改為純文字，不輸出 `[text](url)` | off |
| `--keep-headers-footers` | 在 Markdown 保留頁首／頁尾 | off |
| `--keep-clipped-text` | 保留被裁切隱藏的文字 | off |
| `--preserve-small-text` | 保留極小文字 | off |
| `--password <password>` | 加密文件密碼 | — |
| `--num-workers <n>` | 並行 OCR worker 數 | CPU 核心數 - 1 |
| `-q, --quiet` | 抑制進度輸出 | — |

### `lit batch-parse`：批次解析目錄

```bash
lit batch-parse [OPTIONS] <input-dir> <output-dir>

# 解析所有支援的檔案
lit batch-parse ./documents ./output

# 遞迴且只解析 PDF
lit batch-parse ./documents ./output --recursive --extension ".pdf"

# JSON 輸出且停用 OCR
lit batch-parse ./documents ./output --format json --no-ocr
```

`batch-parse` 不支援 `--target-pages`、`--preserve-small-text`、`--image-mode`、`--image-output-dir`、`--no-links`、`--keep-headers-footers`[^cliref]。

### `lit screenshot`：產生頁面影像

```bash
lit screenshot [OPTIONS] <file>

# 全部頁面
lit screenshot document.pdf -o ./screenshots

# 指定頁面並以高 DPI 輸出
lit screenshot document.pdf --target-pages "1,3,5" --dpi 300 -o ./screenshots
```

選項：`-o, --output-dir`（預設 `./screenshots`）、`--target-pages`、`--dpi`（預設 `150`）、`--password`、`-q`[^cliref]。

### `lit is-complex`：檢查文件複雜度

```bash
lit is-complex [OPTIONS] <file>

# 印出判定與逐頁 JSON
lit is-complex document.pdf

# 當作 shell 判斷條件
lit is-complex document.pdf --quiet && lit parse document.pdf --no-ocr

# 列出需要 OCR 的頁面
lit is-complex document.pdf --compact | jq '[.[] | select(.needs_ocr) | .page_number]'
```

會把逐頁 JSON 印到 stdout、判定印到 stderr；只要有任何一頁需要 OCR 就以非零值結束。每頁包含 `needs_ocr` 與 `reasons` 清單（`scanned`、`no-text`、`sparse-text`、`embedded-images`、`garbled`、`vector-text`、`annotation-text`）[^cliref]。

### `lit models`：管理模型套件

```bash
lit models pull ocria-nano            # 下載並驗證（模型 + ONNX Runtime）
lit models pull ocria-nano --from dir # 從本機目錄安裝
lit models list                       # 顯示已安裝套件
lit models rm ocria-nano              # 移除
```

目前唯一的套件是 `ocria-nano`（v1.5.2）；已是最新且完整時重複 pull 不會有動作，升級時會並存安裝並在驗證後才切換[^ocria]。

## 函式庫 API 使用

### Python

```python
from liteparse import LiteParse

# 基本解析
parser = LiteParse()
result = parser.parse("document.pdf")
print(result.text)
print(f"Source document pages: {result.total_pages}")

# 逐頁資料
for page in result.pages:
    print(f"Page {page.page_num}: {len(page.text_items)} text items")

# 設定
parser = LiteParse(
    ocr_enabled=True,                  # 啟用 OCR（預設 True）
    ocr_language="eng",                # Tesseract 語言代碼
    ocr_server_url=None,               # HTTP OCR 伺服器 URL（選用）
    ocr_backend=None,                  # "tesseract" | "ocria-nano"
    tessdata_path=None,                # tessdata 目錄路徑
    max_pages=1000,                    # 最大解析頁數
    target_pages="1-5,10",             # 指定頁面（選用）
    extract_screenshots=False,         # 回傳頁面 PNG 位元組
    continue_on_page_error=False,      # 跳過錯誤頁面並回傳 page_errors
    dpi=150,                           # 渲染 DPI
    output_format="json",              # "json" | "text" | "markdown"
    image_mode="placeholder",          # "placeholder" | "off" | "embed"
    extract_images=True,               # 擷取圖片位元組與中繼資料
    image_output_dir="./images",       # 將圖片寫到磁碟
    extract_links=True,                # 在 Markdown 渲染 [text](url)
    keep_headers_footers=False,        # 保留頁首／頁尾
    keep_clipped_text=False,           # 保留被裁切文字
    extract_vector_graphics=False,     # 每頁擷取圖形與線條
    extract_annotations=False,         # 含頁面註解
    extract_form_fields=False,         # 含 AcroForm 欄位
    extract_structure_tree=False,      # 含標記式 PDF 邏輯結構
    preserve_very_small_text=False,    # 保留極小文字
    extract_text_metadata=False,       # MCID、字型度量、顏色
    password=None,                     # 受保護文件密碼
    quiet=False,                       # 抑制進度輸出
    num_workers=4,                     # 並行 OCR worker
)

# Markdown 輸出
parser = LiteParse(
    output_format="markdown",
    image_mode="placeholder",
    extract_links=True,
)
result = parser.parse("document.pdf")
print(result.text)  # 渲染後的 Markdown

# 從位元組解析
with open("document.pdf", "rb") as f:
    result = parser.parse(f.read())

# PDF 書籤
result = LiteParse(ocr_enabled=False).parse("document.pdf")
for entry in result.outline:
    print("  " * (entry.level - 1), entry.title, "page", entry.page_index + 1)

# OCRia-nano 設定
from liteparse import LiteParse, models

models.pull("ocria-nano")  # 一次
result = LiteParse(ocr_backend="ocria-nano").parse("scan.pdf")
models.list()              # 已安裝套件
models.rm("ocria-nano")    # 移除

# Worker pool 與硬性逾時
from liteparse import LiteParse, ParseTimeoutError

parser = LiteParse(pool_size=4, parse_timeout=15)
parser.warm_up()  # 選用：預先初始化 worker
try:
    result = parser.parse("document.pdf")
except ParseTimeoutError as e:
    print(f"killed rogue document: {e.source} (deadline {e.timeout}s)")
parser.close()  # 或使用 `with LiteParse(...) as parser:`

# 截圖
screenshots = parser.screenshot("document.pdf", page_numbers=[1, 2, 3])
for s in screenshots:
    print(f"Page {s.page_num}: {s.width}x{s.height}")
    # s.image_bytes 含 PNG 資料
```

### Node.js / TypeScript

```typescript
import { LiteParse } from "@llamaindex/liteparse";

// 基本解析
const parser = new LiteParse({ ocrEnabled: true });
const result = await parser.parse("document.pdf");
console.log(result.text);

// 逐頁資料
for (const page of result.pages) {
  console.log(`Page ${page.pageNum}: ${page.textItems.length} text items`);
}

// 含邊界框的 JSON 輸出
const parserJson = new LiteParse({ outputFormat: "json" });
const resultJson = await parserJson.parse("document.pdf");
for (const page of resultJson.pages) {
  for (const item of page.textItems) {
    console.log(`[${item.x}, ${item.y}] ${item.width}×${item.height} "${item.text}"`);
  }
}

// Markdown 輸出
const parserMd = new LiteParse({
  outputFormat: "markdown",   // "json" | "text" | "markdown"
  imageMode: "placeholder",   // "placeholder" | "off" | "embed"
  extractLinks: true,         // 渲染 [text](url) 連結語法
});
const resultMd = await parserMd.parse("document.pdf");
console.log(resultMd.text); // 渲染後的 Markdown

// 設定
const parserCfg = new LiteParse({
  ocrEnabled: true,
  ocrServerUrl: "http://localhost:8828/ocr",
  ocrLanguage: "fra",
  dpi: 300,
  outputFormat: "json",
  targetPages: "1-10",
  password: "secret",
});

// Buffer / Uint8Array 輸入
import { readFile } from "fs/promises";
const pdfBytes = await readFile("document.pdf");
const result2 = await new LiteParse().parse(pdfBytes);

// 從 HTTP 回應解析
const response = await fetch("https://example.com/document.pdf");
const buffer = Buffer.from(await response.arrayBuffer());
const result3 = await new LiteParse().parse(buffer);

// 截圖
const screenshots = await parser.screenshot("document.pdf");
for (const shot of screenshots) {
  console.log(`Page ${shot.pageNum}: ${shot.width}x${shot.height}`);
  // shot.imageBuffer 含原始 PNG 資料
}

// 指定頁面
const shots = await parser.screenshot("document.pdf", [1, 2, 3]);

// OCRia-nano
import { LiteParse, models } from "@llamaindex/liteparse";
await models.pull("ocria-nano"); // 一次
const result4 = await new LiteParse({ ocrBackend: "ocria-nano" }).parse("scan.pdf");
```

### Rust

`Cargo.toml`：

```toml
[dependencies]
liteparse = "2"
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

```rust
use liteparse::{LiteParse, LiteParseConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 基本解析
    let parser = LiteParse::new(LiteParseConfig::default());
    let result = parser.parse("document.pdf").await?;
    println!("{}", result.text);

    // 逐頁資料
    for page in &result.pages {
        println!("Page {}: {} text items", page.page_number, page.text_items.len());
    }

    // 設定
    use liteparse::{LiteParse, LiteParseConfig, OutputFormat};
    use liteparse::config::ImageMode;

    let config = LiteParseConfig {
        ocr_enabled: true,
        ocr_language: "fra".to_string(),
        dpi: 300.0,
        target_pages: Some("1-10".to_string()),
        output_format: OutputFormat::Json,
        password: Some("secret".to_string()),
        ..Default::default()
    };
    let parser = LiteParse::new(config);

    // Markdown 輸出
    let config = LiteParseConfig {
        output_format: OutputFormat::Markdown,
        image_mode: ImageMode::Placeholder,
        extract_links: true,
        ..Default::default()
    };
    let result = LiteParse::new(config).parse("document.pdf").await?;
    println!("{}", result.text);

    // 從位元組解析
    use liteparse::types::PdfInput;
    let pdf_bytes = std::fs::read("document.pdf")?;
    let result = parser.parse_input(PdfInput::Bytes(pdf_bytes)).await?;

    // 截圖
    let screenshots = parser.screenshot("document.pdf", None).await?;
    for shot in &screenshots {
        println!("Page {}: {}x{}", shot.page_num, shot.width, shot.height);
    }

    // 自訂 OCR 引擎
    use liteparse::ocr::OcrEngine;
    use std::sync::Arc;
    let parser = LiteParse::new(Default::default())
        .with_ocr_engine(Arc::new(my_engine));

    Ok(())
}
```

Rust Cargo features[^repo]：

| Feature | 預設 | 說明 |
|---|---|---|
| `tesseract` | 是 | 內建 Tesseract OCR（`tesseract-rs`） |
| `oar-ocr` | 否 | 透過 `oar-ocr` 使用原生 ONNX OCR |
| `oar-ocr-auto-download` | 否 | 驗證式下載並快取 OAR 模型檔 |
| `oar-ocr-{cuda,tensorrt,directml,coreml,webgpu,openvino}` | 否 | ONNX Runtime 執行提供者 |

### 瀏覽器（WASM）

```typescript
import init, { LiteParse } from "@llamaindex/liteparse-wasm";

// 初始化 WASM 模組（只需一次）
await init();

const parser = new LiteParse({ ocrEnabled: false });

// 傳入 Uint8Array
const bytes = new Uint8Array(await file.arrayBuffer());
const result = await parser.parse(bytes);

console.log(result.text);          // 完整文件文字
console.log(result.pages[0]);      // 每頁項目與邊界框

// 設定
const parserCfg = new LiteParse({
  ocrEnabled: true,
  ocrLanguage: "fra",
  dpi: 300,
  outputFormat: "json",
  targetPages: "1-10",
  maxPages: 100,
  password: "secret",
  quiet: false,
});

// 瀏覽器中的 Markdown 輸出
const parserMd = new LiteParse({ outputFormat: "markdown" });
const resultMd = await parserMd.parse(bytes);
console.log(resultMd.text);

// WASM 中的 OCRia-nano
import init, { LiteParse, OcriaNano } from "@llamaindex/liteparse-wasm";
await init();

const ocria = await OcriaNano.fromUrl(); // 從 Hugging Face 下載
const parserOcria = LiteParse.withOcriaNano(
  { ocrEnabled: true, outputFormat: "markdown" },
  ocria
);
const resultOcria = await parserOcria.parse(bytes);

// 精簡設定（約 7 MB 模型）
const ocriaSmall = await OcriaNano.fromUrl({ scripts: ["latin"], layout: false });
```

注意：輸入必須是 `Uint8Array`（不支援檔案路徑）；原生 Tesseract 與 HTTP OCR 後端在瀏覽器中不可用，需自行提供具備 `recognize` 方法的 JS 端 `ocrEngine`[^repo]。

## 環境變數

| 變數 | 說明 |
|---|---|
| `TESSDATA_PREFIX` | Tesseract `.traineddata` 檔目錄路徑 |
| `LITEPARSE_MODEL_DIR` | 模型套件目錄（預設 `~/.cache/liteparse/models`；Windows 為 `%LOCALAPPDATA%\liteparse\models`） |
| `ORT_DYLIB_PATH` | 自訂 ONNX Runtime 共享函式庫路徑 |
| `HF_TOKEN` | Hugging Face token（私有模型鏡像用） |

## 注意事項與限制

1. **圖表分數接近零**：在無模型的比較中，沒有任何工具能重建圖表資料[^repo]。
2. **掃描頁面的數學式為 0%**：LiteParse 透過讀取 PDF 內嵌字型把數學式轉成 LaTeX，掃描頁面沒有字型，因此無法辨識（`old_scans_math = 0.0%`）[^repo]。
3. **PDFium 非執行緒安全**：行程內的解析會在行程全域鎖上序列化；高吞吐量請用 Worker Pool 模式（`pool_size` / `parse_timeout`）[^repo]。
4. **OCRia-nano 模型未隨包附帶**：需另外 `lit models pull ocria-nano`，且授權為 modified OpenRAIL，非 Apache 2.0[^repo][^modelcard]。
5. **WASM 限制**：無檔案路徑，輸入需為 `Uint8Array`；無原生 Tesseract 與 HTTP OCR；`extract_document_metadata` 的 XMP 在 WASM 中略過[^repo]。
6. **Markdown 品質依文件而異**：官方表示重建品質隨文件複雜度變化，最難的文件仍以 LlamaParse 最準確[^repo]。
7. **`batch-parse` 不支援** `--target-pages`、`--preserve-small-text`、`--image-mode`、`--image-output-dir`、`--no-links`、`--keep-headers-footers`[^cliref]。
8. **`--extract-document-metadata`** 會串流整個來源檔；超過 16 MiB 的來源與 WASM 會略過 XMP[^repo]。
9. **`--extract-vector-graphics`** 在路徑密集的 PDF 上可能產生很大的負載[^repo]。
10. **ONNX Runtime 執行緒超量訂閱**：同時執行多個 `lit` 行程時，設定 `ORT_INTRA_OP_NUM_THREADS=1 lit parse ... --num-workers 1`[^repo]。
11. **`--ocr-language` 在 OCRia-nano 下會被忽略**：它會偵測每行的腳本並自行挑選辨識器[^repo]。
12. **多行程擴展注意事項**：見上一點；單行程內則用 `--num-workers` 調整並行 OCR worker 數[^repo]。

## 來源評析

- 主要事實來源為官方 GitHub 倉庫與官方文件網站（developers.llamaindex.ai/liteparse），屬於第一手、權威且與最新版本（2.26.0，2026-12-17）同步的資料；版本號與 Python 需求亦與 PyPI 頁面相互印證[^repo][^docs_lib][^pypi]。
- 專案由 LlamaIndex 維護，官方文件同時推銷其雲端產品 LlamaParse，因此在「品質比較／最難文件建議」等敘述上存在商業立場，讀者應留意其偏誤[^repo]。
- 星數（約 13.8k）與授權資訊取自倉庫頁面，屬動態變動資料，引用時已標註擷取日期[^repo]。
- OCRia-nano 的技術報告為 arXiv 預印本，尚未經同儕審查，其效能宣稱宜審慎看待[^arxiv]。

## 參考文獻

[^repo]: LlamaIndex. (n.d.). *run-llama/liteparse*. GitHub. Retrieved 2026-12-29, from https://github.com/run-llama/liteparse
[^releases]: LlamaIndex. (2026-12-17). *Releases · run-llama/liteparse*. GitHub. Retrieved 2026-12-29, from https://github.com/run-llama/liteparse/releases
[^pypi]: LlamaIndex. (2026-12-17). *liteparse*. PyPI. Retrieved 2026-12-29, from https://pypi.org/project/liteparse/
[^npm]: LlamaIndex. (2026-12-17). *@llamaindex/liteparse*. npm. Retrieved 2026-12-29, from https://www.npmjs.com/package/@llamaindex/liteparse
[^npmwasm]: LlamaIndex. (2026-12-17). *@llamaindex/liteparse-wasm*. npm. Retrieved 2026-12-29, from https://www.npmjs.com/package/@llamaindex/liteparse-wasm
[^docs_getting]: LlamaIndex. (n.d.). *Getting started — LiteParse documentation*. Retrieved 2026-12-29, from https://developers.llamaindex.ai/liteparse/getting_started/index.md
[^docs_lib]: LlamaIndex. (n.d.). *Library usage — LiteParse documentation*. Retrieved 2026-12-29, from https://developers.llamaindex.ai/liteparse/guides/library-usage/index.md
[^cliref]: LlamaIndex. (n.d.). *CLI reference — LiteParse documentation*. Retrieved 2026-12-29, from https://developers.llamaindex.ai/liteparse/cli-reference/index.md
[^ocria]: LlamaIndex. (n.d.). *OCRia-nano-1.5 guide — LiteParse documentation*. Retrieved 2026-12-29, from https://developers.llamaindex.ai/liteparse/guides/ocria-nano/index.md
[^modelcard]: LlamaIndex. (n.d.). *OCRia-nano*. Hugging Face. Retrieved 2026-12-29, from https://huggingface.co/llamaindex/OCRia-nano
[^arxiv]: Markewich, L., & Suo, S. (2026-11-23). *OCRia-nano-1: Fast, accurate CPU parsing with 8.1M parameters*. arXiv. https://arxiv.org/abs/2611.38018
