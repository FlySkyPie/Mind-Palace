# Buildroot 能否用於製作 Raspberry Pi 的作業系統映像檔？

## 摘要

**可以。** Buildroot 不僅「能用於」Raspberry Pi，更是**官方一級支援（first-class support）**的目標平台之一。Buildroot 的原始碼樹中設有專門的 `board/raspberrypi/` 目錄，並在 `configs/` 下提供涵蓋從 Pi 1 到 Pi 5、Zero 系列乃至 Compute Module（CM/CM3/CM4/CM5）等幾乎所有主流型號的 defconfig[^rpireadme]。使用者只要執行 `make <defconfig>` 再 `make`，即可產出一張完整可開機的 SD 卡映像檔 `sdcard.img`[^rpireadme]。

換言之，問題的答案不只是「可以」，而是「這是 Buildroot 的標準使用情境之一」。

---

## 一、Buildroot 是什麼？

Buildroot 是一套以**交叉編譯（cross-compilation）**為核心、用來「簡單、有效率且易於使用地產生嵌入式 Linux 系統」的工具[^brhome]。它負責處理整個系統建置流程中的關鍵環節：

- 交叉編譯工具鏈（cross-compilation toolchain）
- 根檔案系統（root filesystem）的產生
- Linux 核心映像檔（kernel image）的編譯
- 開機載入程式（bootloader）的編譯

其設定介面沿用與 Linux 核心相同的 Kconfig 體系（`menuconfig`／`gconfig`／`xconfig`），因此對熟悉核心設定的開發者而言學習曲線平緩[^brhome]。

Buildroot 以 **GNU General Public License v2（或使用者可選的任一後續版本）** 釋出；少數個別檔案另有授權聲明，隨附的 patch 檔則依其修補之軟體授權而定[^brlicense]。

截至本報告擷取時，最新穩定版本為 **2026.11**（發行於 2026-12-03，維護至 2027 年 3 月）；另有長期支援版 **2025.02.20**（維護至 2028 年 3 月）[^brdownload]。

---

## 二、Raspberry Pi 支援程度：官方 defconfig 一覽

Buildroot 對 Raspberry Pi 的支援並非社群 patch 拼湊，而是收錄於主線（mainline）的官方 defconfig。權威文件為 `board/raspberrypi/readme.txt`[^rpireadme]。

| 機型 | 32-bit defconfig | 64-bit defconfig |
|---|---|---|
| A、B、A+、B+、CM | `raspberrypi_defconfig` | — |
| Zero | `raspberrypi0_defconfig` | — |
| Zero W | `raspberrypi0w_defconfig` | — |
| Zero 2 W | `raspberrypizero2w_defconfig` | `raspberrypizero2w_64_defconfig` |
| 2 B | `raspberrypi2_defconfig` | `raspberrypi2_64_defconfig` |
| 3 B／3 B+／CM3／CM3+ | `raspberrypi3_defconfig` | `raspberrypi3_64_defconfig` |
| 4 B／400／CM4／CM4s | `raspberrypi4_defconfig` | `raspberrypi4_64_defconfig` |
| CM4（IO Board） | `raspberrypicm4io_defconfig` | `raspberrypicm4io_64_defconfig`（另有 `raspberrypicm4io_64_uboot_defconfig`） |
| 5 B／500 | `raspberrypi5_defconfig` | —（該板僅 64-bit） |
| CM5（IO Board） | `raspberrypicm5io_defconfig` | —（該板僅 64-bit） |

（整理自 Buildroot 官方 `board/raspberrypi/readme.txt`[^rpireadme]）

Pi 5／500 與 CM5 為 64-bit 專屬硬體，故僅有單一 defconfig，不另設 `_64` 變體[^rpireadme]。

---

## 三、建置流程

官方 readme 記載的標準流程如下[^rpireadme]：

```bash
# 1. 選擇目標機型的 defconfig
make raspberrypi4_defconfig

# 2.（選用）進一步客製化
make menuconfig

# 3. 開始建置（需網路連線以下載套件原始碼）
make

# 4. 寫入 SD 卡
sudo dd if=output/images/sdcard.img of=/dev/sdX
```

也可使用 out-of-tree 方式建置，例如 `make O=$PWD/output raspberrypi5_defconfig`[^rpireadme]。

```mermaid
flowchart LR
    A["選擇 defconfig<br/>make raspberrypi4_defconfig"] --> B["客製化<br/>make menuconfig"]
    B --> C["建置<br/>make"]
    C --> D["產出 output/images/<br/>sdcard.img"]
    D --> E["dd 寫入 SD 卡"]
    E --> F["上電開機"]
```

---

## 四、產出的映像檔與檔案內容

建置完成後，`output/images/` 目錄下會包含下列產物[^rpireadme]：

| 檔案／目錄 | 說明 |
|---|---|
| `sdcard.img` | **完整可開機的磁碟映像檔**，內含開機分割區與根檔案系統 |
| `boot.vfat` | 開機分割區（FAT 格式），含韌體與核心 |
| `rootfs.ext4` | ext4 根檔案系統 |
| `Image` / `zImage` | Linux 核心映像檔（依機型而異） |
| `*.dtb` | 各機型對應的 device tree blob，例如 Pi 5 的 `bcm2712-rpi-5-b.dtb` |
| `rpi-firmware/` | Raspberry Pi 專有韌體：`bootcode.bin`、`start*.elf`、`fixup*.dat`、`config.txt`、`cmdline.txt` 與 `overlays/` |

其中關鍵差異在於：**`bootcode.bin` 僅存在於 Pi 1／2／3／Zero 系列**；Pi 4／400／5／CM4／CM5 改由 SPI 快閃 EEPROM 載入第二階段開機程式，因此不需要該檔[^rpireadme]。

---

## 五、以 `raspberrypi4_defconfig` 為例的內部設定

以官方 `configs/raspberrypi4_defconfig` 為實例，可觀察到 Buildroot 如何組裝一個 Pi 4 系統[^rpi4config]：

- **工具鏈**：採用外部工具鏈 `BR2_TOOLCHAIN_EXTERNAL=y`，具體為 Bootlin 提供的 ARMv7 EABIhf glibc 穩定版（`BR2_TOOLCHAIN_EXTERNAL_BOOTLIN_ARMV7_EABIHF_GLIBC_STABLE=y`）
- **Linux 核心**：使用核心內建 defconfig `bcm2711`
- **RPi 韌體**：啟用 `BR2_PACKAGE_RPI_FIRMWARE=y`，變體為 `BR2_PACKAGE_RPI_FIRMWARE_VARIANT_PI4=y`，並套用 `board/raspberrypi4/config_4.txt`
- **根檔案系統**：ext4，大小 120M（`BR2_TARGET_ROOTFS_EXT2_4=y`）；TAR 格式明確停用
- **映像組合**：透過 host 端 `genimage`（`BR2_PACKAGE_HOST_GENIMAGE=y`）搭配 `dosfstools`、`mtools` 產生磁碟映像
- **post-image 腳本**：`BR2_ROOTFS_POST_IMAGE_SCRIPT="board/raspberrypi4/post-image.sh"`

這顯示最終的 `sdcard.img` 是由 `genimage` 依設定描述，將開機分割區與根檔案系統「拼合」為單一磁碟映像後，再交由 post-image 腳本收尾[^rpi4config]。

---

## 六、限制與注意事項

儘管支援完善，Buildroot 的設計哲學決定了它與 Raspberry Pi OS（Debian 基底）截然不同的使用體驗：

1. **沒有執行期套件管理**：Buildroot 產出的是一個「固定、已知可運作」的系統，目標端預設沒有 `apt-get` 或 `opkg`。若要新增軟體，必須重新設定並**重建整個映像檔**，而非在裝置上安裝[^rpi4config][^brhome]。

2. **建置時間**：首次建置需從原始碼編譯工具鏈、核心與所有套件，通常耗時數十分鐘至兩小時不等；後續增量建置會因快取而加速[^rpireadme]。

3. **Pi 5 的 device tree overlay 載入問題**：有回報指出，在 `raspberrypi5_defconfig` 下啟用 `BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS` 並於 `config.txt` 加入 `dtoverlay=` 時，overlay 未必能穩定載入；變通方式為手動 `modprobe` 相關模組[^brgitlab165]。

4. **Pi 5 核心開機異常**：部分使用者回報預設 Pi 5 核心因 `pinctrl` 相關錯誤而開機失敗，且與核心版本高度相關[^rpiforum]。

5. **CM5 除錯 UART**：CM5 IO Board **未預先焊接** 除錯 UART 接頭，需自行焊接 3-pin 1mm 間距 JST-SH 接頭，或改以測試點（TP35=TX、TP36=RX、TP46=GND）取得早期開機訊息[^rpireadme]。

6. **Wi-Fi／藍牙模型序列埠衝突**：Zero W、Zero 2 W、Pi 3、Pi 4、Pi 400、CM4、CM4s 等含藍牙的型號，需使用 `miniuart-bt` overlay 將 UART0 讓給序列主控台、藍牙改用 mini-UART；或於 `cmdline.txt` 與 `/etc/inittab` 關閉序列主控台[^rpireadme]。

7. **主機相依性**：需 Linux 主機並安裝標準建置工具（`build-essential`、`gcc`、`make`、`ncurses-dev`、`git`、`wget`、`cpio`、`unzip` 等）[^rpireadme]。

8. **不建議頂層平行建置**：預設不支援 `make -jN` 的頂層平行建置，任意加上可能引發問題（手冊另有實驗性支援說明）[^rpireadme]。

---

## 七、關鍵取捨：何時該用 Buildroot？

```mermaid
flowchart TD
    Q{"需求是什麼？"} --> A["需要像桌機般<br/>自由安裝／更新套件"]
    Q --> B["打造固定功能的<br/>嵌入式／物聯網裝置"]
    Q --> C["需要完整發行版生態<br/>與長期套件維護"]
    A --> A2["Raspberry Pi OS<br/>或 Ubuntu"]
    B --> B2["Buildroot<br/>（單一映像、快速開機、體積小）"]
    C --> C2["Yocto / OpenEmbedded"]
```

- 若目標是**功能固定的嵌入式裝置**（開機快、映像小、可完全重現），Buildroot 是首選[^brhome]。
- 若需要在裝置上**隨時 apt 安裝軟體**，應改用 Raspberry Pi OS。
- 若需要**完整的發行版生態與套件維護層**，Yocto／OpenEmbedded 更合適。

---

## 八、結論

1. **可以，且是官方支援**：Buildroot 主線在 `board/raspberrypi/` 提供 Pi 1 至 Pi 5、Zero 系列與各代 Compute Module 的官方 defconfig[^rpireadme]。
2. **流程極簡**：`make <defconfig>` → `make` → `dd`，即可得到可開機的 `sdcard.img`[^rpireadme]。
3. **輸出完整**：映像檔同時包含韌體、核心映像、device tree blob 與 ext4 根檔案系統[^rpireadme][^rpi4config]。
4. **主要限制**在於「無執行期套件管理」與重建成本，而非硬體支援不足[^brhome][^rpi4config]。

---

## 參考文獻

[^brhome]: Buildroot. (n.d.). *Buildroot: Making Embedded Linux Easy*. Retrieved 2026-12-11, from https://buildroot.org/
[^brlicense]: Buildroot. (n.d.). *License*. Retrieved 2026-12-11, from https://github.com/buildroot/buildroot
[^brdownload]: Buildroot. (n.d.). *Download*. Retrieved 2026-12-11, from https://buildroot.org/download.html
[^rpireadme]: Buildroot. (n.d.). *board/raspberrypi/readme.txt* [Source code documentation]. Retrieved 2026-12-11, from https://github.com/buildroot/buildroot/blob/master/board/raspberrypi/readme.txt
[^rpi4config]: Buildroot. (n.d.). *configs/raspberrypi4_defconfig* [Configuration file]. Retrieved 2026-12-11, from https://github.com/buildroot/buildroot/blob/master/configs/raspberrypi4_defconfig
[^brgitlab165]: Buildroot. (n.d.). *Device tree overlay loading issue on Raspberry Pi 5* (Work item #165). Retrieved 2026-12-11, from https://gitlab.com/buildroot.org/buildroot/-/work_items/165
[^rpiforum]: Raspberry Pi Forums. (n.d.). *Raspberry Pi 5 kernel boot / pinctrl failure reports*. Retrieved 2026-12-11, from https://forums.raspberrypi.com/viewtopic.php?t=378197

---

## 來源批判性反思

- **官方文件 vs 社群回報**：本報告的核心事實（defconfig 清單、產出檔案、建置流程）均來自 Buildroot 專案自身的一手檔案（`readme.txt`、`configs/*_defconfig`），屬最高權威層級，可信度高[^rpireadme][^rpi4config]。
- **版本時效性**：Buildroot 每季發行（2、5、8、11 月），defconfig 內容與可用套件版本會隨發行演進；本報告所述內容對應主線（master）狀態，實際使用時應以所採用版本的 `readme.txt` 為準[^brdownload]。
- **限制條目來源**：Pi 5 overlay 與核心開機問題來自 GitLab work item 與論壇討論，屬二手、非官方且可能已於後續核心修復；引用時宜視為「曾發生過的風險點」而非現況保證[^brgitlab165][^rpiforum]。
- **未涵蓋範圍**：本報告未逐一驗證各別 defconfig 的細部差異，亦未實機測試開機結果；若需下生產決策，建議以目標型號的 defconfig 實際建置驗證。
