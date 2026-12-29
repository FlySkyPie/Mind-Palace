# U-Boot 在 Linux 生態系中的角色：Das U-Boot 入門報告

## 摘要

**U-Boot** 全名為 **Das U-Boot**（副標題「the Universal Boot Loader」，通用開機載入器），是一套以 GPL-2.0-or-later 授權的開源**開機載入器（bootloader）**，主要用於嵌入式系統[^ub-wiki]。它的核心任務是：在上電後完成低階硬體初始化（記憶體控制器、SDRAM、時鐘、I/O），再從各種儲存媒體或網路把 Linux 核心、裝置樹（DTB）與可選的 initramfs 載入記憶體，最後跳轉執行核心[^ub-wiki]。在嵌入式 Linux 領域，U-Boot 是事實上的標準開機載入器，廣泛出現在 ARM、AArch64、RISC-V、MIPS、PowerPC、x86 等平台[^ub-wiki]。

需要先釐清一個常見誤解：**U-Boot 本身不是 Linux 的一部分**，而是 Linux 核心啟動**之前**執行的一段獨立韌體／載入程式；它與 Linux 核心是兩個彼此獨立、透過約定（裝置樹位址、bootargs、啟動慣例）交接的軟體專案[^ub-docs-arch]。

## 名稱與歷史

- 名稱「Das U-Boot」是對 1981 年德國潛艇電影《Das Boot》（U 艇）的雙語雙關語[^ub-wiki]。
- 專案起源於 8xx PowerPC 平台的 `8xxROM`，由 Magnus Damm 撰寫；1999 年 10 月 Wolfgang Denk 將專案搬遷並改名為 `PPCBoot`（因 SourceForge 不允許專案名以數字開頭），0.4.1 版於 2000-07-19 公開發布[^ub-wiki]。
- 2002-10-31 發布 PPCBoot-2.0.0 後改名為 U-Boot-0.1.0，隨後逐步擴展到 x86、MIPS32/64、Nios II、ColdFire、MicroBlaze 等架構[^ub-wiki]。
- 專案由 DENX Software Engineering 維護，Wolfgang Denk 為長期專案負責人[^ub-deny]。
- GitHub 鏡像 `u-boot/u-boot` 約有 5.4k stars[^ub-gh]；官方程式碼倉庫位於 source.denx.de[^ub-repo]。

> 關於版本：維基百科條目（動態頁面）列出的最新穩定版為 v2026.04（2026-04-06 發布）[^ub-wiki]。此類資訊會持續變動，實際版本請以官方 release 公告為準。

## 在嵌入式 Linux 開機流程中的位置

典型嵌入式 Linux 開機鏈如下：

```mermaid
flowchart LR
  ROM[SoC Boot ROM] --> TPL[TPL 選擇性] --> SPL[SPL 次要程式載入器]
  SPL --> UBOOT[U-Boot proper 完整開機載入器]
  UBOOT --> KERNEL[Linux Kernel + DTB + initramfs]
```

- **Boot ROM**：SoC 內建唯讀程式，從固定的開機媒體（SD、eMMC、SPI NOR/NAND 等）載入第一段程式[^ub-spl]。
- **SPL（Secondary Program Loader）**：負責初始化 DRAM 控制器，並把 U-Boot proper（有時還包含 ARM Trusted Firmware BL31、RISC-V OpenSBI 等）載入記憶體；可從 MMC、NVMe、SATA、USB、NAND/NOR、SPI、UART（Y-Modem）、網路（TFTP/BOOTP）等來源載入[^ub-spl]。
- **TPL（Tertiary Program Loader）**：空間極受限時所用的最早期階段，無 BSS、堆疊極小，只支援 raw binary 映像[^ub-init]。
- **U-Boot proper**：包含命令列 shell，是唯一具備互動介面的階段，負責載入並啟動 OS[^ub-init]。
- **Falcon Mode**：可讓 SPL 直接啟動 Linux 核心、跳過 U-Boot proper，以追求極短開機時間（SPL → OS）[^ub-falcon]。

每個階段內部的初始化流程一致：`lowlevel_init()` → `board_init_f()`（初始化 SDRAM 與序列埠）→ 清除 BSS → `board_init_r()` → `main_loop()`[^ub-init]。

## 核心概念

### 環境變數（Environment）

U-Boot 以鍵值資料庫儲存設定，預設環境編譯進二進位檔，可用 `env save` 持久化到快閃／EEPROM；若顯示 `bad CRC` 警告，代表持久儲存區尚未初始化[^ub-env]。

| 變數 | 用途 |
| --- | --- |
| `bootcmd` | 開機延遲結束後自動執行的主要開機指令腳本[^ub-env] |
| `bootdelay` | 自動開機前的等待秒數；`-1` 停用自動開機、`0` 立即開機[^ub-env] |
| `bootargs` | 傳給 Linux 核心的命令列參數，如 `console=ttyS0,115200 root=/dev/mmcblk0p2`[^ub-env] |
| `fdtfile`、`kernel_addr_r`、`fdt_addr_r`、`ramdisk_addr_r` | 裝置樹檔名與各映像在 RAM 中的載入位址[^ub-env] |
| `boot_targets`、`bootmeths` | 標準開機框架（Standard Boot）的裝置與方法搜尋順序[^ub-bootstd] |

### FIT 映像（Flattened Image Tree）

FIT 是 U-Boot 的標準映像打包格式：以 `.its`（文字描述）經 `mkimage`/`dtc` 編譯為 `.itb`（二進位），可在單一檔案中打包多個核心、多個 DTB、initrd、FPGA bitstream、OP-TEE 等，並以 configuration 節點選定組合；同時支援 hash 節點（完整性）與簽章節點（RSA/ECDSA，用於驗證式開機）[^ub-fit]。

### 裝置樹控制（OF_CONTROL）

U-Boot 可像 Linux 核心一樣以 Flattened Device Tree 在執行期決定硬體配置，使單一 U-Boot 二進位支援多個板卡變體；常見模式包含 `OF_SEPARATE`（正式產品預設）、`OF_EMBED`（除錯用）、`OF_BOARD`（由板卡程式執行期提供）與 `OF_UPSTREAM`（沿用核心 upstream dts）[^ub-of]。

### Standard Boot（標準開機框架）

較新的 U-Boot 以 C 實作的 Standard Boot（`CONFIG_BOOTSTD`）取代舊式 distro-boot 腳本，抽象出三個概念[^ub-bootstd]：

- **bootdev**：可存取的開機裝置（MMC、NVMe、USB、網路），有優先順序。
- **bootmeth**：掃描該裝置的方法（extlinux、EFI、Android、ChromiumOS、BLS、PXE、VBE 等）。
- **bootflow**：在裝置上透過方法找到的具體開機流程描述（例如 `extlinux/extlinux.conf`）。

對應指令有 `bootflow scan`、`bootdev list`、`bootmeth list` 等[^ub-bootstd]。

## 主要特性

- 支援架構包含 ARM、AArch64、MIPS、PowerPC、RISC-V、x86/x86_64、M68000、MicroBlaze、Nios II、SuperH、Blackfin、LoongArch、ARC、Xtensa[^ub-wiki][^ub-docs-arch]。
- 儲存與檔案系統：SD/eMMC、SATA、NVMe、SPI NOR/NAND、raw NAND、USB mass storage，以及 ext2/3/4、FAT、btrfs、Squashfs、UBIFS、JFFS2、F2FS、ZFS 等[^ub-wiki]。
- 網路開機：TFTP、NFS、DHCP、BOOTP、PXE[^ub-wiki]。
- **UEFI 相容**：依 EBBR（Embedded Base Boot Requirements）規格實作 UEFI 子集，可載入 GRUB 或 EFI stub 核心[^ub-wiki]。
- **驗證式開機／安全開機**：FIT 簽章驗證、A/B 更新（VPL）[^ub-fit]。
- **Falcon Mode**：SPL 直接開機[^ub-falcon]。

## 與其他開機方案比較

| 面向 | U-Boot | UEFI | Legacy BIOS | GRUB |
| --- | --- | --- | --- | --- |
| 性質 | 具體開源開機載入器 | 韌體介面**規格**（實作如 EDK II） | 舊式 x86 韌體介面 | 具體開源開機載入器 |
| 主要市場 | 嵌入式 SoC、路由器、IoT | PC、伺服器、ARM64 | 舊 x86 PC | 桌面／伺服器 Linux |
| 架構 | ARM、RISC-V、MIPS、PPC、x86 等 | 主要是 x86 與 ARM64 | 僅 x86 | x86、ARM（UEFI/U-Boot）、PPC、MIPS、RISC-V |
| 介面 | 序列埠 CLI、環境變數 | 標準化開機管理員／UEFI Shell | 文字模式 POST | 圖形化選單、`grub.cfg` |
| 裝置樹 | 原生支援 FDT/FIT | 以 ACPI 為主 | 僅 ACPI | 視平台 |
| 授權 | GPL-2.0-or-later | 實作有開源亦有專有 | 專有 | GPL-3.0-or-later |

U-Boot 的價值在於對板卡層的直接控制（記憶體映射暫存器、自訂初始化序列）與可深度客製化；UEFI 則以標準化與跨平台互通取勝[^ub-wiki]。值得注意的是，U-Boot 可實作 UEFI 子集並串接載入 GRUB，因此亦存在 `U-Boot → GRUB → Linux` 的開機鏈[^ub-wiki]。

## 實務採用範例

U-Boot 被用於 Amazon Kindle、Kobo 電子閱讀器、ARM Chromebook、OpenWrt 路由器、SpaceX Falcon 與 Dragon、Asahi Linux（Apple Silicon Mac）等眾多系統[^ub-wiki]。

## 參考文獻

[^ub-wiki]: Das U-Boot. (n.d.). In *Wikipedia*. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/Das_U-Boot

[^ub-docs-arch]: U-Boot Project. (2024). *Architecture-specific documentation*. https://docs.u-boot-project.org/en/v2024.07/arch/index.html

[^ub-spl]: U-Boot Project. (n.d.). *Booting from TPL/SPL*. Retrieved 2026-12-25, from https://docs.u-boot-project.org/en/latest/usage/spl_boot.html

[^ub-init]: U-Boot Project. (n.d.). *Board initialisation flow*. Retrieved 2026-12-25, from https://docs.u-boot-project.org/en/latest/develop/init.html

[^ub-env]: U-Boot Project. (n.d.). *Environment variables*. Retrieved 2026-12-25, from https://docs.u-boot-project.org/en/latest/usage/environment.html

[^ub-fit]: U-Boot Project. (n.d.). *Flat Image Tree (FIT)*. Retrieved 2026-12-25, from https://docs.u-boot-project.org/en/latest/usage/fit/index.html

[^ub-of]: U-Boot Project. (n.d.). *Devicetree control in U-Boot*. Retrieved 2026-12-25, from https://docs.u-boot-project.org/en/latest/develop/devicetree/control.html

[^ub-bootstd]: U-Boot Project. (n.d.). *Standard Boot overview*. Retrieved 2026-12-25, from https://docs.u-boot-project.org/en/latest/develop/bootstd/overview.html

[^ub-falcon]: U-Boot Project. (n.d.). *Falcon Mode*. Retrieved 2026-12-25, from https://docs.u-boot-project.org/en/latest/develop/falcon.html

[^ub-deny]: DENX Software Engineering. (n.d.). *Das U-Boot — the Universal Boot Loader*. Retrieved 2026-12-25, from https://www.denx.de/project/u-boot/

[^ub-gh]: U-Boot Project. (n.d.). *u-boot/u-boot* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/u-boot/u-boot

[^ub-repo]: U-Boot Project. (n.d.). *u-boot/u-boot* [Computer software]. source.denx.de. Retrieved 2026-12-25, from https://source.denx.de/u-boot/u-boot
