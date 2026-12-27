# Portkey AI Gateway 安裝設定指南

## 摘要

Portkey AI Gateway 是一套輕量、開源的 AI 閘道（AI Gateway），以單一 OpenAI 相容 API 介面統一存取 50 多家供應商、1,600 多種模型，並內建路由、重試、備援、負載平衡、快取與護欄（guardrails）等功能[^gh-readme]。本報告整理其安裝、部署、設定與驗證的完整步驟。

## 專案概觀

| 項目 | 內容 |
| :--- | :--- |
| 專案 | `portkey-ai/gateway`（npm 套件 `@portkey-ai/gateway`） |
| GitHub 星數 | 約 13,600（約 1,500 個 fork）[^gh-repo] |
| 授權 | MIT[^gh-repo] |
| 最新版本 | v1.15.2（2026-01-12 發布）[^gh-releases] |
| 預設埠號 | 8787 |
| 執行需求 | Node.js（npx / 原始碼）、或 Docker；不需要資料庫 |
| 控制台 | `http://localhost:8787/public/` |

Portkey AI Gateway 以約 122 KB 的體積提供低延遲（<1ms）路由層，支援 OpenAI、Anthropic、Azure OpenAI、Google Gemini、AWS Bedrock、Groq、Ollama、Mistral、Cohere 等 50 多家供應商，並提供自動重試（最多 5 次、指數退避）、以錯誤為條件的備援、加權負載平衡、請求逾時、簡單或語意快取、50 多種護欄插件，以及多模態與 Realtime API 支援[^gh-readme]。

```mermaid
flowchart LR
    A["應用程式 / SDK"] -->|"OpenAI 相容請求 + 標頭"| B["Portkey AI Gateway<br/>localhost:8787/v1"]
    B --> C{"路由策略"}
    C -->|"fallback"| D["供應商 A"]
    C -->|"loadbalance"| E["供應商 B"]
    C -->|"conditional"| F["供應商 C"]
    B --> G["Gateway Console<br/>/public/"]
```

## 系統需求

- **npx / bunx 方式**：Node.js 與 npm（或 Bun）[^gh-readme]
- **Docker 方式**：Docker Engine（Docker Compose 方式另需 Docker Compose）
- **原始碼建置方式**：git、Node.js、npm
- **Cloudflare Workers 方式**：Wrangler CLI 與 Cloudflare 帳號
- 不需要外部資料庫；快取可選用 Redis（相依套件 `ioredis`）[^gh-deploy]

## 部署方式

### 1. npx（最快）

```bash
npx @portkey-ai/gateway
```

啟動後 Gateway 位於 `http://localhost:8787/v1`，Gateway Console 位於 `http://localhost:8787/public/`[^gh-readme]。

### 2. Bun

```bash
bunx @portkey-ai/gateway
```

### 3. Docker

```bash
docker run --rm -p 8787:8787 portkeyai/gateway:latest
```

Docker 映像名稱為 `portkeyai/gateway:latest`（亦發布於 Docker Hub），預設暴露埠號 8787，基底映像為 `node:20-alpine`[^gh-deploy][^dockerhub]。

### 4. Docker Compose

```bash
wget "https://raw.githubusercontent.com/Portkey-AI/gateway/main/docker-compose.yaml"
docker compose up -d
```

專案提供的 `docker-compose.yaml` 內容如下[^gh-deploy]：

```yaml
version: '3'
services:
  web:
    ports:
      - "8787:8787"
    image: "portkeyai/gateway:latest"
    restart: always
```

### 5. 從原始碼建置（Node.js 伺服器）

```bash
git clone https://github.com/portkey-ai/gateway
cd gateway
npm i
npm run build
node build/start-server.js
```

### 6. 其他部署平台

- **Cloudflare Workers**：`npm install` 後執行 `npm run deploy`
- **AWS EC2（CloudFormation）**：範本會建立開啟 8787 埠的執行個體，並以 `sudo docker run -p 8787:8787 -d portkeyai/gateway:latest` 啟動
- **Kubernetes**：使用 `deployment.yaml`（建立 `portkeyai` 命名空間、容器埠 8787、NodePort Service）
- **Replit、Zeabur、Supabase Functions、Fastly、F5 Distributed Cloud** 皆有一鍵部署或對應的部署流程[^gh-deploy]

### 7. 企業版部署

Portkey 另提供 AWS、Azure、GCP、OpenShift、Kubernetes 等私有化企業版，包含組織管理、密鑰管理、存取控制、PII 遮罩與合規（SOC2、HIPAA、GDPR）功能[^gh-deploy]。

## 呼叫 Gateway

自架的開源閘道本身**沒有內建身分驗證機制**，也不需要 Portkey API 金鑰即可做基本路由；部分部署指南指出閘道為無狀態、不需要環境變數、磁碟區或資料庫[^vultr]。呼叫時透過標頭告知要使用的供應商與該供應商的金鑰。

### 使用 cURL

```bash
curl http://localhost:8787/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "x-portkey-provider: openai" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

關鍵標頭[^docs-headers]：

| 標頭 | 說明 |
| :--- | :--- |
| `x-portkey-provider` | 供應商名稱（例如 `openai`、`anthropic`） |
| `Authorization` | 供應商的 API 金鑰（`Bearer <key>`）；若供應商原生使用 `x-api-key` 等格式，Portkey 會自動轉換 |
| `x-portkey-config` | 路由設定：設定 ID 或完整的 JSON 字串 |
| `x-portkey-custom-host` | 自訂上游基礎網址 |
| `x-portkey-api-key` | Portkey 雲端 API 金鑰（僅串接 Portkey 雲端功能時需要） |
| `x-portkey-virtual-key` | 以虛擬金鑰名稱取代原始供應商金鑰 |

### 使用 OpenAI SDK（Node.js）

```javascript
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: 'sk-your-openai-key',
  baseURL: 'http://localhost:8787/v1',
  defaultHeaders: {
    'x-portkey-provider': 'openai'
  }
});
```

### 使用 Portkey SDK（Python）

```python
from portkey_ai import Portkey

client = Portkey(
    provider="openai",        # 或 'anthropic'、'bedrock'、'groq' 等
    Authorization="sk-***"    # 供應商 API 金鑰
)

client.chat.completions.create(
    messages=[{"role": "user", "content": "What's the weather like?"}],
    model="gpt-4o-mini"
)
```

Portkey SDK 預設導向閘道端點，因此可用同一套介面操作本機或雲端的閘道[^gh-readme]。

使用 OpenAI SDK 搭配 Portkey 的 `createHeaders()` 輔助函式時，同樣傳入 `provider` 與供應商金鑰即可；Portkey 雲端 API 金鑰僅在需要雲端可觀測性或虛擬金鑰時才需提供[^docs-configs]。

## 設定檔：`conf.json`

自架的閘道可透過專案根目錄的 `conf.json`（範本為 `conf.example.json`）預先設定供應商整合與憑證，需設定環境變數 `FETCH_SETTINGS_FROM_FILE=true` 才會載入[^gh-conf]。完整範例如下：

```json
{
  "admin_token": "set-a-strong-local-admin-token",
  "plugins_enabled": [
    "default",
    "portkey",
    "aporia",
    "sydelabs",
    "pillar",
    "patronus",
    "pangea",
    "promptsecurity",
    "panw-prisma-airs",
    "walledai"
  ],
  "credentials": {
    "portkey": {
      "apiKey": "..."
    }
  },
  "cache": false,
  "integrations": [
    {
      "provider": "anthropic",
      "slug": "dev_team_anthropic",
      "credentials": {
        "apiKey": "sk-ant-..."
      },
      "rate_limits": [
        { "type": "requests", "unit": "rph", "value": 3 },
        { "type": "tokens", "unit": "rph", "value": 3000 }
      ],
      "models": [
        {
          "slug": "claude-3-7-sonnet-20250219",
          "status": "active",
          "pricing_config": null
        }
      ]
    }
  ]
}
```

欄位說明[^gh-conf]：

| 欄位 | 說明 |
| :--- | :--- |
| `admin_token` | 本機管理權杖 |
| `plugins_enabled` | 啟用的護欄／插件名稱陣列 |
| `credentials.portkey.apiKey` | 連接 Portkey 控制平面用的 API 金鑰（僅使用本機路由時非必要） |
| `cache` | 是否啟用快取（布林值） |
| `integrations[]` | 供應商整合清單 |
| `integrations[].provider` | 供應商名稱（如 `anthropic`、`openai`） |
| `integrations[].slug` | 此整合在本機的唯一識別名稱 |
| `integrations[].credentials.apiKey` | 供應商 API 金鑰 |
| `integrations[].rate_limits` | 速率限制（`type` 為 `requests` 或 `tokens`，`unit` 如 `rph`） |
| `integrations[].models` | 模型清單（`slug`、`status`、`pricing_config`） |

相關環境變數[^gh-deploy]：

| 變數 | 說明 |
| :--- | :--- |
| `FETCH_SETTINGS_FROM_FILE` | 設為 `true` 時從 `conf.json` 載入設定 |
| `CUSTOM_HEADERS_TO_IGNORE` | 要忽略的自訂標頭清單 |
| `ENVIRONMENT` | 環境名稱（`dev`、`staging`、`production`） |

## 路由策略與設定物件（Config Object）

路由設定可透過 `x-portkey-config` 標頭、Portkey SDK 的 `config` 參數，或 OpenAI SDK 的 `createHeaders()` 傳入，格式為 JSON 物件或設定 ID[^docs-configs]。`strategy.mode` 支援四種模式：`single`、`loadbalance`、`fallback`、`conditional`[^docs-config-object]。

### 備援（fallback）

```json
{
  "strategy": { "mode": "fallback" },
  "targets": [
    { "provider": "openai", "api_key": "...", "override_params": { "model": "gpt-4o" } },
    { "provider": "anthropic", "api_key": "...", "override_params": { "model": "claude-sonnet-4-20250514" } }
  ]
}
```

### 負載平衡（loadbalance）

```json
{
  "strategy": { "mode": "loadbalance" },
  "targets": [
    { "provider": "openai", "api_key": "...", "weight": 0.7 },
    { "provider": "anthropic", "api_key": "...", "weight": 0.3 }
  ]
}
```

### 條件路由（conditional）

```json
{
  "strategy": {
    "mode": "conditional",
    "conditions": [
      { "query": { "params.model": { "$eq": "claude-sonnet" } }, "then": "claude-target" },
      { "query": { "params.model": { "$eq": "gpt-4o" } }, "then": "gpt-target" }
    ],
    "default": "gpt-target"
  },
  "targets": [
    { "name": "claude-target", "override_params": { "model": "@anthropic/claude-sonnet-4-5-20250514" } },
    { "name": "gpt-target", "override_params": { "model": "@openai/gpt-4o" } }
  ]
}
```

策略可任意巢狀組合（例如 conditional 內再包 loadbalance，loadbalance 內再包 fallback），`targets` 內也可包含巢狀的 `strategy` 與 `targets`[^docs-config-object]。此外設定物件支援 `retry`（例如 `{"attempts": 5}`）、`cache`（例如 `{"mode": "simple"}`）、`cb_config`（斷路器：`failure_threshold`、`cooldown_interval`）等欄位[^docs-config-object]。

### 以程式附加路由設定

```python
config = {
  "retry": {"attempts": 5},
  "output_guardrails": [{
    "default.contains": {"operator": "none", "words": ["Apple"]},
    "deny": True
  }]
}

client = client.with_options(config=config)
```

## 驗證安裝

1. 啟動閘道後，確認服務回應：

```bash
curl -I http://localhost:8787/v1/chat/completions
```

2. 發送實際請求（見前述 cURL 範例），成功時會回傳 `chat.completion` 物件與模型回覆[^vultr]。

3. 開啟 `http://localhost:8787/public/` 檢視 Gateway Console 的請求日誌與測試面板；Console 亦提供負載平衡、備援與重試等路由規則的設定介面[^gh-readme][^vultr]。

## 安全性與營運注意事項

- 開源自架閘道**沒有內建驗證層**，直接對外暴露等於讓任何能連線的人使用你的供應商金鑰；正式環境應在閘道前方加上身分驗證與網路限制[^vultr]。Vultr 的部署範例使用 Traefik 反向代理，對 `/public` 與 `/log/stream` 套用 Basic Auth、對 API 路徑套用 IP 允許清單[^vultr]。
- 供應商金鑰應以環境變數或密鑰管理系統保存，避免寫入版本控制；`conf.json` 內的 `credentials` 亦同。
- 使用 `admin_token` 時應設定高強度值[^gh-conf]。

## 參考文獻

[^gh-repo]: Portkey AI. (n.d.). *Portkey AI Gateway* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/portkey-ai/gateway

[^gh-readme]: Portkey AI. (n.d.). *README.md* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Portkey-AI/gateway/blob/main/README.md

[^gh-deploy]: Portkey AI. (n.d.). *installation-deployments.md* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Portkey-AI/gateway/blob/main/docs/installation-deployments.md

[^gh-conf]: Portkey AI. (n.d.). *conf.example.json* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Portkey-AI/gateway/blob/main/conf.example.json

[^gh-releases]: Portkey AI. (2026). *Portkey AI Gateway* (Version 1.15.2) [Computer software]. GitHub. https://github.com/portkey-ai/gateway/releases

[^dockerhub]: Portkey AI. (n.d.). *portkeyai/gateway*. Docker Hub. Retrieved 2026-12-25, from https://hub.docker.com/r/portkeyai/gateway

[^docs-headers]: Portkey. (n.d.). *Headers*. Portkey Docs. Retrieved 2026-12-25, from https://docs.portkey.ai/docs/api-reference/inference-api/headers

[^docs-configs]: Portkey. (n.d.). *Configs*. Portkey Docs. Retrieved 2026-12-25, from https://docs.portkey.ai/docs/product/ai-gateway/configs

[^docs-config-object]: Portkey. (n.d.). *Gateway config object*. Portkey Docs. Retrieved 2026-12-25, from https://docs.portkey.ai/docs/aigw/api-reference/inference-api/config-object

[^vultr]: Vultr. (n.d.). *How to deploy Portkey open source AI gateway for LLM routing*. Vultr Docs. Retrieved 2026-12-25, from https://docs.vultr.com/how-to-deploy-portkey-open-source-ai-gateway-for-llm-routing
