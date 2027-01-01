# 機械設計公司導入資料治理的案例調查

## 摘要

答案是「有，但名稱通常不叫資料治理」。機械設計與機械製造業者的公開案例，多數以**PLM／BOM 資料治理**（零件主檔、設計 BOM 與製造 BOM 整合、設計變更管理）、**主資料管理（MDM）**、或**設計知識的標準化**的形式出現，而非獨立的資料治理平台專案。日本製造業是目前可查到案例密度最高的地區；歐美案例則集中在工具機／重機械集團的 MDM 與資料目錄導入。

依現有公開資料，最有代表性的具名案例包括：Ricoh（設計／製造／服務整合 BOM，約 1 萬名開發人員使用）、Ahresty（全球 12 個製造據點的 CAD 與 Excel 屬性資料統管）、SUBARU（以品番為核心鍵的全社資料目錄，約 400 項資料資產）、三菱電機（2026 年日本數據管理大賞「數據治理獎」）、HILLTOP（2023 年同獎項得主）[^ricoh][^ahresty][^subaru][^dmc2026][^dmc2023]。

---

## 一、範疇界定：機械設計的「資料治理」實際長什麼樣

機械設計部門的資料治理，依照治理對象與目的，可分成三層。公開案例多半只做到其中一層或兩層，這也是評估案例時最常被忽略的差異。

```mermaid
flowchart TD
    A["機械設計資料治理的治理對象"] --> B["第 1 層：設計產出物治理<br/>圖面、3D 模型、版本、審核流程"]
    A --> C["第 2 層：主資料與 BOM 治理<br/>品番、零件主檔、EBOM／MBOM／SBOM、設變"]
    A --> D["第 3 層：企業級資料治理<br/>資料目錄、業務詞彙表、資料擁有者、資料品質"]
    B --> C
    C --> D
```

- **第 1 層（設計資料管理）**：把紙本圖面、Excel 台帳、個人電腦內的 CAD 檔，收斂到 PDM／PLM，建立版本與審核流程。日本中小型機械設計公司的案例多屬此類。
- **第 2 層（主資料與 BOM 治理）**：以品番（part number）作為主鍵，串接設計 BOM（EBOM）、製造 BOM（MBOM）、服務 BOM（SBOM），並治理設計變更（設變）的生效批次。這是機械業真正稱得上「治理」的部分。
- **第 3 層（企業級資料治理）**：資料目錄、詞彙表、資料擁有者（data owner／steward）、資料品質規則，通常由集團總部發起，涵蓋研發、製造、供應鏈、售後服務等多個部門。

值得注意的是，三層之間常常是「倒著做」的：企業先在總部層級建了資料目錄，才發現設計部門的 BOM 資料根本無法對接，因為品番規則不統一。

---

## 二、具名案例一覽

| 公司 | 產業別 | 治理型態 | 具體做法 | 公開成果 | 來源日期 |
|---|---|---|---|---|---|
| **Ricoh（日本）** | 數位複合機、印表機 | 第 2 層 | 導入 PTC Windchill，建構設計／製造／服務統合 BOM，並與生產、服務系統雙向連動；採 Fit to Standard 不做客製 | 全球設計與製造據點約 1 萬名開發人員使用；跨工程、跨部門技術資訊檢索性提升；產品故障原因特定與對策加速 | 2025-01-14[^ricoh] |
| **Ahresty（日本）** | 鋁壓鑄 | 第 1、2 層 | 以 Windchill 統管 3D CAD、原來放在 Excel 台帳的相關資料（品番、管理番號等）與舊圖面管理工具資料，全部轉為 PLM 屬性；全球 12 個製造據點同步上線 | 1GB 以上大容量資料於據點間傳輸時間減少 70%；設計資料管理工時降為不到原先一半；資料一元化與承認規則可對客戶說明內控 | 2023-08-02[^ahresty] |
| **SUBARU（日本）** | 汽車 | 第 3 層（以品番為核心） | 導入 Informatica IDMC 與 Enterprise Data Catalog，以三個鍵串接全車生命週期資料：品番（企劃／開發）、VIN（供應鏈／量產）、顧客 ID（CRM）；資料血緣自動視覺化 | 約 400 項資料資產完成編目；跨部門資料整合；標準化無程式碼處理；管理層認為投資報酬「超出預期」 | 無標示日期，取用日 2027-01-01[^subaru] |
| **三菱電機（日本）** | 綜合電機、機械 | 第 3 層 | 2025 年 5 月發布「データ活用宣言」；設立 AI／資料治理推動委員會，下轄 AI 治理主管部門與資料治理主管部門；建全社資料平台，要求在部門存放資料時即確保資料品質，並具存取控制與監視 | 同時達成資料適正管理與資料利用促進；2026 年日本數據管理大賞「數據治理獎」；被評價為大規模製造業的全社治理制度模型 | 2026-03-05[^dmc2026] |
| **HILLTOP（日本）** | 鋁切削、試作加工 | 第 1 層＋第 2 層 | 將職人調機經驗數位化為「HILLTOP System」，調機參數由約 800 項整理至 25 項；每月生產 3,000～4,000 件客製試作品 | 2023 年日本數據管理大賞「數據治理獎」；被定位為其資料治理評選主因 | 2023-03-07[^dmc2023] |
| **PFU テクノワイズ（日本）** | 試作機、多品種少量 | 第 2 層 | 以改善活動累積的資料模型為基礎，從訂單資料自動生成 EBOM、作業指示書、測試程式（含治具規格、螺栓扭力順序） | 80% 品項為 10 件以下少量，仍維持高良率與短交期；2023 年同大賞「建模獎」 | 2023-03-07[^dmc2023] |
| **Yamaha（日本）** | 樂器、音響 | 第 2 層 | 定義「Yamaha 製造模型」，把工序設計資訊整合進 BOM，形成 BOP（Bill of Process）與 BOR（Bill of Resource），並以 BI 視覺化 | 導入 IoT 實績管理後半年，薩克斯風組立生產效率提升 16%，產線平衡提升 20%；由經驗與直覺轉為資料驅動 | 無標示日期，取用日 2027-01-01[^yamaha] |
| **YKK（日本）** | 拉鍊、生產設備 | 第 1 層 | 針對自家生產設備的設計資料，導入電氣設計 3D CAD 與 PDM，集中管理設備設計資料與 BOM | 設計與製造間品質一致、海外據點共用設計資料 | 2025-01-08[^ykk] |
| **Komatsu（日本）** | 營建機械、礦山機械 | 第 2、3 層 | 公開徵才資訊顯示其 PLM 架構為 Siemens Teamcenter X（SaaS）＋ SAP S/4HANA ＋ SAP MDG，透過 PLMSI 雙向交換品番、BOM、變更對象、分類與效力；同時執行舊 PDM 資料的清理、對應與遷移 | 同時管理 Solid Edge、SolidWorks、Inventor、Creo 四種 CAD；全社 SAP MDG 導入進行中 | 2026-11-06[^komatsu] |
| **Hitachi Construction Machinery（日本）** | 重機械 | 第 3 層（政策面） | 2023 年公布集團「資料治理政策」，明定機具運轉資料、客戶資料的蒐集目的（23 項，含 R&D、設計、工程、生產）、保存期間（原則為該機型停產後 30 年）、跨國傳輸規則與資料歸屬原則 | 政策明定客戶使用產品與服務所產生的資料歸客戶所有；以 ISO/IEC 27001 為基準 | 2023-10-01[^hcm] |
| **Gray Construction（美國）** | 工業設計施工、特殊設備製造 | 第 3 層 | 導入 Informatica Cloud Data Governance & Catalog，統合 200 個應用程式、25 個系統；採「Minimum Viable Governance」模式，以 KPI 驗證包作為信任憑證 | 解決跨事業單位「淨營收」「施工起始日」定義不一致；為 ISO 27001 認證與後續 AI 應用奠基 | 無標示日期，取用日 2027-01-01[^gray] |
| **Georgia-Pacific（美國）** | 建材、紙製品製造 | 第 3 層 | 以 Alation 建內部平台「GP Data Pulse」，整合 30 個資料來源，接上資料品質工具與資料血緣，並搭配 11 個 AI agent | 聲稱單一年度透過跨廠備品互通節省約 2,500 萬美元；目錄使用者由 300～400 人增至 1,100 人以上 | 無標示日期，取用日 2027-01-01[^gp] |
| **Siemens（德國）** | 工業設備、自動化 | 第 3 層 | 以 Pega 建立全球主資料管理（GMDM）流程平台，整合 140 個以上 ERP（其中 70 多個 SAP 實例）的業務夥伴主資料；另有 Teamcenter 層級的 PLM 資料管理 | 客戶建檔時間縮短 65%；80% 共通流程標準化；系統涵蓋 80 多國、85,000 名使用者 | 無標示日期，取用日 2027-01-01[^siemens] |

---

## 三、共通模式

把上表橫向看，具名案例呈現幾個一致的模式：

1. **品番（part number）是治理的錨點。** SUBARU 明確以品番、VIN、顧客 ID 三鍵串接[^subaru]；Komatsu 的 PLM 與 SAP 交換以品番與物料主檔為單位[^komatsu]；Ricoh 的統合 BOM 亦以設計 BOM 的品番結構為基礎[^ricoh]。換言之，機械設計的資料治理成敗，多半繫於品番編碼規則與品番生命週期的管理。
2. **Excel 與紙本是共同起點。** Ahresty 把 Excel 台帳轉為 PLM 屬性[^ahresty]；NGK／NTK 把約 6 萬品番的紙本設計資訊數位化，設計效率提升一倍以上[^ntk]；YKK 針對設備設計資料導入 PDM[^ykk]。這說明「資料治理」在第一線的實質內容常常就是「把設計資料從檔案系統搬進有版本與權限的系統」。
3. **不做客製（Fit to Standard）被視為成功前提。** Ricoh 明確採 Fit to Standard、不寫 add-on[^ricoh]；Ahresty 亦以「不客製即可滿足需求」為選型決定因素[^ahresty]。反面的失敗案例則顯示，把低價 BOM 套裝硬套在多階 BOM 與設變流程上，客製費用會失控並最終退回 Excel[^ripla]。
4. **治理成效以「業務指標」而非「資料指標」驗收。** 例如 Yamaha 的生產效率 16%[^yamaha]、Ahresty 的傳輸時間 70%[^ahresty]、Georgia-Pacific 的備品互通金額[^gp]、Gray 的 KPI 定義衝突解決[^gray]。與治理成熟度模型式的自評分數相比，這些案例幾乎都用可量化的業務數字收尾。
5. **日本大企業近年將資料治理上抬到董事會層級。** 三菱電機把資料治理定位為「DX 加速的護欄」，並在 2025 年發布資料活用宣言[^dmc2026]；Hitachi Construction Machinery 則把資料治理政策公開上網[^hcm]。這與 2024～2026 年 AI 應用需要可信資料的背景一致。

---

## 四、證據限制與批判性反思

引用這些案例時，需要留意以下幾點：

- **來源多為廠商與獎項主辦方。** 案例頁面由 PLM／MDM 供應商（日立解決方案、Informatica、Alation、Pega）或獎項主辦單位（日本データマネジメント・コンソーシアム）發布，成效數字均為自述，未見第三方稽核；「70% 傳輸時間減少」「節省 2,500 萬美元」等應視為廠商宣稱而非獨立驗證的數據[^ricoh][^ahresty][^gp]。
- **部分頁面無日期。** Informatica、Alation、Pega、WingArc 的案例頁均未標示發布日，本報告以取用日 2027-01-01 標記，讀者若需引用應以存取日期為準[^subaru][^gray][^gp][^siemens][^yamaha]。
- **Komatsu 的證據屬於間接證據。** 該公司公開的 PLM 與 SAP MDG 架構資訊來自招募頁面，而非正式案例發表；招募頁反映的是現行配置與專案方向，不等於已驗收的成果[^komatsu]。
- **日文案例的匿名比例高。** 日立解決方案 PLM 案例庫中有多個「重機械製造業 A 社」「一般機械器具製造業 D 社」的匿名案例，只能作為模式參考，不能作為單一企業的實證。
- **查無 ISO 8000 的機械業具名案例。** 以 ISO 8000（資料品質）為名的製造業導入案例，現有可及資料中沒有具名且可驗證者；相關提及多來自廠商行銷素材。若研究目的在於標準對應，建議改以 PLM／MDM 案例為實證基礎。
- **歐美案例多為「製造業」而非「機械設計」。** Georgia-Pacific、Gray Construction 屬於廣義製造與工程，但其治理對象是企業資料目錄與 KPI 定義，不是設計 BOM；與日本案例的治理層次不同，不宜直接類比。

---

## 五、補充：由品質與稼働資料延伸至設計的案例

另有幾家機械與汽車業者，其公開案例不以「設計 BOM」為主題，而是以品質資料、稼働資料的統一治理為起點，再把結果回饋到設計與改善：

- **村田製作所**：以 SAS Quality Lifecycle Analysis 作為資料倉儲樞紐，整合自 1990 年代起運作的品質系統 PRASS、設備內部感測資料（溫度、水溫、空氣中粒子）、工廠設施溫度資料與現場技術者自行蒐集的資料，讓跨工程分析不需先做大量資料清理；公司以年營收約 6,000 億日圓、改善 1% 約當 60 億日圓作為效益框架[^murata]。
- **Volvo Trucks／Mack Trucks**：以連網卡車的遠端診斷與預防維護為核心，即時處理 17.5 萬輛以上卡車的感測資料，工程部門與分析團隊協作把結果回饋設計；宣稱診斷時間減少 70%、維修時間減少 25%[^volvo]。
- **Lockheed Martin**：以航空機隊的感測資料治理為主，每小時飛行產生 72,000 列資料，並建立超過 300 種航空器零件的中央倉儲，宣稱資料清理時間減少 95%[^lockheed]。

這些案例的共同點是資料治理的對象為「產品使用中的資料」，而非開發階段的資料；與日本 PLM 案例（治理設計產出物與 BOM）形成互補，實務上透過品番與機型編號對接兩者。

## 六、若要在機械設計公司落地，可參考的最小起步

綜合上述案例，文獻中反覆出現的最小可行路徑為：先固定品番編碼與零件主檔規則，再處理 EBOM／MBOM 對應與設變歷史，最後才擴及企業級資料目錄。此順序與日本案例的實際演進一致——先有 PLM 上的 BOM 一元化（Ricoh、Ahresty），才有以品番為核心鍵的全社資料編目（SUBARU）[^ricoh][^ahresty][^subaru]。反之，若先建資料目錄卻未統一設計部門的品番與 BOM 結構，目錄將難以沉澱可用的設計資料。

---

## 參考文獻

[^ricoh]: Hitachi Solutions. (2025-01-14). *PLMソリューション Windchill、産業IoTプラットフォーム ThingWorxの導入事例 株式会社リコー様*. https://www.hitachi-solutions.co.jp/plm/case04/

[^ahresty]: Hitachi Solutions. (2023-08-02). *PLMソリューション PTC Windchillの導入事例 株式会社アーレスティ様*. https://www.hitachi-solutions.co.jp/plm/case03/

[^ntk]: Hitachi Solutions. (2021-05-21). *PLMソリューション PTC Windchill、Creoの導入事例 日本特殊陶業株式会社様*. https://www.hitachi-solutions.co.jp/plm/case02/

[^ykk]: DIGITAL X. (2025-01-08). *YKK、生産設備の設計データとBOMを集中管理*. https://dcross.impress.co.jp/docs/usecase/003850.html

[^subaru]: Informatica. (n.d.). *SUBARU shifts data integration into high gear*. Retrieved 2027-01-01, from https://www.informatica.com/customer-success-stories/subaru.html

[^gray]: Informatica. (n.d.). *Governance fuels AI readiness at Gray*. Retrieved 2027-01-01, from https://www.informatica.com/customer-success-stories/gray-construction.html

[^gp]: Alation. (n.d.). *How Georgia-Pacific saved $25M with Alation data intelligence*. Retrieved 2027-01-01, from https://www.alation.com/blog/georgia-pacific-data-transformation-matt-robuck/

[^siemens]: Pega. (n.d.). *Siemens: Global master data management*. Retrieved 2027-01-01, from https://www.pega.com/customers/siemens-platform

[^komatsu]: Komatsu. (2026-11-06). *Senior Technical Analyst - PLM*. https://komatsu.jobs/job/Senior-Technical-Analyst-PLM/37502-en_US/

[^hcm]: Hitachi Construction Machinery. (2023-10-01). *Hitachi Construction Machinery Group Data Governance Policy*. https://www.hitachicm.com/global/en/data-governance-policy/

[^yamaha]: WingArc1st. (n.d.). *ヤマハ株式会社 導入事例*. Retrieved 2027-01-01, from https://www.wingarc.com/product/usecase/784.html

[^dmc2023]: 日本データマネジメント・コンソーシアム. (2023-03-07). *2023年データマネジメント賞 受賞者発表*. https://japan-dmc.org/?p=21521

[^dmc2026]: 日本データマネジメント・コンソーシアム. (2026-03-05). *2026年データマネジメント賞 受賞者発表*. https://japan-dmc.org/?p=24332

[^ripla]: ripla. (n.d.). *データガバナンスガイド*. Retrieved 2027-01-01, from https://www.ripla.co.jp/blog/data/data-governance-guide/

[^murata]: SAS Institute. (n.d.). *株式会社村田製作所*. Retrieved 2027-01-01, from https://www.sas.com/ja_jp/customers/murata.html

[^volvo]: SAS Institute. (n.d.). *Volvo Trucks / Mack Trucks*. Retrieved 2027-01-01, from https://www.sas.com/ja_jp/customers/volvo-trucks-mack-trucks.html

[^lockheed]: SAS Institute. (n.d.). *Lockheed Martin*. Retrieved 2027-01-01, from https://www.sas.com/ja_jp/customers/lockheed-martin.html
