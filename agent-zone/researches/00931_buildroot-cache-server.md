# Buildroot 生態系是否存在「快取伺服器 (cache server)」概念？

## 摘要

Buildroot 是一套用於產生嵌入式 Linux 根檔案系統 (root filesystem) 的建置系統。對於「Buildroot 是否有快取伺服器概念」這個問題，答案是**部分有、部分沒有**：

- **有**：Buildroot 官方支援**下載來源快取 (download cache)** 與**編譯器快取 (compiler cache)** 兩種機制，並可透過 `BR2_PRIMARY_SITE` 指向一台本機或遠端的 HTTP/SCP 伺服器，實務上即可當作「來源快取伺服器」使用。
- **沒有**：Buildroot **官方刻意不提供**等同於 Yocto/OpenEmbedded 的 `sstate-cache`（共享狀態快取）或二進位套件快取 (binary package cache) 的機制。此為專案設計哲學上的明確決定。
- **第三方**：有一個由 Amarula Solutions 維護的 **非官方** sstate-cache 分支，嘗試把 Yocto 式的共享狀態快取帶進 Buildroot，但**尚未上游合併**，GitHub 星數為 0。

值得注意的是，**「cache server」這個詞彙本身並未出現在 Buildroot 的官方文件或原始碼中**[^phrase]。Buildroot 使用的是「download location」、「mirror」、「compiler cache」等措辭。

---

## 1. Buildroot 是什麼

Buildroot 是一套簡單、高效且易於使用的工具，用於透過交叉編譯 (cross-compilation) 產生嵌入式 Linux 系統[^br-home]。其核心目標是「產生完整的根檔案系統映像 (root filesystem image)」，這也是它名稱的由來[^br-why]。

因為 Buildroot 採用「一次建置、產生完整映像」的模式，其快取策略也圍繞著這個哲學設計。以下逐一說明它實際具備的快取機制。

---

## 2. 機制一：下載來源快取 (`BR2_DL_DIR`)

Buildroot 所下載的各種原始碼壓縮檔 (tarball)，全部儲存在 `BR2_DL_DIR` 所指定的目錄中，預設為 `dl` 目錄[^dl-loc]。

官方手冊指出：

> 「Buildroot 下載的各種 tarball 都儲存在 `BR2_DL_DIR`，預設為 `dl` 目錄。…如果你維護多棵 Buildroot 原始碼樹，最好有一個共享的下載位置。這可以透過將 `BR2_DL_DIR` 環境變數指向某個目錄來達成。」[^dl-loc]

這是一個**本機目錄層級的快取**。它本身不是伺服器，但可透過 NFS 或符號連結在多個建置環境間共享。要點如下：

| 項目 | 說明 |
|---|---|
| 組態選項 | `BR2_DL_DIR`（字串，預設 `$(TOPDIR)/dl`） |
| 環境變數 | `BR2_DL_DIR`（會覆寫 `.config` 中的設定） |
| 快取內容 | 原始碼 tarball、git clone 等 |
| 是否為伺服器 | 否，為本機目錄 |

---

## 3. 機制二：下載鏡像與主要站台 (`BR2_PRIMARY_SITE` / `BR2_BACKUP_SITE`)

這是 Buildroot 最接近「快取伺服器」的官方功能。在 `Config.in` 的「Mirrors and Download locations」選單下，有兩個關鍵選項[^config-in]：

- **`BR2_PRIMARY_SITE`**（主要下載站台）：若設定此選項，Buildroot 會**優先**從此站台下載套件原始碼，找不到時才回退到預設位置。
- **`BR2_BACKUP_SITE`**（備援下載站台，預設 `https://sources.buildroot.net`）：若正常位置失敗，則回退到此站台。
- **`BR2_PRIMARY_SITE_ONLY`**（僅允許主要站台）：啟用後只從主要站台下載，完全跳過套件官方位置與備援站台。

下載優先順序如下[^config-in]：

| 順序 | 來源 | 條件 |
|---|---|---|
| 1 | `BR2_PRIMARY_SITE` | 若已設定 |
| 2 | 套件官方上游 URL | 除非啟用 `BR2_PRIMARY_SITE_ONLY` |
| 3 | `BR2_BACKUP_SITE`（預設 `https://sources.buildroot.net`） | 除非啟用 `BR2_PRIMARY_SITE_ONLY` |

`BR2_PRIMARY_SITE` 支援三種 URI 協定[^pkg-download]：

- `http://` / `ftp://`（透過 wget），例如 `http://my-cache-server.example.com/sources`
- `file://`（本機檔案系統），例如 `file:///path/to/shared/downloads`
- `scp://`（遠端複製），例如 `scp://user@build-server:/path/to/downloads`

因此，實務上只要在區域網路內架設一台 nginx，預先放入所有 tarball，並將 `BR2_PRIMARY_SITE` 指向該伺服器，就能構成一個**來源快取伺服器**。這在離線 (air-gapped) 建置或需要重現性 (reproducibility) 的情境特別有用，因為上游 tarball 消失也不會中斷建置[^pkg-download]。

下圖說明 Buildroot 的下載來源選擇流程：

```mermaid
flowchart TD
    A[開始下載套件原始碼] --> B{BR2_PRIMARY_SITE 是否設定?}
    B -- 是 --> C[嘗試主要站台]
    C --> D{找到檔案?}
    D -- 是 --> E[下載成功]
    D -- 否 --> F{BR2_PRIMARY_SITE_ONLY?}
    B -- 否 --> F
    F -- 是 --> G[建置失敗]
    F -- 否 --> H[嘗試套件官方上游 URL]
    H --> I{找到檔案?}
    I -- 是 --> E
    I -- 否 --> J[嘗試 BR2_BACKUP_SITE\n預設 sources.buildroot.net]
    J --> K{找到檔案?}
    K -- 是 --> E
    K -- 否 --> G
```

---

## 4. 機制三：編譯器快取 (`ccache`)

Buildroot 原生整合了 `ccache` 編譯器快取[^ccache]。ccache 儲存每次編譯所產生的目的檔 (object file)，當同一原始碼檔以相同編譯器與相同參數再次編譯時，可跳過編譯直接使用既有目的檔，藉此加速「幾乎相同」的重複建置[^ccache]。

相關組態選項如下[^ccache]：

| 組態選項 | 類型 | 預設值 | 說明 |
|---|---|---|---|
| `BR2_CCACHE` | bool | n | 啟用編譯器快取 |
| `BR2_CCACHE_DIR` | string | `$HOME/.buildroot-ccache` | 編譯器快取位置 |
| `BR2_CCACHE_INITIAL_SETUP` | string | 空 | 傳入 ccache 的初始設定，例如 `--max-size=5G` |
| `BR2_CCACHE_USE_BASEDIR` | bool | y | 使用相對路徑，讓快取可跨不同輸出目錄重用 |

官方手冊指出，快取預設位於輸出目錄之外，因此可被不同的 Buildroot 建置共用[^ccache]：

> 「快取位於 `BR2_CCACHE_DIR` 組態選項所定義的目錄，預設為 `$HOME/.buildroot-ccache`。此預設位置在 Buildroot 輸出目錄之外，因此可被不同的 Buildroot 建置共用。」[^ccache]

此外，Buildroot 也提供 `make ccache-stats`（顯示快取統計）與 `make CCACHE_OPTIONS="..." ccache-options`（通用 ccache 命令傳遞）等 make 目標[^ccache]。

### 4.1 ccache 本身的遠端儲存 (remote storage)

值得注意的是，ccache 本身（與 Buildroot 無關）**確實支援遠端/共享快取儲存**，這才是最接近「編譯快取伺服器」的東西。

ccache 的遠端儲存設定鍵演進如下[^ccache-manual][^ccache-rn]：

| 設定鍵 (檔案) | 環境變數 | 引入版本 | 備註 |
|---|---|---|---|
| `secondary_storage` | `CCACHE_SECONDARY_STORAGE` | ccache 4.4 (2021-08-19) | 原始名稱 |
| `remote_storage` | `CCACHE_REMOTE_STORAGE` | ccache 4.7 (2022-09-04) | 重新命名，舊名仍可作為已棄用別名 |
| `remote_only` | `CCACHE_REMOTE_ONLY` | ccache 4.7 | 停用本機快取，僅用遠端 |
| `reshare` | `CCACHE_RESHARE` | ccache 4.4 | 即使本機命中，仍寫入遠端 |

ccache 內建的儲存後端包括[^ccache-manual]：

- **file 後端**：`file:DIRECTORY`，透過網路檔案系統 (NFS 等) 共享快取。
- **HTTP 後端**：`http://HOST[:PORT][/PATH]`，對任何 HTTP 相容伺服器進行 GET/PUT/DELETE。此為**最接近「快取伺服器」**的用法，但官方已標示**棄用**，將於下一個非修補版本移除，建議改用儲存輔助程式 (storage helper)。
- **Redis 後端**：`redis://[[USERNAME:]PASSWORD@]HOST[:PORT][/DBNUMBER]`，同樣已**棄用**。
- **CRSH 後端**：`crsh:IPC_ENDPOINT`，連接既有的儲存輔助程式。

自 ccache 4.13 (2026-03-05) 起，ccache 引入**遠端儲存輔助程式 (remote storage helpers)**，以長駐的本機輔助程式與遠端儲存伺服器通訊[^ccache-helpers]。可用的輔助程式包括 HTTP/HTTPS、Redis（相容 Valkey）與 OCI 物件儲存等[^ccache-helpers]。

**重點**：Buildroot **並未**在 `menuconfig` 中暴露任何 ccache 遠端儲存選項，沒有 `BR2_CCACHE_REMOTE_STORAGE` 之類的組態。若要在 Buildroot 中使用 ccache 遠端儲存，必須手動設定 `CCACHE_REMOTE_STORAGE` 環境變數，或透過 ccache 的系統組態檔[^ccache]。

---

## 5. Buildroot 刻意「沒有」的東西：二進位/sstate 快取

Buildroot 官方手冊在常見問答中明確回答了這個議題。手冊第 11.7 節標題為「為什麼 Buildroot 不產生二進位套件 (.deb、.ipk…)？」[^faq-binary]。

開發團隊的官方立場摘要如下[^faq-binary]：

> 「Buildroot 致力於讓產生根檔案系統變得容易（這也是它名稱的由來）。這是我們想讓 Buildroot 擅長的事：建置根檔案系統。」[^faq-binary]

> 「Buildroot 不是要用來當作一套發行版（或者說發行版產生器）。大多數 Buildroot 開發者認為這不是我們該追求的目標。我們相信有其他更適合產生發行版的工具，例如 Open Embedded 或 OpenWRT。」[^faq-binary]

> 「**我們相信對大多數嵌入式 Linux 系統而言，二進位套件並非必要，而且可能有害。**當使用二進位套件時，意味著系統可以部分升級，這會產生大量可能的套件版本組合，必須在對嵌入式裝置進行升級前全部測試過。」[^faq-binary]

手冊在「如何加速建置流程？」一節列出的建議中，包含使用預建外部工具鏈、使用 ccache、只重建關心的套件、避免虛擬機與 NFS、使用 SSD 與大量 RAM、以及實驗頂層平行建置等，但**完全沒有提及任何二進位/sstate 快取**[^faq-speed]。**「sstate」一詞在整份 Buildroot 手冊中並不出現**[^faq-binary]。

這與 Yocto/OpenEmbedded 形成鮮明對比。Yocto 提供 `SSTATE_DIR`（共享狀態快取，可架設為快取伺服器）與二進位套件來源 (package feed)，讓團隊能共享建置產物、避免重複編譯[^faq-binary]。Buildroot 則選擇不做這件事。

| 快取概念 | 上游 Buildroot 是否支援 | 組態選項 | Yocto 對應 |
|---|---|---|---|
| 編譯器快取 | 是（ccache） | `BR2_CCACHE` 等 | 部分對應 |
| 下載來源快取 | 是 | `BR2_DL_DIR` | Yocto 的 `DL_DIR` |
| 下載鏡像/快取伺服器 | 是 | `BR2_PRIMARY_SITE`、`BR2_BACKUP_SITE` | Yocto 的 `PREMIRRORS` |
| 二進位套件快取 | 否 | 無 | Yocto 的 `SSTATE_DIR`、`PACKAGE_CLASSES` |
| sstate 共享狀態快取 | 否（非上游） | `BR2_SSTATE_CACHE`（僅 Amarula 分支） | Yocto 的 `SSTATE_DIR` |

---

## 6. 第三方方案：Amarula Solutions 的 sstate-cache 分支

若確實需要 Yocto 式的共享狀態快取，有一個**非官方**的第三方方案：Amarula Solutions 維護的 `buildroot-sstate-cache` 儲存庫[^amarula-gh]。

該儲存庫本身就是官方 Buildroot 的 fork（鏡像），其中包含約十多個自訂 commit（由 Amarula Solutions 的 Michael Trimarchi 於 2026-07-19 提交），新增了 sstate 快取功能[^amarula-gh]。其運作方式包括[^amarula-doc]：

- 由 `.mk` 檔、修補檔、原始碼 tarball、依賴雜湊以及 31 個 Buildroot `.config` 關鍵前綴，計算出各套件的 SHA256 狀態簽章。
- 將安裝產物快取為壓縮 tarball。
- 快取命中時，跳過下載、解壓、修補、設定與建置。
- 使用 OverlayFS 在安裝階段進行原子性擷取。
- 處理 RPATH 重定位，讓快取可跨不同輸出目錄移植。

它新增的組態選項為[^amarula-doc]：

| 組態選項 | 類型 | 預設值 | 說明 |
|---|---|---|---|
| `BR2_SSTATE_CACHE` | bool | n | 啟用 sstate 快取 |
| `BR2_SSTATE_CACHE_DIR` | string | `$HOME/.buildroot-sstate-cache` | sstate 快取位置（雜湊存於 `hashes/` 子目錄） |

**現狀與可信度評估**：

- GitHub 星數：**0**[^amarula-gh]。
- 自訂 commit 全部集中在 2026-07-19 一天內完成，之後無新的 sstate 相關 commit[^amarula-gh]。
- 查詢 2026 年 7 月至 11 月的官方 Buildroot 郵遞論壇存檔，**未發現**任何關於將 sstate/二進位快取上游化的討論或修補系列[^amarula-gh]。
- 因此，此功能目前僅存在於 Amarula 的下游分支，屬公司專有努力，**尚未進入上游 Buildroot**。

由於星數極低且無上游發展跡象，此方案目前僅適合對該公司技術有直接信任關係、或願意自行維護分支的使用者。

---

## 7. 結論與實務建議

回到原始問題：「Buildroot 生態系是否有『快取伺服器』概念？」

**直接回答**：

1. **詞彙上**：Buildroot 官方文件與原始碼中**不存在**「cache server」這個詞[^phrase]。
2. **功能上**：
   - 若指的是**來源/下載快取伺服器**：**有**。使用 `BR2_PRIMARY_SITE` 指向本機/遠端 HTTP、SCP 或 `file://` 位置即可實現，`BR2_PRIMARY_SITE_ONLY` 可鎖定為僅使用該快取[^config-in]。
   - 若指的是**共享目錄式下載快取**：**有**。使用 `BR2_DL_DIR` 環境變數指向共享目錄[^dl-loc]。
   - 若指的是**編譯快取伺服器**：**部分有**。Buildroot 整合了 ccache，但只暴露本機目錄選項；ccache 自身的遠端儲存（HTTP/Redis 等）功能未被 Buildroot 包裝，需手動設定[^ccache][^ccache-manual]。
   - 若指的是**二進位/sstate 快取伺服器**（Yocto 的 `SSTATE_DIR` 對應物）：**官方沒有，且是刻意不做的設計決定**[^faq-binary]。非官方則有 Amarula 的分支，但星數為 0 且未上游化[^amarula-gh]。

**實務建議**（依需求選擇）：

| 需求情境 | 建議做法 |
|---|---|
| 多台機器重複下載相同原始碼 | 架設 HTTP 伺服器 + 設定 `BR2_PRIMARY_SITE`，或共享 `BR2_DL_DIR` |
| 離線/隔離網路建置 | `BR2_PRIMARY_SITE` + `BR2_PRIMARY_SITE_ONLY=y` |
| 加速重複編譯 | 啟用 `BR2_CCACHE=y`；若需跨機器共享，手動設定 ccache 遠端儲存 |
| 需要真正的二進位/sstate 快取 | 考慮改用 Yocto/OpenEmbedded，或評估 Amarula 分支（但需自行承擔維護風險） |

---

## 參考文獻

[^br-home]: Buildroot. (n.d.). *Buildroot - Making Embedded Linux Easy*. Retrieved 2026-12-11, from https://buildroot.org/

[^br-why]: Buildroot. (n.d.). *Why doesn't Buildroot generate binary packages (.deb, .ipk…)?*. In Buildroot User Manual. Retrieved 2026-12-11, from https://buildroot.org/downloads/manual/manual.html

[^dl-loc]: Buildroot. (n.d.). *Location of downloaded packages*. In Buildroot User Manual. Retrieved 2026-12-11, from https://buildroot.org/downloads/manual/download-location.txt

[^ccache]: Buildroot. (n.d.). *Using ccache in Buildroot*. In Buildroot User Manual. Retrieved 2026-12-11, from https://raw.githubusercontent.com/buildroot/buildroot/master/docs/manual/ccache-support.adoc

[^faq-binary]: Buildroot. (n.d.). *Why doesn't Buildroot generate binary packages (.deb, .ipk…)?* In Buildroot User Manual. Retrieved 2026-12-11, from https://raw.githubusercontent.com/buildroot/buildroot/master/docs/manual/faq-troubleshooting.adoc

[^faq-speed]: Buildroot. (n.d.). *How to speed-up the build process?* In Buildroot User Manual. Retrieved 2026-12-11, from https://raw.githubusercontent.com/buildroot/buildroot/master/docs/manual/faq-troubleshooting.adoc

[^config-in]: Buildroot. (n.d.). *Config.in — Mirrors and Download locations*. Retrieved 2026-12-11, from https://raw.githubusercontent.com/buildroot/buildroot/master/Config.in

[^pkg-download]: Buildroot. (n.d.). *package/pkg-download.mk — DOWNLOAD_URIS logic*. Retrieved 2026-12-11, from https://raw.githubusercontent.com/buildroot/buildroot/master/package/pkg-download.mk

[^phrase]: Buildroot. (n.d.). *Buildroot source repository and documentation* [Search for the phrase "cache server"]. Retrieved 2026-12-11, from https://github.com/buildroot/buildroot

[^ccache-manual]: ccache. (n.d.). *ccache manual — Remote storage backends*. Retrieved 2026-12-11, from https://ccache.dev/manual/latest.html

[^ccache-rn]: ccache. (n.d.). *ccache release notes*. Retrieved 2026-12-11, from https://ccache.dev/releasenotes.html

[^ccache-helpers]: ccache. (n.d.). *ccache storage helpers*. Retrieved 2026-12-11, from https://ccache.dev/storage-helpers.html

[^amarula-gh]: Amarula Solutions. (n.d.). *amarula/buildroot-sstate-cache* [GitHub repository]. Retrieved 2026-12-11, from https://github.com/amarula/buildroot-sstate-cache

[^amarula-doc]: Amarula Solutions. (n.d.). *Buildroot sstate cache*. Retrieved 2026-12-11, from https://www.amarulasolutions.com/docs/articles/buildroot/buildroot-sstate-cache/
