# Open World Assumption（開放世界假設）是什麼？

## 摘要

開放世界假設（Open World Assumption, OWA）是一種處理知識不完整性的推理立場：當一個命題沒有被明確陳述，也無法從現有知識推導為真時，它的真假應被視為「未知」，而不是「假」；反過來說，封閉世界假設（Closed World Assumption, CWA）則把「沒有被記錄為真」直接當成「假」[^keet][^wikipedia-cwa]。OWA 是傳統一階邏輯與描述邏輯的預設查詢觀點，也是語意網（Semantic Web）、RDF 與 OWL 系列的基礎；CWA 則是關聯式資料庫、SQL 與 Prolog 等系統常見的預設[^reiter][^wikipedia-owl][^sequeda]。

```mermaid
flowchart LR
    A["知識庫中缺少命題 P"] --> B{"採哪種假設？"}
    B -- "開放世界 OWA" --> C["P 的真假未知<br/>不能推論為假"]
    B -- "封閉世界 CWA" --> D["預設 P 為假<br/>缺乏證明即否定"]
```

## 定義與形式直覺

C. Maria Keet 在《Encyclopedia of Systems Biology》中的定義是：

> “The Open World Assumption (OWA) is the assumption that what is not known to be true or false might be true, or absence of information is interpreted as *unknown* information, not as negative information.”[^keet]

這段定義包含兩個重點。第一，OWA 假設知識是不完整的，也就是「可能還有更多相關資訊尚未被提供」[^keet]。第二，資訊的缺席（absence of information）不能被當成否定資訊（negative information）；沒有記錄「某人對某藥物過敏」，並不等於「某人對該藥物不過敏」[^keet][^sequeda]。

在模型理論（model-theoretic）語意下，這種直覺可以寫得更精確：一個知識庫 \(KB\) 蘊含（entail）命題 \(P\)，若且唯若 \(P\) 在 \(KB\) 的所有模型中皆為真；若 \(P\) 未被蘊含，且 \(\neg P\) 也未被蘊含，表示存在 \(P\) 為真的模型，也存在 \(P\) 為假的模型，因此推理機只能回答「未知」[^wikipedia-dl]。換句話說，OWA 下的「未知」首先是認識論上的「目前知識不足以判定」，不必然主張世界上存在第三種真值[^wikipedia-dl][^keet]。

```mermaid
flowchart TD
    A["查詢命題 P"] --> B{"P 在 KB 的所有模型中皆為真？"}
    B -- "是" --> C["回答：P 為真"]
    B -- "否" --> D{"¬P 在 KB 的所有模型中皆為真？"}
    D -- "是" --> E["回答：P 為假"]
    D -- "否" --> F["回答：未知 unknown<br/>既不蘊含 P，也不蘊含 ¬P"]
```

## 與封閉世界假設（CWA）的對比

封閉世界假設的核心是：「目前不知道為真的命題，必須視為假」；OWA 則是「目前不知道為真的命題，只是未知」[^wikipedia-cwa][^sequeda]。兩者在知識完整性、否定、唯一名稱假設與典型系統上有系統性差異。

- **完整性假設**：CWA 假設知識庫是完整的，資料表已列出所有相關事實；OWA 假設知識庫可能不完整，未列出的資料仍可能存在[^wikipedia-cwa][^keet]。
- **否定的來源**：CWA 允許「無法證明 \(P\) 就推得 \(\neg P\)」，這在邏輯程式中常以「否定即失敗」（negation as failure）實現；OWA 要求負面事實必須被明確陳述，或由其他公理演繹出來，不能只因找不到證明就成立[^sep][^reiter]。
- **單調性（monotonicity）**：在 OWA 的模型理論蘊含下，增加新知識只會縮小可能模型的集合，不會讓原本在所有模型成立的結論失效；CWA 的預設否定則可能在新增事實後被推翻，因此具有非單調性[^reiter][^sep]。
- **唯一名稱假設（Unique Name Assumption, UNA）**：典型的 CWA 系統通常假設不同名稱指涉不同個體；OWA 系統預設不採 UNA，除非明確宣告兩個名稱不同，否則不同名稱仍可能指涉同一個體[^sequeda]。
- **典型系統**：關聯式資料庫、SQL 與 Prolog 採 CWA；OWL 家族、描述邏輯與語意網採 OWA[^wikipedia-owl][^sequeda]。

Juan Sequeda 用一個例子說明差異：已知「Juan 是美國公民」，詢問「Juan 是哥倫比亞公民嗎？」在 CWA 下答案為「否」，因為資料庫沒有記錄；在 OWA 下答案為「我不知道」[^sequeda]。若進一步加入「一個人只能是一個國家的公民」與「Juan 是哥倫比亞公民」，CWA 系統會因預設美國與哥倫比亞是不同國家而報錯；OWA 系統則會先推論「美國與哥倫比亞可能是同一個東西」，除非另外明確宣告兩者不同，才會偵測到矛盾[^sequeda]。

## 歷史脈絡：Reiter 1978 與否定即失敗

OWA 與 CWA 的對照，常追溯到 Raymond Reiter 1978 年在《Logic and Data Bases》中的論文 〈On Closed World Data Bases〉[^reiter]。Reiter 在摘要中寫道：

> “The open world assumption corresponds to the usual first order approach to query evaluation: Given a data base DB and a query Q, the only answers to Q are those which obtain from proofs of Q given DB as hypotheses. Under the closed world assumption, certain answers are admitted as a result of failure to find a proof. More specifically, if no proof of a positive ground literal exists, then the negation of that literal is assumed true.”[^reiter]

這段話把兩者的關係說得很清楚：OWA 並不是一套額外的「開放世界公理」，而是標準一階邏輯的查詢與推論觀點，只有被證明（或被蘊含）的答案才被接受；CWA 則是額外加入「找不到正面證明，就接受其否定」的推論規則[^reiter]。Reiter 也指出，CWA 在一般知識庫中可能導致不一致，但在 Horn 子句資料庫中不會發生；在 Horn 資料庫下，純否定子句不參與演繹檢索，而較像完整性約束[^reiter]。

邏輯程式設計中的「否定即失敗」是實現 CWA 的重要機制。史丹佛哲學百科（Stanford Encyclopedia of Philosophy）在討論非單調邏輯時說明，預設否定的特點是：對於 `not penguin` 這類預設否定述詞，其為假無須被正面建立，而是在缺乏相反證明的時候被假設成立[^sep]。換句話說，否定即失敗提供 CWA 的操作語意；在 OWA 下，這種「證明失敗即否定」的推論並不合法，推理者必須保持未知[^sep][^reiter]。

## 在語意網、OWL 與描述邏輯中的體現

語意網之所以採用 OWA，核心原因是網路上的資訊本質上不完整：沒有任何單一來源掌握所有事實，而且新資訊持續被發布[^sequeda]。因此，語意網的知識表示與推論不能把「目前沒查到」當成「世界上不存在」；否則從開放網路匯入的知識會不斷產生錯誤的否定結論[^sequeda]。

OWL（Web Ontology Language）家族明確採用開放世界假設。維基百科的 OWL 條目指出：

> “The languages in the OWL family use the open world assumption. Under the open world assumption, if a statement cannot be proven to be true with current knowledge, we cannot draw the conclusion that the statement is false.”[^wikipedia-owl]

OWL 2 的直接語意（Direct Semantics）與 \(\mathcal{SROIQ}\) 描述邏輯的模型理論語意相容[^w3c-owl2]。描述邏輯的知識庫通常分成 TBox（概念與角色關聯的術語公理）與 ABox（個體的斷言），推論採模型理論語意：只有當命題在所有模型中成立時才被蘊含[^wikipedia-dl]。這正是 OWA 的來源。也因此，在 OWL 中若沒有明確宣告兩個類別互斥（disjoint），推理機不會自行假設它們互斥；若沒有宣告某個體不屬於某個類別，也不會自動推論它不屬於該類別[^wikipedia-dl][^wikipedia-owl]。

這在查詢時會造成常見的直覺落差。假設知識庫只記錄「Alice 在 Acme 工作」，沒有任何關於 Alice 兄弟姊妹的敘述；OWL 推理機不會因此推論「Alice 沒有兄弟姊妹」，而是保持未知[^wikipedia-dl][^keet]。若業務需要得到明確的否定答案，就必須在模型中明確加入閉世界資訊，例如互斥公理、基數限制、補集類別，或明確的 `owl:differentFrom` 宣告[^sequeda][^wikipedia-dl]。

## 與關聯式資料庫的對比

關聯式資料庫、SQL 與 Prolog 採用封閉世界假設：資料表或程式被視為對查詢範圍的完整描述[^wikipedia-owl][^wikipedia-cwa]。史丹佛哲學百科以航班資料庫為例：旅客詢問是否有從 Oshkosh 到 Minsk 的直飛航班，資料庫查不到紀錄，客服回答「沒有直飛航班」；這個回答背後預設了「資料庫是完整的」，因此未列出就代表不存在[^sep]。

這種差異在醫療、法律與情報分析等場域特別重要。以醫療為例，病歷中沒有記錄某種過敏，不代表病人沒有該過敏；在 OWA 下這只是「未知」，若系統直接推論為「沒有過敏」可能造成危險[^sequeda]。相反地，在航空公司訂位或公司內部員工資料庫這類封閉、受控且被視為權威來源的系統中，CWA 能提供明確的是／否答案，符合交易與查詢需求[^sequeda]。

## 部分封閉世界假設（Partial Closed World Assumption, PCWA）

實務上，許多系統既不是完全開放，也不是完全封閉。部分封閉世界假設（Partial Closed World Assumption, PCWA）提供折衷方案：知識庫整體仍採 OWA，但可以透過「完整性宣告」（completeness assertions）指定某些部分屬於封閉世界，對那些部分啟用封閉世界推理[^wikipedia-cwa]。例如，來自公司內部權威資料庫的資料可以宣告為完整，而來自開放網路的資料維持開放；如此一來，查詢引擎既能處理不完整資訊，也能在必要範圍內回答「沒有紀錄即為不存在」[^wikipedia-cwa]。這種介於兩者之間的做法，常用於知識圖譜與異質資料整合場景[^wikipedia-cwa]。

## 常見誤解與實務意義

- **OWA 不等於「什麼都不知道」**：明確宣告的負面事實、互斥公理與其他推論仍然可以讓系統得出「為假」的結論；OWA 只是拒絕把「未記錄」自動當成「假」[^reiter][^keet]。
- **「未知」不必然是第三種真值**：在古典模型理論中，每個模型仍對命題給出真或假；OWA 所說的未知，是指目前知識庫不足以蘊含命題或它的否定，也就是推理者無法判定[^wikipedia-dl]。將 OWA 說成「所有未知都是 undefined」是一種方便的通俗說法，但需要區分本體論真值與認識論不確定性[^wikipedia-owl][^wikipedia-dl]。
- **對查詢結果的影響**：在 OWA 下，查詢「哪些人不是醫生？」若沒有明確的否定資訊或互斥宣告，通常得不到完整答案；空結果應解讀為「目前不知道」，而不是「沒有人不是醫生」[^wikipedia-owl][^wikipedia-dl]。
- **對系統設計的影響**：若業務規則需要「查無資料即視為否」，設計者應明確建立封閉世界機制，例如完整性宣告、局部 CWA 模組、互斥與基數約束，而不是期待 OWA 推理機自行做出封閉世界假設[^wikipedia-cwa][^sequeda]。
- **對 AI 助理的影響**：面對不完整知識，OWA 傾向回答「我目前沒有這方面的資訊」；CWA 傾向回答「不是」。在醫療、法律與安全關鍵場景中，前者通常較不會把「不知道」誤說成「沒有」[^sequeda]。

## 來源批判與限制

Reiter（1978）是 OWA／CWA 對照的原始文獻之一，本報告的定義與引文以其出版商頁面所載摘要為準[^reiter]。需注意不同二手來源對該章節頁碼的記載不一致：Springer 的章節頁面標示頁碼 55–76，而維基百科條目列出 119–140；這類差異可能來自不同版次、重印或編輯體例，引用時應以出版商中介資料為準[^reiter][^wikipedia-cwa]。

史丹佛哲學百科的「Non-monotonic Logic」條目對 CWA 與否定即失敗有權威說明，但該條目本身並未使用「open world assumption」這個詞；本報告僅用它支撐 CWA 與否定即失敗的敘述，不把它當成 OWA 的直接定義來源[^sep]。維基百科屬於可變動的三級來源，本報告僅用其整理概念與交叉核對，並在引用動態頁面時標示擷取日期；OWL 條目則使用固定版本連結[^wikipedia-owl][^wikipedia-cwa][^wikipedia-dl]。W3C 的 OWL 2 文件是標準層級的權威來源，但其官方頁面在本次檢索中無法直接取得，因此本報告僅採用可確認的 OWL 2 Overview 書目資料與其「Direct Semantics 對應 \(\mathcal{SROIQ}\) 描述邏輯」的敘述，未引用未能核實的 Primer 逐字引文[^w3c-owl2]。

## 結論

開放世界假設（OWA）的核心原則是「缺乏知識不等於虛假」：知識庫未陳述、也無法推導的命題，其真假保持未知[^keet]。它與封閉世界假設（CWA）形成對比：CWA 把未證明為真的命題視為假，常用於關聯式資料庫、SQL 與 Prolog；OWA 則是傳統一階邏輯與描述邏輯的預設，也是 OWL、RDF 與語意網的基礎[^reiter][^wikipedia-owl][^sequeda]。實務上，應依資料來源的完整性與業務風險選擇 OWA、CWA 或部分封閉世界假設（PCWA），而不是把「查不到」一律解讀為「不存在」[^wikipedia-cwa][^sequeda]。

[^keet]: Keet, C. M. (2013). Open world assumption. In W. Dubitzky, O. Wolkenhauer, K.-H. Cho, & H. Yokota (Eds.), *Encyclopedia of systems biology* (p. 1567). Springer. https://doi.org/10.1007/978-1-4419-9863-7_734
[^reiter]: Reiter, R. (1978). On closed world data bases. In H. Gallaire & J. Minker (Eds.), *Logic and data bases* (pp. 55–76). Plenum Press. https://doi.org/10.1007/978-1-4684-3384-5_3
[^sep]: Strasser, C., & Antonelli, G. A. (2024). Non-monotonic logic. *Stanford Encyclopedia of Philosophy*. https://plato.stanford.edu/entries/logic-nonmonotonic/
[^sequeda]: Sequeda, J. (2012-11-30). *Open world assumption vs. closed world assumption*. DATAVERSITY. https://www.dataversity.net/articles/introduction-to-open-world-assumption-vs-closed-world-assumption/
[^wikipedia-owl]: Web Ontology Language. (n.d.). In *Wikipedia*. https://en.wikipedia.org/w/index.php?title=Web_Ontology_Language&oldid=1387603497
[^wikipedia-cwa]: Closed-world assumption. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/Closed-world_assumption
[^wikipedia-dl]: Description logic. (n.d.). In *Wikipedia*. Retrieved 2026-12-23, from https://en.wikipedia.org/wiki/Description_logic
[^w3c-owl2]: W3C OWL Working Group. (2012-12-11). *OWL 2 Web Ontology Language: Document overview* (2nd ed.). W3C Recommendation. https://www.w3.org/TR/owl2-overview/
