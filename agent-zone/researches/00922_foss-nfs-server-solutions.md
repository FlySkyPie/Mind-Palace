# 自由與開源（FOSS）NFS 伺服器解決方案調查

## 摘要

NFS（Network File System，網路檔案系統）是一套由 Sun Microsystems 於 1980 年代提出的分散式檔案系統協定，允許用戶端透過網路掛載遠端主機的目錄，彷彿存取本機磁碟一般[^nfs-def]。歷經數十年演進，協定本身已發展至 NFSv4.x 世代[^nfs-versions]。本報告調查目前在自由與開源軟體（Free and Open Source Software，FOSS）生態中，可作為 NFS 伺服器端的實作方案，涵蓋核心層（kernel-space）與使用者層（userspace）實作，並整理採用這些實作的開源 NAS 發行版，最後提供選型建議。

本報告為獨立文件，所有背景知識與引用皆收錄於本文中。

## 一、NFS 協定版本背景

在評估各種實作之前，需先理解 NFS 協定版本差異，因為不同 FOSS 實作支援的版本範圍差異極大：

| 版本 | 特性 | 狀態 |
|------|------|------|
| NFSv2 | 最早廣泛部署版本，僅支援 32 位元檔案大小 | 已淘汰 |
| NFSv3 | 加入 64 位元檔案大小、非同步寫入、更佳錯誤回報 | 仍廣泛使用 |
| NFSv4.0 | 整合掛載、鎖定、委派（delegation），改用單一 TCP 埠 | 主流 |
| NFSv4.1 | 加入 pNFS（平行 NFS）、工作階段（sessions） | 主流 |
| NFSv4.2 | 加入伺服器端複製、稀疏檔案、應用程式 I/O 提示 | 最新 |

NFSv3 與 NFSv4 最大的架構差異在於：NFSv4 將掛載協定（mount protocol）、鎖定（NLM）與狀態回報（NSM）整合進單一協定，並僅需一個 TCP 埠（預設 2049），大幅簡化防火牆設定[^nfs-versions]。

## 二、核心 FOSS NFS 伺服器實作

以下整理目前可用的開源 NFS 伺服器實作。依實作語言與執行空間分類。

```mermaid
graph TD
    A[FOSS NFS 伺服器] --> B[核心層實作]
    A --> C[使用者層實作]
    B --> B1[Linux kernel nfsd<br/>GPL-2.0]
    B --> B2[FreeBSD kernel nfsd<br/>BSD]
    B --> B3[Illumos/Solaris kernel<br/>CDDL]
    C --> C1[C 語言]
    C --> C2[Go 語言]
    C --> C3[Java 語言]
    C --> C4[Rust 語言]
    C1 --> C1a[NFS-Ganesha]
    C1 --> C1b[unfs3]
    C2 --> C2a[willscott/go-nfs]
    C3 --> C3a[dCache/nfs4j]
    C4 --> C4a[nfsserve]
    C4 --> C4b[nfs-rs]
```

### 2.1 Linux 核心 NFS 伺服器（kernel nfsd）與 nfs-utils

這是 Linux 上最標準、最廣泛部署的 NFS 伺服器實作。伺服器邏輯位於 Linux 核心原始碼樹的 `fs/nfsd/` 目錄，以核心模組（`nfsd`）形式運作；使用者空間則由 `nfs-utils` 套件提供 `rpc.nfsd`、`rpc.mountd`、`rpc.statd`、`exportfs` 等工具程式負責管理[^linux-nfsd][^nfs-utils]。

- **授權**：GPL-2.0（核心模組與 nfs-utils 皆同）
- **協定版本**：NFSv2（已棄用）、NFSv3、NFSv4.0、NFSv4.1、NFSv4.2，並支援 pNFS（block/SCSI/flex-file layout）[^nfs-utils]
- **實作語言**：C
- **執行空間**：核心層（伺服器核心）＋使用者空間（管理工具）
- **維護狀態**：隨 Linux 核心持續維護，是目前最活躍的實作

這是 Linux 發行版的預設選擇，絕大多數 NAS 發行版（見第三節）都採用此實作。由於直接運行於核心空間，效能最佳，但功能擴充需修改核心，彈性較低。

### 2.2 NFS-Ganesha

NFS-Ganesha 是一個完全在使用者空間運行的 NFS 伺服器，最初由法國 CEA（原子能與替代能源委員會）開發[^ganesha]。其最大特色是透過 FSAL（File System Abstraction Layer，檔案系統抽象層）架構，可後端串接多種儲存系統。

- **授權**：LGPLv3（或更新版本）
- **協定版本**：NFSv3、NFSv4.0、NFSv4.1（另支援 9p.2000L，惟 V15.9 後逐步移除）[^ganesha]
- **實作語言**：C
- **執行空間**：使用者空間
- **GitHub**：[github.com/nfs-ganesha/nfs-ganesha](https://github.com/nfs-ganesha/nfs-ganesha)，約 1,800 顆星[^ganesha-stars]
- **最新版本**：V15.14（2026-12-05 發布）[^ganesha-rel]

支援的 FSAL 後端包括 VFS（本機檔案系統）、CephFS、GlusterFS、GPFS、Lustre、RGW（S3 物件儲存）等，使其能作為軟體定義儲存（SDS）環境的統一檔案閘道。另支援 gRPC 監控、RDMA 與 pNFS[^ganesha]。由於在使用者空間運行，穩定性與可除錯性較佳，但需自行管理效能調校。

### 2.3 UNFS3

UNFS3 是一個輕量的使用者空間 NFSv3 伺服器，設計目標為簡單與可移植性[^unfs3]。

- **授權**：BSD 類型寬鬆授權
- **協定版本**：僅 NFSv3（除 `READDIRPLUS` 外的所有程序）
- **實作語言**：C
- **執行空間**：使用者空間
- **GitHub**：[github.com/unfs3/unfs3](https://github.com/unfs3/unfs3)，約 164 顆星[^unfs3-stars]
- **最新版本**：0.11.0（2026-03-28 發布）[^unfs3-rel]

可運行於 Linux、macOS、NetBSD、FreeBSD、Solaris、AIX、Irix 甚至 Windows，非常適合嵌入式或極簡環境。缺點是**不支援 NFSv4**，功能較陽春，不適合需要現代 NFS 特性的生產環境。

### 2.4 willscott/go-nfs

以 Go 語言撰寫的純使用者空間 NFS 伺服器，設計為可嵌入 Go 應用程式的函式庫[^gonfs]。

- **授權**：Apache-2.0
- **協定版本**：NFSv3、NFSv4.0（v0.1.0 加入位元組範圍鎖定）
- **實作語言**：Go
- **執行空間**：使用者空間
- **GitHub**：[github.com/willscott/go-nfs](https://github.com/willscott/go-nfs)，約 785 顆星[^gonfs-stars]
- **最新版本**：v0.1.0（2026-12-06 發布）[^gonfs-rel]

採用 `go-billy` 作為檔案系統抽象介面，支援唯讀與讀寫模式。適合需要在 Go 應用中內嵌 NFS 功能的場景（例如 rclone 等專案採用）。

### 2.5 dCache/nfs4j

由 dCache 分散式儲存專案開發的純 Java NFS 實作，為函式庫形式[^nfs4j]。

- **授權**：LGPLv2（或更新版本）
- **協定版本**：NFSv3、NFSv4.0、NFSv4.1（含 pNFS 的 nfsv4.1-files 與 flex-files layout）
- **實作語言**：Java（需 Java 17 以上）
- **執行空間**：使用者空間
- **GitHub**：[github.com/dCache/nfs4j](https://github.com/dCache/nfs4j)，約 269 顆星[^nfs4j-stars]
- **最新版本**：nfs4j-0.28.5（2026-08-19 發布）[^nfs4j-rel]

支援伺服器端複製、讀取委派、16MB 最大 I/O、RDMA 與遠端配額服務。已發布至 Maven Central，但在 dCache 專案的生產環境外，公開 API 仍標記為 beta[^nfs4j]。適合 Java 生態系的儲存系統整合。

### 2.6 nfsserve（Rust）

以 Rust 撰寫的 NFS 伺服器函式庫，原始作者為 xetdata，現由 Hugging Face 維護[^nfsserve]。

- **授權**：BSD-3-Clause
- **協定版本**：NFSv3（尚不完整，NFSv4 列為未來目標）
- **實作語言**：Rust
- **執行空間**：使用者空間
- **GitHub**：[github.com/huggingface/nfsserve](https://github.com/huggingface/nfsserve)，約 777 顆星[^nfsserve-stars]
- **最新版本**：無正式 GitHub Release 標籤

提供以 trait 為基礎的虛擬檔案系統抽象（`NFSFileSystem`），並內含 Portmapper、Mount 協定與 NFSv3 RPC 處理器。目前作為 Hugging Face `hf-mount` 的依賴用於生產環境，但實作仍不完整（缺少 `READDIR` 與連結建立等）[^nfsserve]。是 Rust 生態中最受矚目的 NFSv3 伺服器。

### 2.7 nfs-rs（Rust）

鎖定 NFSv4.2 的新興 Rust 實作，使用 Tokio 非同步 I/O[^nfsrs]。

- **授權**：MIT
- **協定版本**：NFSv4.2（最小實作）
- **實作語言**：Rust
- **執行空間**：使用者空間
- **GitHub**：[github.com/nfs-rs/nfs-rs](https://github.com/nfs-rs/nfs-rs)，約 0 顆星
- **最新版本**：v0.3.0（2026-10-20 發布）[^nfsrs-rel]

專案極新（僅 7 次提交），聲稱可達約 1.2 GB/s 循序讀取與 800 MB/s 寫入效能。屬於早期實驗階段，不建議用於生產[^nfsrs]。

### 2.8 libnfs（含伺服器範例）

libnfs 主要是一個 NFS **用戶端**函式庫，但專案內附有伺服器端範例（`servers/nfsd/nfsd.c`、`servers/nfsd/mountd.c`），基於相同 RPC 框架實作[^libnfs]。

- **授權**：LGPLv2.1 / GPLv3 / BSD（三重授權）
- **協定版本**：NFSv3、NFSv4.0、NFSv4.1、NFSv4.2
- **實作語言**：C
- **執行空間**：使用者空間
- **GitHub**：[github.com/sahlberg/libnfs](https://github.com/sahlberg/libnfs)，約 613 顆星[^libnfs]
- **最新版本**：libnfs-8.0.1（2026-11-17 發布）

需注意其伺服器部分較偏向參考實作／示範，並非完整生產級 NFS 伺服器[^libnfs]。

## 三、採用 FOSS NFS 伺服器的開源 NAS 發行版

多數開源 NAS 發行版並不自行開發 NFS 伺服器，而是整合第二節所述的實作。以下整理主要發行版：

| 發行版 | 授權 | 底層 NFS 實作 | 基礎系統 |
|--------|------|--------------|---------|
| TrueNAS SCALE / Community Edition | GPL-3.0（含部分專有元件） | Linux kernel nfsd（CORE 版為 FreeBSD kernel NFS） | Debian Linux |
| OpenMediaVault | GPL-3.0 | Linux kernel nfsd（nfs-kernel-server） | Debian Linux |
| XigmaNAS | BSD | FreeBSD kernel NFS | FreeBSD |
| Rockstor | GPL-3.0-or-later | Linux kernel nfsd | openSUSE |
| Amahi | GPL-3.0 | Linux kernel nfsd | Fedora Linux |

補充說明：

- **TrueNAS**：由 iXsystems 維護，是目前最主流的開源 NAS 作業系統之一。SCALE（Linux 版）已成為主要開發方向，CORE（FreeBSD 版）進入維護凍結狀態[^truenas]。GitHub 上的 middleware 儲存庫約 2,600 顆星。
- **OpenMediaVault（OMV）**：由 Volker Theile 主導，是 FreeNAS 0.7 分支演進而來，基於 Debian。GitHub 主要儲存庫約 7,100 顆星，社群活躍度高[^omv]。
- **XigmaNAS**：原名 NAS4Free，是原始 FreeNAS 0.7 程式碼庫的正統延續，基於 FreeBSD，使用 FreeBSD 核心的 NFS 伺服器[^xigmanas]。
- **Rockstor**：以 BTRFS 為核心的 NAS 發行版，基於 openSUSE，具備明確的 NFS 匯出管理功能[^rockstor]。
- **Amahi**：Fedora 基礎的家庭伺服器平台，但專案近年幾近停滯，主要儲存庫最後提交約在 2023 年，建議審慎評估其維護狀態[^amahi]。

```mermaid
graph LR
    subgraph 開源NAS發行版
      T[TrueNAS SCALE]
      O[OpenMediaVault]
      X[XigmaNAS]
      R[Rockstor]
      A[Amahi]
    end
    T --> K1[Linux kernel nfsd]
    O --> K1
    R --> K1
    A --> K1
    X --> K2[FreeBSD kernel nfsd]
```

需特別澄清：**Unraid 並非開源方案**，其作業系統核心為專有軟體（雖含 GPL 授權的核心元件），需付費授權，故不列入 FOSS 清單[^unraid]。

## 四、綜合比較表

| 實作 | 授權 | NFS 版本 | 語言 | 空間 | GitHub 星數 | 最新版本 |
|------|------|---------|------|------|------------|---------|
| Linux kernel nfsd | GPL-2.0 | v3, v4.0–4.2, pNFS | C | 核心層 | 見核心樹 | 隨核心持續更新 |
| nfs-utils | GPL-2.0 | （v3/v4 管理工具） | C | 使用者空間 | 2（鏡像） | 持續維護 |
| NFS-Ganesha | LGPLv3 | v3, v4.0, v4.1 | C | 使用者空間 | ~1,800 | V15.14（2026-12-05） |
| unfs3 | BSD | v3 僅限 | C | 使用者空間 | ~164 | 0.11.0（2026-03-28） |
| willscott/go-nfs | Apache-2.0 | v3, v4.0 | Go | 使用者空間 | ~785 | v0.1.0（2026-12-06） |
| dCache/nfs4j | LGPLv2+ | v3, v4.0, v4.1, pNFS | Java | 使用者空間 | ~269 | 0.28.5（2026-08-19） |
| nfsserve | BSD-3-Clause | v3（不完整） | Rust | 使用者空間 | ~777 | 無正式 Release |
| nfs-rs | MIT | v4.2（最小） | Rust | 使用者空間 | ~0 | v0.3.0（2026-10-20） |
| libnfs（伺服器範例） | LGPLv2.1/GPLv3/BSD | v3, v4.0–4.2 | C | 使用者空間 | ~613 | 8.0.1（2026-11-17） |

## 五、選型建議

依使用情境提供建議：

1. **一般 Linux 伺服器／NAS、追求效能與穩定性**：選擇 **Linux kernel nfsd + nfs-utils**。這是發行版預設、維護最活躍、效能最佳的方案[^linux-nfsd]。
2. **軟體定義儲存、需要串接 Ceph/GlusterFS/S3 等後端**：選擇 **NFS-Ganesha**。其 FSAL 架構可彈性後端串接，且使用者空間運行有利除錯[^ganesha]。
3. **嵌入式、極簡或跨平台需求**：選擇 **unfs3**，但僅限 NFSv3 且功能精簡[^unfs3]。
4. **需要在 Go 應用中內嵌 NFS 功能**：選擇 **willscott/go-nfs**[^gonfs]。
5. **Java 生態系整合**：選擇 **dCache/nfs4j**，功能完整且已用於生產[^nfs4j]。
6. **Rust 生態、實驗性質專案**：可評估 **nfsserve**，惟需注意其對 NFSv3 支援仍不完整[^nfsserve]。
7. **想要部署現成 NAS 系統**：**OpenMediaVault**（社群活躍、Debian 基礎）或 **TrueNAS SCALE** 為首選[^omv][^truenas]。

需要留意的是，使用者空間實作（如 NFS-Ganesha、go-nfs）在效能上通常不及核心層實作，但在可移植性、可除錯性與後端彈性上占優；核心層實作效能最佳，卻缺乏後端抽象能力。選型時應在效能與彈性之間權衡。

## 六、來源評估與限制

- 本報告基於網路搜尋與擷取工具彙整，部分版本號與發布日期可能隨時間變動；引用之擷取日期皆為 2026-12-11。
- GitHub 星數為擷取當下的近似值（顯示為約略值者以「~」標示），且會持續變動。
- 部分發行版的版本資訊在不同來源間存在不一致（例如 TrueNAS 的版本命名），本報告以官方文件為優先，讀者採用前應以官方發布頁面為準。
- 未能找到任何活躍維護的 Python 開源 NFS 伺服器實作；社群中的 `pynfs` 實為 NFS 協定測試套件，而非伺服器[^nfsrs]。

## 參考文獻

[^nfs-def]: Wikipedia. (n.d.). Network File System. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Network_File_System

[^nfs-versions]: Wikipedia. (n.d.). Network File System — Version history. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Network_File_System

[^linux-nfsd]: Linux NFS. (n.d.). nfsd(8) — Linux manual page. Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man8/nfsd.8.html

[^nfs-utils]: Linux NFS. (n.d.). nfs-utils repository. Retrieved 2026-12-11, from https://github.com/linux-nfs/nfs-utils

[^ganesha]: NFS-Ganesha Project. (n.d.). NFS-Ganesha: A user-space NFS server. Retrieved 2026-12-11, from https://github.com/nfs-ganesha/nfs-ganesha

[^ganesha-stars]: NFS-Ganesha Project. (n.d.). nfs-ganesha GitHub repository (star count approximately 1,800). Retrieved 2026-12-11, from https://github.com/nfs-ganesha/nfs-ganesha

[^ganesha-rel]: NFS-Ganesha Project. (2026, December 5). NFS-Ganesha V15.14 release. Retrieved 2026-12-11, from https://github.com/nfs-ganesha/nfs-ganesha/releases

[^unfs3]: UNFS3 Project. (n.d.). UNFS3: A user-space NFSv3 server. Retrieved 2026-12-11, from https://github.com/unfs3/unfs3

[^unfs3-stars]: UNFS3 Project. (n.d.). unfs3 GitHub repository (star count approximately 164). Retrieved 2026-12-11, from https://github.com/unfs3/unfs3

[^unfs3-rel]: UNFS3 Project. (2026, March 28). UNFS3 0.11.0 release. Retrieved 2026-12-11, from https://github.com/unfs3/unfs3/releases

[^gonfs]: Willscott. (n.d.). go-nfs: An NFSv3/NFSv4 server implementation in Go. Retrieved 2026-12-11, from https://github.com/willscott/go-nfs

[^gonfs-stars]: Willscott. (n.d.). willscott/go-nfs GitHub repository (star count approximately 785). Retrieved 2026-12-11, from https://github.com/willscott/go-nfs

[^gonfs-rel]: Willscott. (2026, December 6). go-nfs v0.1.0 release. Retrieved 2026-12-11, from https://github.com/willscott/go-nfs/releases

[^nfs4j]: dCache Project. (n.d.). nfs4j: A pure Java NFS implementation. Retrieved 2026-12-11, from https://github.com/dCache/nfs4j

[^nfs4j-stars]: dCache Project. (n.d.). dCache/nfs4j GitHub repository (star count approximately 269). Retrieved 2026-12-11, from https://github.com/dCache/nfs4j

[^nfs4j-rel]: dCache Project. (2026, August 19). nfs4j-0.28.5 release. Retrieved 2026-12-11, from https://github.com/dCache/nfs4j/releases

[^nfsserve]: Hugging Face. (n.d.). nfsserve: An NFS server implementation in Rust. Retrieved 2026-12-11, from https://github.com/huggingface/nfsserve

[^nfsserve-stars]: Hugging Face. (n.d.). huggingface/nfsserve GitHub repository (star count approximately 777). Retrieved 2026-12-11, from https://github.com/huggingface/nfsserve

[^nfsrs]: nfs-rs Project. (n.d.). nfs-rs: A minimal NFSv4.2 server in Rust. Retrieved 2026-12-11, from https://github.com/nfs-rs/nfs-rs

[^nfsrs-rel]: nfs-rs Project. (2026, October 20). nfs-rs v0.3.0 release. Retrieved 2026-12-11, from https://github.com/nfs-rs/nfs-rs/releases

[^libnfs]: Sahlberg, R. (n.d.). libnfs: NFS client library with server examples. Retrieved 2026-12-11, from https://github.com/sahlberg/libnfs

[^truenas]: iXsystems. (n.d.). TrueNAS documentation. Retrieved 2026-12-11, from https://www.truenas.com/docs/

[^omv]: OpenMediaVault Project. (n.d.). OpenMediaVault features. Retrieved 2026-12-11, from https://www.openmediavault.org/features.html

[^xigmanas]: Wikipedia. (n.d.). XigmaNAS. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/XigmaNAS

[^rockstor]: Rockstor Project. (n.d.). rockstor-core repository. Retrieved 2026-12-11, from https://github.com/rockstor/rockstor-core

[^amahi]: Amahi Project. (n.d.). amahi/platform repository. Retrieved 2026-12-11, from https://github.com/amahi/platform

[^unraid]: Wikipedia. (n.d.). Unraid. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Unraid
