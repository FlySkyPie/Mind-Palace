# 以 OCI 交付 AI 模型的自由開源軟體方案：Hugging Face Hub 的替代路徑

## 摘要

本報告調查「以 OCI (Open Container Initiative) 影像或 OCI Artifact 作為 AI 模型交付格式」的自由開源軟體 (FOSS) 方案，並明確**排除** Docker 陣營專用的媒體類型 `application/vnd.docker.ai.*`。調查結果顯示,目前此領域已有三個相互收斂的層次：**(1) 規範層**（CNCF ModelPack 的 `application/vnd.cncf.model.*`）、**(2) 打包與傳輸層**（KitOps、ORAS、modctl、omlmd、gguf-packer-go）、以及**(3) 登錄檔與執行層**（Harbor、Zot、KServe modelcar、KAITO、RamaLama）。其中 Harbor 搭配 ModelPack 是目前最成熟、可自我託管的 FOSS 替代組合；KitOps (ModelKit) 則是最完整的單一工具鏈[^summary]。

需要特別指出兩件事：**Ollama 雖然常被誤認為 OCI 方案，實際上刻意不相容 OCI Artifact 規範**（缺少 `/v2/` 根端點、`tags/list`、`artifactType`），因此本報告將其列為「對照組」而非推薦方案[^ollama-conformance]；另外，**Hugging Face 自己也在 2025 年推出了 OCI 映像登錄檔（Container Images + `cr.hf.co`）**，但它發布的是通用 OCI 映像，**不含任何模型 artifact 規範**[^hf-images]。此外，OCI 官方 (opencontainers) **並不存在** `model-spec` 專案，中立模型規範只有 ModelPack[^no-oci-model-spec]。

## 問題背景

### Hugging Face Hub 的中心化問題

Hugging Face Hub 是 AI 模型散布的事實標準，但其交付方式本質上是「HTTP 檔案下載 + 專有 API」，而非標準化的內容尋址 (content-addressable) 封裝。這帶來幾個結構性問題：模型與其 metadata（tokenizer 設定、授權條款、量化資訊）彼此分離；缺乏跨registry 的可攜性；版本與摘要 (digest) 驗證依賴單一平台的語意。

### 為何選擇 OCI

OCI 提供了一套既有的抽象：**manifest（清單）+ config（設定）+ layers（層）**，並附帶 digest 內容尋址、多架構索引 (image index)、參照關係 (referrers)、簽章 (Cosign/Sigstore) 與成熟的 registry 生態。若把模型權重、tokenizer 設定、程式碼與文件分別視為 OCI layer，就能直接複用既有 registry、快取、P2P 分發與簽章基礎設施，而不必自建一套模型專用協定[^why-oci]。

```mermaid
flowchart LR
    A["模型作者\n(pack/build)"] --> B["OCI Artifact\nmanifest + config + layers"]
    B --> C["OCI Registry\nHarbor / Zot / GHCR / Quay"]
    C --> D["取用端\nORAS / kit / modctl / K8s OCI volume"]
    D --> E["推論引擎\nvLLM / llama.cpp / KServe"]
```

### 排除範圍

Docker Model Runner 定義了 `application/vnd.docker.ai.*` 系列媒體類型（例：config 為 `application/vnd.docker.ai.model.config.v0.1+json`／`v0.2+json`，layer 為 `application/vnd.docker.ai.gguf.v3`、`application/vnd.docker.ai.safetensors`、`application/vnd.docker.ai.license`、`application/vnd.docker.ai.mmproj`、`application/vnd.docker.ai.chat.template.jinja`、`application/vnd.docker.ai.model.file`、`application/vnd.docker.ai.vllm.config.tar`、`application/vnd.docker.ai.dir.tar`、`application/vnd.docker.ai.dduf` 等），其 layers **不壓縮、每層僅含單一原始檔案**，以便推論引擎直接 memory-map[^docker-mediatypes]。**Docker 格式沒有專屬的 manifest 媒體類型**，而是直接使用 `application/vnd.oci.image.manifest.v1+json`，僅靠 `config.mediaType` 區辨「這是一個模型」[^dmr-types]。由於題目要求排除 `application/vnd.docker.ai.*`，本報告只納入**不相依該系列媒體類型**的方案；`application/vnd.oci.*`、`application/vnd.cncf.model.*`、`application/vnd.kitops.modelkit.*` 等皆在納入範圍。

## 核心 FOSS 方案

### 1. CNCF ModelPack（規範層，最關鍵的「非 Docker」標準）

- **專案**：`modelpack/model-spec`（原 `CloudNativeAI/model-spec`，後改名 ModelPack）
- **授權**：Apache-2.0
- **GitHub**：https://github.com/modelpack/model-spec
- **星數**：約 242（2026-11-27 查核；CNCF 頁面顯示較舊的 145）[^modelpack-stars]
- **CNCF 狀態**：2025-05-13 通過為 Sandbox 專案（TOC gitvote 於 2025-06-05 以 81.82% 通過）
- **定位**：純規範（specification），定義「模型如何成為 OCI Artifact」

其媒體類型定義如下（`artifactType` 與 `config.mediaType` 為識別關鍵）[^modelpack-spec]：

- `artifactType`: `application/vnd.cncf.model.manifest.v1+json`
- `config.mediaType`: `application/vnd.cncf.model.config.v1+json`
- 權重：`application/vnd.cncf.model.weight.v1.{raw,tar,tar+gzip,tar+zstd}`
- 權重附帶設定（tokenizer.json、config.json）：`application/vnd.cncf.model.weight.config.v1.{...}`（部分文獻記為 `weight.code.config`）
- 程式碼：`application/vnd.cncf.model.code.v1.{...}`
- 文件：`application/vnd.cncf.model.doc.v1.{...}`
- 資料集：`application/vnd.cncf.model.dataset.v1.{...}`

在實作細節上，Docker Model Runner 的 `--format cncf` 模式目前**只**輸出三層：權重 (`weight.v1.raw`)、權重附帶設定 (`weight.config.v1.raw`)、文件 (`doc.v1.raw`)，且各層使用 `raw` 而非 tar/gzip/zstd 變體，與規範允許的完整組合不同[^dmr-cncf]。被 Docker 文件命名為 `org.cncf.model.filepath` 的 annotation，恰好與上述 `org.cncf.model.filepath` 同名，顯示兩套規範在「每層單一檔案」的處理上已趨於共用慣例[^dmr-types]。

值得注意的是：**ModelPack 沒有專用授權媒體類型**。授權條款以 SPDX 表示式寫入 config 的 `descriptor.licenses`（例如 `"Apache-2.0"`），`LICENSE` 檔案則放在 `application/vnd.cncf.model.doc.v1.tar` 層內[^modelpack-config]。此外規範建議權重**預設不壓縮**，因為模型權重通常不可壓縮。

自訂 annotation 包括 `org.cncf.model.filepath`、`org.cncf.model.file.metadata+json`、`org.cncf.model.file.mediatype.untested`[^modelpack-annotations]。

**參考實作**：

- **modctl**（https://github.com/modelpack/modctl）：約 85 星、Apache-2.0、Go 撰寫，指令為 `modctl build/push/pull/inspect`，另有 `modctl modelfile generate` 支援 Modelfile DSL
- **model-csi-driver**（https://github.com/modelpack/model-csi-driver）：Kubernetes CSI 驅動（`driver: model.csi.modelpack.org`、`modelRef: registry/model:v1.0`），把 ModelPack artifact 掛載為磁碟區，並運用 K8s 1.31 的 OCI image volume 來源

### 2. KitOps（ModelKit，打包工具鏈最完整者）

- **授權**：Apache-2.0
- **GitHub**：https://github.com/kitops-ml/kitops（官網 https://kitops.org）
- **星數**：約 1.5k[^kitops-stars]
- **CNCF 狀態**：2025-03-04 通過為 Sandbox 專案
- **定位**：CLI + 打包格式（ModelKit，以 Kitfile 描述）

KitOps 以自身的 Kitfile 規格將模型、資料集、程式碼、文件各自打包成 OCI layer[^kitops-spec]：

- `application/vnd.kitops.modelkit.manifest.v1+json`（Artifact manifest 型別）
- `application/vnd.kitops.modelkit.index.v1+json`（多架構索引 image index 型別）
- `application/vnd.kitops.modelkit.config.v1+json`（config，Kitfile metadata）
- layers：`application/vnd.kitops.modelkit.{model,modelpart,dataset,code,docs}.v1.{raw,tar}` 並可加 `+gzip`／`+zstd` 後綴
  - `model` 為模型權重；`modelpart` 為例如 LoRA adapter 等附加模型檔；其餘為資料集、程式碼與文件
- 外層使用標準 `application/vnd.oci.image.manifest.v1+json`；早期版本曾使用 `application/vnd.jozu.model.*` 前綴

CLI 為 `kit`，支援 `pack`、`push`、`pull`、`unpack`、`inspect`，支援**選擇性解開單一 layer**，且可被 Cosign 簽章。自 2025 年起，KitOps 亦可用 `kit pack --use-model-pack` 產生／消費 CNCF ModelPack 格式，自我定位為「CNCF ModelPack 規格的企業級實作」[^kitops-modelpack]。

同組織的 **Jozu Hub** 是商業控制平面（**非開源**），可視為 KitOps 的託管服務版本；`jozu-ai` 組織中僅 `promptkit` 為 Apache-2.0（約 10 星）[^jozu]。

### 3. ORAS（傳輸基底層）

- **授權**：Apache-2.0
- **GitHub**：https://github.com/oras-project/oras（官網 https://oras.land）
- **星數**：約 2.5k[^oras-stars]
- **CNCF 狀態**：2021-07-13 通過為 Sandbox 專案
- **定位**：通用 OCI Artifact 推拉 CLI 與多語言 client library／SDK

ORAS 本身**不定義模型媒體類型**，而是媒介無關 (media-type agnostic)：預設把 `config.mediaType` 設為 `application/vnd.unknown.config.v1+json`，刻意讓 artifact 作者自行定義如 `application/vnd.cncf.model.*` 的型別，並以 `artifactType`／`config.mediaType` 作為權威識別[^oras-artifact]。它是 ModelPack 工具鏈（modctl）、KAITO、Harbor 文件範例的實際傳輸層。

### 4. Harbor（登錄檔層，最成熟的自我託管選項）

- **授權**：Apache-2.0
- **GitHub**：https://github.com/goharbor/harbor
- **星數**：約 29.8k[^harbor-stars]
- **定位**：OCI 原生 registry，自 v2.13 起具備 CNAI/model-spec artifact processor

Harbor 是「FOSS 替代 Hugging Face Hub」在**登錄檔端**最成熟的答案：v2.13+ 提供第一級 (first-class) 的「AI 模型」artifact 檢視，範例 manifest 使用 `artifactType: application/vnd.cncf.model.manifest.v1+json`、config 為 `application/vnd.cncf.model.config.v1+json`、layers 為 `application/vnd.cncf.model.weight.v1.raw` 等，使用者介面會顯示架構、參數量與格式[^harbor-blog]。打包可用 modctl 或 ORAS/KitOps 互通，交付端可結合 **Dragonfly** 做 P2P 預熱，或以 K8s OCI volume（1.31 alpha → 1.33 beta）／model-csi-driver 掛載權重[^harbor-vmware]。

### 5. Zot（登錄檔層，distribution-spec 純度最高）

- **授權**：Apache-2.0
- **GitHub**：https://github.com/project-zot/zot（官網 https://zotregistry.dev）
- **星數**：約 3.09k[^zot-stars]
- **CNCF 狀態**：2022-12-13 通過為 Sandbox 專案

Zot 是純依 OCI Distribution Spec 實作的 registry，支援 referrers 與任意 OCI Artifact，本身不定義模型媒體類型。2026 年 10 月有人提出新增 ModelPack 支援的需求（issue #4548），並以 PR #4549、#4558 加上黑箱往返測試後關閉為已完成[^zot-modelpack]。

### 6. KServe modelcar（服務層，Kubernetes 原生）

- **授權**：Apache-2.0
- **GitHub**：https://github.com/kserve/kserve
- **星數**：約 6.3k[^kserve-stars]
- **CNCF 狀態**：2025-11-11 成為 incubating 專案

modelcar 是 KServe 在 ModelPack 出現**之前**的做法：把模型**直接烤進一般容器映像**的 `/models/` 目錄，服務時以 sidecar 方式起動，透過共享 process namespace 把 `/proc/$$/root/models` 連結進主容器，避免 init container 下載。[^kserve-oci] 使用方式為 `storageUri: oci://user/model:1.0`；較新的 `oci+native://` 模式則改用 K8s image volume（KEP-4639）直接掛載。這是與 ModelPack 重疊但未標準化的路線（`/models` 慣例 vs. `application/vnd.cncf.model.*` 層型別）。

**重要狀態**：KServe 正在遷移中。舊旗標 `enableModelcar` 正被 `enableOciModelSupport` + `ociModelMode`（值為 `modelcar`｜`native`｜`fetch`）取代；其中 `oci+fetch://` 已改用 **oras-py** init container，而非模型規範的 artifact 型別，且 issue #4083 的「支援任意 OCI artifact／ModelPack」步驟 4 仍**未完成**。因此嚴格說，**今日 KServe 是「模型放在普通映像裡」，而不是「模型作為 artifact」**[^kserve-issue]。

### 7. Ollama（對照組：**非** OCI Artifact 相容）

- **授權**：MIT
- **GitHub**：https://github.com/ollama/ollama
- **星數**：約 188.3k[^ollama-stars]

Ollama 的登錄檔確實存在，但**刻意不相容** OCI Artifact 規範。以 `llama3` 為例，其 manifest 為 `application/vnd.docker.distribution.manifest.v2+json`，config 為 `application/vnd.docker.container.image.v1+json`，layers 型別為自有命名空間[^ollama-storage]：

- `application/vnd.ollama.image.model`（GGUF 權重）
- `application/vnd.ollama.image.projector`（視覺投影器，多模態用）
- `application/vnd.ollama.image.adapter`（LoRA adapter）
- `application/vnd.ollama.image.template`（對話模板）
- `application/vnd.ollama.image.params`（預設參數）
- `application/vnd.ollama.image.system`（系統提示）
- `application/vnd.ollama.image.license`（授權文字）

由於沒有 `artifactType`、也沒有 `/v2/` 根端點與 `tags/list`，`crane manifest ollama.com/library/llama3.1:8b` 會回 404，標準 OCI 工具無法拉取[^ollama-conformance]。因此 Ollama 是「貌似 OCI」而非「符合 OCI」。

### 8. KAITO 與 AIKit（打包＋服務，走 ORAS）

- **KAITO**：Apache-2.0，https://github.com/kaito-project/kaito，約 1.0k 星[^kaito-stars]
- **AIKit**：MIT，https://github.com/kaito-project/aikit，約 544 星[^aikit-stars]

KAITO 把「執行時基底映像」與「模型權重」拆開，權重以 **ORAS 推送為 OCI Artifact**（使用 zstd 壓縮層），由 initContainer 拉取並快取到本機 NVMe[^kaito-oci]。AIKit 則提供宣告式的 OCI 打包流程，可打包 GGUF／ModelPack 模型（發佈於 `ghcr.io/kaito-project/aikit/...`），支援 CUDA 與實驗性 ROCm。KAITO 亦有 `packager/modelpack` 目標[^modelpack-implementations]。

### 9. 其他值得注意的 FOSS 工具

- **omlmd**（https://github.com/containers/omlmd）：Apache-2.0，約 83 星。自稱刻意極簡且**實驗性**的 Python SDK/CLI：config 與 metadata 層使用 `application/x-config`，模型層使用 `application/x-mlmodel`，並把 metadata 同時以 JSON/YAML 重複儲存並投影到 manifest annotations；提供 `oci-artifact://` 與 KServe 自訂 initializer 的示範[^omlmd][^omlmd-overview]。
- **gguf-packer-go**（https://github.com/gpustack/gguf-packer-go）：MIT，約 16 星。BuildKit frontend，可用 `docker build` 把 GGUF 模型打成 OCI Artifact，其文件並明確批評 Ollama 的不相容性[^ggufpacker]。
- **RamaLama**（https://github.com/containers/ramalama）：MIT。容器優先的本機 LLM 執行器，先從 `quay.io/ramalama` 拉執行時映像，再從 HF／ModelScope／Ollama／**OCI registry** 取得模型，把模型「當容器映像對待」[^ramalama]。
- **BentoML**（https://github.com/bentoml/BentoML）：Apache-2.0，約 8.9k 星。需澄清常見誤解：**一個 Bento 是 `.bento` tar 壓縮檔，本身不是 OCI Artifact**；`bentoml containerize` 只是外部呼叫 docker/buildah/podman/buildx/nerdctl 產生普通 OCI 映像，而 `bentoml push` 是把 `.bento` 上傳到 BentoCloud／Yatai 而非 registry。常見的 `application/vnd.bentoml+pickle` 等字串其實是 **HTTP content type**，不是 artifact 媒體類型。配套的 `yatai-image-builder`（Apache-2.0，約 17 星）以 `BentoRequest` CRD 在 K8s 中建置映像，輸出仍是標準 OCI 映像[^bentoml][^yatai]。

### 10. Hugging Face Container Images（HF 自身的 OCI 嘗試）

值得單獨記錄，因為它正是「HF Hub 自己拿 OCI 做什麼」的答案：

- **授權**：`hf-image` CLI 為 Apache-2.0（https://github.com/huggingface/hf-image，約 6 星）
- **Hub repo 型別**：Container Images，registry 端點為 `cr.hf.co`，底層由 Xet 支援
- **格式**：標準 OCI manifest（`application/vnd.oci.image.*`），layers 以**未壓縮 tar** 儲存（`digest == diff_id`），單層上限 100 GB、manifest 上限 4 MiB，`--preserve-digests` 可保留 `docker push` 的 digest
- **關鍵限制**：這是**通用 OCI 映像登錄檔**，HF **未發布任何模型 artifact 規範**；模型本身仍以 Hub/git+Xet 格式存放[^hf-images]

換言之，HF 的 OCI 支援是「拿 OCI 存一般映像」，而不是「把模型變成 OCI Artifact」——後者仍由 ModelPack 定義。

### 明確排除／非開源的對照項

- **NVIDIA NGC／NIM**：**部分開源、但沒有 OCI 模型媒體類型**。`nim-deploy`（Apache-2.0，約 243 星）與 `k8s-nim-operator`（Apache-2.0，約 165 星）為 FOSS，但其 `NIMCache` CRD 是從 NGC **下載**模型到 PVC，不是 OCI pull；NIM 微服務是 `nvcr.io` 上的普通 OCI 映像、權重按 profile 烤入映像內，也無 `application/vnd.nvidia.*.model*` 媒體類型。此即 Harbor/KitOps 陣營批評的「映像＋物件儲存」反模式[^nvidia][^nim-deploy]。
- **AMD／ROCm**：無 OCI 模型散布方案。`rocm/*` 為執行時容器，GAIA（https://github.com/amd/gaia，約 1.6k 星）是 agent 框架；加速器廠商角度只能透過 AIKit 間接支援 ROCm[^amd]。
- **Intel OVMS**：Apache-2.0，https://github.com/openvinotoolkit/model_server，約 969 星。`--pull` 從 HF Hub／GGUF 下載，不支援 OCI artifact[^ovms]。
- **llm-d**：Apache-2.0，https://github.com/llm-d/llm-d，約 5.4k 星。CNCF Sandbox 的**服務**堆疊（前置路由、KV 卸載、P/D 分離），**不負責模型交付**，模型來自 HF 或 PVC；所謂「vLLM OCI」實際是 KServe modelcar 或 KAITO[^llmd]。
- **KServe kernelcache / MCV（Model & kernel Cache Vault）**：Apache-2.0，位於 `kserve/kserve` 的 `kernelcache/mcv`。把 Triton／vLLM／GPU kernel 快取包成**單一 squash 層**的 OCI 映像（Docker schema2 或 `application/vnd.oci.image.layer.v1.tar+gzip`），以 `cache.triton.image/*`、`cache.vllm.image/*` 標籤標註並支援 Cosign 簽章。這是**快取**而非模型散布[^mcv]。
- **codanael/oci-modelcar**（https://github.com/codanael/oci-modelcar）：MIT，0 星。把 HF repo 串流進 registry，**每個檔案一個未壓縮 tar 層**（`digest == diff_id`、每個 blob 單一 PATCH），相容 OCI Distribution v1.1／Image Spec v1.1 與 cosign。**星數極低（0），列此僅為完整性，實務上不建議依賴**[^codanael]。
- **lampajr/oci-storage-initializer**（https://github.com/lampajr/oci-storage-initializer）：Apache-2.0，1 星。已封存 (archived) 的示範，提供 `oci-artifact://` scheme，以 ORAS 拉取 artifact 後複製到 `/mnt/models`，使用 omlmd 的媒體類型。**同屬低星、已封存，僅供歷史參考**[^lampajr]。
- **Hippius Hub**：client 為 Apache-2.0／MIT（https://github.com/thenervelab/hippius-hub），但伺服端閉源，可視為 ModelPack 託管服務[^hippius]。

## 方案選擇建議

```mermaid
flowchart TD
    Q1{"你需要的是什麼?"} --> A["自我託管登錄檔\n取代 HF Hub"]
    Q1 --> B["打包/推送工具\n(CLI)"]
    Q1 --> C["K8s 服務時的模型交付"]
    Q1 --> D["本機執行 LLM"]
    A --> A1["Harbor + ModelPack\n(最成熟)"]
    A --> A2["Zot\n(distribution-spec 最純)"]
    A --> A3["GHCR / Quay\n(免維運)"]
    B --> B1["KitOps (kit)\nModelKit + ModelPack"]
    B --> B2["modctl\nModelPack 參考實作"]
    B --> B3["ORAS\n媒介無關基底"]
    C --> C1["KServe modelcar\noci:// 或 oci+native://"]
    C --> C2["KAITO\nORAS + NVMe 快取"]
    C --> C3["model-csi-driver\nCSI 掛載"]
    D --> D1["RamaLama\n(拉 OCI registry)"]
    D --> D2["Ollama\n(注意:非 OCI 相容)"]
```

依使用情境：

- **要一個完整的自架 Hub 替代品**：Harbor (Apache-2.0) + CNCF ModelPack (`application/vnd.cncf.model.*`)，打包端用 modctl 或 KitOps。這是目前唯一在登錄檔 UI、規範、CLI 三端都有開源實作的組合。
- **要最小依賴、單一 CLI**：KitOps（`kit pack/push/pull`），可簽章、可選擇性解層，且能輸出 ModelPack 格式以免被單一供應商綁定。
- **只想要一個傳輸層、自己定義格式**：ORAS。
- **Kubernetes 服務場景**：KServe modelcar（映像烤模型）或 KAITO（artifact + 本機快取），後者對大型權重更有效率。
- **避免**：把 Ollama 當成 OCI 方案（不相容），以及把 BentoML／NIM 當成模型散布方案（它們是服務映像）。

## 批判性反思

1. **規範成熟度**：ModelPack 仍為 pre-1.0（最新標籤 v0.0.7），且 CNCF 僅在 Sandbox 階段，尚無 Graduated 專案。這意味著媒體類型可能變動，長期保存應同時保留原始權重檔案[^modelpack-stars][^modelpack-spec]。
2. **來源偏誤**：本領域資訊大量來自 CNCF 與 Docker 的官方部落格，這些來源對自家方案（ModelPack、Docker Model Runner）有推廣動機。KitOps 由 Jozu 主導、ModelPack 由 Jozu 技術長起草，兩者關係密切，閱讀時應注意其「企業級實作」的商業定位。
3. **星數與成熟度不等價**：Ollama 約 188.3k 星卻不相容 OCI，而最符合規範的 ModelPack 僅約 242 星。若以「符合標準」為目標，不應以星數作為唯一判準，須以規範相容性測試（例如以 `crane`、`oras` 實際往返）驗證[^ollama-conformance]。
4. **數字的時效性**：本報告所有星數為 2026-11-27 於 GitHub API 查核之快照，會隨時間變動；CNCF 專案頁面數字可能落後於 GitHub 實際值（例如 ModelPack 顯示 145 vs. 實際 242）。
5. **未收錄項目之說明**：曾搜尋但**未找到可信開源實體**者包括 Istari（`istari-ai` 組織無公開 repo，`Istari-digital` 僅有 Helm charts）與 Foxlight（Apache-2.0 的 `foxlight-model-preservation` 為簽章模型**保存**專案，以 HTTPS/IPFS/BitTorrent 鏡像散布，並非 OCI 登錄檔）。搜尋 `sindri` 找到的 `frantjc/sindri`（MIT，1 星）是以 Dagger 隨需建置映像的 registry，與 Ollama 無關，亦非模型方案。此處誠實標示「未找到」，而非臆測填補[^notfound]。

## 結論

在被排除 `application/vnd.docker.ai.*` 的前提下，以 OCI 交付 AI 模型的 FOSS 生態由 **CNCF ModelPack (`application/vnd.cncf.model.*`)** 這條線主導。最務實的自架替代方案是 **Harbor（登錄檔）+ KitOps 或 modctl（打包）+ ORAS（傳輸）**，並在 Kubernetes 端以 KServe modelcar 或 KAITO 交付；Ollama 與 BentoML 則應視為相鄰但不同層次的工具，不可混為一談。最後須重申一項容易忽略的事實：**Hugging Face 自身也已提供 OCI 映像登錄檔 (`cr.hf.co`)，但那是通用映像而非模型 artifact 規範**；因此「用 OCI 取代 HF Hub」的關鍵不在於有沒有 OCI 登錄檔，而在於是否採用一套可攜的模型 artifact 規範（目前即 ModelPack）。

## 參考文獻

[^summary]: CNCF. (2026, August 12). Advancing AI model interoperability with Docker and ModelPack. Retrieved 2026-11-27, from https://www.cncf.io/blog/2026/08/12/advancing-ai-model-interoperability-with-docker-and-modelpack/

[^why-oci]: Docker. (n.d.). OCI artifacts for AI model packaging. Retrieved 2026-11-27, from https://www.docker.com/blog/oci-artifacts-for-ai-model-packaging/

[^modelpack-stars]: GitHub. (n.d.). modelpack/model-spec. Retrieved 2026-11-27, from https://api.github.com/repos/modelpack/model-spec

[^modelpack-spec]: ModelPack. (n.d.). Model Format Specification. Retrieved 2026-11-27, from https://github.com/modelpack/model-spec/blob/main/docs/spec.md

[^modelpack-config]: ModelPack. (n.d.). Configuration. Retrieved 2026-11-27, from https://raw.githubusercontent.com/modelpack/model-spec/main/docs/config.md

[^modelpack-annotations]: ModelPack. (n.d.). Annotations. Retrieved 2026-11-27, from https://raw.githubusercontent.com/modelpack/model-spec/main/docs/annotations.md

[^modelpack-implementations]: ModelPack. (n.d.). Implementations. Retrieved 2026-11-27, from https://modelpack.org/implementations

[^kitops-stars]: GitHub. (n.d.). kitops-ml/kitops. Retrieved 2026-11-27, from https://api.github.com/repos/kitops-ml/kitops

[^kitops-spec]: KitOps. (n.d.). ModelKit specification. Retrieved 2026-11-27, from https://kitops.org/docs/modelkit/spec/

[^kitops-modelpack]: CNCF. (n.d.). KitOps project page. Retrieved 2026-11-27, from https://www.cncf.io/projects/kitops/

[^jozu]: Jozu. (n.d.). Jozu Hub overview. Retrieved 2026-11-27, from https://jozu.com/docs/hub-user/getting-started/hub-overview.html

[^oras-stars]: GitHub. (n.d.). oras-project/oras. Retrieved 2026-11-27, from https://api.github.com/repos/oras-project/oras

[^oras-artifact]: ORAS. (n.d.). Artifact concepts. Retrieved 2026-11-27, from https://oras.land/docs/concepts/artifact/

[^harbor-stars]: GitHub. (n.d.). goharbor/harbor. Retrieved 2026-11-27, from https://github.com/goharbor/harbor

[^harbor-blog]: Harbor. (n.d.). Cloud native AI model management. Retrieved 2026-11-27, from https://goharbor.io/blog/cloud-native-ai-model-management/

[^harbor-vmware]: VMware. (2026, March 3). Using Harbor as an AI model registry. Retrieved 2026-11-27, from https://blogs.vmware.com/cloud-foundation/2026/03/03/using-harbor-as-an-ai-model-registry/

[^zot-stars]: GitHub. (n.d.). project-zot/zot. Retrieved 2026-11-27, from https://api.github.com/repos/project-zot/zot

[^zot-modelpack]: Zot. (2026). Add support for CNCF ModelPack artifacts (Issue #4548). Retrieved 2026-11-27, from https://github.com/project-zot/zot/issues/4548

[^kserve-stars]: GitHub. (n.d.). kserve/kserve. Retrieved 2026-11-27, from https://github.com/kserve/kserve

[^kserve-oci]: KServe. (n.d.). OCI storage provider. Retrieved 2026-11-27, from https://kserve.github.io/website/docs/model-serving/storage/providers/oci

[^ollama-stars]: GitHub. (n.d.). ollama/ollama. Retrieved 2026-11-27, from https://github.com/ollama/ollama

[^ollama-storage]: af-wiki. (n.d.). Ollama storage format. Retrieved 2026-11-27, from https://github.com/rvs/af-wiki/blob/main/ollama-storage-format.md

[^ollama-conformance]: gpustack. (n.d.). gguf-packer-go. Retrieved 2026-11-27, from https://github.com/gpustack/gguf-packer-go

[^kaito-stars]: GitHub. (n.d.). kaito-project/kaito. Retrieved 2026-11-27, from https://github.com/kaito-project/kaito

[^kaito-oci]: KAITO. (n.d.). Model as OCI artifacts. Retrieved 2026-11-27, from https://kaito-project.github.io/kaito/docs/model-as-oci-artifacts/

[^aikit-stars]: GitHub. (n.d.). kaito-project/aikit. Retrieved 2026-11-27, from https://github.com/kaito-project/aikit

[^omlmd]: GitHub. (n.d.). containers/omlmd. Retrieved 2026-11-27, from https://github.com/containers/omlmd

[^ggufpacker]: GitHub. (n.d.). gpustack/gguf-packer-go. Retrieved 2026-11-27, from https://github.com/gpustack/gguf-packer-go

[^ramalama]: RamaLama. (n.d.). Documentation. Retrieved 2026-11-27, from https://ramalama.ai/docs/

[^bentoml]: BentoML. (n.d.). Create deployments. Retrieved 2026-11-27, from https://docs.bentoml.com/en/latest/scale-with-bentocloud/deployment/create-deployments.html

[^nvidia]: NVIDIA. (n.d.). NIM model download. Retrieved 2026-11-27, from https://docs.nvidia.com/nim/large-language-models/latest/deployment/model-download.html

[^amd]: GitHub. (n.d.). amd/gaia. Retrieved 2026-11-27, from https://github.com/amd/gaia

[^ovms]: OpenVINO. (n.d.). Model server pull documentation. Retrieved 2026-11-27, from https://docs.openvino.ai/2025/model-server/ovms_docs_pull.html

[^llmd]: GitHub. (n.d.). llm-d/llm-d. Retrieved 2026-11-27, from https://github.com/llm-d/llm-d

[^hippius]: GitHub. (n.d.). thenervelab/hippius-hub. Retrieved 2026-11-27, from https://github.com/thenervelab/hippius-hub

[^notfound]: GitHub. (n.d.). istari-ai repositories. Retrieved 2026-11-27, from https://github.com/orgs/istari-ai/repositories

[^hf-images]: Hugging Face. (n.d.). Container images. Retrieved 2026-11-27, from https://huggingface.co/docs/hub/container-images

[^no-oci-model-spec]: Open Container Initiative. (n.d.). Open Container Initiative repositories. Retrieved 2026-11-27, from https://github.com/opencontainers

[^omlmd-overview]: omlmd. (n.d.). Overview. Retrieved 2026-11-27, from https://containers.github.io/omlmd/overview/

[^yatai]: BentoML. (n.d.). yatai-image-builder. Retrieved 2026-11-27, from https://github.com/bentoml/yatai-image-builder

[^nim-deploy]: NVIDIA. (n.d.). nim-deploy. Retrieved 2026-11-27, from https://github.com/NVIDIA/nim-deploy

[^mcv]: KServe. (n.d.). Model & kernel Cache Vault (MCV). Retrieved 2026-11-27, from https://github.com/kserve/kserve/tree/master/kernelcache/mcv

[^kserve-issue]: KServe. (n.d.). Support arbitrary OCI artifacts (Issue #4083). Retrieved 2026-11-27, from https://github.com/kserve/kserve/issues/4083

[^codanael]: GitHub. (n.d.). codanael/oci-modelcar. Retrieved 2026-11-27, from https://github.com/codanael/oci-modelcar

[^lampajr]: GitHub. (n.d.). lampajr/oci-storage-initializer. Retrieved 2026-11-27, from https://github.com/lampajr/oci-storage-initializer

[^dmr-types]: Docker. (n.d.). Model types. Retrieved 2026-11-27, from https://github.com/docker/model-runner/blob/main/pkg/distribution/MODEL_TYPES.md

[^dmr-cncf]: Docker. (n.d.). docker model package reference. Retrieved 2026-11-27, from https://docs.docker.com/reference/cli/docker/model/package/
