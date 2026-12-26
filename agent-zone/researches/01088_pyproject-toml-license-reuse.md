# Python `pyproject.toml` 的 `license` 欄位與 REUSE 的協調與搭配

## 摘要

Python 套件中繼資料與 REUSE 規範處理的是不同層級的授權聲明。`pyproject.toml` 的 `license` 與 `license-files`（PEP 639）描述的是「打包後套件整體」的授權，而 REUSE（目前規範為 3.3 版）要求的是「專案中每一個檔案」都有可追溯的著作權與授權資訊[^pep639][^reuse-spec]。兩者並非互斥，實際上可以共享同一套 SPDX 識別碼與授權全文，但必須人工維持一致，因為截至本報告完成時，`reuse lint` 並不解析或交叉驗證 `pyproject.toml` 的 PEP 639 欄位[^reuse-src][^reuse-issues]。

建議的搭配方式是：

1. 以 SPDX License Expression 作為共同語言：`pyproject.toml` 的 `[project].license`、每個檔案的 `SPDX-License-Identifier`、以及 `LICENSES/` 目錄中的授權檔名，全都使用相同的 SPDX 識別碼[^pep639][^reuse-spec]。
2. 使用 PEP 639 的 `license-files` 明確納入 `LICENSE` 與 `LICENSES/*`（或專案實際需要的授權全文），避免依賴各建置後端不一致的預設探索規則[^pypa-spec][^pep639]。
3. `pyproject.toml` 本身也是 REUSE 的 Covered File，必須在檔案頂端加入 `SPDX-FileCopyrightText` 與 `SPDX-License-Identifier` 註解[^reuse-spec]。
4. 以 `reuse lint` 驗證逐檔授權，再以建置產物檢查 wheel 的 `.dist-info/licenses/` 是否包含預期授權文件[^reuse-readme][^pep639]。

## 背景：兩個不同層級的授權系統

### REUSE 規範要求什麼

REUSE Specification 3.3 於 2024-11-14 發布，定義了一套標準化的著作權與授權宣告方法[^reuse-spec]。其核心要求如下：

- **每個 Covered File 都必須有 Licensing Information**：可來自檔案內的註解標頭、鄰近的 `.license` 檔、或 `REUSE.toml` 的 `[[annotations]]` 設定[^reuse-spec]。
- **註解標頭格式**：必須包含一個以上的 Copyright Notice，以及一個以上的 `SPDX-License-Identifier` 標籤；建議使用 `SPDX-FileCopyrightText` 作為著作權前綴，且應盡量放在檔案最上方[^reuse-spec]。
- **`SPDX-License-Identifier` 的值必須是有效的 SPDX License Expression**，例如 `GPL-3.0-or-later OR Apache-2.0`[^reuse-spec]。
- **授權全文集中於 `LICENSES/` 目錄**：每一種被 Covered Files 使用的授權，都必須在專案根目錄的 `LICENSES/` 中有一個對應檔案；檔名必須是 SPDX License Identifier 加上適當副檔名，例如 `LICENSES/GPL-3.0-or-later.txt`，且必須是純文字[^reuse-spec]。
- **不得有未使用的授權檔**：`LICENSES/` 中不得放入專案未使用的授權，也不得放入其他檔案[^reuse-spec]。
- **`LICENSE`/`COPYING` 檔案被 REUSE 忽略**：專案仍可保留根目錄的 `LICENSE` 或 `COPYING` 以符合其他慣例，但 REUSE 工具不會把它們視為 Covered File[^reuse-spec][^reuse-faq]。
- **`REUSE.toml`**：目前 schema 版本為 `version = 1`，可用 `[[annotations]]` 批次指定 `path`、`SPDX-FileCopyrightText`、`SPDX-License-Identifier` 與 `precedence`（`closest`、`aggregate` 或 `override`）[^reuse-spec]。

REUSE 工具（`reuse-tool`）提供 `reuse lint`、`reuse annotate`、`reuse download`、`reuse spdx` 等命令；依 PyPI 頁面，最新版本為 6.3.0（2026-10-30）[^reuse-pypi]。其 GitHub 鏡像截至 2026-12-25 約有 603 顆星，主要開發倉庫位於 Codeberg，社群規模雖不大，但它是 FSFE 維護的規範參考實作，且規範本身被多個開源專案採用，因此仍具代表性[^reuse-github]。

### `pyproject.toml` 的 `license` 欄位：從 PEP 621 到 PEP 639

PEP 621 最初將 `[project].license` 定義為表格，允許 `{text = "..."}` 或 `{file = "..."}`[^pep621]。PEP 639 已是最終狀態（Final），並把 Core Metadata 更新至 2.4 版；它將 `license` 改為單一字串，內容必須是 SPDX License Expression，同時新增 `license-files` 欄位來列出授權檔案[^pep639]。

PEP 639 的重點如下：

- `license` 是套件層級的 SPDX 表達式，對應 Core Metadata 的 `License-Expression` 欄位[^pep639]。
- `license-files` 是 glob pattern 陣列，路徑相對於 `pyproject.toml`；不得使用開頭斜線或 `..`；每個 pattern 若匹配不到任何檔案，工具必須報錯；`license-files = []` 表示不納入任何授權檔[^pep639][^pypa-glob]。
- `License-File` 是 Core Metadata 的多重複用欄位；wheel 的 `.dist-info` 目錄必須包含 `licenses/` 子目錄，並依相對路徑放入 `License-File` 所列檔案；sdist 也必須在對應路徑包含這些檔案[^pep639]。
- 根目錄的 `LICENSE` 可以納入 `license-files`，而且這是 PEP 639 的常見範例[^pep639][^pypa-licensing]。
- 最終版 PEP 639 沒有強制規定省略 `license-files` 時的預設 pattern；規範明確表示由工具自行決定，可能自動探索，也可能不納入任何檔案[^pypa-spec]。
- PEP 639 明確將「逐檔授權文件」列為非目標（non-goal）；它只在附錄中提及 REUSE 與檔案層級的 `SPDX-License-Identifier` 實務[^pep639]。

因此，`pyproject.toml` 的 `license` 與 REUSE 的關係可以理解為：**PEP 639 管的是「這個套件釋出時對外宣告什麼授權」，REUSE 管的是「專案內每一個檔案實際上以什麼授權釋出」**。

```mermaid
flowchart TB
  subgraph Repo["專案原始碼"]
    A["每個檔案（含 pyproject.toml）<br/>SPDX-FileCopyrightText + SPDX-License-Identifier"]
    B["REUSE.toml / .license 檔<br/>（選用，處理不可註解或批次宣告的檔案）"]
    C["LICENSES/MIT.txt 等授權全文"]
  end
  subgraph Pkg["打包與發布"]
    D["pyproject.toml [project]<br/>license = SPDX expression<br/>license-files = glob 陣列"]
    E["Core Metadata 2.4<br/>License-Expression / License-File"]
    F["wheel<br/>.dist-info/licenses/"]
  end
  A -->|reuse lint 逐檔檢查| C
  B --> C
  D --> E --> F
  C -->|由 license-files 納入| F
  A -.->|套件層級表達式須與逐檔授權一致| D
```

## 如何協調與搭配

### 共用 SPDX 識別碼與授權全文

兩套系統最自然的接合點是 SPDX。實務上應遵守以下對應關係：

- `pyproject.toml` 的 `license` 表達式中出現的每一個 SPDX 識別碼，都應該能在 `LICENSES/<ID>.txt` 找到對應授權全文，且該檔案應被 `license-files` 納入或至少存在於專案中[^pep639][^reuse-spec]。
- 每個原始碼檔案的 `SPDX-License-Identifier` 值，應該是有效的 SPDX License Expression；如果檔案同時採用多個授權，可使用 `OR` 或 `AND` 表達[^reuse-spec]。
- 若專案包含不同授權的檔案（例如 vendored 程式碼），`pyproject.toml` 的套件層級 `license` 必須反映實際組合，例如 `MIT AND (Apache-2.0 OR BSD-2-Clause)`，且將對應授權檔全部納入 `license-files`[^pep639][^pypa-licensing]。
- 若使用 SPDX License List 以外的自訂授權，兩邊都應使用 `LicenseRef-*` 形式；REUSE 規範要求不在 SPDX License List 中的授權使用 `LicenseRef-[idstring]`，而 PEP 639 的範例也允許 `LicenseRef-Proprietary` 等表達式[^reuse-spec][^pypa-licensing]。

### `LICENSE` 與 `LICENSES/`：不衝突，而是互補

許多 Python 專案會在根目錄放 `LICENSE`，而 REUSE 要求的是 `LICENSES/` 目錄。這兩者可以並存：

- REUSE 規範明確指出，`LICENSE`、`LICENCE`、`COPYING` 等檔案會被 REUSE 忽略，可用於符合其他標準或工具慣例[^reuse-spec]。
- REUSE FAQ 也建議，即使只有單一授權，仍應建立 `LICENSES/` 目錄，以免未來引入不同授權的程式碼時混淆；同時可保留 `LICENSE` 或 `COPYING`[^reuse-faq]。
- PEP 639 的 `license-files` 可以同時包含 `LICENSE` 與 `LICENSES/*`；例如：

```toml
[project]
license = "MIT"
license-files = ["LICENSE", "LICENSES/*"]
```

這樣的設定會讓 sdist 包含根目錄 `LICENSE` 與 `LICENSES/` 下的授權全文，wheel 則會在 `.dist-info/licenses/` 中保留相同相對路徑結構[^pep639]。如果專案沒有根目錄 `LICENSE`，可只列 `license-files = ["LICENSES/*"]`；若只想在散布物中放一份主要授權，也可只列 `license-files = ["LICENSE"]`，但這樣 wheel 就不會附帶 `LICENSES/` 中其他授權全文，需自行確認符合散布需求。

### `pyproject.toml` 本身也必須有 REUSE 標頭

REUSE 的 Covered Files 是「除例外以外的所有檔案」，`pyproject.toml` 不在例外清單中（例外包含 `LICENSES/`、`LICENSE`/`COPYING`、`REUSE.toml`、`.reuse/`、VCS 忽略檔案、symlink、零位元組檔案與 SPDX 文件等）[^reuse-spec]。因此 `pyproject.toml` 必須有註解標頭。TOML 使用 `#` 註解，可直接寫成：

```toml
# SPDX-FileCopyrightText: 2026 Your Name <you@example.com>
#
# SPDX-License-Identifier: MIT

[project]
name = "your-package"
version = "0.1.0"
description = "Example package"
license = "MIT"
license-files = ["LICENSE", "LICENSES/*"]
```

若 `pyproject.toml` 由多人共同持有著作權，應逐行列出多個 `SPDX-FileCopyrightText`；REUSE 規範要求一個以上的 Copyright Notice，且建議使用 `SPDX-FileCopyrightText`[^reuse-spec]。也可以使用 `reuse annotate --copyright="Your Name" --license=MIT pyproject.toml` 自動加入標頭；`reuse annotate` 會依副檔名選擇註解樣式，並支援 `--merge-copyrights`、`--skip-existing`、`--recursive` 等選項[^reuse-annotate]。

### 建議工作流程

1. **決定授權並下載全文**：例如 `reuse download MIT` 會在 `LICENSES/` 建立 `MIT.txt`[^reuse-readme]。
2. **為所有檔案加上標頭**：包含 `pyproject.toml`、Python 原始碼、文件、設定檔等；不可註解的二進位檔改用 `<檔名>.license` 或 `REUSE.toml` 批次宣告[^reuse-spec][^reuse-annotate]。
3. **設定 PEP 639 欄位**：在 `pyproject.toml` 的 `[project]` 使用 SPDX 字串作為 `license`，並以 `license-files` 明確列出 `LICENSE` 與 `LICENSES/*`[^pep639]。
4. **驗證逐檔合規**：執行 `reuse lint`；輸出應顯示專案符合 REUSE Specification 3.3[^reuse-readme]。
5. **驗證散布物**：建置 sdist 與 wheel，確認 sdist 中含有 `License-File` 所列檔案，且 wheel 的 `.dist-info/licenses/` 含有相同相對路徑結構[^pep639]。
6. **在 CI 把關**：可透過 pre-commit 的 `reuse` 或 `reuse-lint-file` hook，或直接在 CI 執行 `reuse lint`[^precommit]。

範例 `.pre-commit-config.yaml`：

```yaml
repos:
  - repo: https://codeberg.org/fsfe/reuse-tool
    rev: v6.3.0
    hooks:
      - id: reuse
```

### 各 Python 建置後端的 PEP 639 支援

截至本報告查閱時間，主要後端已支援 PEP 639 的 `license` 字串與 `license-files` 欄位，但版本門檻與細節不同：

- **Setuptools**：自 77.0.0 起支援 PEP 639；`license` 接受 SPDX 字串，`license-files` 支援 glob；舊式 `license = {text = ...}` 或 `{file = ...}` 已被標示為棄用，建議在 `[build-system]` 要求 `setuptools>=77`[^setuptools-migration][^setuptools-config]。
- **Hatchling**：支援 SPDX 表達式字串與 `license-files` 陣列；早期版本曾要求非標準的 `license-files.globs` 表格形式，後續版本已改為接受 PEP 639 的陣列形式[^hatch][^hatch-issue]。
- **Poetry**：2.x 系列支援 PEP 639 的 `license` 表達式與 `license-files`；其文件也列出省略時的預設探索 pattern，但因為各後端預設不同，仍建議顯式設定[^poetry]。
- **Flit**：`flit_core` 3.12 起支援複合 SPDX 表達式（包含 `AND`、`OR`、`WITH`）；早期版本僅驗證單一識別碼[^flit]。
- **uv**：`uv_build` 後端支援 `license` 與 `license-files`，會將授權檔複製到 `.dist-info/licenses/`[^uv]。

實務上，若專案使用 `license-files = ["LICENSE", "LICENSES/*"]`，就不必依賴後端的預設 glob 行為；PEP 639 規範本身也允許後端在欄位省略時自行決定，因此顯式宣告最不易產生跨後端差異[^pypa-spec]。

具體來說，依 2026-12-25 查閱的各後端原始碼與文件：

- **Setuptools** 在 `license-files` 省略時的預設 pattern 為 `['LICEN[CS]E*', 'COPYING*', 'NOTICE*', 'AUTHORS*']`，不包含 `LICENSES/**/*`[^setuptools-config][^setuptools-source]。因此只放 `LICENSES/MIT.txt` 而未顯式設定 `license-files`，授權檔不會被打包進去。
- **Hatchling** 的預設 pattern 同樣是 `['LICEN[CS]E*', 'COPYING*', 'NOTICE*', 'AUTHORS*']`，也不包含 `LICENSES/**/*`[^hatch-source]。
- **uv_build** 在 `license-files` 省略時不會回退到任何預設 glob，`license_files` 會是空陣列；只有顯式設定 `license-files` 才會走 glob 掃描路徑[^uv-source]。
- **Setuptools** 針對 `license = {text = ...}`、`license = {file = ...}` 與 `tool.setuptools.license-files` 會發出 `SetuptoolsDeprecationWarning`，並標示 2027-02-18 的移除期限[^setuptools-migration][^setuptools-apply]。

這表示對 REUSE 專案而言，`license-files = ["LICENSE", "LICENSES/*"]` 不只是風格選項，而是確保 `LICENSES/` 的授權全文被正確納入散布物的關鍵設定。

## 常見陷阱與注意事項

- **不要把 Python 套件層級表達式當成逐檔授權的替代品**：PEP 639 只處理套件中繼資料與散布物中的授權檔，不處理逐檔授權聲明[^pep639]。若只寫 `license = "MIT"` 而原始碼缺少 REUSE 標頭，`reuse lint` 仍會失敗[^reuse-spec]。
- **`reuse lint` 不會檢查 `pyproject.toml` 的 PEP 639 欄位**：依 `reuse-tool` 原始碼與 issue 搜尋結果，`reuse lint` 檢查的是逐檔 Licensing Information、`LICENSES/` 檔案是否存在與是否有未使用授權等，並未讀取 `[project].license` 或 `license-files` 來做一致性比對[^reuse-src][^reuse-issues]。因此 `license = "MIT"` 與檔案標頭寫 `GPL-3.0-or-later` 的矛盾，需要靠人工審查或自訂 CI 腳本補強。
- **`LICENSES/` 不能放其他檔案**：REUSE 要求 `LICENSES/` 只包含授權全文，且每個檔案都必須對應專案中實際使用的授權；放入 README、設定檔或未使用的授權都會造成 lint 失敗[^reuse-spec]。
- **`license-files` 的 glob 不能匹配不到檔案**：PEP 639 要求任何 pattern 若匹配零個檔案，工具必須報錯；新增 `LICENSES/*` 時要確認目錄中已有授權檔，或使用 `reuse download` 建立[^pep639]。
- **避免使用舊式 `license` 表格語法**：`license = {file = "LICENSE"}` 是 PEP 621 的形式，已被 PEP 639 取代；Setuptools 等後端會發出棄用的警告[^pep621][^setuptools-migration]。
- **License classifiers 與 PEP 639**：PEP 639 讓 `License-Expression` 成為主要宣告方式，並將傳統 `License :: OSI Approved :: ...` classifiers 標示為棄用；新專案應以 SPDX 表達式為主[^pep639]。
- **二進位檔與不可註解檔案**：REUSE 允許以 `<原檔名>.license` 鄰近檔宣告；若同時存在檔案內標頭與 `.license` 檔，`.license` 的內容優先[^reuse-spec]。這類檔案也應納入授權檔散布策略的考量。
- **`REUSE.toml` 不是授權全文**：它只是批次宣告檔案層級的 Licensing Information，不能用來取代 `LICENSES/` 中的授權全文[^reuse-spec]。
- **`LICENSE` 被 REUSE 忽略，但 `pyproject.toml` 可能仍需要它**：若其他工具或套件平台期待根目錄 `LICENSE`，可保留該檔；這不會影響 REUSE 合規，且 PEP 639 的 `license-files` 可將其納入散布物[^reuse-spec][^pep639]。

## 檢核清單

使用 `pyproject.toml` 與 REUSE 搭配時，建議確認以下項目：

- [ ] `[project].license` 使用 SPDX License Expression 字串，而非舊式 `{text/file}` 表格[^pep639]。
- [ ] `[project].license-files` 明確包含根目錄 `LICENSE` 與/或 `LICENSES/*`[^pep639]。
- [ ] `LICENSES/` 中每個檔案的檔名都是 `<SPDX-ID>.txt`（或適當副檔名），且內容為純文字[^reuse-spec]。
- [ ] 每個被散布的檔案（含 `pyproject.toml`）都有 `SPDX-FileCopyrightText` 與 `SPDX-License-Identifier`，或由 `.license` 檔、`REUSE.toml` 涵蓋[^reuse-spec]。
- [ ] `pyproject.toml` 的套件層級 SPDX 表達式與逐檔標頭的實際授權一致，特別是 vendored、雙授權、自訂授權的情境[^pep639][^reuse-spec]。
- [ ] `reuse lint` 通過[^reuse-readme]。
- [ ] 建置 sdist 與 wheel 後，確認 `License-File` 與 `.dist-info/licenses/` 的內容符合預期[^pep639]。
- [ ] CI / pre-commit 已設定 `reuse lint`[^precommit]。

## 限制與批判性來源評析

本主題的主要第一手來源是 PEP 639、PEP 621、REUSE Specification 3.3、REUSE FAQ、REUSE 工具文件，以及 Python Packaging User Guide；這些來源具有規範性或官方性質，且版本可追溯，可信度高[^pep639][^pep621][^reuse-spec][^reuse-faq][^pypa-spec]。本報告採用的是這些來源的公開版本，而非二手部落格摘要。

需要留意的是：

- **規範與工具行為可能有時間差**：REUSE 3.3 與 `reuse-tool` 6.3.0 是不同版本的產物；`reuse lint` 不檢查 PEP 639 欄位一事，是依目前 `reuse-tool` 原始碼與 issue 搜尋結果判定的實作現況，並非 REUSE 規範的明文規定[^reuse-src][^reuse-issues]。未來版本若加入解析 `pyproject.toml` 的功能，結論可能需要更新。
- **Python Packaging User Guide 與各後端文件屬於持續更新的活文件**：本報告引用時標註擷取日期；實際採用時應重新確認最新版本與支援矩陣[^pypa-spec][^setuptools-migration][^hatch][^poetry][^flit][^uv]。
- **GitHub 星數是動態指標**：本報告記錄的 603 顆星是 2026-12-25 的查詢結果，且 GitHub 倉庫是 Codeberg 主要倉庫的鏡像[^reuse-github]。星數僅作為專案能見度的粗略參考，不代表規範本身的重要性；REUSE 規範由 FSFE 維護，且被多個開源專案與工具採用。
- **`reuse-tool` 的預設行為仍可能受環境設定影響**：例如 `.gitignore`、VCS、submodule 與 Meson subproject 的處理都會影響 Covered Files 的判定；在導入前應以實際專案執行 `reuse lint` 驗證[^reuse-spec]。

## 參考文獻

[^pep639]: The PEP 639 Authors. (2024). *PEP 639 – Improving license clarity with better package metadata*. Python Enhancement Proposals. https://peps.python.org/pep-0639/

[^pep621]: Python Software Foundation. (2020). *PEP 621 – Storing project metadata in pyproject.toml*. Python Enhancement Proposals. https://peps.python.org/pep-0621/

[^pypa-spec]: Python Packaging Authority. (n.d.). *pyproject.toml specification*. Python Packaging User Guide. Retrieved 2026-12-25, from https://packaging.python.org/en/latest/specifications/pyproject-toml/

[^pypa-glob]: Python Packaging Authority. (n.d.). *Glob patterns*. Python Packaging User Guide. Retrieved 2026-12-25, from https://packaging.python.org/en/latest/specifications/glob-patterns/

[^pypa-licensing]: Python Packaging Authority. (n.d.). *Licensing examples and user scenarios*. Python Packaging User Guide. Retrieved 2026-12-25, from https://packaging.python.org/en/latest/guides/licensing-examples-and-user-scenarios/

[^reuse-spec]: REUSE. (2024-11-14). *REUSE specification – Version 3.3*. https://reuse.software/spec-3.3/

[^reuse-faq]: Free Software Foundation Europe. (n.d.). *Frequently asked questions*. REUSE. Retrieved 2026-12-25, from https://reuse.software/faq/

[^reuse-readme]: Free Software Foundation Europe. (n.d.). *reuse-tool documentation* (Version 6.3.0). https://reuse.readthedocs.io/en/v6.3.0/

[^reuse-annotate]: Free Software Foundation Europe. (n.d.). *reuse annotate* (Version 6.3.0). https://reuse.readthedocs.io/en/v6.3.0/man/reuse-annotate.html

[^reuse-pypi]: Free Software Foundation Europe. (2026-10-30). *reuse 6.3.0*. PyPI. https://pypi.org/project/reuse/6.3.0/

[^reuse-github]: Free Software Foundation Europe. (n.d.). *fsfe/reuse-tool* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/fsfe/reuse-tool

[^reuse-src]: Free Software Foundation Europe. (n.d.). *src/reuse/project.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/fsfe/reuse-tool/blob/main/src/reuse/project.py

[^reuse-issues]: Free Software Foundation Europe. (n.d.). *Issues matching "PEP 639"*. GitHub. Retrieved 2026-12-25, from https://github.com/fsfe/reuse-tool/issues?q=is%3Aissue+PEP+639

[^setuptools-migration]: Setuptools. (n.d.). *License migration guide*. Setuptools documentation. Retrieved 2026-12-25, from https://setuptools.pypa.io/en/latest/userguide/license_migration.html

[^setuptools-config]: Setuptools. (n.d.). *pyproject.toml configuration*. Setuptools documentation. Retrieved 2026-12-25, from https://setuptools.pypa.io/en/latest/userguide/pyproject_config.html

[^setuptools-source]: Setuptools. (n.d.). *setuptools/dist.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/pypa/setuptools/blob/main/setuptools/dist.py

[^setuptools-apply]: Setuptools. (n.d.). *setuptools/config/_apply_pyprojecttoml.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/pypa/setuptools/blob/main/setuptools/config/_apply_pyprojecttoml.py

[^hatch-source]: Hatch. (n.d.). *backend/src/hatchling/metadata/core.py* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/pypa/hatch/blob/master/backend/src/hatchling/metadata/core.py

[^uv-source]: Astral. (n.d.). *crates/uv-build-backend/src/metadata.rs* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/astral-sh/uv/blob/main/crates/uv-build-backend/src/metadata.rs

[^hatch]: Hatch. (n.d.). *Metadata*. Hatch documentation. Retrieved 2026-12-25, from https://hatch.pypa.io/latest/config/metadata/

[^hatch-issue]: Hatch. (n.d.). *PEP 639 license-files support · Issue #1715*. GitHub. Retrieved 2026-12-25, from https://github.com/pypa/hatch/issues/1715

[^poetry]: Poetry. (n.d.). *The pyproject.toml file*. Poetry documentation. Retrieved 2026-12-25, from https://python-poetry.org/docs/pyproject/

[^flit]: Python Packaging Authority. (n.d.). *Composite SPDX license expression support · Issue #723*. GitHub. Retrieved 2026-12-25, from https://github.com/pypa/flit/issues/723

[^uv]: Astral. (n.d.). *Build backend*. uv documentation. Retrieved 2026-12-25, from https://docs.astral.sh/uv/concepts/build-backend/

[^precommit]: Free Software Foundation Europe. (n.d.). *Run as pre-commit hook* (Version 6.3.0). https://reuse.readthedocs.io/en/v6.3.0/readme.html#run-as-pre-commit-hook
