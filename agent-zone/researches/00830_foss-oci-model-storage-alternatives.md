# Docker Hub `ai` 命名空間的 FOSS 替代方案：以 OCI 映像與 OCI Artifact 存放 AI 模型

## 摘要

Docker 於 Docker Hub 上開設了官方的 [`ai` 命名空間](https://hub.docker.com/u/ai)，把 AI 模型包裝成 **OCI Artifact**（而非傳統容器映像）後上架，並由 **Docker Model Runner**（`docker model` 外掛）負責拉取、封裝與執行[^dh-ai][^dmr]。本文的目的，是找出功能等價、但屬於自由與開放原始碼軟體（FOSS）的替代方案，焦點放在「**用 OCI 映像／OCI Artifact 來儲存與散布 AI 模型**」這件事上。

核心結論：**Docker Model Runner 本身其實也是 Apache-2.0 授權的開源專案**[^dmr-repo]，因此「FOSS 替代方案」真正的差異不在授權，而在**對既有容器工具鏈的依賴程度**與**是否綁定 Docker 生態**。若要完全脫離 Docker，最貼近的替代品是 **KServe Modelcar / OCI Image Volume**（把模型做成容器映像直接掛載，用原生 Kubernetes 執行）[^kserve-oci]，其次是 **KitOps / CNCF ModelPack**（把模型、資料集、程式碼與設定打包成可簽章的 OCI 套件）[^kitops][^modelpack]。

## 背景：Docker 的 `ai` 命名空間如何用 OCI 存放模型

Docker Hub 的 `ai` 命名空間是 Docker 官方的「AI 模型庫」，內含上百個以 **OCI Artifact** 形式發佈的模型（頁面上標示為 *Artifact*，而非一般 *Image*）[^dh-ai]。為此 Docker 定義了專屬的媒體型別（media type）[^docker-oci-blog]：

- `application/vnd.docker.ai.model.config.v0.1+json`：模型設定（config）
- `application/vnd.docker.ai.gguf.v3`：裝載 GGUF 權重檔的圖層（layer）
- `application/vnd.docker.ai.license`：授權條文的圖層

其 manifest 仍沿用 OCI Image Manifest（`application/vnd.oci.image.manifest.v1+json`），但 config 的媒體型別不同，因此「model artifact」在語意上被刻意與容器映像區隔[^docker-oci-blog]。Docker 選擇 OCI Artifact 而非容器映像有四個理由[^docker-oci-blog]：

1. 可用自訂 config schema 低成本地讀取模型中介資料；
2. 避免對大型、高熵的模型檔做 tar 壓縮（壓縮率低且耗時）；
3. 讓「模型」與「推論引擎」解耦，使用者可自選引擎；
4. 語意清楚：模型 artifact 本身不可獨立執行。

實作上，Docker 的每個圖層只放**單一未壓縮檔案**，可讓推論引擎直接 memory-map；且圖層不帶檔名與階層，確保相同模型永遠產生相同 digest，利於快取與去重[^docker-oci-blog]。

```mermaid
flowchart LR
  A["GGUF / Safetensors 權重"] --> B["docker model package"]
  B --> C["OCI Artifact<br/>config: vnd.docker.ai.model.config<br/>layer: vnd.docker.ai.gguf.v3"]
  C --> D["推送到任何 OCI Registry<br/>Docker Hub / Harbor / ACR"]
  D --> E["docker model pull / run"]
  E --> F["llama.cpp / vLLM 推論引擎"]
```

## 評估標準

本文以四項標準篩選與比較候選方案：

- **開放授權**：是否為 OSI 認可的 FOSS 授權；
- **OCI 儲存**：是否以 OCI 映像或 OCI Artifact 作為模型的儲存／散布格式；
- **去 Docker 依賴**：能否在不安裝 Docker 的情況下運作；
- **生態成熟度**：社群規模（以 GitHub 星數為代理指標）與標準化程度。

## 替代方案候選

### 一、套件化與散布工具

#### 1. KitOps（`kit`）

KitOps 是 CNCF Sandbox 專案，採用 Apache-2.0 授權，約 1.5k 顆星[^kitops][^kitops-gh]。它定義了 **ModelKit**：一種符合 OCI 規範的打包格式，可把模型權重、資料集、程式碼、prompt、設定與文件各自存成獨立的 OCI 圖層，並以 `Kitfile` 描述佈局（概念上類似 `Dockerfile`）[^kitops]。工作流刻意模仿 Docker：`kit init`、`kit pack`、`kit push`、`kit pull`、`kit unpack`、`kit inspect`、`kit diff`[^kitops]。ModelKit 支援 Cosign 簽章與選擇性解包（只拉需要的圖層），因此被視為「把容器登錄庫變成 AI 登錄庫」的工具[^kitops]。

#### 2. CNCF ModelPack / Model Spec（`modctl`）

ModelPack（規格名為 **Model Spec**）是 CNCF Sandbox 專案，Apache-2.0 授權，spec 倉庫約 242 顆星、參考 CLI `modctl` 約 85 顆星[^modelpack][^modctl]。它定義了廠商中立的 OCI Artifact 標準，以 `application/vnd.cncf.model.*` 系列媒體型別描述權重、權重設定、文件、程式碼與資料集，並建議模型權重使用未壓縮圖層[^modelpack]。官方列出的符合性實作僅兩個：參考實作 `modctl`，以及 KitOps（以 `--use-model-pack` 產出 ModelPack 格式）[^modelpack-impl]。`modctl` 提供 `build`、`pull`、`push`、`inspect` 等指令[^modctl]。

#### 3. ORAS（OCI Registry As Storage）

ORAS 是 CNCF Sandbox 專案，Apache-2.0 授權，約 2.5k 顆星，是通用的 OCI 登錄庫客戶端[^oras]。它**對 AI 模型沒有任何內建認知**：`.gguf` 與 `.txt` 對它而言同樣是不透明 blob，由使用者透過 `--artifact-type` 自行賦予語意[^oras]。因此 ORAS 是「最底層、最通用」的選擇：它是 KitOps、LocalAI 等工具在建構 OCI 推送邏輯時的常見依賴[^oras][^localai]。缺點是缺乏模型專屬的中介資料與執行能力，純粹是搬運工具。

#### 4. RamaLama

RamaLama 由 containers 社群（Podman 相關）開發，MIT 授權，約 3.1k 顆星[^ramalama]。它主打「用容器的方式使用 AI 模型」，可直接以 `oci://` 前綴從任何 OCI 容器登錄庫（Quay、Docker Hub、Pulp、Artifactory）拉取模型，並提供 `ramalama convert` 把本機模型（含 Ollama 格式）轉成 OCI 映像後推送[^ramalama]。與 Docker Model Runner 不同，它預設使用 **Podman**，且不綁定特定登錄庫[^ramalama]。

### 二、可從 OCI 登錄庫直接拉取模型的本機執行環境

#### 5. Ollama

Ollama 為 MIT 授權，GitHub 星數約 188k，是目前最普及的本機模型執行環境[^ollama]。其**內部儲存格式本身即為 Docker Registry v2 相容的 content-addressable 結構**：manifest 使用 `application/vnd.docker.distribution.manifest.v2+json`，圖層媒體型別包含 `application/vnd.ollama.image.model`、`application/vnd.ollama.image.license` 等[^ollama-manifest][^ollama-layer]。Ollama 亦實作了完整的 Registry v2 API（含 blob 上傳、manifest PUT、跨倉庫 blob 掛載），因此可 push/pull 到 OCI 相容登錄庫[^ollama]。這使 Ollama 成為 Docker Model Artifact 之外、最成熟的「模型即 OCI」實作之一，但它預設的模型來源是其自有的 `registry.ollama.ai`[^ollama]。

#### 6. LocalAI

LocalAI 為 MIT 授權（名稱與 logo 不在授權範圍），約 50.6k 顆星[^localai]。它提供真正的一級 OCI 支援：可用 `local-ai run oci://localai/phi-2:latest` 直接從 OCI 登錄庫執行模型，模型庫（gallery）本身也能以 `oci://` 形式存放於容器登錄庫，並支援簽章驗證與私有登錄庫（GHCR、Quay、Harbor、Artifactory、ECR）[^localai]。其 `pkg/oci/` 套件即採用 ORAS Go 客戶端[^localai]。LocalAI 因此是最接近「自架版 Docker Model Runner」的 FOSS 選擇。

### 三、部署與服務層

#### 7. KServe Modelcar 與 OCI Image Volume

若目標是**在 Kubernetes 上以容器映像存放模型**，KServe 是目前最成熟的方案，Apache-2.0 授權，約 6.3k 顆星，為 CNCF Incubating 專案[^kserve-oci]。它提供兩種模式[^kserve-oci]：

- **Modelcar**：把模型打進容器映像（放在 `/models/`），KServe 注入 sidecar 容器並以符號連結把模型共享給服務容器。適用任何 Kubernetes 版本，代價是每個 Pod 約 4 秒的額外開銷。
- **OCI Image Volume（原生）**：使用 Kubernetes 的 **KEP-4639** `ImageVolume` 功能，把 OCI 映像直接掛載成唯讀 volume，不需 sidecar。K8s 1.31–1.32 為 Alpha、1.33–1.35 為 Beta（1.33 起支援 `subPath`）、1.36 起 GA[^kep4639][^k8s-image-volume]。冷啟動 140 GB 模型約 12 秒，且與模型大小無關。

這是與 Docker Model Runner 在架構上差異最大的路線：模型是**真正的容器映像**，而非自訂媒體型別的 OCI Artifact，因而能沿用既有的映像快取、簽章與掃描機制[^kserve-oci]。

### 四、支援存放模型的登錄庫

#### 8. Harbor

Harbor 為 Apache-2.0 授權、CNCF **Graduated** 專案，約 29.8k 顆星[^harbor]。除支援使用者自訂 OCI Artifact 外，Harbor v2.13 起加入專屬的 **CNAI（Cloud Native AI）artifact processor**，提供模型瀏覽介面（架構、參數量、格式）、CNAI 模型規格註解與大模型 P2P 預熱，並可與 ORAS、KitOps 搭配[^harbor]。

#### 9. zot

zot 為 Apache-2.0 授權、CNCF Sandbox 專案，約 3.1k 顆星，是純 OCI Distribution Spec 實作的輕量登錄庫，可存放任何 OCI Artifact（含模型），支援 OCI 1.1 referrers API；特色是單一執行檔、無執行期依賴，適合邊緣與氣隙環境[^zot]。

### 五、其他值得注意的專案

#### 10. AIKit（kaito-project/aikit）

AIKit 是 Go 撰寫的平台，用於託管、部署、建置與微調 LLM，會把模型打包成 OCI Artifact 以發布至任何 OCI 相容登錄庫，並支援 CNCF ModelPack 規格，預建映像發佈於 GHCR；MIT 授權，約 544 顆星[^aikit]。

#### 11. KubeAI（kubeai-project/kubeai）

KubeAI 是 Kubernetes 的 AI 推論 Operator，Apache-2.0 授權，約 1.3k 顆星。其 `load-models-from-oci` 功能允許把模型權重包成 OCI 容器映像，再以唯讀 volume 掛載進模型服務 Pod，並支援 vLLM、Ollama 等後端[^kubeai]。

#### 12. OMLMD（containers/omlmd）

OMLMD 由 Red Hat 的 containers 組織維護，Apache-2.0 授權，約 83 顆星，提供 Python SDK 與 CLI，把 ML 模型檔與中介資料（作者、準確率、授權）一併存入 OCI 倉庫[^omlmd]。星數偏低，但屬企業級參考實作。

#### 13. Spegel 與 Nydus（加速層）

Spegel 為 MIT 授權、約 3.8k 顆星的無狀態節點內 OCI 登錄庫鏡像，以 Kademlia DHT 做節點間 P2P 映像分散，可加速模型映像在叢集內的散布[^spegel]。Nydus（Apache-2.0，約 2.8k 顆星，Dragonfly 生態）則提供映像的按需（lazy）載入，常被用來加速大型模型容器映像的下載[^nydus]。兩者皆非模型封裝格式，而是散布加速的基礎設施。

## 比較總表

| 方案 | 定位 | 授權 | 星數（約） | 以 OCI 存模型 | 需 Docker？ |
|---|---|---|---|---|---|
| Docker Model Runner | 模型封裝＋執行 | Apache-2.0 | 668[^dmr-repo] | 是（自訂 Artifact） | 是（亦可獨立 `dmr`） |
| KitOps | 模型套件化 | Apache-2.0 | 1.5k[^kitops-gh] | 是（ModelKit／ModelPack） | 否 |
| ModelPack / modctl | OCI 模型標準 | Apache-2.0 | 242 / 85[^modelpack][^modctl] | 是（規格定義者） | 否 |
| ORAS | 通用 OCI 客戶端 | Apache-2.0 | 2.5k[^oras] | 是（通用，需自訂型別） | 否 |
| RamaLama | 本機模型執行 | MIT | 3.1k[^ramalama] | 是（`oci://` 容器映像） | 否（預設 Podman） |
| Ollama | 本機模型執行 | MIT | 188k[^ollama] | 是（Registry v2 格式） | 否 |
| LocalAI | 本機模型執行 | MIT | 50.6k[^localai] | 是（`oci://` 拉取） | 否 |
| KServe Modelcar | K8s 服務 | Apache-2.0 | 6.3k[^kserve-oci] | 是（容器映像＋掛載） | 否 |
| Harbor | 登錄庫 | Apache-2.0 | 29.8k[^harbor] | 是（CNAI 模型 UI） | 否 |
| zot | 登錄庫 | Apache-2.0 | 3.1k[^zot] | 是（通用 OCI） | 否 |
| AIKit | 模型建置／部署 | MIT | 544[^aikit] | 是（ModelPack 相容） | 否 |
| KubeAI | K8s 推論 Operator | Apache-2.0 | 1.3k[^kubeai] | 是（OCI 映像掛載） | 否 |
| OMLMD | OCI 模型 SDK | Apache-2.0 | 83[^omlmd] | 是（模型＋中介資料） | 否 |
| Spegel / Nydus | 映像散布加速 | MIT / Apache-2.0 | 3.8k / 2.8k[^spegel][^nydus] | 間接（加速映像） | 否 |

## 建議

- **想取代 Docker Hub `ai` 的「模型庫」角色**：使用 **Harbor**（含 CNAI 模型介面）或 **KitOps + 任意 OCI 登錄庫**，把模型以 OCI Artifact 形式自架存放。
- **想取代 `docker model run` 的執行體驗且完全去 Docker 化**：**LocalAI**（原生 `oci://`）或 **RamaLama**（容器映像式）最接近；若追求普及度與生態，則 **Ollama** 是事實標準，但其內部格式並非標準 OCI 媒體型別。
- **想在 Kubernetes 上以映像存放模型**：**KServe Modelcar** 或 K8s 原生 **OCI Image Volume（KEP-4639）** 是目前唯一的生產級路線。
- **想參與標準制定**：**CNCF ModelPack / Model Spec** 是廠商中立的 OCI 模型標準，值得優先追蹤。

## 限制與批判性反思

- **授權不等於自由**：Docker Model Runner 本身即為 Apache-2.0 開源專案[^dmr-repo]，因此「FOSS 替代」的核心爭點其實是**對 Docker 產品與 Docker Hub 的依賴**，而非原始碼是否開放。本文據此把重點放在「去 Docker 依賴」與「標準化程度」。
- **星數僅為代理指標**：GitHub 星數會隨時間變動，且不同來源（GitHub 頁面 vs. CNCF LFX 儀表板）可能因快照時間不同而落差甚大（例如 KitOps 在 CNCF 頁面顯示的數字遠低於 GitHub）[^kitops-gh][^kitops]，故僅供粗略參考。
- **媒體型別尚未統一**：Docker 用 `vnd.docker.ai.*`，ModelPack 用 `vnd.cncf.model.*`，Ollama 用 `vnd.ollama.image.*`，三者互不相容[^docker-oci-blog][^modelpack][^ollama-layer]。這意味著目前**不存在單一通用的 OCI 模型格式**，跨工具互通需靠轉換。
- **部分事實來自廠商自述**：Docker 的設計理由、Harbor 的 CNAI 功能等來自其官方部落格與文件，可能存在行銷傾向；本文以官方原始碼與規格倉庫（如 Ollama 的 `manifest/*.go`、ModelPack 的 `spec.md`）作為交叉佐證，但未進行獨立實測。

## 參考文獻

[^dh-ai]: Docker. (n.d.). *Docker Hub - ai*. Retrieved 2026-11-27, from https://hub.docker.com/u/ai

[^dmr]: Docker. (n.d.). *Docker Model Runner*. Retrieved 2026-11-27, from https://docs.docker.com/ai/model-runner/

[^docker-oci-blog]: Docker. (2025). *Why Docker chose OCI Artifacts for AI model packaging*. Retrieved 2026-11-27, from https://www.docker.com/blog/oci-artifacts-for-ai-model-packaging/

[^dmr-repo]: Docker. (2025). *model-runner*. GitHub. Retrieved 2026-11-27, from https://github.com/docker/model-runner

[^kitops]: KitOps. (n.d.). *KitOps*. Retrieved 2026-11-27, from https://kitops.org/

[^kitops-gh]: KitOps. (n.d.). *kitops*. GitHub. Retrieved 2026-11-27, from https://github.com/kitops-ml/kitops

[^modelpack]: ModelPack. (n.d.). *Model Spec*. GitHub. Retrieved 2026-11-27, from https://github.com/modelpack/model-spec

[^modctl]: ModelPack. (n.d.). *modctl*. GitHub. Retrieved 2026-11-27, from https://github.com/modelpack/modctl

[^modelpack-impl]: ModelPack. (n.d.). *Implementations*. Retrieved 2026-11-27, from https://modelpack.org/implementations

[^oras]: ORAS Project. (n.d.). *ORAS*. GitHub. Retrieved 2026-11-27, from https://github.com/oras-project/oras

[^ramalama]: RamaLama. (n.d.). *RamaLama*. GitHub. Retrieved 2026-11-27, from https://github.com/containers/ramalama

[^ollama]: Ollama. (n.d.). *Ollama*. GitHub. Retrieved 2026-11-27, from https://github.com/ollama/ollama

[^ollama-manifest]: Ollama. (n.d.). *manifest/manifest.go*. GitHub. Retrieved 2026-11-27, from https://github.com/ollama/ollama/blob/main/manifest/manifest.go

[^ollama-layer]: Ollama. (n.d.). *manifest/layer.go*. GitHub. Retrieved 2026-11-27, from https://github.com/ollama/ollama/blob/main/manifest/layer.go

[^localai]: mudler. (n.d.). *LocalAI*. GitHub. Retrieved 2026-11-27, from https://github.com/mudler/LocalAI

[^kserve-oci]: KServe. (n.d.). *OCI*. Retrieved 2026-11-27, from https://kserve.github.io/website/docs/model-serving/storage/providers/oci

[^kep4639]: Kubernetes. (n.d.). *KEP-4639: OCI Volume Source*. GitHub. Retrieved 2026-11-27, from https://github.com/kubernetes/enhancements/issues/4639

[^k8s-image-volume]: Kubernetes. (2024, August 16). *Kubernetes 1.31: Image Volume Source*. Retrieved 2026-11-27, from https://kubernetes.io/blog/2024/08/16/kubernetes-1-31-image-volume-source/

[^harbor]: Harbor. (n.d.). *Harbor*. GitHub. Retrieved 2026-11-27, from https://github.com/goharbor/harbor

[^zot]: project-zot. (n.d.). *zot*. GitHub. Retrieved 2026-11-27, from https://github.com/project-zot/zot

[^aikit]: kaito-project. (n.d.). *aikit*. GitHub. Retrieved 2026-11-27, from https://github.com/kaito-project/aikit

[^kubeai]: kubeai-project. (n.d.). *kubeai*. GitHub. Retrieved 2026-11-27, from https://github.com/kubeai-project/kubeai

[^omlmd]: containers. (n.d.). *omlmd*. GitHub. Retrieved 2026-11-27, from https://github.com/containers/omlmd

[^spegel]: Spegel. (n.d.). *spegel*. GitHub. Retrieved 2026-11-27, from https://github.com/spegel-org/spegel

[^nydus]: Dragonfly. (n.d.). *nydus*. GitHub. Retrieved 2026-11-27, from https://github.com/dragonflyoss/nydus
