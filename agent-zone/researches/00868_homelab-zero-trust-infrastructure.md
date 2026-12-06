# Homelab 落實零信任原則所需的基礎設施

## 摘要

零信任（Zero Trust, ZT）是一種資安思維，主張不再以「網路位置」作為信任依據，而是對每一次存取請求都進行驗證與授權[^nistdef]。美國國家標準暨技術研究院（NIST）在 SP 800-207 中將其定義為一套「將防禦重心從靜態、以網路為基礎的邊界，轉移到使用者、資產與資源」的安全範式[^nistdef]。要在自架（self-hosted）的 homelab 環境中落實零信任，並非採購單一產品即可達成，而是需要一整套互相搭配的**基礎設施元件**，涵蓋網路、憑證、機密、身分、裝置、工作負載、政策、特權存取與可觀測性等層面。

本報告先說明零信任的核心原則與 NIST 定義的邏輯組件，再依「仰賴順序」逐一拆解 homelab 需要準備的基礎設施，列出對應的開源（FOSS）工具、授權條款與 GitHub 星數，最後給出分階段導入的建議路徑。所有事實均附註腳與改良式 APA 引用。

本報告是一份獨立文件，讀者無須具備任何先前背景即可理解。

---

## 1. 什麼是零信任：核心原則

零信任的核心口號是「**絕不信任，永遠驗證**」（Never Trust, Always Verify）。NIST 指出：無論請求來自內部網路或網際網路，零信任架構都會先回應「我對你零信任，必須先驗證你，才能授權存取」[^nistblog]。

學界與業界普遍歸納出三至四項基本原則：

- **絕不信任，永遠驗證**：每一個存取請求，無論來源位置，都先視為潛在敵意，直到被證明為止[^nistblog]。
- **假設已遭入侵（Assume Breach）**：以「攻擊者可能已存在於環境內部」為前提進行設計與維運，限制潛在衝擊範圍並支援快速偵測、回應與復原[^mszt]。
- **最小權限（Least Privilege）**：只授予完成任務所必需的最小權限，且僅在必要時間內有效，以縮小任何入侵事件的「爆炸半徑」[^mszt]。
- **微分段（Micro-Segmentation）**：將網路切分為多個小型隔離區，各自擁有獨立的存取政策，防止攻擊者橫向移動[^cisa]。
- **以身分為新邊界**：網路邊界不再是主要安全界線，**身分**成為關鍵控制平面；存取決策基於「你是誰、你的裝置健康狀態、請求的情境」，而非「你從哪裡連線」[^cisa]。

### 1.1 NIST SP 800-207 的七項原則

NIST SP 800-207（2020 年 8 月定稿）提出零信任架構的七項技術原則[^nistdef]：

| 編號 | 原則 | 說明 |
|---|---|---|
| 1 | 所有資料來源與運算服務都是資源 | 伺服器、端點、SaaS、IoT、甚至個人裝置，都需有驗證與最小權限控制 |
| 2 | 所有通訊都須受保護，無論網路位置 | 內部 LAN 的請求與來自網際網路的請求，安全要求相同 |
| 3 | 資源存取以「單次會話」為單位授予 | 信任不在會話之間延續，存取 A 資源不自動獲得 B 資源 |
| 4 | 存取由動態政策決定 | 決策依據客戶端身分、應用、請求資產，並可納入行為與環境屬性（裝置狀態、位置、時間、即時風險） |
| 5 | 持續監控所有資產的完整性與安全狀態 | 沒有任何資產天生可被信任，需持續追蹤修補與組態 |
| 6 | 所有驗證與授權皆動態且嚴格執行 | 驗證 → 授權 → 存取 → 再評估，是持續循環的過程 |
| 7 | 盡可能蒐集資產、網路與通訊狀態資訊，用於改善安全態勢 | 遙測資料回饋給政策引擎以持續優化 |

### 1.2 NIST 的三個邏輯組件

NIST SP 800-207 將零信任架構抽象為三個核心邏輯組件[^nistdef]：

```mermaid
flowchart LR
    PE["政策引擎<br/>(Policy Engine, PE)"] -->|接手/拒絕| PA["政策管理者<br/>(Policy Administrator, PA)"]
    PA -->|建立/撤銷連線| PEP["政策強制點<br/>(Policy Enforcement Point, PEP)"]
    Subject["主體<br/>(使用者/裝置)"] --> PEP
    PEP --> Resource["資源<br/>(應用/服務)"]
    PEP -.->|狀態回報| PE
```

- **政策引擎（PE）**：最終的授權決策者，負責判斷是否授予某主體存取某資源。
- **政策管理者（PA）**：負責建立與撤銷主體與資源之間的連線（例如下發憑證或設定）。
- **政策強制點（PEP）**：位於資料路徑上，實際開啟或關閉連線的元件。

理解了這三個組件後，就可以把 homelab 所需的各種工具，對應到它們在架構中扮演的角色。

---

## 2. Homelab 零信任的基礎設施（依仰賴順序排列）

要在 homelab 落實零信任，需要準備以下各類基礎設施。本節**依「仰賴順序」排列**，亦即某項基礎設施在運行之前，必須先存在的其他元件會排在前面：網路是所有服務運行的基質，而憑證信任根源（CA/PKI）與機密管理又是任何服務（包括身分供應商本身）上線的前提，因此它們排在身分供應商之前。以下逐一說明各項的用途、仰賴關係與推薦的開源工具。

```mermaid
flowchart TB
    subgraph 可觀測性["可觀測性 / 偵測"]
        SIEM["SIEM / 日誌<br/>Wazuh, Loki"]
    end
    subgraph 憑證信任["憑證與機密"]
        PKI["私有 PKI<br/>step-ca"]
        Secrets["機密管理<br/>OpenBao / Vault / Infisical"]
    end
    subgraph 決策["政策決策"]
        Policy["政策引擎<br/>OPA"]
        IdP["身分供應商<br/>Authentik / Keycloak"]
    end
    subgraph 強制["存取強制點"]
        ZTNA["ZTNA / 覆蓋網路<br/>NetBird / Pangolin / Tailscale"]
        Proxy["身分感知代理<br/>Authelia / oauth2-proxy"]
        NetSeg["網路分段<br/>VLAN + 防火牆 + 802.1X"]
    end
    subgraph 主體["主體與工作負載"]
        Device["裝置信任<br/>Fleet / osquery"]
        Workload["工作負載身分<br/>SPIFFE / SPIRE"]
        PAM["特權存取<br/>Teleport"]
        MFA["多因子驗證<br/>FIDO2 / WebAuthn"]
    end
    IdP --> ZTNA
    IdP --> Proxy
    Policy --> ZTNA
    Policy --> Proxy
    PKI --> ZTNA
    PKI --> Workload
    ZTNA --> NetSeg
    Device --> Policy
    Workload --> Policy
    SIEM -.->|遙測| Policy
```

### 2.1 網路分段與微分段

零信任要求防止橫向移動。這在網路層面透過 **VLAN 分段**（L2 隔離）加上**防火牆規則**（L3/L4 政策強制）實現。網路是所有其他自架服務運行的基質，因此分段是最底層、最優先需要就位的基礎設施——無論是身分供應商、憑證授權中心或機密管理系統，都必須跑在經過隔離的網段上。OPNsense 官方文件特別提醒：「不要以為建立獨立的 VLAN 就等於達到隔離——VLAN 只分離了 L2 網路，真正的路由通訊政策是由防火牆控制的」[^opnsensevlan]。

典型的 homelab 零信任 VLAN 設計如下：

| VLAN | 用途 | 內容 |
|---|---|---|
| LAN | 可信任使用者裝置 | 主要 PC、筆電 |
| Servers | 自架服務 | Docker 主機、媒體伺服器、遊戲伺服器 |
| IoT | 不受信任的智慧裝置 | 智慧燈泡、攝影機、家電 |
| Guest | 訪客網路 | 僅能連網、彼此隔離 |
| Management | 基礎設施管理 | 交換器管理、Hypervisor |
| Quarantine | 未合規裝置 | 未通過狀態檢查者 |

**微分割的關鍵規則**：在 OPNsense/pfSense 上，針對 IoT VLAN 介面，需在允許網際網路存取的規則**之前**，加入一條阻擋該 VLAN 存取內部網段（如 `PrivateNetworks` alias，含 `192.168.0.0/16`、`10.0.0.0/8`）的規則，再針對個別必要服務（如媒體伺服器）開窄例外[^opnsensefw]。切記防火牆規則是「首次匹配優先」，具體允許規則須置於廣泛阻擋規則之前[^opnsensefw]。

802.1X / NAC 是更進階的選擇：它讓每台裝置在連上網路**之前**就必須先通過 RADIUS 驗證，並可依身分與狀態動態指派 VLAN[^dot1x]。開源方案包括 **FreeRADIUS**（輕量、DIY）與 **PacketFence**（完整 NAC，含網頁 UI、裝置指紋、隔離 VLAN）[^freeradius][^packetfence]。然而 802.1X 在含家庭成員的 homelab 中實務挑戰較大：裝置一旦驗證失敗即斷網、部分 IoT 裝置不支援 802.1X（需 MAB 回退）、RADIUS 成為單點故障[^dot1x]。建議先在備用交換器或單一 VLAN 上實驗，並以**靜態 VLAN 指派**起步，熟練後再導入動態指派[^dot1x]。

### 2.2 私有 PKI 與憑證管理

mTLS（雙向 TLS）是服務對服務零信任的基礎：每一方都必須出示由同一 CA 簽發的憑證，彼此驗證[^stepca]。短時效憑證還可實現「被動撤銷」——憑證到期即失效，無須維護 CRL 或 OCSP[^stepca]。私有 PKI 是整個環境的**密碼學信任根源**：後續所有自架服務（包括身分供應商、反向代理、ZTNA 控制平面本身）的 TLS 憑證，都需要一個信任根源來簽發，因此 CA 必須早於身分供應商等服務存在。

- **step-ca（Smallstep Certificates）**（約 9,135 星，Apache-2.0[^ghstepca]）：單一二進位檔的私有 CA，支援 X.509、SSH 憑證、ACME 伺服器，並可整合 OIDC 以簽發與 SSO 綁定的短時效 SSH 使用者憑證[^stepca]。
- **cfssl**（Cloudflare，BSD-2-Clause）：以 JSON 為基礎的 PKI 工具組。

step-ca 的實務價值在於：它內建 **ACME provisioner**，可讓 Caddy、Traefik、certbot 自動申請與續訂內部憑證；並支援 **OIDC provisioner**，讓 SSH 登入以 Google、Okta 或自架 Keycloak 進行 SSO，搭配 2FA 與硬體金鑰，憑證效期預設僅 16 小時[^stepca]。對 homelab 而言，**step-ca** 是最實用的選擇。

### 2.3 機密管理（Secrets Management）

零信任不允許將密碼、API 金鑰等長期機密以明文散落在設定檔或環境變數中。機密管理系統提供集中存放與輪替機制，是憑證之外另一個必須先就位的信任基礎——身分供應商所需的資料庫密碼、簽章金鑰等，都應存放於此，因此它同樣排在身分供應商之前。

| 工具 | GitHub 星數 | 授權條款 | 是否真正開源 | 特點 |
|---|---|---|---|---|
| **HashiCorp Vault** | 約 36,600 | Business Source License 1.1（1.15 版起）[^vaultbsl] | 否（原始碼可見） | 生態系最廣、動態機密、加密即服務 |
| **OpenBao** | 約 9,481[^ghopenbao] | MPL-2.0[^ghopenbao] | 是 | Vault 的社群分支，由 OpenSSF / Linux 基金會治理，API 相容 |
| **Infisical** | 約 32,050[^ghinfisical] | MIT（核心）+ 專有企業版[^ghinfisical] | 核心是 | 現代化開發者體驗、美觀 UI、內建機密掃描與憑證管理 |

HashiCorp 自 Vault 1.15.0 起將授權由 MPL-2.0 改為 **Business Source License 1.1**（非 OSI 認可的開源授權），禁止將 Vault 作為競爭性的託管服務提供[^vaultbsl]。此舉直接催生了 **OpenBao**——以最後一個 MPL 授權版本為基礎的分支，由社群技術指導委員會治理[^openbao]。

對 homelab 而言：追求授權自由與資源效率者選 **OpenBao**（單一 Go 二進位檔、約 512 MB 記憶體）；追求最佳開發者體驗與現成 UI 者選 **Infisical**（需 PostgreSQL，約 2–4 GB 記憶體）；若重視最大生態系且為個人自用，HashiCorp Vault 的 BSL 限制對個人用途並無實質影響。

### 2.4 身分供應商（IdP）與單一登入（SSO）

在網路、PKI 與機密管理等基礎就位後，即可部署零信任的核心——「身分」。在 homelab 中，需要一個集中式身分供應商（Identity Provider, IdP），負責使用者目錄、驗證，並以 OIDC / SAML / OAuth2 協定簽發權杖（token）給下游服務。這對應到 NIST 架構中的政策決策基礎。IdP 本身的 HTTPS 憑證由 2.2 的 PKI 簽發，其資料庫密碼與簽章金鑰則由 2.3 的機密管理系統保管。

主流自架 IdP 的比較如下（星數為 2026-12-05 透過 GitHub API 取得）：

| 工具 | GitHub 星數 | 授權條款 | 語言 | 適合情境 |
|---|---|---|---|---|
| **Keycloak** | 約 38,245[^ghkeycloak] | Apache-2.0[^ghkeycloak] | Java | 功能最完整、生態系最大、最經實戰驗證 |
| **Authentik** | 約 26,577[^ghauthentik] | 自訂授權（核心知名為 MIT 風格）[^ghauthentik] | Python / Go | 專為自架設計、內建反向代理 outpost、homelab 首選 |
| **Zitadel** | 約 15,725[^ghzitadel] | AGPL-3.0[^ghzitadel] | Go | 事件溯源、API-first、強多租戶、資源佔用低 |
| **Casdoor** | 約 15,035[^ghcasdoor] | Apache-2.0[^ghcasdoor] | Go | 極輕量、單一 Go 二進位檔、支援 SQLite |

各工具的資源需求差異明顯：Zitadel 自我本體約需 512 MB 記憶體與不到 1 個 CPU 核心[^zitprod]；Keycloak 每個 Pod 基礎約需 1,250 MB 記憶體[^kcsizing]；Authentik 官方建議主機至少 2 核心 CPU 與 2 GB 記憶體[^akinstall]。Casdoor 為單一 Go 二進位檔並支援 SQLite，在 homelab 情境下約 64–256 MB 記憶體即可運行[^casdoorinstall]。

對多數 homelab 而言，**Authentik** 或 **Casdoor** 是容易上手的選擇，兩者皆可用 Docker Compose 部署，並原生支援 MFA。若偏好最完整的協定支援與最大社群，則選 **Keycloak**。

> **關鍵考量**：IdP 是零信任的信任根源。它一旦被攻破，等於所有下游服務的門都被打開。因此 IdP 本身必須強制使用抗釣魚（phishing-resistant）的 MFA。

### 2.5 多因子驗證（MFA）與硬體安全金鑰

MFA 依附於身分供應商（見 2.4），因此排在 IdP 之後。零信任要求驗證必須「嚴格執行」，NIST 原則指出部分或全部資源應要求 MFA[^nistdef]。最強的抗釣魚 MFA 形式是 **FIDO2 / WebAuthn**，也就是硬體安全金鑰與 passkeys。

其原理是：註冊時，硬體金鑰（如 YubiKey）在裝置內產生一組公開／私密金鑰對，**私密金鑰永不出硬體**，僅將公開金鑰交給伺服器；驗證時，伺服器送出隨機挑戰，金鑰以私密金鑰簽署，伺服器再以公開金鑰驗證[^yubikeywebauthn]。

這之所以「抗釣魚」，是因為私密金鑰與來源（Relying Party ID）綁定，在 `myserver.local` 註冊的金鑰不會對 `attacker-site.com` 的挑戰簽章；且沒有可被竊取的共享密碼、每次挑戰皆不同，可防重放攻擊[^yubikeywebauthn]。Passkeys 則是同一套 WebAuthn/FIDO2 協定的消費者化演進，支援免使用者名稱、免密碼的登入[^yubikeypasskeys]。

在 homelab 中，通常不需要獨立架設 MFA 伺服器，直接使用上述 IdP（Authentik、Keycloak、Casdoor、Zitadel）內建的 TOTP 與 WebAuthn 支援即可。建議至少準備兩把硬體金鑰以備備援。

### 2.6 身分感知反向代理

身分就位後，第一個可套用身分的強制點是「身分感知反向代理」：在請求進入應用前，先要求使用者完成 SSO 驗證並套用政策。它仰賴 2.4 的 IdP 所簽發的會話與權杖，與 ZTNA 互補，特別適合無法嵌入 SDK 的既有 Web 應用。

其運作機制為 **forward-auth**：反向代理（Traefik、Caddy、Nginx）在將每個請求轉發給真正的應用之前，先送一份請求副本給外部的驗證服務；驗證服務回傳 2xx 代表放行（並可選擇複製身分標頭如使用者名稱、群組給上游應用），回傳其他狀態碼（如 302、401）則阻擋或重新導向至登入頁[^forwardauth]。這正是**預設拒絕（default-deny）**的實踐：除非明確通過驗證與授權，否則請求不會抵達應用[^forwardauth]。

- **Authelia**（約 29,837 星，Apache-2.0[^ghauthelia]）：輕量的驗證與授權伺服器，作為反向代理的夥伴，提供 SSO、2FA（TOTP、WebAuthn、Duo Push）、密碼less 登入，以及依子網域、使用者、群組、請求 URI、方法與網路來源的細粒度存取規則；是 OpenID Certified 的身分供應商[^authelia]。
- **oauth2-proxy**（約 15,400 星[^oauth2proxy]）：CNCF Sandbox 專案，本身不含身分儲存，而是將驗證完全委派給外部 OAuth2/OIDC 供應商（Google、GitHub、Keycloak、Dex 等），作為輕量驗證閘道保護應用[^oauth2proxy]。
- **Authentik** 亦透過其 outpost 的 Proxy Provider 支援 forward-auth（單應用或整個網域層級）[^akproxy]。

在 homelab 中，典型做法是：Traefik／Caddy 作為入口 → 以 forward-auth middleware 呼叫 Authelia 或 Authentik outpost → 驗證通過後才轉發至後端服務。選擇上，Authelia 適合想要專用、自包含且內建 2FA 的登入入口；oauth2-proxy 適合已有外部 OIDC 供應商、只需輕量閘道的情境。

### 2.7 ZTNA / 零信任網路存取

傳統 VPN 是「連通性」工具，把遠端使用者拉進可信任的網路邊界內；ZTNA（Zero Trust Network Access）則是「安全性」工具，移除「可信任網路」的概念，改以身分為基礎、逐次請求地授予最小權限[^tszt]。ZTNA 仰賴 2.4 的 IdP 進行使用者驗證，並仰賴 2.2 的 PKI 為其控制平面與節點簽發憑證。

| 工具 | GitHub 星數 | 授權條款 | 自架控制平面 | 特點 |
|---|---|---|---|---|
| **NetBird** | 約 31,563[^ghnetbird] | 自訂（BSD-3 + AGPLv3 部分）[^ghnetbird] | 是 | 基於 WireGuard 的 P2P 網狀網路、內建 SSO/MFA、狀態檢查、可匯出日誌至 SIEM[^netbird] |
| **Pangolin** | 約 24,140[^ghpangolin] | AGPL-3.0（社群版）+ 商業版[^ghpangolin] | 是 | 整合 WireGuard + Traefik 反向代理 + 身分感知閘道 + 瀏覽器型 SSH/RDP/VNC，全部自架[^pangolin] |
| **Tailscale** | 約 40,000+ | BSD-3（客戶端開源，協調伺服器閉源） | 否 | 設定最簡單、免費個人方案；控制平面非開源是最大限制[^tsacls] |
| **OpenZiti** | 約 4,526[^ghziti] | Apache-2.0[^ghziti] | 是 | 以身分（非 IP）為基礎的覆蓋網路（overlay），支援「暗服務」（零監聽埠）[^openziti] |

Pangolin 的架構值得特別說明：它將控制平面（設定、身分、編排）與資料平面（加密隧道、入口、中繼）分離，並以 **Newt** 作為站點連接器、**Gerbil** 管理 WireGuard 對等節點與中繼、**Badger** 作為 Traefik 的 forward-auth 外掛強化身分驗證；站點以**僅向外**的隧道連線，因此私有網路無須開放任何對外連接埠[^pangolin]。

對 homelab 的建議：若想要一個**全自架、可完整稽核**的網狀網路，選 **NetBird**；若想用「單一自架平台」同時取代反向代理與 VPN，並具備瀏覽器型存取與 AI 閘道，選 **Pangolin**；若追求 5 分鐘內上線、且不介意控制平面依賴外部服務，可先用 **Tailscale** 起步。

### 2.8 工作負載身分（Service-to-Service）

使用者身分之外，零信任也要求**服務之間**彼此驗證，不可因為「在同一個網路內」而互相信任。NIST 原則第 2 條要求所有通訊都受保護[^nistdef]。工作負載身分依賴 2.2 的 PKI 作為簽發短時效憑證的信任根源。

- **SPIFFE / SPIRE**：SPIFFE（Secure Production Identity Framework For Everyone）定義了工作負載身分的開放標準，**SPIRE** 則是其生產級參考實作[^spiffeconcept]。每個工作負載取得一個 **SPIFFE ID**（URI 格式，如 `spiffe://example.com/billing/payments`），並以 **SVID**（X.509 或 JWT 格式）證明身分[^spiffeid]。SPIRE 透過節點證明（node attestation）與工作負載證明（workload attestation）自動簽發**短時效**憑證，並自動輪替，將憑證外洩的衝擊降到最低[^spireconcept]。SPIFFE 與 SPIRE 皆為 CNCF 畢業專案，SPIRE 約 2,651 星[^ghspire]。
- **OpenZiti**：除了作為 ZTNA 覆蓋網路，也提供以加密身分為基礎的服務對服務連線，與 SPIFFE/SPIRE 互補[^openziti]。

在純 homelab 環境中，若服務數量不多，可先以私有 PKI（見 2.2）簽發 mTLS 憑證取代完整的 SPIRE 部署，待服務數量成長後再導入 SPIFFE/SPIRE。

### 2.9 裝置信任與狀態評估（Device Posture）

零信任原則第 5 條要求持續監控所有資產的安全狀態[^nistdef]。所謂「裝置信任」或「狀態評估（posture check）」，就是在授予存取前檢查裝置的作業系統版本、磁碟加密、防火牆狀態、防毒軟體是否安裝等，未達標者僅給予受限存取。裝置狀態是後續政策引擎（見 2.10）的重要輸入。

- **Fleet**（約 7,312 星，自訂授權[^ghfleet]）：基於 osquery 的開源裝置管理平台，支援 macOS、Windows、Linux、ChromeOS，可收集遙測、執行 MDM、修補與 CIS 基準檢查[^fleet]。
- **osquery**（Apache-2.0）：以 SQL 查詢方式對作業系統進行儀器化的引擎，是 Fleet 等工具的底層[^fleet]。
- **ZTNA 工具內建狀態檢查**：多數零信任網路工具（如 NetBird、Tailscale）本身就具備裝置狀態檢查能力，可在授予網路存取前驗證防火牆、防毒、磁碟加密與地理位置等[^tsdevice]。

### 2.10 政策引擎（Policy Engine）

零信任的存取決策應集中、可稽核、可測試。政策引擎負責評估「某使用者／裝置是否可對某資源執行某動作」，其決策輸入來自 2.4 的身分、2.8 的工作負載身分與 2.9 的裝置狀態，因此排在其後。

- **Open Policy Agent（OPA）**（約 12,567 星，Apache-2.0[^ghopa]）：CNCF 畢業專案，以宣告式語言 Rego 撰寫政策，可透過 sidecar 或 REST API 與任何系統整合，是通用型政策決策引擎的事實標準[^opa]。
- **Casbin**（Apache-2.0）：支援多語言的存取控制函式庫，支援 ACL、RBAC、ABAC，比 OPA 更輕量。

在 homelab 中，可將 OPA 作為 Docker 容器運行，讓反向代理或 ZTNA 解決方案在放行前查詢 OPA[^opa]。

### 2.11 特權存取管理（PAM）

NIST 原則第 3 條要求存取以單次會話為單位授予[^nistdef]。特權存取管理工具以短時效憑證取代長期存在的 SSH 金鑰、資料庫密碼與 kubeconfig，並記錄所有會話供稽核。它仰賴 2.4 的 IdP 進行身分驗證、2.2 的 PKI 簽發短時效憑證。

- **Teleport**（約 21,163 星，AGPL-3.0 / Apache-2.0[^ghteleport]）：身分感知存取代理，可取代 VPN、跳板機與靜態 SSH 金鑰，涵蓋 SSH、Kubernetes、資料庫（PostgreSQL、MySQL、MongoDB 等）、內部網頁應用與 Windows RDP 存取，並支援 JIT（Just-in-Time）存取請求、RBAC/ABAC 與會話錄影[^teleport]。
- 其社群版（Community Edition）為免費，包含 SSH、Kubernetes 存取、基本 RBAC 與 WebAuthn/FIDO2 驗證，單一二進位檔即可部署於樹莓派或小型 VM，具高度 homelab 適用性[^teleport]。

Teleport 的價值在於它把「無長期機密」「抗釣魚 MFA」「完整稽核軌跡」「單一控制平面」等零信任屬性，整合進一個可學習企業級模式的工具，且技能可直接遷移至職場[^teleport]。

### 2.12 日誌、SIEM 與可觀測性

NIST 原則第 7 條要求盡可能蒐集狀態資訊以改善安全態勢[^nistdef]。零信任是「持續驗證」的架構，因此集中式日誌與安全事件分析不可或缺。它是**橫切（cross-cutting）**於所有層之上的能力，須持續吸收前述各層的遙測。

| 工具 | GitHub 星數 | 授權條款 | 最低資源 | homelab 適合度 |
|---|---|---|---|---|
| **Grafana Loki** | 約 29,362[^ghloki] | AGPL-3.0[^ghloki] | 1–2 GB 記憶體、1 CPU、10 GB 儲存 | 極佳（最輕量） |
| **Wazuh** | 約 18,100[^ghwazuh] | GPLv2/AGPLv3[^ghwazuh] | 8 GB 記憶體、4 CPU、100 GB 儲存 | 良好（功能最完整的開源 SIEM/XDR） |
| **Security Onion** | 約 5,000 | 自訂開源授權 | 24 GB 記憶體、4 CPU、200 GB 儲存 | 對多數 homelab 過重 |

**Grafana Loki** 不索引日誌內容、僅索引標籤，因此資源開銷遠低於完整全文索引方案，是低功耗 homelab（樹莓派、舊 NUC）的最佳選擇；代價是查詢能力較弱[^loki]。**Wazuh** 則提供檔案完整性監控、弱點偵測、合規檢查與惡意程式偵測，是功能最完整的開源 SIEM/XDR，但相對耗資源[^wazuh]。

---

## 3. 對應 NIST 邏輯組件的整合視圖

下表將上述工具對應到 NIST SP 800-207 的三個邏輯組件，協助理解各元件在架構中的角色[^nistdef]：

| NIST 組件 | 角色 | homelab 對應工具 |
|---|---|---|
| **政策引擎（PE）** | 授權決策 | OPA、IdP（Authentik/Keycloak）內建政策、Tailscale ACL |
| **政策管理者（PA）** | 建立／撤銷連線、簽發憑證 | step-ca、OpenBao、SPIRE、ZTNA 控制平面、Teleport Auth |
| **政策強制點（PEP）** | 資料路徑上放行或阻擋 | ZTNA 客戶端、Authelia/oauth2-proxy、OPNsense 防火牆、802.1X 交換器 |

---

## 4. 分階段導入建議

零信任是漸進的旅程，而非一次到位的專案。CISA 的零信任成熟度模型（ZTMM v2.0，2023 年 4 月）以五大支柱——身分、裝置、網路、應用與工作負載、資料——描述從「傳統」到「最佳」的演進[^cisa]。對 homelab 而言，可依第 2 節的仰賴順序，採以下務實路徑：

### 階段一：網路與信任基礎
1. 在 OPNsense/pfSense 上建立 **VLAN 分段**，並加入「阻擋跨 VLAN」的微分割規則。
2. 部署 **step-ca** 作為私有 PKI，建立所有服務 TLS 憑證的信任根源。
3. 導入 **OpenBao 或 Infisical** 集中管理機密，消除明文憑證。

此階段建立了後續所有服務運行的網路基質與密碼學信任根源。

### 階段二：身分與存取控制
4. 部署 **IdP**（Authentik 或 Keycloak），集中管理使用者身分；其 HTTPS 憑證由階段一的 step-ca 簽發。
5. 為所有帳號強制啟用 **FIDO2/WebAuthn MFA**（硬體金鑰或 passkeys）。
6. 部署 **Authelia 或 oauth2-proxy**，為瀏覽器型服務加上 forward-auth。
7. 部署 **ZTNA**（NetBird 或 Pangolin），以身分感知、逐次請求的存取取代傳統 VPN。

此階段以小成本立即消除了「到處都是弱密碼」與「釣魚風險」兩大問題，並把存取控制從網路位置轉移到身分。

### 階段三：工作負載、裝置與政策
8. 視需要導入 **SPIFFE/SPIRE**，為動態排程的工作負載自動簽發身分。
9. 導入 **Fleet/osquery** 進行裝置狀態評估，將裝置健康狀態納入存取決策。
10. 以 **OPA** 集中化與可測試化存取政策。

### 階段四：特權存取與持續驗證
11. 部署 **Teleport** 進行特權存取管理，以短時效憑證取代 SSH 金鑰，並錄影稽核所有會話。
12. 部署 **Grafana Loki** 集中收集日誌，視資源許可導入 **Wazuh** 進行安全事件偵測與合規檢查。
13. 實驗 **802.1X / FreeRADIUS** 或 **PacketFence**，實現連網前的裝置驗證與動態 VLAN 指派。

一個「精簡但完整」的起步組合（涵蓋信任根源、身分、網路存取與日誌）為：

- **私有 PKI**：step-ca
- **IdP + MFA**：Authentik 或 Keycloak
- **ZTNA**：NetBird（自架、WireGuard 網狀網路）
- **日誌**：Grafana Loki + Grafana

---

## 5. 實務考量與限制

- **零信任不是產品，而是架構**：NIST 強調它是一組「演進中的安全範式」，需搭配組織政策、流程與治理，而非單靠工具堆疊[^nistdef]。
- **仰賴順序不可顛倒**：CA/PKI 與機密管理是身分供應商等服務上線的前提；若先佈署 IdP 而缺乏憑證信任根源，服務間的通訊將無法以 mTLS 保護。
- **IdP 是關鍵單點**：所有信任都源自身分供應商，它必須被最嚴格地保護，並建議使用兩把以上硬體金鑰備援。
- **最小資源起步**：低功耗 homelab 應優先選擇單一二進位檔、低記憶體佔用的工具（Casdoor、OpenBao、step-ca、Loki、Teleport）。
- **802.1X 的實務難題**：含家庭成員的環境中，網路存取中斷會直接影響家人，且部分 IoT 裝置不支援 802.1X，需以 MAB 回退[^dot1x]。
- **授權條款需留意**：HashiCorp Vault 已改為 BSL 1.1（非 OSI 開源）[^vaultbsl]；Authentik、NetBird、Pangolin、Infisical、Wazuh、Fleet 等採用自訂或「開源核心」授權，商業使用前應詳閱條款。
- **Tailscale 的控制平面非開源**：若追求完全自架與可稽核，應選 NetBird 或 Pangolin[^tsacls]。

---

## 參考文獻

[^nistdef]: Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020). *Zero trust architecture* (NIST Special Publication 800-207). National Institute of Standards and Technology. Retrieved 2026-12-05, from https://doi.org/10.6028/NIST.SP.800-207

[^nistblog]: Kerman, A. (2020, October 28). *Zero trust cybersecurity: 'Never trust, always verify'*. National Institute of Standards and Technology. Retrieved 2026-12-05, from https://www.nist.gov/blogs/taking-measure/zero-trust-cybersecurity-never-trust-always-verify

[^cisa]: Cybersecurity and Infrastructure Security Agency. (2023). *Zero trust maturity model* (Version 2.0). Retrieved 2026-12-05, from https://www.cisa.gov/zero-trust-maturity-model

[^mszt]: Microsoft. (2026). *Zero trust as a security foundation*. Microsoft Learn. Retrieved 2026-12-05, from https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview

[^ghkeycloak]: Keycloak. (n.d.). *Keycloak* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/keycloak/keycloak

[^ghauthentik]: Authentik. (n.d.). *Authentik* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/goauthentik/authentik

[^ghzitadel]: Zitadel. (n.d.). *Zitadel* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/zitadel/zitadel

[^ghcasdoor]: Casdoor. (n.d.). *Casdoor* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/casdoor/casdoor

[^zitprod]: Zitadel. (n.d.). *Production setup*. Retrieved 2026-12-05, from https://zitadel.com/docs/self-hosting/manage/production

[^kcsizing]: Keycloak. (n.d.). *Concepts for memory and CPU sizing*. Retrieved 2026-12-05, from https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing

[^akinstall]: Authentik. (n.d.). *Docker Compose installation*. Retrieved 2026-12-05, from https://docs.goauthentik.io/docs/install-config/install/docker-compose/

[^casdoorinstall]: Casdoor. (n.d.). *Server installation*. Retrieved 2026-12-05, from https://casdoor.ai/docs/basic/server-installation

[^yubikeywebauthn]: Yubico. (n.d.). *WebAuthn*. Retrieved 2026-12-05, from https://developers.yubico.com/WebAuthn/

[^yubikeypasskeys]: Yubico. (n.d.). *Passkeys*. Retrieved 2026-12-05, from https://developers.yubico.com/Passkeys/

[^ghfleet]: Fleet. (n.d.). *Fleet* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/fleetdm/fleet

[^fleet]: Fleet. (n.d.). *Fleet device management*. Retrieved 2026-12-05, from https://fleetdm.com/

[^tsdevice]: Tailscale. (n.d.). *Device posture*. Retrieved 2026-12-05, from https://tailscale.com/kb/1288/device-posture

[^tszt]: Tailscale. (n.d.). *Zero trust networking*. Retrieved 2026-12-05, from https://tailscale.com/docs/concepts/zero-trust

[^tsacls]: Tailscale. (n.d.). *Access control lists*. Retrieved 2026-12-05, from https://tailscale.com/kb/1018/acls

[^ghnetbird]: NetBird. (n.d.). *NetBird* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/netbirdio/netbird

[^netbird]: NetBird. (n.d.). *NetBird*. Retrieved 2026-12-05, from https://netbird.io/

[^ghpangolin]: Fossorial. (n.d.). *Pangolin* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/fosrl/pangolin

[^pangolin]: Fossorial. (n.d.). *How Pangolin works*. Retrieved 2026-12-05, from https://docs.pangolin.net/about/how-pangolin-works

[^ghziti]: OpenZiti. (n.d.). *Ziti* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/openziti/ziti

[^openziti]: OpenZiti. (n.d.). *OpenZiti*. Retrieved 2026-12-05, from https://openziti.io/

[^ghauthelia]: Authelia. (n.d.). *Authelia* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/authelia/authelia

[^authelia]: Authelia. (n.d.). *Authelia*. Retrieved 2026-12-05, from https://www.authelia.com/

[^oauth2proxy]: OAuth2 Proxy. (n.d.). *OAuth2 Proxy* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/oauth2-proxy/oauth2-proxy

[^forwardauth]: Traefik Labs. (n.d.). *ForwardAuth*. Retrieved 2026-12-05, from https://doc.traefik.io/traefik/middlewares/http/forwardauth/

[^akproxy]: Authentik. (n.d.). *Proxy provider*. Retrieved 2026-12-05, from https://docs.goauthentik.io/docs/add-secure-apps/providers/proxy/

[^spiffeconcept]: SPIFFE. (n.d.). *SPIFFE concepts*. Retrieved 2026-12-05, from https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/

[^spireconcept]: SPIFFE. (n.d.). *SPIRE concepts*. Retrieved 2026-12-05, from https://spiffe.io/docs/latest/spire-about/spire-concepts/

[^spiffeid]: SPIFFE. (n.d.). *SPIFFE ID*. Retrieved 2026-12-05, from https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md

[^ghspire]: SPIFFE. (n.d.). *SPIRE* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/spiffe/spire

[^stepca]: Smallstep. (n.d.). *step-ca documentation*. Retrieved 2026-12-05, from https://smallstep.com/docs/step-ca/

[^ghstepca]: Smallstep. (n.d.). *Certificates* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/smallstep/certificates

[^vaultbsl]: HashiCorp. (2023, August 10). *HashiCorp adopts Business Source License*. Retrieved 2026-12-05, from https://www.hashicorp.com/en/blog/hashicorp-adopts-business-source-license

[^ghopenbao]: OpenBao. (n.d.). *OpenBao* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/openbao/openbao

[^openbao]: OpenBao. (n.d.). *OpenBao*. Retrieved 2026-12-05, from https://openbao.org/

[^ghinfisical]: Infisical. (n.d.). *Infisical* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/Infisical/infisical

[^opnsensevlan]: Home Network Guy. (n.d.). *How to configure a VLAN in OPNsense*. Retrieved 2026-12-05, from https://homenetworkguy.com/how-to/configure-vlans-opnsense/

[^opnsensefw]: Home Network Guy. (n.d.). *How to configure firewall rules in OPNsense*. Retrieved 2026-12-05, from https://homenetworkguy.com/how-to/configure-opnsense-firewall-rules/

[^dot1x]: Wikipedia. (n.d.). *IEEE 802.1X*. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/IEEE_802.1X

[^freeradius]: FreeRADIUS. (n.d.). *Getting started*. Retrieved 2026-12-05, from https://wiki.freeradius.org/guide/Getting%20Started

[^packetfence]: PacketFence. (n.d.). *Features*. Retrieved 2026-12-05, from https://packetfence.org/features.html

[^ghteleport]: Gravitational. (n.d.). *Teleport* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/gravitational/teleport

[^teleport]: Gravitational. (n.d.). *Zero trust access*. Retrieved 2026-12-05, from https://goteleport.com/docs/zero-trust-access/

[^ghopa]: Open Policy Agent. (n.d.). *OPA* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/open-policy-agent/opa

[^opa]: Open Policy Agent. (n.d.). *Open Policy Agent*. Retrieved 2026-12-05, from https://www.openpolicyagent.org/

[^ghloki]: Grafana Labs. (n.d.). *Loki* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/grafana/loki

[^loki]: Grafana Labs. (n.d.). *Grafana Loki*. Retrieved 2026-12-05, from https://grafana.com/oss/loki/

[^ghwazuh]: Wazuh. (n.d.). *Wazuh* [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/wazuh/wazuh

[^wazuh]: Wazuh. (n.d.). *Wazuh*. Retrieved 2026-12-05, from https://wazuh.com/
