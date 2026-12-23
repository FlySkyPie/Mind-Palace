# Apache Airflow 專案介紹

## 摘要

Apache Airflow 是一套開源的工作流程（workflow）管理平台，主要用於資料工程管線的自動化排程、編排與監控[^gh][^site]。使用者以 Python 程式撰寫有向無環圖（Directed Acyclic Graph，DAG）來描述工作流程，貫徹「設定即程式碼（configuration as code）」的理念[^wiki][^site]。專案由 Airbnb 的 Maxime Beauchemin 於 2014 年 10 月發起，2016 年 3 月進入 Apache 軟體基金會（ASF）的孵化器，2019 年 1 月成為 Apache 頂級專案（Top-Level Project，TLP）[^wiki]。截至 2026 年 12 月，GitHub 儲存庫擁有約 48.1k 顆星、18.7k 次 fork，最新穩定版本為 3.4.1（2026-12-11 發布）[^gh][^releases]。Airflow 2.x 系列已於 2026-04-22 結束生命週期（EOL）[^versions]。

## 專案基本資料

| 項目 | 內容 |
| --- | --- |
| 名稱 | Apache Airflow |
| 類型 | 工作流程編排與排程平台（開源軟體） |
| 授權 | Apache License 2.0[^gh] |
| 主要語言 | Python[^gh] |
| 原始作者 | Maxime Beauchemin（Airbnb）[^wiki] |
| 管理組織 | Apache Software Foundation（ASF）專案管理委員會（PMC）[^governance] |
| 儲存庫 | https://github.com/apache/airflow[^gh] |
| GitHub 星數 | 約 48.1k（2026-12 擷取）[^gh] |
| 最新穩定版 | 3.4.1（2026-12-11）[^releases][^versions] |

## 歷史沿革

Airflow 於 2014 年 10 月由 Maxime Beauchemin 在 Airbnb 內部發起，目的是管理公司日趨複雜的工作流程；相較於當時需要多份 XML 設定檔的前輩工具（如 Oozie、Azkaban），Airflow 的 DAG 往往可以用單一 Python 檔案表達[^wiki]。2015 年 6 月 3 日發布首個公開版本 v1.0.0，2016 年 3 月進入 Apache 孵化器，2019 年 1 月晉升為 Apache 頂級專案[^wiki]。

2020 年 12 月推出 Airflow 2.0.0，帶來新的核心架構與嚴格的語意化版本（SemVer）制度[^wiki]。2025 年 4 月 22 日發布 Airflow 3.0.0，官方稱其為「專案歷史上最重要的版本」，導入服務導向架構、以 React 重寫的 UI、原生 DAG 版本追蹤、Assets 概念，以及 Task Execution API[^wiki][^release-notes]。此後 3.1.0（2025-09-25）、3.2.0（2026-04-07）、3.3.0（2026-07-06）、3.4.0（2026-11-06）依序發布，最新穩定版為 3.4.1（2026-12-11）[^release-notes]。

## 版本生命週期

依據官方支援版本頁面，主要分支的生命週期如下[^versions]：

| 分支 | 目前版本 | 狀態 | 首次發布 | 有限維護 | EOL／終止 |
| --- | --- | --- | --- | --- | --- |
| 3.x | 3.4.1 | 維護中（Maintenance） | 2025-04-22 | 待定 | 待定 |
| 2.x | 2.11.2 | EOL | 2020-12-17 | 2025-10-22 | 2026-04-22 |

官方文件同時說明執行環境需求：Python 3.11–3.14；PostgreSQL 14–18 或 MySQL 8.0／8.4（MariaDB 不支援）；SQLite 3.15.0 以上僅供開發測試、不可用於生產；Kubernetes 1.31–1.37；CI 測試與官方 Docker 映像僅以 Debian Bookworm 為基準，生產環境應使用 Linux[^versions]。

## 核心概念

### DAG（有向無環圖）

DAG 是 Airflow 的核心概念：一個工作流程由若干任務（task）組成，任務之間定義相依性與資料流，形成不可循環的圖，藉此決定執行順序[^concepts]。相依性可用 `>>`／`<<` 運算子或 `set_upstream()`／`set_downstream()` 指定；DAG 以 Python 撰寫、可參數化，且允許同一工作流程多次並行執行[^gh]。

### Operator、Sensor 與 Task

- **Operator**：預先定義的任務模板，例如 `PythonOperator`、`BashOperator`、`EmailOperator`，以及數以百計由 provider 提供的服務專屬運算子[^concepts]。
- **Sensor**：Operator 的特殊子類別，用於等待外部事件發生[^concepts]。
- **Task**：DAG 中實際的工作單位，可為 Operator、Sensor，或是以 TaskFlow 的 `@task` 裝飾器包裝的 Python 函式[^concepts]。
- 三者在實作上皆為 `BaseOperator` 的子類別；Operator 是「模板」，在 DAG 檔案中呼叫它時才產生具體的 Task[^concepts]。

### XCom 與 Assets

**XComs（Cross-communications）** 是任務之間傳遞少量中介資料的機制，TaskFlow API 會自動以隱式 XCom 在任務間傳遞資料；Airflow 3 已移除 XCom 的 pickle 序列化能力[^gh]。**Assets** 是 Airflow 3 引入的一等公民概念（取代舊版的 Datasets），搭配 `@asset` 裝飾器語法，用於資料感知排程（data-aware scheduling）與事件驅動的執行路徑[^wiki][^gh]。

### Executor

Executor 是排程器（scheduler）的設定屬性，於排程器行程內運行，決定任務如何被執行[^concepts]：

- **LocalExecutor**：在同一台機器上並行執行任務，常見於單機或基本部署[^wiki]。
- **CeleryExecutor**：透過 Celery 訊息佇列將任務分散到一群 worker[^wiki]。
- **KubernetesExecutor**：讓每個任務各自以一個 Kubernetes Pod 執行[^wiki]。
- **Edge Executor**（Airflow 3 實驗性）：面向邊緣運算與事件驅動的編排模式[^wiki][^gh]。

## Airflow 3 架構

Airflow 自 3.0 起改為模組化、服務導向的架構，元件可分為必要與選用兩類[^concepts]。

```mermaid
flowchart TD
    subgraph Required["必要元件"]
        S[Scheduler<br/>排程器與內嵌 Executor]
        DP[DAG Processor<br/>DAG 解析器]
        BUNDLE[Dag Bundle<br/>DAG 檔案來源]
        API[API Server<br/>FastAPI REST API 與 React UI]
        MDB[(Metadata Database<br/>PostgreSQL／MySQL)]
    end

    subgraph Optional["選用元件"]
        W[Workers<br/>任務執行者]
        T[Triggerer<br/>延遲任務事件迴圈]
        P[Plugins<br/>外掛]
    end

    subgraph Runtime["任務執行期"]
        SUB[每任務一個新子行程<br/>Python／JVM／Go 二進位]
    end

    BUNDLE --> DP
    DP --> MDB
    S --> MDB
    S -->|提交任務| W
    API --> MDB
    W -->|啟動| SUB
    SUB -->|Task SDK 透過 Execution API 回報狀態| API
    T --> API
    P -.-> S
```

**必要元件**包括[^concepts]：

1. **Scheduler**：負責觸發排程中的工作流程，並把任務提交給 executor；executor 是排程器的設定屬性而非獨立元件。
2. **DAG Processor**：從 Dag Bundle 解析 DAG 檔案並序列化寫入中介資料庫；在 Airflow 3 中一律以獨立行程運行，使排程器永遠無法直接存取 Dag Bundle，也無法執行 DAG 作者提供的程式碼。
3. **API Server**：提供 REST API 與網頁介面，用於檢視、觸發與除錯 DAG 及任務；任務亦透過 Task SDK 經此回報狀態，無需直接連線中介資料庫。Airflow 3 以 FastAPI 實作 API、以 React 重寫前端 UI[^concepts][^wiki]。
4. **Metadata Database**：通常為 PostgreSQL 或 MySQL，儲存任務、DAG、變數等狀態。
5. **Dag Bundle**：供 DAG Processor 解析檔案的來源，預設為本機磁碟資料夾，亦可支援 Git 等具版本控制的後端[^concepts][^gh]。

**選用元件**包括[^concepts]：

1. **Workers**：執行排程器指派的任務；可以是長駐行程（CeleryExecutor）或 Kubernetes Pod（KubernetesExecutor）。基本安裝中 worker 可能是排程器的一部分。
2. **Triggerer**：以 asyncio 事件迴圈執行延遲（deferred）任務；若不使用延遲任務則不需部署。
3. **Plugins**：擴充 Airflow 功能的外掛資料夾，會被排程器、DAG 處理器、triggerer 與 API Server 讀取。

**Worker 執行任務的方式**：worker 從不在自身行程內執行任務程式碼，而是為每個任務實例啟動一個新的子行程並監督其生命周期；Python 任務是 fork 出的全新直譯器，Java 任務是全新的 JVM，Go 任務是編譯二進位的新行程，任務之間不共用也不重用任何資源（N 個並行任務即 N 個子行程）[^concepts]。只有 worker 側持有任務的短效憑證並與 Execution API 通訊；「執行任務程式碼的子行程在任何語言下都不會直接觸及中介資料庫」[^concepts]。

## Airflow 3 重點新功能

官方釋出說明與 Wikipedia 列出 Airflow 3.0 的主要變更[^wiki][^release-notes]：

| 功能 | 說明 | AIP |
| --- | --- | --- |
| Task Execution API 與 Task SDK | 任務透過 API Server 回報狀態，不再直接連資料庫；任務可用多種語言撰寫 | AIP-72 |
| React UI 重寫 | 以 React 重寫前端，取代舊版 Flask-AppBuilder 介面 | AIP-38、AIP-84 |
| DAG 版本追蹤 | 追蹤 DAG 的每一次結構變更，可於 UI 檢視版本歷史 | AIP-65、AIP-66 |
| Data Assets 與 `@asset` | 資料感知排程的新一代概念 | AIP-74、AIP-75 |
| 外部事件排程 | 可透過可插拔的訊息匯流排（初期支援 AWS SQS）觸發 DAG | AIP-82 |
| 排程器管理的回填 | 具 UI 操作的 backfill 管理 | AIP-78 |
| 非資料區間 DAG | 移除執行日期的唯一性限制，針對 ML 推論等場景 | AIP-83 |
| `airflowctl` CLI | 拆分出以 REST API 為基礎的獨立命令列工具 | AIP-81 |
| Edge Executor | 實驗性的邊緣執行器 | AIP-69 |

3.4.0（2026-11-06）另加入「Task Loops」、「任何語言的 DAG（DAG Importer）」與 AI Agent 支援；官方並於 2026 年 10 月讓 Common AI provider 達到 1.0，提供代理、沙箱、人工核准等能力[^wiki][^gh]。

## 生態系與整合

### Providers

Airflow 核心以外的主要擴充機制是 **Providers**：以獨立套件形式釋出、各自遵循語意化版本，內含運算子、hook、sensor 與傳輸運算子，涵蓋雲端（AWS、Google Cloud、Azure）、資料庫、訊息佇列、Kubernetes 等，官方維護的 provider 超過 100 個，並有 OpenAI、Anthropic、Hugging Face、Snowflake、Databricks 等整合[^site][^governance]。

### 官方周邊專案

官方網站列出的相關專案包括[^governance]：

- **Airflow Core**：排程器、API Server、CLI 等最小核心。
- **airflowctl**：僅透過 REST API 操作的 CLI 工具。
- **Task SDK**：定義 DAG、在隔離行程執行任務的 Python 原生介面；另提供 Go、Java、TypeScript SDK。
- **Providers**：獨立版本控管的整合套件集合。
- **Docker Stack**：官方 Dockerfile 與 Docker 映像。
- **Helm Chart**：Kubernetes 部署用的官方 Helm chart。
- **Python API Client**：存取 Airflow REST API 的官方客戶端。

### 託管服務

主流雲端業者與第三方廠商提供託管版 Airflow[^wiki]：

- **Amazon MWAA**（Managed Workflows for Apache Airflow）
- **Google Cloud Composer**
- **Microsoft Azure**：Azure 上的 Apache Airflow Job
- **Astronomer**：第三方託管平台，並贊助 Airflow 的 CI 基礎設施[^gh]

### 快速上手

官方文件最快的試用方式是以約束檔（constraints file）安裝指定版本後執行 `airflow standalone`，該指令會在 SQLite 上同時啟動排程器、DAG 處理器、triggerer 與 API Server，僅適合開發用途；網頁介面預設位於 `http://localhost:8080`[^site]。

## 採用情況與定位

Airflow 廣泛應用於 ETL／ELT 資料管線、機器學習（MLOps）編排、業務流程自動化、文件處理與基礎設施管理等場景[^site]。Wikipedia 引用 VentureBeat（2025）稱其為資料工程領域的「實質標準工具（de facto tool）」，並為《財星》500 大企業所採用；另有市場資料估計使用 Airflow 的企業超過 68,000 家[^wiki]。Airflow 並非串流處理系統，但常被用來從串流中批次拉取資料；官方建議任務應具冪等性，且不應透過 XCom 傳遞大量資料，大型資料應交給外部服務處理[^gh]。官方網站頁面顯示的知名使用者包括 Adobe、Allstate、Pinterest、US Foods 等[^site]。

## 關鍵觀察與批判性評估

- **資料來源可靠性**：上述事實主要取自官方網站、官方文件、官方儲存庫與 Wikipedia 等一手或準一手來源；市場採用數據（如「68,000 家企業」）來自第三方統計，估算方法未透明，宜視為量級參考而非精確數字[^wiki]。
- **版本資訊以官方釋出說明為準**：Wikipedia 條目所示穩定版為 3.3.0（2026-07-06），落後於官方釋出說明與支援版本頁面所載的 3.4.1（2026-12-11），本報告以官方頁面為準[^wiki][^releases][^versions]。
- **架構風險面**：Airflow 3 將任務與中介資料庫解耦、強制子行程隔離，提高安全性與多語言彈性，但也意味著部署拓撲更複雜（必要元件由 3 個增為 5 個），且 worker 需為並行任務數的峰值配置子行程資源[^concepts]。
- **2.x 已 EOL**：使用 Airflow 2.x 的組織需評估升級路徑；Airflow 3 的 DAG 版本追蹤與 Assets 等機制與舊版行為存在差異[^versions][^wiki]。

## 參考文獻

[^gh]: Apache Software Foundation. (n.d.). *apache/airflow* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/apache/airflow

[^site]: Apache Software Foundation. (n.d.). *Apache Airflow*. Retrieved 2026-12-23, from https://airflow.apache.org/

[^wiki]: Apache Airflow. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/Apache_Airflow

[^governance]: Apache Software Foundation. (n.d.). *Apache Airflow project*. Retrieved 2026-12-23, from https://airflow.apache.org/project.html

[^concepts]: Apache Software Foundation. (n.d.). *Airflow core concepts*. Apache Airflow Documentation. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html

[^releases]: Apache Software Foundation. (n.d.). *Apache Airflow release notes*. Apache Airflow Documentation. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/release_notes.html

[^versions]: Apache Software Foundation. (n.d.). *Supported versions*. Apache Airflow Documentation. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/installation/supported-versions.html

[^release-notes]: Apache Software Foundation. (n.d.). *Airflow 3.0.0 release notes*. Apache Airflow Documentation. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/release_notes.html
