# OpenDataLoader PDF 的自由開源（FOSS）替代方案調查

> 調查日期：2026-12-29
> 本報告為自包含文件，所有事實均附有來源註腳。

## 摘要

OpenDataLoader PDF 是一套以 Java 為核心、Apache-2.0 授權的 PDF 解析器，主打可輸出 Markdown、JSON（含每個元素的 bounding box）、HTML 等格式，並具備本機確定性解析與混合 AI 模式、內建提示注入（prompt injection）防護與 PII 清理功能[^odl-repo][^odl-readme]。在生態圈中，自由開源替代方案可分為四個層次：

1. **完整文件解析管線（AI 模型驅動）**：Docling、MinerU、Marker、olmOCR、dots.ocr、MonkeyOCR、Unstructured。
2. **快速、確定性、CPU-first 的解析器**：LiteParse、EdgeParse、Xberg（前身 Kreuzberg）、PyMuPDF4LLM。
3. **專業／互補工具**：PaddleOCR、Surya、PDF-Extract-Kit、GROBID、Nougat。
4. **低階程式庫**：pdfplumber、pdfminer.six、Camelot 等。

簡要結論：

- 若尋找**最成熟的通用替代品（MIT、支援 bbox、多格式、可 CPU 執行）**：**Docling**[^docling]。
- 若重視**速度、Apache-2.0 可商用、完整 bbox 與彈性 OCR**：**LiteParse**[^liteparse]。
- 若需要**最高表格／版面準確度但可接受較重部署與附加授權條款**：**MinerU**[^mineru]。
- 若最在意**與 OpenDataLoader 功能對等（每元素 bbox、提示注入安全過濾、免 JVM/GPU）**：**EdgeParse** 是最接近的設計，但社群規模很小（約 159 星）[^edgeparse]，需審慎評估維護風險。
- 若需要**RAG ETL 與多格式切分**：**Unstructured**[^unstructured]。
- **授權警訊**：Marker／Surya 的模型權重採非商業授權（Surya 明示 CC BY-NC-SA 4.0）[^surya-license]；MinerU 為 Apache-2.0 加附加條款[^mineru-license]；PyMuPDF 系列為 AGPL-3.0[^pymupdf]。

```mermaid
flowchart TD
    A[需求：OpenDataLoader PDF 替代品] --> B{是否需要 AI/OCR 高準確度解析？}
    B -- 是 --> C{部署資源與授權偏好？}
    C -- 可商用優先 / 輕量 --> D[LiteParse 或 EdgeParse]
    C -- MIT / 多格式 / 成熟生態 --> E[Docling]
    C -- 最高準確度 / 可接受重部署 --> F[MinerU 或 Marker]
    C -- RAG ETL 切分 --> G[Unstructured]
    B -- 否 / 僅需文字與表格 --> H{僅要表格抽取？}
    H -- 是 --> I[pdfplumber / Camelot]
    H -- 否 --> J{授權可接受 AGPL？}
    J -- 是 --> K[PyMuPDF4LLM]
    J -- 否 --> D
```

---

## 一、研究對象：OpenDataLoader PDF 重點回顧

| 項目 | 內容 |
|---|---|
| 倉庫 | `opendataloader-project/opendataloader-pdf` |
| 星數／分支數 | 30,818 星、2,949 分支（2026-12-29）[^odl-repo] |
| 授權 | Apache-2.0（2.0 版前為 MPL-2.0，README 與 LICENSE 均確認現為 Apache-2.0）[^odl-license] |
| 主要語言 | Java（提供 Python、Node.js、Java SDK）[^odl-repo][^odl-readme] |
| 輸出格式 | JSON（含 bounding box）、Markdown、HTML、標註 PDF、純文字[^odl-readme] |
| 核心特色 | XY-Cut++ 閱讀順序、本機確定性解析（約 0.02 秒/頁）、混合 AI 模式（複雜頁面轉交本機 AI 後端）、公式 LaTeX、圖片描述、初步標題階層推論[^odl-readme] |
| 安全功能 | 提示注入防護（隱藏文字、零尺寸字型、頁外內容、不可見圖層）、PII 清理規則[^odl-readme] |
| 限制 | 僅支援 PDF 輸入，不處理 Word/Excel/PPT[^odl-readme] |

OpenDataLoader 的差異化主張在於：「唯一同時結合確定性本機解析、每個元素的 bounding box、以及內建提示注入防護的解析器」[^odl-readme]。此主張係專案自行發布，尚未見獨立的第三方全面驗證，選型時宜視為參考。

---

## 二、替代方案逐項分析

### 2.1 完整文件解析管線（AI 模型驅動）

#### Docling（IBM Research 發起，LF AI & Data 專案）

- 72,561 星，Python，MIT 授權（模型個別授權需另行確認）[^docling][^docling-license]。
- 支援 PDF、DOCX、PPTX、XLSX、HTML、EPUB、圖片、音訊、影片等多種輸入，輸出 Markdown、HTML、JSON、DocTags 等[^docling]。
- 版面分析、閱讀順序、表格結構、公式、OCR、VLM（GraniteDocling）皆具備，並可完全本機／離線執行[^docling]。
- **Bounding box**：`DoclingDocument` 中每個內容項目的 `prov` 欄位包含 `page_no`、`bbox`（座標與 `coord_origin`）與 `charspan`，JSON 匯出時可取得[^docling-doc]。不過官方文件並未提供如 OpenDataLoader 般的逐元素預設安全過濾與提示注入防護；`DoclingDocument` 僅忠實保存內容，未內建提示注入清理[^docling-doc]。
- 定位：與 OpenDataLoader 功能重疊度最高的成熟方案之一，CPU 可跑，格式覆蓋面遠超 OpenDataLoader。

#### MinerU（OpenDataLab）

- 88,883 星，Python，GitHub API 標示授權為 `NOASSERTION`，實際授權為 Apache-2.0 加附加條款[^mineru][^mineru-license]。
- 專為將 PDF、圖片與 Office 文件轉為 LLM 可用 Markdown／JSON，提供 `flash`、`basic`、`standard`、`advanced` 分級，進階模式使用 VLM 與 vLLM/LMDeploy[^mineru]。
- 附加條款重點：若關聯企業月活躍用戶超過 1 億或月營收超過 2,000 萬美元，須取得商業授權；提供線上服務須顯著標示使用 MinerU[^mineru-license]。
- 定位：星數最高、準確度佳，但部署較重、授權非純 Apache-2.0。

#### Marker（Datalab）

- 41,373 星，Python，倉庫 LICENSE 為 Apache-2.0；README 說明模型權重採修改版 OpenRAIL-M，研究、個人與小型新創（未達營收／募資門檻）免費，超出則需付費方案[^marker][^marker-license]。
- 支援 PDF、圖片、PPTX、DOCX、XLSX、HTML、EPUB，輸出 Markdown、JSON、HTML、Chunks，多種模式（`balanced`、`vllm`、`fast`、`no_ocr`）可權衡速度與準確度[^marker]。
- Bounding box 支援較有限：JSON 主要提供區塊層級多邊形／bbox，逐字座標需額外選項[^marker]。
- 注意：OpenDataLoader 的基準表將 Marker 授權列為 GPL-3.0，與 Marker 倉庫 LICENSE（Apache-2.0）不一致，應以各專案倉庫為準[^bench][^marker-license]。

#### Unstructured

- 16,050 星，Apache-2.0，Python（倉庫主要語言標示為 HTML）[^unstructured]。
- 定位為文件 ETL：自動辨識格式、切分區塊、支援 LLM/RAG 管線與多種整合；高解析度模式（`hi_res`）在基準測試中總分 0.841[^unstructured][^bench]。

#### 其他 VLM／OCR 導向方案

| 專案 | 星數 | 授權 | 特性 |
|---|---|---|---|
| olmOCR（AllenAI） | 19,890 | Apache-2.0 | 將 PDF 線性化為 LLM 訓練／語料用的工具包[^olmocr] |
| dots.ocr（studio-dots-ai） | 9,284 | 倉庫 API 標示 MIT | 以單一 VLM 進行多語文件版面解析；原 `rednote-hilab` 路徑已重新導向至 `studio-dots-ai`[^dotsocr] |
| MonkeyOCR | 6,655 | Apache-2.0 | 輕量 LMM 文件解析模型[^monkeyocr] |
| PaddleOCR | 95,140 | Apache-2.0 | 100+ 語言的 OCR 工具包，可將 PDF／圖片轉為結構化資料，非完整文件解析管線但可作為元件[^paddleocr] |

### 2.2 快速、確定性、CPU-first 解析器

#### LiteParse（LlamaIndex）

- 13,813 星，Apache-2.0，Rust 核心，提供 Python、Node.js、Rust、WASM 綁定[^liteparse]。
- 使用 PDFium 做空間文字解析，約 2–5 毫秒/頁；支援 PDF 及透過 LibreOffice 轉換的 Office 文件、圖片輸入[^liteparse][^liteparse-docs]。
- **Bounding box**：JSON 預設提供逐行 bbox，可選逐字、逐區塊（`--extract-blocks`）、逐圖片與表格逐儲存格 bbox[^liteparse-docs]。
- OCR：內建 Tesseract，可選 OCRia-nano-1.5（CPU ONNX，約 32M 參數）或外部 HTTP OCR 伺服器[^liteparse][^liteparse-docs]。
- **無提示注入安全過濾**；官方文件中僅有幾何裁切類 `ContentFilters`，未提供隱藏文字或 PII 清理功能[^liteparse-docs]。
- 自我報告在 OpenDataLoader Benchmark 上達 0.886（無 OCR）至 0.901（搭配 PaddleOCR），但此數值與 OpenDataLoader 官方基準表中的 0.576 嚴重矛盾（見第五節）[^liteparse][^bench]。

#### EdgeParse

- 159 星，Rust，倉庫 LICENSE 為 Apache-2.0（GitHub API 顯示 `NOASSERTION`，可能因目錄內含 fork 程式碼）[^edgeparse][^edgeparse-readme]。
- 定位與 OpenDataLoader 極度相似：純數位 PDF、XY-Cut++ 閱讀順序、表格與標題偵測、輸出 Markdown／JSON（含每元素 bbox）／HTML／純文字，且免 JVM、免 GPU、約 15 MB 執行檔[^edgeparse-readme]。
- 具備**提示注入安全過濾**：隱藏文字、頁外內容、極小文字、不可見 OCG 圖層與 PII 清理[^edgeparse-readme]。
- 支援 `--hybrid docling-fast` 混合模式，將複雜頁面路由至本機 Docling 後端[^edgeparse-readme]。
- 提供 Rust CLI／程式庫、Python、Node.js、WASM SDK[^edgeparse-readme]。
- 風險：星數很低、專案年輕，長期維護與生態驗證不足；且其自稱基準分數（整體 0.782）低於 OpenDataLoader 官方收錄的 0.837[^edgeparse-readme][^bench]。

#### Xberg（前身 Kreuzberg）

- 9,750 星，MIT，Rust，提供 15 種語言綁定[^xberg]。
- 原名 Kreuzberg，於 2026-07-28 發布 v1.0.0 時更名為 Xberg，並轉為純 Rust 的 `pdf_oxide` 後端[^xberg-rename]。
- 支援 134 種格式、四種 OCR 後端（Tesseract、PaddleOCR、Candle、VLM）、版面與表格模型；可輸出 Markdown、HTML、JSON、DocTags 等[^xberg]。
- **Bounding box**：README 未明確將 bbox 列為獨立輸出功能，雖有版面與表格模型，但如需逐元素座標引用，宜先驗證[^xberg]。

#### PyMuPDF4LLM

- 2,326 星，AGPL-3.0，Python[^pymupdf4llm]。
- 與 PyMuPDF（11,404 星，AGPL-3.0）同屬 Artifex 生態，PyMuPDF 自 2.0 版起具 ML 版面分析，主打 CPU 快速轉 Markdown[^pymupdf]。
- AGPL 對商業整合有較強傳染性；基準測試中表格與標題準確度偏低（表格 0.401、標題 0.412）[^bench]。

### 2.3 專業／互補工具

| 專案 | 星數 | 授權 | 用途 |
|---|---|---|---|
| Surya | 21,704 | 程式碼 Apache-2.0；模型權重 CC BY-NC-SA 4.0 | OCR、版面分析、閱讀順序、表格辨識（90+ 語言），為 Marker 的底層引擎[^surya][^surya-license] |
| PDF-Extract-Kit | 10,090 | AGPL-3.0 | 模組化高品質 PDF 擷取工具箱（版面、公式、OCR、表格模型），為 MinerU 的模型基礎[^pdfextractkit] |
| Nougat | 10,098 | 倉庫 API 標示 MIT | 學術文件神經光學理解（OCR→Markdown）；模型權重授權需另行確認[^nougat] |
| GROBID | 5,290 | Apache-2.0 | 學術文件資訊抽取（機器學習），輸出 TEI XML，偏學術詮釋資料而非通用版面解析[^grobid] |
| Camelot | 3,865 | MIT | 專門抽取 PDF 表格的 Python 程式庫[^camelot] |

### 2.4 低階程式庫

| 專案 | 星數 | 授權 | 說明 |
|---|---|---|---|
| pdfplumber | 11,002 | MIT | 以 pdfminer.six 為基礎，逐字元／線條／矩形細節存取與表格抽取，無 OCR、無 ML[^pdfplumber] |
| pdfminer.six | 7,067 | MIT | 純 Python PDF 解析基礎庫，支撐 pdfplumber 等工具，無表格抽取與視覺化除錯[^pdfminer] |

---

## 三、綜合比較表

### 3.1 功能與授權比較（含研究對象）

| 專案 | 星數 | 授權 | 語言 | 輸出 Markdown/JSON | 逐元素 bbox | OCR | 提示注入過濾 | CPU-only 可行 |
|---|---:|---|---|---|---|---|---|---|
| OpenDataLoader PDF | 30,818 | Apache-2.0 | Java | ✅ / ✅ | ✅ 預設每元素 | ✅ 混合模式 | ✅ 內建 | ✅（本機模式） |
| Docling | 72,561 | MIT（程式碼） | Python | ✅ / ✅ | ✅（`prov`） | ✅ | ❌ 未內建 | ✅ |
| MinerU | 88,883 | Apache-2.0＋附加條款 | Python | ✅ / ✅ | 部分（JSON 版面資訊） | ✅ | ❌ 未見 | ✅（基本模型） |
| Marker | 41,373 | Apache-2.0（程式碼）；權重另授權 | Python | ✅ / ✅ | 有限（區塊層級） | ✅ | ❌ 未見 | ✅（fast 模式） |
| LiteParse | 13,813 | Apache-2.0 | Rust | ✅ / ✅ | ✅（行／字／區塊／儲存格） | ✅ | ❌ | ✅ |
| EdgeParse | 159 | Apache-2.0（LICENSE 檔） | Rust | ✅ / ✅ | ✅ 每元素 | 有限（混合模式） | ✅ 內建 | ✅ |
| Xberg | 9,750 | MIT | Rust | ✅ / ✅ | 未明確 | ✅ | ❌ 未見 | ✅ |
| Unstructured | 16,050 | Apache-2.0 | Python | ✅ / ✅ | 部分 | ✅ | ❌ 未見 | ✅ |
| PyMuPDF4LLM | 2,326 | AGPL-3.0 | Python | ✅ / ✅ | 部分 | 透過 PyMuPDF | ❌ 未見 | ✅ |
| Surya | 21,704 | 程式碼 Apache-2.0；權重 CC BY-NC-SA 4.0 | Python | 需搭配 Marker | 表格 HTML | ✅ | ❌ | 需視模型 |
| olmOCR | 19,890 | Apache-2.0 | Python | ✅ | 未強調 | ✅ | ❌ | 建議 GPU |
| dots.ocr | 9,284 | MIT（倉庫 API） | Python | ✅ | 未強調 | ✅ | ❌ | 建議 GPU |
| MonkeyOCR | 6,655 | Apache-2.0 | Python | ✅ | 未強調 | ✅ | ❌ | 否／有限 |
| PaddleOCR | 95,140 | Apache-2.0 | Python | 結構化資料 | 有座標輸出 | ✅ | ❌ | ✅ |
| pdfplumber | 11,002 | MIT | Python | 表格／文字 | 逐字元 | ❌ | ❌ | ✅ |
| pdfminer.six | 7,067 | MIT | Python | 文字／HTML | 逐字元 | ❌ | ❌ | ✅ |

> 註：表中「未見」表示本次調查於官方 README 與文件中未找到該功能，不代表程式碼中絕對不存在；部分欄位（如 MinerU、Marker、olmOCR 的 bbox 細節）官方文件描述不一致或未詳細說明，採用前應實測。

### 3.2 授權風險整理

| 專案 | 風險等級 | 說明 |
|---|---|---|
| Docling | 低 | 程式碼 MIT；但個別模型有各自授權，商用前須檢查所用模型[^docling][^docling-license] |
| LiteParse | 低 | 程式碼 Apache-2.0；OCRia-nano 模型授權未於本次調查確認細節，商用前應查明[^liteparse] |
| EdgeParse | 低～中 | LICENSE 檔為 Apache-2.0，但 API 顯示 `NOASSERTION`，且內含 fork 自 lopdf 的目錄；建議法務確認[^edgeparse][^edgeparse-readme] |
| Unstructured | 低 | 核心倉庫 Apache-2.0[^unstructured]；企業版功能另計 |
| Xberg | 低 | MIT[^xberg] |
| PaddleOCR | 低 | Apache-2.0[^paddleocr] |
| MinerU | 中 | Apache-2.0 附加條款：大型企業（1 億 MAU 或 2,000 萬美元月營收）需付費授權，線上服務需標示[^mineru-license] |
| Marker | 中～高 | 程式碼 Apache-2.0，但模型權重為修改版 OpenRAIL-M（超出小型新創門檻需付費）[^marker-license] |
| Surya | 高 | 模型權重 CC BY-NC-SA 4.0，禁止商業用途[^surya-license] |
| PyMuPDF／PyMuPDF4LLM | 中～高 | AGPL-3.0，網路服務與散佈須開源衍生作品或取得商業授權[^pymupdf][^pymupdf4llm] |
| PDF-Extract-Kit | 中～高 | AGPL-3.0[^pdfextractkit] |

---

## 四、依情境的選型建議

| 情境 | 首選 | 次選 | 理由 |
|---|---|---|---|
| 想直接替換 OpenDataLoader、要求 bbox 與安全過濾、免 JVM | EdgeParse | LiteParse | EdgeParse 功能對等度最高，但星數極低；LiteParse 生態較成熟但無提示注入過濾[^edgeparse-readme][^liteparse-docs] |
| 一般商務 RAG、MIT 授權、多格式 | Docling | Unstructured | 生態成熟、CPU 可行、`prov` 提供 bbox[^docling][^docling-doc] |
| 不禁 AGPL、CPU 速度優先 | PyMuPDF4LLM | LiteParse | 0.091 秒/頁，但表格與標題準確度低[^bench] |
| 最高表格準確度、可接受重部署 | MinerU | Marker | 基準表格分數 0.873／0.808，但皆非寬鬆純開源授權[^bench][^mineru-license][^marker-license] |
| 僅需表格抽取 | pdfplumber | Camelot | MIT、無 ML 依賴[^pdfplumber][^camelot] |
| 學術文獻結構化（TEI XML） | GROBID | Docling | 專為學術文件設計[^grobid] |
| 掃描件 OCR 為主 | PaddleOCR | olmOCR | 100+ 語言、Apache-2.0[^paddleocr][^olmocr] |

---

## 五、基準測試的批判性檢視

OpenDataLoader 專案自行維護 `opendataloader-bench`，以 200 份來自 Upstage AI DP-Bench 的 PDF 評估閱讀順序（NID）、表格（TEDS）、標題（MHS）三軸，總分為三者平均[^bench]。其公布結果（節錄 FOSS 部分）如下：

| 引擎 | 總分 | 閱讀順序 | 表格 | 標題 | 速度（秒/頁） |
|---|---:|---:|---:|---:|---:|
| opendataloader（hybrid） | 0.907 | 0.934 | 0.928 | 0.821 | 0.463 |
| docling | 0.882 | 0.898 | 0.887 | 0.824 | 0.762 |
| marker | 0.861 | 0.890 | 0.808 | 0.796 | 53.932 |
| unstructured（hi_res） | 0.841 | 0.904 | 0.588 | 0.749 | 3.008 |
| edgeparse | 0.837 | 0.894 | 0.717 | 0.706 | 0.036 |
| opendataloader（local） | 0.831 | 0.902 | 0.489 | 0.739 | 0.015 |
| mineru | 0.831 | 0.857 | 0.873 | 0.743 | 5.962 |
| pymupdf4llm | 0.732 | 0.885 | 0.401 | 0.412 | 0.091 |
| unstructured | 0.686 | 0.882 | 0.000 | 0.388 | 0.077 |
| markitdown | 0.589 | 0.844 | 0.273 | 0.000 | 0.114 |
| liteparse | 0.576 | 0.866 | 0.000 | 0.000 | 1.061 |

（`nutrient` 為商業授權，不在 FOSS 比較範圍內，故未列入。）[^bench]

批判性觀察：

1. **利益衝突**：此基準由 OpenDataLoader 官方維護，且 OpenDataLoader 在表中排名第一，屬於自我評測，解讀時應保留[^bench]。
2. **數據矛盾**：同一基準下，OpenDataLoader 官方表列 LiteParse 總分 0.576，但 LiteParse 自行公布在 opendataloader-bench 上達 0.886～0.901，差距極大，可能源於版本、設定或評測時點差異，卻也顯示單一來源的基準不可盡信[^bench][^liteparse]。
3. **可重現性受限**：基準倉庫因授權因素移除了 AGPL/GPL 與商業引擎的解析程式碼，僅保留預先計算的預測結果，Marker、MinerU、PyMuPDF 等無法在倉庫內重新評估，結果可能過時[^bench]。
4. **統計方法**：缺漏必要輸出的文件會得到 `null` 並自彙總中排除，可能對在困難文件上失敗的引擎有利；標題指標（MHS）為扁平清單比對，未深入捕捉多層標題結構[^bench]。
5. **速度數據異常**：Marker 被記錄為 53.932 秒/頁，與 Marker 官方宣稱的每秒數頁至數十頁差距極大，硬體、模式與設定差異可能導致速度不可直接比較[^bench][^marker]。
6. **授權資訊誤差**：基準表將 Marker 標為 GPL-3.0、MinerU 標為 AGPL-3.0，與兩專案倉庫實際條款不符，顯示資料維護品質亦有待查證[^bench][^marker-license][^mineru-license]。
7. **語料規模**：200 份文件規模不大，未必涵蓋掃描件、表單等真實多樣情境[^bench]。
8. **外部基準可作補充**：LiteParse 另引用 ParseBench、olmOCR-bench 與 OmniParseBench 等結果，交叉比對可降低單一評測偏誤，但這些同樣多為專案自報數據[^liteparse][^liteparse-docs]。

---

## 六、限制與未解問題

- 本報告的星數與授權狀態皆取自 2026-12-29 的 GitHub API 與倉庫檔案，數字會隨時間變動。
- 部分專案（尤其是 VLM 類：dots.ocr、MonkeyOCR、olmOCR）的 bounding box 輸出細節，官方文件未詳述，本次未逐項實測。
- 部分模型（如 Docling 所使用的個別模型、OCRia-nano、Nougat 權重）的授權條款需在使用前另行確認，本報告僅指出應查證方向。
- OpenDataLoader 的提示注入防護效果缺乏獨立第三方評測，本報告不對其實際防禦強度背書。
- 低星數專案 EdgeParse（約 159 星）雖功能對等度高，但依專案研究規則特別註明其社群規模與維護風險，是否採用應視組織風險承受度而定[^edgeparse]。

---

## 參考文獻

[^odl-repo]: OpenDataLoader Project. (n.d.). *opendataloader-pdf* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/opendataloader-project/opendataloader-pdf

[^odl-readme]: OpenDataLoader Project. (n.d.). *README.md* [Source code]. GitHub. Retrieved 2026-12-29, from https://github.com/opendataloader-project/opendataloader-pdf/blob/main/README.md

[^odl-license]: OpenDataLoader Project. (n.d.). *LICENSE* [Source code]. GitHub. Retrieved 2026-12-29, from https://github.com/opendataloader-project/opendataloader-pdf/blob/main/LICENSE

[^bench]: OpenDataLoader Project. (n.d.). *opendataloader-bench: OpenDataLoader Benchmark* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/opendataloader-project/opendataloader-bench

[^docling]: Docling Project. (n.d.). *docling* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/docling-project/docling

[^docling-license]: Docling Project. (n.d.). *LICENSE* [Source code]. GitHub. Retrieved 2026-12-29, from https://github.com/docling-project/docling/blob/main/LICENSE

[^docling-doc]: Docling Project. (n.d.). *DoclingDocument*. Retrieved 2026-12-29, from https://docling-project.github.io/docling/concepts/docling_document/

[^mineru]: OpenDataLab. (n.d.). *MinerU* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/opendatalab/MinerU

[^mineru-license]: OpenDataLab. (n.d.). *LICENSE.md* [Source code]. GitHub. Retrieved 2026-12-29, from https://github.com/opendatalab/MinerU/blob/master/LICENSE.md

[^marker]: Datalab. (n.d.). *marker* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/datalab-to/marker

[^marker-license]: Datalab. (n.d.). *LICENSE* [Source code]. GitHub. Retrieved 2026-12-29, from https://github.com/datalab-to/marker/blob/master/LICENSE

[^surya]: Datalab. (n.d.). *surya* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/datalab-to/surya

[^surya-license]: Datalab. (n.d.). *LICENSE* [Source code]. GitHub. Retrieved 2026-12-29, from https://github.com/datalab-to/surya/blob/master/LICENSE

[^liteparse]: LlamaIndex. (n.d.). *liteparse* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/run-llama/liteparse

[^liteparse-docs]: LlamaIndex. (n.d.). *LiteParse documentation*. Retrieved 2026-12-29, from https://developers.llamaindex.ai/liteparse/

[^edgeparse]: Mansuy, R. (n.d.). *edgeparse* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/raphaelmansuy/edgeparse

[^edgeparse-readme]: Mansuy, R. (n.d.). *README.md* [Source code]. GitHub. Retrieved 2026-12-29, from https://github.com/raphaelmansuy/edgeparse/blob/main/README.md

[^xberg]: xberg-io. (n.d.). *xberg* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/xberg-io/xberg

[^xberg-rename]: xberg-io. (2026-07-28). *xberg v1.0.0 release notes* [Software release]. GitHub. Retrieved 2026-12-29, from https://github.com/xberg-io/xberg/releases/tag/v1.0.0

[^unstructured]: Unstructured. (n.d.). *unstructured* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/Unstructured-IO/unstructured

[^pymupdf]: Artifex. (n.d.). *PyMuPDF* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/pymupdf/PyMuPDF

[^pymupdf4llm]: Artifex. (n.d.). *pymupdf4llm* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/pymupdf/pymupdf4llm

[^olmocr]: Allen Institute for AI. (n.d.). *olmocr* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/allenai/olmocr

[^dotsocr]: studio-dots-ai. (n.d.). *dots.ocr* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/studio-dots-ai/dots.ocr

[^monkeyocr]: Liu, Y. (n.d.). *MonkeyOCR* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/Yuliang-Liu/MonkeyOCR

[^paddleocr]: PaddlePaddle. (n.d.). *PaddleOCR* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/PaddlePaddle/PaddleOCR

[^pdfextractkit]: OpenDataLab. (n.d.). *PDF-Extract-Kit* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/opendatalab/PDF-Extract-Kit

[^nougat]: Meta AI. (n.d.). *nougat* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/facebookresearch/nougat

[^grobid]: GROBID. (n.d.). *grobid* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/grobidOrg/grobid

[^camelot]: Camelot Developers. (n.d.). *camelot* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/camelot-dev/camelot

[^pdfplumber]: Singer-Vine, J. (n.d.). *pdfplumber* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/jsvine/pdfplumber

[^pdfminer]: pdfminer.six contributors. (n.d.). *pdfminer.six* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/pdfminer/pdfminer.six
