# Samba 設定中的 VFS 是什麼意思

## 摘要

在 Samba 的設定檔 `smb.conf` 中，**VFS** 是 **Virtual File System（虛擬檔案系統）** 的縮寫。它指的是 Samba 內建的一層可插拔、可堆疊的模組框架（VFS module system），用來攔截、擴充或取代 `smbd` 預設的檔案 I/O 操作。使用者透過 `smb.conf` 的 `vfs objects` 參數指定要載入哪些 VFS 模組[^smbconf]。

## `vfs objects` 參數

`vfs objects` 是 `smb.conf` 中一個共享（share）層級的參數，其定義如下[^smbconf]：

> This parameter specifies the backend names which are used for Samba VFS I/O operations. By default, normal disk I/O operations are used but these can be overloaded with one or more VFS objects. Be aware that the definition of this parameter will overwrite a possible previous definition of the vfs objects parameter.

- 預設值為空（`vfs objects =`），也就是直接使用一般磁碟 I/O[^smbconf]。
- 可指定一個或多個模組名稱，以空白分隔，模組會依序堆疊[^smbconf]。
- 重新定義該參數會覆蓋先前的設定[^smbconf]。
- `vfs object` 是 `vfs objects` 的同義參數[^smbconf]。

## 運作方式

VFS 模組是插入 Samba VFS 層的元件，能針對檔案、目錄與中繼資料操作（例如 `open`、`read`、`write`、`close`、`unlinkat`、`renameat`、`mkdirat`、`stat`、`chmod`、`getxattr`、`setxattr`、`get_nt_acl`、`set_nt_acl` 等）進行攔截與處理[^fullaudit]。多個模組可以串接堆疊，各模組可選擇要介入的操作，並將操作傳遞給堆疊中的下一個模組或自行處理[^recycle][^fullaudit]。

## 常見的 VFS 模組

- `recycle`：攔截刪除操作，將檔案移至資源回收目錄，模擬 Windows 回收筒[^recycle]。
- `full_audit`：記錄完整的 VFS 操作到 syslog，可設定成功與失敗事件的過濾條件[^fullaudit]。
- `extd_audit`、`audit`：記錄選定的 VFS 操作[^smbconf]。
- `acl_xattr`：將 Windows NTFS ACL 儲存於 POSIX 延伸屬性（xattr）[^acl_xattr]。
- `streams_xattr`：將 NTFS 替代資料流（alternate data streams）儲存於延伸屬性[^smbconf]。
- `fruit`：強化與 macOS 的互通性[^smbconf]。
- `shadow_copy`、`shadow_copy2`、`snapper`：將檔案系統快照以「以前的版本」呈現給 Windows 用戶端[^smbconf]。

## 設定範例

以下為 `vfs objects` 的範例設定[^smbconf]：

```ini
[share]
    path = /data/share
    vfs objects = extd_audit recycle
```

搭配 `recycle` 模組的常見設定[^recycle]：

```ini
[share]
    path = /data/share
    vfs objects = recycle
    recycle:repository = .recycle
    recycle:keeptree = yes
    recycle:versions = yes
```

## 參考資料

[^smbconf]: Samba. (n.d.). smb.conf(5). Retrieved 2026-12-18, from https://www.mankier.com/5/smb.conf

[^recycle]: Samba. (n.d.). vfs_recycle(8). Retrieved 2026-12-18, from https://www.mankier.com/8/vfs_recycle

[^fullaudit]: Samba. (n.d.). vfs_full_audit(8). Retrieved 2026-12-18, from https://www.mankier.com/8/vfs_full_audit

[^acl_xattr]: Samba. (n.d.). vfs_acl_xattr(8). Retrieved 2026-12-18, from https://www.mankier.com/8/vfs_acl_xattr
