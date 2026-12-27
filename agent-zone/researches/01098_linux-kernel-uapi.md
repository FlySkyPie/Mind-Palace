# Linux Kernel UAPI（使用者空間 API）研究報告

## 摘要

Linux 核心的 **UAPI**（Userspace API，使用者空間應用程式介面）是核心提供給使用者空間程式使用的介面契約，涵蓋系統呼叫（system call）、ioctl、netlink、procfs/sysfs 等互動方式，以及定義這些介面的標頭檔與資料結構[^stable-api]。核心原始碼把這些對外公開的標頭檔集中在 `include/uapi/` 與各架構的 `arch/*/include/uapi/`，並透過 `make headers_install` 匯出給 C 函式庫與應用程式使用[^headers-install]。與核心內部 API 不同，UAPI 長期維持向後相容，核心社群的核心原則是「不破壞使用者空間」[^stable-api]。

## 1. 定義：什麼是 UAPI

UAPI 是核心與使用者空間之間的介面。核心文件明確指出：

> 「核心到使用者空間的介面，就是應用程式使用的介面，也就是系統呼叫介面。」[^stable-api]

這表示 UAPI 不只是單一標頭檔，而是以下項目的總和：

- 系統呼叫的編號、參數與回傳語意
- 傳遞給核心的資料結構與常數
- ioctl 指令編號與其承載的結構
- netlink 協定與屬性
- procfs、sysfs 等虛擬檔案系統所暴露的介面

相對地，**核心內部 API**（例如驅動程式之間的函式呼叫、核心內部結構）並沒有穩定保證，核心文件特別強調這一點，避免把兩者混淆[^stable-api]。

## 2. UAPI 標頭檔的位置與結構

### 2.1 `include/uapi/`

架構無關的 UAPI 標頭檔位於 `include/uapi/`，內含系統呼叫編號、型別定義、協定與裝置常數等。例如：

- `include/uapi/asm-generic/unistd.h`：通用系統呼叫編號
- `include/uapi/linux/types.h`：UAPI 固定寬度型別
- `include/uapi/linux/netlink.h`：netlink 相關定義
- `include/uapi/linux/ioctl.h`：ioctl 相關定義

### 2.2 `arch/*/include/uapi/`

各架構特有的 UAPI 標頭檔位於 `arch/<arch>/include/uapi/`，例如各架構的訊號編號、ptrace 暫存器定義、`sigcontext` 等。系統呼叫表則位於各架構的目錄中（例如 x86 的 `arch/x86/entry/syscalls/`）[^adding-syscalls]。

### 2.3 匯出：`make headers_install`

核心建置系統提供 `make headers_install` 目標，把核心的標頭檔匯出成適合使用者空間程式使用的形式[^headers-install]。

```bash
make headers_install ARCH=i386 INSTALL_HDR_PATH=/usr
```

- `ARCH` 指定目標架構，預設為目前架構。
- `INSTALL_HDR_PATH` 指定安裝路徑，預設為 `./usr`。
- 匯出時會建立 `include/` 目錄，將清理後的標頭檔安裝到 `INSTALL_HDR_PATH/include/` 下，包含 `linux/`、`asm/`、`asm-generic/`（以及 `drm/`、`sound/` 等）子目錄[^headers-install]。

匯出時會以 `scripts/unifdef -U__KERNEL__ -D__EXPORTED_HEADERS__` 處理標頭檔，移除所有 `#ifdef __KERNEL__` 區段，並改寫 `asm`、`inline`、`volatile` 等關鍵字[^headers-script]。匯出的標頭檔也必須具備 `WITH Linux-syscall-note` 的 SPDX 標識；`scripts/headers_install.sh` 會強制檢查，而 `usr/include/Makefile` 則以 C90 標準驗證這些標頭檔[^headers-script]。之所以如此，是因為 UAPI 標頭檔必須能被任何授權條款的使用者空間程式包含，因此核心以 `GPL-2.0 WITH Linux-syscall-note` 標示這些檔案，明示系統呼叫邊界不將 GPL 義務延伸到與核心通訊的軟體[^license-rules]。之後由 glibc、musl 等 C 函式庫使用，以定義系統呼叫與常數[^headers-install]。

## 3. 穩定 ABI 保證：「不破壞使用者空間」

Linux 核心對 UAPI 最重要的政策是**長期穩定**。官方文件指出，核心到使用者空間的介面「非常穩定，不會被破壞」，即使是早期核心編譯的舊程式，也能在較新的核心上執行[^stable-api]。

其實務意義包括：

1. **系統呼叫一旦加入就必須永久支援**：核心文件指出，新的系統呼叫「構成核心 API 的一部分，必須無限期支援」[^adding-syscalls]。
2. **破壞既有使用者空間的變更會被拒絕或回退**：這是 Linus Torvalds 長期執行的原則，通常以「we do not break userspace」稱之。
3. **保證僅限核心到使用者空間**：核心內部介面不在保證範圍內[^stable-api]。

## 4. 相容性規則

`headers_install` 文件說明了標頭檔的相容性方向[^headers-install]：

- **向後相容**：以舊核心標頭檔編譯的程式，可以在較新的核心上執行（可能無法使用新功能）。
- **不向前相容**：以較新核心標頭檔編譯的程式，可能無法在舊核心上執行。

除此之外，UAPI 設計還有多項規則：

| 規則 | 說明 |
|------|------|
| 固定寬度型別 | 必須使用 `__u32`、`__s64` 等核心專用型別，避免與使用者空間的 typedef 衝突[^ioctl] |
| 明確填充 | 依自然大小對齊，並對結構明確填充；含 64 位元型別的結構需填充至 64 位元倍數[^ioctl] |
| 驗證旗標 | 不認識的旗標必須以 `-EINVAL` 拒絕[^adding-syscalls] |
| 指標使用 `__u64` | UAPI 結構中的指標以 `__u64` 表示，不可使用原始指標[^ioctl] |
| 使用 `SYSCALL_DEFINEn()` | 新增系統呼叫應使用此巨集，而非直接撰寫 `sys_xyzzy()`[^adding-syscalls] |
| 提供 `*at()` 變體 | 以檔名為基礎的新系統呼叫應同時提供 `xyzzyat()` 變體[^adding-syscalls] |
| 回傳檔案描述子 | 核心物件原則上以 FD 作為控制代碼，而非自訂 handle[^adding-syscalls] |
| 使用單調時鐘 | 與時間相關的 UAPI 應使用 `CLOCK_MONOTONIC`，逾時參數採絕對時間[^adding-syscalls] |
| debugfs 不是 UAPI | debugfs 不提供正式介面保證，不應以此新增使用者空間 API[^adding-syscalls] |

## 5. 常見的 UAPI 介面類型

```mermaid
flowchart LR
    U[使用者空間程式] -->|系統呼叫| K[Linux 核心]
    U -->|ioctl| D[裝置或子系統]
    U -->|netlink socket| N[網路與核心子系統]
    U -->|procfs / sysfs| F[虛擬檔案系統]
    K --- D
    K --- N
    K --- F
```

### 5.1 系統呼叫

系統呼叫是最典型的 UAPI。核心以 `SYSCALL_DEFINEn()` 定義，並在系統呼叫表中註冊；使用者空間透過 libc 的 `syscall()` 包裝或組語呼叫[^adding-syscalls]。新增系統呼叫通常需要修改：

- `include/uapi/asm-generic/unistd.h`（核心 6.11 起，部分架構改為更新 `scripts/syscall.tbl`，例如 arc、arm64、riscv 等）[^adding-syscalls]
- 各架構的系統呼叫表
- `include/linux/syscalls.h`
- `kernel/sys_ni.c` 的 `-ENOSYS` 預設 stub
- 相關 `CONFIG` 選項

### 5.2 ioctl

ioctl 是裝置與子系統常用的多工系統呼叫。官方文件要求 UAPI 結構使用固定大小型別、明確填充、檢查未使用欄位為零，並以 `__u64` 表示指標[^ioctl]。相關規範可見於核心的 ioctl 使用者空間 API 文件[^ioctl-doc]。

### 5.3 netlink

netlink 是透過 socket 進行的核心與使用者空間通訊機制，常用於網路、路由與裝置設定。核心提供 Generic Netlink 與 YAML 協定規格等機制[^netlink]。

### 5.4 procfs 與 sysfs

procfs 與 sysfs 以虛擬檔案形式暴露核心狀態與設定。核心文件建議，若只是暴露執行期系統資訊，sysfs 或 `/proc` 可能比新增系統呼叫更合適；但 debugfs 不屬於正式使用者空間介面[^adding-syscalls]。

## 6. 重點整理

- **UAPI 是核心對使用者空間的介面契約**，以系統呼叫為核心，另包含 ioctl、netlink、procfs/sysfs 等[^stable-api]。
- **對外標頭檔位於 `include/uapi/` 與 `arch/*/include/uapi/`**，由 `make headers_install` 匯出[^headers-install]。
- **UAPI 長期穩定**：系統呼叫一經加入即需永久支援，核心不會破壞既有使用者空間[^stable-api][^adding-syscalls]。
- **相容性方向**：向後相容可用，向前相容不保證[^headers-install]。
- **設計規範**：固定寬度型別、明確填充、驗證未知旗標、指標用 `__u64`、優先提供 `*at()` 變體等[^ioctl][^adding-syscalls]。

## 參考文獻

[^stable-api]: Kroah-Hartman, G. (n.d.). *Stable API nonsense*. The Linux Kernel documentation. Retrieved 2026-12-25, from https://docs.kernel.org/process/stable-api-nonsense.html

[^adding-syscalls]: The Linux Kernel documentation. (n.d.). *Adding a new system call*. Retrieved 2026-12-25, from https://docs.kernel.org/process/adding-syscalls.html

[^ioctl]: The Linux Kernel documentation. (n.d.). *Botching up ioctls*. Retrieved 2026-12-25, from https://docs.kernel.org/process/botching-up-ioctls.html

[^headers-install]: The Linux Kernel documentation. (n.d.). *Headers install*. Retrieved 2026-12-25, from https://docs.kernel.org/kbuild/headers_install.html

[^ioctl-doc]: The Linux Kernel documentation. (n.d.). *ioctl() based interfaces*. Retrieved 2026-12-25, from https://docs.kernel.org/userspace-api/ioctl/index.html

[^netlink]: The Linux Kernel documentation. (n.d.). *Netlink*. Retrieved 2026-12-25, from https://docs.kernel.org/userspace-api/netlink/index.html

[^headers-script]: Linux kernel source. (n.d.). *scripts/headers_install.sh*. Retrieved 2026-12-25, from https://raw.githubusercontent.com/torvalds/linux/master/scripts/headers_install.sh

[^license-rules]: The Linux Kernel documentation. (n.d.). *Linux kernel licensing rules*. Retrieved 2026-12-25, from https://docs.kernel.org/process/license-rules.html
