# Greyhole 能否安裝在 Raspberry Pi 上？

## 摘要

**可以。** Greyhole 這套以 Samba 為基礎的儲存池軟體，官方同時發佈 `arm64`（64 位元）與 `armhf`（32 位元）架構的 Debian 套件，且安裝腳本與 Samba VFS 模組的建置流程都內建了 aarch64（ARM64）架構的處理邏輯[^debrepo][^install]。無論是 64 位元的 Raspberry Pi OS，或是 32 位元的 Raspberry Pi OS (Legacy)，都能透過官方 APT 套件直接安裝；若遇到 Samba 版本不符，也能在 Pi 上自行重新編譯 VFS 模組[^issue330]。

---

## 一、Greyhole 是什麼

Greyhole 是一套「儲存池（storage pool）」軟體，由 Guillaume Boudreau 開發，以 GPL-3.0 授權釋出。它的核心概念是把多顆硬碟聚合成單一的 JBOD（Just a Bunch Of Disks）儲存空間，並針對每個共享資料夾（share）設定要保留幾份備份，每份副本會被放置到不同的實體硬碟上，從而在單顆硬碟故障時避免資料遺失[^repo][^website]。檔案本身以一般檔案形式存放，並非專有格式，因此即使系統毀損，把硬碟掛載到其他機器上即可直接讀取[^repo]。

在 GitHub 上，該專案約有 **284 顆星（stars）**、36 個 fork，最近一次釋出為 **0.15.30 版（2026 年 10 月 16 日）**，屬於仍有在維護的專案[^repo][^releases]。

```mermaid
flowchart LR
    Client[使用者端 SMB 連線] --> Samba[Samba 伺服器]
    Samba --> VFS[greyhole.so VFS 模組]
    VFS --> Daemon[Greyhole PHP 常駐程式]
    Daemon --> DB[(MySQL / MariaDB)]
    Daemon --> Disk1[實體硬碟 A]
    Daemon --> Disk2[實體硬碟 B]
    Daemon --> Disk3[實體硬碟 C]
```

---

## 二、技術組成與相依套件

Greyhole 並非單一語言的程式，而是由兩個部分組成[^repo]：

| 組件 | 語言 | 說明 |
|---|---|---|
| Greyhole 常駐程式 | PHP | 主要邏輯，以自訂的 PHP 解譯器包裝（`greyhole-php`）執行 |
| Samba VFS 模組 | C | 編譯為 `greyhole.so`，掛載進 Samba 的虛擬檔案系統層 |

安裝時需要的相依套件如下[^install]：

- **PHP** 7 以上（cli），需含 `mysql`、`mbstring`、`intl` 等擴充
- **MySQL 或 MariaDB** 伺服器（設定檔明確表示僅支援 MySQL 相容資料庫）[^conf]
- **Samba**，包含 `samba`、`samba-common`、`samba-common-bin`、`samba-vfs-modules`
- **其他**：`rsync`、`lsof`、`sysstat`、`php-pear`、`gcc` 與建置工具鏈（用於編譯 VFS 模組）

在 Debian/Ubuntu 系統上，官方 `INSTALL` 文件列出的安裝指令為[^install]：

```bash
apt-get -y install mysql-server php-cli php-mysql php-mysqlnd php-mbstring \
    php-intl samba samba-common samba-common-bin samba-vfs-modules \
    php-pear rsync lsof sysstat
```

這些套件在任何架構上都是同一組，**沒有架構專屬的差異**[^install]。

---

## 三、ARM 與 Raspberry Pi 的支援證據

### 3.1 官方 APT 儲存庫內建 arm64 與 armhf 套件

Greyhole 官方 APT 儲存庫（`https://www.greyhole.net/releases/deb`）在其 `Release` 檔中明確列出支援四種架構[^debrepo]：

```
Architectures: i386 amd64 arm64 armhf
```

其中 `stable/main` 分支對應最新穩定版 0.15.30，實際存在以下套件[^debrepo]：

| 套件 | 架構 | 對應硬體範例 |
|---|---|---|
| `greyhole_0.15.30-1_arm64.deb`（約 906 KB） | arm64 | Raspberry Pi 3B+/4/5 執行 64 位元 OS |
| `greyhole_0.15.30-1_armhf.deb`（約 532 KB） | armhf | Raspberry Pi 執行 32 位元 Raspbian |
| `..._amd64.deb` | amd64 | 一般 x86-64 伺服器 |
| `..._i386.deb` | i386 | 32 位元 x86 |

值得注意的是，只有最新的 `stable` 分支提供 arm64/armhf 套件；較舊的 `previous` 分支其 arm 套件清單為空[^debrepo]。因此建議直接安裝最新版。

### 3.2 INSTALL 腳本內建 aarch64 偵測

官方 `INSTALL` 腳本會依架構決定函式庫路徑與要複製的 VFS `.so` 檔[^install]：

```bash
if [ -d /usr/lib/x86_64-linux-gnu/samba/vfs ] || [ $(uname -m) = "x86_64" ] ; then
    LIBDIR="/usr/lib64"
elif [ -d /usr/lib/aarch64-linux-gnu ] ; then
    LIBDIR="/usr/lib/aarch64-linux-gnu"
else
    LIBDIR="/usr/lib"
fi
```

以及複製模組時使用 `uname -m` 挑選對應檔案：

```bash
cp samba-module/bin/$SMB_VERSION/greyhole-$(uname -m).so \
    "$LIBDIR/greyhole/greyhole-samba${SMB_VERSION//.}.so"
```

這代表在 aarch64 的 Debian/Ubuntu 系統（正是 Raspberry Pi OS 64 位元版）上，腳本會正確找到 `/usr/lib/aarch64-linux-gnu` 路徑並挑選 `greyhole-aarch64.so`[^install]。

### 3.3 儲存庫預先編譯的 ARM64 VFS 模組

GitHub 儲存庫的 `samba-module/bin/` 目錄中，針對多個 Samba 版本（4.10 到 4.25）同時提供 x86_64 與 arm64 的預編譯 `.so` 檔，例如 `greyhole-arm64.so`，其中 4.19 版還額外提供 `greyhole-arm64-deb.so`（Debian/Ubuntu 專用變體）[^sambabin]。

### 3.4 官方 Issue 的實證案例

| Issue | 內容 | 結果 |
|---|---|---|
| [#236](https://github.com/gboudreau/Greyhole/issues/236) | 「在 Raspberry Pi 4 上安裝 Greyhole」；開發者於 2020-07-01 宣布 arm64 APT 套件已可供安裝（在 NanoPi NEO4 上以 Ubuntu Bionic aarch64 測試）[^issue236] | 已解決 |
| [#330](https://github.com/gboudreau/Greyhole/issues/330) | Raspberry Pi 上的 Raspbian Bookworm（Samba 4.17）出現 `undefined symbol: read_hex_bytes`，原因是 VFS 模組以 Samba 4.13 編譯；執行 `build_vfs.sh current` 重新編譯後即可運作[^issue330] | 已解決 |
| [#157](https://github.com/gboudreau/Greyhole/issues/157) | Raspberry Pi 3（Raspbian Jessie，32 位元）安裝失敗，因安裝後腳本找不到 `/usr/lib/arm-linux-gnueabihf/samba/`；已於 0.9.67-2 版加入路徑偵測修正[^issue157] | 已解決 |

此外，開發者在 Discussion #279 中表示已為 Docker 建置加入多架構（multi-arch）支援，並會在其伺服器上發佈 ARM 用的預編譯 VFS 模組以加速建置[^disc279]。

```mermaid
flowchart TD
    Start[在 Raspberry Pi 上安裝] --> Arch{作業系統位元數?}
    Arch -->|64 位元| A64[apt 安裝 greyhole_arm64.deb]
    Arch -->|32 位元| A32[apt 安裝 greyhole_armhf.deb]
    A64 --> Check{VFS 模組能載入嗎?}
    A32 --> Check
    Check -->|能| Done[安裝完成]
    Check -->|否，出現 undefined symbol| Build[執行 build_vfs.sh current 重新編譯]
    Build --> Link[將產生的 .so 連結到 samba vfs 目錄]
    Link --> Done
```

---

## 四、建議的安裝步驟

### 4.1 套件安裝（推薦）

官方提供一鍵安裝腳本，會自動加入 APT 儲存庫並安裝對應架構的套件[^website][^install]：

```bash
curl -Ls https://bit.ly/greyhole-package | sudo bash
```

由於儲存庫已提供 arm64 與 armhf 套件，`apt` 會自動挑選正確架構，腳本本身不需針對 ARM 做任何修改[^debrepo][^install]。

### 4.2 手動安裝（備用）

從 [Releases 頁面](https://github.com/gboudreau/Greyhole/releases) 下載 `.tar.gz`，依 `INSTALL` 文件的步驟手動安裝[^install]。在 64 位元系統上，若找不到對應 Samba 版本的預編譯 `.so`，需自行編譯[^issue236]：

```bash
# 先安裝 Samba VFS 模組開發所需的套件
sudo apt-get install samba-vfs-modules

# 在 Pi 上編譯對應目前 Samba 版本的 VFS 模組
sudo /usr/share/greyhole/build_vfs.sh current

# 視情況建立連結到 Samba 的 vfs 目錄
```

### 4.3 安裝後設定精靈

安裝完成後可啟動內建網頁精靈進行設定[^install]：

```bash
sudo php -S 0.0.0.0:8012 /usr/share/greyhole/web-app/index.php
```

再以瀏覽器連到 `http://<伺服器IP>:8012/install/` 操作。

---

## 五、注意事項與限制

1. **務必安裝 `samba-vfs-modules`**：這是 VFS 模組載入的必要套件，缺漏時 Samba 無法載入 `greyhole.so`[^install][^issue236]。
2. **Samba 版本必須與 VFS 模組相符**：套件升級 Samba 後，可能出現 `undefined symbol` 之類的載入錯誤，此時執行 `/usr/share/greyhole/build_vfs.sh current` 重新編譯，並將產生的 `.so` 覆蓋到 Samba 的 vfs 目錄、重建軟連結即可[^issue330]。
3. **不支援雲端物件儲存**：Greyhole 只在 Samba 上進行本機硬碟池化，程式碼、設定檔與文件中皆無 AWS S3 或任何雲端物件儲存的整合[^repo][^conf]。
4. **資料庫僅支援 MySQL 相容**：設定範例明確寫道「Only MySQL (or compatible) is supported」，不支援 PostgreSQL 或 SQLite[^conf]。
5. **官方網站未特別宣傳 Raspberry Pi**：`greyhole.net` 首頁沒有列出系統需求，也未提及 Raspberry Pi；官方支援管道為 `INSTALL` 文件與 GitHub Issues[^website][^install]。

---

## 結論

Greyhole 可以在 Raspberry Pi 上安裝。官方 APT 儲存庫自 2020 年 7 月起提供 arm64 與 armhf 套件，安裝腳本與 VFS 建置流程都內建 aarch64 偵測邏輯，且已有多個 Raspberry Pi 相關 Issue 被實際驗證並解決。唯一需要留意的是 Samba 版本升級後可能需在 Pi 上重新編譯 VFS 模組，其餘安裝流程與一般 x86 伺服器並無差異。

---

## 參考資料

[^repo]: Boudreau, G. (2026). *Greyhole* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole

[^install]: Boudreau, G. (n.d.). *Greyhole INSTALL file*. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/blob/master/INSTALL

[^conf]: Boudreau, G. (n.d.). *greyhole.example.conf*. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/blob/master/greyhole.example.conf

[^website]: Greyhole. (n.d.). *Greyhole: Easily expandable and redundant storage pool for home servers*. Retrieved 2026-12-12, from https://www.greyhole.net/

[^releases]: Boudreau, G. (2026, October 16). *Releases*. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/releases

[^debrepo]: Greyhole. (n.d.). *Debian package repository: Release and Packages files*. Retrieved 2026-12-12, from https://www.greyhole.net/releases/deb/dists/stable/Release

[^sambabin]: Boudreau, G. (n.d.). *samba-module/bin directory*. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/tree/master/samba-module/bin

[^issue236]: Boudreau, G. (2020, July 1). *Installing greyhole on Raspberry Pi 4 (Issue #236)*. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/236

[^issue330]: Boudreau, G. (2024, August 31). *VFS issues on RPi Raspian bookworm (Issue #330)*. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/330

[^issue157]: Boudreau, G. (2016, April 21). *Fails to install on Raspberry Pi 3 (Issue #157)*. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/issues/157

[^disc279]: Boudreau, G. (n.d.). *Multi-arch Docker builds (Discussion #279)*. GitHub. Retrieved 2026-12-12, from https://github.com/gboudreau/Greyhole/discussions/279
