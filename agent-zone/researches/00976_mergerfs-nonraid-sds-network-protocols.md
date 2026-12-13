# mergerfs + NonRAID 以網路協定暴露為 SDS 的可行方案

## 摘要

mergerfs 是一個以 FUSE 實作的聯合檔案系統（union filesystem），NonRAID 則是在核心層提供即時 parity 保護、但保留「每顆磁碟各自獨立檔案系統」的儲存陣列驅動。兩者搭配可形成「本機統一視圖 + 容錯」的儲存池[^cmp][^nonraid]。問題在於：**若要把這個儲存池暴露成軟體定義儲存（SDS, Software Defined Storage）對外提供服務，該用什麼網路協定？**

直接把 mergerfs 以 **NFS** 匯出存在 FUSE 相性問題：NFS 使用 `name_to_handle_at` / `open_by_handle_at` 這組與 FUSE 節點生命週期衝突的核心介面，導致必須加上 `never-forget-nodes`、`inodecalc=path-hash` 等變通設定，且維護者直言「NFS 無法真正可靠運作」[^remotenfs][^disc1304]。

本報告的核心結論：

| 分類 | 協定 | 是否適合 | 關鍵理由 |
|---|---|---|---|
| 檔案層（POSIX 最推薦） | **SMB / CIFS（Samba）** | ✅ 最佳 | 官方明文「不需特殊設定」，SMB 不使用 NFS 的 handle 介面[^remotenfs][^smb] |
| 檔案層（輕量） | SFTP / SSHFS | ✅ 佳 | SSHFS 本身即 FUSE，官方列為無已知問題[^remotenfs][^sshfs] |
| 檔案層（跨平台） | WebDAV | ⚠️ 可 | 伺服器端為純使用者空間程式，無 FUSE 問題；但 HTTP 開銷使吞吐較低[^webdav] |
| 物件層（SDS 原生） | **S3（經 rclone serve s3 / SeaweedFS / Garage）** | ✅ 佳 | 直接以物件 API 提供 SDS，繞開檔案層 handle 問題[^rcloneserve][^seaweed][^garage] |
| 虛擬化共享 | virtiofs / 9P | ⚠️ 限 VM | 僅限同機 VM；且 virtiofs 為 FUSE-on-FUSE，有穩定性風險[^virtiofs][^vfsissues] |
| 區塊層 | iSCSI / NBD | ❌ 不可 | 屬區塊層協定，本質上無法匯出「目錄」[^iscsi][^nbd] |
| 區塊層（NFS 替代品） | NFS-Ganesha | ❌ 無效 | 其 VFS FSAL 同樣依賴 `name_to_handle_at`，無法繞過 FUSE 限制[^ganesha] |

一句話總結：**想以 POSIX 檔案分享對外，選 Samba/SMB；想以 SDS 原生 API 對外，選 S3（rclone serve s3 或 SeaweedFS）；區塊協定與 NFS 系（含 Ganesha）都不適合。**

---

## 1. 問題根源：為何 NFS 與 FUSE 不合

要理解「該換什麼協定」，必須先理解「為何 NFS 不行」。

- **NFS 是具狀態（stateful）協定**：它依賴穩定的檔案句柄（file handle）與 inode 值。核心的 NFS 伺服器（knfsd）與多數伺服器端實作，會以 `name_to_handle_at` / `open_by_handle_at` 這組系統呼叫，把「路徑名稱」轉成「檔案句柄」，之後再從句柄反查 inode[^ganesha][^remotenfs]。
- **FUSE 不保證 inode／節點恆定**：FUSE 檔案系統（mergerfs）的節點可能在核心要求「忘掉」（forget）後被釋放；而同一個路徑也可能因底層 branch 改變而對應到不同 inode。這與 NFS 對句柄穩定性的要求直接衝突[^remotenfs][^disc1304]。
- **推論**：任何**同樣使用 NFS 句柄機制**的伺服器（包括使用者空間的 **NFS-Ganesha**）都會遇到相同限制。NFS-Ganesha 的 VFS FSAL 官方文件直接寫明它「使用 `name_to_handle_at` 與 `open_by_handle_at` 系統呼叫」，且 FUSE 只有在實作 `encode_fh` 時才可能支援[^ganesha]。實務上搜尋 Ganesha 與 mergerfs 的議題追蹤器皆為零結果，並無成功案例[^ganesha]。

因此，「換掉 NFS」的真正判準是：**該協定的伺服器端是否透過一般 POSIX 系統呼叫（open/read/write）存取檔案，而非依賴 NFS 式的檔案句柄。** 使用者空間程式（Samba、WebDAV 伺服器、SFTP 伺服器）大多屬於前者，因此天然避開此問題。

---

## 2. 最佳解：SMB / CIFS（Samba）

### 2.1 官方立場

mergerfs 官方「Remote Filesystems」文件對 SMB 有明確且正面的說明：

> 「Samba 及其他以 SMB 提供 Linux 檔案系統的方式，應該能與 mergerfs 正常搭配。這些服務通常不使用 NFS 所用的相同技術，因此沒有相同的問題。**匯出 mergerfs 使用 Samba 不需要特殊設定。**」[^remotenfs]

> （在 NFS 章節中）「NFS 與 FUSE 彼此搭配並不完美……如果你遇到問題，改用 Samba/SMB 可能值得一試。」[^remotenfs]

### 2.2 為何 SMB 沒有 FUSE 問題

Samba 的 `smbd` 是**純使用者空間常駐程式**，它與一般應用程式一樣，透過標準 POSIX 系統呼叫存取 mergerfs 掛載點；**SMB 協定本身不要求伺服器端提供 NFS 式的檔案句柄**。因此前面 §1 的衝突在此不成立，也**不需要** `never-forget-nodes`、`inodecalc=path-hash` 這類 NFS 專用參數[^remotenfs][^smb]。

### 2.3 已知注意事項

| 問題 | 說明 | 處理方式 |
|---|---|---|
| 跨目錄 rename 回傳 `EXDEV` | mergerfs 在跨 branch 移動時可能回傳 `EXDEV`（cross-device），部分 SMB 用戶端（如舊版 macOS SMB、舊 GVFS）會轉譯成 `EIO` 而失敗[^smb] | 於 Samba 設定 `vfs objects = crossrename`，或改用複製後刪除[^smb] |
| Android 檔案管理器刪檔報錯 | Samba 既有 bug，檔案實際已刪除[^remotenfs] | 升級至 Samba 4.21+[^remotenfs] |
| 效能（LUKS + ext4 + mergerfs + Samba） | 曾有使用者回報速度劇烈擺動；底層改用 XFS 後穩定[^smb] | 底層檔案系統優先選 XFS[^smb] |

### 2.4 補充：ksmbd 不宜作為生產選擇

除了使用者空間的 Samba，Linux 核心另有內建的 SMB 伺服器 **ksmbd**。惟截至 2026 年底，核心文件仍標示其為 **EXPERIMENTAL（實驗性）**，且 2025–2026 年間持續出現高風險漏洞（含 2026 年 10 月兩項 CVSS 9.0 的遠端程式碼執行漏洞，部分在修補釋出前即已公開），企業採用率極低[^ksmbd][^ksmbdrce]。因此**建議使用 Samba（使用者空間 smbd），而非 ksmbd**[^ksmbd]。

`/etc/samba/smb.conf` 基本設定示例（依官方「不需特殊設定」的原則）：

```ini
[pool]
  path = /mnt/pool
  read only = no
  browseable = yes
  # 僅在遇到跨目錄移動失敗時才需要：
  # vfs objects = crossrename
```

---

## 3. 其他檔案層協定

### 3.1 SFTP / SSHFS

mergerfs 官方文件對 SSHFS 表示「與 mergerfs 併用沒有已知問題」[^remotenfs]。其關鍵在於：**SSHFS 本身就是一個 FUSE 檔案系統**（由 FUSE 作者 Miklos Szeredi 改寫），伺服器端只需一個標準 SSH 服務，透過一般檔案系統存取 mergerfs；FUSE 只出現在**用戶端**，伺服器端完全不涉及 FUSE 句柄問題[^sshfs]。

- 優點：無需額外伺服器軟體、穿透防火牆容易、FUSE-on-FUSE 在此被證明可行[^sshfs]。
- 缺點：效能通常不如 SMB/NFS，官方亦建議加上快取等參數[^remotenfs]。
- 若需要完整的 MFT（受管檔案傳輸）功能（多協定、Web 管理介面、AD/LDAP），可改用 **SFTPGo**（約 12.9k ★，支援 SFTP/SCP/FTP(S)/HTTP(S)/WebDAV）[^sftpgo]。

### 3.2 WebDAV

WebDAV 伺服器（如 `rclone serve webdav`、`hacdias/webdav`、Apache `mod_dav`、SFTPGo）皆為使用者空間程式，直接服務既有目錄，因此**伺服器端沒有 FUSE 問題**；FUSE 僅可能出現在用戶端（如 davfs2）[^webdav][^davfs2]。

整理如下：

| 伺服器 | 星數 | 狀態 | 完整 WebDAV | 備註 |
|---|---|---|---|---|
| `rclone serve webdav` | ~61.7k（rclone 本體） | 活躍 | 部分（無完整 PROPPATCH/LOCK） | 最易上手，可搭 VFS 快取[^webdav][^rcloneserve] |
| hacdias/webdav | ~6.0k | 活躍 | 完整（RFC 4918） | 極輕量（單一 ~8MB 執行檔）[^webdav] |
| SFTPGo | ~12.9k | 活躍 | 完整 | 功能齊全但較重[^webdav][^sftpgo] |
| Apache `mod_dav` | — | 活躍 | 完整（Class 1/2） | 需整個 Apache，最成熟[^webdav] |

**效能權衡**：在 1 Gbps 網路上，NFSv4 與 SMB3 皆可達 900+ Mbps，而 WebDAV（HTTPS）約 400–600 Mbps，因 HTTP + TLS 開銷而較低。WebDAV 較適合遠端／臨時存取，不建議用於高碼率媒體串流[^webdav]。

### 3.3 9P / virtiofs（僅限 VM 情境）

- **virtiofs**：設計上就是「以 FUSE 協定重寫的 VM 共享檔案系統」，guest 為 FUSE 用戶端、host 端的 `virtiofsd` 為伺服器；它**沒有網路層**，僅能同機 VM 對 host 使用[^virtiofs]。惟在 mergerfs 上跑 virtiofs 屬於 **FUSE-on-FUSE 疊層**，社群回報過檔名建立／改名失敗（#999）與高負載下 segfault（#1468）等問題[^vfsissues]。
- **9P / virtio-9p**：Linux 核心原生支援的檔案協定（`v9fs`），可用於 VM 與 host 之間共享目錄，屬核心層用戶端而非 FUSE，因此不受 FUSE 句柄問題影響；但 mergerfs 文件並未提及，且其快取模式較為特殊，屬小眾選項[^9p]。

---

## 4. 真正意義上的 SDS：物件／分散式儲存層

若目標是「把 mergerfs + NonRAID 池以 SDS 形式暴露」，比檔案協定更貼近 SDS 概念的做法，是**在其上疊一層物件或分散式儲存服務**，並提供 S3 等 API。

### 4.1 最輕量的選擇：rclone serve

rclone 內建 `serve` 子命令，可直接把**任意本機目錄**以多種協定提供[^rcloneserve]：

| 子命令 | 協定 | 起始版本 |
|---|---|---|
| `rclone serve s3` | S3（相容 API） | v1.65（實驗性） |
| `rclone serve webdav` | WebDAV | v1.39 |
| `rclone serve sftp` | SFTP | v1.48 |
| `rclone serve ftp` | FTP | v1.44 |
| `rclone serve nfs` | NFSv3 | v1.65（實驗性） |
| `rclone serve http` / `dlna` / `restic` / `docker` | 其他 | — |

示例：把 mergerfs 池以 S3 與 WebDAV 同時提供（rclone 本體約 61.7k ★，最新版 v1.76.x）[^rcloneserve]：

```bash
rclone serve s3     /mnt/pool --addr :8333
rclone serve webdav /mnt/pool --addr :8080 --user alice --pass secret
```

優點：單一執行檔、MIT 授權、維護活躍、直接吃既有目錄，是「目錄 → SDS API」最省事的橋接方式[^rcloneserve]。注意 `serve s3` 與 `serve nfs` 仍標示為實驗性，重要環境應先驗證[^rcloneserve]。

### 4.2 完整 S3 服務

- **SeaweedFS**（約 36.6k ★，Apache 2.0）：提供極完整的 S3 API（版本控制、物件鎖、生命週期、presigned URL、multipart 等），並支援 FUSE 掛載與 WebDAV。其 volume 伺服器可指向任意目錄（含 mergerfs 池）；惟它採自有 volume 格式，**既有檔案需先匯入**才會出現在 S3 視圖中[^seaweed]。
- **Garage**（Deuxfleurs，約 5.0k ★，AGPLv3）：輕量分散式 S3 相容物件儲存。`data_dir` / `metadata_dir` 即指向本機 POSIX 目錄，支援多顆硬碟。設計上**明確不追求 POSIX/FUSE 相容**，因此與 mergerfs 的關係是「mergerfs 作為其底層資料目錄」而非「把 mergerfs 當檔案系統匯出」[^garage]。
- **MinIO**：注意其開源倉庫已於 **2026-04-25 由擁有者封存**，標示「THIS REPOSITORY IS NO LONGER MAINTAINED」，後續轉為商業版 **AIStor**。基於維護性考量，**不建議新建採用**[^minio]。

### 4.3 分散式檔案系統層

- **GlusterFS**（約 5.3k ★）：其「brick」即為既有 POSIX 檔案系統上的目錄，理論上可置於 mergerfs 池，但屬「FUSE 疊 FUSE」且與 mergerfs 功能高度重疊，通常二選一[^sdsother]。
- **MooseFS**（約 2.0k ★）：chunkserver 路徑可指向任意目錄，同上屬疊層[^sdsother]。
- **Ceph / JuiceFS**：Ceph OSD 需專用區塊裝置或 XFS 分割區，不適合疊在既有目錄上；JuiceFS 資料存放於物件儲存（可為本機磁碟）＋外部 metadata 引擎，屬雲原生方向，非「既有目錄對外暴露」用途[^sdsother]。

---

## 5. 為何區塊層協定不可行

iSCSI、NBD、LIO、`tgt`、`qemu-nbd` 等皆為**區塊層（block-level）**技術：它們匯出的是 LUN（一段連續的位元組範圍），用戶端得到的是原始區塊裝置，必須自行分割、格式化、掛載後才會看到檔案與目錄[^iscsi][^nbd]。

- LIO 的 `fileio` backstore 是「把一個**檔案**當成磁碟映像」，而非匯出目錄[^iscsi]。
- NBD 協定規範也只處理「一段位元組範圍」，其後端可以是檔案或區塊裝置[^nbd]。
- mergerfs 官方說明其為「邏輯上合併多個檔案系統**路徑**，不是區塊裝置、不是檔案系統掛載」[^iscsi]。

因此在架構上，**無法**把 mergerfs 目錄「包成」iSCSI/NBD 對外分享；區塊層若要用，只能反過來（先有區塊裝置，再於其上格式化後掛載）。同樣地，**NFS-Ganesha** 作為 knfsd 的替代品也無法繞過 §1 的 FUSE 限制[^ganesha]。

---

## 6. 決策建議

```mermaid
flowchart TD
    Q0{存取端需求?}
    Q0 -- POSIX 檔案分享 --> Q1{用戶端作業系統?}
    Q1 -- Windows/macOS/Linux 混合 --> SMB["SMB/CIFS (Samba)<br/>✅ 官方推薦、免特殊設定"]
    Q1 -- Linux 為主 --> SFTP["SFTP/SSHFS 或 SMB"]
    Q1 -- 需穿透防火牆/遠端 --> DAV["WebDAV (rclone serve webdav / hacdias)"]
    Q0 -- 物件 API / SDS 原生 --> S3["S3 (rclone serve s3 或 SeaweedFS)"]
    Q0 -- 同機 VM 共享 --> VM["virtiofs / 9P<br/>⚠️ FUSE-on-FUSE 風險"]
    Q0 -- 需要區塊裝置 --> BLK["iSCSI/NBD<br/>❌ 無法匯出目錄"]
```

**推薦優先序（以 mergerfs + NonRAID 池為前提）：**

1. **SMB/Samba**：最貼近「取代 NFS」的需求，官方明文支援且免特殊參數；遇到跨目錄移動問題時加 `vfs objects = crossrename`[^remotenfs][^smb]。
2. **S3（rclone serve s3 或 SeaweedFS）**：若目標是貨真價實的 SDS API，直接提供 S3 介面；rclone serve 最輕量，SeaweedFS 功能最完整[^rcloneserve][^seaweed]。
3. **WebDAV / SFTP**：跨平台、穿透防火牆友善；WebDAV 吞吐較低（約 400–600 Mbps），適合遠端或非高碼率用途[^webdav]。
4. **避免**：NFS 系（含 NFS-Ganesha）、iSCSI/NBD（技術上不可行）、ksmbd（實驗性且有未修補高風險漏洞）[^ganesha][^iscsi][^ksmbd][^ksmbdrce]。
5. **選用快取策略**：NonRAID 寫入受 parity 限制（read-modify-write，約單碟 1/3 吞吐），建議搭配 SSD/NVMe 寫入快取再以 mergerfs 統一呈現，可大幅改善體驗[^nonraid]。

---

## 7. 來源評論與批判性反思

- **權威性**：核心結論直接引述 mergerfs 官方文件（Remote Filesystems 頁），屬第一手專案文件；NonRAID 側則以其 GitHub README 為準。
- **潛在偏誤**：mergerfs 文件對 SMB 的背書語氣明確（「should work fine」），但這也意味著**官方並未大規模測試**各種 SMB 伺服器（文件自承 CIFSD 等未經充分測試）[^remotenfs]。因此「SMB 萬無一失」應理解為「無結構性衝突」，實際效能與相容性仍視環境而定。
- **時效性**：本領域變動快。例如 MinIO 已於 2026-04-25 封存、ksmbd 漏洞狀態持續更新、rclone `serve s3`/`serve nfs` 仍為實驗性；實作前務必查閱最新版本狀態[^minio][^ksmbd][^rcloneserve]。
- **效能數字來源較弱**：§3.2 的吞吐比較（NFS/SMB 900+ Mbps、WebDAV 400–600 Mbps）來自單一第三方比較文章，未經本報告自行驗證，僅供相對參考[^webdav]。
- **未被官方背書的組合**：virtiofs、9P、WebDAV、S3 等與 mergerfs 的搭配，**大多未見於 mergerfs 官方文件**；本報告是基於「伺服器端為使用者空間、不依賴 NFS 句柄」的架構推論，而非專案明確測試結果[^remotenfs][^virtiofs][^vfsissues]。

---

## 參考資料

[^cmp]: trapexit. (n.d.). Project comparisons. mergerfs documentation. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/project_comparisons/

[^nonraid]: qvr. (n.d.). NonRAID [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/qvr/nonraid

[^remotenfs]: trapexit. (n.d.). Remote filesystems. mergerfs documentation. Retrieved 2026-12-11, from https://trapexit.github.io/mergerfs/latest/remote_filesystems/

[^disc1304]: trapexit. (2025). NFS and mergerfs [Online discussion comment]. GitHub Discussions. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs/discussions/1304

[^smb]: trapexit. (2015–2025). Issues #161 and #560: Samba export behaviour and performance [Issue threads]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs/issues/161 and https://github.com/trapexit/mergerfs/issues/560

[^sshfs]: libfuse. (n.d.). SSHFS [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/libfuse/sshfs

[^webdav]: Pistack. (2026-05-23). Self-hosted WebDAV servers: Rclone and go-webdav guide. Retrieved 2026-12-11, from https://www.pistack.xyz/posts/2026-05-23-self-hosted-webdav-servers-rclone-go-caddy-guide/ ; Pistack. (2026-04-24). Samba vs NFS vs WebDAV self-hosted file sharing guide 2026. Retrieved 2026-12-11, from https://www.pistack.xyz/posts/2026-04-24-samba-vs-nfs-vs-webdav-self-hosted-file-sharing-guide-2026/

[^davfs2]: project. (2026-03). davfs2 [Computer software]. Retrieved 2026-12-11, from https://github.com/alisarctl/davfs2

[^sftpgo]: drakkan. (n.d.). SFTPGo [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/drakkan/sftpgo

[^rcloneserve]: rclone. (n.d.). rclone serve. rclone documentation. Retrieved 2026-12-11, from https://rclone.org/commands/rclone_serve/

[^seaweed]: SeaweedFS. (n.d.). SeaweedFS [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/seaweedfs/seaweedfs

[^garage]: Deuxfleurs. (n.d.). Garage [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/deuxfleurs-org/garage

[^minio]: MinIO. (2026-04-25). MinIO [Computer software, archived]. GitHub. Retrieved 2026-12-11, from https://github.com/minio/minio

[^sdsother]: Gluster. (n.d.). GlusterFS [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/gluster/glusterfs ; MooseFS. (n.d.). MooseFS [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/moosefs/moosefs ; Juicedata. (n.d.). JuiceFS [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/juicedata/juicefs ; Ceph. (n.d.). Ceph [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/ceph/ceph

[^virtiofs]: virtio-fs project. (n.d.). Virtio-fs design and architecture. Retrieved 2026-12-11, from https://virtio-fs.gitlab.io/ ; Linux kernel documentation. (n.d.). Virtiofs. Retrieved 2026-12-11, from https://www.kernel.org/doc/html/latest/filesystems/virtiofs.html

[^vfsissues]: trapexit. (2021–2025). Issues #999 and #1468: virtiofs over mergerfs [Issue threads]. GitHub. Retrieved 2026-12-11, from https://github.com/trapexit/mergerfs/issues/999 and https://github.com/trapexit/mergerfs/issues/1468

[^9p]: Linux kernel documentation. (n.d.). 9p / v9fs. Retrieved 2026-12-11, from https://www.kernel.org/doc/html/latest/filesystems/9p.html

[^ganesha]: nfs-ganesha project. (n.d.). VFS FSAL. GitHub wiki. Retrieved 2026-12-11, from https://github.com/nfs-ganesha/nfs-ganesha/wiki/VFS ; nfs-ganesha project. (n.d.). nfs-ganesha [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/nfs-ganesha/nfs-ganesha

[^iscsi]: ArchWiki. (n.d.). iSCSI/LIO. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/ISCSI/LIO ; Debian manpages. (n.d.). targetcli. Retrieved 2026-12-11, from https://manpages.debian.org/unstable/targetcli-fb/targetcli.8.en.html ; Debian manpages. (n.d.). tgtadm. Retrieved 2026-12-11, from https://manpages.debian.org/testing/tgt/tgtadm.8.en.html

[^nbd]: Network Block Device project. (n.d.). NBD protocol specification. GitHub. Retrieved 2026-12-11, from https://github.com/NetworkBlockDevice/nbd/blob/master/doc/proto.md ; Linux kernel documentation. (n.d.). Network block device (NBD). Retrieved 2026-12-11, from https://docs.kernel.org/admin-guide/blockdev/nbd.html

[^ksmbd]: Linux kernel documentation. (n.d.). ksmbd: SMB3 server support (EXPERIMENTAL). Retrieved 2026-12-11, from https://docs.kernel.org/filesystems/smb/ksmbd.html ; SerNet. (n.d.). Scope and performance: ksmbd and Samba in comparison. Retrieved 2026-12-11, from https://www.sernet.de/en/news/news-detail/scope-and-performance-ksmbd-and-samba-in-comparison

[^ksmbdrce]: The Hacker News. (2026-10). Two CVSS 9.0 Linux ksmbd RCE flaws. Retrieved 2026-12-11, from https://thehackernews.com/2026/10/two-cvss-90-linux-ksmbd-rce-flaws.html
