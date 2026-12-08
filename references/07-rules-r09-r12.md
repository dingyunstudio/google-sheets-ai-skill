> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="c3-1-r09"></a>
### **C3.1-R09｜進度條、條件格式與無障礙呈現**

定位：本章定義資料值、條件格式、進度呈現與無障礙的現行 Rule；具體進度條欄位、公式、參數與示例集中於 [C3.3-RF01](08-reference-progress-display-profile.md#c3-3-rf01)。本章中的短例子只用於說明 Rule，不取代 RF01。

資料值與顯示方式必須分離。顏色、Icon、燈號、框線與條件格式可以協助閱讀，但不得改變 Canonical Value，也不能成為唯一辨識方式。

<a id="c3-1-r09-01"></a>
##### **C3.1-R09.01｜核心原則**

* 正式文字值必須始終可見或可取得；顏色失效、黑白列印或色覺差異時仍可辨識。  
* 同一 Canonical Value 在不同分頁與 View 應引用一致的 Display Metadata，不各自發明樣式。  
* 顯示文字、語意 Token、Color Token 與實際 HEX／RGB 分層管理。  
* 更換主題、顏色或呈現元件不得修改儲存值。  
* Priority、Status、Risk、Verification、Capability、Authorization 等不同概念不得只因顏色相似而混用。

<a id="c3-1-r09-02"></a>
##### **C3.1-R09.02｜Display Metadata 最低欄位**

* Display Family、Canonical Value、中文／英文顯示文字。  
* Semantic Token、Color／Style Token、排序順序。  
* 建議文字、底色、邊框、Icon 或標籤。  
* 黑白／色弱 Fallback、Tooltip／說明文字與適用 View。  
* Owner、版本、生效日期與被取代樣式。

<a id="c3-1-r09-03"></a>
##### **C3.1-R09.03｜Google Sheets 實作**

* 條件格式依正式值判斷，不依人工填色反推狀態。  
* 規則範圍使用 bounded range 或可驗證的動態範圍。  
* 同一欄位避免多條互相覆蓋而無優先順序的規則。  
* 公式、自訂公式與相對／絕對引用需在 Candidate 驗證。  
* 文字值、條件格式、實際顯示及規則範圍都需 Readback／結構驗證。

<a id="c3-1-r09-04"></a>
##### **C3.1-R09.04｜停止條件**

* 顯示規則會覆蓋、隱藏或取代正式資料值。  
* 只有顏色，沒有文字或非顏色辨識方式。  
* 不同分頁對同一值使用衝突樣式，且沒有核准的 Metadata。  
* 條件格式範圍、公式或優先順序無法確認。

燈號與 Icon 都只是可選呈現。Google Sheets 可使用文字、底色、文字色、框線、條件格式、標籤或組合方式；選擇依使用情境、列印、可存取性與維護成本決定。

<a id="c3-1-r09-05"></a>
##### **C3.1-R09.05｜選擇原則**

* 日常表格優先保留清楚文字值，再以樣式輔助。  
* 高密度 Dashboard 可增加 Icon 或條狀呈現，但需保留文字或數值。  
* 黑白列印、匯出 PDF、手機與窄視窗情境都要可辨識。  
* 不得因某平台不支援 Icon 或條件格式，就改變正式值。  
* 顯示規則變更屬 Presentation Change；若不改資料意思，可與資料結構變更分開驗證。

<a id="c3-1-r09-06"></a>
##### **C3.1-R09.06｜驗證清單**

* Canonical Value 未改變。  
* 文字、顏色、Icon／標籤與條件格式符合 Display Metadata。  
* 色弱與黑白模式仍可辨識。  
* 排序、篩選與公式仍依正式值運作，不依顏色。  
* 複製分頁、匯出或重新載入後呈現仍可接受。

<a id="c3-1-r09-07"></a>
##### **C3.1-R09.07｜Display Value 與 Canonical Value 分離**

顯示文字可以包含雙語標籤、說明、圖示或其他可讀性資訊，但公式、排序、篩選、Validation 與條件格式所依賴的 Canonical Value 必須保持穩定且可唯一辨識。Display 調整不得在缺少 Mapping、Readback 與下游驗證時改變正式語意。

過渡期間若同一欄位同時存在舊 Canonical Value 與含顯示標籤的新值，可使用可驗證的相容方法維持下游運作；方法必須能處理合法舊值、新值、空白、無匹配與錯誤情境。Google Sheets 可使用字串判斷或擷取公式作為實作例，但函數名稱不構成本 Rule 的唯一方法。

若相容方法需要從 Display Value 辨識穩定 Token，必須先確認 delimiter、Token grammar、大小寫、空白、空值、無匹配值與錯誤處理；不得只因字串外觀相似就推定為 Canonical Value。

若既有下游公式或條件格式可透過小型、可回讀的相容層維持，不必為了 Display 調整一次重寫所有下游規則；相容層仍需標明來源、範圍、停止條件與後續移除或維護方式。

<a id="c3-1-r09-08"></a>
##### **C3.1-R09.08｜Projection Formula Compatibility**

Projection Formula 屬衍生顯示、彙整、排序或篩選邏輯，不取代來源分頁的 Canonical Source。修改來源值或公式後，必須同時驗證公式文字、輸出範圍、列數、排序、空白處理與代表性結果。Google Sheets 可使用 QUERY、FILTER、SORT、INDEX 或其他等價公式實作。

Spill Formula 或整欄公式只能由核准的 anchor cell 管理；不得在其輸出範圍逐格寫入，也不得因局部顯示異常直接覆蓋衍生結果。若輸出被既有值阻擋、截斷或產生錯位，先保存現況並確認阻擋來源。Google Sheets 可使用 ARRAYFORMULA 或其他等價方式實作。

Projection 若以狀態、風險、日期或優先順序決定輸出，Readback 除顯示值外，還需核對來源條件、排序鍵、最新／唯一紀錄規則及空結果情境；不得只因第一列看起來正確就宣告整體公式正常。

<a id="c3-1-r09-08a"></a>
##### **C3.1-R09.08A｜Resolved Entity／Split-Source Projection Integrity**

Projection correctness 必須分成兩層驗證：Resolved Identity Correctness 與 Detail Binding Correctness。能用 stable key 找到正確 entity，不代表投射已正確；若名稱、狀態、階段、進度、摘要、下一步、停止點或其他 detail 綁到錯誤 semantic field、錯誤 row 或另一來源，即屬 Split-Source／Mis-Bound Projection defect。

Stable-key Projection｜先以 durable semantic key、Canonical ID 或已核准 composite key resolve entity；physical row、display order、group position、目前 column letter／range 都不得當成 durable identity。公式 mutation 前必須 fresh-read「semantic field → current physical location」mapping，不得沿用記憶中的舊欄位字母或舊 range。

Same-Entity Detail Binding｜Resolve entity once，所有 projected detail fields 必須綁定同一 source\_type \+ source\_id 所解析出的同一 canonical entity。若 polymorphic formula 只有單一 source branch 有 defect，且其他 branches 可證明 semantic-equivalent，優先 bounded repair 該 branch；不得因一支錯位就重寫所有 branches。

Formula \+ Effective-value Readback｜修正後至少同時驗證 formula logic、source key、resolved identity、各 projected semantic values、blank/error behavior、fallback precedence 與 representative downstream output。公式文字正確但 effective value 錯、或結果看似正確但 formula 被靜態值取代，都不能判定完成。

Snapshot／Live Separation｜historical fixed snapshot fields 與 current derived live projection 必須維持可辨識的 physical／semantic separation。不得用 live projection 回寫或改寫 historical evidence；也不得把 historical snapshot 當成 current canonical source。

Row-local Capacity Boundary｜若 projection 依 row-local prefilled formulas 運作，必須明確記錄 formula-ready start／end 與 next unprovisioned row。空白列已有 dormant formula 只證明該已配置範圍可用，不代表未來新增列會自動延伸公式；超出 capacity 前必須另做 provisioning／revalidation。

Fallback Precedence｜複合 projected field 若有 primary／fallback source，必須明定 precedence，並至少測 primary populated、primary blank \+ fallback populated、兩者 blank/error 等代表案例；不得由顯示結果反推未記錄的 precedence。

Capability／Evidence Ceiling｜單一 workbook、單一 layout、單一 formula family 或少量 runtime samples 的成功，只支持其已驗證 Environment／Method／Operation／Scope。不得外推到不同 workbook／column layout／semantic schema、cross-workbook mapping、不同 lookup engine、1:N aggregation、concurrency、automatic capacity extension 或其他未直接驗證情境；Current 可行性仍回 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) fresh gate。

通用責任邊界｜workbook live facts 由該 workbook 的 Current artifact 持有；workbook semantic Expected 由其 usage/spec owner 持有；本 Skill 只持有可重用的 Google Sheets HOW。特定工作簿的 physical columns、range、formula 與 business semantics 只能作該情境的證據，不得提升成跨工作簿 universal rule。

導航｜Current Capability：[C3.1-R11](07-rules-r09-r12.md#c3-1-r11)；Projection 的 Expected、實際欄位與證據由當次工作簿的規格及讀回資料提供。

<a id="c3-1-r09-09"></a>
##### **C3.1-R09.09｜Stable Token Compatibility**

當 Display Value 與下游判斷格式不同時，可使用可驗證的方法辨識或抽取 Stable Token，讓既有公式、排序、篩選或條件格式繼續依 Canonical Value 運作。Google Sheets 可使用 REGEXMATCH、REGEXEXTRACT 或其他等價字串方法作為實作例。

Stable Token 相容方法必須有固定輸入格式、無匹配與錯誤處理，並透過代表性值及下游結果 Readback 驗證。若 Token 無法唯一辨識、可能誤取自由文字或掩蓋非法值，停止並回到 Canonical Value Mapping。

<a id="c3-1-r09-10"></a>
##### **C3.1-R09.10｜Textual Presentation**

文字進度條、狀態燈號、符號與 Dashboard 視覺條都屬 Presentation；必須同時保留百分比、Completed／Total、正式狀態文字或其他可直接閱讀的資訊。Google Sheets 可使用 REPT、ROUND、TEXT 或其他等價公式實作，但方塊、顏色與圖示不得作為唯一數值或狀態來源。

人工輸入欄與公式顯示欄應分離：使用者修改正式輸入欄，公式欄只呈現衍生結果。來源人工進度為空白時，輸出應依已核准規則保持空白或顯示明確 Unknown／Not Available，不得自行補成 0%；分母為 0、資料缺漏或來源 Projection stale 時，必須有可辨識的 fallback。

公式顯示欄可搭配 Header Note、Warning-only Protection 或其他提示，說明正式輸入位置與資料來源。WRAP／CLIP、欄寬與字型可能影響 Presentation；完成後需確認文字、符號、百分比與空白狀態在主要 View、匯出及窄視窗中仍可辨識。

<a id="c3-1-r09-11"></a>
##### **C3.1-R09.11｜Conditional Formatting Compatibility**

Display Value 調整後，若既有條件格式仍可依 Stable Token 或其他可驗證條件運作，可使用低風險相容方法維持既有規則；不得在尚未驗證 request shape、規則順序、套用範圍與優先關係時，直接刪除或大量重建既有條件格式。

以下任一情況停止：Display Value 無法唯一映射至 Canonical Value；Stable Token 相容方法可能誤判自由文字；Projection 輸出列數、排序或 spill 範圍不一致；人工欄與公式欄責任不明；Presentation 與正式數值不一致；相容方法會隱藏資料錯誤或造成下游判斷歧義。

### **進度條與完成比例設定**

* 正式資料來源：Completed Task Count、Total Task Count、Progress Percentage。  
* 文字呈現保留完成數、總數與百分比。  
* 視覺條可使用 Google Sheets SPARKLINE bar 或等價公式。  
* 視覺條只屬 View／Formula Presentation，不是 Canonical Source，不得取代 Task Status。  
* 黑白列印、顏色失效或公式未載入時，仍必須看得到 Completed／Total 與百分比文字。  
* 若進度條公式或來源 projection stale，Dashboard 顯示 warning，不直接改來源資料。

**返回 [B2-A](01-general-assessment.md#b2-a)｜呈現操作完成後回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04) 驗證；若顯示需求會建立新正式來源，轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="c3-1-r10"></a>
### **C3.1-R10｜Payload 與證據升級**

使用來由：Payload Escalation 是在 Method、Request Shape、資料型態或 Environment 尚未被充分驗證時，用來限制測試風險與逐級建立證據的流程；不是所有日常任務都必須從單格重新測到大型範圍。若相同 Environment、Method、Shape、資料型態與範圍已有有效 Capability Evidence，可在已核准範圍內執行；任一主要條件改變時，才退回較小範圍重新驗證。每次只增加一個主要變因，Sandbox 的升級結果不會自動取得 Production 授權。

只有前述 Rule 都無法提供已驗證的操作方式，或目前工作超出既有 Capability Evidence 時，才可進入 Payload Escalation。不得因單一 Rule 不適用，即直接啟動 Payload Escalation。

<a id="c3-1-r10-01"></a>
##### **C3.1-R10.01｜Payload Escalation 正式階梯（Level 0～6）**

* Level 0｜Metadata Read：只確認 Target Identity、目前狀態、範圍與可用 Method，不執行寫入。  
* Level 1｜Single Cell／Single Structure Object：只增加一個最小寫入或單一結構物件。  
* Level 2｜Single Row／Small Bounded Range：同一責任、連續且可完整 Readback 的單列或小範圍。  
* Level 3｜Small Multi-row：同一資料型態、同一責任的小型多列範圍。  
* Level 4｜Multi-block／Mixed：多區塊或 mixed request；每個子 request 必須已個別通過較低級別。  
* Level 5｜Candidate Scale：接近正式規模的 Candidate／Sandbox 壓力測試，不等於 Production 授權。  
* Level 6｜Production Approved：具名 Production Target 已另有明確 Authority、Recovery、Acceptance 與 Formal Execution Authorization；不得由 Level 5 自動取得。

<a id="c3-1-r10-02"></a>
##### **C3.1-R10.02｜每級增加的主要變因與禁止外推**

* Metadata → Level 1：第一次加入最小寫入；Target、Data Type、Method 與 Readback 必須固定。  
* Level 1 → Level 2：只增加 bounded range／single-row 維度，不同資料責任不得混入。  
* Level 2 → Level 3：只增加 row count；資料型態、欄位責任與 Request Shape 必須相同。  
* Level 3 → Level 4：只在每個子 request 已個別驗證後組合 multi-block／mixed request；需整體 Readback 與 Repair 邊界。  
* Level 4 → Level 5：只增加 Candidate 規模；仍不得推論 Production、配額、逾時或其他 Environment。  
* Level 5 → Level 6：不是技術自動升級；必須另取得 Production Authority、Recovery、Acceptance、Last Verified Date 與 Evidence ID。

<a id="c3-1-r10-03"></a>
##### **C3.1-R10.03｜每級通過條件**

* Request Shape 可查核。  
* Expected／Actual 完整比對。  
* Data、Cell Metadata、Structure 中所需證據層已讀回。  
* Boundary／Identity／Count Guard 通過。  
* 失敗情境與 Recovery 可重現。  
* 沒有把未測範圍寫成已支援。

<a id="c3-1-r10-04"></a>
##### **C3.1-R10.04｜需要重新驗證的條件**

* Connector、API、action schema 或工具版本改變。  
* Environment、帳號、權限或工作簿類型改變。  
* 資料型態、規模、request shape、field mask 或 mixed request 組合改變。  
* Google Sheets 原生行為、轉檔方式或 UI 有重大變更。  
* 既有證據無法重播、Artifact 已失效或結果與目前實測衝突。

**返回 [B2-A](01-general-assessment.md#b2-a)｜能力已達本次核准範圍：回 [B2-A.2-03](01-general-assessment.md#b2-a-2-03) 或 [B2-A.3-03](02-general-execution-and-recovery.md#b2-a-3-03)；任一級未通過即停止，不進下一級。**

<a id="c3-1-r11"></a>
### **C3.1-R11｜Current Capability Gate｜目前可行操作判定**

判定方式：先確認 R02.05 所列條件是否完整，再查 Current Capability Matrix。只有目前任務的 Environment、Method、Operation、Verified Scope、Readback 與 Formal Use Status 全部相符，才可判定可行；缺任一條件時不得由歷史成功或相近案例補推。

本章不是歷史成功案例彙整，而是每次執行前必查的現行操作 Rule。只有 Current Capability Matrix 中的 Environment、Tool／Connector、Method、Operation、Request Shape、Data Type、Verified Scope、Readback 與 Formal Use Status 同時符合目前任務，才能在該範圍內操作。較早 Evidence 可保留於 Case／Reference，但不得另行建立第二份 Current 結論。

**CURRENT GATE WARNING｜矩陣中 Last Verified Date 或 Evidence ID 為 NOT\_RECORDED 的列，不得直接判定為 Current Capability。Technical Evidence Status 只表示歷史技術證據；Formal Execution Authorization 必須另行符合目前 Target、Environment、Method、Scope 與授權。**

**CURRENT GATE STATUS｜截至本版，矩陣中零列具備完整 Current Revalidation。所有列的 Last Verified Date 均為 NOT\_RECORDED，且 Evidence ID／Trace ID 尚未完整落地；因此本矩陣只能提供判定格式與歷史技術證據摘要，不得直接放行任何寫入、結構變更或 Production 操作。每次任務必須依當次 Environment、Tool／Connector、Method、Request Shape、Data Type、Scope、Readback 與 Authority 重新驗證。零列通過只阻止寫入、結構變更及 Production 操作；經 B2 准入允許的 bounded read-only discovery 可依 R01／R02 執行，但不得擴大讀取範圍，也不得由唯讀結果推導寫入授權。**

下列矩陣保留原方法的歷史技術分類與限制，沒有新增公開版實測結果；Technical Evidence Status 與 Formal Execution Authorization 欄的原始分類不代表本套件使用者已取得當次操作授權。

<a id="c3-1-r11-01"></a>
##### **C3.1-R11.01｜Capability Identity**

| Capability ID | Environment | Tool／Connector | Method |
| :---- | :---- | :---- | :---- |
| GS-WRITE-01 | Sandbox | Google\_Drive.batch\_update\_spreadsheet | updateCells |
| GS-BATCH-02 | Sandbox | Google\_Drive.batch\_update\_spreadsheet | batchUpdate with multiple updateCells |
| GS-ATOMIC-01 | Sandbox | Google Sheets batchUpdate | validation-failure observation |
| GS-STRUCT-01 | Named Sandbox | Google\_Drive.batch\_update\_spreadsheet／Google Sheets metadata readback | per-operation Structure Operation |
| GS-GROUP-01 | Sandbox | Google Sheets native Row Group operation／metadata readback | Row Group／Native Structure |
| GS-CLOUD-01 | Task-specific Google Workspace Artifact | currently available Google Workspace action | Native／Connector three-track execution |

<a id="c3-1-r11-01-02"></a>
##### **C3.1-R11.01.02｜Identity Scope／Shape**

| Capability ID | Operation | Request Shape | Data Type | Verified Scope |
| :---- | :---- | :---- | :---- | :---- |
| GS-WRITE-01 | bounded matrix write | single updateCells；bounded GridRange；rows\[\].values\[\].userEnteredValue；fields="userEnteredValue" | plain-text stringValue | 7×4／28 cells complete success at test time |
| GS-BATCH-02 | multi-request bounded write | multiple Canonical updateCells requests；each request has its own bounded range／start and fields | tested plain-text／mixed validated cells within preserved cases | only tested request count、shape、data type and batchUpdate contract |
| GS-ATOMIC-01 | batch validation rejection | one valid request plus one invalid-sheetId request in the same batch | request／structure validation scenario | all-or-nothing observed only for the preserved Google validation failure |
| GS-STRUCT-01 | Freeze／Validation／Conditional Format／Insert／Group and other named operations | operation-specific bounded request and field mask | Structure Metadata／Cell Metadata | only named Sandbox、request shape and scope |
| GS-GROUP-01 | Row Group native behavior | operation-specific add／update dimension group plus Structure Readback | Row Group metadata | partial evidence for adjacency merge、Gap、Nested and cross-session readback |
| GS-CLOUD-01 | cloud Artifact operation selection | task-specific action schema | task-specific | named Artifact and currently available action |

<a id="c3-1-r11-02"></a>
##### **C3.1-R11.02｜Capability Governance**

| Capability ID | Readback Class | Known Limits | Technical Evidence Status | Formal Execution Authorization |
| :---- | :---- | :---- | :---- | :---- |
| GS-WRITE-01 | L1 Values＋必要 L2 | 4×7 same cell count had partial; no shape-independent limit | VERIFIED\_WITH\_LIMITS | SANDBOX\_ALLOWED；PRODUCTION\_NOT\_APPROVED |
| GS-BATCH-02 | per-request validation＋overall Readback | arbitrary mixed batch not approved | VERIFIED\_WITH\_LIMITS | SANDBOX\_ONLY |
| GS-ATOMIC-01 | Pre-read＋failure response＋Immediate Readback | does not cover network interruption、external tool or non-atomic action | OBSERVED\_WITH\_LIMITS | EVIDENCE\_ONLY |
| GS-STRUCT-01 | L2 Cell Metadata or L3 Structure Readback | UI／API evidence separated; per-operation limits apply | SANDBOX\_VERIFIED\_WITH\_LIMITS | PRODUCTION\_REQUIRES\_PER\_OPERATION\_APPROVAL |
| GS-GROUP-01 | Structure Metadata＋cross-session＋Repair | Group cannot replace ID／data responsibility | PARTIALLY\_VERIFIED | OPTIONAL\_PATTERN；SANDBOX\_ONLY\_UNTIL\_REVALIDATED |
| GS-CLOUD-01 | cloud Actual State after each Write | action availability and permission are task-specific | CURRENT\_RULE；ACTION\_CAPABILITY\_TASK\_SPECIFIC | TASK\_SPECIFIC\_AUTHORIZATION\_REQUIRED |

<a id="c3-1-r11-02-02"></a>
##### **C3.1-R11.02.02｜Evidence／Revalidation Record**

| Capability ID | Last Verified Date | Evidence Source | Evidence ID／Trace ID | Revalidation Trigger | Superseded By |
| :---- | :---- | :---- | :---- | :---- | :---- |
| GS-WRITE-01 | NOT\_RECORDED | 私人歷史證據未隨公開版提供 | NOT\_RECORDED | Environment／Tool／Shape／Type／Scale changes | NONE\_RECORDED |
| GS-BATCH-02 | NOT\_RECORDED | 私人歷史證據未隨公開版提供 | NOT\_RECORDED | request count／shape／data type／combination changes | NONE\_RECORDED |
| GS-ATOMIC-01 | NOT\_RECORDED | 私人歷史證據未隨公開版提供 | NOT\_RECORDED | error class／tool／network path changes | NONE\_RECORDED |
| GS-STRUCT-01 | NOT\_RECORDED | 私人歷史證據未隨公開版提供 | NOT\_RECORDED | operation／scope／Native Behavior／tool changes | NONE\_RECORDED |
| GS-GROUP-01 | NOT\_RECORDED | 私人歷史證據未隨公開版提供 | NOT\_RECORDED | layout／depth／Gap／UI／API changes | NONE\_RECORDED |
| GS-CLOUD-01 | NOT\_RECORDED | 私人歷史證據未隨公開版提供 | NOT\_RECORDED | action availability／permission／tool version changes | NONE\_RECORDED |

* 矩陣最低欄位：Capability ID、Environment、Tool／Connector、Method、Operation、Request Shape、Data Type、Verified Scope、Readback Class、Known Limits、Technical Evidence Status、Formal Execution Authorization、Last Verified Date、Evidence Source、Evidence ID／Trace ID、Revalidation Trigger、Superseded By。  
* 更新規則：新證據不能直接擴大能力範圍；若 Environment、工具版本、Request Shape、資料型態、權限或 Native Behavior 改變，需重新驗證。舊記錄以 Superseded By 指向本矩陣的目前列。

<a id="c3-1-r11-03"></a>
##### **C3.1-R11.03｜Conditional Formatting Capability Boundary**

條件格式的讀取、建立、更新、刪除與重排必須分別判定 Current Capability；能讀取既有規則，不代表能安全更新既有規則。Google Sheets API 理論支援某個 request，也不能取代目前 Connector、Runtime、Request Shape 與 Readback 的實測證據。

<a id="c3-1-r11-03-01"></a>
##### **C3.1-R11.03.01｜Read／Create／Update 分離**

Capability Record 必須明確標示 Operation 是讀取規則、建立新規則、更新既有規則、刪除規則或調整規則順序，並保存實際 request shape、規則索引／ID、套用範圍、優先順序、條件與格式內容。不得由其中一項成功推定其他操作可用。

<a id="c3-1-r11-03-02"></a>
##### **C3.1-R11.03.02｜Candidate／小範圍驗證**

複雜 Conditional Formatting request 在正式工作簿使用前，應先於具名 Candidate、Sandbox 或明確核准的小範圍驗證 Connector schema、request hierarchy、規則定位、優先順序與完整 Readback。測試成功只證明該 Environment、Method、Request Shape、規模與 Readback 組合，不得擴大為所有條件格式操作皆可用。

<a id="c3-1-r11-03-03"></a>
##### **C3.1-R11.03.03｜停止與低風險替代**

以下任一情況停止正式更新：Connector 無法解析 request；既有規則索引、範圍或優先順序不能唯一確認；只能讀取但不能完整回讀更新結果；更新可能刪除、覆蓋或重排未授權規則；Current Capability Record 不完整。若資料正規化或可回讀的公式相容方法能維持既有顯示，應優先評估較低風險方案，不得為追求視覺一致而強行重建全部規則。

**返回 [B2-A](01-general-assessment.md#b2-a)｜找到符合 Environment／Method／Scope 的可用能力：回 [B2-A.2-03](01-general-assessment.md#b2-a-2-03)；只有歷史 Evidence 或 Production 未核准：不得施工。**

<a id="c3-1-r12"></a>
### **C3.1-R12｜Bounded Find／Replace Value Normalization｜有界精確值正規化**

Find／Replace 適合把已完成 Mapping 的 legacy value 批次轉為 Canonical Value；它不是一般自由文字編輯，也不得用來替代需要語意判斷、人工確認或逐列決策的資料修正。正式使用前必須先確認 Target、Scope、Old → New Mapping、Expected Count、Readback、Dependency 與 Stop Condition。

<a id="c3-1-r12-01"></a>
##### **C3.1-R12.01｜適用範圍與禁止事項**

適用於 Enum Rename、Canonical Value Migration、固定代碼正規化、雙語 Display Value 對齊與其他可逐值唯一映射的資料。不得用於自由文字、描述欄、可能有多重語意的內容、未知歷史值或任何需要 AI 猜測的欄位。若同一舊值可能對應多個新值，停止並回到 R02／B2 重新確認。

<a id="c3-1-r12-02"></a>
##### **C3.1-R12.02｜Scope 與 Target Identity**

每個 request 必須使用唯一且有界的 scope，例如明確 GridRange、單一 sheetId 或經核准的範圍；不得同時混用多種 scope，也不得在未核准時使用 allSheets 或無邊界全域替換。Target 至少包含 spreadsheet\_id、sheetId／sheet name、row／column boundary 與授權欄位。

<a id="c3-1-r12-03"></a>
##### **C3.1-R12.03｜Exact Match 與 Mapping**

正式正規化預設採完整儲存格精確比對。大小寫差異、前後空白、合法空白、Unknown、Not Applicable 與已是 Canonical 的值，必須在 Mapping 中明確定義；不得以 substring 或未驗證的 regex replace 擴大命中範圍。Old → New Mapping 必須一對一且可重播。

<a id="c3-1-r12-04"></a>
##### **C3.1-R12.04｜Pre-read 與保留邊界**

執行前重新 bounded pre-read，盤點 legacy value、預期命中數、Validation 選項、公式、Note、Protection、Format 與下游依賴。Find／Replace 只核准修改 value；不得因值正規化而刪除或重建 Note、Data Validation、Protection、Conditional Formatting、公式或整張資料表。

<a id="c3-1-r12-05"></a>
##### **C3.1-R12.05｜Request、Batch 與 Readback**

每個 request 保存 Old Value、New Value、scope、match mode、Expected Count 與實際結果。多組 Mapping 可依 R06 合批，但後一組依賴前一組 Actual 時必須拆批。完成後回讀轉換後值、未授權值、Note、Validation、公式與必要格式，並依 R04 驗證代表性 Projection／Dashboard／Summary。Connector success 或 replacement count 不能取代 Actual Readback。

<a id="c3-1-r12-06"></a>
##### **C3.1-R12.06｜停止、修復與復原**

以下任一情況立即停止：Mapping 不唯一；實際命中數與預期不符；scope 無法限制；出現未列入 Mapping 的 legacy value；Note、Validation、公式、Protection 或格式遺失；下游結果異常；或 Connector 只回傳成功但無法取得足夠 Readback。修復只處理未完成或錯誤範圍，不得整批盲目重送；需要回復時依既有 Backup／Recovery Source 執行並重新驗證。

導航｜前置盤點與欄位責任：[C3.1-R02](04-rules-r01-r04.md#c3-1-r02)；批次與部分成功：[C3.1-R06](05-rules-r05-r06.md#c3-1-r06)；Readback 與 Unexpected Change Check：[C3.1-R04](04-rules-r01-r04.md#c3-1-r04)；顯示值與 Canonical Value：[C3.1-R09](07-rules-r09-r12.md#c3-1-r09)；Current Capability：[C3.1-R11](07-rules-r09-r12.md#c3-1-r11)。

返回 [B2-A](01-general-assessment.md#b2-a)／[B2-B](03-multi-sheet-and-structure.md#b2-b)｜一般 bounded value normalization 完成後回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；若屬 Migration、跨欄位 Mapping 或大量資料轉換，回 [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5)／[B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) 完成 Reconciliation、停止或復原判定。
