# 將 PDF 渲染為影像的自由與開源軟體方案

本報告整理可將 PDF 頁面點陣化（rasterize）為 PNG、JPEG、TIFF 等影像的自由與開源軟體（Free and Open Source Software, FOSS），涵蓋命令列工具、函式庫與各語言綁定，並比較其授權條款、渲染引擎與適用情境。資料擷取日期為 2026-12-18。

## 核心渲染引擎

PDF 轉影像的工具大多建立於少數幾個渲染引擎之上：

- **Poppler**：源自 Xpdf 3.0 的 C++ 函式庫，採用 GPL 授權，官方儲存庫位於 freedesktop.org 的 GitLab[^poppler]。其命令列工具 `pdftoppm` 使用內建的 Splash 後端，`pdftocairo` 則使用 Cairo 後端，後者支援 PNG、JPEG、TIFF、SVG 等更多格式且反鋸齒品質較佳[^pdftoppm][^pdftocairo]。
- **MuPDF**：Artifex 開發的輕量高效能渲染引擎，支援 PDF、XPS、EPUB 等格式，採用 AGPL v3 授權（另提供商業授權）；其命令列工具 `mutool` 的 `draw` 與 `convert` 子命令可將頁面輸出為 PNG 等影像[^mupdf][^mutool]。
- **PDFium**：Chromium 專案使用的 PDF 渲染引擎，採用 BSD 與 Apache 2.0 的寬鬆授權，GitHub 上的 chromium/pdfium 鏡像已於 2023 年封存，上游開發位於 Google 的 Git 代管服務[^pdfium]。
- **Ghostscript**：歷史悠久的 PostScript/PDF 解譯器與光柵化處理器，透過 `png16m`、`jpeg` 等輸出裝置產生影像；採用 AGPL v3 授權（另提供商業授權）[^ghostscript]。
- **Xpdf**：Glyph & Cog 維護的 PDF 工具組，為 Poppler 的上游來源，以 GPL 或商業授權釋出[^xpdf]。

```mermaid
flowchart LR
    PDF[PDF 檔案] --> A[Poppler Splash / Cairo]
    PDF --> B[MuPDF Fitz]
    PDF --> C[PDFium]
    PDF --> D[Ghostscript]
    A --> IMG[PNG / JPEG / TIFF]
    B --> IMG
    C --> IMG
    D --> IMG
```

## 命令列工具

| 工具 | 所屬專案 | 授權 | 說明 |
|---|---|---|---|
| `pdftoppm` | Poppler | GPL | 使用 Splash 後端，預設 150 DPI，輸出 PPM、PNG、JPEG、TIFF[^pdftoppm] |
| `pdftocairo` | Poppler | GPL | 使用 Cairo 後端，可輸出 PNG、JPEG、TIFF、SVG、PDF 等[^pdftocairo] |
| `mutool draw` / `mutool convert` | MuPDF | AGPL v3 | 支援 PDF、XPS、EPUB、CBZ，預設 72 DPI[^mutool] |
| `gs` | Ghostscript | AGPL v3 | 以 `-sDEVICE=png16m` 等裝置參數控制輸出格式與解析度[^ghostscript] |

Poppler 的範例指令為 `pdftoppm -png -r 300 input.pdf output`[^pdftoppm]；Ghostscript 的範例為 `gs -dBATCH -dNOPAUSE -sDEVICE=png16m -r300 -sOutputFile=page_%03d.png input.pdf`[^ghostscript]。

## 程式語言綁定與函式庫

| 名稱 | 語言 | 底層引擎 | 授權 | GitHub 星數 | 說明 |
|---|---|---|---|---|---|
| pypdfium2 | Python | PDFium | Apache 2.0 / BSD | 885 | 以 ctypes 呼叫預編譯 PDFium，支援 Pillow、NumPy 等影像轉換[^pypdfium2] |
| PyMuPDF | Python | MuPDF | AGPL v3 | 11.4k | 以 `page.get_pixmap()` 輸出點陣圖，廣泛用於文件處理流程[^pymupdf] |
| pdf2image | Python | Poppler | MIT | 2.0k | 以子行程呼叫 `pdftoppm` 或 `pdftocairo`，回傳 PIL Image 清單[^pdf2image] |
| pdf-rs / pdf_render | Rust | Pathfinder | MIT | 1.7k | 純 Rust 的 PDF 解析與渲染實作，仍屬實驗性[^pdfrs] |
| go-fitz | Go | MuPDF | AGPL v3 | 649 | 透過 CGo 包裝 MuPDF，可將頁面輸出為 Go 的 image.Image[^gofitz] |
| go-pdfium | Go | PDFium | MIT | 390 | 支援 CGo 與 WebAssembly 後端，提供頁面渲染 API[^gopdfium] |
| MuPDF.js（npm 套件 `mupdf`） | Node.js / 瀏覽器 | MuPDF | AGPL v3 | 615 | Artifex 官方 JavaScript 綁定，以 WebAssembly 執行，無原生相依[^mupdfjs] |

## 間接或整合型工具

- **libvips**：LGPL-2.1+ 影像處理函式庫，本身不解析 PDF，而是依序嘗試透過 PDFium、poppler-glib 或 ImageMagick 載入 PDF 頁面再輸出影像，GitHub 星數約 11.9k[^libvips]。
- **ImageMagick**：採用 ImageMagick License，執行 `magick input.pdf output.png` 時實際上將 PDF 渲染委派給 Ghostscript，因此必須安裝 Ghostscript 才能運作，GitHub 星數約 18.1k[^imagemagick]。
- **Inkscape**：GPL v2 的向量圖形編輯器，可匯入 PDF（透過 Poppler 或內建解析）並匯出 PNG，適合需要編輯向量內容的情況，但不適合大批次轉換[^inkscape]。
- **Stirling-PDF**：以 Docker 或桌面應用形式提供的 PDF 工具平台，內含影像轉換等多項功能，GitHub 星數約 99.2k；核心程式碼採 MIT 授權，部分目錄採 Stirling PDF User License，屬開放核心模式[^stirling]。

## 選型考量

1. **授權相容性**：AGPL v3 的 MuPDF、Ghostscript 與依賴 MuPDF 的 PyMuPDF、go-fitz、MuPDF.js，若用於對外提供網路服務，可能觸發原始碼釋出義務，除非向 Artifex 取得商業授權[^mupdf][^ghostscript]。PDFium 為 BSD 風格授權，Poppler 為 GPL，授權條件依使用方式而異[^pdfium][^poppler]。
2. **輸出品質與速度**：`pdftocairo` 的 Cairo 後端反鋸齒較佳，`pdftoppm` 的 Splash 後端在簡單文件上較快[^pdftocairo][^pdftoppm]。MuPDF 以輕量快速著稱[^mupdf]。
3. **部署環境**：系統層級可直接安裝 poppler-utils、mupdf-tools 或 ghostscript；Python 生態中若需非 Copyleft 授權，pypdfium2 搭配預編譯 wheel 較易部署[^pypdfium2]；需跨平台且不想編譯 C 函式庫時，可考慮 go-pdfium 的 WebAssembly 後端[^gopdfium]。
4. **相依關係**：pdf2image、ImageMagick、libvips 等工具本身不包含渲染器，實際能力取決於底層的 Poppler、Ghostscript 或 PDFium[^pdf2image][^imagemagick][^libvips]。

[^poppler]: Poppler. (n.d.). *Poppler PDF rendering library*. Retrieved 2026-12-18, from https://poppler.freedesktop.org/
[^pdftoppm]: Arch Linux. (n.d.). *pdftoppm(1) man page*. Retrieved 2026-12-18, from https://man.archlinux.org/man/pdftoppm.1
[^pdftocairo]: Arch Linux. (n.d.). *pdftocairo(1) man page*. Retrieved 2026-12-18, from https://man.archlinux.org/man/pdftocairo.1
[^mupdf]: Artifex Software. (n.d.). *MuPDF*. Retrieved 2026-12-18, from https://github.com/ArtifexSoftware/mupdf
[^mutool]: Arch Linux. (n.d.). *mutool(1) man page*. Retrieved 2026-12-18, from https://man.archlinux.org/man/mutool.1
[^pdfium]: Chromium project. (n.d.). *PDFium*. Retrieved 2026-12-18, from https://github.com/chromium/pdfium
[^ghostscript]: Artifex Software. (n.d.). *Ghostscript*. Retrieved 2026-12-18, from https://www.ghostscript.com/
[^xpdf]: Glyph & Cog. (n.d.). *XpdfReader*. Retrieved 2026-12-18, from https://www.xpdfreader.com/
[^pypdfium2]: pypdfium2 team. (n.d.). *pypdfium2*. Retrieved 2026-12-18, from https://github.com/pypdfium2-team/pypdfium2
[^pymupdf]: Artifex Software. (n.d.). *PyMuPDF*. Retrieved 2026-12-18, from https://github.com/pymupdf/PyMuPDF
[^pdf2image]: Belval, E. (n.d.). *pdf2image*. Retrieved 2026-12-18, from https://github.com/Belval/pdf2image
[^pdfrs]: pdf-rs contributors. (n.d.). *pdf-rs*. Retrieved 2026-12-18, from https://github.com/pdf-rs/pdf
[^gofitz]: gen2brain. (n.d.). *go-fitz*. Retrieved 2026-12-18, from https://github.com/gen2brain/go-fitz
[^gopdfium]: Klippa. (n.d.). *go-pdfium*. Retrieved 2026-12-18, from https://github.com/klippa-app/go-pdfium
[^mupdfjs]: Artifex Software. (n.d.). *MuPDF.js*. Retrieved 2026-12-18, from https://github.com/ArtifexSoftware/mupdf.js and https://www.npmjs.com/package/mupdf
[^libvips]: Cupitt, J. (n.d.). *libvips*. Retrieved 2026-12-18, from https://github.com/libvips/libvips
[^imagemagick]: ImageMagick Studio. (n.d.). *ImageMagick*. Retrieved 2026-12-18, from https://imagemagick.org/
[^inkscape]: Inkscape Project. (n.d.). *Inkscape*. Retrieved 2026-12-18, from https://inkscape.org/
[^stirling]: Stirling-Tools. (n.d.). *Stirling-PDF*. Retrieved 2026-12-18, from https://github.com/Stirling-Tools/Stirling-PDF
