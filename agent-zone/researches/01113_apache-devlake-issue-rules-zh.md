# Apache DevLake 開 Issue 的規定與流程

## 摘要

Apache DevLake 對開立 GitHub Issue 有明確規範：專案停用空白 Issue，強制使用者從五種 Issue 範本中選擇，且各範本會自動加上對應標籤[^config][^templates]。此外，官方貢獻指南要求 Bug 回報需附重現步驟與版本資訊、功能建議應先開 Issue 討論，並以英文作為主要溝通語言[^community]。

## 專案基本資訊

Apache DevLake 是一個開源資料平台，用於收集、分析與視覺化 DevOps 資料。擷取資料時，GitHub 儲存庫約有 3.2k 星星[^repo]。

## Issue 範本規定

專案的 `.github/ISSUE_TEMPLATE/` 目錄包含五個 Issue 範本與一個設定檔[^templates]：

| 範本檔案 | 分類 | 自動標籤 | 標題前綴要求 |
| --- | --- | --- | --- |
| `bug-report.yml` | Bug | `type/bug` | 無強制 |
| `feature-request.yml` | Feature Request | `type/feature-request` | 無強制 |
| `documentation.md` | Documentation | `type/docs` | `[Doc][Module Name] Documentation title` |
| `question.md` | Question | `type/question` | `[Question][Module Name] Question title` |
| `refactor.md` | Refactor | `type/refactor` | `[Refactor][Module Name] Refactor title` |

`config.yml` 內容僅有 `blank_issues_enabled: false`，表示使用者無法建立空白 Issue，必須選擇上述任一範本[^config]。

### Bug Report 必填欄位

`bug-report.yml` 要求填寫以下欄位[^bug]：

- **Search before asking**：確認已搜尋既有 Issue（必填勾選）
- **What happened?**：問題描述（必填）
- **What do you expect to happen?**：預期行為
- **How to reproduce?**：重現步驟（必填，且需提供可重現步驟）
- **Version**：DevLake 版本或 commit SHA（必填，例如 `v0.17.0-beta2`）
- **Code of Conduct**：同意 Apache 行為準則（必填勾選）
- 其他選填欄位：Anything else、是否願意提交 PR

若並非 Bug 而是使用問題，範本引導使用者改用 GitHub Discussions 或 Slack[^bug]。

### Feature Request 必填欄位

`feature-request.yml` 要求填寫[^feature]：

- **Search before asking**：確認已搜尋既有 Issue（必填勾選）
- **Use case**：使用情境與目標
- **Description**：功能描述
- **Code of Conduct**：同意 Apache 行為準則（必填勾選）
- 其他選填欄位：Related issues、是否願意提交 PR

### Documentation、Question、Refactor 範本

這三個範本為 Markdown 格式，各自要求特定標題前綴，並包含下列區段[^templates]：

- **Documentation**：Documentation Scope、Describe the Change、Screenshots（選填）、Additional context（選填）
- **Question**：Question、Screenshots（選填）、Additional context（選填）
- **Refactor**：What and why to refactor、Describe the solution you'd like、Related issues（選填）、Additional context（選填）

## 官方貢獻指南的額外要求

專案儲存庫根目錄沒有 `CONTRIBUTING.md`；貢獻指南改置於官方網站[^community]：

- **Bug 回報**：填寫必要 Issue 範本，並將 Issue 標記為 `type/bug`
- **功能建議**：若打算變更公開 API 或進行非瑣碎修改，應先開 Issue 取得共識，再投入大量實作
- **單純修 Bug**：可直接送 PR，但官方建議同時開 Issue
- **回覆時間**：維護團隊目標在 24 小時內回覆 Issue
- **語言**：建議使用英文以利溝通
- **認領 Good First Issue**：可留言如 `I'll take it`，並可選寫出「Plan of Attack」說明理解
- **自建 Issue**：若無 Good First Issue，可自行建立 Issue 指出程式碼、文件、測試或錯字等問題

此外，Issue 本體沒有強制關聯 PR 範本，但 PR 範本的檢查清單會要求作者閱讀貢獻文件、補測試與文件，並替 PR 加上 `pr-type/bug-fix` 或 `pr-type/feature-development` 等標籤[^pr]。

## 重點整理

1. 不能開空白 Issue，必須選用五種範本之一[^config]。
2. Bug 與 Feature Request 範本強制先搜尋既有 Issue，並同意 Apache 行為準則[^bug][^feature]。
3. Bug 回報必須提供可重現步驟與版本或 commit SHA[^bug]。
4. 文件、Question、Refactor 類 Issue 需遵守指定標題前綴格式[^templates]。
5. 官方偏好以英文溝通，並要求較大變更先開 Issue 討論[^community]。

## 參考資料

[^config]: Apache DevLake. (n.d.). *ISSUE_TEMPLATE/config.yml*. GitHub. Retrieved 2026-12-25, from https://raw.githubusercontent.com/apache/devlake/main/.github/ISSUE_TEMPLATE/config.yml

[^templates]: Apache DevLake. (n.d.). *Issue templates directory*. GitHub. Retrieved 2026-12-25, from https://github.com/apache/devlake/tree/main/.github/ISSUE_TEMPLATE

[^bug]: Apache DevLake. (n.d.). *bug-report.yml*. GitHub. Retrieved 2026-12-25, from https://github.com/apache/devlake/blob/main/.github/ISSUE_TEMPLATE/bug-report.yml

[^feature]: Apache DevLake. (n.d.). *feature-request.yml*. GitHub. Retrieved 2026-12-25, from https://github.com/apache/devlake/blob/main/.github/ISSUE_TEMPLATE/feature-request.yml

[^community]: Apache DevLake. (n.d.). *Community*. Retrieved 2026-12-25, from https://devlake.apache.org/community

[^pr]: Apache DevLake. (n.d.). *pull_request_template.md*. GitHub. Retrieved 2026-12-25, from https://github.com/apache/devlake/blob/main/.github/pull_request_template.md

[^repo]: Apache DevLake. (n.d.). *apache/devlake*. GitHub. Retrieved 2026-12-25, from https://github.com/apache/devlake
