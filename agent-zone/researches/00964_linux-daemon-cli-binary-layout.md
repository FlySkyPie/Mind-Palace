# Linux 服務程式：daemon 與 CLI 該分離成兩個執行檔，還是合併為單一執行檔？

## 摘要

在 Linux 上開發一個常駐服務（daemon）搭配一支命令列工具（CLI）時，實務上主要有兩種檔案佈局（binary layout）：

1. **分離式（separate binaries）**：daemon 與 CLI 是兩個獨立執行檔，例如 `dockerd` 與 `docker`、`containerd` 與 `ctr`、`sshd` 與 `ssh`、`postgres` 與 `psql`。
2. **單一執行檔（single binary）**：同一支執行檔用參數切換角色，例如 `foo --daemon`（跑背景服務）與 `foo status`（下指令）；BusyBox 的 multi-call 模式即為極端形式。

本報告的結論是：**沒有一個放諸四海皆準的「唯一最佳實踐」，但對於「需要長時間常駐、且常常以 root 或專用服務帳號執行」的生產級服務，業界與發行版文件的共識偏向「daemon 與 CLI 分離」**；權威文件（systemd 的 `daemon(7)`）並未強制分離，而是強制要求 daemon 必須支援「前景執行（不自我 daemonize）」以便與服務管理器整合[^daemon7]。真正被明確要求的規則，是**執行檔的命名與部署慣例**（`{name}d`、`/usr/sbin` vs `/usr/bin`），而非是否分離本身。

---

## 一、問題定義

### 1.1 兩個層次要分清楚

這個問題其實混雜了兩個不同層次的決策，必須先拆開：

- **層次 A：daemon 的「自我 daemonize」（double-fork）要不要做？**
- **層次 B：CLI 工具與 daemon 要不要編譯成同一支執行檔？**

`daemon(7)` 只針對層次 A 給出明確指示，對層次 B 則保持沈默[^daemon7]。

### 1.2 名詞

- **daemon（服務程式）**：在背景長時間執行、通常由 init 系統（systemd）啟動的常駐行程，例如 `dockerd`、`sshd`。
- **CLI（命令列工具）**：使用者互動式執行、通常短暫存在、用來向 daemon 下達指令的前端，例如 `docker`、`ssh`。
- **multi-call binary（多重呼叫執行檔）**：同一支執行檔依 `argv[0]`（被呼叫的名稱）或子命令分派到不同功能，BusyBox 為代表[^busybox]。

---

## 二、兩種佈局的形式

### 2.1 分離式執行檔

```mermaid
graph LR
    User["使用者"] -->|執行| CLI["docker (CLI)"]
    CLI -->|"REST API / Unix socket"| Daemon["dockerd (daemon)"]
    Daemon -->|管理| Kernel["Linux kernel / containers"]
```

daemon 與 CLI 是兩個獨立檔案，透過 Unix socket、D-Bus 或 TCP 上的 API 溝通。Docker 官方文件即以 `dockerd` 啟動 daemon、`docker -H unix://...` 由客戶端連線，兩者以 Unix socket 上的 API 溝通[^dockerdaemon]。

### 2.2 單一執行檔

```mermaid
graph LR
    User["使用者"] -->|"foo --daemon"| Bin["foo (單一執行檔)"]
    User -->|"foo status"| Bin
    Bin -->|"argv 判斷模式"| Mode{"模式判斷"}
    Mode -->|daemon 模式| Daemon["背景常駐"]
    Mode -->|CLI 模式| CLIMode["前景下指令"]
```

同一支執行檔以參數（例如 `foo --daemon`）決定要常駐或下指令。`daemon(7)` 建議 daemon 應提供「可透過命令列參數關閉 daemonization」的開關[^daemon7]，這正是單一執行檔能同時扮演角色的基礎。

---

## 三、權威文件怎麼說

### 3.1 systemd `daemon(7)`

`daemon(7)` 是 systemd 專案對「如何撰寫與打包系統 daemon」的官方指南，也是目前最權威的現代參考[^daemon7]。其核心指示：

> 「需要兼容 SysV 系統的 daemon 應實作上述方案。然而，**建議讓此行為可選、並可透過命令列參數設定，以利除錯並簡化與使用 systemd 的系統之整合。**」[^daemon7]

> 「對於開發新式（new-style）daemon，**不需要**實作任何為 SysV daemon 建議的初始化步驟。新式 init 系統（如 systemd）使這些步驟全數多餘。」[^daemon7]

> 「若尚未實作，**為 daemon 加上一個可選的命令列開關以停用 daemonization**。這不僅對在新式 init 系統中使用該 daemon 有用，也能簡化除錯。」[^daemon7]

> 「盡可能依賴服務管理器的功能來限制 daemon 對檔案、服務與其他資源的存取……**依賴 systemd 的權限降級程式碼，而非在 daemon 內自行實作。**」[^daemon7]

**重點解讀**：`daemon(7)` 要求的是「daemon 必須能在前景執行、不自我 daemonize」，並要求把權限降級、資源限制交給 systemd（`systemd.exec(5)`）。它**並未**要求 CLI 與 daemon 必須是同一支或不同支執行檔。換句話說，**「合併 vs 分離」在權威文件中是工程取捨，而非硬性規定**；真正被強制的是「可前景執行」這一件事。

### 3.2 Debian Policy Manual

Debian 政策手冊對命名與檔案位置有明確規範：

- 服務單元（`.service`）在「一個套件提供單一服務」的常見情況下，應與套件同名[^debopersys]。
- 二進位檔位置：daemon 類程式慣例置於 `/usr/sbin`，一般使用者程式置於 `/usr/bin`[^debfiles]。
- 政策手冊的「Daemons」章節（§11.2）本身**極少著墨**於 daemon 與 client 是否應分離，只處理 `/etc/services`、`inetd` 等相容性議題[^debcustom]。

也就是說，**Debian 政策規範的是部署位置與命名，而非是否分離**。但 `sbin`（系統管理員用）與 `bin`（一般使用者用）的分野，本身就暗示 daemon 與面向使用者的 CLI 在慣例上往往分屬不同檔案與路徑[^debfiles]。

### 3.3 LSB（Linux Standard Base）

LSB 的 init script 規格並**未**對 daemon 與 client 是否分離給出指示；它聚焦在 init script 的介面契約（`start`、`stop`、`restart`、`status` 等動作與退出碼）[^daemon7]。`daemon(7)` 亦引用 LSB 的退出碼建議，要求 daemon 主行程回傳正確退出碼以便服務管理器偵測錯誤[^daemon7]。

---

## 四、分離式執行檔：利弊

### 4.1 真實案例

| 專案 | daemon | CLI | 溝通方式 |
|---|---|---|---|
| Docker | `dockerd` | `docker` | Unix socket 上的 REST API[^dockerdaemon] |
| containerd | `containerd` | `ctr` | gRPC over Unix socket[^containerd] |
| PostgreSQL | `postgres` | `psql` | 專有 wire protocol[^pgctl] |
| SSH | `sshd` | `ssh` | SSH protocol |
| systemd | `systemd`（PID 1） | `systemctl` | D-Bus |

### 4.2 優點

- **權限隔離（privilege separation）**：daemon 以 root 或專用服務帳號執行，CLI 以一般使用者執行。即使 CLI 的參數解析存在漏洞，也無法直接取得 daemon 權限。`daemon(7)` 明確鼓勵把權限降級交給服務管理器，這在分離架構下最自然[^daemon7]。
- **攻擊面最小化**：CLI 執行檔小、程式碼路徑單純；daemon 則不必解析大量面向使用者的複雜參數。
- **獨立升級**：可單獨升級 CLI 而不需重啟 daemon，反之亦然。例如 PostgreSQL 可升級 `psql` 而不影響正在執行的 `postgres`[^pgctl]。
- **多前端**：同一個 daemon 可被多種前端控制（GUI、CLI、Web API、Kubernetes 等）。Docker 正是靠此讓 Docker Desktop、Portainer、K8s 共用同一個 `dockerd`[^dockerdaemon]。
- **乾淨的行程模型與監控**：`ps` 能清楚區分 daemon master、worker 與 client 行程，利於稽核與除錯。
- **套件顆粒度**：可讓使用者只裝 CLI（`docker-cli`）而不裝 daemon，或反之。

### 4.3 缺點

- **IPC 額外開銷**：每次指令都要經過序列化／反序列化（REST/JSON、gRPC）。對高頻操作可能有可感知延遲。
- **版本偏移（version skew）**：CLI 與 daemon 的協定必須保持相容，協定變更需協調兩邊。
- **重複程式碼**：設定解析、日誌、認證等邏輯可能兩邊各一份，需抽成共用函式庫。
- **建置與打包較繁**：兩支執行檔、多個子套件要建置、版本控管與散佈。

---

## 五、單一執行檔：利弊

### 5.1 真實案例

| 專案 | 形式 | 備註 |
|---|---|---|
| BusyBox | 單一執行檔 + `argv[0]` 分派 | 極端 multi-call，內含約 300 個 applet[^busybox] |
| PostgreSQL（伺服器） | `postgres` 單一執行檔 | 以 `-D` 指定資料目錄，前景執行；另有 `pg_ctl` 控制工具[^pgctl] |
| systemd（部分工具） | multicall dispatch | 透過 `SYSTEMD_INVOKED_AS` 環境變數覆寫分派[^systemdverbs] |
| nginx / redis-server | 單一執行檔 | 以訊號與參數控制，前景或背景執行 |

### 5.2 優點

- **部署精簡**：一支執行檔完成建置、打包、安裝，散佈容易，靜態連結時更是單檔即可。
- **無 IPC 開銷**：同行程直接呼叫，無序列化成本；對頻繁的本機操作快。
- **共用程式碼自然**：設定解析、日誌、認證等共用邏輯天然在同一個程式庫中，不需刻意抽出。
- **可臨時下指令**：例如 `postgres --describe-config` 可在不啟動伺服器的情況下輸出設定[^pgctl]。
- **建置簡單**：單一建置目標，無獨立的 client/server 兩套。

### 5.3 缺點

- **單一安全邊界**：CLI 與 daemon 共享同一份安全性關鍵程式碼。若 CLI 解析複雜輸入時有漏洞，等同暴露 daemon 的攻擊面（在多行程模式下這個風險會依情境不同，但共享程式碼本身即是共享風險）。BusyBox 這類 multi-call 執行檔的共享函式一旦有漏洞，會同時影響所有 applet[^busybox]。
- **無法選擇性降權**：同一支執行檔若 daemon 需要 root，CLI 也需要，或反之。歷史上常以 setuid 或 capabilities 在單一執行檔上妥協，這在今日普遍被視為安全反模式。`daemon(7)` 鼓勵把降權交給服務管理器，正是為了避免在執行檔內自帶提權邏輯[^daemon7]。
- **啟動成本**：只是查個狀態（`binary --status`）也得載入整個 daemon 程式碼。
- **升級耦合**：無法在不影響 CLI 的情況下重啟 daemon；訊號處理、函式庫載入等都是共享的。
- **與 systemd 的 socket/D-Bus 啟用整合較繁**：multi-call 執行檔會讓 systemd 難以判斷該以哪個「模式」啟動，增加整合複雜度[^daemon7]。
- **行程稽核困難**：multi-call 下 `ps` 顯示的 `comm` 永遠是同一個名稱（如 `busybox`），難以做逐工具的行程統計[^busybox]。

---

## 六、命名與部署慣例

無論分離或合併，生態圈有清楚的命名慣例：

| 慣例 | 範例 | 使用者 |
|---|---|---|
| `{name}d` = daemon | `dockerd`、`sshd`、`syslogd`、`crond`、`httpd` | Docker、SSH、syslog、cron、Apache |
| `{name}` = 裸名 = CLI／控制工具 | `docker`、`ssh`、`crontab`、`logger` | Docker、SSH、cron |
| `{name}ctl` = 控制工具 | `systemctl`、`pg_ctl`、`apachectl` | systemd、PostgreSQL、Apache |
| 短名 CLI + 全名 daemon | `containerd` + `ctr` | containerd[^containerd] |

檔案位置方面：daemon 慣例置於 `/usr/sbin`，面向一般使用者的 CLI 置於 `/usr/bin`[^debfiles]。服務單元在「單一服務」情況下與套件同名[^debopersys]。

```mermaid
graph TD
    Pkg["foo 套件"] --> SbinD["/usr/sbin/food —— daemon（系統管理）"]
    Pkg --> BinCLI["/usr/bin/foo —— CLI（一般使用者）"]
    Pkg --> Unit["/usr/lib/systemd/system/food.service"]
    Unit -->|"ExecStart=... /usr/sbin/food --foreground"| SbinD
```

---

## 七、決策指南

選擇佈局時，可依下列條件判斷：

```mermaid
flowchart TD
    Start["需要常駐服務 + 一個操作介面"] --> Q1{"daemon 是否以 root<br/>或專用帳號執行？"}
    Q1 -->|是| Sep["建議分離：安全隔離、獨立降權"]
    Q1 -->|否| Q2{"是否要支援多種前端<br/>（GUI／Web API／遠端）？"}
    Q2 -->|是| Sep
    Q2 -->|否| Q3{"是否為資源受限／嵌入式／<br/>單檔散佈場景？"}
    Q3 -->|是| Single["建議單一執行檔：精簡、無 IPC 開銷"]
    Q3 -->|否| Q4{"是否需要獨立升級<br/>CLI 與 daemon？"}
    Q4 -->|是| Sep
    Q4 -->|否| Either["兩者皆可，取團隊維運偏好"]
```

| 情境 | 建議 |
|---|---|
| 安全敏感 daemon（容器、網路、系統狀態） | **分離**：Docker、containerd 皆如此 |
| 需要多前端（GUI、Web API 共用 daemon） | **分離**：強制乾淨的 IPC／API 設計 |
| 需要獨立升級 CLI 與 daemon | **分離** |
| 簡單背景服務（本機資料庫、小型 web server） | **單一執行檔**：如 `postgres`、nginx、redis |
| 資源受限／嵌入式／initramfs／單檔散佈 | **單一執行檔**：如 BusyBox |
| 需要良好的 systemd 整合 | 兩者皆可，但 daemon 都**必須支援前景執行**（見下節） |

---

## 八、跨佈局的共同硬性要求

不論選擇哪一種佈局，只要服務要與 systemd 整合，以下幾點是**強制的**（來自 `daemon(7)`）[^daemon7]：

1. **daemon 必須能前景執行、不自我 daemonize**（提供如 `--foreground` / `--no-daemon` 開關），並以 `Type=simple` 或 `Type=notify` 提供服務。
2. **不要把權限降級、資源限制寫進 daemon**；改用 systemd 的 `User=`、`CapabilityBoundingSet=`、`systemd.exec(5)` 等機制。
3. **正確的退出碼**：主行程回傳的退出碼會被服務管理器用來偵測服務錯誤。
4. 善用 **socket 啟用（socket activation）** 與 **bus 啟用（D-Bus activation）**：把 socket 的建立與綁定移出 daemon 程式碼，交由服務管理器處理，使 socket 能在 daemon 重啟時存活。

---

## 九、混合與折衷模式

實務上常見折衷，值得參考：

- **PostgreSQL 模式**：daemon 是單一執行檔 `postgres`（可前景／背景），但**控制工具 `pg_ctl` 與客戶端 `psql` 各自獨立**。這是「一個 daemon 執行檔 + 分離的控制與客戶端工具」的組合，兼具簡潔與分離優點[^pgctl]。
- **systemd multicall**：透過 `SYSTEMD_INVOKED_AS` 環境變數覆寫 `argv[0]` 分派，讓單一執行檔能以別名部署，同時仍可作為獨立 systemd 服務運行[^systemdverbs]。
- **containerd**：`containerd` 本身是單一 daemon，但客戶端 `ctr` 是獨立執行檔[^containerd]。

---

## 十、結論

1. **主流與最佳實踐並非單一答案**。權威文件（`daemon(7)`、Debian Policy、LSB）**都沒有**強制規定 daemon 與 CLI 必須是同一支或不同支執行檔。它們真正強制的是**命名、部署位置，以及 daemon 必須支援前景執行**這幾件事[^daemon7][^debopersys][^debfiles]。

2. **對於安全敏感、需長駐、常以特權執行的生產級服務**，業界慣例與文件精神都偏向**分離式**（Docker、containerd、PostgreSQL、SSH、systemd 皆如此）[^dockerdaemon][^containerd][^pgctl]。理由是權限隔離、獨立升級與多前端支援。

3. **對於資源受限、單檔散佈、或單純的本機服務**，**單一執行檔**更精簡（BusyBox、nginx、redis、`postgres` 本身）[^busybox][^pgctl]。

4. **無論選哪種**，只要與 systemd 整合，daemon 就必須支援前景執行、把降權與資源限制交給服務管理器，並在需要時提供 `--daemon` 開關以兼容 SysV[^daemon7]。

5. **命名慣例**是少數被普遍遵循的規則：daemon 用 `{name}d`、CLI 用裸名 `{name}` 或 `{name}ctl`；daemon 置於 `/usr/sbin`、CLI 置於 `/usr/bin`[^debfiles]。

---

## 參考文獻

[^daemon7]: freedesktop.org. (n.d.). *daemon(7) — Writing and packaging system daemons*. Retrieved 2026-12-13, from https://www.freedesktop.org/software/systemd/man/latest/daemon.html

[^dockerdaemon]: Docker Inc. (n.d.). *Docker daemon*. Retrieved 2026-12-13, from https://docs.docker.com/engine/daemon/

[^containerd]: containerd. (n.d.). *containerd/cmd/containerd/main.go*. Retrieved 2026-12-13, from https://github.com/containerd/containerd/blob/main/cmd/containerd/main.go

[^pgctl]: PostgreSQL Global Development Group. (n.d.). *pg_ctl*. Retrieved 2026-12-13, from https://www.postgresql.org/docs/current/app-pg-ctl.html

[^busybox]: BusyBox. (n.d.). *BusyBox multi-call binary (libbb/appletlib.c)*. Retrieved 2026-12-13, from https://github.com/mirror/busybox/blob/master/libbb/appletlib.c

[^systemdverbs]: systemd. (n.d.). *systemd/src/shared/verbs.c*. Retrieved 2026-12-13, from https://github.com/systemd/systemd/blob/main/src/shared/verbs.c

[^debopersys]: Debian. (n.d.). *Debian Policy Manual — Chapter 9: The operating system*. Retrieved 2026-12-13, from https://www.debian.org/doc/debian-policy/ch-opersys.html

[^debfiles]: Debian. (n.d.). *Debian Policy Manual — Chapter 10: Files*. Retrieved 2026-12-13, from https://www.debian.org/doc/debian-policy/ch-files.html

[^debcustom]: Debian. (n.d.). *Debian Policy Manual — Chapter 11: Customized programs*. Retrieved 2026-12-13, from https://www.debian.org/doc/debian-policy/ch-customized-programs.html

---

## 附註：來源批判性反思

- **`daemon(7)` 的立場**：它由 systemd 專案維護，立場明顯偏向「新式 daemon、交給服務管理器」。因此它對「單一 vs 分離」保持沈默，卻強力主張「不要自我 daemonize」，閱讀時需意識到此立場。
- **Debian Policy**：規範的是套件層級的可重現性與檔案位置，對應用架構不置一詞；把它當作「架構建議」會是誤讀。本報告僅引用其命名與路徑規則。
- **廠商文件（Docker、PostgreSQL）**：這些文件描述的是「自家產品的既有選擇」，並非普世最佳實踐的論證。它們具參考價值，但存在「以現狀合理化」的偏誤。
- **BusyBox 原始碼**：反映的是嵌入式場景的極端需求，**不宜**直接類推到一般伺服器應用。
- **佐證強度**：`daemon(7)` 的四段引文已逐字核對原始文件，可信度高；命名慣例屬跨專案觀察歸納，並非單一文件明定，僅能作為慣例而非規範。
