# Apache Airflow、Prefect 與 Luigi 的 ETL 編排方案比較

> 資料擷取日期：2026-12-23。本報告比較 Apache Airflow、Prefect 與 Spotify Luigi 三種以 Python 為主要語言的工作流／ETL 編排方案，涵蓋工作流定義、排程觸發、動態工作流、執行架構、狀態與冪等性、生態系、擴展性與選型建議。

## 摘要

- **Apache Airflow** 是三者中生態系最大、企業採用最廣的方案，以 Python 定義靜態 DAG，內建完整排程器、豐富的 operator／provider 套件、後填（backfill）與資料感知排程能力；代價是元件多、維運複雜度高[^af-what][^af-arch][^af-assets]。
- **Prefect** 主打「原生 Python」與執行期動態工作流，使用 `@flow`／`@task` 裝飾器，流程可依資料執行分支、迴圈與動態建立任務；採用控制平面與執行平面分離的混合式架構，部署門檻較低[^pf-intro][^pf-flows][^pf-deploy]。
- **Luigi** 定位最輕量，核心是「任務依賴解析」而非完整編排：任務以 `requires()` 宣告依賴、以 `Target` 是否存在判斷完成，中央排程器只負責去重與視覺化，不負責觸發或平行執行，排程需外部 cron 配合[^lg-home][^lg-design][^lg-central]。
- **選型結論**：需要大量現成連接器、複雜批次依賴、後填與企業級維運時選 Airflow；重視 Python 開發體驗、動態分支與事件驅動時選 Prefect；僅需小型、以檔案輸出判斷完成度的批次依賴鏈，或已在既有系統上維運時，Luigi 仍可勝任，但不建議用於大規模或事件驅動場景[^af-what][^pf-intro][^lg-design]。

## 研究範圍與方法

本報告僅比較三者作為 **ETL／工作流編排（orchestration）** 方案時的設計與能力，不比較資料處理引擎本身（例如 Spark、dbt、DuckDB）的效能。資料來源以三專案官方文件與 GitHub 儲存庫為主，並輔以第三方比較文章；官方文件與廠商比較頁可能存在自我推廣偏誤，本報告在「批判性反思」一節說明[^pf-compare][^int]。

截至 2026-12-23 的版本與社群規模如下：

- **Apache Airflow**：最新穩定版 3.4.1（2026-12-11 發布），Apache License 2.0，GitHub 約 48.1k stars[^af-rel][^af-license][^af-gh]。
- **Prefect**：最新穩定版 3.9.9（2026-12-22 發布），Apache License 2.0，GitHub 約 24.4k stars[^pf-rel][^pf-gh]。
- **Spotify Luigi**：最新穩定版 3.8.1（2026-05-07 發布），Apache License 2.0，GitHub 約 18.8k stars[^lg-rel][^lg-license][^lg-gh]。

## 方案概述

### Apache Airflow

Airflow 由 Airbnb 於 2014 年啟動、2015 年開源，2019 年成為 Apache 頂級專案，官方定位為「開發、排程與監控批次工作流的平台」，工作流以 Python 定義為 DAG（Directed Acyclic Graph）[^af-what][^af-project]。

- **工作流模型**：DAG 包含排程、任務、任務依賴、回呼與其他運維參數；任務可用 Operator、Sensor、TaskFlow `@task` 裝飾器或可延期（deferrable）任務撰寫，依賴以 `>>`／`<<`、`set_upstream`／`set_downstream`、`chain()` 等方式宣告[^af-dags]。
- **架構**：必要元件包含 Scheduler、DAG Processor、DAG Bundle（本機目錄、Git 等）、API Server 與 Metadata Database（通常為 PostgreSQL 或 MySQL）；選用元件包含 Worker、Triggerer 與 Plugins。Airflow 3 將 DAG Processor 與 Scheduler 分離，Scheduler 不直接存取 DAG Bundle 或執行不受信任程式碼；Worker 透過 Task SDK 與 API Server 溝通，而非直接連線資料庫[^af-arch]。
- **排程**：支援 cron、cron preset、`timedelta`、自訂 Timetable；Airflow 2.4 起支援以 Asset 為基礎的資料感知排程，DAG 可宣告消費的 Asset，生產者成功更新 Asset 後觸發下游 DAG，並支援 `&`、`|` 條件組合與 `AssetOrTimeSchedule`／`AssetAndTimeSchedule`[^af-assets]。
- **動態任務**：透過 `expand()` 依執行期資料展開任務實例、`partial()` 傳入固定參數、`expand_kwargs()` 傳入字典序列；預設 `max_map_length` 為 1024，且有 map-and-reduce、過濾、zip／concat 等能力[^af-dtm]。Airflow 3.4 新增 Task Loops（AIP-111），可迭代任務群組直到條件滿足[^af-34]。
- **執行器**：可插拔設計，包含 LocalExecutor、CeleryExecutor、KubernetesExecutor、ECS Executor、Edge Executor 等；2.10 起支援以逗號分隔同時設定多個 Executor[^af-exec]。
- **狀態與資料傳遞**：任務狀態儲存在 Metadata Database，Task Instance 狀態包含 scheduled、queued、running、success、failed、up_for_retry、deferred、awaiting_input 等；XCom 用於任務間傳遞少量資料，重試時會清除 XCom 以避免殘留狀態影響冪等性[^af-tasks][^af-xcom]。
- **回填與追補**：Airflow 內建 backfill 機制，可針對過去日期區間建立 DAG Run；Airflow 3 預設 `catchup_by_default=False`，需明確設定 `catchup=True` 才會補跑遺漏區間[^af-backfill][^af-catchup]。
- **生態與社群**：官方提供 80 多個活躍 provider 套件，涵蓋 AWS、GCP、Azure、Snowflake、Databricks、Spark、Kafka 等；專案由 Apache Software Foundation 治理[^af-what][^af-project]。

### Prefect

Prefect 3 是目前的重大版本，官方文件表示 3.0 於 2024 年推出，開源了事件與自動化後端，並將執行期額外開銷降低最多 90%[^pf-intro]。

- **工作流模型**：以 `@flow` 與 `@task` 裝飾 Python 函式；Flow 是可被追蹤狀態的函式呼叫，Task 是最小工作單位，支援 `.submit()`、`.map()` 併發與 `.delay()` 背景任務；Flow 可呼叫子流程（subflow）[^pf-flows][^pf-tasks]。
- **動態工作流**：Prefect 2.0 起移除「工作流必須明確寫成 DAG」的限制，直接使用 Python 的 `if/else`、`while` 等控制流，並可在執行期依資料建立任務與分支[^pf-intro]。
- **架構**：Prefect Server 為可自架的 REST API 服務，搭配資料庫與 UI；資料庫預設為 SQLite，生產環境建議 PostgreSQL（≥ 14.9，需 `pg_trgm` 擴充）。用戶端可連線至自架 Server 或 Prefect Cloud；Worker 從 Work Pool 輪詢排程的 Flow Run 並執行，Worker 類型包含 process、Docker、Kubernetes、ECS 等；另有 Push Work Pools 與 Prefect Managed 等無 Worker、由雲端基礎設施執行的模式[^pf-server][^pf-workers][^pf-deploy]。
- **排程與事件**：部署可設定 cron、間隔、RRule 排程，亦可由事件觸發；Prefect 提供 Automations，依事件觸發器執行動作，例如取消、暫停、恢復 Flow Run、執行部署或發送通知。事件來源包含 Flow Run 狀態變更、自訂 Python 事件與外部 Webhook（Cloud）[^pf-deploy][^pf-auto]。
- **部署模式**：`flow.serve()` 適合小型單機；Work Pool 部署適合生產環境與多團隊擴展；Push Work Pool 適合 Prefect Cloud 的無伺服器模式[^pf-deploy]。
- **快取與冪等性**：Task 快取以輸入、Task 程式碼定義與 Flow Run ID 計算快取鍵，需開啟結果持久化；內建 DEFAULT、INPUTS、TASK_SOURCE、FLOW_PARAMETERS、NO_CACHE 等快取策略，並支援自訂快取鍵與快取到期時間[^pf-cache]。
- **併發控制**：Task Runner 包含預設的 ThreadPoolTaskRunner、ProcessPoolTaskRunner，以及可安裝的 DaskTaskRunner、RayTaskRunner；另有全域併發限制、Work Pool／Work Queue／Deployment 層級限制與以租約（lease）管理槽位的機制[^pf-runner][^pf-cache]。
- **生態與公司動態**：官方文件稱社群有近 3 萬名工程師；2026-07-13 Prefect 宣布收購 Dagster Labs，Dagster 與 Dagster+ 維持原名、開源授權與路線圖[^pf-intro][^pf-dagster]。

### Spotify Luigi

Luigi 是 Spotify 於 2012 年開源的 Python 批次工作流模組，官方說明其目的在處理長時間批次流程的「管線接線」：串接任務、自動化、處理失敗；概念上類似 GNU Make、Oozie 或 Azkaban，但不綁定 Hadoop[^lg-home]。

- **工作流模型**：任務繼承 `luigi.Task`，實作 `requires()`（宣告依賴）、`run()`（實際計算）與 `output()`（回傳 Target）；參數（Parameter）用於參數化任務，依賴與參數以 Python 程式碼表達，而非 XML 或設定 DSL[^lg-workflows]。
- **Target 與冪等性**：Target 代表檔案、HDFS 檔案、資料庫紀錄或檢查點，唯一必要方法是 `exists()`；當任務的所有輸出 Target 存在時，Luigi 即視為該任務完成並跳過執行。Luigi 亦提供本機與 HDFS 的檔案系統抽象，確保檔案操作具原子性，避免管線因部分寫入而崩潰[^lg-home][^lg-workflows]。
- **執行模型**：Worker 在自身程序內排程並執行任務，不會將執行轉移給其他節點，因此除錯容易、部署簡單，但官方也明言「Luigi 不會免費給你擴展性」，在任務數量達到數千以前通常不是問題[^lg-home][^lg-exec]。
- **中央排程器**：`luigid` 為單執行緒中央排程器，允許任務啟動 `run()`，並確保同一任務不會同時在多個 Worker 或機器上執行；它也提供相依圖視覺化（預設連接埠 8082）。官方強調中央排程器**不執行任何工作、不協助任務平行化**，也沒有中央程序會自動觸發任務，週期性執行需透過 cron 或常駐程序觸發[^lg-central]。
- **設計限制**：Luigi 假設每個任務是相當大的工作塊，雖可排程數千個任務，但設計上不打算擴展到數萬個以上；官方明確指出不支援執行分散化，當 Worker 每天執行數千個任務時，Worker 節點會過載。此外 Luigi 不內建觸發器，需依賴 crontab 等外部機制[^lg-design][^lg-central]。
- **維護狀態**：Luigi 由 Spotify 資料團隊維護，2026-05-07 發布 3.8.1，支援 Python 3.10 至 3.14，並非停止維護的專案[^lg-rel][^lg-gh]。

## 核心差異比較

### 1. 工作流定義與心智模型

- **Airflow**：以「DAG 先定義、再執行」為主，DAG 結構在排程器解析時即確定；TaskFlow API 讓撰寫更接近 Python，但資料傳遞仍受 XCom 與任務邊界影響[^af-dags][^af-xcom]。Airflow 3 新增 DAG 版本管理，DAG Run 會依啟動時的版本執行到底[^af-30]。
- **Prefect**：以「Python 函式即工作流」為主，流程在執行時自行建立圖形，條件分支、迴圈與動態任務是核心能力，而非外掛[^pf-intro][^pf-flows]。
- **Luigi**：以「任務與目標的依賴解析」為主，接近 Make 的思維：宣告我要產生什麼（Target）、需要哪些上游任務（`requires()`），由框架遞迴解析並執行[^lg-home][^lg-workflows]。

### 2. 排程與觸發

- **Airflow**：內建排程器是完整編排器，持續監控 DAG、評估依賴、觸發任務實例並管理重試；支援 cron、Timetable、Asset 資料感知排程與事件驅動排程[^af-arch][^af-assets]。
- **Prefect**：提供排程與事件驅動自動化，Flow 可由 cron／間隔／RRule 排程、API 呼叫、外部事件或 Webhook 觸發；控制平面負責任務建立與排程，Flow Run 建立後可獨立執行[^pf-deploy][^pf-auto]。
- **Luigi**：刻意不提供觸發器，官方要求使用者以 cron 或常駐程序週期性啟動；中央排程器只協調去重與顯示狀態[^lg-design][^lg-central]。

### 3. 動態工作流能力

- **Airflow**：支援動態任務映射（`expand()`、`expand_kwargs()`、任務群組映射、map-and-reduce、條件過濾），3.4 再加入 Task Loops；但整體 DAG 骨架仍需在解析時可被辨識[^af-dtm][^af-34]。
- **Prefect**：原生 Python 控制流可在執行期決定是否建立任務、建立多少任務，並以 `.map()` 併發執行；官方文件將其列為與 Airflow 的核心差異[^pf-intro][^pf-tasks]。
- **Luigi**：依賴透過 `requires()` 以 Python 表達，可包含日期運算與遞迴，因此具備一定的程式化依賴能力；但沒有像 Prefect 般以執行期動態分支為核心的設計，也沒有事件驅動觸發[^lg-workflows][^lg-design]。

### 4. 執行架構與部署複雜度

- **Airflow**：多元件分散式架構，包含 Scheduler、DAG Processor、API Server、Metadata DB，以及依 Executor 而定的 Worker、Message Queue、Triggerer；可獨立擴展各元件，但部署與維運成本最高[^af-arch][^af-exec]。
- **Prefect**：可單一指令啟動自架 Server（SQLite 預設），也可使用 Prefect Cloud；Worker 以出站連線輪詢 Work Pool，執行環境可為程序、Docker、Kubernetes、ECS 等，部署彈性高且入門門檻較低[^pf-server][^pf-workers][^pf-deploy]。
- **Luigi**：只需 Worker 程序與 `luigid` 中央排程器，部署最簡單；但 Worker 在自身程序內執行任務，沒有內建分散式執行能力[^lg-exec][^lg-design]。

### 5. 狀態管理、重試與冪等性

- **Airflow**：任務狀態記錄於 Metadata Database，支援任務層級重試、重試延遲、重試策略與清除（clear）後重跑；XCom 僅適合小量資料，且重試時會清除，不可當作持久狀態使用[^af-tasks][^af-xcom]。
- **Prefect**：Flow Run 與 Task Run 皆有狀態生命週期；快取以輸入與程式碼雜湊為基礎，需搭配結果持久化，適合昂貴且輸入可重現的計算；全域併發限制以租約避免 Worker 崩潰後槽位永久占用[^pf-flows][^pf-cache]。
- **Luigi**：以「輸出 Target 是否存在」作為完成判斷，天然具備檔案層級的冪等性；重新執行時已完成的任務會被跳過，但這種模型假設輸出可被可靠檢查，且不適合把狀態存放在資料庫以外的複雜交易情境[^lg-home][^lg-workflows]。

### 6. 生態系、整合與可觀測性

- **Airflow**：80 多個 provider 套件與大量 operator／hook，涵蓋主要雲端、資料倉儲與資料庫；Web UI 提供 DAG 圖、任務狀態、日誌、Gantt、日曆與變數／連線管理，並有 SLA 與重試策略等企業功能[^af-what][^af-tasks]。
- **Prefect**：提供現代化 UI、Flow Run 即時監控、日誌、狀態追蹤與 Automations；整合數量少於 Airflow，但核心部署與事件能力完整[^pf-intro][^pf-auto]。
- **Luigi**：提供基本相依圖視覺化與任務狀態，但缺少 Airflow 等級的任務管理、日誌檢視與豐富整合；官方文件描述的功能範圍本身即較精簡[^lg-central][^lg-design]。

### 7. 擴展性

- **Airflow**：透過 Celery、Kubernetes、ECS、Edge 等 Executor 將任務分散至多個 Worker，適合大量 DAG 與任務的生產環境；排程器本身可能成為瓶頸，因此 Airflow 3 將 API Server 與 DAG Processor 分離以改善擴展性與安全隔離[^af-arch][^af-exec]。
- **Prefect**：以 Work Pool／Worker 將 Flow Run 分散到基礎設施，Task 層級可用 Dask 或 Ray Task Runner 分散至叢集；官方主張控制平面不追蹤每個 Task，瓶頸可由可水平擴展的 API 承接[^pf-workers][^pf-runner]。
- **Luigi**：官方明言不支援執行分散化，設計上僅適合數千至數萬個任務以下；大量任務會使 Worker 節點過載[^lg-design]。

## 架構示意

```mermaid
flowchart TB
  subgraph AF["Apache Airflow 3.x"]
    A1["DAG Bundle"] --> A2["DAG Processor"]
    A2 --> A3[("Metadata Database")]
    A4["Scheduler"] --> A3
    A4 --> A5["Executor / Workers"]
    A5 --> A6["API Server / Web UI"]
    A6 --> A3
  end

  subgraph PF["Prefect 3.x"]
    P1["@flow / @task 程式碼"] --> P2["Prefect Server 或 Prefect Cloud（API + DB + UI）"]
    P3["Workers / Work Pools"] --> P2
    P3 --> P4["執行 Flow Run"]
  end

  subgraph LG["Spotify Luigi"]
    L1["cron 或外部觸發"] --> L2["Worker 程序（程序內執行 Task）"]
    L2 --> L3["luigid 中央排程器（去重與視覺化）"]
    L2 --> L4["Target：輸出存在即視為完成"]
  end
```

## 選型建議

```mermaid
flowchart TD
  Q1{"是否需要大量現成連接器、<br/>複雜依賴、後填與企業治理？"}
  Q1 -->|是| AF["Apache Airflow"]
  Q1 -->|否| Q2{"工作流是否需要在執行期<br/>依資料動態分支、迴圈、<br/>或由事件驅動？"}
  Q2 -->|是| PF["Prefect"]
  Q2 -->|否| Q3{"是否只是小型批次依賴鏈，<br/>且可用檔案／Target 判斷完成？"}
  Q3 -->|是| LG["Spotify Luigi"]
  Q3 -->|否| Q4{"團隊是否偏好最低維運門檻<br/>與原生 Python 體驗？"}
  Q4 -->|是| PF
  Q4 -->|否| AF
```

- **適合 Apache Airflow 的情境**：企業級批次 ETL／ELT、需整合多種雲端與資料倉儲服務、需要完整後填與資料區間重跑、多團隊協作與權限治理、既有 Airflow 生態與平台團隊投資；亦適合需要明確審計軌跡與 SLA 的受監管產業[^af-what][^af-assets][^af-arch]。
- **適合 Prefect 的情境**：資料科學與資料工程團隊希望以一般 Python 函式快速把腳本產品化、流程結構需依執行期資料動態決定、需要事件驅動與自動化、偏好混合雲（控制平面託管、執行留在自有基礎設施）與較低部署門檻[^pf-intro][^pf-deploy][^pf-workers]。
- **適合 Spotify Luigi 的情境**：小型至中型批次管線、以檔案或 HDFS 輸出作為完成依據、已存在 cron 排程與既有 Luigi 專案、需要極簡部署與容易除錯的單程序執行模型；不建議用於需要事件驅動、大規模分散式執行或豐富 UI 的新專案[^lg-home][^lg-design][^lg-central]。

## 批判性反思與限制

- **官方文件與廠商比較頁的偏誤**：Prefect 的「Prefect vs Airflow」頁面將 Airflow 描述為「靜態 DAG、集中式排程器瓶頸、僅支援輪詢」，並宣稱可節省 60–70% 成本；該頁是廠商行銷素材，選擇性呈現 Prefect 強項，且成本數據來自少數案例，不宜直接當成中立事實。Airflow 自 2.3 起已有動態任務映射、2.4 起有 Asset 排程、3.x 有事件驅動與 Task SDK，因此「Airflow 不支援動態管線」的說法並不準確，較精確的說法是兩者的動態模型與靜態骨架程度不同[^pf-compare][^af-dtm][^af-assets][^af-30]。
- **Airflow 官方文件亦具自我定位**：Airflow 文件坦承若偏好點擊操作而非寫程式，Airflow 可能不適合；其「Why Airflow?」論述強調廣大生態與內建 operator，讀者仍需自行評估維運成本[^af-what]。
- **Luigi 的維護狀態易被誤判**：部分第三方文章稱 Luigi 已停止維護或無重試能力，但 GitHub 顯示 2026 年仍有 3.8.x 系列發布，官方文件亦說明其設計限制而非專案終止；本報告以官方儲存庫與文件為準[^lg-rel][^lg-gh][^lg-design]。
- **GitHub stars 為快照**：stars 數會隨時間變動，本報告僅作為社群規模的粗略指標，不構成技術優劣的唯一依據[^af-gh][^pf-gh][^lg-gh]。
- **未涵蓋的面向**：本報告未實測三者效能、成本與學習曲線；不同部署模式（自架 vs 託管）與團隊規模會顯著改變結論，實際選型建議搭配概念驗證（PoC）與現有平台技能評估[^af-arch][^pf-deploy][^lg-design]。

## 結論

三者並非同一層級的完全替代品，而是對「編排」有不同定義：Airflow 是功能完整、以排程與生態系取勝的企業級編排平台；Prefect 是以開發者體驗與執行期動態性為核心的現代編排框架；Luigi 則是輕量、以 Target 與依賴解析為核心的批次工作流工具。若組織已具備平台團隊且需要大量整合與治理，Airflow 最穩健；若重視 Python 原生體驗、動態流程與事件驅動，Prefect 較合適；若是既有小型批次管線或需要極簡依賴解析，Luigi 仍可用，但應避免用於大規模或需要完整編排能力的場景[^af-what][^pf-intro][^lg-design]。

## 參考文獻

[^af-what]: Apache Airflow. (n.d.). *What is Airflow?* Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/index.html
[^af-arch]: Apache Airflow. (n.d.). *Architecture overview*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html
[^af-dags]: Apache Airflow. (n.d.). *DAGs*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html
[^af-dtm]: Apache Airflow. (n.d.). *Dynamic task mapping*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/dynamic-task-mapping.html
[^af-assets]: Apache Airflow. (n.d.). *Asset-aware scheduling*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html
[^af-tasks]: Apache Airflow. (n.d.). *Tasks*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html
[^af-xcom]: Apache Airflow. (n.d.). *XComs*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/xcoms.html
[^af-backfill]: Apache Airflow. (n.d.). *Backfill*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html
[^af-catchup]: Apache Airflow. (n.d.). *DAG Runs*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html
[^af-exec]: Apache Airflow. (n.d.). *Executors*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/executor/index.html
[^af-rel]: Apache Airflow. (2026-12-11). *Release notes (3.4.1)*. https://airflow.apache.org/docs/apache-airflow/3.4.1/release_notes.html
[^af-30]: Apache Airflow. (2025-04). *Apache Airflow 3.0 is here*. https://airflow.apache.org/blog/airflow-three-point-oh-is-here/
[^af-34]: Apache Airflow. (2026). *Introducing Apache Airflow 3.4.0*. https://airflow.apache.org/blog/airflow-3.4.0/
[^af-project]: Apache Airflow. (n.d.). *Project and community*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/project.html
[^af-license]: Apache Airflow. (n.d.). *License*. Retrieved 2026-12-23, from https://airflow.apache.org/docs/apache-airflow/stable/license.html
[^af-gh]: Apache Software Foundation. (n.d.). *apache/airflow* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/apache/airflow
[^pf-intro]: Prefect Technologies. (n.d.). *Introduction*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/get-started
[^pf-flows]: Prefect Technologies. (n.d.). *Flows*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/concepts/flows
[^pf-tasks]: Prefect Technologies. (n.d.). *Tasks*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/concepts/tasks
[^pf-workers]: Prefect Technologies. (n.d.). *Workers*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/concepts/workers
[^pf-deploy]: Prefect Technologies. (n.d.). *Deployments*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/concepts/deployments
[^pf-server]: Prefect Technologies. (n.d.). *Self-hosted Prefect server*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/concepts/server
[^pf-auto]: Prefect Technologies. (n.d.). *Automations*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/concepts/automations
[^pf-cache]: Prefect Technologies. (n.d.). *Caching*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/concepts/caching
[^pf-runner]: Prefect Technologies. (n.d.). *Task runners*. Retrieved 2026-12-23, from https://www.prefect.io/docs/v3/concepts/task-runners
[^pf-compare]: Prefect Technologies. (n.d.). *Prefect vs Airflow*. Retrieved 2026-12-23, from https://www.prefect.io/compare/airflow
[^pf-gh]: Prefect Technologies. (n.d.). *PrefectHQ/prefect* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/PrefectHQ/prefect
[^pf-rel]: Prefect Technologies. (2026-12-22). *Prefect 3.9.9* [Software release]. GitHub. https://github.com/PrefectHQ/prefect/releases/tag/3.9.9
[^pf-dagster]: Prefect Technologies. (2026-07-13). *Prefect acquires Dagster*. https://www.prefect.io/prefect-acquires-dagster
[^lg-home]: Spotify. (n.d.). *Luigi documentation*. Retrieved 2026-12-23, from https://luigi.readthedocs.io/en/stable/
[^lg-design]: Spotify. (n.d.). *Design and limitations*. Retrieved 2026-12-23, from https://luigi.readthedocs.io/en/stable/design_and_limitations.html
[^lg-central]: Spotify. (n.d.). *Central scheduler*. Retrieved 2026-12-23, from https://luigi.readthedocs.io/en/stable/central_scheduler.html
[^lg-exec]: Spotify. (n.d.). *Execution model*. Retrieved 2026-12-23, from https://luigi.readthedocs.io/en/stable/execution_model.html
[^lg-workflows]: Spotify. (n.d.). *Workflows*. Retrieved 2026-12-23, from https://luigi.readthedocs.io/en/stable/workflows.html
[^lg-gh]: Spotify. (n.d.). *spotify/luigi* [Computer software]. GitHub. Retrieved 2026-12-23, from https://github.com/spotify/luigi
[^lg-rel]: Spotify. (2026-05-07). *Release 3.8.1* [Software release]. GitHub. https://github.com/spotify/luigi/releases
[^lg-license]: Spotify. (n.d.). *License*. GitHub. Retrieved 2026-12-23, from https://github.com/spotify/luigi/blob/master/LICENSE
[^int]: Integrate.io. (n.d.). *Airflow vs Luigi*. Retrieved 2026-12-23, from https://www.integrate.io/blog/airflow-vs-luigi/
