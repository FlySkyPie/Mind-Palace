# Snipe-IT 評價研究報告

## 摘要

Snipe-IT 是一款以 PHP/Laravel 撰寫的開源 IT 資產與授權管理系統(IT asset / license management),由 Grokability 主導開發,採 GNU AGPL v3.0 授權[^repo]。截至 2026 年 12 月,其 GitHub 倉庫累積約 **15,389 顆星、4,124 次 fork**,是開源 ITAM 領域中知名度最高的專案之一[^ghapi]。

整體評價為**高度正面但樣本量偏小**:G2 給予 4.6/5(27 則評論)、Capterra 4.4/5(23 則評論)、TrustRadius 8.5/10(僅 4 則)[^g2][^capterra][^trustradius]。使用者一致讚揚其**免費、無使用者與資產數量上限、開箱即用的借出/歸還(check-in/check-out)流程與條碼標籤**,並普遍認為它是「中小型 IT 團隊資產盤點需求的首選」。主要負面意見則集中在**自架安裝與升級困難、缺乏自動探索(agent)、不支援多租戶,以及官方支援偏弱**[^capterra][^reddit-limits]。

一句話總結:**若你只需要「誰手上有一台什麼設備」的單一事實來源(source of truth),且團隊有能力維運一台 LAMP/Docker 主機,Snipe-IT 是性價比極高的選擇;若你需要工單、CMDB、自動網路掃描或 MSP 多客戶隔離,則應轉向 GLPI 等較完整的方案**[^ossalt]。

---

## 一、專案基本資料

| 項目 | 內容 |
|---|---|
| 專案名稱 | Snipe-IT |
| 倉庫 | `github.com/grokability/snipe-it`[^repo] |
| 官網 | https://snipeitapp.com[^site] |
| 授權條款 | GNU Affero General Public License v3.0 (AGPL-3.0)[^ghapi] |
| 技術棧 | PHP(Laravel 框架)、伺服器端渲染(Livewire)[^maria] |
| 建立時間 | 2013-11-12[^ghapi] |
| GitHub 星數 | 15,389[^ghapi] |
| GitHub Fork 數 | 4,124[^ghapi] |
| 未結議題數 | 912[^ghapi] |
| 最新版本 | v8.8.6(發佈於 2026-12-04)[^releases] |
| 主要語言支援 | 55 種以上[^site] |

### 版本節奏

Snipe-IT 發版極其頻繁,單一年度即有多個版本,且常夾帶安全性修補。近期版本如下[^releases]:

```mermaid
timeline
    title Snipe-IT 近期版本
    2026-10-20 : v8.8.1 (673 個 commit、修復 77 個議題、81 項安全性修正)
    2026-10-21 : v8.8.2
    2026-10-22 : v8.8.3 (Docker Alpine PHP2SHELL 安全性修補)
    2026-11-20 : v8.8.4 (導入原生 MCP Server)
    2026-12-02 : v8.8.5 (453 個 commit)
    2026-12-04 : v8.8.6 (修正個人存取權杖 API 的偽 401 錯誤)
```

高頻發版是雙面刃:**安全性修補即時**是優點,但也意味著自架者必須持續追版,否則將暴露於已知漏洞之下[^maria]。

---

## 二、各評論平台評價匯總

| 平台 | 評分 | 評論數 | 備註 |
|---|---|---|---|
| G2 | **4.6 / 5** | 27 | 74% 五星、25% 四星,無四星以下;NPS 73[^g2] |
| Capterra | **4.4 / 5** | 23 | 96% 正面評價;客服子項僅 3.7[^capterra] |
| TrustRadius | 8.5 / 10 | 4 | 樣本極小[^trustradius] |
| AlternativeTo | 4 / 5 | 2 | 19 個「讚」、47 個替代方案[^altto] |
| SoftwareSuggest | 4.3 / 5 | 4 | 舊評論稱「未發現缺點」[^swsuggest] |
| Techjockey | 4 / 5 | 5 | 支援子項 3.7、88% 推薦[^techjockey] |
| SourceForge | 無資料 | 0 | 鏡像專案頁無任何評論[^sf] |
| PeerSpot | 無資料 | 0 | 已上架多個變體,但「尚未蒐集任何評論」[^peerspot] |
| SoftwareAdvice | 未上架 | 0 | 查無產品頁(其姊妹站 Capterra 則有 23 則)[^swadvice] |

### G2 細部滿意度(滿分 10)

| 面向 | 分數 |
|---|---|
| 易用性(Ease of Use) | 9.6 |
| 安裝容易度(Ease of Setup) | 8.9 |
| 符合需求(Meets Requirements) | 9.0 |
| 支援品質(Quality of Support) | 8.8 |

G2 資料中,導入時間約 1 個月、投資回收期約 10 個月,且被歸類於**成本最低的價格區間**[^g2]。

### Capterra 細部評分(滿分 5)

| 面向 | 分數 |
|---|---|
| 價格價值比(Value for Money) | **4.7** |
| 易用性(Ease of Use) | 4.3 |
| 功能性(Features) | 4.2 |
| 客戶服務(Customer Service) | **3.7** |

值得注意的對比:**「價格價值比」是最高分項,「客戶服務」則是最低分項**[^capterra]。

---

## 三、正面評價(使用者普遍讚揚之處)

1. **完全免費、無使用者與資產上限**:這是重複率最高的優點。「它是免費且開源的,可零成本管理無限的資產與使用者,這在 ITAM 工具中很罕見。」[^g2]
2. **借出/歸還工作流一流**:支援 Email 通知、EULA/使用條款電子簽章、驗收簽名、一鍵歸還,被形容為「業界最佳的 check-in/check-out 流程」[^ossalt]。
3. **高度可自訂**:自訂欄位、自訂資產模型、狀態標籤,「幾乎有無限的管理與追蹤可能性」[^capterra]。
4. **一旦安裝完成,日常操作直覺**:乾淨、現代、快速的介面,稱作「單一事實來源」以取代試算表[^g2]。
5. **條碼/QR 標籤與稽核軌跡完整**:特別適合 K-12 教育單位的 1:1 Chromebook 部署場景[^g2]。
6. **REST API 品質優良**:可與 PowerShell、MDT、Google Chat、DataStudio 等工具整合自動化[^capterra][^site]。
7. **雲端代管方案便宜**:每年 399.99 美元起,多位 r/sysadmin 使用者回報「穩定、自動備份、價格極佳、沒有中斷」[^g2][^pricing]。

---

## 四、負面評價(使用者普遍抱怨之處)

### 4.1 安裝門檻高(頭號抱怨)

- 「設定簡直是噩夢!」「安裝門檻高,需要具備網路/伺服器/IT 知識」[^capterra]。
- **非 git 的升級方式被官方形容為「遠為費工」且容易出錯**,專案強烈建議以 git 安裝,甚至提供「從手動安裝遷移到 git」的教學[^upgrading]。
- 倉庫命名空間由 `snipe/snipe-it` 改為 `grokability/snipe-it`,導致既有使用者的 git remote 失效,需手動 `git remote set-url origin` 才能升級[^upgrading]。
- 官方文件記錄了大量升級失敗情境:快取過期導致 401、`composer install` 逾時、缺少 `php-fileinfo`/`php-sodium`/`php-ldap` 等擴充、`ReflectionException: Class log does not exist`、`APP_URL` 不符導致 CSS/JS 404 等[^installissues][^commonissues]。
- 有評論指出「回復(rollback)到備份幾乎不可能」[^capterra]。
- 實測評測亦坦言:「我們承認初次安裝並不輕鬆,尤其對不熟悉命令列或網頁伺服器設定的人而言……我們花了不少時間才讓它在 Ubuntu VM 上跑起來。」[^workwize]
- 長期維運是持續負擔:「自架安裝需要伺服器、備份、安全性修補與升級。Snipe-IT 在 2026 年 8 月 11 日至 10 月 22 日之間就從 8.7.0 發到 8.8.3,而 10 月 21 日 Grokability 還要求所有使用者在 PHP 重大安全漏洞後更新 PHP。每一項都是伺服器擁有者的工作。」[^workwize]

### 4.2 官方支援偏弱

- Capterra 的客戶服務分數僅 **3.7/5**,是四個子項中最低[^capterra]。
- 免費版僅有 GitHub、Discord、Reddit 社群支援;**電話支援需購買約 4,999.99 美元/年的 Enterprise 方案**,標準支援方案為 449.99 美元/年[^support]。
- Reddit 使用者直言:「如果需要 Snipe-IT 的支援,你會有不愉快的經驗,他們的更新與修復也很慢」,該使用者最終轉向 ITFlow[^reddit-issue]。
- **未公佈 SLA**:官方未提供服務等級協議、資料處理附錄或代管主協議[^gh-issues]。
- **付費支援高於代管方案**:自架的 Standard Support(449.99 美元/年)甚至比最便宜代管方案(399.99 美元/年)還貴;官方解釋「在我們無法掌控的系統上支援軟體,困難度要高得多」[^support][^gh-issues]。

### 4.3 缺乏自動探索(Agent)

- 「沒有自動網路掃描是很大問題,純靠人工很難追蹤所有資產」「它沒有 agent 可以把硬體、保固、軟體資訊推送到 Snipe-IT」[^capterra]。
- MDM/RMM 同步轉接器(Intune、Jamf、Kandji 等 26 種)直到 v8.8(2026 年 9 月)才導入,**且仍處於 beta 階段**[^site][^maria]。

### 4.4 手動維護導致資料過時、難以規模化

- 「Snipe 對小公司是好工具,但非自動化的資產工具無法良好擴展,最終會導致高維護成本或低準確度。」(多家 MSP 與 250 人規模組織重複提及)[^g2]
- 若沒有外部腳本或 API 整合,資產紀錄會逐漸陳舊[^openmsp]。
- **規模化的臨界點**:綜合使用者回報,問題大約在**數千項資產**開始浮現,5,000 項以上會明顯感受到清單與搜尋的延遲[^gh-issues]。這也解釋了為何評論普遍認為它「對小公司很好,但無法良好擴展」[^g2]。

### 4.5 其他功能缺口

| 缺口 | 說明 |
|---|---|
| 無多租戶(Multi-tenancy) | MSP 最大痛點,只能靠自訂欄位/地點變通,或為每個客戶建一套實例[^openmsp] |
| 無工單/ITSM/CMDB | 無事件、問題、變更管理,也無法建立真正的相依性圖[^ossalt] |
| 無 GPS/即時定位 | 地點只是標籤,不是座標[^openmsp] |
| 無預約(Reservation)功能 | 只有「申請(request)」,沒有未來時段預約[^g2] |
| 報表深度不足 | G2 抱怨標籤包含「報表不足」[^g2] |
| 標籤列印對位困難 | 「自動產生的標籤幾乎無法正確對齊,多數人乾脆輸出 PDF 重新排版」[^g2] |
| 介面偏舊 | 「介面感覺有點過時,有待改善」[^g2] |
| 無 RFID 整合 | 多次被點名[^capterra] |
| 無訂閱管理 | 「我想要能一併涵蓋訂閱管理,最後因此改用了 Asset Panda。」[^gh-issues] |
| 無 Intune 原生整合(舊版) | 「不會與 Intune 同步」,直到 v8.8 才新增(仍為 beta)[^gh-issues][^site] |
| 消耗品 UX 不佳 | 「有沒有修好那個每次都要手動編輯總數量才能新增消耗品的問題?」(2026 年仍為「還沒」)[^gh-issues] |
| 功能請求接受度低 | 有使用者認為團隊「非常抗拒加入社群要求的功能」,推測與其賣代管方案有關[^gh-issues] |

### 4.6 效能議題

效能問題是**抱怨量最大的一項**,在 GitHub 議題與使用者回報中呈現一致的模式。

- **資產量大時反覆出現的緩慢**:擁有 5,000 至 35,000 項資產的使用者回報,資產清單每頁載入可耗時 **3 分鐘以上**。一位擁有約 9,269 項資產的使用者表示,「All Ready to Deploy」檢視「要 3 分 30 秒才能把畫面填滿」,另一個頁面又要再 3 分鐘。另一位擁有 15,000 項資產、20 個自訂欄位的使用者回報,每頁顯示 1,000 列會讓**瀏覽器分頁的 RAM 用量飆到 2.7 GB**,載入需 30 至 40 秒[^gh-issues]。
- **間歇性 10 至 35 秒延遲**:2026 年 8 月的議題描述「間歇但可重現」的效能問題,即使已設定約 2 GB 的 InnoDB buffer pool 並啟用 OPcache,許多頁面仍需 **10 至 35 秒**載入,影響範圍涵蓋資產詳細頁、資產清單、搜尋、授權管理與管理頁面[^issue19531]。
- **「警示選單」效能漏洞**:v8.7.2 的修補解決了頂部導覽列警示選單導致的極端緩慢問題,該問題在資料庫僅 8 MB 時也會發生,使用者發現**關閉該設定即可立即恢復效能**[^gh-issues]。
- **根本原因**:`action_logs` 資料表(記錄每一次借出/歸還)經常以子查詢方式被存取,易成為瓶頸。雖然索引逐步補上,但 **N+1 查詢模式與大型 `action_logs` 資料表上的複雜子查詢**,自至少 v4.3(2018 年)以來即持續造成問題[^gh-issues]。
- **瀏覽器端問題**:自訂欄位過多時,儲存表格偏好的 cookie 會超出瀏覽器上限(「空白表格 / 400 錯誤:標頭過大」)。官方文件建議將 `cookieStorage` 改為 `localStorage`[^commonissues]。
- 有實測案例指出,應用從毫秒級惡化到數十秒,純粹是因為 MySQL Burstable SKU 的點數用盡,亦即**效能高度依賴資料庫資源調校**(buffer pool、SKU、OPcache 需自行優化)[^fennell]。
- IIS 環境另有「隨機變慢」問題,肇因於 Microsoft Defender 掃描 `storage/framework/views`[^commonissues]。

### 4.7 升級與遷移的痛苦

- **GitHub 議題追蹤器中有 136 個以上帶有「upgrade+broke」標籤的議題**。從 v6.X 跳到 v8.5 之類的大版本升級會產生「500 伺服器錯誤」;即使是 v7.0.9 → v7.0.15 這類小版本升級,也出現過資料庫遷移錯誤[^gh-issues]。
- **伺服器遷移不可靠**:議題 #12004 記錄了一位使用者「照著指南做」搬遷到新伺服器,卻因遷移「把資料全部清空」而反覆卡在 preflight 階段[^gh-issues]。
- **升級後需執行多道手動步驟**(清除 config、route、view、debugbar、event 快取與編譯檔案,並執行 `composer dump-autoload`);官方文件甚至自承「遇到怪錯誤時,只要記得執行下列指令,許多問題即可解決」[^upgrading]。
- **約 3 個月內發佈 8 個小版本**:2026 年 8 月至 12 月間從 v8.7.0 一路發到 v8.8.6,意味著自架者大約**每兩週就要升級一次**[^gh-issues][^releases]。
- 一位 Reddit 使用者總結:「對一件我覺得應該很直覺的事來說,付出的心力與維護成本實在太高了。」[^gh-issues]

### 4.8 授權與安全考量

- **AGPL-3.0 是強 copyleft 授權**。其第 13 條「網路互動條款」規定:若你修改 Snipe-IT 並以可經網路存取的形式提供服務,就**必須免費向所有與之互動的使用者提供完整的對應原始碼**[^agpl]。
- **這曾阻礙企業採用**。Grokability 自家的部落格即坦承:「這個授權絕對允許你執行這些程式碼,即使在企業環境中亦然,但有些企業會感到不安,因為他們擔心一旦與 GPL 程式碼『混合』,就會被迫釋出自己的專有原始碼。這是合理的顧慮。」[^agpl]
- **授權的另一面(官方觀點)**:AGPL 可防止 Amazon 等大企業把 Snipe-IT 包裝成專有產品卻不願回饋改進[^agpl]。
- 專案歷史上累積約 134 個已知 CVE(其中 2 個為 critical),因此安全性修補發版頻繁[^maria]。
- 有 Hacker News 評論者強烈反對在 Grokability 雲端上啟用 LDAP/AD 同步,理由是「LDAP Sync 以 OpenLDAP 協定取得明文密碼,並以他們掌控的 APP_KEY 加密」;自架可規避此疑慮[^g2]。

---

## 五、商業模式與定價

Snipe-IT 軟體本身**永遠免費**,付費項目僅為代管與支援[^pricing][^site]。

### 代管(Hosted)方案

| 方案 | 年繳 | 月繳 |
|---|---|---|
| 自架(Self-Hosted) | 免費 | — |
| Basic Hosting | 399.99 美元/年 | 39.99 美元/月 |
| Small Business Hosting | 999.99 美元/年 | 99.99 美元/月 |
| Dedicated Hosting(小型) | 2,499.99 美元/年 | 249.99 美元/月 |
| Medium Dedicated | 5,000 美元/年 | 需洽詢 |
| Large Dedicated | 7,500 美元/年 | 需洽詢 |

- 所有代管方案皆為**使用者與資產數無上限**,差異在於 API 呼叫速率、TLS 憑證、自動備份、自動升級、LDAP 同步頻率、IP 限制、私有伺服器等[^pricing]。
- 雲端平台宣稱提供 **99.99% SLA 上線保證**,資料中心遍佈奧勒岡、北維吉尼亞、聖保羅、愛爾蘭、倫敦、法蘭克福、新加坡、首爾、海德拉巴、開普敦、雪梨、蒙特婁等地[^site]。

### 支援方案(自架者適用)

| 方案 | 價格 | 內容 |
|---|---|---|
| 社群支援 | 免費 | GitHub Issues / Discussions、Reddit、Discord(官方人員亦會參與)[^support] |
| Standard Support | 449.99 美元/年 | Email/工單支援、安裝與升級協助、優先功能請求[^support] |
| Enterprise Support | 4,999.99 美元/年 | 上述全部 + 電話支援 + 私有 Slack 頻道 + API 整合協助 + 安全性問卷[^support] |

付款僅接受信用卡/簽帳卡訂閱,**不支援採購訂單(PO)**[^support]。

---

## 六、與替代方案比較

### 6.1 定位差異

```mermaid
graph LR
    A[OCS Inventory<br/>代理程式盤點/探索] -->|餵入資料| B[GLPI<br/>ITSM + ITAM 全套]
    C[Snipe-IT<br/>專注資產追蹤] -->|僅借出/歸還| D[單一事實來源]
    E[Lansweeper<br/>無代理網路探索] -->|僅探索| F[無生命週期管理]
```

- **Snipe-IT**:專注的資產追蹤器。「把資產管理做到極致,並拒絕做其他事。」[^ossalt]
- **GLPI**:完整 ITSM + ITAM 套件(GPL-3.0),資產管理只是其中一個模組,另含工單、問題、變更、CMDB、合約、專案、知識庫[^ossalt][^wiki-glpi]。
- **OCS Inventory**:代理程式式盤點/探索引擎,**通常用來餵資料給 GLPI**,而非獨立的 ITAM 解答;GLPI 自 v10 起已內建 GLPI Agent,不再必須搭配 OCS[^wiki-ocs]。

### 6.2 功能對照

| 面向 | Snipe-IT | GLPI |
|---|---|---|
| 主要焦點 | 硬體/軟體資產追蹤、借出歸還 | ITSM + 資產管理 |
| 工單/服務台 | 無 | 事件、請求、問題、變更 |
| 自動盤點 | 無(手動/CSV/API) | 有(GLPI Agent + SNMP 網路探索) |
| CMDB/相依性 | 基本資產連結 | 真正的相依性圖 |
| 條碼/QR 標籤 | 核心功能 | 需外掛 |
| 授權管理 | 強(席次、到期、重指派) | 強 + 軟體稽核合規 |
| 合約/供應商/預算/折舊 | 僅採購紀錄 | 完整財務模組 |
| 多租戶 | 無 | 成熟 |
| 外掛生態 | 小 | 大(內建市集) |
| 資源佔用(500 資產) | 約 512 MB RAM / 50 MB DB | 約 1 GB RAM / 150 MB DB |
| 易用性(G2) | 9.6 | 8.6 |
| 授權 | AGPL-3.0 | GPL-3.0 |
| 成本 | 自架免費;代管 399.99 美元/年起 | 自架免費;GLPI Network 雲端約 €19/代理/月 |

### 6.3 G2 同類產品評分對照

| 產品 | 評分 | 評論數 |
|---|---|---|
| IT Glue | 4.6 | 721 |
| **Snipe-IT** | **4.6** | **27** |
| GLPI | 4.5 | 42 |
| Lansweeper | 4.4 | 69 |

Snipe-IT 評分與 IT Glue 並駕齊驅,但**樣本量僅 27 則,證據基礎遠較薄弱**,解讀時須保留[^g2]。

### 6.4 常見替代方案

- **BlueTally**:被形容為「基本上就是預載大量整合的 Snipe-IT」,首個付費方案即含 Intune/Jamf 同步(約 199 美元/月)[^g2]。
- **Reftab**:小型 IT 團隊最常被推薦的代管替代品(免費 50 資產)[^g2]。
- **Lansweeper**:無代理網路探索,但無借出歸還與折舊功能[^g2]。
- **AssetTiger**:最便宜(20 美元/月、500 資產、使用者無限),但無 MDM 同步[^g2]。
- **ITFlow、Setyl、AssetSonar、NinjaOne、Freshservice**:Reddit 使用者離開 Snipe-IT 後的去處,主因是需要整合工單、自動化或按使用者計費的 SaaS 模式[^g2]。
- **NetBox**:資料中心/CMDB 式追蹤場景下被推薦取代 Snipe-IT[^g2]。

---

## 七、適用場景建議

| 情境 | 建議方案 |
|---|---|
| 中小企業/學校/非營利組織追蹤 50–1,000 台筆電、手機與授權,工單系統已另有其人 | **Snipe-IT**(絕大多數 1,000 資產以下團隊的正解)[^ossalt] |
| 已使用 MDM(Jamf/Intune/Mosyle),想要乾淨的「誰有什麼」事實來源 | **Snipe-IT**(API + MDM 轉接器 + 條碼稽核) |
| 1:1 裝置部署、頻繁到離職、定期資產稽核 | **Snipe-IT**(借出 + EULA 簽章 + 行動掃描) |
| 1–5 人的 IT 團隊,只需單純的資產清冊 | **Snipe-IT** |
| 需要工單與資產在同一系統,且希望在工單上看到裝置紀錄 | **GLPI** |
| 需要 ITIL 流程(事件/問題/變更)、CMDB、SLA、合約、預算、折舊 | **GLPI** |
| 受監管/公部門(教育、醫療、政府),需多實體/多租戶 | **GLPI** |
| 希望機器自動回報硬體/軟體資訊而不需腳本 | **GLPI**(+ GLPI Agent) |
| 大型機隊需盤點 + 套件派送/漏洞掃描作為獨立層 | **OCS Inventory 3.x** 餵入 GLPI |
| 偏好代管、降低維運負擔 | Snipe-IT Basic Hosting(約 400 美元/年)或 GLPI Network 雲端(約 €19/代理/月) |

最常見的錯誤(依 OSSAlt 觀點)是:**為了一個 Snipe-IT 只需四分之一維運心力即可處理的情境,卻選擇了 GLPI**。GLPI 的深度,對只想維護一份準確清冊的團隊而言是負擔;而 Snipe-IT 的侷限性,對日後需要工單與 CMDB 的團隊則是死路[^ossalt]。

---

## 八、批判性來源反思

1. **評論樣本量普遍偏小**:G2 僅 27 則、Capterra 23 則、TrustRadius 4 則。與 IT Glue(721 則)相較,Snipe-IT 的統計顯著性明顯不足,單一極端評論的影響力會被放大[^g2][^capterra][^trustradius]。
2. **比較類文章的商業動機**:多數「Snipe-IT vs GLPI」比較頁帶有行銷或聯盟連結性質(Tequipy 的文章本身是自家產品的廣告、mspcompared 含聯盟連結、adminhubplus 自承兩套產品都未實際安裝)。相對地,OSSAlt、Wikipedia 條目與官方文件較具事實依據[^ossalt][^wiki-glpi]。
3. **負面評論存在生存者偏差**:自架產品的評論者多半是「已成功安裝」的人,安裝失敗者往往不會留下評論,因此安裝難度可能被低估。
4. **官方資訊與第三方評論的落差**:官方宣稱功能豐富(v8.8 新增 26 種 MDM 轉接器、MCP Server),但第三方評論者多認為這些整合「仍屬 beta、不夠成熟」,兩者需交叉檢視[^site][^g2]。
5. **時效性**:本報告資料以 2026 年 12 月為準。Snipe-IT 發版頻繁,功能缺口(如多租戶、自動探索)可能快速變動,建議讀者查閱最新 release notes[^releases]。
6. **CVE 數量不宜單獨解讀**:約 134 個歷史 CVE 看似驚人,但與「高頻發版、積極修補」互為因果,須與同類專案橫向比較才有意義[^maria]。

---

## 結論

Snipe-IT 是**開源 IT 資產管理領域的標竿專案**:15,000 顆星、AGPL 授權、完全免費且無資產/使用者上限、借出歸還流程與 API 品質俱佳,在 G2 與 Capterra 分別取得 4.6/5 與 4.4/5 的高分。

其**代價**在於:自架安裝與升級門檻高、缺乏自動探索 agent、不支援多租戶、報表深度有限,且官方支援(尤其免費版)偏弱,客服評分僅 3.7/5。

因此,**最適合的對象是「1,000 資產以下、具備基本維運能力、只需要一份準確資產清冊」的中小型 IT 團隊**;若需求延伸到工單、CMDB、ITIL 流程或 MSP 多客戶隔離,則 GLPI 等較完整的 ITSM/ITAM 套件會是更務實的選擇[^ossalt]。

---

## 參考文獻

[^repo]: Grokability. (n.d.). *Snipe-IT: A free open source IT asset/license management system* [Source code repository]. Retrieved 2026-12-11, from https://github.com/grokability/snipe-it

[^ghapi]: GitHub. (2026). *Repository data for grokability/snipe-it* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/grokability/snipe-it

[^releases]: GitHub. (2026). *Releases - grokability/snipe-it* [Data file]. Retrieved 2026-12-11, from https://api.github.com/repos/grokability/snipe-it/releases

[^site]: Grokability. (n.d.). *Snipe-IT - Open source IT asset management*. Retrieved 2026-12-11, from https://snipeitapp.com/

[^pricing]: Grokability. (n.d.). *Pricing*. Retrieved 2026-12-11, from https://snipeitapp.com/pricing

[^support]: Grokability. (n.d.). *Support*. Retrieved 2026-12-11, from https://snipeitapp.com/support

[^g2]: G2. (2026). *Snipe-IT reviews*. Retrieved 2026-12-11, from https://www.g2.com/products/snipe-it/reviews

[^capterra]: Capterra. (2026). *Snipe-IT reviews*. Retrieved 2026-12-11, from https://www.capterra.com/p/150016/Snipe-IT/reviews/

[^trustradius]: TrustRadius. (2026). *Snipe-IT reviews and ratings*. Retrieved 2026-12-11, from https://www.trustradius.com/products/snipe-it

[^altto]: AlternativeTo. (n.d.). *Snipe-IT: Reviews and alternatives*. Retrieved 2026-12-11, from https://alternativeto.net/software/snipe-it/

[^swsuggest]: SoftwareSuggest. (n.d.). *Snipe-IT reviews*. Retrieved 2026-12-11, from https://www.softwaresuggest.com/snipe-it

[^techjockey]: Techjockey. (n.d.). *Snipe-IT details and reviews*. Retrieved 2026-12-11, from https://www.techjockey.com/detail/snipe-it

[^sf]: SourceForge. (n.d.). *Snipe-IT mirror*. Retrieved 2026-12-11, from https://sourceforge.net/projects/snipe-it.mirror/

[^peerspot]: PeerSpot. (n.d.). *Snipe-IT reviews*. Retrieved 2026-12-11, from https://www.peerspot.com/products/snipe-it-open-source-asset-management-powered-by-turnkey-linux-reviews

[^swadvice]: SoftwareAdvice. (n.d.). *Snipe-IT*. Retrieved 2026-12-11, from https://www.softwareadvice.com/

[^workwize]: Workwize. (n.d.). *Snipe-IT review*. Retrieved 2026-12-11, from https://www.goworkwize.com/blog/snipe-it-review

[^gh-issues]: Grokability. (n.d.). *Issues - grokability/snipe-it*. Retrieved 2026-12-11, from https://github.com/grokability/snipe-it/issues

[^agpl]: Grokstar. (2022, August). *Why AGPL as the Snipe-IT license?* Retrieved 2026-12-11, from https://grokstar.dev/business/2022/08/why-agpl-as-the-snipe-it-license/

[^ossalt]: OSSAlt. (2026). *Snipe-IT vs GLPI 2026*. Retrieved 2026-12-11, from https://ossalt.com/guides/snipe-it-vs-glpi-2026

[^wiki-glpi]: Wikipedia. (n.d.). *GLPI*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/GLPI

[^wiki-ocs]: Wikipedia. (n.d.). *OCS Inventory*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/OCS_Inventory

[^upgrading]: Snipe-IT Documentation. (n.d.). *Upgrading*. Retrieved 2026-12-11, from https://snipe-it.readme.io/docs/upgrading

[^installissues]: Snipe-IT Documentation. (n.d.). *Installation issues*. Retrieved 2026-12-11, from https://snipe-it.readme.io/docs/installation-issues

[^commonissues]: Snipe-IT Documentation. (n.d.). *Common issues*. Retrieved 2026-12-11, from https://snipe-it.readme.io/docs/common-issues

[^issue19531]: Grokability. (2026). *Issue #19531: Slow page loads*. Retrieved 2026-12-11, from https://github.com/grokability/snipe-it/issues/19531

[^fennell]: Fennell, R. (n.d.). *Why is my Snipe-IT instance suddenly slow?* Retrieved 2026-12-11, from https://blog.richardfennell.net/posts/why-is-my-snipeit-instance-suddenly-slow/

[^openmsp]: OpenMSP. (2026). *Snipe-IT review*. Retrieved 2026-12-11, from https://www.openmsp.ai/blog/snipe-it-review

[^reddit-limits]: Reddit. (2024). *What are the limitations of using Snipe-IT for IT asset management?* Retrieved 2026-12-11, from https://www.reddit.com/r/ITManagers/comments/1desxz8/what_are_the_limitations_of_using_snipeit_for_it/

[^reddit-issue]: Reddit. (n.d.). *Need a good asset management software*. Retrieved 2026-12-11, from https://www.reddit.com/r/sysadmin/comments/1isewng/need_a_good_asset_management_software/

[^maria]: Tech.co. (n.d.). *Snipe-IT review*. Retrieved 2026-12-11, from https://tech.co/asset-tracking/snipe-it-review
