# Marzinotto 等人（2014）ICRA 論文〈Towards a Unified Behavior Trees Framework for Robot Control〉取得途徑調查

## 摘要

本報告調查論文〈Towards a Unified Behavior Trees Framework for Robot Control〉（Marzinotto、Colledanchise、Smith、Ögren，2014 年發表於 ICRA）的合法取得管道。結論如下：

- **官方付費版本**：IEEE Xplore 為正式出版來源，需訂閱或付費，DOI 為 `10.1109/ICRA.2014.6907656`。
- **免費開放取用（green OA）版本**：作者將接受後文稿（postprint / author accepted manuscript）存放於瑞典皇家理工學院（KTH）的 DiVA 機構典藏庫，可自由下載[^diva]。
- **建議下載連結**：`https://kth.diva-portal.org/smash/get/diva2:808739/FULLTEXT01.pdf`（KTH DiVA 免費全文），備援為網際網路檔案館（Wayback Machine）快照。

## 論文書目資訊

| 欄位 | 內容 |
|---|---|
| 標題 | Towards a Unified Behavior Trees Framework for Robot Control |
| 作者 | Alejandro Marzinotto、Michele Colledanchise、Christian Smith、Petter Ögren |
| 作者機構 | 瑞典皇家理工學院（KTH Royal Institute of Technology），計算機視覺與主動感知實驗室（CVAP），斯德哥爾摩 |
| 會議 | 2014 IEEE International Conference on Robotics and Automation（ICRA 2014），香港 |
| 年份 | 2014 |
| 頁次 | 5420–5427 |
| 出版社 | IEEE |
| DOI | 10.1109/ICRA.2014.6907656 |

上述書目與頁次經 Crossref、OpenAlex、KTH DiVA 及作者出版清單多方交叉比對一致[^crossref][^openalex][^authors][^diva]。論文主題為提出行為樹（Behavior Trees, BTs）的統一形式框架，探討行為樹與受控混合動態系統（Controlled Hybrid Dynamical Systems, CHDSs）的等價關係，並以 NAO 機器人進行示範[^authors]。

## 取得途徑

### 一、免費開放取用版本（建議）

KTH DiVA 機構典藏庫中的作者 postprint 版本為最可靠的免費來源，該檔標示為 `fulltext:postprint`、`note="free"`，屬 green 開放取用，並非盜版或 Sci-Hub 類來源[^unpaywall][^oai]。

- **直接下載 PDF（KTH DiVA）**：`https://kth.diva-portal.org/smash/get/diva2:808739/FULLTEXT01.pdf`
- **DiVA 記錄頁**：`https://kth.diva-portal.org/smash/record.jsf?pid=diva2:808739`
- **永久 URN**：`http://urn.kb.se/resolve?urn=urn:nbn:se:kth:diva-165676`

此 PDF 檔案大小約 1,251 kB，MIME 型別為 `application/pdf`，DiVA 記錄中載明其 SHA-512 檢查碼：

```
5f6e83de988f91326c5fc7151e6efb02d346e3312c35424171ded3418bd2eb74c616e69afe375cdb0ab5859f74ccaabe2ea85a290f4f5fea6c0356219a6afc3b
```

**注意**：KTH DiVA 入口網站近年導入 Anubis 反機器人（proof-of-work）防護，且伺服器在大量下載時回應可能逾時。若直接連結於自動化工具中失敗，改用瀏覽器開啟通常可正常下載[^diva]。

#### 備援：網際網路檔案館快照

若 KTH 伺服器無法存取，可使用 2024-04-14 的 Wayback Machine 快照，該快照回傳 HTTP 200 及實際 PDF 內容[^wayback]：

```
https://web.archive.org/web/20240414133310if_/https://kth.diva-portal.org/smash/get/diva2:808739/FULLTEXT01.pdf
```

### 二、官方付費版本（IEEE Xplore）

正式出版版本位於 IEEE Xplore，需訂閱或付費：

- **DOI**：`https://doi.org/10.1109/ICRA.2014.6907656`
- **IEEE Xplore 頁面**：`https://ieeexplore.ieee.org/document/6907656`

### 三、其他來源與失敗連結

- **作者網頁（Christian Smith）**：論文摘要頁仍可存取 `https://www.csc.kth.se/~ccs/Publications/icra14b.html`，但該頁原提供的 preprint 連結 `https://www.csc.kth.se/~ccs/Publications/icra14b.pdf` 現已回傳 404；網頁上註明可寄信至 `ccs@kth.se` 索取副本[^authors]。網際網路檔案館亦無任何成功（HTTP 200）的 PDF 快照[^wayback]。
- **arXiv**：查無此論文的 arXiv 版本[^openalex]。
- **Michele Colledanchise 個人網頁**：出版清單列出本論文條目，但未附 PDF 連結[^colledanchise]。
- **ResearchGate**：有記錄頁，但需登入且自動化存取被拒。

## 來源評估

- **KTH DiVA 的 postprint**：屬機構典藏庫的作者存放版，權威性高且合法免費，內容與正式出版版本可能有排版差異，但學術內容一致，應優先採用。
- **IEEE Xplore**：為權威正式版本（version of record），惟需付費。
- **Wayback Machine 快照**：僅為 DiVA PDF 的備援鏡像，用於繞過反機器人防護或伺服器逾時問題，原始來源仍為 KTH DiVA。
- **引用次數**：不同來源統計不一（Crossref 約 167 次、Semantic Scholar 約 229 次、Google Scholar 約 369 次），差異源於各平台的收錄範圍與統計方式不同，僅供參考[^semanticscholar][^crossref]。

## 結論

欲取得 Marzinotto 等人（2014）ICRA 論文的免費全文，**最直接的途徑是 KTH DiVA 機構典藏庫的 postprint PDF**：`https://kth.diva-portal.org/smash/get/diva2:808739/FULLTEXT01.pdf`。若該連結失效或逾時，可改用網際網路檔案館的 2024-04-14 快照。若需引用正式出版版本，則透過 DOI `10.1109/ICRA.2014.6907656` 於 IEEE Xplore 取得。

## 參考文獻

[^diva]: Marzinotto, A., Colledanchise, M., Smith, C., & Ögren, P. (2014). Towards a Unified Behavior Trees Framework for Robot Control [Postprint]. In 2014 IEEE International Conference on Robotics and Automation (ICRA) (pp. 5420-5427). KTH DiVA. Retrieved 2026-12-16, from https://kth.diva-portal.org/smash/record.jsf?pid=diva2:808739

[^crossref]: IEEE. (2014). Towards a unified behavior trees framework for robot control. Crossref. Retrieved 2026-12-16, from https://api.crossref.org/works/10.1109/ICRA.2014.6907656

[^openalex]: OpenAlex. (n.d.). Towards a unified behavior trees framework for robot control (Work W2171246729). Retrieved 2026-12-16, from https://api.openalex.org/works/W2171246729

[^authors]: Smith, C. (n.d.). Towards a Unified Behavior Trees Framework for Robot Control. Retrieved 2026-12-16, from https://www.csc.kth.se/~ccs/Publications/icra14b.html

[^unpaywall]: Unpaywall. (n.d.). OA status for DOI 10.1109/ICRA.2014.6907656. Retrieved 2026-12-16, from https://api.unpaywall.org/v2/10.1109/ICRA.2014.6907656

[^oai]: KTH DiVA. (n.d.). OAI-PMH swepub_mods record, oai:DiVA.org:kth-165676 [Metadata record]. Retrieved 2026-12-16, from https://kth.diva-portal.org/dice/oai?verb=GetRecord&metadataPrefix=swepub_mods&identifier=oai:DiVA.org:kth-165676

[^wayback]: Internet Archive. (2024, April 14). Snapshot of Towards a Unified Behavior Trees Framework for Robot Control postprint [PDF snapshot]. Retrieved 2026-12-16, from https://web.archive.org/web/20240414133310if_/https://kth.diva-portal.org/smash/get/diva2:808739/FULLTEXT01.pdf

[^colledanchise]: Colledanchise, M. (n.d.). Publications. Retrieved 2026-12-16, from https://miccol.github.io/publications/

[^semanticscholar]: Semantic Scholar. (n.d.). Towards a unified behavior trees framework for robot control. Retrieved 2026-12-16, from https://www.semanticscholar.org/paper/33bc887f2967c79c1049cda1b137152dc3b28254
