# LiteParse 能否處理「含向量圖／狀態機圖／虛擬碼的學術論文 PDF」？

## 結論摘要

**簡短回答：可以偵測並給出 bbox，但裁切要自己動手。** 若需求只是「讓工具分辨這裡是一張圖而不是文字，並給出邊界框以便裁切」，LiteParse 支援：啟用 `--extract-vector-graphics` 後，每頁的 `vector_graphics.figures` 會列出「版面視為圖形的區域，即這些繪圖操作的叢集，例如示意圖或圖表」，每筆為 `{x, y, width, height}` 邊界框，官方文件明說可「將頁面渲染裁切到其中一個區域，把向量圖保留為圖片」；`--extract-blocks` 另會輸出 `kind: "figure"` 的區塊，附帶 `bbox` 與 `id`／`format`[^blocks][^readme]。不過 LiteParse **沒有內建裁切 API**：它只提供邊界框與整頁截圖（`lit screenshot`），裁切需自行以 `dpi / 72` 換算座標後用外部影像函式庫完成[^blocks]。此外，LiteParse 沒有視覺或語言模型去理解圖形語意，向量圖也不會出現在 Markdown 輸出裡；偽代碼僅能以 `code` 區塊抽取文字，公式評測為 0%[^readme][^markdown]。

## 背景：LiteParse 是什麼

LiteParse 是 LlamaIndex（run-llama）團隊推出的獨立、開源（Apache 2.0）PDF 解析工具，主打「快速、輕量、完全本機」的文件解析，核心以 PDFium 抽取具空間座標的文字，再以 Grid Projection（格網投影）演算法重建版面閱讀順序，可輸出結構化 JSON、純文字與 Markdown[^readme]。截至 2026 年底，該專案在 GitHub 上約有 13.8k 星、逾 1,500 次提交，屬於活躍維護的專案[^readme]。它支援 PDF（原生格式），並可透過 LibreOffice 轉檔支援 DOCX、PPTX、XLSX 等 Office 格式，以及透過 Rust 影像套件原生支援 JPEG、PNG、SVG 等圖片[^readme]。

## 對照需求逐項檢視

### 1. 純文字與多欄學術排版

LiteParse 以 PDFium 抽取文字並附加精確邊界框（bounding box），支援逐字定位；多欄版面靠 Grid Projection 與欄位偵測處理，但在 olmOCR-bench 的 `multi_column` 類別分數約 66%～69%，且官方文件坦言「複雜多欄版面請改用 LlamaParse 以取得更佳準確度」[^readme]。也就是說，學術論文的雙欄本文抽得出文字，但閱讀順序與精確度屬「中等」，並非強項[^readme]。

### 2. 偽代碼（pseudocode）

LiteParse 的版面分類器可將等寬字體區塊辨識為 `kind: "code"` 的區塊，於結構化輸出（`--extract-blocks`）中提供逐行文字（`lines`）、語言提示（`lang`）與邊界框，Markdown 輸出亦保留程式碼區塊[^markdown][^blocks]。因此**偽代碼的文字內容可以抽出**，但官方對 Markdown 重建品質的說明是「依文件複雜度而異，且完全依賴啟發式與規則」[^readme]，對演算法框中帶數學符號的內容仍可能失真。

### 3. 公式（數學表示式）

這是 LiteParse 明確的短板：官方基準測試指出 LiteParse「透過讀取 PDF 內嵌字型將數學式寫成 LaTeX，尚未能辨識掃描頁面上的數學」，olmOCR-bench 的 `arxiv_math` 與 `old_scans_math` 兩個類別分數皆為 **0.0%**[^readme]。學術論文若含大量公式，建議另尋支援數學辨識的工具[^readme]。

### 4. 向量圖／狀態機圖／示意圖（本題核心）

LiteParse 對向量圖的處理分兩層：

- **幾何資料層（JSON）**：可選擇啟用 `--extract-vector-graphics`，於每頁輸出 `vector_graphics` 欄位，內含 `shapes`（路徑邊界框、描邊／填色 ARGB、是否含貝茲曲線）、`lines`（合併後的橫向與縱向線段），以及 `figures`（版面視為圖形的區域，即這些繪圖操作的叢集，例如示意圖或圖表，每筆為 `{x, y, width, height}` 邊界框，頁面沒有圖形時省略）[^blocks][^readme]。官方文件對 `figures` 的用途描述為「將頁面渲染裁切到其中一個區域，把畫出來的圖保留為圖片」（Crop the page render to one of them to keep a drawn figure as a picture）[^blocks]。
- **區塊分類層（JSON）**：`--extract-blocks` 會輸出 `kind: "figure"` 的區塊，附帶 `bbox` 與 `id`／`format`（對應 Markdown 的 `img_{id}.{format}` 目標），其 `text_item_indices` 為空[^blocks][^readme]。
- **內容呈現層（Markdown）**：向量圖**不會**渲染成 Markdown 內容；Markdown 只會以 `![](image_pN_K.png)` 佔位符引用內嵌的點陣影像（`--image-mode` 可設為 placeholder／off／embed），而這些是 PDF 內嵌的點陣圖片，不是向量圖的渲染裁切[^markdown][^blocks]。

換言之，**「這裡是圖形、不是文字」的判定與 bbox 都有**（向量圖叢集在 `vector_graphics.figures`，區塊分類則在 `figure` 區塊），但 LiteParse **不負責重建圖的語意**。官方在 ParseBench 基準中也直言「所有這類工具在圖表（Charts）上的分數都接近零，沒有任何工具能重建圖表資料」，LiteParse 在 `Charts` 類別的分數為 0.013 左右[^readme]。此外，LiteParse 預設**不含任何 ML 模型或視覺模型**，所有版面與重建皆為規則式啟發法[^markdown][^readme]。

### 5. 頁面截圖與裁切流程

LiteParse 提供 `lit screenshot` 命令，可將每頁渲染為 PNG（可指定 `--dpi`、`--target-pages`），並回報是否為空白頁等資訊[^readme][^blocks]。然而官方 API **沒有**「依邊界框裁切出單一圖片區域」的內建方法：使用者可取得 `figure` 區塊或 `vector_graphics.figures` 的邊界框，但必須自行以外部影像函式庫（如 sharp、Pillow）將整頁截圖裁切[^blocks]。換算方式是視覺引用指南提供的 `scaleFactor = dpi / 72`（PDF 點換算為像素，座標原點在左上、Y 向下），且 `parse()` 與 `screenshot()` 須使用相同 DPI（預設 150）[^blocks]。`crop_box` 選項則是依頁面四邊比例裁切整頁的輸出路徑，並非依圖形 bbox 裁切[^blocks]。官方「視覺引用（Visual Citations）」指南以「整頁截圖＋座標標記」示範；`extract_content_bounds` 另可取得頁面實際內容邊界框以去除白邊[^blocks]。

### 6. 偵測可靠度與限制

官方文件未描述 `figures` 叢集的具體演算法、合併規則、或跨欄圖形的處理方式，只說明是規則式啟發法[^readme][^blocks]。因此對於節點、箭頭、文字標籤混雜的複雜狀態機圖，是否會被完整聚成單一 bbox、或被文字切割成多塊，官方沒有提供保證；文件亦未提及特定於狀態機圖的測試[^blocks]。此外，若圖形是純點陣圖片而非向量繪圖，則不屬於 `vector_graphics.figures`，而是透過 `figure` 區塊或 `--extract-images` 處理[^readme][^blocks]。建議對目標論文實際執行 `--extract-vector-graphics --extract-blocks` 驗證 bbox 是否覆蓋整張狀態機圖。

## 若仍要解「狀態機圖」的建議路徑

1. **LiteParse 當作前處理並取得 bbox**：用 `--extract-vector-graphics` 取得 `vector_graphics.figures` 的圖形邊界框、用 `--extract-blocks` 取得 `figure` 區塊的 `bbox`、用 `screenshot --dpi 300` 取得整頁高解析 PNG[^readme][^markdown][^blocks]。
2. **自行裁切圖示（或送視覺模型）**：依 bbox 乘上 `dpi / 72` 換算像素後，以 Pillow／sharp 裁切頁面截圖即得單張狀態機圖；若需要語意再交給具視覺能力的多模態模型做「圖轉文字／圖轉 Mermaid」描述[^blocks]。
3. **改用為學術論文設計的解析器**：如 MinerU，它針對學術／科學 PDF 設計，能抽取文字、表格、公式與圖片，將向量圖以裁切圖片檔（預設 WebP）輸出並以 Markdown 連結引用，公式以專用模型辨識為 LaTeX，另提供 VLM 後端（需 GPU）用於版面與內容辨識；但其 VLM 主要用於版面與內容辨識，對圖片的「語意描述」並非內建核心功能[^mineru]。若需雲端高準確度，LiteParse 官方亦建議改用 LlamaParse[^readme]。

## LiteParse 能力總表

| 需求 | LiteParse 支援度 | 說明 |
|---|---|---|
| 純文字抽取 | 佳 | PDFium 文字＋邊界框，規則式版面重建[^readme] |
| 多欄學術排版 | 中 | 依賴 Grid Projection，官方建議複雜版面改用 LlamaParse[^readme] |
| 偽代碼文字 | 中～佳 | 可辨識為 `code` 區塊，含 `lines`／`lang`／`bbox`[^markdown][^blocks] |
| 公式（LaTeX） | 差 | 評測 `arxiv_math`／`old_scans_math` 皆 0.0%[^readme] |
| 向量圖幾何資料 | 有（JSON） | `--extract-vector-graphics` 輸出 shapes／lines／figures[^readme][^blocks] |
| 圖形區域偵測（bbox） | 有 | `vector_graphics.figures` 為繪圖操作叢集的 bbox；`extract-blocks` 提供 `figure` 區塊 bbox[^blocks] |
| 向量圖語意理解 | 無 | 無視覺／語言模型，圖表分數近零[^markdown][^readme] |
| Markdown 呈現圖形 | 僅佔位符 | 向量圖不輸出至 Markdown；僅內嵌點陣圖以佔位符引用[^markdown] |
| 頁面截圖 | 有 | `lit screenshot`，可設定 DPI 與頁碼[^readme][^blocks] |
| 依邊界框裁切圖片 | 無內建（有 bbox） | 需自行乘 `dpi/72` 後以外部影像函式庫裁切[^blocks] |
| 內嵌圖片抽取 | 有（選用） | `--extract-images`，可輸出雜湊去重後的圖片檔[^readme] |

## 結論

若需求是「辨識出這裡是圖形而非文字，並建立 bbox 以便裁切」，LiteParse **做得到**：`--extract-vector-graphics` 的 `vector_graphics.figures` 會把向量繪圖聚成示意圖／圖表區域並給出 bbox，官方文件亦明確以此用途描述[^blocks]；`--extract-blocks` 則以 `kind: "figure"` 的區塊提供 bbox 與 `id`／`format`[^blocks][^readme]。不過裁切沒有內建 API，需搭配 `lit screenshot` 與外部影像函式庫，依 `dpi / 72` 換算座標自行裁切[^blocks]。複雜狀態機圖的叢集可靠度官方未保證，需實測驗證；若還要語意理解或高準確公式辨識，才需外接視覺模型或改用 MinerU／LlamaParse[^readme][^mineru]。

[^readme]: run-llama. (n.d.). *liteparse* [GitHub repository]. Retrieved 2026-12-29, from https://github.com/run-llama/liteparse
[^markdown]: LlamaIndex. (n.d.). *Markdown output* [Documentation]. Retrieved 2026-12-29, from https://developers.llamaindex.ai/liteparse/guides/markdown/
[^blocks]: LlamaIndex. (n.d.). *Extraction* [Documentation]. Retrieved 2026-12-29, from https://developers.llamaindex.ai/liteparse/guides/extraction/
[^mineru]: OpenDataLab. (n.d.). *MinerU* [GitHub repository]. Retrieved 2026-12-29, from https://github.com/opendatalab/MinerU
