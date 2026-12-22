# 自由開源軟體（FOSS）磁碟重複檔案尋找工具調查

本報告調查自由開源軟體（Free and Open Source Software, FOSS）中，用於在磁碟上尋找重複檔案的解決方案。內容涵蓋命令列工具與圖形介面工具，並整理其授權、實作語言、活躍度與適用情境。所有資料皆以 2026-12-18 之網路來源為準；GitHub 星數會隨時間變動，僅供相對熱門程度的參考。

## 摘要

磁碟重複檔案尋找工具的核心原理是：先以檔案大小分組過濾，再對相同大小的檔案計算雜湊（hash）或逐位元組比對，最後依雜湊值判定是否重複。多數工具支援硬連結（hardlink）合併、刪除、報告輸出，以及排除路徑與篩選條件。依熱門程度與定位，目前主要的 FOSS 選項可分為三類：

- **圖形介面（GUI）導向**：Czkawka、dupeGuru，適合一般桌面使用者。
- **命令列（CLI）高速工具**：fclones、jdupes、fdupes、rmlint、rdfind，適合腳本、批次與進階使用者。
- **輕量／實驗性工具**：ddh、fddf、dupe-krill、yadf 等。

```mermaid
flowchart TD
    A["使用者需求"] --> B{"偏好操作方式？"}
    B -->|"圖形介面"| C["Czkawka（Rust，跨平台）"]
    B -->|"圖形介面"| D["dupeGuru（Python/PyQt）"]
    B -->|"命令列"| E{"重視什麼？"}
    E -->|"最高效能／平行"| F["fclones（Rust）"]
    E -->|"成熟穩定／C"| G["jdupes、fdupes"]
    E -->|"報表與清理整合"| H["rmlint（含清理腳本）"]
    E -->|"極簡／穩定"| I["rdfind（C++）"]
    E -->|"極輕量"| J["ddh、fddf、dupe-krill"]
```

## 主要工具一覽

下表整理各工具之 GitHub 星數、授權、實作語言與最近版本[^fdupes][^rmlint][^fclones][^czkawka][^dupeguru][^rdfind][^dupekrill][^jdupes]。

| 工具 | GitHub 星數 | 授權 | 語言 | 最近版本（發布日） |
|---|---|---|---|---|
| Czkawka | 約 36,400 | MIT（GTK GUI/CLI）、GPL-3.0-only（Krokiet/Cedinia） | Rust | 12.0.2（2026-09-09） |
| dupeGuru | 約 8,000 | GPL-3.0 | Python / PyQt5 | 4.3.1（2022-07-09） |
| fdupes | 約 3,049 | MIT | C | 2.5.2（2026-12-11） |
| fclones | 約 3,043 | MIT | Rust | 0.35.0（2025-03-03） |
| rmlint | 約 2,500 | GPL-3.0 | C + Python | 2.11.0（2026-11-01） |
| rdfind | 約 1,300 | GPL-2.0 | C++ | 1.8.0（2026-02-22） |
| dupe-krill | 約 204 | MIT | Rust | 1.4.8（2026-09-26） |
| jdupes | GitHub 鏡像約 3（主要倉庫在 Codeberg） | MIT | C | 1.31.3（2026-10-20） |

## 各工具詳細說明

### Czkawka

Czkawka 是星數最高的 FOSS 重複檔案尋找工具，以 Rust 開發，提供跨平台圖形介面，且除了重複檔案外，還能找出重複圖片、音樂、影片等多種空間佔用問題[^czkawka]。依專案 README，倉庫內程式碼全部採 MIT 授權；GTK 版 Czkawka GUI 與 CLI 為 MIT，而因 Slint 授權要求，Krokiet 與 Cedinia 採 GPL-3.0-only[^czkawka]。版本 12.0 系列是最後以 GTK 為基礎的版本，後續將改用名為 Krokiet 的 Slint 圖形介面[^czkawka]。對一般桌面使用者而言，Czkawka 是容易上手且功能全面的選擇。

### dupeGuru

dupeGuru 是一款以 Python 3 與 PyQt5 開發的圖形介面重複檔案尋找工具，授權為 GPL-3.0，擁有約 8,000 顆星[^dupeguru]。它提供 Standard、Music、Picture 三種運作模式，支援依檔名、內容、音樂標籤與圖片區塊（15×15 平均色彩）進行比對，並具備可調靈敏度的模糊比對（fuzzy matching）、參考資料夾保護與群組參考機制，適合整理音樂或圖片庫[^dupeguru]。其最近正式版本為 2022 年的 4.3.1，讀者應留意後續開發與維護狀態[^dupeguru]。

### fdupes

fdupes 是歷史悠久的 C 語言命令列工具，約 3,049 顆星，授權為 MIT[^fdupes]。它能遞迴掃描目錄並列出重複清單，為許多 Linux 發行版套件庫中的常見工具，穩定成熟[^fdupes]。最近版本 2.5.2 發布於 2026-12-11，顯示仍持續維護[^fdupes]。

### fclones

fclones 以 Rust 開發，授權 MIT，約 3,043 顆星，主打平行化與高效能的命令列重複檔案排除[^fclones]。專案 README 指出其支援在所有 I/O 與 CPU 密集階段平行處理、依裝置類型（SSD 與 HDD）自動調整策略、雜湊快取、依建立／修改／存取時間或目錄層級決定保留優先順序，並可將重複檔案移除、搬移或以軟連結／硬連結取代，亦支援 reflink 去重[^fclones]。輸出格式包含標準文字、fdupes 相容模式與 CSV／JSON，適合大容量磁碟與腳本自動化[^fclones]。最近版本為 0.35.0（2025-03-03）[^fclones]。

### rmlint

rmlint 由 C 與 Python 開發，授權 GPL-3.0，約 2,500 顆星[^rmlint]。依其 README，它不僅尋找重複檔案與目錄，也能找出除錯符號未移除的執行檔、損壞的符號連結、空檔案與空目錄、以及 UID／GID 失效的檔案；具備偏執模式（paranoia mode，不信任雜湊值而再驗證）、多種輸出格式與快取重播功能，且設計為非互動式操作[^rmlint]。它適合想要「先產生報表、再審閱後執行」的進階使用者，最近版本為 2.11.0（2026-11-01）[^rmlint]。

### rdfind

rdfind 以 C++ 撰寫，授權 GPL-2.0，約 1,300 顆星，名稱為「Redundant Data Find」的縮寫[^rdfind]。它為命令列工具，可依參數決定保留策略與取代方式，最近版本為 1.8.0（2026-02-22）[^rdfind]。

### jdupes

jdupes 是 fdupes 的強化分支，以 C 撰寫、授權 MIT，支援更多比對選項與硬連結處理[^jdupes]。需注意的是，其 GitHub 倉庫僅為鏡像（星數約 3），主要開發與版本發布位於 Codeberg 的 jbruchon/jdupes[^jdupes]。最近版本為 1.31.3（2026-10-20）[^jdupes]。若以 GitHub 星數作為熱門度指標，會低估其社群採用程度。

### dupe-krill

dupe-krill 以 Rust 開發，授權 MIT，約 204 顆星，定位為簡潔的命令列重複檔案處理工具，並支援以硬連結取代重複檔案以節省空間[^dupekrill]。最近版本為 1.4.8（2026-09-26）[^dupekrill]。星數雖高於 100 但低於其他主要工具，惟定位明確，對需要極簡工具的使用者仍有參考價值。

## 其他值得注意的 FOSS 工具

除了上述主流專案，GitHub 上仍有若干星數較低但具特色的 FOSS 重複檔案尋找工具：

- **ddh**（約 493 顆星，Rust）：以平行化計算為主的命令列重複檔案尋找工具，亦提供函式庫介面[^ddh]。
- **fddf**（約 120 顆星，Rust，MIT/Apache-2.0）：小型命令列工具，使用 Blake3 雜湊與執行緒池平行處理檔案雜湊[^fddf]。
- **yadf**（約 69 顆星，Rust，MIT）：以 Rust 撰寫的重複檔案尋找工具，支援多種雜湊演算法、平行 I/O 與 JSON／CSV／fdupes 風格輸出；其作者在 README 中明確建議功能更完整的 fclones 作為替代方案[^yadf]。

依本專案研究原則，星數低於約 100 的專案通常不建議作為首選；上述工具之所以列出，是因為此主題中仍有使用者關注其效能或定位，但讀者應自行評估其成熟度與維護風險[^yadf]。

## 選型建議

- **一般桌面整理**：優先考慮 Czkawka（功能全面、活躍、MIT）或 dupeGuru（模糊比對、音樂／圖片整理，須留意維護狀態）。
- **大量檔案與效能優先**：考慮 fclones 或 jdupes。
- **需要可審閱的清理流程**：考慮 rmlint。
- **追求穩定與發行版內建**：考慮 fdupes 或 rdfind。
- **極簡或嵌入腳本**：考慮 dupe-krill、ddh、fddf、yadf，但須留意其星數與維護活躍度。

## 參考來源

[^fdupes]: adrianlopezroche. (n.d.). *fdupes*. GitHub. Retrieved 2026-12-18, from https://github.com/adrianlopezroche/fdupes ; 授權檔案：https://raw.githubusercontent.com/adrianlopezroche/fdupes/master/LICENSE ; 版本發布：https://github.com/adrianlopezroche/fdupes/releases
[^rmlint]: sahib. (n.d.). *rmlint*. GitHub. Retrieved 2026-12-18, from https://github.com/sahib/rmlint ; README：https://raw.githubusercontent.com/sahib/rmlint/master/README.rst ; 版本發布：https://github.com/sahib/rmlint/releases
[^fclones]: pkolaczk. (n.d.). *fclones*. GitHub. Retrieved 2026-12-18, from https://github.com/pkolaczk/fclones ; README：https://raw.githubusercontent.com/pkolaczk/fclones/master/README.md ; 版本發布：https://github.com/pkolaczk/fclones/releases
[^czkawka]: qarmin. (n.d.). *czkawka*. GitHub. Retrieved 2026-12-18, from https://github.com/qarmin/czkawka ; README：https://raw.githubusercontent.com/qarmin/czkawka/master/README.md ; 版本發布：https://github.com/qarmin/czkawka/releases
[^dupeguru]: arsenetar. (n.d.). *dupeGuru*. GitHub. Retrieved 2026-12-18, from https://github.com/arsenetar/dupeguru ; 官方說明：https://dupeguru.voltaicideas.net/help/en/scan.html ; 版本發布：https://github.com/arsenetar/dupeguru/releases
[^rdfind]: pauldreik. (n.d.). *rdfind*. GitHub. Retrieved 2026-12-18, from https://github.com/pauldreik/rdfind ; 版本發布：https://github.com/pauldreik/rdfind/releases
[^dupekrill]: kornelski. (n.d.). *dupe-krill*. GitHub. Retrieved 2026-12-18, from https://github.com/kornelski/dupe-krill ; 版本發布：https://github.com/kornelski/dupe-krill/releases
[^jdupes]: jbruchon. (n.d.). *jdupes*. Codeberg. Retrieved 2026-12-18, from https://codeberg.org/jbruchon/jdupes ; GitHub 鏡像：https://github.com/jbruchon/jdupes
[^ddh]: darakian. (n.d.). *ddh*. GitHub. Retrieved 2026-12-18, from https://github.com/darakian/ddh
[^fddf]: birkenfeld. (n.d.). *fddf*. GitHub. Retrieved 2026-12-18, from https://github.com/birkenfeld/fddf
[^yadf]: jRimbault. (n.d.). *yadf*. GitHub. Retrieved 2026-12-18, from https://github.com/jRimbault/yadf
