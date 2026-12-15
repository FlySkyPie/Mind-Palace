# NonRAID 是否支援 ARM（Raspberry Pi）？

## 摘要

**結論：官方不支援。** NonRAID 是一套以 Linux 核心模組 (kernel module) 形式運作的儲存陣列工具，其核心驅動程式 (kernel driver) 在官方立場上目前**僅支援 x86（x86_64 / amd64）架構**。專案維護者 qvr 已在官方討論區明確表示「核心驅動只支援 x86 架構，因此無法在 ARM 路由器盒等裝置上運作」[^d113]。官方釋出的預編譯套件 (`nonraid-dkms`) 也只有 `amd64` 版本，沒有 `arm64` 或 `armhf`/`armv7` 版本[^releases]。因此，Raspberry Pi 等 ARM 裝置目前**不在官方支援範圍內**。

需補充的是，官方「不支援」並不等同於原始碼「無法編譯」。本報告進一步檢視原始碼後發現，核心模組的原始碼本身大多為可攜式 (portable) 的 C 程式碼，理論上存在自行編譯到 ARM64 的可能，但屬未經驗證、且可能遭遇核心版本相容性問題的自負風險作法，詳見後文〈原始碼層面的 ARM 可行性〉一節。

## 什麼是 NonRAID

NonRAID 是由 GitHub 使用者 `qvr` 維護的開源專案，授權條款為 GPL-2.0，截至撰寫時約有 370 顆星、25 個 fork[^repo]。它的定位是重現商業 UnRAID 系統中「非 RAID 式」儲存陣列的核心行為：以 `md_unraid` 核心驅動程式為基礎，將多顆區塊裝置 (block device) 組成一個具同位元 (parity) 保護的陣列[^repo]。

其特點包括[^repo]：

- 支援 1 或 2 顆同位元碟 (parity disk)，可容忍對應數量的硬碟故障。
- 資料碟容量可以不一致（混合容量），同位元碟只需不小於最大的資料碟即可。
- 每顆資料碟可各自使用不同的檔案系統（如 XFS、BTRFS、ZFS 等）。
- 提供命令列工具 `nmdctl` 進行陣列管理（建立、啟動、停止、新增或更換磁碟、同位元檢查等）。
- 可搭配 `mergerfs` 將所有磁碟整合為單一掛載點。

由於它是核心層級的驅動程式（以 DKMS 方式編譯並載入核心），它的架構支援能力取決於驅動程式原始碼本身，而非使用者空間的安裝方式。

## 直接證據：維護者說法

在 GitHub Discussions 第 113 號討論（標題為 "nonraid on OpenWrt (+ Cosmos Cloud)"，2026-04-20）中，有使用者詢問能否在 OpenWrt（常見於 ARM 架構的路由器）上執行 NonRAID。維護者 qvr 回覆[^d113]：

> "One limitation is that the kernel driver only supports x86 architecture, so it won't work on ARM router boxes for example."
>
> （其中一項限制是核心驅動只支援 x86 架構，因此舉例來說它無法在 ARM 路由器盒上運作。）

提問者隨後回應：「That is unfortunate. +1 for arm support ;)」（這真遺憾，加一票支持 ARM 支援）[^d113]。此對話是官方層級最直接、明確的架構限制聲明。

## 發行套件與架構

NonRAID 官方提供三種安裝途徑：Ubuntu/Debian 的 PPA、GitHub Releases 的預編譯 `.deb` 套件，以及從原始碼手動編譯（DKMS）[^repo]。

| 套件 | 內容 | 官方發佈架構 |
|---|---|---|
| `nonraid-dkms` | 核心模組（需本機編譯） | **僅 amd64** |
| `nonraid-tools` | 管理工具（`nmdctl` 等） | all（與架構無關的腳本） |

- 核心模組的預編譯 `.deb` 資產檔名固定為 `nonraid-dkms_<版本>-1_amd64.deb`（例如 `nonraid-dkms_1.4.1-1_amd64.deb`），其中的 `amd64` 即 x86_64，並未提供 `arm64` 或 `armhf` 變體[^releases]。值得注意的是，其封裝設定檔 `debian/control` 宣告的是 `Architecture: any`，理論上允許針對任何架構編譯，但實際發佈的成品一律只有 `amd64`[^src-deb]。
- 管理工具 `nonraid-tools` 屬於 `_all.deb`（例如 `nonraid-tools_1.23.0-1_all.deb`），因其為純 bash 腳本，不含任何編譯後的程式碼，與架構無關[^src-deb]。
- Arch Linux 使用者可透過 AUR 套件 `nonraid-git` 安裝，但該套件同樣以 x86_64 為目標[^aur]。

換言之，即使使用者空間的工具能在 ARM 上執行，真正提供同位元功能的**核心模組**仍缺少官方 ARM 建置成品。

## 為何官方定位為 x86 限定

NonRAID 的核心驅動是衍生自上游 UnRAID 的 `md_unraid` 驅動程式，其設計從一開始就綁定 x86 架構[^d113]。專案的持續整合 (CI) 流程僅在 `ubuntu-latest`（x86_64 的 GitHub Actions 執行器）上執行，並未設定任何 ARM 的交叉編譯 (cross-compilation) 作業[^ci]；官方支援矩陣列出的測試發行版（Ubuntu 24.04/26.04 LTS、Debian 12/13、Arch Linux、Proxmox VE 9）也全數為 x86_64 硬體[^repo]。

## 原始碼層面的 ARM 可行性

儘管官方定位為 x86 限定，進一步檢視原始碼可發現其可攜性其實不一，需分兩個部分討論。

**核心驅動本體（`md_nonraid/`）：** 該目錄下的 `md_unraid.c`、`md_unraid.h`、`unraid.c` 等檔案，並未包含任何架構相依的 C 前置處理器守衛（例如 `CONFIG_X86`、`__x86_64__`、`__aarch64__`），也沒有內嵌組合語言或 SIMD intrinsic，僅引用通用核心標頭檔（如 `<linux/raid/xor.h>`）。其唯一的架構相依依賴，是 `compat-xor.h` 中對 `xor_blocks()`／`xor_gen()` 的包裝，而這兩個都是所有架構皆提供的標準核心 API。就程式碼本身而言，此部分並無阻礙 ARM 編譯的因素[^src-md]。

**同位元運算模組（`raid6/`）：** 此目錄的 `Makefile` 以條件編譯區分架構，x86 專屬的最佳化檔案（`sse1.o`、`sse2.o`、`avx2.o`、`avx512.o`、`mmx.o` 等）皆被 `CONFIG_X86` 守衛包住，在 ARM 上不會被編譯；相對地，ARM 的 NEON 加速路徑（`neon.o`、`recov_neon.o` 等）則受 `CONFIG_KERNEL_MODE_NEON` 控制，由於 ARM64 核心預設啟用該選項，等於在 ARM64 上會改用 NEON 路徑。此外，`int1.o`、`int2.o`、`int4.o`、`int8.o` 等以純整數數學（`u32`/`u64`）實作的檔案會無條件編譯，作為所有平台的可攜式後備 (fallback)[^src-raid6]。演算法選擇器 `algos.c` 也分別以 `#if defined(__i386__)`／`#if defined(__x86_64__)` 排除 x86 項目、以 `#ifdef CONFIG_KERNEL_MODE_NEON` 納入 ARM 項目[^src-algos]。

**相容性隱憂：** 上述 NEON 路徑中，`raid6/neon.c` 使用的是無引數的 `kernel_neon_begin()`／`kernel_neon_end()`。在較新的 Linux 核心（約 v7.0 起）中，arm64 的 `kernel_neon_begin()` 簽名改為帶引數 `void kernel_neon_begin(struct user_fpsimd_state *)`，屆時將導致編譯失敗。不過，NonRAID 的 `neon.c` 是逐字複製自上游 Linux 原始碼，故這屬於通用的核心相容性問題，並非 NonRAID 專案獨有[^src-neon]。

```mermaid
flowchart TD
    A[NonRAID 原始碼] --> B[md_nonraid 核心驅動本體]
    A --> C[raid6 同位元運算模組]
    B --> D[無架構守衛<br/>純 C 可攜]
    C --> E[CONFIG_X86 守衛]
    C --> F[CONFIG_KERNEL_MODE_NEON 守衛]
    C --> G[int* 純整數後備<br/>無條件編譯]
    E --> H[x86 SSE/AVX 路徑<br/>ARM 不編譯]
    F --> I[ARM NEON 路徑<br/>可能遇核心 API 相容性問題]
    G --> J[所有架構通用]
    D --> K[官方立場仍為 x86 限定]
    H --> K
    I --> K
    J --> K
```

綜合而言，NonRAID 的原始碼**並非在結構上被寫死為 x86**；理論上在 ARM64 上自行以 DKMS 編譯存在可行性，且部分路徑已為 ARM 的 NEON 做準備。然而，官方從未測試、發佈或背書任何 ARM 成品，NEON 路徑亦可能在特定核心版本上編譯失敗，因此這僅屬「未經驗證的自負風險作法」，而非受支援的選項。

## 對 Raspberry Pi 使用者的意涵

- Raspberry Pi 3/4/5 與多數 Pi 機型採用 ARM（armv7 或 arm64/aarch64）架構，與 NonRAID 官方所支援的 x86 架構不符，**無法直接以官方套件安裝或載入**。
- 由於官方並未提供 ARM 的預編譯核心模組，也無任何官方測試與支援紀錄，即使嘗試從原始碼自行編譯（原始碼本身以可攜式 C 為主，可行性並非為零），仍屬未經驗證且可能遭遇核心 API 相容性問題的自負風險作法，不建議在正式環境依賴。
- 若目標是在 ARM 裝置上建構具備備援 (redundancy) 的儲存方案，應考慮其他原生支援 ARM 的替代工具，例如 `mergerfs` 搭配 `SnapRAID` 等組合，而非 NonRAID。

## 結論

| 問題 | 結論 |
|---|---|
| NonRAID 是否支援 ARM？ | **官方不支援**，核心驅動定位為 x86（x86_64 / amd64）[^d113] |
| 是否支援 Raspberry Pi？ | **官方不支援**，Pi 屬 ARM 架構，不在支援範圍內 |
| 是否提供 ARM 預編譯套件？ | **否**，官方只有 `amd64` 的 `nonraid-dkms` `.deb`[^releases] |
| 是否有 ARM 支援的規劃？ | 官方未提出；維護者僅承認此為限制[^d113] |
| 原始碼在技術上能否編譯到 ARM？ | 大致可攜；x86 路徑受 `CONFIG_X86` 守衛、ARM 有 NEON 路徑，但未經官方驗證[^src-raid6] |
| 使用者空間工具能否在 ARM 執行？ | 工具本身與架構無關，但無核心模組即無法運作 |

## 參考資料

[^repo]: qvr. (n.d.). *nonraid* [Computer software]. GitHub. Retrieved 2026-11-12, from https://github.com/qvr/nonraid

[^d113]: qvr. (2026, April 20). nonraid on OpenWrt (+ Cosmos Cloud) [Discussion comment]. GitHub Discussions. Retrieved 2026-11-12, from https://github.com/qvr/nonraid/discussions/113

[^releases]: qvr. (n.d.). *Releases · qvr/nonraid* [Software releases]. GitHub. Retrieved 2026-11-12, from https://github.com/qvr/nonraid/releases

[^aur]: Arch Linux User Repository. (n.d.). *nonraid-git*. Retrieved 2026-11-12, from https://aur.archlinux.org/packages/nonraid-git

[^src-deb]: qvr. (n.d.). *debian/control* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/qvr/nonraid/main/debian/control

[^src-md]: qvr. (n.d.). *md_nonraid/compat-xor.h* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/qvr/nonraid/main/md_nonraid/compat-xor.h

[^src-raid6]: qvr. (n.d.). *raid6/Makefile* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/qvr/nonraid/main/raid6/Makefile

[^src-algos]: qvr. (n.d.). *raid6/algos.c* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/qvr/nonraid/main/raid6/algos.c

[^src-neon]: qvr. (n.d.). *raid6/neon.c* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/qvr/nonraid/main/raid6/neon.c

[^ci]: qvr. (n.d.). *.github/workflows/dkms-debian.yml* [Source code]. GitHub. Retrieved 2026-11-12, from https://raw.githubusercontent.com/qvr/nonraid/main/.github/workflows/dkms-debian.yml
