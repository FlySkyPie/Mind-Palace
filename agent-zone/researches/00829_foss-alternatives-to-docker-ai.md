# Docker AI 功能套件的自由開源軟體 (FOSS) 替代方案

> 本報告為獨立文件，所有背景知識皆收錄於報告內。撰寫日期：2026-11-27。

## 摘要

Docker 近年將其產品線大舉擴張至人工智慧 (AI) 領域，形成一組被統稱為「Docker AI」的功能套件。然而，這些功能的授權狀態差異極大：有些是 Apache-2.0 的完整開源專案，有些則是綁定 Docker 訂閱條款的專有 SaaS。本報告首先拆解「Docker AI」究竟包含哪些元件、各自的授權與商業限制，接著針對每一個元件，系統性地列出目前可用的自由開源軟體 (Free and Open Source Software，以下簡稱 FOSS) 替代方案，並附上授權條款與 GitHub 星數作為社群採納度的客觀指標。

需要先釐清的是，「Docker AI image」這個說法本身具有歧義。它可能指涉三種不同的東西：

1. **Docker 官方推出的 AI 相關功能**（Gordon、Docker Model Runner、MCP Toolkit 等），這些功能本身以容器映像 (image) 形式散布或操作映像；
2. **可執行 AI 推論的容器映像**（例如 Ollama、vLLM、LocalAI 的官方映像）；
3. **由 Docker Desktop 代管、可用來跑 AI 工作負載的本地執行環境**。

由於無法從使用者原句確定語意，本報告採取最廣義的詮釋：**逐一分析 Docker AI 套件中每一個以「Docker 專有」為特徵的元件，並為每一個元件找出對應的 FOSS 替代品**。讀者可依自身需求，逕行跳至對應章節。

---

## 一、Docker AI 套件拆解：哪些是專有、哪些是開源？

Docker 的 AI 功能並非單一產品，而是由數個子系統構成。理解替代方案的關鍵，在於先認清每一個子系統的開放程度。下圖呈現其分類架構。

```mermaid
flowchart TB
    A["Docker AI 功能套件"] --> B["AI 助理層"]
    A --> C["模型執行層"]
    A --> D["協定／工具接取層"]
    A --> E["供應鏈安全層"]

    B --> B1["Gordon / docker ai<br/>專有 SaaS"]
    B --> B2["Docker Agent (cagent)<br/>Apache-2.0 開源"]

    C --> C1["Docker Model Runner<br/>Apache-2.0 開源"]
    C --> C2["MCP Toolkit GUI<br/>隨 Docker Desktop 提供"]

    D --> D1["MCP Gateway<br/>MIT 開源"]
    D --> D2["MCP Catalog (Docker Hub)<br/>混合授權"]

    E --> E1["Docker Scout CLI<br/>專有授權，僅釋出二進位"]
    E --> E2["Scout 分析後端<br/>專有 SaaS"]

    classDef proprietary fill:#f8d7da,stroke:#b02a37,color:#000
    classDef oss fill:#d1e7dd,stroke:#146c43,color:#000
    classDef mixed fill:#fff3cd,stroke:#997404,color:#000

    class B1,E1,E2 proprietary
    class B2,C1,D1 oss
    class C2,D2 mixed
```

### 1.1 Gordon（`docker ai` 助理）—— 專有

Gordon 是 Docker 的旗艦 AI 助理，可分析使用者的 Docker 環境、提出修正建議，並在使用者核准後執行指令。它能解釋 Docker 概念、撰寫與修改 Dockerfile、透過讀取日誌偵錯容器故障，並管理容器、映像、磁碟區與網路[^gordon-docs]。Gordon 出現在四個介面：Docker Desktop 側邊欄、`docker ai` 命令列、Docker Hub 儲存庫頁面，以及 docs.docker.com[^gordon-docs]。

其開放程度必須分開評估：

- **Docker Desktop 與命令列版本**：需要登入 Docker 帳號，並計入方案的使用額度[^gordon-docs]。
- **Docker Hub 與 docs.docker.com 版本**：免費、不需 Docker 帳號或 Docker Desktop，但**無法存取使用者的 Docker 環境**[^gordon-docs]。

Docker 官方文件頁面通篇未提及任何開源授權、原始碼儲存庫或「open source」字樣[^gordon-docs]，顯示 Gordon 為專有產品。其後端執行於 Docker 自家伺服器上，前端則隨 Docker Desktop 散布。

此外，Docker Desktop 本身的授權門檻會連帶影響 Gordon 的可用性。Docker Desktop 對以下對象免費：**員工少於 250 人且年營收低於 1,000 萬美元的小型企業、個人使用、教育用途、非商業開源專案**；超出此範圍的商業使用、政府機構與大型組織則**需要付費訂閱**[^desktop-license]。

這意味著：一家 250 人以上的公司若想在商業環境使用 Gordon，除了 AI 助理本身的用量限制外，還需負擔 Docker Desktop 的訂閱費用。

### 1.2 已經開源的 Docker 元件

值得注意的是，Docker 並非將所有 AI 功能都做成專有。以下元件確為開源專案，本報告列出的「替代方案」對它們而言並非取代關係，而是可在同一架構中互換的同級方案：

| Docker 元件 | 授權 | 儲存庫 | 星數 |
|---|---|---|---|
| Docker Model Runner | Apache-2.0 | `docker/model-runner` | 668 |
| Docker Agent（原名 cagent） | Apache-2.0 | `docker/docker-agent` | 4,723 |
| Docker MCP Gateway | MIT | `docker/mcp-gateway` | 1,650 |

上述星數為 2026-11-27 透過 GitHub API 查詢所得[^gh-api]。

其中 Docker Model Runner 是一套可在本機拉取、執行與供應 AI 模型的工具，底層使用 llama.cpp，並以 OCI 工件 (artifact) 形式封裝模型，對外提供 OpenAI 相容的 REST API[^dmr-repo]。Docker MCP Gateway 則是 `docker mcp` 命令列外掛與閘道後端，負責在隔離容器中管理 Model Context Protocol (MCP) 伺服器的生命週期、驗證與工具探索[^mcp-gw-repo]。

換言之，**真正需要尋找 FOSS 替代品的核心痛點，是 Gordon（AI 助理）、Docker Scout（供應鏈安全）、Docker Model Runner 的封裝與執行體驗，以及 MCP Catalog 的策展內容**。以下章節依序處理。

---

## 二、容器執行環境：取代 Docker Desktop 的 FOSS 選項

若使用者的實際需求是「在本地跑 AI 容器，但不想被 Docker Desktop 的授權條款綁住」，則首要替代對象是 Docker Desktop 這個**代管程式**，而非容器引擎本身。容器映像的 OCI 標準是開放的，任何相容引擎都能執行。

| 專案 | 定位 | 授權 | 星數 | 能否執行 Docker 映像 |
|---|---|---|---|---|
| Podman | 無常駐程序的容器引擎 | Apache-2.0 | 33,405 | 是，指令列高度相容 |
| Podman Desktop | 圖形化容器管理介面 | Apache-2.0 | 8,216 | 是 |
| nerdctl + containerd | containerd 的 Docker 相容 CLI | Apache-2.0 | 10,500 | 是，支援 Compose |
| Rancher Desktop | 桌面容器／Kubernetes 管理 | Apache-2.0 | 7,426 | 是 |
| Colima | macOS／Linux 上的最小化容器執行環境 | MIT | 31,857 | 是 |
| Lima | macOS 上的 Linux 虛擬機管理器 | Apache-2.0 | 22,494 | 是（透過 Docker／nerdctl） |
| Incus | 系統容器與虛擬機管理器 | Apache-2.0 | 6,731 | 間接（容器內執行 Docker） |
| Apptainer | HPC／科研導向應用容器 | BSD-3-Clause | 2,034 | 是（可拉取 Docker／OCI 映像） |

資料來源為各專案 GitHub 儲存庫於 2026-11-27 的 API 查詢結果[^gh-api]。須注意 `containers/podman` 目前已重新導向至 `podman-container-tools/podman`[^podman-repo]，此為 Podman 專案治理調整後的結果。

**Podman** 是最直接的替代品。它與 Docker 最大的架構差異在於**無常駐守護程序 (daemonless)**，這在安全性與資源佔用上具有優勢，並原生支援無 root 執行。Podman Desktop 則提供對應 Docker Desktop 的圖形介面[^podman-desktop]。

**Colima** 與 **Lima** 主要面向 macOS 使用者——由於 macOS 無法原生執行 Linux 容器，必須透過輕量虛擬機。Colima 以 Lima 為底層，封裝成更易用的命令列工具[^colima]。

**Apptainer**（前身為 Singularity）值得特別一提：它專為高效能運算 (HPC) 與科研環境設計，使用單一檔案的 SIF 容器格式並支援密碼學簽章，可直接 `apptainer pull docker://...` 拉取 Docker 映像[^apptainer]。在需要 GPU 加速的科研 AI 工作負載中，它是常見選擇。

---

## 三、本地 AI 模型執行：取代 Docker Model Runner 的 FOSS 選項

Docker Model Runner 的核心價值有二：(1) 以容器化的方式在本機執行 LLM；(2) 提供 OpenAI 相容 API。FOSS 生態在這兩點上都有成熟替代品。

```mermaid
flowchart LR
    N["本地 AI 模型執行需求"] --> P1["需要容器化<br/>模型封裝"]
    N --> P2["只需要<br/>簡單易用"]
    N --> P3["需要<br/>生產級吞吐"]

    P1 --> R1["RamaLama"]
    P1 --> R2["LocalAI (oci://)"]
    P2 --> R3["Ollama"]
    P2 --> R4["GPT4All / Jan"]
    P3 --> R5["vLLM"]
    P3 --> R6["llama.cpp llama-server"]

    classDef pick fill:#cfe2ff,stroke:#0a58ca,color:#000
    class R1,R3,R5 pick
```

### 3.1 通用本地模型執行器

| 專案 | 授權 | 星數 | 特性 |
|---|---|---|---|
| Ollama | MIT | 188,288 | 最普及的本地 LLM 執行器，內建模型庫與 OpenAI 相容 API |
| llama.cpp / llama-server | MIT | 136,478 | C/C++ 推論引擎，GGUF 格式，許多工具的底層引擎 |
| LocalAI | MIT | 50,576 | 支援 LLM、視覺、語音、影像，80+ 後端，支援 `oci://` 模型來源 |
| GPT4All | MIT | 77,347 | 桌面應用，附 Python 綁定與 Docker 化 API 伺服器 |
| Jan | Apache-2.0 | 46,229 | 全離線桌面應用，本地 `:1337` 提供 OpenAI 相容 API |
| text-generation-webui | AGPL-3.0 | 47,757 | 多後端（llama.cpp／ExLlama／Transformers）網頁介面與 API |
| llamafile | Apache-2.0 / MIT | 26,732 | 以單一可執行檔散布模型，跨平台免安裝 |
| vLLM | Apache-2.0 | 97,686 | 生產級高吞吐推論引擎，PagedAttention、連續批次處理 |
| Podman AI Lab | Apache-2.0 | 304 | Podman Desktop 擴充套件，提供模型配方目錄與遊樂場 |

資料來源同上[^gh-api]。授權資訊特別說明：`mozilla-ai/llamafile` 於 GitHub API 回報為 `NOASSERTION`，但其專案為程式碼採 Apache-2.0、llama.cpp／whisper.cpp 修補採 MIT 的雙軌授權[^llamafile]；`janhq/jan` 亦被 API 標為 `NOASSERTION`，惟專案頁面載明為 Apache-2.0[^jan]。

**Ollama** 是使用體驗上最接近 Docker Model Runner 的方案，且星數遠高於其他同類工具[^ollama]。其模型封裝使用 Modelfile 格式而非 OCI 工件，這是與 Docker Model Runner 最主要的架構差異。

**RamaLama** 則在架構理念上最貼近 Docker Model Runner——它由 Red Hat／containers 團隊開發，以 OCI 容器形式拉取並供應模型，可從 Hugging Face、Ollama 登錄檔或 OCI 登錄檔取得模型[^ramalama]。若使用者重視「模型即 OCI 工件」的標準化流程，RamaLama 是最對應的 FOSS 選擇。

**Podman AI Lab** 是 Podman Desktop 的官方擴充套件，提供精選模型配方、遊樂場與推論伺服器，全部在 Podman 容器中執行，可視為 Docker Desktop AI 功能的直接對應物[^ai-lab]。

### 3.2 OCI 模型封裝：取代 Docker Model Runner 的封裝機制

Docker Model Runner 將模型視為 OCI 工件，這是其最具架構意義的特徵。FOSS 生態中已有專門處理此問題的專案與標準。

| 專案 | 類型 | 授權 | 星數 |
|---|---|---|---|
| ORAS | 通用 OCI 工件推送／拉取工具 | Apache-2.0 | 2,516 |
| KitOps | 專為 AI/ML 專案設計的 OCI 封裝工具 | Apache-2.0 | 1,453 |
| ModelPack 規範 | 模型 OCI 封裝的廠商中立標準 | Apache-2.0 | 242 |

**ORAS**（OCI Registry as Storage）是 CNCF 專案，提供命令列與 Go 函式庫，可將任意檔案或目錄推送為 OCI 工件、儲存於任何相容的容器登錄檔[^oras]。它是所有 OCI 模型散布機制的基礎建設。

**KitOps** 同樣是 CNCF 專案，專為 AI/ML 工作流程設計，將模型權重、資料集、程式碼與設定打包為 OCI 工件（稱為 ModelKit），支援選擇性解包（只拉取模型、不拉取資料集），並與 MLflow、KServe、Kubeflow 整合，實作 ModelPack 規範且相容於 Cosign 簽章[^kitops]。這是功能上最完整的 FOSS 對應方案。

---

## 四、MCP 閘道與工具接取層的 FOSS 替代方案

Docker MCP Toolkit 由三部分組成：**MCP Catalog**（策展的 300+ MCP 伺服器清單）、**MCP Toolkit**（Docker Desktop 內的圖形化管理介面）、**MCP Gateway**（`docker mcp` 命令列與路由後端）。其中 MCP Gateway 本身已是 MIT 開源[^mcp-gw-repo]，因此替代需求主要落在「是否有其他自架閘道與登錄檔選擇」。

| 專案 | 定位 | 授權 | 星數 |
|---|---|---|---|
| IBM MCP Context Forge | MCP／A2A／REST 統一 AI 閘道與登錄檔 | Apache-2.0 | 4,894 |
| MCPHub | 自架 MCP 閘道與控制平面，附網頁儀表板 | Apache-2.0 | 2,765 |
| MCP Gateway & Registry (agentic-community) | 企業級閘道與登錄檔，支援 OAuth 與聯邦 | Apache-2.0 | 1,064 |
| tbxark/mcp-proxy | Go 語言輕量 MCP 代理 | MIT | 747 |
| punkpeye/mcp-proxy | TypeScript 的 stdio 轉 HTTP／SSE 代理 | MIT | 300 |

**IBM MCP Context Forge** 星數最高，可置於任何 MCP、A2A 或 REST／gRPC API 之前，提供統一端點、集中式探索、護欄與可觀測性，並支援外掛、聯邦與 JWT 驗證[^context-forge]。

**MCPHub** 是功能最完整的自架方案，具備智慧路由（向量語意搜尋）、每位使用者加密憑證、OAuth 2.0（同時支援客戶端與伺服器端）、社群登入、伺服器群組、網頁儀表板、健康檢查與工具呼叫記錄[^mcphub]。

需要指出的關鍵差異是：**Docker MCP Catalog 的價值在於「已驗證的策展內容」，而非軟體本身**。上述 FOSS 工具提供的是閘道與管理機制，但策展清單仍需自行建立，或改用社群登錄檔。

---

## 五、容器映像弱點掃描：取代 Docker Scout 的 FOSS 選項

Docker Scout 是 Docker 的供應鏈安全平台，分析容器映像、產生軟體物料清單 (SBOM)、比對 CVE 資料庫並提供政策建議。其命令列外掛以二進位形式釋出，授權為 Docker 訂閱服務條款而非 OSI 認證的開源授權[^scout-cli]。

| 專案 | 授權 | 星數 | 掃描 OCI／Docker 映像 | 產生 SBOM |
|---|---|---|---|---|
| Trivy | Apache-2.0 | 39,814 | 是 | 是 |
| Grype | Apache-2.0 | 13,356 | 是 | 是（掃描 SBOM） |
| OSV-Scanner | Apache-2.0 | 11,643 | 是 | 是 |
| Clair | Apache-2.0 | 11,102 | 是 | 否 |
| Syft | Apache-2.0 | 9,980 | 是 | 是（主要用途） |
| Dockle | Apache-2.0 | 3,299 | 是 | 否（為映像 linter） |

**Trivy** 是最接近一站式替代的方案，單一工具即可掃描容器映像、檔案系統、Git 儲存庫與 Kubernetes，並原生產生 CycloneDX／SPDX 格式的 SBOM[^trivy]。

**Syft + Grype** 是 Anchore 建議的模組化組合：Syft 負責從映像產生 SBOM，Grype 負責消費該 SBOM 進行弱點比對，兩者合併即可複製 Docker Scout 的核心功能[^syft][^grype]。**Clair** 定位不同——它是伺服器端的弱點靜態分析服務，透過 API 索引映像並比對弱點資料庫，本身不產生 SBOM，需較多基礎設施才能運行[^clair]。**Dockle** 則嚴格說來不是弱點掃描器，而是檢查 CIS 基準與 Dockerfile 最佳實踐的映像 linter（例如避免 root 使用者、避免在環境變數中放置機密）[^dockle]。

---

## 六、AI 命令列代理：取代 Gordon 的 FOSS 選項

Gordon 的差異化能力在於「理解容器環境並代為執行 Docker 指令」。FOSS 生態中已有數個具備終端機存取能力、支援 MCP 的 AI 代理可承擔類似工作。

```mermaid
flowchart TB
    G["Gordon 的兩項核心能力"] --> A["讀取環境並執行<br/>容器／Shell 指令"]
    G --> B["需要模型供應者<br/>中立性"]

    A --> C1["OpenHands<br/>原生 Docker 沙箱"]
    A --> C2["Goose<br/>Container Use MCP"]
    A --> C3["Cline / Aider<br/>終端機執行"]

    B --> D1["OpenCode<br/>75+ 供應者"]
    B --> D2["Qwen Code<br/>可跑本地模型"]

    classDef best fill:#d1e7dd,stroke:#146c43,color:#000
    class C1,C2 best
```

| 代理 | 授權 | 星數 | 容器／終端機能力 | MCP 支援 |
|---|---|---|---|---|
| OpenCode | MIT | 229,530 | 終端機原生 TUI，可無頭執行 | 是 |
| OpenAI Codex CLI | Apache-2.0 | 136,635 | 終端機原生代理 | 是 |
| Gemini CLI | Apache-2.0 | 109,223 | 附 Dockerfile 與沙箱文件，可無頭執行 | 是 |
| OpenHands | MIT | 94,445 | 預設在 Docker 沙箱中執行代理 | 是 |
| Cline | Apache-2.0 | 71,941 | 命令列與 IDE，可排程與無頭執行 | 是 |
| Goose | Apache-2.0 | 57,056 | Container Use MCP 提供隔離開發環境 | 是（MCP 優先） |
| Aider | Apache-2.0 | 50,282 | 終端機原生，具 Docker 模式 | 有限 |
| Continue | Apache-2.0 | 36,579 | 命令列與 IDE 擴充 | 是 |
| Qwen Code | Apache-2.0 | 30,976 | 命令列、桌面與網頁，支援沙箱 | 是 |

資料來源為各專案 GitHub API 查詢結果[^gh-api]。須注意 `sst/opencode` 已重新導向至 `anomalyco/opencode`，`block/goose` 亦已移轉至 `aaif-goose/goose`（由 Linux Foundation 旗下的 AAIF 治理），舊網址會回傳 404[^gh-api]。

**OpenHands**（前身為 OpenDevin）在容器整合上最為深入——它預設在沙箱化的 Docker 容器中執行代理，支援每次對話一個容器的多重沙箱模式，並可在沙箱內執行 MCP 伺服器[^openhands]。若需求是「讓 AI 代理安全地操作容器環境」，這是最貼近 Gordon 使用情境的 FOSS 方案。

**Goose** 則以 MCP 為第一級架構，其「Container Use MCP」是內建伺服器，專門提供基於 Docker 與寫時複製 (copy-on-write) 檔案系統的隔離開發環境[^goose]。

**Aider** 較不具代理性，但在需要精準、手術式程式碼修改與 Git 整合的場景中評價最佳[^aider]。**OpenCode** 擁有最高的星數與最廣的模型供應者支援，適合重視模型選擇自由度的使用者[^opencode]。

須留意兩項生態變動：**Continue 已被 Cursor 收購**，其儲存庫轉為唯讀，不建議新專案採用；2026 年的這項變動使 Continue 從「活躍專案」變為「封存專案」，使用前應確認最新狀態。

---

## 七、綜合對照與建議

下表將「Docker 專有元件」與對應的 FOSS 首選方案並列，作為快速索引。

| Docker 專有／受限元件 | FOSS 首選 | 備選 | 授權 |
|---|---|---|---|
| Docker Desktop（授權門檻） | Podman + Podman Desktop | Rancher Desktop、Colima | Apache-2.0 |
| Gordon（`docker ai`） | OpenHands | Goose、Cline、Aider | MIT |
| Docker Model Runner 執行體驗 | Ollama | LocalAI、Jan | MIT |
| Docker Model Runner 的 OCI 封裝 | RamaLama | KitOps + ORAS | MIT |
| MCP Toolkit／Catalog 管理層 | MCPHub | IBM MCP Context Forge | Apache-2.0 |
| Docker Scout | Trivy | Syft + Grype、OSV-Scanner | Apache-2.0 |
| Docker Desktop 的 AI 遊樂場 | Podman AI Lab | LocalAI 內建網頁介面 | Apache-2.0 |

### 三種典型組合

**若目標是「完全取代 Docker Desktop 的 AI 體驗」**：
Podman Desktop + Podman AI Lab + RamaLama。這組全部為 Apache-2.0 或 MIT 授權，架構上以 OCI 為中心，與 Docker 生態的相容性最高，且完全不觸及 Docker 訂閱條款。

**若目標是「取代 Gordon 的 AI 助理功能」**：
OpenHands（重視容器沙箱隔離）或 Goose（重視 MCP 原生整合）。兩者皆可搭配本地模型（透過 Ollama 或 Docker Model Runner 本身），避免將環境資訊送往外部 SaaS。

**若目標是「取代 Docker Scout 的供應鏈安全」**：
Trivy 單獨使用即可覆蓋大多數需求；若組織已有 Anchore 生態，則採用 Syft + Grype 的模組化組合。

---

## 八、來源的批判性反思

本報告在方法與來源上有數點必須揭露的限制，讀者應據此調整對結論的信任程度。

**第一，星數的時效性與意義有限。** 本報告所有星數均為 2026-11-27 透過 GitHub API 查詢所得[^gh-api]，為單一時點的橫斷面資料。星數反映的是歷史關注度累積，而非當前維護活躍度、程式碼品質或安全性。例如 Continue 擁有 36,579 星卻已因被收購而封存，正是「星數不等於現況」的明證。此外，本報告未逐一評估各專案的提交頻率、未解決議題數量或發布節奏，這些才是判斷專案健康度的更佳指標。

**第二，儲存庫重新導向造成引用歧義。** 查證過程中發現三個主要專案的網址已變更：`containers/podman` 導向 `podman-container-tools/podman`[^podman-repo]、`sst/opencode` 導向 `anomalyco/opencode`、`block/goose` 導向 `aaif-goose/goose` 且舊網址回傳 404[^gh-api]。這意味著二手資料（部落格、教學文章）中較舊的網址可能已失效，且專案治理主體的變更往往伴隨授權或路線圖調整的風險。

**第三，授權欄位的自動化判讀存在誤差。** GitHub API 對部分專案回傳 `NOASSERTION`，無法自動識別授權。本報告對這些案例改以專案頁面的人工判讀補充，包括 llamafile（Apache-2.0 / MIT 雙軌）[^llamafile]、Jan（Apache-2.0）[^jan]、Apptainer（BSD-3-Clause）[^apptainer]、open-webui（自訂授權）[^open-webui]。其中 **Open WebUI 特別值得警惕**：其授權要求保留品牌標示，並非標準 OSI 開源授權，嚴格而言不符 FOSS 定義，因此未被列入本報告的替代方案推薦。

**第四，Docker 元件的分類可能隨時間改變。** Docker 對其 AI 功能的開放策略正在動態調整——Gordon 與 Scout 維持專有，但 Model Runner、Docker Agent、MCP Gateway 均已開源[^gh-api]。這種「部分開源」策略意味著今日屬專有的元件明日可能開源，讀者應以 Docker 官方文件為準，而非依賴本報告的時點快照。此外，Docker 官方文件頁面並未載明 Gordon 的初次發布或正式上市日期[^gordon-docs]，本報告因此未提供相關時間資訊，而非臆測填補。

**第五，功能等價性未經實測。** 本報告的替代關係主要基於功能描述與官方文件的比對，並未在相同硬體與工作負載下實測各方案的效能、相容性或穩定性。特別是「能否執行 Docker 映像」一欄，其結論源自各專案宣稱的相容性（例如 Podman 的指令別名機制、Apptainer 的 `docker://` 拉取協定），實際相容程度可能因映像的特定功能（如特定儲存驅動、systemd 整合）而有落差。生產環境採用前，仍應以實際工作負載驗證。

---

## 參考文獻

[^gh-api]: GitHub. (n.d.). *Repository metadata API* [Data set]. Retrieved 2026-11-27, from https://api.github.com/repos/

[^gordon-docs]: Docker Inc. (n.d.). *Gordon*. Docker Documentation. Retrieved 2026-11-27, from https://docs.docker.com/ai/gordon/

[^desktop-license]: Docker Inc. (n.d.). *Docker Desktop license agreement*. Docker Documentation. Retrieved 2026-11-27, from https://docs.docker.com/subscription/desktop-license/

[^dmr-repo]: Docker Inc. (n.d.). *docker/model-runner* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/docker/model-runner

[^mcp-gw-repo]: Docker Inc. (n.d.). *docker/mcp-gateway* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/docker/mcp-gateway

[^scout-cli]: Docker Inc. (n.d.). *docker/scout-cli* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/docker/scout-cli

[^podman-repo]: Podman Container Tools. (n.d.). *podman-container-tools/podman* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/podman-container-tools/podman

[^podman-desktop]: Podman Desktop. (n.d.). *podman-desktop/podman-desktop* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/podman-desktop/podman-desktop

[^colima]: Abiosoft. (n.d.). *abiosoft/colima* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/abiosoft/colima

[^apptainer]: Apptainer Project. (n.d.). *apptainer/apptainer* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/apptainer/apptainer

[^ollama]: Ollama. (n.d.). *ollama/ollama* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/ollama/ollama

[^ramalama]: Containers Project. (n.d.). *containers/ramalama* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/containers/ramalama

[^ai-lab]: Containers Project. (n.d.). *containers/podman-desktop-extension-ai-lab* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/containers/podman-desktop-extension-ai-lab

[^llamafile]: Mozilla AI. (n.d.). *mozilla-ai/llamafile* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/mozilla-ai/llamafile

[^jan]: Jan. (n.d.). *janhq/jan* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/janhq/jan

[^open-webui]: Open WebUI. (n.d.). *open-webui/open-webui* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/open-webui/open-webui

[^oras]: ORAS Project. (n.d.). *oras-project/oras* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/oras-project/oras

[^kitops]: KitOps. (n.d.). *kitops-ml/kitops* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/kitops-ml/kitops

[^context-forge]: IBM. (n.d.). *IBM/mcp-context-forge* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/IBM/mcp-context-forge

[^mcphub]: Saman Happy. (n.d.). *samanhappy/mcphub* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/samanhappy/mcphub

[^trivy]: Aqua Security. (n.d.). *aquasecurity/trivy* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/aquasecurity/trivy

[^syft]: Anchore. (n.d.). *anchore/syft* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/anchore/syft

[^grype]: Anchore. (n.d.). *anchore/grype* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/anchore/grype

[^clair]: Quay. (n.d.). *quay/clair* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/quay/clair

[^dockle]: Goodwithtech. (n.d.). *goodwithtech/dockle* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/goodwithtech/dockle

[^openhands]: OpenHands. (n.d.). *OpenHands/OpenHands* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/OpenHands/OpenHands

[^goose]: AAIF Goose. (n.d.). *aaif-goose/goose* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/aaif-goose/goose

[^aider]: Aider AI. (n.d.). *Aider-AI/aider* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/Aider-AI/aider

[^opencode]: Anomaly. (n.d.). *anomalyco/opencode* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/anomalyco/opencode
