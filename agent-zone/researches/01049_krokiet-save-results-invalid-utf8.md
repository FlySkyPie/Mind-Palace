# Krokiet 儲存結果時出現「path contains invalid UTF-8 characters」錯誤能否修復？

## 摘要

可以修復，而且上游專案已經在程式碼層面修復了核心觸發原因，但**尚未進入穩定版**：最新穩定版 `12.0.2`（2026-09-09 發布）仍會出現此錯誤；修復位於 2026-10-30 合併的 PR #2119（commit `74c24a1`），截至 2026-12-21 僅存在於 `master` 與 Nightly 建置中[^pr2119][^release1202][^nightly]。

此外，錯誤訊息中的 `"/home/flyskypie"` 其實是**程式當下的工作目錄**，不是使用者選擇的儲存資料夾；真正的錯誤來源是掃描結果中某個檔案路徑含有非 UTF-8 位元組，序列化 JSON 時被 serde 拒絕[^sharedmodels][^serde-src]。

## 問題現象與實際成因

Krokiet（Czkawka 的 Rust / Slint 前端）按下「儲存結果」後，`SharedModels::save_results` 會呼叫各工具模組的 `save_all_in_one(folder, base_file_name)`，依序輸出 `*_pretty.json`、`*_compact.json` 與 `.txt`。失敗時的訊息格式為[^sharedmodels][^traits]：

```text
Failed to save results to folder "{current_path}", reason {e}
```

其中 `current_path` 取自 `std::env::current_dir()`，而不是傳入的 `chosen_dir`，因此訊息中的 `/home/flyskypie` 具有誤導性；在 macOS 上曾出現同一格式卻顯示 `/` 的案例[^issue1000]。

真正回傳 `path contains invalid UTF-8 characters` 的地方是 serde 對 `Path` / `PathBuf` 的 `Serialize` 實作[^serde-src]：

```rust
impl Serialize for Path {
    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: Serializer,
    {
        match self.to_str() {
            Some(s) => s.serialize(serializer),
            None => Err(Error::custom("path contains invalid UTF-8 characters")),
        }
    }
}
```

Czkawka 的 `FileEntry`、`DuplicateEntry`、`BadNameEntry` 等結果結構的 `path` 欄位型別為 `PathBuf`[^model][^duplicate-mod][^badnames-mod]，而 `save_results_to_file_as_json_pretty` / `_compact` 透過 `serde_json::to_writer*` 序列化這些結構，`serde_json::Error` 再經 `?` 自動轉成 `std::io::Error` 回傳[^traits]。Linux 的檔名允許任意非 NUL 位元組，只要掃描結果中任何一個檔案路徑不是合法 UTF-8，整個儲存動作就會失敗，而不是只略過該檔案。

```mermaid
flowchart TD
    A["使用者按下儲存結果"] --> B["選擇資料夾 chosen_dir"]
    B --> C["save_all_in_one 產生 *_pretty.json / *_compact.json / .txt"]
    C --> D["serde_json 序列化結果結構"]
    D --> E{"FileEntry.path 等 PathBuf 是否為合法 UTF-8？"}
    E -- "是" --> F["成功寫出檔案"]
    E -- "否" --> G["serde 回傳 path contains invalid UTF-8 characters"]
    G --> H["krokiet 顯示 Failed to save results to folder 加上 current_dir"]
```

## 上游修復狀態

| 項目 | 內容 |
| --- | --- |
| 專案 | `qarmin/czkawka`（Krokiet 所屬專案，約 36,460 顆星）[^repo] |
| 相關回報 | Issue #1372 補充段落提及非 UTF-8 檔名導致快取無法儲存；Issue #1874 提及非法 UTF-8 儲存路徑[^issue1372][^issue1874] |
| 核心修復 | PR #2119「Update slint, fix non utf8 cache reading, added justfile doctor」，2026-10-30 合併，merge commit `74c24a138b8da6ee54a31d1372f624e187480385`[^pr2119][^commit] |
| 修復方式 | 新增 `has_valid_utf8_path()`，在掃描收集檔案／符號連結時以 `to_str()` 驗證，非 UTF-8 路徑改為略過並發出警告[^dirtraversal-master][^commit] |
| 穩定版 | 最新穩定版 12.0.2（2026-09-09）早於修復，仍含問題程式碼[^release1202] |
| Nightly | Nightly 釋出頁仍名為 Nightly，但資源於 2026-12-14 重新建置，已包含修復[^nightly] |

修復後 `dir_traversal.rs` 中的檢查如下[^dirtraversal-master]：

```rust
fn has_valid_utf8_path(path: &Path, warnings: &mut Vec<String>) -> bool {
    if path.to_str().is_some() {
        return true;
    }
    warnings.push(flc!(
        "core_skipping_non_utf8_path",
        path = path.to_string_lossy().to_string()
    ));
    false
}
```

對照 12.0.2 標籤的 `dir_traversal.rs`，當時完全沒有任何 UTF-8 驗證，路徑僅以 `to_string_lossy()` 用於排序或訊息輸出[^dirtraversal-1202]。

## 修復的範圍與限制

1. **已涵蓋檔案與符號連結**：`process_file_in_file_mode`、`process_file_in_file_mode_path_check`、`process_symlink_in_symlink_mode` 都呼叫 `has_valid_utf8_path()`，非 UTF-8 檔案不再進入結果清單[^dirtraversal-master][^commit]。
2. **目錄路徑仍未檢查**：`process_dir_in_file_symlink_mode` 沒有呼叫 `has_valid_utf8_path()`，非 UTF-8 目錄仍會被加入待掃描清單[^dirtraversal-master]。不過「空資料夾」工具的 `empty_folder_list` 是以 `to_string_lossy().to_string()` 作為鍵（型別為 `String`），JSON 輸出也只序列化這些鍵，不會觸發 `PathBuf` 的 serde 錯誤[^emptyfolder-mod][^emptyfolder-traits]。
3. **錯誤訊息仍顯示 `current_dir`**：`SharedModels::save_results` 仍以 `std::env::current_dir()` 組出錯誤文字[^sharedmodels]，此誤導性訊息未被 PR #2119 修改。
4. **舊快取風險**：PR #2119 同時修正了非 UTF-8 快取讀取的行為[^pr2119]，但修復前產生的快取是否仍可能帶入非法路徑，文件中未明確保證；若升級後仍出現錯誤，可先清除 Czkawka/Krokiet 快取再掃描。

## 結論與建議

- **能否修復**：可以，且上游已修復主要成因（掃描時略過非 UTF-8 檔案路徑，而非在序列化時整體失敗）[^pr2119][^dirtraversal-master]。
- **目前取得修復的途徑**：
  - 等待下一個包含 commit `74c24a1` 的穩定版；截至 2026-12-21 尚無[^release1202]。
  - 使用 Nightly 建置；但 Nightly 已不再提供 `linux_krokiet_skia_vulkan_x86_64` 這個資源名稱，改提供 `linux_krokiet_vello_x86_64`、`linux_krokiet_femtovg_*` 等變體[^nightly]。
  - 自行從 `master` 建置。
- **留在 12.0.2 的暫時作法**：由於錯誤來自掃描結果中的非 UTF-8 路徑，而非儲存目的資料夾（訊息中的 `/home/flyskypie` 只是行程工作目錄），可先用工具找出並重新命名系統中檔名含非 UTF-8 位元組的檔案，再重新掃描與儲存。此為依程式碼推論的因應方式，並非文件記載的官方支援功能。

## 參考文獻

[^pr2119]: Mikrut, R. (2026-10-30). *Update slint, fix non utf8 cache reading, added justfile doctor* (Pull Request #2119). GitHub. https://github.com/qarmin/czkawka/pull/2119
[^commit]: Mikrut, R. (2026-10-30). *Update slint, fix non utf8 cache reading, added justfile doctor (#2119)* [Commit 74c24a1]. GitHub. https://github.com/qarmin/czkawka/commit/74c24a138b8da6ee54a31d1372f624e187480385
[^release1202]: Mikrut, R. (2026-09-09). *Release 12.0.2*. GitHub. https://github.com/qarmin/czkawka/releases/tag/12.0.2
[^nightly]: Mikrut, R. (2026-12-14). *Nightly release assets*. GitHub. Retrieved 2026-12-21, from https://github.com/qarmin/czkawka/releases/tag/Nightly
[^repo]: GitHub. (2026-12-17). *qarmin/czkawka*. Retrieved 2026-12-21, from https://github.com/qarmin/czkawka
[^sharedmodels]: Mikrut, R. (2026-09-09). *czkawka/krokiet/src/shared_models.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/krokiet/src/shared_models.rs
[^serde-src]: Serde Developers. (n.d.). *serde_core/src/ser/impls.rs — Serialize for Path*. GitHub. Retrieved 2026-12-21, from https://github.com/serde-rs/serde/blob/master/serde_core/src/ser/impls.rs
[^traits]: Mikrut, R. (2026-12-13). *czkawka_core/src/common/traits.rs*. GitHub. https://github.com/qarmin/czkawka/blob/master/czkawka_core/src/common/traits.rs
[^model]: Mikrut, R. (2026-09-09). *czkawka_core/src/common/model.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_core/src/common/model.rs
[^duplicate-mod]: Mikrut, R. (2026-12-13). *czkawka_core/src/tools/duplicate/mod.rs*. GitHub. https://github.com/qarmin/czkawka/blob/master/czkawka_core/src/tools/duplicate/mod.rs
[^badnames-mod]: Mikrut, R. (2026-12-13). *czkawka_core/src/tools/bad_names/mod.rs*. GitHub. https://github.com/qarmin/czkawka/blob/master/czkawka_core/src/tools/bad_names/mod.rs
[^dirtraversal-master]: Mikrut, R. (2026-12-13). *czkawka_core/src/common/dir_traversal.rs*. GitHub. https://github.com/qarmin/czkawka/blob/master/czkawka_core/src/common/dir_traversal.rs
[^dirtraversal-1202]: Mikrut, R. (2026-09-09). *czkawka_core/src/common/dir_traversal.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_core/src/common/dir_traversal.rs
[^emptyfolder-mod]: Mikrut, R. (2026-12-13). *czkawka_core/src/tools/empty_folder/mod.rs*. GitHub. https://github.com/qarmin/czkawka/blob/master/czkawka_core/src/tools/empty_folder/mod.rs
[^emptyfolder-traits]: Mikrut, R. (2026-09-09). *czkawka_core/src/tools/empty_folder/traits.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_core/src/tools/empty_folder/traits.rs
[^issue1000]: chryxc, & Mikrut, R. (2023-06-13). *Location of file results_duplicates.txt* (Issue #1000). GitHub. https://github.com/qarmin/czkawka/issues/1000
[^issue1372]: Circumflexis, & Mikrut, R. (2024-10-14). *Krokiet 8.0.0 - Cache io Error* (Issue #1372). GitHub. https://github.com/qarmin/czkawka/issues/1372
[^issue1874]: aecs4u. (2026-03-25). *[kalka] Code cleanup, deduplication, and responsiveness improvements* (Issue #1874). GitHub. https://github.com/qarmin/czkawka/issues/1874
