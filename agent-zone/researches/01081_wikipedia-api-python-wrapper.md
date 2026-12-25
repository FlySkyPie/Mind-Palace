# Wikipedia API 的 Python 包裝套件調查

## 摘要

Wikipedia 本身並不提供官方專屬的 Python SDK，但 MediaWiki 行動 API（Action API）與 REST API 是公開的 HTTP 介面，因此社群已開發多個 Python 包裝套件[^mediawiki-api]。截至 2026-12-25，較具代表性且活躍的選項包括 `Wikipedia-API`、`mwclient`、`pywikibot`，以及 `pymediawiki`；老牌的 `wikipedia`（`goldsmith/Wikipedia`）與 `wptools` 則已長期未更新[^pypi-wikipedia-api][^pypi-mwclient][^pypi-pywikibot][^pypi-pymediawiki][^pypi-wikipedia][^pypi-wptools]。若需要唯讀查詢，`Wikipedia-API` 提供同步與非同步介面且維護最積極；若需要完整低階 API 存取或編輯／機器人操作，`mwclient` 與官方維護的 `pywikibot` 較適合。

## 主要套件一覽

| 套件（PyPI） | 最新版本 | 最近發布 | GitHub 星數 | 授權 | 維護狀態 | 定位 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Wikipedia-API` | 0.17.0 | 2026-12-07 | 約 750 | MIT | 活躍 | MediaWiki Action API 包裝，支援同步／非同步，擷取內文、段落、連結、分類、語言版本 |
| `pywikibot` | 11.10.0 | 2026-10-31 | 約 784 | MIT | 非常活躍 | 官方 Wikimedia 機器人框架，支援編輯、Wikibase／Wikidata |
| `mwclient` | 0.11.0 | 2024-08-12 | 約 349 | MIT | 活躍 | 輕量 MediaWiki API 用戶端，支援多數 API 功能，可通用於其他 MediaWiki 站點 |
| `pymediawiki` | 0.7.5 | 2024-12-20 | 約 184 | MIT | 活躍 | 通用 MediaWiki 查詢包裝，介面類似 `wikipedia` |
| `wikipedia`（`goldsmith/Wikipedia`） | 1.4.0 | 2014-11-15 | 約 3,000 | MIT | 停滯 | 早期最知名的 Wikipedia 查詢包裝，PyPI 版本老舊 |
| `wptools` | 0.4.17 | 2018-08-16 | 約 596 | MIT | 停滯 | 整合 MediaWiki Action API、Wikidata 與 RESTBase 的多來源擷取工具 |

上述版本、日期與星數分別取自各套件的 PyPI 專案頁與 GitHub 儲存庫[^pypi-wikipedia-api][^gh-wikipedia-api][^pypi-pywikibot][^gh-pywikibot][^pypi-mwclient][^gh-mwclient][^pypi-pymediawiki][^gh-pymediawiki][^pypi-wikipedia][^gh-wikipedia][^pypi-wptools][^gh-wptools]。

## 各套件說明

### Wikipedia-API

`Wikipedia-API` 的套件說明為「Python wrapper for Wikipedias' API」，提供 `Wikipedia`（同步）與 `AsyncWikipedia`（非同步）用戶端，可擷取文章文字、段落、連結、分類、翻譯等資料，需 Python 3.11 以上，開發狀態標示為 Production/Stable[^pypi-wikipedia-api]。其 GitHub 儲存庫由 Martin Majlis 維護，採 MIT 授權，約 750 顆星[^gh-wikipedia-api]。

### pywikibot

`pywikibot` 是 Wikimedia 官方維護的 Python 機器人框架，支援 MediaWiki API、編輯操作與 Wikibase／Wikidata，需 Python 3.9 以上，最新版本 11.10.0 發布於 2026-10-31[^pypi-pywikibot]。GitHub 上的鏡像儲存庫約有 784 顆星[^gh-pywikibot]。官方說明文件位於 MediaWiki 的 Manual:Pywikibot 頁面[^mediawiki-pywikibot]。

### mwclient

`mwclient` 定位為輕量的 MediaWiki API 用戶端，套件說明為「MediaWiki API client」，支援 Python 3.7 以上與 MediaWiki 1.21 以上，涵蓋大多數 API 功能[^pypi-mwclient]。GitHub 儲存庫約有 349 顆星[^gh-mwclient]。

### pymediawiki

`pymediawiki` 是通用 MediaWiki 查詢套件，由 barrust 維護，最新版本 0.7.5 發布於 2024-12-20[^pypi-pymediawiki]，GitHub 儲存庫約有 184 顆星[^gh-pymediawiki]。

### wikipedia（goldsmith/Wikipedia）

`wikipedia` 是早期最廣為人知的 Wikipedia Python 包裝，PyPI 上的最新版本仍為 2014-11-15 發布的 1.4.0[^pypi-wikipedia]。GitHub 儲存庫約有 3,000 顆星，是星數最高的專案[^gh-wikipedia]，但 PyPI 發佈長期停滯，使用前需留意相容性。

### wptools

`wptools` 可整合 MediaWiki Action API、Wikidata 與 RESTBase 取得頁面摘要、圖片、Infobox、統計等資料，最新版本 0.4.17 發布於 2018-08-16[^pypi-wptools]，GitHub 儲存庫約有 596 顆星[^gh-wptools]，屬於長期未更新狀態。

## 官方工具與 API 關係

MediaWiki 行動 API（Action API）是多數 Python 套件所包裝的核心 HTTP 介面，可用於讀取、搜尋與編輯維基內容[^mediawiki-api]。MediaWiki 另提供較新的 REST API，主打更精簡的 URL 結構與較佳的快取效能[^mediawiki-rest-api]。`pywikibot` 為官方維護的 Python 框架，原始碼託管於 Wikimedia Gerrit，GitHub 上有鏡像[^mediawiki-pywikibot]。REST API 目前列有 Rust 用戶端，尚無官方 Python 用戶端[^mediawiki-rest-api]。

## 選用建議

| 使用情境 | 建議套件 |
| :--- | :--- |
| 簡單唯讀查詢、需要非同步 | `Wikipedia-API` |
| 編輯條目、機器人任務、Wikidata | `pywikibot` |
| 完整低階 API 存取、通用 MediaWiki 站點 | `mwclient` 或 `pymediawiki` |
| 維護舊有程式碼 | `wikipedia`、`wptools`（留意未更新風險） |

## 參考文獻

[^mediawiki-api]: Wikimedia Foundation. (n.d.). *API:Main page*. MediaWiki. Retrieved 2026-12-25, from https://www.mediawiki.org/wiki/API:Main_page

[^mediawiki-rest-api]: Wikimedia Foundation. (n.d.). *API:REST API*. MediaWiki. Retrieved 2026-12-25, from https://www.mediawiki.org/wiki/API:REST_API

[^mediawiki-pywikibot]: Wikimedia Foundation. (n.d.). *Manual:Pywikibot*. MediaWiki. Retrieved 2026-12-25, from https://www.mediawiki.org/wiki/Manual:Pywikibot

[^pypi-wikipedia-api]: Majlis, M. (n.d.). *Wikipedia-API* (Version 0.17.0) [Computer software]. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/Wikipedia-API/

[^gh-wikipedia-api]: Majlis, M. (n.d.). *Wikipedia-API* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/martin-majlis/Wikipedia-API

[^pypi-pywikibot]: The Pywikibot team. (n.d.). *pywikibot* (Version 11.10.0) [Computer software]. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/pywikibot/

[^gh-pywikibot]: Wikimedia Foundation. (n.d.). *pywikibot* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/wikimedia/pywikibot

[^pypi-mwclient]: Trölitzsch, M., Williamson, A., & Cutrofello, M. (n.d.). *mwclient* (Version 0.11.0) [Computer software]. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/mwclient/

[^gh-mwclient]: mwclient contributors. (n.d.). *mwclient* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/mwclient/mwclient

[^pypi-pymediawiki]: barrust. (n.d.). *pymediawiki* (Version 0.7.5) [Computer software]. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/pymediawiki/

[^gh-pymediawiki]: barrust. (n.d.). *mediawiki* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/barrust/mediawiki

[^pypi-wikipedia]: Goldsmith, J. (n.d.). *wikipedia* (Version 1.4.0) [Computer software]. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/wikipedia/

[^gh-wikipedia]: Goldsmith, J. (n.d.). *Wikipedia* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/goldsmith/Wikipedia

[^pypi-wptools]: siznax. (n.d.). *wptools* (Version 0.4.17) [Computer software]. PyPI. Retrieved 2026-12-25, from https://pypi.org/project/wptools/

[^gh-wptools]: siznax. (n.d.). *wptools* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/siznax/wptools
