# NonRAID 安裝與設定指南

## 摘要

NonRAID 是一套開放原始碼的 Linux 核心驅動程式與管理工具，目的是在商業版 UnRAID 系統之外，提供「類似 UnRAID 的容錯儲存陣列」[^repo]。它讓使用者以 1 至 2 顆硬碟做為同位檢查（parity）碟，將多顆不同容量的硬碟組成一個具備容錯能力的儲存池，並允許每顆資料碟各自使用獨立的檔案系統[^repo]。本報告說明 NonRAID 的運作原理、硬體與作業系統需求、安裝方式、陣列建立與設定流程、日常管理指令，以及社群提供的 Web 介面方案。

> 注意：NonRAID 為實驗性軟體，官方文件明確標示「使用者需自負風險、務必備份」[^repo]。本報告僅為安裝與設定流程之整理，不構成任何資料安全保證。

---

## 一、NonRAID 是什麼

NonRAID 由 GitHub 使用者 `qvr` 維護，是商業版 UnRAID 系統所用 `md_unraid` 核心驅動程式的分支（fork），並與 UnRAID 開發商 Lime Technology, Inc. 無任何隸屬關係[^repo]。

核心特性如下：

- **同位檢查容錯**：1 顆同位碟可容忍單顆硬碟故障；2 顆同位碟可容忍雙顆硬碟同時故障（相當於 RAID-6，使用 `nonraid6_pq` 模組）[^repo]。
- **允許混用不同容量的硬碟**：同位碟容量必須大於或等於最大資料碟，但各資料碟彼此容量可以不同[^repo]。
- **每顆硬碟獨立檔案系統**：可混用 XFS、BTRFS、ZFS，亦可個別加上 LUKS 加密[^repo]。
- **無條帶化（no striping）**：檔案完整存放於單一硬碟，讀取速度等同單碟速度；寫入速度因需讀取—修改—寫入同位資料，約為單碟的三分之一[^repo]。
- **Turbo 寫入模式**：透過 `nmdctl set md_write_method 1` 可改用「重建寫入」方式，同時讀取所有硬碟重算同位，換取較高寫入吞吐量，代價是所有硬碟需保持運轉[^repo]。
- **災難情境下的可存取性**：由於各碟檔案系統獨立，即使損壞數量超過同位可修復範圍，未損壞硬碟中的資料仍可獨立讀取，僅失敗硬碟上的資料遺失[^repo]。
- **統一儲存池**：可搭配 mergerfs 將各自獨立的檔案系統合併為單一掛載點[^repo]。

其架構示意如下：

```mermaid
flowchart TD
    A[核心模組 md_nonraid] --> B[同位碟 parity 0]
    A --> C[同位碟 parity 1 選用]
    A --> D[資料碟 disk1 /dev/nmd1p1]
    A --> E[資料碟 disk2 /dev/nmd2p1]
    A --> F[資料碟 diskN /dev/nmdNp1]
    D --> G[mergerfs 統一看成單一掛載點]
    E --> G
    F --> G
    G --> H[使用者 / 網路分享]
```

NonRAID 以獨立的 DKMS 核心模組 `md_nonraid` 運作，**不會**取代核心內建的標準 `md` 驅動程式；陣列設定（superblock）預設儲存於 `/nonraid.dat`，位於陣列硬碟之外[^repo]。

**專案熱度**：截至目前，主專案 `qvr/nonraid` 約有 370 顆星、25 個 fork、11 位 watcher[^repo]。

---

## 二、硬體與作業系統需求

- **CPU**：任何 x86_64 處理器即可，驅動程式為核心模組，無特殊硬體需求[^repo]。
- **記憶體**：無 NonRAID 專屬需求，依所選 Linux 發行版而定[^repo]。
- **硬碟**：一般 SATA、SAS 或 NVMe 硬碟；同位碟容量須大於或等於最大的資料碟[^repo]。
- **開機碟**：需一顆獨立於陣列之外的開機／系統碟；若之後要安裝 Web 介面，開機碟建議使用 btrfs 以便更新前自動快照[^webui]。

### 支援的核心版本與發行版

NonRAID 以核心版本區分分支，官方整理如下[^repo]：

| 核心版本範圍 | NonRAID 分支 | 對應上游基準 | 已測試發行版 |
|---|---|---|---|
| 6.1 – 6.4 | `nonraid-6.1` | unRAID 6.12.15（6.1.126） | Debian 12 |
| 6.5 – 6.8 | `nonraid-6.6` | unRAID 7.0.1（6.6.78） | Ubuntu 24.04 LTS 一般核心 |
| 6.11 – 7.2 | `nonraid-6.18` | unRAID 7.3.0（6.18.29） | Ubuntu 26.04 LTS、Ubuntu 24.04 LTS HWE、Debian 13、Arch Linux、Proxmox VE 9 |

**核心 6.9 與 6.10 不受支援**[^repo]。挑選安裝方式前，務必先以 `uname -r` 確認目前核心版本落在哪個分支範圍。

---

## 三、安裝方式

共有四種安裝途徑，可依發行版與偏好選擇。

### 方式 1：透過 PPA 安裝（Ubuntu / Debian）

Ubuntu 使用者可直接加入官方 PPA[^repo]：

```bash
sudo add-apt-repository ppa:qvr/nonraid
sudo apt update
sudo apt install linux-headers-$(uname -r) nonraid-dkms nonraid-tools
```

Debian 使用者因預設無 `add-apt-repository` 流程，需手動加入簽章金鑰與來源[^repo]：

```bash
sudo apt install gpg
wget -qO- "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x0B1768BC3340D235F3A5CB25186129DABB062BFD" \
  | sudo gpg --dearmor -o /usr/share/keyrings/nonraid-ppa.gpg
echo "deb [signed-by=/usr/share/keyrings/nonraid-ppa.gpg] https://ppa.launchpadcontent.net/qvr/nonraid/ubuntu noble main" \
  | sudo tee /etc/apt/sources.list.d/nonraid-ppa.list
sudo apt update
sudo apt install linux-headers-$(uname -r) nonraid-dkms nonraid-tools
```

### 方式 2：從 GitHub Releases 安裝 `.deb` 套件

自 [Releases 頁面](https://github.com/qvr/nonraid/releases) 下載最新的 DKMS 核心模組與管理工具套件後[^repo]：

```bash
sudo apt install dkms linux-headers-$(uname -r) build-essential
sudo apt install ./nonraid-dkms_*.deb ./nonraid-tools_*.deb
```

### 方式 3：Arch Linux（AUR）

```bash
yay -Syu nonraid-git
```

（AUR 套件名稱為 `nonraid-git`[^aur]。）

### 方式 4：從原始碼手動 DKMS 安裝

適用於其他發行版[^repo]：

```bash
git clone https://github.com/qvr/nonraid.git
cd nonraid

DKMS_VERSION=$(grep "^PACKAGE_VERSION=" dkms.conf | cut -d= -f2)
DKMS_SRC_DIR="/usr/src/nonraid-dkms-$DKMS_VERSION"
sudo mkdir -p "$DKMS_SRC_DIR"
sudo cp -r md_nonraid/ raid6/ dkms.conf Makefile "$DKMS_SRC_DIR/"

KVERSION=$(uname -r)
sudo dkms install nonraid-dkms/$DKMS_VERSION -k "$KVERSION"

sudo cp tools/nmdctl /usr/local/bin/nmdctl
sudo chmod +x /usr/local/bin/nmdctl
```

### 安裝後確認

```bash
sudo dkms status
```

應可看到類似 `nonraid-dkms/<版本>, <核心版本>, x86_64: installed` 的輸出[^repo]。

**重要**：務必另外安裝「核心標頭中繼套件」，以便核心更新時 DKMS 能自動重建模組[^repo]：

- Ubuntu：`sudo apt install linux-headers-generic`（HWE 核心則為 `linux-headers-generic-hwe-24.04`）
- Debian：`sudo apt install linux-headers-amd64`

---

## 四、建立與設定陣列

以下流程假設已安裝 `nonraid-dkms` 與 `nonraid-tools`，且已接上欲使用的硬碟。

### 步驟 1：將硬碟切出分割區

先以 `lsblk` 等工具確認硬碟代號（例如 `/dev/sdb`、`/dev/sdc`、`/dev/sdd`），再對每顆硬碟建立新的 GPT 分割表[^repo]：

```bash
# 警告：此動作會清除 /dev/sdX 上所有資料，請務必確認硬碟代號正確
sudo sgdisk -o -a 8 -n 1:32K:0 /dev/sdX
```

參數意義：`-o` 建立新 GPT 表、`-a 8` 以 8 磁區對齊、`-n 1:32K:0` 建立單一分割區並自 32KB 起算至硬碟末端[^repo]。

### 步驟 2：以互動精靈建立陣列

```bash
sudo nmdctl create
```

此互動精靈會偵測已分割的硬碟，要求你將容量最大的 1 至 2 顆硬碟指定為同位碟（slot 0 與 slot 29），其餘硬碟指派到資料槽（slot 1–28），確認後寫入設定[^repo]。

### 步驟 3：啟動陣列

```bash
sudo nmdctl start
```

啟動後會出現對應資料槽的虛擬區塊裝置，例如 `/dev/nmd1p1`、`/dev/nmd2p1`…[^repo]。

### 步驟 4：執行首次同位同步

```bash
sudo nmdctl check
```

可另開終端監看進度[^repo]：

```bash
sudo nmdctl status --monitor
```

### 步驟 5（選用）：啟用 LUKS 加密

若需加密，**務必在建立檔案系統之前**執行[^repo]：

```bash
sudo cryptsetup luksFormat /dev/nmd1p1
sudo cryptsetup open /dev/nmd1p1 nmd1p1
```

將金鑰檔存放於 `/etc/nonraid/luks-keyfile`，即可於開機時自動解鎖[^repo]。

### 步驟 6：建立檔案系統

每顆資料碟各自建立檔案系統[^repo]：

```bash
# XFS（官方建議）
sudo mkfs.xfs /dev/nmd1p1
sudo mkfs.xfs /dev/nmd2p1

# BTRFS 亦可
sudo mkfs.btrfs /dev/nmd3p1

# ZFS：pool 名稱建議為 diskN，N 為槽號
sudo zpool create -o ashift=12 disk3 /dev/nmd3p1
```

### 步驟 7：掛載所有資料碟

```bash
sudo nmdctl mount
```

預設掛載於 `/mnt/diskN`。各碟掛載選項可於 `/etc/nonraid/fstab` 中調整[^repo]：

```
# /etc/nonraid/fstab
/dev/nmd1p1         /mnt/disk1         xfs   rw,noatime         0 2
/dev/mapper/nmd2p1  /mnt/disk2         xfs   rw,noatime         0 2
/dev/nmd3p1         /mnt/disk3         btrfs compress=zstd      0 2
```

掛載點前綴可於 `/etc/default/nonraid` 中的 `MOUNTPREFIX` 設定[^readme]。

### 步驟 8：驗證開機自動啟動

```bash
sudo reboot
sudo nmdctl status
df -h | grep /mnt/disk
```

NonRAID 隨附的 systemd 服務（`nonraid.service`）會在開機時自動載入核心模組、讀取 superblock（預設 `/nonraid.dat`）、匯入硬碟、啟動陣列並掛載所有資料碟；若偵測到非正常關機，會自動觸發一次修正式同位檢查[^readme]。

---

## 五、日常管理指令

NonRAID 的核心管理介面為命令列工具 `nmdctl`，官方未在主專案中內建 Web 介面[^repo]。常用指令整理如下[^repo]：

| 指令 | 說明 |
|---|---|
| `sudo nmdctl status` | 顯示陣列狀態，支援 `--verbose`、`--monitor`、`-o json/prometheus/terse` |
| `sudo nmdctl create` | 互動式建立新陣列，或進入「New Config」模式變更拓樸 |
| `sudo nmdctl start` / `stop` | 啟動或停止陣列 |
| `sudo nmdctl import` | 匯入所有硬碟但不啟動 |
| `sudo nmdctl add` | 互動式加入新硬碟 |
| `sudo nmdctl replace SLOT` | 更換指定槽的硬碟 |
| `sudo nmdctl unassign SLOT` | 取消指派某槽硬碟，內容將由同位重建模擬 |
| `sudo nmdctl mount` / `unmount` | 掛載或卸載所有資料碟 |
| `sudo nmdctl check [CORRECT/NOCORRECT/RESUME/CANCEL/PAUSE]` | 同位檢查相關操作 |
| `sudo nmdctl set SETTING VALUE` | 修改陣列設定（如 turbo 寫入） |
| `sudo nmdctl reload` | 重新載入 NonRAID 驅動模組 |

### 更換與升級硬碟

- **更換故障碟**：`sudo nmdctl replace SLOT`[^repo]。
- **升級同位碟容量（Parity Swap）**：先將舊同位資料複製到新碟，再重新指派[^repo]：

```bash
( dd if=/dev/sdOLD1 bs=1M status=progress ; dd if=/dev/zero bs=1M status=progress ) > /dev/sdNEW1
sudo nmdctl replace 0
```

- **加入新碟**：先以 `sgdisk` 分割，再執行 `sudo nmdctl add`；新碟會在陣列啟動時被清零，或可事先以 `dd if=/dev/zero of=/dev/sdNEW1 bs=1M status=progress` 預先清零[^repo]。

### 自訂 superblock 位置

若要變更預設 superblock 路徑，可使用 `-s` 參數，並記得同步更新 `/etc/default/nonraid`，使開機服務讀取正確路徑[^readme]：

```bash
sudo nmdctl -s /path/to/superblock.dat reload
```

---

## 六、通知與排程設定

`/etc/default/nonraid` 為主要的設定檔，控制開機自動啟動與通知行為[^readme]：

- **`NONRAID_NOTIFY_CMD`**：當陣列健康狀態轉為降級（degraded）時要執行的通知指令，指令需能從標準輸入（pipe）接收訊息文字。官方建議搭配 [Apprise](https://github.com/caronc/apprise) 發送 Discord、Pushover、Email 等通知[^readme]。
- **`MOUNTPREFIX`**：`nmdctl mount` 使用的掛載點前綴，預設為 `/mnt/diskN`[^readme]。
- **superblock 路徑**：若曾以 `-s` 變更，需在此同步更新，讓 systemd 服務於開機時使用正確路徑[^readme]。

系統另隨附相關的 systemd 單元與計時器[^readme]：

- `nonraid-notify.service` 搭配 timer，使用 `nmdctl status` 的 terse 輸出格式在陣列降級時發送告警。
- `nonraid-parity-check.timer`：每季以無人值守模式執行一次同位檢查（僅檢查、`NOCORRECT`）。

---

## 七、效能特性與快取碟建議

官方文件提供的效能預期如下[^repo]：

| 操作 | 效能表現 |
|---|---|
| 循序寫入 | 約為單碟 HDD 的三分之一（讀取—修改—寫入循環） |
| Turbo 寫入 | 明顯較快，但所有硬碟持續運轉 |
| 循序讀取 | 等同單碟速度（無條帶化） |
| 並行讀取 | 不同硬碟間可平行處理 |
| 陣列內複製 | 特別慢（同時負擔讀取與寫入同位） |
| 快取碟（SSD/NVMe） | 繞過同位計算，適合搭配 mergerfs |

### 以快取碟改善寫入效能

官方建議加入一顆獨立的 SSD 或 NVMe 作為寫入快取[^readme]：

1. 新檔案先以全速寫入快取碟，完全繞過同位計算的負擔。
2. 由背景搬移程序定期把檔案從快取碟遷移到受同位保護的陣列碟。
3. 搭配 **mergerfs** 將快取碟與陣列碟呈現為單一掛載點，並可透明地把新寫入導向快取；官方推薦使用現成腳本 [mergerfs-cache-mover](https://github.com/monstermuffin/mergerfs-cache-mover) 進行週期性搬移[^readme]。

此架構特別適合以讀取大型媒體檔案為主、寫入頻率不高的情境，例如家用影音伺服器[^readme]。

---

## 八、Web 管理介面（社群專案）

NonRAID 主專案本身僅提供命令列工具，沒有內建 Web 介面[^repo]。目前有兩個社群專案提供網頁化管理：

### 1. domgregori/nonraid-webui（功能完整、實驗性）

- **特性**：陣列狀態、同位監控、單碟詳細資訊、Samba/NFS 分享、Docker/LXC 容器、使用者管理、歷史圖表、排程同位檢查、Apprise 通知、檔案瀏覽器、Tailscale 整合、2FA、rclone 備份排程等[^webui]。
- **專案熱度**：約 1 顆星，屬早期實驗性專案[^webui]。
- **安裝**（需全新安裝的 Debian 13，開機碟建議 btrfs，不建議與其他系統併裝）[^webui]：

```bash
git clone https://github.com/domgregori/nonraid-webui
cd nonraid-webui
sudo bash tools/install-webui.sh
```

官方提醒執行安裝腳本前應先自行閱讀內容[^webui]。

- **替代方案**：可直接使用 [domgregori/nonraid-os](https://github.com/domgregori/nonraid-os) 提供的 ISO，這是基於 Debian 13、已預裝 NonRAID 與 Web 介面的安裝映像[^webui]。

### 2. phixxy/nonraid-webui（精簡版）

以 Python/Flask 撰寫的精簡 Web 介面，執行方式為[^repo]：

```bash
sudo python3 nmdctl-api.py
```

目標是支援硬碟格式化、陣列建立與 mergerfs 設定，仍屬開發中狀態[^repo]。

---

## 九、注意事項與風險

官方文件與社群均強調以下幾點[^repo]：

- **實驗性軟體**：使用者需自負風險，務必隨時保有備份。
- **僅適合進階使用者**：需熟悉 Linux 命令列操作。
- **核心專案無 Web UI**：`nmdctl` 為官方唯一管理介面，Web 介面皆屬第三方社群專案。
- **無外掛生態與虛擬化功能**：與商業版 UnRAID 相比功能精簡。
- **社群回報**：有用戶在生產環境中運行約半 PB（petabyte）規模的陣列[^repo]。

---

## 參考資料

[^repo]: NonRAID（qvr/nonraid）官方 GitHub 儲存庫與 README。NonRAID — An open source replacement for unRAID's md driver [Computer software]. Retrieved 2026-11-12, from https://github.com/qvr/nonraid

[^readme]: qvr. (n.d.). NonRAID README（含陣列設定、通知、mergerfs 與快取碟說明）. Retrieved 2026-11-12, from https://raw.githubusercontent.com/qvr/nonraid/main/README.md

[^webui]: domgregori. (n.d.). nonraid-webui — An experimental web ui and backend for nonraid. Retrieved 2026-11-12, from https://github.com/domgregori/nonraid-webui

[^aur]: Arch User Repository. (n.d.). nonraid-git. Retrieved 2026-11-12, from https://aur.archlinux.org/packages/nonraid-git
