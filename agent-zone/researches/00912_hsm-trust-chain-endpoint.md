# HSM 是信任鏈的終點嗎？還是信任必須繼續往上游的製造商延伸？

## 摘要

硬體安全模組（HSM, Hardware Security Module）常被描述為系統的「信任根」（Root of Trust, RoT）或「信任錨點」（trust anchor），似乎只要把金鑰放進 HSM，整條信任鏈就有了穩固的終點。本報告檢視此一假設後得出的結論是：**HSM 不是信任鏈的終點，而是信任鏈中段一個關鍵、但依然「被信任」的環節**。HSM 本身的安全性建立在一連串它無法自行證明、只能被「假設」的上游依賴之上，包括：矽晶層級的硬體信任根、製造商持有的韌體簽章金鑰、製造與運輸階段的供應鏈完整性，以及 FIPS 140-3／Common Criteria 等第三方認證本身在範圍上的侷限。換言之，信任必須繼續往上游延伸到晶片設計者、晶圓代工廠、HSM 製造商與認證機構。報告最後討論了減緩此依賴的幾條路徑，如開源矽晶信任根（OpenTitan）、多重供應來源、簽章透明度帳本（signing transparency ledger）與主權 HSM。

---

## 1. 背景：什麼是 HSM，什麼是信任鏈

### 1.1 HSM 的定位

HSM 是一種專門用來產生、儲存與保護密碼金鑰，並在受保護的環境內執行密碼運算的實體裝置。它通常具備三種防護特性：**竄改跡證**（tamper evidence，例如可見的破壞痕跡或記錄告警）、**竄改抵抗**（tamper resistance，使竄改難以進行而不使裝置失效），以及**竄改回應**（tamper responsiveness，例如偵測到竄改時主動清除金鑰）[^wiki-hsm]。

廠商普遍把 HSM 描述為「信任根」。Thales 在其 FAQ 中定義信任根為「在密碼系統中永遠可以被信任的來源」，並指出由於密碼安全依賴金鑰來加解密、產生與驗證數位簽章，信任根方案通常包含一個強化的硬體模組，而 HSM 正是主要範例[^thales-rot]。Entrust 則主張，硬體信任根「把金鑰產生與儲存移入一個專屬的實體邊界……即使有人能直接實體接觸裝置，也難以萃取」[^entrust-rot]。

### 1.2 信任鏈與信任錨點的本質

要回答「HSM 是否是終點」，必須先釐清「信任鏈」與「信任錨點」的定義。

NIST 詞彙表將 **trust anchor（信任錨點）** 定義為「一個公開或對稱金鑰，其可信是因為它被直接建入硬體或軟體，或透過帶外（out-of-band）方式安全地佈署，而不是因為它被另一個受信任實體所背書」[^nist-ta]。IETF 的 RFC 5914 也給出類似定義：信任錨點是「一個由其公開金鑰與相關資料所代表的權威實體，該公開金鑰用於驗證數位簽章」[^rfc5914]。維基百科在「信任錨點」條目中，援引 RFC 5914 給出最關鍵的一句話：信任錨點是「**一個其信任被假設、而非被推導出來的權威實體**」（an authoritative entity for which trust is assumed and not derived）[^wiki-ta]。

NIST 對 **roots of trust（信任根）** 的定義是：「執行特定、關鍵安全功能的高度可靠之硬體、韌體與軟體元件。因為信任根是『本質上被信任的』（inherently trusted），它們必須在設計上就是安全的……許多信任根以硬體實作，使惡意軟體無法竄改它們所提供的功能。信任根提供了建立安全與信任的穩固基礎。」[^nist-rot] NIST 另一份文件則以更直白的方式定義信任根為「一個被隱含信任的起點」（a starting point that is implicitly trusted）[^nist-rot2]。

這兩個定義揭示了核心命題：**信任鏈必然終止於一個「不再被證明、只能被假設」的錨點**。因此，問題不是「HSM 能不能被證明可信」，而是「在 HSM 這個節點上，我們究竟把信任假設交給了誰」。

```mermaid
flowchart TB
    A["應用層 / 憑證 / 交易簽章"] --> B["作業系統與中介軟體"]
    B --> C["HSM 韌體與金鑰操作"]
    C --> D["HSM 硬體信任根<br/>（OTP 熔絲中的公開金鑰、不可變 ROM）"]
    D --> E["晶片設計 IP 與晶圓代工"]
    D --> F["HSM 製造商韌體簽章金鑰"]
    E --> G["矽晶供應鏈 / 晶圓廠"]
    F --> H["製造商金鑰儀式與金鑰保管"]
    C --> I["第三方認證<br/>FIPS 140-3 / Common Criteria"]
    G --> J["信任必須在此被『假設』<br/>而非被『推導』"]
    H --> J
    I --> J
```

---

## 2. HSM 並非信任鏈終點：向上游延伸的五層依賴

### 2.1 第一層依賴：矽晶層級的硬體信任根

HSM 的真正錨點並非 HSM 廠商「從零建立」的，而是位於更深處的矽晶層級。典型做法是在晶片製造時，將一個公開金鑰燒錄（fuse）進單次可程式化（OTP, one-time-programmable）記憶體；不可變的 ROM 在每次開機時讀取此金鑰，且該金鑰無法在現場更換。這構成了整條鏈的錨點[^enc-firmware]。

Rambus 的說明更直接：「硬體信任根是所有安全運算所依賴的基礎。它包含用於密碼功能的金鑰，並促成安全開機流程。它本質上被信任，因此必須在設計上就是安全的。」[^rambus-rot] Synopsys 則指出，信任的建立「從設計流程的早期就開始，並貫穿製造、服務與維護流程，直到裝置生命週期結束」；將硬體信任根嵌入晶片，能讓晶片製造商與其 OEM／ODM 客戶建立「永久綁定於該獨特裝置實例」的密碼裝置身分[^synopsys-rot]。

這意味著 **HSM 自身的安全性，根源於矽晶製造商（例如晶圓代工廠與安全元件供應商）在出廠時佈署的金鑰與硬體設計**，而非 HSM 品牌本身。信任在此已經向上游的晶片設計者與晶圓廠延伸。

### 2.2 第二層依賴：製造商持有的韌體簽章金鑰

HSM 執行韌體，而韌體由 **HSM 廠商自己的程式碼簽章金鑰**簽署。廠商控制何時、如何發佈韌體更新；一旦廠商的韌體簽章金鑰外洩或被濫用，就等於可以對所有該品牌的 HSM 推播惡意韌體。

各主要廠商的做法可佐證此依賴：

- **Thales（Luna HSM）**：所有來自 Thales 的封裝（`.spkg`）都經過簽章與加密，並附帶一組 authcode 才能解密、驗證與安裝；`package verify` 指令會依序執行「解密封裝／驗證封裝憑證／驗證封裝簽章」[^thales-pkg]。其自訂程式碼「功能模組」（Functionality Modules）也必須以私鑰簽章後，搭配同一金鑰對的自簽憑證載入 HSM 以驗證真實性[^thales-fm]。
- **Entrust（nShield）**：韌體與安裝媒體以 Entrust 的 OpenPGP 發佈金鑰簽署，客戶可用 GnuPG 驗證簽章以確認檔案來自 Entrust 且在傳輸過程中未被修改[^entrust-pgp]。Entrust 另以「版本安全號碼」（VSN, Version Security Number）防止韌體降級，且部分開機載入器升級是**不可逆的**，會刻意撤銷用來簽署舊版韌體的簽章金鑰[^entrust-vsn]。
- **Utimaco（u.trust Anchor）**：更新以 RAUC bundle 搭配 CMS／PKCS#7 簽章，採 A/B 雙槽架構；客戶可用 Utimaco 的根憑證（`u-trust-Anchor-ROOT-CA-1.cer`）透過 openssl 驗證裝置的真實性鏈[^utimaco-update]。
- **AWS CloudHSM**：AWS 託管韌體，但**AWS 並不持有簽章金鑰**；韌體由第三方（硬體製造商）持有、經 NIST FIPS 評估的金鑰簽署，只有經該金鑰密碼簽章的韌體才能被安裝[^aws-update]。

問題在於：**這些簽章金鑰本身就是「王冠上的珠寶」**。一旦外洩，攻擊者即可簽署任何該品牌 HSM 都會接受的惡意韌體，安裝持久且難以偵測的後門。2019 年，研究者即曾對 SafeNet HSM（現屬 Thales）串連多項漏洞，最終「利用韌體簽章驗證中的一個密碼瑕疵，將修改後的韌體上傳到 HSM。此韌體包含一個能在韌體更新後存活的持久後門」[^schneier-hsm][^cryptosense-ledger]。

### 2.3 第三層依賴：製造、運輸與供應鏈完整性

HSM 在到達客戶手中之前，可能已在矽晶製造、組裝、運輸或初始金鑰佈署儀式中遭到入侵。

Chainscore Labs 的分析指出：「在廠商工廠或運輸過程中植入的惡意或遭入侵的 HSM 韌體映像，可能外洩私鑰材料或授權未經許可的交易」[^chainscore-liquid]。他們並列出多種攻擊向量，包括：韌體後門、供應鏈攔截（supply chain interdiction）、單一廠商弱點，以及可被濫用的**廠商遠端管理後門**——「許多 HSM 內建供廠商支援用的遠端管理介面，若遭入侵或被廠商惡意使用，可能形成萃取金鑰或更換韌體的後門，這造就了一個在部署組織控制之外的受信任第三方」[^chainscore-liquid]。

NIST SP 800-161 Rev. 1 也針對供應鏈風險提出指引，指出組織關切的是「可能含有惡意功能、為仿冒品，或因供應鏈中不良的製造與開發實務而存在弱點的產品與服務」[^nist-800-161]。歷史上，Operation ShadowHammer（2019）利用遭竊的合法 ASUS 憑證簽署夾帶木馬的更新並置於官方伺服器上，影響約一百萬名使用者[^kaspersky-shadowhammer]；這說明「以合法簽章背書的更新」本身在供應鏈遭入侵時，反成為攻擊載體。

值得一提的是，製造商本身也意識到此風險。Rambus 的信任根產品明確將「製造／個人化設施遭入侵（內部人員攻擊）」列為其設計要防禦的威脅模型之一[^rambus-rot]。

### 2.4 第四層依賴：第三方認證的範圍侷限

FIPS 140-3 與 Common Criteria 常被視為 HSM 可信度的證明，但理解其「範圍」至關重要。

FIPS 140-3（2019 年 3 月 22 日發布）由 NIST 與加拿大網路安全中心（CCCS）共同主持的「密碼模組驗證計畫」（CMVP, Cryptographic Module Validation Program）執行，定義四個遞增的安全等級，涵蓋密碼模組規格、介面、角色與認證、軟／韌體安全、作業環境、實體安全、非侵入式安全、敏感安全參數管理、自我測試、生命週期保證與其他攻擊的緩解等領域[^fips-140-3]。

然而，**驗證證明了「符合性」，而非「沒有後門」**。NIST 自己的說明即指出：FIPS 標準「對於模組的供應鏈、或供應商相關的潛在風險（包括可靠性、聲譽或所有權）並無任何要求，因此這些要素不在評估之列。是否適合特定環境，須由採購組織自行考量」[^cmvp-validated]。此外，CMVP 常見問答明確表示：「產品是否**正確地**使用其內嵌的已驗證密碼模組，並無保證——這超出 FIPS 140-2／140-3 驗證的範圍」[^cmvp-faq]，且「驗證僅證明符合標準中可測試的安全要求」，並不進行原始碼審查以偵測刻意植入的後門或惡意邏輯[^cmvp-faq]。

ISO/IEC 19790 標準本身亦坦承：「符合本國際標準，並不足以確保某一模組是安全的，或該模組所提供的安全性對於資訊擁有者而言是充分且可接受的」[^iso-19790]。Common Criteria 的評估保證等級（EAL）也存在類似性質：「EAL 等級並不衡量系統本身的安全性，它只說明系統被測試的層級……較高 EAL 的產品未必在其特定應用上更安全」[^wiki-eal]。

更根本的是，Common Criteria 的評估對象是廠商自行撰寫的「安全目標」（Security Target）；若廠商未把供應鏈風險或韌體後門納入範圍，就不會被評估。維基百科對 FIPS 140-2 的批評甚至指出：「該標準在等級 2 及以上給人一種虛假的安全感，因為標準暗示模組具備竄改跡證／抵抗能力，然而模組卻被允許存在可讓金鑰被簡單萃取的側通道弱點」[^wiki-fips]。

### 2.5 第五層依賴：廠商金鑰保管與治理儀式

最後，簽章金鑰與硬體信任根金鑰的**保管與治理**本身，也是必須被信任的環節。廠商通常將根金鑰保持離線，只在具備多人存取控制的安全設施中使用；日常韌體簽署則使用中繼金鑰以限制根金鑰曝險。例如 Thales 說明其驗證權威的根憑證「由 Thales 維護於上鎖於金庫、具多層實體與邏輯存取控制的 HSM 中」[^thales-verify]。

然而，金鑰儀式（key ceremony）本身也可能出錯。2020 年，印度憑證機構 eMudhra 有八張中繼憑證機構（CA）憑證的私鑰脆弱到「任何人都能從公開憑證推導出來。持有這些金鑰的人可以為任何網站或服務簽發憑證」，其根因正是金鑰產生儀式中「在裝置上建立了一組額外、較弱的金鑰對並誤用於 CSR」[^kudelski-emudhra]。這說明即使在受控儀式中，人為與流程失誤仍可能破壞整個信任基礎。

---

## 3. 信任必然「被假設」，而非「被推導」

綜合以上，可回到最根本的命題：**信任錨點的本質是「被假設」而非「被推導」**（trust is assumed and not derived）[^wiki-ta]。這一命題在 Trusted Computing Group（TCG）的架構中也有對應體現——TPM（Trusted Platform Module）的背書金鑰（Endorsement Key, EK）是在**製造時**產生、無法更改的金鑰對，私鑰永不離開晶片，公開金鑰用於證明與加密[^wiki-tc]。TCG 的「平台憑證」（Platform Certificates）更明確將信任的發行者定位為供應鏈中的製造商，並指出「憑證的信任取決於發行者是誰，以及依賴方自身的政策」[^tcg-platform-cert]。

此一結構引來長期的批判。劍橋大學 Ross Anderson 在其《Trusted Computing FAQ》中寫道：「根本問題在於，誰控制了 TC 基礎設施，誰就取得巨大的權力……這種單一控制點，就像要所有人使用同一家銀行、同一位會計師或同一名律師」[^anderson-tcpa]。Richard Stallman 更直接指出：「要信任任何由 TPM 或 Trusted 電腦所認證或加密的東西，終端使用者就必須信任製造晶片的公司、設計晶片的公司、被允許為該晶片撰寫軟體的公司，以及這些公司有能力且有意願不破壞整個流程」[^gnu-trust]。維基百科亦援引 Cloudflare 的 Nick Sullivan 及 Gemalto SIM 卡遭英美情報機構入侵的案例，說明信任鏈一旦在上游斷裂，後果即為系統性[^wiki-tc]。

Bruce Schneier 對 HSM 攻擊事件的評論更具體地點出這個張力：他指出 Ledger 團隊對 HSM 的攻擊鏈「最終利用韌體簽章驗證的密碼瑕疵上傳修改後的韌體，且此後門在後續更新後依然存在」[^schneier-hsm]。換言之，**只要攻擊者能往上觸及簽章金鑰或矽晶層級，HSM 作為「信任終點」的假設就會整體崩塌，且往往無法在現場修補**。

---

## 4. 那麼，能否讓信任鏈「終止」在 HSM？——現行緩解路徑

既然 HSM 不是終點，業界是否有可能真正把信任鏈封閉在 HSM 之內？目前主要有以下幾條路徑，但每一條都仍保留某種程度的上游信任假設。

### 4.1 開源矽晶信任根：OpenTitan

OpenTitan 是目前最活躍的開源矽晶信任根專案，由 Google 與 lowRISC 及合作夥伴於 2018 年啟動、2019 年 11 月公開發布，採 Apache 2.0 授權，其硬體設計、韌體與文件完全公開可審查[^opentitan-home]。它的核心理念是針對「必須盲目信任專有晶片、卻無法稽核底層硬體」的問題。時任 Google OpenTitan 負責人 Dominic Rizzo 指出：「客戶被要求在關鍵任務系統中，對專有的信任根晶片抱持信心，卻無法完全理解、檢視進而信任它們……安全絕不該建立在晦澀不明之上」[^lowrisc-opentitan]。lowRISC 董事會主席 Andy Hopper 亦表示：「矽晶信任根是過於重要的基礎安全技術，不應是專有的」[^opentitan-partners]。

OpenTitan 由非營利的 lowRISC C.I.C. 獨立治理，設有理事會、技術委員會與工作組，正式合作夥伴包含 Google、Giesecke+Devrient、Nuvoton、Western Digital、Seagate、Realtek、AMI、Winbond 等；其 GitHub 倉庫（lowRISC/opentitan）截至 2026 年 12 月約有 3,800 顆星[^opentitan-home][^opentitan-github]。其關鍵價值在於：因為設計開放，**供應鏈中的修改可被驗證、多方可以製造同一設計，創造多個可信任的供應來源**。Google 於 2026 年 3 月的部落格指出，OpenTitan 已進入量產、由 Nuvoton 製造並首次部署於商用 Chromebook，並強調「你可以用前所未見的透明度審查與測試 OpenTitan 的能力」，無論是「取得多個可靠供應商」或「確保對製造流程完整的端到端控制」[^google-opentitan-2026]。

不過，即便是開源矽晶，最終仍須信任**實際製造它的晶圓廠**（亦即「代工邊界」之外的環節）；開放設計降低了「黑箱」風險，卻無法完全消除製造階段的實體植入風險。

### 4.2 多重供應來源與可驗證身分

另一條路徑是**避免單一廠商依賴**。Chainscore Labs 警告：「若所有參與者都依賴單一廠商或少數製造商的 HSM，特定韌體版本或硬體修訂中的系統性弱點，就會成為整個網路的單點失效」[^chainscore-liquid]。因此，分散採購、在部署前進行可驗證的身分檢查（如 AWS CloudHSM 提供在叢集初始化前驗證 HSM 憑證鏈至 AWS 根與製造商根的程序[^aws-verify]）、以及使用多方製造的開源設計，都能降低單點信任風險。

### 4.3 簽章透明度帳本

微軟在其 Azure Managed HSM 上導入「簽章透明度」（Microsoft Signing Transparency, MST）：一個公開、開源、僅可追加（append-only）、具竄改跡證的軟體簽章事件帳本，客戶可獨立稽核，且同樣的 COSE envelope 與帳本機制也適用於韌體與硬體元件[^ms-mst]。此機制無法阻止簽章金鑰外洩，但能在金鑰遭濫用時提供**可偵測性**（detectability），將「必須完全信任」轉為「可被監控與追責」。

### 4.4 主權 HSM 與雙金鑰加密

對資料主權敏感的產業（銀行、醫療、公部門）則採用雙金鑰加密（double-key encryption）：資料以兩把金鑰加密，一把存放於 HSM、一把存放於雲端，必須同時具備兩把金鑰才能存取，藉此使雲端供應商無法單獨解密[^sommerhalder-2023]。同時，瑞士等地因政治穩定與人才聚集，發展出主權 HSM 生態系（如 Securosys、Thales Suisse）[^sommerhalder-2023]。這些做法降低了對單一司法管轄區或單一雲端業者的依賴，但仍需信任 HSM 廠商與其所在國家的治理。

---

## 5. 結論

回答最初的問題：**HSM 不是信任鏈的終點；信任依然必須仰賴製造商，並繼續往上游延伸。** 具體而言：

1. **HSM 是「被信任的環節」，不是「自我證明的錨點」。** 依 NIST 與 IETF 的定義，信任錨點的本質是「信任被假設而非被推導」[^wiki-ta][^nist-ta][^rfc5914]，而 HSM 的安全性建立在它無法自行證明的上游依賴之上。
2. **上游依賴至少包含五層：** 矽晶層級的硬體信任根（晶片設計與晶圓製造）、製造商的韌體簽章金鑰、製造與運輸的供應鏈完整性、FIPS／Common Criteria 等認證在範圍上的侷限，以及廠商金鑰保管與治理儀式。每一層都是攻擊者可觸及、且客戶難以完全稽核的信任假設。
3. **認證不等於信任。** FIPS 140-3 與 Common Criteria 證明「符合性」，但不涵蓋供應鏈、後門與廠商可信度；NIST 明文指出這些要素「不在評估之列」[^cmvp-validated]，ISO/IEC 19790 亦坦承合規「不足以確保模組是安全的」[^iso-19790]。
4. **緩解路徑存在，但無法完全封閉信任鏈。** 開源矽晶（OpenTitan）、多重供應來源、簽章透明度帳本與主權 HSM 能降低風險、提升可稽核性與可偵測性，但最終仍須信任晶圓廠、廠商金鑰流程與治理機構。

因此，實務上的正確心態不是把 HSM 當成「信任的終點」，而是將其視為**一個可被明確界定、可被稽核、但仍需被假設的信任環節**；真正的信任管理工作，是持續識別並管理 HSM 之上那一整條延伸到晶片設計者、晶圓廠與製造商的上游信任鏈。

```mermaid
flowchart LR
    subgraph 可稽核["可稽核 / 可驗證的層"]
      App["應用與交易"] --> HSMapp["HSM 金鑰操作<br/>（簽章、封裝驗證、身分證明）"]
    end
    subgraph 被假設["僅能『被假設』的層"]
      HSMapp --> Silicon["矽晶信任根<br/>晶片設計 + 晶圓製造"]
      HSMapp --> Key["廠商韌體簽章金鑰<br/>與金鑰保管儀式"]
      HSMapp --> Supply["製造 / 運輸<br/>供應鏈完整性"]
      HSMapp --> Cert["第三方認證範圍<br/>FIPS / Common Criteria"]
    end
```

---

## 參考文獻

[^wiki-hsm]: Wikipedia. (2026). Hardware security module. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Hardware_security_module

[^thales-rot]: Thales Group. (n.d.). What is root of trust? Retrieved 2026-12-11, from https://cpl.thalesgroup.com/faq/hardware-security-modules/what-root-trust

[^entrust-rot]: Entrust. (2026, August). What is a hardware root of trust? Retrieved 2026-12-11, from https://www.entrust.com/blog/2026/08/what-is-a-hardware-root-of-trust

[^nist-ta]: National Institute of Standards and Technology. (n.d.). trust anchor. In Computer Security Resource Center Glossary. Retrieved 2026-12-11, from https://csrc.nist.gov/glossary/term/trust_anchor

[^rfc5914]: Housley, R., Ashmore, S., & Wallace, C. (2010, June). Trust anchor format (RFC 5914). Internet Engineering Task Force. Retrieved 2026-12-11, from https://www.rfc-editor.org/rfc/rfc5914

[^wiki-ta]: Wikipedia. (2026). Trust anchor. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Trust_anchor

[^nist-rot]: National Institute of Standards and Technology. (2026, December 9). Roots of trust (RoT). Computer Security Resource Center. Retrieved 2026-12-11, from https://csrc.nist.gov/projects/hardware-roots-of-trust

[^nist-rot2]: National Institute of Standards and Technology. (n.d.). roots of trust. In Computer Security Resource Center Glossary (citing NISTIR 8320). Retrieved 2026-12-11, from https://csrc.nist.gov/glossary/term/roots_of_trust

[^enc-firmware]: Encryption Consulting. (2026). Firmware signing guide. Retrieved 2026-12-11, from https://www.encryptionconsulting.com/education-center/firmware-signing/

[^rambus-rot]: Rambus. (2025, April 8). Hardware root of trust: Everything you need to know. Retrieved 2026-12-11, from https://www.rambus.com/blogs/hardware-root-of-trust/

[^synopsys-rot]: Synopsys. (2026). tRoot hardware security modules. Retrieved 2026-12-11, from https://www.synopsys.com/designware-ip/security-ip/root-of-trust.html

[^thales-pkg]: Thales Group. (2024). package verify command. Luna Network HSM 7 Documentation. Retrieved 2026-12-11, from https://thalesdocs.com/gphsm/luna/7/docs/network/Content/lunash/commands/package/package_verify.htm

[^thales-fm]: Thales Group. (2026, May 6). Building and signing a functionality module. Luna Network HSM 7 Documentation. Retrieved 2026-12-11, from https://thalesdocs.com/gphsm/luna/7/docs/network/Content/admin_hsm/fms/mgmt/build_sign.htm

[^entrust-pgp]: Entrust. (n.d.). Install the security world software. nShield Documentation. Retrieved 2026-12-11, from https://nshielddocs.entrust.com/security-world-docs/software-install/install-sw.html

[^entrust-vsn]: Entrust. (n.d.). Upgrade firmware: nShield 5s. nShield Documentation. Retrieved 2026-12-11, from https://nshielddocs.entrust.com/security-world-docs/hsm-user-guide/pcie/upgrade-nshield5s-fw.html

[^utimaco-update]: Utimaco. (n.d.). Verifying the authenticity of the device. u.trust Anchor Administration Manual. Retrieved 2026-12-11, from https://gphsm-help.utimaco.com/u-trust-anchor-administration-manual-english-2/1.2.40/standard/verifying-the-authenticity-of-the-device

[^aws-update]: Amazon Web Services. (n.d.). Update management in AWS CloudHSM. Retrieved 2026-12-11, from https://docs.aws.amazon.com/cloudhsm/latest/userguide/update-management.html

[^schneier-hsm]: Schneier, B. (2019, June). Hacking hardware security modules. Schneier on Security. Retrieved 2026-12-11, from https://www.schneier.com/blog/archives/2019/06/hacking_hardwar.html

[^cryptosense-ledger]: Steel, G. (2019, June). How Ledger hacked an HSM. Cryptosense. Retrieved 2026-12-11, from https://web.archive.org/web/20230201132246/https://cryptosense.com/blog/how-ledger-hacked-an-hsm

[^chainscore-liquid]: Chainscore Labs. (n.d.). Liquid HSM trust and supply chain risk analysis. Retrieved 2026-12-11, from https://chainscorelabs.com/protocol/liquid-network/risks-and-controversies/hardware-security-module-trust-and-supply-chain-risk

[^nist-800-161]: National Institute of Standards and Technology. (2022, May). Cybersecurity supply chain risk management practices for systems and organizations (NIST SP 800-161 Rev. 1). Retrieved 2026-12-11, from https://csrc.nist.gov/pubs/sp/800/161/r1/final

[^kaspersky-shadowhammer]: Kaspersky GReAT. (2019, March). Operation ShadowHammer. Securelist. Retrieved 2026-12-11, from https://securelist.com/operation-shadowhammer/89992/

[^fips-140-3]: National Institute of Standards and Technology. (2019, March 22). FIPS 140-3, Security requirements for cryptographic modules. Retrieved 2026-12-11, from https://csrc.nist.gov/pubs/fips/140-3/final

[^cmvp-validated]: National Institute of Standards and Technology. (2026, December 4). Validated modules. Cryptographic Module Validation Program. Retrieved 2026-12-11, from https://csrc.nist.gov/projects/cryptographic-module-validation-program/validated-modules

[^cmvp-faq]: National Institute of Standards and Technology. (2026, December 4). CMVP frequently asked questions. Cryptographic Module Validation Program. Retrieved 2026-12-11, from https://csrc.nist.gov/projects/cryptographic-module-validation-program/faqs

[^iso-19790]: International Organization for Standardization. (2012). ISO/IEC 19790:2012 Information technology — Security techniques — Security requirements for cryptographic modules. Retrieved 2026-12-11, from https://www.iso.org/standard/52906.html

[^wiki-eal]: Wikipedia. (2026). Evaluation assurance level. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Evaluation_Assurance_Level

[^wiki-fips]: Wikipedia. (2026). FIPS 140-2. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/FIPS_140-2

[^thales-verify]: Thales Group. (2026, December 7). Verifying HSM authenticity. Luna Cloud HSM Documentation. Retrieved 2026-12-11, from https://thalesdocs.com/dpod/services/luna_cloud_hsm/extern/client_guides/Content/admin_partition/confirm/confirm_hsm.htm

[^kudelski-emudhra]: Kudelski Security Research. (2020, September). HSM firmware security research. Kudelski Security. Retrieved 2026-12-11, from https://research.kudelskisecurity.com/

[^wiki-tc]: Wikipedia. (2026). Trusted Computing. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Trusted_Computing

[^tcg-platform-cert]: Trusted Computing Group. (n.d.). Platform certificates. Retrieved 2026-12-11, from https://trustedcomputinggroup.org/technologies/platform-certificates/

[^anderson-tcpa]: Anderson, R. (2003, August). 'Trusted Computing' frequently asked questions. University of Cambridge. Retrieved 2026-12-11, from https://www.cl.cam.ac.uk/~rja14/tcpa-faq.html

[^gnu-trust]: Stallman, R. (2025). Can you trust your computer? GNU Project, Free Software Foundation. Retrieved 2026-12-11, from https://www.gnu.org/philosophy/can-you-trust.html

[^opentitan-home]: OpenTitan. (2026). OpenTitan: Open source silicon root of trust. Retrieved 2026-12-11, from https://opentitan.org/

[^lowrisc-opentitan]: lowRISC. (2019, November 5). Announcing OpenTitan, the first transparent silicon root of trust. Retrieved 2026-12-11, from https://lowrisc.org/news/announcing-opentitan-the-first-transparent-silicon-root-of-trust/

[^opentitan-partners]: OpenTitan. (2026). Partners. Retrieved 2026-12-11, from https://opentitan.org/partners/

[^opentitan-github]: GitHub. (2026). lowRISC/opentitan. Retrieved 2026-12-11, from https://github.com/lowRISC/opentitan

[^google-opentitan-2026]: Stoller, C., & Osorio, M. (2026, March 4). OpenTitan shipping in production. Google Open Source Blog. Retrieved 2026-12-11, from https://opensource.googleblog.com/2026/03/opentitan-shipping-in-production.html

[^aws-verify]: Amazon Web Services. (n.d.). Verify the identity and authenticity of your cluster's HSM. AWS CloudHSM Documentation. Retrieved 2026-12-11, from https://docs.aws.amazon.com/cloudhsm/latest/userguide/verify-hsm-identity.html

[^ms-mst]: Microsoft. (2026, June 14). About Microsoft's signing transparency ledger. Microsoft Learn. Retrieved 2026-12-11, from https://learn.microsoft.com/en-us/azure/confidential-ledger/about-microsoft-signing-transparency-ledger

[^sommerhalder-2023]: Sommerhalder, M. (2023). Hardware security module. In V. Mulder, A. Mermoud, V. Lenders, & B. Tellenbach (Eds.), Trends in data protection and encryption technologies. Springer, Cham. Retrieved 2026-12-11, from https://link.springer.com/chapter/10.1007/978-3-031-33386-6_16
