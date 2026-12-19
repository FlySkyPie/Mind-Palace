# 自由開源軟體（FOSS）用於撰寫與產生 LaTeX 程式碼的工具調查

## 摘要

LaTeX 本身是自由軟體生態系，圍繞「撰寫原始碼（`.tex`）」、「以程式方式產生 LaTeX 原始碼」、「檢查與格式化」、「編譯」等環節，存在多種自由開源軟體（Free and Open Source Software, FOSS）工具。本報告整理目前常見且仍在維護的 FOSS 工具，依類別分為：(1) 編輯器與 IDE、(2) 程式化產生與格式轉換工具、(3) 編輯輔助的語言伺服器與 lint/格式工具、(4) 類型排版引擎與建置工具。所有星等數據均為 2026-12-19 從 GitHub 頁面讀取之近似值，僅供活躍度參考[^stars]。

## 工具分類總覽

```mermaid
flowchart LR
  A["撰寫 .tex 原始碼<br/>編輯器 / IDE"] --> E["編譯與建置<br/>TeX Live / Tectonic / latexmk"]
  B["程式化產生 LaTeX<br/>Pandoc / PyLaTeX / pylatexenc / MathLive"] --> A
  C["語言伺服器與檢查<br/>TexLab / chktex / latexindent"] --> A
  E --> D["輸出 PDF"]
  A --> D
```

## 一、編輯器與 IDE

### 專用 LaTeX 編輯器

- **TeXstudio**：跨平台（Windows、macOS、Linux）的專用 LaTeX 編輯器，以 Qt 撰寫，提供語法高亮、自動補全、內建 PDF 預覽與一鍵編譯。GitHub 上約 3,700 顆星，採用 GPL-3.0（維基百科條目記為 GPL-2.0，與 GitHub 標示 GPL-3.0 之授權資訊不一致，建議以官方 `COPYING` 檔案為準）。最近穩定版 4.9.10 於 2026-11-20 發布，顯示仍持續維護[^texstudio][^texstudio_release]。
- **Texmaker**：另一款跨平台 LaTeX 編輯器，GPL-2.0 授權，以簡潔直覺著稱；官方站點提供下載，但無官方 GitHub 儲存庫，故無官方星等數據[^wiki_editors]。
- **Kile**：KDE 生態系的 LaTeX 編輯器，GPL-2.0 授權，深度整合 KDE 桌面；GitHub 保管庫 `KDE/kile` 約 110 顆星[^kile][^wiki_editors]。
- **TeXworks**：輕量、簡潔的 LaTeX 編輯器，常作為 TeX Live 預設附帶的編輯器；GPL-2.0 或更新授權，GitHub 約 792 顆星[^texworks][^wiki_editors]。

### 通用編輯器中的 LaTeX 支援

- **LaTeX Workshop**：Visual Studio Code 的擴充，提供編譯、預覽、lint、語法支援等功能；MIT 授權，GitHub 約 12,500 顆星[^texworks_lw][^wiki_editors]。
- **AUCTeX**：GNU Emacs 的 LaTeX 編輯模式與套件，GPL 授權，官方託管於 GNU Savannah，歷史悠久[^wiki_editors]。
- **Vim/Neovim 的 vimtex**：Vim 與 Neovim 的現代 LaTeX 外掛，提供編譯、正向/反向搜尋與語法輔助（列入語言工具一節）[^vimtex]。

### 視覺化 / 所見即所得編輯器

- **LyX**：基於 LaTeX 的所見即所得文件處理器，使用者以視覺化介面編輯，底層產出 LaTeX 原始碼；GPL 授權[^wiki_editors]。
- **GNU TeXmacs**：GNU 專案的科學排版平台，GPL-3.0 授權；GitHub 鏡像約 660 顆星[^texmacs][^wiki_editors]。

### 協作平台（自架伺服器）

- **Overleaf Community Edition**：Overleaf 協作編輯平台的開源版本，可自架部署，AGPL-3.0 授權，GitHub 約 18,400 顆星，是規模最大的開源 LaTeX 協作平台專案[^overleaf][^wiki_editors]。

## 二、程式化產生 LaTeX 與格式轉換工具

此類工具適合以腳本、程式語言或標記格式自動產生 `.tex` 原始碼。

- **Pandoc**：通用文件轉換工具，可將 Markdown、HTML、DOCX 等轉為 LaTeX（或 Beamer），亦可反向讀取，並支援新興的 Typst 格式；GPL-2.0+ 授權，約 47,300 顆星，是最廣泛使用的一項[^pandoc]。
- **PyLaTeX**：Python 函式庫，以物件方式建立章節、數學式、表格、圖片等，輸出合法 `.tex` 檔，並可呼叫 `latexmk` 編譯；MIT 授權，約 2,400 顆星[^pylatex]。
- **plasTeX**：以 Python 實作的 LaTeX 解析器，將 LaTeX 文件轉成可操作的文件物件模型，便於轉換為 HTML 等其他輸出格式；MIT 授權，約 346 顆星[^plastex]。
- **pylatexenc**：Python 的 Unicode ↔ LaTeX 轉換與解析工具（`latexcodec` 的作者建議改用本套件）；MIT 授權，約 431 顆星[^pylatexenc]。
- **latexcodec**：較早期的 Python LaTeX/Unicode 編解碼器，MIT 授權，約 30 顆星，作者已建議改用 pylatexenc[^latexcodec]。
- **MathLive**：MIT 授權的網頁數學輸入元件（`<math-field>`），可匯出 LaTeX、MathML、ASCIIMath、Typst、MathJSON 等格式，適合建構線上公式編輯器；約 2,200 顆星[^mathlive]。
- **KaTeX** 與 **MathJax**：網頁數學渲染引擎（KaTeX 為 MIT、約 20,600 顆星；MathJax 為 Apache-2.0、約 11,000 顆星），本身渲染 LaTeX 數學式，常作為公式編輯器的渲染後端[^katex][^mathjax]。

## 三、語言伺服器、lint 與格式化工具

- **TexLab**：以 Rust 撰寫的 LaTeX Language Server Protocol 實作，GPL-3.0 授權，約 2,100 顆星。可搭配 VS Code、Neovim、Emacs 等任何支援 LSP 的編輯器，具自動相依解析、編譯（可用 TeX Live/MiKTeX 或 Tectonic）與正向搜尋支援[^texlab]。
- **latexindent**：Perl 撰寫的 LaTeX 程式碼自動縮排與格式化工具，GPL-3.0 授權，GitHub 約 1,064 顆星，最新版 4.0.3（2026-10-04），可透過獨立執行檔、Conda、Docker 散布，亦收錄於 TeX Live 與 MiKTeX[^latexindent]。
- **chktex**：C 撰寫的 LaTeX 靜態檢查工具（linter），GPL-2.0 或更新授權，可指出排版、語法與常見錯誤；最新版 1.7.10（2026-02-28），收錄於 TeX Live 與 MiKTeX[^chktex]。
- **vimtex**：Vim/Neovim 的現代 LaTeX 外掛，MIT 授權，GitHub 約 6,400 顆星；支援 latexmk、arara、tectonic、latexrun 等編譯後端，提供編譯、正向/反向搜尋與語法輔助[^vimtex]。

## 四、編譯建置引擎與建置工具

- **Tectonic**：以 Rust 實作、基於 XeTeX 與 TeX Live 的現代化 TeX/LaTeX 引擎，MIT 授權，約 5,300 顆星。特色是單一二進位檔、自動依需求下載巨集套件、可重現建置（bundle 版本可鎖定）、自動處理多次編譯與 BibTeX/Biber，非互動式適合 CI/CD；與 TeX Live（完整發行版）和 latexmk（外掛式編排工具）不同，Tectonic 本身即引擎兼編排器[^tectonic][^tectonic_book]。
- **latexmk**：Perl 撰寫的建置編排工具，GPL-2.0 授權，自動決定並執行所需次數的 TeX 編譯與 BibTeX/Biber 等步驟，需搭配既有的 TeX 發行版；最新版 4.90（2026-11-25），主要開發於作者個人站點（GitHub 僅有不活躍的鏡像），並收錄於 TeX Live 與 MiKTeX[^tectonic][^latexmk]。
- **arara**：Kotlin 撰寫的自動化建置工具，透過在 `.tex` 檔開頭撰寫註解式指令來自動執行編譯流程，BSD-3-Clause 授權，GitHub 約 419 顆星（主要開發於 GitLab）[^arara]。
- **TeX Live**：大型的 TeX/LaTeX 發行版，收錄數以千計的套件與字型，為多數工具背後的實際發行版[^tectonic_book]。
- **biber**：Perl 撰寫的參考文獻後端處理器，為 biblatex 套件的預設後端，Artistic-2.0 授權，GitHub 約 396 顆星[^biber]。
- **BusyTeX**：將 TeX Live 程式打包為單一靜態二進位檔（x86_64 Linux 與 WASM）的專案，MIT 授權，約 81 顆星；適合瀏覽器端 LaTeX 編譯等場景[^busytex]。

## 五、觀察與批判性反思

- **活躍度差異大**：編輯器類中，Overleaf CE（約 18,400 星）與 LaTeX Workshop（約 12,500 星）規模領先；傳統桌面編輯器中 TeXstudio 仍持續發布新版，Kile 則星等偏低（約 110 星）且主要服務 KDE 使用者，屬小眾但穩定維護[^overleaf][^texworks_lw][^texstudio_release][^kile]。
- **授權資訊一致性問題**：維基百科對 TeXstudio 授權記為 GPL-2.0，而 GitHub 頁面與 `COPYING` 顯示 GPL-3.0，顯示二手來源（百科條目）可能有過時或不一致資訊；本報告以官方儲存庫標示為主，但仍應以原始授權檔為最終依據[^wiki_editors][^texstudio]。
- **「產生 LaTeX 程式碼」的詮釋**：若「產生 LaTeX 程式碼」係指以程式自動化輸出 `.tex`，則以 Pandoc、PyLaTeX、pylatexenc、MathLive 最為直接；若廣義包含「撰寫與編譯 LaTeX 原始碼」，則編輯器（TeXstudio、LaTeX Workshop）與引擎（Tectonic、latexmk、TeX Live）亦屬核心工具鏈。本報告採較廣義的詮釋以涵蓋完整工作流程。
- **星等僅為活躍度代理指標**：GitHub 星等受專案知名度與行銷影響，不能直接代表程式碼品質或維護狀況；且部分專案（Texmaker、AUCTeX、LyX）無官方 GitHub 儲存庫而無法納入星等比較，這使單以星等排序會低估這些歷史悠久、成熟的工具[^wiki_editors]。
- **來源時效性**：引用的星等與版本號為 2026-12-19 擷取之快照，可能隨時間變動。

## 參考文獻

[^stars]: GitHub 儲存庫星等數據係於 2026-12-19 由各專案 GitHub 頁面讀取之近似值；星等僅為專案活躍度的粗略指標，不應單獨作為品質判斷依據。

[^texstudio]: texstudio-org. (2026, November 20). *texstudio-org/texstudio*. GitHub. Retrieved 2026-12-19, from https://github.com/texstudio-org/texstudio

[^texstudio_release]: texstudio-org. (2026, November 20). *Releases - texstudio-org/texstudio*. GitHub. Retrieved 2026-12-19, from https://github.com/texstudio-org/texstudio/releases

[^wiki_editors]: Wikipedia. (n.d.). *Comparison of TeX editors*. Retrieved 2026-12-19, from https://en.wikipedia.org/wiki/Comparison_of_TeX_editors

[^kile]: KDE. (n.d.). *KDE/kile*. GitHub. Retrieved 2026-12-19, from https://github.com/KDE/kile

[^texworks]: TeXworks. (n.d.). *TeXworks/texworks*. GitHub. Retrieved 2026-12-19, from https://github.com/TeXworks/texworks

[^texworks_lw]: James-Yu. (n.d.). *LaTeX-Workshop*. GitHub. Retrieved 2026-12-19, from https://github.com/James-Yu/LaTeX-Workshop

[^texmacs]: TeXmacs. (n.d.). *texmacs/texmacs*. GitHub. Retrieved 2026-12-19, from https://github.com/texmacs/texmacs

[^overleaf]: Overleaf. (n.d.). *overleaf/overleaf*. GitHub. Retrieved 2026-12-19, from https://github.com/overleaf/overleaf

[^pandoc]: jgm. (n.d.). *pandoc: Universal markup converter*. GitHub. Retrieved 2026-12-19, from https://github.com/jgm/pandoc

[^pylatex]: JelteF. (n.d.). *PyLaTeX: A Python library for creating LaTeX files*. GitHub. Retrieved 2026-12-19, from https://github.com/JelteF/PyLaTeX

[^plastex]: plasTeX. (n.d.). *plasTeX: LaTeX compiler in Python*. GitHub. Retrieved 2026-12-19, from https://github.com/plasTeX/plasTeX

[^pylatexenc]: phfaist. (n.d.). *pylatexenc: Simple LaTeX parser. Unifies some LaTeX parser tools.* GitHub. Retrieved 2026-12-19, from https://github.com/phfaist/pylatexenc

[^latexcodec]: mcmtroffaes. (n.d.). *latexcodec: Python codec for LaTeX*. GitHub. Retrieved 2026-12-19, from https://github.com/mcmtroffaes/latexcodec

[^mathlive]: arnog. (n.d.). *mathlive: A web component for math input*. GitHub. Retrieved 2026-12-19, from https://github.com/arnog/mathlive

[^katex]: KaTeX. (n.d.). *KaTeX: Fast math typesetting for the web*. GitHub. Retrieved 2026-12-19, from https://github.com/KaTeX/KaTeX

[^mathjax]: MathJax. (n.d.). *MathJax: Beautiful and accessible math rendering for the web*. GitHub. Retrieved 2026-12-19, from https://github.com/mathjax/MathJax

[^texlab]: latex-lsp. (n.d.). *texlab: An implementation of the Language Server Protocol for LaTeX*. GitHub. Retrieved 2026-12-19, from https://github.com/latex-lsp/texlab

[^latexindent]: Hughes, C. (2026, October 4). *latexindent.pl* (Version 4.0.3) [Computer software]. GitHub. Retrieved 2026-12-19, from https://github.com/cmhughes/latexindent.pl

[^chktex]: chktex developers. (2026, February 28). *ChkTeX* (Version 1.7.10) [Computer software]. CTAN. Retrieved 2026-12-19, from https://ctan.org/pkg/chktex

[^vimtex]: lervag. (n.d.). *vimtex: A modern Vim and neovim filetype plugin for LaTeX files*. GitHub. Retrieved 2026-12-19, from https://github.com/lervag/vimtex

[^tectonic]: tectonic-typesetting. (n.d.). *tectonic: A modernized, complete, self-contained TeX/LaTeX engine*. GitHub. Retrieved 2026-12-19, from https://github.com/tectonic-typesetting/tectonic

[^tectonic_book]: tectonic-typesetting. (n.d.). *The Tectonic Book*. Retrieved 2026-12-19, from https://tectonic-typesetting.github.io/book/latest/

[^latexmk]: latexmk developers. (2026, November 25). *latexmk* (Version 4.90) [Computer software]. CTAN. Retrieved 2026-12-19, from https://ctan.org/pkg/latexmk

[^arara]: islandoftex. (n.d.). *arara: The cool TeX automation tool*. GitHub. Retrieved 2026-12-19, from https://github.com/islandoftex/arara

[^biber]: plk. (n.d.). *biber: A backend processor for biblatex*. GitHub. Retrieved 2026-12-19, from https://github.com/plk/biber

[^busytex]: busytex. (n.d.). *busytex: TexLive programs bundled into a single static binary*. GitHub. Retrieved 2026-12-19, from https://github.com/busytex/busytex
