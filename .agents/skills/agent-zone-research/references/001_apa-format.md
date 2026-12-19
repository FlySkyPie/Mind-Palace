# 改良版 APA 第 7 版引用格式指南（ISO 8601 日期規範）

本指南為 `agent-zone-research` 技能在撰寫研究報告時使用的文獻引用參考標準，依據 **APA 第 7 版（APA 7th Edition）** 公開格式規範編製，並針對自動化研究報告的可讀性與時效查證需求，統一採用 **ISO 8601 日期格式**。

---

## 核心修訂與通則

開始引用任何文獻前，請一律遵守以下六項基本原則：

1. **統一採用 ISO 8601 日期格式**
   - 將美式英文日期（如 `March 7, 2025`）改為 ISO 8601 數值格式：`YYYY-MM-DD`（完整年月日）、`YYYY-MM`（僅有年月）或 `YYYY`（僅有年份）。
   - 若來源未標示出版或更新日期，英文文獻使用 `(n.d.)`，中文文獻使用 `（無日期）`。

2. **擷取日期（Retrieval Date）適用規則（依標準 APA 第 7 版）**
   - **穩定或已存檔的來源，不加擷取日期**：舉凡具 DOI 的期刊論文、預印本、正式出版書籍與報告、標有明確出版日期的新聞與部落格文章、具特定版本號的軟體與資料集，以及包含永久連結（Permalink）的頁面，**一律省略** `Retrieved YYYY-MM-DD, from`。
   - **未存檔且內容持續變動的來源，必須附上擷取日期**：僅當來源缺乏固定版本且本質上會隨時更新時（例如無版本號的活文件、未帶固定版本連結的維基百科詞條、即時統計儀表板、未標明日期且會隨時間改寫的機構說明頁、開源專案預設追蹤的 `main` 分支），才在網址前加上 `Retrieved YYYY-MM-DD, from URL`（中文文獻寫為 `擷取日期 YYYY-MM-DD，取自 URL`）。

3. **DOI 與 URL 書寫規範**
   - DOI 一律使用完整 HTTPS 網址格式：`https://doi.org/10.xxxx/...`（不可使用舊式 `doi:` 前綴或 `http://dx.doi.org/`）。
   - **DOI 與 URL 結尾均不加句點**，避免複製連結時誤將句點納入網址。

4. **作者人數列示規則（APA 第 7 版）**
   - **1 至 20 位作者**：必須列出所有作者姓名；英文於最後兩位作者之間使用 `&`，中文以頓號 `、` 分隔。
   - **21 位以上作者**：列出前 19 位作者，接著插入省略號 `...`（不加 `&`），再列出最後一位作者姓名。
   - **團體或機構作為作者**：當「作者機構」與「出版者／網站名稱」完全相同時，省略後半段的出版者或網站名稱，避免重複。

5. **省略出版地**
   - 書籍、技術報告與論文集不再標註出版城市或州／國別。

6. **搭配 Markdown 註腳使用**
   - 研究報告中的每一項事實陳述，都須以標準 Markdown 註腳標記來源，並在註腳內容附上對應的改良版 APA 書目條目：

```markdown
研究指出，清晰的結構化筆記能顯著降低跨階段研究時的脈絡流失風險[^ctx-01]。

[^ctx-01]: Lin, Y. T., & Patel, R. K. (2025). Structured research logs and long-horizon knowledge retention. *Journal of Digital Scholarship*, *14*(2), 45–62. https://doi.org/10.5555/jds.2025.1402
```

---

## 各類文獻格式與示範

> **說明**：以下各節所有範例均為配合格式示範所設計之虛構書目，僅供比對欄位順序、標點符號與斜體位置之用。

### 1. 期刊論文（Journal Articles）

#### 1.1 具 DOI 之標準頁碼期刊
- **格式**：`Author, A. A., & Author, B. B. (YYYY). Article title: Subtitle. *Journal Name*, *Volume*(Issue), start–end. https://doi.org/xxxxx`
- **範例**：
  > Chen, M. L., & Takahashi, H. (2024). Evaluating citation traceability in automated literature reviews. *Information Synthesis Quarterly*, *18*(3), 112–129. https://doi.org/10.5555/isq.2024.18304

#### 1.2 具 DOI 且採文章編號（無起訖頁碼）
- **格式**：`Author, A. A. (YYYY). Article title. *Journal Name*, *Volume*(Issue), Article number. https://doi.org/xxxxx`
- **範例**：
  > Patel, R. K., Morales, S. D., & Wu, C. H. (2025). Multi-agent search workflows for early-stage scoping. *Open Research Informatics*, *9*(1), Article e04218. https://doi.org/10.5555/ori.2025.0901

#### 1.3 無 DOI 之線上公開期刊
- **格式**：`Author, A. A. (YYYY). Article title. *Journal Name*, *Volume*(Issue), start–end. https://example.org/...`
- **範例**：
  > Lindqvist, E. (2023). Archival practices in independent research groups. *Nordic Journal of Knowledge Work*, *6*(4), 21–38. https://example.org/njkw/vol6/issue4/lindqvist

---

### 2. 預印本（Preprints）

未經同儕審查或尚未於期刊正式刊登之預印本（如 arXiv、bioRxiv、SSRN），需於標題後加上 `[Preprint]`，並註明預印本平台名稱與 DOI 或網址（不加擷取日期）。

- **格式**：`Author, A. A., & Author, B. B. (YYYY). *Title of preprint* [Preprint]. Preprint Server. https://doi.org/xxxxx`
- **範例**：
  > Novak, T., & Huang, P. W. (2025). *Self-contained synthesis reports as a defense against context decay* [Preprint]. arXiv. https://doi.org/10.5555/arXiv.2504.00912

---

### 3. 會議論文與研討會發表（Conference Proceedings & Presentations）

#### 3.1 收錄於編輯論文集（比照書中章節）
- **格式**：`Author, A. A. (YYYY). Title of paper. In E. E. Editor & F. F. Editor (Eds.), *Title of proceedings* (pp. xx–xx). Publisher. https://doi.org/xxxxx`
- **範例**：
  > Sato, K., & Oliveira, M. (2024). Lock-free numbering protocols for collaborative research agents. In D. Park & L. Becker (Eds.), *Proceedings of the 2024 Workshop on Human-Agent Knowledge Systems* (pp. 88–99). Pacific Academic Press. https://doi.org/10.5555/haks.2024.009

#### 3.2 收錄於期刊專刊
- 比照「1. 期刊論文」格式處理。

#### 3.3 未收錄於正式論文集之會議口頭發表／海報
- **格式**：`Author, A. A. (YYYY-MM-DD). *Title of presentation* [Conference presentation / Poster presentation]. Conference Name, City, Country. https://example.org/...`
- **範例**：
  > Ramirez, J. (2025-06-14). *Designing minimal prompts for exploratory scoping* [Conference presentation]. Annual Symposium on Research Workflows, Taipei, Taiwan. https://example.org/symposium-2025/ramirez

---

### 4. 書籍、書中章節與翻譯書（Books, Book Chapters & Translations）

#### 4.1 專書（無出版地）
- **格式**：`Author, A. A. (YYYY). *Title of book: Subtitle* (Edition, if any). Publisher.`
- **範例**：
  > Mercer, H. J. (2022). *Foundations of reproducible literature synthesis* (2nd ed.). Harbourline University Press.

#### 4.2 編輯書中之單一篇章
- **格式**：`Author, A. A. (YYYY). Title of chapter. In E. E. Editor (Ed.), *Title of book* (pp. xx–xx). Publisher. https://doi.org/xxxxx`
- **範例**：
  > Kim, S. Y. (2023). Evidence appraisal beyond keyword matching. In A. Goldstein & R. Verma (Eds.), *Modern methods in evidence mapping* (pp. 141–168). Cedarwood Press. https://doi.org/10.5555/cwpress.2023.ch7

#### 4.3 翻譯書
- **格式**：`Original Author, A. A. (YYYY). *Translated title* (T. Translator, Trans.). Publisher. (Original work published YYYY)`
- **範例**：
  > Moreau, C. (2024). *The architecture of personal knowledge* (B. Henderson, Trans.). Northgate Books. (Original work published 2019)

---

### 5. 博碩士論文（Dissertations & Theses）

#### 5.1 取自線上資料庫或機構典藏
- **格式**：`Author, A. A. (YYYY). *Title of dissertation or thesis* (Publication No. if available) [Doctoral dissertation / Master's thesis, Name of Institution]. Archive or Database Name. https://example.org/...`
- **範例**：
  > Cho, H. W. (2024). *Lightweight knowledge repositories for part-time doctoral researchers* [Master's thesis, National Example University]. Example Institutional Repository. https://example.org/repo/handle/12345/9876

#### 5.2 未出版之學位論文
- **格式**：`Author, A. A. (YYYY). *Title of dissertation* [Unpublished doctoral dissertation]. Name of Institution.`
- **範例**：
  > Bell, K. R. (2023). *Iterative query refinement in exploratory domain surveys* [Unpublished doctoral dissertation]. Meadowbrook Institute of Technology.

---

### 6. 機構與政府技術報告／白皮書（Technical Reports & White Papers）

#### 6.1 具個人作者之機構報告
- **格式**：`Author, A. A., & Author, B. B. (YYYY-MM). *Title of report* (Report No. xxx). Organization Name. https://example.org/...`
- **範例**：
  > Alvarez, P., & Okafor, N. (2025-02). *Benchmarking open web-search tools for academic triage* (Tech. Rep. No. ORI-2025-04). Open Research Infrastructure Lab. https://example.org/reports/ori-2025-04.pdf

#### 6.2 機構即為作者且同時為出版者（省略重複出版者）
- **格式**：`Organization Name. (YYYY). *Title of report* (Publication No. if any). https://example.org/...`
- **範例**：
  > National Science Archive Board. (2024). *Guidelines for transparent provenance in AI-assisted reviews* (Publication No. NSAB-24-11). https://example.org/nsab/guidelines-2024

---

### 7. 網頁、線上新聞與部落格文章（Webpages, News & Blogs）

#### 7.1 個人作者之網頁或部落格文章（穩定日期，不加擷取日期）
- **格式**：`Author, A. A. (YYYY-MM-DD). *Title of page or post*. Site or Blog Name. https://example.org/...`
- **範例**：
  > Tsai, V. (2025-08-19). *Why exploratory searches fail without explicit scoping boundaries*. Research Craft Notes. https://example.org/blog/scoping-boundaries

#### 7.2 線上新聞報導
- **格式**：`Reporter, A. A. (YYYY-MM-DD). Title of article. *News Outlet Name*. https://example.org/...`
- **範例**：
  > Bennett, L. (2025-05-03). Open bibliographic indexes expand coverage of non-English journals. *Global Science Chronicle*. https://example.org/news/open-indexes-2025

#### 7.3 機構官網固定頁面（作者與網站同名，省略網站名）
- **格式**：`Organization Name. (YYYY-MM-DD). *Page title*. https://example.org/...`
- **範例**：
  > Digital Curation Alliance. (2024-11-12). *Metadata checklist for independent researchers*. https://example.org/dca/metadata-checklist

#### 7.4 動態或無日期、持續更新之網頁（**必須加擷取日期**）
適用於無版本編號、無出版日期或內容隨時改寫之即時資料頁、活文件或儀表板。

- **格式**：`Organization or Author. (n.d.). *Page title*. Website Name (omit if same as author). Retrieved YYYY-MM-DD, from https://example.org/...`
- **範例**：
  > Open Citation Monitor. (n.d.). *Live index coverage dashboard*. Retrieved 2026-12-14, from https://example.org/monitor/live-coverage

#### 7.5 維基百科詞條（固定歷史版本 vs. 動態條目）
- **有固定永久連結（建議優先採用，不加擷取日期）**：
  > Scoping review. (2025-09-10). In *Wikipedia*. https://example.org/w/index.php?title=Scoping_review&oldid=999999999
- **無固定版本連結（屬動態條目，需加擷取日期）**：
  > Scoping review. (n.d.). In *Wikipedia*. Retrieved 2026-12-14, from https://example.org/wiki/Scoping_review

---

### 8. 軟體、開源專案與資料集（Software, Open-Source Repositories & Datasets）

通用工具軟體（如瀏覽器、文書軟體）僅於內文提及版本即可；**研究專用工具、程式套件、開源專案與資料集**應建立完整參考文獻。

#### 8.1 具明確發布版號之軟體或 GitHub Release（不加擷取日期）
- **格式**：`Developer, A. A. or Organization. (YYYY). *Software name* (Version x.y.z) [Computer software]. Platform or Publisher. https://example.org/...`
- **範例**：
  > Example Research Collective. (2025). *CiteAudit: Automated footnote verification CLI* (Version 1.4.0) [Computer software]. GitHub. https://github.com/example-org/cite-audit

#### 8.2 無版號且持續推進之儲存庫主分支（**需加擷取日期**）
- **格式**：`Developer, A. A. or Organization. (n.d.). *Repository name* [Computer software]. Platform. Retrieved YYYY-MM-DD, from https://example.org/...`
- **範例**：
  > Example Research Collective. (n.d.). *CiteAudit* [Computer software]. GitHub. Retrieved 2026-12-14, from https://github.com/example-org/cite-audit

#### 8.3 資料集（Datasets）
- **格式**：`Author, A. A. (YYYY). *Title of dataset* (Version x) [Data set]. Repository Name. https://doi.org/xxxxx`
- **範例**：
  > Rivera, D., & Cho, H. W. (2025). *Annotated corpus of exploratory research prompts* (Version 1.1) [Data set]. Example Open Data Archive. https://doi.org/10.5555/data.2025.011

---

### 9. 線上論壇與社群貼文（Online Forums & Social Media）

- **格式**：`Author, A. A. [Username if applicable]. (YYYY-MM-DD). *Title or first 20 words of post* [Online forum post]. Platform Name. https://example.org/...`
- **範例**：
  > Lin, Y. T. [@ytlin_lab]. (2025-10-08). *Lessons learned from running multi-agent literature triage over six months* [Online forum post]. ResearchOps Forum. https://example.org/forum/posts/8421

---

## 缺漏資訊處理速查表

遇到來源缺少部分書目欄位時，依下表規則調整，切勿自行猜測或補齊不存在的資訊：

| 缺漏項目 | 參考文獻條目寫法 | 備註 |
| :--- | :--- | :--- |
| **無作者** | 將**文章或網頁標題**移至原本作者的位置，後方接 `(YYYY-MM-DD).` 與網站／來源名稱 | 若該標題原應斜體（如網頁、書籍），移至作者位後仍維持斜體；若為期刊或新聞篇名則不斜體 |
| **無日期** | 年份位置改填 `(n.d.)`（中文寫為 `（無日期）`） | 若同時屬於持續變動的網頁，需於網址前加上 `Retrieved YYYY-MM-DD, from` |
| **無標題** | 於標題位置以方括號簡述該資料性質，如 `[Dataset on regional energy consumption]` | 括號內文字不斜體 |
| **無作者且無日期** | 標題移至作者位，後方接 `(n.d.).`，若為動態頁面再加擷取日期 | 例：`*Open metadata specification*. (n.d.). Retrieved 2026-12-14, from https://example.org/spec` |

---

## 中文文獻 APA 第 7 版對照規則與範例

撰寫繁體中文（`zh_TW`）研究報告並引用中文文獻時，除沿用上述 **ISO 8601 日期** 與 **第 7 版擷取日期規則** 外，請注意以下在地化格式細節：

- **標點符號**：書目欄位分隔主要使用全形標點（`（）`、`。`、`、`、`：`），僅期刊卷期之間的半形括號與英數網址／DOI 維持半形（例：*範例研究期刊*，*12*(3)，15–32。）。
- **年份**：一律使用西元紀年（ISO 8601），不採用民國紀年。
- **標題與刊名強調**：中文書名、期刊名、網頁標題依 Markdown 慣例標示斜體（`*書名*`）；若目標期刊或學校論文規範要求改為粗體，可在最終完稿排版時再行調整。
- **多位作者**：兩位以上作者以頓號 `、` 連接，不使用英文 `&` 符號。

### 中文文獻示範

1. **中文期刊論文（具 DOI，不加擷取日期）**
   > 王明德、陳雅婷（2024）。探索性文獻回顧在跨領域研究初期的應用策略。*教育與資訊研究季刊*，*15*(2)，45–68。https://doi.org/10.5555/eir.2024.15203

2. **中文專書（無出版地）**
   > 林志遠（2023）。*研究設計與文獻脈絡管理實務*。博學文化。

3. **中文書中篇章**
   > 張家豪（2024）。小型團隊的數位知識庫建置流程。載於陳淑芬（主編），*數位人文研究方法論叢*（頁 103–128）。遠見學術。

4. **中文碩博士論文（取自線上典藏）**
   > 黃怡君（2025）。*輔助研究代理對研究生文獻整理效能之影響*〔碩士論文，國立範例大學〕。範例大學學術典藏系統。https://example.org/etd/2025/00412

5. **中文穩定網頁（具明確更新日期，不加擷取日期）**
   > 數位研究方法推廣中心（2025-03-18）。*學術引用標註基礎規範說明*。https://example.org/drc/citation-guide

6. **中文動態網頁（無日期且內容持續更新，必須加擷取日期）**
   > 開放研究資源索引平台（無日期）。*即時收錄期刊與預印本統計總覽*。擷取日期 2026-12-14，取自 https://example.org/open-index/stats

---

> 本文件依據 APA 第 7 版公開格式規則與 ISO 8601 日期標準重新編寫，所有示範條目均為原創虛構範例。
> Copyright (c) 2026 Ted 的 AI 學術顧問所 — Licensed under the MIT License.
