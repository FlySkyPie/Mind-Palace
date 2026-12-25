# CACHEDIR.TAG 快取目錄標記檔

## 摘要

`CACHEDIR.TAG` 是一種以單純文字檔標記「此目錄內容為可重建的快取資料」的跨平台慣例，由 Bryan Ford 於 2004 年提出，屬於 *Cache Directory Tagging Specification*（快取目錄標記規格）。備份、封存與同步工具只要辨識目錄中的這個檔案，就能在未經額外設定的情況下自動略過整個快取子樹，避免將可重新產生的資料備份起來[^spec]。

規格目前版本為 0.6（2019-11-04 修訂），但其核心形式自 2004 年以來幾乎未變：一個名為 `CACHEDIR.TAG` 的一般檔案，開頭 43 個位元組必須是固定 ASCII 簽章 `Signature: 8a477f597d28d172789f06886806bc55`[^spec]。

## 規格內容

### 檔案名稱與簽章

- 檔名固定為 `CACHEDIR.TAG`，不含路徑；11 個字元的名稱相容於早期 POSIX 14 字元與 MS-DOS 8.3 檔名限制[^spec]。
- 該檔案**必須**是一般檔案（ordinary file），不能是符號連結或目錄[^spec]。
- 檔案**前 43 個位元組（octets）**必須是完全相同的 ASCII 標頭字串[^spec]：

```text
Signature: 8a477f597d28d172789f06886806bc55
```

- 大小寫敏感：`Signature` 的 `S` 為大寫，十六進位字元為小寫；`S` 之前不得有任何空白或字元；冒號後恰好一個 ASCII 空白（十進位 32）[^spec]。
- 標頭字串之後不必緊接 LF 或 CR/LF；也就是說，只含這 43 個位元組、沒有任何換行的檔案也是有效標記[^spec]。
- 簽章中的十六進位值是字串 `.IsCacheDirectory` 的 MD5 雜湊值；該字串也是這個檔案最初規劃的名稱。規格說明此值「恰好」是該字串的 MD5[^spec]。
- 標頭之後的內容目前未強制規定，但應為 UTF-8 純文字；以 `#` 開頭的行應被視為註解[^spec]。

規格建議的檔案範例如下[^spec]：

```text
Signature: 8a477f597d28d172789f06886806bc55
# This file is a cache directory tag created by (application name).
# For information about cache directory tags, see:
#	http://www.brynosaurus.com/cachedir/
```

### 對「建立者」（應用程式）的規則

依規格[^spec]：

1. 應用程式應把 `CACHEDIR.TAG` 放在「整個子樹都是快取資料」的**最上層目錄**，例如瀏覽器的 `.../Cache/` 目錄。
2. 該檔案必須是一般檔案，且前 43 個位元組必須符合上述簽章。
3. 若快取目錄被刪除後重新建立，應用程式應重新產生標記檔。
4. 建議在檔案中加入註解，說明是哪個應用程式建立的，並指向規格網址。

### 對「取用者」（備份／封存工具）的規則

依規格[^spec]：

1. 具有內建支援的工具，在把某個 `CACHEDIR.TAG` 當成有效標記之前，**強烈建議**先驗證它是正規檔案，且確實含有那 43 位元的標頭。
2. 標記代表的是**整個目錄子樹**：目錄本身及其所有子目錄、內容都視為快取。
3. 工具可自動排除被標記的目錄；但規格強調標記只是**提示（hint）**，不是「什麼該備份、什麼不該備份」的最終決定，管理員應能覆寫。
4. 備份軟體至少應告知使用者哪些目錄因快取而未被納入。
5. 規格自 0.5 版起加入〈安全考量〉，提醒備份軟體應維護「已認可的快取目錄」清單，不要盲目信任新出現的標記，以免攻擊者插入 `CACHEDIR.TAG` 導致重要資料被排除在備份之外[^spec]。

## 運作方式

```mermaid
flowchart LR
    App["應用程式<br/>（例如建置工具、快取管理員）"] -->|寫入 CACHEDIR.TAG| Dir["快取目錄"]
    Dir -->|目錄掃描| Tool["備份／封存／同步工具"]
    Tool -->|驗證 43 位元組簽章| Check{"簽章正確？"}
    Check -->|是| Skip["略過整個子樹<br/>（或依選項保留標記檔）"]
    Check -->|否| Treat["視為一般目錄處理"]
```

標記的作用範圍是目錄層級，無法針對單一檔案選擇性標記；這是規格刻意維持的簡潔設計[^spec]。

## 採用情況

### 規格本身列出的採用者

規格頁面列出了已知支援的應用程式與封存工具[^spec]：

| 類別 | 項目 | 備註 |
|---|---|---|
| 建立標記的應用程式 | BZFlag | 2004-07-24 起 |
| 建立標記的應用程式 | libdvdcss | 2004-08-12 起 |
| 建立標記的應用程式 | VLC | 2004-10-27 起 |
| 建立標記的應用程式 | WWWOFFLE | 2006-02-05 起 |
| 封存工具 | tar | 透過 `--exclude-caches` 選項 |
| 需以 shell 技巧支援 | cpio、rsync、DAR | 規格稱這些工具可透過 shell 手法處理 |
| 曾正面回應的開發者 | Mozilla、Galeon、OpenOffice.org、ccache | 規格列為「正面回應」，非必然已實作 |

### GNU tar 的支援選項

GNU tar 提供三個與快取目錄標記相關的選項[^tar]：

| 選項 | 行為（依手冊敘述） |
|---|---|
| `--exclude-caches` | 排除含 `CACHEDIR.TAG` 之目錄的內容，但保留標記檔本身；手冊明訂 `CACHEDIR.TAG` 必須是一般檔案且內容以那 43 個字元開頭 |
| `--exclude-caches-all` | 排除含 `CACHEDIR.TAG` 的目錄以及該檔案本身 |
| `--exclude-caches-under` | 排除含 `CACHEDIR.TAG` 之目錄下的所有內容 |

### 近代工具生態

規格頁面上的清單是 2004～2006 年間的記錄，之後有許多工具自行加入支援；以下為近年可查證的例子：

- **restic**：備份時可用 `--exclude-caches`，排除含 `CACHEDIR.TAG` 之目錄的內容，但保留 `CACHEDIR.TAG` 檔本身[^restic]。這屬於「取用者」端。
- **Gradle**：自 8.1 版起提供 `MarkingStrategy.CACHEDIR_TAG`，用 `CACHEDIR.TAG` 檔標記快取目錄[^gradle]。這屬於「建立者」端。
- **uv**（Python 套件管理器）：維護者說明 uv 已會在其快取目錄加入 `CACHEDIR.TAG`，並在後續變更中讓建立的 virtualenv 也帶有標記，以便被備份工具略過[^uv-issue][^uv-commit]。
- **Cargo**（Rust 建置工具）：會在建置產物目錄 `target/` 建立 `CACHEDIR.TAG`；曾有多項邊界情況的錯誤回報（例如目錄已存在時未建立、`target/package` 未建立），後者已於 PR 修正，理由正是避免 macOS Time Machine 等備份系統把 `target/package` 納入備份[^cargo-issue][^cargo-pr]。
- **sccache**（Mozilla 的編譯快取）：2026 年 11 月有需求提出後，已合併讓磁碟快取目錄帶上 `CACHEDIR.TAG` 的變更[^sccache]。
- **plocate / updatedb**：查閱 Debian 手冊頁，`updatedb` 只提供 `PRUNEFS`、`PRUNENAMES`、`PRUNEPATHS`、`PRUNE_BIND_MOUNTS` 等排除機制，並未提到 `CACHEDIR.TAG`，因此目前不能視為原生支援[^plocate]。不過 `PRUNEPATHS` 仍可手動把特定快取目錄排除。

### 需保留態度的說法

- 有搜尋結果稱 **pip** 會在快取目錄寫入 `CACHEDIR.TAG`；但查閱 pip 官方快取文件，內容只說明 `~/.cache/pip`（或 `XDG_CACHE_HOME/pip`）的位置與快取行為，未提及 `CACHEDIR.TAG`[^pip]。因此本報告不將其列為已確認的採用者；若要確認應直接檢查實際安裝環境的 `~/.cache/pip/CACHEDIR.TAG`。
- 第一份搜尋摘要曾稱 **plocate** 使用 `CACHEDIR.TAG`，與手冊頁查證結果不符；本報告以手冊頁為準[^plocate]。

## 優點與限制

### 優點

- **極簡、可攜**：只需要一個一般文字檔，不依賴檔案系統擴充屬性（xattr）或特定 API，可在多數檔案系統與跨平台環境運作[^spec]。
- **不會誤刪資料**：規格明確要求工具把標記視為提示而非最終決定，並提醒使用者；它不是清理機制，也不鼓勵工具依檔案年齡自動刪除快取[^spec]。
- **對備份工具友善**：`tar`、`restic` 等工具可直接以選項套用，不需逐一設定排除路徑[^tar][^restic]。

### 限制與注意事項

1. **僅目錄層級**：整個子樹都被標記為快取，不能只標記目錄中的某些檔案[^spec]。
2. **簽章錯誤時默默失效**：若簽章大小寫、空格或位元組數出錯，取用工具無法辨識，但通常不會發出錯誤；建立標記後可用 `tar --exclude-caches` 實測確認[^spec][^tar]。
3. **安全風險（標記注入）**：攻擊者可在重要目錄放置偽造的 `CACHEDIR.TAG`，使備份工具略過該目錄；規格 0.5 版起建議工具維持認可清單並告知使用者[^spec]。
4. **快取目錄重建時需重建標記**：若應用程式把目錄連同標記一起刪掉，就必須重新寫入[^spec]。
5. **沒有標準化的到期或優先度欄位**：規格目前沒有讓應用程式宣告「可於 N 天後刪除」之類中繼資料的欄位[^spec]。
6. **並非普遍採用**：仍有不少常見應用程式不會建立此標記；實際支援情況需查各工具文件[^spec][^pip]。

## 實用範例

建立標記檔：

```sh
printf 'Signature: 8a477f597d28d172789f06886806bc55\n# This file is a cache directory tag.\n# For information, see https://bford.info/cachedir/\n' > /path/to/cache/CACHEDIR.TAG
```

以 GNU tar 備份時排除快取內容（保留標記檔本身）：

```sh
tar -czf backup.tar.gz --exclude-caches /home/user
```

以 restic 備份時套用快取排除：

```sh
restic backup --exclude-caches /home/user
```

## 參考文獻

[^spec]: Ford, B. (2019-11-04). *Cache directory tagging specification* (Version 0.6). https://bford.info/cachedir/
[^tar]: Kerrisk, M. (n.d.). *tar(1) — Linux manual page*. Retrieved 2026-12-25, from https://man7.org/linux/man-pages/man1/tar.1.html
[^restic]: restic. (n.d.). *Backing up*. Retrieved 2026-12-25, from https://restic.readthedocs.io/en/latest/040_backup.html
[^gradle]: Gradle. (n.d.). *MarkingStrategy.CACHEDIR_TAG*. Retrieved 2026-12-25, from https://docs.gradle.org/current/kotlin-dsl/gradle/org.gradle.api.cache/-marking-strategy/-c-a-c-h-e-d-i-r_-t-a-g.html
[^uv-issue]: astral-sh. (2024-02-18). *uv cache should use CACHEDIR.TAG* [Issue #1648]. GitHub. Retrieved 2026-12-25, from https://github.com/astral-sh/uv/issues/1648
[^uv-commit]: astral-sh. (2024). *Mark virtualenvs with CACHEDIR.TAG* [Commit 5cdc6de]. GitHub. Retrieved 2026-12-25, from https://github.com/astral-sh/uv/commit/5cdc6de4a972c2835b5dfd0f504b228aa896b3e7
[^cargo-issue]: rust-lang. (n.d.). *CACHEDIR.TAG is not created if the target already exists* [Issue #12441]. GitHub. Retrieved 2026-12-25, from https://github.com/rust-lang/cargo/issues/12441
[^cargo-pr]: rust-lang. (2025-11-23). *Create CACHEDIR.TAG in target/package* [Pull request #16272]. GitHub. Retrieved 2026-12-25, from https://github.com/rust-lang/cargo/pull/16272
[^sccache]: mozilla. (2026-11-01). *Suggestion: tag the cache directory using CACHEDIR.TAG* [Issue #2975]. GitHub. Retrieved 2026-12-25, from https://github.com/mozilla/sccache/issues/2975
[^plocate]: Debian Project. (n.d.). *updatedb.conf(5) — plocate manual page*. Retrieved 2026-12-25, from https://manpages.debian.org/unstable/plocate/updatedb.conf.5.en.html
[^pip]: Python Packaging Authority. (n.d.). *Caching*. Retrieved 2026-12-25, from https://pip.pypa.io/en/stable/topics/caching/
