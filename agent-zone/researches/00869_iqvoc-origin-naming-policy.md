# 為什麼 iQvoc 的 `origin` 不能以數字開頭？——從 `Origin#valid?` 到 Turtle、RDF/XML 與 URL 路由的完整檢視

## 摘要

iQvoc 是一套以 Ruby on Rails 撰寫的 SKOS／SKOS-XL 詞彙管理系統，用於管理詞庫、分類法與主題標目等知識組織系統（KOS）[^iqvoc-readme]。當使用者嘗試把外部資料集（例如以數字作為條目 ID 的 UDC 摘要 SKOS 檔）匯入 iQvoc 時，會出現大量 `SkosImporter: Invalid origin. Skipping ...` 的警告，導致所有三元組被跳過[^iqvoc-origin]。本報告回答一個具體問題：**為什麼 iQvoc 的識別碼 `origin` 被設計成不能以數字開頭？**

結論如下：

1. **`origin` 不只是資料庫主鍵，而是概念的公開識別碼。** 它會被同時拼進**網頁 URL 路徑**與**匯出 RDF 的主詞 URI**[^iqvoc-concepts-routes][^iqvoc-concept-skos-base]。
2. **驗證規則集中在 `Origin#valid?`**，內容為兩條：**不得以數字開頭**、**不得含需 URL 轉義的特殊字元**[^iqvoc-origin]。
3. **「不得數字開頭」是 iQvoc 自訂的 slug／prefixed-name 政策，而非任何 RDF 或 XML 格式的硬性限制。** iQvoc 的註解明確寫出其目標是產生「a valid turtle compatible id (an url slug)」[^iqvoc-origin-commit]。RDF/XML 匯出時主詞是以完整 URI 形式寫入 `rdf:about`，數字開頭完全合法[^rdf-syntax-grammar][^iqrdf-uri]。
4. **另一項佐證：** 即使是 Turtle 1.1，其 prefixed name 的區域名稱（local part）也**允許數字開頭**（`PN_LOCAL` 可以 `[0-9]` 起頭）[^turtle-spec]。因此這條規則更像是 2015 年針對 iQvoc 自身產生資料所訂的**保守政策**，而非語言層級的要求。

換言之，這個限制的成因是「**iQvoc 把自己的識別碼設計成『同時可當 URL slug 與 Turtle prefixed name』的短字串**」，而數字開頭在 iQvoc 的工程慣例中被視為不合法。

---

## 1. 背景：iQvoc 是什麼

iQvoc 是一套自由、開源的詞彙管理工具，結合易用的人機介面與語意網互通性，支援詞庫、分類法、分類體系與主題標目系統等常見於知識組織系統的詞彙[^iqvoc-readme]。主要事實如下：

| 項目 | 內容 |
|---|---|
| 程式碼倉庫 | `github.com/innoq/iqvoc`[^iqvoc-repo] |
| 主要語言 | Ruby（Rails 引擎）[^iqvoc-repo] |
| GitHub 星數 | 約 126 顆[^iqvoc-repo] |
| Fork 數 | 約 46[^iqvoc-repo] |
| 授權 | Apache License 2.0[^iqvoc-readme] |
| 建倉時間 | 2010-09-01[^iqvoc-repo] |
| 最近推送 | 2026-11-25[^iqvoc-repo] |

iQvoc 的官方說明指出，它提供「import of existing vocabularies from a SKOS representation」（從 SKOS 表示法匯入既有詞彙）等功能[^iqvoc-readme]。然而，當匯入的是**外部產生**的 SKOS 檔（其主詞是外部命名空間下的數字 ID）時，便會觸發本文要解釋的 origin 驗證問題。

> **星數說明**：本報告主題屬相對小眾的語意網／KOS 領域，iQvoc 的 GitHub 星數不高（約 126），符合技能規則中「若為小眾主題、只有低星專案存在時，仍應報告並附上背景」的情況[^skill]。

---

## 2. 問題的觸發現場：匯入器的日誌

當使用者以外部命名空間匯入資料時，iQvoc 的 `SkosImporter` 會對每一行三元組呼叫 `has_valid_origin?`，若不合法便印出警告並跳過該行[^iqvoc-importer]。相關程式碼如下：

```ruby
unless has_valid_origin?(extracted_triple)
  @logger.warn "SkosImporter: Invalid origin. Skipping #{extracted_triple.join(' ')}"
  next
end
```

`has_valid_origin?` 的作法是：若主詞是空白節點（blank node）就直接取用，否則**去掉開頭的 `:`**，再交給 `Origin.new(origin).valid?` 驗證[^iqvoc-importer]：

```ruby
def has_valid_origin?(triple)
  if blank_node?(triple.first)
    origin = triple.first
  else
    # strip out leading ':' for origin validation
    origin = triple.first[1..-1]
  end

  result = Origin.new(origin).valid?
  result
end
```

當資料主詞被收斂成 `:013144`（即 default namespace 下的相對 ID）時，`has_valid_origin?` 會把 `:` 去掉，得到 `013144`，接著進入 `Origin#valid?` 的檢查[^iqvoc-importer]。下圖為此流程：

```mermaid
flowchart TD
    L["NT 三元組每一行"] --> E["extract_triple<br/>把已知前綴換成縮寫"]
    E --> H["has_valid_origin?<br/>去掉開頭 ':'"]
    H --> O["Origin#valid?"]
    O -->|"開頭是數字"| F["回傳 false"]
    O -->|"含特殊字元"| F
    O -->|"合法"| T["繼續匯入"]
    F --> W["印出 Invalid origin<br/>並跳過"]
```

---

## 3. 核心：`Origin#valid?` 的兩條規則

`app/aides/origin.rb` 定義了 `Origin` 類別，其 `valid?` 方法即為整套限制的來源[^iqvoc-origin]：

```ruby
def valid?
  valid = true

  if blank_node = initial_value.match(RdfApi::BLANK_NODE_REGEXP)
    # blank node validation, should not contain special chars
    valid = false if CGI.escape(blank_node[1]) != blank_node[1]
  else
    # regular subject validation

    # should not start with a number
    valid = false if initial_value.match(/^\d.*/)

    # should not contain special chars
    valid = false if CGI.escape(initial_value) != initial_value
  end

  valid
end
```

規則整理如下表：

| 分支 | 條件 | 規則 | 目的 |
|---|---|---|---|
| 空白節點（`_:...`） | 比對 `RdfApi::BLANK_NODE_REGEXP` | 標籤不得含特殊字元 | 保證空白節點標籤可用 |
| 一般主詞 | `initial_value.match(/^\d.*/)` | **不得以數字開頭**[^iqvoc-origin] | iQvoc 自訂的 slug 慣例（見第 4 節） |
| 一般主詞 | `CGI.escape(x) != x` | **不得含需轉義的字元**[^iqvoc-origin] | 保證可原樣成為 URL 路徑片段 |

其中 `RdfApi::BLANK_NODE_REGEXP` 定義為 `/^_:(.+)/`[^iqvoc-rdfapi]。

---

## 4. 「不得數字開頭」的真正來源：iQvoc 自訂的 slug 政策

要理解這條規則的動機，關鍵在於 `origin` 在 iQvoc 中扮演的角色。在最初的 `Iqvoc::Origin` 產生器原始碼中，開頭註解寫得非常清楚[^iqvoc-origin-commit]：

> 「Provides utilities to replace special chars etc in texts to generate a **valid turtle compatible id (an url slug)**」

（提供工具以置換文字中的特殊字元，產生一個「**相容於 Turtle 的 ID（亦即一個 URL slug）**」。）[^iqvoc-origin-commit]

也就是說，`origin` 的設計定位是：**一個同時能當 URL slug、又能當 Turtle prefixed name 的短識別碼**，而非任意 IRI。`Origin#valid?` 的兩條規則正是在編碼這個「slug 形狀」的政策：

1. `CGI.escape(x) == x` → 保證能原樣塞入 URL 路徑。
2. 不可數字開頭 → 依循「識別碼以字母或底線開頭」的常見 slug 慣例。

這兩條都是 iQvoc 自行加諸 `origin` 的限制。RDF/XML 與 Turtle 兩種序列化格式本身都不要求 `origin` 不得以數字開頭，第 6 節以 iQvoc 的實際輸出與 W3C 規範逐項佐證此點。

`Origin` 的預設值也印證了此政策——它永遠以底線開頭[^iqvoc-origin]：

```ruby
def initialize(value = nil)
  self.initial_value = value
  self.value = "_#{SecureRandom.hex(4)}"
end
```

而 `Concept::Base` 在自動產生 origin 時，也採用「底線＋數字」的格式[^iqvoc-concept-base]：

```ruby
concept.origin = sprintf('_%08d', concept.id)
```

值得注意的是，此規則最早由 Marc Jansing 於 2015 年 1 月的提交「implement origin validation」引入。該提交把原本只是 `# TODO: add validation syntax; true` 的佔位實作，替換成現行的兩條驗證，並附上測試 `refute Origin.new('1').valid?, 'should not start with a number'`[^iqvoc-origin-commit]。

---

## 5. `origin` 的雙重身分：URL 路徑與 RDF 主詞

### 5.1 身分一：網頁 URL 路徑片段

`Concept::Base#to_param` 直接回傳 `origin`[^iqvoc-concept-base]：

```ruby
def to_param
  "#{origin}"
end
```

而 iQvoc 的主路由大量使用 `:origin` 作為網址參數，例如概念版本控制（branch／merge／to_review）與移動等動作[^iqvoc-concepts-routes]：

```ruby
post  'concepts/:origin/branch'    => 'concepts/versions#branch'
post  'concepts/:origin/merge'     => 'concepts/versions#merge'
post  'concepts/:origin/to_review' => 'concepts/versions#to_review'
get   'concepts/:origin/consistency_check' => 'concepts/versions#consistency_check'
patch 'concepts/:origin/move'      => 'concepts_movement#move'
```

控制器端再以 `by_origin(params[:origin])` 取回物件[^iqvoc-versions-controller]：

```ruby
concept_scope = Iqvoc::Concept.base_class.by_origin(params[:origin])
```

這解釋了為何 `Origin#valid?` 要求 `CGI.escape(x) == x`——若 origin 含 `/`、空白或其他需轉義字元，就會破壞這個路徑片段的往返。

### 5.2 身分二：匯出 RDF 的主詞

在 RDF 匯出端，概念的主詞 URI 由 `build_rdf_subject` 組出，把 `origin` 當作 URI 的 postfix，接到命名空間之後[^iqvoc-concept-skos-base]：

```ruby
def build_rdf_subject(&block)
  ns = IqRdf::Namespace.find_namespace_class(self.rdf_namespace)
  subject = IqRdf.build_uri(self.origin, ns.build_uri(self.rdf_class), &block)
  ...
end
```

`IqRdf::Uri` 同時提供兩種輸出方式，取決於序列化格式[^iqrdf-uri]：

```ruby
def full_uri(parent_lang = nil)
  "#{self.namespace.uri_prefix.to_s}#{self.uri_postfix.to_s}"
end

def to_s(options = {})
  if namespace.token
    "#{namespace.turtle_token}:#{self.uri_postfix.to_s}"   # Turtle prefixed name
  else
    "<#{self.uri_postfix.to_s}>"
  end
end
```

這兩種輸出方式，正是下節要談的關鍵差異。

---

## 6. 佐證：RDF/XML 與 Turtle 皆不要求數字開頭

本節以 iQvoc 的實際序列化輸出，搭配 RDF/XML 與 Turtle 兩份 W3C 規範，佐證「不得數字開頭」純屬 iQvoc 自訂政策，而非格式限制。逐項說明如下。

### 6.1 RDF/XML 的主詞是完整 URI，不是 QName

iQvoc 匯出 RDF/XML 時，主詞是以完整 IRI 寫入 `rdf:about` 屬性。`IqRdf::Uri#build_xml` 的實作即為[^iqrdf-uri]：

```ruby
def build_xml(xml, &block)
  if (is_subject?)
    attrs = {"rdf:about" => self.full_uri}
    ...
    xml.rdf(:Description, attrs) do
      ...
    end
  ...
end
```

`full_uri` 回傳的是 `命名空間 + postfix` 的完整字串，例如 `http://udcdata.info/013144`。在 RDF/XML 規範中，`rdf:about` 的值是一個**完整 IRI 字串**，數字開頭完全合法——RDF/XML 只對「元素／屬性的 QName」施加 NCName 限制，對 `rdf:about` 的值沒有限制[^rdf-syntax-grammar]。而實務上，原始的外部 SKOS 檔（RDF/XML）本身就是以 `rdf:about="http://udcdata.info/013144"` 這種形式儲存主詞，數字開頭毫無問題。

### 6.2 三種格式的實際輸出對照

對照三種匯出格式，只有 Turtle 會用到 prefixed name 的區域名稱[^iqrdf-uri][^iqrdf-document]：

| 格式 | 主詞輸出方式 | 是否涉及 local name | 數字開頭有問題嗎 |
|---|---|---|---|
| RDF/XML | `rdf:about = full_uri`（完整 IRI）[^iqrdf-uri] | 否 | 不會 |
| N-Triples | `<full_uri>`[^iqrdf-document] | 否 | 不會 |
| Turtle | `turtle_token:postfix`（prefixed name）[^iqrdf-uri] | 是 | 見下節 |

`IqRdf::Document#to_ntriples` 對非空白節點的主詞，直接以 `<#{res.full_uri}>` 輸出完整 IRI[^iqrdf-document]；`to_xml` 則呼叫各節點的 `build_xml`[^iqrdf-document]。兩者都不涉及 QName 的 local name 限制。

```mermaid
graph TD
    O["origin = 013144"] --> U["IqRdf::Uri"]
    U -->|"RDF/XML (build_xml)"| X["rdf:about=<br/>http://ns/013144<br/>(完整 IRI, 合法)"]
    U -->|"N-Triples (full_uri)"| N["&lt;http://ns/013144&gt;<br/>(完整 IRI, 合法)"]
    U -->|"Turtle (to_s)"| T["ns:013144<br/>(prefixed name)"]
```

### 6.3 就連 Turtle 1.1 也允許數字開頭

Turtle 規範的 Note 明確指出，prefixed name 是 XML QName 的**超集**，差異之一正是「區域名稱可以包含開頭的數字」[^turtle-spec]：

> 「Prefixed names are a superset of XML QNames. They differ in that the local part of prefixed names may include: leading digits, e.g. `leg:3032571` or `isbn13:9780136019701`」

其語法產生式 `PN_LOCAL` 也定義為可以 `PN_CHARS_U`、`:`、`[0-9]` 或 `PLX` 起頭[^turtle-spec]：

```
[168s] PN_LOCAL ::= (PN_CHARS_U | ':' | [0-9] | PLX) ((PN_CHARS | '.' | ':' | PLX)* (PN_CHARS | ':' | PLX))?
```

因此，`ns:013144` 這樣的 prefixed name 在現代 Turtle 1.1 中是**合法的**。這進一步說明：`Origin#valid?` 中「不得數字開頭」的規則，**並非格式層級的硬性要求**，而是 iQvoc 自 2015 年以來沿用的一項**保守工程慣例**。

---

## 7. 綜合分析：這是一項什麼樣的設計

把上述線索並置，可以整理出 iQvoc 這項設計的定位：

```mermaid
graph TD
    Q["origin 不能數字開頭"] --> R1["身份：公開識別碼"]
    Q --> R2["雙重用途"]
    Q --> R3["政策而非格式限制"]
    R2 --> U1["URL slug<br/>(to_param + :origin 路由)"]
    R2 --> U2["Turtle prefixed name<br/>(IqRdf::Uri#to_s)"]
    R3 --> C1["RDF/XML 用完整 IRI，無限制"]
    R3 --> C2["Turtle 1.1 PN_LOCAL 允許數字開頭"]
```

| 判準 | iQvoc 的設計 | 證據 |
|---|---|---|
| origin 是否為公開識別碼 | 是 | `to_param` 回傳 origin；路由以 `:origin` 為參數[^iqvoc-concept-base][^iqvoc-concepts-routes] |
| 是否用於 RDF 主詞 | 是 | `build_rdf_subject` 以 origin 組 URI[^iqvoc-concept-skos-base] |
| 數字開頭是否為 RDF/XML 限制 | 否 | `rdf:about` 使用完整 IRI[^iqrdf-uri][^rdf-syntax-grammar] |
| 數字開頭是否為 Turtle 限制 | 否 | `PN_LOCAL` 允許 `[0-9]` 起頭[^turtle-spec] |
| 規則來源 | iQvoc 自訂政策 | 原始碼註解明言為「valid turtle compatible id (an url slug)」[^iqvoc-origin-commit] |

**結論：iQvoc 把 `origin` 設計成一個「同時能當 URL slug 與 Turtle prefixed name」的短識別碼，並以保守的 slug 風格規則（不得數字開頭、不得含特殊字元）來約束它。這條規則反映的是 iQvoc 的工程政策與自 2015 年沿用的慣例，而非 RDF/XML、Turtle 或 XML 任何格式的強制要求。**

---

## 8. 對外部資料集匯入的實務意涵

理解此設計後，即可解釋為何外部 SKOS 資料集會匯入失敗，並得出可行的因應方式：

- **匯入器是為 iQvoc 自身的往返（round-trip）設計的。** 匯出時產生 default namespace 下的 URI，匯入時預期把該 namespace 切掉還原成 `:origin`；它假設 origin 是「字母或底線開頭」的 slug 形狀[^iqvoc-importer][^iqvoc-origin-commit]。
- **外部資料集的數字 local name 會觸發 `Origin#valid?` 的第一條規則。** 即便把 `NAMESPACE` 設為該資料集的命名空間，使主詞被收斂成 `:013144`，仍會因「以數字開頭」而被 `has_valid_origin?` 擋下[^iqvoc-origin][^iqvoc-importer]。
- **可行因應：匯入前把 origin 重寫成字母／底線開頭的 slug**（例如 `:013144` → `:udc013144`），使其同時滿足 `CGI.escape(x) == x` 與不以數字開頭兩條規則。

---

## 9. 批判性反思與來源限制

為維持嚴謹，以下列出本報告的限制與需保留的觀點：

- **「政策」與「格式限制」必須區分。** 數字開頭在 RDF/XML（完整 IRI）與 Turtle 1.1（`PN_LOCAL`）中皆合法[^rdf-syntax-grammar][^turtle-spec]。因此這條規則應理解為「iQvoc 自訂的識別碼政策」，而非格式層級的要求。
- **原始碼為主要一手證據，但缺乏官方設計文件佐證。** 本報告的依據主要是 iQvoc 與 iq_rdf 的原始碼與提交記錄[^iqvoc-origin][^iqvoc-origin-commit][^iqrdf-uri]。2015 年的提交訊息僅有「implement origin validation」一句，未附動機說明；「產生 URL slug 與 Turtle 相容 ID」的動機來自該類別更早期的註解[^iqvoc-origin-commit]。
- **時效性。** iQvoc 為持續開發的專案，最近推送為 2026-11-25[^iqvoc-repo]。本報告陳述以主分支（`main`）於 2026-12-06 檢視的狀態為準。iq_rdf 的預設分支為 `master`[^iqrdf-repo]。
- **無法在本地執行驗證。** 本報告撰寫環境未安裝 Ruby 工具鏈，故所有序列化行為的分析均為原始碼靜態閱讀，並非實際執行輸出。
- **GitHub 星數的脈絡。** iQvoc 約 126 顆星、iq_rdf 約 1 顆星[^iqvoc-repo][^iqrdf-repo]，屬小眾專案；此領域僅存在低星專案，故仍納入報告。

---

## 參考文獻

[^skill]: FlySkyPie. (n.d.). *agent-zone-research* [Skill definition]. Retrieved 2026-12-06, from https://github.com/FlySkyPie/Mind-Palace/blob/main/.agents/skills/agent-zone-research/SKILL.md
[^iqvoc-repo]: innoQ Deutschland GmbH. (n.d.). *innoq/iqvoc* [Source code repository]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc
[^iqvoc-readme]: iQvoc. (n.d.). *iQvoc — A SKOS(-XL) Vocabulary Management System for the Semantic Web* [README]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/blob/main/README.md
[^iqvoc-origin]: iQvoc. (n.d.). *app/aides/origin.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/blob/main/app/aides/origin.rb
[^iqvoc-origin-commit]: Jansing, M. (2015, January 5). *implement origin validation* [Commit 68704f8]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/commit/68704f8518b0ac662133de39c94eb6f164662771
[^iqvoc-importer]: iQvoc. (n.d.). *app/aides/skos_importer.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/blob/main/app/aides/skos_importer.rb
[^iqvoc-rdfapi]: iQvoc. (n.d.). *app/aides/rdf_api.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/blob/main/app/aides/rdf_api.rb
[^iqvoc-concept-base]: iQvoc. (n.d.). *app/models/concept/base.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/blob/main/app/models/concept/base.rb
[^iqvoc-concept-skos-base]: iQvoc. (n.d.). *app/models/concept/skos/base.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/blob/main/app/models/concept/skos/base.rb
[^iqvoc-concepts-routes]: iQvoc. (n.d.). *config/routes.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/blob/main/config/routes.rb
[^iqvoc-versions-controller]: iQvoc. (n.d.). *app/controllers/concepts/versions_controller.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iqvoc/blob/main/app/controllers/concepts/versions_controller.rb
[^iqrdf-repo]: innoQ Deutschland GmbH. (n.d.). *innoq/iq_rdf* [Source code repository]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iq_rdf
[^iqrdf-uri]: iq_rdf. (n.d.). *lib/iq_rdf/uri.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iq_rdf/blob/master/lib/iq_rdf/uri.rb
[^iqrdf-document]: iq_rdf. (n.d.). *lib/iq_rdf/document.rb* [Source code]. GitHub. Retrieved 2026-12-06, from https://github.com/innoq/iq_rdf/blob/master/lib/iq_rdf/document.rb
[^rdf-syntax-grammar]: Gandon, F., & Schreiber, G. (Eds.). (2014, February 25). *RDF 1.1 XML Syntax*. W3C Recommendation. Retrieved 2026-12-06, from https://www.w3.org/TR/rdf-syntax-grammar/
[^turtle-spec]: Prud'hommeaux, E., & Carothers, G. (Eds.). (2014, February 25). *RDF 1.1 Turtle — Terse RDF Triple Language*. W3C Recommendation. Retrieved 2026-12-06, from https://www.w3.org/TR/turtle/
