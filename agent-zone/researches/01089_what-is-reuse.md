# REUSE 是什麼？

## 摘要

REUSE 是自由軟體基金會歐洲分會（Free Software Foundation Europe, FSFE）自 2017 年發起的一套倡議與規範，目標是讓軟體專案的著作權與授權資訊「簡單、完整、無歧義且可被機器讀取」（easy, comprehensive, unambiguous, and machine-readable）[^reuse-home][^faq]。它建立在 SPDX 授權條款識別碼（SPDX License Identifier）之上，要求專案為每一個檔案明確標示著作權與授權，並把完整授權條文放在專案根目錄的 `LICENSES/` 目錄中[^spec33][^faq]。

REUSE 不是授權掃描器，而是一套「從源頭解決授權資訊缺失」的方法論；它與 FOSSology、ScanCode、ORT 等掃描與合規工具互補，而非取代[^comparison]。

## 問題背景：為什麼需要 REUSE

在傳統的自由軟體專案中，授權資訊通常只集中在一份 `LICENSE` 或 `COPYING` 檔案裡，個別檔案往往沒有標示自己適用哪個授權，也沒有標示著作權人[^reuse-home]。當第三方複製、重用或審計程式碼時，就會出現以下問題[^reuse-home][^faq]：

- 無法判斷某個檔案適用哪一個授權，或是否來自其他授權的第三方程式碼。
- 人工與自動化工具都難以解析專案的授權狀況。
- 不確定自身是否具有使用該程式碼的權利，導致程式碼實際上無法被「重用」。

REUSE 的核心主張是：這些中繼資料應該盡可能貼近資料本身，也就是直接放在每個檔案的標頭（header）裡，或放在檔案旁邊的附屬檔案中，才能在檔案被複製、重用時一併保留[^faq]。

FSFE 於 2017 年推出 REUSE 倡議與 `reuse.software` 指南，並在 2017 年 11 月 8 日發佈新版 REUSE practices 與第一個合規驗證工具[^fsfe-2017][^openchain-2017]。規範本身從 v1.2、v2.0 的「Practices」，演進到 v3.0（2019-08-07）、v3.2（2024-07-03）、v3.3（2024-11-14，目前最新版本）[^specifications]。

## REUSE 規範的三個核心要求

REUSE 規範將合規流程歸納為三個步驟[^faq][^tutorial]：

```mermaid
flowchart LR
    A["步驟一：選擇並提供授權"] --> B["步驟二：為每個檔案加入著作權與授權資訊"]
    B --> C["步驟三：執行 reuse lint 確認合規"]
    C -->|不合規| B
```

### 步驟一：選擇並提供授權（License Files）

- 為專案選擇一個自由軟體授權，並從 SPDX License List 查出其 SPDX 識別碼[^faq][^spdx-licenses]。
- 將授權全文放入專案根目錄的 `LICENSES/` 目錄，檔名為「SPDX 識別碼 + 副檔名」，例如 `LICENSES/GPL-3.0-or-later.txt`[^spec33]。
- 規範要求：每個被涵蓋檔案（Covered File）所適用的授權都必須有對應的 License File；授權檔必須是純文字格式；`LICENSES/` 目錄不得包含其他檔案；專案不得放入未被使用的授權檔[^spec33]。
- 若授權不在 SPDX License List 中，其識別碼必須使用 `LicenseRef-[idstring]` 形式[^spec33]。
- 授權例外（license exception）也適用相同規則，但不存在於 SPDX License List 的例外無法直接使用，必須改以自訂授權處理[^spec33]。

### 步驟二：為每個檔案加入著作權與授權資訊（Licensing Information）

規範要求每個 Covered File 都必須有對應的著作權與授權資訊[^spec33]。依檔案類型有三種做法：

- **可註解檔案（Commentable File）**：在檔案最上方附近加上註解標頭，內容包含一或多行著作權聲明與一或多行 `SPDX-License-Identifier`[^spec33]。範例：

  ```c
  // SPDX-FileCopyrightText: 2024 Jane Doe <jane@example.com>
  //
  // SPDX-License-Identifier: GPL-3.0-or-later
  ```

- **不可註解檔案（Uncommentable File）**：例如圖片、二進位檔或部分格式，使用同名加上 `.license` 的相鄰文字檔，例如 `cat.jpg.license`[^spec33]。若可註解檔案同時存在 `.license` 檔，則以 `.license` 檔為準[^spec33]。
- **批次標示**：使用 `REUSE.toml` 檔（可放在任意目錄，支援 glob 路徑與 `closest`、`aggregate`、`override` 三種優先順序），取代已淘汰的 `.reuse/dep5`（DEP5 格式，源自 Debian 的 `debian/copyright`）[^spec33][^faq]。兩者不得同時使用，轉換可用 `reuse convert-dep5`[^spec33]。

其他規範細節[^spec33]：

- **片段（Snippet）**：以 `SPDX-SnippetBegin` 與 `SPDX-SnippetEnd` 包夾，片段內的著作權使用 `SPDX-SnippetCopyrightText`，並標示 `SPDX-License-Identifier`。
- **忽略區塊**：若檔案內容中出現非實際授權資訊的 SPDX 字串（例如測試資料、範例程式碼），可用 `REUSE-IgnoreStart` 與 `REUSE-IgnoreEnd` 包起來，工具會忽略該區塊。
- **排除檔案**：`LICENSES/`、`LICENSE`/`COPYING`/`LICENCE`（含 `LICENSE-MIT` 等後綴）、版本控制目錄與被忽略的檔案、子模組與 Meson 子專案、`REUSE.toml`、`.reuse/` 目錄、符號連結、零位元組檔案、SPDX 文件等，不屬於 Covered File[^spec33]。

### 步驟三：確認 REUSE 合規（Confirm compliance）

安裝 REUSE 工具後，在專案根目錄執行 `reuse lint`，工具會檢查壞授權、已淘汰授權、缺少授權、未使用授權、檔案著作權與授權資訊覆蓋率等項目，並在合規時輸出類似以下訊息[^tutorial]：

```text
* Files with copyright information: 3 / 3
* Files with license information: 3 / 3

Congratulations! Your project is compliant with version 3.2 of the REUSE Specification :-)
```

## REUSE 工具（reuse-tool）

官方工具 `reuse-tool` 由 FSFE 開發與維護，主要儲存庫位於 Codeberg（`codeberg.org/fsfe/reuse-tool`），GitHub 上為鏡像[^tool-repo]。主要命令包括[^tutorial][^changelog]：

- `reuse lint`：驗證整個專案是否符合 REUSE 規範。
- `reuse annotate`：自動在檔案標頭加入著作權與授權資訊。
- `reuse download`：把授權全文下載到 `LICENSES/` 目錄（`reuse download --all` 下載所有偵測到的授權）。
- `reuse lint-file`：驗證個別檔案（v5.0.0 新增）。
- `reuse spdx`：產生專案的 SPDX 文件（SBOM）。
- `reuse supported-licenses`：列出支援的授權。
- `reuse convert-dep5`：將 `.reuse/dep5` 轉換為 `REUSE.toml`。

工具以 Python 撰寫，最新版本為 6.3.0（2026-10-30 發佈），需要 Python 3.10 以上[^pypi][^changelog]。重要版本節點包括：v1.0.0（2022-05-19）首個穩定版；v3.0.0（2024-01-17）；v4.0.0（2024-07-03）支援 `REUSE.toml` 與規範 3.2；v5.0.0（2024-11-14）支援規範 3.3，並改用 `click` 作為 CLI 框架[^changelog]。工具本身也遵循 REUSE：原始碼為 GPL-3.0-or-later、文件為 CC-BY-SA-4.0、設定與資料檔為 CC0-1.0；GitHub 鏡像約有 603 顆星、161 個 fork[^tool-repo]。`REUSE` 規範文本本身則以 CC-BY-SA-4.0 釋出[^spec33][^website-repo]。

## 持續檢查與生態系整合

除了本機執行 `reuse lint`，REUSE 也提供線上 API 與各種 CI 整合[^api][^dev]：

```mermaid
flowchart TB
    A["專案 Git 儲存庫"] --> B["REUSE API 檢查"]
    B --> C["狀態 JSON 與 SPDX SBOM"]
    B --> D["合規徽章 SVG"]
    A --> E["GitHub Actions / GitLab CI / pre-commit / Docker 映像"]
    E --> F["reuse lint 把關"]
```

- **REUSE API**（`api.reuse.software`）可註冊公開 Git 儲存庫，持續執行 `reuse lint`，提供合規徽章、狀態 JSON（`/status/{namespace/repo}.json`）與 SPDX 2.1 SBOM（`/sbom/{namespace/repo}.spdx`）[^api]。截至 2026-12-25，該 API 列出 4,928 個已註冊的合規儲存庫[^api]。
- **CI/CD 整合**：官方提供 Docker 映像（`fsfe/reuse`）、GitHub Action（`fsfe/reuse-action@v6`）、pre-commit hook 與 GitLab CI 範例[^dev]。
- **與其他合規工具互補**：REUSE 合規的專案可讓 FOSSology（Ojo agent）、ScanCode、ORT、ClearlyDefined 等工具更容易且更準確地偵測授權；OpenChain 也建議將 REUSE 作為提升授權清晰度的元件之一[^comparison]。

## 採用情況

FSFE 指出，由於 REUSE 不要求註冊、也可離線使用，並沒有精確的使用者統計，以下為已知案例[^supporters]：

- **KDE 社群**：2020 年將 REUSE 納入官方授權政策，並遷移所有 KDE Frameworks[^supporters][^kde-interview]。
- **Linux 核心**：約 70% 的檔案已符合 REUSE，核心原始碼自 2017 年起大量標上 SPDX 識別碼，官方 `license-rules.rst` 也明確引用 FSFE REUSE 倡議[^supporters][^kernel-rules]。
- **curl**：2022-06-17 宣佈成為 REUSE 合規專案，首個合規版本為 curl 7.84.0，並加入 CI 持續驗證[^curl]。
- **其他採用者與支持者**：Nextcloud、Weblate、德國航空太空中心（DLR）、Software Heritage、歐盟 NGI 專案，以及 Siemens、SAP、Huawei、Liferay 等企業在其授權政策中採用或贊助 REUSE[^supporters][^fsfe-2024]。

## 限制與批評

- **只檢查中繼資料是否齊全，不檢查正確性**：REUSE 明確表示它不協助判斷授權相容性，也不驗證標示的授權是否正確或合法，只確保授權中繼資料被完整宣告；需要其他工具與流程來處理相容性與正確性[^faq]。
- **不處理依賴套件的授權**：檢查專案是否尊重所有依賴套件的授權，超出 REUSE 的範圍[^faq]。
- **逐檔標頭較繁瑣**：對每個檔案（包含瑣碎檔案）加標頭被部分開發者認為是多餘的；REUSE 認為這是換取清晰度與秩序的「必要之惡」，而且專案規模變大或引入第三方程式碼時會更容易辨識[^faq]。
- **不讀取檔案原生中繼資料**：REUSE 不從 EXIF、SVG metadata 或文件屬性等格式內部欄位讀取授權資訊，因為這些欄位不一定容易察覺且可能被工具移除[^faq]。
- **不接受自訂授權例外**：不在 SPDX License List 中的例外無法直接使用，必須以自訂授權替代[^spec33]。
- **格式遷移成本**：`.reuse/dep5` 已淘汰，使用者需遷移到 `REUSE.toml`（DEP5 至少支援到 2029 年）[^faq][^fsfe-2024-spec]。
- **多授權表達的學習曲線**：`AND`、`OR`、`WITH`、片段等 SPDX 授權表達式需要理解 SPDX 規格，對多授權專案較複雜[^spec33][^faq]。

## 結論

REUSE 是 FSFE 提出的授權標示規範與工具鏈，核心是三個要求：在 `LICENSES/` 提供授權全文、為每個檔案標示著作權與 SPDX 授權表達式、以 `reuse lint` 驗證合規[^faq][^spec33]。它透過標準化的檔案層級中繼資料，讓授權資訊同時具備人類可讀與機器可讀性，並透過 REUSE API、CI 工具與生態系整合推廣落地[^api][^dev]。截至 2026 年底，規範版本為 3.3，工具版本為 6.3.0，已獲 KDE、Linux 核心、curl、Nextcloud、Weblate 等專案與多家企業採用[^specifications][^pypi][^supporters][^curl][^fsfe-2024]。使用 REUSE 並不能取代授權相容性檢查或依賴套件合規管理，而是補上「專案自身授權資訊是否清楚完整」這一環[^faq][^comparison]。

[^reuse-home]: REUSE. (n.d.). *REUSE*. Retrieved 2026-12-25, from https://reuse.software/
[^spec33]: Free Software Foundation Europe. (2024-11-14). *REUSE Specification – Version 3.3*. https://reuse.software/spec-3.3/
[^specifications]: Free Software Foundation Europe. (n.d.). *Specifications*. Retrieved 2026-12-25, from https://reuse.software/specifications/
[^faq]: Free Software Foundation Europe. (n.d.). *Frequently Asked Questions*. Retrieved 2026-12-25, from https://reuse.software/faq/
[^tutorial]: Free Software Foundation Europe. (n.d.). *Tutorial*. Retrieved 2026-12-25, from https://reuse.software/tutorial/
[^comparison]: Free Software Foundation Europe. (n.d.). *Comparison*. Retrieved 2026-12-25, from https://reuse.software/comparison/
[^supporters]: Free Software Foundation Europe. (n.d.). *Supporters*. Retrieved 2026-12-25, from https://reuse.software/supporters/
[^dev]: Free Software Foundation Europe. (n.d.). *For developers*. Retrieved 2026-12-25, from https://reuse.software/dev/
[^spdx-licenses]: SPDX. (n.d.). *SPDX License List*. Retrieved 2026-12-25, from https://spdx.org/licenses/
[^fsfe-2017]: Free Software Foundation Europe. (2017-11-08). *FSFE makes copyrights computer readable*. https://fsfe.org/news/2017/news-20171108-01.en.html
[^openchain-2017]: OpenChain Project. (2017-09-13). *FSFE contributes REUSE guide to OpenChain curriculum*. https://openchainproject.org/news/2017/09/13/fsfe-contributes-reuse-guide-to-openchain-curriculum
[^fsfe-2024]: Free Software Foundation Europe. (2024-06-20). *Save time and minimise licensing headaches with REUSE*. https://fsfe.org/news/2024/news-20240620-01.en.html
[^fsfe-2024-spec]: Free Software Foundation Europe. (2024-11-14). *REUSE 3.3 and REUSE tool 5.0.0 released*. https://fsfe.org/news/2024/news-20241114-01.en.html
[^kde-interview]: Free Software Foundation Europe. (2020-12-15). *KDE and REUSE: An interview with Andreas Cord-Landwehr*. https://fsfe.org/news/2020/news-20201215-01.html
[^kernel-rules]: The Linux Kernel documentation. (n.d.). *Linux kernel licensing rules*. Retrieved 2026-12-25, from https://www.kernel.org/doc/html/latest/process/license-rules.html
[^curl]: Stenberg, D. (2022-06-17). *curl is REUSE compliant*. https://daniel.haxx.se/blog/2022/06/17/curl-is-reuse-compliant/
[^tool-repo]: FSFE. (n.d.). *fsfe/reuse-tool* [GitHub repository mirror]. Retrieved 2026-12-25, from https://github.com/fsfe/reuse-tool
[^website-repo]: FSFE. (n.d.). *fsfe/reuse-website* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/fsfe/reuse-website
[^pypi]: Python Package Index. (2026-10-30). *reuse 6.3.0*. https://pypi.org/pypi/reuse/json
[^changelog]: FSFE. (2026-10-30). *reuse-tool CHANGELOG*. https://raw.githubusercontent.com/fsfe/reuse-tool/main/CHANGELOG.md
[^api]: REUSE API. (n.d.). *REUSE API*. Retrieved 2026-12-25, from https://api.reuse.software/
