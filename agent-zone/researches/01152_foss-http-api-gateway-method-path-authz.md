# 支援細粒度方法與路徑授權的 FOSS HTTP API Gateway／Proxy 方案調查

## 摘要

本報告調查可自行託管、開放原始碼（FOSS）的 HTTP API Gateway／Reverse Proxy，重點在於**細粒度的存取控制（AuthZ）**：能夠針對特定 HTTP method（如 `GET`、`DELETE`）與特定 URL path（含前綴、萬用字元或正規表示式）設定允許或拒絕規則，而非僅以服務層級或粗粒度路由處理。報告排除以 Kubernetes Ingress 控制器為唯一定位的工具（例如 Traefik），涵蓋可獨立部署為 HTTP 代理／閘道的候選方案，並比較其授權模型、授權外掛、授權資訊粒度、授權判定的彈性與授權功能的開放原始碼邊界。調查發現，多數候選方案都能達到「方法 + 路徑」等級的授權，但差別在於：規則是否可與**身分（consumer／JWT claim／角色）**結合、是否需拆分大量路由物件、以及哪些授權外掛被產品分級列為企業版功能。對一般自託管需求而言，Apache APISIX、Ory Oathkeeper、Tyk OSS Gateway 與 Gravitee APIM 社群版是在「可獨立部署」、「細粒度方法／路徑授權」、「授權功能有開源實作」三方面較為均衡的選擇。

## 研究問題與範圍

### 問題陳述

提問者希望尋找 FOSS 的 HTTP API gateway／proxy，且**不是**像 Traefik 這類以 Kubernetes ingress 為主的工具，並要求能設定細粒度的授權（AuthZ），例如：

- 停用（拒絕）特定的 HTTP method，例如在 `/api/**` 上禁止 `DELETE`。
- 停用（拒絕）特定的 path，例如禁止存取 `/admin`，或只允許 `/public/*`。
- 進一步希望把「方法 + 路徑」規則與**呼叫者身分**（API key、JWT 角色、consumer 群組）結合，而不只是靜態阻擋。

### 納入與排除條件

| 面向 | 納入 | 排除 |
|---|---|---|
| 部署型態 | 可獨立執行的 HTTP 反向代理／API 閘道，或可獨立部署的 gateway 發行版 | 僅以 Kubernetes ingress controller 為主要定位且不提供獨立 proxy 模式者（提問者明確排除 ingress 類工具） |
| 授權粒度 | 可針對 HTTP method、URL path（或正規表示式）設定 allow／deny，最好能結合作者身分與角色 | 僅提供 API 層級或俗稱「全有或全無」授權者 |
| 授權模型 | 以設定檔或 API 定義授權規則，不需重新編譯程式碼 | 僅能透過硬編碼或自訂程式實作授權者（但可作為補充說明） |
| 授權內容 | 開放原始碼授權條款清楚者 | 僅企業版可用、開源版無對應機制者（但會標註其限制） |

## 評估準則

本報告以五個面向比較各方案：

1. **方法／路徑匹配能力**：路由或規則是否原生支援 HTTP method 陣列與 path 前綴／正規表示式匹配。
2. **授權與身分的結合**：是否能以 consumer、API key、JWT claim、角色或外部政策（OPA、Casbin、Remote AuthZ）做判斷。
3. **授權功能的開源邊界**：所需功能是否真的在開放原始碼版本可用，或需企業版授權。
4. **部署與維運成本**：是否可獨立部署（不強制 Kubernetes）、是否需要外部政策伺服器或資料庫。
5. **社群與生態**：授權條款、GitHub 星數與專案活躍度。

## 候選方案總覽

下表整理各候選方案在細粒度授權上的核心機制。星數與授權條款為 2027-01-01 擷取自各專案 GitHub 頁面的資訊[^apisix-repo][^oathkeeper-repo][^tyk-repo][^kong-repo][^gravitee-repo][^shenyu-repo][^easegress-repo][^krakend-repo][^pomerium-repo][^caddy-security-repo][^envoy-gateway-repo][^higress-repo][^bunkerweb-repo][^haproxy-license]，可能隨時間變動。

| 方案 | 授權條款 | GitHub 星數（約） | 方法／路徑授權機制 | 能否結合身分／角色 | 開源版授權邊界 |
|---|---|---|---|---|---|
| Apache APISIX | Apache-2.0 | 17.5k | 路由的 `uri`/`uris` 與 `methods`；`consumer-restriction` 的 `allowed_by_methods` | 可，透過 consumer、`consumer-restriction`、OPA、Casbin、Keycloak | 核心與多數授權外掛皆開源 |
| Ory Oathkeeper | Apache-2.0 | 3.6k | Access Rules 的 `match.methods` 與正規表示式 `match.url` | 可，透過 authenticator 與 authorizer 管線 | 全部核心功能開源；外部決策需自備政策服務 |
| Tyk Gateway OSS | MPL-2.0 | 10.9k | Session／政策內的 `allowed_urls`（URL 正規表示式 + `methods` 陣列） | 可，金鑰、JWT、OAuth 範圍與政策合併 | OPA、Dashboard RBAC 為付費功能 |
| Kong Gateway OSS | Apache-2.0 | 44.6k | 路由 `paths` + `methods`；ACL 外掛（v3.16+ 支援 CEL `allow_when`/`deny_when`） | 可，ACL 群組／CEL 存取 consumer 與 HTTP 屬性 | OPA、RBAC、Consumer Groups 為企業版 |
| Gravitee APIM 社群版 | Apache-2.0 | 483 | Resource Filtering 政策（Ant 風格 path + HTTP method，白名單／黑名單） | 可，與 JWT／OAuth2 plan 及 scope 檢查搭配 | RBAC 政策、GeoIP 等為企業版 |
| Apache ShenYu | Apache-2.0 | 8.9k | Selector／Rule 的 `uri` 條件與 `req_method` 條件；Divide 外掛做代理 | 可，Sign 外掛（AK/SK）PathAuth、JWT、KeyAuth 等 | 核心授權外掛開源 |
| Easegress | Apache-2.0 | 5.9k | HTTPServer 路由的 `path`／`pathPrefix` 與 `methods`；Proxy 的 `RequestMatcherSpec` | 可，Validator 外掛與 OPAFilter、WasmHost | 全部核心功能開源 |
| KrakenD 社群版 | Apache-2.0 | 2.7k | 每個 endpoint 物件各自宣告 `method` 與 path 樣板 | 部分，JWT 的 roles／scopes（需企業版才有 CEL 安全政策） | 安全政策引擎（RBAC／ABAC）、萬用路徑為企業版 |
| Pomerium | 原始碼 Apache-2.0；官方二進位另有授權 | 5.2k | 路線層級 PPL `http_method` 與 `http_path` 條件 | 可，JWT claim、email、domain、群組（企業版） | 官方二進位有營收與人數門檻；部分 criteria 為企業版 |
| Caddy + caddy-security | Apache-2.0 | 2.3k | ACL 規則 `match method` + `match path`（exact／prefix／suffix／regex） | 可，角色（roles）與 JWT／PASETO 驗證 | 全部核心功能開源 |
| Envoy Gateway | Apache-2.0 | 3.2k | HTTPRoute 的 method 與 path 匹配；SecurityPolicy `authorization.operation` 的 methods 與 path | 可，JWT claim／scope、header、CIDR | 全部核心功能開源，但實際上以 Kubernetes 為主 |
| Higress | Apache-2.0 | 10.1k | 路由匹配 method／path；`ext-auth` 的 `match_rule_method`／`match_rule_path`；OPA Wasm 外掛 | 可，key-auth／jwt-auth／oidc／OPA 外掛 | 核心外掛開源；主力部署仍偏 Kubernetes |
| HAProxy | GPL-2.0（含 OpenSSL 例外） | — | `http-request deny if { path_beg /api } { method DELETE }` 等 ACL 組合 | 可搭配 `http-request auth` 或外部認證，但無內建角色模型 | 全部功能開源 |
| BunkerWeb | AGPL-3.0 | 11.6k | 服務層級 `ALLOWED_METHODS`、路徑層級 `AUTH_BASIC_LOCATION`、`BLACKLIST_URI`、自訂 NGINX 設定 | 需以 `REVERSE_PROXY_AUTH_REQUEST` 或自訂設定達成 | 部分進階認證（OIDC／LDAP／SAML 的 include／ignore URI）為 Pro |

## 各方案詳述

### Apache APISIX

Apache APISIX 是 Apache 軟體基金會頂層專案的 API 閘道，採 Apache-2.0 授權[^apisix-repo]。其核心概念是「路由」資源：路由以 `uri`／`uris` 指定路徑，以 `methods` 指定允許匹配的 HTTP method 陣列，並可搭配 `host`、`remote_addr`、`vars` 等條件[^apisix-route]。換言之，建立兩條路由（例如只允許 `GET /api/items` 與只允許 `POST /api/items`）即可在路由層處理方法與路徑的組合。

若要把規則與呼叫者身分結合，APISIX 提供數種開源授權外掛：

- `consumer-restriction` 可限制 consumer 對特定 service／route／consumer group 的存取，並支援 `allowed_by_methods`，可針對不同 consumer 指定各自允許的 HTTP method[^apisix-consumer-restriction]。
- `opa` 外掛會將請求上下文（method、path、header、query 等）送交 Open Policy Agent 做 Rego 政策判斷，可回傳允許與否以及狀態碼[^apisix-opa]。
- `authz-keycloak` 與 `authz-casbin` 則可分別接上 Keycloak 授權服務與 Casbin 的 ACL／RBAC／ABAC 模型[^apisix-keycloak][^apisix-casbin]。

這些外掛與路由匹配都透過 Admin API 的 JSON 設定，無須重新編譯或重啟。APISIX 同時可作為 Kubernetes ingress controller 使用，但它本身是完整閘道，能獨立以 Docker 或套件方式部署。

### Ory Oathkeeper

Ory Oathkeeper 定位為「Identity & Access Proxy（IAP）」與「Access Control Decision API」，既可以當獨立反向代理攔截請求，也可以作為決策 API 供既有閘道（Envoy、Nginx、AWS API Gateway 等）查詢[^oathkeeper-docs]。專案採 Apache-2.0 授權[^oathkeeper-repo]。

Oathkeeper 的授權核心是 Access Rules（YAML／JSON）：每條規則有 `match.url` 與 `match.methods`，`url` 支援正規表示式或 glob，並可用 `<...>` 擷取群組；`methods` 則是 HTTP method 陣列[^oathkeeper-rules]。規則再依序經過 authenticator（如 `jwt`、`oauth2_introspection`、`cookie_session`、`noop` 等）與 authorizer（`allow`、`deny`、`remote`、`remote_json`、`keto_engine_acp_ory`）管線[^oathkeeper-rules]。因此「禁止 `DELETE /api/**`、但允許 `GET /api/**`」可以直接用兩條規則表達；若需要依身分或角色判斷，可把 `remote_json` 指向自製或政策服務，或串接 Ory Keto。

Oathkeeper 的優點是規則模型簡單、無資料庫相依，缺點是複雜的 RBAC／ABAC 政策需要自行提供決策後端。

### Tyk Gateway OSS

Tyk 的 Gateway、Pump、Identity Broker 與 Helm Chart 以 MPL-2.0 開放授權；Dashboard、Developer Portal 等為商業元件[^tyk-oss][^tyk-repo]。在 OSS Gateway 中，金鑰或 session 可帶有 `access_rights`，其中 `allowed_urls` 是一個清單，每筆包含 URL 正規表示式與允許的 method 陣列，且支援 query／header 條件；若 `allowed_urls` 非空，Gateway 即採「預設拒絕」模式[^tyk-access-rights]。

實務上，Tyk OSS 可把「哪些路徑、哪些方法」組合為可重用政策（policies），再套用到 API key、JWT 或 OAuth 範圍上；JWT 的 scope 也能映射到政策。其優點是細粒度規則直接綁定金鑰，適合做API 產品的權限控管；限制是 OPA 與 Dashboard 的 RBAC 不在開放原始碼版本中[^tyk-oss]。

### Kong Gateway OSS

Kong Gateway OSS 以 Apache-2.0 授權[^kong-repo]。其路由實體原生支援 `paths` 與 `methods` 欄位，因此可透過拆分路由來限制特定 method 或 path[^kong-routes]。在授權方面，OSS 內建 ACL 外掛：它以已認證的 consumer 為判斷對象，可用 `allow`／`deny` 群組清單限制特定服務或路由的存取[^kong-acl]。自 Kong Gateway v3.16 起，ACL 外掛加入以 CEL 表達式撰寫的 `allow_when`／`deny_when`，可存取 consumer 與請求屬性（例如 `http.method`）做動態規則[^kong-acl]。

需要留意：Kong 的 OPA 外掛、Admin API 的 RBAC、Consumer Groups 與許多進階認證功能列為企業版[^kong-features]。若要在 OSS 中對「特定 consumer 在特定路由上限制特定 method」，最直接的方式是為每個 method + path 組合建立獨立路由並各自掛 ACL，或使用 v3.16+ 的 CEL 規則。

### Gravitee API Management 社群版

Gravitee APIM 的社群版採 Apache-2.0 授權[^gravitee-repo]。其 Gateway 是標準的 HTTP 智慧代理，可套用政策於請求和回應。開源版提供的 **Resource Filtering** 政策可依 Ant 風格的 path 樣式與 HTTP method 陣列做白名單／黑名單過濾[^gravitee-resource-filtering]，足以實現「停用特定方法或路徑」的要求。

搭配 OSS 的 JWT／OAuth2 plan 與 scope 檢查後，也能把 path／method 規則與 token 綁定。需注意其 RBAC 政策（依角色檢查存取）標示為企業版[^gravitee-rbac]。

### Apache ShenYu

Apache ShenYu 是 Apache 基金會的 Java／Reactor 架構 API 閘道，Apache-2.0 授權[^shenyu-repo]。它採「Selector → Rule」兩層流量過濾：selector 與 rule 的條件可包含 `uri` 與 `req_method`，運算子包含 `=`、`regex`、`contains`、`startsWith`、`endsWith` 與 `pathPattern` 等，因此可組合成「對 `/http/order/**` 且 `req_method = POST` 才匹配」的規則[^shenyu-selector]。

授權外掛方面，除 JWT、OAuth2、BasicAuth、KeyAuth 等外，其 Sign 外掛（AK/SK 簽章）提供 PathAuth 設定，可限制每組 AppKey／AppSecret 能存取的路徑[^shenyu-sign]。ShenYu 的強項是 Java 生態與 Admin 主控台；若團隊非 Java 技術棧，部署與外掛開發的成本較高。

### Easegress

Easegress 是 MegaEase 開源的流量編排系統，Apache-2.0 授權[^easegress-repo]，本質上是完整的 HTTP 反向代理與 API 閘道。HTTPServer 的路由規則可指定 `path`／`pathPrefix` 與 `methods`；Proxy 濾器亦支援以 `RequestMatcherSpec` 比對 method 與 URL（精確、前綴或正規表示式）[^easegress-filters]。

授權上，它內建驗證濾器（header、JWT、HMAC、OAuth2、Basic Auth）與 OPAFilter（內嵌 OPA 引擎，Rego 可讀取 `input.request.method`、`input.request.path` 等）[^easegress-filters]，也可透過 WasmHost 執行自訂政策。適合希望「多種授權判斷集中在同一套 pipeline 設定」的團隊。

### KrakenD 社群版

KrakenD 社群版（krakend-ce）採 Apache-2.0 授權[^krakend-repo]。它的路由設定是宣告式的：每個 endpoint 物件各自帶有 `method` 與 path（可含 `{placeholder}`），因此同一路徑的不同 method 可以各自獨立設定驗證與後端[^krakend-authz]。JWT 驗證可檢查 issuer、audience、roles 與 scopes，權限不足時回傳 403[^krakend-authz]。

但要注意：KrakenD 的 RBAC／ABAC 安全政策引擎、wildcard 路由與部分認證方法屬於企業版[^krakend-features]。若需求只是「每個 method + path 一組獨立授權設定」，社群版即可；若需要集中式 CEL 政策引擎，則不足。

### Pomerium

Pomerium 是來源碼公開的 Identity-Aware Proxy，以 Apache-2.0 釋出原始碼，但 2026-11 之後發布的官方二進位受限於 Pomerium Community Edition License（依營收與人數門檻判定是否需商業授權）[^pomerium-repo]。這點對「打包即用」的自託管部署有實質影響，建議自行確認授權適用性。

技術上，Pomerium 的路線政策使用 Pomerium Policy Language（PPL），原生支援 `http_method` 與 `http_path` 條件（可搭配 `is`、`starts_with`、`regex` 等運算子），並可與 `claim/...`、`email`、`domain`、`source_ip` 等使用者和裝置條件以 `and`／`or`／`not` 組合[^pomerium-ppl]。例如可拒絕所有非 `GET` 的請求，或只允許對 `/api/v2` 的 `POST`。此方案適合以「人」為主的內部應用存取控制；純機器對機器的 API 閘道情境則需評估其適用性。

### Caddy + caddy-security

caddy-security 是 Caddy v2 的身分驗證與授權外掛，Apache-2.0 授權[^caddy-security-repo]。授權設定以 ACL 規則表達，可使用 `match role`、`match method GET`、`match path /api/*`，並支援 exact／partial／prefix／suffix／regex 等 match 策略；也提供 `allow roles ... with GET to /public/` 的簡寫語法[^caddy-security-repo]。

由於 Caddy 本身是效能良好的反向代理，加上此外掛即可得到「可獨立部署、設定簡單、方法＋路徑＋角色」的授權能力。缺點是它不像 APISIX／Kong 具備完整的 API Gateway 儀表板與管理 API，適合較精簡的邊緣代理需求。

### Envoy Gateway

Envoy Gateway 採 Apache-2.0 授權[^envoy-gateway-repo]。它基於 Kubernetes Gateway API：HTTPRoute 原生可匹配 path（Exact／PathPrefix／RegularExpression）與 method；SecurityPolicy 的 `authorization` 規則則以 `operation.methods` 與 `operation.path` 指定允許存取的 method 與路徑，並可結合 JWT claim／scope、header、client CIDR 等 principal 條件[^envoy-gw-authz]。此外也能透過 extAuth 接上外部授權服務（含 OPA）。

主要限制是它實質上以 Kubernetes 為第一級部署模型；官方文件與任務示範皆以 Kubernetes 為主，獨立（非 Kubernetes）模式僅為專案目標，缺乏成熟文件[^envoy-gw-authz][^envoy-gateway-repo]。若環境已有 Kubernetes，這是很乾淨的選項；若只要獨立 Docker 部署，建議選前述方案。

### Higress

Higress 是阿里巴巴開源、基於 Istio／Envoy 的雲原生 API 閘道，Apache-2.0 授權[^higress-repo]。它提供 key-auth、jwt-auth、basic-auth、hmac-auth、oauth、oidc 等外掛，並有 OPA Wasm 外掛可用 Rego 依 `input.request.method` 等方法與路徑屬性判斷；`ext-auth` 外掛亦可設定 `match_rule_method` 與 `match_rule_path` 做請求匹配[^higress-repo]。除了 Kubernetes 部署外，也有 all-in-one 容器與 Docker Compose 的 standalone 版本。

### HAProxy

HAProxy 是成熟的 Layer 7 反向代理，採 GPL-2.0（附 OpenSSL 例外）[^haproxy-license]。它不是一般意義的「有 API 管理平面的 API Gateway」，但 ACL 機制足以直接表達細粒度授權：預定義 ACL 如 `METH_GET`、`METH_DELETE` 可判斷 method，`path`、`path_beg`、`path_reg` 等可判斷路徑，並可用 `http-request deny if { path_beg /api } { method DELETE }` 直接拒絕[^haproxy-config]。這是在低維運成本下實作「禁用某些方法／路徑」最直接的方式之一；但若要結合使用者角色或動態政策，仍需外部認證服務或自訂規則。

### BunkerWeb

BunkerWeb 是以 NGINX 為底的 Web 應用防火牆與反向代理，採 AGPL-3.0 授權[^bunkerweb-repo]。它提供服務層級的 `ALLOWED_METHODS` 設定可限制允許的 HTTP 方法，也支援依 URL 路徑啟用 Basic Auth、URI 黑名單、以及透過 `REVERSE_PROXY_AUTH_REQUEST` 將認證與授權委派給外部服務[^bunkerweb-features]。限制在於「方法限制」是服務層級而非單一路徑層級；若需要「同一服務中只停用某路徑的 `DELETE`」，需依賴自訂 NGINX 設定或外部認證服務。適合以 WAF 與安全基線為主的需求。

## 比較與選型建議

### 依情境的建議

| 使用情境 | 優先建議 | 理由 |
|---|---|---|
| 需要獨立部署、完整 API 閘道功能，且希望授權外掛生態豐富 | **Apache APISIX** | 路由層 `methods`／`uri` 匹配完整，且 OPA、Casbin、Keycloak、consumer 方法限制皆為開源外掛 |
| 只需要一個輕量的身分感知代理，以 YAML 規則管 method＋path＋JWT | **Ory Oathkeeper** | Access Rules 直接以 `methods` 與 `url` 正規表示式描述，管線式認證／授權清楚，無資料庫相依 |
| 以 API key／JWT 為中心，要將「金鑰可存取的路徑與方法」集中管理 | **Tyk Gateway OSS** | `allowed_urls` 直接綁定金鑰與政策，且政策可重複使用 |
| 已使用 Kong 生態，需要社群支援與大量外掛 | **Kong Gateway OSS** | 以 method＋path 拆路由搭配 ACL 外掛；v3.16+ 可用 CEL 規則 |
| 需要視覺化政策管理與 API 產品化（JWT／OAuth2 plan） | **Gravitee APIM 社群版** | Resource Filtering 政策原生支援 path 與 method 白名單／黑名單 |
| 希望以單一設定檔描述「方法＋路徑＋角色」且部署極簡 | **Caddy + caddy-security** | Caddyfile 內的 ACL 規則即可表達 method／path／role |
| 已經有 Kubernetes 與 Gateway API | **Envoy Gateway** | HTTPRoute 與 SecurityPolicy 原生支援 method／path 授權條件，並可接 extAuth／OPA |
| 只需要在既有代理上快速禁用特定 method／path | **HAProxy** | ACL 條件一行完成，不需額外控制平面 |

### 關鍵取捨

1. **「路由拆分」與「單一規則」的差異**：Kong、Tyk、KrakenD 等方案傾向用「每個 method＋path 一個路由或 endpoint」表達，設定直觀但路由數量會膨脹；APISIX、Oathkeeper、Caddy-security 則可在單一規則內同時指定 method 與 path，維護上較集中。
2. **授權是否結合呼叫者身分**：若只需靜態阻擋（例如全面禁用 `TRACE` 或 `DELETE /api/**`），所有候選方案都勝任；但若需要「consumer A 可以 `GET`、consumer B 只能 `POST`」，就需要 consumer-restriction（APISIX）、allowed_urls（Tyk）、ACL＋路由拆分（Kong）、JWT claim（Oathkeeper／Pomerium／caddy-security／Envoy Gateway）等機制。
3. **開源版 vs 企業版邊界**：Kong 的 OPA／RBAC／Consumer Groups、Tyk 的 OPA、KrakenD 的安全政策引擎、Gravitee 的 RBAC 政策皆屬企業版；採購前務必核對所需功能是否落在 OSS 版本。Pomerium 則需額外注意官方二進位的授權條款變更。
4. **外部政策引擎的成本**：OPA、Casbin、Keycloak 等能提供最彈性的規則，但要多維護一個服務；若需求只是 method／path 層級的靜態或半動態規則，內建機制（路由 `methods`、ACL、Resource Filtering）通常已足夠。

## 結論

若以「FOSS、非 ingress 導向、可獨立部署、能依 HTTP method 與 path 做細粒度授權」為核心條件，**Apache APISIX** 是功能最完整且授權外掛最豐富的選擇；若偏好輕量與設定檔驅動，**Ory Oathkeeper** 與 **Caddy + caddy-security** 能以很少的元件達成方法＋路徑＋身分的授權；**Tyk Gateway OSS** 與 **Gravitee APIM 社群版** 則適合需要金鑰／政策管理與 API 產品化的場景。至於 **Kong Gateway OSS**，其路由與 ACL 足以涵蓋大部分 method／path 需求，但 OPA 與進階授權屬企業版，需自行以路由拆分或 CEL 規則補足。最後，無論選哪一套，建議在導入前針對實際版本核對授權條款與功能分級，因為本報告所引用的功能邊界與星數均來自擷取當下的公開文件，可能隨版本更新而改變。

## 參考文獻

[^apisix-repo]: Apache Software Foundation. (n.d.). *apache/apisix* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/apache/apisix
[^apisix-route]: Apache Software Foundation. (n.d.). *Route*. Apache APISIX Documentation. Retrieved 2027-01-01, from https://apisix.apache.org/docs/apisix/terminology/route/
[^apisix-consumer-restriction]: Apache Software Foundation. (n.d.). *consumer-restriction*. Apache APISIX Documentation. Retrieved 2027-01-01, from https://apisix.apache.org/docs/apisix/plugins/consumer-restriction/
[^apisix-opa]: Apache Software Foundation. (n.d.). *opa*. Apache APISIX Documentation. Retrieved 2027-01-01, from https://apisix.apache.org/docs/apisix/plugins/opa/
[^apisix-keycloak]: Apache Software Foundation. (n.d.). *authz-keycloak*. Apache APISIX Documentation. Retrieved 2027-01-01, from https://apisix.apache.org/docs/apisix/plugins/authz-keycloak/
[^apisix-casbin]: Apache Software Foundation. (n.d.). *authz-casbin*. Apache APISIX Documentation. Retrieved 2027-01-01, from https://apisix.apache.org/docs/apisix/plugins/authz-casbin/
[^oathkeeper-docs]: Ory Corp. (n.d.). *Ory Oathkeeper*. Retrieved 2027-01-01, from https://www.ory.sh/docs/oathkeeper
[^oathkeeper-rules]: Ory Corp. (n.d.). *Access rules*. Ory Oathkeeper Documentation. Retrieved 2027-01-01, from https://www.ory.sh/docs/oathkeeper/api-access-rules
[^oathkeeper-repo]: Ory Corp. (n.d.). *ory/oathkeeper* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/ory/oathkeeper
[^tyk-oss]: Tyk Technologies. (n.d.). *Tyk OSS Gateway*. Tyk Documentation. Retrieved 2027-01-01, from https://tyk.io/docs/tyk-oss-gateway/
[^tyk-access-rights]: Tyk Technologies. (n.d.). *Access rights*. Tyk Documentation. Retrieved 2027-01-01, from https://tyk.io/docs/api-management/access-control/sessions-and-keys/access-rights
[^tyk-repo]: Tyk Technologies. (n.d.). *TykTechnologies/tyk* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/TykTechnologies/tyk
[^kong-acl]: Kong Inc. (n.d.). *ACL*. Kong Plugin Hub. Retrieved 2027-01-01, from https://docs.konghq.com/hub/kong-inc/acl/
[^kong-routes]: Kong Inc. (n.d.). *Routes*. Kong Gateway Documentation. Retrieved 2027-01-01, from https://docs.konghq.com/gateway/latest/key-concepts/routes/
[^kong-repo]: Kong Inc. (n.d.). *Kong/kong* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/Kong/kong
[^kong-features]: Kong Inc. (n.d.). *Kong Gateway: Product features*. Retrieved 2027-01-01, from https://konghq.com/products/kong-gateway
[^gravitee-repo]: Gravitee. (n.d.). *gravitee-io/gravitee-api-management* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/gravitee-io/gravitee-api-management
[^gravitee-resource-filtering]: Gravitee. (n.d.). *Resource filtering*. Gravitee API Management Documentation. Retrieved 2027-01-01, from https://documentation.gravitee.io/apim/create-and-configure-apis/apply-policies/policy-reference/resource-filtering
[^gravitee-rbac]: Gravitee. (n.d.). *Role-based access control (RBAC)*. Gravitee API Management Documentation. Retrieved 2027-01-01, from https://documentation.gravitee.io/apim/create-and-configure-apis/apply-policies/policy-reference/role-based-access-control-rbac
[^shenyu-repo]: Apache Software Foundation. (n.d.). *apache/shenyu* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/apache/shenyu
[^shenyu-selector]: Apache Software Foundation. (n.d.). *Selector and rule*. Apache ShenYu Documentation. Retrieved 2027-01-01, from https://shenyu.apache.org/docs/user-guide/admin-usage/selector-and-rule/
[^shenyu-sign]: Apache Software Foundation. (n.d.). *Sign plugin*. Apache ShenYu Documentation. Retrieved 2027-01-01, from https://shenyu.apache.org/docs/plugin-center/security/sign-plugin/
[^easegress-repo]: MegaEase. (n.d.). *megaease/easegress* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/megaease/easegress
[^easegress-filters]: MegaEase. (n.d.). *Filters*. Easegress Documentation. Retrieved 2027-01-01, from https://github.com/easegress-io/easegress/blob/main/docs/07.Reference/7.02.Filters.md
[^krakend-repo]: KrakenD. (n.d.). *krakend/krakend-ce* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/krakend/krakend-ce
[^krakend-authz]: KrakenD. (n.d.). *Authorization and authentication*. KrakenD Documentation. Retrieved 2027-01-01, from https://www.krakend.io/docs/authorization/
[^krakend-features]: KrakenD. (n.d.). *Features comparison*. Retrieved 2027-01-01, from https://www.krakend.io/features/
[^pomerium-repo]: Pomerium. (n.d.). *pomerium/pomerium* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/pomerium/pomerium
[^pomerium-ppl]: Pomerium. (n.d.). *Pomerium Policy Language (PPL)*. Retrieved 2027-01-01, from https://www.pomerium.com/docs/internals/ppl
[^caddy-security-repo]: greenpau. (n.d.). *greenpau/caddy-security* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/greenpau/caddy-security
[^envoy-gateway-repo]: Envoy Project. (n.d.). *envoyproxy/gateway* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/envoyproxy/gateway
[^envoy-gw-authz]: Envoy Project. (n.d.). *HTTP header and method authorization*. Envoy Gateway Documentation. Retrieved 2027-01-01, from https://gateway.envoyproxy.io/latest/tasks/security/http-header-method-auth/
[^higress-repo]: Higress Group. (n.d.). *higress-group/higress* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/higress-group/higress
[^haproxy-license]: HAProxy Technologies. (n.d.). *LICENSE*. Retrieved 2027-01-01, from https://github.com/haproxy/haproxy/blob/master/LICENSE
[^haproxy-config]: HAProxy Technologies. (n.d.). *HAProxy 3.0 configuration manual*. Retrieved 2027-01-01, from https://docs.haproxy.org/3.0/configuration.html
[^bunkerweb-repo]: Bunkerity. (n.d.). *bunkerity/bunkerweb* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/bunkerity/bunkerweb
[^bunkerweb-features]: Bunkerity. (n.d.). *Features*. BunkerWeb Documentation. Retrieved 2027-01-01, from https://docs.bunkerweb.io/1.6.20/features/
