# OpenDataLoader PDF Hybrid 模式所使用的模型與 Hugging Face 依賴調查

## 摘要

`opendataloader-pdf` 的 **Hybrid 模式** 會把「簡單頁面」交給純 Java 的本機解析器，把「複雜頁面」（表格、掃描件、公式、圖片等）路由給一個以 Python FastAPI 包裝的 AI 後端；該後端的核心是 IBM 的 **Docling** 套件，而 Docling 會透過 `huggingface_hub` 從 Hugging Face 下載模型權重[^odl-repo][^odl-hybrid-doc][^odl-server]。

從原始碼來看，Hybrid 後端直接建立的 Docling `DocumentConverter` 會載入下列模型：

| 階段 | 模型 | Hugging Face repo（檔案） | 何時載入 |
|---|---|---|---|
| 版面分析（Layout） | Docling Layout Model（RT-DETRv2，`docling-layout-heron`，約 42.9M 參數） | `docling-project/docling-layout-heron`，revision `main`；`model.safetensors`、`config.json` 等[^layout-spec][^layout-hf][^catalog] | 一律載入 |
| 表格結構（Table Structure） | TableFormer（accurate 模式） | `docling-project/docling-models`，revision `v2.3.0`；`model_artifacts/tableformer/accurate/tableformer_accurate.safetensors`（約 213 MB）與 `tm_config.json`[^table-model][^docling-models-hf][^catalog] | 一律載入（`do_table_structure=True`，且明確指定 `TableFormerMode.ACCURATE`）[^odl-server] |
| OCR | 預設 EasyOCR（CRAFT 文字偵測 + 各語系辨識模型） | **不在 Hugging Face**，而是從 JaidedAI/EasyOCR 的 GitHub Releases 下載 `.pth`/`.zip`（如 `craft_mlt_25k.pth`、`english_g2.pth`）[^easyocr-config][^easyocr-hub] | 預設載入（`do_ocr` 預設開啟；`--no-ocr` 可停用）[^odl-server] |
| 圖片描述（Picture Description） | SmolVLM-256M-Instruct（VLM，約 256M 參數） | `HuggingFaceTB/SmolVLM-256M-Instruct`[^smolvlm-hf][^catalog] | 僅在 `--enrich-picture-description` 時載入[^odl-server] |
| 公式抽取（Formula Enrichment） | CodeFormulaV2（VLM，約 0.3B 參數） | `docling-project/CodeFormulaV2`，revision `main`[^codeformula-hf][^codeformula-model][^catalog] | 僅在 `--enrich-formula` 時載入[^odl-server] |

此外，`opendataloader-pdf` 的 `[hybrid]` 安裝額外相依為 `docling[easyocr]>=2.126.0,<3`、`docling-parse>=7.22.2,<8`、`fastapi`、`uvicorn`、`python-multipart`；也就是模型清單實質上由所安裝的 Docling 版本及其預設 pipeline 決定[^odl-pyproject]。

## 1. 背景與研究對象

`opendataloader-pdf` 是一個將 PDF 轉換為 Markdown、JSON、HTML 等格式的開源專案，GitHub 星數約 3.08 萬（2026-12-25 查詢）[^odl-repo]。專案提供 Java 本機解析引擎，並在啟用 `--hybrid` 時搭配 Python AI 後端，以兼顧速度與複雜版面準確度[^odl-repo][^odl-hybrid-doc]。

官方文件敘述 Hybrid 模式有三種設定：`off`（預設，只用 Java）、`auto`（逐頁判斷，簡單頁走 Java、複雜頁走後端）、`full`（所有頁面走後端，圖片描述功能需要此模式）[^odl-hybrid-doc]。可用的 AI 後端目前為 `docling-fast`，其餘如 Hancom、Azure、Google Document AI 仍屬規劃中[^odl-hybrid-doc]。

需注意的是，官方文件曾以 `docling-serve` 描述後端[^odl-hybrid-doc]，但目前原始碼中的 `hybrid_server.py` 是直接以 FastAPI + `docling` 的 `DocumentConverter` 單例實作，並非呼叫外部 `docling-serve` 服務[^odl-server]。

## 2. Hybrid 後端的實際模型載入流程

```mermaid
flowchart TD
    A[PDF 輸入] --> B{Hybrid 模式}
    B -- off --> J[Java 本機解析器]
    B -- auto/full --> T[頁面複雜度分流]
    T -- 簡單頁 --> J
    T -- 複雜頁 --> S[Python FastAPI 後端]
    S --> D[Docling DocumentConverter 單例]
    D --> L[docling-project/docling-layout-heron]
    D --> TB[docling-project/docling-models<br/>TableFormer accurate]
    D --> O[EasyOCR 模型<br/>GitHub Releases 下載]
    D -. --enrich-formula .-> F[docling-project/CodeFormulaV2]
    D -. --enrich-picture-description .-> P[HuggingFaceTB/SmolVLM-256M-Instruct]
    J --> M[結果合併器]
    S --> M
    M --> R[輸出 Markdown / JSON / HTML]
```

在 `hybrid_server.py` 的 `create_converter()` 中，`PdfPipelineOptions` 的關鍵設定如下[^odl-server]：

- `do_ocr`: 預設開啟（除非指定 `--no-ocr`）
- `do_table_structure=True`，且 `table_structure_options=TableStructureOptions(mode=TableFormerMode.ACCURATE)`
- `do_formula_enrichment` 由 `--enrich-formula` 控制（預設關閉）
- `do_picture_description`、`generate_picture_images` 由 `--enrich-picture-description` 控制（預設關閉）
- `ocr_options` 由 Docling 的 OCR factory 依 `--ocr-engine` 建立，該參數**預設值為 `easyocr`**（而非 Docling 自身的 `auto`）
- `heading_hierarchy_options=HeadingHierarchyOptions(enabled=...)`：此功能為純啟發式規則（書籤、編號、字型樣式），**不載入任何模型**[^heading-hierarchy]
- `do_picture_classification` 與 `do_code_enrichment` 未被設定，因此 `DocumentFigureClassifier-v2.5` 等文件圖片分類模型不會被此 pipeline 啟用[^odl-server][^catalog]

值得注意的是，原始碼中**唯一以 `repo_id` 明確指定的 Hugging Face 模型**是 `HuggingFaceTB/SmolVLM-256M-Instruct`；其餘模型（版面、TableFormer、OCR、CodeFormulaV2）都是透過 Docling 的 pipeline 預設值間接載入[^odl-server][^catalog]。

## 3. 各模型的 Hugging Face 檔案依賴細節

### 3.1 版面分析：`docling-project/docling-layout-heron`

Docling 的 `LayoutModelConfig` 與常數 `DOCLING_LAYOUT_HERON` 定義其預設版面模型為 `repo_id="docling-project/docling-layout-heron"`、`revision="main"`[^layout-spec]。該模型為 RT-DETRv2 架構（約 42.9M 參數），用於偵測 Title、Text、Table、Picture、Formula、Caption、Footnote 等版面元素[^layout-hf][^catalog]。Docling 透過 `AutoModelForObjectDetection` 載入，需下載 `config.json` 與權重檔（`model.safetensors` 或 `pytorch_model.bin`）[^catalog]。

### 3.2 表格結構：`docling-project/docling-models`（TableFormer）

Docling 的 `TableStructureModel` 以 `download_hf_model()`（內部呼叫 `huggingface_hub.snapshot_download`）下載：

- `repo_id="docling-project/docling-models"`
- `revision="v2.3.0"`
- 子路徑 `model_artifacts/tableformer`[^table-model]

在 `TableFormerMode.ACCURATE` 模式下，實際使用的檔案為：

- `model_artifacts/tableformer/accurate/tableformer_accurate.safetensors`（約 213 MB）
- `model_artifacts/tableformer/accurate/tm_config.json`（約 7.06 kB）[^docling-models-hf]

推論引擎來自獨立的 `docling-ibm-models` Python 套件，而非 Hugging Face Transformers[^catalog]。同一 repo 亦可提供 fast 模式（`tableformer_fast.safetensors`，約 145 MB），但 `opendataloader-pdf` 明確選擇 accurate 模式[^odl-server][^docling-models-hf]。此 repo 舊路徑為 `ds4sd/docling-models`，現已遷移至 `docling-project/docling-models`，兩者指向相同的模型檔案[^docling-models-legacy]。

### 3.3 OCR：預設 EasyOCR（非 Hugging Face 來源）

`opendataloader-pdf` 的 `--ocr-engine` 預設為 `easyocr`，並透過 Docling 的 `get_ocr_factory()` 建立對應選項[^odl-server]。EasyOCR 的模型**並非託管於 Hugging Face**，而是從 JaidedAI/EasyOCR 的 GitHub Releases 下載：

- 文字偵測：`craft_mlt_25k.pth`（CRAFT）等[^easyocr-config]
- 文字辨識：各語系 CRNN 模型，例如 `english_g2.pth`、`latin_g2.pth`、`zh_sim_g2.pth`、`japanese_g2.pth`、`korean_g2.pth` 等[^easyocr-config][^easyocr-hub]

EasyOCR 會將模型快取於 `~/.EasyOCR/model/`[^easyocr-hub]。此外，`hybrid_server.py` 列出可選的其他 OCR 引擎包括 `tesseract`、`tesserocr`、`rapidocr`、`ocrmac`、`nemotron-ocr` 與 `auto`，各自使用不同的模型與語言代碼體系；其中 Tesseract 為系統套件、RapidOCR 使用 PaddleOCR 的 PP-OCR 模型（亦非以 Hugging Face repo 形式提供）[^odl-server][^catalog][^odl-hybrid-doc]。

### 3.4 圖片描述：`HuggingFaceTB/SmolVLM-256M-Instruct`

當啟用 `--enrich-picture-description` 時，`opendataloader-pdf` 建立：

```python
PictureDescriptionVlmOptions(
    repo_id="HuggingFaceTB/SmolVLM-256M-Instruct",
    ...
)
```

此模型為 256M 參數的視覺語言模型（Idefics3 架構），是 Docling 模型目錄中「Picture Description」階段的預設模型[^odl-server][^smolvlm-hf][^catalog]。Docling 支援以 Transformers 或 MLX 引擎載入[^catalog]。

### 3.5 公式抽取：`docling-project/CodeFormulaV2`

當啟用 `--enrich-formula` 時，Docling 的 `CodeFormulaModel` 會下載：

- `repo_id="docling-project/CodeFormulaV2"`
- `revision="main"`[^codeformula-model]

該模型約 0.3B 參數，屬 VLM（以 Idefics3 為基礎），用於將圖片中的公式轉為 LaTeX、並抽取程式碼區塊[^codeformula-hf][^catalog]。它也是 Docling 模型目錄中「Code & Formula」階段的預設模型[^catalog]。

### 3.6 不被 Hybrid 後端啟用的相關 Docling 模型

Docling 模型目錄另列有 `docling-project/DocumentFigureClassifier-v2.5`（圖片分類）、`docling-project/SmolDocling-256M-preview`、`ibm-granite/granite-docling-258m`、`ibm-granite/granite-vision-3.3-2b` 等替代模型[^catalog]。由於 `opendataloader-pdf` 的 `create_converter()` 未設定 `do_picture_classification`、`do_code_enrichment`，也未選用 VLM Convert pipeline，這些模型不會在目前的 Hybrid pipeline 中被下載[^odl-server][^catalog]。

## 4. 模型下載、快取與執行環境

- 模型在後端首次啟動時由 `huggingface_hub` 下載並快取於 Hugging Face 標準快取目錄；官方文件估計首次下載需約 1–2 GB 磁碟空間、後端執行需約 2–4 GB 記憶體[^odl-hybrid-doc]。
- `hybrid_server.py` 在啟動前設定環境變數 `USE_HUB_KERNELS=NO`，以避免 Transformers 在 CUDA/ROCm/XPU 環境下額外從 `kernels-community/activation` repo 下載並執行程式碼，並確保離線快取可用[^odl-server]。
- `DocumentConverter` 為單例，模型僅在啟動時載入一次並重複使用於所有請求[^odl-server]。
- 裝置可透過 `--device`（`auto`、`cpu`、`cuda`、`mps`、`xpu`）控制[^odl-server][^odl-hybrid-doc]。

## 5. 批判性反思與限制

1. **模型清單隨 Docling 版本漂移**：`opendataloader-pdf` 只以範圍相依 `docling>=2.126.0,<3` 約束 Docling，未鎖定單一 Docling 版本或模型 revision（TableFormer 固定 `v2.3.0`、版面模型固定 `main`、CodeFormulaV2 固定 `main`）[^odl-pyproject][^layout-spec][^table-model][^codeformula-model]。因此未來安裝不同 Docling 版本時，預設版面模型或 OCR 預設引擎可能改變；本報告以 2026-12-25 的 `main` 分支原始碼與 Docling 文件為準。
2. **文件與實作差異**：官方 Hybrid 文件提到 `docling-serve` 與 OCR 預設引擎的敘述，與 `hybrid_server.py` 直接嵌入 Docling、預設 `easyocr` 的實作略有出入；本報告以原始碼為主要依據，文件為輔[^odl-hybrid-doc][^odl-server]。
3. **Hugging Face 依賴的實際範圍**：若以「Hugging Face 上必須存在的檔案」來看，Hybrid 模式（預設設定）至少需要 `docling-project/docling-layout-heron` 與 `docling-project/docling-models`（TableFormer accurate）兩個 repo；OCR 則額外需要 GitHub Releases 的 EasyOCR 模型。啟用 enrich 功能後才增加 `docling-project/CodeFormulaV2` 與 `HuggingFaceTB/SmolVLM-256M-Instruct`。

## 參考資料

[^odl-repo]: opendataloader-project. (n.d.). *opendataloader-pdf* [GitHub repository]. GitHub. Retrieved 2026-12-25, from https://github.com/opendataloader-project/opendataloader-pdf

[^odl-hybrid-doc]: OpenDataLoader. (n.d.). *Hybrid mode*. Retrieved 2026-12-25, from https://opendataloader.org/docs/hybrid-mode

[^odl-server]: opendataloader-project. (n.d.). *hybrid_server.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://raw.githubusercontent.com/opendataloader-project/opendataloader-pdf/main/python/opendataloader-pdf/src/opendataloader_pdf/hybrid_server.py

[^odl-pyproject]: opendataloader-project. (n.d.). *pyproject.toml* [Source code]. GitHub. Retrieved 2026-12-25, from https://raw.githubusercontent.com/opendataloader-project/opendataloader-pdf/main/python/opendataloader-pdf/pyproject.toml

[^catalog]: Docling Project. (n.d.). *Model catalog*. Retrieved 2026-12-25, from https://docling-project.github.io/docling/usage/model_catalog/

[^layout-spec]: Docling Project. (n.d.). *layout_model_specs.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://raw.githubusercontent.com/docling-project/docling/main/docling/datamodel/layout_model_specs.py

[^layout-hf]: Docling Project. (n.d.). *docling-layout-heron* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/docling-project/docling-layout-heron

[^table-model]: Docling Project. (n.d.). *table_structure_model.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/docling-project/docling/blob/main/docling/models/stages/table_structure/table_structure_model.py

[^docling-models-hf]: Docling Project. (n.d.). *docling-models* [Model repository]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/docling-project/docling-models

[^smolvlm-hf]: Hugging Face. (n.d.). *SmolVLM-256M-Instruct* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/HuggingFaceTB/SmolVLM-256M-Instruct

[^codeformula-hf]: Docling Project. (n.d.). *CodeFormulaV2* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/docling-project/CodeFormulaV2

[^codeformula-model]: Docling Project. (n.d.). *code_formula_model.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://raw.githubusercontent.com/docling-project/docling/main/docling/models/stages/code_formula/code_formula_model.py

[^easyocr-config]: JaidedAI. (n.d.). *easyocr/config.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://raw.githubusercontent.com/JaidedAI/EasyOCR/master/easyocr/config.py

[^easyocr-hub]: JaidedAI. (n.d.). *EasyOCR model hub*. Retrieved 2026-12-25, from https://www.jaided.ai/easyocr/modelhub/

[^heading-hierarchy]: Docling Project. (n.d.). *Heading levels*. Retrieved 2026-12-25, from https://docling-project.github.io/docling/usage/heading_levels/

[^docling-models-legacy]: Docling Project. (n.d.). *ds4sd/docling-models* [Model repository]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/ds4sd/docling-models
