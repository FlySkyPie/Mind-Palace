# HashiCorp Vault 與 HSM（硬體安全模組）比較研究

## 摘要

HashiCorp Vault 與 HSM（Hardware Security Module，硬體安全模組）常被拿來相提並論，但兩者在本質上並非互相取代的競品，而是位於不同抽象層次、可互補協同運作的技術。Vault 是一套**軟體層級的機密管理平台**，負責集中保管、動態產生、輪替與稽核各種機密（密碼、API 金鑰、憑證、加密金鑰）；HSM 則是**硬體層級的密碼學裝置**，以抗竄改的實體邊界保護金鑰，並在裝置內部完成密碼學運算[^vault-what][^hsm-nist]。兩者最經典的結合方式，是讓 HSM 作為 Vault 的「解封（seal）」機制，以硬體包裹 Vault 的根金鑰，達成自動解封與 FIPS 140 合規[^vault-hsm]。

本報告將從定義、架構角色、金鑰保護方式、合規認證、整合方式與適用情境等面向，系統性比較兩者，並說明在何種情境下應單獨使用其中一方、或同時部署。

---

## 一、什麼是 HashiCorp Vault

HashiCorp Vault 是一套以身份為基礎（identity-based）的機密管理與資料保護平台，適合部署於地端、雲端與混合環境，用於集中管理密碼、API 金鑰、憑證與加密金鑰[^vault-what]。它主要解決「機密散落（secret sprawl）」問題，也就是靜態、長生命週期憑證四處散布於基礎設施各處的風險。

Vault 的核心能力包括[^vault-what]：

- **集中式機密儲存與存取**：作為所有敏感憑證的單一來源。
- **動態機密（dynamic secrets）**：依需求即時產生短生命週期憑證，降低外洩風險。
- **加密即服務（encryption as a service）**：透過 Transit 機密引擎，應用程式可將密碼學運算委外給 Vault。
- **身份導向存取控制**：每次請求皆需通過驗證與授權（ACL 政策）。
- **完整稽核**：記錄每一次驗證與授權事件，無論成功或失敗。

### 架構分層

根據官方架構文件，Vault 由下列分層構成[^vault-arch]：

1. **儲存後端（Storage Backend）**：持久化資料，支援整合式 Raft 儲存、檔案系統、外部系統（如 S3、Consul、MySQL）等。
2. **屏障層（The Barrier）**：在資料寫入儲存前加密，在讀取時解密。儲存後端被視為**不可信任**。
3. **解封機制（Seal/Unseal）**：Vault 啟動時處於「已封存（sealed）」狀態，需取得根金鑰才能解密資料。
4. **核心（Core）**：請求路由器，管理驗證、授權、稽核與機密引擎路由。
5. **驗證方法（Auth Methods）**：處理身份驗證（掛載於 `auth/`）。
6. **機密引擎（Secrets Engines）**：儲存、產生或加密資料。
7. **稽核裝置（Audit Devices）**：記錄所有請求和回應。

### 動態機密與租約

動態機密由 Vault 依需求產生、短生命週期且自動撤銷。每個動態機密都帶有**租約（lease）**，包含 TTL 與 lease ID。租約可續約（renew）或撤銷（revoke），並支援前綴式批次撤銷（如 `vault lease revoke -prefix aws/`）[^vault-lease]。

### 解封與自動解封

Vault 的金鑰階層為：資料以**加密金鑰**加密，加密金鑰以**根金鑰**加密，根金鑰再以**解封金鑰**加密。預設的 **Shamir 解封**會將解封金鑰以 Shamir 秘密分享拆成 N 份，需達到門檻 T 份才能重建[^vault-seal]。

**自動解封（auto-unseal）** 則將保護解封金鑰的責任，從人工操作委派給受信任的外部服務（雲端 KMS 或 HSM）。啟動時 Vault 會聯絡該服務以自動解密根金鑰，無需人工介入。此時 Vault 改為產生**復原金鑰（recovery keys）**，用於 `generate-root` 等特權操作[^vault-seal]。

> 注意：若底層自動解封機制（例如雲端 KMS 金鑰）永久遺失，即使有備份，Vault 叢集也**無法復原**[^vault-seal]。

---

## 二、什麼是 HSM（硬體安全模組）

HSM 是一種專用的、抗竄改的實體運算裝置，用於保護與管理密碼學金鑰，並完全在受保護的硬體邊界內執行密碼學運算。NIST SP 800-57 Part 2 Rev.1 定義其為[^hsm-nist]：

> 「一種實體運算裝置，用於保護與管理密碼學金鑰並提供密碼學處理。HSM 即為或包含一個密碼學模組。」

NIST SP 1800-16B 則進一步描述為「提供防竄改痕跡（tamper-evident）與抗入侵（intrusion-resistant）的金鑰與機密保護，以及密碼學處理」[^hsm-nist]。HSM 內含一個或多個安全密碼處理器晶片，設計上確保私鑰**永不**以明文形式離開受保護的硬體環境。

### 核心目的

HSM 為組織最敏感的密碼學資產提供「受信任的信任根（trusted root of security）」，具體包括[^hsm-nist][^hsm-wiki]：

1. **安全金鑰產生**：使用硬體隨機數產生器（RNG）即時產生高強度金鑰。
2. **安全金鑰儲存**：金鑰儲存於硬體邊界內，而非軟體記憶體或磁碟。
3. **安全密碼學運算**：所有簽章、加解密皆在 HSM 內完成，私鑰不暴露給主機作業系統。
4. **金鑰生命週期管理**：產生、輪替、備份與安全刪除。
5. **存取控制**：多人授權（分割知識 split knowledge）、角色型存取與稽核記錄。

### FIPS 140 驗證

FIPS 140 是 NIST 維護的美國聯邦標準，規範密碼學模組的安全要求。多數銷售至受監管產業的 HSM 都具備 FIPS 140 認證。其安全等級分為四級[^fips140-3]：

| 等級 | 說明 |
|------|------|
| **Level 1** | 生產級要求；純軟體模組亦可符合，無實體安全要求。 |
| **Level 2** | 增加防竄改塗層或封條、角色型驗證與有限實體安全。 |
| **Level 3** | 抗竄改外殼、身份型驗證、關鍵參數 I/O 埠的實體或邏輯隔離，以及偵測到竄改時自動金鑰歸零（zeroization）。**商業 HSM 最常見的等級。** |
| **Level 4** | 最高等級。具竄改反應式封套，任何入侵嘗試即歸零金鑰；含環境失效保護（溫度、電壓）與多因子驗證。 |

FIPS 140-3 於 2019-03-22 通過，取代 FIPS 140-2。重要變更包括：對齊 ISO/IEC 19790:2012、將 Critical Security Parameters（CSPs）更名為 Sensitive Security Parameters（SSPs）、Level 4 要求多因子身份驗證，並新增非侵入式攻擊緩解（側通道）與降級運作模式要求。**關鍵期限**：2026-09-21 之後，所有仍有效的 FIPS 140-2 憑證將移入歷史清單，且後量子密碼演算法（ML-KEM/FIPS 203、ML-DSA/FIPS 204、SLH-DSA/FIPS 205）僅能在 FIPS 140-3 下取得驗證[^fips140-3]。

### PKCS#11 介面

PKCS#11（又稱 Cryptoki）是一套標準化、廠商中立的 API，最初由 RSA Security 開發，現由 OASIS 維護（目前為 3.x 版）。它定義應用程式與密碼學權杖（如 HSM、智慧卡）互動的 C 語言介面[^pkcs11-oasis]。

核心概念包括[^pkcs11-oasis]：

- **Slot（插槽）**：概念上的讀取器或連接點（實體讀取器或邏輯 HSM 分割區）。
- **Token（權杖）**：插槽中的實際密碼學裝置或邏輯分割區，持有金鑰與憑證。
- **Session（工作階段）**：對權杖的已驗證連線。
- **Object（物件）**：工作階段中儲存或引用的金鑰、憑證或資料項。

典型工作流程為：載入廠商 PKCS#11 函式庫 → `C_Initialize` → 列舉 slot/token → `C_OpenSession` → `C_Login` → 執行 `C_GenerateKeyPair`、`C_Sign`、`C_Encrypt` 等 → `C_CloseSession` → `C_Finalize`[^pkcs11-enc]。PKCS#11 的價值在於抽象化廠商硬體細節，使應用程式可在 Thales Luna、Entrust nShield、Utimaco 等品牌間切換，避免廠商鎖定。

### 抗竄改機制

HSM 採用三層實體安全策略[^hsm-nist][^hsm-wiki]：

1. **防竄改痕跡（tamper evidence）**：可見的竄改跡象，加上記錄與告警。
2. **抗竄改（tamper resistance）**：外殼難以在無特殊工具下被突破，竄改常導致裝置無法運作。
3. **竄改反應（tamper responsiveness）**：偵測到入侵（鑽孔、溫度/電壓異常、開殼）時，立即**歸零（zeroize）** 所有內部金鑰。

典型 FIPS 140 Level 3 HSM 採用：硬化灌注外殼、覆蓋內部的防竄改網格或開關、密碼處理器晶片的環氧封裝、主動環境監控，以及偵測到竄改即自我抹除的電池備援揮發性記憶體。

### 常見應用場景

HSM 的典型應用包括[^hsm-wiki][^hsm-fortinet]：

- **PKI／憑證授權中心（CA）**：保護 CA 根金鑰與簽發金鑰，並以多人「金鑰儀式」控制。
- **支付／金融（Payment HSM）**：PIN 驗證、EMV 交易處理、CVV 產生、支付網路金鑰交換，符合 PCI HSM、PCI DSS 標準。
- **SSL/TLS 加速**：將 CPU 密集的非對稱 RSA/ECC 運算自網頁伺服器卸載。
- **DNSSEC**：頂級網域（TLD）註冊機構存放並簽署 ZSK/KSK 金鑰。
- **程式碼簽章（code signing）**：保護軟體二進位檔簽署私鑰。
- **資料庫加密（TDE）**：管理 Oracle、SQL Server 等的主金鑰。
- **區塊鏈／加密貨幣**：保護簽署交易之私鑰，實現硬體級資產託管。
- **車用（Automotive）**：現代車輛於 ECU 內嵌 HSM，作為安全開機與車內通訊的硬體信任根。

---

## 三、核心比較

### 定位與角色

| 面向 | HashiCorp Vault | HSM |
|------|-----------------|-----|
| **本質** | 軟體機密管理平台 | 專用硬體（或 FIPS 認證雲服務）密碼學裝置 |
| **主要角色** | 機密生命週期管理、政策型存取控制、動態機密產生、稽核、租約管理 | 抗竄改金鑰保管、硬體加速加解密/簽章、真隨機數產生 |
| **金鑰儲存** | 於儲存後端加密靜態存放（根金鑰可由 HSM 保護） | 直接儲存於 HSM 內部，明文金鑰永不離開裝置 |
| **認證** | **搭配 HSM 時**（透過 Seal Wrap）符合 FIPS 140-2/3 | 通常作為硬體裝置取得 FIPS 140-2/3 Level 2/3/4 認證 |
| **熵來源** | 作業系統系統熵 | 硬體真隨機數產生器（TRNG），符合 NIST SP 800-90B |
| **擴展方式** | 隨伺服器容量擴展，支援多雲/混合 | 獨立設備、PCIe 卡或雲端服務，支援 HA 叢集/容錯 |

### HSM 與軟體式金鑰管理之差異

| 面向 | HSM（硬體） | 軟體式金鑰管理 |
|------|-------------|----------------|
| **金鑰隔離** | 明文金鑰永不離開硬體，與主機 OS 隔離 | 金鑰存於 OS 記憶體/磁碟，易受 OS 層入侵、惡意程式、記憶體掃描影響 |
| **防竄改** | 實體竄改偵測與自動金鑰歸零 | 無實體保護，僅靠軟體存取控制 |
| **認證** | 可達 FIPS 140-2/3 Level 3–4、Common Criteria EAL4+ | 軟體模組通常僅達 FIPS 140-2/3 Level 1 |
| **效能** | 硬體加速密碼學（尤是非對稱運算），卸載主機 CPU | 使用主機 CPU，效能取決於 CPU 能力 |
| **金鑰產生** | 硬體 TRNG，具 NIST 認證熵源 | 依賴 OS 熵源，可能較弱或可預測 |
| **成本** | 前置成本較高（設備約 5,000–100,000 美元以上）；雲端 HSM 為訂閱制 | 低/無硬體成本；多內含於 OS 或為開源 |
| **適用情境** | 高價值金鑰、受監管產業（金融、政府、醫療）、PKI CA | 開發/測試、低風險環境、預算受限部署 |

---

## 四、兩者如何協同運作

Vault 具備原生的 HSM 整合能力（屬 **Vault Enterprise** 功能），透過 PKCS#11 介面將 HSM 作為 Vault 的「解封」機制，也就是 Vault 自身根金鑰的信任根[^vault-hsm]。整合重點如下：

```mermaid
flowchart TB
    subgraph NoHSM["未搭配 HSM（Shamir 解封）"]
        V1[Vault] --> S1[Shamir 秘密分享]
        S1 --> K1[人工輸入解封金鑰份額]
    end
    subgraph WithHSM["搭配 HSM（PKCS#11，自動解封）"]
        V2[Vault] --> H[HSM 硬體]
        H --> R1[根金鑰由 HSM 包裹]
        H --> R2[CSP 由 HSM 進行 Seal Wrap]
        H --> R3[熵來自 HSM TRNG]
    end
```

1. **根金鑰包裹（Root Key Wrapping）**：Vault 的根金鑰改由 HSM 加密，而非拆成 Shamir 份額。官方文件指出：「Vault 透過將根金鑰傳入 HSM 進行加密來保護根金鑰，而非拆成金鑰份額。」[^vault-hsm]
2. **自動解封（Automatic Unsealing）**：啟動時 Vault 向 HSM 請求解密根金鑰，無需人工輸入。[^vault-seal]
3. **Seal Wrapping（FIPS KeyStorage）**：Vault 內的關鍵安全參數（CSPs）——如 PKI 簽發金鑰、LDAP 設定、Transit 金鑰、KMIP CA 金鑰等——會額外獲得 HSM 的一層加密。官方說明此舉「增加額外保護，並在部分合規與監管環境（含 FIPS 140-2/3 環境）中相當有用。」[^vault-sealwrap]
4. **熵增強（Entropy Augmentation）**：Vault 可從 HSM 的硬體 TRNG 取樣，補充系統熵，用於產生根金鑰、復原金鑰、TLS 私鑰、root token、Transit 引擎金鑰等。官方指出：「Vault 使用的系統熵在大多數威脅模型下已綽綽有餘，但在某些情境下，來自硬體隨機數產生器的額外熵是可取的。」[^vault-entropy]
5. **Seal 高可用（Seal HA）**：Vault Enterprise 可設定最多三個 HSM/KMS 解封機制，容忍單一解封裝置失效。[^vault-seal]

### Vault OSS 與 Vault Enterprise 的 HSM 支援差異

**HSM/PKCS#11 支援僅限 Vault Enterprise，開源（Community）版不提供。** 官方 PKCS#11 解封設定頁明確指出：「PKCS11 的自動解封與 Seal Wrapping 需要 Vault Enterprise。」[^vault-pkcs11] Vault OSS 僅能以 Shamir 秘密分享作為解封機制，沒有 `seal "pkcs11"` 區塊，也不支援 HSM 自動解封。

| 功能 | Vault OSS（Community） | Vault Enterprise |
|------|------------------------|------------------|
| **預設解封** | Shamir 秘密分享（拆分根金鑰，人工解封） | 可用 HSM（PKCS#11）、雲端 KMS 或 transit 解封以**自動解封** |
| **HSM/PKCS#11 支援** | 不提供 | 完整支援（`seal "pkcs11"` 區塊） |
| **自動解封** | 不提供（人工以金鑰份額解封） | 支援（根金鑰由 HSM 包裹，存放於儲存後端） |
| **根金鑰保護** | 以 Shamir 拆成 N 份，需達門檻才可重建 | 由 HSM 加密，無需拆分 |
| **解封金鑰 vs 復原金鑰** | 單一組解封金鑰，兼作解封與復原操作 | **兩組獨立**：解封金鑰（HSM 自動解封用）與**復原金鑰**（供 `generate-root` 等人工監督操作） |
| **Seal Wrapping** | 不提供 | 支援（對 CSPs 加一層符合 FIPS 140-2/3 的加密） |
| **熵增強** | 不提供 | 支援（自 HSM 硬體 TRNG 取樣熵） |
| **受管金鑰（Managed Keys）** | 不提供 | 支援（將私鑰運算委派給外部 KMS/HSM） |
| **Seal HA** | 不提供 | 支援（最多設定 3 個自動解封機制） |

*資料來源：[^vault-hsm][^vault-pkcs11][^vault-sealwrap][^vault-entropy][^vault-managed]*

### 受管金鑰（Managed Keys）

受管金鑰是 Vault Enterprise（或 HCP Vault Dedicated）功能，提供中央抽象層，讓 Vault 機密引擎將**私鑰運算委派給外部 KMS/HSM**，而非在 Vault 內部處理金鑰材料[^vault-managed]。支援的後端包括 PKCS#11（HSM）、AWS KMS、Azure Key Vault、Google Cloud KMS，支援的機密引擎包括 PKI、Transit 與 SSH。

---

## 五、Vault 驗證過的 HSM 合作廠商

HashiCorp 官方列出了經其驗證可與 Vault 整合的 HSM 廠商與產品[^vault-partners]：

| 廠商 | 產品 | 最低 Vault 版本 |
|------|------|----------------|
| Atos | Trustway Proteccio HSM | 1.9+ |
| Entrust | nShield HSM | 1.3+ |
| Fortanix | FX2200 Series | 0.10+ |
| FutureX | Vectera Plus、KMES Series 3 | 1.5+ |
| IBM | IBM Z（Linux on mainframe，s390x）、LinuxONE | 1.19+ |
| Marvell | Cavium HSM | 1.11+ |
| Securosys | SA Primus HSM | 1.7+ |
| Thales | Luna HSM、Luna TCT HSM | 1.4+ |
| Thales | CipherTrust Manager | 1.7+ |
| Utimaco | HSM | 1.4+ |
| Yubico | YubiHSM 2 | 1.17.2+ |
| （雲端） | AWS KMS、GCP Cloud KMS、Azure Key Vault、OCI KMS、AliCloud KMS | 依各廠商而異 |

各廠商對 Auto Unseal、Entropy Augmentation、Seal Wrapping、Managed Keys 的支援程度不同；例如 Managed Keys 由 Atos、AWS、Entrust、FutureX、IBM、Marvell、Google、Microsoft、Thales（Luna）、Utimaco、Yubico 支援，但 AliCloud、Fortanix、Oracle、Securosys 等則不支援[^vault-partners]。

### 平台與已知限制

- **平台限制**：HSM 支援目前**僅限 linux/amd64** 平台[^vault-hsm]。
- **軟體需求**：需 PKCS#11 相容的整合函式庫（目標 PKCS#11 2.2+ 版），且需安裝對應架構的 GNU libltdl 函式庫[^vault-pkcs11]。
- **金鑰不可匯出**：若由 Vault 產生金鑰，會標記為不可匯出（`CKA_EXTRACTABLE = false`）；若備份策略需要可匯出金鑰，須自行於 Vault 外部產生[^vault-pkcs11]。
- **HMAC 機制**：僅支援 `CKM_SHA256_HMAC`（0x0251）[^vault-pkcs11]。
- **加密機制**（依優先序）：`CKM_AES_GCM`（0x1087）、`CKM_RSA_PKCS_OAEP`（0x0009，優於 RSA PKCS）、`CKM_RSA_PKCS`（0x0001，較不安全）等[^vault-pkcs11]。
- **Seal Wrapping 預設啟用**：Vault Enterprise 中 Seal Wrapping 預設啟用，因此 HSM/KMS 服務在執行期（不僅解封時）都必須可用[^vault-sealwrap]。

---

## 六、使用時機建議

### 單獨使用 Vault（Shamir 解封）

適合需要[^vault-what][^vault-seal]：

- 動態機密（短生命週期、自動輪替的資料庫密碼、雲端憑證）。
- 跨多應用程式的集中式機密生命週期管理。
- 細緻 ACL 的政策型存取控制、稽核與租約管理。
- 多雲或混合環境。
- 且不需 FIPS 140-2/140-3 合規。

### 單獨使用 HSM

適合需要[^hsm-nist][^hsm-wiki]：

- 抗竄改的硬體金鑰保管（FIPS 140-2/3 Level 3+）。
- 極高吞吐量的硬體加速密碼學運算。
- 專用於程式碼簽章、憑證授權中心根金鑰或支付 HSM 工作負載。
- 合規要求金鑰永不離開專用硬體。

### 同時使用 Vault + HSM

適合需要[^vault-hsm][^vault-sealwrap]：

- 軟體層級的 FIPS 140-2/3 合規。HashiCorp 指出其提供「由 Leidos 認證、符合 FIPS 140-2/3 Key Storage 與 Key Transport 指令」，並可達到「等同 HSM 的 FIPS 安全等級」——「若在 HSM 上使用 Level 3 硬體加密，Vault 將使用 FIPS 140-3 Level 3 密碼學」。
- 高安全性受監管環境（PCI-DSS、HIPAA、DoD、NATO）。
- 無需人工金鑰拆分儀式的自動解封。
- 以 FIPS 驗證硬體作為信任根的統一機密管理平台。
- 具稽核級保證，確保關鍵安全參數以符合 NIST 的硬體熵產生。

```mermaid
flowchart LR
    Q1{需要動態機密、<br/>集中管理、稽核？} -->|是| Q2{需要 FIPS 140<br/>合規或硬體信任根？}
    Q1 -->|否| HSMONLY[單獨使用 HSM]
    Q2 -->|是| BOTH[Vault + HSM 協同]
    Q2 -->|否| VAULTONLY[單獨使用 Vault]
```

---

## 七、結論

Vault 與 HSM **並非互相取代，而是互補**。Vault 是機密生命週期管理與動態憑證的軟體控制平面，長於政策、稽核、租約與多雲整合；HSM 則是抗竄改的硬體密碼學信任根，長於金鑰隔離、硬體熵與 FIPS 高等級認證。最務實的架構，是讓 HSM 作為 Vault 的解封機制（Vault Enterprise 的 PKCS#11 整合），以硬體包裹根金鑰、對關鍵安全參數進行 Seal Wrapping，並自 HSM 的 TRNG 取樣熵。如此一來，Vault 獲得硬體級的信任根與 FIPS 合規能力，而 HSM 則成為整個機密管理體系中守護最底層金鑰的硬體堡壘。

組織若運作於受監管產業、需處理高價值金鑰，或需 FIPS 140 合規，建議採用 Vault + HSM 的組合；若僅需動態機密與集中管理且無合規硬性要求，單獨使用 Vault 即可；若工作負載本質為專用硬體密碼學（如支付 HSM、CA 根金鑰），則單獨使用 HSM 更為恰當。

---

## 參考文獻

[^vault-what]: HashiCorp. (n.d.). *What is Vault?* Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/what-is-vault

[^vault-arch]: HashiCorp. (n.d.). *Vault architecture*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/internals/architecture

[^vault-lease]: HashiCorp. (n.d.). *Lease, renew, and revoke*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/concepts/lease

[^vault-seal]: HashiCorp. (n.d.). *Seal/unseal*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/concepts/seal

[^vault-hsm]: HashiCorp. (n.d.). *HSM support overview*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/enterprise/hsm

[^vault-pkcs11]: HashiCorp. (n.d.). *PKCS#11 seal configuration*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/configuration/seal/pkcs11

[^vault-sealwrap]: HashiCorp. (n.d.). *Seal wrap*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/enterprise/sealwrap

[^vault-entropy]: HashiCorp. (n.d.). *Entropy augmentation*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/enterprise/entropy-augmentation

[^vault-managed]: HashiCorp. (n.d.). *Managed keys*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/enterprise/managed-keys

[^vault-partners]: HashiCorp. (n.d.). *Verified HSM partners*. Retrieved 2026-12-11, from https://developer.hashicorp.com/vault/docs/partners/hsm

[^hsm-nist]: National Institute of Standards and Technology. (n.d.). *Hardware security module (HSM)*. In *Computer Security Resource Center glossary*. Retrieved 2026-12-11, from https://csrc.nist.gov/glossary/term/Hardware_Security_Module_HSM

[^hsm-wiki]: Wikipedia. (n.d.). *Hardware security module*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Hardware_security_module

[^hsm-fortinet]: Fortinet. (n.d.). *What is a hardware security module (HSM)?* Retrieved 2026-12-11, from https://www.fortinet.com/resources/cyberglossary/hardware-security-module

[^fips140-3]: National Institute of Standards and Technology. (2019). *Security requirements for cryptographic modules* (FIPS PUB 140-3). Retrieved 2026-12-11, from https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf

[^pkcs11-oasis]: OASIS. (n.d.). *PKCS #11 base specification v2.40*. Retrieved 2026-12-11, from https://docs.oasis-open.org/pkcs11/pkcs11-base/v2.40/os/pkcs11-base-v2.40-os.html

[^pkcs11-enc]: Encryption Consulting. (n.d.). *PKCS#11 explained*. Retrieved 2026-12-11, from https://www.encryptionconsulting.com/education-center/pkcs11/
