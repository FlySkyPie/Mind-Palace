# SquashFS 是什麼？一份完整技術綜述

## 摘要

SquashFS 是一套專為 Linux 設計的**壓縮式唯讀檔案系統（compressed read-only file system）**。它的核心設計目標是「以最小的空間與額外負擔，提供高壓縮率的唯讀資料存取」，因此被廣泛應用於 Live CD/DVD、嵌入式系統、路由器韌體、套件封裝（snap、AppImage）、Android 系統分割區與 initramfs 等場景[^wiki]。本報告涵蓋其歷史、架構原理、壓縮與區塊設計、掛載選項、工具鏈、實際應用，以及與其他唯讀檔案系統（特別是 EROFS）的比較。

---

## 1. 定義與定位

SquashFS（內核程式碼中常寫作 Squashfs）是一套 Linux 的壓縮唯讀檔案系統。官方說明指出其定位為「一般唯讀檔案系統用途、封存用途（例如原本會使用 `.tar.gz` 的情境），以及在需要低額外負擔的受限區塊裝置／記憶體系統（例如嵌入式系統）」[^wiki][^sourceforge]。

它的關鍵特徵在於：**不只是檔案內容被壓縮，連 inode 與目錄（即中介資料 metadata）也被壓縮**，這讓整體容器的體積遠小於傳統的未壓縮檔案系統[^kernel-doc][^wiki]。

---

## 2. 歷史沿革

| 時間 | 事件 |
|---|---|
| 2002-10-23 | 版本 1.0 釋出，最初以核心外部修補（out-of-tree patch）形式維護[^wiki] |
| 2009 | 併入 Linux 主線核心（Linux 2.6.29），成為核心內建檔案系統之一[^wiki][^kernelconfig] |
| Linux 2.6.34 | 新增 LZMA 與 LZO 壓縮支援[^wiki] |
| Linux 2.6.38 | 新增 LZMA2（xz 所使用者）壓縮支援[^wiki] |
| Linux 3.19 | 新增 LZ4 壓縮支援[^wiki] |
| Linux 4.14 | 新增 Zstandard（zstd）壓縮支援[^wiki] |

SquashFS 由 Phillip Lougher 與 Robert Lougher 開發。其使用者空間工具（`mksquashfs`、`unsquashfs`）以 GNU 通用公眾授權條款（GPL）釋出[^wiki]。

內核設定的主開關為 `CONFIG_SQUASHFS`（位於 `fs/squashfs/Kconfig`），模組名稱為 `squashfs.ko`[^kernelconfig][^lkddb]。

---

## 3. 架構與技術原理

### 3.1 為何是唯讀？

SquashFS 是唯讀的，因為它被設計用於「資料不變」的**散布與封存**情境。當需要在唯讀基底之上提供可寫入環境時，典型做法是搭配**聯合掛載（union mount）**檔案系統，例如 UnionFS、OverlayFS 或 aufs，將可寫層疊在壓縮的唯讀基底之上[^wiki]。

```mermaid
graph TD
    A[使用者所見的檔案系統] --> B[OverlayFS / aufs 聯合掛載]
    B --> C[可寫上層<br/>tmpfs 或磁碟]
    B --> D[唯讀下層<br/>SquashFS 壓縮映像]
    D --> E[檔案資料區塊]
    D --> F[inode 與目錄中介資料]
    D --> G[擴充屬性 xattr]
```

### 3.2 壓縮層次與區塊大小

SquashFS 支援的區塊大小從 **4 KiB 到最大 1 MiB**，預設為 **128 KiB**。使用較大的區塊（如 128K）可達到比一般 4K 區塊更高的壓縮率，代價是解壓縮時需要較多記憶體[^kernel-doc][^sourceforge]。內核說明文件指出：

> "Block sizes greater than 4K are supported up to a maximum of 1 Mbytes (default block size 128K)."[^kernel-doc]

中介資料（inode 與目錄）則以 **8 KiB 區塊**為單位壓縮。每個壓縮區塊前綴有 2 位元組的長度欄位，其最高位元用來標示該區塊是否為未壓縮（當壓縮後反而變大，或使用 `-noI` 選項時）[^kernel-doc]。

### 3.3 Inode 與目錄的極致精簡

SquashFS 的 inode 與目錄資料高度緊實、以**位元組邊界**打包，平均每個壓縮後 inode 僅約 **8 位元組**（實際長度依檔案類型而異：一般檔案、目錄、符號連結、區塊／字元裝置各有不同）[^kernel-doc][^sourceforge]。inode 並非對齊區塊邊界，而是「跨壓縮區塊」存放，並以 64 位元編號定位：高 48 位元表示所屬壓縮中介資料區塊的位置，低 16 位元表示該區塊內的位元組位移[^kernel-doc]。

目錄方面，SquashFS 採用排序目錄並附帶索引，因此「無論目錄多長，查找只需解壓縮**一個**中介資料區塊」，且幾乎不增加記憶體與儲存額外負擔[^kernel-doc]。

### 3.4 檔案大小與檔案系統容量

官方規格宣稱檔案與檔案系統皆可支援至 2⁶⁴ 位元組（16 EiB）等級[^wiki][^sourceforge]。不過在實務上，對於大於 256 MiB 的檔案，SquashFS 使用「索引快取（index cache）」將區塊索引對應到磁碟位置；此機制可處理最大約 **1.75 TiB** 的檔案，同時維持節省空間的磁碟區塊清單。索引快取預設僅使用 **16 KiB** 記憶體[^kernel-doc]。

### 3.5 重複資料刪除與 fragment

- **檔案重複偵測**：相同內容的檔案會被偵測並移除重複項[^sourceforge]。
- **Fragment**：小檔案（尾端片段）會被集中打包，減少區塊浪費；`mksquashfs` 提供 `-no-fragments` 可停用此行為[^mksquashfs]。
- **擴充屬性（xattr）去重複**：xattr 值可選擇「行外（out of line）」儲存，這不僅讓大型值不佔用掃描路徑、提升查找效能，也允許值被去重複[^kernel-doc]。

### 3.6 擴充屬性與 NFS 匯出

- **xattr 支援**：支援。xattr 清單會被打包進壓縮的 8K 中介資料區塊；inode 儲存 32 位元的 xattr id，透過第二層查找表對應到實際位置[^kernel-doc]。
- **NFS 匯出**：支援（可選）。除非使用 `-no-exports` 停用，否則映像中會包含一份 inode 編號對應到磁碟位置的查找表，用於將 filehandle 中的 inode 編號映射回磁碟位置，並在匯出程式碼中重建已過期／被清除的 inode[^kernel-doc]。
- **ACL 支援**：無（列於待辦事項）[^kernel-doc]。

### 3.7 效能特性與快取

- **解壓縮執行緒模式**：預設為單執行緒（`single`），可將 CPU 與記憶體使用降到最低，但在多核機器上的平行 I/O 工作負載會因等待解壓縮器而表現不佳；`multi` 模式最多為每核心兩個平行解壓縮器，`percpu` 模式為每核心最多一個；亦可直接指定執行緒數（上限為 `num_online_cpus() * 2`）[^kernel-doc]。
- **中介資料／fragment 快取**：內建兩個小型快取，避免重複解壓縮最近存取過的中介資料與 fragment 區塊；檔案資料區塊則使用一般的頁面快取（page cache）[^kernel-doc]。
- **直接解壓縮**：核心可設定 `CONFIG_SQUASHFS_FILE_DIRECT`，將檔案資料直接解壓縮進頁面快取，省去一次記憶體複製以提升效能[^kernelconfig]。

---

## 4. 支援的壓縮演算法

| 演算法 | 加入核心版本 | 備註 |
|---|---|---|
| gzip（zlib） | 1.0（2002，原始版本） | 預設；可調 compression-level 1–9（預設 9）、window-size、strategy[^wiki][^mksquashfs] |
| LZMA | Linux 2.6.34 | [^wiki] |
| LZO | Linux 2.6.34 | 針對嵌入式系統；多種 algorithm 變體[^wiki][^kernelconfig] |
| xz（LZMA2） | Linux 2.6.38 | 壓縮率較佳、CPU 負擔較高；支援 BCJ 過濾器與 dict-size[^wiki][^mksquashfs] |
| LZ4 | Linux 3.19 | 針對嵌入式系統；有 `-Xhc` 高壓縮模式[^wiki][^mksquashfs] |
| Zstandard（zstd） | Linux 4.14 | 壓縮率優於 zlib、CPU 負擔低於 xz；level 範圍 -131072..-1 或 1..22（預設 15）[^wiki][^mksquashfs] |

內核說明文件總結其使用壓縮器為「zlib、lz4、lzo、xz 或 zstd」[^kernel-doc]。

---

## 5. 工具鏈與使用方式

使用者空間工具以 `squashfs-tools` 專案提供，原始碼託管於 GitHub（plougher/squashfs-tools），授權為 GPL-2.0，最新版本為 **4.7.5**（2026-03-01 釋出），截至 2026-12-11 約有 **947 顆星**[^github]。

### 5.1 建立映像：`mksquashfs`

基本用法：

```bash
# 以預設 gzip 壓縮、128K 區塊建立映像
mksquashfs DIRECTORY IMAGE.SQFS

# 使用 1 Mbyte 區塊與 Zstandard 壓縮
mksquashfs DIRECTORY IMAGE.SQFS -b 1M -comp zstd

# 讓所有檔案皆屬於 root
mksquashfs DIRECTORY IMAGE.SQFS -all-root
```

常見選項[^mksquashfs]：

- `-b BLOCK-SIZE`：設定資料區塊大小（預設 128K，可加 K/M 後綴）。
- `-comp COMP`：選擇 gzip（預設）、lzo、lz4、xz、zstd、lzma。
- `-noI`／`-noD`／`-noF`／`-noX`／`-no-compression`：分別關閉 inode／資料／fragment／xattr 壓縮，或全面關閉壓縮。
- `-repro`：建立可重現（reproducible）映像，將建置時間設為最新 inode 時間戳。
- `-mem SIZE`：指定快取可用的實體記憶體量。
- `-processors NUMBER`：指定使用的處理器數量（預設為全部）。
- `-no-duplicates`：停用重複檔案偵測。
- `-no-exports`：停用 NFS 匯出查找表。

### 5.2 掛載選項

SquashFS 於掛載時可指定[^kernel-doc]：

- `errors=continue|panic`：遇到錯誤時繼續（預設）或觸發 kernel panic（便於分析損毀）。
- `threads=single|multi|percpu|N`：選擇解壓縮模式或執行緒數（行為依核心是否設定 `SQUASHFS_CHOICE_DECOMP_BY_MOUNT` 而異）。

### 5.3 解開映像：`unsquashfs`

`unsquashfs` 可將映像解開，例如檢查 snap 套件內容：

```bash
snap download "snap name"
unsquashfs "snap name"
```

解開後通常可見到 `/bin`、`/lib`、`/usr`、`/meta`（含 `snap.yaml`）與 `/snap` 等目錄[^snapcraft]。

---

## 6. 實際應用場景

SquashFS 被大量專案採用，主要場景如下：

- **Live CD／DVD**：Arch Linux、Clonezilla、Debian、Fedora、Gentoo Linux、KDE neon、Kali Linux、Linux Mint、NixOS、Salix、Ubuntu、openSUSE 等發行版的 Live 版本[^wiki]。
- **嵌入式系統／路由器韌體**：OpenWrt、DD-WRT 等嵌入式發行版[^wiki]。
- **可攜式應用**：AppImage 專案使用 SquashFS 作為其封裝格式[^wiki]。
- **套件封裝（snap）**：snap 格式本身就是一個 SquashFS 檔案系統，副檔名為 `.snap`，安裝時由 `snapd` 以唯讀迴路裝置掛載於 `/snap/<snap name>/<revision>`[^snapblog][^snapforum]。
- **Android 系統分割區**：部分 Android 版本（如 Android Nougat）的 system 分割區採用 SquashFS[^wiki]。
- **Chromecast**：韌體映像中使用[^wiki]。
- **Initramfs 與聯合掛載系統**：Debian Live、Mandriva One、Puppy Linux、Salix Live、Slax 等採用「SquashFS + 聯合掛載」組合以提供可寫入的即時環境[^wiki]。
- **其他**：Tiny Core Linux（用於封裝擴充套件）、Linux Terminal Server Project（LTSP）、Splashtop OS 等[^wiki]。

---

## 7. 與 EROFS 的比較

近年來，另一套唯讀映像檔案系統 **EROFS**（Enhanced Read-Only File System）在容器情境中受到關注，並常被拿來與 SquashFS 對比。兩者差異如下[^pistack][^erofs-containerd][^erofs-docs]：

| 特性 | EROFS | SquashFS |
|---|---|---|
| 核心支援 | Linux 5.4+ | Linux 2.6+ |
| 隨機存取 | 優異（固定大小區塊） | 良好（可變大小區塊） |
| 掛載速度 | 最快 | 快 |
| 去重複 | 無 | 有 |
| 延遲拉取（lazy pulling） | 可（透過 stargz-snapshotter） | 原生不支援 |
| 成熟度 | 成長中（2019+） | 成熟（2003+） |
| 典型用途 | Android、containerd | Live CD、snap 套件 |

關鍵技術差異在於壓縮輸出方式：EROFS 採固定大小輸出壓縮，可對任意檔案進行真正的隨機存取，不需讀取先前的壓縮資料；SquashFS 採可變大小區塊，隨機存取時需從區塊開頭解壓縮起[^pistack]。此外，SquashFS 原生不支援延遲拉取，整個映像必須先完整存在本機才能掛載[^pistack]。

在容器領域，containerd 提供原生 **EROFS snapshotter**，可將 OCI 映像層轉換為 EROFS 格式的 blob，並為每個作用中的 snapshot 準備 OverlayFS 掛載；對於 runC 容器而言，此舉能提升映像解包效能、強化資料持久性保證（透過 `FS_IMMUTABLE_FL` 與 fsverity 提供完整資料保護），並支援以指定大小的區塊裝置作為 OverlayFS 上層以限制可寫層的磁碟配額[^erofs-containerd]。

---

## 8. 優點與限制

**優點**

- 高壓縮率：檔案、inode、目錄全面壓縮，平均 inode 僅約 8 位元組[^kernel-doc][^sourceforge]。
- 低額外負擔：區塊緊密打包、目錄查找僅需解壓一個中介資料區塊[^kernel-doc]。
- 大容量：支援 64 位元檔案系統與檔案、完整 uid/gid、硬連結與時間戳[^kernelconfig]。
- 支援多種壓縮演算法，可依壓縮率／速度需求權衡[^wiki][^mksquashfs]。
- 支援 xattr 與 NFS 匯出，並具去重複能力[^kernel-doc]。

**限制**

- **唯讀**：無法直接寫入，需搭配 OverlayFS／aufs 等聯合掛載才能提供可寫層[^wiki]。
- **無原生 ACL 支援**[^kernel-doc]。
- **無原生延遲拉取**：映像需完整存在本機[^pistack]。
- **可變大小區塊**導致隨機存取效能不如固定區塊設計的 EROFS[^pistack]。
- 預設單執行緒解壓縮在平行 I/O 工作負載下效能較差（可透過 `threads=` 選項調整）[^kernel-doc]。

---

## 9. 結論

SquashFS 自 2002 年問世、2009 年併入 Linux 主線以來，已成為 Linux 生態中壓縮唯讀檔案系統的事實標準之一。它以「檔案＋inode＋目錄全面壓縮、極簡中介資料、可調區塊大小」為核心設計，換取極高的空間效率與低額外負擔，因而廣泛應用於 Live 系統、嵌入式裝置、套件封裝（snap、AppImage）與 Android 等場景。其唯讀特性並非缺陷，而是刻意的設計取捨：透過與 OverlayFS 等聯合掛載技術結合，即可在保有高壓縮率的同時提供可寫入的執行環境。面對容器與行動裝置對「隨機存取」與「延遲拉取」的新需求，EROFS 正逐漸成為部分情境的替代選項，但 SquashFS 憑藉成熟度、去重複能力與極廣的部署基礎，短期內仍是不可取代的基礎技術。

---

## 參考文獻

[^wiki]: Wikipedia. (n.d.). SquashFS. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/SquashFS

[^kernel-doc]: Linux Kernel Documentation. (n.d.). SquashFS 4.0. Retrieved 2026-12-11, from https://docs.kernel.org/filesystems/squashfs.html

[^kernelconfig]: kernelconfig.io. (n.d.). CONFIG_SQUASHFS. Retrieved 2026-12-11, from https://www.kernelconfig.io/config_squashfs

[^lkddb]: Linux Kernel Driver DataBase. (n.d.). SQUASHFS. Retrieved 2026-12-11, from https://cateee.net/lkddb/web-lkddb/SQUASHFS.html

[^sourceforge]: SquashFS. (n.d.). Squashfs overview. Retrieved 2026-12-11, from https://web.archive.org/web/20181226185958/http://squashfs.sourceforge.net/

[^github]: plougher. (2026). squashfs-tools: tools to create and extract Squashfs filesystems [Computer software]. Retrieved 2026-12-11, from https://github.com/plougher/squashfs-tools

[^mksquashfs]: Debian. (n.d.). mksquashfs(1) manual page. Retrieved 2026-12-11, from https://manpages.debian.org/testing/squashfs-tools/mksquashfs.1.en.html

[^snapblog]: Canonical. (n.d.). What's in a snap? Retrieved 2026-12-11, from https://snapcraft.io/blog/whats-in-a-snap

[^snapforum]: Snapcraft Forum. (n.d.). The snap format. Retrieved 2026-12-11, from https://forum.snapcraft.io/t/the-snap-format/698

[^pistack]: Pi Stack. (2026, May 24). Self-hosted read-only filesystem containers: EROFS vs SquashFS vs zstd guide. Retrieved 2026-12-11, from https://www.pistack.xyz/posts/2026-05-24-self-hosted-readonly-filesystem-containers-erofs-vs-squashfs-vs-zstd-guide/

[^erofs-containerd]: containerd. (n.d.). EROFS snapshotter. Retrieved 2026-12-11, from https://github.com/containerd/containerd/blob/main/docs/snapshotters/erofs.md

[^erofs-docs]: EROFS Documentation. (n.d.). Image filesystem. Retrieved 2026-12-11, from https://erofs.docs.kernel.org/en/latest/imagefs.html
