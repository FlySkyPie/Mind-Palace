# 完整版 UDC（Universal Decimal Classification，國際十進分類法）何處可下載？

> 本報告調查是否存在可下載「完整版」UDC（即 UDC 主檔案 Master Reference File, MRF，約 7 萬個類號）的來源，並明確排除僅有約 2,600 個類號的免費摘要版（UDC Summary）。調查範圍涵蓋官方管道、Zenodo、Hugging Face Datasets Hub、Kaggle Datasets，以及 GitHub、Internet Archive 與各國國家圖書館等。

## 摘要（TL;DR）

- **不存在任何合法、免費、可下載「完整版 UDC」的來源。** 完整 UDC 由 UDC Consortium（UDCC）持有著作權，僅能以付費授權取得[^udc-mrf][^udc-mrf-licence]。
- 官方免費釋出的只有 **UDC Summary（約 2,600 個類號，約占完整版 3.7%）**，採 CC BY-NC 4.0 授權[^udcsum-about]。
- **Zenodo 上沒有任何包含 UDC 分類表本身的典藏**，僅有「談論 UDC」的論文或把 UDC 號當作主題標籤的文獻[^datacite]。
- **Kaggle 上找不到任何 UDC 分類表資料集。**
- **Hugging Face 上唯一的 UDC 資料集僅為摘要版**（2,431 筆），並非完整版[^hf-lcs]。
- 最接近「完整」的免費來源，是 **GitHub 上俄文 УДК（UDC）鏡像**，但這些是未經授權的網頁爬取備份，非官方 MRF，且法律狀態不明[^higimo][^madrugado]。

## 背景：完整版 UDC 與摘要版的差別

UDC 是一套通用圖書與書目分類法。其權威版本為 **UDC 主檔案（Master Reference File, MRF）**，由 UDC Consortium 維護，內含約 **7 萬個類號**；最新版本為 MRF12（2018 年 12 月釋出），下一版 MRF13 預計於 2026 年推出[^udc-mrf]。

免費公開的 **UDC Summary** 則是從 MRF 中「精選」出約 **2,600 個類號**，涵蓋所有知識領域的均衡取樣，約只占完整版的 3.7%[^udcsum-about]。因此「下載 UDC Summary」並不等於取得完整 UDC。

```mermaid
flowchart TD
    A[想取得 UDC] --> B{需要完整 7 萬類號嗎?}
    B -- 否，只要概觀 --> C[UDC Summary 免費<br/>約 2600 類號]
    B -- 是 --> D{願意付費授權嗎?}
    D -- 是 --> E[UDC MRF 授權<br/>或 UDC Online Hub 訂閱]
    D -- 否 --> F[僅剩灰色地帶來源<br/>GitHub 俄文 УДК 鏡像]
    C --> G[udcsummary.info<br/>CC BY-NC 4.0]
    E --> H[udcc.org / udc-hub.com]
    F --> I[未授權爬取備份<br/>法律狀態不明]
```

## 一、官方取得完整版的管道（皆需付費）

### 1. UDC 主檔案（MRF）授權

完整 UDC 資料庫僅在簽署授權後，以標記文字（tagged text）、XML、ISO2709（CDS/ISIS）或 MySQL 關聯式資料庫等格式提供給被授權者[^udc-mrf]。授權年費依用途而異：出版前置作業（如翻譯）約 €350/年，機構研究或單一內部資訊系統約 €1,000/年，合作系統（10 家機構以內）約 €2,600/年，最高至 €4,300/年[^udc-mrf-licence]。

### 2. UDC Online Hub（線上訂閱）

UDC Online Hub 以網頁服務形式提供完整方案，宣稱含 **超過 72,000 個類號**，並附加超過 12,000 筆歷史（已取消）號碼記錄。單一使用者／單一網站訂閱費為 **€360/年**，每增加一名使用者加收 €100/年[^udc-hub][^udc-hub-prices]。此服務為線上瀏覽，並非可下載的檔案。

### 3. 紙本／套裝出版品

英國 BSI 曾出版 *UDC: Universal Decimal Classification — Standard Edition*（2005 年，兩冊，含逾 65,000 筆條目）[^bsi]。俄文完整版由 VINITI RAS 出版，共 10 冊（2011 年），並另提供付費電子版[^viniti]。

## 二、免費但僅摘要版（非完整版）

### UDC Summary

- 官方瀏覽介面：`https://udcsummary.info/php/index.php`，約 **2,600 個類號**，支援 57 種語言[^udcsum]。
- 授權：**CC BY-NC 4.0**（僅限非商業用途，需標註 UDC Consortium）[^udcsum-about]。
- 匯出：可透過電子郵件向 UDC Consortium 申請文字、標記文字、XML、Excel 等格式[^udcsum-about]。

### UDC Summary 鏈結資料（SKOS/RDF）

`http://udcdata.info/` 曾提供摘要版的 SKOS/RDF 鏈結資料（約 2,400 類號），但目前顯示「UDC Summary linked data is unavailable until this work is complete」，處於暫時下線狀態[^udcdata]。

## 三、免費且「接近完整」的灰色地帶來源（GitHub 俄文 УДК 鏡像）

由於俄文 УДК 長期被要求用於俄羅斯科學出版品，網路上存在大量非官方散布的俄文完整表。以下兩個 GitHub 專案是目前規模最大的免費鏡像：

### 1. `higimo-data/UDC`

- 內容：約 **49.7 MB** 的原始網頁快照，鏡像自 5 個來源網站，包括 `teacode.com`（俄文 УДК 線上表）、`www.spsl.nsc.ru`（俄羅斯科學院西伯利亞分院國家公共科技圖書館的 УДК 表）、`www.naukapro.ru` 與 `lib.sportedu.ru`（約 74,453 個 `.idc` 檔案，疑似 CDS/ISIS 資料庫傾印），另附 `udcsummary-skos.rdf`（12.8 MB 的官方摘要版 SKOS）[^higimo]。
- 完整性：為原始 HTML 快照，**未經整理成結構化資料**；`teacode.com` 自稱含 126,441 個類號（此數字含細分，並不等同 MRF 的 7 萬類）[^teacode]。
- 授權：**無授權條款**（GitHub API 回報 license 為 null）[^higimo]。

### 2. `madrugado/ru-udc-mcp`

- 內容：約 **9.6 MB** 的結構化 JSON 分片資料，整合三個來源：`teacode`（121,331 筆）、`triumph`（112,727 筆，2026 年版）、`summary`（2,661 筆官方摘要），合計去重後約 237,000 筆[^madrugado]。
- 完整性：專案 README 明確聲明 **「完整 УДК 表為 UDC Consortium 專有，故本伺服器不包含完整表」**，並指出 `teacode` 資料已過時（約 2015 年版）[^madrugado]。
- 授權：程式碼無明示授權；資料分屬各原始來源，其中 summary 資料為 CC BY-NC-ND 3.0[^madrugado]。

> **重要提醒**：上述俄文鏡像屬**未經 UDC Consortium 授權的第三方爬取備份**，並非官方 MRF，資料亦可能過時或與現行版本不符，其散布的合法性在各司法管轄區並不明確。

### 3. `teacode.com` 線上 УДК 表

俄文 УДК 線上瀏覽介面，自稱含 **126,441 個類號**，但**僅供線上瀏覽，無任何批次下載或匯出功能**，頁尾著作權標示為 2004–2015 年[^teacode]。

## 四、資料集平台清查結果

| 平台 | 是否含完整 UDC | 說明 |
|------|----------------|------|
| **Zenodo** | 否 | 無任何 UDC 分類表典藏；僅有「談論 UDC」的論文或把 UDC 當主題標籤的文獻（DataCite 檢索確認）[^datacite] |
| **Hugging Face** | 否 | 唯一 UDC 資料集 `agentlans/library-classification-systems` 僅為摘要版 2,431 筆[^hf-lcs]；`LHRS-UM-FERI/SI-Mentor` 只是把 UDC 號當作論文標籤，並非分類表本身[^hf-simentor] |
| **Kaggle** | 否 | 未發現任何 UDC 分類表資料集 |

### Hugging Face 上的兩個相關資料集

- **`agentlans/library-classification-systems`**：UDC 子集僅 **2,431 筆**，取自 UDC Summary 的 RDF（英文標籤），採 CC BY 4.0。資料集說明直言「DDC、LCC、UDC 的完整分類法必須向各自機構購買」[^hf-lcs]。
- **`LHRS-UM-FERI/SI-Mentor`**：5,392 篇斯洛維尼亞學位論文，附有 UDC 號作為詮釋資料標籤；**這是書目資料集，不含 UDC 分類表本身**[^hf-simentor]。

## 五、Internet Archive

Internet Archive 上可找到的 UDC 相關項目多為**舊版或入門書籍**，且完整版通常受控管借閱限制：

- **BSI 標準版第二冊（2005 年）**：`https://archive.org/details/udcuniversaldeci0002unse`，554 頁、約 1.6 GB，但屬**受控數位借閱（borrow-only）且加密**，無法自由下載，且僅為兩冊中的第二冊[^ia-bsi]。
- **舊版節略本**：`https://archive.org/details/in.ernet.dli.2015.100402`，為較早期節略版的文字版，可自由取用，但屬**節略版而非完整版**[^ia-abridged]。

## 六、各國國家圖書館與出版者版本

多國以授權出版者名義發行本國語言版，多為紙本、CD-ROM 或需登入的線上版，並非可自由下載的檔案。俄文完整版由 VINITI RAS 出版（10 冊，2011 年）並提供付費電子版[^viniti]；另有俄文出版者「Триумф」提供免費線上 УДК 分類器（2026 年版），但僅供互動式瀏覽、含 CAPTCHA 保護，且自稱可能為「精簡或過時版本」，並非完整官方表[^triumph]。

斯洛維尼亞國家暨大學圖書館（NUK）的線上版 `udcmrf.nuk.uni-lj.si` 則是「**完整** UDC 線上版」的一個具體例證：其內容為 **UDCMRF12**（第 4 版電子版，2020 年釋出）的斯洛維尼亞文翻譯，含 **72,000 個類號**，並附約 11,964 筆已取消號碼[^nuk]。但它**並非免費**：需付費年授權（依同時使用者數，€90 至 €820/年），且授權條款明訂「使用者不得散布或重製資料庫內容」，**不提供批次下載**[^nuk]。這正好印證：即使是國家圖書館層級的完整 UDC 線上版，仍是付費、需登入、禁止批次匯出的瀏覽介面。

## 七、非官方散布的 PDF（法律狀態不明）

網路上另有使用者上傳的 BSI 標準版 PDF（例如 `vdoc.pub` 與 Google Drive 上的檔案），可能為完整版掃描，但來源為非官方上傳、**合法性與正確性均無法確認**，且可能涉及著作權侵權，本報告不建議採用。

## 八、來源批判性反思

- **權威性**：關於「完整版僅能付費取得」的敘述，多個獨立來源（UDC Consortium 官方頁面、DataCite 檢索、Hugging Face 資料集說明、GitHub 專案 README）互相印證，可信度高[^udc-mrf][^datacite][^hf-lcs][^madrugado]。
- **時效性**：`teacode.com` 與 `higimo-data/UDC` 的俄文資料分別為約 2015 年與 2018 年的快照，**可能過時**；`madrugado/ru-udc-mcp` 的 triumph 來源為 2026 年更新，相對較新[^teacode][^higimo][^madrugado]。
- **偏誤與風險**：GitHub 俄文鏡像為未授權爬取備份，**法律狀態不明**，且爬取自非官方網站，內容正確性無法保證。相較之下，官方 UDC Online Hub 或 MRF 授權才是唯一可靠且合法的完整版來源[^udc-hub][^udc-mrf]。
- **反例查核**：本報告特別針對「是否被備份到資料集平台」進行查核，結論為 Zenodo、Hugging Face、Kaggle **均無完整版 UDC**，僅有摘要版或將 UDC 當標籤的資料集[^datacite][^hf-lcs][^hf-simentor]。
- **未尋獲項**：未發現任何 torrent、外洩或公開的完整 MRF 傾印；亦未發現可自由下載的官方完整 UDC 檔案。

## 結論

若需求是**完整版 UDC**，唯一合法且可靠的方式是向 **UDC Consortium 付費授權 MRF，或訂閱 UDC Online Hub**[^udc-mrf][^udc-hub]。免費且可下載的官方資源只有 **UDC Summary（約 2,600 類號）**[^udcsum]。若可接受未授權、可能過時的俄文資料，`higimo-data/UDC` 與 `madrugado/ru-udc-mcp` 是網路上規模最大的免費「接近完整」來源，但**並非官方 MRF，且散布合法性不明**[^higimo][^madrugado]。

[^udc-mrf]: UDC Consortium. (n.d.). *UDC Master Reference File (MRF)*. Retrieved 2026-12-05, from https://udcc.org/index.php/site/page?view=mrf
[^udc-mrf-licence]: UDC Consortium. (n.d.). *UDC MRF Use Licence*. Retrieved 2026-12-05, from https://udcc.org/index.php/site/page?view=mrf_licence
[^udc-hub]: UDC Consortium. (n.d.). *UDC Online Hub — Overview*. Retrieved 2026-12-05, from https://udc-hub.com/en/overview.php
[^udc-hub-prices]: UDC Consortium. (n.d.). *UDC Online — Prices*. Retrieved 2026-12-05, from https://www.udc-hub.com/en/prices.php
[^udcsum]: UDC Consortium. (n.d.). *UDC Summary*. Retrieved 2026-12-05, from https://udcsummary.info/php/index.php
[^udcsum-about]: UDC Consortium. (n.d.). *UDC Summary — About*. Retrieved 2026-12-05, from https://udcsummary.info/about.htm
[^udcdata]: UDC Consortium. (n.d.). *UDC Summary Linked Data*. Retrieved 2026-12-05, from http://udcdata.info/
[^teacode]: teacode.com. (n.d.). *Online UDC (УДК)*. Retrieved 2026-12-05, from http://teacode.com/online/udc/index.html
[^higimo]: higimo-data. (n.d.). *UDC* [GitHub repository]. Retrieved 2026-12-05, from https://github.com/higimo-data/UDC
[^madrugado]: Malykh, V. (n.d.). *ru-udc-mcp* [GitHub repository]. Retrieved 2026-12-05, from https://github.com/madrugado/ru-udc-mcp
[^hf-lcs]: Tseng, A. (n.d.). *library-classification-systems* [Hugging Face dataset]. Retrieved 2026-12-05, from https://huggingface.co/datasets/agentlans/library-classification-systems
[^hf-simentor]: LHRS-UM-FERI. (n.d.). *SI-Mentor* [Hugging Face dataset]. Retrieved 2026-12-05, from https://huggingface.co/datasets/LHRS-UM-FERI/SI-Mentor
[^ia-bsi]: Internet Archive. (n.d.). *UDC: Universal Decimal Classification — Standard Edition, Volume 2* [BSI, 2005]. Retrieved 2026-12-05, from https://archive.org/details/udcuniversaldeci0002unse
[^ia-abridged]: Internet Archive. (n.d.). *Universal Decimal Classification* (abridged). Retrieved 2026-12-05, from https://archive.org/details/in.ernet.dli.2015.100402
[^viniti]: VINITI RAS. (n.d.). *УДК*. Retrieved 2026-12-05, from https://udcc.ru/
[^triumph]: Издательство «Триумф». (n.d.). *УДК Классификатор 2026*. Retrieved 2026-12-05, from https://triumph.ru/html/serv/udk.html
[^bsi]: BSI. (n.d.). *UDC: Universal Decimal Classification — Standard Edition* (BIP 0017:2005). Retrieved 2026-12-05, from https://webstore.ansi.org/standards/bsi/bip00172005
[^datacite]: DataCite. (n.d.). *DataCite REST API — "Universal Decimal Classification"*. Retrieved 2026-12-05, from https://api.datacite.org/dois?query=%22Universal+Decimal+Classification%22
[^wikidata]: Wikidata. (n.d.). *Universal Decimal Classification (Q243350)*. Retrieved 2026-12-05, from https://www.wikidata.org/wiki/Q243350
[^nuk]: Narodna in univerzitetna knjižnica (NUK). (2020). *UDCMRF12 — Predstavitev* [UDCMRF12 — Introduction]. Retrieved 2026-12-05, from https://udcmrf.nuk.uni-lj.si/Predstavitev.aspx
