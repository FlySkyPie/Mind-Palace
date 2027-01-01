# 以自由開源軟體（FOSS）掃描冷門 Docker 映像的安全檢查指南

## 摘要

冷門 Docker 映像（來源不明、鮮少維護、自製 base image、非主流或客製化發行版、已停止更新的映像）最大的風險不是「掃描工具跑不起來」，而是**工具沒有真正看懂映像，卻回報「查無漏洞」**。主流漏洞掃描器（如 Trivy、Grype、OSV-Scanner）主要依賴映像內的 `/etc/os-release` 與套件管理員資料庫來判定作業系統與套件版本；一旦映像缺少可辨識的 OS 資訊，或使用自製 rootfs，OS 層的 CVE 比對就會失效，只會剩下語言套件、機密與設定檔檢查等局部結果[^trivy-docs][^grype-2796]。

因此，掃描冷門映像的正確策略是「**先不執行映像，取得可驗證的證據**」，再以多種互補工具交叉檢查：

1. 以 `skopeo`、`umoci`、`docker save` 在不執行任何映像指令的前提下保存與解包映像[^skopeo][^umoci]。
2. 驗證簽章與來源（`cosign`），未簽章者一律視為不可信[^cosign-verify]。
3. 產生 SBOM 與套件清單（Syft、cve-bin-tool），確認 OS 偵測結果與套件數量[^syft-repo][^cvebin-repo]。
4. 交叉執行 CVE 掃描（Trivy、Grype、OSV-Scanner、Clair），並在必要時以 `--distro` 手動指定發行版，但必須有證據支持[^trivy-distro][^grype-cli]。
5. 對沒有套件管理員的映像，改做二進位指紋與檔案層掃描（cve-bin-tool、Syft binary catalogers、ClamAV）[^cvebin-manual][^syft-binary][^clamav-repo]。
6. 檢查機密、映像設定、圖層殘留與最佳實務（Trivy secret/misconfig、Dockle、Dive、Hadolint）[^dockle-checks][^dive]。
7. 若非執行不可，才在強化沙箱中執行（rootless、namespace、唯讀、移除 capabilities、microVM 等）[^owasp]。

本報告以 zh_TW 撰寫，所有工具版本與 GitHub 資訊為 2027-01-01 檢視所得；工具版本演進快速，實作前請重新確認官方文件。

---

## 1. 什麼是「冷門映像」，為何難掃

「冷門」並非嚴格的技術分類，而是指**缺乏可信供應鏈與可預期結構**的映像。常見情境如下：

| 類型 | 例子 | 主要掃描困難 |
| :--- | :--- | :--- |
| 來源不明的映像 | 私人 registry、論壇流傳的映像、已下架的 Docker Hub 映像 | 無法驗證建置者、無簽章、無 SBOM |
| 自製或極簡 rootfs | `FROM scratch`、distroless、手工打包的 busybox/靜態執行檔 | 無 `/etc/os-release`、無套件管理員資料庫 |
| 非主流或客製發行版 | 衍生自 Alpine/Debian 但改過 `ID`、Embedded Linux、舊版 distro | 掃描器無法對應上游漏洞 feed |
| 已停止維護的映像 | 多年未更新的函式庫映像、EOL 發行版 | 上游安全資料停更，累積大量未修補 CVE |
| 語言/應用專用映像 | 小眾框架或第三方應用 | 語言套件可能存在，但缺少 OS 套件中繼資料 |

NIST SP 800-190 將容器風險分為映像、registry、orchestrator、執行期容器與宿主 OS 五大類；其中「映像風險」明確包含映像漏洞、組態缺陷、內嵌惡意程式、明文機密，以及**使用不受信任的映像**[^nist]。冷門映像通常同時命中多項。

```mermaid
flowchart TD
  A["取得映像參照（tag 或 digest）"] --> B{"是否有可驗證簽章與來源？"}
  B -->|"否／不明"| C["視為不受信任：僅在一次性隔離環境解包分析"]
  B -->|"是"| D["以 cosign 驗證身分與 digest"]
  D --> C
  C --> E["不執行映像：skopeo／umoci／docker save 取得 OCI 或 rootfs"]
  E --> F["盤點與 SBOM：Syft、cve-bin-tool"]
  F --> G["CVE 比對：Trivy、Grype、OSV-Scanner、Clair"]
  G --> H["未知發行版／靜態二進位：二進位指紋與檔案掃描"]
  H --> I["機密、設定、圖層與最佳實務：Trivy、Dockle、Dive、Hadolint"]
  I --> J["惡意程式與可疑檔案：ClamAV、人工檢查"]
  J --> K["彙整證據、標示信心與盲點"]
  K --> L{"是否必須執行？"}
  L -->|"否"| M["封存 SBOM、報告與 digest"]
  L -->|"是"| N["強化沙箱執行：rootless、唯讀、cap-drop、microVM"]
```

---

## 2. 工具選型總覽

以下工具皆為自由開源軟體，涵蓋「取得映像、產生 SBOM、漏洞比對、二進位掃描、機密與組態、簽章驗證」等不同層次。它們**不能互相取代**：SBOM 工具負責「有什麼」，漏洞掃描器負責「這些東西有沒有已知問題」，映像檢查工具負責「映像本身有沒有壞習慣」，簽章工具負責「這是誰做的」。

| 工具 | 主要角色 | 對冷門映像的關鍵能力 | 授權 | 最新版本 | GitHub Stars |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Syft[^syft-repo] | SBOM 產生 | 讀取 apk/dpkg/rpm 資料庫、語言套件與二進位指紋；可針對未知 rootfs 只啟用 binary catalogers | Apache-2.0 | 1.58.0 | 約 10.2k |
| Trivy[^trivy-repo] | 漏洞、機密、設定掃描 | 支援離線 DB、映像設定掃描；`--distro` 可覆寫 OS；可掃 tar、OCI、SBOM | Apache-2.0 | 0.77.0 | 約 41.5k |
| Grype[^grype-repo] | 漏洞掃描 | 直接吃 Syft SBOM；`--distro`、`--scope all-layers`、VEX、離線 DB 匯入 | Apache-2.0 | 0.124.0 | 約 13.6k |
| OSV-Scanner[^osv-repo] | 漏洞掃描（OSV 資料庫） | 支援容器映像與 SBOM；唯 OS 套件僅 Alpine/Debian/Ubuntu；可離線 | Apache-2.0 | 2.8.1 | 約 12.3k |
| Clair[^clair-repo] | 服務式漏洞掃描 | ClairCore 引擎、可自訂 scanner、air-gap、適合持續掃描大量映像 | Apache-2.0 | 4.9.0 | 約 11.1k |
| cve-bin-tool[^cvebin-repo] | 二進位元件漏洞掃描 | 554 種二進位 checker；可掃目錄與 tar；支援 SBOM 與離線資料 | GPL-3.0-or-later | 3.4 | 約 1.8k |
| Dockle[^dockle-repo] | 映像最佳實務 linter | CIS Docker Image 檢查、機密檔案/環境變數、可掃 tar、SARIF 輸出 | Apache-2.0 | 0.4.15 | 約 3.3k |
| Dive[^dive] | 圖層與內容檢視 | 逐層檢視檔案、Docker history、浪費空間；可 JSON 輸出 | MIT | 0.13.1 | 約 54.9k |
| ClamAV[^clamav-repo] | 惡意程式特徵掃描 | 可掃解包後的 rootfs；互補 CVE 掃描的不足 | GPL-2.0 | 1.5.5 | 約 8.0k |
| OpenSCAP[^openscap-repo] | 合規與 OVAL 掃描 | `oscap-chroot` 可掃任意 rootfs；需搭配 SSG 內容 | LGPL-2.1 | 1.4.6 | 約 1.9k |
| Cosign[^cosign-repo] | 簽章與證明驗證 | 驗證映像簽章、SBOM/SLSA attestation | Apache-2.0 | 3.1.7 | 約 6.6k |
| Skopeo[^skopeo] | 映像搬運與檢視 | 不需 Docker daemon；可先 inspect 再 copy 成 OCI 目錄 | Apache-2.0 | 1.25.2 | 約 11.5k |
| umoci[^umoci] | OCI 映像解包 | 可 rootless 解包成 rootfs，不執行映像 | Apache-2.0 | 0.6.0 | 約 971 |
| Hadolint[^hadolint] | Dockerfile linter | 取得 Dockerfile 時檢查最佳實務與 Shell 問題 | GPL-3.0 | 2.20.0 | 約 12.6k |
| Vuls[^vuls-repo] | 主機漏洞掃描 | **映像掃描自 v0.9.5 起已移除**，官方建議改用 Trivy | GPL-3.0 | 0.43.0 | 約 12.4k |

> **選型建議**：實務上以 **Syft + Trivy + Grype + cve-bin-tool + Dockle + Cosign** 為核心組合；Clair 適合已有 PostgreSQL 與持續掃描需求者；OSV-Scanner 適合作為第二意見與語言套件比對；OpenSCAP 用於 CIS/STIG 合規。Vuls 不應用於映像掃描[^vuls-docker]。

---

## 3. 標準作業流程（SOP）

### 3.1 第一步：取得映像但不執行

**絕對不要直接 `docker run` 或 `docker load` 來源不明的映像。** Docker 官方文件即指出，Docker daemon 本身可能因載入磁碟上的映像（`docker load`）或從網路拉取映像（`docker pull`）等輸入而受攻擊[^docker-sec]。關閉 Docker socket 掛載，於專用、可拋棄的 VM 或沙箱中操作。

建議流程：

```bash
IMAGE=registry.example.org/vendor/obscure-image:1.2.3

# 檢視遠端映像的 manifest、OS、架構、環境變數與 history，不必先拉取層
skopeo inspect docker://"$IMAGE"
skopeo inspect --config docker://"$IMAGE"

# 複製成 OCI layout，保留 digest 與圖層
skopeo copy docker://"$IMAGE" oci:./oci-layout:1.2.3

# 以非特權方式解包 OCI 映像為 rootfs（不執行映像中的任何程式）
umoci unpack --rootless --image ./oci-layout:1.2.3 ./bundle
```

另一個常見方式是 `docker save IMAGE -o image.tar`，再以 `tar` 或 Syft/Trivy/Dockle 直接處理 tar；但 `docker save` 需要先讓 Docker daemon 接觸映像，風險高於 `skopeo copy`[^skopeo][^docker-sec]。

解包後要留意：rootfs 內可能含 setuid/setgid 檔案、symlink、裝置檔或特殊權限檔案，因此應在唯讀、`noexec`、`nodev` 掛載的目錄中分析，並使用 `--rootless` 避免權限映射問題[^umoci]。

### 3.2 第二步：簽章與來源驗證

冷門映像通常沒有簽章。先試著驗證，若查無簽章或身分不符，就將其視為不受信任：

```bash
cosign verify \
  --certificate-identity="<預期的簽署者身分>" \
  --certificate-oidc-issuer="<預期的 OIDC 發行者>" \
  registry.example.org/vendor/obscure-image@sha256:<digest>
```

Cosign 的 keyless 驗證會檢查 Fulcio 憑證與 Rekor 透明日誌，並確認簽章中嵌入的 digest 與實際映像 digest 相符[^cosign-verify]。注意：

- **一律以 digest 驗證，不要以 tag 驗證**；tag 可被覆寫。
- **有簽章不等於安全**：簽章只回答「誰簽的、內容是否被改過」，不保證沒有漏洞或後門。
- Docker Content Trust（Notary v1）的 `notary.docker.io` 已於 2026-12-08 關閉，應改用 Sigstore/Cosign 或其他 OCI 簽章方案[^dct]。

### 3.3 第三步：產生 SBOM 與套件清單

SBOM 是後續所有比對的基礎。Syft 會從映像的 OS 套件資料庫（apk、dpkg、RPM 等）、語言套件中繼資料與二進位檔產生清單，並輸出 SPDX 或 CycloneDX[^syft-catalogers]。

```bash
# 從 OCI layout 產生 CycloneDX 與 SPDX 兩種 SBOM
syft --from oci-dir ./oci-layout -o cyclonedx-json=./sbom.cdx.json
syft --from oci-dir ./oci-layout -o spdx-json=./sbom.spdx.json
```

**對沒有套件管理員的映像**（例如 `FROM scratch` 或自製 rootfs），預設 catalogers 可能抓不到 OS 套件。此時 Syft 的 binary catalogers 可依檔名、ELF/PE metadata 指紋辨識約 100 多種已知軟體（nginx、redis、curl、python 等），並可辨識 Go 二進位內嵌模組與 Rust `cargo-auditable` 資訊[^syft-binary]。

```bash
# 未知 rootfs：先只看目錄內容與二進位指紋
syft ./bundle/rootfs --select-catalogers "+binary-classifier-cataloger"

# 或完全改用 binary 類 catalogers
syft ./bundle/rootfs --override-default-catalogers binary
```

**重要限制**：binary classifier 只認識有限的簽名樣式，不能取代套件資料庫；SBOM 中「沒有列出」某個函式庫，不代表它不存在。特別是靜態連結的 C/C++ 執行檔、自行編譯的元件與嵌入式韌體，需要額外的二進位掃描工具（見 3.5）。

也可用 cve-bin-tool 產生/讀取 SBOM，支援 SPDX、CycloneDX 與 SWID[^cvebin-manual]。

### 3.4 第四步：CVE 掃描與 OS 偵測

各家掃描器的核心差異在於「如何判定 OS」。Trivy、Grype、OSV-Scanner、Clair 等均以 `/etc/os-release`（或 `/etc/*release`）為主要依據[^trivy-docs][^clair-osrelease]。

#### Trivy

```bash
# 基本掃描：預設啟用 vuln 與 secret
trivy image --input image.tar --scanners vuln,secret,misconfig

# 加掃映像設定（ENV、歷史指令等）與密碼外洩檢查
trivy image --input image.tar \
  --scanners vuln,secret,misconfig,license \
  --image-config-scanners misconfig,secret
```

- Trivy 支援掃描 Docker Engine、containerd、Podman、registry、tar、OCI layout 等多種來源[^trivy-docs]。
- 若映像沒有可辨識的 OS，Trivy 不會回報 OS 套件漏洞，但仍會掃描語言套件、機密與設定[^trivy-docs]。
- `--distro <family>/<version>` 可手動指定發行版（**實驗性功能**，自 v0.59.0 加入），用於 `FROM scratch`、distroless、被移除 `/etc/os-release` 的映像[^trivy-distro][^trivy-cli]。
- 離線環境需先下載 DB，或用 `--db-repository` 指向內部鏡像；`--offline-scan` 是避免遠端 API 查詢（例如 Maven Central），**不等於不需要 DB**[^trivy-airgap]。

```bash
# 有證據支持時才手動指定：例如映像由 Debian 12 系的 distroless 衍生
trivy image --distro debian/12 --input image.tar

# 氣隙環境
trivy image --download-db-only
trivy image --skip-db-update --skip-java-db-update --skip-check-update \
  --offline-scan --input image.tar
```

#### Grype

Grype 本身不做套件盤點，而是以 **Syft 的 SBOM** 為輸入，對應本機 SQLite 漏洞資料庫比對[^grype-repo]。

```bash
# 直接掃映像或吃 SBOM
grype sbom:./sbom.cdx.json --scope all-layers
grype docker-archive:image.tar --scope all-layers

# 指定發行版（格式：<distro>[-:@]<version>）
grype docker-archive:image.tar --distro debian:12
```

- `--scope all-layers` 會分析映像的所有圖層，可抓到「安裝在某層、在後續層刪除」的套件與檔案；預設的 `squashed` 只看最終檔案系統[^grype-cli]。
- Grype 的 DB 預設有 5 天（120 小時）的年齡驗證，離線環境要調整 `db.validate-age`、`db.auto-update`，或用 `grype db import` 匯入 DB 壓縮檔[^grype-db]。
- 對未知發行版資料，Grype 曾有 CPE 平台比對錯誤（Issue #2796），使未知名稱的 distro 被當成 nil 而匹配到 Windows 專用漏洞；PR #3963 已改為保留未辨識但非空的 release ID[^grype-2796][^grype-pr3963]。即使如此，若 DB 沒有該 distro 的資料，OS 套件仍可能無法完整比對，只會以警告提示，不會自動變成「安全」[^grype-pr3963]。

#### OSV-Scanner

```bash
osv-scanner scan image --archive ./image.tar
```

- OS 套件僅支援 Alpine、Debian、Ubuntu（含 chiseled 套件）；語言套件支援 Go、Rust、Java、Node、Python 等[^osv-image]。
- 可產生依圖層標示的結果，並支援 `--offline` 使用本地 OSV 資料庫[^osv-image][^osv-offline]。
- 適合當作第二意見，不建議單獨作為非 Alpine/Debian/Ubuntu 映像的唯一依據。

#### Clair

Clair 以 ClairCore 為核心，包含 indexer、matcher、notifier 三個服務，需搭配 PostgreSQL；適合把掃描當成長期服務、持續追蹤新 CVE 的情境[^clair-docs]。Clair 的 `osrelease` scanner 會解析 `/etc/os-release`，找不到時可能退回預設的 `Linux` 發行版，因此仍可能發生「有掃描但沒有對應漏洞資料」的情形[^clair-osrelease]。Clair 支援 air-gap 設定與 `clairctl export-updaters`/`import-updaters` 等離線資料搬運方式[^clair-docs]。

#### OpenSCAP（合規取向）

OpenSCAP 的 `oscap-chroot` 或 `oscap --root` 可直接掃描已解包的 rootfs，搭配 SCAP Security Guide（SSG）的資料流執行 CIS、STIG、OSPP 等設定合規檢查[^openscap-manual][^ssg]。

```bash
oscap-chroot ./bundle/rootfs xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_cis \
  --report report.html \
  /usr/share/xml/scap/ssg/content/ssg-debian12-ds.xml
```

此工具**不是**通用 CVE 掃描器：它需要與發行版相符的 SSG 內容，對非主流或客製發行版通常沒有對應資料。它補強的是「設定是否安全」與「系統是否符合基準」，而非「套件是否有已知漏洞」。

#### 不建議：Vuls

Vuls 曾支援 Docker 映像掃描，但官方文件明確表示映像掃描自 v0.9.5 起已淘汰，建議直接使用 Trivy[^vuls-docker]。Vuls 仍可用於掃描執行中主機及其上容器內的套件，但不是冷門映像的離線掃描方案。

### 3.5 未知發行版與無套件管理員：二進位層掃描

對「沒有 `/etc/os-release`、沒有 apk/dpkg/rpm 資料庫」的映像，建議補做以下檢查：

1. **用 file 與 ELF metadata 盤點執行檔**：檢查是否有自帶函式庫的靜態執行檔、Go 二進位、Rust 二進位，並以 Syft 的 binary catalogers 抽取內嵌版本資訊[^syft-binary]。
2. **使用 cve-bin-tool**：內建 554 種二進位 checker，可掃目錄與 tar，資料來源包含 NVD、OSV 等；支援 `--offline` 與 DB 匯出/匯入[^cvebin-manual][^cvebin-repo]。

```bash
# 掃解包後的 rootfs（目錄）
cve-bin-tool ./bundle/rootfs

# 也可直接掃 docker save 的 tar
cve-bin-tool image.tar

# 離線：先在有網路的機器匯出，再到離線機器匯入
cve-bin-tool --offline ./bundle/rootfs
```

3. **雜湊與檔案清單比對**：將關鍵執行檔（`/bin`、`/usr/bin`、`/sbin`、`/lib`）的 SHA-256 與已知發行版套件清單比對，可抓出被替換或未經套件管理員安裝的檔案；此步驟需人工判讀，FOSS 工具可協助產生清單。
4. **注意：二進位掃描仍是簽名/字串比對**，新編譯、加殼或自行修補的函式庫可能無法辨識。

### 3.6 機密、映像設定、圖層與惡意程式

除了 CVE，冷門映像最容易出問題的是「不該存在的東西」：

#### 機密與設定

Trivy 的 `secret` scanner 與 `--image-config-scanners secret` 可檢查歷史層與映像設定中的環境變數是否含硬編碼秘密；`misconfig` 與 `--image-config-scanners misconfig` 會把映像設定轉成 Dockerfile 形式檢查，例如是否缺少 `USER`、使用 `ADD` 而非 `COPY` 等[^trivy-docs]。

#### Dockle

Dockle 以 CIS Docker Image 基準與自有規則檢查映像，包含：

- `CIS-DI-0001`：是否建立非 root 使用者
- `CIS-DI-0002`：是否使用可信基礎映像
- `CIS-DI-0003`：是否安裝不必要套件
- `CIS-DI-0005`：是否啟用 Docker Content Trust
- `CIS-DI-0006`：是否設定 HEALTHCHECK
- `CIS-DI-0010`：是否在映像中儲存機密
- `DKL-DI-0001`：是否使用 sudo

等項目[^dockle-checks]。它可直接讀取 `docker save` 的 tar，無需 Docker daemon：

```bash
dockle --input image.tar -f json > dockle.json
```

Dockle 最後一個版本為 2025-01-06 的 0.4.15，維護活動偏低，但仍可作為映像最佳實務的快速檢查；不要把它當成漏洞掃描器[^dockle-repo]。

#### Dive

Dive 可逐層瀏覽映像檔案系統與 Docker history，標示每層新增、修改、刪除的檔案，並估算浪費空間。它特別適合檢查「在某層刪除、但仍留在下層」的檔案，例如被刪掉的金鑰、暫存安裝檔或惡意程式[^dive]。

```bash
dive obscure-image:1.2.3 --source docker-archive:./image.tar --json dive.json
```

#### Hadolint

只有在能取得原始 Dockerfile 時才適用；它檢查 FROM 是否釘版本、是否使用 latest、是否以 root 執行、apt/apk 快取是否清理、是否使用 sudo、Shell 指令是否安全等[^hadolint]。對只拿到映像本體的情境，可用 Trivy 的映像設定掃描或 Dive 的 history 反推。

#### ClamAV

ClamAV 是特徵碼式惡意程式掃描器，對解包後的 rootfs 遞迴掃描：

```bash
clamscan --recursive --log=clamav.log ./bundle/rootfs
```

它**不是** CVE 掃描器：病毒庫主要針對惡意程式，不會告訴你某個 openssl 版本有哪些漏洞[^clamav-scan]。優點是可補抓挖礦程式、WebShell、常見後門等；缺點是對新式或客製惡意程式偵測有限，且需要定期更新病毒庫。

### 3.7 若必須執行：強化沙箱

若業務上非得執行冷門映像，至少採用以下防護（依 OWASP Docker Security Cheat Sheet 與 Docker 官方安全文件整理）[^owasp][^docker-sec]：

- 使用非 root 使用者（`USER` 指令或 `--user`），並啟用 user namespace remapping。
- 移除所有 capabilities（`--cap-drop all`），只加入最低需求；禁止 `--privileged`。
- 設定 `--security-opt=no-new-privileges=true`，避免 setuid 提權。
- 使用唯讀 root filesystem（`--read-only`）與 `tmpfs` 作為必要暫存。
- 停用非必要網路，限制輸出流量；**不要掛載 `/var/run/docker.sock`**。
- 套用 seccomp、AppArmor 或 SELinux 預設設定檔，不要關閉。
- 限制 CPU、記憶體、process 數量與檔案描述符。
- 使用 rootless Docker 或 rootless Podman。
- 對高風險映像，使用 microVM 類隔離（如 Kata Containers）以取得獨立 guest kernel；一般容器仍共享宿主核心。
- 將掃描與解包流程放在可拋棄 VM 中，避免解析惡意壓縮檔或惡意映像時影響主要環境。

---

## 4. 端到端指令範例

以下為一套最小可行的冷門映像檢查流程（在可拋棄的 Linux 分析機上執行）：

```bash
set -euo pipefail

IMAGE="registry.example.org/vendor/obscure-image:1.2.3"

# 0) 先記錄 digest，之後所有報告都綁定這個 digest
skopeo inspect docker://"$IMAGE"

# 1) 驗證簽章（若無簽章或身分不符，標記為不可信）
cosign verify \
  --certificate-identity="<預期身分>" \
  --certificate-oidc-issuer="<預期 OIDC issuer>" \
  "$IMAGE@sha256:<digest>" || echo "尚未驗證或未簽章"

# 2) 轉成 OCI layout 並解包（不執行映像）
skopeo copy "docker://$IMAGE" "oci:./oci-layout:1.2.3"
umoci unpack --rootless --image ./oci-layout:1.2.3 ./bundle

# 3) 產生 SBOM
syft --from oci-dir ./oci-layout -o cyclonedx-json=./sbom.cdx.json
syft --from oci-dir ./oci-layout -o spdx-json=./sbom.spdx.json
syft --from oci-dir ./oci-layout -o json=./sbom.syft.json

# 4) 產生 tar 供其他工具使用（若沒有 Docker，可用 skopeo 轉 docker-archive）
skopeo copy "oci:./oci-layout:1.2.3" "docker-archive:./image.tar"

# 5) 漏洞與機密掃描
trivy image --input ./image.tar \
  --scanners vuln,secret,misconfig \
  --image-config-scanners misconfig,secret \
  --format json > trivy.json

grype sbom:./sbom.cdx.json --scope all-layers -o json > grype.json

osv-scanner scan image --archive ./image.tar --format json > osv.json || true
# 離線時於前述指令加 --offline；本地 DB 需事先準備

# 6) 未知發行版/靜態二進位補強
cve-bin-tool ./bundle/rootfs
clamscan --recursive --log=clamav.log ./bundle/rootfs || true

# 7) 映像本體檢查
dockle --input ./image.tar -f json > dockle.json || true
dive obscure-image:1.2.3 --source docker-archive:./image.tar --json dive.json

# 8) 人工確認 OS 偵測與套件數量（報告中必須記錄）
jq '.distro, (.artifacts | length)' sbom.syft.json
jq '.Metadata.OS' trivy.json 2>/dev/null || true
```

如果映像確認為某發行版衍生（例如由 `/etc/os-release`、套件資料庫或官方文件可證明），才加上：

```bash
trivy image --distro debian/12 --input ./image.tar
grype --distro debian:12 docker-archive:./image.tar
```

如果環境離線：

```bash
# Trivy：先下載 DB 或使用內部 registry 的 db-repository
trivy image --download-db-only
trivy image --skip-db-update --skip-java-db-update --skip-check-update \
  --offline-scan --input ./image.tar

# Grype：匯入預先下載的 DB 壓縮檔，關閉自動更新與 DB 年齡檢查
grype db import ./grype-db.tar.gz
GRYPE_DB_AUTO_UPDATE=false GRYPE_DB_VALIDATE_AGE=false \
  grype sbom:./sbom.cdx.json
```

---

## 5. 判讀陷阱與注意事項

冷門映像的掃描報告很容易「看起來很乾淨，實際上沒掃到」。以下是最常見的判讀錯誤：

| 現象 | 實際意義 | 建議處理 |
| :--- | :--- | :--- |
| 報告顯示 0 個 OS 套件漏洞，且沒有顯示偵測到的 OS | 發行版未被辨識，OS 套件比對可能完全沒跑 | 檢查 `/etc/os-release`、套件 DB 與 history；確認掃描器的發行版欄位；以 `--distro` 指定前必須有證據[^trivy-docs][^grype-2796] |
| SBOM 只有少量語言套件 | 可能是 scratch/distroless 或缺少套件 DB，不是映像很乾淨 | 加跑 binary classifiers、cve-bin-tool、檔案系統盤點[^syft-binary][^cvebin-manual] |
| 只掃最終層就說「沒有金鑰」 | 金鑰可能在上層加入、下層刪除，仍存在於 layer tar | 使用 `--scope all-layers` 與 Dive 檢視所有圖層[^grype-cli][^dive] |
| 漏洞數量極少或極多 | 可能來自 CPE 錯誤匹配、distro 對應錯誤或 EOL 資料停更 | 用第二套工具（OSV / cve-bin-tool / Clair）交叉比對；檢查 DB 更新日期 |
| `--distro` 指定後結果改變 | 你正在假設映像的發行版系譜 | 只能依實際證據指定；亂猜會造成偽陰性或偽陽性[^trivy-distro][^grype-cli] |
| 映像有 cosign 簽章 | 只代表來源與完整性，不代表內容安全 | 仍須完成 SBOM、CVE、機密與設定檢查[^cosign-verify] |
| 掃描器版本很新，但 DB 很舊 | 新 CVE 不會出現 | 更新 DB；離線環境要建立 DB 同步流程[^trivy-airgap][^grype-db] |
| 映像已 EOL | 上游已停止修補，漏洞清單只會增長 | 即使沒有高風險 CVE，也應視為高風險並規劃替換 |

### 5.1 關於「未知發行版」的處理原則

1. **先確認是否真的未知**：查看 `/etc/os-release`、`/etc/*release`、`/var/lib/dpkg/status`、`/lib/apk/db/installed`、`/var/lib/rpm/Packages` 等檔案。
2. **不要預設它是某個主流發行版**：即使映像標籤寫著 `alpine`，也可能被改造過。應以檔案內容與套件資料庫為準。
3. **若必須指定 `--distro`**：在報告中記錄指定依據（例如「映像內含 dpkg 資料庫且版本字串為 Debian 12」），並同時呈現「未指定 distro」與「指定後」兩種結果。
4. **若無法判定**：只能依賴二進位掃描、SBOM 語言套件、機密與組態檢查，並在報告中明確標示「OS 套件漏洞覆蓋率不足」。

### 5.2 工具互補與第二意見

單一掃描器的資料庫與匹配邏輯不同，對冷門映像建議至少使用兩套：

- **Trivy + Grype**：兩者的 distro 偵測與 DB 來源不同，可互相比對。
- **OSV-Scanner**：對語言套件與 Alpine/Debian/Ubuntu 有獨立資料來源，作為第二意見[^osv-image]。
- **cve-bin-tool**：針對靜態連結與無套件管理員的元件，補足 OS 套件掃描的盲區[^cvebin-manual]。
- **Clair**（若已部署）：適合持續監控新披露漏洞[^clair-docs]。

### 5.3 掃描不是一次性工作

NIST SP 800-190 強調容器映像應定期重建與重新部署，因為新漏洞會持續被披露，且執行中的容器不會自動更新[^nist]。冷門映像若無法重建，至少應：

- 定期重掃並比對新增 CVE；
- 保存 SBOM 與掃描結果，以便 CVE 公佈後回溯影響範圍；
- 將 digest、工具版本、DB 版本與掃描時間記錄在报告中，確保可重現。

---

## 6. 結論

掃描冷門 Docker 映像時，FOSS 工具鏈本身不是瓶頸；真正的瓶頸是**對映像的可見度**。建議把流程拆成互補的層次：

1. **不執行**：用 Skopeo/umoci 取得並解包，避免讓不受信任映像進入 Docker daemon 或執行環境[^skopeo][^umoci][^docker-sec]。
2. **驗來源**：Cosign 驗章；沒有簽章就當作不可信[^cosign-verify]。
3. **建清單**：Syft 產生 SBOM，確認 OS 與套件是否真的被辨識[^syft-catalogers]。
4. **找漏洞**：Trivy 與 Grype 交叉掃描，必要時才以 `--distro` 指定；再用 OSV-Scanner 與 cve-bin-tool 補強[^trivy-docs][^grype-cli][^osv-image][^cvebin-manual]。
5. **查壞習慣與殘留**：Dockle、Dive、Trivy secret/misconfig、Hadolint、ClamAV 各司其職[^dockle-checks][^dive][^clamav-scan]。
6. **保留證據與盲點**：所有結果綁定 digest，明確記錄哪些檢查因缺少 OS 資訊而無法完成。
7. **非必要不執行**；必須執行時採用強化沙箱與最小權限[^owasp]。

最重要的原則是：**「沒有回報漏洞」不等於「沒有漏洞」**。對冷門映像，應把「掃描覆蓋率」與「結果」同等對待；當工具無法辨識發行版時，報告必須明確標示這個限制，而不是把空白的 CVE 清單當成安全證明。

---

## 參考文獻

[^trivy-repo]: Aqua Security. (2026). *Trivy* (Version 0.77.0) [Computer software]. GitHub. https://github.com/aquasecurity/trivy
[^trivy-docs]: Aqua Security. (n.d.). *Container image*. Trivy Documentation. Retrieved 2027-01-01, from https://trivy.dev/latest/docs/target/container_image/
[^trivy-distro]: Aqua Security. (2025-01-30). *v0.59.0* [Release notes]. GitHub. https://github.com/aquasecurity/trivy/releases/tag/v0.59.0
[^trivy-cli]: Aqua Security. (n.d.). *trivy image*. Trivy Documentation. Retrieved 2027-01-01, from https://trivy.dev/latest/docs/guide/references/configuration/cli/trivy_image/
[^trivy-airgap]: Aqua Security. (n.d.). *Air gap environments*. Trivy Documentation. Retrieved 2027-01-01, from https://trivy.dev/latest/docs/guide/advanced/air-gap/
[^grype-repo]: Anchore. (2026). *Grype* (Version 0.124.0) [Computer software]. GitHub. https://github.com/anchore/grype
[^grype-cli]: Anchore. (n.d.). *Grype CLI reference*. Anchore OSS Documentation. Retrieved 2027-01-01, from https://oss.anchore.com/docs/reference/grype/cli/
[^grype-db]: Anchore. (n.d.). *Vulnerability database*. Anchore OSS Documentation. Retrieved 2027-01-01, from https://oss.anchore.com/docs/guides/vulnerability/database/
[^grype-2796]: Anchore. (n.d.). *Unknown distro id field will allow windows matches* (Issue #2796) [Online issue]. GitHub. Retrieved 2027-01-01, from https://github.com/anchore/grype/issues/2796
[^grype-pr3963]: Anchore. (2026-11). *fix(distro): preserve unrecognized non-empty release IDs* (Pull request #3963) [Online pull request]. GitHub. https://github.com/anchore/grype/pull/3963
[^syft-repo]: Anchore. (2026). *Syft* (Version 1.58.0) [Computer software]. GitHub. https://github.com/anchore/syft
[^syft-catalogers]: Anchore. (n.d.). *Catalogers*. Anchore OSS Documentation. Retrieved 2027-01-01, from https://oss.anchore.com/docs/guides/sbom/catalogers/
[^syft-binary]: Anchore. (n.d.). *Binary*. Anchore OSS Documentation. Retrieved 2027-01-01, from https://oss.anchore.com/docs/capabilities/binary/
[^osv-repo]: Google. (2026). *OSV-Scanner* (Version 2.8.1) [Computer software]. GitHub. https://github.com/google/osv-scanner
[^osv-image]: Google. (n.d.). *Scan container images*. OSV-Scanner Documentation. Retrieved 2027-01-01, from https://google.github.io/osv-scanner/usage/scan-image
[^osv-offline]: Google. (n.d.). *Offline mode*. OSV-Scanner Documentation. Retrieved 2027-01-01, from https://google.github.io/osv-scanner/usage/offline-mode
[^clair-repo]: Quay. (2025). *Clair* (Version 4.9.0) [Computer software]. GitHub. https://github.com/quay/clair
[^clair-docs]: Quay. (n.d.). *Clair documentation*. Retrieved 2027-01-01, from https://quay.github.io/clair/
[^clair-osrelease]: Quay. (n.d.). *osrelease scanner* [Source code]. GitHub. Retrieved 2027-01-01, from https://github.com/quay/claircore/blob/main/osrelease/scanner.go
[^cvebin-repo]: OpenSSF. (2025). *CVE Binary Tool* (Version 3.4) [Computer software]. GitHub. https://github.com/ossf/cve-bin-tool
[^cvebin-manual]: OpenSSF. (n.d.). *CVE Binary Tool user manual*. Retrieved 2027-01-01, from https://cve-bin-tool.readthedocs.io/en/latest/MANUAL.html
[^dockle-repo]: GoodWithTech. (2025). *Dockle* (Version 0.4.15) [Computer software]. GitHub. https://github.com/goodwithtech/dockle
[^dockle-checks]: GoodWithTech. (n.d.). *Checkpoint*. GitHub. Retrieved 2027-01-01, from https://github.com/goodwithtech/dockle/blob/master/CHECKPOINT.md
[^dive]: Goodman, A. (2025). *Dive* (Version 0.13.1) [Computer software]. GitHub. https://github.com/wagoodman/dive
[^hadolint]: Hadolint. (2026). *Hadolint* (Version 2.20.0) [Computer software]. GitHub. https://github.com/hadolint/hadolint
[^clamav-repo]: Cisco Talos. (2026). *ClamAV* (Version 1.5.5) [Computer software]. GitHub. https://github.com/Cisco-Talos/clamav
[^clamav-scan]: Cisco Talos. (n.d.). *Scanning*. ClamAV Documentation. Retrieved 2027-01-01, from https://docs.clamav.net/manual/Usage/Scanning.html
[^skopeo]: containers. (2026). *Skopeo* (Version 1.25.2) [Computer software]. GitHub. https://github.com/containers/skopeo
[^umoci]: Open Container Initiative. (2026). *umoci* (Version 0.6.0) [Computer software]. GitHub. https://github.com/opencontainers/umoci
[^cosign-repo]: Sigstore. (2026). *Cosign* (Version 3.1.7) [Computer software]. GitHub. https://github.com/sigstore/cosign
[^cosign-verify]: Sigstore. (n.d.). *Verifying signatures*. Sigstore Documentation. Retrieved 2027-01-01, from https://docs.sigstore.dev/cosign/verifying/verify/
[^dct]: Docker. (n.d.). *Content trust in Docker*. Docker Documentation. Retrieved 2027-01-01, from https://docs.docker.com/engine/security/trust/
[^docker-sec]: Docker. (n.d.). *Docker Engine security*. Docker Documentation. Retrieved 2027-01-01, from https://docs.docker.com/engine/security/
[^nist]: National Institute of Standards and Technology. (2017). *Application container security guide* (NIST Special Publication 800-190). https://doi.org/10.6028/NIST.SP.800-190
[^owasp]: OWASP Foundation. (n.d.). *Docker security cheat sheet*. OWASP Cheat Sheet Series. Retrieved 2027-01-01, from https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
[^vuls-repo]: Future Architect. (2026). *Vuls* (Version 0.43.0) [Computer software]. GitHub. https://github.com/future-architect/vuls
[^vuls-docker]: Future Architect. (n.d.). *Tutorial: Scan Docker image*. Vuls Documentation. Retrieved 2027-01-01, from https://vuls.io/docs/en/tutorial-scan-docker-image.html
[^openscap-repo]: OpenSCAP. (2026). *OpenSCAP* (Version 1.4.6) [Computer software]. GitHub. https://github.com/OpenSCAP/openscap
[^openscap-manual]: OpenSCAP. (n.d.). *OpenSCAP user manual*. GitHub. Retrieved 2027-01-01, from https://github.com/OpenSCAP/openscap/blob/main/docs/manual/manual.adoc
[^ssg]: ComplianceAsCode. (n.d.). *ComplianceAsCode/content*. GitHub. Retrieved 2027-01-01, from https://github.com/ComplianceAsCode/content
