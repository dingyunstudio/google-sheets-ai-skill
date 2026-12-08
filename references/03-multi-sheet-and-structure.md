> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="b2-b"></a>
# **B2-B｜怎麼做多分頁編輯｜跨表傳送、結構操作與失敗修復**

定位｜本區只處理一份 Google Sheets 內有多張分頁時，如何辨識目標、跨分頁讀寫、建立或修改結構、分批傳送資料、Readback、診斷失敗與復原。它不負責規劃某個工作簿的業務流程，也不說明使用者應在何時到哪一張分頁填什麼資料；那應由該工作簿自己的使用說明承接。

<a id="b2-b-0"></a>
## **B2-B.0｜多分頁／結構操作總導航**

<a id="b2-b-0-01"></a>
### **B2-B.0-01｜任務 → 正式入口**

| 目前要做什麼 | 先讀 | 再讀／執行 | 完成後 |
| :---- | :---- | :---- | :---- |
| **單一分頁、限定欄位更新** | [B2-A](01-general-assessment.md#b2-a) | [C3.1-R02](04-rules-r01-r04.md#c3-1-r02)／R05 | 回 [B2-A](01-general-assessment.md#b2-a) 完成判定 |
| **跨兩張以上分頁傳送資料** | [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2) → [B2-B.4](03-multi-sheet-and-structure.md#b2-b-4) | [C3.1-R02](04-rules-r01-r04.md#c3-1-r02)／R04／R05 | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| **新增分頁、欄位或結構** | [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2) → [B2-B.3](03-multi-sheet-and-structure.md#b2-b-3) | [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)；Row Group 另讀 R08 | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| **批次搬移／Migration** | [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2) → [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5) | [C3.1-R04](04-rules-r01-r04.md#c3-1-r04)／R06／R07 | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| **Payload／Connector／API 失敗** | 先查該 Method 的具名 Rule，再查 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) | 證據不足或 schema 未驗證時查 [C3.1-R10](07-rules-r09-r12.md#c3-1-r10)；需要完整重播證據時查本次任務的核准紀錄 | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| **工作簿業務流程、版本治理或使用者操作說明** | 不在本手冊主線 | 查該工作簿正式規格／使用說明 | 回到具體 Google Sheets 操作後再用本手冊 |

**使用邊界｜[C3](04-rules-r01-r04.md#c3) 提供實際 Request、Payload、Metadata 與 Readback 方法；[B2-B](03-multi-sheet-and-structure.md#b2-b) 負責多分頁任務的操作順序與停止條件。**

複合操作導航｜本次若使用 updateCells，結構路徑之外仍須讀 [R05](05-rules-r05-r06.md#c3-1-r05)；若在同一次 batch\_update\_spreadsheet 送出多個 requests，仍須讀 [R06](05-rules-r05-r06.md#c3-1-r06)。兩者同時適用時均須讀取；各操作的 Readback 與 Current Capability 依 [R04](04-rules-r01-r04.md#c3-1-r04)／[R11](07-rules-r09-r12.md#c3-1-r11) 判定。

<a id="b2-b-1"></a>
## **B2-B.1｜先判斷是單頁操作還是多分頁／結構操作**

<a id="b2-b-1-01"></a>
### **B2-B.1-01｜任務分流**

| 任務特徵 | 判定 | 去向 |
| :---- | :---- | :---- |
| **只改一張分頁的既有欄位、既有公式模式或新增列** | 一般操作 | [B2-A](01-general-assessment.md#b2-a) → [C3](04-rules-r01-r04.md#c3) |
| **同一批資料需從來源分頁讀取並寫入另一分頁** | 跨分頁操作 | [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2)／4 |
| **新增／刪除分頁、欄位、Named Range、Validation、Protection、Group、Merge 或 Freeze** | 結構操作 | [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2)／3 |
| **舊結構搬到新結構、需 Mapping、批次與 Reconciliation** | Migration | [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5) |
| **任務只說『重新規劃整本工作簿』或『設計業務流程』** | 超出本手冊 | 轉工作簿規格／使用說明 |

**停止條件｜無法說明來源分頁、目標分頁、資料責任、預期結果或是否會改變結構時，不開始寫入。**

<a id="b2-b-2"></a>
## **B2-B.2｜辨識目標分頁、來源與可寫資料**

<a id="b2-b-2-01"></a>
### **B2-B.2-01｜多分頁操作最低身分資料**

* 開始前至少取得：Spreadsheet ID、Environment、來源與目標 title、來源與目標 sheetId、目前 index、使用範圍、主鍵／穩定 ID、必要相鄰欄位與目前資料責任。  
* 名稱相近時不得只靠分頁標題；使用 metadata 確認 sheetId、index、gridProperties 與 hidden 狀態。  
* 若來源或目標無法唯一定位，保持唯讀並回報缺少的識別資料。

<a id="b2-b-2-02"></a>
### **B2-B.2-02｜資料類型與是否可寫**

| 資料／分頁角色 | 一般寫入原則 | 操作前確認 |
| :---- | :---- | :---- |
| **Canonical Source** | 依授權精準寫入 | sheetId、主鍵、欄位責任、Allowed Values |
| **View／Projection／Dashboard** | 通常不直接人工寫入 | 回查來源分頁與公式／QUERY |
| **Formula／Derived 欄位** | 不得以人工值覆蓋 | 公式文字、填滿範圍、首尾列 |
| **History／Event** | Append，不覆寫既有事件 | 事件 ID、時間、來源與更正方式 |
| **Candidate／測試分頁** | 可測試，不等於正式來源 | Environment、版本、測試資料與清除方式 |
| **Production／正式分頁** | 只做已核准的 bounded Write | 範圍、Guard、Readback、Recovery |

**導航｜本次任務的 Authority／Source Contract 依 [B2-A.1-02](01-general-assessment.md#b2-a-1-02)／1-03；本節只提供多分頁操作所需的辨識與可寫邊界。**

<a id="b2-b-3"></a>
## **B2-B.3｜新增分頁、欄位與結構操作**

進入本節的 Mutation 前，須先依 [B2-A.1-04](01-general-assessment.md#b2-a-1-04)／[B2-A.2](01-general-assessment.md#b2-a-2) 完成當次 Capability／Recovery 准入，並依 [R11](07-rules-r09-r12.md#c3-1-r11) 確認操作能力。即使只新增分頁且不覆蓋既有資料，也須先依 [R03](04-rules-r01-r04.md#c3-1-r03) 在指定任務資料夾的 `old` 內建立並驗證原生整簿備份。操作類型或能力邊界改變時，依 R11 重判受影響部分；同一任務的後續結構批次不重複建立備份。

<a id="b2-b-3-01"></a>
### **B2-B.3-01｜新增分頁前必須取得**

* Spreadsheet ID、目前 sheets metadata、新 title、預定 index、rowCount、columnCount、frozenRowCount／frozenColumnCount，以及是否需要 Formula、Validation、Protection、Group、Named Range、Merge 或 View。  
* 新增前先判斷需求是否只需 Filter View、QUERY、命名範圍或既有分頁的新區塊；不要為單次顯示需求建立新的 Canonical Source。  
* 完成後 Readback：新 sheetId、title、index、gridProperties、hidden、相鄰分頁順序與未授權分頁未變。

<a id="b2-b-3-02"></a>
### **B2-B.3-02｜新增欄位前必須取得**

* 目標 sheetId、insert 位置／column index、header、Logical Name、資料型別、允許值、Null 語意、人工或公式維護方式、Validation、Protection、既有列回填策略，以及對 Filter／View／外部引用的影響。  
* 完成後 Readback：欄位位置、header、公式、Validation、Protection、Named Range、Filter／View 與相鄰欄位未意外位移。

<a id="b2-b-3-03"></a>
### **B2-B.3-03｜Structure Operation 操作順序**

1\. Read metadata：取得實際 sheetId、range、index、dimension、formula、validation、protection、group、merge、named range 與相鄰結構。  
2\. 鎖定單一結構責任：一次只做 addSheet、insertDimension、updateSheetProperties、repeatCell、updateBorders、Validation、Protection、Named Range、Merge／Unmerge、Group 或 Freeze 中的一類。  
3\. 建立 Before State 與 Expected；資料寫入、結構變更、格式與公式不得混成未知的大請求。  
4\. 送出最小 Request／Payload；實際 Request Shape 依 [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)，Row Group 依 [C3.1-R08](06-rules-r07-r08.md#c3-1-r08)。  
5\. Immediate Metadata Readback；核對 Actual、Boundary、相鄰分頁／欄位與 Native Behavior。  
6\. PASS 才進下一個結構操作；FAIL／PARTIAL／UNKNOWN 立即轉 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6)。

<a id="b2-b-4"></a>
## **B2-B.4｜跨分頁資料傳送與操作順序**

<a id="b2-b-4-01"></a>
### **B2-B.4-01｜Source → Target Transfer Contract**

| 必要項目 | 內容 |
| :---- | :---- |
| **來源身分** | Spreadsheet ID、source sheetId、range／key、資料型態、公式或顯示值 |
| **目標身分** | target sheetId、range／key、可寫欄位、空白與允許值 |
| **Mapping** | 來源欄位 → 目標欄位；Copy／Transform／Skip／Manual Review |
| **Write Type** | Create／Update／Append／Supersede |
| **Payload 邊界** | 單一分頁、單一責任、連續 bounded range；跨分頁拆成不同 Write Unit |
| **Expected** | 筆數、ID、欄位值、公式、未改變的 Guard |
| **Readback** | Actual 筆數、ID、值、公式與相鄰邊界 |

<a id="b2-b-4-02"></a>
### **B2-B.4-02｜跨分頁標準步驟**

1\. 先讀來源，不直接從畫面或 View 猜值；必要時同時讀公式文字與計算結果。  
2\. 以穩定 ID／主鍵建立 Mapping；不得用列號、排序位置或逗號字串代替正式關聯。  
3\. 先驗證轉換結果，再建立目標 Payload；未知值保持 UNKNOWN，不補造。  
4\. 每個 Write Unit 只寫一張目標分頁與一種資料責任。  
5\. 寫入後立即 Readback；上一批未通過前，不寫下一張分頁。  
6\. 記錄成功、失敗、跳過、未驗證與 Remaining Gap。

<a id="b2-b-5"></a>
## **B2-B.5｜Migration、批次寫入與 Reconciliation**

<a id="b2-b-5-01"></a>
### **B2-B.5-01｜何時才算 Migration**

只有舊資料、公式、Validation 或結構需要從既有來源轉到新分頁／新欄位／新工作簿時，才進入 Migration；新工作簿直接採用已知結構，不必自動走 Migration。

<a id="b2-b-5-02"></a>
### **B2-B.5-02｜Migration Readiness 與 Mapping**

* 鎖定來源與目標的檔案 ID、Environment、版本、sheetId、欄位、型態、公式、Validation、Protection、Group、Named Range、Hidden State 與外部依賴。  
* 逐欄定義 Source → Target：保留、轉型、合併、拆分、忽略或人工確認；ID、日期、布林、空白、UNKNOWN、Unverifiable 與 Not Applicable 必須有明確規則。  
* 來源保持不可變；保存 Before Manifest、Backup／Recovery Source、批次大小、Acceptance、例外與 Rollback。

技術分界｜若是單欄、唯一 Mapping、完整儲存格精確替換，操作方法查 [C3.1-R12](07-rules-r09-r12.md#c3-1-r12)；Mapping、Request、replacement count、metadata preservation 與下游 Readback 依 [C3.1-R12](07-rules-r09-r12.md#c3-1-r12) 及當次任務證據確認。若 Mapping 不唯一、涉及跨欄位語意轉換、拆分／合併或大量 Migration，仍留在 [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5)，不得降級為單純 Find／Replace。

<a id="b2-b-5-03"></a>
### **B2-B.5-03｜分批寫入與 Reconciliation**

* 先用小批測試資料驗證 Mapping、型態、公式依賴與 Payload；每批都記錄 Expected count。  
* Readback 後記錄 Actual count、success、failed、skipped、UNKNOWN、duplicate、missing 與關鍵 ID／日期／數值差異。  
* 部分成功時停止下一批；不得整批盲目重送。Repair Payload 只包含失敗或未完成範圍，並排除已成功資料。  
* 跨分頁的每一階段可分開驗證與重播；完成後比較 Before／After Manifest 與所有關鍵結構。

<a id="b2-b-6"></a>
## **B2-B.6｜Structure Readback、失敗診斷與 Recovery**

<a id="b2-b-6-01"></a>
### **B2-B.6-01｜多分頁／結構操作最低 Readback**

| 操作類型 | 至少讀回 |
| :---- | :---- |
| **跨分頁值寫入** | target sheetId、主鍵、實際值、筆數、相鄰 Guard |
| **公式／Projection** | 公式文字、計算結果、首尾列、來源範圍 |
| **新增／移動分頁** | sheetId、title、index、gridProperties、相鄰順序 |
| **新增／刪除欄位** | dimension index、header、公式、Validation、Protection、相鄰欄位 |
| **Group／Merge／Protection／Named Range** | Metadata Actual、範圍、父子／相鄰結構與 Native Behavior |
| **Migration** | success／failed／skipped／UNKNOWN、duplicate／missing、Before／After Manifest |

<a id="b2-b-6-02"></a>
### **B2-B.6-02｜失敗分類與立即動作**

| 結果／現象 | 判定 | 立即動作 |
| :---- | :---- | :---- |
| **Connector schema 不接受 Request** | CONNECTOR\_SCHEMA\_ERROR | 停止；檢查 action schema、欄位層級與支援範圍 |
| **Google API 回 400／INVALID\_ARGUMENT** | GOOGLE\_API\_VALIDATION\_ERROR | 保存 literal request／response，縮小到最小可重現 Request |
| **工具成功但 Readback 不符** | READBACK\_IDENTITY\_ERROR 或 PARTIAL／UNKNOWN\_RESULT | 停止下一批；比較 Target Identity、Expected／Actual 與 Guard |
| **部分資料成功** | PARTIAL | 建立成功／失敗清單，只修復失敗範圍 |
| **結構與預期不同但符合平台自動行為** | NATIVE\_BEHAVIOR | 記錄 metadata Actual，不重複送相同 Request |
| **無法確認結果** | NOT\_VERIFIED | 不得宣告完成；維持現況並補讀取證據 |

<a id="b2-b-6-03"></a>
### **B2-B.6-03｜Stop／Repair／Rollback**

* Stop｜Target、Source、sheetId、主鍵、Mapping、授權或目前版本無法唯一確認；Readback 不足；發生額外變更；Recovery 不可用。  
* Repair｜先辨識已成功與未成功範圍，再建立最小修復 Request；不得用整列／整表覆寫掩蓋第一次錯誤。  
* Rollback｜需要回復時，保存錯誤 Evidence 與 Actual State，依 Backup／Recovery Source 回復；回復後重新 Readback，不以工具成功訊息判定。

<a id="b2-b-7"></a>
## **B2-B.7｜超出本手冊範圍的治理資料辨識**

<a id="b2-b-7-01"></a>
### **B2-B.7-01｜只供辨識，不作操作主線**

以下內容可能出現在其他工作簿規格或治理文件中，但不應在本手冊內形成第二套工作簿規劃流程：Research、Design、Approval、Release、Maintenance、Retirement、Authority Matrix、Architecture Decision、Open Questions Register、Section／Rule 維護與完整版本治理。

需要辨識歷史狀態時，可見：OBSERVED、PROPOSED、REVIEWED、APPROVED、RETURNED、REJECTED、DEFERRED、IMPLEMENTED、VERIFIED、RELEASED、SUPERSEDED；這些狀態不能取代本次 Target、Request、Payload、Readback 與授權。

**導航｜若問題是『某個工作簿有哪些分頁、使用者何時在哪一頁填什麼』，查該工作簿使用說明；若問題是『整本工作簿如何規劃與治理』，查工作簿規格／治理文件；回到具體 Google Sheets 編輯時再使用本手冊。**
