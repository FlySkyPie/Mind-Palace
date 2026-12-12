# Greyhole 專案背景調查：歷史、團隊、資金與社群

> 本報告為獨立文件，不需任何先前的對話或背景知識。報告調查的對象是開源專案 **Greyhole**，其原始碼託管於 GitHub 的 [`gboudreau/Greyhole`](https://github.com/gboudreau/Greyhole)。所有事實均標註註腳來源，並以改良式 APA 格式（ISO 8601 日期）引用。

## 1. 摘要

Greyhole 是一套以 **PHP 撰寫、搭配 Samba VFS 模組（以 C 撰寫）** 的儲存池（storage pool）軟體。它的用途是把多顆硬碟（容量、介面不拘）「串接」成單一邏輯儲存空間，並可針對每個共享資料夾設定「保留幾份副本」以達到檔案層級的容錯[^repo][^site]。

調查重點結論如下：

- **性質**：個人獨立開發的開源專案，**沒有公司實體、沒有創投（VC）、沒有商業化背後的組織**[^site][^aboutme]。
- **作者／團隊**：由 **Guillaume Boudreau**（GitHub 帳號 `gboudreau`）一人發起並長期主導，1,278 次提交中他個人貢獻約 1,216 次[^contrib]。
- **起源**：最早可追溯至 **2009 年 12 月 16 日** 的首次提交，最初架在 Google Code（SVN），2011 年 5 月 15 日才在 GitHub 建立鏡像倉庫[^commits][^ghapi]。
- **資金**：僅接受 **PayPal 自由捐贈**，無 Patreon、無 GitHub Sponsors 訂閱方案[^site]。
- **社群**：以 **GitHub Issues / Discussions / Wiki** 為主要據點；早期曾有 FreshDesk 客服、GetSatisfaction、IRC（#greyhole）、Twitter 等管道，部分已失效[^site][^wayback]。
- **人氣**：截至 2026 年，GitHub 約 **284 顆星**、36 個 fork、17 個 watcher[^ghapi]。
- **與 Amahi 的關係**：Greyhole 被 Linux 家用伺服器平台 **Amahi** 選為預設的儲存池技術，但 Greyhole **並非為 Amahi 而寫**，而是獨立開發後再整合[^amahiwiki]。

---

## 2. 這個專案在做什麼

官方 README 的定義是：

> Greyhole uses Samba to create a storage pool of all your available hard drives, and allows you to create redundant copies of the files you store.[^repo]

具體而言，Greyhole 具備三項核心特性[^site][^repo]：

1. **JBOD 串接**：把不同容量、不同介面（內接、USB、e-SATA、甚至掛載進來的遠端檔案系統）的硬碟合併成一個儲存池，池的容量等於所有硬碟剩餘空間的總和。
2. **逐共享的冗餘**：可針對每個 Samba 共享資料夾設定 `num_copies`（保留幾份），每一份副本存在不同硬碟上，以防單碟故障造成資料遺失。
3. **檔案可輕易還原**：所有副本都是「一般可見的檔案」，不需要特殊硬體或軟體，把任何一顆硬碟拔下來接到別的機器就能直接讀取。

官方同時明確列出「**它不是什麼**」（non-features）[^site]：

- **不是遠端備份的替代品**：若檔案從共享中被刪除，所有副本都會一併被刪。
- **不是 RAID-1 的替代品**：硬碟故障後，部分檔案可能暫時消失，直到 Greyhole 重新找到副本。
- **不適合大量小檔案或頻繁變動的大檔案**（例如正在下載的 torrent）。

技術組成上，主要語言為 **PHP（約 68 萬位元組）**、其次為 **C（約 34 萬位元組，即 Samba VFS 模組）**，另有 Shell、JavaScript 等；採用 **MySQL/MariaDB** 記錄檔案副本位置[^lang][^howitworks]。

```mermaid
flowchart LR
    C["Samba 用戶端"] --> S["Samba 伺服器<br/>(載入 Greyhole VFS 模組)"]
    S --> LZ["Landing Zone<br/>(檔案先落地)"]
    LZ --> D["Greyhole Daemon (PHP)"]
    D --> DB[("MySQL / MariaDB<br/>檔案副本索引")]
    D --> H1["硬碟 1"]
    D --> H2["硬碟 2"]
    D --> H3["硬碟 N"]
    CRON["cron 定期 fsck"] --> D
```

---

## 3. 歷史與演進

### 3.1 起源：回應 Windows Home Server 的退場

Greyhole 的誕生與 **Microsoft 在 Windows Home Server「Vail」版本中停用 Drive Extender** 功能密切相關。Greyhole 的 Wiki 甚至專門設有「如何從 WHS Drive Extender 遷移過來」的說明頁，顯示它被定位為 WHS 使用者失去 Drive Extender 後的替代方案[^whs]。專案最早可追溯至 **2009 年 12 月 16 日** 的第一次提交，當時的提交訊息顯示原始碼位於 Google Code 的 SVN 倉庫（`greyhole.googlecode.com/svn/trunk`）[^commits]。

### 3.2 時間軸

```mermaid
timeline
    title Greyhole 專案時間軸
    2009-12-16 : 首次提交（Google Code / SVN）
    2010-11 : Windows Home Server 停用 Drive Extender
    2010-12-16 : greyhole.net 最早網頁存檔（版本 0.9.x）
    2011-03 : 最早可下載版本 0.9.1（Fedora RPM）
    2011-05-15 : GitHub 倉庫建立（自 SVN 匯入歷史）
    2013 : 官網由 w3layouts 改版
    2014-01 : GitHub Release v0.9.41
    2024-01 : v0.15.21（修復平行複製、擁有權等）
    2026-10-16 : v0.15.30（支援 Samba 4.23–4.25）
```

- **2009-12-16**：首次提交[^commits]。
- **2010-12-16 greyhole.net 最早存檔**：頁尾為「© 2010 Guillaume Boudreau」，當時原始碼指向 Google Code，社群支援指向 GetSatisfaction，並列出 IRC（#greyhole @ FreeNode）、Twitter（@greyholeapp）與 Fundry 募資平台[^wayback]。
- **2011-03**：最早可下載版本為 **0.9.1**，提供 Fedora 12–14 的 RPM（i386、x86_64、ARMv5tel）與 tarball[^wayback2]。
- **2011-05-15**：GitHub 倉庫（`gboudreau/Greyhole`）建立，完整匯入 SVN 歷史[^ghapi]。
- **2014-01-20**：GitHub Releases 上最早可見的版本為 **v0.9.41**[^releases]。
- **2026-10-16**：最新版本為 **v0.15.30**，新增對 **Samba 4.23–4.25** 的支援，並改以專屬 Docker 映像建置 VFS 模組，以提升 Ubuntu/Debian 的相容性[^releases]。最近一次推送約在 2026-10-22[^ghapi]。

### 3.3 分支與維護狀況

專案**沒有正式移交（handover）**，Guillaume Boudreau 至今仍是唯一擁有者與主要維護者[^contrib]。GitHub 上存在兩個以貢獻為目的的分支：

- **`jkrehm/Greyhole`**（2026-05-22 建立）：該貢獻者亦曾向上游提交 PR，並在 v0.15.28 的更新中被列名[^contrib][^releases]。
- **`PhilJung/Greyhole`**（2025-08-25 建立）：貢獻了 Samba 4.22 的 VFS 模組支援[^contrib][^releases]。

這些分支屬於貢獻性質，並未與主線分歧[^contrib]。

---

## 4. 團隊與關鍵人物

Greyhole 幾乎是「一人專案」。累計 1,278 次提交中，作者本人佔約 **1,216 次**；其餘為零星貢獻者，多數只有 1–16 次提交[^contrib]。主要貢獻者如下[^contrib]：

| 貢獻者 | 提交次數 |
|---|---|
| gboudreau（Guillaume Boudreau） | 1,216 |
| Unplanted6505 | 16 |
| Sparticuz | 12 |
| vena | 7 |
| zarmstrong | 4 |
| ebinans | 4 |
| janecker | 2 |
| 其他（jkrehm、jult、panthar、tylerstraub、akartmann、fsironman、karakal、zefie 等） | 各 1 |
| PhilJung（於 v0.15.26 提供 Samba 4.22 VFS 模組） | 見版本說明 |

### 4.1 Guillaume Boudreau（專案作者）

- **GitHub**：`gboudreau`（ID 370329，2009 年加入，追蹤者約 107 人）[^ghprofile]。
- **所在地**：加拿大魁北克省蒙特婁（出生於 Sept-Îles）[^aboutme]。
- **學歷**：蒙特婁理工學院（École Polytechnique de Montréal）軟體工程學位（2002）[^aboutme]。
- **現職**：蒙特婁軟體公司 **Netlift** 的技術長（CTO）[^aboutme]。
- **個人網站／部落格**：[pommepause.com](https://www.pommepause.com)，其座右銘為「I code because I got itches to scratch.」[^ghprofile][^pommepause]。
- **其他知名開源作品**[^ghprofile]：
  - `XBMCnfoMoviesImporter.bundle`（Python，約 708★）與 `XBMCnfoTVImporter.bundle`（Python，約 387★）：Plex 媒體代理。
  - `nest-api`（PHP，約 298★）：Nest 恆溫器非官方 API。
  - `nissan-connect-php`、`ws-api-python`（Wealthsimple）、`certbot-heroku`、`sabconnectplusplus`、`easymalt`（自助理財工具）、`samba-greyhole-docker`（Greyhole 的 Docker 打包）等。

值得一提的是，他在部落格文章〈The Case of the Dying Hard Drive That Flipped Bits〉中，描述了自己診斷一顆「位元翻轉」的故障硬碟（每次讀取 `0x10` 數值遞減）的過程，這正是啟發他打造硬碟冗餘方案的動機之一[^pommepause]。

---

## 5. 公司、創投與資金

### 5.1 沒有公司、沒有創投

Greyhole **沒有背後的商業實體**。官網頁尾僅以個人名義署名「© 2011-2014 Guillaume Boudreau」，專案從未法人化，也未曾接受創投投資[^site]。這是一個典型的「開發者個人為解決自身痛點而寫」的專案。

### 5.2 資金來源：僅 PayPal 捐贈

- 官網設有「Donate」區塊，僅提供 **PayPal 捐贈**（hosted button）連結：`https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=PQWHEND8E3CKW`[^site]。
- GitHub 倉庫頁面雖顯示「Sponsor this project」，但**未設定任何 GitHub Sponsors 方案**，亦無 Patreon 等訂閱式贊助[^ghapi]。
- 2010 年早期版本曾列出 **Fundry**（已停止服務的群眾募資／功能認捐平台），屬早期嘗試[^wayback]。

```mermaid
flowchart TD
    G["Greyhole 資金結構"] --> N["無公司實體"]
    G --> N2["無創投 (VC)"]
    G --> D["自願性捐贈"]
    D --> P["PayPal（現行）"]
    D --> F["Fundry（早期，已停止）"]
    G --> S["GitHub Sponsors：未設定"]
```

---

## 6. 社群與支援管道

Greyhole 的社群管道演變如下[^site][^wayback]：

| 管道 | 連結 | 狀態 |
|---|---|---|
| GitHub Issues | github.com/gboudreau/Greyhole/issues | 現行，主要問題回報處 |
| GitHub Discussions | github.com/gboudreau/Greyhole/discussions | 現行（約 2020-12 起），社群問答 |
| GitHub Wiki | github.com/gboudreau/Greyhole/wiki | 現行，主要文件／FAQ |
| FreshDesk 客服 | greyhole.freshdesk.com | 已失效（404） |
| 官網 | www.greyhole.net | 現行，單頁式介紹與下載 |
| Twitter | @greyholeapp | 早期，用於公告 |
| Facebook | /greyholeapp | 早期社群頁 |
| IRC | #greyhole @ FreeNode | 早期 |
| GetSatisfaction | 早期社群問答 | 已停止 |

**觀察**：本專案沒有官方論壇、郵件論壇或 Discord／Slack，社群互動高度集中在 GitHub 平台本身；早期的第三方客服與 IRC 管道大多已停用[^site][^wayback]。

### 6.1 與 Amahi 的整合（社群生態的關鍵一環）

**Amahi**（[amahi.org](https://www.amahi.org)）是一套以 Fedora／Ubuntu 為基礎的 Linux 家用伺服器平台（又稱 HDA, Home Digital Assistant），提供檔案共享、媒體服務、DHCP/DNS 與一鍵安裝應用等功能[^amahiwiki]。Amahi 的官方 Wiki 明確指出：

> Greyhole is Amahi's Storage pooling technology of choice.[^amahiwiki]

同時也強調其獨立性：

> Greyhole was designed independently of Amahi, however, with feedback and great work, the Greyhole team made it suitable for integration with Amahi.[^amahiwiki]

換言之，**Greyhole 不是為 Amahi 而寫，而是獨立開發後被 Amahi 採用為預設的儲存池技術**，Amahi 甚至在控制台（Setup → Shares → Storage Pool）提供圖形化的 Greyhole 管理介面，並有專屬的「Greyhole UI」應用（Amahi 7+）[^amahiwiki]。由於 Amahi 使用者眾多，Greyhole 的 Issue 追蹤中也不乏與 Amahi 相關的權限與設定問題（例如 2011 年的 Issue #27 即提到「許多 Amahi 使用者依賴 Greyhole」）[^issue27]。

---

## 7. GitHub 專案數據

以下數據取自 GitHub API 與專案頁面[^ghapi][^repo]：

| 指標 | 數值 |
|---|---|
| 星數（Stars） | 約 284 |
| Fork 數 | 36 |
| Watcher 數 | 17 |
| 未關閉議題（Open Issues） | 42 |
| 累計提交（Commits） | 1,278 |
| 授權 | GNU GPL-3.0 |
| 主要語言 | PHP（其次 C） |
| 倉庫建立日 | 2011-05-15 |
| 最新版本 | v0.15.30（2026-10-16） |
| 最新推送 | 約 2026-10-22 |
| Topics | linux, php, prevent-data-loss, redundant-copies, samba, storage-pool |

> **星數脈絡說明**：約 284 顆星雖遠低於主流大型專案，但 Greyhole 屬於**小眾市場**（Linux 家用伺服器儲存池），同類工具（如 SnapRAID、mergerfs）本身也非高星專案。以此利基定位而言，仍屬該領域中具代表性的老牌專案，且**仍在持續維護**（最新版本發布於 2026 年）[^ghapi]。

---

## 8. 社群評價、痛點與替代方案比較

> **資料侷限聲明**：Greyhole 屬小眾專案，第三方媒體報導與獨立評測稀少。以下評價主要彙整自**官方網站的「Non-Features」說明**、**官方 Wiki**，以及**同類工具官方網站**的技術定位對照。本報告**未逐條回溯特定 GitHub Issue 編號**，凡屬社群軼聞性質者已在文中標明。

### 8.1 使用者正面評價

- **檔案可輕易還原**是最受好評的特性：只要把池中任一硬碟拆下、接到其他機器，即可看到完整檔案與目錄結構[^site]。
- **可混合任意容量與介面的硬碟**做 JBOD 串接，對家用情境很友善[^site]。
- **專案仍在維護**：2026 年仍有新版本發布，主要跟進 Samba 版本相容性[^releases]。

### 8.2 官方明列的痛點與限制

官方網站以「Non-Features」專節明確列出使用限制[^site]：

1. **不適合大量小檔案**：官方形容以 Greyhole 儲存大量小檔案為 “not a good idea”，處理開銷過大[^site]。
2. **不適合頻繁變動的大檔案**：例如正在下載的 torrent，會造成頻繁的複製動作，建議先放在池外[^site]。
3. **不是遠端備份的替代品**：檔案刪除後所有副本都會被刪，無法對抗誤刪或勒索軟體[^site]。
4. **不是 RAID-1 的替代品**：硬碟故障後部分檔案可能暫時消失，直到 Greyhole 重建副本[^site]。
5. **無完整性校驗**：Greyhole 以「檔案副本」提供冗餘，但不像 ZFS／SnapRAID 具備 checksum 式的位元腐化偵測[^howitworks][^snapcompare]。
6. **不自動平衡**：新增硬碟後需手動觸發再平衡（`greyhole --balance`），官方 Wiki 有說明[^howitworks]。

### 8.3 與替代方案比較

Greyhole 常被拿來與 homelab／資料囤積（DataHoarder）社群的常見方案比較[^snapcompare][^mergerfs]：

| 特性 | Greyhole | SnapRAID | mergerfs | Unraid | ZFS |
|---|---|---|---|---|---|
| 冗餘方式 | 逐共享檔案副本 | 同位元（snapshot 式） | 無（僅 union fs） | 同位元（即時） | RAID-Z（即時） |
| 混合硬碟容量 | 可 | 可 | 可 | 可 | 否（建議同容量） |
| 使用既有資料碟 | 可 | 可 | 可 | 否（需格式化） | 否 |
| 完整性校驗（防 bitrot） | 無 | 有 | 無 | 外掛提供 | 有（Fletcher4） |
| 效能 | 中等（Samba VFS 開銷） | 佳 | 極佳（FUSE） | 佳 | 中高 |
| 小檔案 | 差 | 可 | 可 | 可 | 可 |
| 授權 | GPLv3（免費） | GPLv3（免費） | ISC（免費） | 專有（付費） | CDDL（免費） |
| 社群規模 | 小（約 284★） | 大 | 大 | 商業級 | 極大 |

**重點差異**[^snapcompare][^mergerfs]：

- **對比 SnapRAID**：SnapRAID 以同位元提供保護並具完整性校驗（可偵測 bitrot）；Greyhole 以檔案副本提供冗餘，但無完整性校驗。
- **對比 mergerfs**：mergerfs 僅是 union 檔案系統，完全不提供冗餘（常與 SnapRAID 搭配）；Greyhole 則同時提供「池化 + 冗餘」。
- **對比 Unraid / ZFS**：兩者功能更完整、生態更大，ZFS 更具備即時同位元、校驗、快照等；Greyhole 相對陽春。

**趨勢觀察**：由於本報告未能取得足夠具公信力的第三方評測與量化比較數據可交叉佐證，關於「使用者的實際採用趨勢」不宜下定論。可確定的是，Greyhole 在功能定位上較適合「檔案大、不常變動、設定後就不管」的媒體儲存情境[^site][^snapcompare]。

---

## 9. 綜合分析與觀察

1. **典型的「單人長青專案」**：由一位開發者自 2009 年維護至今（逾 17 年），沒有公司、沒有創投，靠個人熱情與少量捐贈支撐[^site][^contrib]。這解釋了它的優點（方向專注、不受商業壓力）與風險（**巴士因子（bus factor）極低**，專案高度依賴單一維護者）[^contrib]。
2. **需求驅動的起源**：它回應的是 Microsoft 停用 WHS Drive Extender 留下的市場空缺，瞄準「一般家用伺服器使用者想彈性擴充硬碟、又不想碰 RAID 複雜度」的需求[^whs]。
3. **生態靠整合而非行銷**：Greyhole 缺乏官方論壇與行銷，其能見度很大程度來自 **Amahi** 採用為預設儲存池方案[^amahiwiki]。
4. **維護仍活躍**：2024 至 2026 年間持續有新版本，主要工作是**跟上 Samba 版本演進**（VFS 模組需隨 Samba ABI 更新），顯示專案的核心挑戰在於「與 Samba 生態的相容性維護」，而非功能擴張[^releases]。

---

## 10. 資料來源可信度反思

- **一級來源（高可信）**：官方 GitHub 倉庫、GitHub API 統計數據、官方網站 greyhole.net、以及 Internet Archive 的網頁存檔。這些由專案維護者直接發布或由平台自動記錄，最為可靠[^repo][^ghapi][^site][^wayback]。
- **二級來源（中可信）**：Amahi 官方 Wiki 對整合關係的描述具權威性，但它對「Greyhole team」的措辭較模糊，本報告因此以「Greyhole 主要仍由 Guillaume Boudreau 主導、與 Amahi 為整合關係」的方式保守陳述[^amahiwiki]。
- **時間點與時效性**：GitHub 的星數、fork 數等為動態數據，係擷取當下快照；不同時間查詢會有落差。此外，部分早期管道（FreshDesk、GetSatisfaction、IRC）已失效，僅能透過網頁存檔佐證[^wayback]。
- **未完全查證處**：關於專案「確切創始日期」存在兩種說法，一為 2009-12-16 的首次提交[^commits]，一為 2010 年底的公開網站出現[^wayback]；本報告以程式碼首次提交為技術起點、以網站存檔為對外公開時點，兩者並陳。
- **來源偏誤**：由於本專案社群資料稀少，缺乏第三方媒體報導或獨立訪談可交叉佐證其動機與歷史細節，部分敘述（如靈感來源）主要來自作者本人的部落格，屬自述性質，讀者宜留意其立場[^pommepause]。

---

## 11. 參考文獻

[^repo]: Boudreau, G. (n.d.). *Greyhole: Greyhole uses Samba to create a storage pool of all your available hard drives*. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole

[^ghapi]: GitHub. (n.d.). *gboudreau/Greyhole* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/gboudreau/Greyhole

[^site]: Greyhole. (n.d.). *Greyhole — JBOD storage pool for your Samba server*. Retrieved 2026-12-11, from https://www.greyhole.net/

[^commits]: Boudreau, G. (2009, December 16). *Initial directory structure* [Commit]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/commits/master

[^contrib]: GitHub. (n.d.). *Contributors to gboudreau/Greyhole*. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/graphs/contributors

[^releases]: Boudreau, G. (n.d.). *Releases: gboudreau/Greyhole*. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/releases

[^lang]: GitHub. (n.d.). *Languages: gboudreau/Greyhole* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/gboudreau/Greyhole/languages

[^howitworks]: Boudreau, G. (n.d.). *How Greyhole works*. GitHub Wiki. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/HowGreyholeWorks

[^whs]: Boudreau, G. (n.d.). *Migrate from WHS*. GitHub Wiki. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/MigrateFromWHS

[^issue27]: sabatech. (2011, July 24). *Issue #27* [Issue]. GitHub. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/issues/27

[^aboutme]: Boudreau, G. (n.d.). *Guillaume Boudreau*. about.me. Retrieved 2026-12-11, from https://about.me/guillaume.boudreau

[^ghprofile]: GitHub. (n.d.). *gboudreau*. Retrieved 2026-12-11, from https://github.com/gboudreau

[^pommepause]: Boudreau, G. (n.d.). *The case of the dying hard drive that flipped bits*. Pomme Pause. Retrieved 2026-12-11, from https://www.pommepause.com/blog/

[^amahiwiki]: Amahi. (n.d.). *Greyhole*. Amahi Wiki. Retrieved 2026-12-11, from https://wiki.amahi.org/index.php/Greyhole

[^wayback]: Internet Archive. (2010, December 16). *Greyhole* [Web archive]. Retrieved 2026-12-11, from https://web.archive.org/web/20101216075102/http://www.greyhole.net/

[^wayback2]: Internet Archive. (2011, March 2). *Greyhole — Download* [Web archive]. Retrieved 2026-12-11, from https://web.archive.org/web/20110302083430/http://www.greyhole.net/download/

[^snapcompare]: SnapRAID. (n.d.). *SnapRAID: A backup program for disk arrays*. Retrieved 2026-12-11, from https://www.snapraid.it/

[^mergerfs]: mergerfs. (n.d.). *mergerfs — a featureful union filesystem*. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs
