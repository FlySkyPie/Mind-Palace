# NonRAID 的 ARM (Raspberry Pi) 自由開源替代方案研究

## 摘要

NonRAID 是一套在 Linux 上重現 Unraid 式「混合容量硬碟陣列 + 即時同位檢查 (parity)」的開源核心驅動程式，但其核心模組**僅支援 x86_64 架構**，無法在 ARM (aarch64 / Raspberry Pi) 上運作[^nonraid][^nonraid-arm]。因此本報告以「在 ARM64 / Raspberry Pi 上，能達到 NonRAID 效果的 FOSS 替代方案」為主題，系統性整理：

- 為何 NonRAID 無法在 ARM 執行
- 以 **mergerfs + SnapRAID** 為核心的替代堆疊（最主流）
- 提供網頁介面與自動化的周邊工具
- 核心層級的替代品（mdadm / btrfs / OpenZFS）
- 整合式 NAS 作業系統（OpenMediaVault、Rockstor、CasaOS 等）
- 各專案授權、GitHub 星數與 ARM 支援狀態

所有事實均標註來源，並以改良式 APA 格式（ISO 8601 日期）列出參考文獻。

---

## 1. 背景：NonRAID 是什麼、為何與 ARM 有關

### 1.1 NonRAID 簡介

NonRAID 是 Unraid 系統中開源元件 `md_unraid` 核心驅動的**分支 (fork)**，由 Matti Hiljanen（GitHub 帳號 `qvr`）維護，目標是讓 Unraid 式的儲存陣列（可混用不同容量硬碟、具同位檢查保護）能在一般 Linux 發行版上運作，而不需購買商業版 Unraid[^nonraid]。其官方描述為：

> "NonRAID is a fork of the unRAID system's open-source `md_unraid` kernel driver for supported kernels, but targeting primarily Ubuntu LTS releases, and Debian 12/13, enabling UnRAID-style storage arrays with parity protection outside of the commercial UnRAID system."[^nonraid]

重點特性：

- **即時 (real-time) 同位檢查**：直接以核心模組在區塊層 (block level) 運算，寫入資料時同步更新 parity，與 Unraid 行為相同[^nonraid]。
- **僅提供核心驅動 + CLI 工具**：套件分為 `nonraid-dkms`（DKMS 核心模組）與 `nonraid-tools`（`nmdctl` 命令列工具、systemd 服務/計時器、udev 規則）[^nonraid]。
- **搭配 mergerfs 做聚合**：NonRAID 本身不做目錄聚合，官方建議再以 mergerfs 將各資料碟掛載點合併為單一掛載點[^nonraid][^mergerfs-faq]。

性質上，NonRAID 與 SnapRAID **完全不同**：SnapRAID 為「排程式、快照式」同位檢查，而 NonRAID 是「即時、區塊層」同位檢查，理論上更接近 Unraid 即時保護的行為[^nonraid]。

### 1.2 專案基本資料

| 項目 | 內容 |
|---|---|
| 儲存庫 | https://github.com/qvr/nonraid |
| 授權 | GPL-2.0（與 Linux 核心及原始 `md_unraid` 相同）[^nonraid] |
| GitHub 星數 | 約 370 顆（擷取於 2026-12-11）[^nonraid-api] |
| Fork 數 | 約 25[^nonraid-api] |
| 建立時間 | 2025-07-21[^nonraid-api] |
| 最新 DKMS 版本 | v1.4.1（2026-09）[^nonraid] |
| 主要語言 | C（核心模組）、Shell（`nmdctl`）[^nonraid-api] |

### 1.3 支援的核心與發行版

| 核心範圍 | 已測試平台 |
|---|---|
| 6.1 – 6.4 | Debian 12 |
| 6.5 – 6.8 | Ubuntu 24.04 LTS（GA kernel） |
| 6.11 – 7.2 | Ubuntu 26.04 LTS、Ubuntu 24.04 LTS HWE、Debian 13、Arch Linux、Proxmox VE 9 |

核心 6.9 與 6.10 明確不支援[^nonraid]。

### 1.4 關鍵限制：僅支援 x86_64，不支援 ARM

這是本報告的起點。NonRAID 的維護者在 GitHub Discussion #113（2026-04-20）中明確表示：

> "One limitation is that the kernel driver only supports x86 architecture, so it won't work on ARM router boxes for example."[^nonraid-arm]

其他佐證：

- DKMS 驗證輸出範例為 `x86_64: installed`，官方發行版僅提供 amd64 套件[^nonraid]。
- 儲存庫的 `raid6/` 目錄雖含各架構最佳化檔（含 `neon.c`），但核心驅動本身未經 ARM/aarch64 驗證，且 CI 僅在 `ubuntu-latest`（x86_64）執行[^nonraid]。
- GitHub 上以 `arm`、`aarch64`、`arm64`、`raspberry` 搜尋 issues / discussions 皆無相符結果[^nonraid]。

```mermaid
flowchart LR
    A[Unraid 商業版<br/>x86_64 限定] --> B[md_unraid<br/>核心驅動]
    B --> C[NonRAID<br/>qvr/nonraid]
    C -->|編譯/測試| D[x86_64 核心模組]
    C -->|未支援| E[ARM64 / Raspberry Pi]
    D --> F[搭配 mergerfs 聚合<br/>即時 parity]
```

> 圖 1：NonRAID 與 Unraid 的關係及其架構限制。

### 1.5 為何 ARM 使用者需要替代方案

Raspberry Pi 等 ARM64 SBC 具備低功耗、靜音、價格低廉的優勢，常被用作家庭 NAS 或媒體伺服器[^omv-prereq]。然而 NonRAID 無法在這些裝置上執行，因此需要在 ARM 上尋找「聚合 + 備援」的等效 FOSS 組合。以下章節依「核心堆疊 → 網頁/自動化工具 → 核心層級替代 → 整合式 NAS OS」順序整理。

---

## 2. 主要替代堆疊：mergerfs + SnapRAID

在 ARM 上最接近 NonRAID 使用體驗、且社群最廣泛採用的組合，是 **mergerfs（聚合）+ SnapRAID（同位檢查）**。兩者為完全獨立、可自由搭配的軟體[^mergerfs-faq]。

```mermaid
flowchart TB
    subgraph 資料碟 Data Disks
        D1[/disk1/]
        D2[/disk2/]
        D3[/disk3/]
    end
    subgraph 同位碟 Parity
        P1[/parity1/]
    end
    D1 & D2 & D3 --> M[mergerfs<br/>合併為單一掛載點 /mnt/pool]
    D1 & D2 & D3 -. 排程 sync/scrub .-> S[SnapRAID<br/>產生 parity]
    S --> P1
    M --> U[使用者 / SMB / NFS / 容器]
```

> 圖 2：mergerfs 負責聚合、SnapRAID 負責排程式同位檢查的典型架構。

### 2.1 mergerfs（聚合層）

mergerfs 是基於 FUSE 的 union filesystem，可將多個儲存路徑邏輯合併為單一掛載點，是 Linux 上磁碟聚合的事實標準[^mergerfs]。

| 項目 | 內容 |
|---|---|
| 儲存庫 | https://github.com/trapexit/mergerfs |
| 授權 | ISC（寬鬆授權，等同 MIT/BSD）[^mergerfs] |
| GitHub 星數 | 約 6,000 顆[^mergerfs] |
| 最新版本 | v2.42.0（2026-05-08）[^mergerfs] |
| 語言 | C++[^mergerfs] |

**ARM 支援：完全支援。** 專案提供原生 arm64 套件[^mergerfs]：

- Debian（bookworm / bullseye / trixie，arm64）、甚至 riscv64
- Ubuntu（jammy / noble / plucky / questing，arm64）
- 靜態二進位 `mergerfs-2.42.0-static-linux_arm64.tar.gz`
- aarch64 RPM（EL8/9/10、Fedora）
- 可直接 `sudo apt install mergerfs`（Raspberry Pi OS / Debian，版本可能較舊）[^mergerfs-install]

### 2.2 SnapRAID（同位檢查層）

SnapRAID 為磁碟陣列的備份/同位工具，可從最多 6 顆硬碟故障中復原（使用 Reed-Solomon），採「排程式」而非即時運作[^snapraid]。

| 項目 | 內容 |
|---|---|
| 官方網站 | https://www.snapraid.it/ |
| 儲存庫 | https://github.com/amadvance/snapraid |
| 授權 | 官方網站標示 GPLv3[^snapraid]（部分來源標示 GPL-2.0，讀者宜以官方為準） |
| GitHub 星數 | 約 2,600 顆[^snapraid-github] |
| 最新版本 | v15.2（2026-11）[^snapraid] |
| 語言 | C[^snapraid-github] |

**ARM 支援：完整支援，但需自行編譯。**[^snapraid][^snapraid-github]

- v15.0 起**新增 AArch64 (ARM64) NEON 最佳化**，用於 parity 產生與資料復原，ARM 平台效能顯著提升[^snapraid-v15]。
- 官方下載頁僅提供 x86_64 套件（deb/rpm/pkg.tar/pkg），ARM 使用者需以原始碼編譯[^snapraid-download]。
- 社群提供預編譯靜態二進位：`aseracorp/snapraid`（`snapraid-linux-arm64`、`snapraid-linux-armhf`）[^aseracorp]。
- Raspbian 套件庫有舊版 `snapraid_12.4-1_armhf.deb`；Debian 亦有 arm64 套件但版本較舊[^raspbian][^snapraid-github]。
- Docker 映像（如 `woahbase/alpine-snapraid`，MultiArch）可在 ARM 執行[^snapraid]。

### 2.3 與 NonRAID 的差異

| 面向 | NonRAID | SnapRAID |
|---|---|---|
| 同位檢查時機 | 即時（寫入時）[^nonraid] | 排程（`sync` 時）[^snapraid] |
| 運作層級 | 核心模組、區塊層[^nonraid] | 使用者空間、檔案層[^snapraid] |
| 架構支援 | 僅 x86_64[^nonraid-arm] | arm64 / armhf 可編譯[^snapraid-v15] |
| 聚合方式 | 需搭配 mergerfs[^nonraid] | 需搭配 mergerfs[^mergerfs-faq] |

---

## 3. 網頁介面與自動化工具（皆可在 ARM 執行）

SnapRAID 本身為 CLI 工具，生態系提供多個網頁介面與排程腳本供選用。

| 專案 | 類型 | 授權 | 星數 | ARM 支援 | 備註 |
|---|---|---|---|---|---|
| `amadvance/snapraid-daemon` | 官方守護程式 + REST API + 內建 Web UI | GPL-3.0-or-later | 148 | ✅ 可由原始碼編譯 | 官方專案，v2.2（2026-11）[^srdaemon] |
| `firsttris/snapraid-ui` | 現代 Web UI（TypeScript/React） | AGPL-3.0 | 24 | ✅ Docker 多架構（amd64/arm64） | v1.3.5，含 SMART 監控、通知、磁碟更換精靈[^srui] |
| `Chronial/snapraid-runner` | Python 排程腳本 | MIT | 340 | ✅ 純 Python | 執行 diff→sync→scrub 並寄信通知[^sprunner] |
| `auanasgheps/snapraid-aio-script` | 全功能 Shell 腳本 | GPL-3.0 | 372 | ✅ 任何 Linux | 支援 OMV，亦有 Docker 選項[^sraio] |
| `automorphism88/snapraid-btrfs` | btrfs 快照整合腳本 | GPL-3.0 | 182 | ✅ Shell 腳本 | 搭配 btrfs snapshot 使用[^srbtrfs] |
| `trapexit/mergerfs-webui` | 官方 mergerfs 網頁管理工具 | ISC | 11 | ✅ 提供 AArch64 / ARMv7 二進位 | 單一執行檔，管理掛載與設定[^mfswebui] |
| `httpiga/snapraid-webui` | Web UI | MIT | 8 | ✅ | **已封存**，作者建議改用官方 daemon[^srui] |

---

## 4. 核心層級替代品（mdadm / btrfs / OpenZFS）

若想要「不依賴 FUSE、貼近核心」的備援，可考慮傳統核心層級方案。三者皆可在 ARM64 執行，但各有明顯限制[^armparity]。

| 專案 | 類型 | 授權 | 星數 | ARM64 支援 | 主要限制 |
|---|---|---|---|---|---|
| mdadm (RAID5/6) | Linux 核心軟體 RAID | GPL-2.0 | 核心內建 | ✅ 完整 | 透過 USB 硬碟時寫入與重建效能極差[^armparity] |
| btrfs RAID1 / RAID1C3 | 核心內建 CoW 檔案系統 | GPL-2.0 | 核心內建 | ✅ 完整 | RAID5/6 模式不穩定（write-hole 問題），不建議生產環境使用[^armparity] |
| OpenZFS (RAIDZ1/2/3) | 核心模組 + 卷管理器 | CDDL-1.0 | 約 12,600[^armparity] | ✅ 良好 | 需約 2 GiB 記憶體最低、4 GiB 以上較佳；Pi 4/5 建議 8 GiB 以上[^armparity] |

重點結論[^armparity]：

- **mdadm RAID5/6** 在 Pi 上雖可運作，但受 USB 頻寬與延遲限制，寫入吞吐與重建速度不佳，不建議用於生產。
- **btrfs RAID1 / RAID1C3** 穩定且安全，適合 Pi；但 btrfs 的 RAID5/6 在任何平台皆有已知一致性風險，應避免。
- **OpenZFS RAIDZ** 在 Pi 5（Cortex-A76）表現明顯優於 Pi 4，但記憶體需求高，低記憶體機型不適合。
- 目前**不存在**以 Rust 或 Go 完整重寫、可直接取代 SnapRAID/Unraid 同位模型的獨立應用；Rust/Go 生態多為 Reed-Solomon 函式庫（如 `klauspost/reedsolomon`、`reed-solomon-erasure`、`catid/leopard`），屬可自行開發的積木而非成品[^armparity]。

---

## 5. 整合式 NAS 作業系統

若希望以網頁介面一次管理聚合與同位檢查，可採用整合式 NAS 系統。

| 專案 | 授權 | 星數 | ARM64 / RPi | 聚合 | 備援 | 備註 |
|---|---|---|---|---|---|---|
| **OpenMediaVault (OMV)** | GPL-3.0 | 約 7,200 | ✅ 官方 RPi 映像 | ✅ 外掛 mergerfs | ✅ 外掛 SnapRAID / mdadm / ZFS | 最推薦的整合方案[^omv][^omv-install] |
| Rockstor | GPL-3.0 | 611 | ✅ 支援 Pi4、Ten64 | ✅ 原生 btrfs | ✅ BTRFS RAID1/5/6、快照 | 以 btrfs 為核心[^rockstor] |
| CasaOS | Apache-2.0 | 約 37,867 | ✅ 支援 arm64/armv7 | ❌ 無內建聚合 | ❌ 無同位檢查 | 僅為應用管理層，需自行搭配 mergerfs/SnapRAID[^casaos] |
| ZimaOS | 未宣告授權 | 3,247 | ❌ 僅 x86_64 | ✅ mdadm RAID | ✅ RAID5/6 | 官方明言僅支援 x86-64[^zimaos] |
| TrueNAS SCALE | GPL-3.0（建置系統） | 約 523 | ❌ 僅 x86_64 | ✅ ZFS 原生 | ✅ RAID-Z | 硬體需求明列 x86_64[^truenas] |
| Amahi | GPL（其他） | 136 | ⚠️ 曾支援，2023 後停更 | ✅ 基於 Greyhole | ✅ 檔案複本 | 專案幾近停滯[^amahi] |

### 5.1 OpenMediaVault 為 ARM 首選

OpenMediaVault 為基於 Debian 的 NAS 作業系統，支援 **AMD64、i386、ARMv7、ARMv8 (arm64)**，官方提供 Raspberry Pi 專用映像；官方文件亦明列可在「Raspberry Pi 或 Banana Pi 等 ARM 小型裝置」安裝[^omv-prereq][^omv-install]。其關鍵外掛：

- `openmediavault-mergerfs`（約 9 星）— 於 Web UI 管理 mergerfs 聚合[^omv-mergerfs]
- `openmediavault-snapraid`（約 25 星，2026-05 發佈 8.0.3）— 於 Web UI 管理 SnapRAID，需 `snapraid >= 12`[^omv-snapraid]

安裝方式包含官方 SD 卡映像，或於 Armbian / Raspberry Pi OS 上以安裝腳本安裝[^omv-install]。

```mermaid
flowchart LR
    subgraph ARM64 主機 / Raspberry Pi
        OMV[OpenMediaVault<br/>Web UI]
        OMV --> MF[openmediavault-mergerfs]
        OMV --> SR[openmediavault-snapraid]
        MF --> POOL[(合併掛載點)]
        SR --> PAR[(同位碟)]
    end
    CLIENT[使用者瀏覽器] --> OMV
```

> 圖 3：OpenMediaVault 以兩個官方外掛整合 mergerfs + SnapRAID，形成 ARM 上的 Unraid 等效體驗。

---

## 6. 其他聚合 / 備援方案

### 6.1 Greyhole（檔案層複本，非 parity）

Greyhole 以 Samba VFS 模組實作儲存池，並以「檔案複本」方式提供備援（可設定每檔保留 N 份、分散於不同硬碟），檔案以一般檔案形式存在，救援容易[^greyhole]。

| 項目 | 內容 |
|---|---|
| 儲存庫 | https://github.com/gboudreau/Greyhole |
| 授權 | GPL-3.0[^greyhole] |
| 星數 | 約 284[^greyhole] |
| 最新版本 | 0.15.30（2026-10-16）[^greyhole] |
| 語言 | PHP + C（Samba VFS 模組）[^greyhole] |

**ARM 支援：✅ 支援。** 官方 APT 自 2020-07 起提供 arm64 套件（經 Pi 4、NanoPi NEO4 測試）；若 VFS 模組與 Samba 版本不符，可執行 `sudo /usr/share/greyhole/build_vfs.sh current` 重新編譯。v0.15.23 亦有 ARM64/Alpine 修補[^greyhole]。

**注意**：Greyhole 為**複本式備援**而非 parity，空間效率低於 SnapRAID，且主要透過 SMB 存取，不適合頻繁變動或大量小檔案[^greyhole][^srgreyhole]。

### 6.2 其他 union filesystem

- **unionfs-fuse**（BSD-3-Clause，約 381 星）：FUSE union 檔案系統，mergerfs 的前身式專案，功能較少但可在 ARM 執行[^gunnar]。

### 6.3 Unraid 式整合專案（多為 x86 導向）

| 專案 | 授權 | 星數 | ARM64 | 說明 |
|---|---|---|---|---|
| `TheLinuxGuy/free-unraid` | GPL-3.0 | 113 | 未明（Shell，理論可移植） | 以 SnapRAID + mergerfs 組成[^gunnar][^amy] |
| `mos-nas/mos-releases` | GPL-3.0 | 706 | 未明 | 模組化伺服器 OS，2025 新專案[^amy] |
| `NovaNasOrg/NovaNAS` | Apache-2.0 | 14 | Debian 13（未明列 ARM） | Laravel + React，支援 ZFS/RAID[^amy] |
| `crucifix86/FreeRAID` | 自訂（非商業免費） | 2 | ❌ 僅 x86-64 | USB 開機 + SnapRAID/mergerfs + Cockpit[^amy] |
| `leviathonbeast/homestack` | AGPL-3.0 | 0 | 未明（Go 可交叉編譯） | SnapRAID + mergerfs 管理後端[^amy] |

---

## 7. 決策建議

```mermaid
flowchart TD
    A[需求：ARM64 / Raspberry Pi<br/>Unraid 式混合容量 + 備援] --> B{是否接受<br/>排程式同位檢查?}
    B -->|是| C{想要網頁介面?}
    C -->|是| D[OpenMediaVault<br/>+ mergerfs + SnapRAID 外掛]
    C -->|否| E[mergerfs + SnapRAID<br/>+ snapraid-runner / aio-script]
    B -->|否，要即時 parity| F{記憶體 >= 8GiB<br/>且為 Pi 5?}
    F -->|是| G[OpenZFS RAIDZ1]
    F -->|否| H[退回 SnapRAID 或<br/>btrfs RAID1C3]
    A --> I[不需 parity，只要聚合] --> J[mergerfs 或 unionfs-fuse]
```

> 圖 4：ARM 上的替代方案決策流程。

**總結建議：**

1. **首選（最接近 NonRAID 體驗）**：**OpenMediaVault + mergerfs + SnapRAID**，以網頁介面管理混合容量聚合與同位檢查，並有官方 Raspberry Pi 映像[^omv-install][^omv-mergerfs][^omv-snapraid]。
2. **輕量 CLI 方案**：直接以 **mergerfs + SnapRAID** 搭配 `snapraid-runner` 或 `snapraid-aio-script` 排程[^sprunner][^sraio]。
3. **需即時 parity**：ARM 上目前**無** NonRAID 等效品；可考慮 OpenZFS RAIDZ（記憶體需求高）或接受 SnapRAID 的排程模式[^armparity][^nonraid-arm]。
4. **僅需安全備援、不需 parity**：可選 **btrfs RAID1C3**（穩定）或 **Greyhole**（檔案複本，透過 SMB）[^armparity][^greyhole]。

> **關鍵事實提醒**：NonRAID 僅支援 x86_64，維護者已明確排除 ARM[^nonraid-arm]；所有列出的替代方案皆為獨立專案，並非 NonRAID 的官方移植。

---

## 參考文獻

[^nonraid]: QVR (Hiljanen, M.). (n.d.). *NonRAID* [Computer software]. Retrieved 2026-12-11, from https://github.com/qvr/nonraid

[^nonraid-api]: GitHub. (n.d.). *qvr/nonraid repository metadata* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/qvr/nonraid

[^nonraid-arm]: QVR (Hiljanen, M.). (2026, April 20). *NonRAID Discussion #113* [Online forum post]. Retrieved 2026-12-11, from https://github.com/qvr/nonraid/discussions/113

[^mergerfs]: Trapexit. (n.d.). *mergerfs: A featureful union filesystem* [Computer software]. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs

[^mergerfs-install]: Trapexit. (n.d.). *mergerfs installation guide*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/setup/installation/

[^mergerfs-faq]: Trapexit. (n.d.). *mergerfs FAQ: Compatibility and integration*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/faq/compatibility_and_integration/

[^mfswebui]: Trapexit. (n.d.). *mergerfs-webui* [Computer software]. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs-webui

[^snapraid]: Mazzoleni, A. (n.d.). *SnapRAID*. Retrieved 2026-12-11, from https://www.snapraid.it/

[^snapraid-download]: Mazzoleni, A. (n.d.). *SnapRAID download*. Retrieved 2026-12-11, from https://www.snapraid.it/download

[^snapraid-github]: Mazzoleni, A. (n.d.). *amadvance/snapraid* [Computer software]. Retrieved 2026-12-11, from https://github.com/amadvance/snapraid

[^snapraid-v15]: Mazzoleni, A. (2026). *SnapRAID v15.0 release notes*. Retrieved 2026-12-11, from https://github.com/amadvance/snapraid/releases/tag/v15.0

[^aseracorp]: Asera Corp. (n.d.). *aseracorp/snapraid: Automated ARM/AMD64 static builds* [Computer software]. Retrieved 2026-12-11, from https://github.com/aseracorp/snapraid

[^raspbian]: Raspberry Pi Foundation. (n.d.). *Raspbian archive: snapraid package pool*. Retrieved 2026-12-11, from http://raspbian.raspberrypi.org/raspbian/pool/main/s/snapraid/

[^srdaemon]: Mazzoleni, A. (n.d.). *amadvance/snapraid-daemon* [Computer software]. Retrieved 2026-12-11, from https://github.com/amadvance/snapraid-daemon

[^srui]: Firsttris. (n.d.). *firsttris/snapraid-ui* [Computer software]. Retrieved 2026-12-11, from https://github.com/firsttris/snapraid-ui

[^sprunner]: Chronial. (n.d.). *Chronial/snapraid-runner* [Computer software]. Retrieved 2026-12-11, from https://github.com/Chronial/snapraid-runner

[^sraio]: Auanasgheps. (n.d.). *snapraid-aio-script* [Computer software]. Retrieved 2026-12-11, from https://github.com/auanasgheps/snapraid-aio-script

[^srbtrfs]: Automorphism88. (n.d.). *snapraid-btrfs* [Computer software]. Retrieved 2026-12-11, from https://github.com/automorphism88/snapraid-btrfs

[^omv]: OpenMediaVault. (n.d.). *OpenMediaVault* [Computer software]. Retrieved 2026-12-11, from https://github.com/openmediavault/openmediavault

[^omv-install]: OpenMediaVault. (n.d.). *Installation*. Retrieved 2026-12-11, from https://docs.openmediavault.org/en/stable/installation/index.html

[^omv-prereq]: OpenMediaVault. (n.d.). *Prerequisites*. Retrieved 2026-12-11, from https://docs.openmediavault.org/en/stable/prerequisites.html

[^omv-mergerfs]: OpenMediaVault Plugin Developers. (n.d.). *openmediavault-mergerfs* [Computer software]. Retrieved 2026-12-11, from https://github.com/OpenMediaVault-Plugin-Developers/openmediavault-mergerfs

[^omv-snapraid]: OpenMediaVault Plugin Developers. (n.d.). *openmediavault-snapraid* [Computer software]. Retrieved 2026-12-11, from https://github.com/OpenMediaVault-Plugin-Developers/openmediavault-snapraid

[^greyhole]: Boudreau, G. (n.d.). *Greyhole* [Computer software]. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole

[^srgreyhole]: Boudreau, G. (n.d.). *Greyhole installation wiki*. Retrieved 2026-12-11, from https://github.com/gboudreau/Greyhole/wiki/Installing

[^rockstor]: Rockstor. (n.d.). *Rockstor installation documentation*. Retrieved 2026-12-11, from https://rockstor.com/docs/installation/install.html

[^casaos]: IceWhaleTech. (n.d.). *CasaOS* [Computer software]. Retrieved 2026-12-11, from https://github.com/IceWhaleTech/CasaOS

[^zimaos]: IceWhaleTech. (n.d.). *ZimaOS* [Computer software]. Retrieved 2026-12-11, from https://www.zimaspace.com/zimaos

[^truenas]: iXsystems. (n.d.). *TrueNAS SCALE hardware guide*. Retrieved 2026-12-11, from https://www.truenas.com/docs/scale/gettingstarted/tnhardwareguide/

[^amahi]: Amahi. (n.d.). *amahi/platform* [Computer software]. Retrieved 2026-12-11, from https://github.com/amahi/platform

[^armparity]: OpenZFS. (n.d.). *OpenZFS: Advanced file system and volume manager* [Computer software]. Retrieved 2026-12-11, from https://github.com/openzfs/zfs

[^gunnar]: Trapexit. (n.d.). *Related projects and union filesystems*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/related_projects/

[^amy]: Various authors. (n.d.). *FOSS NAS and pooled-storage projects* [Computer software]. Retrieved 2026-12-11, from https://github.com/NovaNasOrg/NovaNAS, https://github.com/crucifix86/FreeRAID, https://github.com/TheLinuxGuy/free-unraid, https://github.com/mos-nas/mos-releases, https://github.com/leviathonbeast/homestack
