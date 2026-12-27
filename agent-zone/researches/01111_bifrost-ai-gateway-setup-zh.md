# Bifrost AI Gateway 安裝與設定指南

Bifrost 是一套開源的 AI 閘道（AI Gateway），由 Maxim 團隊（`maximhq`）開發，提供單一 OpenAI 相容 API 來統一存取 20 種以上的大型語言模型供應商，並內建容錯切換、負載平衡、語意快取、虛擬金鑰與 MCP 支援[^repo][^docs]。截至 2026-12-25，專案約有 10.7k 顆 GitHub 星標，授權為 Apache 2.0[^repo]。本報告整理其安裝、設定與安全防護的實際操作步驟，並針對官方文件內容進行批判性檢視。

## 專案定位與能力

Bifrost 的核心價值主張是「讓 AI 應用不會中斷的最快方式」，其定位同時涵蓋 LLM gateway、MCP gateway 與 agent gateway[^repo]。主要特性如下：

| 類別 | 內容 |
| :--- | :--- |
| 核心 | OpenAI 相容介面、23 種以上供應商、自動容錯、負載平衡[^repo][^providers] |
| 進階 | MCP（Model Context Protocol）、語意快取、多模態（文字／圖片／音訊）、外掛系統[^repo] |
| 治理 | 虛擬金鑰、階層式預算、速率限制、OIDC/SSO、RBAC、稽核日誌[^repo] |
| 可觀測性 | Prometheus 指標、OpenTelemetry、請求日誌儲存[^repo][^docs] |
| 部署 | Docker、NPX、Go SDK、Helm、Terraform、雲端一鍵部署腳本[^repo][^quickstart] |

支援的供應商包含 OpenAI、Anthropic、Google Gemini、Vertex AI、AWS Bedrock、Azure、Mistral、Groq、DeepSeek、Ollama、OpenRouter、Together、Cerebras、Cohere、Fireworks、Hugging Face、GitHub Copilot 等，並可透過自訂供應商設定接入本地 vLLM 等 OpenAI 相容端點[^providers][^quickstart]。

```mermaid
flowchart LR
    A[應用程式 / SDK] -->|OpenAI 相容 API :8080| B[Bifrost Gateway]
    B --> C[OpenAI]
    B --> D[Anthropic]
    B --> E[Gemini / Vertex]
    B --> F[Bedrock / Azure]
    B --> G[Ollama / vLLM 自架]
    B --> H[MCP 伺服器]
```

## 前置需求

- **快速啟動**：不需外部資料庫。Bifrost 會自動以 SQLite 建立設定儲存，NPX 模式需要 Node.js/npm，Docker 模式需要 Docker[^quickstart]。
- **正式環境**：建議使用 PostgreSQL 16 以上版本，且資料庫需以 UTF8 編碼建立[^quickstart]。
- **Kubernetes**：需 Helm 3.2.0+、可用的 PV 供應器（若使用 SQLite）與 `kubectl`[^helm]。
- **預設埠號**：`8080`；預設繫結主機為 `localhost`（容器內需設為 `0.0.0.0`）[^quickstart]。

## 安裝方式

### 方法一：NPX 快速啟動（本機測試最快）

```bash
npx -y @maximhq/bifrost
```

可鎖定版本：`npx -y @maximhq/bifrost --transport-version v2.4.0`[^quickstart]。

### 方法二：Docker（推薦正式環境）

```bash
docker pull maximhq/bifrost
docker run -p 8080:8080 -v $(pwd)/data:/app/data maximhq/bifrost
```

掛載的 volume 會作為 Bifrost 的 app-dir，保存設定資料庫`config.db`、請求日誌`logs.db`與可選的`config.json`[^quickstart]。官方現行版本為 HTTP transport **v2.9.2**（2026-12-18 發布）[^releases]，正式環境應明確釘選版本標籤而非使用 `latest`[^quickstart]。

### 方法三：Go SDK（嵌入自家服務）

```bash
go get github.com/maximhq/bifrost/core
```

適合不想要獨立閘道行程、希望把 Bifrost 作為函式庫嵌入 Go 服務的情境[^repo]。

### 方法四：Kubernetes / Helm

```bash
helm repo add bifrost https://maximhq.github.io/bifrost/helm-charts
helm repo update

kubectl create secret generic bifrost-encryption-key \
  --from-literal=encryption-key="$(openssl rand -base64 32)"

helm install bifrost bifrost/bifrost \
  --set bifrost.encryptionKeySecret.name="bifrost-encryption-key" \
  --set bifrost.encryptionKeySecret.key="encryption-key"
```

生產環境可啟用 PostgreSQL、Ingress、HPA 與多副本，並透過 `providerSecrets` 指向既有的 Kubernetes Secret 來注入供應商金鑰，避免金鑰明文出現在 Helm values 中[^helm]。另提供 Terraform 模組（AWS EKS 等）與 AWS／GCP／Azure Cloud Shell 部署腳本[^repo][^k8s]。

### 方法五：雲端一鍵部署

GitHub 專案提供 Railway、Render、DigitalOcean、Koyeb、Heroku、Fly.io 等平台的部署按鈕，以及 AWS（ECS + RDS）、GCP（Cloud Run + Cloud SQL）、Azure（Container Instances + Flexible Server）的 Cloud Shell 部署腳本[^repo]。

## 基本設定

### 啟動參數

| 參數 | 預設值 | NPX 寫法 | Docker 環境變數 | 說明 |
| :--- | :--- | :--- | :--- | :--- |
| port | 8080 | `-port 8080` | `APP_PORT` | HTTP 監聽埠[^quickstart] |
| host | localhost | `-host 0.0.0.0` | `APP_HOST` | 繫結位址[^quickstart] |
| log-level | info | `-log-level info` | `LOG_LEVEL` | 日誌等級[^quickstart] |
| log-style | json | `-log-style json` | `LOG_STYLE` | 日誌格式[^quickstart] |
| app-dir | `~/.config/bifrost` | `-app-dir ./data` | 掛載 volume | 資料目錄[^quickstart] |

### 環境變數

供應商金鑰建議透過環境變數注入，設定檔中以 `env.` 前綴引用[^quickstart]：

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
export GEMINI_API_KEY="..."
export BIFROST_ENCRYPTION_KEY="$(openssl rand -hex 32)"
```

### 使用 Web UI 設定

啟動後開啟 `http://localhost:8080`，可在內建介面新增供應商與金鑰，設定會存入 SQLite 的 `config.db`[^quickstart]。也可透過 Admin API 新增供應商：

```bash
curl -X POST http://localhost:8080/api/providers \
  -H 'Content-Type: application/json' \
  -d '{
    "provider": "openai",
    "keys": [{
      "name": "openai-key-1",
      "value": "env.OPENAI_API_KEY",
      "models": ["*"],
      "weight": 1.0
    }]
  }'
```

### 使用 config.json（GitOps / 無 UI 模式）

若偏好宣告式設定，可在 app-dir 放置 `config.json` 並關閉設定儲存：

```json
{
  "$schema": "https://www.getbifrost.ai/schema",
  "encryption_key": "env.BIFROST_ENCRYPTION_KEY",
  "providers": {
    "openai": {
      "keys": [{
        "name": "openai-primary",
        "value": "env.OPENAI_API_KEY",
        "models": ["*"],
        "weight": 1.0
      }]
    }
  },
  "config_store": { "enabled": false }
}
```

若需 UI 與持久化設定，則將 `config_store` 改為 `enabled: true`、`type: "sqlite"`、`path: "./config.db"`，或改用 PostgreSQL 連線設定[^configjson][^quickstart]。Bifrost 共有三個儲存層：config store（設定，UI 必需）、logs store（請求日誌，選用）、vector store（語意快取，選用）[^quickstart]。

## 驗證安裝

```bash
curl http://localhost:8080/health
curl http://localhost:8080/metrics

curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "openai/gpt-4o-mini",
       "messages": [{"role": "user", "content": "Hello, Bifrost!"}]}'
```

模型名稱採用 `<provider>/<model>` 格式[^quickstart]。既有應用程式只需把 base URL 由供應商網址換成 Bifrost 位址，例如 OpenAI SDK 的 `base_url` 改為 `http://localhost:8080/openai`、Anthropic SDK 改為 `http://localhost:8080/anthropic`，即可作為無需改 code 的直替換（drop-in replacement）[^repo]。

## 安全注意事項（重要）

1. **全新實例預設沒有密碼**：任何能連到 `8080` 埠的人都能開啟儀表板與 Admin API[^security]。在首次建立管理員帳號前，應設定 `BIFROST_SETUP_TOKEN` 環境變數（例如 `openssl rand -hex 32`），再於儀表板「Workspace → Config → Security」啟用密碼保護並填入該 token[^security]。該 token 只在新建立第一個管理員時檢查，不會被儲存或寫入日誌[^security]。
2. **區分推論與管理面**：正式環境應開啟 `enforce_auth_on_inference` 與虛擬金鑰，並用反向代理或 Ingress 限制 `/api/*` 管理端點的存取[^configjson]。
3. **金鑰管理**：搭配 `encryption_key` 與 K8s Secret 注入，避免明文金鑰進入版本控制[^configjson][^helm]。
4. **PostgreSQL 編碼**：設定儲存若用 Postgres，務必以 UTF8 建庫，否則可能出現編碼錯誤[^quickstart]。

## 批判性評估

- **資料來源性質**：本報告主要依據官方 GitHub README 與官方文件站，屬專案自述資料。README 中「5k RPS 下額外延遲 < 200µs」等效能數據為專案自行發布的 benchmark[^repo]，未見獨立的第三方重現報告；導入前建議以自身流量模型實測。
- **版本資訊不同步**：官方文件頁面出現的 Helm 範例影像標籤為 `v1.4.11`[^helm]，而 GitHub Releases 頁面顯示 HTTP transport 最新為 `v2.9.2`[^releases]，且專案採多模組獨立版號。副本文件可能滯後於實際 release，部署時應以 Releases 頁面與 Helm chart 的 `appVersion` 為準。
- **星標規模**：約 10.7k stars 顯示社群關注度中上，但相較於 LiteLLM 等成熟替代方案仍屬較新的專案；對照 `docs.getbifrost.ai` 內部分功能（如企業級 RBAC、稽核日誌）的成熟度，建議以實際版本驗證上述能力是否為開源版涵蓋或需商業授權。
- **文件完整性**：快速啟動文件明確記載「無資料庫即可啟動」，降低試用門檻，但仍應注意預設狀態下安全機制全開前處於無認證狀態[^security]。

## 參考文獻

[^repo]: Maxim HQ. (n.d.). *Bifrost* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/maximhq/bifrost

[^docs]: Maxim HQ. (n.d.). *Bifrost documentation*. Retrieved 2026-12-25, from https://docs.getbifrost.ai

[^quickstart]: Maxim HQ. (n.d.). *Quickstart — Gateway setup*. Bifrost Documentation. Retrieved 2026-12-25, from https://docs.getbifrost.ai/quickstart

[^providers]: Maxim HQ. (n.d.). *Supported providers overview*. Bifrost Documentation. Retrieved 2026-12-25, from https://docs.getbifrost.ai/providers/supported-providers/overview

[^configjson]: Maxim HQ. (n.d.). *config.json configuration guide*. Bifrost Documentation. Retrieved 2026-12-25, from https://docs.getbifrost.ai/deployment-guides/config-json

[^helm]: Maxim HQ. (n.d.). *Kubernetes deployment with Helm*. Bifrost Documentation. Retrieved 2026-12-25, from https://docs.getbifrost.ai/deployment-guides/helm

[^k8s]: Maxim HQ. (n.d.). *Kubernetes deployment guide*. Bifrost Documentation. Retrieved 2026-12-25, from https://docs.getbifrost.ai/deployment-guides/k8s

[^security]: Maxim HQ. (n.d.). *Securing the dashboard with a setup token*. Bifrost Documentation. Retrieved 2026-12-25, from https://docs.getbifrost.ai/quickstart

[^releases]: Maxim HQ. (2026-12-18). *Releases: Bifrost HTTP transport v2.9.2*. GitHub. https://github.com/maximhq/bifrost/releases
