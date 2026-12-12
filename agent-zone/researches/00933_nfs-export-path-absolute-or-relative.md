# NFS 匯出（export）路徑是絕對的還是相對的？用戶端能否掛載匯出目錄的子目錄？

## 摘要

本報告回答一個具體問題：若伺服器端在 `/etc/exports` 中只匯出了 `/var/foo`，用戶端能否掛載 `/var/foo/boo/moo`（也就是匯出點的更深層子目錄）？

結論如下：

- **`/etc/exports` 中的匯出路徑本身是絕對路徑**（一律以 `/` 開頭），不存在「相對於某個根目錄」的寫法[^exports5]。
- **NFSv2/v3：可以。** 用戶端可以掛載任何「位於某個已匯出目錄之下」的子目錄。伺服器的 `rpc.mountd` 會對匯出表做**最長前綴比對（longest-prefix match）**，找出請求路徑最接近的已匯出祖先，然後回傳一個指向**用戶端所請求之確切子目錄**的檔案句柄（filehandle）[^mountd8][^nfsutils-auth]。
- **NFSv4：視情形而定。** NFSv4 沒有獨立的 MOUNT 協定，而是使用**虛擬檔案系統（pseudo-filesystem）**。用戶端提供的路徑是**相對於 pseudo-root** 的，且是否可遍歷到某個子目錄，取決於該路徑上是否有對應的匯出／接合點（junction）[^rfc7530][^archwiki]。
- 兩種版本都有一個共同限制：**若子目錄跨越了伺服器上的檔案系統邊界（例如 `/var/foo/boo` 其實是一個獨立掛載的檔案系統），預設會被「隱藏」（見 `crossmnt` / `nohide`）**[^exports5]。

---

## 1. `/etc/exports` 的路徑格式：絕對路徑

`exports(5)` 手冊頁中所有匯出範例的路徑都以 `/` 開頭，例如 `/`、`/projects`、`/usr`、`/home/joe`、`/pub`、`/srv/www`。手冊頁沒有任何「相對路徑」的語法[^exports5]。也就是說：

- 匯出點是**伺服器檔案系統命名空間中的絕對位置**。
- 你不會寫 `/var/foo` 相對於某個「匯出根」；`/var/foo` 就是伺服器上那個實際的目錄。

因此「NFS 暴露的路徑是唯一的還是相對的」這個問句，需要分兩層理解：

1. **設定檔中的匯出點**：絕對、唯一。
2. **用戶端實際可掛載的路徑**：以某個已匯出目錄為「根」，其下的子路徑是允許的（見下節）。

---

## 2. 核心機制：`rpc.mountd` 的最長前綴比對（NFSv2 / NFSv3）

NFSv2/v3 使用一個獨立的 **MOUNT 協定**（由 `rpc.mountd` 提供服務，位於動態或固定連接埠）來處理用戶端的掛載請求[^mountd8]。

當用戶端送出一個掛載請求路徑（例如 `/var/foo/boo/moo`），`rpc.mountd` 的處理流程大致如下[^nfsutils-mountd][^nfsutils-auth]：

1. **正規化路徑**：透過 `nfsd_realpath()` 解析符號連結與 `.`／`..`；空字串視為 `"/"`。
2. **重新載入匯出表**：`auth_reload()` 在需要時重讀 `/var/lib/nfs/etab`。
3. **最長前綴比對**：`auth.c` 中的 `auth_authenticate()` 會先嘗試與請求路徑完全相符的匯出點；若失敗，就**逐層往上剝除最後一個路徑分量**再試，直到找到相符項或到達 `"/"`。原始碼邏輯如下[^nfsutils-auth]：

   ```c
   /* Try the longest matching exported pathname. */
   while (1) {
       exp = auth_authenticate_internal(caller, epath, ai, &error);
       if (exp || (error != not_exported && error != no_entry))
           break;
       /* We have to treat the root, "/", specially. */
       if (p == &epath[1]) break;
       p = strrchr(epath, '/');
       if (p == epath) p++;
       *p = '\0';
   }
   ```

   以本題為例，比對序列為：

   | 嘗試的路徑 | 是否為匯出點 | 結果 |
   |---|---|---|
   | `/var/foo/boo/moo` | 否 | 往上剝除 |
   | `/var/foo/boo` | 否 | 往上剝除 |
   | `/var/foo` | **是** | 命中（最長相符祖先） |

4. **授權檢查**：確認用戶端 IP／主機名在該匯出點的存取清單中，且來源連接埠小於 1024（除非該匯出點設了 `insecure`）[^exports5][^nfsutils-auth]。
5. **子目錄查核**：若請求路徑比匯出根更深（`subpath` 非空），`get_rootfh()` 會**以請求者的身分（套用 root-squash 規則）逐層 `openat()` 進入該子路徑**；若用戶端對中間目錄沒有 lookup 權限，掛載會被拒（`MNT3ERR_ACCES`）[^nfsutils-mountd]。
6. **跨檔案系統檢查**：若子目錄與匯出根位於**不同裝置**（`st_dev` 不同）且父匯出點未設 `crossmnt`，則拒絕[^nfsutils-mountd]。
7. **回傳檔案句柄**：最後以 `cache_get_filehandle()` 回傳指向**用戶端所請求之確切路徑**的檔案句柄，而非僅匯出根[^nfsutils-mountd]。

```mermaid
flowchart TD
    A["Client: mount server:/var/foo/boo/moo"] --> B["rpc.mountd 收到 MOUNT 請求"]
    B --> C["正規化路徑 nfsd_realpath"]
    C --> D{"與匯出表完全相符？"}
    D -- 否 --> E["剝除最後一個路徑分量"]
    E --> F{"已到 / ?"}
    F -- 否 --> D
    F -- 是 --> G["拒絕：not exported"]
    D -- 是 --> H["檢查用戶端授權 / 來源埠"]
    H --> I["以請求者身分 openat 進入子路徑"]
    I --> J{"跨越檔案系統邊界？"}
    J -- 是且無 crossmnt --> K["拒絕：MNT3ERR_ACCES"]
    J -- 否 --> L["回傳子目錄的 filehandle"]
```

### 因此，針對本題

伺服器只匯出 `/var/foo` 時：

- 用戶端掛載 `/var/foo`：**可以**。
- 用戶端掛載 `/var/foo/boo/moo`：**可以**（在 NFSv3，且不涉及跨檔案系統隱藏、且用戶端對中間目錄有遍歷權限的前提下）。
- 用戶端反向掛載 `/var`（匯出點的**上層**）：**不可以**，因為最長前綴比對找不到任何相符的祖先匯出點。

換句話說，NFS 的存取範圍是以匯出點為根、**向下開放**的子樹，而非「只能精準掛載那一個目錄」。

---

## 3. 檔案系統邊界：`crossmnt` 與 `nohide`

前一節的第 6 步提到「跨裝置」檢查。這是實務上最常見的陷阱：如果 `/var/foo/boo` 在伺服器上其實是**另一個被掛載的檔案系統**（例如另一個分割區、LVM 邏輯卷，或 `mount --bind` 的目錄），那麼它與 `/var/foo` 屬於不同檔案系統，行為會改變。

`exports(5)` 對 `nohide` 的描述[^exports5]：

> Normally, if a server exports two filesystems one of which is mounted on the other, then the client will have to mount both filesystems explicitly to get access to them. If it just mounts the parent, it will see an empty directory at the place where the other filesystem is mounted. That filesystem is "hidden".

也就是**預設會隱藏**子檔案系統：用戶端掛載父匯出點時，在該掛載點看到的是空目錄。

兩個選項可改變此行為：

- **`nohide`**：設定在**子**檔案系統的匯出點上，讓它透過父目錄可見。子檔案系統**仍必須被明確匯出**。
- **`crossmnt`**：設定在**父**匯出點上，讓所有掛在上面的子檔案系統都可存取，且**子檔案系統不需被明確匯出**（會以父匯出點的選項被隱式匯出，但 `fsid=` 除外）[^exports5]：

  > This option is similar to nohide but it makes it possible for clients to access all filesystems mounted on a filesystem marked with crossmnt. ... With nohide the child filesystem needs to be explicitly exported. With crossmnt it need not. ... This makes it impossible to **not** export a child of a crossmnt filesystem.

`exports(5)` 也提醒：若只想要匯出父目錄下的**部分**子檔案系統，就必須明確匯出它們，且**父目錄不可設定 `crossmnt`**[^exports5]。

---

## 4. 安全性考量：子目錄匯出與 `subtree_check`

`exports(5)` 明確警告，**一般應只匯出檔案系統的根目錄**，匯出子目錄會有缺點[^exports5][^exports-kernel]：

> First, it may be possible for a malicious user to access files on the filesystem outside of the exported subdirectory, by guessing filehandles for those other files. ... The only way to prevent this is by using the subtree_check option, which can cause other problems.
>
> Second, export options may not be enforced in the way that you would expect. For example, the security_label option will not work on subdirectory exports, and if nested subdirectory exports change the security_label or sec= options, NFSv4 clients will normally see only the options on the parent export.

`subtree_check` 的作用是：當只匯出檔案系統的子目錄時，伺服器必須驗證每個請求存取的檔案都位於**已匯出的子樹之內**，以防止惡意使用者用猜測的檔案句柄存取匯出範圍外的檔案[^exports5]：

> If a subdirectory of a filesystem is exported, but the whole filesystem isn't then whenever a NFS request arrives, the server must check not only that the accessed file is in the appropriate filesystem (which is easy) but also that it is in the exported tree (which is harder). This check is called the subtree_check.

需要注意的是，**自 nfs-utils 1.1.0 起，預設值是 `no_subtree_check`**，因為子樹檢查帶來的問題往往多於其價值[^exports5]：

> From release 1.1.0 of nfs-utils onwards, the default will be no_subtree_check as subtree_checking tends to cause more problems than it is worth.

這代表在現代預設設定下，只要父目錄已被匯出，用戶端掛載其子目錄在技術上是可行且開放的（但同時也意味著上述安全風險預設未被 `subtree_check` 緩解）。

---

## 5. NFSv4：pseudo-filesystem 與相對路徑

NFSv4 的模型與 NFSv3 有根本差異，理解這點才能回答「相對還是絕對」。

### 5.1 沒有 MOUNT 協定，改用虛擬檔案系統

NFSv4 移除了獨立的 MOUNT 協定，改以伺服器建構的**虛擬檔案系統（pseudo-filesystem）**呈現單一命名空間。RFC 7530 說明[^rfc7530]：

> NFSv4 servers avoid this namespace inconsistency by presenting all the exports within the framework of a single-server namespace. An NFSv4 client uses LOOKUP and READDIR operations to browse seamlessly from one export to another. Portions of the server namespace that are not exported are bridged via a "pseudo-file system" that provides a view of exported directories only.

用戶端透過 `PUTROOTFH` 取得 pseudo-root 的檔案句柄，再用 `LOOKUP`／`READDIR` 逐層瀏覽；當 `GETATTR(fsid)` 在父層與子層之間改變時，即代表跨越了匯出邊界[^rfc7530][^nfswolf]。

### 5.2 `fsid=0` 與 pseudo-root

在 Linux 的實作中，帶有 `fsid=0`（等於 `fsid=root`）的匯出點即為 **NFSv4 命名空間的根**[^exports5]：

> For NFSv4, there is a distinguished filesystem which is the root of all exported filesystem. This is specified with fsid=root or fsid=0 both of which mean exactly the same thing.

若未定義 `fsid=0`，現代 Linux 核心會自動產生一個虛擬 pseudo-root，並把所有匯出點掛在其下[^nfsutils-v4root]。

### 5.3 用戶端路徑是「相對於 pseudo-root」

由於 pseudo-filesystem 的存在，NFSv4 用戶端可使用**相對於 pseudo-root 的路徑**[^archwiki]。典型設定是建立一個 pseudo-root 目錄，並把實際目錄 bind-mount 進去：

```bash
mkdir -p /export
mkdir -p /export/share1 /export/share2
mount --bind /DATA/share1 /export/share1
mount --bind /DATA/share2 /export/share2
```

```bash
# /etc/exports
/export         *(ro,fsid=0,sync,no_subtree_check)
/export/share1  *(rw,sync,no_subtree_check,nohide)
/export/share2  *(rw,sync,no_subtree_check,nohide)
```

用戶端則以相對路徑掛載：

```bash
mount -t nfs4 server:/share1 /mnt1/
```

### 5.4 NFSv4 永不隱藏子檔案系統

`exports(5)` 指出[^exports5]：

> This option [nohide] is not relevant when NFSv4 is use. NFSv4 never hides subordinate filesystems. Any filesystem that is exported will be visible where expected when using NFSv4.

因此，在 NFSv4 下，「子目錄能否被掛載」主要取決於 pseudo-filesystem 中是否存在一條可遍歷到該目錄的路徑（也就是路徑上的祖先是真實的匯出點或自動建立的 pseudo 目錄），而非 NFSv3 那種以裝置邊界隱藏的邏輯。

### 5.5 NFSv4 traversal 的注意事項

需要注意的是，NFSv4 的 pseudo-filesystem 允許用戶端以 `LOOKUPP` 從任一匯出點往上走到 pseudo-root，再 `LOOKUP` 往下進入**兄弟匯出點**。由於 pseudo 目錄本身通常不對個別匯出點套用存取控制，這在多匯出點環境下可能構成一種橫向移動的風險[^nfswolf]。因此，NFSv4 的存取邊界應以各匯出點自身的選項（sec=、位址清單等）來設計，而非仰賴 pseudo 目錄結構。

---

## 6. 綜合比較表

| 面向 | NFSv2 / NFSv3 | NFSv4 |
|---|---|---|
| 掛載路徑解析 | MOUNT 協定 + `rpc.mountd` | 無 MOUNT 協定，用 pseudo-filesystem |
| `/etc/exports` 路徑 | 絕對路徑（必以 `/` 開頭） | 絕對路徑（必以 `/` 開頭） |
| 用戶端可用路徑 | 任何位於已匯出目錄**之下**的子路徑 | 相對於 pseudo-root 的路徑 |
| 比對演算法 | 最長前綴比對（往上剝除分量） | 由 pseudo-FS 逐層 LOOKUP |
| 回傳的句柄 | 指向**所請求之確切子目錄** | 由 LOOKUP 逐層取得 |
| 子檔案系統隱藏 | 預設隱藏，需 `nohide` / `crossmnt` | 永不隱藏 |
| 子目錄匯出安全 | 建議 `subtree_check`（預設 `no_subtree_check`） | 選項可能只反映父匯出點 |

---

## 7. 針對原始問題的直接回答

| 問題 | 回答 |
|---|---|
| NFS 匯出的路徑是唯一的還是相對的？ | `/etc/exports` 中一律是**絕對路徑**；用戶端可掛載的範圍則是「以匯出點為根、向下開放的子樹」。 |
| 伺服器設 `/var/foo`，用戶端可掛載 `/var/foo/boo/moo` 嗎？ | **NFSv3：可以**（`rpc.mountd` 以最長前綴比對命中 `/var/foo`，回傳 `/var/foo/boo/moo` 的句柄；前提是不跨檔案系統邊界且用戶端有遍歷權限）。**NFSv4：視 pseudo-filesystem 結構而定**，通常是可行的。 |
| 用戶端可掛載匯出點的**上層**（例如 `/var`）嗎？ | **不可以**，比對找不到相符的祖先匯出點。 |
| 有陷阱嗎？ | 有。若子目錄跨越伺服器上的檔案系統邊界，預設會被隱藏，需 `nohide`（子）或 `crossmnt`（父）。子目錄匯出另有檔案句柄猜測等安全顧慮。 |

---

## 參考文獻

[^exports5]: nfs-utils. (n.d.). *exports(5) — Linux manual page*. Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man5/exports.5.html

[^mountd8]: nfs-utils. (n.d.). *mountd(8) — Linux manual page*. Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man8/mountd.8.html

[^nfsutils-auth]: linux-nfs. (n.d.). *nfs-utils — support/export/auth.c* [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/linux-nfs/nfs-utils/master/support/export/auth.c

[^nfsutils-mountd]: linux-nfs. (n.d.). *nfs-utils — utils/mountd/mountd.c* [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/linux-nfs/nfs-utils/master/utils/mountd/mountd.c

[^nfsutils-v4root]: linux-nfs. (n.d.). *nfs-utils — support/export/v4root.c* [Source code]. Retrieved 2026-12-11, from https://raw.githubusercontent.com/linux-nfs/nfs-utils/master/support/export/v4root.c

[^rfc7530]: Shepler, S., Eisler, M., & Noveck, D. (2015). *Network File System (NFS) Version 4 Protocol* (RFC 7530). Internet Engineering Task Force. Retrieved 2026-12-11, from https://www.rfc-editor.org/rfc/rfc7530.html

[^archwiki]: Arch Linux. (n.d.). *NFS*. ArchWiki. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/NFS

[^exports-kernel]: Linux Kernel Documentation. (n.d.). *Exporting NFS file systems*. Retrieved 2026-12-11, from https://docs.kernel.org/filesystems/nfs/exporting.html

[^nfswolf]: NFSWolf. (n.d.). *NFSv4 pseudo-filesystem*. Retrieved 2026-12-11, from https://strongwind.dev/NFSWolf/nfs/protocols/nfsv4/pseudo-fs/
