# MOS（Modular Operating System）專案背景調查：以 `mos-nas/mos-releases` 為核心

本報告調查 GitHub 專案 [`mos-nas/mos-releases`](https://github.com/mos-nas/mos-releases) 的整體背景，涵蓋其歷史沿革、主導者與團隊、組織架構、資金來源、商業模式、社群生態與外界評價。所有事實均附上註腳來源，並以改良式 APA 格式（ISO 8601 日期）標示。報告撰寫日期為 2026-12-11。

---

## 1. 一句話摘要

`mos-nas/mos-releases` 是開源作業系統 **MOS（Modular Operating System，模組化作業系統）** 的發行組裝倉庫，由奧地利開發者 **Christoph Hummer（GitHub 帳號 `ich777`）** 個人發起，以 **Devuan** 為基底，主打輕量、無 systemd、無遙測（telemetry）、模組化的家用伺服器與自架（self-hosting）作業系統[^readme][^github-repo]。它並非由創投支持的商業公司營運，而是以捐款（GitHub Sponsors、PayPal）為財務來源的個人開源專案[^sponsors][^impressum]。

---

## 2. 專案基本資料

| 項目 | 內容 |
|---|---|
| 倉庫名稱 | `mos-nas/mos-releases` |
| 描述 | "A Modular Operating System for Servers and Homelabs" |
| 授權 | GNU GPL v3.0（Copyright 2026 Christoph Hummer）[^license] |
| 主要語言 | Shell |
| 星數（Stars） | 約 701[^github-repo] |
| 分支數（Forks） | 約 21[^github-repo] |
| 觀察者（Watchers） | 約 11[^github-repo] |
| 開放議題（Issues） | 約 12[^github-repo] |
| 主題標籤 | `homelab`、`nas`、`server`、`intuitive`、`leightweight`（原文拼字有誤）[^github-repo] |
| 官方網站 | https://mos-official.net[^site] |
| 文件網站 | https://docs.mos-official.net[^docs] |

依 Agent Zone 研究規則，GitHub 專案須揭露星數；本專案約 701 星，屬於「利基但已累積一定關注度」的專案，未達主流專案量級，但在自架／家用伺服器領域具有一定代表性[^readme]。

---

## 3. 歷史沿革

### 3.1 起源

專案 README 明確自述其起點是一項「個人解決方案」，後來才決定公開釋出：

> "This project started as a personal solution, and at some point I decided to release it publicly to see if it resonates with others."[^readme]

根據第三方技術部落格的深度報導，MOS 最初是作者僅有命令列介面（CLI）的個人自用方案，後來應朋友要求加入 REST API，再逐步長出網頁前端（WebUI）[^brightcoding]。這種「個人需求驅動、逐步公開」的發展路徑，是理解本專案規模與成熟度的關鍵。

### 3.2 版本演進時間線

MOS 自 2025 年 9 月開始發布 alpha 版本，2026 年初進入 beta，2026 年中推出首個穩定版。從首次公開釋出到 `0.6.4-stable` 約歷經 15 個月、累積約 64 個版本[^releases]。主要里程碑如下：

```mermaid
timeline
    title MOS 版本演進（節錄）
    2025-09 : 首個 alpha（0.0.1-alpha.8 系列）
    2025-11 : 密集 alpha 迭代（0.0.2x ~ 0.0.4x）
    2026-01 : 進入 beta（0.1.0-beta）
    2026-02 : Linuxiac 等媒體首批報導
    2026-06 : 0.4.x-beta，加入 BTRFS 操作、法文語系
    2026-07-05 : 首個穩定版 0.5.0-stable
    2026-08 : 0.5.5 / 0.5.6-stable（IPv6 DHCP 修正）
    2026-09-01 : 0.5.8-stable（IPv6、rsync daemon）
    2026-10-04 : 0.6.0-stable（bcachefs、VM 安全開機）
    2026-11-19 : 0.6.3-stable（安全性更新）
    2026-12-05 : 0.6.4-stable（最新，Kernel 6.18.66）
```

### 3.3 版本節奏觀察

- **高頻迭代**：穩定版約每 2 至 4 週發布一次，beta 與 alpha 階段更為密集，顯示為少數核心開發者長期高強度投入[^releases]。
- **內容以核心套件升級為主**：每個版本的說明幾乎都包含 Linux 核心（如 6.18.66）、Docker（29.x）、QEMU（11.x）等底層元件版本的更新[^releases]。
- **本地化持續推進**：版本說明中可見中文、法文、西班牙文等語系陸續加入[^releases]。

---

## 4. 主要人物與團隊

### 4.1 主導者：Christoph Hummer（`ich777`）

- **身分**：MOS 專案的主要作者與維護者，同時是 GPL 授權檔案上的著作權人（Copyright 2026 Christoph Hummer）[^license]。
- **所在地**：奧地利 Lunz（Lunz am See，下奧地利邦），時區 UTC+01:00[^ich777-profile]。
- **GitHub**：`github.com/ich777`，約 325 名追蹤者、236 個以上倉庫[^ich777-profile]。
- **Docker Hub**：帳號 `ich777`，維護超過 100 個 Docker 映像檔[^dockerhub]。

### 4.2 在 Unraid 社群的既有聲量

Christoph Hummer 在自架與 NAS 圈並非無名之輩。他是 Unraid 官方論壇上最具影響力的第三方社群開發者之一，長期經營兩個大型支援討論串：

- **Gameserver Dockers 支援串**（2019 年 4 月開串）：約 12,644 則回覆、240 萬次瀏覽[^unraid-gameserver]。
- **Application Dockers 支援串**（2019 年 9 月開串）：約 5,000 則回覆、約 85.8 萬次瀏覽[^unraid-appdocker]。

他維護的容器涵蓋大量遊戲伺服器（Valheim、Palworld、ARK、Rust、Minecraft 等）與應用（jDownloader2、Krusader、TeamSpeak3 等），並貢獻過 Unraid 核心與 NVIDIA 驅動相關外掛（`unraid_kernel`、`unraid-nvidia-driver` 等）[^dockerhub]。換言之，MOS 的作者是「從 Unraid 生態圈內部走出來、自行打造一套 NAS 作業系統」的開發者，這對理解 MOS 的設計取向（尤其是混合硬碟＋容錯的儲存模型）相當重要。

### 4.3 團隊規模與其他貢獻者

MOS 目前實質上接近**單人主導專案**。從版本說明與貢獻紀錄可辨識的其他貢獻者包括：

- `@h0dgep0dge`：IPv6 支援相關貢獻[^releases]。
- `@waazaa-fr`：法文翻譯[^releases]。
- `@spuder`：`/etc/exports` 相關修正[^releases]。
- `@github-actions`：自動化發行流程（非人類貢獻者）[^releases]。

`mos-nas` GitHub 組織**未公開任何成員**，進一步印證其為個人主導、少量外部貢獻者協助的模式[^github-org]。

---

## 5. 組織與法律架構

### 5.1 GitHub 組織 `mos-nas`

- **建立時間**：2026-07-02（UTC）[^github-org]。
- **組織描述**：與倉庫一致，為 "A Modular Operating System for Servers and Homelabs"[^github-org]。
- **地點**：Austria（奧地利）[^github-org]。
- **網站與聯絡**：mos-official.net、`info@mos-official.net`[^github-org]。
- **追蹤者**：約 49 人[^github-org]。
- **公開成員**：無[^github-org]。
- **公司欄位**：未填（none）[^github-org]。

值得注意的是，`mos-nas` 組織建立於 **2026 年 7 月**，但倉庫自 2025 年 9 月就已開始發布版本，顯示組織化（從個人帳號轉為組織帳號）是專案較後期才進行的事[^github-org][^releases]。

### 5.2 是否存在公司實體？

截至本報告撰寫時，**未發現任何營運 MOS 的註冊公司或法人實體**：

- 官方網站 `mos-official.net` 的 Impressum／Legal Notice 區塊（依奧地利 § 5 ECG 應揭露業者資訊）**欄位留空**，未填公司名稱、地址、聯絡方式或法規登記資訊[^impressum]。
- 未發現奧地利的商業登記號（Firmenbuchnummer）或營業稅號（UID）[^impressum]。
- GitHub 組織的「Company」欄位亦為空白[^github-org]。

有第三方人物資料網站將 Christoph Hummer 列為奧地利公司 **Genesis Media OG** 的「Unternehmensinhaber（企業主）」，但該公司與 MOS 專案之間查無直接關聯證據，且該來源頁面已無法存取，可信度有限，僅供參考[^genesis]。

由此可結論：**MOS 是個人開源專案，而非公司化營運的產品**。

---

## 6. 資金與商業模式

### 6.1 沒有創投（VC）資金

綜合所有可查證來源，**未發現任何創投資金、種子輪、機構投資或企業贊助的紀錄**[^impressum][^sponsors][^readme]。專案的財務模式完全建立在自願捐款之上。

### 6.2 捐款管道

| 管道 | 內容 |
|---|---|
| GitHub Sponsors | 月付分級：$2（"Thank you!"）、$5（"Really much appreciated!"）、$10（"Oh wow!"），另提供自訂金額與一次性捐款[^sponsors] |
| PayPal | `paypal.me/chips777`[^ich777-profile] |

截至調查時，GitHub Sponsors 頁面顯示約 **5 位贊助者**（4 位公開、1 位匿名），捐款金額與用途未對外揭露[^sponsors]。

### 6.3 商業模式：完全免費、無付費分級

- README 明確承諾：**不蒐集任何資料、無遙測、無追蹤、無使用回報**[^readme]。
- 專案採 **GPLv3** 授權，無付費版本、無進階功能解鎖[^license]。
- 官方網站**沒有**付費支援階層、沒有訂閱方案；`/donate`、`/support`、`/sponsor` 等路徑皆不存在[^impressum]。
- 唯一的財務誘因是純精神性的感謝訊息與（社群提及的）WebUI 支持者徽章，**不影響任何功能**[^sponsors]。

> 結論：MOS 的資金結構屬於「**開發者自費投入 ＋ 社群小額捐款**」，不存在創投、營利公司或商業化壓力，這也解釋了其設計上對「無遙測、透明、本地控制」的堅持[^readme][^brightcoding]。

---

## 7. 技術定位與產品範疇

### 7.1 核心特性

- **基底系統**：Devuan（去 systemd 化的 Debian 分支）[^readme]。
- **虛擬化與容器**：開箱即支援 Docker、LXC、QEMU[^readme]。
- **儲存**：預設採用 mergerfs（硬碟池化）＋ SnapRAID（快照式容錯），另可選 nonraid、bcachefs 外掛[^readme]。
- **驅動／外掛**：NVIDIA、DVB、備份、ZFS、SR-IOV i915、Google Coral 等[^readme]。
- **介面**：網頁式（WebUI）為主要管理介面，底層以 MOS API＋WebSocket 提供即時更新，並附 Swagger REST API 文件[^readme][^helpnet]。
- **最低需求**：x86_64 CPU、8 GB 記憶體、USB/HDD/SSD/NVMe 儲存、有線網路[^readme]。
- **限制**：預設僅支援 UEFI 開機；ARM（如 Raspberry Pi 類型）支援仍屬實驗性[^readme][^homeserver]。

### 7.2 與其他自架／NAS 系統的定位差異

| 系統 | 基底 | 預設虛擬化 | 儲存模型 | 遙測 | 授權 | 定位 |
|---|---|---|---|---|---|---|
| **MOS** | Devuan（無 systemd） | Docker / LXC / QEMU | mergerfs ＋ SnapRAID | 明確無 | GPLv3 | 輕量通用伺服器 |
| TrueNAS SCALE | Debian | Kubernetes（K3s）/ VM | ZFS | 極少、可選 | 多種（核心開源） | ZFS 優先 NAS |
| OpenMediaVault | Debian | LXC / VM（外掛） | mdadm / ZFS / mergerfs | 極少 | GPLv3 | 傳統 NAS 工作流 |
| Proxmox VE | Debian | LXC / KVM | ZFS / Ceph | 極少 | AGPLv3 | 企業虛擬化 |
| Unraid | 專有（Slackware 系） | Docker / KVM | 專有陣列＋混合硬碟 | 極少 | 專有（付費） | 混合硬碟 NAS |

（上表綜合各來源整理[^brightcoding][^homeserver][^helpnet]）

MOS 的差異化重點在於：**以 Devuan（無 systemd）為底、以通用伺服器而非純 NAS 為目標、且免費開源**[^linuxiac][^homeserver]。

---

## 8. 社群生態

MOS 官方社群管道如下（活躍度以官方公告所述為準）[^site][^impressum]：

| 平台 | 位址／識別 |
|---|---|
| Discord | `discord.com/invite/fcTMbuygTV`[^impressum] |
| Reddit | `r/MOS_official_net`[^impressum] |
| Matrix | `#mos_official:matrix.org`[^impressum] |
| X（Twitter） | `@mos_offi`（約 37 名追蹤者）[^x] |
| GitHub Issues | 官方 bug 回報與功能請求管道[^readme] |

官方 X 帳號曾於 2026-10-15 貼文引導使用者前往 Reddit、Discord 與 Matrix 參與討論，顯示這三者是主要社群聚落[^x]。整體而言，社群規模仍小：GitHub 星數約 701、X 追蹤約 37，屬於新興、尚未形成大型生態系的階段[^github-repo][^x]。

此外，開發者的 YouTube 頻道（`@ich777`）訂閱數極少（約 175），並無大量公關或內容行銷操作[^ich777-profile]。

---

## 9. 外界評價與媒體報導

### 9.1 媒體報導

| 媒體 | 標題（約略） | 日期 | 重點 |
|---|---|---|---|
| Linuxiac | "MOS Is a New Open-Source Server OS Aimed at Homelabs and Self-Hosting" | 約 2026-02 | 定位為通用伺服器 OS，強調與 NAS 優先系統不同；指出仍在初期階段[^linuxiac] |
| Help Net Security | "MOS: Open-source modular OS for servers and homelabs" | 2026-02-16 | 技術總覽：WebUI、mergerfs＋SnapRAID、外掛驅動、Go 通知服務、Token 驗證[^helpnet] |
| Linux Today | "MOS: Open-source Modular OS for Servers and Homelabs" | 2026-03-05 | 轉載／摘要 Help Net Security 內容[^linuxtoday] |
| Bright Coding Blog | "ich777/mos-releases: A Modular OS Built for Self-Hosting" | 2026-09-24 | 最深入的技術評析，附與 TrueNAS / OMV / Proxmox 的比較表[^brightcoding] |
| homeserver.page | "MOS: Free Unraid Alternative with Parity Pools" | 2026-12-08（更新） | 明確定位為 Unraid 的免費替代方案，列出優缺點[^homeserver] |

### 9.2 正面評價

- **免費開源、無遙測、無付費分級**：被一致視為主要優勢[^readme][^homeserver]。
- **Unraid 式混合硬碟容錯在此免費重現**：mergerfs ＋ SnapRAID 的組合被視為殺手級功能[^homeserver]。
- **單一 WebUI 整合儲存、Docker、LXC、VM**：減少管理工具切換成本[^brightcoding]。
- **Devuan（無 systemd）基底**：對重視 init 系統簡潔性的使用者具吸引力[^brightcoding]。
- **作者在 Unraid 社群的既有信譽**：為專案增添可信度[^unraid-gameserver]。

### 9.3 批評與風險

- **極早期、尚未達 1.0**：README 自承「bugs can occur at this stage」[^readme][^homeserver]。
- **ZFS 僅為外掛且無網頁介面**[^homeserver]。
- **ARM／Raspberry Pi 支援為實驗性**，限制低功耗硬體選擇[^homeserver]。
- **無 ISO 安裝檔**：僅提供壓縮的原始映像（`.img.xz`）與 FAT32 ZIP[^releases][^linuxiac]。
- **SnapRAID 為快照式容錯、非即時鏡像**，對頻繁變動的資料不等同 RAID-1[^brightcoding]。
- **生態系與社群規模小**：與 TrueNAS、Unraid、OMV 相比仍有明顯差距[^github-repo][^x]。
- **未入選主流評比**：例如 worldmetrics.org 於 2026-10-12 發布的「Top 10 Best Unraid Alternatives in 2026」中，MOS 未列入前十，反映其仍屬新興專案[^worldmetrics]。
- **法律揭露不完整**：官方網站 Impressum 留空，於奧地利／德國法規下屬不完整揭露[^impressum]。

---

## 10. 綜合結論

1. **性質**：`mos-nas/mos-releases` 是開源作業系統 MOS 的發行組裝倉庫（負責整合核心、rootfs 與驅動，產出可開機映像）[^readme]。
2. **歷史**：2025 年 9 月起以 alpha 釋出，2026 年 7 月推出首個穩定版，至 2026 年 12 月已達 `0.6.4-stable`，迭代極為密集[^releases]。
3. **公司與團隊**：實質為奧地利開發者 Christoph Hummer（`ich777`）的個人專案，GitHub 組織 `mos-nas` 無公開成員，開發者另有 Unraid 社群的高聲量背景[^github-org][^unraid-gameserver]。
4. **創投與資金**：**無創投、無機構資金、無商業實體**；財務來源為 GitHub Sponsors（$2/$5/$10 分級）與 PayPal 捐款，贊助者僅約 5 人[^sponsors][^impressum]。
5. **商業模式**：完全免費、GPLv3、無付費分級、無遙測，明確以社群與捐贈支撐[^readme][^license]。
6. **社群**：以 Discord、Reddit、Matrix 為主，規模尚小但持續成長[^impressum][^x]。
7. **市場定位**：以免費開源之姿複製 Unraid 的混合硬碟容錯模型，並以 Devuan 基底與通用伺服器取向與 TrueNAS、OMV、Proxmox 區隔[^homeserver][^brightcoding]。

---

## 參考文獻

[^readme]: MOS. (n.d.). *A Modular Operating System for Servers and Homelabs* [README]. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-releases

[^github-repo]: GitHub. (n.d.). *mos-nas/mos-releases*. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-releases

[^github-org]: GitHub. (n.d.). *MOS (mos-nas) organization profile* [API data]. Retrieved 2026-12-11, from https://github.com/orgs/mos-nas

[^releases]: GitHub. (n.d.). *Releases - mos-nas/mos-releases*. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-releases/releases

[^license]: Christoph Hummer. (2026). *GNU General Public License v3.0* [LICENSE]. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-releases/blob/master/LICENSE

[^site]: MOS. (n.d.). *MOS - The operating system for your home server*. Retrieved 2026-12-11, from https://mos-official.net

[^impressum]: MOS. (n.d.). *Legal Notice / Impressum*. Retrieved 2026-12-11, from https://mos-official.net/en/

[^sponsors]: GitHub. (n.d.). *Sponsor @ich777*. Retrieved 2026-12-11, from https://github.com/sponsors/ich777

[^ich777-profile]: GitHub. (n.d.). *ich777 (Christoph Hummer)*. Retrieved 2026-12-11, from https://github.com/ich777

[^dockerhub]: Docker Hub. (n.d.). *ich777*. Retrieved 2026-12-11, from https://hub.docker.com/u/ich777

[^unraid-gameserver]: Unraid Forums. (2019, April). *[Support] ich777 - Gameserver Dockers*. Retrieved 2026-12-11, from https://forums.unraid.net/topic/79530-support-ich777-gameserver-dockers/

[^unraid-appdocker]: Unraid Forums. (2019, September). *[Support] ich777 - Application Dockers*. Retrieved 2026-12-11, from https://forums.unraid.net/topic/83786-support-ich777-application-dockers/

[^genesis]: GetProg. (n.d.). *Christoph Hummer profile*. Retrieved 2026-12-11, from https://www.getprog.ai/profile/28066518 (頁面已失效；僅為單一未經證實來源)

[^linuxiac]: Borisov, B. (2026, February). MOS is a new open-source server OS aimed at homelabs and self-hosting. *Linuxiac*. Retrieved 2026-12-11, from https://linuxiac.com/mos-is-a-new-open-source-server-os-aimed-at-homelabs-and-self-hosting/

[^helpnet]: Pogorelec, A. (2026, February 16). MOS: Open-source modular OS for servers and homelabs. *Help Net Security*. Retrieved 2026-12-11, from https://www.helpnetsecurity.com/2026/02/16/mos-open-source-modular-os-servers-homelabs/

[^linuxtoday]: Patterson, J. (2026, March 5). MOS: Open-source modular OS for servers and homelabs. *Linux Today*. Retrieved 2026-12-11, from https://www.linuxtoday.com/blog/mos-open-source-modular-os-for-servers-and-homelabs/

[^brightcoding]: IDBRAHIM, M. (2026, September 24). ich777/mos-releases: A modular OS built for self-hosting. *Bright Coding Blog*. Retrieved 2026-12-11, from https://www.blog.brightcoding.dev/2026/09/24/ich777mos-releases-a-modular-os-built-for-self-hosting

[^homeserver]: homeserver.page. (2026, December 8). *MOS: Free Unraid alternative with parity pools*. Retrieved 2026-12-11, from https://homeserver.page/nas-os/mos

[^x]: MOS [@mos_offi]. (2026, October 15). *For the latest updates and active discussions...* [Post]. X. Retrieved 2026-12-11, from https://x.com/mos_offi

[^worldmetrics]: worldmetrics.org. (2026, October 12). *Top 10 best Unraid alternatives in 2026*. Retrieved 2026-12-11, from https://www.worldmetrics.org/alternatives/unraid/

[^docs]: MOS. (n.d.). *MOS Documentation*. Retrieved 2026-12-11, from https://docs.mos-official.net
