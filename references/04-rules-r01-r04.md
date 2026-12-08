> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="c3"></a>
# **C3｜怎麼做｜Google Sheets 操作方法、能力與驗證規格**

##### **Rule／Case／Reference 分工**

| 類型 | 應保存的內容 |
| :---- | :---- |
| **Rule** | 已驗證後整理出的完整、可直接執行方法。只讀 Rule 就應能完成操作，不必先讀 Reference。 |
| **Case** | 單一具名情境的成功／失敗結果，用來說明 Rule 在特定情境中的實際結果與限制。 |
| **Reference** | Rule 形成過程中的多輪驗證、完整證據、詳細診斷與能力邊界。只在查證、重播、診斷或重新驗證時閱讀。 |

**使用邊界｜Rule 不得把必要操作步驟留到 Reference；一般操作只讀 Rule 即可。Reference 只用於查證、重播、診斷或重新驗證，不得成為第二套 Current 操作入口。**

定位：Google Sheets 操作方法、結果驗證與受控 Recovery；本套件為原方法的公開適配。

**第三大段｜核心編輯、API／Connector、格式與驗證證據**

本段改以實際閱讀與施工順序排列，以本套件規則識別為準。先讀 Rule 決定現在應如何操作。本套件不附私人 Case 或歷史 Trace；需要重新驗證時，使用當次已核准的 request、response、讀回資料與紀錄位置。必要的通用支援參考依明確路由閱讀，不另建立歷史證據入口。

## **快速判斷摘要**

先確認安全與授權 → 理解工作簿與欄位責任 → 選擇 Native／Connector 方法 → 以小範圍證據升級確認能力 → 執行 bounded write → 完成 Values／Cell Metadata／Structure Readback → 比對 Expected／Actual → 依 Failure Classification 決定繼續、停止、修復或復原。

**[C3](04-rules-r01-r04.md#c3) 閱讀入口**

依 [A1](00-navigation.md#a1) 與 B2 導航進入 [C3](04-rules-r01-r04.md#c3) 後，先讀 [C3.1-R01](04-rules-r01-r04.md#c3-1-r01) 的安全基線。只有需要 Workbook Discovery、欄位責任或大量／批次邊界時再讀 [C3.1-R02](04-rules-r01-r04.md#c3-1-r02)；只有涉及 Google Native Action、Connector 或雲端 Artifact 方法選擇時再讀 [C3.1-R03](04-rules-r01-r04.md#c3-1-r03)。其他任務依 [A1](00-navigation.md#a1) 直接進入對應 Rule。不得把 [C3](04-rules-r01-r04.md#c3) 當作整本手冊的第一入口，也不得因未讀不相關 Rule 而阻擋純唯讀或已明確分流的任務。

**導航｜進入 [C3](04-rules-r01-r04.md#c3) 後：安全基線讀 R01；Workbook Discovery／欄位責任／批次邊界依需要讀 R02；Native／Connector 方法依需要讀 R03；Request Evidence／Readback 讀 R04；updateCells 讀 R05；Batch／Atomicity 讀 R06；Structure／Row Group 讀 R07／R08；Current 能力一律讀 R11。**

<a id="c3-1"></a>
## **C3.1｜Rule｜操作規則**

<a id="c3-1-r01"></a>
### **C3.1-R01｜AI 執行安全基線**

任何 AI 在讀取或修改 Google Sheets 前，都必須先完成本章。即使儲存格可編輯、Connector 可呼叫或使用者說『直接處理』，仍不得跳過目標、範圍、授權與驗證。

<a id="c3-1-r01-01"></a>
##### **C3.1-R01.01｜執行前必須確認**

* Objective：主任務要解決什麼，不讓工具測試取代主任務。  
* Target：工作簿 ID／URL、分頁、範圍、欄位與 Environment。  
* Scope：允許讀取、允許修改與明確禁止的範圍。  
* Authority：Owner、Authorization、目前有效規格、Stop Point 與版本。  
* Data meaning：每列代表什麼、正式來源、公式／人工欄位、允許值與空值語意。  
* Method：預計使用的讀寫／結構方法及其已驗證能力範圍。  
* Verification：Expected、Readback、Guard、Acceptance 與 Recovery Source。

<a id="c3-1-r01-02"></a>
##### **C3.1-R01.02｜執行原則**

* 只做核准的 bounded read／write；不順手整理其他資料。  
* 未知欄位、Unknown 值、權限或規格衝突時停止，不自行推測。  
* 把資料值、公式、格式、驗證、保護與結構分成可獨立驗證的 Write Unit。  
* 每個 Write Unit 完成後立即 Readback；未驗證時標示 WRITTEN\_UNVERIFIED。  
* 部分失敗、錯位、額外變更或能力不明時停止下一批。  
* 重大結構缺口先建立 Observation／Proposal，不直接修改正式範本或通用規則。

<a id="c3-1-r01-03"></a>
##### **C3.1-R01.03｜AI 不得做的事**

* 因畫面看起來合理而忽略實際值、公式或結構 Readback。  
* 以單一專案經驗擴大成所有工作簿的通用規則。  
* 把 Blank、Unknown、Not Applicable、Pending 或 Unverifiable 混為同一值。  
* 未授權時自行補號、重編 ID、建立歷史事件或移除保護。  
* 工具失敗後連續切換未知方法，直到某個方法看似成功。

<a id="c3-1-r02"></a>
### **C3.1-R02｜工作簿探索、欄位責任與寫入規劃**

<a id="c3-1-r02-01"></a>
##### **C3.1-R02.01｜Workbook Discovery**

* 確認 Spreadsheet ID、檔案角色、Environment、版本與正式性。  
* 列出可見、隱藏、Source、View、Lookup、System 與 Archive 分頁。  
* 確認 Header Row、資料起始列、實際使用範圍與主鍵。  
* 盤點公式、ARRAYFORMULA、QUERY、資料驗證、保護、群組、Named Range 與跨分頁依賴。  
* 大型工作簿改用按分頁、關鍵字或 bounded range 分段讀取；搜尋只用於定位，正式判斷仍需讀具體範圍。

<a id="c3-1-r02-02"></a>
##### **C3.1-R02.02｜Sheet Map 與 Column Data Dictionary**

* 每張分頁記錄用途、每列粒度、Source／Derived、Owner、Writer、主要 Consumer 與寫入模式。  
* 每個欄位記錄 Logical Meaning、資料型態、允許值、空值語意、公式來源、覆寫政策與最低 Readback。  
* UNKNOWN 權限預設禁止寫入；FORMULA 不得用顯示值覆蓋；PROTECTED 不因技術可寫就視為已授權。  
* AI\_WRITABLE 仍須搭配範圍、Allowed Values、Authorization 與 Readback。

<a id="c3-1-r02-03"></a>
##### **C3.1-R02.03｜Allowed Value Dictionary**

* Canonical Value 與 Display Label 分離；Deprecated Alias 只辨識舊資料，不繼續新增。  
* Invalid Value 不靜默修正成最接近值；停止、隔離或交人工確認。  
* 日期定義資料型態、Time Zone、顯示格式與空值規則。  
* 未授權時不得建立正式 ID、重新編號或更改既有值集。

<a id="c3-1-r02-04"></a>
##### **C3.1-R02.04｜Write Unit 與批次邊界**

* 一次只處理一張分頁、一種責任、一段連續 bounded range。  
* 資料值、公式、格式、驗證、保護與結構分開執行。  
* 大量不同值先整理成明確二維矩陣，再使用已驗證的 bounded batch 方法。  
* Append 前讀取實際尾端、上一列、公式延伸、群組與 Filter 狀態。  
* 不得把模糊 used range、整張分頁或逐格 API 呼叫作為預設方案。

<a id="c3-1-r02-05"></a>
##### **C3.1-R02.05｜Capability 條件蒐集｜不在此判定 Current 能力**

本節只規定執行規劃時應蒐集的 Capability 條件：Environment、Tool／Connector、Method、Operation、Verified Scope、Evidence、Known Limits 與 Formal Use Status。不得在本節自行宣告目前可執行；唯一 Current 可行性判定入口為 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11)。

* 能力以 Environment＋Tool／Connector＋Method＋Operation＋Verified Scope 為單位。  
* 記錄 Last Verified Date、Evidence、Known Limits、Formal Use Status 與需要重新驗證的條件。  
* Sandbox 成功只支持對應 Sandbox 範圍，不自動核准 Production。  
* 新成功不自動擴大能力；新失敗可觸發降級、停止或重新驗證。

<a id="c3-1-r02-06"></a>
##### **C3.1-R02.06｜固定驗證流程**

Pre-read → Bounded Write → Immediate Readback → Expected／Actual → Guard → Evidence → Continue／Stop

* Readback 一次讀回完整 bounded range；涉及公式、格式、驗證或結構時增加 metadata／structure read。  
* 工具成功訊息不能取代 Actual State。  
* 驗證失敗時分類原因，不無限重送或猜測式換方法。  
* 完成回報包含實際修改、未修改邊界、Evidence、Remaining Gap 與 Stop Point。

<a id="c3-1-r02-07"></a>
##### **C3.1-R02.07｜CellData 讀取與 non-strict Validation 稽核**

需要判斷公式、顯示值、備註或下拉規則時，使用可回傳 CellData 的 bounded read；不得只以 plain value 取代必要 metadata。

依任務目的選擇最小 cell fields，例如 formattedValue、userEnteredValue、note、dataValidation，以及必要的公式或格式欄位；一次可讀取多個 bounded [A1](00-navigation.md#a1) Range，但每個 Range 都必須有明確用途與邊界。

資料驗證規則存在不代表目前值一定合法。若驗證為 non-strict，必須另外核對 Actual Value 是否屬於目前選項；發現 legacy value 時先建立盤點與 mapping，不得直接猜測或就近替換。

涉及寫入時，Pre-read 應同時確認本次需保留的公式、note、dataValidation 與必要相鄰識別欄位；Readback 依 [C3.1-R04](04-rules-r01-r04.md#c3-1-r04) 選擇對應證據層。

章節定位與保留邊界：本章承擔 Spreadsheet Safety／Execution Baseline，涵蓋 Workbook Discovery、Sheet Map、Column Data Dictionary、Allowed Values、bounded Write Unit、Write Planning、Payload Escalation、Connector Capability、Verification、Failure Classification、Evidence、Schema 對應與長期維護。歷史技術分類只說明原方法的證據範圍；本套件不提供私人原始紀錄，不可將其視為當前能力或 Production 授權。

**返回 [B2-A](01-general-assessment.md#b2-a)｜規劃完成且准入條件齊全：回 [B2-A.3-02](02-general-execution-and-recovery.md#b2-a-3-02) 選擇 Write Mode；仍缺目標、Owner、範圍或能力證據：回 [B2-A.2-03](01-general-assessment.md#b2-a-2-03)。**

<a id="c3-1-r03"></a>
### **C3.1-R03｜Google 雲端、Native Action 與 Connector 選擇**

要求 AI 操作 Google Drive 或 Google Sheets 時，任務必須清楚指定以 Google 雲端原生 Artifact 與可用 Connector／action 執行，不得未檢查能力就改成本機模擬，或直接宣稱無法操作。

<a id="c3-1-r03-01"></a>
##### **C3.1-R03.01｜任務發布必說資訊**

* 明確寫出：『請以 Google 雲端的方式執行動作。』  
* 指定 Folder／Artifact URL 或 ID、Environment 與可修改 Boundary。  
* 先寫主任務 Objective，再寫工具、測試與 Evidence 要求。  
* 要求執行前檢查可用 Google Drive／Workspace action。  
* 指定每次 Write 後的 Immediate Readback、Expected／Actual 與 Guard。  
* 要求 Native Behavior、Connector Error 與 Evidence Publication 分開記錄。  
* 證據不足時明確回覆目前不足，不提前定案。

<a id="c3-1-r03-02"></a>
##### **C3.1-R03.02｜最低執行順序**

1\. 確認 Artifact 身分、ID、檔案角色與 Target Boundary。

2\. 盤點可用 action 與實際參數 schema，再選擇方法。

3\. 優先使用可驗證的 native metadata、bounded read／write、range readback 與 structure operation。

4\. 需要測試檔時，在指定 Sandbox Folder 建立並保存實際 File／Spreadsheet／Sheet ID。

5\. Write 後以雲端 Actual State 驗證，不用工具成功訊息代替。

6\. Method 失敗時，分開判斷 Native Behavior、Connector Capability 與 Request Schema。

7\. 只有保存 error evidence 且確認可用 action 後，才說明目前能力限制。

<a id="c3-1-r03-03"></a>
##### **C3.1-R03.03｜Objective-first 與三軌分流**

* 主任務軌：完成使用者實際需要的資料／結構結果。  
* Connector 軌：驗證特定工具與 Method 的能力、參數與限制。  
* Evidence 軌：保存 request shape、Trace、Expected／Actual、Readback 與未驗證範圍。  
* Connector 研究不得無限吞掉主任務；必要時使用明確標記的 Controlled Fallback。

<a id="c3-1-r03-04"></a>
##### **C3.1-R03.04｜Controlled Fallback**

* CONNECTOR\_CREATED\_DATA：資料由 Connector 建立，可用於 Connector＋Native 證據。  
* TEST\_DATA\_CREATED\_MANUALLY：測試資料由人工建立，只能驗證後續 Native 行為。  
* STRUCTURE\_ONLY\_NATIVE\_TEST：只驗證群組、保護、凍結或其他結構，不宣稱資料寫入能力。  
* Fallback 必須標示來源與限制，不得把人工或本機結果誤報為 Connector 成功。

<a id="c3-1-r03-05"></a>
##### **C3.1-R03.05｜工具畫面與 Payload 證據**

* 聊天或工具畫面裁切不能證明實際 request 被截斷。  
* 要判斷 request shape，需保存可重播的 canonical request、成功／失敗 response 或等價 Trace。  
* 更大 Payload 未驗證時標示 NOT\_VERIFIED；不能直接推論不支援，也不能硬塞正式資料。  
* 每一個 Structural／Write Unit 仍須 bounded、Immediate Readback 與明確能力範圍。

<a id="c3-1-r03-06"></a>
##### **C3.1-R03.06｜Google 原生 Spreadsheet Copy Backup**

每個會修改既有 Spreadsheet 的操作任務，在首次 Sheet Mutation 前，必須使用 Google Drive 原生 copy action 複製整份 Spreadsheet；備份須保持 application/vnd.google-apps.spreadsheet，不得只轉成 XLSX 或只複製單一分頁。每個任務對每份既有 Spreadsheet 須有一份新的、已驗證的修改前備份。

先唯一定位本次指定任務資料夾 ID。在該資料夾內尋找名稱恰為 `old` 的直接子資料夾：唯一存在則沿用；不存在則建立；同名資料夾不只一個或任務資料夾不明時停止。讀回確認 `old` 的 parent ID 等於任務資料夾 ID。將備份放入此 `old`，並讀回確認備份 parent ID 等於 `old` ID。最低紀錄包含原 Artifact ID、任務資料夾 ID、`old` 資料夾 ID、備份 ID、名稱、MIME、URL、建立時間或批次時間，以及本次修改範圍；備份名稱應能辨識建立時間與修改目的。

原生 Backup 只證明修改前完整狀態可回查，不取代 bounded pre-read、Immediate Readback 或 Rollback 驗證。此備份是修改既有 Spreadsheet 的固定前置條件，不依風險豁免；風險判定仍決定是否需要額外 Candidate、Recovery Package 或更高層級驗證。同一對話中的新操作任務，須就當時工作簿狀態重新建立備份。

若 copy action 回傳成功，仍需重新開啟備份，核對來源對應、ID／URL、原生 MIME、`old` 的 parent ID 等於任務資料夾 ID、備份 parent ID 等於 `old` ID，以及必要的工作簿結構與內容。任一項無法確認、無法將副本置於 `old`，或 copy 結果為 UNKNOWN 時，先查實際狀態並停止 Sheet Mutation，不得盲目重播 copy。

**Backup Action Replay Guard｜當任務已限定備份數量，且第一次 copy action 已成功建立符合授權的 Backup Artifact 並取得可追蹤 Backup ID 後，該備份建立動作即視為已完成。後續流程應轉入該 Backup Artifact 的 metadata／identity／placement／content readback 與驗證，不得因驗證、重試、重新進場或流程切換再次執行 copy action。若任務要求 exactly ONE backup，第一次成功建立後，同一 Task Unit 不得再次建立第二份 Backup，除非既有 Backup 已證明無效且取得新的明確授權或 Recovery 決策。工具成功後仍重播 backup creation 屬 action-state control failure，不得解讀為 Backup 驗證程序的一部分。**

<a id="c3-1-r04"></a>
### **C3.1-R04｜Request Evidence、Readback 與完成判定**

當 AI 需要判斷某個 Google Sheets action 是否真的以預期 request shape 執行，不能只依聊天畫面、工具摘要或 UI 外觀。應把請求證據、資料結果與結構結果分開保存。

<a id="c3-1-r04-01"></a>
##### **C3.1-R04.01｜最低 Readback 分級**

| 級別 | 最低讀回範圍 | 適用情況 |
| :---- | :---- | :---- |
| RB1 | 已寫入儲存格 | 低風險、單一值且不涉及識別或公式 |
| RB2 | 已寫入儲存格＋主鍵／主要識別欄 | 一般列更新 |
| RB3 | 完整目標列或完整新增紀錄 | 新增列、Append、涉及多欄一致性 |
| RB4 | 完整目標列＋前後鄰近識別／邊界 | 插入、排序風險、範圍定位可能偏移 |
| RB5 | 工作簿／分頁結構與關鍵設定 | 新增分頁、欄位、群組、驗證、保護、公式或大量結構變更 |

* RB1：只讀回本次寫入儲存格；適用低風險、完全獨立且容易重做的修改。  
* RB2：寫入值＋主鍵／重要識別欄位；適用一般限定欄位更新。  
* RB3：完整新列或完整受影響記錄；適用新增列、事件或正式清單。  
* RB4：完整記錄＋前後 Boundary Guard；適用排序、篩選、列插入或可能誤列的更新。  
* RB5：工作簿／分頁結構完整性；適用分頁、欄位、公式範圍、群組、驗證或保護變更。

使用方式：先依變更風險與影響範圍選最低等級；同一任務同時符合多個等級時採最高等級。RB1～RB5 只定義最低讀回範圍，不取代 Expected／Actual、Guard、Acceptance 或 Recovery。

<a id="c3-1-r04-01-01"></a>
###### **C3.1-R04.01.01｜Update／Create／Structure 最低 Readback 共通規則**

Update｜讀回本次核准欄位、formal PK／必要識別欄位與 Boundary Guard；PK hit count 必須等於 1，且不得出現 boundary drift。

Create｜讀回完整新列／新物件、正式 PK／FK、必填與 Allowed Values，以及相鄰邊界；不得覆蓋既有資料或形成重複身分。

Structure｜讀回 Before／After structure metadata、實際 affected scope、相鄰結構與必要 Native／UI evidence；不得只用 Values Readback 或工具成功訊息判定完成。

共通停止｜Result Unknown、Partial State、unexpected mutation、PK hit count ≠ 1、boundary drift 或必要 metadata 不可得時，立即停止並轉 [B2-A.4](02-general-execution-and-recovery.md#b2-a-4)；本節不取代 RB1～RB5、Atomicity、Recovery 或既有完整驗證規則。

<a id="c3-1-r04-02"></a>
##### **C3.1-R04.02｜三種證據層**

* Request Evidence：可重播或可查核的 action、method、主要參數、Target Identity、bounded range 與 field mask。  
* Data Evidence：儲存格值、公式、資料型態與 Expected／Actual Readback。  
* Structure Evidence：sheetId、dimension group、凍結、保護、條件格式、Named Range 或其他結構 metadata。

**套用邊界：R04 主體適用所有 Google Sheets 操作；以下 Row Group 內容只是把 Evidence、Readback 與完成判定套用到 R08 的專用範例，不得把 Row Group 欄位當成其他操作的通用必填欄位。Row Group 證據與測試矩陣由當次任務依本章及 [C3.1-R08](06-rules-r07-r08.md#c3-1-r08) 保存。**

<a id="c3-1-r04-03"></a>
##### **C3.1-R04.03｜R08 專用套用例｜Row Group 狀態流程**

1\. 建立前讀取既有群組、列範圍、depth、collapsed 與相鄰群組。

2\. 執行單一 bounded group operation，不把資料寫入與結構建立混成同一未知步驟。

3\. 立即讀回 startIndex、endIndex、depth、collapsed 與 parent／相鄰關係。

4\. 跨 Session 再讀一次，確認不是暫時 UI 狀態或快取。

5\. 若新增群組與相鄰群組自動合併，記錄為 Native Behavior，不誤判成 Connector 寫錯。

6\. 無法唯一定位群組或範圍時停止，不再疊加新的結構操作。

<a id="c3-1-r04-04"></a>
##### **C3.1-R04.04｜工具畫面裁切的限制**

* 畫面只顯示部分參數，不代表實際 request 被截斷。  
* 工具摘要中的成功字樣，不代表每個 request 已依預期 schema 執行。  
* 要主張 request shape，至少需要 canonical request、Trace、完整 response 或可等價重播的證據。  
* 證據不足時標示 REQUEST\_NOT\_VERIFIED，不推論為支援或不支援。

<a id="c3-1-r04-05"></a>
##### **C3.1-R04.05｜R08 專用套用例｜Group Readback 最低欄位**

* spreadsheet\_id、sheetId、dimension、startIndex、endIndex。  
* depth、collapsed、parent／nested 關係。  
* 操作前群組清單、操作後群組清單與預期差異。  
* 對應資料列的主鍵、row\_type 或其他可重建結構的欄位。  
* Last Verified Date、Environment、Method 與 Evidence。

<a id="c3-1-r04-06"></a>
##### **C3.1-R04.06｜R08 專用套用例｜Gap 插入測試**

* 在兩個既有群組之間插入未群組列，確認它是否保持 Gap。  
* 在 Gap 中建立新群組，確認是否形成獨立群組、被合併或改變 depth。  
* 測試 Insert／Append 後新列是否落入正確群組範圍。  
* 測試 Sort、Filter、Move、Delete 後群組 metadata 與資料身分是否仍一致。  
* 若 Native Behavior 會自動合併相鄰同深度群組，設計上應保留必要 Gap 或改用其他呈現方式。

<a id="c3-1-r04-07"></a>
##### **C3.1-R04.07｜R08 專用套用例｜Row Group 完成條件**

* UI 可見結果與 Structure Readback 一致。  
* 群組範圍可由資料 ID 與規則重建，不只依列號。  
* 跨 Session、複製／轉換與常用操作後仍符合 Acceptance。  
* Repair 程序已測試；無法修復時有停止與降級方案。  
* 只有單次 Sandbox 建立成功，不足以標示 Production Approved。

高風險結構與顯示功能應同時保留機器可讀 metadata 與人類可見結果。UI 與 API 任一方缺失時，只能標示部分驗證。

<a id="c3-1-r04-08"></a>
##### **C3.1-R04.08｜R08 專用套用例｜Metadata 證據**

* 使用穩定 Artifact／Sheet Identity，不以分頁顯示順序或暫時列號作唯一定位。  
* 記錄 operation type、request shape、target range、field mask 與 returned metadata。  
* 以 Behavior ID 或等價測試編號連結測試目的、Expected、Actual、Evidence 與結論。  
* 最終 Metadata 應能證明結構物件存在、範圍正確、狀態正確且跨 Session 可讀。

<a id="c3-1-r04-09"></a>
##### **C3.1-R04.09｜R08 專用套用例｜UI 證據**

* 確認使用者可看到的收合、凍結、格式、驗證或保護行為符合預期。  
* UI 截圖只證明當下可見結果，不證明內部 request、完整範圍或跨 Session 狀態。  
* 不同帳號、權限、瀏覽器或裝置可能呈現不同；必要時記錄測試環境。  
* UI 顯示正確但 API metadata 不符時，不得標示完整通過。

Row Group 的成功不能只以畫面上出現收合符號判定。應驗證實際群組範圍、深度、相鄰關係、跨 Session 保留及後續插入行為。

<a id="c3-1-r04-10"></a>
##### **C3.1-R04.10｜R08 專用套用例｜雙軌狀態**

* VERIFIED\_UI\_AND\_API：人類可見結果與機器 metadata 均通過。  
* UI\_ONLY：畫面符合，但缺少或無法讀取 API／metadata 證據。  
* API\_ONLY：metadata 正確，但未驗證實際使用者介面與互動。  
* CONFLICT：UI 與 API 結果不一致，必須停止並調查。  
* NOT\_VERIFIED：尚未完成任何可重現證據。

<a id="c3-1-r04-11"></a>
##### **C3.1-R04.11｜Cell Metadata Readback**

Readback 內容應依變更類型選擇。除 Actual Value 外，涉及公式時同時確認 userEnteredValue 中的公式與 formattedValue／計算結果；涉及資料控制時確認 note、dataValidation、Protection 或其他必要 metadata。

fields 只讀取本次驗證需要的屬性，但不得因縮小 response 而漏掉 Acceptance 所需證據。值正確而公式、note、Validation 或 Protection 遺失，仍屬驗證失敗。

<a id="c3-1-r04-12"></a>
##### **C3.1-R04.12｜Canonical Source 修改後的 Dependency Readback**

若本次修改的 Source 被 Queue、Dashboard、Summary、Generated View 或其他 Projection 使用，Readback 不得只停在 Source Range；應依已知依賴讀回代表性的下游公式結果、計數、排序或顯示狀態。

Dependency Readback 只需覆蓋與本次修改有直接關聯的代表性結果，不等於每次掃描整本工作簿；若依賴關係不明，先回 R02 完成探索，不得以表面顯示正常代替依賴驗證。

<a id="c3-1-r04-13"></a>
##### **C3.1-R04.13｜Unexpected Change Check**

完成判定前，除 Expected／Actual 外，還要核對授權範圍外是否出現未預期變更。最低檢查依任務風險包含：未授權值、公式、note、dataValidation、Protection、分頁／結構，以及任務明列禁止修改的 Sheet、Range、ID 或人工欄位。

Unexpected Change Check 必須同時記錄已確認未修改的邊界；若出現 extra mutation、metadata loss、下游異常或無法取得足夠證據，停止並轉 [B2-A.4](02-general-execution-and-recovery.md#b2-a-4)，不得以主要 Target 已正確為由宣告完成。

**返回 [B2-A](01-general-assessment.md#b2-a)｜Write Unit 驗證完成：回 [B2-A.3-04.04](02-general-execution-and-recovery.md#b2-a-3-04-04)；若正在修復異常，完成後回 [B2-A.4-02](02-general-execution-and-recovery.md#b2-a-4-02)。**
