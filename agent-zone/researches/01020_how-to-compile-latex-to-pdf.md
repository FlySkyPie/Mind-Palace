# 如何將 LaTeX (.tex) 原始碼編譯為 PDF

本文說明從 `.tex` 原始碼產生 PDF 的完整流程：先安裝 TeX 發行版，再選擇編譯引擎，接著處理交叉引用與參考文獻所需的多趟編譯，最後介紹 `latexmk` 與 `tectonic` 等自動化工具。本文假設讀者第一次接觸 LaTeX 編譯，所有必要背景均包含在本文中。

## 1. 基本原理：為什麼通常要編譯多趟

LaTeX 的編譯器本質上是單次處理流程，無法在文件中跳躍處理未來的標號與參考，因此目錄、交叉引用（`\ref`、`\label`）、參考文獻等資料會先寫入輔助檔（如 `.aux`、`.toc`、`.lof`、`.lot`），下一趟編譯時再讀回並解析[^wikibooks-basics]。這也是為什麼單純執行一次 `pdflatex` 常會看到 `LaTeX Warning: Label(s) may have changed. Rerun to get cross-references right.` 的提示，而交叉引用至少需要編譯兩次才會正確[^wikibooks-labels]。

若文件使用 BibTeX 管理參考文獻，標準流程是四道指令：先 `pdflatex` 產生 `.aux`，再 `bibtex` 讀取 `.aux` 與 `.bib` 產生 `.bbl`，然後再跑兩次 `pdflatex` 讓引用與標號穩定[^wikibooks-bib]。

## 2. 前置步驟：安裝 TeX 發行版

LaTeX 並非獨立程式，而是建構在 TeX 排版引擎之上的格式；要使用 LaTeX，必須先安裝一套 TeX 發行版，其中包含引擎、巨集套件、字型與工具[^latex-get]。常見選擇如下：

- **TeX Live**：跨平台（Linux、macOS、Windows）的社群標準發行版，套件管理工具為 `tlmgr`；完整安裝約 7 GB，也可選較小的 scheme[^texlive-quickinstall][^latex-get]。
- **MacTeX**：macOS 上的 TeX Live 原生安裝包，內含 TeXShop、TeX Live Utility 等圖形工具，支援 Intel 與 Apple Silicon[^mactex]。
- **MiKTeX**：Windows 上常見，基本安裝約 140 MB，最大特色是編譯時可自動下載缺少的套件；Linux 與 macOS 也有版本[^miktex-install][^latex-get]。
- **Tectonic**：以 Rust 實作、基於 XeTeX 與 TeX Live 的現代化引擎，單一執行檔約 10 MB，編譯時自動從 bundle 下載所需套件[^tectonic-site]。

Linux 上最簡單的安裝方式是用系統套件管理器，例如 Ubuntu/Debian 的 `sudo apt-get install texlive-full`、Fedora 的 `sudo dnf install texlive-scheme-full`、Arch 的 `sudo pacman -S texlive-most`；但這些套件常比官方最新版舊[^latex-get]。若需要最新版，可從 CTAN 下載 `install-tl-unx.tar.gz` 並以 `perl ./install-tl --no-interaction` 安裝，或加上 `--scheme=small` 安裝精簡版；安裝後需將 TeX Live 的 bin 目錄加入 `PATH`[^texlive-quickinstall]。

macOS 建議直接下載 MacTeX 的 `.pkg` 安裝檔[^mactex]。Windows 則可下載 TeX Live 的 `install-tl-windows.exe` 或 MiKTeX 的安裝程式[^miktex-install]。

安裝完成後可用 `tex --version` 確認版本，並以 `pdflatex sample2e.tex` 測試是否可產生 `sample2e.pdf`[^texlive-quickinstall]。

## 3. 選擇編譯引擎

現代常用的 LaTeX 引擎有 `pdflatex`、`xelatex`、`lualatex` 三種，三者都能直接從 `.tex` 產生 PDF[^wikibooks-basics][^wikibooks-export]。傳統的 `latex` 引擎則輸出 DVI，需再經 `dvipdfmx` 或 `dvips` 轉換；由於 DVI 不嵌入字型且無法使用超連結等 PDF 功能，一般建議直接使用可產生 PDF 的引擎[^wikibooks-export][^wikibooks-installation]。

各引擎特性比較如下：

| 引擎 | 指令 | 輸出 | 主要特性 |
|---|---|---|---|
| pdfTeX | `pdflatex file.tex` | PDF（直接） | 速度快、相容性高；原生不支援系統 OpenType/TrueType 字型 |
| XeTeX | `xelatex file.tex` | PDF（直接） | 支援 Unicode、OpenType/TrueType 系統字型、雙向文字 |
| LuaTeX | `lualatex file.tex` | PDF（直接） | 支援 Unicode 與系統字型，並內嵌 Lua 腳本能力 |
| 傳統 LaTeX | `latex file.tex` | DVI | 原始引擎，需再轉換為 PDF |

以上引擎差異整理自 LaTeX 官方安裝說明與 Wikibooks 的 LaTeX 教學文件[^latex-get][^wikibooks-export][^wikibooks-basics]。

選擇建議：一般文件用 `pdflatex` 即可；需要系統字型、Unicode 或非拉丁文字（例如中文）時改用 `xelatex`；需要 Lua 腳本或 OpenType 進階功能時使用 `lualatex`[^latex-get]。若使用 `fontspec` 套件指定 `.ttf`/`.otf` 字型，需搭配 XeTeX 或 LuaTeX[^tectonic-site]。

## 4. 手動編譯流程

最簡單的文件只需執行一次引擎指令：

```bash
pdflatex myfile.tex
```

若含有目錄或交叉引用，需執行兩次[^wikibooks-labels]：

```bash
pdflatex myfile.tex
pdflatex myfile.tex
```

若使用 BibTeX 參考文獻，標準四道指令為[^wikibooks-bib]：

```bash
pdflatex myfile.tex
bibtex myfile
pdflatex myfile.tex
pdflatex myfile.tex
```

其中 `bibtex` 的參數是不含副檔名的名稱（或直接寫 `myfile.aux`）；若使用 `biblatex` 搭配 `backend=biber`，則改呼叫 `biber myfile`[^latexmk-manual]。若使用索引（index），流程為 `pdflatex`、`makeindex`、再 `pdflatex`[^texlive-quickinstall]。

在 Unix/Linux 上也可以用 `Makefile` 包裝上述流程，例如[^wikibooks-bib]：

```makefile
latex_source_code.pdf: latex_source_code.tex latex_source_code.bib
	pdflatex latex_source_code.tex
	bibtex latex_source_code.aux
	pdflatex latex_source_code.tex
	pdflatex latex_source_code.tex
```

若使用傳統 DVI 路線，則為[^texlive-quickinstall]：

```bash
latex myfile.tex
dvipdfmx myfile.dvi
```

## 5. 使用 latexmk 自動處理多趟編譯

`latexmk` 是一個 Perl 腳本，會自動判斷需要執行哪些編譯器與幾趟，並在 `.aux` 變更時自動重跑 LaTeX，在 `.bbl` 缺少或過期時呼叫 `bibtex`/`biber`，也能處理 `makeindex`、`xindy` 等工具[^latexmk-manual]。基本用法為[^wikibooks-basics]：

```bash
latexmk -pdf file.tex        # 使用 pdflatex
latexmk -xelatex file.tex    # 使用 xelatex
latexmk -lualatex file.tex   # 使用 lualatex
```

常用選項整理如下（依 latexmk 官方手冊）[^latexmk-manual]：

| 選項 | 作用 |
|---|---|
| `-pdf` | 以 pdflatex 產生 PDF，並關閉不相容的 dvi/ps 輸出 |
| `-xelatex`（等同 `-pdfxe`） | 以 xelatex 編譯；latexmk 會先以 `-no-pdf` 產生 `.xdv`，結束後再呼叫 `xdvipdfmx` 轉成 PDF |
| `-lualatex`（等同 `-pdflua -dvi- -ps-`） | 以 lualatex 產生 PDF |
| `-pvc` | 連續預覽模式：編譯後開啟檢視器並監看原始檔，存檔即自動重編；一次只能處理一個文件 |
| `-cd` | 先切換到主檔所在目錄再編譯，讓產物落在原始檔旁 |
| `-c` | 清除可重新產生的暫時檔（保留 `.dvi`、`.ps`、`.pdf`） |
| `-C` | 同 `-c`，但一併刪除 `.dvi`、`.ps`、`.pdf` |
| `-gg` | 清除所有產物後重新完整編譯 |
| `-g` | 強制完整重新編譯 |
| `-output-directory=DIR` | 將輸出檔放到指定目錄 |
| `-f` | 發生錯誤仍繼續編譯 |
| `-interaction=nonstopmode` | 不在錯誤處停下等待輸入 |
| `-silent` | 減少輸出訊息 |

例如要持續監看並編譯，可執行 `latexmk -pvc -pdf document.tex`；若要從乾淨狀態重新建置，可執行 `latexmk -C && latexmk -pdf main.tex`[^latexmk-manual]。

若想傳遞額外參數給引擎，可使用 `-pdflatex="pdflatex --shell-escape %O %S"`；同理可用 `-xelatex="..."` 或 `-lualatex="..."` 自訂指令[^latexmk-manual]。

### 透過 latexmkrc 設定專案

`latexmk` 會依序讀取系統 RC、使用者 RC（`$XDG_CONFIG_HOME/latexmk/latexmkrc` 或 `$HOME/.latexmkrc`）、目前目錄的 `latexmkrc` 或 `.latexmkrc`，以及 `-r <rcfile>` 指定的檔案；這些檔案內容是 Perl 賦值敘述[^latexmk-manual]。常見設定例如：

```perl
$pdf_mode = 5;                  # 1=pdflatex, 2=ps2pdf, 3=dvipdf, 4=lualatex, 5=xelatex
$pdflatex = 'xelatex -synctex=1 -interaction=nonstopmode %O %S';
$bibtex_use = 2;                # 控制 bbl 檔的清理行為
$clean_ext = 'run.xml bcf';     # -c/-C 時額外清除的副檔名
$do_cd = 1;                     # 預設切換到主檔目錄
```

其中 `$pdf_mode` 對應的引擎編號為：1 是 pdflatex、2 是 ps2pdf、3 是 dvipdf、4 是 lualatex、5 是 xelatex[^latexmk-manual]。把設定檔放在專案根目錄後，直接執行 `latexmk` 即會套用[^latexmk-manual]。

## 6. 現代替代方案：Tectonic

Tectonic 是基於 XeTeX 引擎與 TeX Live 套件的現代化編譯器，以 Rust 撰寫，授權為 MIT，GitHub 上約有 5,300 顆星[^tectonic-github]。它最大的特色是「bundle」機制：編譯時若文件需要某個套件（例如 `\usepackage{amsmath}`），Tectonic 會自動從官方 bundle 下載所需檔案，不需要事先安裝完整 TeX Live[^tectonic-site]。官方 bundle 由 Dataverse Project 託管，且因為是 TeX Live 的版本化快照，可達到可重現的編譯結果[^tectonic-site]。

基本用法只有一行指令[^tectonic-site]：

```bash
tectonic paper.tex
```

這道指令會自動處理 TeX 編譯、BibTeX、必要的重跑與 PDF 產生；預設不保留中間檔，可用 `--keep-intermediates` 保留 `.aux`、`.log` 等檔案，用 `--print` 或 `--keep-logs` 查看日誌，用 `--synctex` 產生 SyncTeX 供編輯器與 PDF 對照，或用 `-o <file>` 指定輸出檔名[^tectonic-site]。

Tectonic 與傳統 TeX Live 的差異包括：安裝檔約 10 MB（對比 TeX Live 約 2 GB 以上）、套件自動下載（對比 `tlmgr install` 手動安裝）、單一指令完成所有流程、預設跳過中間檔、遇到錯誤不會停下等待輸入、透過固定 bundle 保證可重現性，且可作為 Rust 函式庫嵌入其他程式[^tectonic-site]。由於 Tectonic 建構於 XeTeX 之上，它天生支援 Unicode 輸入與 OpenType/TrueType 字型，並支援雙向文字[^tectonic-site]。

## 7. 編譯流程示意圖

下圖整理從 `.tex` 到 PDF 的主要路徑，以及手動與自動化流程的差異：

```mermaid
flowchart TD
    A[.tex 原始碼] --> B{選擇引擎}
    B -->|pdflatex| C[pdflatex]
    B -->|xelatex| D[xelatex]
    B -->|lualatex| E[lualatex]
    B -->|latex| F[latex 產生 .dvi]
    F --> G[dvipdfmx / dvips+ps2pdf]
    C --> H{需要交叉引用或書目?}
    D --> H
    E --> H
    G --> H
    H -->|只有交叉引用| I[再執行引擎一次]
    H -->|BibTeX| J[bibtex 讀 .aux/.bib 產生 .bbl，再跑兩次引擎]
    H -->|biblatex + biber| K[biber 產生 .bbl，再跑引擎]
    H -->|否| L[PDF]
    I --> L
    J --> L
    K --> L
    A --> M[latexmk 或 tectonic]
    M --> L
```

手動流程的關鍵是先了解文件是否需要交叉引用與參考文獻，再決定跑幾趟；自動化工具則會自行偵測並補足所需趟數[^wikibooks-bib][^latexmk-manual][^tectonic-site]。

## 8. 常見注意事項

- **圖檔格式**：`pdflatex` 可直接使用 PNG、JPG，但不原生支援 EPS；若文件含 EPS，通常需改用其他引擎或先轉檔[^wikibooks-basics]。
- **缺套件**：TeX Live 需以 `tlmgr install <套件名>` 安裝缺少的套件，例如 `tlmgr install geometry` 或 `tlmgr install collection-latexextra`[^texlive-quickinstall]；MiKTeX 可開啟自動安裝，例如執行 `initexmf --set-config-value [MPM]AutoInstall=1`[^miktex-install]；Tectonic 則在編譯時自動下載[^tectonic-site]。
- **錯誤中斷**：手動呼叫引擎時它可能停在錯誤處等待輸入；在自動化或批次環境可加上 `-interaction=nonstopmode`，或使用 latexmk 的 `-f` 選項[^latexmk-manual]。
- **中文與 Unicode**：若直接寫入中文或特殊字元，應選用 `xelatex`、`lualatex` 或 `tectonic`，並以 `fontspec` 設定支援的字型[^latex-get][^tectonic-site]。
- **清理產物**：編譯會產生 `.aux`、`.log`、`.out`、`.bbl` 等檔案；latexmk 的 `-c` 可清除可重新產生的檔案，`-C` 則連 PDF 一併清除[^latexmk-manual]。

## 參考文獻

[^wikibooks-basics]: Wikibooks. (n.d.). *LaTeX/Basics*. Retrieved 2026-12-18, from https://en.wikibooks.org/wiki/LaTeX/Basics

[^wikibooks-labels]: Wikibooks. (n.d.). *LaTeX/Labels and cross-referencing*. Retrieved 2026-12-18, from https://en.wikibooks.org/wiki/LaTeX/Labels_and_Cross-referencing

[^wikibooks-bib]: Wikibooks. (n.d.). *LaTeX/Bibliography management*. Retrieved 2026-12-18, from https://en.wikibooks.org/wiki/LaTeX/Bibliography_Management

[^wikibooks-export]: Wikibooks. (n.d.). *LaTeX/Export to other formats*. Retrieved 2026-12-18, from https://en.wikibooks.org/wiki/LaTeX/Export_To_Other_Formats

[^wikibooks-installation]: Wikibooks. (n.d.). *LaTeX/Installation*. Retrieved 2026-12-18, from https://en.wikibooks.org/wiki/LaTeX/Installation

[^latexmk-manual]: Collins, J. (2026-11-25). *Latexmk documentation (version 4.90)*. Retrieved 2026-12-18, from https://www.cantab.net/users/johncollins/latexmk/latexmk-490.txt

[^tectonic-site]: Tectonic Typesetting. (n.d.). *Tectonic typesetting system*. Retrieved 2026-12-18, from https://tectonic-typesetting.github.io/en-US/

[^tectonic-github]: Tectonic Typesetting. (n.d.). *tectonic-typesetting/tectonic: A modernized, complete, self-contained TeX/LaTeX engine*. GitHub. Retrieved 2026-12-18, from https://github.com/tectonic-typesetting/tectonic

[^latex-get]: LaTeX Project. (n.d.). *Get LaTeX*. Retrieved 2026-12-18, from https://www.latex-project.org/get/

[^texlive-quickinstall]: TeX Users Group. (n.d.). *TeX Live quick install*. Retrieved 2026-12-18, from https://www.tug.org/texlive/quickinstall.html

[^mactex]: TeX Users Group. (n.d.). *MacTeX*. Retrieved 2026-12-18, from https://www.tug.org/mactex/

[^miktex-install]: MiKTeX. (n.d.). *How to install MiKTeX*. Retrieved 2026-12-18, from https://miktex.org/howto/install-miktex
