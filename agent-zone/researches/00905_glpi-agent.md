# GLPI Agent 研究報告

## 摘要

GLPI Agent 是一套開源、通用的 IT 資產管理代理程式 (agent)，主要用於自動蒐集電腦、印表機、網路設備與其他周邊裝置的軟硬體資訊，並將結果回報給 GLPI 資產管理平台[^ghrepo][^official]。它以 Perl 撰寫，採用 GNU GPL v2 授權，是已停止維護的 FusionInventory Agent 的後繼專案[^readthedocs][^ghrepo]。

本報告說明其功能、任務架構、與 GLPI／FusionInventory 的關係、支援平台、安裝方式與專案現況。

## 這是什麼

GLPI Agent 由 GitHub 上的 `glpi-project` 組織維護，官方描述為：「GLPI Agent 是一個通用的管理代理程式。它可以依自身的執行計畫，或代表作為控制點的 GLPI 伺服器，執行特定數量的任務。」[^ghrepo]

其核心目的在於「盤點 IT 資產」(inventory your IT park)：在電腦與其他裝置上安裝代理程式後，即可自動蒐集盤點與狀態資料，無須人工介入，資料再饋入 GLPI 集中管理[^official]。

## 主要任務 (Tasks)

代理程式的功能以「任務」為單位組織，可依執行計畫自動排程或由伺服器觸發[^readthedocs][^ghrepo]：

| 任務 | 說明 |
|---|---|
| Inventory | 本機硬體與軟體盤點，涵蓋 CPU、記憶體、儲存、BIOS、網路、軟體、作業系統、視訊、USB、虛擬機、印表機等；支援增量盤點，輸出 XML 或 JSON[^readthedocs_install] |
| Remote Inventory | 免代理盤點遠端主機，Unix/Linux 用 SSH、Windows 用 WinRM，遠端帳號需具管理員權限，可設定並行 worker 數 (`--remote-workers`)[^readthedocs_install] |
| Network Discovery | 以 ARP 表、ICMP ping、NetBIOS、SNMP 探索 IP 網路上的設備，探索結果回報 GLPI 以匯入資產清單[^readthedocs_install] |
| Network Inventory | 對已知設備進行完整 SNMP 資訊蒐集：印表機的耗材量與列印計數、網路設備的 VLAN 定義、拓撲與埠狀態[^readthedocs_install] |
| Deploy | 軟體與套件部署，支援 P2P 檔案散布（可用 `--no-p2p` 關閉）[^readthedocs_install] |
| Collect | 依 GLPI 蒐集設定，允許伺服器自代理主機蒐集任意資料（檔案、登錄值、WMI 查詢、指令等）[^readthedocs_install] |
| ESX | 對 VMware ESX/ESXi 與 vCenter 進行遠端盤點，使用 SOAP 介面，對應命令列工具 `glpi-esx`[^readthedocs_install] |
| Wake on LAN | 對網路上主機發送 Wake-on-LAN 魔術封包，ethernet 方式需 `Net::Write::Layer2`[^readthedocs_install] |

## 系統需求

- **最低 Perl 版本**：Perl 5.8（`Makefile.PL` 宣告為 `perl_version '5.008'`）。各打包版本（Windows MSI、macOS `.pkg`、Snap、Linux AppImage）皆自帶 Perl，僅由原始碼安裝時才需理會系統 Perl[^readthedocs_install]。
- **核心必要 Perl 模組**：`File::Which`、`LWP::UserAgent`、`Net::IP`、`Text::Template`、`UNIVERSAL::require`、`XML::LibXML`、`Cpanel::JSON::XS`、`YAML::Tiny`、`Memoize`、`Time::HiRes`、`Digest::SHA`、`Data::UUID`、`DateTime`[^readthedocs_install]。
- **選用核心模組**：`Compress::Zlib`（訊息壓縮）、`HTTP::Daemon`（網頁介面）、`IO::Socket::SSL`／`LWP::Protocol::https`（HTTPS）、`Proc::Daemon`／`Proc::PID::File`（daemon 模式，僅 Unix）[^readthedocs_install]。
- **額外系統程式**（依平台與任務而異）：`dmidecode`（BIOS／硬體資料）、`lspci`（PCI 匯流排掃描）、`hdparm`（磁碟資訊）、`get-edid`／`monitor-get-edid-using-vbe`（EDID 資料）、`ssh-keyscan`（主機 SSH 公鑰）、`arp`／`ip neighbor`（網路探索）等[^readthedocs_install]。
- **SNMP v3** 在 Linux 上需 `libcrypt-rijndael-perl`（Debian）或 `perl-Crypt-Rijndael`（RPM）[^readthedocs_install]。

[^readthedocs]: GLPI Agent Documentation. (n.d.). Retrieved 2026-12-12, from https://glpi-agent.readthedocs.io/en/latest/
[^ghrepo]: glpi-project. (n.d.). glpi-agent [Source code]. Retrieved 2026-12-12, from https://github.com/glpi-project/glpi-agent
[^official]: GLPI Project. (n.d.). GLPI Agent. Retrieved 2026-12-12, from https://glpi-project.org/glpi-agent/
[^readthedocs_install]: GLPI Agent Documentation. (n.d.). Installation. Retrieved 2026-12-12, from https://glpi-agent.readthedocs.io/en/latest/installation/

## 內建 HTTP 介面與外掛

代理程式內建一個可插拔的 HTTP 介面，提供多種伺服器外掛模組[^readthedocs]：

- **Inventory Server Plugin**：接收盤點請求（例如來自 DMZ 或網際網路伺服器）
- **Basic Authentication Server Plugin**：為網頁介面提供 HTTP Basic 驗證
- **SSL Server Plugin**：啟用 HTTPS 安全通訊
- **Proxy Server Plugin**：作為代理轉送盤點資料至 GLPI 伺服器（支援代理鏈）
- **Test Server Plugin**：除錯用的測試端點
- **ToolBox Plugin**：遠端管理憑證、IP 範圍、排程、盤點任務與設定檔的網頁介面

## 與 GLPI 及 FusionInventory 的關係

```mermaid
graph LR
    A[裝置<br/>電腦/印表機/網路設備] -->|安裝| B(GLPI Agent)
    B -->|原生盤點協定| C[GLPI 伺服器<br/>v10+]
    B -->|舊版 FusionInventory 協定| D[GLPI 伺服器<br/>v9.5 以下<br/>+ FusionInventory for GLPI 外掛]
    E[FusionInventory Agent<br/>已停止維護] -.fork.-> B
```

- **與 GLPI 的關係**：GLPI Agent 是 GLPI 的官方代理程式，直接與 GLPI 伺服器通訊並自動化資產盤點；GLPI 本身是 GPL-3.0 授權的開源 ITSM/ITAM 軟體包，涵蓋服務台、授權追蹤與軟體稽核等功能[^ghglpi][^readthedocs]。
- **與 FusionInventory 的關係**：GLPI Agent 明確「以 FusionInventory agent 的 fork 為基礎」，運作方式大致相同，但新增了新功能與新協定，並維持與「FusionInventory for GLPI」外掛的相容性[^ghrepo]。
- 著作權沿革：OCS Inventory 貢獻者 (2006–2010) → FusionInventory 團隊 (2010–2019) → Teclib Editions (2011–2021)[^ghrepo]。

```mermaid
graph LR
    A[OCS Inventory<br/>2006-2010] --> B[FusionInventory Team<br/>2010-2019]
    B --> C[Teclib Editions<br/>2011-2021]
    C --> D[glpi-project<br/>GLPI Agent]
```

## 通訊協定與執行模式

代理程式支援兩種協定[^readthedocs]：

- **原生盤點協定 (Native Inventory Protocol)**：GLPI 10 以上的預設協定，伺服器端無須額外外掛。
- **舊版 FusionInventory 協定**：用於 GLPI 9.5 以下，需搭配 FusionInventory for GLPI 外掛。

執行模式有三種[^readthedocs]：

- **Managed mode**：由伺服器排程與控制任務。
- **Half-managed mode**：代理程式自主執行但回報給伺服器。
- **Autonomous mode**：完全獨立，不與伺服器互動。

## 技術細節

- **主要語言**：Perl（佔程式碼絕大多數），另有 Roff、Shell、Smarty、Go 等[^ghrepo]。
- **授權**：GNU GPL v2（GPL-2.0），軟體以 GPLv2+ 條款授權[^ghrepo]。
- **專案數據**：約 532 顆星、127 個 fork[^ghrepo]。
- **主要維護者**：Guillaume Bougard（GitHub: g-bougard）為唯一列出的 active author；發行版本由 github-actions 機器人署名發佈[^ghrepo]。

## 支援平台與安裝方式

提供多種預先打包的安裝檔[^ghrepo]：

支援的作業系統為 Windows、macOS 與 GNU/Linux，官方稱之為「通用多平台代理程式」(generic multi-platform agent)，適用於 UNIX、Linux、Windows 與 MacOSX[^readthedocs_install]。

- **Windows**：64 位元系統（自 v1.8 起；最後一版 32 位元為 1.7.3）。安裝檔內含精簡版 Strawberry Perl 發行環境[^readthedocs_install]。
- **macOS**：以 `.pkg` 安裝（自 v1.19 起最低要求 macOS 10.12），內含自帶的原生 Perl[^readthedocs_install]。
- **GNU/Linux**：RPM 系（Fedora、RHEL/CentOS 等）、DEB 系（Debian、Ubuntu 等），以及任何支援 Snap 的發行版[^readthedocs_install]。

各平台安裝方式整理如下[^readthedocs_install]：

| 平台 | 安裝方式 |
|---|---|
| Windows | MSI 安裝檔（可圖形或 `msiexec /i /quiet` 靜默安裝）、Winget (`winget install glpi-agent`)、VBScript 網路大量部署 (`glpi-agent-deployment.vbs`)、Glpi-Agent Monitor 系統匣工具（MSI 以 `AGENTMONITOR=1` 選用）|
| macOS | `.pkg` 套件（GitHub Releases）、非官方 Homebrew tap (`brew install --cask glpi-agent`)|
| GNU/Linux | Linux Perl installer（自動偵測 RPM/DEB，使用 `dnf`/`yum`/`apt`/`snap`）、AppImage installer、Snap 套件、RPM/DEB 套件、非官方 COPR repo、由原始碼安裝 |
| 通用 | 由原始碼安裝（`perl Makefile.PL && make && make install`，可用 `cpanm .` 管理相依）|

取得管道[^ghrepo]：

1. 官方發行版：GitHub Releases 頁面
2. 開發版：develop 分支的 nightly 建置 (nightly.glpi-project.org/glpi-agent)
3. 完整文件：glpi-agent.readthedocs.io

## 版本現況

最新發行版本為 **v1.21**，發佈於 **2026-10-08**[^ghrepo]。對應安裝檔包含 `GLPI-Agent-1.21-x64.msi`（約 22.2 MB）、`GLPI-Agent-1.21-x64.zip`（約 30.5 MB）、`GLPI-Agent-1.21.tar.gz`（約 6.95 MB）等[^ghrepo]。

## 設定方式

設定以 `key = value` 語法撰寫，存於系統對應的設定檔（Linux 上例如 `/etc/glpi-agent/agent.cfg`）[^readthedocs]。設定分為：

- **一般參數**：伺服器 URL、標籤、日誌、執行模式、HTTP 介面設定
- **任務專屬參數**：各任務的設定（例如網路任務的 SNMP 憑證、ESX 憑證、部署路徑）

ToolBox 外掛可透過網頁介面遠端管理設定檔，命令列選項亦可覆寫設定檔內容[^readthedocs]。

## 來源評析

- **權威性**：主要來源為官方 GitHub 儲存庫、官方文件站 (readthedocs) 與官方網站，屬第一手資料，可信度高。
- **時效性**：發行版本資訊為 2026-10 的 v1.21，屬近期資料；官方網站內容較精簡，部分細節需佐以文件站與儲存庫。
- **偏誤考量**：官方來源對產品優點的描述可能帶有推廣性質，本報告的技術細節（語言、授權、平台）已由儲存庫與 API 中介資料交叉佐證。
- **專案活躍度**：約 532 顆星屬中小型但成熟的開源專案；考量其為 GLPI 生態系官方代理程式，且為 FusionInventory Agent 的正式後繼者，雖星數不高仍具報告價值[^ghrepo]。

[^ghglpi]: glpi-project. (n.d.). glpi [Source code]. Retrieved 2026-12-12, from https://github.com/glpi-project/glpi
