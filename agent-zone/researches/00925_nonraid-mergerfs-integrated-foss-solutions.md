# 有沒有把 NonRAID 與 mergerfs「整合成一包」的 FOSS 方案？

> 本報告探討：在自架（homelab）情境中，NonRAID（Unraid `md_unraid` 核心驅動的開源分支）與 mergerfs（聯合檔案系統）常被搭配使用，是否已有自由開源軟體（FOSS）專案把兩者包裝成更易使用的單一整合方案。**明確排除 SnapRAID。**
> 所有資料以 Web 搜尋/Fetch 取得，檢索日期為 2026-12-12，星數為該日快照值。

---

## 1. 先釐清：NonRAID 與 mergerfs 各自負責什麼

要理解「整合方案」，必須先知道這兩個元件在架構上分別扮演的角色。

- **NonRAID（`qvr/nonraid`）** 是 Unraid 系統開源核心驅動 `md_unraid` 的分支，被封裝成獨立的 `md_nonraid` 核心模組（透過 DKMS 提供），因此可在標準 Linux 核心上運作，而不需替換核心內建的標準 `md` 驅動[^nonraid]。它提供 Unraid 式的**即時同位（parity）保護**：支援 1 到 2 顆同位磁碟、允許資料碟容量與檔案系統各不相同（XFS、BTRFS、ZFS、LUKS 皆可），資料以完整檔案形式存放在單一磁碟上（非條帶化 striping）[^nonraid]。專案以 GPL-2.0 授權，星數約 **369**[^nonraid]。
- **mergerfs（`trapexit/mergerfs`）** 是 union filesystem（聯合檔案系統），把多個掛載點合併成單一掛載點，並提供檔案放置策略（placement policies）[^mergerfs]。其 README 明言本身**不提供同位（parity）運算**，這不是它的功能[^mergerfs]。星數約 **6,000**[^mergerfs]。

換言之，兩者是互補的上下層：**NonRAID 是「同位層」，mergerfs 是「聚合層」**。NonRAID 官方 README 直接建議用 mergerfs 把各顆資料碟的掛載點聚合成單一入口[^nonraid-readme]。

```mermaid
flowchart TD
    A["應用程式 / SMB / NFS 共享"] --> B["mergerfs 單一掛載點<br/>(聚合層 / union)"]
    B --> C1["/mnt/disk1 (XFS)"]
    B --> C2["/mnt/disk2 (BTRFS)"]
    B --> C3["/mnt/disk3 (ZFS)"]
    C1 --> D1["/dev/nmdXp1"]
    C2 --> D2["/dev/nmdYp1"]
    C3 --> D3["/dev/nmdZp1"]
    D1 --> E["md_nonraid 核心模組<br/>(同位層 / parity)"]
    D2 --> E
    D3 --> E
    E --> P1["同位碟 1"]
    E --> P2["同位碟 2 (選用)"]
```

---

## 2. NonRAID 官方對 mergerfs 的立場

NonRAID 的 README 在多處明確把 mergerfs 當作**建議搭配**，但同時強調這屬於核心專案範圍之外、需使用者自行設定：

- 「你可以用像是 mergerfs 這類工具，把這些各自獨立的檔案系統呈現成單一掛載點，形成具有同位保護的**統一儲存池（unified storage pool）**。」[^nonraid-readme]
- 「你可以選擇用 mergerfs 把這些掛載點合併起來（超出本快速入門的範圍）。」[^nonraid-readme]
- 在效能章節中，針對寫入效能限制，建議用 SSD/NVMe 作為**寫入快取碟**，並「搭配 mergerfs，將快取碟與陣列碟呈現為單一掛載點，同時把新寫入透明地導向快取」，而快取搬移則推薦 `mergerfs-cache-mover` 這類現成腳本[^nonraid-readme]。
- 在 Caveats 段落，作者直言：NonRAID 仍以命令列為主、**沒有網頁介面（no web UI）**，並補上一句：「若你想要一套完整、精緻且有支援的儲存方案，或許還是該考慮購買 UnRAID。」[^nonraid-readme]

作者也自陳：NonRAID 的驅動部分「很紮實，因為它與 Unraid 端經過大量實戰驗證的是同一套東西」，差異主要在 `nmdctl` 工具與系統周邊設定[^nonraid-disc93]。這正好點出整合方案要補的缺口：**驅動可靠，但缺少好用的管理層與一鍵整合**。

---

## 3. 目前可用的整合方案（排除 SnapRAID）

以下依「整合程度」由高到低排列。**注意：NonRAID 生態在 2026 年才開始出現圖形化整合，多數專案極為年輕。**

### 3.1 MOS / MyOpenServer —— 最成熟的整合作業系統（星數約 701）

- 專案：`mos-nas/mos-releases`（官網 mos-official.net），基於 **Devuan GNU/Linux** 的輕量模組化伺服器作業系統，GPL-3.0 授權，約 **701 星**[^mos]。
- 內建 **mergerfs**，並以 **NonRAID 作為可選驅動外掛**（透過內建的「MOS Hub」外掛管理器安裝），且**具備 NonRAID 陣列管理的網頁 UI 支援**[^mos]。
- 從 release notes 可見其非 RAID 支援持續演進：v0.6.0（2026-10-04）大幅重整 nonraid 後端，v0.6.4-stable（2026-12-05）加入「建立 non-RAID 池時可設定 parity 已有效」等選項[^mos]。
- NonRAID 維護者 qvr 在社群討論中主動提到 MOS：「現今也有個 MOS 專案，我想它對 nonraid 管理也有 webui。」[^nonraid-disc130]
- 定位：這是**最接近「一包裝到好」**的選項——整套 OS，mergerfs 預設內建、NonRAID 以 UI 外掛形式啟用。預設儲存組合其實是 mergerfs + SnapRAID，但 NonRAID 是可替換的同位層[^mos]。

### 3.2 NonRAID WebUI (+ NonRAID OS) —— 最貼近需求但極度實驗性（星數各約 1）

- 專案：`domgregori/nonraid-webui`，GPL-2.0，約 **1 星**，413 次提交[^webui]。這是一個**專為 NonRAID 打造、原生整合 mergerfs 的網頁儀表板與後端**。
- **mergerfs 整合**：mergerfs（v2.42.0 以上）是必要依賴，後端以 `ShareApplier` 介面把所有陣列碟掛載點聚合為單一檔案系統，並提供 Samba/NFS 共享與「快取池（mirrored cache）+ 排程搬移（mover）」功能[^webui]。
- 其他功能：parity 管理（1~2 碟容錯）、最多 28 顆混合磁碟、可匯入既有 Unraid 陣列、Docker/LXC 容器、檔案瀏覽、使用者/群組管理、排程 parity check、rclone 備份、Apprise 通知、2FA、Tailscale 等[^webui]。
- 配套：`domgregori/nonraid-os`（約 **1 星**，僅 7 次提交）是一支把 Debian 13 netinst ISO 重製、預先內含 NonRAID 與 nonraid-webui 的可開機 ISO 建置腳本[^nonraidos]。
- **重大警語**：README 以紅色粗體標示「EXPERIMENTAL！務必另備份你的資料！」，並聲明會覆寫 node/npm、Samba、NFS 設定並鎖定核心，建議用於全新安裝；作者自承此專案由 AI 編寫[^webui]。維護者 qvr 對其驅動層改動態度保守，部分 `nmdctl` 修正被併入主線，但驅動層改動未被接受，該專案後來回退為使用 qvr 未修改的驅動[^webui]。

### 3.3 其餘相關專案（僅補齊生態，非完整整合）

| 專案 | 星數 | 與 NonRAID+mergerfs 的關係 |
|---|---|---|
| `trapexit/mergerfs-webui` | 約 11 | 管理 mergerfs 掛載的網頁工具，可補上聚合層的 GUI 缺口，但**不管理 NonRAID**[^mergerfs-related] |
| `monstermuffin/mergerfs-cache-mover` | 約 99 | NonRAID README 推薦的快取搬移腳本，負責把 SSD 快取寫回陣列[^nonraid-readme][^related] |
| `monstermuffin/muffins-awesome-nas-stack` | 約 177 | Ansible 自動化整套 stack，但使用 **SnapRAID**（非 NonRAID），故僅供對照[^related] |
| `OpenMediaVault-Plugin-Developers/openmediavault-mergerfs` | 約 9 | OMV 的 mergerfs 外掛，提供聚合層 GUI；**但 OMV 及其生態的同位外掛是 SnapRAID 版，目前沒有 NonRAID 外掛**[^related] |
| `IceWhaleTech/CasaOS` | 約 37,800 | 家用雲 OS，有初步 mergerfs 整合來建立儲存池，但**不提供 parity**[^related] |
| `IceWhaleTech/ZimaOS` | 約 3,200 | CasaOS 團隊的偏商用 NAS OS，同樣**無內建 parity 驅動**[^related] |

---

## 4. 結論：直接回答問題

**有，但目前只有一個真正稱得上「整合」的可用方案，其餘仍偏拼裝。**

1. **最接近「一包整合、開箱即用」的是 MOS / MyOpenServer**（約 701 星，GPL-3.0，Devuan 基底）。它內建 mergerfs，並把 NonRAID 做成**有網頁 UI 支援**的可選驅動外掛；換句話說，它是「整套 OS + 網頁管理 + mergerfs + NonRAID」的整合體，最貼近使用者想要的「一包解決」[^mos][^nonraid-disc130]。
2. **最貼近「NonRAID+mergerfs 專屬整合」的是 `domgregori/nonraid-webui`（+ `nonraid-os`）**：它原生把 mergerfs 當成核心依賴、把 NonRAID 陣列與共享一次管理。但星數僅約 1、作者自承 AI 編寫且極度實驗性，並有明確資料風險警語，**現階段不宜視為成熟方案**[^webui][^nonraidos]。
3. **既有 NAS 生態（OMV、CasaOS、ZimaOS）** 都只補了「聚合層（mergerfs）」，其 parity 選項傳統上是 SnapRAID；**目前並無成熟的 NonRAID 外掛**[^related]。NonRAID 維護者本人也承認，NonRAID 生態仍是命令列為主、缺 GUI，「要完整精緻的儲存方案，仍建議考慮 UnRAID」[^nonraid-readme]。

**一句話總結**：想要「整合好的 NonRAID + mergerfs」FOSS 方案，2026 年底的最佳答案是 **MOS（成熟、有 UI、但預設搭 SnapRAID，NonRAID 需以外掛啟用）**；若堅持「NonRAID 原生 + mergerfs 原生綁在一起」的專屬整合，則只有 **nonraid-webui／nonraid-os**，但它是極早期、由 AI 編寫、帶資料風險警語的實驗品。

### 風險與來源評估

- NonRAID 為相對年輕專案（約 369 星），但其核心驅動源自 Unraid 實戰驗證的 `md_unraid`，且已有使用者以半 PB 級陣列進行生產環境驗證與遷移[^nonraid-disc93]；驅動本身被維護者評為可靠[^nonraid-disc93]。
- 整合方案普遍**極新**：MOS 為 v0.6.x（2026 年釋出節奏約 1~2 週一次），nonraid-webui／nonraid-os 星數近乎為零，權威性與長期維護性尚待觀察。本報告已對低星專案明確標註，讀者應自行權衡。
- 社群討論主要集中於 NonRAID 的 GitHub Discussions，Reddit 等一般社群針對「NonRAID+mergerfs 整合」的直接推薦幾乎不存在，顯示此為**新興、尚未形成共識**的領域。

---

[^nonraid]: QVR. (n.d.). *nonraid*. GitHub. Retrieved 2026-12-12, from https://github.com/qvr/nonraid
[^nonraid-readme]: QVR. (n.d.). *nonraid — README*. GitHub. Retrieved 2026-12-12, from https://github.com/qvr/nonraid/blob/main/README.md
[^nonraid-disc93]: QVR. (2025, November). *Planning to migrate a half-petabyte unRAID server to NonRAID* [Discussion #93]. GitHub Discussions. Retrieved 2026-12-12, from https://github.com/qvr/nonraid/discussions/93
[^nonraid-disc130]: QVR. (2026, September). *Terrified to finally share this but I've been working on NonRAID WebUI* [Discussion #130]. GitHub Discussions. Retrieved 2026-12-12, from https://github.com/qvr/nonraid/discussions/130
[^mergerfs]: trapexit. (n.d.). *mergerfs*. GitHub. Retrieved 2026-12-12, from https://github.com/trapexit/mergerfs
[^mergerfs-related]: trapexit. (n.d.). *Related projects*. mergerfs documentation. Retrieved 2026-12-12, from https://trapexit.github.io/mergerfs/latest/related_projects/
[^related]: trapexit. (n.d.). *Related projects and tooling*. mergerfs documentation. Retrieved 2026-12-12, from https://trapexit.github.io/mergerfs/latest/related_projects/
[^mos]: MOS (MyOpenServer). (n.d.). *mos-releases*. GitHub. Retrieved 2026-12-12, from https://github.com/mos-nas/mos-releases
[^webui]: domgregori. (n.d.). *nonraid-webui*. GitHub. Retrieved 2026-12-12, from https://github.com/domgregori/nonraid-webui
[^nonraidos]: domgregori. (n.d.). *nonraid-os*. GitHub. Retrieved 2026-12-12, from https://github.com/domgregori/nonraid-os
