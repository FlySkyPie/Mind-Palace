# Linaro Automated Validation Architecture（LAVA）的測試類型與技術棧

## 摘要

Linaro Automated Validation Architecture（以下簡稱 LAVA）是一套由 Linaro 主導、用於「把作業系統部署到實體或虛擬硬體上並執行測試」的持續整合（CI）系統[^concepts]。本文回答兩個核心問題：(1) LAVA 通常被用來運行什麼樣的測試；(2) 這些測試通常以什麼程式語言撰寫、整體技術棧（tech stack）由什麼構成。

需要先建立一個關鍵前提：**LAVA 本身不是一套測試套件（test suite）**。官方文件明確指出「LAVA is not a set of tests. It is the infrastructure to enable users to run their own tests.」[^concepts]。因此「LAVA 跑什麼測試」的答案，實際上是「使用 LAVA 的團隊選擇跑什麼測試」，而社群最通用的答案來自 Linaro 維護的 `test-definitions` 測試定義倉庫[^testdef]。

## 一、LAVA 是什麼：定位與架構

LAVA 的官方定位是「a continuous integration system for deploying operating systems onto physical and virtual hardware for running tests」，且「a collection of participating components in an evolving architecture」[^concepts]。它的目標場景包含：測試 bootloader 初始化、測試 Linux 核心的編譯與開機、測試核心排程器變更對功耗的影響、測試 GCC 程式碼大小與速度變化等[^concepts]。

官方也明確定義了 LAVA **不是**什麼[^concepts]：

| 項目 | 官方說明 |
| --- | --- |
| 不是測試套件 | LAVA 是讓使用者執行「自己的測試」的基礎設施 |
| 不是測試實驗室 | LAVA 是「用來管理與控制測試裝置的軟體」，不是實驗室本身 |
| 不是完整 CI 系統 | LAVA 是可構成 CI 迴圈一部分的軟體 |
| 不是 build farm | 需由其他工具準備好可部署的 binary，LAVA 只負責部署與測試 |

LAVA 採伺服器—工作者（server–worker）架構：伺服器負責排程、紀錄與結果儲存，工作者負責控制實際的待測裝置（Device Under Test，DUT）[^concepts][^arch]。

```mermaid
flowchart LR
  subgraph Server["LAVA Server"]
    WEB["Web UI / REST API<br/>(lava-server-gunicorn)"]
    SCHED["lava-scheduler"]
    PUB["lava-publisher"]
    DB[("PostgreSQL")]
    WEB --- DB
    SCHED --- DB
    PUB --- SCHED
  end
  subgraph Lab["LAVA Lab"]
    WORKER["lava-worker"]
    RUN["lava-run"]
    DUT1["DUT 1 (Linux)"]
    DUT2["DUT 2 (Android / RTOS)"]
    WORKER --> RUN
    RUN --> DUT1
    RUN --> DUT2
  end
  WORKER <-->|"WebSocket / HTTP"| PUB
  WORKER <-->|"HTTP"| WEB
```

伺服器端由數個 daemon 組成：`lava-server-gunicorn`（基於 Django 的網頁應用與 REST API）、`lava-publisher`（事件發布／訂閱）、`lava-scheduler`（工作排程）、`lava-coordinator`（MultiNode 協調），後端資料庫為 PostgreSQL[^arch][^sched][^pub][^gunicorn][^worker]。

## 二、LAVA 通常運行什麼樣的測試

LAVA 的測試可依「執行機制」與「測試領域」兩個面向理解。

### 2.1 執行機制：四種 test action

LAVA 的 job definition 是一份 YAML，內含一連串 action，其中 `test` action 有四種子類型[^jobdef][^testaction]：

1. **`definitions`（lava-test-shell）**：適用於符合 POSIX 的系統，是最常見的類型。它會把測試定義（test definition）渲染成 shell 腳本在 DUT 上執行。
2. **`monitors`**：適用於**沒有 POSIX shell** 的裝置（如微控制器、IoT 板），透過 regex 比對序列埠輸出，不需要在裝置上跑 shell。
3. **`interactive`**：適用於非 POSIX 的 shell（例如 U-Boot bootloader）或互動式應用，逐一送指令並比對回應。
4. **`services`**：在 LAVA worker 上以 Docker Compose 啟動容器，作為測試的輔助服務。

```mermaid
flowchart TD
  JOB["LAVA Job (YAML)"] --> DEPLOY["deploy<br/>下載/安裝 kernel、rootfs、bootloader"]
  DEPLOY --> BOOT["boot<br/>開機至預期環境"]
  BOOT --> TEST{"test action"}
  TEST --> D["definitions<br/>(POSIX shell)"]
  TEST --> M["monitors<br/>(無 shell 裝置)"]
  TEST --> I["interactive<br/>(U-Boot 等)"]
  TEST --> S["services<br/>(Docker Compose)"]
  D --> NOTIFY["notify<br/>回報結果"]
  M --> NOTIFY
  I --> NOTIFY
  S --> NOTIFY
```

### 2.2 測試領域：社群 test-definitions 的實際內容

Linaro 維護的 `test-definitions` 倉庫是「測試定義」的集中地，其標語為「Test definitions work with and without LAVA」[^testdef]。它把測試依平台分為 `automated/linux/`（約 140 個測試套件目錄）與 `automated/android/`（約 30 個目錄）[^testdef][^linuxdirs][^androiddirs]。

**核心系統級／核心驗證類**（LAVA 最典型的用途）：

- **LTP（Linux Test Project）**：系統呼叫、記憶體管理、計時器等長時間核心驗證[^ltp]。
- **kselftest**：Linux 核心自帶的 selftest 集合（bpf、net、timers 等）[^kselftest]。
- **kunit / kvm-unit-tests**：核心單元測試與 KVM 單元測試[^linuxdirs]。
- **rcutorture**：RCU 子系統壓力測試[^linuxdirs]。

**即時性（Real-time）與排程類**：`cyclictest`、`signaltest`、`sigwaittest`、`ptsematest`、`svsematest`、`pmqtest`、`pi-stress`、`rt-migrate-test`、`rteval`、`rtla`、`cyclicdeadline`、`ltp-realtime`、`xenomai4` 等[^linuxdirs]。

**效能／基準測試類**：`perf`、`hackbench`、`lmbench`、`unixbench`、`sysbench`、`iozone`、`fio-test`、`blogbench`、`stream`、`linpack`、`lapack`、`ssuite`[^linuxdirs]。

**儲存／檔案系統類**：`xfstests`、`fio-test`、`badblocks`、`overlayfs`、`fs-resize`、`disk-partitioning`[^linuxdirs]。

**圖形／多媒體類**：`igt`（Intel GPU Tools，含 Chamelium 控制）、`glmark2`、`piglit`、`deqp-runner`、`v4l2`（`v4l2-compliance`）、`gst-validate`、`video`[^linuxdirs][^v4l2]。

**硬體周邊／平台煙霧測試類**：`usb-smoke`、`wlan-smoke`、`hci-smoke`、`ethernet`、`alsa-smoke`、`gpiod`、`mmc`、`peripherals`、`sysfs-bus-iio-smoke`、`uart-loopback`、`bootrr`、`device-tree`、`lshw`[^linuxdirs]。

**資料庫／中介軟體／應用類**：`docker`、`docker-networking`、`nginx-server`、`openssl`、`openjdk`、`tensorflow`、`tvm`、`armnn`、`libcurl`、`openssh`、`packetdrill`、`tcpreplay`、`iperf`[^linuxdirs]。

**Android／AOSP 類**：`automated/android/` 之下包含 `tradefed`、`noninteractive-tradefed`（用於 CTS/VTS 這類以 Tradefed 驅動的測試）、`monkey`、`boottime`、`bootchart`、`bionic-benchmarks`、`bionic-libc-tests`、`microbenchmarks`、`piglit-gles2/gles3`、`media-codecs-functional-tests`、`workload-automation` 等[^androiddirs]。

**OTA／嵌入式更新類**：`aklite`、`aklite-apps`、`offline-update`、`ota-update`、`ota-rollback`、`factory-reset`、`ostree`[^linuxdirs]。

## 三、測試以什麼程式語言／技術棧構成

### 3.1 測試定義（test definition）的撰寫語言

LAVA 的測試定義與工作定義都是 **YAML**。一份測試定義（test definition）的結構如下[^testdefdoc]：

```yaml
metadata:
  format: Lava-Test Test Definition 1.0
  name: smoke-tests-basic
  description: "Run basic smoke tests."
install:
  git-repos:
    - url: https://gitlab.com/lava/lava.git
      branch: 2026.01
      destination: lava202601
  steps:
    - cd repo
run:
  steps:
    - lava-test-case linux-posix-pwd --shell pwd
    - lava-test-case linux-posix-uname --shell uname -a
expected:
  - linux-posix-pwd
```

其中 `run.steps` 會被渲染成一段 **shell 腳本**在 DUT 上執行[^testdefdoc][^testaction]。測試結果透過在序列埠（或 `/dev/kmsg`）印出訊號回傳，例如 `<LAVA_SIGNAL_TESTCASE TEST_CASE_ID=... RESULT=pass>`[^testaction]。輔助指令（LAVA Test Helpers）包含 `lava-test-case`、`lava-test-set`、`lava-test-reference`、`lava-test-raise`、`lava-background-process-start/stop` 等，本身即為 shell 腳本[^testaction]。

因此，**「LAVA 的測試」最底層的撰寫語言是 YAML（定義）+ shell script（執行邏輯）**。若要回報帶量測值的結果，則是 `lava-test-case <id> --result <r> --measurement <val> --units <u>`[^testaction]。

### 3.2 各測試套件的實作語言

`test-definitions` 倉庫本身在 GitHub 被標記的主要語言是 **Shell**（倉庫層級語言統計）[^testdef]。其內部模式高度一致，幾乎每個測試套件目錄都含三種檔案：

| 檔案類型 | 語言 | 角色 | 實例 |
| --- | --- | --- | --- |
| `*.sh` | Bash / POSIX sh | 主要測試執行邏輯 | `ltp.sh`、`kselftest.sh`、`hackbench.sh`[^ltp][^kselftest] |
| `*.yaml` | YAML | LAVA 測試定義（metadata 與 run steps） | `ltp.yaml`、`kselftest.yaml`、`v4l2-compliance.yaml`[^ltp][^v4l2] |
| `*.py` | Python | 輸出解析／結果轉換輔助腳本 | `kselftest/parse-output.py`、`perf/parse-output.py`、`igt/print-test-result.py`[^kselftest][^linuxdirs] |

以 **LTP** 為例：`ltp.sh` 是 Bash 腳本，會 `source` 共用的 `../../lib/sh-test-lib`，以 `getopts` 解析參數，安裝建置相依套件，再以 `./configure && make -j all && make SKIP_IDCHECK=1 install` 從原始碼編譯 **C 語言**的 LTP 測試[^ltp]。實際執行由 **kirk** 這個測試執行器負責，最後以 `jq` 解析 kirk 產生的 JSON 報告，再交由 `../../utils/send-to-lava.sh` 轉成 LAVA 訊號[^ltp]。

**kirk** 本身是以 **Python** 撰寫的獨立套件（PyPI 套件名 `kirk`，標題為「Linux Test Project tests executor」，GPL-2.0-or-later 授權），提供 `--run-suite`、`--skip-file`、`--workers`、`--json-report`、`--shard` 等命令列選項[^kirkpypi][^kirkgh]。換言之，LTP 這條路徑同時涉及 **C（測試本體）+ Bash（包裝）+ Python（執行器）+ YAML（LAVA 定義）**。

以 **kselftest** 為例：`kselftest.sh` 是 shell 腳本，通常使用預先編譯好的 tarball（例如 `kselftest_aarch64.tar.gz`），或在 rootfs 中的 `/opt/kselftests/mainline/` 直接取用；其輸出為 TAP（Test Anything Protocol）格式，再由 **Python** 腳本 `parse-output.py` 解析後寫入 `result.txt`[^kselftest]。kselftest 的測試本體本身是 C 語言（由核心 `make -C tools/testing/selftests` 建置），但 LAVA 測試定義並不負責編譯它[^kselftest]。

### 3.3 LAVA 平台本身的技術棧

LAVA 本體是一個以 **Python** 為主、幾乎全為 Python 3 的專案（要求 Python >= 3.11），授權為 GPL-2.0-or-later，主倉庫位於 GitLab（`gitlab.com/lava/lava`），GitHub 上的 `Linaro/lava` 為唯讀鏡像[^lavagh][^lavagitlab]。

| 層級 | 技術 | 說明 |
| --- | --- | --- |
| Web 框架 | Django + gunicorn | `lava-server-gunicorn` 提供 Web UI 與 REST API[^gunicorn] |
| API | Django REST Framework、XML-RPC | REST 與 XML-RPC 兩種介面[^gunicorn] |
| 資料庫 | PostgreSQL | 儲存 job、裝置設定、結果、帳號[^arch] |
| 訊息傳遞 | ZeroMQ（pyzmq）、WebSocket | scheduler 與 publisher 以 ZMQ 通訊，worker 以 WebSocket 接收事件[^sched][^pub][^worker] |
| 工作執行 | pexpect、asyncio、aiohttp | 透過序列埠／SSH 與 DUT 互動[^worker] |
| 裝置連線 | ser2net、UART、SSH、fastboot | 序列埠與各類部署／開機方式[^worker] |
| 前端 | HTML / CSS / JavaScript | Django templates 與靜態檔[^lavagh] |
| 打包 | Debian `.deb`、Docker | `lava-server`、`lava-dispatcher`、`lava-common` 等套件[^gunicorn] |

### 3.4 客戶端與 CI 整合工具

與 LAVA 互動的命令列工具為 **lavacli**，是一個以 **Python** 撰寫的 XML-RPC 客戶端（PyPI 套件名 `lavacli`，AGPLv3+ 授權，要求 Python >= 3.11，最新版 3.2.0）；它可提交與監控 job、查詢裝置狀態，並自 v3.0.0 起提供 MCP（Model Context Protocol）server 供 LLM 客戶端使用[^lavacli][^lavaclipypi]。

整合到 CI 管線時，常見模式是：CI 系統以 token 驗證身分，呼叫 `lavacli jobs submit job.yaml` 提交 YAML 工作定義，再查詢狀態與收集結果[^lavacli]。具體例子包含：

- **GitLab CI**：Collabora 的 `lava-gitlab-runner`（以 **Rust** 撰寫）作為 GitLab runner，接收 `LAVA_URL`、`LAVA_TOKEN` 等變數並把 CI 變數注入 job 定義模板[^gitlabrunner]。
- **Jenkins**：`x-deepin/lava-jenkins-bridge`（Python）由 `lava-job-builder`、`lava-job-submitter` 等元件組成，透過 XML-RPC 提交工作並串流輸出回 Jenkins[^jenkinsbridge]。

```mermaid
flowchart LR
  CI["CI 系統<br/>(GitLab CI / Jenkins)"] -->|"token + lavacli"| LAVA["LAVA Server<br/>(REST / XML-RPC)"]
  BUILDFARM["Build Farm<br/>(kernel / rootfs 產出)"] --> ARTIFACTS["Build Artifacts<br/>(URL)"]
  LAVA -->|"排程"| WORKER["lava-worker"]
  ARTIFACTS -->|deploy| WORKER
  WORKER --> DUT["DUT"]
  DUT -->|"LAVA_SIGNAL_TESTCASE"| WORKER
  WORKER -->|結果| LAVA
```

## 四、總結

1. **LAVA 不是測試套件，而是執行與驗證的基礎設施**；「跑什麼測試」由使用者決定，社群事實標準是 Linaro 的 `test-definitions`[^concepts][^testdef]。
2. **典型測試內容**涵蓋：核心與系統呼叫（LTP、kselftest、kunit）、即時性（cyclictest、rt-tests 家族）、效能基準（perf、hackbench、lmbench）、儲存與檔案系統（xfstests、fio）、圖形與多媒體（igt、piglit、v4l2、gst-validate）、硬體周邊煙霧測試、Android/AOSP（tradefed，即 CTS/VTS）、以及 OTA／嵌入式更新（aklite、ostree）[^linuxdirs][^androiddirs]。
3. **撰寫語言與技術棧**：LAVA 工作與測試定義為 **YAML**，測試執行邏輯以 **Bash / POSIX shell** 撰寫，輸出解析常以 **Python** 輔助，被測程式本體多為 **C**（LTP、kselftest 等）；LAVA 平台本身是 **Python（Django + PostgreSQL + ZeroMQ）**，客戶端工具 lavacli 亦為 Python，CI 整合則出現 Rust 的 GitLab runner 與 Python 的 Jenkins bridge[^testdef][^ltp][^kselftest][^lavagh][^lavacli][^gitlabrunner][^jenkinsbridge]。

## 參考文獻

[^concepts]: LAVA Project. (n.d.). *Concepts*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/introduction/concepts.html

[^arch]: LAVA Project. (n.d.). *Architecture*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/technical-references/architecture.html

[^jobdef]: LAVA Project. (n.d.). *Job definition*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/technical-references/job-definition/job.html

[^testaction]: LAVA Project. (n.d.). *Test action*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/technical-references/job-definition/actions/test.html

[^testdefdoc]: LAVA Project. (n.d.). *Writing a test definition*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/user/basic-tutorials/test-definition.html

[^sched]: LAVA Project. (n.d.). *lava-scheduler*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/technical-references/services/lava-scheduler.html

[^pub]: LAVA Project. (n.d.). *lava-publisher*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/technical-references/services/lava-publisher.html

[^worker]: LAVA Project. (n.d.). *lava-worker*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/technical-references/services/lava-worker.html

[^gunicorn]: LAVA Project. (n.d.). *lava-server-gunicorn*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lava/technical-references/services/lava-server-gunicorn.html

[^lavagh]: Linaro. (n.d.). *lava* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/Linaro/lava

[^lavagitlab]: LAVA Project. (n.d.). *lava*. GitLab. Retrieved 2026-11-27, from https://gitlab.com/lava/lava

[^testdef]: Linaro. (n.d.). *test-definitions* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/Linaro/test-definitions

[^linuxdirs]: Linaro. (n.d.). *automated/linux directory listing*. test-definitions. Retrieved 2026-11-27, from https://github.com/Linaro/test-definitions/tree/master/automated/linux

[^androiddirs]: Linaro. (n.d.). *automated directory listing*. test-definitions. Retrieved 2026-11-27, from https://api.github.com/repos/Linaro/test-definitions/contents/automated

[^ltp]: Linaro. (n.d.). *automated/linux/ltp*. test-definitions. Retrieved 2026-11-27, from https://github.com/Linaro/test-definitions/tree/master/automated/linux/ltp

[^kselftest]: Linaro. (n.d.). *automated/linux/kselftest*. test-definitions. Retrieved 2026-11-27, from https://github.com/Linaro/test-definitions/tree/master/automated/linux/kselftest

[^v4l2]: Linaro. (n.d.). *automated/linux/v4l2*. test-definitions. Retrieved 2026-11-27, from https://github.com/Linaro/test-definitions/tree/master/automated/linux/v4l2

[^kirkpypi]: Linux Test Project. (n.d.). *kirk: Linux Test Project tests executor* [Computer software]. PyPI. Retrieved 2026-11-27, from https://pypi.org/project/kirk/

[^kirkgh]: Linux Test Project. (n.d.). *kirk* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/linux-test-project/kirk

[^lavacli]: LAVA Project. (n.d.). *lavacli*. LAVA Documentation. Retrieved 2026-11-27, from https://docs.lavasoftware.org/lavacli/

[^lavaclipypi]: LAVA Project. (n.d.). *lavacli* [Computer software]. PyPI. Retrieved 2026-11-27, from https://pypi.org/project/lavacli/

[^gitlabrunner]: Collabora. (n.d.). *lava-gitlab-runner* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/collabora/lava-gitlab-runner

[^jenkinsbridge]: x-deepin. (n.d.). *lava-jenkins-bridge* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/x-deepin/lava-jenkins-bridge
