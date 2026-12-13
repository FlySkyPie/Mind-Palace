# 在 Linux 上架設 NFS 伺服器完整指南

## 摘要

NFS（Network File System，網路檔案系統）是 Unix/Linux 環境中最常見的網路檔案共享協定，允許用戶端將遠端伺服器上的目錄掛載（mount）成本機目錄，像存取本機檔案一樣操作。本報告說明在主流 Linux 發行版（Debian/Ubuntu 與 RHEL/Fedora 系列）上從零架設 NFS 伺服器的完整流程，包含套件安裝、設定檔撰寫、服務啟動、防火牆設定、用戶端掛載，以及 NFSv3 與 NFSv4 的差異與安全性考量。本報告為獨立文件，閱讀者無需任何前置背景知識。

---

## 一、NFS 是什麼

NFS 是一種分散式檔案系統協定，讓用戶端電腦可以透過網路透明地存取伺服器上的檔案，就如同存取本機硬碟一般[^rfc1094]。其核心概念包含：

- **匯出（export）**：伺服器端決定哪些目錄開放給哪些用戶端。
- **掛載（mount）**：用戶端將遠端匯出的目錄掛載到本機某個掛載點。
- **RPC**：早期 NFS 依賴遠端程序呼叫（Remote Procedure Call）機制與 portmapper/rpcbind 溝通。

```mermaid
flowchart LR
    A[NFS Client] -->|mount -t nfs| B[NFS Server]
    B --> C[(匯出的目錄 /srv/nfs)]
    A -.存取檔案.-> C
```

## 二、NFS 版本演進

不同 NFS 版本在架構上有明顯差異，直接影響部署複雜度與安全性[^oracle][^nxrates]。

| 版本 | RFC | 主要特徵 |
|------|-----|----------|
| NFSv3 | RFC 1813 | 無狀態（stateless）協定；需 `rpcbind`（111 埠）、`mountd`、`lockd`、`statd` 等多個輔助服務；無內建加密[^rfc1813] |
| NFSv4.0 | RFC 7530 | 有狀態協定；整合掛載與鎖定機制；僅需單一 TCP 埠 2049，不需 `rpcbind`；支援 ACL 與 Kerberos[^rfc7530] |
| NFSv4.1 | RFC 8881 | 加入 pNFS（平行 NFS）、session 管理、更佳的鎖定與伺服器端複製[^rfc8881] |
| NFSv4.2 | RFC 7862 | 稀疏檔案支援、伺服器端複製（`copy_file_range`）、安全標籤（SELinux）、空間保留[^rfc7862] |

**實務建議**：現代發行版（RHEL 8+、Ubuntu 20.04+）預設協商 NFSv4.2，用戶端會依序嘗試 v4.2 → v4.1 → v4.0 → v3[^nxrates]。除非有舊設備相容需求，否則建議直接使用 NFSv4.x，可大幅簡化防火牆規則（只需開放 2049 埠）[^systemshardening]。

## 三、套件安裝

NFS 伺服器與用戶端套件在不同發行版名稱不同[^ubuntu-nfs][^golinux]。

### Debian / Ubuntu

```bash
# 伺服器端
sudo apt update
sudo apt install nfs-kernel-server

# 用戶端
sudo apt install nfs-common
```

### RHEL / Fedora / CentOS / Rocky / Alma

```bash
# 伺服器與用戶端共用同一個套件
sudo dnf install nfs-utils
```

| 發行版系列 | 伺服器套件 | 用戶端套件 |
|-----------|-----------|-----------|
| Debian / Ubuntu | `nfs-kernel-server` | `nfs-common` |
| RHEL / Fedora | `nfs-utils` | `nfs-utils`（同一套件） |

## 四、伺服器端設定

### 4.1 建立匯出目錄

先建立要共享的目錄，並設定適當權限[^ubuntu-nfs][^golinux]。

```bash
sudo mkdir -p /srv/nfs/projects
sudo chown nobody:nogroup /srv/nfs/projects   # Debian/Ubuntu
# 或
sudo chown nobody:nobody /srv/nfs/projects    # RHEL 系列
sudo chmod 755 /srv/nfs/projects
```

### 4.2 撰寫 /etc/exports

`/etc/exports` 是 NFS 伺服器的核心設定檔，每一行定義一個匯出目錄[^exports5]：

```
<匯出路徑> <用戶端規格>(<選項>,<選項>...)
```

**重要語法規則**：選項括號必須緊接在用戶端規格之後，**中間不可有空格**，否則會造成解析錯誤[^golinux]。

```
# 正確
/srv/nfs/projects 192.168.1.0/24(rw,sync,no_subtree_check)

# 錯誤（括號前有空格）
/srv/nfs/projects 192.168.1.0/24 (rw,sync,no_subtree_check)
```

**用戶端規格**可以是單一主機名稱、單一 IP、CIDR 網段、萬用字元網域，或 `*`（代表所有主機，正式環境應避免）[^golinux]。

**常用選項說明**[^exports5]：

| 選項 | 說明 |
|------|------|
| `rw` | 允許讀寫（預設多為唯讀 `ro`） |
| `ro` | 僅允許讀取 |
| `sync` | 寫入資料確實落盤後才回應用戶端（建議使用，避免資料遺失） |
| `async` | 未落盤即回應，效能較好但斷電時有資料損毀風險 |
| `no_subtree_check` | 停用子樹檢查，提升效能與可靠性（現代預設） |
| `subtree_check` | 啟用子樹檢查，安全性略佳但重命名時易出問題 |
| `root_squash` | **預設值**，將用戶端 root（UID 0）對應為匿名使用者（`nobody`） |
| `no_root_squash` | 允許用戶端 root 以 root 身分操作，具風險，多數情境不建議 |
| `all_squash` | 將所有用戶端 UID 都對應為匿名使用者 |
| `anonuid=<UID>` / `anongid=<GID>` | 指定匿名使用者的 UID/GID（預設 65534） |
| `secure` | **預設值**，要求請求來自保留埠（<1024） |
| `fsid=0` / `fsid=root` | 指定此匯出為 NFSv4 虛擬根目錄 |
| `crossmnt` | 允許用戶端穿出存取子檔案系統，無需逐一匯出 |
| `sec=sys\|krb5\|krb5i\|krb5p` | 指定安全機制（Kerberos） |

**範例 `/etc/exports`**[^ubuntu-nfs]：

```
/srv                     *(ro,sync,subtree_check)
/home                    *.example.com(rw,sync,no_subtree_check)
/srv/nfs/projects        192.168.1.0/24(rw,sync,no_subtree_check)
/srv/nfs/scratch         *(rw,async,no_subtree_check,no_root_squash)
```

### 4.3 套用設定與啟動服務

每次修改 `/etc/exports` 後，不需重啟服務，只要執行 `exportfs` 重新載入即可[^exportfs8][^golinux]：

```bash
sudo exportfs -ra      # 重新讀取 /etc/exports 並套用所有匯出
sudo exportfs -v       # 檢視目前生效的匯出清單（含完整選項）
```

啟動並設定開機自動啟用 NFS 服務[^ubuntu-nfs][^golinux]：

```bash
# Debian / Ubuntu
sudo systemctl enable --now nfs-kernel-server.service

# RHEL / Fedora
sudo systemctl enable --now nfs-server.service
```

相關 systemd 服務單元[^ubuntu-nfs]：

| 服務 | 用途 |
|------|------|
| `nfs-server` / `nfs-kernel-server` | 主要 NFS 伺服器守護程序 |
| `nfs-idmapd` | NFSv4 身分對應（`user@domain` ↔ UID/GID） |
| `rpc-gssd` | Kerberos/GSSAPI 認證（`sec=krb5*` 才需要） |
| `rpc-statd` | 網路狀態監控（NFSv3 鎖定與當機復原） |
| `rpcbind` | RPC 埠對應（僅 NFSv3 需要） |

## 五、防火牆設定

### NFSv4（僅需 2049 埠，建議）

```bash
# RHEL 系列（firewalld）
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload

# Ubuntu/Debian（ufw）
sudo ufw allow from 192.168.1.0/24 to any port nfs
```

### NFSv3（需多個輔助埠）

NFSv3 需額外開放 `rpcbind`（111）與 `mountd` 等埠，建議先在 `/etc/nfs.conf` 固定埠號以利防火牆規則[^baeldung][^systemshardening]：

```bash
# RHEL 系列
sudo firewall-cmd --permanent --add-service={nfs,rpc-bind,mountd}
sudo firewall-cmd --reload
```

**驗證伺服器是否監聽**：

```bash
ss -tlnp | grep 2049
```

## 六、用戶端掛載

### 6.1 安裝用戶端工具

```bash
sudo apt install nfs-common    # Debian/Ubuntu
sudo dnf install nfs-utils     # RHEL 系列
```

### 6.2 檢視伺服器匯出清單

```bash
showmount -e <伺服器IP>
```

> 注意：`showmount` 透過 `rpc.mountd` 查詢，若伺服器僅開放 NFSv4（無 rpcbind/mountd），`showmount` 會失敗，但 NFSv4 掛載仍可正常運作[^showmount]。

### 6.3 掛載

```bash
sudo mkdir -p /mnt/nfs-projects

# 指定 NFSv4.2 版本（建議）
sudo mount -t nfs -o vers=4.2 server.example.com:/srv/nfs/projects /mnt/nfs-projects

# NFSv4 專用語法（等價）
sudo mount -t nfs4 server.example.com:/srv/nfs/projects /mnt/nfs-projects

# 驗證
findmnt /mnt/nfs-projects
```

**常用掛載選項**[^ubuntu-nfs][^nxrates]：

| 選項 | 說明 |
|------|------|
| `vers=4.2` / `vers=4` / `vers=3` | 指定 NFS 協定版本 |
| `rw` / `ro` | 讀寫或唯讀掛載 |
| `hard` | 伺服器無回應時持續重試（預設，重要資料建議使用） |
| `soft` | 逾時後放棄，有資料損毀風險 |
| `timeo=N` | RPC 逾時（單位為 0.1 秒，預設 600 = 60 秒） |
| `retrans=N` | 重傳次數（預設 3） |
| `rsize=N` / `wsize=N` | 讀寫緩衝區大小（位元組） |
| `_netdev` | 標記為網路檔案系統，供開機順序判斷 |

### 6.4 開機自動掛載（/etc/fstab）

在 `/etc/fstab` 加入下列一行即可持久化掛載[^ubuntu-nfs]：

```
server.example.com:/srv/nfs/projects  /mnt/nfs-projects  nfs  defaults,vers=4.2,_netdev,nofail  0  0
```

```bash
sudo systemctl daemon-reload
sudo mount -a
```

## 七、NFSv4 專屬設定

### 7.1 虛擬檔案系統（Pseudo-filesystem）

NFSv4 允許建立單一虛擬根目錄，所有匯出目錄都掛在其下，用戶端只需掛載根目錄即可存取全部子目錄[^golinux][^systemshardening]：

```bash
sudo mkdir -p /srv/nfsroot/projects
sudo mount --bind /home/projects /srv/nfsroot/projects
```

在 `/etc/exports` 中標記 `fsid=0`：

```
/srv/nfsroot  192.168.1.0/24(rw,sync,no_subtree_check,fsid=0)
```

### 7.2 集中設定檔 /etc/nfs.conf

現代發行版（Ubuntu 22.04+、RHEL 9+）改用 INI 格式的 `/etc/nfs.conf` 集中管理所有 NFS 服務設定[^golinux]：

```ini
[nfsd]
vers3=n        # 停用 NFSv3（純 NFSv4 環境）
vers4=y
vers4.2=y

[mountd]
port=20048     # 固定 mountd 埠號，方便防火牆規則
```

```bash
sudo nfsconf --dump          # 檢視合併後的有效設定
cat /proc/fs/nfsd/versions   # 檢視目前啟用的協定版本
```

### 7.3 純 NFSv4 環境停用 rpcbind

```bash
sudo systemctl mask --now rpcbind.service rpcbind.socket
sudo systemctl restart nfs-server   # 或 nfs-kernel-server
```

## 八、安全性考量

NFS 在設計上以「信任網路」為前提，若未妥善設定，存在下列風險[^systemshardening]：

1. **NFSv3 缺乏認證模型**：任何能連上 2049 埠的主機都可偽造 UID/GID，UID 冒用極為容易。
2. **明文傳輸**：除非使用 Kerberos，否則資料以明文在網路上傳輸。
3. **rpcbind 為列舉目標**：111 埠歷史上有多個 CVE 漏洞。

**強化建議**[^systemshardening]：

- **避免使用萬用字元匯出**（如 `*(rw)`），改用明確的 CIDR 網段。
- **保留 `root_squash` 預設值**，絕大多數情境不應使用 `no_root_squash`。
- **使用 `sync`** 確保資料落盤，避免斷電損毀。
- **啟用 Kerberos 安全機制**：`sec=krb5`（認證）、`sec=krb5i`（認證+完整性）、`sec=krb5p`（認證+完整性+加密，最強），可依匯出目錄混用，例如 `sec=krb5p:krb5i:krb5:sys`。
- **純 NFSv4 環境停用 rpcbind**。
- **在 `/etc/nfs.conf` 固定輔助服務埠號**，使防火牆規則可預測。
- **確保 `/etc/idmapd.conf` 的 `Domain` 在伺服器與所有用戶端一致**，否則使用者會被靜默對應為 `nobody`。

### SELinux（RHEL 系列）

SELinux 提供強制存取控制，NFS 相關布林值（boolean）如下[^selinux]：

```bash
sudo setsebool -P nfs_export_all_rw on    # 允許 NFS 匯出讀寫
sudo setsebool -P nfs_export_all_ro on    # 允許 NFS 匯出唯讀
sudo setsebool -P use_nfs_home_dirs on    # 允許 NFS 用於家目錄

# 檢視所有 NFS 相關布林值
sudo getsebool -a | grep nfs
```

檔案情境（file context）設定：

```bash
sudo semanage fcontext -a -t public_content_rw_t "/srv/nfs/shared(/.*)?"
sudo restorecon -Rv /srv/nfs/shared
```

### AppArmor（Ubuntu/Debian）

AppArmor 為路徑導向的存取控制，`nfs-kernel-server` 通常會一併提供相關設定檔[^selinux]：

```bash
sudo aa-status | grep nfs        # 檢視已載入的 NFS 設定檔
sudo aa-complain /usr/sbin/rpc.mountd   # 切換為寬容模式（僅記錄不阻擋）
```

## 九、完整快速上手範例

```bash
# ===== 伺服器端（以 RHEL 系列為例）=====
sudo dnf install -y nfs-utils
sudo mkdir -p /srv/nfs/shared
sudo chown nobody:nobody /srv/nfs/shared
sudo chmod 2770 /srv/nfs/shared

echo "/srv/nfs/shared 192.168.1.0/24(rw,sync,no_subtree_check,root_squash)" | sudo tee -a /etc/exports

sudo systemctl enable --now nfs-server
sudo exportfs -ra
sudo exportfs -v

sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload

# ===== 用戶端 =====
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs-shared
sudo mount -t nfs -o vers=4.2 server.example.com:/srv/nfs/shared /mnt/nfs-shared

# 持久化
echo "server.example.com:/srv/nfs/shared /mnt/nfs-shared nfs defaults,vers=4.2,_netdev,nofail 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
```

## 十、疑難排解

| 症狀 | 可能原因與處理 |
|------|---------------|
| 掛載逾時 | 檢查防火牆是否開放 2049（及 NFSv3 的 111、mountd 埠）；`ss -tlnp \| grep 2049` |
| `access denied by server` | 檢查 `/etc/exports` 用戶端 IP 範圍與權限；確認已執行 `exportfs -ra` |
| 檔案權限顯示 `nobody` | 檢查 `root_squash` 設定或 `/etc/idmapd.conf` 的 `Domain` 是否一致 |
| `showmount` 失敗但可掛載 | 純 NFSv4 環境屬正常現象，參見第六節說明 |
| SELinux 阻擋存取 | 以 `ausearch -m avc --start recent` 檢視拒絕記錄，必要時用 `audit2allow` 產生政策 |

---

## 參考文獻

[^rfc1094]: Sun Microsystems. (1989). *RFC 1094: NFS: Network File System Protocol Specification*. Retrieved 2026-11-12, from https://datatracker.ietf.org/doc/html/rfc1094

[^rfc1813]: Callaghan, B., Pawlowski, B., & Staubach, P. (1995). *RFC 1813: NFS Version 3 Protocol Specification*. Retrieved 2026-11-12, from https://datatracker.ietf.org/doc/html/rfc1813

[^rfc7530]: Haynes, T., & Noveck, D. (2015). *RFC 7530: Network File System (NFS) Version 4 Protocol*. Retrieved 2026-11-12, from https://datatracker.ietf.org/doc/html/rfc7530

[^rfc8881]: Noveck, D., & Lever, C. (2020). *RFC 8881: Network File System (NFS) Version 4 Minor Version 1 Protocol*. Retrieved 2026-11-12, from https://datatracker.ietf.org/doc/html/rfc8881

[^rfc7862]: Haynes, T. (2016). *RFC 7862: Network File System (NFS) Version 4 Minor Version 2 Protocol*. Retrieved 2026-11-12, from https://datatracker.ietf.org/doc/html/rfc7862

[^oracle]: Oracle. (n.d.). *NFS versions*. Retrieved 2026-11-12, from https://docs.oracle.com/en/operating-systems/oracle-linux/8/nfs/nfs-versions_concept.html

[^nxrates]: NXRates. (n.d.). *NFS versions comparison: v3 vs v4 vs v4.2*. Retrieved 2026-11-12, from https://nxrates.com/blog/nfs-versions/

[^systemshardening]: Systems Hardening. (n.d.). *Linux NFS security*. Retrieved 2026-11-12, from https://www.systemshardening.com/articles/linux/linux-nfs-security/

[^ubuntu-nfs]: Canonical. (n.d.). *How to install and configure NFS*. Ubuntu Server Documentation. Retrieved 2026-11-12, from https://ubuntu.com/server/docs/how-to/networking/install-nfs/

[^golinux]: GoLinuxCloud. (n.d.). *How to set up NFS server and client on Linux*. Retrieved 2026-11-12, from https://www.golinuxcloud.com/nfs-server-client-linux/

[^exports5]: Linux man-pages project. (n.d.). *exports(5) — NFS server export table*. Retrieved 2026-11-12, from https://www.man7.org/linux/man-pages/man5/exports.5.html

[^exportfs8]: Linux man-pages project. (n.d.). *exportfs(8) — manage NFS export table*. Retrieved 2026-11-12, from https://man7.org/linux/man-pages/man8/exportfs.8.html

[^showmount]: DevelopNSolve. (n.d.). *Using showmount command in Linux*. Retrieved 2026-11-12, from https://www.developnsolve.com/linux/using-showmount-command-in-linux

[^baeldung]: Baeldung. (n.d.). *Configuring firewalld for NFS connections*. Retrieved 2026-11-12, from https://www.baeldung.com/linux/firewalld-nfs-connections-settings

[^selinux]: OneUptime. (2026, March 4). *NFSv4 SELinux contexts on RHEL 9*. Retrieved 2026-11-12, from https://oneuptime.com/blog/post/2026-03-04-nfsv4-selinux-contexts-rhel-9/view
