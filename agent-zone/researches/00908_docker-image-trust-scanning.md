# 如何掃描或檢查來源不夠權威的 Docker 映像檔

## 摘要

當一個容器映像檔來自「不夠權威」的來源（例如 Docker Hub 上沒有驗證徽章的個人帳號、來路不明的第三方 registry、或社群自建的映像），它可能被植入加密貨幣挖礦程式、後門、竊取憑證的程式碼，或含有已知漏洞的過期套件。本文整理一套可實際操作、由外到內的多層次檢查流程，涵蓋：**(1) 來源信任等級判讀、(2) 以不可變摘要（digest）取代可變標籤、(3) 供應鏈簽章與證明驗證（Cosign、Notation、SLSA、SBOM）、(4) 靜態漏洞與設定掃描工具（Trivy、Grype/Syft、Docker Scout、Snyk、Clair、Dockle、Hadolint）、以及 (5) 人工檢視映像檔圖層與設定**。文中並附上真實世界惡意映像檔事件、工具比較表與可照抄的指令。

需要先建立的觀念是：**「掃描」與「信任驗證」是兩件不同的事**。漏洞掃描工具（如 Trivy）能告訴你映像檔裡有哪些已知 CVE，但**無法**判斷映像檔是否被作者本人刻意植入惡意程式，或是否真的由宣稱的來源建構而成。要處理「來源不夠權威」的問題，必須把「來源身分驗證」（簽章、provenance）與「內容掃描」（CVE、密鑰、設定）兩者併用[^sigstore-verify][^trivy-docs]。

---

## 1. 為什麼要在使用前檢查映像檔

容器映像檔是一種軟體供應鏈產物，一旦被 `docker pull` 並執行，其中的程式碼即以你系統上的權限運行。公共映像檔市集（如 Docker Hub）對上傳者的審核相當寬鬆，任何人都能推送任意內容。多起研究顯示，這已成為真實攻擊管道：

- JFrog 於 2024 年揭露，Docker Hub 上有約 **281 萬個「無映像檔」惡意儲存庫**（imageless repositories，約占全部公開儲存庫的 19%）被用於散布木馬下載程式與釣魚頁面，涉及約 **20.8 萬個** 假帳號[^jfrog]。
- Sysdig 研究團隊分析約 **25 萬個** Linux 映像檔後，找出 **1,652 個** 惡意映像檔，內容包含加密貨幣挖礦程式、內嵌的 SSH 金鑰與雲端憑證等[^sysdig]。
- Unit 42（Palo Alto Networks）在 2021 年發現 **30 個** 挖礦映像檔共被下載約 **2,000 萬次**，估計挖出價值約 20 萬美元的門羅幣[^unit42]。
- Flare 於 2025 年揭露一個休眠中的挖礦叢集，共 **64 個** 映像檔、累積約 **650 萬次** 下載，映像檔會在啟動時自動執行 XMRig 挖礦程式，且冒用 MySQL、Nginx、Python 等 30 多種常見技術名稱[^flare-mine]。
- Binarly 於 2025 年指出，即使 XZ Utils 後門（CVE-2024-3094）事件已過一年，仍有 **35 個** Docker 映像檔含該後門，其中 **12 個為官方 Debian 映像檔**，且以這些映像檔為基礎的衍生物也連帶受影響[^binarly-xz]。

這些案例說明：**低權威來源的映像檔是常態性風險**，不能只憑名稱或下載次數判斷安全性。

---

## 2. 第一層：來源信任等級判讀

Docker Hub 對內容有分級的信任制度，判讀時應優先採用高信任等級的來源[^dh-trusted]：

| 等級 | 標章／命名 | 意義 |
|------|-----------|------|
| 最高 | **Docker Official Image**（`library/` 命名空間，如 `nginx`、`python`） | 由 Docker 團隊與上游維護者共同審核、策劃的基礎映像檔[^doi] |
| 高 | **Docker Verified Publisher**（DVP 徽章，如 `redhat/`） | 付費商業發行者，身分經 Docker 驗證，附 Docker Scout 弱點分析[^dvp] |
| 中 | **Docker-Sponsored Open Source**（DSOS 徽章） | 非商業開源專案，由 Docker 贊助與驗證[^dsos] |
| 高（安全強化） | **Docker Hardened Image**（`dhi/`，如 `dhi/python`） | 極簡化、近乎零 CVE，附 SBOM、SLSA Build Level 3 provenance 與 Cosign 簽章[^dhi] |
| 低 | **一般社群／個人帳號** | 無身分驗證，任何人都能推送，**應視為不可信**[^dh-trusted] |

實務上，在 Docker Hub 搜尋頁面可依 `image_filter=official` 篩選官方映像檔[^hub-search]。若來源落在「低」等級，才需要動用後續所有驗證與掃描步驟。

---

## 3. 第二層：以不可變摘要（digest）取代可變標籤（tag）

**標籤可被任意覆寫**：`ubuntu:latest` 甚至 `ubuntu:24.04` 都可能在你不注意時被推送成不同內容。**摘要（digest）則是內容定址、不可變的**——只要映像檔有任何一個位元組改變，SHA-256 摘要就會不同[^digests]。

```bash
# 不佳：標籤隨時可能被換掉
docker pull ubuntu:24.04

# 較佳：固定到不可變摘要
docker pull ubuntu@sha256:2e863c44b718727c860746568e1d54afd13b2fa71b160f5cd9058fc436217b30
```

在 Dockerfile 中也應以摘要固定基礎映像檔：

```dockerfile
FROM ubuntu@sha256:2e863c44b718727c860746568e1d54afd13b2fa71b160f5cd9058fc436217b30
```

每次 `docker pull`／`push` 輸出的最後一行都會顯示 `Digest: sha256:...`。多平台映像檔另有一個 manifest-list 摘要，以及各平台專屬摘要，可用下列指令檢視：

```bash
docker buildx imagetools inspect ubuntu:24.04
```

**要點**：先以標籤搜尋，確認你要的版本後，改用其摘要固定；永遠不要只信任標籤。

---

## 4. 第三層：供應鏈簽章與證明驗證

此層回答的問題是「這個映像檔**真的是**它宣稱的來源所建構、且未被竄改嗎？」。這是「來源是否權威」最直接的證據。

### 4.1 Sigstore Cosign（現代主流，支援無金鑰簽章）

Cosign 是 Sigstore 專案的一部分，透過 OIDC 身分進行**無金鑰（keyless）簽章**，不需自行管理長期金鑰，簽章與憑證儲存於 OCI registry 與 Rekor 透明日誌[^cosign][^sigstore-verify]。

```bash
# 以摘要（而非標籤）簽章
cosign sign $IMAGE@sha256:...

# 無金鑰驗證：比對預期簽署者身分
cosign verify $IMAGE \
  --certificate-identity "name@example.com" \
  --certificate-oidc-issuer "https://accounts.example.com"

# 以自帶金鑰驗證
cosign verify --key cosign.pub $IMAGE

# 驗證證明（attestation，例如 SBOM／provenance）
cosign verify-attestation --key cosign.pub $IMAGE
```

驗證時務必**以摘要進行**，並從映像檔來源以外的管道（官網、GitHub 等）取得預期的簽署者身分（`--certificate-identity`）再進行比對[^sigstore-verify]。

### 4.2 Notation 與 Notary v2

Notation 是 CNCF Notary Project 的簽章工具，是 Notary v2 的實作，定位上為 Cosign 之外的開放標準替代方案[^notation]。

### 4.3 Docker Content Trust（DCT）已退役

Docker 舊有的 DCT（基於 Notary v1／TUF）提供映像檔標籤的簽章與驗證，指令如 `docker trust sign`／`inspect`，並以環境變數 `DOCKER_CONTENT_TRUST=1` 強制驗證。**但 DCT 正在退役**：`notary.docker.io` 服務將於 **2026-12-08** 關閉，官方建議改用 Sigstore/Cosign 或 Notation[^dct-retire][^dct]。也就是說，若你仍在依賴 DCT，應儘速遷移。

### 4.4 SLSA Provenance（建構來源證明）

SLSA（Supply-chain Levels for Software Artifacts）用於描述軟體是如何被建構的。Docker BuildKit 可在建構時產生 provenance 證明[^slsa]：

```bash
docker buildx build --tag user/app:1 --attest type=provenance,mode=max --push .

# 檢視
docker buildx imagetools inspect user/app:1 --format "{{ json .Provenance.SLSA }}"
```

`mode=max` 會包含完整建構步驟、Dockerfile、LLB 定義等，可交叉比對來源儲存庫、建構者與材料（含基礎映像檔摘要）是否符合預期。SLSA 分級由 Level 1（僅需有 provenance）到 Level 4（雙人審查、可重現建構）[^slsa]。

### 4.5 SBOM 證明

SBOM（Software Bill of Materials）列出映像檔中的所有套件與函式庫。Docker BuildKit 可產生 SPDX 格式的 SBOM 並以 in-toto attestation 附掛[^sbom]：

```bash
docker buildx build --tag user/app:1 --attest type=sbom --push .

# 檢視所有套件
docker buildx imagetools inspect user/app:1 \
  --format "{{ range .SBOM.SPDX.packages }}{{ .name }}@{{ .versionInfo }}{{ println }}{{ end }}"
```

---

## 5. 第四層：靜態掃描工具

簽章與證明多半只在高品質來源才存在；對來源不權威的映像檔，通常仍需**直接掃描內容**。以下為目前主流工具。

### 5.1 Trivy（最推薦的全方位工具）

由 Aqua Security 維護、開源（Apache 2.0）、約 4.02 萬顆星。可掃描 OS 套件、語言相依套件、SBOM、密鑰與設定錯誤，並支援 Git 儲存庫、VM、Kubernetes、雲端等多種目標[^trivy]：

```bash
# 掃描映像檔的漏洞
trivy image python:3.4-alpine

# 同時掃描漏洞、密鑰、設定錯誤
trivy fs --scanners vuln,secret,misconfig ./myproject

# 產生 CycloneDX SBOM
trivy image --format cyclonedx --output result.cdx.json alpine:latest
```

### 5.2 Grype + Syft（SBOM 驅動的弱點掃描）

Anchore 維護的開源組合（Apache 2.0）。**Syft**（約 1.01 萬顆星）負責產生 SBOM；**Grype**（約 1.34 萬顆星）負責將 SBOM／映像檔比對弱點資料庫，支援 EPSS、KEV 與 OpenVEX[^syft][^grype]。

```bash
# 用 Syft 產生 SPDX SBOM
syft alpine:latest -o spdx-json=alpine.spdx.json

# 用 Grype 掃描該 SBOM（或直接掃映像檔）
grype alpine.spdx.json
syft alpine:latest -o spdx-json | grype

# 可直接掃 registry，無須 Docker daemon
grype registry:alpine:latest
```

**優點**：SBOM 可存檔，日後有新 CVE 時可**重複掃描同一份 SBOM**，不必重新分析映像檔[^syft]。

### 5.3 Docker Scout

Docker 官方整合的分析工具（CLI 開源，後端為 SaaS），內建於 Docker Desktop／Hub。彙整 20 多個弱點來源，採 Package URL（PURL）比對以降低誤報，並提供政策式檢查[^scout][^scout-db]：

```bash
docker scout quickview alpine:latest   # 概觀
docker scout cves alpine:latest        # 列出 CVE
docker scout sbom alpine:latest        # 產生 SBOM
docker scout policy alpine:latest      # 政策評估
```

值得注意的是，Docker Hub 早期由 **Snyk** 提供的內建弱點掃描功能，已被 **Docker Scout** 取代（Scout 於 2023-10-04 GA）[^scout-ga][^hub-vuln]。

### 5.4 Snyk

商業 DevSecOps 平台，CLI 開源、約 5,700 顆星，涵蓋容器、開源相依、SAST、IaC 等，適合需要完整平台的團隊。使用需先 `snyk auth`[^snyk]。

```bash
snyk container test ubuntu:18.04
snyk container monitor alpine:latest   # 持續監控
```

### 5.5 Clair（自架 registry 情境）

Red Hat/Quay 維護、開源（Apache 2.0）、約 1.11 萬顆星。採客戶端／伺服器架構，需 PostgreSQL，主要做映像檔圖層的弱點索引與比對，適合自架 registry 的集中掃描[^clair]。

### 5.6 Dockle（映像檔設定檢查，CIS 基準）

Goodwithtech 維護、開源、約 3,300 顆星。**非 CVE 掃描器**，而是檢查映像檔的最佳實務與 CIS Docker 基準（如是否以 root 執行、是否殘留可疑檔案、是否有敏感環境變數）[^dockle]：

```bash
dockle --exit-code 1 goodwithtech/test-image:v1
```

### 5.7 Hadolint（Dockerfile 檢查，建構前）

社群維護、開源、約 1.26 萬顆星。**在建構前**檢查 Dockerfile 是否符合最佳實務，並內建 ShellCheck 檢查行內 Bash[^hadolint]：

```bash
hadolint Dockerfile
```

### 5.8 工具比較

| 工具 | CVE 弱點 | OS 套件 | 語言相依 | SBOM | 密鑰 | 設定錯誤 | 定位 |
|------|:--:|:--:|:--:|:--:|:--:|:--:|------|
| **Trivy** | 是 | 是 | 是 | 是 | 是 | 是 | 全方位掃描 |
| **Grype + Syft** | 是 | 是 | 是 | 是 | 否 | 否 | SBOM 驅動掃描 |
| **Docker Scout** | 是 | 是 | 是 | 是 | 否 | 是（政策） | Docker 原生分析 |
| **Snyk** | 是 | 是 | 是 | 是 | 是 | 是 | 商業平台 |
| **Clair** | 是 | 是 | 有限 | 否 | 否 | 否 | 自架 registry 掃描 |
| **Dockle** | 否 | 否 | 否 | 否 | 是 | 是 | 映像檔設定/CIS |
| **Hadolint** | 否 | 否 | 否 | 否 | 否 | 是 | Dockerfile 檢查 |

---

## 6. 第五層：人工檢視映像檔內容

即使工具給出低風險分數，仍建議人工檢視映像檔的建構歷史與設定，特別是要找出工具的盲點（如 `curl | bash` 遠端執行、可疑下載）。

```bash
# 檢視每一層的建構指令（顯示完整內容）
docker history --no-trunc <image>

# 檢視完整設定（環境變數、entrypoint、對外連接埠等）
docker image inspect <image>

# 檢視 manifest（平台變體、圖層、摘要）
docker manifest inspect --verbose <image>
```

在 `docker history` 輸出中應留意的**紅色警訊**[^history]：

- 來自不明 URL 的 `ADD`／`COPY`
- 以 `RUN` 下載並執行網路腳本（`curl ... | bash` 樣式）
- 安裝可疑套件、或修改系統二進位檔
- 新增非預期的使用者
- 與預期內容不符的異常巨大圖層

進階做法是將映像檔匯出後解壓檢視圖層內容：

```bash
docker save <image> -o image.tar
mkdir image && tar -xf image.tar -C image
# 檢視 image/ 下的 manifest.json、config 與各 layer.tar
```

### 6.1 手動驗證圖層摘要（OCI 格式）

理解 OCI 映像檔格式有助於人工驗證完整性。OCI 映像檔是一個 **Merkle 有向無環圖（DAG）**：映像檔 manifest 描述各組件，每個組件都以「內容描述元（Content Descriptor）」引用，內含其加密摘要（格式為 `<algorithm>:<encoded>`，預設 `sha256`）[^oci-desc]。

關鍵關係如下：

```
Image Manifest
├── config (descriptor)          digest = sha256 of config JSON
├── layers[].digest              sha256 of 「壓縮後」或原樣傳輸的 layer tar
└── (指向) Image Config
    └── rootfs.diff_ids[]        各 layer「解壓縮後」tar 的 sha256
```

也就是說，**manifest 中的 layer digest 是對傳輸型式（通常為 gzip 壓縮）計算**，而 **config 中的 diff_id 是對解壓縮後 tar 計算**，兩者用途不同[^oci-config]。

以 `docker save` 匯出的 tarball 為例（內部為 Docker Image Spec v1.2 佈局），可這樣手動比對：

```bash
cd image
# 1. 檢視 manifest.json，取得 Config 與 Layers 清單
jq . manifest.json

# 2. 檢視 config JSON，取得 rootfs.diff_ids
jq .rootfs.diff_ids <config-file>.json

# 3. 對每個 layer.tar 計算 sha256，與 diff_ids 比對
sha256sum <layer-hash>/layer.tar
```

若計算出的 sha256 與 config 中的 `diff_ids` 不符，代表映像檔在傳輸或儲存過程中被竄改。這也是為什麼**以摘要固定映像檔**能提供完整性保證——任何位元組的改動都會使摘要改變[^digests][^oci-desc]。

若映像檔提供 provenance，還可嘗試**可重現建構**：由 provenance 指出的來源 commit 重新建構，比對產出的摘要是否一致，以證明映像檔未被事後竄改[^slsa]。

---

## 7. 實務檢查流程

下圖為面對來路不明映像檔時的建議決策流程：

```mermaid
flowchart TD
    A[取得映像檔來源] --> B{是官方映像檔或<br/>驗證發行者?}
    B -- 是 --> S[以摘要固定後使用]
    B -- 否 --> C[以 digest 而非 tag 固定]
    C --> D{有 Cosign/Notation<br/>簽章嗎?}
    D -- 有 --> E[以 --certificate-identity<br/>驗證簽章與身分]
    D -- 沒有 --> F[視為不可信, 進入內容掃描]
    E -- 通過 --> G{有 SLSA provenance<br/>與 SBOM 嗎?}
    E -- 失敗 --> REJ[拒絕使用]
    G -- 有 --> H[交叉比對來源與建構者]
    G -- 沒有 --> F
    H --> I[以 Trivy/Grype 掃描 CVE]
    F --> I
    I --> J[以 Dockle 檢查設定/CIS]
    J --> K[人工檢視 docker history 與 inspect]
    K --> L{發現紅色警訊或<br/>未修補高風險弱點?}
    L -- 是 --> REJ
    L -- 否 --> M[在隔離環境試跑後採用]
```

**可照抄的九步清單**（改寫自 Docker 與 Sigstore 官方指引）[^sigstore-verify][^slsa]：

1. 確認來源是否為 Official Image、Verified Publisher，或一般帳號。
2. 以 **digest** 拉取，而非以 tag。
3. 以 `cosign verify` 並指定預期身分驗證簽章。
4. 以 `docker buildx imagetools inspect` 檢查 SLSA provenance，核對來源、建構者與材料。
5. 檢查 SBOM 證明並掃描其中套件。
6. `docker history --no-trunc` 檢視建構歷史。
7. `docker image inspect` 檢視完整設定。
8. 如可行，嘗試可重現建構並比對摘要。
9. 若使用 cosign，可查 Rekor 透明日誌確認簽章紀錄。

---

## 8. 結語

檢查來源不權威的 Docker 映像檔，**單一工具無法提供完整保證**。正確做法是分層處理：

- **來源層**：優先採用官方與驗證發行者映像檔。
- **完整性層**：以不可變摘要固定，避免標籤被替換。
- **身分層**：以 Cosign／Notation 驗證簽章，並以 SLSA provenance 確認建構來源。
- **內容層**：以 Trivy（或 Grype+Syft）掃描 CVE、密鑰與設定，必要時搭配 Dockle 與 Hadolint。
- **人工層**：檢視圖層歷史與設定，找出工具看不到的可疑行為。

其中 Cosign 用於簽章驗證、Trivy 用於內容掃描，兩者是最值得優先導入的起點；而已退役的 Docker Content Trust 應儘速遷移至 Cosign 或 Notation[^dct-retire]。

---

## 參考文獻

[^dh-trusted]: Docker Inc. (n.d.). *Trusted content*. Retrieved 2026-12-11, from https://docs.docker.com/docker-hub/repos/manage/trusted-content/

[^doi]: Docker Inc. (n.d.). *Docker Official Images*. Retrieved 2026-12-11, from https://docs.docker.com/docker-hub/repos/manage/trusted-content/official-images/

[^dvp]: Docker Inc. (n.d.). *Docker Verified Publisher Program*. Retrieved 2026-12-11, from https://docs.docker.com/docker-hub/repos/manage/trusted-content/dvp-program/

[^dsos]: Docker Inc. (n.d.). *Docker-Sponsored Open Source Program*. Retrieved 2026-12-11, from https://docs.docker.com/docker-hub/repos/manage/trusted-content/dsos-program/

[^dhi]: Docker Inc. (n.d.). *Docker Hardened Images*. Retrieved 2026-12-11, from https://docs.docker.com/dhi/

[^hub-search]: Docker Inc. (n.d.). *Docker Hub search — Official Images filter*. Retrieved 2026-12-11, from https://hub.docker.com/search?q=&type=image&image_filter=official

[^digests]: Docker Inc. (n.d.). *Image digests*. Retrieved 2026-12-11, from https://docs.docker.com/dhi/explore/security-concepts/digests/

[^cosign]: Sigstore. (n.d.). *cosign*. Retrieved 2026-12-11, from https://github.com/sigstore/cosign

[^sigstore-verify]: Sigstore. (n.d.). *Verifying signatures*. Retrieved 2026-12-11, from https://docs.sigstore.dev/cosign/verifying/verify/

[^notation]: Notary Project. (n.d.). *notation*. Retrieved 2026-12-11, from https://github.com/notaryproject/notation

[^dct]: Docker Inc. (n.d.). *Content trust in Docker*. Retrieved 2026-12-11, from https://docs.docker.com/engine/security/trust/

[^dct-retire]: Docker Inc. (2025-07-29). *Retiring Docker Content Trust*. Retrieved 2026-12-11, from https://www.docker.com/blog/retiring-docker-content-trust/

[^slsa]: Docker Inc. (n.d.). *SLSA provenance attestations*. Retrieved 2026-12-11, from https://docs.docker.com/build/metadata/attestations/slsa-provenance/

[^sbom]: Docker Inc. (n.d.). *SBOM attestations*. Retrieved 2026-12-11, from https://docs.docker.com/build/metadata/attestations/sbom/

[^trivy]: Aqua Security. (n.d.). *Trivy documentation*. Retrieved 2026-12-11, from https://trivy.dev/docs/latest/

[^syft]: Anchore. (n.d.). *Syft — SBOM generation*. Retrieved 2026-12-11, from https://oss.anchore.com/docs/guides/sbom/

[^grype]: Anchore. (n.d.). *Grype — vulnerability scanning*. Retrieved 2026-12-11, from https://github.com/anchore/grype

[^scout]: Docker Inc. (n.d.). *Docker Scout*. Retrieved 2026-12-11, from https://docs.docker.com/scout/

[^scout-db]: Docker Inc. (n.d.). *Docker Scout advisory database sources*. Retrieved 2026-12-11, from https://docs.docker.com/scout/advisory-db-sources/

[^scout-ga]: Docker Inc. (2023-10-04). *Announcing Docker Scout GA*. Retrieved 2026-12-11, from https://www.docker.com/blog/announcing-docker-scout-ga/

[^hub-vuln]: Docker Inc. (n.d.). *Image security insights*. Retrieved 2026-12-11, from https://docs.docker.com/docker-hub/repos/manage/vulnerability-scanning/

[^snyk]: Snyk. (n.d.). *Snyk CLI*. Retrieved 2026-12-11, from https://github.com/snyk/cli

[^clair]: Quay. (n.d.). *Clair*. Retrieved 2026-12-11, from https://quay.github.io/clair/

[^dockle]: Goodwithtech. (n.d.). *Dockle*. Retrieved 2026-12-11, from https://github.com/goodwithtech/dockle

[^hadolint]: Hadolint. (n.d.). *Hadolint*. Retrieved 2026-12-11, from https://hadolint.github.io/hadolint/

[^history]: Docker Inc. (n.d.). *docker history*. Retrieved 2026-12-11, from https://docs.docker.com/reference/cli/docker/image/history/

[^oci-desc]: Open Container Initiative. (n.d.). *Descriptor*. Retrieved 2026-12-11, from https://github.com/opencontainers/image-spec/blob/main/descriptor.md

[^oci-config]: Open Container Initiative. (n.d.). *Image config*. Retrieved 2026-12-11, from https://github.com/opencontainers/image-spec/blob/main/config.md

[^jfrog]: JFrog. (2024-04-30). *Attacks on Docker with millions of malicious repositories spread malware and phishing scams*. Retrieved 2026-12-11, from https://jfrog.com/blog/attacks-on-docker-with-millions-of-malicious-repositories-spread-malware-and-phishing-scams/

[^sysdig]: Sysdig. (2022-11-23). *Analysis of supply chain attacks through public Docker images*. Retrieved 2026-12-11, from https://www.sysdig.com/blog/analysis-of-supply-chain-attacks-through-public-docker-images

[^unit42]: Unit 42, Palo Alto Networks. (2021-03-26). *Malicious cryptojacking images*. Retrieved 2026-12-11, from https://unit42.paloaltonetworks.com/malicious-cryptojacking-images/

[^flare-mine]: Flare. (2025-12-22). *Cryptomining supply chain abuse on Docker Hub malware*. Retrieved 2026-12-11, from https://flare.io/learn/resources/blog/cryptomining-supply-chain-abuse-docker-hub-malware

[^binarly-xz]: Binarly. (2025). *Persistent risk: XZ Utils backdoor still lurking in Docker images*. Retrieved 2026-12-11, from https://www.binarly.io/blog/persistent-risk-xz-utils-backdoor-still-lurking-in-docker-images
