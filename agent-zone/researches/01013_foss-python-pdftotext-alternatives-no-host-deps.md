# pdftotext 的 FOSS 純 Python 替代方案：無需安裝宿主系統依賴

## 摘要

`pdftotext` 是 poppler-utils 提供的命令列工具，用來從 PDF 擷取純文字，但需要系統安裝 `poppler-utils`（或 Windows/macOS 對應的 poppler 二進位檔）[^pdftotext-man]。若希望「只在 Python 內完成、不裝宿主依賴」，可選用純 Python 套件 `pdfminer.six`、`pypdf` 與 `pdfplumber`；三者皆為寬鬆授權（MIT/BSD），透過 `pip install` 即可，不需要 poppler、qpdf 等系統程式[^pdfminer-pypi][^pypdf-pypi][^pdfplumber-pypi]。若可接受「自帶二進位函式庫的 wheel」，`pypdfium2` 與 `PyMuPDF` 亦無需宿主依賴，且速度與排版還原度更佳，但前者使用 ctypes 綁定 PDFium、後者授權為 AGPL v3[^pypdfium2][^pymupdf]。`pdf2image` 只是 poppler 命令列工具（`pdftoppm`）的包裝，不能達成「去宿主依賴」的目標[^pdf2image]。

## 背景：`pdftotext` 的角色

`pdftotext` 將 PDF 內容串流轉成純文字，常見選項包含 `-layout`（保留實體排版）與 `-raw`（保留內容串流順序），是 poppler-utils 的一部分[^pdftotext-man]。它效能極佳（C++ 引擎），但列為系統級依賴，且授權為 GPL-2.0-or-later[^pdftotext-man]。在容器、serverless 或跨平台 Python 專案中，這常造成部署負擔。

```mermaid
flowchart LR
    A["PDF 檔案"] --> B{"選擇擷取路線"}
    B -->|"純 Python"| C["pdfminer.six"]
    B -->|"純 Python 輕量"| D["pypdf"]
    B -->|"純 Python 表格/視覺除錯"| E["pdfplumber（底層 pdfminer.six）"]
    B -->|"自帶 wheel 二進位"| F["pypdfium2 或 PyMuPDF"]
    C --> G["純文字 / 版面分析 / 字元座標"]
    D --> H["基本文字 / 合併分割加密"]
    E --> I["表格擷取 / 字元座標"]
    F --> J["高速文字 / 渲染 / 表格"]
```

## 候選方案總覽

| 套件 | 授權 | 實作型態 | 宿主系統依賴 | 安裝需求 | 主要特點 |
|---|---|---|---|---|---|
| **pdfminer.six** | MIT | 純 Python | 無 | `pip install pdfminer.six` | 最完整的 PDF 剖析與版面分析，字元座標、字型、顏色資訊 |
| **pypdf** | BSD-3-Clause | 純 Python | 無 | `pip install pypdf` | 最輕量、速度快，亦可合併/分割/加密 PDF；文字排版能力較弱 |
| **pdfplumber** | MIT | 純 Python（建構於 pdfminer.six） | 無 | `pip install pdfplumber` | 最佳表格擷取、易用 API、視覺除錯 |
| **pypdfium2** | Apache-2.0 / BSD-3-Clause | ctypes 綁定 PDFium（wheel 自帶） | 無（有 pre-built wheel 時） | `pip install pypdfium2` | 文字擷取與頁面渲染兼具、授權寬鬆 |
| **PyMuPDF** | AGPL v3 | C 擴充（wheel 自帶 MuPDF） | 無（有 pre-built wheel 時） | `pip install pymupdf` | 速度最快、功能最廣（表格、OCR、版面分析），但 AGPL |
| **borb** | AGPL v3（雙授權） | 純 Python | 無 | `pip install borb` | 功能偏 PDF 操作，文字擷取較不成熟、維護活性低 |
| **pdf2image** | MIT | 包裝 poppler CLI | **需要 poppler** | `apt install poppler-utils` | 僅轉圖不擷字，違反需求 |

資料來源：各套件 PyPI 與 GitHub 專案頁面[^pdfminer-pypi][^pypdf-pypi][^pdfplumber-pypi][^pypdfium2][^pymupdf][^borb][^pdf2image]。

## 純 Python 三本柱詳細比較

### pdfminer.six

- **版本與維護**：最新版本 `20260107`（2026-01-07），MIT 授權，Python >= 3.10[^pdfminer-pypi]。
- **依賴**：硬依賴僅 `charset-normalizer` 與 `cryptography`，皆為 pip 可安裝的純 Python 套件；選用 `[image]` 額外安裝 Pillow 才可擷取嵌圖[^pdfminer-pypi]。
- **能力**：直接從 PDF 內容串流擷取文字，提供精確位置、字型、顏色；內建版面分析（LAParams）、支援 CJK 與直排、RC4/AES 加密、AcroForm、目錄（TOC）與標記內容，可輸出文字、HTML、hOCR、XML[^pdfminer-pypi]。
- **定位**：最能還原 `pdftotext -layout` 效果且完全純 Python 的選擇，亦是 pdfplumber 的底層引擎。

### pypdf

- **版本與維護**：最新版本 `7.4.2`（PyPI 顯示 2026-12-19），BSD-3-Clause，Python >= 3.10[^pypdf-pypi]。
- **依賴**：幾乎零依賴（Python < 3.11 才需 `typing_extensions`）；加密、字型、圖片、RTL 文字等為可選 extras[^pypdf-pypi]。
- **能力**：擷取文字與中介資料，亦擅長合併、分割、裁切、旋轉、加密/解密與表單填寫；但文字擷取屬 layout-agnostic，無字元級座標，已知在 CJK、TeX 產生之 PDF 容易出現多餘或遺漏空白[^pypdf-pypi][^paper-arxiv]。
- **定位**：輕量、最快且零系統依賴；若只需「大致文字」或同時要做 PDF 編輯，首選。

### pdfplumber

- **版本與維護**：最新版本 `0.11.11`（2026-11-21），MIT 授權，Python >= 3.8[^pdfplumber-pypi]。
- **依賴**：依賴 `pdfminer.six==20260107`、`Pillow>=13.0.0`、`pypdfium2>=5.15.2`；皆可由 pip 安裝 wheel，不需宿主工具[^pdfplumber-pypi]。
- **能力**：提供 `extract_text()`（含 `layout=True`）、`extract_words()`、`extract_text_lines()`、字元級座標（x0/x1/top/bottom、字型、大小、顏色矩陣），以及同類工具中最佳的表格擷取（`lines`/`text`/`explicit` 策略）與視覺除錯 `.to_image()`；不做 OCR 與 PDF 產生[^pdfplumber-pypi]。
- **定位**：若目標是表格或需要友善 API 的版面保留文字，選 pdfplumber。注意其依賴含 Pillow 與 pypdfium2 wheel，嚴格說「非零第三方套件」，但全部可由 pip 完成、無需宿主系統安裝。

## 自帶 wheel 二進位方案（廣義無宿主依賴）

### pypdfium2

- **版本與授權**：最新 `5.15.2`，Apache-2.0 / BSD-3-Clause 雙授權，Python >= 3.6[^pypdfium2]。
- **機制**：以 ctypes 綁定 PDFium（C++），wheel 內嵌各平台預編譯 PDFium 二進位檔；在支援平台安裝時無需額外系統套件，若平台沒有 wheel 才需 C/C++ 工具鏈自行編譯[^pypdfium2]。
- **能力**：文字擷取、頁面渲染成點陣圖、註解、表單、連結、書籤，速度與品質皆優於多數純 Python 方案；學術比較中與 PyMuPDF 同屬文字擷取表現最佳者[^pypdfium2][^paper-arxiv]。

### PyMuPDF

- **版本與授權**：最新 `2.3`（2026-12-18），AGPL v3（另有商業授權），Python 3.11–3.15，wheel 自帶 MuPDF[^pymupdf]。
- **能力**：速度可達純 Python 方案數倍至數十倍；提供 `get_text("text"|"dict"|"blocks"|"words")`、`find_tables()` 與 `to_markdown()`、ML 版面分析、OCR（Tesseract 需另裝，RapidOCR 可 pip 安裝）[^pymupdf][^paper-arxiv]。
- **注意**：AGPL v3 對閉源商業使用有授權傳染風險，需評估相容性[^pymupdf]。

## 應避免或需注意的套件

- **pdf2image**：直接呼叫 poppler 的 `pdftoppm`/`pdftocairo`，安裝時必須有 poppler，且只輸出圖片不做文字擷取[^pdf2image]。
- **borb**：純 Python、無系統依賴，但授權 AGPL v3 且維護活性較低、文字擷取成熟度不如前三者[^borb]。
- **OCR 路線**：若 PDF 是掃描影像，上述所有文字層擷取工具都無能為力，需另外接 OCR（如 RapidOCR、Tesseract）；Tesseract 本身就需要系統安裝[^pymupdf]。

## 學術比較：品質與速度的取捨

Adhikari 與 Agarwal（2024）以 DocLayNet 的 6 類文件、每類 800 份，比較 10 種 PDF 剖析工具（含 pypdf、pdfminer.six、pdfplumber、PyMuPDF、pypdfium2 等）[^paper-arxiv]：

- **文字擷取**：PyMuPDF 與 pypdfium2 整體表現最佳；所有工具在 Scientific 與 Patent 類別都較吃力；pypdf 在 Scientific 類別明顯落後[^paper-arxiv]。
- **表格偵測**：PyMuPDF 在 Manual 類別最佳，TATR 在 Finance/Patent/Law/Scientific 表現突出，Camelot 在 Tender 類別最佳；純 Python 方案中 pdfplumber 提供專門的表格 API，是實務首選[^paper-arxiv][^pdfplumber-pypi]。
- **速度**：C 引擎（PyMuPDF、pypdfium2、pdftotext）快於純 Python；純 Python 中以 pypdf 最快，pdfplumber/pdfminer.six 因版面分析較慢[^pymupdf][^paper-arxiv]。

## 建議選擇

```mermaid
flowchart TD
    Q1{"需要完全純 Python 且零第三方 C 擴充?"}
    Q1 -->|是| Q2{"主要任務是表格?"}
    Q2 -->|是| P1["pdfplumber"]
    Q2 -->|否| Q3{"需要版面分析與字元座標?"}
    Q3 -->|是| P2["pdfminer.six"]
    Q3 -->|否| Q4{"同時要 PDF 合併/分割/加密?"}
    Q4 -->|是| P3["pypdf"]
    Q4 -->|否| P2
    Q1 -->|可接受 wheel 自帶二進位| Q5{"授權可接受 AGPL?"}
    Q5 -->|是| P4["PyMuPDF（最快、功能最廣）"]
    Q5 -->|否| P5["pypdfium2（Apache/BSD）"]
```

- **只想要 `pdftotext` 的直接替代、維持排版**：`pdfminer.six` 的 `pdf2txt.py` CLI，或 `pdfplumber` 的 `extract_text(layout=True)`。
- **極致輕量與速度**：`pypdf`。
- **表格與複雜版面**：`pdfplumber`（純 Python 路線）或 `PyMuPDF`（速度與功能路線，注意 AGPL）。
- **不想處理任何 C 工具鏈、但接受 wheel**：`pypdfium2`，授權最寬鬆的非純 Python 選項。

## 參考文獻

[^pdftotext-man]: Debian Manpages. (n.d.). pdftotext(1) - Poppler manual. Retrieved 2026-12-18, from https://manpages.debian.org/testing/poppler-utils/pdftotext.1.en.html
[^pdfminer-pypi]: PyPI. (2026, January 7). pdfminer.six. Retrieved 2026-12-18, from https://pypi.org/project/pdfminer.six/
[^pypdf-pypi]: PyPI. (2026, December 19). pypdf. Retrieved 2026-12-18, from https://pypi.org/project/pypdf/
[^pdfplumber-pypi]: PyPI. (2026, November 21). pdfplumber. Retrieved 2026-12-18, from https://pypi.org/project/pdfplumber/
[^pypdfium2]: PyPI. (n.d.). pypdfium2. Retrieved 2026-12-18, from https://pypi.org/project/pypdfium2/
[^pymupdf]: PyPI. (2026, December 18). PyMuPDF. Retrieved 2026-12-18, from https://pypi.org/project/pymupdf/
[^borb]: PyPI. (n.d.). borb. Retrieved 2026-12-18, from https://pypi.org/project/borb/
[^pdf2image]: PyPI. (n.d.). pdf2image. Retrieved 2026-12-18, from https://pypi.org/project/pdf2image/
[^paper-arxiv]: Adhikari, N. S., & Agarwal, S. (2024). A Comparative Study of PDF Parsing Tools Across Diverse Document Categories. arXiv. Retrieved 2026-12-18, from https://arxiv.org/abs/2410.09871
