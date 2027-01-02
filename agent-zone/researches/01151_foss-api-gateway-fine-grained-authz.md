# FOSS API Gateway 低粒度（Fine-Grained）AuthZ 方案綜整

## 摘要

本報告調查可在 **API Gateway 層** 實現「低粒度（fine-grained）授權」的免費開源（FOSS）方案。「低粒度」在此指決策可細到 **單一 HTTP 方法 × 路徑／資源 × 主體（consumer／JWT claim／角色）× 屬性**，而非僅止於「有沒有登入」。核心發現：多數 FOSS 網關本身不內建完整政策引擎，而是透過 **外部授權（external authorization）** 把決策委派給 政策決策點（PDP）；因此技術上要選的是「網關 × PDP」的組合，而非單一軟體。

## 1. 名詞界定

- **API Gateway**：位於客戶端與後端服務之間，負責路由、認證、授權、限流等的反向代理[^gw-def]。
- **AuthN（認證）**：確認「你是誰」，通常產出 consumer 或 JWT claims。
- **AuthZ（授權）**：決定「你可不可以做這件事」。
- **PDP（Policy Decision Point）**：計算授權決策的服務（如 OPA、Casbin、Cerbos、SpiceDB／OpenFGA）。
- **PEP（Policy Enforcement Point）**：擋在請求路徑上執行決策者（即網關本身）。
- **Fine-grained AuthZ**：決策輸入包含方法、路徑／資源、請求屬性、身份 claims、角色層級，甚至資源關係圖。

## 2. 架構模式

API Gateway 實作細粒度授權，主流有三種模式：

```mermaid
flowchart LR
  C[Client] --> G[API Gateway / PEP]
  G -->|1. 認證| A[AuthN Plugin<br/>JWT / OIDC / key-auth]
  G -->|2. 授權決策| P[PDP<br/>OPA / Casbin / Cerbos / SpiceDB]
  P -->|allow / deny| G
  G -->|3. 轉發| U[Upstream Service]
  P -.->|必要時查詢| DB[(Policy / Relationship Store)]
```

1. **內嵌政策引擎**：PDP 以插件形式跑在網關內（如 APISIX 的 `authz-casbin` 使用 Lua Casbin）[^apisix-casbin]。
2. **外部 HTTP／gRPC 授權服務**：網關把請求轉給外部服務，以回應決定放行與否。Envoy 的 `ext_authz` 是標準範式[^envoy-ext]；Traefik 的 `ForwardAuth`、APISIX 的 `forward-auth` 屬同類[^apisix-fa][^traefik-fa]。
3. **外部政策引擎（專用協定）**：以 OPA 為例，透過官方 `opa-envoy-plugin` 實作 Envoy `ext_authz` gRPC 介面[^opa-envoy]；APISIX 則有原生 `opa` 插件以 HTTP JSON 呼叫 OPA[^apisix-opa]。

## 3. 候選 FOSS 網關評比

| 網關 | 授權機制 | 原生 OPA | 原生 Casbin | 外部授權 | 授權細粒度 | GitHub Stars |
|---|---|---|---|---|---|---|
| **Envoy**（+ Envoy Gateway） | `ext_authz`（gRPC／HTTP） | ✅ 透過 `opa-envoy-plugin` | 間接 | ✅ 最完整 | 依 PDP 而定，可到屬性／關係級 | 29,488[^stars-envoy] |
| **Apache APISIX** | `opa`、`authz-casbin`、`forward-auth` | ✅ 原生插件 | ✅ 原生插件 | ✅ | 方法×路徑×consumer×JWT claim | 17,500[^stars-apisix] |
| **Higress** | Wasm 插件 `ext-auth`、`opa` | ✅ | ❌ | ✅ | 方法×路徑×header×domain | 10,062[^stars-higress] |
| **Traefik** | `ForwardAuth` middleware | 間接（接 OPA HTTP） | 間接 | ✅ | 依外部服務而定 | 66,312[^stars-traefik] |
| **Kong Gateway OSS** | ACL（含 CEL `allow_when`／`deny_when`） | ❌（僅 Enterprise） | 需第三方 `kong-authz` | 需自訂插件 | 群組式＋CEL 屬性規則 | 44,600[^stars-kong] |
| **KrakenD** | JWT validator；CEL Security Policies 僅 Enterprise | ❌ | ❌ | ❌ 無通用 external authz | 較弱 | 6,805[^stars-krakend] |
| **Tyk OSS** | JWT／OIDC／Basic；無原生 OPA | ❌ | ❌ | 需自訂 | 中等 | 10,923[^stars-tyk] |
| **Apache ShenYu** | JWT、KeyAuth、OAuth2、Sign、Casdoor | ❌ | ❌ | 無對等機制 | 較弱 | 8,971[^stars-shenyu] |

### 3.1 Envoy 系列（Envoy / Envoy Gateway）

Envoy 內建 `ext_authz` HTTP filter，可對每個請求呼叫外部 gRPC 或 HTTP 授權服務；服務回應 OK 即放行，否則拒絕，並支援 `failure_mode_allow`、請求 body 轉送、依 route 啟用等[^envoy-ext]。Envoy Gateway 以 `SecurityPolicy` CRD 封裝此能力（`extAuth.http`／`extAuth.grpc`），可掛在 Gateway、HTTPRoute 等資源上[^eg-ext][^eg-sp]。OPA 透過官方 `opa-envoy-plugin` 以 gRPC 實作 ext_authz，是最成熟的政策引擎整合路徑[^opa-envoy]。此組合適合 Kubernetes 原生、需要 per-route 細粒度政策的場景。

### 3.2 Apache APISIX

APISIX 是「開箱即用程度」最高的 FOSS 選項：

- `opa` 插件把 method、path、headers、query、`route`／`service`／`consumer`（可選）以 JSON POST 到 OPA 的 `/v1/data/<policy>`，並解析回傳的 `result.allow`、`reason`、`headers`、`status_code`[^apisix-opa]。
- `authz-casbin` 以內嵌 Lua Casbin 執行模型與政策，主體取自指定 header，物件為 URI、動作為 HTTP method[^apisix-casbin]。
- `forward-auth` 把請求（可含 `X-Forwarded-*`、自訂 header、POST body）轉給外部授權服務，以 2xx／非 2xx 決定放行[^apisix-fa]。
- 官方插件庫無 SpiceDB／OpenFGA 插件；社群有 `embesozzi/apisix-authz-openfga`（⭐18）等第三方 Lua 插件可接 OpenFGA Check API[^apisix-plugins][^apisix-openfga]。

### 3.3 Higress

Higress 建基於 Istio + Envoy，插件以 Wasm 實作。`ext-auth` 支援 `envoy` 與 `forward_auth` 兩種外部授權端點模式，可依 domain／method／path／header 比對黑白名單；另有 `opa` 插件直接整合 OPA[^higress-ext][^higress-opa]。適合已採用 Envoy／Istio 生態的團隊。

### 3.4 Traefik

Traefik 的 `ForwardAuth` middleware 將請求轉給外部 HTTP 服務，以 2xx 為放行、其餘回應直接回傳客戶端，並可複製回應 header 回上游[^traefik-fa]。Traefik 本身不含政策語言，須自備（或串接）PDP。

### 3.5 Kong Gateway OSS

Kong OSS 的 `acl` 插件免費，支援以 Consumer Group 做 allow／deny，並自 v3.16 起支援以 CEL 撰寫 `allow_when`／`deny_when` 屬性規則[^kong-acl]。但原生 `opa` 插件與 `openid-connect` 插件屬 Enterprise 功能[^kong-opa][^kong-oidc]；Casbin 需自行安裝社群插件 `kong-authz`。若堅持全 OSS 且要 OPA，Kong 不是首選。

### 3.6 KrakenD 與 Apache ShenYu

KrakenD 的通用 external authz 能力薄弱，細粒度政策（CEL Security Policies）屬 Enterprise[^krakend]。Apache ShenYu 提供 JWT、KeyAuth、OAuth2、Sign、Casdoor 等認證／簽章插件，但無 OPA／Casbin[^shenyu]。兩者皆不建議作為「以細粒度授權為核心」的選型。

## 4. 政策決策點（PDP）選項

| PDP | 模型 | 網關整合 | Stars |
|---|---|---|---|
| **OPA** | Rego，ABAC／RBAC／任意政策 | `opa-envoy-plugin`（Envoy）、APISIX 原生插件、Higress 插件 | 12,675[^stars-opa] |
| **Casbin** | ACL／RBAC／ABAC，PERM 模型 | APISIX `authz-casbin`、Kong 社群插件 | 20,570[^stars-casbin] |
| **Cerbos** | 政策即程式碼，RBAC／ABAC | **Cerbos Synapse** 原生實作 Envoy `ext_authz`，並提供 route extensions 接任何 HTTP 網關[^cerbos-synapse] | 4,702[^stars-cerbos] |
| **Authorino** | 5 階段 auth pipeline，支援 CEL、OPA、K8s SAR、SpiceDB | Kubernetes 原生，實作 Envoy ext_authz gRPC，搭配 Kuadrant `AuthPolicy`[^authorino][^kuadrant] | 276[^stars-authorino] |
| **SpiceDB** | Zanzibar 風格 ReBAC（關聯圖） | 無原生 ext_authz，需 HTTP／gRPC 轉接[^spicedb-api] | 7,312[^stars-spicedb] |
| **OpenFGA** | Zanzibar 風格 ReBAC | 無原生 ext_authz，需自建轉接層[^openfga-api] | 6,356[^stars-openfga] |

Cerbos PDP 為無狀態服務，提供 HTTP（3592）與 gRPC（3593）介面，可部署為 centralized service、sidecar（可走 UNIX socket）或 DaemonSet[^cerbos-deploy]；其 Synapse 元件提供 Envoy ext_authz 與通用 route extension，是目前「網關層 ReBAC／ABAC」整合度最高的 FOSS 選項[^cerbos-synapse]。

## 5. 建議組合

```mermaid
flowchart TD
  Q{是否需要<br/>資源關聯圖 ReBAC？}
  Q -->|是| R[PDP: SpiceDB 或 OpenFGA<br/>+ 自建 HTTP adapter 或 Cerbos Synapse]
  Q -->|否| S{是否已用<br/>Kubernetes / Envoy？}
  S -->|是| T[Envoy Gateway + SecurityPolicy extAuth<br/>+ OPA（opa-envoy-plugin）或 Authorino]
  S -->|否| U[Apache APISIX<br/>+ opa 插件 或 authz-casbin]
  R --> V[網關：APISIX forward-auth<br/>或 Envoy ext_authz]
  T --> V
  U --> V
```

- **最快落地、單機／VM 友善**：Apache APISIX + 原生 `opa` 或 `authz-casbin` 插件[^apisix-opa][^apisix-casbin]。
- **Kubernetes 原生、要 per-route 政策**：Envoy Gateway `SecurityPolicy` `extAuth` + OPA[^eg-ext]；若需多種後端（OPA／SpiceDB／K8s RBAC）可考慮 Authorino + Kuadrant[^authorino][^kuadrant]。
- **需要 ReBAC（文件、專案、租戶關聯）**：以 SpiceDB 或 OpenFGA 為 PDP，透過 APISIX `forward-auth`、Envoy `ext_authz` 或 Cerbos Synapse 轉接[^spicedb-api][^openfga-api][^cerbos-synapse]。

## 6. 注意事項與限制

1. **網關可見的上下文有限**：外部授權請求通常只帶得到 method、path、headers、query（與可選 body），缺少「這個 API 路徑對應到哪個 resource id」的語意；要實現真正的 resource-level 授權，需在 PDP 或 adapter 層做路徑→資源的映射[^apisix-opa][^envoy-ext]。
2. **ReBAC 系統需自建轉接**：SpiceDB／OpenFGA 雖提供 Check API，但沒有原生 ext_authz 介面，需額外服務轉譯[^openfga-api][^spicedb-api]。
3. **OSS 與 Enterprise 邊界**：Kong 的 OPA／OIDC、KrakenD 的 CEL Policy 均在付費版[^kong-opa][^krakend]，選型時須確認。
4. **政策引擎的「粒度」由資料決定**：OPA／Casbin 的細粒度來自 policy 與請求上下文的組合；若輸入只有角色與路徑，仍只做到 route-level RBAC。
5. **授權決策延遲**：每次請求多一次 PDP 呼叫；可透過 sidecar／本地快取（如 Cerbos sidecar、Authorino 快取）緩解[^cerbos-deploy][^authorino]。

## 7. 結論

- **綜合首選（FOSS、細粒度、低門檻）**：Apache APISIX，原生 `opa`、`authz-casbin`、`forward-auth` 三路並存[^apisix-opa][^apisix-casbin][^apisix-fa]。
- **雲原生首選**：Envoy Gateway + `ext_authz` + OPA（`opa-envoy-plugin`）或 Authorino／Kuadrant[^eg-ext][^opa-envoy][^authorino]。
- **需 ReBAC 時**：Cerbos Synapse 串接 Cerbos PDP 是最完整的 FOSS 路徑；SpiceDB／OpenFGA 可行但需自建 adapter[^cerbos-synapse][^spicedb-api][^openfga-api]。
- 不建議把 Kong OSS、KrakenD CE、Apache ShenYu 當作以細粒度授權為主要需求的選型[^kong-opa][^krakend][^shenyu]。

## 參考文獻

[^gw-def]: Kong Inc. (n.d.). *What is an API gateway?* Retrieved 2027-01-01, from https://developer.konghq.com/gateway/
[^apisix-opa]: Apache Software Foundation. (n.d.). *Apache APISIX OPA plugin*. Retrieved 2027-01-01, from https://apisix.apache.org/docs/apisix/plugins/opa/
[^apisix-casbin]: Apache Software Foundation. (n.d.). *Apache APISIX authz-casbin plugin*. Retrieved 2027-01-01, from https://apisix.apache.org/docs/apisix/plugins/authz-casbin/
[^apisix-fa]: Apache Software Foundation. (n.d.). *Apache APISIX forward-auth plugin*. Retrieved 2027-01-01, from https://apisix.apache.org/docs/apisix/plugins/forward-auth/
[^apisix-plugins]: Apache Software Foundation. (n.d.). *Apache APISIX plugins*. Retrieved 2027-01-01, from https://apisix.apache.org/plugins/
[^apisix-openfga]: Embesozzi, S. (n.d.). *apisix-authz-openfga* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/embesozzi/apisix-authz-openfga
[^envoy-ext]: Envoy Project. (n.d.). *External authorization*. Retrieved 2027-01-01, from https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/ext_authz_filter
[^eg-ext]: Envoy Gateway Authors. (n.d.). *External authorization*. Retrieved 2027-01-01, from https://gateway.envoyproxy.io/docs/tasks/security/ext-auth/
[^eg-sp]: Envoy Gateway Authors. (n.d.). *Extension types: SecurityPolicy*. Retrieved 2027-01-01, from https://gateway.envoyproxy.io/docs/api/extension_types/
[^opa-envoy]: Open Policy Agent Authors. (n.d.). *OPA-Envoy Plugin*. Retrieved 2027-01-01, from https://www.openpolicyagent.org/docs/envoy
[^kong-acl]: Kong Inc. (n.d.). *ACL plugin*. Retrieved 2027-01-01, from https://developer.konghq.com/plugins/acl/
[^kong-opa]: Kong Inc. (n.d.). *OPA plugin*. Retrieved 2027-01-01, from https://developer.konghq.com/plugins/opa/
[^kong-oidc]: Kong Inc. (n.d.). *OpenID Connect plugin*. Retrieved 2027-01-01, from https://developer.konghq.com/plugins/openid-connect/
[^krakend]: KrakenD Authors. (n.d.). *Authorization in KrakenD*. Retrieved 2027-01-01, from https://www.krakend.io/docs/authorization/
[^traefik-fa]: Traefik Labs. (n.d.). *ForwardAuth*. Retrieved 2027-01-01, from https://doc.traefik.io/traefik/middlewares/http/forwardauth/
[^higress-ext]: Higress Authors. (n.d.). *ext-auth plugin*. Retrieved 2027-01-01, from https://github.com/higress-group/higress/blob/main/plugins/wasm-go/extensions/ext-auth/README.md
[^higress-opa]: Higress Authors. (n.d.). *OPA plugin*. Retrieved 2027-01-01, from https://github.com/higress-group/higress/blob/main/plugins/wasm-go/extensions/opa/README.md
[^shenyu]: Apache Software Foundation. (n.d.). *Apache ShenYu security plugins*. Retrieved 2027-01-01, from https://shenyu.apache.org/docs/plugin-center/security/
[^cerbos-synapse]: Cerbos. (n.d.). *Cerbos Synapse Envoy extension*. Retrieved 2027-01-01, from https://docs.cerbos.dev/synapse/latest/extensions/envoy-extension
[^cerbos-deploy]: Cerbos. (n.d.). *Cerbos deployment patterns*. Retrieved 2027-01-01, from https://docs.cerbos.dev/cerbos/latest/deployment/
[^authorino]: Kuadrant Authors. (n.d.). *Authorino*. Retrieved 2027-01-01, from https://github.com/Kuadrant/authorino
[^kuadrant]: Kuadrant Authors. (n.d.). *Kuadrant Auth overview*. Retrieved 2027-01-01, from https://docs.kuadrant.io/1.5.x/kuadrant-operator/doc/overviews/auth/
[^spicedb-api]: Authzed. (n.d.). *SpiceDB HTTP API*. Retrieved 2027-01-01, from https://authzed.com/docs/spicedb/api/http-api
[^openfga-api]: OpenFGA Authors. (n.d.). *OpenFGA API*. Retrieved 2027-01-01, from https://openfga.dev/docs/api/service
[^stars-envoy]: Envoy Project. (n.d.). *envoyproxy/envoy* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/envoyproxy/envoy
[^stars-apisix]: Apache Software Foundation. (n.d.). *apache/apisix* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/apache/apisix
[^stars-higress]: Higress Authors. (n.d.). *higress-group/higress* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/higress-group/higress
[^stars-traefik]: Traefik Labs. (n.d.). *traefik/traefik* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/traefik/traefik
[^stars-kong]: Kong Inc. (n.d.). *Kong/kong* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/Kong/kong
[^stars-krakend]: KrakenD Authors. (n.d.). *luraproject/lura* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/luraproject/lura
[^stars-tyk]: Tyk Technologies. (n.d.). *TykTechnologies/tyk* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/TykTechnologies/tyk
[^stars-shenyu]: Apache Software Foundation. (n.d.). *apache/shenyu* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/apache/shenyu
[^stars-opa]: Open Policy Agent Authors. (n.d.). *open-policy-agent/opa* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/open-policy-agent/opa
[^stars-casbin]: Apache Software Foundation. (n.d.). *apache/casbin* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/apache/casbin
[^stars-cerbos]: Cerbos. (n.d.). *cerbos/cerbos* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/cerbos/cerbos
[^stars-authorino]: Kuadrant Authors. (n.d.). *Kuadrant/authorino* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/Kuadrant/authorino
[^stars-spicedb]: Authzed. (n.d.). *authzed/spicedb* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/authzed/spicedb
[^stars-openfga]: OpenFGA Authors. (n.d.). *openfga/openfga* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/openfga/openfga
