# NFS 匯出（export）路徑機制：客戶端能否掛載匯出路徑的子目錄？

## 摘要

本文回答一個具體問題：若 NFS 伺服器在 `/etc/exports` 中僅匯出 `/var/foo`，客戶端是否可以執行 `mount server:/var/foo/boo/moo /mnt`，也就是掛載「匯出目錄底下的子目錄」？

結論是：**可以，但有條件**。Linux 的 NFSv3 `rpc.mountd` 會以「最長前綴」方式在匯出表中找出覆蓋該路徑的匯出項目，接著在伺服器端把子路徑相對於匯出根目錄解析，並回傳**該子目錄本身**的 file handle，而非匯出根目錄的 file handle[^mountd-src][^commit-42f01e6]。NFSv4 則完全不使用 MOUNT 通訊協定，改以 `PUTROOTFH` 搭配逐段 `LOOKUP` 在伺服器命名空間中遊走，子目錄路徑因此可自然解析[^rfc7530]。不過子目錄若跨越檔案系統邊界（mount point），除非在父匯出上設定 `crossmnt`，否則會被拒絕[^exports5][^mountd-src]。

需要留意的是，`rpc.mountd(8)` 手冊頁的 DESCRIPTION 段落寫著「回傳匯出**根目錄**的 file handle」[^mountd8]，這句話與原始碼行為存在表面矛盾；本文將在〈關鍵細節：回傳的是子目錄還是匯出根？〉一節中釐清。

---

## 背景：NFS 匯出與掛載的基本名詞

在深入機制前，先定義本文反覆使用的名詞。

- **匯出（export）**：伺服器在 `/etc/exports` 中宣告「哪些目錄允許哪些客戶端以何種選項存取」。`exportfs(8)` 會把這些設定載入，並在核心的匯出快取中登錄[^exports5]。
- **匯出根目錄（export root）**：單一匯出項目所指向的目錄，例如 `/var/foo`。
- **file handle**：由伺服器產生、用以代表某個檔案／目錄的 opaque 識別碼；NFS 用戶端後續所有操作都以 file handle 為對象，而非以路徑字串[^rfc1813]。
- **子目錄掛載（subdirectory mount）**：客戶端請求掛載的路徑，落在某個匯出根目錄**之下**，但本身並非獨立的匯出項目。例如匯出 `/var/foo`，客戶端請求 `/var/foo/boo/moo`。

---

## 核心機制一：NFSv3 的 MOUNT 通訊協定

### 客戶端送出路徑，mountd 負責對照匯出表

NFSv2 與 NFSv3 使用一個獨立於 NFS 本體之外的輔助通訊協定：MOUNT（RPC program 100005）。其中 `MOUNTPROC3_MNT` 接受一個 `dirpath` 字串參數，伺服器必須把它對應到一個 file handle[^rfc1813]：

```
mountres3 MOUNTPROC3_MNT(dirpath) = 1;
```

RFC 1813 對其行為的描述是：

> Procedure MNT maps a pathname on the server to a file handle. The pathname is an ASCII string that describes a directory on the server.[^rfc1813]

`rpc.mountd(8)` 手冊頁對處理流程的敘述是：

> When receiving a MNT request from an NFS client, rpc.mountd checks both the pathname and the sender's IP address against its export table. If the sender is permitted to access the requested export, rpc.mountd returns an NFS file handle ... The client can then use the root file handle and NFS LOOKUP requests to navigate the directory structure of the export.[^mountd8]

### 匯出表搜尋：精確比對＋逐段剝除（最長前綴）

關鍵在於：`mountd` 的匯出表查詢本身是**精確字串比對**（`strcmp`），並不會自動做前綴比對。真正讓「子目錄」得以運作的，是 `auth_authenticate()` 中的一個迴圈：它先以完整路徑做精確比對，若找不到，就剝掉最後一段目錄，再重試，直到找到一個吻合的祖先匯出項目或抵達根目錄為止[^auth-src][^export-src]。

以 `p = /var/foo/boo/moo` 為例，搜尋過程如下：

1. 精確比對 `/var/foo/boo/moo` → 無對應匯出
2. 剝除後比對 `/var/foo/boo` → 無對應匯出
3. 剝除後比對 `/var/foo` → **命中**匯出項目

```mermaid
flowchart TD
    A["客戶端送出 MNT 請求<br/>dirpath = /var/foo/boo/moo"] --> B["mountd: auth_authenticate()"]
    B --> C{"精確比對<br/>/var/foo/boo/moo ?"}
    C -- 無 --> D["剝除最後一段"]
    D --> E{"精確比對<br/>/var/foo/boo ?"}
    E -- 無 --> F["剝除最後一段"]
    F --> G{"精確比對<br/>/var/foo ?"}
    G -- 命中 --> H["找到匯出項目 exp = /var/foo"]
    H --> I["get_rootfh(): 計算 subpath"]
    I --> J["以呼叫者身分 openat<br/>匯出根 + subpath"]
    J --> K{"subpath 是否<br/>跨檔案系統邊界？"}
    K -- 是且無 crossmnt --> L["回傳 MNT3ERR_ACCES"]
    K -- 否 --> M["cache_get_filehandle(exp, ..., 完整路徑 p)"]
    M --> N["回傳子目錄 /var/foo/boo/moo<br/>的 file handle"]
```

（流程對應 `support/export/auth.c` 的剝除迴圈與 `utils/mountd/mountd.c` 的 `get_rootfh()`[^auth-src][^mountd-src]。）

---

## 核心機制二：mountd 如何解析子路徑

找到匯出項目後，`get_rootfh()` 會依序執行下列步驟[^mountd-src]：

1. **開啟匯出根目錄**：以 `nfsd_openat(AT_FDCWD, exp->m_export.e_path, O_PATH)` 取得匯出根目錄的 file descriptor。
2. **計算子路徑**：把客戶端完整路徑扣除匯出根目錄字串長度，得到 `subpath`，即 `boo/moo`。
3. **以呼叫者身分查詢子路徑**：呼叫 `nfsd_cred_openat(cred, dirfd, subpath, O_PATH)`，也就是**以發出掛載請求之使用者（而非 mountd 的 root 身分）**去查詢該子目錄是否存在、是否可存取。mountd 會套用該客戶端所設定的 `root_squash`／`all_squash` 規則[^mountd8][^commit-f36bd90]。
4. **檢查檔案系統邊界**：若子路徑所在的裝置（`st_dev`）與匯出根目錄不同，且匯出項目未設 `crossmnt`，則回傳 `MNT3ERR_ACCES`：

   ```
   if (estb.st_dev != stb.st_dev
       && !(exp->m_export.e_flags & NFSEXP_CROSSMOUNT)) {
       *error = MNT3ERR_ACCES;
       return NULL;
   }
   ```

5. **取得 file handle**：呼叫 `cache_export(exp, p)` 後，再以 `cache_get_filehandle(exp, v3 ? 64 : 32, p)` 取得 file handle。注意此處傳入的是**完整路徑 `p`（`/var/foo/boo/moo`）**，而非匯出根目錄[^mountd-src][^cache-src]。

`cache_get_filehandle()` 會把完整路徑字串經由 netlink（或 `/proc/fs/nfsd/filehandle`）交給核心，核心再據此產生對應的 file handle[^cache-src]。這正是「回傳子目錄 file handle」的來源。

### 相關的近期變更

nfs-utils 於 2025 至 2026 年間針對子目錄掛載做了授權行為的整理：

- 2025-11-10，Trond Myklebust 的提交 `42f01e6`（"Separate lookup of the exported directory and the mount path"）指出，當「呼叫者要求掛載的路徑並非以匯出目錄結尾」時，應把查詢拆成兩段：以 mountd 特權身分查詢匯出目錄，並以 RPC 呼叫者身分查詢其後續子目錄[^commit-42f01e6]。
- 2026-03-05，提交 `f36bd90`（"Fix access checks when mounting subdirectories in NFSv3"）進一步修正：若 NFSv3 客戶端請求掛載某匯出目錄的子目錄，則應把 RPC 憑證與該客戶端適用的 `root_squash`／`all_squash` 規則一併套用[^commit-f36bd90]。

由此可見，「子目錄掛載」是 Linux NFSv3 長期存在、且持續維護的行為，而非副作用。

---

## 關鍵細節：回傳的是子目錄還是匯出根？

這裡存在一處必須釐清的矛盾。

`rpc.mountd(8)` 手冊頁的 DESCRIPTION 寫道：

> ... rpc.mountd returns an NFS file handle for the export's **root directory** ...[^mountd8]

然而同一份手冊頁在 `-c` / `--apply-root-cred` 選項說明中，卻明確承認子目錄掛載的存在：

> When mountd is asked to allow a NFSv3 mount to a **subdirectory of the exported directory**, then it will check if the user asking to mount has lookup rights to the directories below that exported directory.[^mountd8]

而原始碼 `get_rootfh()` 以完整路徑 `p` 呼叫 `cache_get_filehandle()`，顯示實際回傳的是**子目錄**的 file handle[^mountd-src][^cache-src]。

如何理解這個落差？合理的解讀是：手冊頁 DESCRIPTION 描述的是**最單純、最常見的情境**——客戶端請求的路徑「恰好等於」匯出根目錄。在該情境下，回傳的當然是匯出根的 file handle；但當請求路徑是匯出根的子目錄時，行為就如原始碼所示，回傳子目錄的 file handle。手冊頁的敘述屬於簡化說明，並非對所有請求路徑的完整規範。由於手冊頁與原始碼在 Linux 系統上並存，實務上應以**原始碼行為**為準，並理解手冊頁那段話只涵蓋了等於匯出根的情形。

附帶一提：所謂「子目錄掛載」與 `crossmnt`（跨掛載點）是**兩件不同的事**，不應混為一談：

- **子目錄掛載**：請求路徑位於同一檔案系統的匯出根之下。此情境**不需要** `crossmnt`，只要路徑存在且可存取即可。
- **跨掛載點（crossmnt/nohide）**：請求路徑位於匯出根之下的**另一個檔案系統**（另一 mount point）。此情境才需要 `crossmnt`（設在父匯出）或 `nohide`（設在子匯出）[^exports5]。

---

## 核心機制三：NFSv4 的做法（沒有 MOUNT 通訊協定）

NFSv4 移除了 MOUNT 輔助通訊協定。RFC 7530 說明：

> The NFSv4 protocol does not require a separate protocol to provide for the initial mapping between pathname and filehandle. Instead of using the older MOUNT protocol for this mapping, the server provides a root filehandle that represents the logical root or top of the file system tree provided by the server.[^rfc7530]

流程為：客戶端先以 `PUTROOTFH` 取得伺服器命名空間的根 file handle，再用一連串 `LOOKUP` 逐段遊走。伺服器會用所謂的**虛擬檔案系統（pseudo-file system）**把「未匯出的中間目錄」橋接起來，讓客戶端能無縫地從一個匯出走到另一個匯出[^rfc7530]：

> Portions of the server namespace that are not exported are bridged via a "pseudo-file system" that provides a view of exported directories only. A pseudo-file system has a unique fsid and behaves like a normal, read-only file system.[^rfc7530]

RFC 亦舉例說明，即使匯出根目錄本身有被匯出，中間若夾著未匯出的檔案系統，仍需以虛擬檔案系統橋接[^rfc7530]：

```
/       disk1  (exported)
/a      disk2  (not exported)
/a/b    disk3  (exported)
```

客戶端判定是否跨越伺服器端 mount point 的方式，是觀察 `fsid` 屬性是否改變[^rfc7530]。若遇到「缺席」的檔案系統（absent file system，僅為指向其他伺服器的參照），則會收到 `NFS4ERR_MOVED`，並透過 `fs_locations` 屬性取得實際位置後改至他處存取[^rfc7530][^rfc8881]。

對照本文問題：在 NFSv4 下，客戶端若想掛載 `/var/foo/boo/moo`，即是從伺服器根開始逐段 `LOOKUP var` → `foo` → `boo` → `moo`。因此子目錄路徑在 NFSv4 屬於**自然的命名空間遊走**，同樣可行。

---

## 安全性與選項細節

`exports(5)` 手冊頁有專章「Subdirectory Exports」討論子目錄匯出的風險：

> Normally you should only export only the root of a filesystem. The NFS server will also allow you to export a subdirectory of a filesystem, however, this has drawbacks: First, it may be possible for a malicious user to access files on the filesystem outside of the exported subdirectory, by guessing filehandles for those other files. ... The only way to prevent this is by using the subtree_check option, which can cause other problems.[^exports5]

與子目錄匯出相關的核心選項如下：

### `subtree_check` / `no_subtree_check`

當只匯出某檔案系統的子目錄（而非整個檔案系統）時，伺服器收到每個 NFS 請求，除了要確認檔案在被匯出的檔案系統內（容易），還得確認它在被匯出的**子樹**內（較難），此即 `subtree_check`。為此伺服器必須在 file handle 中額外攜帶位置資訊，這可能在檔案被重新命名時造成問題[^exports5]。

- nfs-utils 1.1.0 之前，預設為 `subtree_check`；1.1.0 之後預設改為 `no_subtree_check`，因為子樹檢查帶來的麻煩多於價值[^exports5]。
- 在核心端，`nfsd_acceptable()` 負責實作此檢查：若匯出設有 `NFSEXP_NOSUBTREECHECK` 則直接放行，否則會沿 dentry 往上逐層檢查父目錄的執行權限，直到抵達匯出根目錄[^nfsfh-src]。

### `nohide` 與 `crossmnt`

當匯出根之下存在**另一個檔案系統**（mount point）時，兩者行為不同[^exports5]：

- 預設情況下，客戶端僅掛載父目錄時，會在被掛載的子檔案系統位置看到一個**空目錄**（該檔案系統被「藏起來」）。
- `nohide`（設於**子**匯出）讓子檔案系統不再被隱藏，但子檔案系統仍須**被明確匯出**。
- `crossmnt`（設於**父**匯出）讓掛在父匯出上的所有子檔案系統都可被存取，且子檔案系統**無須**被明確匯出（核心會以父匯出的選項隱式匯出，但 `fsid=` 除外）。

`nohide` 目前僅對單一主機匯出有效，對 netgroup、subnet、wildcard 匯出不可靠；且此選項在 NFSv4 下不具意義，因為 NFSv4 從不隱藏子檔案系統[^exports5]。

這些選項與「同檔案系統內的子目錄掛載」是互補關係：mountd 在發現子路徑位於不同 `st_dev` 且未設 `crossmnt` 時，會以 `MNT3ERR_ACCES` 直接拒絕[^mountd-src]。

### 核心端如何為子目錄請求找出對應匯出

在核心 `fs/nfsd/export.c` 中，`exp_parent()` 會從請求的 dentry 開始**向上逐層**尋找符合的匯出項目，直到找到覆蓋該路徑的匯出或抵達根目錄[^kexport-src]。這與使用者空間 mountd 的最長前綴搜尋相互呼應。

---

## 實務結論

針對「匯出 `/var/foo`，客戶端能否掛載 `/var/foo/boo/moo`」這個問題：

1. **NFSv3**：可以。`rpc.mountd` 會以最長前綴找到匯出 `/var/foo`，將 `boo/moo` 相對匯出根解析，並回傳**該子目錄**的 file handle，前提是該子目錄存在、呼叫者具備存取權、且未跨檔案系統邊界[^mountd-src][^auth-src][^commit-f36bd90]。
2. **NFSv4**：可以，且更自然——透過 `PUTROOTFH` + 逐段 `LOOKUP` 在伺服器命名空間遊走即可抵達[^rfc7530]。
3. **例外**：若子目錄位於匯出根底下的**另一個檔案系統**且未設 `crossmnt`，mountd 會回傳 `MNT3ERR_ACCES` 拒絕[^mountd-src][^exports5]。
4. **安全提醒**：允許子目錄存取會帶來 file handle 猜測等風險，`exports(5)` 建議以 `subtree_check` 緩解，但該選項本身有其他問題[^exports5]；`rpc.mountd` 自 2025 年起也改以呼叫者憑證搭配 squash 規則來檢查子路徑的存取權[^mountd8][^commit-42f01e6][^commit-f36bd90]。

因此，對「匯出 `/var/foo`、掛載 `/var/foo/boo/moo`」的一般情形，答案是**可以**；真正的限制來自檔案系統邊界與存取權，而非「客戶端只能掛載精確的匯出點」。

---

## 參考文獻

[^exports5]: Linux man-pages. (2026). *exports(5) — Linux manual page*. Retrieved 2026-12-12, from https://man7.org/linux/man-pages/man5/exports.5.html

[^mountd8]: Linux man-pages. (2026). *rpc.mountd(8) — Linux manual page*. Retrieved 2026-12-12, from https://man7.org/linux/man-pages/man8/rpc.mountd.8.html

[^mountd-src]: linux-nfs. (n.d.). *nfs-utils: utils/mountd/mountd.c*. Retrieved 2026-12-12, from https://github.com/linux-nfs/nfs-utils/blob/master/utils/mountd/mountd.c

[^auth-src]: linux-nfs. (n.d.). *nfs-utils: support/export/auth.c*. Retrieved 2026-12-12, from https://github.com/linux-nfs/nfs-utils/blob/master/support/export/auth.c

[^export-src]: linux-nfs. (n.d.). *nfs-utils: support/export/export.c*. Retrieved 2026-12-12, from https://github.com/linux-nfs/nfs-utils/blob/master/support/export/export.c

[^cache-src]: linux-nfs. (n.d.). *nfs-utils: support/export/cache.c*. Retrieved 2026-12-12, from https://github.com/linux-nfs/nfs-utils/blob/master/support/export/cache.c

[^commit-42f01e6]: Myklebust, T. (2025, November 10). *mountd: Separate lookup of the exported directory and the mount path*. nfs-utils (Commit 42f01e6). Retrieved 2026-12-12, from https://github.com/linux-nfs/nfs-utils/commit/42f01e6a78fed98f12437ac8b28cfb12b6bad056

[^commit-f36bd90]: Myklebust, T. (2026, March 5). *Fix access checks when mounting subdirectories in NFSv3*. nfs-utils (Commit f36bd90). Retrieved 2026-12-12, from https://github.com/linux-nfs/nfs-utils/commit/f36bd900a899088ca1925de079bd58d6205a1f3c

[^rfc1094]: Sun Microsystems. (1989). *NFS: Network File System Protocol Specification* (RFC 1094). Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc1094

[^rfc1813]: Callaghan, B., Pawlowski, B., & Staubach, P. (1995). *NFS Version 3 Protocol Specification* (RFC 1813). Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc1813

[^rfc7530]: Haynes, T., & Noveck, D. (2015). *Network File System (NFS) Version 4 Protocol* (RFC 7530). Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc7530

[^rfc8881]: Noveck, D., & Lever, C. (2020). *Network File System (NFS) Version 4 Minor Version 1 Protocol* (RFC 8881). Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc8881

[^nfsfh-src]: Torvalds, L. (n.d.). *Linux kernel: fs/nfsd/nfsfh.c*. Retrieved 2026-12-12, from https://github.com/torvalds/linux/blob/master/fs/nfsd/nfsfh.c

[^kexport-src]: Torvalds, L. (n.d.). *Linux kernel: fs/nfsd/export.c*. Retrieved 2026-12-12, from https://github.com/torvalds/linux/blob/master/fs/nfsd/export.c
