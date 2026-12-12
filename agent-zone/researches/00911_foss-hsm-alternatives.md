# 自由開源軟體 (FOSS) 的 HSM(Hardware Security Module)替代方案研究

## 摘要

本文探討硬體安全模組 (HSM, Hardware Security Module) 的自由開源軟體 (FOSS, Free and Open-Source Software) 替代方案。研究將候選方案分為兩大類:(1) 純軟體實作的 PKCS#11 軟體權杖 (software token / soft HSM);(2) 開放硬體或開放韌體的實體裝置。核心結論是:**目前並不存在一台同時「完全開源、價格親民、且具備 FIPS 140-3 Level 3 硬體防竄改驗證」的實體 HSM**。實務上,絕大多數 FOSS 使用者的需求會落到兩個端點:以 SoftHSMv2 或 Kryoptic 作為開發與測試的軟體權杖,或以 Nitrokey NetHSM 作為可負擔的網路型開源 HSM 裝置。若需要符合法規級別的硬體防竄改保護,現階段仍須仰賴商業產品 (如 YubiHSM 2、AWS CloudHSM、Thales、Utimaco 等)。

需要特別強調一項常見誤解:**Nitrokey HSM 2 的硬體設計是開放的 (OSHwA),但其韌體 (執行於 NXP JCOP 安全元件上的 SmartCard-HSM JavaCard applet) 是 CardContact 公司的商業專有軟體,並非開源**[^nkhsm2fw]。相對地,Nitrokey NetHSM 的系統軟體才是真正以 EUPL-1.2 釋出的開源專案[^nethsml].

---

## 1. 背景:什麼是 HSM

### 1.1 定義與核心功能

硬體安全模組 (HSM) 是一種實體運算裝置,用於保護與管理密鑰 (尤其是高價值的數位金鑰),並執行加密、解密、數位簽章與強式驗證等密碼學運算。HSM 通常以介面卡 (如 PCIe) 或可直接連接電腦/網路伺服器的外部裝置形式存在,內部含有一或多個專為保護密碼學材料而設計的安全密碼處理器 (secure cryptoprocessor)[^hsms].

其生命週期核心功能包括[^hsms]:

- 裝置上安全產生密鑰
- 安全儲存密鑰 (尤其頂層的 master key)
- 密鑰管理 (備份、包裝、分發)
- 在不將私鑰暴露給主機系統的前提下執行密碼學運算
- 裝置上安全銷毀密碼學材料

### 1.2 防竄改 (Tamper Resistance)

HSM 透過多層實體與邏輯機制防護[^hsms]:

| 機制 | 說明 |
| --- | --- |
| 防竄改痕跡 (tamper evidence) | 以封條、塗層等留下可見的入侵證據,並記錄告警 |
| 防竄改能力 (tamper resistance) | 實體結構使入侵難以在不使裝置失效的前提下完成 |
| 防竄改反應 (tamper responsiveness) | 偵測到入侵 (外殼開啟、鑽孔、極端溫濕度/電壓) 時,立即「歸零」(zeroization),刪除所有明文的密碼學金鑰與關鍵安全參數,使其無法復原 |
| 安全密碼處理器 | 專用安全晶片,防止匯流排探測與側通道攻擊 |
| 安全外殼 | 於 FIPS Level 3/4 等級下,外殼各面均具防竄改偵測/反應電路 |

### 1.3 FIPS 140 驗證等級

美國國家標準暨技術研究院 (NIST) 制定的 FIPS 140 系列定義了密碼模組的安全要求。FIPS 140-2 於 2001 年 5 月 25 日發布;FIPS 140-3 於 2019 年 3 月 22 日核准、2019 年 9 月 22 日生效,並取代 FIPS 140-2[^fips1403].兩者皆定義四個逐級提高的安全等級[^fips1402]:

- **Level 1**:僅基本要求,除生產級元件外無特定實體安全機制。
- **Level 2**:加入防竄改痕跡 (塗層、封條)、可撬開式鎖,並要求角色式驗證。
- **Level 3**:具備防竄改偵測/反應電路 (開啟外蓋即歸零)、強化外殼、身分式驗證,以及關鍵 I/O 埠的實體/邏輯隔離。**多數通過 FIPS 驗證的 HSM 屬於此級**。
- **Level 4**:最完整包覆,任何方向的穿透都極可能被偵測並立即歸零,並防護電壓、溫度等環境波動,適用於實體上不受保護的環境。

### 1.4 PKCS#11 (Cryptoki)

PKCS #11 (又稱 Cryptoki,cryptographic token interface) 是定義應用程式與密碼學權杖 (HSM、智慧卡等) 之間 C 語言介面的標準。由 RSA Security 於 1994 年提出、1995 年發布 v1.0,自 2013 年起由 OASIS 維護。當前版本為 PKCS #11 v3.1 (2023 年 7 月核准)[^pkcs11].此 API 定義了常見物件類型 (RSA 金鑰、X.509 憑證、EC 金鑰等) 與其建立/使用/修改/刪除的函式,以及簽章、驗證、加解密、金鑰衍生與隨機數產生等機制。多數憑證授權中心 (CA) 軟體與 OpenSSL、Mozilla Firefox 皆透過 PKCS#11 存取 HSM[^pkcs11].

### 1.5 HSM vs. TPM vs. 安全元件 vs. 軟體 HSM

| 特性 | HSM | TPM | 安全元件 (SE, Secure Element) | 軟體 HSM |
| --- | --- | --- | --- | --- |
| 定義 | 專用實體裝置,保護高價值金鑰 | 整合於主機板的標準化安全密碼處理器 (ISO/IEC 11889) | 內嵌於行動/IoT 裝置的防竄改晶片 | 純軟體實作,模擬 HSM API |
| 標準 | FIPS 140-2/3、Common Criteria | TCG TPM 1.2/2.0 | GlobalPlatform、CC PP 0084 | 無 (專有或開源) |
| 主要用途 | PKI/CA 簽章、程式碼簽章、TLS 金鑰、支付交易、DNSSEC | 平台完整性驗證 (measured boot)、磁碟加密金鑰 | 行動支付、SIM 驗證、IoT 身分 | 開發、測試、低安全需求環境 |
| 金鑰保護 | Level 3/4 具防竄改反應式歸零 | 防竄改,金鑰繫結 PCR 值 | 防竄改硬體,applet 隔離 | 僅作業系統檔案權限與加密 |
| 效能 | 高 (每秒 1 至 10,000 次 RSA 運算) | 中等 (為開機流程最佳化) | 低 (為不頻繁的小型運算最佳化) | 取決於主機 CPU,無非對稱硬體加速 |
| 攻擊面 | 極低,專為實體敵對環境設計 | 低,為防竄改主機板整合設計 | 低,為行動/IoT 實體威脅設計 | 高,與底層作業系統相同 |

TPM 是數美元等級的商品化晶片,幾乎所有現代 PC 皆內建 (Windows 11 要求 TPM 2.0);安全元件更小、更便宜,2010 至 2021 年間出貨超過 960 億顆[^se_tpm]。軟體 HSM 則提供與 PKCS#11 相容的介面,但缺乏實體防竄改能力,僅適用於開發、測試或低安全需求環境[^hsms].

---

## 2. FOSS 替代方案的分類

```mermaid
graph TD
    A[FOSS HSM 替代方案] --> B[軟體 HSM<br/>PKCS#11 軟體權杖]
    A --> C[實體裝置<br/>開放硬體/開放韌體]
    B --> B1[SoftHSMv2<br/>C++, BSD-2]
    B --> B2[Kryoptic<br/>Rust, Apache-2.0]
    B --> B3[NSS softoken<br/>C, MPL-2.0]
    B --> B4[OpenCryptoki<br/>C, CPL-1.0]
    B --> B5[wolfHSM / wolfPKCS11<br/>C, GPL-3.0]
    B --> B6[p11-kit<br/>中介層, BSD-3]
    C --> C1[完全開放<br/>NetHSM, TKey, CanoKey, Solo 2, OpenSK]
    C --> C2[部分開放<br/>Nitrokey HSM 2 僅硬體開放]
    C --> C3[僅 SDK 開放<br/>YubiHSM 2]
```

> 分類軸線:左支為「無實體防竄改、但完全 FOSS 可自建」的軟體權杖;右支為「具實體防竄改、但開放程度各異」的實體裝置。

---

## 3. 軟體 HSM(PKCS#11 Soft Token)

軟體 HSM 是以一般用途硬體執行、對外提供 PKCS#11 介面的程式,無實體防竄改能力,適合開發、測試、CI/CD,以及在威脅模型可接受時作為低成本的正式部署。

### 3.1 SoftHSMv2

SoftHSMv2 是可透過 PKCS#11 介面存取的密碼學儲存之軟體實作,原為 OpenDNSSEC 專案的一部分,後獨立為專案。以 Botan 或 OpenSSL 作為密碼學後端,支援 RSA、ECC、EdDSA、GOST,以及後量子演算法 (ML-DSA、SLH-DSA、ML-KEM),金鑰以 SQLite 檔案儲存[^softhsm].授權為 BSD-2-Clause,GitHub 約 1,100 顆星[^softhsm].其金鑰保護方式為:以使用者 PIN 經 KDF 衍生 AES-256 主密鑰,另為每個 token 產生隨機 AES token key 加密敏感屬性,token key 再以主密鑰加密後存於 `token.object`,採 AES-256-CBC[^softhsmcrypto].需注意 SoftHSMv2 **本身並未取得 FIPS 驗證**,其 `FIPS-NOTES.md` 僅說明如何改用支援 FIPS 的 OpenSSL 後端[^softhsmfips].它是目前最普及、文件最完整的開發/測試用軟體權杖。

### 3.2 Kryoptic

Kryoptic 是 Red Hat 旗下 latchset 組織開發、以 Rust 撰寫的 PKCS#11 軟體權杖,為記憶體安全語言下的現代替代方案。以系統 OpenSSL 為後端 (亦可靜態內嵌),實作 PKCS#11 3.2 介面,支援後量子演算法 (ML-DSA、ML-KEM),並以 SQLite 儲存 token[^kryoptic].授權自 v1.5.2 後由 GPLv3+ 改為 Apache-2.0,以利更廣泛重用;GitHub 約 60 顆星,但開發極為活躍 (逾 1,300 次提交)[^kryoptic].Kryoptic **本身無 FIPS 140 驗證**,但提供 `fips` 建置模式,僅連結 OpenSSL 的 FIPS 模組並限制演算法選擇,使其安全性依賴底層已驗證的 OpenSSL FIPS provider[^kryopticfips].

### 3.3 NSS softoken(Mozilla)

NSS (Network Security Services) 是 Mozilla 的密碼學函式庫,其內建軟體 PKCS#11 token (softoken) 為 Firefox 及眾多應用程式提供金鑰儲存、密碼學運算與憑證管理。授權為 MPL-2.0,倉庫整體約 201 顆星[^nss].金鑰存於 SQLite (`key4.db`、`cert9.db`),私鑰以主密碼衍生的金鑰採 AES-CBC 加密[^nss].NSS 具備內建 FIPS 模式 (`--enable-fips` 或 `NSS_FORCE_FIPS=1`),可執行 FIPS 啟動自我測試並使用合規演算法,是此類專案中 **FIPS 能力最成熟、部署最廣泛**者[^nssfips].由 Mozilla 長期維護,最新版本為 NSS 3.135[^nssrel].

### 3.4 OpenCryptoki

OpenCryptoki 為 IBM 支援的開源 PKCS#11 實作,授權為 Common Public License v1.0 (CPL),GitHub 約 157 顆星[^opencryptoki].其 **SWToken** 以 OpenSSL 執行運算並加密儲存金鑰於磁碟;另有 CCA、ICA、EP11、ICSF 等 token 介接 IBM Crypto Express 等 FIPS 驗證硬體[^opencryptoki].SWToken 本身無 FIPS 驗證,但硬體 token 可依賴已驗證的 IBM 硬體。

### 3.5 wolfHSM / wolfPKCS11(wolfSSL)

wolfHSM 是可攜式、開放原始碼的 client-server HSM 框架,以 wolfCrypt 為後端,伺服端執行於受信任環境、客戶端透過 RPC 通訊,支援 PKCS#11 與 AUTOSAR SHE 介面,鎖定車用 (AURIX、RH850)、嵌入式 MCU 與 IoT,授權 GPL-3.0,GitHub 約 48 顆星[^wolfhsm].wolfPKCS11 則是獨立的 PKCS#11 函式庫,以 wolfSSL/wolfCrypt 實作演算法,可作為 NSS 後端,支援 TPM 2.0 (透過 wolfTPM) 與 FIPS 140-2/3,並提供商業雙重授權,約 25 顆星[^wolfpkcs11].兩者適合嵌入式與車用場景,對一般伺服器端使用者則社群較小。

### 3.6 p11-kit(中介層)

p11-kit **本身不是權杖,亦不儲存金鑰**,而是 PKCS#11 模組的載入與協調中介層,解決同一行程內多個元件使用 PKCS#11 的協調問題,提供標準化的模組探索與設定機制,並含 PKCS#11 RPC 與 trust module 處理。授權 BSD-3-Clause,GitHub 約 209 顆星,為 Linux 桌面 (GNOME、Firefox、Chrome) 的事實標準[^p11kit].實務上它常與上述任一軟體權杖搭配使用,而非取代之。

---

## 4. 實體裝置:開放硬體/開放韌體 HSM

### 4.1 Nitrokey NetHSM

NetHSM 是 Nitrokey 推出的網路型 HSM,系統軟體以 OCaml 撰寫為 MirageOS unikernel,執行於經形式驗證的 Muen microkernel 上,採用已停用 Intel ME 的 Intel CPU、TPM 2.0 安全元件,支援超過一百萬把金鑰[^nethsm].其**系統軟體完全開源,授權為 EUPL-1.2**,原始碼位於 GitHub (約 117 顆星)[^nethsm].對外提供 REST API 與 PKCS#11 模組,支援 AES-128/192/256、ECC (NIST P-256/384/521、Curve25519、secp256k1、Brainpool)、RSA 1024–8192、EdDSA、ECDSA、Schnorr BIP-340[^nethsm].**其硬體 (Intel 主機板、TPM) 本身並非開放硬體設計**[^nethsm].價格方面,NetHSM 2 硬體為 €11,898.81 (另計年度支援服務 €2,023.00、替換服務 €435.54/年)[^nethsmprice].雖為商用價位,但其軟體開源程度在同級產品中罕見。

### 4.2 Nitrokey HSM 2(硬體開放、韌體專有)

Nitrokey HSM 2 為 USB-A 形式的 HSM,針對 PKI、CA 與程式碼簽章,支援 RSA 1024–4096、ECC 192–521、AES-128/256,具 M-of-N 門檻方案、加密備份、安全通道與金鑰計數器[^nkhsm2].價格為 €109.00[^nkhsm2price].關鍵事實:**其硬體設計為開放硬體 (OSHwA 認證),但韌體並非開源**。它執行 CardContact Systems GmbH 的 **SmartCard-HSM JavaCard applet**,建構於 NXP JCOP 安全元件平台上,屬商業專有軟體,無公開原始碼倉庫[^nkhsm2fw].僅**中介軟體**為開源:`sc-hsm-embedded` (PKCS#11/CSP,BSD-3-Clause) 與 OpenSC (LGPL-2.1)[^nkhsm2fw].OpenSC 官方 Wiki 亦指出 Nitrokey HSM 內含 SmartCard-HSM 且 100% 相容[^openscwiki].因此,若「開源」是硬性需求,此產品僅滿足硬體層面。

### 4.3 YubiHSM 2(僅 SDK 開源)

YubiHSM 2 為 Yubico 的「nano」形式 USB HSM,支援 RSA 2048–4096、ECC (多條 NIST 曲線、secp256k1、brainpool、Curve25519)、EdDSA、HMAC、AES-CCM wrap 與 M-of-N 備份,提供 PKCS#11 與 Microsoft CNG (KSP) 介面[^yubihsm].**其裝置韌體與硬體設計為專有**,僅**主機端 SDK、工具與函式庫** (YubiHSM Shell、PKCS#11 模組、C/Python 函式庫) 為開源 (Apache-2.0 等),`yubihsm-shell` 約 121 顆星[^yubihsm].價格約 $650 美元[^yubihsm].對需要商業級支援與稽核紀錄的團隊,它是成熟選擇,但不屬於 FOSS。

### 4.4 Tillitis TKey

TKey 是 Tillitis 的開源開放硬體安全權杖,以 Lattice iCE40 UP5K FPGA 上的 RISC-V (PicoRV32) 執行,採 DICE 式 measured boot,讓應用程式可被載入而金鑰材料仍受保護[^tkey].授權為 **BSD-2-Clause** (2025 年 10 月前為 GPL-2.0),**FPGA Verilog、開機載入器、裝置 app 與 KiCad PCB 檔案皆開源**,GitHub 約 450 顆星[^tkey].價格約 €25–50[^tkey].其定位為**通用可程式化安全權杖**,本身不內建 PKCS#11/FIDO2/PGP,需自行撰寫 applet (FIDO/U2F 支援規劃於 Castor 版本)[^tkey].適合願意投入開發、追求全開源硬體的研究者。

### 4.5 CanoKey

CanoKey 是開源安全金鑰,採用 HED CIU98320B (EAL4+) 晶片,支援 FIDO2/WebAuthn (含 PQC ML-DSA-65)、OpenPGP Card 3.4、PIV (NIST SP 800-73-4)、OATH TOTP/HOTP 與 NDEF,提供 USB-C 與 NFC[^canokey].核心韌體授權為 **Apache-2.0**,STM32 與 nRF52 參考硬體設計亦開源 (惟零售版 Canary 的正式硬體設計未公開),可透過 `canokey-pkcs11` 外掛提供 PKCS#11[^canokey].`canokey-core` 約 444 顆星,價格約 $35–55[^canokey].它是少數同時具備 FIDO2、OpenPGP、PIV、PKCS#11 與後量子支援的平價開源金鑰。

### 4.6 SoloKeys / OpenSK(FIDO2 取向)

**SoloKeys Solo 2** 為 NXP LPC55S69 架構的開源 FIDO2 金鑰,軟體採 Apache-2.0/MIT 雙授權、硬體採 CERN-OHL-S,支援 FIDO2/WebAuthn、OATH、PIV、OpenPGP、SSH 與後量子 (ML-DSA-44),價格約 $35–75[^solo].**Google OpenSK** 為 Rust 撰寫的 FIDO2 參考實作 (Apache-2.0,約 3,500 顆星),但 Google 明示其為研究平台、「非供日常使用」,需自行燒錄於 Nordic nRF52840 開發板[^opensk].兩者皆以 FIDO2 為核心,**不含通用 PKCS#11 的伺服器端 HSM 功能**,故較適合作為使用者認證金鑰而非 CA/TLS 金鑰保管箱。

### 4.7 OnlyKey

OnlyKey 為開源韌體的 USB 安全金鑰 (約 246 顆星),支援 FIDO2/U2F、Yubico OTP、TOTP、挑戰-回應、SSH、OpenPGP (透過 agent),並內建硬體密碼管理器與 PIN 直輸、防暴力破解,價格約 $70[^onlykey].其**硬體設計未公開**,且**無原生 PKCS#11**[^onlykey].

### 4.8 Java Card 開放 Applet

對於已持有 Java Card 的使用者,可部署開源 applet 以自製 HSM 功能。**SmartPGP** 為 OpenPGP Card 3.4 的開源 (GPL-2.0) Java Card 實作,支援 RSA、ECC 與裝置上金鑰產生 (約 297 顆星)[^smartpgp];**JavaCardOS/OpenPGPApplet** 則為 OpenPGP Card 2.0.1 的 GPL-2.0+ 實作 (約 9 顆星)[^pgpapplet].此路線成本極低但需自行處理卡片採購、金鑰管理與生命週期,且安全性取決於未知的卡片晶片。

---

## 5. 綜合比較總表

### 5.1 軟體 HSM(PKCS#11 Soft Token)

| 專案 | 語言 | 授權 | GitHub 星數 | 磁碟加密儲存 | FIPS 驗證 | 維護狀態 |
| --- | --- | --- | --- | --- | --- | --- |
| SoftHSMv2 | C++ | BSD-2-Clause | ~1,100 | 是 (AES-256-CBC) | 否 (可用 FIPS OpenSSL 後端) | 活躍 |
| Kryoptic | Rust | Apache-2.0 | ~60 | 是 (SQLite + OpenSSL) | 否 (具 FIPS 建置模式) | 極活躍 |
| NSS softoken | C | MPL-2.0 | ~201 | 是 (SQLite 內 AES-CBC) | 是 (內建 FIPS 模式) | 極活躍 |
| OpenCryptoki | C | CPL-1.0 | ~157 | 是 (SWToken) | SWToken 否;硬體 token 是 | 活躍 (IBM) |
| wolfHSM | C | GPL-3.0 | ~48 | 依後端而異 | 否 | 活躍 |
| wolfPKCS11 | C | GPL-3.0 (可商用雙授權) | ~25 | 依後端而異 | 是 (wolfCrypt FIPS) | 活躍 |
| p11-kit | C | BSD-3-Clause | ~209 | 不適用 (中介層) | 不適用 | 活躍 |

### 5.2 實體裝置

| 裝置 | 韌體開源 | 硬體開源 | FIDO2 | PKCS#11 | OpenPGP | PIV | 價格 (約) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Nitrokey NetHSM 2 | 是 (EUPL-1.2) | 否 | 否 | 是 | 否 | 否 | €11,899 |
| Nitrokey HSM 2 | 否 (專有 applet) | 是 (OSHwA) | 否 | 是 | 否 | 否 | €109 |
| YubiHSM 2 | 否 (僅 SDK) | 否 | 否 | 是 | 否 | 否 | ~$650 |
| Tillitis TKey | 是 (BSD-2) | 是 | 規劃中 | 否 (需自製) | 否 | 否 | ~€25–50 |
| CanoKey | 是 (Apache-2.0) | 部分 (零售硬體未公開) | 是 | 是 (外掛) | 是 | 是 | ~$35–55 |
| SoloKeys Solo 2 | 是 (Apache-2.0/MIT) | 是 (CERN-OHL-S) | 是 | 是 (PIV) | 是 | 是 | ~$35–75 |
| OpenSK | 是 (Apache-2.0) | 參考設計 | 是 | 否 | 否 | 否 | DIY (~$10–35) |
| OnlyKey | 是 (授權未明示) | 否 | 是 | 否 | 是 (agent) | 否 | ~$70 |

---

## 6. 關鍵取捨與選型建議

1. **開發/測試與 CI/CD**:首選 **SoftHSMv2**。它以極低成本提供完整 PKCS#11 介面,是 OpenDNSSEC 生態與多數教學的預設,社群最大、範例最多[^softhsm]。
2. **想用記憶體安全語言、且追求現代化與 FIPS 建置**:選 **Kryoptic**。以 Rust 撰寫並實作 PKCS#11 3.2,由 Red Hat 維護,惟社群與星數尚小,需自行承擔較年輕專案的風險[^kryoptic]。
3. **既有 NSS/Firefox 生態或需要內建 FIPS 模式**:選 **NSS softoken**。是此類專案中 FIPS 能力最成熟、部署最廣者[^nssfips]。
4. **需要真正可負擔、且盡可能開源的實體網路 HSM**:選 **Nitrokey NetHSM**。其系統軟體為 EUPL-1.2 開源,是唯一由開源完整堆疊構成、且提供 REST/PKCS#11 的產品級選項;但硬體非開放設計,且單價仍屬企業級[^nethsm][^nethsmprice]。
5. **預算有限的使用者認證金鑰**:**CanoKey** 與 **SoloKeys Solo 2** 同時涵蓋 FIDO2、OpenPGP、PIV 與 (外掛式) PKCS#11,並已支援後量子演算法,是開源金鑰中功能最完整者[^canokey][^solo]。
6. **完全開放硬體、可全自控的權杖**:選 **Tillitis TKey**,但須接受「需自行開發 applet、無現成 PKCS#11」的代價[^tkey]。
7. **法規/合規導向 (需 FIPS 140-3 L3 硬體防竄改)**:現階段開源方案無法滿足,建議軟體端採 Kryoptic/NSS 的 FIPS 模式,或硬體端採用 **YubiHSM 2** 等商業裝置,並以開源中介層 (OpenSC、p11-kit) 整合[^yubihsm][^p11kit]。

**核心取捨**:在 FOSS 世界裡,「開源程度」、「實體防竄改」與「價格」三者難以兼得。軟體 HSM 幾乎完全開源但無實體防護;開放硬體權杖價格親民但多聚焦 FIDO2 使用者認證;真正對標商用 HSM 的開放選項 (NetHSM) 則價格不菲且硬體未開放。

---

## 7. 來源可信度與限制

- **來源類型**:本文以專案官方倉庫、官方產品頁、OpenSC Wiki、NIST 與 OASIS 官方文件為主,並以維基百科作為概念背景的交叉參考。專案層級事實 (授權、語言、儲存機制) 以各專案 GitHub 倉庫與官方文件為主要依據。
- **GitHub 星數與版本號**:為擷取當日 (2026-12-12) 的近似值,會隨時間變動,應視為量級參考而非精確數字。
- **已釐清的矛盾**:研究過程中曾出現「Nitrokey HSM 2 韌體為開源」的初步說法,經進一步查證後確認**該裝置韌體為 CardContact 的專有 SmartCard-HSM applet**,硬體設計才屬開放硬體;此點已在本文更正並加註來源[^nkhsm2fw].
- **未能獨立驗證之項目**:部分產品的即時售價 (如 Tillitis TKey) 因商店限制流量而無法即時取得,本文以區間值並加註概略符號表示。
- **時效性**:後量子演算法支援、FIPS 140-2 於 2026-09-21 移入歷史清單等議題變動快速,建議讀者於實際採用前再次確認最新狀態[^fips1403].

---

[^hsms]: Wikipedia. (n.d.). Hardware security module. Retrieved 2026-12-12, from https://en.wikipedia.org/wiki/Hardware_security_module
[^fips1402]: Wikipedia. (n.d.). FIPS 140-2. Retrieved 2026-12-12, from https://en.wikipedia.org/wiki/FIPS_140-2
[^fips1403]: National Institute of Standards and Technology. (2019). Security requirements for cryptographic modules (FIPS PUB 140-3). Retrieved 2026-12-12, from https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.140-3.pdf
[^pkcs11]: Wikipedia. (n.d.). PKCS #11. Retrieved 2026-12-12, from https://en.wikipedia.org/wiki/PKCS_11
[^se_tpm]: Wikipedia. (n.d.). Secure element; Trusted Platform Module. Retrieved 2026-12-12, from https://en.wikipedia.org/wiki/Secure_element
[^softhsm]: SoftHSM. (n.d.). SoftHSMv2 GitHub repository. Retrieved 2026-12-12, from https://github.com/softhsm/SoftHSMv2
[^softhsmcrypto]: xakcop. (n.d.). SoftHSMv2 internal encryption details. Retrieved 2026-12-12, from https://xakcop.com/post/softhsmv2/
[^softhsmfips]: SoftHSM. (n.d.). FIPS-NOTES.md. Retrieved 2026-12-12, from https://github.com/softhsm/SoftHSMv2/blob/main/FIPS-NOTES.md
[^kryoptic]: latchset. (n.d.). Kryoptic GitHub repository. Retrieved 2026-12-12, from https://github.com/latchset/kryoptic
[^kryopticfips]: latchset. (n.d.). Kryoptic README (FIPS build feature). Retrieved 2026-12-12, from https://github.com/latchset/kryoptic
[^nss]: Mozilla. (n.d.). Network Security Services (NSS) GitHub repository. Retrieved 2026-12-12, from https://github.com/mozilla/nss
[^nssfips]: Mozilla. (n.d.). NSS FIPS mode documentation. Retrieved 2026-12-12, from https://firefox-source-docs.mozilla.org/security/nss/index.html
[^nssrel]: Mozilla. (2026). NSS 3.135 release notes. Retrieved 2026-12-12, from https://firefox-source-docs.mozilla.org/security/nss/releases/nss_3_135.html
[^opencryptoki]: opencryptoki. (n.d.). opencryptoki GitHub repository. Retrieved 2026-12-12, from https://github.com/opencryptoki/opencryptoki
[^wolfhsm]: wolfSSL. (n.d.). wolfHSM GitHub repository. Retrieved 2026-12-12, from https://github.com/wolfSSL/wolfHSM
[^wolfpkcs11]: wolfSSL. (n.d.). wolfPKCS11 GitHub repository. Retrieved 2026-12-12, from https://github.com/wolfSSL/wolfPKCS11
[^p11kit]: p11-glue. (n.d.). p11-kit GitHub repository. Retrieved 2026-12-12, from https://github.com/p11-glue/p11-kit
[^nethsm]: Nitrokey. (n.d.). NetHSM GitHub repository. Retrieved 2026-12-12, from https://github.com/Nitrokey/nethsm
[^nethsmprice]: Nitrokey. (n.d.). NetHSM 2 shop page. Retrieved 2026-12-12, from https://shop.nitrokey.com/shop/nnhh2-nethsm-2-736
[^nkhsm2]: Nitrokey. (n.d.). Nitrokey HSM 2 product page. Retrieved 2026-12-12, from https://www.nitrokey.com/products/nitrokey-hsm
[^nkhsm2price]: Nitrokey. (n.d.). Nitrokey HSM 2 shop page. Retrieved 2026-12-12, from https://shop.nitrokey.com/shop/nkhs2-nitrokey-hsm-2-7
[^nkhsm2fw]: CardContact Systems GmbH. (n.d.). SmartCard-HSM features. Retrieved 2026-12-12, from https://www.smartcard-hsm.com/features.html
[^openscwiki]: OpenSC. (n.d.). SmartCardHSM (OpenSC Wiki). Retrieved 2026-12-12, from https://github.com/OpenSC/OpenSC/wiki/SmartCardHSM
[^yubihsm]: Yubico. (n.d.). YubiHSM 2 product page; yubihsm-shell GitHub repository. Retrieved 2026-12-12, from https://www.yubico.com/product/yubihsm-2/
[^tkey]: Tillitis. (n.d.). TKey GitHub repository. Retrieved 2026-12-12, from https://github.com/tillitis/tillitis-key1
[^canokey]: CanoKey. (n.d.). canokey-core GitHub repository. Retrieved 2026-12-12, from https://github.com/canokeys/canokey-core
[^solo]: SoloKeys. (n.d.). Solo 2 GitHub repository. Retrieved 2026-12-12, from https://github.com/solokeys/solo2
[^opensk]: Google. (n.d.). OpenSK GitHub repository. Retrieved 2026-12-12, from https://github.com/google/opensk
[^onlykey]: TrustCrypto. (n.d.). OnlyKey-Firmware GitHub repository. Retrieved 2026-12-12, from https://github.com/trustcrypto/OnlyKey-Firmware
[^smartpgp]: github-af. (n.d.). SmartPGP GitHub repository. Retrieved 2026-12-12, from https://github.com/github-af/SmartPGP
[^pgpapplet]: JavaCardOS. (n.d.). OpenPGPApplet GitHub repository. Retrieved 2026-12-12, from https://github.com/JavaCardOS/OpenPGPApplet
