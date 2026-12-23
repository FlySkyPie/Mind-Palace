# 如何新增或修改 Ubuntu 上透過 SSH 登入後看得到的歡迎詞

## 摘要

在 Ubuntu 上，「SSH 登入時看到的文字」其實分成多個不同層次，修改位置取決於使用者想改變的是「登入前」還是「登入後」的訊息：

- **登入後歡迎詞（Message of the Day, MOTD）**：由 PAM 模組 `pam_motd` 在認證成功後、啟動登入 shell 前顯示。Ubuntu 預設採用動態 MOTD 框架，`pam_motd` 會執行 `/etc/update-motd.d/` 內的可執行腳本，將輸出彙整到 `/run/motd.dynamic`，而 `/etc/motd` 通常是指向該檔案的符號連結[^motd5][^update-motd5][^pam-motd8]。因此「新增/修改登入後歡迎詞」的標準做法，是在 `/etc/update-motd.d/` 新增或編輯腳本，或改為靜態內容並停用動態腳本。
- **登入前提示（pre-authentication banner）**：由 OpenSSH 的 `Banner` 指令指定檔案，在允許認證前就送給用戶端。Ubuntu 的 `sshd_config` 預設不顯示此 banner[^sshd-config5]。
- **本機 console 的登入前提示**：`/etc/issue` 由 `agetty` 讀取，顯示於實體/虛擬終端機的 `login:` 提示前，**不適用於 SSH 連線**[^issue5][^agetty8]。

以下以 Ubuntu 24.04 LTS（noble）的官方線上手冊與 Ubuntu Server 官方文件為主要依據，說明各層次的檔案位置、設定方式、停用方式與驗證步驟。

---

## 一、先釐清：SSH 登入會經過哪些問候訊息層次

```mermaid
flowchart TD
    A["用戶端執行 ssh 連線"] --> B{"sshd_config 是否設定 Banner？"}
    B -- "是" --> C["送出 Banner 檔案內容<br/>（認證前，所有連線皆可見）"]
    B -- "否" --> D["不顯示登入前 banner（預設）"]
    C --> E["使用者輸入帳號密碼／金鑰認證"]
    D --> E
    E --> F["PAM 執行 pam_motd<br/>（/etc/pam.d/sshd）"]
    F --> G["執行 /etc/update-motd.d/* 可執行腳本<br/>（root 身分，依字母順序）"]
    G --> H["輸出彙整至 /run/motd.dynamic"]
    H --> I["/etc/motd（通常為符號連結）<br/>＋ /etc/motd.d/ 等目錄內容"]
    I --> J["登入成功，顯示 MOTD<br/>接著啟動 shell"]
```

各層次的差異如下：

- **`/etc/issue`**：內容為「在登入提示前」印出的系統識別訊息，實際由 getty 類程式（Ubuntu 預設為 `agetty`）讀取，僅涵蓋本機 console、序列埠與虛擬終端機；`sshd` 不讀取此檔，因此修改它不會影響 SSH 登入[^issue5][^agetty8]。
- **`sshd_config` 的 `Banner`**：指定檔案內容會在「允許認證之前」送給遠端使用者；未設定時預設不顯示任何 banner[^sshd-config5]。
- **MOTD（`/etc/motd`、`/etc/update-motd.d/`、`/etc/motd.d/`）**：在登入成功後、執行登入 shell 前由 `pam_motd` 顯示，是 SSH 登入後最常被稱為「歡迎詞」的部分[^motd5][^pam-motd8]。

> 若使用者的需求是「ssh 登入後看到自訂文字」，應聚焦於 MOTD；若需求是「連線後、輸入密碼前就要看到警告標語」，才使用 `Banner`。

---

## 二、修改 SSH 登入後的歡迎詞（MOTD）

### 2.1 Ubuntu 的動態 MOTD 運作方式

Ubuntu 採用 `update-motd` 框架：`pam_motd(8)` 會以 root 身分在每次登入時執行 `/etc/update-motd.d/` 下所有可執行腳本，並將輸出串接至 `/run/motd.dynamic`。腳本執行順序由 `run-parts(8)` 的 `--lsbsysinit` 模式決定（基本上為字母順序）；Ubuntu 系統上的 `/etc/motd` 通常是指向 `/run/motd.dynamic` 的符號連結[^update-motd5][^motd5]。

官方手冊對腳本的要求如下：

- 腳本必須具備**可執行權限**，並將內容輸出到**標準輸出**。
- 檔名格式為 `NN-xxxxxx`（兩位數字代表順序，後接描述性名稱），且**不得有副檔名**（例如不可命名為 `.sh`），因為 `run-parts --lsbsysinit` 會略過含句點等不符合命名規則的檔案[^update-motd5]。
- 建議輸出前先印出一個空行，並以換行符號結尾[^update-motd5]。
- 耗時或耗資源的操作（如網路呼叫）應快取輸出，僅在過期時更新，避免拖慢登入[^update-motd5]。
- 套件應直接在 `/etc/update-motd.d/` 放置腳本而非符號連結，以便管理員修改或移除而不被升級覆蓋[^update-motd5]。

`pam_motd(8)` 支援的相關選項包括[^pam-motd8]：

- `motd=/path/file`：自訂要顯示的 MOTD 檔案，多個路徑以冒號分隔；預設為 `/etc/motd:/run/motd:/usr/lib/motd`。
- `motd_dir=/path/dir`：自訂要掃描的目錄，預設為 `/etc/motd.d:/run/motd.d:/usr/lib/motd.d`。
- `noupdate`：不要執行 `/etc/update-motd.d/` 的腳本更新 MOTD 檔。
- 若同時指定 `motd=` 與 `motd_dir=` 其中之一或兩者，會覆蓋兩者的預設路徑行為。
- 目錄中的檔案依檔名字典順序顯示，單一訊息上限為 64KB；同名檔案以 `/etc/motd.d/` 優先於 `/run/motd.d/` 與 `/usr/lib/motd.d/`。

### 2.2 新增自訂動態歡迎詞（建議做法）

在 `/etc/update-motd.d/` 新增一個可執行腳本，例如 `60-welcome`：

```bash
#!/bin/sh
printf '\n'
echo "歡迎登入 $(hostname -f 2>/dev/null || hostname)"
echo "目前時間：$(date '+%Y-%m-%d %H:%M:%S %Z')"
echo "系統版本：$(. /etc/os-release && echo "$PRETTY_NAME")"
echo "開機時間：$(uptime -p)"
```

設定權限（務必加上可執行位元，且檔名不可有副檔名）：

```bash
sudo chmod +x /etc/update-motd.d/60-welcome
```

要以哪個數字前綴，取決於希望它出現在現有 MOTD 的哪個位置：數字越小越前面（例如放在最前可用 `00-`、放在最後可用 `99-`）[^update-motd5]。

### 2.3 編輯或停用系統預設的 MOTD 項目

Ubuntu Server 官方文件列出各套件提供的 MOTD 腳本，包含[^ubuntu-pam-motd]：

- `base-files`：`00-header`、`10-help-text`、`50-motd-news`
- `landscape-common`：`50-landscape-sysinfo`
- `update-notifier-common`：`90-updates-available`、`95-hwe-eol`、`98-fsck-at-reboot`、`98-reboot-required`
- `fwupd`：`85-fwupd`
- `ubuntu-pro-client`：`91-contract-ua-esm-status`
- `ubuntu-release-upgrader-core`：`91-release-upgrade`
- `unattended-upgrades`：`92-unattended-upgrades`
- `overlayroot`：`97-overlayroot`

要修改既有項目的顯示內容或完全隱藏，可採取以下任一方式：

1. **移除執行權限**：檔案保留在原處以便套件管理，但不再被執行，例如：

   ```bash
   sudo chmod -x /etc/update-motd.d/10-help-text
   sudo chmod -x /etc/update-motd.d/50-motd-news
   ```

   官方手冊指出腳本必須可執行才會被執行，因此移除執行位元即可停用[^update-motd5]。

2. **直接編輯腳本**：Ubuntu Server 文件說明可修改系統提供的設定，或自行於 `/etc/update-motd.d/` 新增腳本加入動態資訊[^ubuntu-pam-motd]。

3. **以 `/etc/motd.d/` 覆蓋或靜音個別訊息**：`pam_motd` 會依 `/etc/motd.d/`、`/run/motd.d/`、`/usr/lib/motd.d/` 的順序掃描，同名檔案以 `/etc/motd.d/` 優先；若要讓某則訊息不顯示，可在 `/etc/motd.d/` 建立指向 `/dev/null` 的同名符號連結，例如 `ln -s /dev/null /etc/motd.d/my_motd`[^pam-motd8]。

4. **停用 Ubuntu 動態新聞（`50-motd-news`）**：該腳本由 `base-files` 套件提供[^ubuntu-pam-motd]，同套件另含 `motd-news.service` 與 `motd-news.timer` 兩個 systemd 單元[^base-files-filelist]。其設定檔為 `/etc/default/motd-news`，內含 `ENABLED` 開關、`URLS` 新聞來源清單與 `WAIT` 等待秒數，腳本會先載入此檔並在 `ENABLED` 不為 `1` 時結束[^wildwolf-motd-news]。實務上可將 `ENABLED=1` 改為 `ENABLED=0`，或直接 `chmod -x /etc/update-motd.d/50-motd-news`。

5. **讓特定使用者看不到 `PrintMotd` 與 last login 訊息**：`~/.hushlogin` 可抑制 `PrintMotd` 所印出的 `/etc/motd` 與 `PrintLastLog` 的上次登入時間，但**不會**抑制 `Banner` 指定的登入前 banner[^sshd8]。這對 `pam_motd` 顯示的內容是否有效取決於 PAM 與發行版實作，需實測確認。

### 2.4 若要改用單一靜態歡迎詞

若不需要動態資訊（系統狀態、更新通知等），只想顯示一段固定文字，做法是先確認 `/etc/motd` 的實際狀況：

```bash
ls -l /etc/motd
```

在 Ubuntu 上 `/etc/motd` 通常是指向 `/run/motd.dynamic` 的符號連結，而該檔會在登入時由 `pam_motd` 重新產生，所以直接編輯符號連結的目標並不會持久保留[^update-motd5][^pam-motd8]。較穩妥的靜態做法如下：

1. 停用 `/etc/update-motd.d/` 下不想顯示的腳本（`chmod -x`）[^update-motd5]。
2. 若要把靜態文字放在 `.d` 目錄，可於 `/etc/motd.d/` 放置檔案（例如 `/etc/motd.d/99-welcome`），`pam_motd` 會依字典順序顯示目錄內檔案[^pam-motd8][^motd5]。
3. 或者移除 `/etc/motd` 符號連結並建立同名一般檔案，寫入靜態文字；`pam_motd` 會優先顯示 `/etc/motd`，找不到時才依序尋找 `/run/motd`、`/usr/lib/motd`[^pam-motd8]。
4. 若在 `/etc/pam.d/sshd` 的 `pam_motd.so` 行加入 `noupdate`，即可停止登入時執行 `/etc/update-motd.d/` 腳本刷新 MOTD[^pam-motd8]；但這會停用所有動態 MOTD 功能，較不建議。

---

## 三、修改 SSH 登入前的 Banner（認證前提示）

若要在使用者輸入帳號密碼或進行金鑰認證**之前**就顯示提示文字（例如系統使用規範或警告標語），應使用 OpenSSH 的 `Banner` 指令。

設定方式（編輯 `/etc/ssh/sshd_config` 或於 `/etc/ssh/sshd_config.d/` 新增 `.conf` 片段）：

```text
Banner /etc/issue.net
```

相關行為與注意事項：

- `Banner` 接受檔案路徑或 `none`；指定檔案內容會在允許認證前送給遠端使用者，設為 `none` 則不顯示，未設定時預設不顯示 banner[^sshd-config5]。
- Ubuntu Server 官方 OpenSSH 文件以 `Banner /etc/issue.net` 作為範例[^ubuntu-openssh]。
- Ubuntu 的 `/etc/ssh/sshd_config` 頂部預設含 `Include /etc/ssh/sshd_config.d/*.conf`，由於 OpenSSH 多數指令採「先出現者生效」，放在 `sshd_config.d/` 的設定會覆蓋主設定檔後段內容，修改時須留意生效順序[^ubuntu-openssh]。
- 變更後先驗證語法再重新載入服務[^ubuntu-openssh]：

  ```bash
  sudo sshd -t
  sudo systemctl reload ssh.service
  ```

  官方文件示範使用 `sudo systemctl restart ssh.service`，並提醒若錯誤設定可能導致 sshd 無法啟動而鎖在門外[^ubuntu-openssh]。`sshd(8)` 手冊說明 sshd 收到 `SIGHUP` 時會重新讀取設定檔，`systemctl reload` 即為較不中斷連線的作法[^sshd8]。

- `Banner` 檔案內容會原樣送給用戶端；手冊未記載任何類似 `/etc/issue` 的轉義序列展開機制，因此不應在 banner 中放入 `\n` 等轉義序列。

---

## 四、修改本機 console 的登入前提示（`/etc/issue`，不影響 SSH）

若目標其實是本機實體/虛擬終端機（Ctrl+Alt+F1–F6）或序列埠的登入提示，則是修改 `/etc/issue`。此檔由 `agetty` 讀取，內容印在 `login:` 提示之前；`agetty` 另支援 `/etc/issue.d/*.issue`（依版本排序附加在 `/etc/issue` 之後），以及 `/etc/issue`、`/run/issue`、`/usr/lib/issue` 的查找順序[^issue5][^agetty8]。

`/etc/issue` 支援反斜線轉義序列，例如 `\n`（主機名）、`\s`（系統名稱）、`\r`（核心版本）、`\m`（架構）、`\d`（日期）、`\t`（時間）、`\U`（已登入使用者數）、`\4`（IPv4）、`\6`（IPv6），以及 `\S{VARIABLE}`（從 `/etc/os-release` 取值，預設為 `PRETTY_NAME`）[^agetty8]。

**重要**：`/etc/issue` 不適用於 SSH；SSH 的登入前訊息請用第三節的 `Banner`，登入後訊息請用第二節的 MOTD[^issue5][^agetty8][^sshd-config5]。

---

## 五、重複顯示 MOTD 的排查

OpenSSH 本身也有 `PrintMotd` 指令：設為 `yes` 時，sshd 會在使用者互動登入時印出 `/etc/motd`，此指令的上游預設值為 `yes`[^sshd-config5]。Ubuntu 則透過 PAM 的 `pam_motd` 顯示 MOTD[^ubuntu-pam-motd]；Ubuntu 線上手冊的 `sshd_config(5)` 亦註明 Debian/Ubuntu 的 `openssh-server` 套件會在 `/etc/ssh/sshd_config` 中將 `PrintMotd` 設為 `no`，以避免同一段 MOTD 被 sshd 與 PAM 各印一次[^sshd-config5]。

可用下列指令檢查目前生效值：

```bash
sudo sshd -T | grep -i printmotd
```

若發現 MOTD 重複出現，確認 `/etc/ssh/sshd_config`（及其 `.d` 片段）中 `PrintMotd` 為 `no`，並確認 shell 啟動檔（如 `/etc/profile`）沒有另外輸出 `/etc/motd`[^sshd-config5]。

---

## 六、快速選擇指南

- **SSH 登入後顯示自訂文字、系統資訊或公告** → 編輯 `/etc/update-motd.d/` 腳本（動態）或設定 `/etc/motd.d/`／`/etc/motd`（靜態）。
- **SSH 連線後、輸入密碼前顯示警告標語** → `/etc/ssh/sshd_config` 設定 `Banner`，`sshd -t` 後 `systemctl reload ssh.service`。
- **只想隱藏某些現有 MOTD 項目** → 對 `/etc/update-motd.d/` 對應腳本 `chmod -x`，或於 `/etc/motd.d/` 建立指向 `/dev/null` 的同名符號連結。
- **只想隱藏某位使用者的 MOTD** → 該使用者家目錄建立 `~/.hushlogin`。
- **修改本機 console 的登入前提示** → `/etc/issue`（不影響 SSH）。

---

## 參考文獻

[^sshd-config5]: OpenSSH Project. (n.d.). *sshd_config(5)*. Ubuntu Manpages. Retrieved 2026-12-23, from https://manpages.ubuntu.com/manpages/noble/en/man5/sshd_config.5.html

[^sshd8]: OpenSSH Project. (n.d.). *sshd(8)*. Ubuntu Manpages. Retrieved 2026-12-23, from https://manpages.ubuntu.com/manpages/noble/en/man8/sshd.8.html

[^motd5]: Linux man-pages project. (n.d.). *motd(5)*. Ubuntu Manpages. Retrieved 2026-12-23, from https://manpages.ubuntu.com/manpages/noble/en/man5/motd.5.html

[^pam-motd8]: Linux-PAM Project. (n.d.). *pam_motd(8)*. Ubuntu Manpages. Retrieved 2026-12-23, from https://manpages.ubuntu.com/manpages/noble/en/man8/pam_motd.8.html

[^update-motd5]: Ubuntu. (n.d.). *update-motd(5)*. Ubuntu Manpages. Retrieved 2026-12-23, from https://manpages.ubuntu.com/manpages/noble/en/man5/update-motd.5.html

[^issue5]: Linux man-pages project. (n.d.). *issue(5)*. Ubuntu Manpages. Retrieved 2026-12-23, from https://manpages.ubuntu.com/manpages/noble/en/man5/issue.5.html

[^agetty8]: util-linux Project. (n.d.). *agetty(8)*. Ubuntu Manpages. Retrieved 2026-12-23, from https://manpages.ubuntu.com/manpages/noble/en/man8/agetty.8.html

[^ubuntu-pam-motd]: Canonical Ltd. (n.d.). *pam_motd*. Ubuntu Server documentation. Retrieved 2026-12-23, from https://ubuntu.com/server/docs/reference/other-tools/pam-motd/

[^ubuntu-openssh]: Canonical Ltd. (n.d.). *OpenSSH server*. Ubuntu Server documentation. Retrieved 2026-12-23, from https://ubuntu.com/server/docs/how-to/security/openssh-server

[^wildwolf-motd-news]: *Ubuntu's message of the day*. (n.d.). Wild Wild Wolf. Retrieved 2026-12-23, from https://wildwolf.name/ubuntus-message-of-the-day/

[^base-files-filelist]: Ubuntu. (n.d.). *Package: base-files (13ubuntu10) / noble / amd64 / file list*. Ubuntu Packages. Retrieved 2026-12-23, from https://packages.ubuntu.com/noble/amd64/base-files/filelist
