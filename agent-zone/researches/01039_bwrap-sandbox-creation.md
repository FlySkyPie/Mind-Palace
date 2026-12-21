# 如何使用 bubblewrap (bwrap) 建立沙箱

## 前言

在 Linux 上執行不受信任的程式或需要限制程式可見檔案、網路與行程時，常會使用沙箱。**bubblewrap**（指令為 `bwrap`）是一套低階、免 root 的沙箱建構工具，透過 Linux namespace 建立新的檔案系統檢視與行程隔離環境[^man][^readme]。本報告說明 bwrap 的運作原理、安裝方式、常用參數、實用範例與安全注意事項。

## bubblewrap 是什麼

bubblewrap 是一套低階的免特權沙箱工具，最初由 Flatpak 等專案使用[^readme]。它會建立一個全新的、完全空白的 mount namespace，根目錄掛載在 tmpfs 上，該 tmpfs 對主機端不可見，且會在最後一個行程結束後自動清除；使用者再透過命令列參數把需要的檔案、裝置與環境變數建構進沙箱[^man]。

bwrap 預設會建立新的 mount namespace，並可選擇建立新的 user、IPC、PID、network 與 UTS namespace；當 bwrap 不是以 root 執行時，user namespace 是必需的[^man]。若需要 PID namespace，bwrap 會在沙箱內執行一個精簡的 PID 1 行程負責回收殭屍行程，並偵測最初應用程式行程（PID 2）的結束狀態[^man]。

主要採用者包含 Flatpak、rpm-ostree 等[^readme]。截至 2026-12-18，GitHub 上的 `containers/bubblewrap` 專案約有 10.0k 星，授權為 LGPL-2.1+[^gh]。

```mermaid
flowchart LR
    H[主機檔案系統] -->|--ro-bind /usr| S[沙箱 mount namespace<br/>tmpfs 根目錄]
    H -->|--bind 資料目錄| S
    B[bwrap 參數] --> S
    S --> P[沙箱內行程]
    P -->|--unshare-pid / --unshare-net 等| N[隔離的 namespace]
```

圖說：bwrap 先建立空的 tmpfs 根目錄，再依參數把主機路徑綁定進去，並依需求建立隔離的 namespace。

## 安裝與環境需求

多數 Linux 發行版都提供 bubblewrap 套件，例如 Debian/Ubuntu 的 `apt install bubblewrap`、Arch Linux 的 `pacman -S bubblewrap`、Fedora 的 `dnf install bubblewrap`[^readme]。也可從原始碼以 Meson 建置：`meson setup _builddir`、`meson compile -C _builddir`、`meson test -C _builddir`、`meson install -C _builddir`[^readme]。

需要特別留意的是，自 v0.12.0 起 bubblewrap 已不再支援 setuid 模式，改為**必須**具備未特權的 user namespace 支援[^arch]。因此它在 `linux-hardened` 核心上預設無法使用；Arch 官方核心預設啟用 `kernel.unprivileged_userns_clone`，在 `linux-hardened` 上需手動執行 `sysctl -w kernel.unprivileged_userns_clone=1`[^arch]。可用 `ls /proc/self/ns` 檢查是否出現 `user`，以確認核心啟用 `CONFIG_USER_NS`[^arch]。

## 核心參數

### 檔案系統相關

這些選項會依命令列出現順序套用到沙箱檔案系統[^man]：

| 參數 | 說明 |
|---|---|
| `--ro-bind SRC DEST` | 將主機的 SRC 以唯讀方式綁定到 DEST[^man] |
| `--ro-bind-try SRC DEST` | 同上，但忽略不存在的 SRC[^man] |
| `--bind SRC DEST` | 將主機的 SRC 以讀寫方式綁定到 DEST[^man] |
| `--bind-try SRC DEST` | 同上，但忽略不存在的 SRC[^man] |
| `--dev-bind SRC DEST` | 以可存取裝置的方式綁定 SRC 到 DEST[^man] |
| `--proc DEST` | 掛載 procfs 到 DEST[^man] |
| `--dev DEST` | 在 DEST 掛載新的 devtmpfs[^man] |
| `--tmpfs DEST` | 在 DEST 掛載新的 tmpfs，常用於 `/tmp` 或 `/run`[^man] |
| `--dir DEST` | 建立目錄 DEST[^man] |
| `--symlink SRC DEST` | 在 DEST 建立指向 SRC 的符號連結[^man] |

### Namespace 與行程隔離

| 參數 | 說明 |
|---|---|
| `--unshare-user` | 建立新的 user namespace[^man] |
| `--unshare-user-try` | 若可行則建立 user namespace，否則略過[^man] |
| `--unshare-ipc` | 建立新的 IPC namespace[^man] |
| `--unshare-pid` | 建立新的 PID namespace[^man] |
| `--unshare-net` | 建立新的 network namespace[^man] |
| `--unshare-uts` | 建立新的 UTS namespace[^man] |
| `--unshare-cgroup` / `--unshare-cgroup-try` | 建立新的 cgroup namespace（或盡力而為）[^man] |
| `--unshare-all` | 取消共用所有可用 namespace，等同 `--unshare-user-try --unshare-ipc --unshare-pid --unshare-net --unshare-uts --unshare-cgroup-try`[^man] |
| `--share-net` | 保留主機網路 namespace，會覆蓋先前的 `--unshare-all` 或 `--unshare-net`[^man] |
| `--uid UID` / `--gid GID` | 在沙箱內使用自訂 UID / GID（需 `--unshare-user`）[^man] |
| `--hostname HOSTNAME` | 設定沙箱 hostname（需 `--unshare-uts`）[^man] |
| `--disable-userns` | 防止沙箱行程再建立 user namespace（需 `--unshare-user`）[^man] |

### 環境變數與安全相關

| 參數 | 說明 |
|---|---|
| `--clearenv` | 清除所有環境變數，只保留 PWD 與後續由 `--setenv` 設定者[^man] |
| `--setenv VAR VALUE` | 設定環境變數[^man] |
| `--unsetenv VAR` | 移除環境變數[^man] |
| `--chdir DIR` | 在沙箱內切換工作目錄[^man] |
| `--new-session` | 呼叫 `setsid()` 建立新的終端工作階段，讓沙箱無法注入輸入到終端[^man] |
| `--die-with-parent` | 當 bwrap 或其父行程結束時，以 SIGKILL 終止所有沙箱行程[^man] |
| `--seccomp FD` | 從 FD 載入 cBPF 格式的 seccomp 規則[^man] |
| `--cap-drop CAP` | 移除指定 capability，預設沙箱內不保留任何 capability[^man] |

## 基本範例

### 1. 重用主機 `/usr` 的最小沙箱

```bash
bwrap \
    --ro-bind /usr /usr \
    --symlink usr/lib64 /lib64 \
    --proc /proc \
    --dev /dev \
    --unshare-pid \
    --new-session \
    bash
```

這是官方 README 提供的範例：把 `/usr` 唯讀綁定進沙箱、建立 `/lib64` 符號連結、掛載 `/proc` 與 `/dev`，並建立 PID namespace 與新終端工作階段[^readme]。

### 2. 全面隔離但保留網路

```bash
bwrap \
    --ro-bind / / \
    --dev /dev \
    --proc /proc \
    --tmpfs /tmp \
    --tmpfs /run \
    --unshare-all \
    --share-net \
    --die-with-parent \
    --new-session \
    bash
```

此範例把主機 `/` 以唯讀方式綁定，`/tmp` 與 `/run` 使用獨立的 tmpfs，`--unshare-all` 隔離所有 namespace 後再以 `--share-net` 保留網路，並在父行程死亡時終止沙箱[^man]。

### 3. 封閉網路的最小化執行環境

```bash
bwrap \
    --ro-bind /usr/bin/7za /usr/bin/7za \
    --symlink usr/lib /lib64 \
    --tmpfs /usr/lib/modules \
    --tmpfs /usr/lib/systemd \
    --dev /dev \
    --bind /sandbox /sandbox \
    --unshare-all \
    --hostname p7zip \
    --unsetenv XAUTHORITY \
    --new-session \
    /usr/bin/7za "$@"
```

ArchWiki 的 p7zip 範例示範如何只綁定單一執行檔、以 tmpfs 遮蔽不需要的目錄，並以 `--unshare-all` 完全隔離網路與其他 namespace[^examples]。

### 4. 以自訂 UID/GID 執行

```bash
bwrap --ro-bind / / --unshare-user --uid 256 --gid 512 bash
```

此指令把主機 `/` 以唯讀方式綁定，建立 user namespace，並把沙箱內的 UID 與 GID 設為 256 與 512[^arch]。

### 5. 桌面應用程式（Firefox）範例

ArchWiki 列出一份相對完整的 Firefox 沙箱範例：以 `--ro-bind` 綁定 `/usr/lib`、`/usr/bin`、字型與 `resolv.conf`，以 `--bind` 綁定 `~/.mozilla`、下載目錄，透過 `--dev-bind /dev/dri` 提供 GPU，透過 `--ro-bind` 提供 Wayland 與 PulseAudio socket，並使用 `--unshare-all --share-net --die-with-parent --new-session`[^examples]。此範例顯示實務上要讓桌面程式運作，需逐項把必要資源綁定進沙箱。

## 安全注意事項

bubblewrap 官方明言：它是用來**建構**沙箱環境的工具，而不是一個完整、立即可用的沙箱；防護強度完全取決於傳入的參數，較高階的框架（如 Flatpak）才負責定義自身的安全模型[^readme]。維護者相信 bubblewrap 不會導致權限提升，因為它使用 `PR_SET_NO_NEW_PRIVS` 關閉 setuid 二進位檔，並在沙箱中丟棄所有 capability[^readme][^man]。不過沙箱內行程仍可能造成阻斷服務攻擊[^readme]。

實務上需注意以下幾點：

- **務必使用 `--new-session`**：若未使用，沙箱內行程可透過 TIOCSTI 將按鍵注入終端，進而嘗試在沙箱外執行命令（CVE-2017-5226）；Flatpak 則以 seccomp 過濾此行為[^arch]。
- **D-Bus socket 綁定可導致逃脫**：把 D-Bus socket 綁定進沙箱可能讓程式透過 systemd 等服務執行沙箱外的操作，應改用 `xdg-dbus-proxy` 過濾[^readme]。
- **X11 沒有應用程式間隔離**：可存取 X11 socket 的沙箱程式能側錄其他 X11 應用程式的按鍵與畫面；可改用 Wayland，或以 xpra、Xephyr 提供額外的 X11 環境[^arch]。
- **綁定的內容就是攻擊面**：任何被掛載進沙箱的檔案或 socket 都可能被用來提升權限，邊界強度取決於參數設定[^readme][^arch]。
- **AppArmor 與 user namespace 限制**：部分系統透過 AppArmor 限制未特權 user namespace，會影響 bubblewrap 的可用性，需要依發行版設定調整[^arch]。

## 參考資料

[^man]: bwrap(1) — container setup utility. (n.d.). Arch Linux man pages. Retrieved 2026-12-18, from https://man.archlinux.org/man/bwrap.1.en
[^readme]: containers. (n.d.). bubblewrap README. GitHub. Retrieved 2026-12-18, from https://github.com/containers/bubblewrap
[^gh]: containers. (n.d.). bubblewrap. GitHub. Retrieved 2026-12-18, from https://github.com/containers/bubblewrap
[^arch]: ArchWiki. (n.d.). Bubblewrap. Retrieved 2026-12-18, from https://wiki.archlinux.org/title/Bubblewrap
[^examples]: ArchWiki. (n.d.). Bubblewrap/Examples. Retrieved 2026-12-18, from https://wiki.archlinux.org/title/Bubblewrap/Examples
