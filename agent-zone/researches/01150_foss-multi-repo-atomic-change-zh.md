# 跨多個獨立 Git 儲存庫的原子性變更：FOSS 解決方案調查

## 一、問題定義

在分散式架構中，每個元件各自擁有獨立的 Git 儲存庫。當一個新功能必須同時修改多個元件時，這些修改會分別以不同分支、不同 Pull Request 或 Gerrit Change 的形式存在。若它們被分別合併，主線（mainline）會出現一段「部分元件已更新、部分尚未更新」的短暫破壞狀態，導致建置失敗、整合測試失敗或執行期錯誤。本報告調查自由開源軟體（FOSS）是否提供解法，以及各方案實際提供的保證等級。

## 二、問題的本質

Git 本身的操作保證僅限於單一儲存庫：原子性（atomic）是相對於單一 repository 的 commit／push，跨儲存庫沒有交易（transaction）概念[^git-atomic]。因此任何解法都必須在 Git 之上另外建立一層協調機制，而各工具的差異在於這一層作用在哪個階段：

| 階段 | 可能的保證 | 代表工具 |
| :--- | :--- | :--- |
| 合併（merge／submit） | 多個 repo 的 change 一起被合併，或都不合併 | Gerrit（whole topic） |
| 閘門（gating／CI） | 合併前，多個 repo 的變更被當成同一個組合一起測試 | Zuul |
| 儲存模型（source of truth） | 根本只有一個 commit，投影出多個 repo view | Josh、git-meta |
| 流程模式 | 不需要原子性，靠相容性設計讓任何合併順序都安全 | Expand and Contract、契約測試 |

## 三、方案一：Gerrit 的 Cross-Repository Topic

Gerrit 允許在變更上指定 topic 字串，同一 topic 的多個變更會一起被提交[^gerrit-topic]。關鍵設定為 `change.enforceWholeTopicSubmit`（預設為 `false`，取代舊的 `change.submitWholeTopic`），啟用後提交按鈕會強制提交整個 topic 而非單一變更[^gerrit-config]。

其保證等級需精確理解：

- 只包含單一儲存庫的 topic，保證一起提交。
- **跨多個儲存庫的 topic 只是「觸發」所有變更的提交，不提供其他保證**；因此可能發生部分提交（partial topic submission），文件指出這很罕見，但可能由儲存層失敗或競態條件（concurrent submits、concurrent updates of pending changes）造成[^gerrit-topic]。
- Gerrit 會產生唯一的 `submission_id`（格式 `<id>-<topic>`），可用 `submissionid:` 搜尋整個提交集合，並可選擇「 revert 整個提交」來回復所有變更[^gerrit-topic]。

也就是說，Gerrit 提供的是「合併層的最強近似」而非真正的分散式交易。專案規模約 1.3k stars、Apache-2.0[^gerrit-repo]。

## 四、方案二：Zuul 的跨專案依賴與 Gating

Zuul 是一套專案閘門（project gating）系統，負責測試「多個分支與儲存庫合併後的未來狀態」[^zuul-gating]。對於跨專案依賴，Zuul 允許使用者以特殊 footer 宣告一個變更依賴任何已知儲存庫中的另一個變更（在 Gerrit 專案中寫在 commit message），語法為 `Depends-On: <change-url>`；這些依賴構成有向無環圖（DAG），且可跨越不同系統（例如 Gerrit 變更依賴 GitHub pull request）[^zuul-gating]。

Zuul 與 Gerrit 的整合能利用 Gerrit topic：文件指出當 Gerrit 設定 `change.submitWholeTopic` 時，Zuul 會透過將同一 topic 的變更以循環依賴（circular dependencies）方式入佇列來配合；因此仍須在相關 pipeline 佇列中啟用循環依賴支援[^zuul-gerrit-driver]。這使「跨 repo 變更的組合」在合併前就被完整測試，因而降低短暫破壞風險。

需注意 Zuul 本身只負責驗證與回報（例如設定 Verified 標籤並請求提交），實際合併與否仍由 Gerrit 的 `submitWholeTopic` 設定控制[^zuul-gerrit-driver]；合併動作本身仍是分開的。

Zuul 原始碼託管於 OpenDev（opendev.org/zuul/zuul）而非 GitHub，因此沒有官方 GitHub mirror 與 star 數可列；授權為 Apache-2.0，部分檔案為 GPL-3.0[^zuul-pypi]。

## 五、方案三：虛擬 Monorepo（單一真相來源）

若整個組織只有一個權威的 commit 歷史，讓所有 repo 都只是它的投影（view），就能達到真正的原子性——因為相對變更只需一個 commit。

### Josh

Josh 是一個 Git 代理與 CLI，透過 DSL 定義的過濾器對 Git 物件做增量、可逆的歷史改寫，可以在單一 monorepo 與外部看似獨立的 repo 之間雙向同步；`workspace.josh` 檔案可組出跨多個子目錄的隔離工作視圖[^josh]。由於變更在 monorepo 中一次提交、各投影自動更新，這解決了「功能需同時修改多 repo」的根源問題。約 2.1k stars、MIT[^josh]。

### git-meta（Two Sigma）

git-meta 以 Git submodule 組成「meta-repo」，提供 monorepo 語意：`git meta commit` 會同時在受影響的 sub-repo 建立 commit 並更新 meta-repo 指標，使單一 meta-repo commit 完整描述所有子 repo 的狀態；README 明確表示使用者可對整個程式碼庫做原子提交（atomic commits across the entire codebase）[^gitmeta]。推送採用 `refs/commits/<sha>` 的 synthetic-meta-ref 設計以避免跨 repo 競態[^gitmeta]。約 234 stars、BSD-3-Clause；但最後一次推送在 2023-01，已呈低度維護／停滯狀態[^gitmeta]。

### Copybara 與其他

Copybara 是無狀態（state 存於 commit message）的程式碼搬移與轉換工具，適合在權威 repo 與其他 repo 之間同步變更，但本質是批次同步，兩 repo 之間仍存在不同步的時間窗口[^copybara]。`git-subrepo`、`git subtree`、`git filter-repo`、`shopsys/monorepo-tools` 等則是歷史匯入／匯出工具，不提供跨 repo 開發期間的原子性[^subrepo]；`git filter-repo` 約 13.7k stars、MIT/GPL-2.0[^filterrepo]。

## 六、方案四：不追求原子性，改以相容性流程解決

### Expand and Contract（Parallel Change）

由 Joshua Kerievsky 於 2006 年提出、Martin Fowler 收錄的平行變更模式：先擴充（Expand）介面使其同時支援舊與新版本，再遷移（Migrate）所有呼叫端，最後收斂（Contract）移除舊版本[^fowler-parallel]。三個階段中任何時點，新舊元件都能共存，因此分開合併不會造成破壞。這是唯一完全不依賴工具、可用於任何版本控制系統的解法。

### 契約測試（Consumer-Driven Contract Testing）

Pact 提供消費者端 mock 驗證與提供者端契約驗證；Pact Broker（約 745 stars、MIT）以矩陣追蹤哪些消費者版本與提供者版本相容，`can-i-deploy` 指令可在部署前確認相容性，並可透過 webhook 觸發提供者重建[^pactbroker]。這確保「不同 repo 的兩個版本」被驗證過相容，因而降低短暫破壞的影響，但同樣不是合併層的原子性。

### 相依版本更新自動化

Renovate（約 23.7k stars、AGPL-3.0）與 Dependabot（約 5.9k stars、MIT）可自動提出跨 repo 的相依升級 PR[^renovate][^dependabot]。它們解決的是版本漂移，而非多 repo 變更的原子合併。

## 七、方案五：多儲存庫批次工具（証實不足）

這一類工具能讓開發者在多個 repo 建立同名分支、同時上傳變更，但不提供原子性：

| 工具 | Stars（約） | 授權 | 能力 | 是否原子？ |
| :--- | ---: | :--- | :--- | :--- |
| Android `repo`（git-repo） | 468 | Apache-2.0 | `repo start <branch>` 在所有 project 開同名分支、`repo upload --topic` 一次上傳多 project 至 Gerrit[^gitrepo] | 否，逐一上傳，靠 Gerrit topic 才一起提交 |
| gita | 2.0k | MIT | 在多 repo 間派送 git 命令[^gita] | 否 |
| myrepos（mr） | 95 | GPL-2.0 | 對多 repo 平行執行指令[^myrepos] | 否 |
| multi-gitter | 1.3k | Apache-2.0 | 對多 repo 執行腳本並開 PR[^multigitter] | 否 |

## 八、非 FOSS 對照

GitHub 的 Merge Queue 與 GitLab 的 Merge Trains 都僅支援單一儲存庫內的多個 PR／MR 一起測試後合併，沒有跨專案（多 repo）的合併佇列或原子合併能力[^gh-mq][^gl-mt]；且 GitLab 的 merge trains 屬 Premium／Ultimate 層級。

## 九、綜合比較

```mermaid
flowchart LR
    P["多 repo 變更"] --> A["合併層：Gerrit whole topic"]
    P --> B["閘門層：Zuul Depends-On + 共享佇列"]
    P --> C["模型層：Josh / git-meta 虛擬 monorepo"]
    P --> D["流程層：Expand and Contract + Pact"]
    A --> A1["近似原子，可能部分提交"]
    B --> B1["合併前組合測試，合併仍分開"]
    C --> C1["真正單一 commit"]
    D --> D1["任何合併順序皆安全"]
```

| 解法 | 類型 | 真正跨 repo 原子性 | 主要限制 |
| :--- | :--- | :--- | :--- |
| Gerrit `enforceWholeTopicSubmit` | 合併層 | 部分（無交易保證，可能 partial submit） | 需採用 Gerrit 且所有 repo 位於同一 Gerrit 實例 |
| Zuul `Depends-On` + 共享佇列 | 閘門層 | 否（但保證組合已測試） | 需搭配 Gerrit／GitHub／GitLab driver；合併動作本身仍分開 |
| Josh | 虛擬 monorepo | 是（單一 monorepo commit 投影） | 需導入代理架構與 monorepo 作為真相來源 |
| git-meta | meta-repo（submodule） | 是（meta-repo commit 描述全部狀態） | 已停止積極維護；Node.js／nodegit 相依 |
| Copybara | 程式碼同步 | 否 | 批次同步，存在不同步窗口 |
| Expand and Contract + Pact | 流程／測試 | 否（但消除破壞風險） | 需改變開發與部署流程，非自動工具 |
| `repo`／gita／myrepos／multi-gitter | 批次操作 | 否 | 僅批次執行，無同步保證 |

## 十、結論

1. **沒有單一 FOSS 工具能提供跨多個獨立 Git 儲存庫的真正原子性合併保證**。Git 的原子性只存在於單一 repo 內[^git-atomic]。
2. **最接近的 FOSS 官方解法組合是 Gerrit + Zuul**：Gerrit 的 whole-topic 提交確保同一 topic 的多 repo 變更「原則上一起合併」（但文件明言跨 repo 無交易保證、可能部分提交）；Zuul 的 `Depends-On` 與共享佇列則在合併前把多 repo 變更當成同一組合進行投機式測試。這套組合是 OpenStack／OpenDev 等大型多 repo 專案實際採用的模式。
3. **若要求真正的單一 commit 原子性結論，唯一根治路線是虛擬 monorepo**：以 Josh（活躍）或 git-meta（停滯）讓多個 repo 投影自單一歷史；或直接採用傳統 monorepo。Copybara 僅是同步工具，不具原子性。
4. **對無法採用上述工具的團隊，實務上最可行的 FOSS 解法是流程性的 Expand and Contract 搭配 Pact 契約測試**，讓任何分開合併的順序都不產生破壞狀態；工具（Renovate、Dependabot）只是輔助版本相容性。

## 參考文獻

[^git-atomic]: Community discussion: Atomic operations across multiple git repositories. (n.d.). *GitHub Community*. Retrieved 2027-01-01, from https://github.com/orgs/community/discussions/120704

[^gerrit-topic]: Gerrit Code Review. (n.d.). *Cross-Repository Changes*. Retrieved 2027-01-01, from https://gerrit-review.googlesource.com/Documentation/cross-repository-changes.html

[^gerrit-config]: Gerrit Code Review. (n.d.). *Gerrit Configuration — change.enforceWholeTopicSubmit*. Retrieved 2027-01-01, from https://gerrit-review.googlesource.com/Documentation/config-gerrit.html#change.enforceWholeTopicSubmit

[^gerrit-repo]: Gerrit Code Review. (n.d.). *gerrit* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/GerritCodeReview/gerrit

[^zuul-gating]: Zuul. (n.d.). *Project Gating*. Zuul Documentation. Retrieved 2027-01-01, from https://acmegating.com/docs/zuul/latest/gating.html

[^zuul-gerrit-driver]: Zuul. (n.d.). *Gerrit Driver*. Zuul Documentation. Retrieved 2027-01-01, from https://acmegating.com/docs/zuul/latest/drivers/gerrit.html

[^zuul-pypi]: Zuul. (n.d.). *zuul* (Python package). PyPI. Retrieved 2027-01-01, from https://pypi.org/project/zuul/

[^josh]: Josh Project. (n.d.). *josh* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/josh-project/josh

[^gitmeta]: Two Sigma. (2023-01-23). *git-meta* [Computer software]. GitHub. https://github.com/twosigma/git-meta

[^copybara]: Google. (n.d.). *Copybara* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/google/copybara

[^subrepo]: ingydotnet. (n.d.). *git-subrepo* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/ingydotnet/git-subrepo

[^filterrepo]: newren. (n.d.). *git-filter-repo* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/newren/git-filter-repo

[^fowler-parallel]: Fowler, M. (n.d.). *ParallelChange*. martinfowler.com. Retrieved 2027-01-01, from https://martinfowler.com/bliki/ParallelChange.html

[^pactbroker]: Pact Foundation. (n.d.). *pact_broker* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/pact-foundation/pact_broker

[^renovate]: Mend.io. (n.d.). *renovate* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/renovatebot/renovate

[^dependabot]: GitHub. (n.d.). *dependabot-core* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/dependabot/dependabot-core

[^gitrepo]: Gerrit Code Review. (n.d.). *git-repo* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/GerritCodeReview/git-repo

[^gita]: nosarthur. (n.d.). *gita* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/nosarthur/gita

[^myrepos]: RichiH. (n.d.). *myrepos* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/RichiH/myrepos

[^multigitter]: lindell. (n.d.). *multi-gitter* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/lindell/multi-gitter

[^gh-mq]: GitHub. (n.d.). *Managing a merge queue*. GitHub Docs. Retrieved 2027-01-01, from https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue

[^gl-mt]: GitLab. (n.d.). *Merge trains*. GitLab Docs. Retrieved 2027-01-01, from https://docs.gitlab.com/ee/ci/pipelines/merge_trains.html
