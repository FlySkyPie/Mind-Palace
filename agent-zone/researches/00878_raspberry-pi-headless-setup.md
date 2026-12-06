# 無螢幕（Headless）安裝與設定 Raspberry Pi 完全指南

## 摘要

本報告說明如何在**沒有螢幕、鍵盤、滑鼠**的情況下，安裝並設定 Raspberry Pi（樹莓派）。核心概念是「headless setup」：只需要另一台有網路連線的電腦，即可完成系統安裝與遠端存取設定[^rpi-headless]。

報告涵蓋六種可行路徑：

1. **Raspberry Pi Imager 圖形介面**（官方推薦，最可靠）
2. **手動放置開機分割區檔案**（`ssh` + `userconf.txt`）
3. **手動放置 cloud-init 檔案**（`user-data` / `network-config` / `meta-data`，Trixie 之後）
4. **`rpi-imager-cli` 命令列自動化**（適合批次／無人值守）
5. **USB Gadget 模式**（單一條 USB 線當網路線用）
6. **序列埠 console**（UART／Pi 5 專用 debug 連接器）

並說明首次開機後如何找到裝置、如何遠端登入，以及各世代 Raspberry Pi OS 的關鍵差異與常見錯誤。

---

## 1. 基本概念：什麼是 Headless 設定

Headless（無頭）安裝指的是：目標裝置不需要接上顯示器、鍵盤與滑鼠，改由網路遠端控制。官方文件對 headless 的定義為「只需要另一台具備網路連線的電腦即可」[^rpi-headless]。

官方對 headless 設定的說明原文如下：

> 一台 headless 的 Raspberry Pi 不需螢幕、鍵盤或滑鼠即可運作，你透過網路遠端控制它。為此你必須具備：
> - 網路連線（Wi-Fi 或 Ethernet）。
> - 首次開機時可使用 SSH 或 Raspberry Pi Connect 進行遠端存取。首次開機後，也可以使用 VNC 進行遠端桌面存取。
>
> 注意：VNC 與 Raspberry Pi OS 的 Lite 版本不相容。[^rpi-headless]

```mermaid
flowchart LR
    A["你的電腦<br/>（有網路）"] -->|"1. 寫入 SD 卡<br/>並預先設定"| B["SD 卡 / microSD"]
    B -->|"2. 插入 Pi"| C["Raspberry Pi"]
    C -->|"3. 接電開機"| D{"首次開機"}
    D -->|"套用預先設定"| E["主機名稱 / 使用者 / SSH / Wi-Fi"]
    E --> F["4. 遠端登入"]
    A -.->|"ssh user@hostname.local"| F
    A -.->|"connect.raspberrypi.com"| F
```

---

## 2. 前置準備

### 2.1 硬體

| 項目 | 說明 |
|---|---|
| Raspberry Pi 主機板 | 任何型號皆可；官方建議 headless 使用 Lite 版本作業系統[^rpi-headless] |
| 儲存媒體 | microSD 卡（Pi 5 亦可使用 NVMe／USB 開機）；容量與速度依型號而異 |
| 電源 | 依型號選 USB-C 或 micro-USB 電源，需滿足該型號的電壓／電流需求[^rpi-headless] |
| 讀卡機 | 用來在電腦上寫入映像檔 |
| 網路 | Ethernet 線或 Wi-Fi 憑證（SSID／密碼）[^rpi-headless] |

官方 Step 2 原文：把電源插上 Raspberry Pi 的 USB-C（舊型號為 micro-USB）電源埠，並確保電源供應符合該型號的電壓與電流需求[^rpi-headless]。

### 2.2 軟體

- **Raspberry Pi Imager**：官方推薦的開機媒體製作工具。截至本報告撰寫時，最新穩定版為 **v2.0.12**（2026-10-08 發布），GitHub 上約有 **2,700** 顆星[^rpi-imager-repo][^rpi-imager-release]。
- **Raspberry Pi OS 映像檔**：目前最新世代為 **Trixie**（基於 Debian 13），最新建置日期為 **2026-12-05**，檔名如 `2026-12-05-raspios-trixie-arm64-lite.img.xz`[^rpi-os-downloads]。前一代為 Bookworm（Debian 12）。
- headless 伺服器建議選擇 **Raspberry Pi OS Lite**（無桌面環境）[^rpi-headless]。

```mermaid
flowchart TD
    subgraph 世代演進
      A["Bullseye 及更早<br/>wpa_supplicant.conf 有效<br/>pi/raspberry 預設帳號"] --> B["Bookworm（2023-10 起）<br/>NetworkManager<br/>無預設帳號<br/>wpa_supplicant.conf 失效"]
      B --> C["Trixie（2025-11-24 起）<br/>cloud-init + Netplan<br/>firstrun.sh 轉為 legacy"]
    end
```

---

## 3. 方法一：Raspberry Pi Imager（官方推薦）

官方文件明確建議使用 Raspberry Pi Imager 來設定 headless 裝置，因為它可以[^rpi-headless]：

- 選擇 Raspberry Pi OS 或 Raspberry Pi OS Lite。
- 設定網路。
- 設定遠端存取。
- 設定使用者憑證（帳號與密碼）。

### 3.1 操作步驟

1. 安裝並開啟 Raspberry Pi Imager[^rpi-imager-repo]。
2. 選擇裝置（Raspberry Pi 型號）、作業系統（headless 建議 **Raspberry Pi OS Lite**）、儲存媒體（SD 卡）[^rpi-headless]。
3. 若所選 OS 支援客製化，在選定儲存裝置後會開啟 **Customisation（客製化）** 分頁[^rpi-imager-custom]。
4. 逐項填寫：主機名稱、在地化（城市／時區／鍵盤）、使用者帳密、Wi-Fi、SSH、Raspberry Pi Connect[^rpi-imager-custom]。
5. 儲存後按 Write 寫入。

> 官方 Step 1 原文重點：headless 設定不需要桌面環境，因此建議在 Raspberry Pi Imager 中選擇 **Raspberry Pi OS Lite**。首次開機時，只有 **SSH 與 Raspberry Pi Connect** 兩種遠端存取方式可用，務必在客製化時設定其中一種。若不使用 Imager 客製化映像，則可改為手動設定 SSH。[^rpi-headless]

### 3.2 客製化（OS Customisation）選項清單

官方文件列出可預先設定的項目[^rpi-imager-custom]：

| 子分頁 | 可設定內容 |
|---|---|
| **Hostname** | 主機名稱。只能用字母、數字與連字號，不得有其他字元。Raspberry Pi OS 會透過 mDNS 廣播主機名稱，因此其他裝置可用 `<hostname>.local` 連線；若路由器支援，也可用 `<hostname>.lan`[^rpi-imager-custom] |
| **Localisation** | 首都城市；Imager 會依城市建議時區與鍵盤配置，兩者可獨立修改。所選城市同時決定 Wi-Fi 的 regulatory domain[^rpi-imager-custom] |
| **User** | 管理員帳號與密碼。使用者名稱必須小寫，可含字母、數字、底線與連字號。headless 設定時，這組憑證即為遠端登入用[^rpi-imager-custom] |
| **Wi-Fi** | 安全網路或開放網路、SSID、密碼、隱藏 SSID 選項。首次使用時 Imager 通常會預填你目前連線的 Wi-Fi。若 headless 裝置不接 Ethernet，務必在此設定好，因為開機當下就需要上網[^rpi-imager-custom] |
| **Remote access（SSH）** | 開啟 **Enable SSH**，並選擇 **密碼驗證** 或 **公鑰驗證**（可貼上公鑰、從檔案匯入，或 **Import from GitHub** 匯入某 GitHub 帳號公開的 SSH 金鑰）[^rpi-imager-custom] |
| **Raspberry Pi Connect** | 開啟 **Enable Raspberry Pi Connect**，透過瀏覽器登入 Raspberry Pi ID 並建立 **auth key**（一次性臨時權杖；個人金鑰建立後 6 小時失效，組織金鑰預設 1 天、最長 90 天）[^rpi-imager-custom] |
| **Secure boot** | 以私鑰簽署開機分割區，會在開機分割區產生 `boot.img` 與 `boot.sig`[^rpi-imager-custom] |
| **Interfaces & Features** | 啟用硬體介面：I2C、SPI、1-Wire、serial，以及 **USB Gadget Mode**[^rpi-imager-custom] |

官方對 headless 的建議原文：

> 若你打算執行 headless 的 Raspberry Pi，請設定 Raspberry Pi Connect、開啟 SSH，或兩者都做。我們建議新使用者使用 Raspberry Pi Connect。[^rpi-imager-custom]

### 3.3 為何 Imager 是最可靠的路徑

Trixie 之後，Raspberry Pi OS 改用 **cloud-init** 作為首次開機客製化機制。官方說明：

> 最新的 Raspberry Pi OS 版本（基於 Debian Trixie）現在內含 **cloud-init**。這標誌著我們開始從以 `firstrun.sh` 為基礎的 legacy 首次開機客製化系統轉移。[^rpi-cloudinit]

> 隨著 Raspberry Pi Imager 2.0 的發布，Raspberry Pi OS 的 cloud-init 設定現在預設就會產生。這讓你在寫入映像檔後更容易進一步客製化，只要編輯開機分割區上產生的 `user-data` 或 `network-config` 即可。Imager 2.0 也理解 Raspberry Pi 專屬的 `rpi:` 選項，因此 SPI 或 I2C 等功能可以直接在客製化介面中啟用。[^rpi-cloudinit]

**關鍵警告**：舊版 Imager（1.9.x 及更早）**無法**正確客製化 Trixie 映像檔，因為它們不認識新的 `cloudinit-rpi` 格式[^rpi-cloudinit]。

---

## 4. 方法二：手動放置 `ssh` + `userconf.txt`（不經 Imager）

若你不使用 Imager 客製化，官方提供手動 SSH 設定法。在開機媒體的 `bootfs` 分割區上[^rpi-headless]：

1. 建立一個**空檔案**，命名為 `ssh`。
2. 建立一個名為 `userconf.txt` 的檔案，內容為單行文字：`<username>:<encrypted-password>`。

官方對欄位的規定[^rpi-headless]：

- **Username**：必須以字母開頭，只能包含小寫字母、數字、底線與連字號，最長 31 個字元。
- **Encrypted password**：使用 OpenSSL 產生。在命令列執行 `openssl passwd -6`，依提示輸入並確認密碼，該指令會輸出加密後的密碼。

```bash
# 產生 SHA-512 密碼雜湊（Linux / macOS；macOS 內建 OpenSSL 需改用 Homebrew 版本）
echo 'your-password' | openssl passwd -6 -stdin

# userconf.txt 內容範例（單行，使用單引號避免 $ 被 shell 展開）
# yourusername:$6$ZAEQWhnC.A2aFK8Q$opv14fZSpJ5N78LL3MNy4/...
```

**重要限制**：官方文件註明，舊版 Raspberry Pi OS 曾使用 `wpa_supplicant.conf` 放在 boot 資料夾來設定無線網路，但**此功能自 Raspberry Pi OS Bookworm 起不再提供**[^rpi-headless][^se-wpa]。也就是說，在 Bookworm 及之後的版本，純手動（不經 Imager、也不放 cloud-init 檔案的）路徑**只能先靠 Ethernet 上線**，再於登入後設定 Wi-Fi。

社群補充的實務細節[^morph-userconf][^raspberrytips-headless]：

- Pi 接受 `ssh` 與 `ssh.txt`、`userconf` 與 `userconf.txt` 兩種寫法。
- 首次開機後，Pi 會**刪除 `ssh` 檔**、並將 `userconf.txt` 改名（例如 `userconf.bak`）；這是正常現象，代表設定已套用。
- 若 `userconf.txt` 格式錯誤，Pi 會將其改名為 `failed_userconf.txt` 並在檔內寫入錯誤原因。
- Windows 預設隱藏副檔名，容易誤命名為 `userconf.txt.txt` 而導致失敗。

登入後（Bookworm 之後使用 NetworkManager）設定 Wi-Fi[^se-wpa]：

```bash
nmcli device wifi list
sudo nmcli --ask device wifi connect "YourWiFiName"
nmcli connection show
sudo nmtui          # 互動式文字介面
```

---

## 5. 方法三：手動放置 cloud-init 檔案（Trixie 之後）

自 Trixie 起，開機分割區（FAT32）上會出現三個 YAML 檔[^rpi-cloudinit]：

- `meta-data`
- `network-config`
- `user-data`

官方說明：

> 對大多數使用者而言，`meta-data` 可以保持不動，它只是讓 cloud-init 正確處理其他設定檔。進階使用者可用它進行更複雜的 provisioning 工作流程，但在一般設定中可安全忽略。[^rpi-cloudinit]

> `user-data` 檔開頭的 `#cloud-config` 標頭是**必要的**，沒有它 cloud-init 不會正確處理該檔案。[^rpi-cloudinit]

Raspberry Pi OS 內含專屬的 cloud-init 擴充模組（`cc_raspberry_pi`），可啟用硬體介面[^rpi-cloudinit]：

```yaml
rpi:
    spi: true
    i2c: true
    serial: true
    onewire: true
    enable_usb_gadget: true
```

`network-config` 官方範例[^rpi-cloudinit]：

```yaml
network:
  version: 2
  wifis:
    renderer: NetworkManager
    wlan0:
      dhcp4: true
      regulatory-domain: "GB"
      access-points:
        "My Net-Work":
          password: "mysupersecretpassword"
      optional: true
```

**Netplan 成為網路設定的主要來源**：

> Netplan 現在是 Raspberry Pi OS 上網路設定的主要來源。[^rpi-cloudinit]

> 若要直接使用 Netplan，請把你的設定檔放在 `/etc/netplan/`，cloud-init 也會把你從 `network-config` 產生的網路設定未經修改地存放在此。[^rpi-cloudinit]

### 5.1 完整手動範例（不使用 Imager）

社群文件彙整出的完整流程如下[^gosd-provisioning][^lpenz-customtoml]：

```bash
# 1. 寫入映像檔
xzcat raspios-trixie-arm64-lite.img.xz | dd of=/dev/sdb bs=4M status=progress

# 2. 掛載開機分割區
mount /dev/sdb1 /mnt

# 3. 寫入 cloud-init 設定
cat > /mnt/user-data << 'EOF'
#cloud-config
hostname: mypi
users:
  - name: pi
    groups: users,adm,dialout,audio,netdev,video,plugdev,games,input,gpio,spi,i2c,render,sudo
    shell: /bin/bash
    lock_passwd: false
    plain_text_passwd: mypassword
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3... user@host
    sudo: ALL=(ALL) NOPASSWD:ALL
rpi:
  spi: true
  i2c: true
enable_ssh: true
timezone: Asia/Taipei
EOF

cat > /mnt/network-config << 'EOF'
network:
  version: 2
  wifis:
    renderer: NetworkManager
    wlan0:
      dhcp4: true
      regulatory-domain: "TW"
      access-points:
        "MyWiFi":
          password: "mypassword"
      optional: true
EOF

cat > /mnt/meta-data << 'EOF'
instance-id: mypi-001
EOF

umount /mnt
```

cloud-init 在首次開機處理完畢後，會刪除 `user-data` 與 `network-config`[^gosd-provisioning]。

### 5.2 Bookworm 世代的手動替代方案：`custom.toml`

Bookworm 世代（尚未導入 cloud-init）可在開機分割區放置 `/boot/custom.toml`，由 `firstboot` 初始化腳本偵測並套用[^sysmods][^lpenz-customtoml]：

```toml
config_version = 1
[system]
hostname = "raspberrypi"
[user]
name = "rpi"
password = "$5$..."
password_encrypted = true
[ssh]
enabled = true
password_authentication = false
authorized_keys = [ "ssh-rsa ..." ]
[wlan]
ssid = "mywifi"
password = "..."
password_encrypted = true
country = "GB"
[locale]
keymap = "gb"
timezone = "Europe/London"
```

`firstboot` 中的關鍵程式碼為[^sysmods]：

```bash
if [ -f "/boot/custom.toml" ]; then
    apply_custom "/boot/custom.toml"
fi
```

`apply_custom` 會呼叫 Python3 腳本 `init_config` 解析 TOML，再轉譯為 `imager_custom` 呼叫[^sysmods]。

**限制**：`custom.toml` **不支援靜態 IP**（僅 DHCP），也**無法**設定 I2C／SPI／serial 介面[^gosd-provisioning]。且此機制**不適用於 Trixie 之後**（僅 cloud-init 檔案有效）[^gosd-provisioning]。

### 5.3 機制對照：`firstrun.sh` 與 cloud-init

Bookworm 世代使用 `firstrun.sh`：透過在 `cmdline.txt` 附加 `systemd.run=/boot/firstrun.sh systemd.run_success_action=reboot systemd.unit=kernel-command-line.target`，交由 systemd 的 `systemd-run-generator` 在開機時執行；腳本會呼叫 `/usr/lib/raspberrypi-sys-mods/imager_custom` 套用主機名稱、SSH、Wi-Fi 等設定，執行完刪除自身並移除 `cmdline.txt` 中的 token，然後重開機[^gosd-provisioning]。

Trixie 之後則改在 `cmdline.txt` 附加 `ds=nocloud;i=<instance-id>`，告訴 cloud-init 的 NoCloud datasource 去哪裡讀取設定檔[^gosd-provisioning]。

```mermaid
flowchart TD
    A["開機分割區"] --> B{"OS 世代"}
    B -->|"Bullseye 及更早"| C["ssh + wpa_supplicant.conf"]
    B -->|"Bookworm"| D["firstrun.sh<br/>或 custom.toml"]
    B -->|"Trixie 之後"| E["cloud-init<br/>user-data / network-config / meta-data"]
    C --> F["systemd / dhcpcd"]
    D --> G["systemd-run-generator<br/>imager_custom"]
    E --> H["cloud-init → Netplan<br/>→ NetworkManager"]
```

---

## 6. 方法四：`rpi-imager-cli` 命令列自動化

Imager 2.x 提供 CLI 模式，適合伺服器、自動化與 Raspberry Pi OS Lite 環境[^rpi-imager-cli-src][^rpi-imager-debian-control]。

### 6.1 兩種執行方式

- **GUI 版本加 `--cli`**：`sudo rpi-imager --cli <src> <dst>`
- **獨立的 CLI 套件**：`sudo rpi-imager-cli <src> <dst>`（不需要也不接受 `--cli`）

Debian 打包定義了三個互斥套件：`rpi-imager`（桌面 GUI）、`rpi-imager-embedded`（嵌入式）、`rpi-imager-cli`（純命令列，僅依賴 Qt Core）。官方對 `rpi-imager-cli` 的描述為：「用於建立 Raspberry Pi 開機媒體的命令列工具。無 GUI 元件，僅 CLI 模式。相依性極少（僅 Qt Core）。非常適合 headless 伺服器、自動化與 Raspberry Pi OS Lite。套件更小、記憶體足跡更低。」[^rpi-imager-debian-control]

### 6.2 CLI 選項（依 `src/cli.cpp`）[^rpi-imager-cli-src]

| 旗標 | 說明 |
|---|---|
| `--cli` | 僅 GUI 版本需要，切換至命令列模式 |
| `--disable-verify` | 停用寫入後的映像檔驗證 |
| `--enable-writing-system-drives` | 允許寫入系統磁碟（危險，僅在確知後果時使用） |
| `--sha256 <hash>` | 指定映像檔預期的 SHA-256 雜湊 |
| `--cache-file <file>` | 自訂快取檔路徑（**需搭配 `--sha256`**） |
| `--first-run-script <file>` | 注入 `firstrun.sh`（systemd 首次開機法） |
| `--cloudinit-userdata <file>` | 注入 cloud-init `user-data` |
| `--cloudinit-networkconfig <file>` | 注入 cloud-init `network-config` |
| `--disable-eject` | 停用驗證後自動退出媒體 |
| `--debug` / `--quiet` | 除錯輸出／僅在錯誤時輸出 |
| `--log-file <path>` | 輸出記錄至檔案 |
| `--secure-boot-key <key>` | 用於安全開機簽署的 RSA 私鑰（PEM） |

位置參數為 `src`（映像檔路徑或 URL）與 `dst`（目標裝置，如 `/dev/sda`）[^rpi-imager-cli-src]。

初始化格式採自動偵測：只要提供 `--cloudinit-userdata` 或 `--cloudinit-networkconfig` 任一，即使用 **cloud-init** 方式；否則預設為 **systemd**（firstrun.sh）方式[^rpi-imager-cli-src]。

### 6.3 範例

```bash
# Trixie / cloud-init 映像
sudo rpi-imager --cli \
  --cloudinit-userdata=./user-data \
  --cloudinit-networkconfig=./network-config \
  raspios-trixie-arm64-lite.img.xz \
  /dev/sdb

# Bookworm / legacy 映像
sudo rpi-imager --cli \
  --first-run-script=./firstrun.sh \
  raspios-bookworm-arm64-lite.img.xz \
  /dev/sdb
```

**已知問題**：`--cloudinit-userdata` / `--cloudinit-networkconfig` 在 Imager 2.0.0–2.0.2 的 CLI 模式下失效（缺少 `init_format`），已於 **2.0.3+** 修正[^rpi-imager-issue1385]。

---

## 7. 方法五：USB Gadget 模式（SSH over USB）

對於沒有 Ethernet 埠、也不方便先設好 Wi-Fi 的情境（特別是 Pi Zero 系列），可讓 Pi 透過 USB 線模擬成一張 USB 網路卡。官方已將此功能產品化：`rpi-usb-gadget` 套件自 Raspberry Pi OS Trixie（2025-10-20 之後的映像）起預設包含[^rpi-usb-gadget-news][^rpi-usb-gadget-repo]。該 GitHub 專案約有 **314** 顆星，最新版本 v1.0.6（2026-10-16）[^rpi-usb-gadget-repo]。

### 7.1 支援的埠位[^rpi-usb-gadget-news]

| 板子 | 使用的埠 |
|---|---|
| Raspberry Pi 4 Model B | USB-C 埠 |
| Raspberry Pi 5 | USB-C 埠 |
| Pi Zero / Zero W / Zero 2 W | 最靠近 HDMI 的 micro-USB 埠（**不是** PWR IN） |
| Pi 500 / 500+ | USB-C 埠 |

Pi 3B／3B+ **不支援** gadget 模式（因為其 USB 埠經過 hub 晶片）[^adafruit-gadget]。

### 7.2 啟用方式

**使用 Imager**：客製化 → **Interfaces & Features** → 開啟 **Enable USB Gadget Mode**[^rpi-imager-custom]。

**使用 cloud-init**：在 `boot/user-data` 加入[^rpi-usb-gadget-news]：

```yaml
rpi:
  enable_usb_gadget: true
enable_ssh: true
```

**既有系統**[^rpi-usb-gadget-repo]：

```bash
sudo apt update
sudo apt install rpi-usb-gadget
sudo rpi-usb-gadget on
sudo reboot
```

套件會自動協商：對 Windows 主機使用 **RNDIS**、對 macOS／Linux 使用 **CDC-ECM**；預設 SHARED 模式 IP 為 `10.12.194.1/28`（Pi 對主機提供 DHCP／NAT），若偵測到主機 ICS 則自動切換為 CLIENT 模式[^rpi-usb-gadget-repo]。

### 7.3 傳統手動做法（適用所有世代）

1. 在開機分割區的 `config.txt` **檔尾**加入[^adafruit-gadget]：

```
dtoverlay=dwc2
```

2. 在 `cmdline.txt` 中，於 `rootwait` 之後加入（**必須維持單行，不得換行**）[^adafruit-gadget]：

```
modules-load=dwc2,g_ether
```

3. 建立空的 `ssh` 檔（或使用 Imager 客製化開啟 SSH）[^adafruit-gadget]。

完整 `cmdline.txt` 範例[^adafruit-gadget]：

```
console=serial0,115200 console=tty1 root=PARTUUID=738a4d67-02 rootfstype=ext4 fsck.repair=yes rootwait modules-load=dwc2,g_ether
```

### 7.4 主機端連線

```bash
# Linux / macOS
ssh pi@raspberrypi.local
ssh pi@10.12.194.1        # rpi-usb-gadget SHARED 模式
```

Windows 需安裝 RNDIS 驅動（可自 `rpi-usb-gadget` releases 取得 `rpi-usb-gadget-driver-setup.exe`），並安裝 Bonjour 以解析 `raspberrypi.local`[^rpi-usb-gadget-repo]。

### 7.5 注意事項

- **線材**：必須是可傳輸資料的 USB 線，充電線無效[^adafruit-gadget]。
- **供電**：USB 資料埠同時供電；部分筆電埠電流不足會導致重開機或斷線，必要時使用帶電源的 USB hub[^rpi-usb-gadget-news]。
- **埠位功能改變**：啟用 gadget 模式後，該 USB 埠**不能再當作 host 使用**（無法接鍵盤、滑鼠、儲存裝置）[^rpi-usb-gadget-news]。
- **MAC 位址**：不設定時每次開機為隨機 MAC，可能造成主機端網路設定檔混亂；可在 Pi 上建立 `/etc/modprobe.d/g_ether.conf` 固定之[^adafruit-gadget-tweaks]：

```
options g_ether host_addr=02:dc:c8:00:00:01 dev_addr=02:dc:c8:00:00:02
```

部分 macOS 主機還需加上 `use_eem=0`[^adafruit-gadget-tweaks]。

---

## 8. 方法六：序列埠 Console（UART）

當網路完全不可用時，序列埠 console 是最後手段。

### 8.1 一般機型（GPIO 14/15）

在 `/boot/firmware/config.txt`（舊版為 `/boot/config.txt`）加入[^jeffgeerling-uart][^raspberrytips-uart]：

```
enable_uart=1
```

接線（Pi 端為 **3.3V 邏輯**，接 5V 會損壞 GPIO）[^jeffgeerling-uart]：

| 功能 | GPIO | 實體腳位 |
|---|---|---|
| TXD | GPIO 14 | Pin 8 |
| RXD | GPIO 15 | Pin 10 |
| GND | — | Pin 6（或任一 GND） |

USB-to-TTL 轉接線接法（交叉：轉接器的 TX 接 Pi 的 RX）[^raspberrytips-uart]：

| 線色 | 功能 | 接到 Pi |
|---|---|---|
| 紅 | 5V | **不要接**，Pi 另外供電 |
| 黑 | GND | Pin 6 |
| 白 | RXD（轉接器接收） | Pin 8（GPIO 14 TXD） |
| 綠 | TXD（轉接器發送） | Pin 10（GPIO 15 RXD） |

連線鮑率為 **115200**[^jeffgeerling-uart]：

```bash
screen /dev/ttyUSB0 115200
minicom -b 115200 -D /dev/ttyUSB0
```

`raspi-config` 亦可設定：**3 Interface Options → I6 Serial Port**，會詢問「是否要透過序列埠提供 login shell」與「是否啟用序列埠硬體」[^raspberrytips-uart]。

若 UART 要用於自有專案而非登入 shell，需從 `cmdline.txt` 移除 `console=serial0,115200`（檔案仍須維持單行）[^raspberrytips-uart]。

### 8.2 Raspberry Pi 5：專用 3-pin Debug 連接器

Pi 5 的 UART 架構與前代不同[^rpi-debug-spec][^rpi-doc-issue-3239]：

- **不應**使用 `enable_uart=1`；改用 `dtparam=uart0=on` 以啟用 GPIO 14/15 上的 UART0。
- GPIO 排針上的 UART 為 `/dev/ttyAMA0`。
- Linux console 預設位於 **3-pin debug 連接器**（JST SH 1.0mm），裝置節點為 **`/dev/ttyAMA10`**，且 `/dev/serial0` 在 Pi 5 上指向 debug 連接器而非 GPIO 排針。
- 因此 Pi 5 不需修改 `cmdline.txt` 即可取得序列 console。

Debug 連接器腳位[^rpi-debug-spec]：

| 腳位 | 訊號 | 連接到轉接器 |
|---|---|---|
| 1 | GND | GND |
| 2 | TX | 轉接器 RX |
| 3 | RX | 轉接器 TX |

**切勿**把轉接器的 VCC/5V 接到 debug 連接器，該連接器不供電也不接受供電[^rpi-debug-spec]。

官方工程師說明：

> Pi 5 改變了這點，把 3-pin debug 排針上的 UART 作為 `serial0` 的預設，即 `/dev/ttyAMA10`。[^rpi-doc-issue-3239]

---

## 9. 首次開機後：找到 Pi 並登入

### 9.1 mDNS（`hostname.local`）

Raspberry Pi OS 內建 **Avahi** 守護程式實作 **mDNS**，因此可用主機名稱加 `.local` 連線，不需知道 IP[^rpi-imager-custom][^raspberrytips-findip]：

```bash
ssh username@raspberrypi.local
```

官方對主機名稱的說明：

> 其他裝置能否用此主機名稱找到你的 Raspberry Pi，取決於作業系統。Raspberry Pi OS 使用 mDNS 向網路廣播主機名稱，並在請求 IP 時一併送給路由器。當你將 Raspberry Pi 連上網路後，同網路上的其他裝置可用 `<hostname>.local`，若路由器支援亦可用 `<hostname>.lan` 與其通訊。[^rpi-imager-custom]

Linux／macOS 原生支援；Windows 10/11 亦支援 mDNS，若無法解析則改用路由器的 DHCP 清單[^raspberrytips-findip]。

### 9.2 路由器 DHCP 用戶端清單（最可靠）

登入路由器管理介面查看已連線裝置／DHCP 租約清單，尋找主機名稱（預設為 `raspberrypi`）。多數路由器也可**保留靜態 IP**，建議設定之[^raspberrytips-findip]。

### 9.3 `nmap` 掃描

```bash
sudo apt install nmap
sudo nmap -sn 192.168.1.0/24
```

`-sn` 為僅 ping 掃描（不掃埠）。需使用 `sudo` 才能啟用 ARP 掃描，藉此顯示 MAC 位址與廠商名稱；Raspberry Pi 會顯示為 `Raspberry Pi Trading`（Pi 4/5）或 `Raspberry Pi Foundation`（較舊型號）。不加 `sudo` 時 nmap 只探測 80/443 埠，不會顯示廠商名稱[^raspberrytips-findip]。

### 9.4 其他方式

- 手機 App：**Fing**、**Wifiman** 掃描區網[^raspberrytips-findip]。
- 直接 ping：`ping raspberrypi.local`（Windows 用 `ping /4 raspberrypi.local` 強制 IPv4）[^raspberrytips-findip]。

### 9.5 預設帳號的變遷（重要）

| 時期 | 使用者名稱 | 密碼 |
|---|---|---|
| 舊版（2023 之前） | `pi` | `raspberry` |
| 現行 Raspberry Pi OS | **無預設帳號**，須自行建立 | 自行設定 |

自 2022 年 4 月起，Raspberry Pi OS 不再提供預設 `pi`／`raspberry` 帳號；SSH 亦**預設為關閉**，必須明確啟用（透過 Imager、放置空的 `ssh` 檔，或開機後執行 `sudo systemctl enable ssh`）[^raspberrytips-ssh][^rpi-headless]。

---

## 10. 遠端存取選項

### 10.1 SSH

首次開機時，SSH 是 headless 裝置可用的遠端存取方式之一[^rpi-headless]。建議使用公鑰驗證而非密碼驗證，Imager 可直接匯入公鑰或從 GitHub 匯入[^rpi-imager-custom]。

### 10.2 VNC

首次開機後可使用 VNC 進行遠端桌面存取，但**VNC 與 Raspberry Pi OS Lite 版本不相容**[^rpi-headless]。

### 10.3 Raspberry Pi Connect

官方提供的瀏覽器遠端存取服務，使用 WebRTC 建立點對點加密通道，**不需開埠、不需 VPN、不需動態 DNS**，可穿越 NAT 與嚴格防火牆[^rpi-connect]。

| 功能 | 需求 |
|---|---|
| **Remote Shell** | 所有 Raspberry Pi 型號皆可，包含 Pi 1；Raspberry Pi OS **Lite** 亦可[^rpi-connect] |
| **Screen Sharing** | Raspberry Pi OS **Desktop**、64 位元；需要 **Wayland**（不支援 X11）；官方支援 Pi 4、Pi 400、Pi 5[^rpi-connect] |

安裝與啟用[^rpi-connect]：

```bash
# Desktop
sudo apt install rpi-connect
# Lite（僅 remote shell）
sudo apt install rpi-connect-lite

rpi-connect on
rpi-connect signin        # 依指示開啟瀏覽器以 Raspberry Pi ID 登入
loginctl enable-linger    # headless / Lite 系統必須，否則重開機後使用者服務不會啟動
```

管理指令[^rpi-connect]：

| 指令 | 用途 |
|---|---|
| `rpi-connect status` | 檢查是否執行中 |
| `rpi-connect on` / `off` | 啟用／停用 |
| `rpi-connect signin` / `signout` | 連結／解除連結帳號 |
| `rpi-connect doctor` | 執行診斷 |
| `loginctl enable-linger` | headless 系統啟用使用者常駐服務 |

**限制**[^rpi-connect]：

- 無內建檔案傳輸功能（需另用 `scp`／`rsync`）。
- Screen Sharing 一次僅顯示單一輸出，多螢幕僅能看到其中一個。
- Screen Sharing 需要 Wayland，X11 桌面只能使用 Remote Shell。
- 官方支援 Screen Sharing 的硬體限 Pi 4／400／5。

**安全建議**：Connect 採端對端加密，但裝置連結時會寄發通知郵件；由於任何取得你 Raspberry Pi 帳號的人都能存取所有已連結的 Pi（若啟用 OTA 更可以 root 執行腳本），強烈建議在 `id.raspberrypi.com` 啟用兩階段驗證[^rpi-connect]。

---

## 11. 各世代能力對照表

| 方法 | Bullseye 及更早 | Bookworm | Trixie（2025-11-24+） | 支援靜態 IP | 可設 I2C/SPI | 需要 GUI |
|---|---|---|---|---|---|---|
| 開機分割區放 `custom.toml` | ❌ | ✅ | ❌ | ❌ | ❌ | 否 |
| 開機分割區放 `user-data` + `network-config` | ❌（除非另裝 cloud-init） | ❌ | ✅ | ✅ | ✅ | 否 |
| `rpi-imager --cli --first-run-script` | ✅ | ✅ | ❌ | 由腳本決定 | 由腳本決定 | 否 |
| `rpi-imager --cli --cloudinit-*` | ❌ | ❌ | ✅ | ✅ | ✅ | 否 |
| Raspberry Pi Imager GUI | ✅ | ✅ | ✅（需 Imager 2.x） | ✅ | ✅ | 是 |
| `ssh` + `wpa_supplicant.conf` | ✅ | ❌ | ❌ | ❌ | ❌ | 否 |
| `ssh` + `userconf.txt` | ✅ | ✅（僅 SSH） | ✅（僅 SSH） | ❌ | ❌ | 否 |
| USB Gadget | 手動 | 手動 | 內建套件 | ✅（可設） | — | 否 |
| 序列埠 Console | ✅ | ✅ | ✅ | — | — | 否 |

資料來源彙整自[^gosd-provisioning][^rpi-cloudinit][^rpi-headless]。

---

## 12. 常見錯誤與疑難排解

### 12.1 找不到裝置

1. 確認 Pi 已正確接電並開機（首次開機可能耗時 2–7 分鐘，且可能自行重開機一次以擴充檔案系統）[^adafruit-gadget]。
2. 確認 `hostname.local` 可解析（`systemctl status avahi-daemon`）[^raspberrytips-findip]。
3. 檢查路由器 DHCP 清單[^raspberrytips-findip]。
4. 使用 `sudo nmap -sn <子網路>/24`[^raspberrytips-findip]。

### 12.2 Wi-Fi 沒連上（Bookworm 之後最常見）

- **根因**：Bookworm 之後改用 **NetworkManager**，系統不再讀取放在開機分割區的 `wpa_supplicant.conf`[^rpi-headless][^se-wpa]。
- **解法**：使用 Imager 設定 Wi-Fi（Trixie 之後會產生 cloud-init `network-config`），或先接 Ethernet 登入後再以 `nmcli`／`nmtui` 設定[^se-wpa][^rpi-cloudinit]。

### 12.3 SSH 連不上

- SSH **預設關閉**，必須明確啟用[^raspberrytips-ssh]。
- 只有空的 `ssh` 檔而沒有 `userconf.txt` 或 Imager 建立的使用者時，**沒有帳號可以登入**[^rpi-headless]。
- 空的 `ssh` 檔在首次開機成功啟用 SSH 後會被刪除，這是預期行為[^morph-userconf]。

### 12.4 `userconf.txt` 被忽略

- 檔名被 Windows 隱藏副檔名影響而變成 `userconf.txt.txt`；Pi 會將其改名為 `failed_userconf.txt` 並寫入錯誤原因[^morph-userconf]。
- 產生雜湊時使用雙引號導致 `$` 被 shell 展開，雜湊被破壞；應使用單引號[^morph-userconf]。

### 12.5 舊版 Imager 無法客製化新映像

Imager 1.9.x 及更早**無法**正確客製化 Trixie 映像檔，因為不認識 `cloudinit-rpi` 格式；請升級至 Imager 2.0.3 以上[^rpi-cloudinit][^rpi-imager-issue1385]。

### 12.6 USB Gadget 相關

檢查清單[^adafruit-gadget][^adafruit-gadget-tweaks]：

1. 是否插在正確的 USB 埠（資料埠，非 PWR）？
2. 線材是否為資料線而非充電線？
3. 主機的裝置管理員／網路設定是否出現該介面？
4. Windows 是否正確安裝 RNDIS 驅動？
5. `config.txt` 是否有 `dtoverlay=dwc2`？`cmdline.txt` 是否在 `rootwait` 之後有 `modules-load=dwc2,g_ether`（單行）？
6. 是否已啟用 SSH？

### 12.7 序列埠無輸出

- 確認轉接器為 **3.3V** 邏輯（5V 會損壞 GPIO）[^raspberrytips-uart]。
- 確認鮑率為 115200[^jeffgeerling-uart]。
- Pi 5 應使用 debug 連接器（`/dev/ttyAMA10`）而非 GPIO 排針[^rpi-debug-spec][^rpi-doc-issue-3239]。
- 若存取序列埠出現「Permission denied」，將使用者加入 `dialout` 群組：`sudo usermod -a -G dialout $USER`[^raspberrytips-uart]。

---

## 13. 安全建議

1. **使用公鑰驗證取代密碼驗證**：Imager 的 SSH 子分頁可匯入公鑰或從 GitHub 匯入[^rpi-imager-custom]。
2. **不要使用預設帳密**：現行 Raspberry Pi OS 已無預設帳號，切勿在舊映像上沿用 `pi`／`raspberry`[^raspberrytips-ssh]。
3. **啟用 Raspberry Pi 帳號的兩階段驗證**：一旦帳號被盜，攻擊者可存取所有已連結的 Pi；若啟用 OTA 更可 root 執行腳本[^rpi-connect]。
4. **避免以 `--enable-writing-system-drives` 誤寫系統磁碟**：官方明言僅在確知後果時使用[^rpi-imager-cli-src]。
5. **妥善保存 `user-data` 中的明文密碼**：cloud-init 範例使用 `plain_text_passwd`，該檔案在寫入時會短暫存在於開機分割區；建議改用雜湊或 SSH 公鑰[^gosd-provisioning]。

---

## 14. 建議路徑（決策樹）

```mermaid
flowchart TD
    A["要無螢幕安裝 Raspberry Pi"] --> B{"有另一台電腦<br/>可執行 Imager？"}
    B -->|是| C["方法一：Imager GUI<br/>設定 hostname / user / Wi-Fi / SSH<br/>（官方推薦）"]
    B -->|否，需自動化| D["方法四：rpi-imager-cli<br/>注入 user-data / network-config"]
    B -->|完全不想用 Imager| E{"OS 世代"}
    E -->|Trixie 之後| F["方法三：手動放 cloud-init 三檔"]
    E -->|Bookworm| G["放 ssh + userconf.txt<br/>先靠 Ethernet 上線"]
    A --> H{"沒有 Ethernet<br/>也不方便設 Wi-Fi？"}
    H -->|是，且為 Zero / Pi 4 / Pi 5| I["方法五：USB Gadget<br/>ssh over USB"]
    H -->|網路完全不可用| J["方法六：序列埠 Console"]
```

---

## 15. 來源批判性反思

- **官方文件為主要依據**：本報告的步驟與限制條件優先採用 Raspberry Pi 官方文件與官方新聞稿[^rpi-headless][^rpi-imager-custom][^rpi-cloudinit]，其權威性最高且隨版本更新。
- **官方文件對「legacy 仍可用」的措辭需保留**：官方新聞稿稱 legacy `firstrun.sh` 方法「仍然可用」，但社群指出映像檔本身已不再附帶 `firstrun.sh`，且 Imager 1.x 無法套用客製化到新格式；因此「仍可用」僅適用於較舊的映像檔[^rpi-cloudinit][^gosd-provisioning]。
- **社群來源用於補充實作細節**：`custom.toml` 的 TOML 結構、`firstboot` 腳本邏輯、`userconf.txt` 的失敗行為等，主要來自社群文件與原始碼倉庫[^lpenz-customtoml][^sysmods][^morph-userconf]，這些細節未見於官方教學文件，但可與原始碼相互印證，可信度較高。
- **部分第三方教學已過時**：大量既有教學仍教導 `wpa_supplicant.conf` 方法，該方法自 Bookworm 起失效[^rpi-headless][^se-wpa]。閱讀此類教學時務必先確認其發布日期與對應的 Raspberry Pi OS 世代。
- **時效性風險**：Raspberry Pi OS 從 Bookworm 到 Trixie 的機制變動幅度很大（NetworkManager、Netplan、cloud-init），本報告內容以 **2026-12-05** 前可查得的資料為準；未來版本可能再次變更首次開機機制。
- **專案熱度參考**：`rpi-imager`（約 2,700 星）、`rpi-usb-gadget`（314 星）、`RPi-Distro/raspberrypi-sys-mods`（115 星）皆為官方組織維護，星數雖不算極高，但屬官方第一方專案，維護活躍且為預設安裝元件，故具高度可信度[^rpi-imager-repo][^rpi-usb-gadget-repo][^sysmods]。`rpi-connect` 客戶端並無公開 GitHub 倉庫（查詢該路徑回傳 404），因此無法提供星數[^rpi-connect-repo-404]。

---

## 參考文獻

[^rpi-headless]: Raspberry Pi. (n.d.). *Setting up your Raspberry Pi* [Documentation source]. Retrieved 2026-12-05, from https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/getting-started/setting-up.adoc

[^rpi-imager-custom]: Raspberry Pi. (n.d.). *Raspberry Pi Imager — OS customisation* [Documentation source]. Retrieved 2026-12-05, from https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/imager/os-customisation.adoc

[^rpi-cloudinit]: Raspberry Pi. (2025, November 24). *Cloud-init on Raspberry Pi OS*. Retrieved 2026-12-05, from https://www.raspberrypi.com/news/cloud-init-on-raspberry-pi-os/

[^rpi-usb-gadget-news]: Raspberry Pi. (2025). *USB gadget mode in Raspberry Pi OS — SSH over USB*. Retrieved 2026-12-05, from https://www.raspberrypi.com/news/usb-gadget-mode-in-raspberry-pi-os-ssh-over-usb/

[^rpi-usb-gadget-repo]: Raspberry Pi. (2026). *rpi-usb-gadget* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/raspberrypi/rpi-usb-gadget

[^rpi-imager-repo]: Raspberry Pi. (2026). *rpi-imager* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/raspberrypi/rpi-imager

[^rpi-imager-release]: Raspberry Pi. (2026, October 8). *rpi-imager v2.0.12* [Software release]. GitHub. Retrieved 2026-12-05, from https://github.com/raspberrypi/rpi-imager/releases/tag/v2.0.12

[^rpi-imager-cli-src]: Raspberry Pi. (2026). *src/cli.cpp (rpi-imager v2.0.12)* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/raspberrypi/rpi-imager/blob/v2.0.12/src/cli.cpp

[^rpi-imager-debian-control]: Raspberry Pi. (2026). *debian/control (rpi-imager)* [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/raspberrypi/rpi-imager/blob/main/debian/control

[^rpi-imager-issue1385]: Raspberry Pi. (2026). *Issue #1385: cloud-init CLI options not working* [Issue tracker]. GitHub. Retrieved 2026-12-05, from https://github.com/raspberrypi/rpi-imager/issues/1385

[^rpi-os-downloads]: Raspberry Pi. (2026). *Operating system images*. Retrieved 2026-12-05, from https://www.raspberrypi.com/software/operating-systems/

[^sysmods]: RPi-Distro. (2026). *raspberrypi-sys-mods* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/RPi-Distro/raspberrypi-sys-mods

[^rpi-connect]: Raspberry Pi. (n.d.). *Raspberry Pi Connect* [Documentation source]. Retrieved 2026-12-05, from https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/remote-access/raspberry-pi-connect.adoc

[^rpi-connect-repo-404]: Raspberry Pi. (2026). *github.com/raspberrypi/rpi-connect* [HTTP 404 — no public repository]. Retrieved 2026-12-05, from https://github.com/raspberrypi/rpi-connect

[^rpi-debug-spec]: Raspberry Pi. (2023). *Debug connector specification* (RP-008189-DS). Retrieved 2026-12-05, from https://pip.raspberrypi.com/documents/RP-008189-DS-debug-connector-specification.pdf

[^rpi-doc-issue-3239]: Raspberry Pi. (2026). *Issue #3239: serial0 on Raspberry Pi 5* [Issue tracker]. GitHub. Retrieved 2026-12-05, from https://github.com/raspberrypi/documentation/issues/3239

[^se-wpa]: Raspberry Pi Stack Exchange. (2024). *Headless Wi-Fi setup without the RPi Imager: bootfs/wpa_supplicant.conf not supported* [Online forum]. Retrieved 2026-12-05, from https://raspberrypi.stackexchange.com/questions/144850/

[^se-bookworm-net]: Raspberry Pi Stack Exchange. (2024). *How do I set up networking on Raspberry Pi OS Bookworm or later?* [Online forum]. Retrieved 2026-12-05, from https://raspberrypi.stackexchange.com/questions/145593/

[^lpenz-customtoml]: Lpenz. (2025). *custom.toml example for Raspberry Pi OS* [Gist]. GitHub. Retrieved 2026-12-05, from https://gist.github.com/lpenz/ef21bb38a7aa12ebde17fa719a8546b5

[^gosd-provisioning]: Jphastings. (2026). *Provisioning formats* [Source code documentation]. GitHub. Retrieved 2026-12-05, from https://github.com/jphastings/gosd/blob/main/docs/provisioning-formats.md

[^morph-userconf]: Morph. (2023, November 25). *Raspberry Pi headless SSH*. Retrieved 2026-12-05, from https://morph.sh/posts/2023-11-25-raspberry-pi-headless-ssh/

[^adafruit-gadget]: Adafruit. (n.d.). *Turning your Raspberry Pi Zero into a USB gadget — Ethernet gadget*. Retrieved 2026-12-05, from https://learn.adafruit.com/turning-your-raspberry-pi-zero-into-a-usb-gadget/ethernet-gadget

[^adafruit-gadget-tweaks]: Adafruit. (n.d.). *Turning your Raspberry Pi Zero into a USB gadget — Ethernet tweaks*. Retrieved 2026-12-05, from https://learn.adafruit.com/turning-your-raspberry-pi-zero-into-a-usb-gadget/ethernet-tweaks

[^jeffgeerling-uart]: Geerling, J. (2021). *Attaching to Raspberry Pi's serial console (UART) for debugging*. Retrieved 2026-12-05, from https://www.jeffgeerling.com/blog/2021/attaching-raspberry-pis-serial-console-uart-debugging/

[^raspberrytips-uart]: RaspberryTips. (n.d.). *Enable UART on Raspberry Pi*. Retrieved 2026-12-05, from https://raspberry.tips/en/raspberrypi-tutorials/enable-uart-raspberry-pi

[^raspberrytips-findip]: RaspberryTips. (2026). *Find Raspberry Pi IP address — 6 easy methods*. Retrieved 2026-12-05, from https://raspberry.tips/en/raspberrypi-tutorials/find-raspberry-pi-ip-address-update-2026-6-easy-methods

[^raspberrytips-headless]: RaspberryTips. (n.d.). *Raspberry Pi headless setup*. Retrieved 2026-12-05, from https://raspberrytips.com/raspberry-pi-headless-setup/

[^raspberrytips-ssh]: RaspberryTips. (n.d.). *Raspberry Pi SSH password and login info*. Retrieved 2026-12-05, from https://raspberrytips.com/ssh-password-raspberry-pi/

[^linuxcommandlibrary-man]: Linux Command Library. (2026). *rpi-imager man page*. Retrieved 2026-12-05, from https://linuxcommandlibrary.com/man/rpi-imager
