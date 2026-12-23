# 能否改用 Czkawka 專案內其他工具繞過 Krokiet 的「path contains invalid UTF-8 characters」儲存錯誤？

## 摘要

可以部分繞過，但取決於要輸出哪一種格式與使用哪個前端。在同樣的 12.0.2 版本中，`czkawka_cli` 的純文字輸出（`-f`、標準輸出）透過 `to_string_lossy()` 產生字串，不會觸發 serde 的 UTF-8 錯誤[^cli-main][^duptraits]；但 CLI 的 JSON 輸出（`-C`、`--pretty-file-to-save`）與 GTK GUI 的儲存按鈕仍使用同一個 `save_all_in_one` / `save_results_to_file_as_json` 流程，會在遇到非 UTF-8 路徑時失敗[^traits][^gui-save]。另外，文字輸出的代價是非法位元組會被替換成 `U+FFFD`（`�`），因此路徑不再精確[^duptraits]。

## 錯誤重述

Krokiet 的儲存流程會呼叫 `save_all_in_one`，一次輸出 pretty JSON、compact JSON 與純文字三種檔案；其中 JSON 由 `serde_json` 序列化含 `PathBuf` 的結果結構，而 serde 對 `Path` 的 `Serialize` 實作在 `to_str()` 失敗時回傳 `path contains invalid UTF-8 characters`[^traits][^serde-src]。純文字輸出則由各工具模組的 `write_results` 以 `to_string_lossy()` 格式化路徑，不會回傳此錯誤[^duptraits][^bigfile-traits]。

## 專案內可用的替代前端

`qarmin/czkawka` 工作區包含五個 crate：核心程式庫 `czkawka_core`、命令列 `czkawka_cli`、GTK 圖形介面 `czkawka_gui`、Slint 圖形介面 `krokiet`、以及較新的 Slint 圖形介面 `cedinia`[^cargo]。各前端在 12.0.2 的儲存行為如下。

| 前端 | 是否可輸出結果 | 是否繞過 UTF-8 錯誤 | 說明 |
| --- | --- | --- | --- |
| `krokiet` | 是 | 否 | 呼叫 `save_all_in_one`，JSON 序列化失敗即整體回報錯誤[^krokiet-shared][^traits] |
| `czkawka_cli` 純文字（`-f`、標準輸出） | 是 | **是** | 路徑以 `to_string_lossy()` 輸出，非法位元組變成 `�`[^cli-main][^duptraits] |
| `czkawka_cli` JSON（`-C`、`--pretty-file-to-save`） | 是 | 否 | 呼叫 `save_results_to_file_as_json`，與 Krokiet 相同的 serde 錯誤[^cli-main][^traits] |
| `czkawka_gui`（GTK） | 是 | 否 | 儲存按鈕同樣呼叫 `save_all_in_one`，且固定寫入行程工作目錄[^gui-save] |
| `cedinia` | 否 | 不適用 | 12.0.2 沒有結果匯出功能，只有日誌匯出[^cedinia] |

## 可行做法：改用 CLI 的純文字輸出

`czkawka_cli` 提供 14 個子命令（`dup`、`empty-folders`、`big`、`empty-files`、`temp`、`image`、`music`、`symlinks`、`broken`、`video`、`ext`、`bad-names`、`video-optimizer`、`exif-remover`），涵蓋主要掃描工具[^cli-commands]。全域選項中與儲存相關的有[^cli-commands]：

- `-f, --file-to-save <file-name>`：輸出人類可讀的純文字結果。
- `-C, --compact-file-to-save <json-file-name>`：輸出精簡 JSON。
- `--pretty-file-to-save <pretty-json-file-name>`：輸出格式化 JSON。
- `-N`：不輸出結果到主控台；`-M`：不輸出訊息；`-W`：找到檔案時仍回傳結束碼 0。

CLI 不會呼叫 `save_all_in_one`，而是依旗標逐一呼叫 `print_results_to_file` 或 `save_results_to_file_as_json`[^cli-main]。其中 `print_results_to_file` 建立文字檔後呼叫各工具的 `write_results`，例如重複檔案工具的寫法為[^traits][^duptraits]：

```rust
for j in vector {
    writeln!(writer, "\"{}\"", j.path.to_string_lossy())?;
}
```

大型檔案與壞檔名工具同樣使用 `file_entry.path.to_string_lossy()`[^bigfile-traits][^badnames-traits]，因此非 UTF-8 路徑不會讓文字輸出的寫入失敗。標準輸出也走同一套 `write_results`，即使 `-f` 指向的位置寫入失敗，結果仍會印到主控台[^cli-main]。

### 用 shell 重導 stdout 到檔案

結果字串最後以單一 `println!("{}", cli_output.output)` 印到 stdout，且 `print_results_to_writer` 與 `print_messages_to_writer` 共用同一個記憶體緩衝區，所以可以用 shell 重新導向存檔[^cli-main]：

```bash
czkawka_cli dup -d /home/flyskypie -M > results.txt 2>/dev/null
```

- `-M` 抑制與結果一起寫入 stdout 的訊息；不加的話訊息會混進同一個檔案[^cli-main][^cli-commands]。
- 進度條與預設關閉的終端日誌走 stderr，用 `2>/dev/null` 隔離即可；結果輸出不含 ANSI 色彩碼[^cli-main]。
- 找到檔案時程式以結束碼 11 結束，但檔案已在結束前寫入完成；可用 `-W` 或 `|| true` 避免腳本誤判[^cli-main]。
- 這條路徑同樣使用 `to_string_lossy()`，非 UTF-8 位元組會變成 `U+FFFD`[^duptraits]。

```mermaid
flowchart TD
    A["改用 czkawka_cli"] --> B{"要輸出哪種格式？"}
    B -- "純文字 -f 或 stdout" --> C["write_results 使用 to_string_lossy"]
    C --> D["可成功輸出，但非法位元組顯示為 U+FFFD"]
    B -- "JSON -C 或 --pretty-file-to-save" --> E["serde_json 序列化 PathBuf"]
    E --> F["同樣出現 path contains invalid UTF-8 characters"]
    F --> G["僅記錄錯誤訊息，其餘輸出與結束碼不受影響"]
```

## 替代做法的限制與注意事項

1. **路徑會被毀損**：`to_string_lossy()` 會把非法位元組換成 `U+FFFD`，文字輸出中的路徑無法直接照抄用於刪除或重新命名；若目的是人工檢視重複群組尚可，若要把路徑交給其他腳本處理則可能失效[^duptraits][^bigfile-traits]。
2. **JSON 仍會失敗**：CLI 的 `-C` 與 `--pretty-file-to-save` 走的是同一個 serde 序列化路徑，仍會遇到相同錯誤[^traits][^serde-src]。
3. **CLI 不會因儲存失敗而改變結束碼**：`save_and_write_results_to_writer` 對文字、JSON 儲存錯誤僅呼叫 `error!()` 記錄後繼續執行；結束碼只由「是否找到檔案」與 `-W` 決定（找到檔案為 11，否則為 0）[^cli-main]。因此不能只靠結束碼判斷 JSON 是否成功寫出。
4. **GTK GUI 沒有比較好**：`czkawka_gui` 的儲存按鈕在 12.0.2 中同樣呼叫 `save_all_in_one`，只是把目標資料夾固定為 `env::current_dir()`（Windows 下改用桌面目錄），沒有資料夾選擇器；因此遇到非 UTF-8 路徑仍會顯示相同錯誤[^gui-save]。
5. **`cedinia` 無法替代**：12.0.2 的 `cedinia` 沒有掃描結果匯出，僅有日誌匯出[^cedinia]。
6. **版本差異**：12.0.2（2026-09-09）尚未包含 PR #2119 的修正；2026-10-30 之後的 `master` 與 Nightly 建置會在掃描階段略過非 UTF-8 檔案路徑，CLI 與 Krokiet 都能避開此錯誤[^pr2119]。專案活躍維護，截至 2026-12-21 最新穩定版仍為 12.0.2，該專案約有 36,460 顆星[^repo][^release1202]。

## 結論

- **可以繞過**：在 12.0.2 上，改用 `czkawka_cli` 搭配 `-f results.txt` 或讓結果直接輸出到標準輸出，即可完成結果匯出，因為文字輸出使用 `to_string_lossy()` 而不經 serde[^cli-main][^duptraits]。
- **不能靠其他前端繞過 JSON 錯誤**：GTK GUI 與 CLI 的 JSON 輸出仍走相同的 `save_all_in_one` / `save_results_to_file_as_json`，錯誤不變；`cedinia` 則沒有匯出功能[^traits][^gui-save][^cedinia]。
- **文字輸出的路徑不可靠**：非 UTF-8 位元組會變成 `�`，不適合直接拿來執行檔案操作[^duptraits]。
- **根本解法**：升級到包含 PR #2119 的版本（Nightly 建置或自行從 `master` 建置），讓掃描階段直接略過非 UTF-8 路徑[^pr2119]。

## 參考文獻

[^cli-main]: Mikrut, R. (2026-09-09). *czkawka_cli/src/main.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_cli/src/main.rs
[^cli-commands]: Mikrut, R. (2026-09-09). *czkawka_cli/src/commands.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_cli/src/commands.rs
[^traits]: Mikrut, R. (2026-09-09). *czkawka_core/src/common/traits.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_core/src/common/traits.rs
[^duptraits]: Mikrut, R. (2026-09-09). *czkawka_core/src/tools/duplicate/traits.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_core/src/tools/duplicate/traits.rs
[^bigfile-traits]: Mikrut, R. (2026-09-09). *czkawka_core/src/tools/big_file/traits.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_core/src/tools/big_file/traits.rs
[^badnames-traits]: Mikrut, R. (2026-09-09). *czkawka_core/src/tools/bad_names/traits.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_core/src/tools/bad_names/traits.rs
[^serde-src]: Serde Developers. (n.d.). *serde_core/src/ser/impls.rs — Serialize for Path*. GitHub. Retrieved 2026-12-21, from https://github.com/serde-rs/serde/blob/master/serde_core/src/ser/impls.rs
[^krokiet-shared]: Mikrut, R. (2026-09-09). *krokiet/src/shared_models.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/krokiet/src/shared_models.rs
[^gui-save]: Mikrut, R. (2026-09-09). *czkawka_gui/src/connect_things/connect_button_save.rs at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/czkawka_gui/src/connect_things/connect_button_save.rs
[^cedinia]: Mikrut, R. (2026-09-09). *cedinia/src at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/tree/12.0.2/cedinia/src
[^cargo]: Mikrut, R. (2026-09-09). *Cargo.toml at 12.0.2*. GitHub. https://github.com/qarmin/czkawka/blob/12.0.2/Cargo.toml
[^pr2119]: Mikrut, R. (2026-10-30). *Update slint, fix non utf8 cache reading, added justfile doctor* (Pull Request #2119). GitHub. https://github.com/qarmin/czkawka/pull/2119
[^release1202]: Mikrut, R. (2026-09-09). *Release 12.0.2*. GitHub. https://github.com/qarmin/czkawka/releases/tag/12.0.2
[^repo]: GitHub. (2026-12-17). *qarmin/czkawka*. Retrieved 2026-12-21, from https://github.com/qarmin/czkawka
