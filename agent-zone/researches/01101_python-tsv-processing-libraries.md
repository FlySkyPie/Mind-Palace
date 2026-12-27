# Python 處理 TSV（Tab-Separated Values）檔案之函式庫調查

本報告調查 Python 生態系中可用於讀取、寫入與處理 TSV（Tab-Separated Values，以 Tab 字元分隔欄位的純文字表格格式）的函式庫，涵蓋標準函式庫與第三方套件，並整理各套件對應的 TSV 分隔符設定方式與專案健康度資訊。

## 什麼是 TSV

TSV 是以水平製表字元（Tab，`\t`）作為欄位分隔符的表格文字格式，本質上是分隔符號為 Tab 的 CSV 變體，因此幾乎所有支援 CSV 的 Python 套件都能透過指定分隔符來處理 TSV[^csv-std]。

## 標準函式庫

### `csv`

Python 標準函式庫內建 `csv` 模組，無須安裝。以 `csv.reader(file, delimiter='\t')` 或直接指定預先註冊的方言 `csv.reader(file, dialect='excel-tab')` 即可讀取 TSV；`csv.DictReader`、`csv.DictWriter` 同樣支援，其中 `csv.excel_tab` 即為以 Tab 為分隔符的方言類別[^csv-std]。

## 資料分析與資料框函式庫

### pandas

`pandas.read_csv('file.tsv', sep='\t')`（`sep` 與 `delimiter` 互為別名）可讀取 TSV，另有以 Tab 為預設分隔符的 `pandas.read_table()` 捷徑；可選用 `engine='c'`、`'python'`、`'pyarrow'` 等解析引擎[^pandas-read-csv]。專案為 BSD 3-Clause 授權，GitHub 星數約 50.9k[^pandas-repo]。

### polars

`pl.read_csv('file.tsv', separator='\t')` 可讀取 TSV，注意其參數名稱為 `separator`[^polars-read-csv]。專案為 MIT 授權，GitHub 星數約 40.9k[^polars-repo]。

### pyarrow（Apache Arrow）

以 `pyarrow.csv.ParseOptions(delimiter='\t')` 建立解析選項後交由 `pyarrow.csv.read_csv()` 讀取，適合需要欄式記憶體格式或與其他 Arrow 生態系整合的情境[^pyarrow-read-csv]。專案為 Apache 2.0 授權，GitHub 星數約 17.5k[^arrow-repo]。

### datatable

`dt.fread('file.tsv', sep='\t')` 可讀取 TSV，預設 `sep=None` 會自動偵測分隔符；採用多執行緒設計，概念源自 R 的 data.table[^datatable-fread]。專案為 MPL 2.0 授權，GitHub 星數約 1.9k[^datatable-repo]。

### DuckDB

嵌入式 OLAP 資料庫，以 SQL 處理 TSV：`duckdb.sql("SELECT * FROM read_csv('file.tsv', delim='\t')")`，亦可用 `delim='\t'` 或 `read_csv_auto` 自動偵測；適合大檔案或需要 SQL 查詢的場合[^duckdb-csv]。專案為 MIT 授權，GitHub 星數約 44.5k[^duckdb-repo]。

## 資料清理、ETL 與表格工具

### petl

提供 TSV 專用便利函式 `etl.fromtsv()`、`etl.totsv()`、`etl.appendtsv()`、`etl.teetsv()`，本質為以 Tab 為預設方言的 CSV 函式，並可傳入參數覆寫分隔符[^petl-io]。專案為 MIT 授權，GitHub 星數約 1.3k[^petl-repo]。

### csvkit 與 agate

csvkit 為命令列工具組，透過 `csv.Sniffer` 自動偵測 Tab 分隔，並可用 `csvformat -T` 輸出 TSV；其內部資料處理依賴 agate[^csvkit-docs]。agate 本身以 `agate.Table.from_csv(path, delimiter='\t')` 讀取 TSV，參數會傳遞至底層 CSV 讀取器[^agate-table]。csvkit 與 agate 皆為 MIT 授權，GitHub 星數分別約 6.4k 與 1.2k[^csvkit-repo][^agate-repo]。

### tablib

支援專屬的 `tsv` 匯入／匯出格式，例如 `dataset.export('tsv')` 與 `tablib.import_set(data, format='tsv')`[^tablib-formats]。專案為 MIT 授權，GitHub 星數約 4.8k[^tablib-repo]。

### CleverCSV

為標準 `csv` 的替代方案，專長是更準確的方言自動偵測，可自動辨識 Tab 分隔或明確傳入 `delimiter='\t'`，並提供命令列工具[^clevercsv-docs]。專案為 MIT 授權，GitHub 星數約 1.3k[^clevercsv-repo]。

## 比較總表

| 函式庫 | TSV 設定方式 | GitHub 星數 | 授權 |
| :--- | :--- | :--- | :--- |
| 標準函式庫 `csv` | `delimiter='\t'` 或 `dialect='excel-tab'` | 不適用（標準函式庫） | PSF |
| pandas | `read_csv(..., sep='\t')`、`read_table()` | 約 50.9k | BSD 3-Clause |
| polars | `read_csv(..., separator='\t')` | 約 40.9k | MIT |
| pyarrow | `ParseOptions(delimiter='\t')` | 約 17.5k | Apache 2.0 |
| datatable | `fread(..., sep='\t')` | 約 1.9k | MPL 2.0 |
| DuckDB | `read_csv(..., delim='\t')` | 約 44.5k | MIT |
| petl | `fromtsv()` / `totsv()` | 約 1.3k | MIT |
| csvkit | 自動偵測；`csvformat -T` | 約 6.4k | MIT |
| agate | `Table.from_csv(..., delimiter='\t')` | 約 1.2k | MIT |
| tablib | `format='tsv'` | 約 4.8k | MIT |
| CleverCSV | `delimiter='\t'` 或自動偵測 | 約 1.3k | MIT |

## 選用建議

- 僅需簡單讀寫、不想增加相依：優先使用標準函式庫 `csv`[^csv-std]。
- 需要資料框分析與生態系整合：pandas 或 polars。
- 超大檔案或單檔即時查詢：DuckDB 或 pyarrow。
- 資料管道與 ETL 清理：petl、agate；命令列批次處理：csvkit。
- 分隔符混亂、需自動偵測格式：CleverCSV。

## 來源說明

本報告資訊取自各專案官方文件與 GitHub 儲存庫頁面，星數為查詢當日之近似值，會隨時間變動；文件與儲存庫皆屬無固定版本連結之持續更新內容，故依 APA 第 7 版規範標註擷取日期。

[^csv-std]: Python Software Foundation. (n.d.). *csv — CSV File Reading and Writing*. Python 3 Documentation. Retrieved 2026-12-25, from https://docs.python.org/3/library/csv.html
[^pandas-read-csv]: pandas Development Team. (n.d.). *pandas.read_csv*. pandas Documentation. Retrieved 2026-12-25, from https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html
[^polars-read-csv]: Polars Developers. (n.d.). *polars.read_csv*. Polars Documentation. Retrieved 2026-12-25, from https://docs.pola.rs/api/python/stable/reference/api/polars.read_csv.html
[^pyarrow-read-csv]: Apache Arrow. (n.d.). *pyarrow.csv.ReadOptions and pyarrow.csv.read_csv*. Apache Arrow Documentation. Retrieved 2026-12-25, from https://arrow.apache.org/docs/python/generated/pyarrow.csv.read_csv.html
[^datatable-fread]: H2O.ai. (n.d.). *datatable.fread*. datatable Documentation. Retrieved 2026-12-25, from https://datatable.readthedocs.io/en/latest/api/dt/fread.html
[^duckdb-csv]: DuckDB Foundation. (n.d.). *CSV Overview*. DuckDB Documentation. Retrieved 2026-12-25, from https://duckdb.org/docs/current/data/csv/overview
[^petl-io]: Petl Developers. (n.d.). *petl.io — Input/output*. petl Documentation. Retrieved 2026-12-25, from https://petl.readthedocs.io/latest/io.html
[^csvkit-docs]: Wireservice. (n.d.). *csvkit Documentation*. Retrieved 2026-12-25, from https://csvkit.readthedocs.io/
[^agate-table]: Wireservice. (n.d.). *agate.Table*. agate Documentation. Retrieved 2026-12-25, from https://agate.readthedocs.io/en/latest/api/table.html
[^tablib-formats]: Jazzband. (n.d.). *Formats — tablib Documentation*. Retrieved 2026-12-25, from https://tablib.readthedocs.io/en/stable/formats.html
[^clevercsv-docs]: Alan Turing Institute. (n.d.). *CleverCSV Documentation*. Retrieved 2026-12-25, from https://clevercsv.readthedocs.io/en/latest/
[^pandas-repo]: pandas Development Team. (n.d.). *pandas* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/pandas-dev/pandas
[^polars-repo]: Polars Developers. (n.d.). *polars* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/pola-rs/polars
[^arrow-repo]: Apache Software Foundation. (n.d.). *arrow* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/apache/arrow
[^datatable-repo]: H2O.ai. (n.d.). *datatable* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/h2oai/datatable
[^duckdb-repo]: DuckDB Foundation. (n.d.). *duckdb* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/duckdb/duckdb
[^petl-repo]: Petl Developers. (n.d.). *petl* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/petl-developers/petl
[^csvkit-repo]: Wireservice. (n.d.). *csvkit* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/wireservice/csvkit
[^agate-repo]: Wireservice. (n.d.). *agate* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/wireservice/agate
[^tablib-repo]: Jazzband. (n.d.). *tablib* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/jazzband/tablib
[^clevercsv-repo]: Alan Turing Institute. (n.d.). *CleverCSV* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/alan-turing-institute/CleverCSV
