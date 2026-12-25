# LiteLLM 的輕量級自由開源軟體（FOSS）替代方案調查

## 摘要

LiteLLM 是目前最流行的 LLM 閘道器之一，提供「以 OpenAI 格式呼叫 100+ 家 LLM 供應商」的統一介面，並附帶成本追蹤、防護欄、負載平衡與日誌功能；截至 2026 年 12 月，其 GitHub 儲存庫約有 65,771 顆星[^litellm-repo]。然而 LiteLLM 的代理伺服器以 Python/FastAPI 實作，管理功能需要 PostgreSQL，且 2026 年曾發生兩次 PyPI 供應鏈安全事件[^pypi-incident][^litellm-security]。因此許多團隊希望尋找更輕量的替代方案：單一靜態執行檔、無需資料庫、低記憶體佔用，或是由 Go/Rust 等編譯式語言撰寫，同時仍提供 OpenAI 相容 API。

本報告整理目前活躍且可用的 FOSS LiteLLM 替代方案，依「輕量程度」與「成熟度」分類，涵蓋 Go、Rust、TypeScript、Python 等不同技術棧，並附上各專案的星數、授權、部署形式與主要特色，最後提供選型建議。

---

## 一、為何需要 LiteLLM 的替代方案

### 1.1 LiteLLM 的基本屬性

LiteLLM 由 BerriAI 維護，GitHub 描述為「最快的 AI Gateway，Rust 核心搭配 Python SDK，以 OpenAI（或原生）格式呼叫 100+ 家 LLM API，並提供成本追蹤、防護欄、負載平衡與日誌」[^litellm-repo]。其授權為 MIT 核心搭配商業授權的企業功能[^litellm-repo]。代理伺服器本身需要 PostgreSQL 才能使用虛擬金鑰、預算、花費追蹤與管理介面等狀態型功能[^litellm-db]。

### 1.2 輕量替代方案的共同動機

- **資源佔用**：LiteLLM 以 Python 撰寫，報導指出每個 worker 約需 500 MB 記憶體，其中約 200 MB 來自 Prisma 相依套件[^litellm-tradeoffs]。
- **部署相依性**：完整的 LiteLLM 代理功能需要 PostgreSQL，可選 Redis[^litellm-db]。
- **供應鏈風險**：2026 年 3 月，`litellm` 的 PyPI 套件遭到供應鏈攻擊，惡意版本 `1.82.7` 與 `1.82.8` 透過 `proxy_server.py` 與 `litellm_init.pth` 植入憑證竊取程式，在約 2.5 小時的暴露期間內被下載超過 11.9 萬次，竊取環境變數、SSH 金鑰、雲端憑證與資料庫密碼並外洩至非官方網域[^pypi-incident][^litellm-security]。2026 年 10 月又發生一次惡意版本 `1.107.0` 事件，攻擊者利用 Python 啟動掛鉤（`.pth` 與 `sitecustomize.py`）蒐集憑證，並透過官方 Docker 映像散布[^litellm-tradeoffs]。
- **效能與啟動時間**：編譯式語言的單一執行檔通常有更低的延遲、更小的記憶體佔用與更快的冷啟動速度。

---

## 二、Go 語言的輕量替代方案

### 2.1 Bifrost（Maxim AI）— 最成熟的輕量選項

- **儲存庫**：`maximhq/bifrost`[^bifrost]
- **星數**：10,657 顆星（2026-12-25 擷取）[^bifrost]
- **語言／授權**：Go／Apache-2.0[^bifrost]
- **部署形式**：單一 Go 二進位檔、Docker、npx、Go SDK、Helm chart、Nix flake[^bifrost]
- **精神**：定位為 LLM 閘道器、MCP 閘道器與代理閘道器三合一，提供 10,000+ 模型的統一 OpenAI 相容 API，在 5,000 RPS 下額外開銷低於 200 微秒[^bifrost]
- **主要特色**：自動容錯移轉、負載平衡、語意快取、虛擬金鑰與預算、網頁管理介面、Prometheus 指標與分散式追蹤、MCP 支援、多模態輸入[^bifrost]
- **適合對象**：想要一個成熟、無需資料庫、可快速啟動的單一二進位閘道器的團隊

### 2.2 GoModel（ENTERPILOT）— 明確以 LiteLLM 替代品自居

- **儲存庫**：`ENTERPILOT/GoModel`[^gomodel]
- **星數**：1,495 顆星[^gomodel]
- **語言／授權**：Go／MIT[^gomodel]
- **部署形式**：Docker、macOS/Linux 安裝腳本、Windows PowerShell、Docker Compose、Helm chart[^gomodel]
- **精神**：GitHub 描述直接寫明「為代理而生的 AI 閘道器／代理，以 Go 撰寫，是 LiteLLM 的替代方案」，並強調 LiteLLM 曾遭駭客入侵[^gomodel]
- **主要特色**：同時提供 OpenAI、Anthropic、Gemini 三種相容 API（`/v1`、`/v1/messages`、`/v1beta/models/{model}:generateContent`）、虛擬模型與負載平衡、工作階段黏著、容錯移轉與斷路器、成本追蹤與預算、速率限制、模型存取控制、MCP 閘道、防護欄、Prometheus/OpenTelemetry 可觀測性、內建儀表板與測試台[^gomodel]
- **備註**：部分進階功能（提示壓縮、智慧路由、OIDC SSO）屬於付費的 GoModel Pro[^gomodel]

### 2.3 9RouterX — 面向 AI 程式代理的單一 Go 二進位檔

- **儲存庫**：`yanstd888/9routerx`[^9routerx]
- **星數**：416 顆星[^9routerx]
- **語言／授權**：Go（後端）＋Svelte 5（內嵌儀表板）／MIT[^9routerx]
- **部署形式**：單一 Go 二進位檔（Linux/macOS/Windows）、Docker 映像，內嵌 SQLite，不需外部資料庫或 Redis[^9routerx]
- **精神**：自託管的 OpenRouter／LiteLLM 替代品，專為 Claude Code、Cursor、Codex、Cline 等 AI 程式代理設計[^9routerx]
- **主要特色**：內建 416 個供應商項目與 248 個免費模型、自動容錯移轉與組合路由（16 種策略）、健康探測與斷路器、Token Saver 可逆工具輸出壓縮、每把金鑰的預算與速率限制、MCP 伺服器與可選的 A2A 路由、Svelte 5 儀表板[^9routerx]

### 2.4 Inference Gateway

- **儲存庫**：`inference-gateway/inference-gateway`[^inference-gateway]
- **星數**：212 顆星[^inference-gateway]
- **語言／授權**：Go／Apache-2.0[^inference-gateway]
- **部署形式**：獨立二進位檔、Docker（distroless）、Docker Compose、Kubernetes Operator[^inference-gateway]
- **主要特色**：統一的 OpenAI 相容 API 端點、18+ 供應商、工具使用、MCP 支援、A2A 伺服器、OPA/Rego 防護欄、PII 偵測、串流、視覺與多模態、OpenTelemetry、OIDC 驗證[^inference-gateway]
- **備註**：專案低調，README 未與 LiteLLM 直接比較[^inference-gateway]

### 2.5 One API 與 New API — 華語圈最廣泛使用的選項

- **One API**（`songquanpeng/one-api`）：37,619 顆星、Go／MIT、單一執行檔與 Docker、SQLite 預設（可選 MySQL/PostgreSQL）、30+ 供應商、金鑰管理與配額、負載平衡、模型映射、自動重試、網頁介面[^one-api]
- **New API**（`QuantumNous/new-api`）：54,163 顆星、Go＋TypeScript／AGPL-3.0、One API 的後繼分支、支援 OpenAI／Anthropic／Gemini 端點、通道優先權與權重路由、成本會計、OAuth/OIDC 與通行密鑰、JavaScript 外掛、網頁控制台；需要資料庫（SQLite／PostgreSQL／MySQL，可選 Redis 與 ClickHouse）[^new-api]
- **共同點**：兩者皆為功能完整的「金鑰管理與二次分發」閘道器，功能豐富但也比 Bifrost 等更偏管理平台；New API 需要資料庫，較不符合「極簡輕量」嚴格定義

### 2.6 其他 Go 小專案

- **StevenGann/bifrost**（0 顆星）：Ollama 與 OpenAI 雙協定、單一靜態 Go 二進位檔（約 13 MB）、無資料庫（JSONL 帳本）、PII 遮罩、斷路器、租用戶金鑰與預算、Prometheus 指標、即時儀表板，主打家庭實驗室與 Raspberry Pi 規模[^stevengann-bifrost]
- **LiteLLM-Go**（`aryanmehrotra/LiteLLM-Go`，8 顆星）：Go 原生的 LiteLLM 替代品，23 家供應商、6 種路由策略、防護欄、虛擬金鑰、成本追蹤、管理儀表板，單一靜態二進位檔但完整功能需要 PostgreSQL[^litellm-go]
- **Instawork/llm-proxy**（42 顆星）：Go 撰寫，主打成本追蹤與速率限制，支援 OpenAI／Anthropic／Gemini／Bedrock／OpenRouter，具斷路器、PII 遮罩、管理儀表板；尚未有正式版本標籤[^instawork-llm-proxy]

---

## 三、Rust 語言的輕量替代方案

### 3.1 Respan Gateway — 強調效能的 Rust 單一執行檔

- **儲存庫**：`respanai/respan-gateway`[^respan]
- **星數**：1,626 顆星[^respan]
- **語言／授權**：Rust／Apache-2.0（README 標示 MIT 或 Apache-2.0 雙授權）[^respan]
- **部署形式**：單一 Rust 二進位檔、Docker、pip 套件、cargo install、安裝腳本，也能以 Python 或 Rust 內嵌執行[^respan]
- **精神**：以 Rust 撰寫的開源 LLM 閘道器，提供 OpenAI、Anthropic、Gemini 與 37+ 家供應商（含任何 OpenAI 相容端點）的統一端點，並可在 OpenAI/Anthropic/Gemini SDK 之間雙向轉譯[^respan]
- **主要特色**：多模態（即時語音、影像、視訊、語音、嵌入）、伺服器端工具（MCP 與 14 家內建工具供應商）、容錯移轉與對衝請求（先到先答、最便宜或最快）、外掛系統、內建網頁可觀測性、無須設定即可啟動[^respan]

### 3.2 AISIX（API7）— 零資料庫的 Rust 閘道器

- **儲存庫**：`api7/aisix`[^aisix]
- **星數**：256 顆星[^aisix]
- **語言／授權**：Rust／Apache-2.0（另有商業的 Enterprise 與 Cloud 版本）[^aisix]
- **部署形式**：單一靜態二進位檔、Docker；OSS 版無須資料庫或控制平面，宣告式 `resources.yaml` 配置，可用 etcd 做多副本[^aisix]
- **特色**：OpenAI 相容代理（chat/completions、responses、embeddings、rerank、images、audio、videos、files、batches、realtime 等）、Anthropic Messages API 原生路由、六種路由與容錯策略、集成模型（多模型投票與評審）、語意路由、速率限制與並發上限、防護欄（PII、Presidio、Lakera、Bedrock 等）、精確快取、MCP 閘道與 A2A 代理閘道、OIDC/JWT 驗證、Prometheus 與 OTLP 可觀測性[^aisix]
- **與 LiteLLM 的比較**：API7 的比較頁指出 AISIX 適合想要無資料庫編譯式 Rust 閘道器、語意路由與完整流量路徑防護的團隊；LiteLLM 則適合需要可匯入 Python SDK、100+ 供應商轉接器與 OSS 花費預算的團隊[^aisix]

### 3.3 oxllm — 極簡、專為邊緣裝置與「免費供應商衝浪」設計

- **儲存庫**：`planetf1/oxllm`[^oxllm]
- **星數**：15 顆星[^oxllm]
- **語言／授權**：Rust／Apache-2.0[^oxllm]
- **部署形式**：單一靜態二進位檔（精簡後約 2.6 MB）、閒置記憶體約 14 MB，可安裝為 systemd/launchd 常駐服務；無需 Docker、資料庫或外部收集器[^oxllm]
- **特色**：完全在記憶體中運作、零磁碟持久化，支援分層容錯供應商池、自動速率限制偵測、斷路器、EWMA 最快回應與最便宜路由策略、工作階段親和、`/v1/messages` 與 OpenAI Responses／Conversations API、SIGHUP 熱重載、內建狀態查詢[^oxllm]
- **適合對象**：資源受限的邊緣裝置（例如 OpenWrt 路由器）、開發者工作站、個人使用；不適合需要多租戶治理的企業場景

### 3.4 Helicone AI Gateway

- **儲存庫**：`Helicone/ai-gateway`[^helicone]
- **星數**：653 顆星[^helicone]
- **語言／授權**：Rust／GPL-3.0[^helicone]
- **部署形式**：Docker、npx、Kubernetes；單一 Rust 二進位檔約 30 MB[^helicone]
- **特色**：100+ 模型與 20+ 供應商的 OpenAI 相容語法、模型延遲／供應商 P2C+PeakEWMA／加權／成本路由、速率限制（請求數、token、金額）、記憶體／Redis／S3 快取、Helicone 追蹤與 OpenTelemetry；宣稱 P95 延遲低於 5 毫秒、記憶體約 64 MB、每秒約 3,000 次請求[^helicone]
- **備註**：最後推送時間為 2025-11-21，活躍度低於 Bifrost 與 Respan；GPL-3.0 授權需注意[^helicone]

### 3.5 其他 Rust 專案

- **modelrouter**（`keithmackay/modelrouter`，1 顆星）：單一靜態 Rust 二進位檔、內建 SQLite、OpenAI 相容，支援多層級預算強制、管理介面、Webhook、回應快取、A/B 實驗、工作階段黏著、MCP 伺服器登錄、SSO/OIDC、外掛系統；但社群極小且版本為 v0.2.0[^modelrouter]
- **TensorZero**（11.7 千顆星，Apache-2.0）：整合閘道器、可觀測性、評估、最佳化與實驗的完整 LLMOps 平台，閘道器以 Rust 撰寫且提供 OpenAI 相容端點；**但該儲存庫已於 2026-06-12 由擁有者封存，現為唯讀**[^tensorzero]，不建議新專案採用

---

## 四、TypeScript 與 Python 方案

### 4.1 Portkey AI Gateway（TypeScript）

- **儲存庫**：`Portkey-AI/gateway`[^portkey]
- **星數**：13,562 顆星[^portkey]
- **語言／授權**：TypeScript／MIT[^portkey]
- **部署形式**：npm/npx、Docker、Node.js 伺服器、Cloudflare Workers、Replit、企業 private cloud 與 Kubernetes[^portkey]
- **特色**：1,600+ 模型與 250+ 供應商、容錯移轉與自動重試（最多 5 次）、負載平衡、多模態、即時 API（WebSocket）、50+ 預建防護欄、簡單與語意快取、虛擬金鑰與 RBAC、MCP 閘道、使用分析、SOC2／HIPAA／GDPR／CCPA 合規；宣稱低於 1 毫秒延遲、122 KB 體積[^portkey]
- **備註**：功能豐富且與 Portkey 商業平台綁定較深，但閘道器本身可自託管；GitHub 最後推送 2026-11-20[^portkey]

### 4.2 LM-Proxy（Python/FastAPI）

- **儲存庫**：`Nayjest/lm-proxy`[^lm-proxy]
- **星數**：177 顆星[^lm-proxy]
- **語言／授權**：Python／MIT[^lm-proxy]
- **特色**：OpenAI 相容 HTTP 代理，支援 OpenAI、Anthropic、Google 與本機 PyTorch 模型，可作為函式庫匯入或獨立服務，含模式比對路由、虛擬金鑰、速率限制、OIDC 驗證[^lm-proxy]
- **備註**：仍是 Python 生態，但比 LiteLLM 輕量得多，適合 Python 微專案[^lm-proxy]

### 4.3 LLM-API-Key-Proxy（Python/FastAPI）

- **儲存庫**：`Mirrowel/LLM-API-Key-Proxy`[^key-proxy]
- **星數**：570 顆星[^key-proxy]
- **語言／授權**：Python（FastAPI），代理應用 MIT、韌性函式庫 LGPL-3.0[^key-proxy]
- **特色**：OpenAI 與 Anthropic 相容端點、多供應商、自動金鑰輪替與負載平衡、索引鍵層級鎖定與遞增冷卻、OAuth（Gemini CLI）、互動式 TUI、詳細請求日誌、多架構 Docker 映像[^key-proxy]
- **備註**：其多供應商支援仍透過 LiteLLM 作為後備，並非完全獨立於 LiteLLM[^key-proxy]

---

## 五、輕量程度與定位比較

```mermaid
graph TD
    A[LiteLLM] --> B[輕量替代方案]
    B --> C[Go 單一二進位檔]
    B --> D[Rust 單一二進位檔]
    B --> E[TypeScript / Python]
    C --> C1[Bifrost 10.7k★ Apache-2.0]
    C --> C2[GoModel 1.5k★ MIT]
    C --> C3[9RouterX 416★ MIT]
    C --> C4[Inference Gateway 212★ Apache-2.0]
    C --> C5[One API 37.6k★ MIT]
    C --> C6[New API 54.2k★ AGPL-3.0]
    D --> D1[Respan Gateway 1.6k★ Apache-2.0]
    D --> D2[AISIX 256★ Apache-2.0]
    D --> D3[Helicone AI Gateway 653★ GPL-3.0]
    D --> D4[oxllm 15★ Apache-2.0]
    E --> E1[Portkey Gateway 13.6k★ MIT]
    E --> E2[LM-Proxy 177★ MIT]
    E --> E3[LLM-API-Key-Proxy 570★ 雙授權]
```

### 選型建議

- **想要最成熟、生態最完整的輕量單一二進位檔**：Bifrost（Go、Apache-2.0、10,657 星）[^bifrost]
- **想要明確宣稱取代 LiteLLM、同時支援 OpenAI／Anthropic／Gemini 三協定**：GoModel（Go、MIT）[^gomodel]
- **想要極致輕量、跑在路由器或低資源裝置**：oxllm（Rust，約 2.6 MB 二進位、約 14 MB 記憶體）[^oxllm]
- **想要 Rust 效能與完整多供應商／多模態功能**：Respan Gateway[^respan]；需要企業級治理、語意路由與 MCP/A2A 閘道則選 AISIX[^aisix]
- **想要專為 AI 程式代理（Claude Code、Cursor、Codex）設計**：9RouterX[^9routerx]
- **華語圈、重視使用者與金鑰管理介面**：One API（MIT、較輕）或 New API（AGPL、功能較多但需要資料庫）[^one-api][^new-api]
- **偏好 TypeScript 與邊緣部署**：Portkey Gateway[^portkey]
- **Python 微專案**：LM-Proxy[^lm-proxy]

---

## 六、來源批判與限制

- **供應商自述的效能數據**（例如 Bifrost 的「5,000 RPS 下低於 200 微秒」、Respan 的「0.07 毫秒延遲」、Helicone 的「P95 低於 5 毫秒」）皆來自各專案自己的 README 或網站，缺乏獨立第三方驗證，解讀時應保留[^bifrost][^respan][^helicone]。
- **星數代表社群關注度而非品質**：部分高星專案（One API 37.6k、New API 54.2k）屬於華語圈的金鑰管理工具，功能完整但需要資料庫，未必符合「輕量」需求[^one-api][^new-api]；部分低星專案（oxllm 15 星、modelrouter 1 星）雖極輕量但維護者少、風險較高[^oxllm][^modelrouter]。
- **活躍度應納入考量**：Helicone AI Gateway 最後推送為 2025-11-21[^helicone]；TensorZero 已於 2026-06-12 封存[^tensorzero]；相對地 Bifrost、GoModel、Respan、AISIX、9RouterX 在 2026-12-24 前後仍有推送[^bifrost][^gomodel][^respan][^aisix][^9routerx]。
- **安全與授權**：LiteLLM 的兩次供應鏈事件顯示，即使自託管，套件管理與映像簽章仍至關重要[^pypi-incident][^litellm-security]；此外 Portkey 與相關商業平台、New API 的 AGPL-3.0 與附加條款、Helicone 的 GPL-3.0 都可能影響商用整合[^portkey][^new-api][^helicone]。
- **資訊時效**：星數與推送時間皆為 2026-12-25 前後的擷取值，後續可能變動。

---

## 參考文獻

[^litellm-repo]: BerriAI. (n.d.). *litellm* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/BerriAI/litellm

[^litellm-db]: BerriAI. (n.d.). *Proxy database info*. LiteLLM Docs. Retrieved 2026-12-25, from https://docs.litellm.ai/docs/proxy/db_info

[^litellm-tradeoffs]: MPIV. (2026). *LiteLLM in production: Architecture, tradeoffs and operational reality*. https://mpiv.ai/blog/litellm-in-production-architecture-tradeoffs-and-operational-reality-2026

[^pypi-incident]: Python Package Index. (2026-04-02). *Incident report: LiteLLM/Telnyx supply chain attack*. https://blog.pypi.org/posts/2026-04-02-incident-report-litellm-telnyx-supply-chain-attack/

[^litellm-security]: BerriAI. (2026-03). *Security update: LiteLLM PyPI compromise*. LiteLLM Blog. https://docs.litellm.ai/blog/security-update-march-2026

[^bifrost]: Maxim AI. (n.d.). *bifrost* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/maximhq/bifrost

[^gomodel]: ENTERPILOT. (n.d.). *GoModel* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/ENTERPILOT/GoModel

[^9routerx]: yanstd888. (n.d.). *9routerx* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/yanstd888/9routerx

[^inference-gateway]: Inference Gateway. (n.d.). *inference-gateway* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/inference-gateway/inference-gateway

[^one-api]: songquanpeng. (n.d.). *one-api* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/songquanpeng/one-api

[^new-api]: QuantumNous. (n.d.). *new-api* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/QuantumNous/new-api

[^stevengann-bifrost]: StevenGann. (n.d.). *bifrost* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/StevenGann/bifrost

[^litellm-go]: aryanmehrotra. (n.d.). *LiteLLM-Go* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/aryanmehrotra/LiteLLM-Go

[^instawork-llm-proxy]: Instawork. (n.d.). *llm-proxy* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Instawork/llm-proxy

[^respan]: Respan. (n.d.). *respan-gateway* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/respanai/respan-gateway

[^aisix]: API7. (n.d.). *aisix* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/api7/aisix

[^oxllm]: planetf1. (n.d.). *oxllm* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/planetf1/oxllm

[^helicone]: Helicone. (n.d.). *ai-gateway* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Helicone/ai-gateway

[^modelrouter]: keithmackay. (n.d.). *modelrouter* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/keithmackay/modelrouter

[^tensorzero]: TensorZero. (n.d.). *tensorzero* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/tensorzero/tensorzero

[^portkey]: Portkey AI. (n.d.). *gateway* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Portkey-AI/gateway

[^lm-proxy]: Nayjest. (n.d.). *lm-proxy* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Nayjest/lm-proxy

[^key-proxy]: Mirrowel. (n.d.). *LLM-API-Key-Proxy* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Mirrowel/LLM-API-Key-Proxy
