# 將 PDM 專案打包為 Docker 映像的最佳實務

> 研究日期：2026-12-25  
> 主題：PDM（Python Dependency Manager）專案之 Docker 映像打包策略  
> 語言：繁體中文（zh_TW）

## 摘要

PDM 官方文件推薦以**多階段建置（multi-stage build）**打包 Docker 映像：在建置階段使用一般 Python 映像安裝 PDM，執行 `pdm install --check --prod --no-editable`，再將產生的 `.venv` 複製到精簡的執行階段映像[^pdm-docker]。此做法可把 PDM 與建置工具留在 builder stage，最終映像只包含 Python 執行環境與已安裝的套件。

關鍵建議如下：

- **首選 `pdm install --check --prod --no-editable`**，而不是預設採用 `pdm export` 產生 `requirements.txt` 後交給 `pip install`；官方維護者指出 `pdm export` 的結果會隨目前 Python 版本與環境標記（markers）變動，無法產生可跨 Python 版本通用的靜態需求清單[^pdm-discussion-2389]。
- **一定要使用 `--no-editable`**：可編輯安裝（editable install）是以符號連結指向原始碼，將 `.venv` 複製到另一個 stage 後會失效；`--no-editable` 會把套件與專案以一般模式安裝進 `.venv`[^pdm-deps]。
- **用 `--check` 確認鎖檔狀態**：若 `pdm.lock` 與 `pyproject.toml` 不一致或缺少鎖檔，建置應直接失敗；官方文件建議在需要強制檢查時使用 `pdm install --check`，而不是只依賴 `--frozen-lockfile`[^pdm-cli]。
- **利用 Docker 層快取**：先複製 `pyproject.toml`、`pdm.lock` 等相依性中繼資料，再複製原始碼；必要時使用 BuildKit cache mount 快取 PDM 快取目錄（`PDM_CACHE_DIR`）[^pdm-docker][^pdm-ci]。
- **執行階段強化**：使用 `python:3.x-slim` 類型的精簡映像、以非 root 使用者執行、加入 `HEALTHCHECK`，並用 `.dockerignore` 排除本地 `.venv`、`.git`、快取與開發檔案[^pdm-docker][^uv-docker][^bluebook-docker]。
- **不建議使用舊的官方 PDM 映像**：Docker Hub 上的 `frostming/pdm` 已標示不再維護，官方建議改用一般 Python 映像並自行加入 PDM 安裝步驟[^dockerhub-pdm]。PDM 專案倉庫本身也沒有隨附 Dockerfile[^pdm-repo]。

截至 2026-12-25，PDM 的 GitHub 倉庫約有 8.7k stars，最新版本為 v2.30.0（發布於 2026-12-22）[^pdm-repo][^pdm-releases]。

## 背景與現況

PDM 是以 `pyproject.toml` 與 `pdm.lock` 管理專案相依性的 Python 套件管理工具。其官方文件針對容器化提供了一個完整的多階段 Dockerfile 範例，並說明如何在 CI 中快取 PDM 的下載快取[^pdm-docker][^pdm-ci]。PDM 的官方文件並未提供「PDM 專用基礎映像」；相反地，社群討論中維護者的建議是採用一般 Python 映像，並在建置階段安裝 PDM[^pdm-discussion-957]。

專案倉庫與生態系的現況如下：

- **GitHub 倉庫**：`pdm-project/pdm` 約 8.7k stars；最新 release 為 v2.30.0（2026-12-22）[^pdm-repo][^pdm-releases]。
- **倉庫內沒有 Dockerfile**：PDM 專案本身不隨附容器映像的 Dockerfile；容器化方式以官方文件中的多階段範例為準[^pdm-repo][^pdm-docker]。
- **舊 Docker 映像已棄用**：`frostming/pdm` 映像已標示不再維護，並建議使用者改用一般 Python 映像[^dockerhub-pdm]。
- **第三方外掛**：`pdm-dockerize` 是第三方 PDM 外掛，可協助產生 Docker 映像相關檔案與入口腳本；它並非 PDM 核心專案的一部分，採用前應評估其維護狀態[^pdm-dockerize]。

## 官方建議的多階段 Dockerfile

PDM 官方文件提供的基本範例如下[^pdm-docker]：

```dockerfile
ARG PYTHON_BASE=3.10-slim
# build stage
FROM python:$PYTHON_BASE AS builder

# install PDM
RUN pip install -U pdm
# disable update check
ENV PDM_CHECK_UPDATE=false
# copy files
COPY pyproject.toml pdm.lock README.md /project/
COPY src/ /project/src

# install dependencies and project into .venv
WORKDIR /project
RUN pdm install --check --prod --no-editable

# run stage
FROM python:$PYTHON_BASE

# retrieve packages from build stage
COPY --from=builder /project/.venv/ /project/.venv
ENV PATH="/project/.venv/bin:$PATH"
# set command/entrypoint, adapt to fit your needs
COPY src /project/src
CMD ["python", "src/__main__.py"]
```

這個範例的重點可拆解如下：

1. **固定 Python 基底**：透過 `ARG PYTHON_BASE` 讓 builder 與 runtime 使用相同 Python 版本與映像基底，避免跨階段複製 `.venv` 時出現 ABI 或標準函式庫不相容[^pdm-docker]。
2. **在建置階段安裝 PDM**：PDM 只需存在於 builder stage；最終映像不需要 PDM 本體[^pdm-docker]。
3. **先複製建置所需檔案**：`pyproject.toml`、`pdm.lock`、`README.md` 與 `src/` 都需要在 `pdm install` 前存在。若專案的 build backend 或 `pyproject.toml` 還引用其他檔案（例如 `LICENSE`、版本檔、套件資料），也必須在安裝前複製進 builder[^pdm-docker]。
4. **安裝正式依賴且不可編輯**：`--prod` 排除開發相依群組；`--no-editable` 確保專案與套件以非可編輯模式安裝；`--check` 確認鎖檔與專案設定一致[^pdm-cli][^pdm-deps]。
5. **只把 `.venv` 帶到 runtime**：執行階段複製 builder 的 `.venv`，並將 `.venv/bin` 加入 `PATH`[^pdm-docker]。
6. **依實際入口點調整 CMD**：官方範例直接執行 `src/__main__.py`，因此 runtime 也複製了 `src/`；若專案在 `.venv/bin` 產生 console script，通常可直接執行該 script，而不必另外複製原始碼（需依專案實際情況確認）。

## 關鍵設計決策

### 1. 使用 `pdm install` 還是 `pdm export` 加 `pip install`

**建議首選：多階段建置內執行 `pdm install --check --prod --no-editable`。**

理由如下：

- `pdm install` 會依目前專案的 Python 版本、環境與鎖檔安裝正確的套件組合；官方文件推薦的容器化範例即採用此方式[^pdm-docker]。
- `pdm export` 會把鎖檔匯出成 `requirements.txt` 或 `pylock.toml`；其中 `requirements.txt` 的內容會依執行匯出時的 Python 版本與環境標記而不同。PDM 維護者在討論中指出，`pdm export` 無法把所有 markers 合併成一份可跨 Python 版本使用的靜態 `requirements.txt`[^pdm-discussion-2389]。
- 若要在建置時檢查鎖檔是否過期，`pdm install --check` 會直接失敗，比只使用 `--frozen-lockfile` 更符合 CI／映像建置的需求[^pdm-cli]。

若團隊基於特殊理由仍想採用 `pdm export` + `pip install`，可考慮以下形式：

```dockerfile
RUN pdm export --prod --without-hashes -o requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
```

但這種做法會失去 `pdm install` 對目前 Python 環境與 markers 的直接處理，且可能無法建造跨 Python 版本通用的靜態需求檔[^pdm-discussion-2389]。此外，較新版本的 PDM 支援匯出 PEP 751 的 `pylock.toml` 格式（`pdm export -f pylock -o pylock.toml`），適合需要跨工具交換鎖定資訊的情境，但並不是 Docker 打包的必要步驟[^pdm-cli]。

### 2. Docker 層快取與 PDM 快取

**層快取的基本原則**：把不常變動的中繼資料與相依性安裝步驟放在前面，把原始碼複製放在後面。如此一來，只有當 `pyproject.toml`、`pdm.lock` 或建置設定變更時，才會重新執行相依性安裝層；單純修改程式碼不會使相依性層失效[^uv-docker]。

PDM 官方文件中的 CI 快取建議使用 `PDM_CACHE_DIR` 指定快取目錄，並設定 `PDM_CHECK_UPDATE=false` 以避免更新檢查[^pdm-ci]。在 Dockerfile 中可搭配 BuildKit cache mount：

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.12-slim AS builder
ENV PDM_CHECK_UPDATE=false
WORKDIR /project

COPY pyproject.toml pdm.lock README.md ./
COPY src ./src

RUN --mount=type=cache,target=/root/.cache/pdm \
    pdm install --check --prod --no-editable
```

注意事項：

- PDM 並不會在底層呼叫 `pip`，因此快取 `pip` 的快取目錄對 `pdm install` 沒有加速效果；應快取 PDM 自己的快取目錄（可透過 `pdm config cache_dir` 查詢）[^pdm-ci]。
- 若使用非 root 使用者執行建置步驟，BuildKit cache mount 需配合適當的 `uid`／`gid` 設定，避免權限不足[^uv-docker]。
- 若想更進一步隔離「相依性安裝」與「專案本身安裝」的快取層，可先只複製中繼資料，並使用 `--no-self` 安裝依賴；等原始碼複製完成後，再執行安裝專案本體的步驟。`--no-self` 是 PDM 官方支援的選項，用於不安裝根專案本身[^pdm-deps]。

進階快取模式示意：

```dockerfile
# 先安裝第三方相依性，不急著安裝專案本身
COPY pyproject.toml pdm.lock README.md ./
RUN --mount=type=cache,target=/root/.cache/pdm \
    pdm install --check --prod --no-editable --no-self

# 再複製原始碼並安裝專案本身
COPY src ./src
RUN --mount=type=cache,target=/root/.cache/pdm \
    pdm install --check --prod --no-editable
```

### 3. 虛擬環境位置與可編輯安裝

- 官方 Dockerfile 使用專案目錄下的 `.venv`，並把 `/project/.venv` 複製到 runtime[^pdm-docker]。在 Dockerfile 中可明確設定 `ENV PDM_VENV_IN_PROJECT=1`，確保虛擬環境建立在專案目錄內，避免受基礎映像或環境設定影響[^pdm-config]。
- **不可省略 `--no-editable`**。可編輯安裝會在 `.venv` 中建立指向專案原始碼的參照；若把 `.venv` 複製到另一個 stage，這些參照可能失效或指向不存在的路徑。`--no-editable` 會以一般安裝方式把套件複製進 `.venv`，適合唯讀、可移植的容器映像[^pdm-deps]。
- 若專案本身不需要被安裝，只想安裝依賴，可使用 `--no-self`；但若最終映像要執行專案套件或 console script，通常仍應讓專案以 `--no-editable` 安裝進 `.venv`[^pdm-deps]。

### 4. 執行階段映像強化

以下是 PDM 官方範例以外的常見強化方向，重點在縮小攻擊面與提升可運維性：

- **使用精簡基底映像**：官方範例採用 `python:3.10-slim`[^pdm-docker]。一般而言，`-slim` 是相容性與映像大小之間的折衷；若專案含 C 擴充套件，採用 Alpine（musl libc）可能遇到相容性問題，應先驗證[^uv-docker]。
- **使用非 root 使用者**：在 runtime stage 建立專用使用者，並以 `USER` 切換；若應用需要寫入目錄，僅授予必要權限[^bluebook-docker]。
- **加入 `HEALTHCHECK`**：若應用提供 HTTP 端點，可在映像中加入健康檢查指令；若應用不是服務，則可省略或改用適合的程序檢查方式[^bluebook-docker]。
- **設定 `.dockerignore`**：務必排除 `.venv/`、`__pycache__/`、`.git/`、`.pytest_cache/`、開發用快取與本機環境檔，避免宿主機的虛擬環境或敏感檔案進入 build context[^uv-docker]。

### 5. 其他選項與第三方工具

- **`pdm-dockerize`**：第三方外掛，可產生 Docker 相關的入口腳本與檔案，並支援 BuildKit 快取掛載；採用前應確認其版本維護狀態與是否符合團隊需求[^pdm-dockerize][^uv-docker]。
- **舊官方映像**：`frostming/pdm` 已不再維護，不建議作為新專案的基礎[^dockerhub-pdm]。
- **`cookiecutter-pdm` 的 Docker 選項**：提供 PDM 專案範本的 Docker 產生功能，可作為範例參考，但仍應依實際專案調整[^cookiecutter]。

## 常見陷阱

- **忘記 `--no-editable`**：`.venv` 內可能留下指向原始碼的參照，複製到 runtime 後無法正常匯入專案套件[^pdm-deps]。
- **沒有使用 `--check`**：映像可能使用過期或與 `pyproject.toml` 不一致的鎖檔內容；官方建議在需要失敗時使用 `--check`[^pdm-cli]。
- **在 `pdm install` 之後才複製建置所需檔案**：若 build backend 需要 `README.md`、`LICENSE`、原始碼或版本檔，安裝會失敗；官方範例在安裝前就先複製 `pyproject.toml`、`pdm.lock`、`README.md` 與 `src/`[^pdm-docker]。
- **`.dockerignore` 未排除 `.venv/`**：宿主機的虛擬環境可能被送進 build context，造成映像膨脹或平台不相容[^uv-docker]。
- **快取錯目錄**：快取 `pip` 快取目錄對 PDM 沒有幫助；應快取 PDM 快取目錄[^pdm-ci]。
- **builder 與 runtime 的 Python 版本不一致**：跨階段複製 `.venv` 時可能出現二進位或路徑不相容；應使用同一個 `PYTHON_BASE` 參數[^pdm-docker]。
- **在最終映像保留 PDM 與編譯工具**：多階段建置的目的之一就是只保留執行所需檔案；應僅複製 `.venv` 與必要的應用程式檔案[^pdm-docker]。

## 強化版 Dockerfile 範例

以下範例整合官方建議與常見強化做法，實際使用時請替換專案名稱、Python 版本、PDM 版本與啟動命令：

```dockerfile
# syntax=docker/dockerfile:1

ARG PYTHON_BASE=3.12-slim

FROM python:${PYTHON_BASE} AS builder

ENV PDM_CHECK_UPDATE=false \
    PDM_VENV_IN_PROJECT=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN pip install --no-cache-dir pdm==2.30.0

WORKDIR /project

# 先複製建置與相依性解析所需檔案
COPY pyproject.toml pdm.lock README.md ./
COPY src ./src

RUN --mount=type=cache,target=/root/.cache/pdm \
    pdm install --check --prod --no-editable

FROM python:${PYTHON_BASE} AS runtime

RUN groupadd --system app \
    && useradd --system --gid app --home-dir /project --shell /usr/sbin/nologin app

WORKDIR /project

COPY --from=builder --chown=app:app /project/.venv /project/.venv
COPY --from=builder --chown=app:app /project/src /project/src

ENV PATH="/project/.venv/bin:$PATH"

USER app

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request, sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3).status == 200 else 1)"

CMD ["python", "src/__main__.py"]
```

對應的 `.dockerignore` 範例：

```text
.venv/
__pycache__/
*.py[cod]
.git/
.gitignore
.pytest_cache/
.mypy_cache/
.ruff_cache/
dist/
build/
*.egg-info/
.env
```

## 流程示意

```mermaid
flowchart LR
    A[Build context] --> B[Builder stage<br/>python:X-slim + PDM]
    B --> C[Copy pyproject.toml<br/>pdm.lock README.md src/]
    C --> D[pdm install --check<br/>--prod --no-editable]
    D --> E[.venv]
    E --> F[Runtime stage<br/>python:X-slim]
    F --> G[Copy .venv only]
    G --> H[Non-root USER<br/>HEALTHCHECK<br/>CMD]
```

## 來源評析

- **官方 PDM 文件**是最直接且權威的來源，明確給出多階段 Dockerfile 與 CI 快取建議；不過文件位於 `latest` 路徑，內容會隨版本更新，因此本報告引用時標註擷取日期[^pdm-docker][^pdm-ci][^pdm-cli]。
- **GitHub 討論中的維護者說法**有助於理解 `pdm export` 的設計限制，但討論串可能來自較舊版本；本報告僅採用其關於 markers 與靜態需求檔限制的核心論點，並以官方文件佐證安裝選項[^pdm-discussion-2389][^pdm-cli]。
- **第三方通用 Docker 指南**（例如 uv 的 Docker 指南與 Blue Book）並非 PDM 專屬，但其關於 Docker 層快取、BuildKit cache mount、`.dockerignore` 與非 root 使用者的原則可轉用；套用到 PDM 時仍須以 PDM 官方選項與路徑設定為準[^uv-docker][^bluebook-docker]。
- **倉庫星數與版本資訊**會隨時間變動；本報告記錄擷取日期為 2026-12-25，並以 GitHub 倉庫與 releases 頁面為依據[^pdm-repo][^pdm-releases]。
- **第三方外掛與範本**（`pdm-dockerize`、`cookiecutter-pdm`）可作為輔助工具，但不屬於官方核心建議；採用前應檢查其維護狀況與與目前 PDM 版本的相容性[^pdm-dockerize][^cookiecutter]。

## 參考文獻

[^pdm-docker]: PDM Project. (n.d.). *Use PDM in a multi-stage Dockerfile*. PDM Documentation. Retrieved 2026-12-25, from https://pdm-project.org/latest/usage/advanced/#use-pdm-in-a-multi-stage-dockerfile

[^pdm-ci]: PDM Project. (n.d.). *Caching in CI*. PDM Documentation. Retrieved 2026-12-25, from https://pdm-project.org/latest/usage/advanced/#caching-in-ci

[^pdm-cli]: PDM Project. (n.d.). *CLI reference*. PDM Documentation. Retrieved 2026-12-25, from https://pdm-project.org/latest/reference/cli/

[^pdm-deps]: PDM Project. (n.d.). *Dependency management*. PDM Documentation. Retrieved 2026-12-25, from https://pdm-project.org/latest/usage/dependency/

[^pdm-config]: PDM Project. (n.d.). *Configuration*. PDM Documentation. Retrieved 2026-12-25, from https://pdm-project.org/latest/usage/config/

[^pdm-repo]: PDM Project. (n.d.). *pdm-project/pdm* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/pdm-project/pdm

[^pdm-releases]: PDM Project. (n.d.). *Releases*. GitHub. Retrieved 2026-12-25, from https://github.com/pdm-project/pdm/releases

[^pdm-discussion-957]: PDM Project. (n.d.). *Proper use of PDM docker image in Dockerfile?* [Online forum post]. GitHub Discussions. Retrieved 2026-12-25, from https://github.com/pdm-project/pdm/discussions/957

[^pdm-discussion-2389]: PDM Project. (n.d.). *Discussion #2389* [Online forum post]. GitHub Discussions. Retrieved 2026-12-25, from https://github.com/pdm-project/pdm/discussions/2389

[^pdm-dockerize]: noirbizarre. (n.d.). *pdm-dockerize* [Computer software]. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/pdm-dockerize/

[^dockerhub-pdm]: Docker Hub. (n.d.). *frostming/pdm*. Retrieved 2026-12-25, from https://hub.docker.com/r/frostming/pdm

[^uv-docker]: Astral. (n.d.). *Using uv in Docker*. uv Documentation. Retrieved 2026-12-25, from https://docs.astral.sh/uv/guides/integration/docker/

[^bluebook-docker]: Lyz. (n.d.). *Python Docker configuration*. The Blue Book. Retrieved 2026-12-25, from https://lyz-code.github.io/blue-book/coding/python/python_project_template/python_docker/

[^cookiecutter]: Maas, F. (n.d.). *Docker*. cookiecutter-pdm Documentation. Retrieved 2026-12-25, from https://fpgmaas.github.io/cookiecutter-pdm/features/docker/
