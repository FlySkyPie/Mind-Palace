# Bubblewrap 的工作原理

## 摘要

Bubblewrap（`bwrap`）是一套低階、無特權的 Linux 沙箱工具，主要作為 Flatpak 等應用程式隔離框架的底層沙箱引擎[^repo]。它本身不提供固定的安全政策，而是讓呼叫者透過命令列參數，利用 Linux 命名空間（namespaces）、bind mount、`pivot_root`、能力（capabilities）與 seccomp 等核心機制，自行組裝出一個空白的檔案系統與執行環境[^readme]。本文說明其專案概況、沙箱建構流程、各項隔離機制、安全模型與限制。

## 專案概況

| 項目 | 內容 |
| :--- | :--- |
| 專案 | `containers/bubblewrap`，描述為「Low-level unprivileged sandboxing tool used by Flatpak and similar projects」[^api] |
| 主要語言 | C[^api] |
| 建立時間 | 2016-02-16[^api] |
| GitHub 星數 | 10,082（擷取於 2026-12-25）[^api] |
| Fork 數 | 442[^api] |
| 授權 | LGPL-2.1-or-later（0.12.0 起由 LGPL-2.0-or-later 變更）[^news] |
| 最新發布 | v0.13.1（2026-10-14）[^release] |
| 建置系統 | Meson（0.11.0 起移除 Autotools）[^news] |
| 主要用途 | Flatpak、rpm-ostree 等專案[^readme] |

## 核心設計理念

Bubblewrap 的定位是一個「沙箱原語（primitive）」，而非完整的沙箱產品。官方 README 明確區分兩種安全概念：**系統安全**（system security，指不會造成主機權限提升）與**沙箱安全**（sandbox security，指沙箱內外實際隔離的程度）[^readme]。

- 系統安全：維護者認為它在搭配一般發行版軟體使用時不會允許權限提升，但可能增加已登入使用者發動阻斷服務（DoS）攻擊的能力[^readme]。
- 沙箱安全：Bubblewrap 不是具特定安全政策的完整沙箱，隔離強度完全由傳入的參數決定；安全政策由 Flatpak 等上層框架負責定義[^readme]。

其核心特徵是**完全不需要 root**：非 root 使用者會自動使用 Linux user namespace 來建立沙箱[^readme][^man]。此外，Bubblewrap 已於 0.12.0 全面移除 setuid 模式的建置支援，理由是現代 Linux 發行版已普遍支援無特權 user namespace[^news]。

## 沙箱建構流程

Bubblewrap 的運作可概括為：建立新的 mount namespace，以一個主機看不見的 tmpfs 作為新根目錄，再依參數逐項把目錄、裝置、`/proc` 等掛載進新根，最後套用能力與 seccomp 過濾器並執行目標程式[^readme][^source]。

```mermaid
flowchart TD
    A[呼叫 bwrap 並傳入參數] --> B[acquire_privs 檢查權限]
    B --> C[prctl PR_SET_NO_NEW_PRIVS]
    C --> D[解析參數為 SetupOp 串列]
    D --> E[raw_clone 建立子行程<br/>必定 CLONE_NEWNS<br/>可選 NEWUSER/NEWPID/NEWNET/NEWIPC/NEWUTS/NEWCGROUP]
    E --> F[父行程: 設定 uid_map/gid_map<br/>drop_privs 後進入 monitor_child]
    E --> G[子行程: 等待父行程完成映射]
    G --> H[將 / 掛載傳播設為 MS_SLAVE]
    H --> I[在 base_path 掛載 tmpfs<br/>MS_NODEV 與 MS_NOSUID]
    I --> J[建立 newroot 與 oldroot 目錄]
    J --> K[第一次 pivot_root<br/>tmpfs 成為 /，舊根移到 oldroot]
    K --> L[setup_newroot 逐項處理掛載<br/>bind mount、tmpfs、proc、dev、overlay]
    L --> M[卸載 oldroot]
    M --> N[第二次 pivot_root . .<br/>讓 newroot 成為正式根目錄]
    N --> O[必要時建立第二層 userns 或 devpts]
    O --> P[drop_privs 保留必要能力]
    P --> Q[載入並套用 seccomp 過濾器]
    Q --> R[execvp 執行目標命令]
```

### 關鍵步驟說明

1. **命名空間建立**：Bubblewrap 以 `clone()`（原始碼中的 `raw_clone`）建立子行程，旗標一定包含 `SIGCHLD | CLONE_NEWNS`，再依參數加上 `CLONE_NEWUSER`、`CLONE_NEWPID`、`CLONE_NEWNET`、`CLONE_NEWIPC`、`CLONE_NEWUTS`、`CLONE_NEWCGROUP`[^source]。
2. **Root tmpfs 與雙重 `pivot_root`**：先以 `MS_NODEV | MS_NOSUID` 掛載 tmpfs，再執行第一次 `pivot_root` 把 tmpfs 變成新根、舊根放到 `oldroot`；完成掛載設定後卸載 `oldroot`，再以 `pivot_root(".", ".")` 讓 `/newroot` 成為最終根目錄[^source]。
3. **檔案系統組裝**：`setup_newroot()` 依照命令列建立的 `SetupOp` 串列，逐一建立目錄、執行 bind mount、掛載 tmpfs、`/proc`、`/dev` 與 overlay 等[^source]。
4. **收尾**：視需要建立第二層 user namespace，接著 `drop_privs()` 丟棄能力，最後在 `execvp()` 前一刻套用 seccomp 過濾器[^source]。

## 隔離機制詳解

### 1. Linux 命名空間

Bubblewrap 支援七種命名空間，其中 mount namespace 永遠建立，其餘依選項啟用[^source][^man]。

| 命名空間 | 旗標 | 主要選項 | 作用 |
| :--- | :--- | :--- | :--- |
| Mount | `CLONE_NEWNS` | 永遠啟用 | 提供與主機隔離的檔案系統檢視[^source] |
| User | `CLONE_NEWUSER` | `--unshare-user`、`--unshare-user-try`；非 root 自動啟用 | 隱藏其他 uid/gid，讓沙箱可使用不同身分並取得命名空間內權限[^man] |
| PID | `CLONE_NEWPID` | `--unshare-pid` | 沙箱看不到外部行程，並以極簡 PID 1 回收殭屍行程[^man] |
| Network | `CLONE_NEWNET` | `--unshare-net` | 沙箱只保留 loopback 網路[^source] |
| IPC | `CLONE_NEWIPC` | `--unshare-ipc` | 隔離 SysV 共享記憶體與號誌[^source] |
| UTS | `CLONE_NEWUTS` | `--unshare-uts` | 提供獨立主機名稱[^source] |
| Cgroup | `CLONE_NEWCGROUP` | `--unshare-cgroup`、`--unshare-cgroup-try` | 獨立 cgroup 檢視[^man] |

`--unshare-all` 等於同時啟用 `--unshare-user-try --unshare-ipc --unshare-pid --unshare-net --unshare-uts --unshare-cgroup-try`，可用 `--share-net` 保留網路命名空間[^man]。

### 2. tmpfs 與雙重 `pivot_root`

Bubblewrap 的沙箱根目錄不是 chroot，而是一個位於 tmpfs 上的全新空目錄結構。README 描述：它建立一個「完全空白」的 mount namespace，根目錄位於 tmpfs 上，主機看不到，且會在最後一個行程結束時自動清除[^readme]。

原始碼顯示的流程是先 `mount(NULL, "/", NULL, MS_SLAVE | MS_REC, NULL)` 避免掛載事件傳播回主機，接著在 `base_path` 掛載 tmpfs，然後執行兩次 `pivot_root`[^source]。這種雙重 `pivot_root` 技巧可避免舊根目錄干擾後續 bind mount[^source]。

### 3. Bind mount、Overlay 與其他掛載

沙箱內的檔案主要透過 bind mount 從主機引入，選項包括：

- `--bind SRC DEST`（讀寫）、`--ro-bind SRC DEST`（唯讀）、`--dev-bind SRC DEST`（允許裝置存取），以及對應的 `-try` 版本[^man]。
- `--bind-fd`／`--bind-data` 可從檔案描述子掛載或寫入資料[^source]。
- 所有 bind mount 預設為 `nodev`[^readme]。
- 0.11.0 起支援 overlay 掛載：`--overlay`、`--tmp-overlay`、`--ro-overlay`、`--overlay-src`[^news][^man]。
- `--tmpfs DEST` 可在沙箱內額外掛載 tmpfs；`--proc`、`--dev` 則用來建立 `/proc` 與 `/dev`[^man]。

撰寫時，Bubblewrap 會拒絕在 symlink 上掛載目標，並在 `--bind-fd` 掛載後比對 inode 與裝置編號，以偵測 TOCTTOU 競態[^source]。0.12.0 進一步以 `openat2(RESOLVE_IN_ROOT)`（含備援實作）解析設定過程中的絕對 symlink，修正可能逃逸沙箱的漏洞 GHSA-pxhw-h44j-8pfx[^news]。

### 4. User namespace 與身分映射

非 root 使用者執行 `bwrap` 時會自動啟用 user namespace[^source]。父行程負責寫入 `uid_map`／`gid_map`，子行程等待映射完成後再繼續設定[^source]。`--uid` 與 `--gid` 可指定沙箱內使用的 UID/GID，但需搭配 `--unshare-user`[^man]。

`--disable-userns` 可用來阻止沙箱內程式再建立新的 user namespace：做法是將 `user.max_user_namespaces` 設為 1，再進入一個無法提高該限制的巢狀 user namespace，且必須先使用 `--unshare-user`[^man]。這可防止程式重新排列檔案系統命名空間或進行更複雜的命名空間操作[^man]。

### 5. 能力（Capabilities）與 `PR_SET_NO_NEW_PRIVS`

Bubblewrap 在 `main()` 一開始就呼叫 `prctl(PR_SET_NO_NEW_PRIVS, 1)`，確保行程與其子行程無法透過 `execve()` 取得新權限，這也是關閉 setuid 提權管道的關鍵[^source][^readme]。

能力處理重點如下：

- 預設情況下，沙箱內行程不保留任何 capability[^man]。
- 可用 `--cap-add`／`--cap-drop` 調整，特殊值 `ALL` 代表全部，且依命令列順序處理[^man]。
- 實作上以 `capset()` 設定能力、以 `prctl(PR_CAPBSET_DROP)` 移除 bounding set，並以 `PR_CAP_AMBIENT_RAISE` 將要求的能力加入 ambient set，使其可跨 `execve()` 保留[^source]。
- 0.12.0 起完全拒絕以 setuid 或檔案能力方式執行的 bubblewrap，`acquire_privs()` 會在偵測到 real uid 與 effective uid 不同時直接報錯[^source][^news]。

### 6. Seccomp

Bubblewrap 透過 `--seccomp FD`（單一）或 `--add-seccomp-fd FD`（可重複）接收由使用者提供的已編譯 cBPF 程式，並以 `prctl(PR_SET_SECCOMP, SECCOMP_MODE_FILTER, ...)` 套用[^man][^source]。

- 過濾器在最終 `execvp()` 前一刻套用，避免過濾器需要處理執行前的設定動作[^source]。
- 在 PID 命名空間模式下，極簡 PID 1 行程也會套用過濾器[^source]。
- 使用 `--add-seccomp-fd` 時，除了最後一個程式外，其餘程式都必須允許 `PR_SET_SECCOMP` prctl[^man]。

### 7. PID 1 與殭屍行程回收

使用 PID 命名空間時，Bubblewrap 會在沙箱內執行一個極簡的 PID 1 行程（`do_init()`），負責回收殭屍行程，並在初始應用程式（PID 2）結束時回報其退出狀態[^man][^source]。若不想要這個 PID 1，可使用 `--as-pid-1`[^man]。

### 8. 其他安全與生命週期控制

- `--new-session`：呼叫 `setsid()` 建立新終端工作階段，避免沙箱利用 `TIOCSTI` ioctl 向終端注入輸入而導致沙箱外命令執行（CVE-2017-5226）[^man]。
- `--die-with-parent`：以 `PR_SET_PDEATHSIG` 讓沙箱子行程在父行程死亡時收到 SIGKILL[^man][^source]。
- `--not-a-security-boundary`：宣告此次呼叫不作為安全邊界，部分非致命設定失敗（如自動掛載逾時）改為警告而非錯誤，但命名空間建立、`pivot_root`、能力剝奪等基本操作仍會硬性失敗[^man]。

## 安全模型與限制

### 安全模型

Bubblewrap 的安全模型建立在「無特權 user namespace + `PR_SET_NO_NEW_PRIVS` + 能力剝奪 + seccomp + 掛載限制」之上[^readme][^source]。官方建議將其視為建構沙箱的積木：由 Flatpak 等框架決定要暴露哪些檔案、socket 與裝置[^readme]。

### 已知限制

1. **TIOCSTI**：若沒有用 seccomp 過濾 `TIOCSTI`，又沒有使用 `--new-session`，沙箱內程式可能向控制終端注入輸入，造成沙箱外命令執行（CVE-2017-5226）[^man][^readme]。
2. **D-Bus socket**：直接把 D-Bus socket bind 進沙箱，可能被用來透過 systemd 執行命令；官方建議使用 `xdg-dbus-proxy` 過濾 D-Bus 通訊[^readme]。
3. **巢狀沙箱衝突**：部分應用程式（如瀏覽器）會自行套用 seccomp 沙箱；若 Bubblewrap 限制了 seccomp 系統呼叫或使政策檔案不可見，應用程式可能無法建立自身的限制[^readme]。
4. **User namespace 依賴**：0.12.0 移除 setuid 支援後，Bubblewrap 完全依賴系統的無特權 user namespace 支援[^news]。

## 與其他沙箱工具的比較

| 面向 | Bubblewrap | Firejail | nsjail | Docker／runc |
| :--- | :--- | :--- | :--- | :--- |
| 特權模式 | 無特權 user namespace；拒絕 setuid[^readme][^news] | 使用 setuid root 執行檔[^firejail] | 支援特權與無特權模式[^nsjail] | 用戶端－伺服器常駐架構[^runc] |
| 安全政策 | 不內建政策，由呼叫者參數決定[^readme] | 內建大量桌面應用程式設定檔[^firejail] | 以設定檔描述隔離政策[^nsjail] | 符合 OCI 規格的容器執行環境[^runc] |
| Seccomp | 由使用者提供原始 BPF 程式[^man] | 內建 seccomp-bpf 規則[^firejail] | 透過 Kafel 語言編譯 BPF[^nsjail] | 以 libseccomp 描述設定檔[^runc] |
| 定位 | 低階沙箱積木[^readme] | 完整桌面沙箱工具[^firejail] | 服務隔離導向的安全沙箱[^nsjail] | 完整容器執行環境[^runc] |

## 實際應用：以 Flatpak 為例

Flatpak 的沙箱建立在 Bubblewrap 之上。Flatpak 文件指出，Bubblewrap 讓無特權使用者能利用核心的命名空間、bind mount 與 seccomp 規則建立並執行容器[^flatpak-hood]。實際執行時，Flatpak 會組裝大量 `--ro-bind`、`--proc`、`--dev`、`--unshare-*`、`--seccomp` 等參數，再呼叫 `flatpak-bwrap` 設定沙箱[^flatpak-perms]。

在預設情況下，Flatpak 沙箱幾乎沒有主機檔案存取權，只能看到 runtime、應用程式、`~/.var/app/$FLATPAK_ID` 與 `$XDG_RUNTIME_DIR/app/$FLATPAK_ID`，且僅後兩者可寫[^flatpak-perms]。沙箱內所有掛載皆為 `nosuid` 與 `nodev`（`/dev` 與 `/dev/pts` 除外），且除了根 tmpfs、`/var`、`/proc` 部分路徑、`/dev/pts`、`/dev/shm` 之外多為唯讀[^flatpak-perms]。

D-Bus 存取預設受到過濾：Flatpak 不直接暴露 bus socket，而是透過 `xdg-dbus-proxy` 代理，只允許應用程式擁有自身命名空間、與 `org.freedesktop.DBus` 及 `org.freedesktop.portal.*` 通訊[^flatpak-perms][^readme]。需要存取主機資源時，建議透過入口網站（portals）由 `xdg-desktop-portal` 在使用者同意下動態授權，而非給予靜態檔案系統權限[^flatpak-perms]。

```mermaid
flowchart LR
    subgraph HOST[主機]
        FP[Flatpak 用戶端]
        BP[flatpak-bwrap]
        DP[xdg-dbus-proxy]
        PORTAL[xdg-desktop-portal]
    end
    subgraph SB[沙箱]
        NS[命名空間<br/>Mount/PID/Net/IPC/User/UTS]
        FS[唯讀 runtime 與 app<br/>可寫 ~/.var/app]
        SEC[seccomp 過濾器]
    end
    FP -->|組裝參數並執行| BP
    BP -->|建立| NS
    BP -->|掛載| FS
    BP -->|套用| SEC
    SB -->|經代理的 D-Bus| DP
    SB -->|入口網站請求| PORTAL
```

## 版本演進與重要變更

| 版本 | 日期 | 重要變更 |
| :--- | :--- | :--- |
| 0.11.0 | 2024-10-30 | 新增 overlay 掛載選項；移除 Autotools，改用 Meson[^news] |
| 0.11.2 | 2026-04-23 | 新增 `-Dsupport_setuid` 建置選項（預設 false）；修正 setuid 模式下未設為 dumpable 的 CVE-2026-41163[^news] |
| 0.12.0 | 2026-08-26 | 完全移除 setuid 建置支援；新增 `--not-a-security-boundary`；授權改為 LGPL-2.1-or-later；修正 GHSA-pxhw-h44j-8pfx[^news] |
| 0.13.0 | 2026-09-22 | 使用 `mount_setattr()`（Linux 5.12+）重掛 `ro`、`nodev`、`nosuid`；新增除錯日誌建置選項[^news] |
| 0.13.1 | 2026-10-14 | 支援多個 `--sync-fd`；修正缺少讀取權限時開啟父目錄的錯誤[^release] |

## 結論

Bubblewrap 的核心價值在於以最少的功能提供可組合的沙箱原語：它利用 mount namespace、tmpfs、雙重 `pivot_root`、bind mount 建構空白根檔案系統，搭配 user namespace、能力剝奪、`PR_SET_NO_NEW_PRIVS` 與 seccomp 控制行程權限，並透過拒絕 setuid 模式與多項競態、symlink 防護維持系統安全[^readme][^source][^news]。它本身不決定安全政策，而是由 Flatpak 等上層框架依需求組合出具體的隔離邊界[^readme][^flatpak-perms]。

## 參考文獻

[^repo]: containers. (n.d.). *bubblewrap* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/containers/bubblewrap

[^readme]: containers. (n.d.). *bubblewrap README* [Computer software documentation]. GitHub. Retrieved 2026-12-25, from https://github.com/containers/bubblewrap/blob/main/README.md

[^api]: GitHub. (n.d.). *GitHub REST API: repos/containers/bubblewrap* [Data set]. Retrieved 2026-12-25, from https://api.github.com/repos/containers/bubblewrap

[^release]: containers. (2026-10-14). *bubblewrap v0.13.1* [Release]. GitHub. https://github.com/containers/bubblewrap/releases/tag/v0.13.1

[^news]: containers. (n.d.). *NEWS.md* [Release notes]. GitHub. Retrieved 2026-12-25, from https://github.com/containers/bubblewrap/blob/main/NEWS.md

[^source]: containers. (n.d.). *bubblewrap.c* [Source code]. GitHub. Retrieved 2026-12-25, from https://github.com/containers/bubblewrap/blob/main/bubblewrap.c

[^man]: Arch Linux. (n.d.). *bwrap(1) — Arch manual pages*. Retrieved 2026-12-25, from https://man.archlinux.org/man/bwrap.1.en

[^firejail]: netblue30. (n.d.). *firejail* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/netblue30/firejail

[^nsjail]: Google. (n.d.). *nsjail* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/google/nsjail

[^runc]: Open Containers Initiative. (n.d.). *runc* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/opencontainers/runc

[^flatpak-hood]: Flatpak. (n.d.). *Under the hood*. Flatpak documentation. Retrieved 2026-12-25, from https://docs.flatpak.org/en/latest/under-the-hood.html

[^flatpak-perms]: Flatpak. (n.d.). *Sandbox permissions*. Flatpak documentation. Retrieved 2026-12-25, from https://docs.flatpak.org/en/latest/sandbox-permissions.html
