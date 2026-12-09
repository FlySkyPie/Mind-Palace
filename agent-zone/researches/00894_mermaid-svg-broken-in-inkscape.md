# 為什麼程式產生的 Mermaid SVG 用 Inkscape 開啟會破圖？

## 摘要

Mermaid 產生的 SVG 在瀏覽器中看起來正常，但用 Inkscape 開啟時常出現「整片空白」、「所有方塊變黑」、「文字全部消失」或「尺寸變成 0×0」等現象。這不是單一 bug，而是 Mermaid 預設輸出大量採用了 Inkscape 不支援的技術所致。主要成因有四類：以 `<foreignObject>` 內嵌 HTML 標籤、CSS 自訂屬性（CSS 變數）、僅在 SVG 2 才合法的 CSS 屬性，以及缺少明確的 `width`/`height` 尺寸。本文逐一說明成因，並整理目前社群公認的可行繞道方式。

## 為什麼會破圖：根本原因

Mermaid 的排版與繪圖是「以瀏覽器為基礎」的算圖器（browser-based SVG renderer）[^jg]. 也就是說，它產出的 SVG 預設假設讀取端是一個完整的 HTML+CSS 引擎。Inkscape 雖然是成熟的向量繪圖軟體，卻不是瀏覽器，因此當 SVG 被丟進非瀏覽器環境時，就會失去文字等內容[^jg].

### 原因一：`<foreignObject>` 內嵌 HTML（最主要原因）

Mermaid 預設使用 `<foreignObject>` 元素，在其中放入 `<div>`、`<span>` 等 HTML 標籤來呈現節點與邊的文字標籤。瀏覽器有完整的 HTML+CSS 排版引擎，能正確顯示；但 Inkscape 沒有瀏覽器引擎，因此無法算圖這些內容[^i2688][^so73916655].

Mermaid 專案上有一則長期 issue 就直接描述此症狀：

> 「一個由 Mermaid 產生的 SVG 檔無法用 Inkscape 編輯（所有方塊都是黑的）。把 SVG 插入 Office 文件時，文字不會出現。」[^i2688]

Inkscape 在命令列甚至會直接吐出警告：

> 「WARNING: unknown type: svg:foreignObject」[^so73916655]

這並非短期內會修好的 bug，而是架構性限制。Inkscape 開發者 Xav 在官方論壇解釋：

> 「這與其說是 `<foreignObject>` 而不只是文字的問題。理論上 foreignObject 允許把任意 XML 內容嵌入 SVG……但就算只限定在 XHTML，那基本上也等於要在 Inkscape 內實作瀏覽器的核心算圖引擎，同時還牽涉完整的 CSS 解析器與引擎。但現在的 HTML 與 CSS 遠比 20 年前複雜得多……瀏覽器是龐大的應用程式，遠超小型 Inkscape 團隊所能實作。」[^forum-fo]

換句話說，`<foreignObject>` 的完整支援「不是會不會做、而是做好要很多年」的等級[^so73916655].

### 原因二：CSS 自訂屬性（CSS 變數）無法解析

Mermaid 內嵌的 `<style>` 區塊使用了 CSS 自訂屬性（即 CSS 變數），例如 `--mermaid-font-family`. Inkscape（以及 `rsvg-convert`）並不支援這類變數[^i2102][^i4290].

有使用者發現，問題的關鍵往往落在樣式表最後一條規則：

```css
#mermaid-1681209734368 :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}
```

> 「只要把 `--` 拿掉一切就修好了：瀏覽器中的顯示不受影響，而檔案在 Inkscape 與 MS Office 應用程式中都能完美載入。」[^i4290]

Mermaid 維護者 aloisklink 也回應：

> 「我相信要達到完整相容，我們需要：移除像 `--mermaid-font-family` 這樣的 CSS 變數（如果它根本沒被用到，那更應該直接移除！）」[^i4290]

Inkscape 端的錯誤訊息同樣印證此點：

```
** (org.inkscape.Inkscape:647855): WARNING **: 16:02:05.688: Ignoring unrecognized CSS property: max-width
```
[^i3766]

而在 `rsvg-convert` 上則是：

```
(rsvg-convert.exe:20208): librsvg-WARNING **: CSS parsing error
(rsvg-convert.exe:20208): librsvg-WARNING **: CSS unrecoverable error
```
[^i3766]

社群普遍認為這牽涉到 Inkscape 針對 CSS 變數支援的既有問題[^i2102].

### 原因三：僅在 SVG 2 合法的 CSS 屬性

Inkscape 的內部表示雖然朝向 SVG 2，但它需要相容於廣泛被支援的 SVG 1.1[^wikisvg2]. Mermaid 在 CSS 中把 `rx`、`ry`、`dy` 等屬性當成 CSS 屬性使用，這些在 SVG 2 是合法的，但 Inkscape 會回報：

> 「Unknown property 'rx'」、「Unknown property 'ry'」、「Unknown property 'dy'」[^i4290]

此外 Inkscape 的 CSS 解析器（早期基於 libcroco）屬於 SVG 1.1 世代的技術，對 Mermaid 這種現代 CSS 寫法相當吃力，會出現如下的解析錯誤[^i2102][^wikicss]:

> 「parsing error: 1:2498:could not recognize next production」
> 「parsing error: 1:2528:while parsing rulset: current char must be a '}'」[^i2102]

Inkscape 的 CSS 支援文件也載明其限制：同一份文件只支援單一 `<style>` 元素、不支援 `@media`、也不支援 CSS 自訂屬性[^wikicss].

### 原因四：`width="100%"` 與缺少明確尺寸

Mermaid 的 SVG 根元素通常使用 `width="100%"`，再搭配 `style` 中的 `max-width`，另加 `viewBox`. 這在網頁中很方便，但一旦脫離網頁環境就會出問題[^mdconv].

> 「Mermaid 輸出的 SVG 其根元素是 `width="100%"`，並在 `style` 中帶有 `max-width`. 這在嵌入網頁時很方便，但以 `Image` 載入時尺寸未定義，Chrome 會當成預設的 300 px 寬來處理。」[^mdconv]

同樣地，Inkscape 在缺少明確 `width` 與 `height` 時，可能以 0×0 或錯誤尺寸開啟。

### 原因五：樣式寫在 `<style>` 區塊（CSS 選擇器問題）

Mermaid 把所有樣式放在 `<style>` 區塊中，並用 CSS 類別選擇器（例如 `#id .node rect { fill: ... }`）套用。Inkscape 對行內 `style` 屬性的支援較好，但對 `<style>` 中作用於 SVG 元素的 CSS 規則支援並不穩定。因此有腳本（如 jongalloway 的 FixMermaidSvg.js）會先把 CSS 規則全部改成行內樣式，再移除 `<style>` 區塊，目的就是讓 Inkscape 能正確讀取樣式[^gist].

這也解釋了另一種常見的「二次破壞」現象：即使設定了 `htmlLabels: false` 讓圖在 Inkscape 中看起來正常，一旦執行「Deep Ungroup」，填色與描邊仍會全部回復成黑色[^inbox7566]:

> 「把 Mermaid 設定中的 `htmlLabels` 設為 false 可以避免 #3268 描述的問題，結果在 Inkscape 中顯示良好。然而把所有物件解除群組（例如用 Deep Ungroup）會讓原始問題重現，填色與描邊全部回到黑色。」[^inbox7566]

## 原因整理表

| 成因 | 技術細節 | Inkscape 的反應 |
|------|----------|-----------------|
| 以 `<foreignObject>` 內嵌 HTML | Mermaid 用 HTML+CSS 排文字標籤 | 不支援，文字消失、方塊變黑 |
| CSS 自訂屬性（變數） | `--mermaid-font-family`、`:root` 選擇器 | 解析失敗，忽略相關屬性 |
| 僅 SVG 2 合法的 CSS 屬性 | `rx`、`ry`、`dy`、`max-width` 當成 CSS 屬性 | 回報 Unknown property |
| 缺少明確尺寸 | 根元素 `width="100%"` + `max-width` | 以 0×0 或錯誤尺寸開啟 |
| 樣式置於 `<style>` 選擇器 | 用類別選擇器套用樣式 | 讀取不穩定；解除群組後退回黑色 |

下圖示意各成因如何共同導致破圖：

```mermaid
flowchart TD
    A[Mermaid 產生 SVG] --> B[以瀏覽器引擎為前提]
    B --> C[foreignObject 內嵌 HTML]
    B --> D[CSS 變數與 :root]
    B --> E[SVG 2 專屬 CSS 屬性]
    B --> F[width 100% 無明確尺寸]
    B --> G[樣式寫在 style 區塊]
    C --> H[Inkscape 無法算圖]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[破圖：文字消失 / 方塊變黑 / 尺寸為 0]
```

## 常見的繞道方式

即使 Mermaid 尚未徹底改用純 SVG 元素輸出，社群整理出數種可行做法。

### 1. 關閉 `htmlLabels`

把 `htmlLabels` 設為 `false`，可讓 Mermaid 改用原生 SVG 的 `<text>` 元素，而不再用 `<foreignObject>`[^i2688][^schema].

在舊版設定中需要同時處理兩處，否則邊標籤仍會殘留 `foreignObject`：

> 「只在最上層設定 `htmlLabels: false`：節點會用 `<text>`，但邊標籤仍是 `foreignObject`。」[^mdconv]

> 「同時在最上層與 `flowchart.htmlLabels` 都設為 `false`，才會全部使用 `<text>`。」[^mdconv]

不過要注意，圖表專屬的 `htmlLabels`（例如 `flowchart.htmlLabels`）現在已被標為 deprecated，官方建議改用根層級的 `htmlLabels`，且根層級設定優先於圖表專屬設定[^schema]:

| 屬性 | 型別 | 預設值 | 說明 |
|------|------|--------|------|
| `htmlLabels`（根層級） | boolean | false | 是否使用 HTML 標籤來呈現節點與邊的標籤 |
| `flowchart.htmlLabels` | boolean | null | **已棄用**：請改用全域 `htmlLabels` |

現代建議寫法：

```json
{
  "htmlLabels": false
}
```

### 2. 移除 CSS 變數與 `:root` 選擇器

手動編輯輸出後的 SVG，刪掉 `--mermaid-font-family` 等 CSS 變數以及 `:root` 規則，可讓 Inkscape 與 Office 正確載入[^i4290].

### 3. 將 CSS 改為行內樣式

使用如 jongalloway 的 FixMermaidSvg.js 腳本，在瀏覽器主控台執行，會自動把 CSS 規則改成行內樣式、移除 `<style>` 區塊、並把 `width="100%"` 換成由 `viewBox` 推得的明確 `width`/`height`[^gist].

### 4. 先輸出 PDF 再轉 SVG

部分使用者回報，改用先產生 PDF 再轉 SVG 的方式，可繞過 foreignObject 問題：

> 「用 `mmdc --input diagram.mermaid --output diagram.pdf --pdfFit` 產生 PDF，再以 `pdf2svg diagram.pdf diagram.svg` 轉成 SVG。」[^i2688]

### 5. 注意殘留問題

即使套用上述作法，仍有兩個常見陷阱：

- **殘留 `foreignObject`**：某些圖表（例如類別圖）的邊標籤仍會用到 `foreignObject`，需要額外腳本清除[^i2102].
- **雙重轉義 bug**：在 `htmlLabels: false` 狀態下，`&` 等特殊字元可能被雙重轉義（變成 `&amp;amp;` 而非 `&amp;`），導致 Inkscape 顯示錯誤[^clicli112]:

> 「我檢查了原始 SVG XML，發現裡面有雙重的 `&amp;`……當我直接放入字面上的 `&amp;` 時，也會得到同樣的雙重 &&。」[^clicli112]

## 名詞對照

| 名詞 | 說明 |
|------|------|
| SVG | Scalable Vector Graphics，可縮放向量圖形 |
| `foreignObject` | SVG 元素，允許在 SVG 中嵌入任意 XML（通常是 HTML）內容 |
| `htmlLabels` | Mermaid 設定項，決定標籤是否以 HTML 呈現 |
| CSS 自訂屬性 | 即 CSS 變數，以 `--` 開頭，例如 `--mermaid-font-family` |
| `:root` | CSS 偽類，指向文件根元素 |
| `viewBox` | SVG 屬性，定義使用者座標系統與可見範圍 |
| viewBox 與尺寸 | 根元素的 `width`/`height` 決定實際輸出尺寸；僅有百分比寬度時可能無法算出 |
| Deep Ungroup | Inkscape 操作，遞迴解除所有群組，可能破壞以類別選擇器套用的樣式 |

## 結論

Mermaid 產生的 SVG 在 Inkscape 破圖，根源在於 Mermaid 預設輸出是「為瀏覽器而生」：大量使用 `<foreignObject>` 內嵌 HTML、CSS 變數、與 SVG 2 專屬 CSS 屬性，並把樣式放在 `<style>` 選擇器中、以百分比定義尺寸。Inkscape 並非瀏覽器，其 CSS 解析器屬 SVG 1.1 世代，這些技術都無法可靠處理[^jg][^wikicss][^wikisvg2].

現階段最實際的作法是關閉 `htmlLabels`、清除 CSS 變數與 `:root`、將樣式行內化、並補上明確尺寸。若需求是以純 SVG 元素輸出、讓所有相容 SVG 的軟體都能處理，則屬於 Mermaid 上游仍需長期改善的方向[^i2688][^i4290].

## 參考文獻

[^jg]: jgreywolf. (2025). *SVGs do not display properly in Inkscape or Powerpoint* (Issue #7021). GitHub. Retrieved 2026-12-05, from https://github.com/mermaid-js/mermaid/issues/7021

[^i2688]: rgoubet. (2022, February 16). *Replace the HTML code in foreignObject with regular SVG tags* (Issue #2688). GitHub. Retrieved 2026-12-05, from https://github.com/mermaid-js/mermaid/issues/2688

[^so73916655]: Stack Overflow. (2022, October 5). *Opening svg with foreignobject with inkscape*. Retrieved 2026-12-05, from https://stackoverflow.com/questions/73916655/opening-svg-with-foreignobject-with-inkscape

[^forum-fo]: Inkscape Forum. (2021, August). *Inkscape viewer does not support full SVG 1.1*. Retrieved 2026-12-05, from https://inkscape.org/forums/other/inkscape-viewer-does-not-support-full-svg-11/

[^i2102]: mermaid-js. (2021, September 28). *SVG export does not work properly when the exported SVG is used outside Firefox* (Issue #2102). GitHub. Retrieved 2026-12-05, from https://github.com/mermaid-js/mermaid/issues/2102

[^i4290]: rgoubet, & aloisklink. (2023, April 11). *Simple CSS edit makes SVG files editable in Inkscape* (Issue #4290). GitHub. Retrieved 2026-12-05, from https://github.com/mermaid-js/mermaid/issues/4290

[^i3766]: Inkscape. (n.d.). *SVG files created by Mermaid are displayed incorrectly* (Issue #3766). GitLab. Retrieved 2026-12-05, from https://gitlab.com/inkscape/inkscape/-/issues/3766

[^wikisvg2]: Inkscape Wiki. (n.d.). *SVG2*. Retrieved 2026-12-05, from https://wiki.inkscape.org/wiki/SVG2

[^wikicss]: Inkscape Wiki. (n.d.). *CSS Support*. Retrieved 2026-12-05, from https://wiki.inkscape.org/wiki/CSS_Support

[^mdconv]: MD Converter. (n.d.). *Mermaid SVG/PNG export with missing text*. Retrieved 2026-12-05, from https://md-converter.com/en/blog/mermaid-svg-png-export-text-missing

[^gist]: jongalloway. (n.d.). *FixMermaidSvg.js*. GitHub Gist. Retrieved 2026-12-05, from https://gist.github.com/jongalloway/ce88bdde32d01bd94ccb13716a66d271

[^schema]: Mermaid. (n.d.). *Configuration schema: htmlLabels*. Retrieved 2026-12-05, from https://mermaid.js.org/config/schema-docs/config.html

[^inbox7566]: Inkscape. (n.d.). *Mermaid-generated SVG broken when ungrouping* (Issue #7566). GitLab. Retrieved 2026-12-05, from https://gitlab.com/inkscape/inbox/-/issues/7566

[^clicli112]: mermaid-cli. (2025, May). *mermaid missing text in svg* (Issue #112). GitHub. Retrieved 2026-12-05, from https://github.com/mermaid-js/mermaid-cli/issues/112

[^i180]: mermaid-js. (2015, July). *SVG foreignObject requires xmlns for HTML elements* (Issue #180). GitHub. Retrieved 2026-12-05, from https://github.com/mermaid-js/mermaid/issues/180
