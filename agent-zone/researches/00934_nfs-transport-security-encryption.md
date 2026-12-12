# NFS 的傳輸過程是安全或加密的嗎？

## 摘要

**預設情況下，NFS 的傳輸既沒有加密，也沒有可靠的認證。** NFS 自 1980 年代問世以來，其預設的 RPC 認證機制為 `AUTH_SYS`（舊稱 `AUTH_UNIX`），此機制僅在明文網路封包中附帶一個由客戶端自行宣告的 UID／GID，伺服器完全信任該宣告，因此任何能連上伺服器的主機都可偽造身分[^rfc9289app] [^rfc5531]。換言之，NFS 的設計前提是「網路本身已被信任」（例如位於受控管的區域網路內），並不假設傳輸通道本身是安全的。

若要讓 NFS 具備機密性（加密）、完整性（防竄改）與認證（身分驗證），必須**額外**啟用下列其中一種機制：

1. **RPCSEC_GSS + Kerberos**：自 1999 年即存在的原生機制，其中 `sec=krb5p` 提供加密[^rfc2623]。
2. **RPC-over-TLS（RFC 9289）**：2022 年制定的現代機制，以 TLS 1.3 保護整個 RPC 傳輸[^rfc9289]。
3. **外部機制**：IPsec、VPN（如 WireGuard）或 stunnel 等網路層／代理層加密通道。

本報告將依序說明預設行為、各版本差異、Kerberos 與 TLS 兩種原生加密方案、替代方案，以及實務上的安全建議。

---

## 一、先釐清：NFS 只是 RPC 上的一層

NFS 並非獨立傳輸協定，而是建構在 **ONC RPC（Open Network Computing Remote Procedure Call）** 之上。所有的檔案操作（讀、寫、查詢）都被包裝成 RPC 呼叫傳送。因此「NFS 是否加密」這個問題，本質上等於「**其底層的 RPC 傳輸是否加密、採用了哪一種 RPC 認證 flavor**」[^rfc5531]。

ONC RPC 定義了多種認證 flavor，實務上常見的為：

| 認證 flavor | 數值 | 安全性質 |
|---|---|---|
| `AUTH_NONE` | 0 | 無認證，所有請求被對應為 `nobody` |
| `AUTH_SYS` / `AUTH_UNIX` | 1 | 只宣告 UID／GID，無加密、無完整性、無機器認證 |
| `RPCSEC_GSS` | 6 | 委由 GSS-API 機制（如 Kerberos）提供認證／完整性／機密性 |
| `AUTH_TLS` | 7 | RFC 9289 定義，用於協商 STARTTLS 升級[^rfc9289] |

```mermaid
flowchart TD
    A["NFS 檔案操作<br/>(READ / WRITE / LOOKUP)"] --> B["ONC RPC 呼叫"]
    B --> C{"採用哪種<br/>RPC 認證 flavor？"}
    C -->|AUTH_SYS 預設| D["明文 UID/GID<br/>無加密、可偽造"]
    C -->|RPCSEC_GSS| E["Kerberos<br/>krb5 / krb5i / krb5p"]
    C -->|AUTH_TLS| F["TLS 1.3 通道<br/>RFC 9289"]
    C -->|AUTH_NONE| G["無認證<br/>對應 nobody"]
```

---

## 二、預設行為：明文、無加密、無認證

### 2.1 AUTH_SYS 的本質

NFS 全系列版本（v2、v3、v4.0、v4.1、v4.2）預設都使用 `AUTH_SYS`。客戶端在每個 RPC 請求中附上一個 32 位元的 UID、GID 及附屬群組清單，伺服器不加驗證地直接採用[^oracle-zfs] [^nfs5]。

`AUTH_SYS` 提供的安全性極為有限，RFC 9289 附錄 A 直接引用 RFC 5531 的警語：

> 「應注意，單就此認證 flavor 而言，它並不保證服務使用者或提供者的任何安全性。此機制所提供的認證，只有在應用程式與網路可被外部保護、且通訊端點使用特權傳輸位址時，才可被視為合理。」[^rfc9289app]

RFC 9289 進一步指出 `AUTH_SYS` 本身提供的通訊安全性「極少甚至沒有」，原因包括[^rfc9289]：

1. 不保護 RPC 請求、使用者或酬載的機密性與完整性，完全仰賴「外部」安全。
2. 除了攜帶一個未受保護的網域名稱外，**不對 RPC 對端機器做任何認證**。
3. 以 32 位元無號整數作為使用者與群組 ID，這些資料型別未經任何權威機構的密碼學簽章或驗證。
4. 由於 UID／GID 欄位未受完整性保護，`AUTH_SYS` 不具不可否認性（non-repudiation）。

Linux 的 `nfs(5)` 手冊也明確描述此預設機制：

> 「傳統的預設 NFS 認證機制稱為 `AUTH_SYS`，它仰賴傳送本機的 UID 與 GID 號碼來辨識發出請求的使用者。」[^nfs5]

### 2.2 這代表什麼風險？

只要攻擊者能連上 NFS 伺服器並自行構造 RPC 請求，就能**冒用任意 UID／GID**。實務上有公開示範指出，在 NFSv3 客戶端上可利用 `libnfs` 搭配 `LD_PRELOAD` 構造任意 `AUTH_SYS` 憑證，以任何非 root 身分讀寫、植入 SSH 金鑰，甚至若伺服器啟用了 `no_root_squash`，可直接取得 root 權限[^opscode]。

TLDP 的 NFS-HOWTO 亦以實際情境說明此問題：

> 「一個例子：伺服器上的 bob 對應到 UID 9999……客戶端上的 mary 也對應到 UID 9999，這意味著客戶端使用者 mary 可以存取 bob 標記為僅供自己存取的檔案。更糟的是：若有人在客戶端機器上取得超級使用者權限，他可以 `su` 成任何使用者，NFS 完全無從察覺。」[^tldp]

此外，RFC 7530（NFSv4）在安全考量章節中直言：

> 「`AUTH_SYS` RPC 安全 flavor 僅向 NFS 伺服器識別使用客戶端的使用者……雖然此模型易於實作、部署與使用，但它**絕對不是安全的模型**。」[^rfc7530]

---

## 三、如何啟用加密：兩種原生方案

### 3.1 方案一：RPCSEC_GSS + Kerberos（1999 年至今）

RPCSEC_GSS 於 RFC 2203 定義、並在 RFC 2623 中針對 NFSv2/v3 註冊了 Kerberos V5 的 pseudo-flavor[^rfc2623]。它提供了三種安全等級：

| 掛載選項 | pseudo-flavor | RPCSEC_GSS 服務 | 認證 | 完整性 | 機密性（加密） |
|---|---|---|---|---|---|
| `sec=krb5` | 390003 | `rpc_gss_svc_none` | ✅ | ❌ | ❌ |
| `sec=krb5i` | 390004 | `rpc_gss_svc_integrity` | ✅ | ✅ | ❌ |
| `sec=krb5p` | 390005 | `rpc_gss_svc_privacy` | ✅ | ✅ | ✅ |

RFC 2623 的 pseudo-flavor 註冊表原文如下[^rfc2623]：

```
 390003 krb5  1.2.840.113554.1.2.2 DES MAC MD5    rpc_gss_svc_none
 390004 krb5i 1.2.840.113554.1.2.2 DES MAC MD5    rpc_gss_svc_integrity
 390005 krb5p 1.2.840.113554.1.2.2 DES MAC MD5    rpc_gss_svc_privacy
                                   for integrity,
                                   and 56 bit DES
                                   for privacy.
```

Linux `nfs(5)` 手冊對三者的說明為[^nfs5]：

- **`sec=krb5`**：「在每個 RPC 請求中提供使用者身分的密碼學證明，可對存取伺服器資料的使用者身分提供強驗證。」（僅認證，資料不加密）
- **`sec=krb5i`**：「提供密碼學上強健的保證，確保每個 RPC 請求中的資料未被竄改。」（認證 + 完整性）
- **`sec=krb5p`**：「加密每個 RPC 請求，防止資料在網路傳輸途中暴露；但使用完整性檢查或加密時，預期會有部分效能影響。」（認證 + 完整性 + 加密）

ArchWiki 補充建議：`krb5p` 的加密強度足以在網際網路上使用，但在區域網路上可能造成較差的吞吐量，因此建議在區域網路改用 RPC-with-TLS 搭配 `krb5`[^arch-krb]。

**NFSv4 的強制實作要求**：RFC 7530 規定 NFSv4 實作必須支援 RPCSEC_GSS 搭配 Kerberos V5：

> 「對 NFSv4 而言，必須使用 RPCSEC_GSS 安全 flavor 來啟用強制實作的安全機制……為確保互通性，NFSv4 客戶端與伺服器必須支援 Kerberos V5 安全機制。」[^rfc7530]

但必須注意：**「必須實作」不等於「必須使用」**。RFC 7530 明言：

> 「應注意，被要求實作並不代表被要求使用；NFSv4 客戶端與伺服器仍可使用 `AUTH_SYS`。然而 `AUTH_SYS` 在 NFSv4 中只是選用的安全 flavor，因此透過 `AUTH_SYS` 的互通性並不保證。」[^rfc7530]

**RPCSEC_GSS 的實務痛點**：RFC 9289 指出，雖然 RPCSEC_GSS 早於 1999 年即提供傳輸中加密，但實務上「難以使用」，原因包括[^rfc9289]：

> 「每個 RPC 標頭的一部分仍以明文傳送，構成中介資料（metadata）機密性的損失……在大型多使用者部署中，卸載 GSS 隱私服務並不實際，因為每則訊息是以發出 RPC 的使用者為基礎的密鑰加密。」

此外，部署 Kerberos 需要 KDC、keytab、realm 等基礎設施，維運成本較高。

### 3.2 方案二：RPC-over-TLS（RFC 9289，2022 年）

RFC 9289《Towards Remote Procedure Call Encryption By Default》於 **2022 年 9 月**發布為 Proposed Standard，由 T. Myklebust 與 C. Lever 撰寫，更新了 RFC 5531[^rfc9289]。其摘要寫道：

> 「本文件描述一種機制，透過使用機會式（opportunistic）Transport Layer Security（TLS），讓 Remote Procedure Call（RPC）的交易在傳輸途中可被加密。」[^rfc9289]

#### 運作機制（STARTTLS 式升級）

```mermaid
sequenceDiagram
    participant C as NFS 客戶端
    participant S as NFS 伺服器
    C->>S: NULL RPC 呼叫<br/>auth_flavor = AUTH_TLS (7)
    alt 伺服器支援 TLS
        S-->>C: MSG_ACCEPTED<br/>verifier = "STARTTLS"
        C->>S: TLS 1.3 ClientHello
        S-->>C: TLS 1.3 交握完成
        C->>S: 加密的 RPC 請求（含資料與標頭）
    else 伺服器不支援 TLS
        S-->>C: AUTH_REJECTED
        C->>S: 依本機政策退回明文傳輸
    end
```

關鍵技術要點[^rfc9289]：

- 定義新的認證 flavor **`AUTH_TLS`（數值 7）**，客戶端以之探測伺服器是否支援 TLS。
- 伺服器若支援，回應一個 AUTH_NONE verifier，內容為 ASCII 字串 `"STARTTLS"`；客戶端隨即在**同一條 TCP 連線**上發起 TLS 1.3 交握。
- 伺服器**必須在與明文相同的連接埠**上監聽受 TLS 保護的 RPC 程式，因此 NFS 仍使用 **2049** 埠，不新增連接埠。
- ALPN 協定識別碼為 **`"sunrpc"`**（位元組序列 `0x73 0x75 0x6e 0x72 0x70 0x63`）。
- **必須使用 TLS 1.3 或 DTLS 1.3**，不得協商 1.3 之前的版本；密碼套件必須同時提供機密性與完整性；禁止使用 0-RTT 資料。

#### 提供與未提供的安全性質

| 安全性質 | 是否提供 | 說明 |
|---|---|---|
| 傳輸機密性 | ✅ | 檔案資料、中介資料、RPC 標頭與使用者身分皆加密 |
| 完整性保護 | ✅ | TLS 記錄層 MAC 防止 RPC 訊息被竄改 |
| 伺服器認證 | ✅ | 透過 X.509 憑證（RFC 5280）與 DNS-ID 驗證（RFC 6125） |
| 相互（機器）認證 | ✅（建議） | 支援 mTLS；對 `AUTH_SYS` 部署特別建議啟用 |
| 前向保密 | ✅ | TLS 1.3 設計上即提供 |
| 重播保護 | ✅ | TLS 1.3 原生提供；DTLS 強制重播保護；禁止 0-RTT |
| **使用者認證** | ❌ | TLS 只認證機器，不認證使用者；通道內的 `AUTH_SYS` 仍可偽造 |
| **不可否認性** | ❌ | 通道內的 `AUTH_SYS` 仍不具不可否認性 |
| **阻擋匯出逃逸** | ❌ | 檔案 handle 本質上仍是 bearer token，與傳輸加密無關 |

RFC 9289 §6.3 對「TLS + AUTH_SYS」組合的評價為[^rfc9289]：

> 「當使用 `AUTH_SYS` 認證 flavor 時，採用受 TLS 保護的傳輸可解決 `AUTH_SYS` 若干長久以來的弱點……TLS 透過提供 `AUTH_SYS` 所欠缺的完整性保護與機密性來補強它。TLS 保護資料酬載、RPC 標頭與使用者身分，免於在傳輸途中被監控與竄改。」

但同時警告：

> 「當 `AUTH_SYS` 與 TLS 併用、而 RPC 客戶端未經認證時，RPC 伺服器仍會對沒有可信認證的 RPC 請求採取行動。傳輸中的流量受到保護，但 RPC 客戶端本身仍可在伺服器無法察覺的情況下謊報使用者身分。」

因此 RFC 9289 建議：「當使用 `AUTH_SYS` 時，**建議**採用 TLS 相互認證機制，以證明 RPC 客戶端為 RPC 伺服器所知。」

#### 部署注意事項

- **機會式安全的降級風險**：初始的 `AUTH_TLS` 探測與回應以明文傳送，因此存在 **STRIPTLS 降級攻擊**的疑慮。若路徑上的攻擊者偽造回應聲稱伺服器不支援 TLS，客戶端可能退回明文[^rfc9289]。緩解方式包括使用 DNSSEC TLSA 記錄（RFC 6698），或在客戶端政策中強制要求 TLS。
- **Linux 核心需求**：需要 Linux **6.5 或更新**的核心（`net/handshake` 支援），並以 `CONFIG_TLS`、`CONFIG_KEYS`、`CONFIG_KEYS_REQUEST_CACHE` 建置[^ktls-utils]。
- **使用者空間守護程式**：`ktls-utils` 套件提供 `tlshd`，負責在用戶空間以 GnuTLS 完成 TLS 交握，再將工作階段中介資料交給核心的 kTLS 處理記錄層[^tlshd]。
- **掛載選項**（客戶端）：`xprtsec=none|tls|mtls`[^nfs5]：
  - `none`：強制關閉 TLS，即使伺服器支援。
  - `tls`：使用 RPC-with-TLS 提供傳輸中機密性。
  - `mtls`：使用 RPC-with-TLS 同時認證客戶端自身並提供機密性。
  - 若指定 `tls` 或 `mtls` 而伺服器不支援，掛載會失敗。
- **伺服器端強制**：透過 `/etc/exports` 的匯出選項 `xprtsec=tls` 或 `xprtsec=mtls` 逐匯出要求，例如：
  ```
  /srv/nfs/projects 192.0.2.0/24(rw,sync,sec=sys,xprtsec=tls)
  ```
- **發行版支援**：RHEL 9.6+、Oracle Linux 9+（需 UEK R7U3 以上）、Fedora 40+、Debian 13+、Ubuntu 24.04+、openSUSE Leap 15.6+、Gentoo、Arch（AUR）、Nixpkgs 等皆已提供 `ktls-utils` 套件；但套件存在不代表核心支援，需一併確認核心版本[^repology]。
- **與 RDMA 互斥**：NFS-over-RDMA 與同一網路介面上的 NFS-over-TLS 互斥[^netapp]。

---

## 四、各版本支援矩陣

| NFS 版本 | `AUTH_SYS`（明文，預設） | Kerberos（`krb5`/`krb5i`/`krb5p`） | TLS（RFC 9289） | 備註 |
|---|---|---|---|---|
| **NFSv2** | ✅ 預設 | ✅ 經 RPCSEC_GSS | ❌ 未定義 | 已過時；適用 RFC 2623 |
| **NFSv3** | ✅ 預設 | ✅ 經 RPCSEC_GSS | ✅（自 RFC 9289 起） | 輔助協定（MOUNT）即使啟用 Kerberos 仍不受保護 |
| **NFSv4.0** | ✅ 預設 | ✅ 規格強制實作 | ✅ | 單一埠 2049；內建安全協商 |
| **NFSv4.1** | ✅ 預設 | ✅ 規格強制實作 | ✅ | Session 導向；支援 pNFS |
| **NFSv4.2** | ✅ 預設 | ✅ 規格強制實作 | ✅ | 最新版本；平行 NFS、稀疏檔案 |

RFC 9289 運作於 ONC RPC v2 層（RFC 5531），而非 NFS 協定層本身，因此**適用於任何基於 RPC 的協定**，包括 NFSv3、NFSv4.0/4.1/4.2 及 MOUNT/NLM 等輔助協定[^rfc9289]。

---

## 五、連接埠與防火牆

| 協定 | 連接埠 | 傳輸 | 適用版本 |
|---|---|---|---|
| NFS 服務（`nfsd`） | **2049** | TCP、UDP | 全系列 |
| `rpcbind`（portmapper） | **111** | TCP、UDP | NFSv2／v3 |
| `mountd` | 動態（RPC 註冊） | TCP、UDP | NFSv2／v3 |
| `nlockmgr`（lockd） | 動態 | TCP、UDP | NFSv2／v3 |
| `nfs_acl` | 動態 | TCP、UDP | NFSv2／v3 |
| NFS-over-TLS | 與 NFS 相同（2049） | TCP（TLS 1.3）／UDP（DTLS 1.3） | 支援 RFC 9289 者 |

NFSv3 的防火牆配置之所以棘手，在於輔助服務的連接埠是**動態浮動**的。TLDP 說明：

> 「當某個 daemon 啟動時，它會向 portmapper 請求一個空閒連接埠……因此連接埠會不斷浮動，因為不同時間可能有不同連接埠是空閒的，portmapper 每次會分配到不同結果。這對設定防火牆來說很麻煩。」[^tldp]

解法是 **「固定」連接埠**（例如以 `-p portnum` 選項強制 `mountd`、`statd` 綁定特定埠）[^tldp] [^rhel-fw]。

相對地，**NFSv4 只需要一個 TCP 連接埠 2049**，不需 `rpcbind`（111），大幅簡化防火牆配置[^wikipedia]：

> 「NFSv4 相較於前代的一大優勢是，它只用一個 UDP 或 TCP 連接埠 2049 來執行服務，簡化了跨防火牆的使用。」[^wikipedia]

---

## 六、外部加密替代方案

除了兩種原生機制外，也可在網路層或代理層加入加密通道：

| 方案 | 層級 | 是否需要改動 NFS | 複雜度 | 效能 | 金鑰管理 |
|---|---|---|---|---|---|
| **Kerberos（`krb5p`）** | RPC／應用層 | 需設定 KDC、keytab、realm | 高 | 中等 | KDC 為基礎 |
| **TLS（RFC 9289）** | 傳輸層 | 無需修改協定，新增 `AUTH_TLS` flavor | 中等（憑證、`tlshd`） | 低（可硬體卸載） | X.509 PKI |
| **stunnel** | 傳輸層（代理） | 無（以代理包裝） | 低 | 低 | X.509 PKI |
| **IPsec** | 網路層 | 無 | 高 | 低至中等 | IKE／PKI |
| **VPN（WireGuard 等）** | 網路層 | 無 | 低至中等 | 低至中等 | VPN PSK／憑證 |

**IPsec** 在網路層加密兩臺主機間的所有 IP 流量，包括 NFS，與 NFS 版本無關，但需要 PKI 或預共享金鑰，運維與除錯相對複雜。

**VPN** 將 NFS 封裝於加密通道中，所有 NFS 版本無需修改即可運作；但 VPN 端點本身是額外的攻擊面，且可能遇到路由與 MTU 問題。

**stunnel** 在代理層以 TLS 包裝 NFS 的 TCP 連線，是先於 RFC 9289 的原生支援問世前的務實做法。有實測指出其效能損失「在明文速度的 5% 以內」[^linuxjournal]。

---

## 七、安全建議

綜合上述，實務上的建議如下：

1. **絕不將 NFS 直接暴露於網際網路**。TLDP 明確警告：

   > 「NFS 不是加密協定，同一實體網路上的任何人都可以嗅探流量並重組往來的資訊。」[^tldp]

   同一份文件也指出 portmapper「實在不應接受來自受信任區域網路之外的連線」[^tldp]。

2. **優先採用原生加密**：
   - 新部署且核心支援（Linux ≥ 6.5）時，優先使用 **RPC-over-TLS**（`xprtsec=tls` 或 `mtls`），因為它加密完整的 RPC 標頭與酬載，且效能較佳、可硬體卸載。
   - 需要跨機器使用者身分驗證與集中式身分管理時，使用 **Kerberos（`sec=krb5p`）**，或以 TLS 搭配 `krb5`／`krb5i` 兼顧身分與加密。

3. **無論是否加密，都應處理 `AUTH_SYS` 的身分偽造問題**。RFC 9289 提醒：TLS 只保護通道，通道內的 `AUTH_SYS` 仍可被客戶端偽造[^rfc9289]。因此建議在 `AUTH_SYS` 情境下啟用 **mTLS 相互認證**，或改用 Kerberos 進行使用者層級認證。

4. **遵循 CIS Benchmark 與 NIST 指引**：CIS Benchmark（RHEL 7 STIG v2.0.0，規則 2.2.24「Ensure NFS is configured to use RPCSEC_GSS」，對應 NIST SP 800-53 CM-6b）建議在 `/etc/fstab` 為每個 NFS 掛載點設定 `sec=` 選項且不得為 `sys`，範例為 `sec=krb5:krb5i:krb5p`[^cis]。

5. **注意 `no_root_squash` 風險**：TLDP 指出 `root_squash` 為預設值，會將客戶端 root 的請求對應為伺服器的 `nobody` 帳號：

   > 「若客戶端上 UID 為 0（即 root 的使用者 ID）的使用者嘗試存取（讀、寫、刪除）檔案系統，伺服器會以伺服器 'nobody' 帳號的 UID 取代之。這意味著客戶端的 root 使用者無法存取或變更僅有伺服器 root 能存取的檔案。」[^tldp]

   除非有非常好的理由，否則**不應關閉** `root_squash`。

6. **防火牆配置**：NFSv4 只需開放 TCP 2049；若必須使用 NFSv3，應固定 `mountd`、`statd`、`lockd` 等服務的連接埠，並限制來源網段[^rhel-fw] [^wikipedia]。

7. **防止降級攻擊**：RFC 9289 的機會式本質使 STRIPTLS 攻擊成為可能，建議以 DNSSEC TLSA 記錄或在客戶端政策中強制要求 TLS 來緩解[^rfc9289]。

---

## 八、結論

**NFS 的傳輸過程預設並不安全、也不加密。** 其預設的 `AUTH_SYS` 只是在明文封包中附帶一個可被任意偽造的 UID／GID，且完全不保護資料的機密性與完整性。要讓 NFS 傳輸具備加密與強認證，必須主動啟用下列機制之一：

- **`sec=krb5p`（RPCSEC_GSS + Kerberos）**：自 1999 年即存在的原生方案，提供完整認證、完整性與加密，但維運成本高。
- **RPC-over-TLS（RFC 9289，`xprtsec=tls`／`mtls`）**：2022 年制定的現代方案，以 TLS 1.3 加密整個 RPC 傳輸，效能佳、可硬體卸載，但只認證機器、不認證使用者。
- **外部方案（IPsec／VPN／stunnel）**：透明但非 NFS 原生。

簡言之：**「TLS 保護的是通道，不是使用者。」** 加密能防止竊聽與竄改，但唯有 Kerberos（或 mTLS 搭配後續的使用者層認證）才能真正解決 `AUTH_SYS` 長久以來的身分偽造問題。

---

## 參考文獻

[^rfc9289]: Myklebust, T., & Lever, C. (2022, September). *Towards Remote Procedure Call Encryption by Default* (RFC 9289). Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc9289

[^rfc9289app]: Myklebust, T., & Lever, C. (2022, September). *Towards Remote Procedure Call Encryption by Default* (RFC 9289), Appendix A. Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc9289

[^rfc5531]: Srinivasan, R. (2009, May). *RPC: Remote Procedure Call Protocol Specification Version 2* (RFC 5531). Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc5531

[^rfc2623]: Eisler, M., Chiu, A., & Ling, L. (1999, June). *NFS Version 2 and Version 3 Security Issues and the NFS Protocol's Use of RPCSEC_GSS and Kerberos V5* (RFC 2623). Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc2623

[^rfc7530]: Haynes, T., & Noveck, D. (Eds.). (2015, March). *Network File System (NFS) Version 4 Protocol* (RFC 7530). Internet Engineering Task Force. Retrieved 2026-12-12, from https://www.rfc-editor.org/rfc/rfc7530

[^nfs5]: Arch Linux. (n.d.). *nfs(5) — Linux manual page*. Retrieved 2026-12-12, from https://man.archlinux.org/man/nfs.5

[^arch-krb]: Arch Linux. (n.d.). *NFS/Kerberos*. ArchWiki. Retrieved 2026-12-12, from https://wiki.archlinux.org/title/NFS/Kerberos

[^arch-nfs]: Arch Linux. (n.d.). *NFS*. ArchWiki. Retrieved 2026-12-12, from https://wiki.archlinux.org/title/NFS

[^oracle-zfs]: Oracle. (n.d.). *NFS authentication and encryption options*. Oracle ZFS Storage Appliance Security Guide. Retrieved 2026-12-12, from https://docs.oracle.com/cd/E37831_01/html/E41348/makehtml-id-19.html

[^opscode]: Opscode. (2024). *NFSv3: Open says me, no sesame required — identity spoofing in AUTH_SYS*. Retrieved 2026-12-12, from https://opscode.io/posts/nfsv3-authsys-identity-spoofing/

[^tldp]: The Linux Documentation Project. (n.d.). *Security and NFS*. NFS-HOWTO. Retrieved 2026-12-12, from https://tldp.org/HOWTO/NFS-HOWTO/security.html

[^wikipedia]: Wikipedia. (n.d.). *Network File System*. Retrieved 2026-12-12, from https://en.wikipedia.org/wiki/Network_File_System

[^cis]: Tenable. (n.d.). *Ensure NFS is configured to use RPCSEC_GSS* (CIS Red Hat Enterprise Linux 7 STIG v2.0.0, Rule 2.2.24). Retrieved 2026-12-12, from https://www.tenable.com/audits/items/CIS_Red_Hat_EL7_STIG_v2.0.0_STIG.audit

[^rhel-fw]: Red Hat. (n.d.). *NFS firewall configuration*. Red Hat Enterprise Linux 6 Security Guide. Retrieved 2026-12-12, from https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/security_guide/sect-security_guide-securing_nfs-nfs_firewall_configuration

[^ktls-utils]: Oracle. (n.d.). *ktls-utils*. GitHub. Retrieved 2026-12-12, from https://github.com/oracle/ktls-utils

[^tlshd]: Debian. (n.d.). *tlshd(8) — Linux manual page*. Retrieved 2026-12-12, from https://manpages.debian.org/testing/ktls-utils/tlshd.8.en.html

[^netapp]: NetApp. (n.d.). *NFS over TLS interoperability and limits*. ONTAP Technical Reports. Retrieved 2026-12-12, from https://docs.netapp.com/us-en/ontap-technical-reports/nfs-tls/nfs-tls-reference.html

[^linuxjournal]: Linux Journal. (2018, August). *Encrypting NFSv4 with stunnel TLS*. Retrieved 2026-12-12, from https://www.linuxjournal.com/content/encrypting-nfsv4-stunnel-tls

[^repology]: Repology. (n.d.). *ktls-utils package versions across repositories*. Retrieved 2026-12-12, from https://repology.org/project/ktls-utils/versions
