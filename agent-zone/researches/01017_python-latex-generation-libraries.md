# Python 用來建立 LaTeX 程式碼的套件調查

本文調查 Python 生態系中，用於「產生、建立、轉換或處理 LaTeX 程式碼」的套件，涵蓋整份文件生成、數學公式轉換、TikZ 圖形、表格、參考文獻與模板建置等用途[^scope]。調查日期為 2026-12-18，所有資訊皆來自公開網路來源，套件版本與活躍度可能隨時間變動。

## 結論摘要

若目標是從 Python 程式碼產生整份 LaTeX 文件，**PyLaTeX** 是最直接、最廣為使用的物件導向套件；它可建構章節、表格、數學式與圖表，並呼叫本機 LaTeX 編譯器輸出 PDF[^pylatex_gh][^pylatex_pypi]。若目標是把 Python 函式或計算過程轉成 LaTeX 數學式，**handcalcs** 與 **latexify-py** 是兩個熱門選擇，但需注意 latexify-py 的 GitHub 儲存庫已於 2026-04-18 被 Google 封存[^latexify_gh][^latexify_pypi][^handcalcs_pypi]。

若目標是解析既有 LaTeX 或進行 LaTeX 與 Unicode 互轉，**pylatexenc** 活躍且下載量極高，是較可靠的選擇[^pylatexenc_pypi][^pylatexenc_gh]；**latexcodec** 雖然仍可取得，但其作者明確建議改用 pylatexenc[^latexcodec_gh]。**TexSoup** 提供類似 BeautifulSoup 的 LaTeX 解析與搜尋介面[^texsoup_pypi][^texsoup_gh]；**plasTeX** 則是可處理 LaTeX 文件並輸出 HTML、XML 等格式的框架[^plastex_pypi][^plastex_gh]。

其餘用途還包括：**pybtex** 處理 BibTeX 參考文獻[^pybtex_site]；**matplot2tikz**（tikzplotlib 的活躍分支）將 matplotlib 圖表轉為 PGFPlots/TikZ 程式碼[^matplot2tikz_gh][^tikzplotlib_gh]；**latextable** 與 **pytextable** 生成 LaTeX 表格[^latextable_gh][^pytextable_gh]；**latexbuild** 以 Jinja2 模板建置 LaTeX 文件[^latexbuild_gh]。

## 套件全景表

下表整理本次調查找到的主要套件，依用途分類。星數與下載量為來源頁面於調查期間顯示的數值，僅供量級參考[^table_sources]。

| 套件 | PyPI 名稱 | 主要用途 | GitHub 星數（約） | 最新版本／時間 | 授權 | 活躍狀態 |
|---|---|---|---|---|---|---|
| PyLaTeX | `PyLaTeX` | 建構並編譯整份 LaTeX 文件 | 約 1.3k–2.4k | 1.4.2（2023-10） | MIT | 低度維護 |
| latexify-py | `latexify-py` | Python 函式轉 LaTeX 數學式 | 約 7.6k | 0.4.4（2024-12） | Apache 2.0 | 已封存（2026-04） |
| handcalcs | `handcalcs` | 將計算步驟渲染為 LaTeX／Markdown | 約 5.8k | 2.3.1（2026-12） | Apache 2.0 | 活躍 |
| pylatexenc | `pylatexenc` | LaTeX 與 Unicode 互轉、簡易解析 | 約 431 | 2.11（2026-07） | MIT | 活躍 |
| latexcodec | `latexcodec` | LaTeX 與 Unicode 編解碼 | 約 30 | 3.0.1（2025-06） | MIT | 維護中，作者建議改用 pylatexenc |
| TexSoup | `TexSoup` | 容錯式 LaTeX 解析與搜尋 | 約 329 | 0.3.3（2026-04） | BSD | 低度維護 |
| plasTeX | `plasTeX` | LaTeX 處理框架，輸出 HTML／XML | 約 346 | 3.1（2024-01） | MIT | 維護中 |
| latex | `latex` | LaTeX 建置包裝、Jinja2 模板 | 約 76 | 0.7.0（2017-11） | MIT | 未維護 |
| latexbuild | `latexbuild` | Jinja2 模板建置 LaTeX | 約 55 | 2022 年後無更新 | MIT | 低度維護 |
| pytexit | `pytexit` | Python 運算式轉 LaTeX 公式 | 約 121 | 2024 年左右 | 未明確標示 | 低度維護 |
| pybtex | `pybtex` | BibTeX 參考文獻處理 | 約 10（Codeberg） | 0.26.1（2024） | MIT | 維護中 |
| tikzplotlib | `tikzplotlib` | matplotlib 轉 PGFPlots／TikZ | 約 2.6k | 已停止維護 | MIT | 已封存 |
| matplot2tikz | `matplot2tikz` | tikzplotlib 的活躍分支 | 約 309 | 2024–2025 有提交 | MIT | 活躍 |
| pytikz | `pytikz` | Python 介面操作 TikZ 圖形 | 約 80 | 2023 | GPL-3.0 | 低度維護 |
| latextable | `latextable` | 產生 LaTeX 表格 | 約 52 | 2024 | MIT | 維護中 |
| pytextable | `pytextable` | 純 Python 資料轉 LaTeX 表格 | 約 1 | 2023 | GPL-3.0 | 低度維護 |

## 文件生成類

### PyLaTeX

PyLaTeX 是一個以 Python 建立 LaTeX 檔案與片段（snippets）的套件，提供物件導向的類別來組織章節、數學式、圖表與表格，並可呼叫本機 LaTeX 發行版進行編譯[^pylatex_pypi]。其 GitHub 儲存庫顯示約有數千顆星，PyPI 上最新版本為 1.4.2，發佈於 2023-10-19，授權為 MIT[^pylatex_pypi][^pylatex_gh]。官方範例以 `Document`、`Section` 與 `generate_pdf()` 等 API 展示文件建構流程[^pylatex_docs]。

典型用法如下：

```python
from pylatex import Document, Section

doc = Document()
with doc.create(Section('A section')):
    doc.append('Some text')
doc.generate_pdf('doc', clean_tex=False)
```

需注意兩點：第一，PyLaTeX 只負責產生與編譯 LaTeX，本身不是解析器，不能讀取既有 `.tex` 檔[^pylatex_compare]。第二，其 PyPI 版本已有一段時間未更新，且 PyPI 分類器列出的 Python 支援版本偏舊，但實際使用時仍可搭配較新的 Python 環境；採用前建議自行驗證相容性[^pylatex_pypi][^pylatex_compare]。

### latex 與 latexbuild

`latex`（作者 Marc Brinkmann）提供呼叫 LaTeX 與建置文件的 Python 包裝，支援 Jinja2 模板與臨時檔清理，但最後版本 0.7.0 停留在 2017-11，屬於未維護狀態[^latex_pkg][^mbr_latex_gh]。`latexbuild` 則是較新的輕量包裝，以 Jinja2 渲染 `.tex` 模板並可建置 PDF、HTML、DOCX，不過儲存庫在 2022 年後活動明顯減少[^latexbuild_gh]。若專案需要模板化文件生成且可接受低度維護，可評估這兩個套件；否則以 PyLaTeX 或以 Python 字串模板自建較為穩健。

## Python 程式碼轉 LaTeX 數學式

### handcalcs

handcalcs 將一般 Python 計算程式碼渲染為手寫風格數學計算：先顯示符號公式，再代入數值，最後顯示結果，常用於 Jupyter 筆電與工程計算文件[^handcalcs_pypi]。它支援 LaTeX、Markdown、HTML、ASCII、Excel 與 Word 等多種輸出格式[^handcalcs_gh][^handcalcs_compare]。其 GitHub 儲存庫約有 5.8k 星，PyPI 最新版本 2.3.1 於 2026-12-18 發佈，授權 Apache 2.0，且要求 Python 3.11 以上[^handcalcs_pypi][^handcalcs_gh]。使用時須注意 Jupyter 儲存格執行順序可能影響變數值，官方對此有明確警告[^handcalcs_compare]。

### latexify-py

latexify-py 由 Google 維護，使用 Python 的 `ast` 模組把函式原始碼轉成 LaTeX 數學表達式，例如把 `def f(x, y): return x**2 + y` 轉為對應公式[^latexify_pypi][^latexify_gh]。PyPI 最新版本為 0.4.4（2024-12-20），授權 Apache 2.0，約有 7.6k 星[^latexify_pypi][^latexify_gh]。然而其 GitHub 儲存庫已於 2026-04-18 被封存，之後不再有更新或修正[^latexify_gh]。對於只求穩定輸出、且不依賴新 Python 特性的情境仍可使用，但長期專案應留意封存風險[^latexify_compare]。

### pytexit 與 SymPy

pytexit 提供 `py2tex()` 與 `for2tex()` 等函式，可將 Python 數學運算式（例如含 `sqrt`、`pi` 的代數式）轉為 LaTeX 公式，GitHub 約 121 星，活動量偏低[^pytexit_gh]。此外，SymPy 內建的 `sympy.printing.latex` 可將符號運算式輸出為 LaTeX，適合處理較複雜的代數與微積分結果，且隨 SymPy 本身持續維護[^sympy_printing]。

## LaTeX 解析、轉換與處理

### pylatexenc

pylatexenc 提供 LaTeX 與 Unicode 雙向轉換：可把 LaTeX 解析成可讀文字，也可把 Unicode 字元轉為 LaTeX 跳脫序列；套件無執行期相依性[^pylatexenc_pypi]。PyPI 最新穩定版 2.11 於 2026-07-25 發佈，另有 3.0 beta 開發版本；PyPI 下載量長期處於數千萬至億級，是所有調查套件中下載量最高者之一[^pylatexenc_pypi]。其 GitHub 約 431 星，採 MIT 授權[^pylatexenc_gh]。它並非完整 LaTeX 文件生成器，解析器也不執行完整 TeX 巨集展開，但非常適合清理、索引與文字轉換[^pylatexenc_compare]。

### latexcodec

latexcodec 提供 Python codec，用於 Unicode 與 LaTeX 之間的編碼與解碼，適合短文字片段與 BibTeX 欄位而非整份文件[^latexcodec_pypi]。最新版本 3.0.1 於 2025-06-17 發佈，MIT 授權，GitHub 約 30 星[^latexcodec_pypi][^latexcodec_gh]。其 README 明確表示，作者建議改用 pylatexenc，並稱後者「遠為優越」[^latexcodec_gh]。因此新專案應優先考慮 pylatexenc。

### TexSoup

TexSoup 提供類似 BeautifulSoup 的 API，可解析 LaTeX（包含部分不合法輸入）並以 Python 慣用語法搜尋、迭代與修改節點，例如尋找所有 `item`、`section` 等環境與命令[^texsoup_pypi][^texsoup_gh]。最新版本 0.3.3 於 2026-04-05 發佈，授權 BSD，GitHub 約 329 星[^texsoup_pypi][^texsoup_gh]。它並非完整 LaTeX 編譯器，且不含 `.bib` 原生支援；若需要深入搜尋與修改 `.tex` 檔，TexSoup 是輕量選擇[^texsoup_gh][^texsoup_compare]。

### plasTeX

plasTeX 是以 Python 實作的 LaTeX 處理框架，可將 LaTeX 文件解析為類似 XML-DOM 的樹狀物件，再渲染成 HTML5、Text、DocBook、EPUB 等格式[^plastex_pypi][^plastex_gh]。最新版本 3.1 於 2024-01-30 發佈，MIT 授權，GitHub 約 346 星[^plastex_pypi][^plastex_gh]。相較於 TexSoup，plasTeX 功能更接近編譯器，但對複雜實際文件的解析成功度曾被批評較低；若目標僅是導覽既有文件，TexSoup 較輕量，若需轉換輸出格式則可評估 plasTeX[^plastex_compare]。

## 圖形、表格與參考文獻

### 圖形：tikzplotlib、matplot2tikz、pytikz

tikzplotlib 可將 matplotlib 圖表轉為 PGFPlots/TikZ 程式碼，讓圖形以原生方式嵌入 LaTeX；其 GitHub 約 2.6k 星，授權 MIT，但目前已停止維護並封存[^tikzplotlib_gh]。matplot2tikz 是其活躍分支，維持相近 API（`save()`、`get_tikz_code()`），可直接以 `import matplot2tikz as tikzplotlib` 替代，約 309 星、MIT 授權[^matplot2tikz_gh]。pytikz（allefeld 版本）則提供操作 TikZ 的 Python 介面，可建立、編譯、檢視與儲存 TikZ 圖形，約 80 星、GPL-3.0 授權，但活動量較低[^pytikz_gh]。另有 Py2Tikz 等小型專案可從資料結構生成 pgfplots 程式碼，但星數與維護度都很低，採用前宜審慎評估[^py2tikz_gh]。

### 表格：latextable、pytextable

latextable 擴充 Texttable，提供 `draw_latex()` 輸出 LaTeX 表格，支援標題、標籤、booktabs、跨欄標頭等，GitHub 約 52 星、MIT 授權，2024 年仍有版本發佈[^latextable_gh][^latextable_pypi]。pytextable 可從純 Python 資料產生 booktabs 風格表格，提供 `write()` 與 `tostring()`，但約 1 星且更新較少[^pytextable_gh]。另有 latexutils、mylatextable 等低星專案，功能重疊且維護資訊有限，不建議作為長期核心相依[^table_sources]。

### 參考文獻：pybtex

pybtex 是 Python 實作的 BibTeX 相容參考文獻處理器，可讀取 `.bib` 檔並輸出 LaTeX、HTML、Markdown 或純文字格式，支援 `.bst` 樣式與自訂 Python 樣式，定位為 `bibtex` 指令的替代品[^pybtex_site]。專案主要儲存庫位於 Codeberg，最新版本約為 0.26.1（2024 年），MIT 授權[^pybtex_gh]。若需要在 Python 流程中處理 LaTeX 參考文獻與書目樣式，pybtex 是成熟選擇。

## 如何選擇

- **要產生整份 LaTeX 文件並編譯**：PyLaTeX 最直接；模板化需求可考慮 latexbuild 或 `latex`，但兩者維護較弱[^pylatex_compare][^latexbuild_gh][^mbr_latex_gh]。
- **要把 Python 計算或函式轉成 LaTeX 數學式**：互動式計算文件用 handcalcs；函式原始碼轉公式用 latexify-py（注意已封存）；符號運算式用 SymPy 的 `latex` 印表機[^handcalcs_pypi][^latexify_gh][^sympy_printing]。
- **要解析或操作既有 LaTeX**：文字互轉與清理用 pylatexenc；搜尋與修改 `.tex` 用 TexSoup；轉成 HTML／XML 等多格式用 plasTeX[^pylatexenc_pypi][^texsoup_pypi][^plastex_pypi]。
- **要從 matplotlib 匯出 TikZ**：使用活躍的 matplot2tikz 取代已封存的 tikzplotlib[^matplot2tikz_gh][^tikzplotlib_gh]。
- **要產生表格或書目**：表格可評估 latextable；書目處理使用 pybtex[^latextable_gh][^pybtex_site]。

## 來源批判與限制

本報告的版本、星數與下載量數據來自 GitHub、PyPI 與各專案文件頁面，這些數值會隨時間變動，且不同抓取頁面顯示的星數可能因快取而有落差，表中數值僅代表調查當下的量級[^table_sources]。部分套件（如 latexify-py）的封存狀態與最新版本日期，均以 GitHub 與 PyPI 頁面資訊為準；若來源頁面日後更新，結論可能需要重新檢視[^latexify_gh][^latexify_pypi]。此外，PyPI 下載量可能受到 CI 與自動化安裝影響，不能單獨視為實際使用者規模的證明[^pylatexenc_pypi][^latexcodec_pypi]。對於星數極低的專案，本文僅在用途獨特時納入並標示維護資訊有限，採用前應自行檢查原始碼與授權條款[^pytextable_gh][^py2tikz_gh]。

```mermaid
flowchart LR
    A[需求] --> B{要產生整份 LaTeX 文件?}
    B -- 是 --> P[PyLaTeX / latexbuild]
    B -- 否 --> C{要轉換 Python 程式碼或公式?}
    C -- 是 --> H[handcalcs / latexify-py / SymPy / pytexit]
    C -- 否 --> D{要解析或操作既有 LaTeX?}
    D -- 是 --> E[pylatexenc / TexSoup / plasTeX]
    D -- 否 --> F{其他: 圖形、表格、書目}
    F --> G[matplot2tikz / latextable / pybtex]
```

[^scope]: PyPI Search. (n.d.). LaTeX packages. Retrieved 2026-12-18, from https://pypi.org/search/?q=latex

[^pylatex_gh]: Jelte Fennema. (n.d.). PyLaTeX. GitHub. Retrieved 2026-12-18, from https://github.com/JelteF/PyLaTeX

[^pylatex_pypi]: Jelte Fennema. (n.d.). PyLaTeX 1.4.2. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/PyLaTeX/

[^pylatex_docs]: Jelte Fennema. (n.d.). PyLaTeX examples. Retrieved 2026-12-18, from https://jeltef.github.io/PyLaTeX/current/examples.html

[^pylatex_compare]: PyLaTeX documentation. (n.d.). PyLaTeX overview. Retrieved 2026-12-18, from https://github.com/JelteF/PyLaTeX

[^latexify_gh]: Google. (n.d.). latexify_py. GitHub. Retrieved 2026-12-18, from https://github.com/google/latexify_py

[^latexify_pypi]: Yusuke Oda, Google. (n.d.). latexify-py 0.4.4. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/latexify-py/

[^latexify_compare]: Google. (n.d.). latexify_py README. GitHub. Retrieved 2026-12-18, from https://github.com/google/latexify_py

[^handcalcs_pypi]: Connor Ferster. (n.d.). handcalcs 2.3.1. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/handcalcs/

[^handcalcs_gh]: Connor Ferster. (n.d.). handcalcs. GitHub. Retrieved 2026-12-18, from https://github.com/connorferster/handcalcs

[^handcalcs_compare]: Connor Ferster. (n.d.). handcalcs documentation. GitHub. Retrieved 2026-12-18, from https://github.com/connorferster/handcalcs

[^pylatexenc_pypi]: Philippe Faist. (n.d.). pylatexenc 2.11. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/pylatexenc/

[^pylatexenc_gh]: Philippe Faist. (n.d.). pylatexenc. GitHub. Retrieved 2026-12-18, from https://github.com/phfaist/pylatexenc

[^pylatexenc_compare]: Philippe Faist. (n.d.). pylatexenc documentation. Retrieved 2026-12-18, from https://pylatexenc.readthedocs.io/en/latest/

[^latexcodec_pypi]: Matthias C. M. Troffaes. (n.d.). latexcodec 3.0.1. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/latexcodec/

[^latexcodec_gh]: Matthias C. M. Troffaes. (n.d.). latexcodec. GitHub. Retrieved 2026-12-18, from https://github.com/mcmtroffaes/latexcodec

[^texsoup_pypi]: Alvin Wan. (n.d.). TexSoup 0.3.3. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/TexSoup/

[^texsoup_gh]: Alvin Wan. (n.d.). TexSoup. GitHub. Retrieved 2026-12-18, from https://github.com/alvinwan/TexSoup

[^texsoup_compare]: Alvin Wan. (n.d.). TexSoup documentation. Retrieved 2026-12-18, from https://texsoup.alvinwan.com/

[^plastex_pypi]: Kevin D. Smith. (n.d.). plasTeX 3.1. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/plasTeX/

[^plastex_gh]: plasTeX contributors. (n.d.). plasTeX. GitHub. Retrieved 2026-12-18, from https://github.com/plastex/plastex

[^plastex_compare]: plasTeX contributors. (n.d.). plasTeX documentation. Retrieved 2026-12-18, from http://plastex.github.io/plastex/

[^latex_pkg]: Marc Brinkmann. (n.d.). latex 0.7.0. PyPI. Retrieved 2026-12-18, from https://pypi.org/pypi/latex/json

[^mbr_latex_gh]: Marc Brinkmann. (n.d.). latex. GitHub. Retrieved 2026-12-18, from https://github.com/mbr/latex

[^latexbuild_gh]: Samuel Pappas. (n.d.). latexbuild. GitHub. Retrieved 2026-12-18, from https://github.com/pappasam/latexbuild

[^pytexit_gh]: Erwan Pannier. (n.d.). pytexit. GitHub. Retrieved 2026-12-18, from https://github.com/erwanp/pytexit

[^sympy_printing]: SymPy Development Team. (n.d.). Printing — SymPy documentation. Retrieved 2026-12-18, from https://docs.sympy.org/latest/modules/printing.html

[^pybtex_site]: pybtex contributors. (n.d.). pybtex. Retrieved 2026-12-18, from https://pybtex.org/

[^pybtex_gh]: pybtex contributors. (n.d.). pybtex repository. Codeberg. Retrieved 2026-12-18, from https://codeberg.org/pybtex/pybtex

[^tikzplotlib_gh]: Nico Schlömer. (n.d.). tikzplotlib. GitHub. Retrieved 2026-12-18, from https://github.com/nschloe/tikzplotlib

[^matplot2tikz_gh]: Erwin de Gelder. (n.d.). matplot2tikz. GitHub. Retrieved 2026-12-18, from https://github.com/ErwindeGelder/matplot2tikz

[^pytikz_gh]: Carsten Allefeld. (n.d.). pytikz. GitHub. Retrieved 2026-12-18, from https://github.com/allefeld/pytikz

[^py2tikz_gh]: Patrik Dennis. (n.d.). Py2Tikz. GitHub. Retrieved 2026-12-18, from https://github.com/patrikdennis/Py2Tikz

[^latextable_gh]: James Early. (n.d.). latextable. GitHub. Retrieved 2026-12-18, from https://github.com/JAEarly/latextable

[^latextable_pypi]: James Early. (n.d.). latextable. PyPI. Retrieved 2026-12-18, from https://pypi.org/project/latextable/

[^pytextable_gh]: Karl Ch. (n.d.). pytextable. GitHub. Retrieved 2026-12-18, from https://github.com/karlch/pytextable

[^table_sources]: PyPI. (n.d.). Package metadata for PyLaTeX, latexcodec, plasTeX, TexSoup, latexify-py, handcalcs, pylatexenc, latex. Retrieved 2026-12-18, from https://pypi.org/
