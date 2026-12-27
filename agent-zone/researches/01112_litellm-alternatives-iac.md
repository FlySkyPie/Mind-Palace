# LiteLLM 的輕量替代方案調查：面向 IaC 與容器編排的 LLM Gateway

## 摘要

本研究調查可作為 LiteLLM 替代品的開源 LLM Gateway／OpenAI 相容代理，聚焦於：以 IaC（Infrastructure as Code）與容器編排（Kubernetes、Docker Compose）部署、能在伺服器端隱藏上游供應商憑證與模型名稱、且不依賴資料庫或 GUI 設定。結果顯示，最符合條件的是 **agentgateway**、**Agent Router（前 Envoy AI Gateway）**、**Portkey AI Gateway**、**Bifrost（file-only 模式）**、**Higress** 與 **Plano**；其中 agentgateway 與 Agent Router 最貼近 Kubernetes 原生與 CRD 驅動流程，Portkey 與 Bifrost 則偏向單一容器與設定檔驅動。需要資料庫的 one-api、new-api、gpt-load、Helicone、Langfuse 等方案不符合本調查的核心條件；TensorZero 則已於 2026 年封存。

## 研究問題與評估標準

本次調查的目標是找出「輕量、可用 IaC 管理、部署於容器編排環境、能隱藏憑證與模型資訊、不依賴資料庫或 GUI 設定」的 LiteLLM 替代方案。評估標準如下：

- **設定即程式碼**：能以 YAML、JSON、TOML、環境變數或 Kubernetes CRD 宣告設定，且設定可納入 Git 版控。
- **憑證隱藏**：用戶端只持有 gateway 發出的虛擬金鑰（virtual key）或通過 OIDC／JWT 驗證，上游供應商 API key 只存在於 gateway 端，並以環境變數或 Kubernetes Secret 注入。
- **模型資訊隱藏**：可將用戶端可見的模型名稱映射或別名化為上游實際模型，並控制 `/v1/models` 的揭露程度。
- **無資料庫依賴**：核心代理功能不需要 PostgreSQL、MySQL、Redis 或 ClickHouse；使用 SQLite 作為選配者需明確標示。
- **無 GUI 依賴**：可完全以設定檔或 CRD 運行，Web UI 僅為選配。
- **容器編排友善**：提供 Docker 映像，理想上具備 Helm chart、Kubernetes CRD 或 Gateway API 整合。
- **維護狀態**：專案需持續維護，且需注意 GitHub 星數所反映的社群規模。

## LiteLLM 的定位與限制

LiteLLM 是一個開源的 LLM 代理與路由層，提供 OpenAI 相容端點、多供應商路由、虛擬金鑰與模型存取控制，GitHub 星數約 66.2k，授權為 MIT。其設定可透過 YAML 設定檔、環境變數與 Web UI 管理，並提供 Helm chart 與 Terraform 模組；但在正式環境中，虛擬金鑰、使用者管理與日誌等功能通常需要 PostgreSQL 與 Redis 等外部儲存，這與「不依賴資料庫」的條件有所衝突[^litellm]。因此，若目標是純設定檔驅動、資料庫零依賴的部署，需考慮下列替代方案。

## 候選方案分類

### 一、專用 LLM Gateway：設定檔驅動、免資料庫

#### agentgateway

agentgateway 是 Apache 2.0 授權、以 Rust 實作的 AI 原生代理，GitHub 星數約 7.1k，最新穩定版為 v1.8.1（2026-12-01）[^agentgateway]。其 standalone 模式以 YAML 設定檔為主，支援設定熱重載，儲存模式可選 `file`、`hybrid` 或 `readOnly`；正式路徑不需要資料庫，SQLite 或 PostgreSQL 僅用於 Web UI 的分析、日誌或金鑰預算等進階功能[^agw_config][^agw_db]。

在憑證方面，上游供應商 API key 可來自行內設定、環境變數、檔案或 Kubernetes Secret；用戶端使用 gateway 發出的虛擬金鑰，gateway 在轉送前將虛擬金鑰替換為真實上游金鑰，並可儲存金鑰雜湊而非明文[^agw_vk]。模型方面，agentgateway 提供 virtual models，可將模型標記為 `public` 或 `internal`，並支援加權、故障轉移、條件路由，以及多層巢狀的虛擬模型[^agw_models]。Kubernetes 部署可透過 Helm chart、Gateway API 與 `AgentgatewayPolicy`、`AgentgatewayBackend` 等 CRD 完成[^agw_k8s]。

- **優點**：免資料庫（file 模式）、虛擬金鑰設計完整、模型可見性可控制、Kubernetes 原生、設定可版控。
- **注意**：專案功能較豐富，若只需要極簡代理，設定面較大；UI 與成本分析功能需要資料庫時需額外啟用。

#### Agent Router（前 Envoy AI Gateway）

Agent Router 原為 Envoy AI Gateway，現已更名並搬遷至 `theagentrouter/agent-router`，但 CRD、API group（`aigateway.envoyproxy.io`）、CLI（`aigw`）與 Helm chart 名稱皆維持不變[^agentrouter]。專案採 Apache 2.0 授權，GitHub 星數約 2.6k，無須資料庫，亦無 GUI；所有設定以 Kubernetes CRD 表達[^agentrouter]。

核心資源包括 `AIGatewayRoute`、`AIServiceBackend` 與 `BackendSecurityPolicy`。其中 `BackendSecurityPolicy` 透過 Kubernetes Secret 的 `secretRef` 注入上游 API key，亦支援 Amazon Bedrock OIDC、Azure Entra ID、GCP Workload Federation 等短期憑證[^agentrouter_auth]。模型隱藏可透過 `modelNameOverride` 將用戶端請求的模型名稱覆寫為後端模型，並以 `excludeFromModelsEndpoint` 避免內部別名出現在 `/models` 端點[^agentrouter_api]。部署可用 OCI Helm chart，另有 `aigw run` 單機模式可作為免 Kubernetes、免資料庫的 OpenAI 相容代理[^agentrouter_helm]。

- **優點**：最貼近 GitOps／IaC、CRD 驅動、無資料庫、無 GUI、憑證與模型覆寫機制明確。
- **注意**：需要 Envoy Gateway 作為底層，部署重量高於單一容器代理；舊文件與網址仍可能使用 Envoy AI Gateway 名稱。

#### Portkey AI Gateway

Portkey AI Gateway 為 MIT 授權、TypeScript 實作的輕量代理，GitHub 星數約 13.6k，官網標榜 122 KB 體積，支援 250 個以上 LLM 供應商[^portkey]。其開源版本不需資料庫，單一 Docker 容器即可運行，亦提供 Docker Compose 與 Kubernetes `deployment.yaml`；設定以 JSON（`conf.json`）與環境變數為主[^portkey][^portkey_conf][^portkey_deploy]。

Portkey 官方文件列出 secure key management 與即時產生虛擬金鑰的能力，且用戶端不需接觸上游 API key[^portkey]。模型可透過 integration 設定中的 provider、slug 與 routing 設定控制；但較進階的組織管理、RBAC 與治理功能可能屬於企業版，且 repo 內未見官方 Helm chart 或 Terraform 模組，Kubernetes 部署需自行包裝[^portkey][^portkey_deploy]。

- **優點**：極輕量、免資料庫、單容器部署容易、JSON 設定可版控、虛擬金鑰概念明確。
- **注意**：無官方 Helm chart；部分治理功能可能需企業版；模型別名與 `/v1/models` 揭露程度需依實際 routing 設定驗證。

#### Bifrost

Bifrost 為 Apache 2.0 授權、Go 實作的 LLM Gateway，GitHub 星數約 10.7k，最新版本為 `transports/v2.9.2`（2026-12-18）[^bifrost]。其設定以 JSON（`config.json`）為主，可用 `env.VARIABLE_NAME` 語法引用環境變數，避免將密鑰寫入設定檔；官方提供 Helm chart 與 Terraform 模組，並支援 Kubernetes 部署[^bifrost][^bifrost_config][^bifrost_helm]。

Bifrost 預設會建立 SQLite config store，但可透過 `config_store.enabled: false` 進入 file-only 模式，此時設定於啟動時載入記憶體，不需資料庫，但 UI 與 API 的執行期修改不可用[^bifrost_config]。虛擬金鑰與模型別名為其特色：虛擬金鑰可限制可存取的供應商與模型、設定預算與到期日；模型別名可在金鑰層級將用戶端名稱映射至供應商特定模型，例如 Azure deployment 名稱或 Bedrock inference profile ARN[^bifrost_vk][^bifrost]。

- **優點**：JSON 設定搭配環境變數引用、支援模型別名、虛擬金鑰、Helm 與 Terraform、可完全關閉 config store。
- **注意**：file-only 模式會停用 UI／API 的設定修改；虛擬金鑰與治理功能在 file-only 模式下是否完整可用，部署前需以實際版本驗證；預設行為仍會建立 SQLite，需明確關閉。

#### Plano

Plano 由 Katanemo Labs 開發（該公司於 2026-04-02 被 DigitalOcean 收購），採 Apache 2.0 授權、Rust 與 Envoy 實作，GitHub 星數約 7.2k，最新版本 v0.4.40（2026-11-30）[^plano]。它定位為 AI 原生代理，提供 LLM 路由、agent 編排、護欄與可觀測性；設定以 YAML 為主，上游 API key 以 `$OPENAI_API_KEY` 等環境變數引用，不需 PostgreSQL[^plano]。

Plano 預設無需資料庫，僅在多副本部署且需要 session affinity 時可選用 Redis；其 Kubernetes 部署範例包含 ConfigMap、Secret、Deployment 與 GPU 節點配置[^plano_deploy]。模型路由支援直接指定 `provider/model`、語意別名，以及依偏好由小型 orchestrator 模型進行動態路由[^plano_router]。

- **優點**：YAML 設定、免資料庫、支援模型別名與動態路由、有 Kubernetes manifest 範例、維護活躍。
- **注意**：專案範圍大於單純 LLM 代理，包含 agent 編排與 orchestrator，對只想隱藏憑證與模型名稱的場景可能過重；無官方 Helm chart。

#### OpenZiti llm-gateway

OpenZiti llm-gateway 由 NetFoundry／OpenZiti 團隊維護，採 Apache 2.0 授權、Go 實作，GitHub 星數約 111。官方描述為「一個 Go binary、一份 YAML 檔，不需要資料庫、訊息佇列或 sidecar」。其設定支援 `${VAR}` 環境變數展開，並提供 `api_keys` 區段與 `genkey` 指令產生用戶端虛擬金鑰，可依 glob 模式限制每個金鑰可存取的模型；上游供應商金鑰僅存在於伺服器端設定或環境變數[^ziti][^ziti_conf]。

- **優點**：真正零資料庫、單一二進位、YAML 驅動、具虛擬金鑰與模型限制、Apache 2.0。
- **注意**：星數約 111，社群規模遠小於前述專案；無官方 Helm chart，需自行包裝 Kubernetes Deployment；功能與供應商支援廣度需依實際需求評估。

#### LM-Proxy

LM-Proxy 採 MIT 授權、Python FastAPI 實作，GitHub 星數約 178。其設定以 TOML 為主，也支援 YAML、JSON 或 Python；預設不使用資料庫（SQLite 為選配 add-on）。上游 API key 以 `env:VAR_NAME` 引用，用戶端使用虛擬 API key，並支援 OIDC／OAuth token 驗證（如 Keycloak、Auth0）與依模型名稱樣式路由（例如 `gpt*`、`claude*`）；提供 Docker 映像，但無原生 Helm chart[^lmproxy]。

- **優點**：免資料庫、TOML 設定、虛擬金鑰與群組權限、OIDC 驗證、映像可部署於 Kubernetes。
- **注意**：星數約 178；Python 服務的資源效率與吞吐量需依負載驗證；Helm chart 需自製。

#### Inference Gateway

Inference Gateway 採 Apache 2.0 授權、Go 實作，GitHub 星數約 212。其核心設定以環境變數為主，適合 12-factor 與 Kubernetes Secret 注入；不需要資料庫，支援 OIDC（Keycloak、Entra ID、Google Cloud、Amazon Cognito）與 bearer token 驗證，並在 repo 提供 Kubernetes 範例 manifest，但無官方 Helm chart[^igw]。

- **優點**：單一 Go 二進位、免資料庫、環境變數驅動、OIDC 支援、K8s 範例。
- **注意**：星數約 212；模型別名與虛擬金鑰的精細度需進一步確認；無官方 Helm chart。

#### TensorZero（已封存，不建議新部署）

TensorZero 曾是以 Rust 實作的高效能 LLM Gateway，採 Apache 2.0 授權，GitHub 星數約 11.7k；但該 repo 已於 2026-06-12 被擁有者封存，最新版本為 2026.6.0（2026-06-04）[^tensorzero]。其 gateway 可在不設定 PostgreSQL 或 ClickHouse 的情況下運行，此時可觀測性功能停用；設定以 TOML 為主，提供 Helm chart，但 API key 驗證與虛擬金鑰功能需要 PostgreSQL[^tz_gateway][^tz_auth]。

- **優點**：歷史上的高效能、TOML 設定、gateway 可免資料庫運行。
- **注意**：已封存，不再接受安全性與功能更新；虛擬金鑰需 PostgreSQL；雖有社群 fork（如 Agentify Gateway，星數約 22）[^agentify]，但採用風險高。

#### 其他小型或需資料庫的專案

- **pLLM**：MIT、Go、約 29 星，使用 YAML 設定與 Helm chart，支援虛擬路由隱藏模型名稱，但需要 PostgreSQL 與 Redis[^pllm]。
- **GoModel**：MIT、Go、約 1.5k 星，支援 YAML／環境變數、虛擬模型與 Helm chart，但正式多節點部署需 SQLite 或 PostgreSQL 與 Redis[^gomodel]。
- **OpenProxy**：MIT、Rust、星數極低，YAML 設定且免資料庫，支援 `api_key: $(command)` 動態取得密鑰，但屬早期專案，不建議用於正式環境。
- **llmgateway-rs**、**LLMHub**、**SillyFunc/llm-gateway**、**GoRoute** 等：多為星數低於 100 的新專案，雖符合免資料庫與設定檔驅動方向，但維護風險高，僅適合實驗用途。

### 二、Kubernetes 原生與通用 API Gateway

#### Higress

Higress 採 Apache 2.0 授權、以 Istio 與 Envoy 為基礎，GitHub 星數約 10k，為 CNCF Sandbox 專案[^higress]。其設定以 Kubernetes CRD、Gateway API、YAML 與 Wasm 外掛為主，不需外部資料庫；`ai-proxy` 類 Wasm 外掛可代理多家 LLM 供應商，並可搭配驗證外掛管理用戶端存取。Web UI 為選配，官方提供 Helm chart 與 Docker 單機部署方式[^higress]。

- **優點**：Kubernetes 原生、免資料庫、可同時擔任一般 Ingress／API Gateway、透過 Wasm 擴充。
- **注意**：重量高於單一 LLM 代理；模型別名、憑證隱藏與 `/models` 控制需透過外掛與路由設定組合；若只需要 LLM 代理，功能可能過多。

#### Apache APISIX

Apache APISIX 採 Apache 2.0 授權、GitHub 星數約 17.5k，是以 NGINX 與 Lua 為基礎的 API Gateway[^apisix]。其正式部署通常使用 etcd 作為設定儲存，但提供 standalone 模式，可從本機 YAML 載入設定而不依賴 etcd；AI Gateway 功能透過 `ai-proxy` 等外掛提供，驗證可透過 key-auth、JWT 等外掛完成[^apisix]。

- **優點**：成熟、高效能、standalone YAML 模式可避開 etcd、可與既有 API Gateway 整合。
- **注意**：非 standalone 模式需要 etcd；需自行組合 AI 外掛與驗證設定；本體並非專為 LLM Gateway 設計。

#### Kong Gateway（DB-less 模式）

Kong 採 Apache 2.0 授權、主 repo GitHub 星數約 44.6k，提供宣告式設定與 DB-less 模式，並有 AI 代理相關外掛與 Kubernetes Ingress Controller 整合[^kong]。然而其 AI 功能屬於既有 API Gateway 外掛生態的一部分，且部分正式部署情境仍偏好使用 PostgreSQL；若追求輕量與純設定檔驅動，通常不如專用 LLM Gateway 直接。

### 三、不符合核心條件的方案

下列專案雖為 LiteLLM 的常見替代品，但需要資料庫、重度依賴 GUI，或已停止維護，因此不符合本次「免資料庫、免 GUI、IaC 友善」的核心要求：

- **one-api**：MIT、Go、約 37.6k 星，預設使用 SQLite，正式環境可用 MySQL／PostgreSQL，提供虛擬金鑰與模型映射，但資料庫為必要元件[^oneapi]。
- **new-api**：AGPL-3.0、Go、約 54.3k 星，為 one-api 的衍生專案，支援 SQLite／MySQL／PostgreSQL 與選配 ClickHouse，仍需要資料庫與 Web 設定[^newapi]。
- **gpt-load**：MIT、Go、約 7.3k 星，預設 SQLite，金鑰憑證加密儲存於資料庫，無純設定檔模式[^gptload]。
- **Helicone**：Apache 2.0、約 6.3k 星，完整自架需要 PostgreSQL、ClickHouse 與 MinIO，屬於可觀測性平台而非輕量代理[^helicone][^helicone_self]。
- **Langfuse**：約 39.1k 星，以可觀測性與評估為主，自架需要 PostgreSQL，雖提供 AI Gateway 但整體偏重且依賴資料庫[^langfuse]。
- **Cloudflare AI Gateway、OpenRouter**：為託管服務而非可自架專案，不符合容器編排內部部署需求。

## 憑證與模型資訊隱藏架構

下圖示意在 Kubernetes 或 Docker Compose 中，以 LLM Gateway 隱藏上游憑證與模型資訊的典型架構。用戶端僅持有 gateway 發出的虛擬金鑰，上游供應商金鑰由 Secret 注入 gateway，路由與模型別名則來自 ConfigMap 或 CRD。

```mermaid
flowchart LR
  A["Client Pod / Agent"] -->|"Bearer virtual-key"| B["LLM Gateway Deployment"]
  B -->|"注入上游 API key"| C["Upstream LLM Provider"]
  subgraph ORCH["Kubernetes / IaC"]
    D["Secret / ExternalSecret: provider keys"] -.-> B
    E["ConfigMap / CRD: routes, aliases, model visibility"] -.-> B
    F["Helm / Kustomize / Terraform"] -.-> B
    F -.-> D
    F -.-> E
  end
```

## 方案選擇建議

```mermaid
flowchart TD
  Q1{"已使用 Envoy Gateway 或 Gateway API？"} -->|"是"| A1["Agent Router 或 agentgateway"]
  Q1 -->|"否"| Q2{"要求核心功能完全免資料庫？"}
  Q2 -->|"是"| Q3{"需要 Kubernetes CRD 與 Helm？"}
  Q3 -->|"是"| A2["agentgateway 或 Higress"]
  Q3 -->|"否"| Q4{"偏好單一容器與極簡設定？"}
  Q4 -->|"是"| A3["Portkey AI Gateway 或 OpenZiti llm-gateway"]
  Q4 -->|"否"| A4["Plano、LM-Proxy 或 Inference Gateway"]
  Q2 -->|"否，可接受 SQLite／Postgres"| A5["Bifrost file-only 需驗證虛擬金鑰，或 GoModel／pLLM"]
```

綜合而言，建議優先順序如下：

1. **agentgateway**：目前最平衡的選擇。standalone 模式以 YAML 驅動且免資料庫，虛擬金鑰、模型 public／internal 控制、Helm 與 Gateway API 支援完整，適合正式 Kubernetes 與 IaC 流程。
2. **Agent Router（前 Envoy AI Gateway）**：若團隊已運行 Envoy Gateway，這是最 Kubernetes 原生、純 CRD 驅動的方案；`BackendSecurityPolicy` 與 `modelNameOverride` 直接對應憑證與模型隱藏需求。
3. **Portkey AI Gateway**：若只需要單一容器、JSON 設定與最快落地，Portkey 體積小、免資料庫，適合 Docker Compose 或簡單 Kubernetes Deployment；但需自行補 Helm chart，並確認企業版功能邊界。
4. **Bifrost**：若需要 JSON 設定、模型別名、虛擬金鑰與 Helm／Terraform，且可接受 file-only 模式，Bifrost 是可考慮的選項；部署時務必設定 `config_store.enabled: false` 並實測虛擬金鑰功能。
5. **Higress**：若組織已採用 Istio／Envoy 或需要同時管理一般 Ingress 與 LLM 流量，Higress 是 Kubernetes 原生且免資料庫的選擇。
6. **OpenZiti llm-gateway、LM-Proxy、Inference Gateway**：適合想要極簡、單一服務且可自行撰寫 Helm chart 的團隊；但星數較低（約 111 至 212），採用前應評估維護風險與功能完整度。
7. **不建議新部署**：TensorZero（已封存）、one-api／new-api／gpt-load／Helicone／Langfuse（需要資料庫），以及 Cloudflare AI Gateway／OpenRouter（非自架）。

## 實務注意事項與風險

- **模型名稱隱藏不等於完全匿名**：即使 gateway 將請求中的模型名稱改寫，上游回應中的 `model` 欄位、錯誤訊息或 token 計費資訊仍可能揭露實際模型；部署前應實測並在 gateway 層改寫或過濾回應。
- **`/v1/models` 揭露程度**：多數 gateway 會提供 OpenAI 相容的模型列表端點；Agent Router 提供 `excludeFromModelsEndpoint`，agentgateway 提供 `public`／`internal` 模型標記，其他方案則需確認是否可停用或限制該端點。
- **虛擬金鑰的儲存與輪替**：免資料庫模式下，虛擬金鑰通常來自設定檔、金鑰雜湊或短期簽章；需確認是否支援輪替、撤銷與多租戶隔離。若需要完整金鑰生命週期管理，可能需要 gateway 的資料庫模式或外部身分供應商。
- **Secret 管理**：建議以 Kubernetes Secret 搭配 External Secrets Operator、Sealed Secrets 或 Vault 注入上游金鑰，避免將密鑰明文放入 Git；設定檔僅保留環境變數引用。
- **多副本與共享狀態**：免資料庫 gateway 多為無狀態或使用記憶體快取；若需跨副本共享 session affinity、預算或速率限制，需確認是否支援 Redis 等外部狀態，或改用資料庫模式。
- **專案維護與星數**：GitHub 星數為 2026-12-25 檢索值，可能隨時間變動；星數低於約 100 的專案（如 OpenProxy、llmgateway-rs、LLMHub）不建議直接用於正式環境。
- **名稱與所有權變動**：Envoy AI Gateway 已更名為 Agent Router 並搬遷 repo，但 CRD 與映像名稱維持不變；部署時應以最新官方文件為準。

## 參考文獻

[^litellm]: BerriAI. (n.d.). *BerriAI/litellm*. GitHub. Retrieved 2026-12-25, from https://github.com/BerriAI/litellm

[^portkey]: Portkey. (n.d.). *Portkey-AI/gateway*. GitHub. Retrieved 2026-12-25, from https://github.com/Portkey-AI/gateway

[^portkey_conf]: Portkey. (n.d.). *conf.example.json*. GitHub. Retrieved 2026-12-25, from https://raw.githubusercontent.com/Portkey-AI/gateway/main/conf.example.json

[^portkey_deploy]: Portkey. (n.d.). *Installation and deployments*. GitHub. Retrieved 2026-12-25, from https://github.com/Portkey-AI/gateway/blob/main/docs/installation-deployments.md

[^bifrost]: Maxim. (n.d.). *maximhq/bifrost*. GitHub. Retrieved 2026-12-25, from https://github.com/maximhq/bifrost

[^bifrost_config]: Bifrost. (n.d.). *Config.json*. Bifrost Docs. Retrieved 2026-12-25, from https://docs.getbifrost.ai/deployment-guides/config-json

[^bifrost_vk]: Bifrost. (n.d.). *Virtual keys*. Bifrost Docs. Retrieved 2026-12-25, from https://docs.getbifrost.ai/features/governance/virtual-keys

[^bifrost_helm]: Bifrost. (n.d.). *Helm*. Bifrost Docs. Retrieved 2026-12-25, from https://docs.getbifrost.ai/deployment-guides/helm

[^agentrouter]: Agent Router. (n.d.). *theagentrouter/agent-router*. GitHub. Retrieved 2026-12-25, from https://github.com/theagentrouter/agent-router

[^agentrouter_auth]: Agent Router. (n.d.). *Upstream authentication*. Agent Router Docs. Retrieved 2026-12-25, from https://theagentrouter.ai/docs/capabilities/security/upstream-auth/

[^agentrouter_api]: Agent Router. (n.d.). *API reference*. Agent Router Docs. Retrieved 2026-12-25, from https://theagentrouter.ai/docs/api/

[^agentrouter_helm]: Agent Router. (n.d.). *Installation*. Agent Router Docs. Retrieved 2026-12-25, from https://theagentrouter.ai/docs/getting-started/installation/

[^agentgateway]: agentgateway. (n.d.). *agentgateway/agentgateway*. GitHub. Retrieved 2026-12-25, from https://github.com/agentgateway/agentgateway

[^agw_config]: agentgateway. (n.d.). *Configuration overview*. agentgateway Docs. Retrieved 2026-12-25, from https://agentgateway.dev/docs/standalone/latest/documentation/configuration/overview/

[^agw_vk]: agentgateway. (n.d.). *Virtual keys*. agentgateway Docs. Retrieved 2026-12-25, from https://agentgateway.dev/docs/standalone/latest/documentation/llm/cost-controls/virtual-keys/

[^agw_db]: agentgateway. (n.d.). *Database*. agentgateway Docs. Retrieved 2026-12-25, from https://agentgateway.dev/docs/standalone/latest/documentation/setup/database/

[^agw_models]: agentgateway. (n.d.). *Virtual models*. agentgateway Docs. Retrieved 2026-12-25, from https://agentgateway.dev/docs/standalone/latest/documentation/llm/virtual-models/

[^agw_k8s]: agentgateway. (n.d.). *Kubernetes quickstart*. agentgateway Docs. Retrieved 2026-12-25, from https://agentgateway.dev/docs/kubernetes/latest/documentation/quickstart/

[^plano]: Katanemo. (n.d.). *katanemo/plano*. GitHub. Retrieved 2026-12-25, from https://github.com/katanemo/plano

[^plano_deploy]: Plano. (n.d.). *Deployment*. Plano Docs. Retrieved 2026-12-25, from https://docs.planoai.dev/resources/deployment.html

[^plano_router]: Plano. (n.d.). *LLM router*. Plano Docs. Retrieved 2026-12-25, from https://docs.planoai.dev/guides/llm_router.html

[^ziti]: OpenZiti. (n.d.). *openziti/llm-gateway*. GitHub. Retrieved 2026-12-25, from https://github.com/openziti/llm-gateway

[^ziti_conf]: NetFoundry. (n.d.). *Configuration*. NetFoundry Docs. Retrieved 2026-12-25, from https://netfoundry.io/docs/llm-gateway/configuration/

[^lmproxy]: Nayjest. (n.d.). *Nayjest/lm-proxy*. GitHub. Retrieved 2026-12-25, from https://github.com/Nayjest/lm-proxy

[^igw]: Inference Gateway. (n.d.). *inference-gateway/inference-gateway*. GitHub. Retrieved 2026-12-25, from https://github.com/inference-gateway/inference-gateway

[^tensorzero]: TensorZero. (n.d.). *tensorzero/tensorzero*. GitHub. Retrieved 2026-12-25, from https://github.com/tensorzero/tensorzero

[^tz_gateway]: TensorZero. (n.d.). *Deploy the TensorZero Gateway*. GitHub. Retrieved 2026-12-25, from https://github.com/tensorzero/tensorzero/blob/main/docs/deployment/tensorzero-gateway.mdx

[^tz_auth]: TensorZero. (n.d.). *Set up auth for TensorZero*. GitHub. Retrieved 2026-12-25, from https://github.com/tensorzero/tensorzero/blob/main/docs/operations/set-up-auth-for-tensorzero.mdx

[^agentify]: Agentify. (n.d.). *agentify-sh/gateway*. GitHub. Retrieved 2026-12-25, from https://github.com/agentify-sh/gateway

[^higress]: Higress. (n.d.). *higress-group/higress*. GitHub. Retrieved 2026-12-25, from https://github.com/higress-group/higress

[^apisix]: Apache APISIX. (n.d.). *apache/apisix*. GitHub. Retrieved 2026-12-25, from https://github.com/apache/apisix

[^kong]: Kong. (n.d.). *Kong/kong*. GitHub. Retrieved 2026-12-25, from https://github.com/Kong/kong

[^oneapi]: songquanpeng. (n.d.). *songquanpeng/one-api*. GitHub. Retrieved 2026-12-25, from https://github.com/songquanpeng/one-api

[^newapi]: QuantumNous. (n.d.). *QuantumNous/new-api*. GitHub. Retrieved 2026-12-25, from https://github.com/QuantumNous/new-api

[^gptload]: tbphp. (n.d.). *tbphp/gpt-load*. GitHub. Retrieved 2026-12-25, from https://github.com/tbphp/gpt-load

[^helicone]: Helicone. (n.d.). *Helicone/helicone*. GitHub. Retrieved 2026-12-25, from https://github.com/Helicone/helicone

[^helicone_self]: Helicone. (n.d.). *Self-deploy with Docker*. Helicone Docs. Retrieved 2026-12-25, from https://docs.helicone.ai/getting-started/self-deploy-docker

[^langfuse]: Langfuse. (n.d.). *langfuse/langfuse*. GitHub. Retrieved 2026-12-25, from https://github.com/langfuse/langfuse

[^pllm]: andreimerfu. (n.d.). *andreimerfu/pllm*. GitHub. Retrieved 2026-12-25, from https://github.com/andreimerfu/pllm

[^gomodel]: ENTERPILOT. (n.d.). *ENTERPILOT/GoModel*. GitHub. Retrieved 2026-12-25, from https://github.com/ENTERPILOT/GoModel
