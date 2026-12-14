> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="c3-1-r07"></a>
### **C3.1-R07｜Structure Operations 必要輸入、Metadata 與 Readback**

結構操作的驗證方式與一般值寫入不同。每一類 operation 都應記錄最小 request、必要 metadata、UI 驗證、Readback、Repair 與已知限制。

<a id="c3-1-r07-01"></a>
##### **C3.1-R07.01｜Structure Operation 必要輸入與 Readback 矩陣**

| 操作類型 | 執行前必須取得 | 操作後必須記錄／Readback | 停止條件 |
| :---- | :---- | :---- | :---- |
| **分頁 add／delete／update／duplicate／copy** | Spreadsheet／sheetId、名稱、index、gridProperties、允許變更範圍 | sheetId、title、index、hidden、gridProperties、分頁數與相鄰順序 | 分頁身分不明、引用未盤點、會破壞公式或外部連結 |
| **凍結列欄** | sheetId、frozenRowCount／frozenColumnCount、Before State | 實際 frozenRowCount／frozenColumnCount 與 UI 對照 | 影響資料起始列或主要操作區 |
| **Row Group** | dimension、startIndex、endIndex、預期 depth／parent／Gap | range、depth、collapsed、parent、相鄰合併與跨 Session 狀態 | 無法唯一定位、越界、Gap 或父子關係不符；共通 Structure Operation 規則讀 R07；Row Group 詳細操作讀 R08 |
| **格式 repeatCell／updateBorders** | bounded range、field mask、預期 userEnteredFormat／border | 格式 metadata、range、優先順序與 UI | 覆蓋資料語意、範圍不明或與條件格式衝突 |
| **條件格式** | rule index、ranges、condition、format、優先順序 | 實際 index、ranges、condition、format 與顯示結果 | 規則互相覆蓋、只靠顏色辨識或 range 不可驗證 |
| **資料驗證** | range、criteria、values、strict／showCustomUi、Null／Invalid 規則 | validation metadata、允許值與實際輸入行為 | 允許值或公式來源不明、錯誤值被靜默接受 |
| **Protected Range** | range、editors、warningOnly、Owner／Authority | 保護範圍、editor、warningOnly 與實際阻擋結果 | 未授權改權限、保護對象不明或無 Recovery Source |
| **Named Range** | name、range、既有名稱與公式／驗證引用 | 實際 name、range、引用公式與衝突 | 名稱衝突、依賴未盤點或改名後無法確認引用 |
| **Merge／Unmerge** | 精確 range、Before Values、資料保留策略 | 實際 merge range、保留值與後續寫入限制 | 多值可能遺失、range 不明或破壞排序／篩選／機器讀取 |

<a id="c3-1-r07-02"></a>
##### **C3.1-R07.02｜所有結構操作共通 Evidence Record**

* Operation、Canonical Request、Target Identity、Before State。  
* Expected、Actual、API／Metadata Readback、必要的 UI Verification。  
* Native Constraint、Connector Error、Known Limits。  
* Repair／Rollback、Evidence、Last Verified Date 與 Formal Use Status。

**使用方式｜先在矩陣找到操作類型並取得必要輸入，完成後填入共通 Evidence Record。只有畫面成功、沒有 Metadata Readback 或沒有 Before State 時，不得判定完成。**

<a id="c3-1-r07-03"></a>
##### **C3.1-R07.03｜停止條件**

* 無法讀回結構 metadata，只有畫面看似成功。  
* 操作改變未授權範圍、相鄰群組、公式引用或他人權限。  
* Connector 與 Google Native 行為無法區分。  
* 沒有 Before State、Recovery Source 或受控 Repair 方法。

<a id="c3-1-r07-04"></a>
##### **C3.1-R07.04｜Protected Range ID Live Resolution**

Protected Range ID 不是永久穩定常數；歷史 Event Result、舊 Trace 或先前文件中的 ID 只能作歷史證據，不得直接當成 Current ID。

update／delete 前必須取得 live protected-range inventory，並以目前 range、description、editors／permissions 與 Target identity 唯一解析目標；inventory 不可得或無法唯一匹配時，STOP，不得猜測 ID。

stale ID request 若被 atomic reject，先 bounded reread live inventory、Target 與 Guard，確認零 mutation，再決定是否重建 request、改用 Current ID 或停止。不得 blind retry。

單次 stale ID atomic reject 只證明該次驗證錯誤的結果；不得外推所有 Protection update／delete、網路錯誤、逾時或執行期失敗皆具相同 Atomicity。

<a id="c3-1-r07-05"></a>
##### **C3.1-R07.05｜Cell Note 的責任與保留**

Header／Instruction Note 可說明欄位來源、是否可直接修改、應回哪個分頁操作、顏色意義，以及人工欄與公式欄的責任。Data Quality Note 可標示矛盾、缺口或待人工判斷事項。

Note 是輔助說明與審查提示，不是正式狀態、Canonical Value 或授權來源。不確定的任務值可保留原值並加 Note，但不得以 Note 取代正式資料修正。

任何值、公式、格式或結構更新若涵蓋已有 Note 的儲存格，Pre-read 與 Readback 應確認 Note 是否需保留；未授權的 Note 遺失或覆寫視為 extra mutation。

<a id="c3-1-r07-06"></a>
##### **C3.1-R07.06｜Warning-only Protection**

公式欄、Generated View 或應提醒一般使用者不要直接輸入、但仍需由管理者維護的範圍，可使用 warning-only Protection。warning-only 只提供編輯警告，不等於完全禁止修改。

建立或更新前需確認目標 range、description、warningOnly 狀態及既有 Protection inventory；不得把提醒式保護誤判為權限封鎖，也不得因已有 warning-only 就省略公式與內容 Readback。

完成後需讀回 live protected-range metadata，確認範圍、模式與其他保護區未改變；若 Target 無法唯一解析或 Protection metadata 不可讀，依 R07.03 停止。

<a id="c3-1-r07-07"></a>
##### **C3.1-R07.07｜Formatting 與 View Operation 的 bounded 原則**

WRAP、CLIP、水平／垂直對齊、文字粗體、欄寬、Auto Resize、Border、Freeze、Basic Filter 與 Row Banding 均屬會改變使用者閱讀或操作結果的明確 operation，必須限定目標 sheetId、dimension 或 GridRange。

長文字欄可使用 WRAP；固定欄寬且不應溢出的顯示內容可使用 CLIP。ID、狀態、日期或百分比可依需求置中，長文字可靠左／靠上；這些為設計選擇，需由任務或現有樣式決定，不得無差別套用整表。

Auto Resize 應限制在實際使用的列／欄或核准區段，避免空白區被批量調整。Freeze、Filter 與 Banding 會影響整體檢視或使用方式，需在寫入前確認現有狀態與相鄰結構。

格式或 View 操作完成後，至少驗證目標範圍、必要 effectiveFormat／sheet properties／filter／banding metadata，以及值、公式、Note、Validation、Protection 未被非預期修改。

<a id="c3-1-r08"></a>
### **C3.1-R08｜Row Group 與 Native Structure**

具有父子或章節閱讀結構的資料，可以優先評估 Google Sheets Row Group；但 Group 是導航與呈現 Metadata，不得取代主鍵、欄位、正式關聯或資料責任。

<a id="c3-1-r08-01"></a>
##### **C3.1-R08.01｜適用情境**

* 人類需要展開／收合的章節型資料，例如主項目與其明細、執行批次或封存事件。  
* 列順序與父子結構穩定，且 Group 能明顯改善閱讀。  
* 即使 Group 遺失，仍可依 ID、row\_type、排序與規則重建。

<a id="c3-1-r08-02"></a>
##### **C3.1-R08.02｜不建議優先使用**

* Registry、Link、System、Evidence 等主要依賴排序、篩選、QUERY、完整掃描與機器讀取的平面資料。  
* 需要頻繁 Sort／Filter／Move Row，卻沒有可靠 Structure Readback 與 Repair 的分頁。  
* 只為視覺整齊而建立大量群組，實際可讀性不足以抵銷維護成本。

<a id="c3-1-r08-03"></a>
##### **C3.1-R08.03｜Capability Validation**

* 單一單層 Group 的建立、展開、收合與 metadata readback。  
* 在 Group 內 Append／Insert，確認新增列仍位於正確範圍。  
* Nested Group 的深度、父子關係與跨 Session 讀回。  
* Sort、Filter、Move、Delete、Protected Range 與批次寫入後的完整性。  
* Copy／Duplicate、XLSX ↔ Google Native 轉換後的保留度。  
* 故意破壞 Group 後，依 ID 與排序規則受控重建。  
* 大量 Group 的效能、操作成本與可維護性。

<a id="c3-1-r08-04"></a>
##### **C3.1-R08.04｜Row Group 標準操作順序**

1\. 讀取既有 Group metadata：sheetId、dimension、startIndex、endIndex、depth、collapsed、parent 與相鄰群組。  
2\. 確認 bounded range、目標列的主鍵／row\_type／排序規則，以及前後相鄰關係；無法唯一定位時停止。  
3\. 只執行單一結構操作；資料寫入、插列、Group 建立／調整與格式變更分成不同 Write Unit。  
4\. 操作後立即 Readback，讀回實際 startIndex、endIndex、depth、collapsed、parent、相鄰群組與受影響列範圍。  
5\. 驗證 Gap、巢狀深度、父子關係與相鄰群組是否符合 Expected；Google Native 自動合併相鄰群組時，記錄為 Native Behavior。  
6\. 跨 Session 再讀一次，確認結構不是暫時 UI 狀態、快取或只在目前畫面成立。  
7\. 判定結果：PASS＝範圍、深度、父子、Gap 與跨 Session 均符合；STOP＝無法唯一定位、越界或 metadata 不可讀；REPAIR＝可依主鍵、row\_type、排序與 Manifest 受控重建。

**Expected-State Guard｜若正式 Task 明確要求 Group expanded／collapsed，執行前必須把 Expected state 明文化：expanded → `collapsed = false`；collapsed → `collapsed = true`。畫面「看起來有展開／收合」或口語「把它收起來」不得作完整 verification evidence；Before 仍依第 1 步讀取同一 Group 的 sheetId、dimension、startIndex、endIndex、depth、collapsed、parent 與必要相鄰 Group metadata。**

**Collapsed Presentation Reconciliation Guard｜在 structural insertion／mutation 影響 intended Native Group，且 Expected state 應維持 collapsed 時，`collapsed = true` 僅能證明 Group metadata，不能單獨證明所有 member rows 已呈現正確 collapsed／hidden presentation。結構操作後不得沿用 mutation 前的 row number、boundary 或 runtime coordinates；必須依序執行 `FRESH-BIND → REASSERT COLLAPSED → FRESH-READ TOPOLOGY → VERIFY MEMBER VISIBILITY`：FRESH-BIND 重新取得 current group boundary、depth、affected member rows、runtime coordinates 與 collapsed state；REASSERT COLLAPSED 只以合規 Native Group mechanics 重新宣告 intended group collapsed state，不得以 manual row hide、rebuild group 或 arbitrary re-depth 替代；FRESH-READ TOPOLOGY 在 mutation／reassert 後重新讀 current boundaries、depth、collapsed state 與 affected member range，不得只相信 mutation response 或舊 snapshot；VERIFY MEMBER VISIBILITY 最後獨立驗證 actual member rows 的 effective visibility／collapsed presentation。metadata PASS ≠ presentation PASS；若 collapsed \= true 但 member visibility 仍 mixed，依 Warning／Ambiguous State Guard STOP，不得自行升級為 manual hide、rebuild group、arbitrary re-depth 或其他未授權 workaround。**

**Evidence Boundary｜原方法曾在特定受控測試與復原情境觀察到 Native Group metadata 與 member visibility 不一致，並在該範圍驗證上述 reconciliation sequence；此方法使用前仍須依當次 Environment／Method／Scope 驗證。不得推論所有 insert row 都會破壞 Group、所有 structural insertion 都會產生 mixed visibility、所有 Group 問題都必須 reassert collapse，也不得把 expand → collapse 當成預設、必要或唯一 recovery。**

**Single-operation Boundary｜若本次 Write Unit 只調整 expanded／collapsed state，只能修改該 state；不得同時 add／delete Group、改 Group range、改 depth、搬移 Rows、寫入資料、改 formula／validation／protection，或做其他未授權 structure change。**

**Warning／Ambiguous State Guard｜若 Connector、API、UI 或執行介面出現 warning、confirmation requirement、unsupported／unknown behavior、ambiguous result、無法確認 write 是否實際成立，或無法取得 collapsed readback，Execution 必須 STOP 並保存現場；不得盲目 retry、重送相同 write、自行切換未授權方法、要求使用者手動略過 warning 作正式 evidence，亦不得因畫面看似收合／展開就宣稱 PASS。**

**操作邊界｜本章規定 Row Group 的執行與驗收條件。需要具體 Request、一般 metadata 未回傳 rowGroups、或需辨識列可見性時，讀 [Row Group 操作與結構讀回](13-operational-structure-and-row-groups.md#missing-row-groups)。Gap、Native Matrix 或 UI／Metadata 對照仍依本章與 [C3.1-R04](04-rules-r01-r04.md#c3-1-r04) 建立當次證據。**

<a id="c3-1-r08-05"></a>
##### **C3.1-R08.05｜Manifest 與 Acceptance**

* 記錄 sheetId、dimension、startIndex、endIndex、depth、collapsed 與 parent。  
* 結構操作與資料寫入分成不同 Write Unit，各自 Readback。  
* 無法穩定讀回範圍／深度、頻繁錯群、轉檔破壞或無法修復時，停止升級。  
* 未通過 Capability、Readback、Manifest、Repair 與日常操作驗證前，不得把 Group 設為強制驗收條件。

##### **Expand／collapse Acceptance Guard｜正式 Task 明確要求 expanded／collapsed state 時，PASS 至少要求 Actual `collapsed` \= Expected，且 sheetId、dimension、startIndex、endIndex、depth、parent relationship 不變，非 target neighboring Group 無非預期改變；Task 要求 cross-session verification 時，跨 Session readback 仍須一致。**

##### **Verification Level｜若只能證明 Group structure／range／depth 等 metadata 正確，但無法證明正式要求的 expanded／collapsed state，不得報完整 Group UX PASS；標示 state UNVERIFIABLE 或 Remaining Gap 並回 Planning，不另創 canonical Task Status。**

##### **Authorization Boundary｜本章 mechanics rule 不等於 live workbook authorization；即使本章說明如何 expand／collapse，仍須由本次任務契約明確授權 target workbook／sheet／group／Write Unit，未授權不得執行。**

<a id="c3-1-r08-06"></a>
##### **C3.1-R08.06｜Native-first 邊界**

* Row Group、Protected Range、Filter View、Named Range 等原生能力應進入設計與測試。  
* 原生功能先在 Candidate／Sandbox 驗證，不直接套用正式資料。  
* Connector 不穩定時可保留人工設定或 Build Overlay，但需誠實標示。  
* 不得為追求原生功能破壞 Readback、批次寫入、可還原與範本複製能力。

**返回 [B2-A](01-general-assessment.md#b2-a)｜可選呈現或已核准小範圍操作：回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；涉及長期 Sheet／Manifest／Migration：轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

### 必要操作參考

R08.04 的 Before、After、實際 member visibility 與跨 Session 持久性分開驗收，缺必要 Before 首次 mutation 前 STOP。查 [RF08 Before／After](13-operational-structure-and-row-groups.md#rf08-before-after-acceptance)；不得以寫 probe 或同批 rowGroups 代替上述其他層證據。
