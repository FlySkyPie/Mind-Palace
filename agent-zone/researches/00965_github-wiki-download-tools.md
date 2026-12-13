# 下載 GitHub Wiki 頁面的開源（FOSS）工具與方案調查

## 摘要

本報告調查「有哪些自由／開放原始碼（Free and Open Source Software, FOSS）工具或方案，可以用來下載 GitHub 專案的 Wiki 頁面」。核心結論是：**GitHub 的 Wiki 本質上是一個獨立的 Git 版本庫**，只要把網址加上 `.wiki.git` 後綴，用標準的 `git clone` 即可取得全部原始 Markdown 檔，這是所有方案中最簡單也最可靠的基礎做法[^ghwiki-suffix]。除此之外，社群存在多個專門的 FOSS 工具，大致可分成三類：（一）備份類工具（將 Wiki 與 issues、releases 一併備份）、（二）轉換類工具（把 Wiki 轉成 HTML/PDF 文件）、（三）檢視／編輯類工具（在本機瀏覽與編輯已下載的 Wiki）。本報告逐一整理其語言、授權條款、開發活躍度與 GitHub 星號數，並附上必要時可搭配使用的通用文件轉換工具 Pandoc。

---

## 1. 背景：GitHub Wiki 的技術本質

在挑選工具之前，必須先理解 GitHub Wiki 的儲存方式，因為這決定了哪些方法可行、哪些不可行。

GitHub 每個專案的 Wiki 內容**並非**存放在專案主版本庫內，而是存放在另一個獨立的 Git 版本庫，其存取網址為 `https://github.com/<擁有者>/<專案>.wiki.git`[^ghwiki-suffix]。也就是說，Wiki 的每一頁都是該獨立版本庫中的一個 Markdown 檔案，具備完整的 Git 版控歷史（誰在何時改了哪一頁）。

換句話說，只要能操作 Git，就能完整取得 Wiki；反之，任何「只透過 API」的做法都會遇到障礙，原因見下一節。

```mermaid
graph LR
    A["GitHub 專案<br/>owner/repo"] --> B["主版本庫<br/>github.com/owner/repo.git"]
    A --> C["Wiki 版本庫（獨立）<br/>github.com/owner/repo.wiki.git"]
    B --> D["程式碼、issues、releases"]
    C --> E["Wiki 頁面<br/>每頁一個 .md 檔"]
    C -. 無法透過主版本庫 API 存取 .-> B
```

Diagram 說明：Wiki 是與主版本庫平行的獨立 Git 版本庫，因此無法透過主版本庫的 API 存取。

---

## 2. 方法一：原生 `git clone`（最基礎、最可靠）

這是最簡單、無需任何第三方工具的方法，只要系統裝有 Git 即可[^ghwiki-suffix][^so-clone]：

```bash
git clone https://github.com/<擁有者>/<專案>.wiki.git
```

取得後，目錄內即為所有 Wiki 頁面的原始 Markdown 檔，可離線閱讀、以一般 Git 指令更新（`git pull`），或再丟給文件轉換工具處理。此方法沒有授權與語言問題，因為它只依賴 Git 本身。

若使用 SSH 認證（例如需要存取私有專案的 Wiki）：

```bash
git clone git@github.com:<擁有者>/<專案>.wiki.git
```

---

## 3. 方法二：透過 GitHub API 的限制

許多人會直覺地想用 GitHub 的官方 API 下載 Wiki，但這條路是走不通的，值得明確記錄以免誤導：

- **REST API（v3）沒有 Wiki 端點。** 在完整的 REST API 文件中，與 Wiki 相關的欄位僅有 Repository 物件上的布林值 `has_wiki`（代表該專案是否啟用 Wiki 功能），沒有任何 `GET /repos/{owner}/{repo}/wiki` 之類的端點可列出或下載 Wiki 內容[^rest-repos]。
- **Contents API 無法觸及 Wiki。** `GET /repos/{owner}/{repo}/contents/{path}` 只在主版本庫的檔案樹中運作，而 Wiki 是獨立的 Git 版本庫，並非主版本庫的分支或子目錄，因此無論怎麼調整 `ref` 參數都取不到 Wiki[^rest-contents]。
- **GraphQL API 同樣沒有 Wiki 內容存取能力。** 在 GraphQL 的 Repository 物件中，唯一與 Wiki 相關的欄位是 `hasWikiEnabled`（布林值），schema 中不存在 `WikiPage` 之類的型別[^graphql-repos]。

結論：**唯一能程式化取得 Wiki 內容的途徑，就是對 `.wiki.git` 版本庫進行 Git 操作**[^rest-repos]。這也解釋了為何下列所有 FOSS 工具，其底層幾乎都是包裝 `git clone`。

---

## 4. FOSS 工具整理

以下依用途分為三類。星號數為 GitHub 上的 `stargazers_count`，反映社群關注度；「最後更新」取自各專案版本庫的 `pushed_at`，可作為維護活躍度的參考。

### 4.1 備份類工具（將 Wiki 連同其他資料一併備份）

**python-github-backup（josegonzalez/python-github-backup）**：以 Python 撰寫、MIT 授權，擁有約 1,613 顆星，是目前最主流、維護最活躍的 GitHub 備份工具之一（最後更新於 2026-12-10）[^pygh-backup]。其 README 說明可「以最合適的格式備份整個 GitHub 組織、專案或使用者帳號，包含 starred repos、issues、discussions 與 wikis（Wiki 以 clone 方式處理，issues 與 discussions 則存為 JSON）」[^pygh-backup]。安裝與使用：

```bash
pip install github-backup
github-backup <使用者> --token <TOKEN> -o /備份路徑 --wikis
```

其中 `--wikis` 旗標即會複製所有 Wiki 版本庫[^pygh-backup]。

**hbt/github-backup**：以 Ruby 撰寫、MIT 授權的命令列工具，約 27 顆星，提供 `-w, --wiki` 選項以複製專案 Wiki[^hbt-backup]。需注意其最後更新停留在 2017-01-13，已屬停滯專案，新專案不建議優先採用[^hbt-backup]。

**farmore（miztizm/farmore）**：以 Python 撰寫、MIT 授權，約 11 顆星，但維護活躍（最後更新 2026-10-19）[^farmore]。定位為「一站式 Python CLI」，能以單一指令複製專案並匯出 issues、下載 releases、備份 Wiki 等[^farmore]。屬於較新的專案，可作為 python-github-backup 的替代選項觀察。

**git-backupper（druidfi/git-backupper）**：以 Bash 撰寫、MIT 授權，約 14 顆星，透過 GitHub CLI（`gh`）遍歷組織成員並複製專案；README 明確記載「若存在則一併複製專案 Wiki」[^git-backupper]。適合以 shell 或 GitHub Actions 進行定期備份的情境。

**rodw 的 `backup-github.sh`（Gist）**：這是一段廣受引用的 Bash 指令稿（Gist 約 353 顆星、148 次 fork），以遞迴方式列出專案並逐一 `git clone`，同時複製 Wiki，核心片段為 `git clone --quiet --mirror git@github.com:${ORG}/${REPO}.wiki.git`[^rodw-gist]。其 fork 版本 **jimklimov/github-scripts**（約 12 顆星、MIT 授權）加入了 systemd timer 等強化[^jimklimov]。

**github-backup-rust（tomtom215/github-backup-rust）**：以 Rust 撰寫、MIT 授權，屬較新的專案，將 Wiki 列為其備份類別之一，並提供預編譯二進位檔[^ghbackup-rust]。

### 4.2 轉換類工具（把已下載的 Wiki 轉成 HTML／PDF 文件）

這類工具通常**先複製 `.wiki.git`，再將 Markdown 轉換**為可攜文件，適合製作離線說明書或電子書。

**limedocs-wiki-converter（limedocs/limedocs-wiki-converter）**：以 JavaScript 撰寫、MIT 授權，約 46 顆星，主打「從 GitHub Wiki 或任何 Markdown 形式的 Wiki 產生 HTML 與 PDF 文件」[^limedocs]。最後更新為 2020-10-01，屬成熟但維護放緩的專案。

**github-wikito-converter（yakivmospan/github-wikito-converter）**：npm 套件，功能與上者類似（產生 HTML 與 PDF），約 308 顆星，是此類工具中社群關注度最高者；其授權顯示為 `NOASSERTION`（未以標準 SPDX 標示），採用前建議先檢視版本庫內的授權檔[^wikito]。最後更新為 2021-12-08。

**wikidoc（jobisoft/wikidoc）**：以 Python 撰寫、GPL-3.0 授權，約 113 顆星，專門「從 GitHub Wiki 文件產生 PDF 檔」[^wikidoc]。最後更新為 2022-04-19。

**wikitopdf（ousmanedev/wikitopdf）**：以 Shell 撰寫、未標示授權，約 14 顆星，功能為「將專案 Wiki 匯出成 PDF 電子書」[^wikitopdf]。因未明確標示授權，採用前需留意授權合規問題。

**gh-exporter（amad-person/gh-exporter）**：以 JavaScript 撰寫、MIT 授權，約 1 顆星（極新），可「將 GitHub 的 issues、discussions 與 Wiki 頁面匯出為 Markdown 與 PDF」[^gh-exporter]。屬早期專案，成熟度尚待觀察。

### 4.3 檢視／編輯類工具（在本機瀏覽與編輯已下載的 Wiki）

**Gollum（gollum/gollum）**：以 Ruby 撰寫、MIT 授權，約 14,364 顆星，是 GitHub Wiki 所採用之 Wiki 引擎的開源實作，也是本清單中星號數最高的專案（最後更新 2025-11-24）[^gollum]。典型用法是先複製 Wiki 版本庫，再以本機網頁介面瀏覽／編輯：

```bash
git clone https://github.com/<擁有者>/<專案>.wiki.git
cd <專案>.wiki
gem install gollum
gollum .
# 開啟 http://localhost:4567
```

其核心程式庫 **gollum-lib（gollum/gollum-lib）**（約 181 顆星、MIT 授權、最後更新 2026-04-20）提供可程式化呼叫的 API，適合自行開發工具時使用[^gollum-lib]。

### 4.4 關於 WikiTeam 的補充說明（不支援 GitHub Wiki）

搜尋過程中常會遇到 **WikiTeam/wikiteam**（約 888 顆星、GPL-3.0）與其 Python 3 分支 **saveweb/wikiteam3**（約 143 顆星、GPL-3.0，PyPI 套件名 `wikiteam3`，仍活躍維護）[^wikiteam][^wikiteam3]。必須特別澄清：**這兩者僅支援 MediaWiki 系列 Wiki（含 DokuWiki、PukiWiki 封存請求），並不支援 GitHub 的 Gollum 式 Wiki**，因為它們依賴 MediaWiki 的 `api.php`／`index.php` 端點，而 GitHub Wiki 是 Markdown 形式的 Git 版本庫[^wikiteam][^wikiteam3]。若研究主題是「下載 GitHub Wiki」，WikiTeam 並非可用工具，此點勿混淆。

---

## 5. 工具比較總表

| 工具 / 方案 | 語言 | 授權 | 星號數 | 主要用途 | 最後更新 |
|---|---|---|---|---|---|
| 原生 `git clone *.wiki.git` | 無（Git） | 無 | 不適用 | 下載原始 Markdown | 不適用 |
| python-github-backup | Python | MIT | ~1,613 | 備份（含 `--wikis`） | 2026-12-10 |
| Gollum | Ruby | MIT | ~14,364 | 本機瀏覽／編輯 | 2025-11-24 |
| gollum-lib | Ruby | MIT | ~181 | 程式化 Wiki API | 2026-04-20 |
| github-wikito-converter | JS（npm） | 未標準標示 | ~308 | 轉 HTML／PDF | 2021-12-08 |
| wikidoc | Python | GPL-3.0 | ~113 | 轉 PDF | 2022-04-19 |
| limedocs-wiki-converter | JavaScript | MIT | ~46 | 轉 HTML／PDF | 2020-10-01 |
| hbt/github-backup | Ruby | MIT | ~27 | 備份（`-w`） | 2017-01-13 |
| git-backupper | Bash | MIT | ~14 | 備份（`gh` CLI） | 需查最新 |
| wikitopdf | Shell | 未標示 | ~14 | 轉 PDF | 2021-05-19 |
| farmore | Python | MIT | ~11 | 備份（一站式） | 2026-10-19 |
| rodw `backup-github.sh` | Bash | 未標示 | ~353（Gist） | 備份（含 Wiki） | 需查最新 |
| github-backup-rust | Rust | MIT | 新專案 | 備份 | 需查最新 |
| gh-exporter | JavaScript | MIT | ~1 | 匯出 MD／PDF | 2026-01-05 |
| WikiTeam（**不支援 GitHub**） | Python | GPL-3.0 | ~888 | MediaWiki 專用 | 2026-01-10 |

（星號數為調查當下取自 GitHub API 的 `stargazers_count`，會隨時間變動。）

---

## 6. 後處理：以 Pandoc 轉換文件

若只是想將下載回來的 Markdown 併成單一 HTML 或 PDF，**Pandoc** 是最通用的 FOSS 選擇：它以 **GPL v2 或更新版本**釋出，且完整支援 GitHub Flavored Markdown（格式代號 `gfm`，取代已棄用的 `markdown_github`）[^pandoc][^pandoc-manual]。合併多個 Wiki 頁面為單一文件：

```bash
# 合併多個 .md 為單一 HTML
pandoc *.md -f gfm -s --toc -o wiki.html

# 合併為單一 PDF（預設需 LaTeX 引擎；亦可用 weasyprint 等）
pandoc *.md -f gfm -s --toc -o wiki.pdf
pandoc *.md -f gfm -o wiki.pdf --pdf-engine=weasyprint
```

Pandoc 本身**不下載** Wiki，它負責「下載之後」的格式轉換，常與前述 `git clone` 搭配成完整工作流程[^pandoc-manual]。

```mermaid
flowchart LR
    A["git clone<br/>repo.wiki.git"] --> B["本機 Markdown 檔"]
    B --> C{"需要何種輸出？"}
    C -->|"原始檔案"| D["直接閱讀"]
    C -->|"網頁"| E["Pandoc / wiki-converter<br/>→ HTML"]
    C -->|"電子書"| F["wikidoc / wikitopdf<br/>→ PDF"]
    C -->|"本機瀏覽編輯"| G["Gollum"]
```

Diagram 說明：以 `git clone` 為共同起點，再依需求選擇不同的 FOSS 後處理工具。

---

## 7. 來源批判性反思

- **官方文件的權威性最高。** 「API 沒有 Wiki 端點」這一關鍵結論，是以 GitHub 官方 REST 與 GraphQL 文件為依據，並交叉比對多個端點分類後確認，可信度高[^rest-repos][^rest-contents][^graphql-repos]。
- **社群問答的價值與限制。** 「`git clone` 加 `.wiki.git`」的做法廣見於 Stack Overflow 與技術部落格，屬實務驗證過的經驗做法；但社群貼文可能過時，故本報告同時以 GitHub 官方文件印證其可行性[^ghwiki-suffix][^so-clone]。
- **星號數不等於適配性。** 星號數（如 Gollum 的約 1.4 萬）反映的是「Wiki 引擎」的整體人氣，而非「下載工具」的人氣；Gollum 主要用於檢視／編輯，若要單純下載，`git clone` 一行指令其實更直接。讀者應依自身需求（單純下載 vs. 備份 vs. 轉檔）選工具，而非只看排名。
- **維護活躍度是關鍵風險。** 本清單中多款轉換類工具（limedocs 2020、wikitopdf 2021、wikidoc 2022）已久未更新；GitHub 的 Wiki 格式若有變動，這些工具可能失準。相對地，python-github-backup、farmore、gollum-lib 等仍在更新，風險較低。
- **授權合規不可忽略。** 部分工具（如 wikitopdf、rodw 的 Gist、github-wikito-converter）未以標準 SPDX 標示授權，或授權狀態含糊。若要用於商業或再散布情境，應先查證其版本庫中的授權檔，避免法律風險。
- **避免工具誤用。** WikiTeam 系列雖是知名的 Wiki 封存工具，卻**不支援 GitHub Wiki**，這是最常見的誤解來源之一，本報告已明確區分[^wikiteam][^wikiteam3]。

---

## 8. 結論與建議

1. **只想拿到內容**：直接用 `git clone https://github.com/<擁有者>/<專案>.wiki.git`，零依賴、最可靠[^ghwiki-suffix]。
2. **要定期備份多個專案**：選用 **python-github-backup**（活躍、MIT、`--wikis`）或觀察 **farmore**；預算允許亦可用 Rust 版 `github-backup-rust`[^pygh-backup][^farmore][^ghbackup-rust]。
3. **要做成可攜文件**：以 `git clone` 取得 Markdown 後，用 **Pandoc**（GPL、支援 `gfm`）自行轉檔，可避免依賴久未更新的專用轉換工具[^pandoc][^pandoc-manual]。
4. **要在本機瀏覽／編輯**：使用 **Gollum**（MIT）[^gollum]。

---

## 參考文獻

[^ghwiki-suffix]: GitHub. (n.d.). *Cloning a repository* [Documentation]. Retrieved 2026-12-11, from https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository

[^so-clone]: Stack Overflow. (n.d.). *How do I clone a GitHub wiki?* Retrieved 2026-12-11, from https://stackoverflow.com/questions/15080848/how-do-i-clone-a-github-wiki

[^rest-repos]: GitHub. (n.d.). *REST API endpoints for repositories*. Retrieved 2026-12-11, from https://docs.github.com/en/rest/repos/repos

[^rest-contents]: GitHub. (n.d.). *REST API endpoints for repository contents*. Retrieved 2026-12-11, from https://docs.github.com/en/rest/repos/contents

[^graphql-repos]: GitHub. (n.d.). *GraphQL API reference — Repository object*. Retrieved 2026-12-11, from https://docs.github.com/en/graphql/reference/repos

[^pygh-backup]: Gonzalez, J. (n.d.). *python-github-backup* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/josegonzalez/python-github-backup

[^gollum]: Gollum. (n.d.). *gollum: A simple, Git-powered wiki with a local frontend and support for many kinds of markup and content* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gollum/gollum

[^gollum-lib]: Gollum. (n.d.). *gollum-lib: A simple, Git-powered wiki with a sweet API* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gollum/gollum-lib

[^wikito]: Mospan, Y. (n.d.). *github-wikito-converter: Generate HTML & PDF documentation from Github wiki or any other markdown-based wiki* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/yakivmospan/github-wikito-converter

[^wikidoc]: Jobisoft. (n.d.). *wikidoc: Create PDF file from github wiki documentation* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/jobisoft/wikidoc

[^limedocs]: Limedocs. (n.d.). *limedocs-wiki-converter: Generate HTML & PDF documentation from your Github wiki or any other markdown-based wiki* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/limedocs/limedocs-wiki-converter

[^wikitopdf]: Ousmane, D. (n.d.). *wikitopdf: Export a repo's wiki as a PDF ebook* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/ousmanedev/wikitopdf

[^hbt-backup]: Hbt. (n.d.). *github-backup: Command-line tool to backup data from github* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/hbt/github-backup

[^git-backupper]: Druidfi. (n.d.). *git-backupper* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/druidfi/git-backupper

[^farmore]: Miztizm. (n.d.). *farmore: A comprehensive Python CLI tool for backing up GitHub repositories and their associated data* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/miztizm/farmore

[^rodw-gist]: Rodw. (n.d.). *backup-github.sh* [Gist]. GitHub. Retrieved 2026-12-11, from https://gist.github.com/rodw/3073987

[^jimklimov]: Jimklimov. (n.d.). *github-scripts* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/jimklimov/github-scripts

[^ghbackup-rust]: Tomtom215. (n.d.). *github-backup-rust* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/tomtom215/github-backup-rust

[^gh-exporter]: Amad-person. (n.d.). *gh-exporter: Export GitHub issues, discussions, and wiki pages to Markdown and PDF formats* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/amad-person/gh-exporter

[^wikiteam]: WikiTeam. (n.d.). *wikiteam: Tools for downloading and preserving wikis* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/WikiTeam/wikiteam

[^wikiteam3]: Save The Web Project. (n.d.). *wikiteam3* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/saveweb/wikiteam3

[^pandoc]: Pandoc. (n.d.). *Pandoc — a universal document converter*. Retrieved 2026-12-11, from https://pandoc.org/

[^pandoc-manual]: Pandoc. (n.d.). *Pandoc User's Guide*. Retrieved 2026-12-11, from https://pandoc.org/MANUAL.html
