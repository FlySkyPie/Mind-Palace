# 如何打造自訂 Linux 發行版 ISO

## 摘要

「製作自訂 Linux 發行版 ISO」並非單一技術，而是一條依需求分歧的光譜：一端是從原始碼逐步編譯、完全掌控每一顆套件的 Linux From Scratch（LFS）；另一端是直接重製（remaster）既有發行版光碟、只做小幅修改。介於兩者之間，各主要發行版都有自己的官方建構工具（Debian 的 live-build、Arch 的 archiso、Fedora 的 Lorax 等），而嵌入式領域則由 Yocto Project 與 Buildroot 主導。本報告說明各類方法的原理、工作流程指令、適用情境與官方文件來源，並附上專案在 GitHub 上的星數作為活躍度參考。

---

## 1. 先決策：你要哪一種「自訂」

在建構之前，關鍵問題是「你的自訂程度有多深」以及「目標平台是桌上型／伺服器／虛擬機，還是嵌入式裝置」。下圖協助判斷：

```mermaid
flowchart TD
    A[想製作自訂 Linux ISO] --> B{自訂深度?}
    B -->|完全掌控、從原始碼編譯| C[Linux From Scratch LFS]
    B -->|以既有發行版為底、官方工具| D{基底發行版?}
    B -->|只想小改既有 ISO| E[重製 Remastering]
    B -->|嵌入式裝置固件| F[Yocto 或 Buildroot]
    D -->|Debian/Ubuntu| G[live-build]
    D -->|Arch Linux| H[archiso]
    D -->|Fedora| I[Lorax / livecd-creator]
    D -->|Alpine| J[aports mkimage.sh]
    D -->|跨發行版/VM| K[mkosi]
    E --> L[unsquashfs + chroot + xorriso]
```

---

## 2. 從原始碼建構：Linux From Scratch（LFS）

### 2.1 專案定位

Linux From Scratch（LFS）是「完全從原始碼建構自訂 Linux 系統」的權威專案，提供逐步說明的書籍。它只提供**基礎系統**（核心、工具鏈、shell、core utilities、開機載入程式）；若要網路、圖形介面、音效、列印或伺服器軟體，需進一步採用 Beyond Linux From Scratch（BLFS）[^lfs-home]。報告撰寫時的最穩定版本為 LFS 12.4（2025-09-01 發布）[^lfs-book]。

### 2.2 三階段建構流程

LFS 的建構採**交叉編譯**技術，以避免宿主系統（host）汙染，分為三個階段[^lfs-stages]：

| 階段 | 章節 | 內容 |
|------|------|------|
| Stage 1 | 第 1–4 章 | 準備宿主系統、分割磁碟、下載套件、建立建構使用者 |
| Stage 2 | 第 5–7 章 | 建構交叉工具鏈與臨時工具（以 `lfs` 使用者執行，之後 chroot） |
| Stage 3 | 第 8–11 章 | 建構最終 LFS 系統、設定、編譯核心、安裝開機載入程式、重開機 |

### 2.3 工具鏈的三次編譯

工具鏈是整個流程最關鍵的部分。LFS 刻意讓編譯器**三次自我重建**，以脫離宿主編譯器[^lfs-toolchain]：

| 階段 | Build | Host | Target | 發生的事 |
|------|-------|------|--------|----------|
| 1 | pc | pc | lfs | 用宿主原生 GCC 建構交叉編譯器 cc1 |
| 2 | pc | lfs | lfs | 用 cc1 建構原生編譯器 cc-lfs |
| 3 | lfs | lfs | lfs | 在 chroot 內用 cc-lfs 重建 cc-lfs（自我宿主 self-hosting） |

第 5 章的交叉工具鏈依嚴格順序建立：Binutils Pass 1 → GCC Pass 1（降級版）→ Linux API headers → Glibc → Libstdc++[^lfs-book]。第 6 章在宿主上交叉編譯臨時工具，第 7 章進入 chroot 完成剩餘臨時工具並清理，第 8 章在 chroot 內重建全部 80 多個套件[^lfs-book]。

### 2.4 產生可開機 ISO

LFS 本身不自動產生 ISO，需在 BLFS 階段處理。BLFS 提供「Creating a Custom Boot Device」章節，涵蓋救援軟碟、可開機 CD-ROM 與 USB 隨身碟的製作[^blfs-bootdisk]。最簡方式利用 GRUB 內建的 `grub-mkrescue`[^lfs-grub]：

```bash
grub-mkrescue --output=grub-img.iso
```

若要完整控制 ISO 檔案系統，則需 BLFS 的 libisoburn 套件（提供 `xorriso`）[^blfs-libisoburn]：

```bash
xorriso -as mkisofs -iso-level 3 -full-iso9660-filenames \
  -volid "CUSTOM_LFS" \
  -output /path/to/custom-lfs.iso \
  -J -joliet-long \
  /path/to/lfs-root-directory
```

### 2.5 自動化：jhalfs（ALFS）

手動照書操作耗時且易錯。ALFS（Automated LFS）的實作 **jhalfs** 是 Bash/Python 腳本，從書籍 XML 來源擷取建構指令並產生 Makefile，可於錯誤時恢復，也能自動化約 99% 的 BLFS 套件建構[^alfs]。GitHub 唯讀鏡像為 `github.com/lfs-book/jhalfs`（⭐ 4）[^gh-jhalfs]。

### 2.6 LFS 相關專案星數

| 專案 | GitHub 星數 | 說明 |
|------|-------------|------|
| `lfs-book/lfs` | ⭐ 48 | LFS 書籍原始碼唯讀鏡像[^gh-lfs] |
| `lfs-book/blfs` | ⭐ 13 | BLFS 書籍原始碼唯讀鏡像[^gh-blfs] |
| `lfs-book/lfs-live` | ⭐ 5 | 已停止維護的 LiveCD 參考實作[^gh-lfslive] |
| `lfs-book/jhalfs` | ⭐ 4 | 自動化建構[^gh-jhalfs] |

> 注意：LFS 官方 LiveCD 專案已不再維護，但其原始碼仍是「如何從 LFS 系統產生安裝光碟」的參考實作[^lfs-livecd]。

---

## 3. 發行版官方建構工具

### 3.1 Debian / Ubuntu：live-build

**live-build** 是 Debian Live 專案的工具套件之一（另含 live-boot、live-config）。它以 `config/` 目錄為核心，類似 debhelper 之於 `debian/`，用於自動化並客製化 Live 映像的每一面向[^deblive-manual]。

基本工作流程[^deblive-tools]：

```bash
mkdir live-default && cd live-default
lb config                        # 產生預設 config/ 目錄結構
sudo lb build                    # 產出 live-image-amd64.hybrid.iso
sudo lb clean                    # 清除 chroot/binary/source 階段
```

常見變體：

```bash
lb config -b iso-hybrid          # ISO 混合（可燒錄亦可寫入 USB）
lb config -b hdd                 # 硬碟/USB 映像
lb config --distribution stable --archive-areas "main contrib non-free"
lb config --bootloaders grub-efi # 指定開機載入程式
```

**目錄結構**（部分）[^deblive-manual]：

```
mylive/
├── auto/                    # 包裝腳本 config / clean / build
├── config/
│   ├── archives/            # 額外 APT 來源
│   ├── hooks/               # 建構時掛勾（*.hook.chroot / *.hook.binary）
│   ├── includes.chroot/     # 複製進 Live 系統檔案系統（對應 /）
│   ├── includes.binary/     # 複製到 ISO 根目錄
│   ├── package-lists/       # 套件清單（*.list.chroot 等）
│   └── preseed/             # Debconf 預設值
├── binary/                  # 建構輸出
├── chroot/                  # 建構期間的 chroot 檔案系統
└── live-image-amd64.hybrid.iso
```

完整設定選項見 `man lb_config`[^lbconfig-man]。官方完整文件為 Debian Live Manual，共 12 章，涵蓋套件安裝客製化（第 8 章）、內容客製化（第 9 章）、執行期行為（第 10 章）、二進位映像客製化（第 11 章）與 Debian Installer 客製化（第 12 章）[^deblive-manual]。專案位於 `github.com/debian-live/live-build`[^gh-livebuild]。

### 3.2 Arch Linux：archiso

**archiso** 是高度可客製化的 Arch Linux Live CD/USB ISO、netboot 產物與 bootstrap tarball 建構工具，以 Bash 撰寫，核心指令為 `mkarchiso`。官方每月安裝 ISO 即以 archiso 的 **releng** profile 建構[^archwiki]。

基本指令[^archwiki]：

```bash
# 建構未修改的官方 releng profile
mkarchiso -w /tmp/archiso-tmp -o /path/to/out_dir /usr/share/archiso/configs/releng

# 客製化：先複製 profile 再修改
cp -r /usr/share/archiso/configs/releng archlive
mkarchiso -v -r -w /tmp/archiso-tmp -o /path/to/out_dir ./archlive
```

常用旗標：`-w` 指定工作目錄（建議置於 tmpfs 以加速）、`-r` 成功後刪除工作目錄、`-o` 指定輸出目錄。建構後可用 `run_archiso -i <iso>` 在 QEMU 中測試[^archwiki]。

**profile 目錄結構**[^archiso-profile]：

```
profile/
├── profiledef.sh          # profile 定義（權限、擁有者、開機模式）
├── packages.x86_64        # 要安裝的套件清單
├── pacman.conf            # 建構時使用的 pacman 設定
├── airootfs/              # 原樣複製到 Live 系統 / 的檔案
├── efiboot/               # systemd-boot 設定（UEFI）
├── grub/                  # GRUB 設定（UEFI）
└── syslinux/              # Syslinux 設定（BIOS）
```

archiso 內建兩個 profile：**releng**（官方每月 ISO 用，功能完整）與 **baseline**（最小可開機設定）[^archwiki]。GitHub 鏡像 `github.com/archlinux/archiso` 約有 ⭐ 318，正式倉庫在 GitLab[^gh-archiso]。

### 3.3 Fedora：Lorax 與 livecd-tools

Fedora 有兩套工具，新舊並存。

**Lorax**（`github.com/weldr/lorax`，⭐ 337，GPLv2）是 Fedora 現行維護的映像建構工具箱，主要元件[^gh-lorax][^lorax-docs]：

| 工具 | 用途 |
|------|------|
| `lorax` | 產生 Anaconda 的 `boot.iso`（安裝用） |
| `livemedia-creator` | 以 Anaconda + kickstart + qemu 產生 Live ISO、磁碟映像、tar 等 |
| `mkksiso` | 將 kickstart 注入既有開機 ISO |
| `image-minimizer` | 縮減磁碟映像以移除未使用空間 |

`livemedia-creator` 工作流程概要[^lorax-lmc]：

```bash
sudo dnf install mock
sudo usermod -aG mock $USER
mock -r fedora-41-x86_64 --install lorax anaconda git pykickstart
git clone https://pagure.io/fedora-kickstarts -b f41
ksflatten -c my-custom.ks -o ks.cfg
sudo livemedia-creator --ks=ks.cfg --no-virt \
  --resultdir=/var/lmc --make-iso --volid="MyFedora-Remix" \
  --iso-only --iso-name=MyFedoraRemix.iso --releasever=41
```

其運作分兩階段：Anaconda 依 kickstart 將套件安裝進磁碟映像，接著以 Lorax 模板把該映像轉為含 SquashFS、核心、initrd 與開機載入程式的可開機 ISO[^lorax-lmc]。

**livecd-tools**（`github.com/livecd-tools/livecd-tools`，⭐ 257，GPLv2）是較早的工具集，直接以 DNF 安裝，較 lorax 簡單但開發較不活躍[^gh-livecdtools]。核心指令為 `livecd-creator`：

```bash
sudo dnf install livecd-tools
sudo livecd-creator \
  --config=/usr/share/spin-kickstarts/fedora-live-workstation.ks \
  --fslabel=Fedora-Custom-Live \
  --cache=/var/cache/live
```

其內部流程為：建立 ext4 映像 → loop 掛載 → 綁定 `/dev`、`/proc`、`/sys` → 依 kickstart 以 DNF 安裝 → 執行 post-install 腳本 → 重標 SELinux → 建立 Live 專用 initramfs → 產生 SquashFS → 設定開機載入程式並輸出 ISO[^lorax-lmc]。

兩者比較[^lorax-lmc]：

| 面向 | livecd-creator | livemedia-creator（lorax） |
|------|----------------|----------------------------|
| 狀態 | 較舊、開發較少 | 現行維護、活躍 |
| 套件管理 | 直接使用 DNF | 透過 Anaconda |
| 需要虛擬化 | 不需要 qemu | 支援 qemu 或 `--no-virt` |
| 輸出型態 | 僅 Live ISO | ISO、磁碟、tar、fsimage、AMI、OCI、Vagrant |
| GitHub 星數 | 257[^gh-livecdtools] | 337[^gh-lorax] |

### 3.4 Alpine Linux：aports 的 mkimage.sh

Alpine 的 ISO 由 **aports** 樹 `scripts/` 目錄下的 `mkimage.sh` 腳本產生，負責產出下載頁面上的 standard、extended、virtual、netboot 等標準 ISO[^gh-alpine-iso]。舊有的 `alpine-iso` 專案（`github.com/alpinelinux/alpine-iso`，⭐ 17）自 2020 年起已終止（EoL）[^gh-alpine-iso]。另有姊妹工具：

- **alpine-make-vm-image**（`github.com/alpinelinux/alpine-make-vm-image`，⭐ 386）：約 400 行的 shell 腳本，用於建構虛擬機用的客製化 Alpine 磁碟映像（x86_64、aarch64），支援 BIOS（Syslinux）與 UEFI 開機。依賴 `qemu-img`、`qemu-nbd`、`rsync`、`sfdisk` 等。範例[^gh-alpine-vm]：

  ```bash
  ./alpine-make-vm-image --packages "openssh nginx" --image-format qcow2 alpine.qcow2
  ```

- **alpine-make-rootfs**：產生客製化 rootfs。
- **alpine-chroot-install**：建立 chroot 環境。

### 3.5 跨發行版：mkosi

**mkosi**（`github.com/systemd/mkosi`，⭐ 2,100）由 systemd 專案維護，是 `dnf --installroot`、`apt`、`pacman`、`zypper` 的包裝器，用以產生客製化磁碟映像，支援 GPT 分割、systemd-repart、dm-verity、EFI 開機、UKI 等。可用於 Fedora、Debian/Ubuntu、Arch、openSUSE 等。與 Yocto/Buildroot（交叉編譯、面向嵌入式）不同，mkosi 聚焦於**桌上型／伺服器／虛擬機映像**，直接使用原生套件管理員[^mkosi]。範例：

```bash
mkosi --distribution=fedora --format=gpt_btrfs
mkosi --distribution=debian --format=qcow2
```

官網為 `mkosi.systemd.io`[^mkosi]。

---

## 4. 重製既有 ISO（Remastering）

若只想在現有發行版上小幅增刪套件，重製比從頭建構快得多。以 SquashFS 為基礎的 Live ISO 通用流程如下[^remaster]：

```mermaid
flowchart LR
    A[解開 ISO] --> B[解開 SquashFS]
    B --> C[chroot 客製化]
    C --> D[重新打包 SquashFS]
    D --> E[重建 ISO]
```

### 4.1 解開 ISO 與 SquashFS

```bash
7z x original.iso -o./iso-tree                 # 或用 mount -o loop 後 rsync
sudo unsquashfs -d rootfs isomount/casper/filesystem.squashfs
```

不同發行版的 squashfs 路徑各異：Ubuntu/Debian 為 `/casper/filesystem.squashfs`，Fedora 為 `/LiveOS/squashfs.img`（內含 ext4 映像），SystemRescue 為 `airootfs.sfs`[^remaster]。

### 4.2 chroot 客製化

```bash
sudo mount --rbind /dev rootfs/dev && sudo mount --make-rslave rootfs/dev
sudo mount -t proc proc rootfs/proc
sudo mount --rbind /sys rootfs/sys && sudo mount --make-rslave rootfs/sys
sudo cp -L /etc/resolv.conf rootfs/etc/resolv.conf   # chroot 內上網用
sudo chroot rootfs /bin/bash
# 在 chroot 內安裝/移除套件、修改設定
rm -rf /tmp/* /var/tmp/* && rm -f /root/.bash_history && : > /etc/machine-id
exit
sudo umount -R rootfs/run rootfs/sys rootfs/proc rootfs/dev
```

### 4.3 重新打包與重建 ISO

先以 `unsquashfs -s` 記錄原始壓縮設定，再以相同設定重打包[^remaster]：

```bash
sudo mksquashfs rootfs filesystem.squashfs.new -noappend -comp zstd -b 1M
```

重建 ISO 最簡方式是利用 xorriso 的 `-boot_image any replay`，沿用原 ISO 的開機資訊[^remaster]：

```bash
xorriso -indev original.iso -outdev custom.iso \
  -map filesystem.squashfs.new /casper/filesystem.squashfs \
  -boot_image any replay
```

若需結構性變更（增刪開機檔案），先以 `xorriso -indev original.iso -report_el_torito cmd` 擷取開機參數，再用 `xorriso -as mkisofs` 完整重建，或使用較舊的 `mkisofs` + `isohybrid` 組合[^remaster]。Ubuntu 官方社群亦提供 LiveCDCustomization 指南[^ubuntu-livecd]。

---

## 5. 嵌入式領域：Yocto Project 與 Buildroot

嵌入式裝置通常不以「ISO」為交付形式，而是產生固件映像。兩大工具常被比較。

| 面向 | Yocto Project | Buildroot |
|------|---------------|-----------|
| 產出物 | 完整自訂 Linux 發行版，可選套件管理（RPM/DEB/IPK） | 單一整體映像（無目標端套件管理） |
| 組態方式 | Layers、recipes（`.bb`）、`.bbappend`、distro/machine 設定 | `make menuconfig`（單一 `.config`） |
| 建構指令 | `bitbake core-image-minimal` | `make` |
| 初始化 | `source oe-init-build-env` | `make <board>_defconfig` |
| 核心設定 | `bitbake -c menuconfig virtual/kernel` | `make linux-menuconfig` |
| 輸出位置 | `tmp/deploy/images/<machine>/` | `output/images/` |
| OTA 更新 | 套件級更新 | 需整體重新燒錄 |
| 學習曲線 | 陡峭（數週至數月） | 平緩（數小時至數天） |
| 首次建構 | 數小時（建議 50 GB 以上磁碟） | 約 15 分鐘 |
| 套件數 | 約 8,400+ | 約 2,000（精選） |
| 適用情境 | 複雜、長期維護的商用產品、多變體裝置 | 簡單／小型嵌入式、原型、單一用途裝置 |
| GitHub 星數 | poky 鏡像約 ⭐ 484 | 約 ⭐ 3,700 |

Yocto 並非發行版本身，而是建構發行版的**工具組**，由 BitBake 加上 OpenEmbedded-Core 組成，旗艦參考系統為 Poky；其社群分散於多個倉庫，GitHub 鏡像僅反映部分活躍度[^yocto-vs-buildroot][^gh-poky][^gh-buildroot]。Buildroot 以 Makefile 與 Kconfig 產生含交叉工具鏈、rootfs、核心與開機載入程式的完整嵌入式系統，被形容為「固件產生器」[^yocto-vs-buildroot]。

### 常用指令速查

Yocto[^docs-yocto]：

```bash
git clone git://git.yoctoproject.org/poky && cd poky
source oe-init-build-env
bitbake core-image-minimal            # 建構最小映像
bitbake -c populate_sdk <image-name>  # 產生 SDK
```

Buildroot[^buildroot-manual]：

```bash
git clone https://gitlab.com/buildroot.org/buildroot.git && cd buildroot
make raspberrypi3_defconfig
make menuconfig
make
```

---

## 6. 方法總覽比較

| 方法 | 建構引擎 | 目標平台 | 關鍵指令 | 相對 GitHub 星數 |
|------|----------|----------|----------|------------------|
| LFS + BLFS | 手動 / jhalfs | 通用（從原始碼） | 依書操作；`xorriso` 產 ISO | lfs ⭐ 48[^gh-lfs] |
| Debian live-build | `lb` 腳本 | Debian/Ubuntu Live | `lb config` / `lb build` | live-build[^gh-livebuild] |
| Arch archiso | Bash | Arch Live | `mkarchiso` | ⭐ 318[^gh-archiso] |
| Fedora Lorax | BitBake 無關，Anaconda | Fedora Live/安裝 | `livemedia-creator` | ⭐ 337[^gh-lorax] |
| Fedora livecd-tools | DNF + kickstart | Fedora Live | `livecd-creator` | ⭐ 257[^gh-livecdtools] |
| Alpine aports | Shell | Alpine | `mkimage.sh` | alpine-make-vm-image ⭐ 386[^gh-alpine-vm] |
| mkosi | Python（包裝 dnf/apt/pacman） | 桌面/伺服器/VM | `mkosi --distribution=...` | ⭐ 2,100[^mkosi] |
| Yocto | BitBake（Python） | 嵌入式/IoT | `bitbake core-image-minimal` | poky ⭐ 484[^gh-poky] |
| Buildroot | Make + Kconfig | 嵌入式 | `make menuconfig` → `make` | ⭐ 3,700[^gh-buildroot] |
| 重製既有 ISO | unsquashfs/xorriso | 任意 SquashFS Live | `mksquashfs` + `xorriso -boot_image replay` | — [^remaster] |

---

## 7. 選擇建議

- **只想在現有發行版上小幅增刪套件** → 重製（第 4 節），最快且風險最低[^remaster]。
- **以 Debian/Ubuntu 為底、需要完整官方支援** → live-build[^deblive-manual]。
- **以 Arch 為底、想沿用官方 ISO 體驗** → archiso 複製 releng profile 後客製[^archwiki]。
- **以 Fedora 為底** → 新專案用 lorax 的 `livemedia-creator`；需要極簡流程可用 `livecd-creator`[^lorax-lmc]。
- **跨發行版、面向 VM/伺服器、偏好現代 systemd 生態** → mkosi[^mkosi]。
- **想徹底理解並完全掌控每一顆套件** → LFS + BLFS[^lfs-home]。
- **嵌入式裝置固件** → 簡單用 Buildroot，複雜長壽命產品用 Yocto[^yocto-vs-buildroot]。

---

## 8. 來源批判與限制

- **官方文件權威性高**：LFS 書籍、Debian Live Manual、ArchWiki、Fedora/Lorax 文件、Buildroot 手冊、Yocto docs 皆為各自專案的第一手權威來源，可信度高[^lfs-home][^deblive-manual][^archwiki][^lorax-docs][^buildroot-manual][^docs-yocto]。
- **星數為快照且非權威**：GitHub 星數是活躍度的粗略指標，本報告中的數字為擷取當時的觀察值，且部分專案（Yocto、Buildroot、archiso）的正式倉庫不在 GitHub，GitHub 鏡像的星數低估其實際活躍度[^gh-poky][^gh-buildroot][^gh-archiso]。
- **專案狀態會變動**：如 `alpine-iso` 已於 2020 年終止、LFS LiveCD 已停止維護，採用前應確認最新狀態[^gh-alpine-iso][^lfs-livecd]。
- **重製指南部分來自社群或個人教學**：xorriso 重製流程出自社群教學與官方說明混合，指令細節可能隨版本變動，實作前宜以自身發行版官方文件再次核對[^remaster][^ubuntu-livecd]。
- **版本時效**：LFS 12.4 為 2025-09-01 發布，軟體版本號（核心、GCC、glibc）快速演進，讀者應以官方最新書籍為準[^lfs-book]。

---

## 參考資料

[^lfs-home]: Linux From Scratch. (n.d.). *Linux From Scratch*. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/

[^lfs-book]: Linux From Scratch. (2025, September 1). *Linux From Scratch, Version 12.4*. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/lfs/view/stable/

[^lfs-stages]: Linux From Scratch. (2025). *Building in stages*. In Linux From Scratch, Version 12.4. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/lfs/view/stable/chapter02/stages.html

[^lfs-toolchain]: Linux From Scratch. (2025). *Toolchain technical notes*. In Linux From Scratch, Version 12.4. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/lfs/view/stable/partintro/toolchaintechnotes.html

[^lfs-grub]: Linux From Scratch. (2025). *Using GRUB to set up the boot process*. In Linux From Scratch, Version 12.4. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/lfs/view/stable/chapter10/grub.html

[^blfs-bootdisk]: Beyond Linux From Scratch. (2025). *Creating a custom boot device*. In Beyond Linux From Scratch, Version 12.4. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/blfs/view/stable/postlfs/bootdisk.html

[^blfs-libisoburn]: Beyond Linux From Scratch. (2025). *libisoburn-1.5.6*. In Beyond Linux From Scratch, Version 12.4. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/blfs/view/stable/multimedia/libisoburn.html

[^lfs-livecd]: Linux From Scratch. (n.d.). *LFS LiveCD project*. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/livecd/

[^alfs]: Linux From Scratch. (n.d.). *Automated Linux From Scratch (ALFS)*. Retrieved 2026-12-11, from https://www.linuxfromscratch.org/alfs/

[^gh-lfs]: lfs-book. (n.d.). *lfs* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/lfs-book/lfs

[^gh-blfs]: lfs-book. (n.d.). *blfs* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/lfs-book/blfs

[^gh-lfslive]: lfs-book. (n.d.). *lfs-live* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/lfs-book/lfs-live

[^gh-jhalfs]: lfs-book. (n.d.). *jhalfs* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/lfs-book/jhalfs

[^deblive-manual]: Debian Live Project. (n.d.). *Debian Live Manual*. Retrieved 2026-12-11, from https://live-team.pages.debian.net/live-manual/html/live-manual/index.en.html

[^deblive-tools]: Debian Live Project. (n.d.). *Overview of tools*. In Debian Live Manual. Retrieved 2026-12-11, from https://live-team.pages.debian.net/live-manual/html/live-manual/overview-of-tools.en.html

[^lbconfig-man]: Debian. (n.d.). *lb_config(1)*. Debian Manpages. Retrieved 2026-12-11, from https://manpages.debian.org/testing/live-build/lb_config.1.en.html

[^gh-livebuild]: debian-live. (n.d.). *live-build* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/debian-live/live-build

[^archwiki]: ArchWiki. (n.d.). *Archiso*. Retrieved 2026-12-11, from https://wiki.archlinux.org/title/Archiso

[^archiso-profile]: Arch Linux. (n.d.). *README.profile.rst*. Archiso repository. Retrieved 2026-12-11, from https://gitlab.archlinux.org/archlinux/archiso/-/blob/master/docs/README.profile.rst

[^gh-archiso]: archlinux. (n.d.). *archiso* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/archlinux/archiso

[^gh-lorax]: weldr. (n.d.). *lorax* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/weldr/lorax

[^lorax-docs]: Lorax Project. (n.d.). *Lorax documentation*. Retrieved 2026-12-11, from https://weldr.io/lorax/

[^lorax-lmc]: Lorax Project. (n.d.). *livemedia-creator*. Retrieved 2026-12-11, from https://weldr.io/lorax/livemedia-creator.html

[^gh-livecdtools]: livecd-tools. (n.d.). *livecd-tools* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/livecd-tools/livecd-tools

[^gh-alpine-iso]: alpinelinux. (n.d.). *alpine-iso* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/alpinelinux/alpine-iso

[^gh-alpine-vm]: alpinelinux. (n.d.). *alpine-make-vm-image* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/alpinelinux/alpine-make-vm-image

[^mkosi]: systemd. (n.d.). *mkosi — Build bespoke OS images*. Retrieved 2026-12-11, from https://github.com/systemd/mkosi

[^remaster]: Vast Cow. (2026, July 28). *Procedure for modifying a SquashFS-based live Linux system*. Retrieved 2026-12-11, from https://vast-cow.github.io/en/posts/20260728-procedure-for-modifying-a-squashfs-based-live-linux-system/

[^ubuntu-livecd]: Ubuntu Documentation. (n.d.). *LiveCDCustomization*. Retrieved 2026-12-11, from https://help.ubuntu.com/community/LiveCDCustomization

[^yocto-vs-buildroot]: Ezurio. (n.d.). *Yocto vs Buildroot: Comparing the two platforms*. Retrieved 2026-12-11, from https://www.ezurio.com/resources/blog/yocto-vs-buildroot-comparing-the-two-platforms

[^gh-poky]: yoctoproject. (n.d.). *poky* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/yoctoproject/poky

[^gh-buildroot]: buildroot. (n.d.). *buildroot* [Source code]. GitHub. Retrieved 2026-12-11, from https://github.com/buildroot/buildroot

[^docs-yocto]: Yocto Project. (n.d.). *Yocto Project documentation*. Retrieved 2026-12-11, from https://docs.yoctoproject.org/

[^buildroot-manual]: Buildroot. (n.d.). *The Buildroot user manual*. Retrieved 2026-12-11, from https://buildroot.org/manual.html
