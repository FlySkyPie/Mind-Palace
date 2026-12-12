# NonRAID 如何與 mergerfs 搭配使用？

## 摘要

NonRAID 與 mergerfs 是兩個完全獨立、由不同作者維護的開源軟體，它們「剛好搭配得很好」[^faq]。NonRAID 負責在核心層（kernel，實際上是一組核心模組與使用者空間工具 `nmdctl`）以 UnRAID 式的工作方式，為多顆硬碟提供可選的即時奇偶校驗（parity）保護；mergerfs 則是在使用者空間（FUSE）把 NonRAID 掛載出來的各個獨立掛載點，合併成單一、可讀寫的統一掛載點[^nonraid-readme][^mergerfs-qs]。

換句話說，兩者分工可以一句話概括：

> **NonRAID 提供「底層的容錯與磁碟管理」，mergerfs 提供「上層的統一命名空間」。**

值得注意的是，NonRAID 的官方快速上手文件明確把 mergerfs 的整合描述為「超出本快速上手的範圍」（outside the scope of this quick start），也就是說 NonRAID 專案本身**不內含** mergerfs 的自動化腳本或外掛，使用者需要自行設定[^nonraid-readme]。

---

## 背景：兩個工具各自是什麼

### NonRAID

NonRAID（`qvr/nonraid`）是一個開源的、可在原生 Linux（主要支援 Ubuntu LTS 與 Debian 12/13）上運作的儲存陣列工具，其定位是重現商用 UnRAID 系統的儲存體驗[^nonraid-repo]。

它的核心特性包括[^nonraid-readme]：

- **即時奇偶校驗保護**：支援 1 至 2 顆奇偶校驗盤，資料寫入時以「讀取—修改—寫入」（read-modify-write）方式即時更新 parity。
- **支援混合容量硬碟**：奇偶校驗盤容量只需大於等於「最大的資料盤」即可，不必所有盤都一樣大。
- **支援混合檔案系統**：同一個陣列內可混用 XFS、BTRFS、ZFS，甚至可搭配 LUKS 加密。
- **非條帶化（non-striped）**：檔案完整儲存在單一硬碟上，不做跨盤條帶（stripe），行為更像 JBOD 而非 RAID 0/5/6。
- **可獨立取用**：即使陣列未啟動，每顆資料盤的檔案系統仍可單獨掛載，不會因為陣列整體失效而全部無法讀取。

操作上，NonRAID 提供互動式命令列工具 `nmdctl`，可建立／啟動／停止陣列、新增或更換磁碟、執行奇偶校驗檢查、以及掛載／卸載檔案系統[^nonraid-readme]。

截至本研究查證時（2026 年 12 月），該專案在 GitHub 上約有 **369 顆星**、25 個分支[^nonraid-repo]。

### mergerfs

mergerfs（`trapexit/mergerfs`）是一個基於 FUSE（Filesystem in Userspace）的「聯合檔案系統」（union filesystem）。它把多個檔案系統**路徑**（稱為 branches，分支）邏輯上合併成單一掛載點（稱為 pool，池）[^mergerfs-qs]。

關鍵在於：mergerfs **不操作區塊裝置、也不操作檔案系統掛載，只操作路徑**。它扮演的是底層檔案系統的「代理者」（proxy）角色，合併部分函式的行為、並對其他函式做「選擇」[^mergerfs-qs]。當使用者讀取某個目錄時，mergerfs 會把各分支的目錄內容合併、去重後回傳；當建立檔案時，則先執行「建立策略」（create policy）決定要寫入哪個分支[^mergerfs-qs]。

截至 2026 年 12 月，mergerfs 在 GitHub 上約有 **6,009 顆星**，最新版本為 v2.42.0（2026 年 5 月 8 日發布）[^mergerfs-repo]。它是一個相當成熟、已有十餘年歷史的專案。

---

## 兩者如何搭配：架構與資料流

NonRAID 與 mergerfs 的組合，本質上是「**下層有容錯、上層無容錯但提供統一視圖**」的堆疊。下圖說明資料從應用程式到實體硬碟的流向：

```mermaid
flowchart TD
    App["應用程式 / Docker / SMB<br/>存取 /mnt/storage（單一掛載點）"]
    MF["mergerfs<br/>FUSE 聯合檔案系統<br/>合併多個分支成統一視圖"]
    D1["/mnt/disk1<br/>XFS"]
    D2["/mnt/disk2<br/>XFS"]
    D3["/mnt/disk3<br/>BTRFS"]
    N1["/dev/nmd1p1"]
    N2["/dev/nmd2p1"]
    N3["/dev/nmd3p1"]
    P1["奇偶校驗盤 1"]
    P2["奇偶校驗盤 2（可選）"]
    R1["實體硬碟 1"]
    R2["實體硬碟 2"]
    R3["實體硬碟 3"]

    App --> MF
    MF -->|"寫入時由 create policy 選擇分支"| D1
    MF --> D2
    MF --> D3
    D1 --> N1 --> R1
    D2 --> N2 --> R2
    D3 --> N3 --> R3
    N1 -.->|"即時 parity 更新"| P1
    N2 -.-> P1
    N3 -.-> P2
    P1 -.-> R1
```

逐層對應到實際運作流程如下：

1. **NonRAID 建立虛擬區塊裝置**：執行 `nmdctl start` 後，每顆資料盤會出現對應的虛擬裝置，例如 `/dev/nmd1p1`、`/dev/nmd2p1`[^nonraid-readme]。這些裝置在底層即時產生奇偶校驗資料。
2. **在 NonRAID 裝置上建立檔案系統**：使用者以 `mkfs.xfs /dev/nmd1p1` 等方式格式化。官方特別警告**必須使用 NonRAID 裝置，絕不可直接對底層原始硬碟（如 `/dev/sdX`）建立檔案系統**，否則會繞過 parity 保護並使陣列校驗失效[^nonraid-readme]。
3. **NonRAID 掛載各資料盤**：執行 `nmdctl mount`，預設會把各檔案系統掛載到 `/mnt/disk1`、`/mnt/disk2`……（字首可用 `/etc/default/nonraid` 的 `MOUNTPREFIX` 變數或命令參數自訂）[^nonraid-readme]。
4. **mergerfs 合併這些掛載點**：使用者另外安裝 mergerfs，把 `/mnt/disk1:/mnt/disk2:/mnt/disk3` 合併成例如 `/mnt/storage` 的單一掛載點[^nonraid-readme][^mergerfs-qs]。
5. **mergerfs 決定新檔案寫到哪顆盤**：底層的 parity 保護由 NonRAID 負責，上層「這顆新檔案放哪」則由 mergerfs 的 create policy 決定[^mergerfs-qs]。

### 官方對相容性的說明

mergerfs 官方 FAQ 中「相容性與整合」（Compatibility and Integration）頁面專門有一節討論 NonRAID，內容相當明確[^faq]：

- 問：「可以只用 mergerfs 不用 NonRAID、或只用 NonRAID 不用 mergerfs 嗎？」
  > 「可以。它們是完全無關的軟體，只是剛好搭配得很好。」（"Yes. They are completely unrelated pieces of software that just happen to work well together."）
- 問：「mergerfs 與 NonRAID 如何互動？」
  > 「mergerfs 與 NonRAID 之間沒有任何已知的特殊互動或注意事項。它們是各自獨立的工具，mergerfs 在搭配 NonRAID 使用時，沒有任何已知行為需要特殊設定或額外限制。」（"There are no known special interactions or concerns between mergerfs and NonRAID…"）

這代表使用者**不需要**為兩者搭配做任何特殊的相容性調校，只要各自設定正確即可。

---

## 實際設定步驟

以下整理一個從零到可用的典型設定流程。步驟 1–3 屬於 NonRAID 部分（本質上等同其官方 Quick Start），步驟 4 之後才是 mergerfs 整合。

### 步驟 1：準備與分割磁碟（NonRAID）

先確認要使用的原始裝置（例如 `/dev/sdb`、`/dev/sdc`），它們**不得含有還需要的資料**。接著建立全新的 GPT 分割表與單一對齊分割區[^nonraid-readme]：

```bash
# 執行前請務必確認磁碟代號正確！
sudo sgdisk -o -a 8 -n 1:32K:0 /dev/sdX
```

此命令會建立新的 GPT 分割表（`-o`）、以 8 磁區對齊（`-a 8`）、新增單一分割區（`-n 1`）並從 32KB 起延伸至磁碟末端（`32K:0`）[^nonraid-readme]。

### 步驟 2：建立陣列設定（NonRAID）

執行互動式精靈，把 1–2 顆最大的磁碟指定為 parity，其餘磁碟指定到資料槽位[^nonraid-readme]：

```bash
sudo nmdctl create
```

### 步驟 3：啟動陣列並執行初始校驗（NonRAID）

```bash
sudo nmdctl start    # 若 create 精靈中已選擇立即啟動則可略過
sudo nmdctl check    # 執行初始 parity 同步，視硬碟容量可能耗時數小時
```

校驗期間可用 `sudo nmdctl status --monitor` 監看進度；也可以一邊在背景校驗、一邊先建立檔案系統並掛載磁碟[^nonraid-readme]。

啟動後會出現資料盤對應的虛擬裝置 `/dev/nmd1p1`、`/dev/nmd2p1`……[^nonraid-readme]。

### 步驟 3b（可選）：啟用 LUKS 加密

若需要加密，在建立檔案系統**之前**，對每個資料裝置執行[^nonraid-readme]：

```bash
sudo cryptsetup luksFormat /dev/nmd1p1
sudo cryptsetup open /dev/nmd1p1 nmd1p1   # 使用 NonRAID 的磁碟名稱作為 mapper 名稱
```

之後在下一步改為格式化 `/dev/mapper/nmd1p1` 而非原始裝置。可將金鑰檔存為 `/etc/nonraid/luks-keyfile`，讓 `nmdctl mount` 在開機時自動解鎖[^nonraid-readme]。

### 步驟 4：在 NonRAID 裝置上建立檔案系統

```bash
sudo mkfs.xfs /dev/nmd1p1
sudo mkfs.xfs /dev/nmd2p1
sudo mkfs.btrfs /dev/nmd3p1   # 亦可使用 BTRFS
```

若使用 ZFS，請把 pool 命名為 `diskN`（N 為槽位編號），以確保 `nmdctl mount` 能正常運作[^nonraid-readme]：

```bash
sudo zpool create -o ashift=12 disk3 /dev/nmd3p1
```

> **重要提醒**：一律使用 NonRAID 裝置（`/dev/nmdXp1`）建立檔案系統，永遠不要使用底層原始硬碟（`/dev/sdX`），否則會繞過 parity 保護並使陣列校驗失效[^nonraid-readme]。

### 步驟 5：讓 NonRAID 掛載各資料盤

```bash
sudo nmdctl mount
```

此命令會掃描所有偵測到但尚未掛載的檔案系統，預設掛載到 `/mnt/diskN`，並在存在金鑰檔時自動開啟 LUKS 裝置[^nonraid-readme]。掛載字首可透過 `nmdctl mount [MOUNTPREFIX]` 指定，或在 `/etc/default/nonraid` 設定[^nonraid-readme]。

若需針對單顆磁碟設定掛載選項，可編輯 `/etc/nonraid/fstab`（標準 fstab 格式）[^nonraid-readme]：

```bash
# /etc/nonraid/fstab
/dev/nmd1p1         /mnt/disk1         xfs   rw,noatime         0 2
/dev/mapper/nmd2p1  /mnt/disk2         xfs   rw,noatime         0 2
/dev/nmd3p1         /mnt/disk3         btrfs compress=zstd      0 2
```

LUKS 加密磁碟請使用對應的映射裝置名稱（`/dev/mapper/nmdNp1`）[^nonraid-readme]。

### 步驟 6：安裝 mergerfs

mergerfs 官方文件特別提醒，透過 `apt` 安裝到的版本通常偏舊，建議改用 GitHub Releases 的預編譯 `.deb`[^mergerfs-install]：

```bash
# Debian（建議）
wget https://github.com/trapexit/mergerfs/releases/download/<ver>/mergerfs_<ver>.debian-<rel>_<arch>.deb
sudo dpkg -i mergerfs_<ver>.debian-<rel>_<arch>.deb

# Ubuntu
wget https://github.com/trapexit/mergerfs/releases/download/<ver>/mergerfs_<ver>.ubuntu-<rel>_<arch>.deb
sudo dpkg -i mergerfs_<ver>.ubuntu-<rel>_<arch>.deb
```

若無對應的發行版套件，也可使用靜態執行檔（static binaries）：

```bash
wget https://github.com/trapexit/mergerfs/releases/download/<ver>/mergerfs-static-linux_<arch>.tar.gz
sudo tar xvf mergerfs-static-linux_<arch>.tar.gz -C /
```

（退而求其次的方式是 `sudo apt install mergerfs`，但版本會較舊[^mergerfs-install]。）

### 步驟 7：建立 mergerfs 合併掛載

mergerfs 可透過手動命令掛載，也可寫進 `/etc/fstab` 由系統自動掛載。fstab 的格式為「分支（以冒號分隔） + 掛載點 + 檔案系統類型 `mergerfs` + 選項」[^mergerfs-qs]。

官方文件提供的最簡範例[^mergerfs-qs]：

```
/mnt/hdd0:/mnt/hdd1 /media mergerfs cache.files=partial,dropcacheonclose=true,category.create=mfs 0 0
```

Quick Start 推薦的較完整範例（含 systemd 依賴排序）[^mergerfs-qs]：

```
LABEL=disk0 /mnt/hdd/disk0 ext4 defaults 0 2
LABEL=disk1 /mnt/hdd/disk1 ext4 defaults 0 2
LABEL=disk2 /mnt/hdd/disk2 ext4 defaults 0 2
/mnt/hdd/disk0:/mnt/hdd/disk1:/mnt/hdd/disk2 /media mergerfs cache.files=off,category.create=pfrd,func.getattr=newest,dropcacheonclose=false,x-systemd.requires-mounts-for=/mnt/hdd/disk0,x-systemd.requires-mounts-for=/mnt/hdd/disk1,x-systemd.requires-mounts-for=/mnt/hdd/disk2 0 0
```

套用到 NonRAID 情境，等價的寫法概念上會是（把分支換成 NonRAID 的 `/mnt/diskN`）：

```
/mnt/disk1:/mnt/disk2:/mnt/disk3 /mnt/storage mergerfs cache.files=off,category.create=pfrd,func.getattr=newest,dropcacheonclose=false,x-systemd.requires-mounts-for=/mnt/disk1,x-systemd.requires-mounts-for=/mnt/disk2,x-systemd.requires-mounts-for=/mnt/disk3 0 0
```

其中 `x-systemd.requires-mounts-for=` 選項相當關鍵：它會讓 systemd 確保 mergerfs 的合併掛載**晚於**各底層磁碟掛載、並在關機時**早於**底層磁碟卸載，避免關機順序錯亂[^mergerfs-qs]。這也呼應了 NonRAID 關於關機順序的告警（見下節）。

#### 以設定檔管理單一池（可選）

若偏好把選項集中管理，mergerfs 支援 `config=` 選項指向一個設定檔。慣用路徑是 `/etc/mergerfs/config/<名稱>.ini`，分支則可用符號連結目錄 `/etc/mergerfs/branches/<池名>/` 維護[^mergerfs-qs]：

```
/etc/mergerfs/branches/media/* /media mergerfs config=/etc/mergerfs/config/media.ini
```

```
# /etc/mergerfs/config/media.ini
cache.files=off
category.create=pfrd
func.getattr=newest
dropcacheonclose=false
# 支援註解與空行
```

如此一來，新增或移除磁碟只要調整 `branches/media/` 底下的符號連結即可，不必改 fstab[^mergerfs-qs]。

#### 分支的萬用字元

分支清單支援 glob 展開，例如 `/mnt/disk*` 會自動涵蓋所有 `/mnt/disk` 開頭的路徑，對動態增減磁碟的場景很方便[^mergerfs-qs]。

---

## 關鍵設定選項：create policy（新檔案放哪裡）

mergerfs 與 NonRAID 搭配時，最需要留意的設定就是 **create policy**，它決定「新檔案／新目錄會被寫到哪個分支」[^mergerfs-qs]。常用選項如下：

| 策略 | 名稱 | 行為 |
|---|---|---|
| `pfrd` | Percentage Free Random Distribution | **mergerfs 預設值，官方 Quick Start 也推薦。** 依各分支剩餘空間比例隨機選取。例如 A 分支剩 100GB、B 分支剩 50GB，則 A 被選中的機率是 B 的兩倍[^mergerfs-qs] |
| `mfs` | Most Free Space | 永遠選擇剩餘空間最多的分支[^mergerfs-qs] |
| `lfs` | Least Free Space | 選擇剩餘空間最少的分支[^mergerfs-qs] |
| `ff` | First Found | 依掛載時定義的順序，選第一個符合的分支[^mergerfs-qs] |
| `lup` | Least Used Percent | 選擇已使用百分比最低的分支[^mergerfs-qs] |
| `ep*` | 路徑保留變體 | 如 `epmfs`、`eppfrd`：只在「相對路徑已存在」的分支中考慮，適合維持目錄結構一致[^mergerfs-qs] |
| `msp*` | 最共享路徑變體 | 如 `mspmfs`：類似 `ep*`，但會向上層目錄逐層尋找符合的分支[^mergerfs-qs] |

所有 create 類策略都會自動**過濾掉**以下分支：被掛載為唯讀、模式為 `RO` 或 `NC`、或可用空間低於 `minfreespace`（預設 4G）者[^mergerfs-qs]。

**在 NonRAID 情境下的選擇建議**：由於 NonRAID 底層已提供 parity 保護，上層 mergerfs 只負責「平均分配」或「集中填充」。若希望各磁碟使用量盡量平均，`pfrd` 或 `mfs` 是常見選擇；若希望檔案盡量集中在少數磁碟以降低日後擴充的複雜度，則可考慮 `mfs`[^mergerfs-qs]。

### 關於 `func.getattr` 的小提醒

mergerfs 預設的 `getattr` 策略是 `ff`（first found），這會導致**目錄的 mtime 可能不是最新的**。官方 Quick Start 建議改用 `func.getattr=newest`，以取得最新的修改時間[^mergerfs-qs]。

---

## 搭配快取磁碟（SSD/NVMe）提升寫入效能

NonRAID 官方文件在「效能期望」章節中，特別說明如何用快取磁碟改善寫入效能，而 mergerfs 在此扮演核心角色[^nonraid-readme]：

> 「這個組合與 mergerfs 搭配良好，mergerfs 可以把快取磁碟與陣列磁碟呈現為單一統一掛載點，同時透明地把新寫入導向快取。像 mergerfs-cache-mover 這類專案則提供了現成的腳本，用於週期性地把檔案從快取搬移到陣列。」（原文："This setup pairs well with mergerfs, which can present the cache disk and array disks as a single unified mount point while transparently directing new writes to the cache. Projects like mergerfs-cache-mover provide ready-made scripts for the periodic cache-to-array migration."）

其架構概念如下[^nonraid-readme]：

```mermaid
flowchart LR
    App["應用程式寫入"]
    MF["mergerfs 統一掛載點<br/>新寫入優先導向快取"]
    SSD["SSD / NVMe 快取盤"]
    Mover["mergerfs-cache-mover<br/>週期性搬移腳本"]
    Pool["NonRAID 陣列<br/>/mnt/disk1, /mnt/disk2..."]

    App --> MF
    MF -->|"新寫入"| SSD
    SSD -->|"定時搬移（避開 parity 寫入瓶頸）"| Mover
    Mover --> Pool
```

**為何需要快取盤？** NonRAID 的 parity 寫入採「讀取—修改—寫入」模式，是即時計算 parity 的（不像 UnRAID 傳統上有「turbo write」可延後計算），因此寫入效能會受限於 parity 更新。把新寫入先導向快取盤，可大幅改善使用者感受，再由背景腳本在離峰時段搬移到陣列[^nonraid-readme]。

**mergerfs-cache-mover**（`monstermuffin/mergerfs-cache-mover`）即是為此設計的現成工具，截至 2026 年 12 月約有 **99 顆星**，最新版本 v1.4.3（2026 年 7 月 6 日發布）[^mover-repo]。

---

## 關機順序：最容易被忽略的坑

此組合最常見的運作問題之一，是**關機／停止服務的順序**。NonRAID 官方文件明確警告[^nonraid-readme]：

> 「如果 parity 檢查在每次開機時都被觸發，你可能有些服務沒有在陣列停止之前乾淨地停止。請確保所有使用 NonRAID 磁碟的服務（例如 mergerfs 掛載、Docker/LXC 容器等）都已在陣列停止前正確停止。必要時可加入 systemd override 來確保正確的服務停止順序。」（原文："If the parity check is being triggered on every boot, you probably have some service that is not cleanly stopping before the array is stopped. Make sure that any services using the NonRAID disks (like mergerfs mounts, Docker/LXC containers etc) are properly stopped before the array is stopped. You can add systemd overrides to ensure proper service stop order if needed."）

其原理是：如果 mergerfs 或容器在 NonRAID 陣列已停止後仍持有掛載或寫入，系統會認為陣列是非正常關機，因而在下次開機時強制重跑 parity 檢查，白白浪費數小時[^nonraid-readme]。

在 mergerfs 的 fstab 設定中，`x-systemd.requires-mounts-for=` 選項正是用來表達這種相依關係的工具，讓 systemd 自動處理掛載／卸載順序[^mergerfs-qs]。使用者若採用手動掛載而非 fstab，則需自行以 systemd override（例如 `Before=`、`After=`、`Requires=`）來建立排序關係。

此外，NonRAID 維護者也提醒，若是透過自製工具（如 WebUI）停止陣列，**停止成功後應移除狀態檔 `/var/lib/nonraid/array.running`**，否則下次開機時系統仍會強制執行 parity 檢查[^discussion69]。

---

## 常見迷思與釐清

### 迷思一：mergerfs 提供某種容錯

**錯。** mergerfs 本身**不提供**任何冗餘或 parity[^mergerfs-qs]。它明確把「跨分支分割檔案」列為**非功能（non-features）**[^mergerfs-qs]，而且「不像 RAID，裝置故障時沒有重建程序。你只會失去那顆特定檔案系統上的檔案」[^mergerfs-qs]。

容錯完全來自 NonRAID 的 parity。因此**若底層 NonRAID 陣列失效而 parity 也無法救援，mergerfs 無法從中還原任何東西**。

### 迷思二：NonRAID 內建 mergerfs 整合

**錯。** NonRAID 專案本身**不含** mergerfs 外掛或自動化腳本。其 README 在「注意事項」（Caveats）段落中明說[^nonraid-readme]：

> 「你仍然需要手動處理一些面向，例如在 nmd 裝置上建立檔案系統，以及設定 mergerfs（如果你想將多顆磁碟合併為單一掛載點的話）。」（原文："You'll still need to manually handle some aspects like creating filesystems on the nmd devices and setting up mergerfs if you want to combine multiple disks into a single mount point."）

在 Quick Start 中，mergerfs 也被標註為「超出本快速上手的範圍」（outside the scope of this quick start）[^nonraid-readme]。

### 迷思三：有個叫「mergerFS-unRAID」的專案就是為 NonRAID 做的

**錯。** GitHub 上確實存在一個 `desertwitch/mergerFS-unRAID` 專案，但它是為**商用 UnRAID 系統**設計的 mergerfs 外掛，**並非** NonRAID 的一部分，不能直接用於 NonRAID 的原生 Linux 環境。該專案已於 2026 年 11 月封存（EOL），星數極低[^mfs-unraid]。

### 迷思四：跨池 `mv` 檔案是安全的

**需留意。** mergerfs 官方「已知問題」文件記載：`mv /mnt/pool/foo /mnt/hdd/disk0/foo` 會**刪除** `foo`，這**不是** bug。原因是跨裝置 `mv` 的行為是「先複製、再刪除來源」，而此處來源正是目標本身，於是 unlink 策略會把剛複製過去的檔案刪掉。建議作法是**直接複製檔案，再手動清理來源**，避免在池中對同一路徑使用 `mv`[^mergerfs-qs]。

---

## 相關工具與生態

| 專案 | GitHub | 星數（2026-12） | 用途 |
|---|---|---|---|
| NonRAID | `qvr/nonraid` | ~369 | 提供 UnRAID 式 parity 陣列與 `nmdctl` 工具[^nonraid-repo] |
| mergerfs | `trapexit/mergerfs` | ~6,009 | FUSE 聯合檔案系統，合併多個掛載點[^mergerfs-repo] |
| mergerfs-cache-mover | `monstermuffin/mergerfs-cache-mover` | ~99 | 週期性把檔案從快取盤搬移到陣列[^mover-repo] |
| nonraid-webui | `phixxy/nonraid-webui` | 0 | 極簡的 NonRAID 管理 WebUI，目標包含自動設定 mergerfs 並掛載到 `/mnt/user`[^webui] |
| mergerFS-unRAID | `desertwitch/mergerFS-unRAID` | 低（已封存） | 專為商用 UnRAID 設計的外掛，與 NonRAID 無關[^mfs-unraid] |

其中 `phixxy/nonraid-webui` 的專案說明直接點出社群對此整合的需求：它希望成為一個「可以格式化磁碟、建立陣列、管理陣列、**設定 mergerfs 並像 unRAID 那樣掛載合併檔案系統到 `/mnt/user`** 的單一工具」[^webui]。這也側面反映了 NonRAID 本身未內建 mergerfs 自動化的現況。

---

## 來源評估與批判性反思

本研究所有事實均來自官方文件與 GitHub 倉庫，並經交叉比對：

1. **一手來源為主**：NonRAID 與 mergerfs 的敘述分別取自各自官方 README 與官方文件網站，權威性高。mergerfs FAQ 對 NonRAID 的說明屬於開發者本人的第一手表態，可信度高[^faq]。

2. **交叉驗證**：NonRAID README 與 mergerfs FAQ 對「兩者互不干涉、無需特殊設定」的敘述彼此一致，互為佐證。

3. **時效性**：NonRAID 為相對年輕且活躍的專案（近期仍有 1.x 版本與工具版本發布），其行為可能隨版本演進；mergerfs 則成熟穩定。本文所述設定以 2026 年 12 月查證結果為準。

4. **潛在偏誤**：mergerfs FAQ 聲稱「沒有已知問題」，這是來自其中一方的開發者陳述；NonRAID README 的關機順序警告則暗示實際運作上確實需要留意服務排序。兩者並不矛盾（後者是操作層面的注意事項，而非工具本身的缺陷），但讀者仍應理解「沒有已知的特殊互動」不等於「零配置即完美運作」。

5. **未能完全驗證之處**：本文的 fstab 範例中，把 NonRAID 的 `/mnt/diskN` 套入 mergerfs 官方範例的寫法（步驟 7 第一段程式碼區塊）是基於兩份官方文件推導出的**概念對應**，並非 NonRAID 或 mergerfs 文件中的逐字範例；實際使用請依自身掛載點與需求調整。

---

## 結論

NonRAID 與 mergerfs 的搭配，是「**底層容錯 + 上層統一命名空間**」的經典組合，兩者設計上完全獨立、無特殊相依：

- **NonRAID 負責**：把多顆硬碟組成有 parity 保護的陣列、提供 `/dev/nmdXp1` 虛擬裝置、掛載各資料盤到 `/mnt/diskN`。
- **mergerfs 負責**：把這些掛載點合併成單一掛載點（如 `/mnt/storage`），並以 create policy 決定新檔案落點。
- **整合方式**：使用者自行安裝 mergerfs 並設定 fstab（或使用 `config=` 設定檔），**NonRAID 不提供自動化腳本**。
- **最需注意**：關機／服務停止順序（避免每次開機重跑 parity）、以及 mergerfs 本身無容錯（容錯全靠 NonRAID parity）。

---

[^nonraid-repo]: qvr. (n.d.). *qvr/nonraid: NonRAID - UnRAID-like storage for native Linux* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/qvr/nonraid （星數約 369、25 forks）

[^nonraid-readme]: qvr. (n.d.). *NonRAID README* [Computer software documentation]. GitHub. Retrieved 2026-12-11, from https://raw.githubusercontent.com/qvr/nonraid/main/README.md

[^mergerfs-repo]: trapexit. (n.d.). *trapexit/mergerfs: A featureful union filesystem* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs （星數約 6,009；最新版本 v2.42.0，2026-05-08）

[^mergerfs-qs]: trapexit. (n.d.). *QuickStart - mergerfs documentation*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/quickstart/

[^mergerfs-install]: trapexit. (n.d.). *Installation - mergerfs documentation*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/setup/installation/

[^faq]: trapexit. (n.d.). *Compatibility and Integration - mergerfs FAQ*. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/faq/compatibility_and_integration/

[^mover-repo]: monstermuffin. (n.d.). *monstermuffin/mergerfs-cache-mover* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/monstermuffin/mergerfs-cache-mover （星數約 99；最新版本 v1.4.3，2026-07-06）

[^webui]: phixxy. (n.d.). *phixxy/nonraid-webui* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/phixxy/nonraid-webui （星數 0）

[^mfs-unraid]: desertwitch. (n.d.). *desertwitch/mergerFS-unRAID* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/desertwitch/mergerFS-unRAID （專為商用 UnRAID 設計，非 NonRAID 一部分，已封存）

[^discussion69]: qvr. (2025, October 24). *nmdctl behavior questions* [Discussion #69]. GitHub Discussions. Retrieved 2026-12-11, from https://github.com/qvr/nonraid/discussions/69
