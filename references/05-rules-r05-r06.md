> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="c3-1-r05"></a>
### **C3.1-R05｜updateCells 標準模式與能力邊界**

updateCells 適合把明確二維資料矩陣寫入 bounded start／range。標準模式的重點是 request hierarchy、userEnteredValue、精準 field mask 與立即 Readback。

<a id="c3-1-r05-01"></a>
##### **C3.1-R05.01｜Canonical updateCells 模式**

1. 先讀取 target sheetId、start row／column、目前值與 Boundary Guard。  
2. 把每列整理為 RowData，每個儲存格整理為 CellData。  
3. 使用 userEnteredValue 寫入 stringValue、numberValue、boolValue 或 formulaValue；不同型態不得混淆。  
4. fields 放在 updateCells 物件內，且只指定本次要改的欄位，例如 userEnteredValue。  
5. 一次 request 使用 bounded start 或 GridRange，不依模糊 used range。  
6. 寫入後讀回完整 bounded range；公式另核對公式文字與結果。

<a id="c3-1-r05-02"></a>
##### **C3.1-R05.02｜GS-02 失敗檢查表**

* Target Identity 是否正確：spreadsheet\_id、sheetId、sheet name、range。  
* request hierarchy 是否正確：requests → updateCells → rows／start／fields。  
* fields 是否放錯層級、過寬或包含未提供的資料。  
* RowData／CellData 層級、列長與欄長是否符合預期。  
* 資料型態是否錯用 stringValue／numberValue／formulaValue。  
* 是否受資料驗證、保護、合併儲存格、Filter、群組或公式範圍影響。  
* 是否部分成功、錯位、轉型或回讀舊快取。  
* Error 屬 Connector Schema、Google API Validation、Native Behavior 還是 Readback Identity。

**診斷導航｜一般 updateCells 失敗排查依本節逐項檢查；重播驗證使用當次已核准且可追溯的 request／response 證據，不依賴私人歷史案例。**

<a id="c3-1-r05-03"></a>
##### **C3.1-R05.03｜診斷清理**

* 每次測試只改一個主要變因，保留原失敗 request。  
* 成功後把可重播模式整理成 canonical template，不保留無效猜測為正式規則。  
* 已否決或過時的 request shape 標示 Deprecated／Rejected，避免後續重試。  
* 錯誤訊息與修正結論需連結 Evidence，不只保存聊天描述。

成功寫入一個範圍只證明該 Environment、Method、Request Shape、資料型態、規模與 Readback 組合。證據狀態必須避免把局部成功擴大成全面能力。

<a id="c3-1-r05-04"></a>
##### **C3.1-R05.04｜證據狀態**

* VERIFIED：request、Actual、Readback 與 Guard 可重現。  
* PARTIALLY\_VERIFIED：只驗證部分資料型態、範圍或證據層。  
* HISTORICAL\_EVIDENCE\_ONLY：曾成功，但目前無法重播或工具已改變。  
* NOT\_VERIFIED：尚無足夠證據，不等於不支援。  
* REJECTED\_SHAPE：已證明 request hierarchy 或參數不可用。

<a id="c3-1-r05-05"></a>
##### **C3.1-R05.05｜Merged Range Anchor 的單值清除**

Merged-range Anchor Value-only Clear

###### **目的與適用邊界**

Merged range 中顯示的值通常保存於左上角的 top-left anchor cell。Target 位於 merged range 不應自動判定為不可修改；必須先辨識 Target 是否為該 merge 的 value anchor，再判斷是否可以使用單一欄位、單一儲存格的 bounded mutation。

本規則只適用於：

Target 是已知 merged range 的 top-left anchor

操作目的只是在清除 anchor 的 userEnteredValue

不需要刪除列、移動資料或改變 merge structure

已取得明確授權

可以完成 Immediate Readback

本規則不表示所有 merged-cell 寫入均安全。

<a id="c3-1-r05-05-01"></a>
###### **C3.1-R05.05-01｜決策流程**

Target 位於 merged range

→ 確認完整 merge coordinates

→ 確認 Target 是否為 top-left anchor

Target 是 top-left anchor

可進一步評估：userEnteredValue-only bounded clear

Target 不是 top-left anchor：STOP

不得：直接寫入 non-anchor cell、自行 unmerge、改寫整個 merged range，或將 non-anchor 座標替換成 anchor 後直接施工。

必須回到規劃／授權階段重新確認 Target。

導航｜只清除既有 merged top-left anchor 的值，且不改變 merge structure，依本節執行；若任務需要 merge／unmerge、改變 merge coordinates 或其他結構變更，停止使用本節，返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)，技術方法改查 [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)；若尚缺正式結構規格，再由 [B2-B](03-multi-sheet-and-structure.md#b2-b) 導入 [D4](09-build-entry-r01-r12.md#d4)。

<a id="c3-1-r05-05-02"></a>
###### **C3.1-R05.05-02｜Baseline Pre-write Contract**

寫入前必須取得：

Spreadsheet ID、Sheet Name 與 sheetId。

Target 的 [A1](00-navigation.md#a1) 座標及 zero-based row／column index。

Target 的目前 userEnteredValue、effectiveValue 與 formattedValue。

完整 merged range coordinates。

Target 是 top-left anchor 的證據。

Target 周圍的 Identity／Boundary Guard。

Target 的 formula 狀態。

Target 的 Data Validation 狀態。

Target 的 note 與 hyperlink 狀態。

Target 的主要 format metadata。

Row count 或適當的 structure guard。

目前 writer 具有合法修改該值的授權。

是否存在已知 Formula／Validation／Named Range active dependency。

下列任一情況成立即停止：

Before value 漂移

Target 不是 anchor

merge coordinates 不明

Target 有未納入授權的 formula

Target 有未評估的 active dependency

Protection／writer path 不明且任務要求 native authorization evidence

Readback surface 不足

<a id="c3-1-r05-05-03"></a>
###### **C3.1-R05.05-03｜Canonical Request Pattern**

清除 merged anchor 的值時，只允許單格、userEnteredValue-only 的 updateCells。以下為欄位示意，佔位符不是可直接送出的 payload；sheetId、rowIndex、columnIndex 需換成實際數值，並依當次工具 schema 封裝：

```json
{
  "updateCells": {
    "start": {
      "sheetId": "<TARGET_SHEET_ID>",
      "rowIndex": "<TARGET_ZERO_BASED_ROW>",
      "columnIndex": "<TARGET_ZERO_BASED_COLUMN>"
    },
    "rows": [{"values": [{}]}],
    "fields": "userEnteredValue"
  }
}
```

核心邊界：

Target \= top-left anchor cell only

Cell count \= 1

Field mask \= userEnteredValue only

不得把整個 merged range 當成 clear range。

<a id="c3-1-r05-05-04"></a>
###### **C3.1-R05.05-04｜禁止的 Request／Mutation**

除非另有獨立結構變更授權，本模式不得包含：

mergeCells

unmergeCells

deleteDimension

deleteRange

insertDimension

repeatCell

appendCells

userEnteredFormat update

dataValidation update

note update

hyperlink update

protection update

formula replacement

row shift

column shift

不得因為 Target 被 merge，就將 value correction 擴大為 structure repair。

<a id="c3-1-r05-05-05"></a>
###### **C3.1-R05.05-05｜Immediate Readback**

Request 完成後，立即讀取：

Target anchor

完整 merge range

Neighbour／Identity Guards

必要的 surrounding bounded range

Baseline 必查：

Target userEnteredValue 已符合 Expected

Target effectiveValue 符合 Expected

Target formattedValue 符合 Expected

Before／After neighbour guards 完全一致

Row count 未改

完整 merge coordinates 未改

Target format 未改

Target Validation 未改

Formula／Note／Hyperlink 未出現非預期改變

結構敏感任務可提升證據：

pre／post merge count

pre／post merge signature or hash

pre／post validation signature or hash

fresh XLSX secondary comparison

若清除的是應全工作簿唯一的 ID／token，另執行 full-workbook exact token scan。Exact token scan 是條件式 Guard，不是所有文字清除任務的固定必要步驟。

<a id="c3-1-r05-05-06"></a>
###### **C3.1-R05.05-06｜Expected／Actual 判定**

成功條件必須同時包含：

Target value \= Expected

Merge unchanged

Neighbour guards unchanged

No unexpected metadata change

No out-of-bound mutation

API 回覆成功本身不足以宣告完成。

若出現 Additional Change、Missing Change、Boundary Drift、Merge Drift 或 Metadata Drift，必須停止，不得繼續下一個 Write Unit。

<a id="c3-1-r05-05-07"></a>
###### **C3.1-R05.05-07｜Result Unknown**

Request timeout、response 缺失或 provider result 不明時：

1\. 立即 reread Target＋Guard。

2\. 不得 blind retry。

3\. 不得先 unmerge。

4\. 不得改用更大範圍 clear。

5\. 不得盲目恢復 Before value。

6\. 不得改用另一種 API 逃避原 request boundary。

若 reread 顯示 Target 已符合 Expected：Mutation 已發生，不得重送。

若 reread 顯示 Target 仍為 Before：只回報 Actual，停止並等待新的授權。

若 Target 與 Guard 呈現 partial／ambiguous state：RESULT\_UNKNOWN／PARTIAL\_STATE，STOP。

<a id="c3-1-r05-05-08"></a>
###### **C3.1-R05.05-08｜Native Metadata 與 XLSX Secondary Evidence**

證據等級必須區分：

Native Google Sheets evidence 優先用於 merges、protectedRanges、namedRanges、CellData、dataValidation、formula 與 format。

Fresh XLSX export 可以作為 merge structure、formula、validation、format 與 defined-name 的 secondary evidence，但不得因 XLSX 中未出現某項 resource，就直接宣告 Google Native resource 不存在。

例如：XLSX 無 sheetProtection ≠ Native Protection confirmed absent；XLSX 無 defined names ≠ Native Named Range confirmed absent。

Named Range 包含 Target 本身也不必然阻塞；必須確認它是否形成 active Formula／Validation dependency，或其契約是否要求該 anchor 不得為空。

<a id="c3-1-r05-05-09"></a>
###### **C3.1-R05.05-09｜Capability Boundary**

此操作模式的能力分類為 VERIFIED\_WITH\_LIMITS，適用條件如下。

已驗證範圍：

Google Sheets Candidate environment

單一 merged top-left anchor

單一儲存格

userEnteredValue-only clear

Target 原本無 formula

Target 原本無 cell-level Data Validation

Target 原本無 note／hyperlink

Workbook Owner 執行

Immediate Readback 完成

Merge／format／validation guards 完成

需另依 R11 判定的其他操作情境：

non-anchor merged cell

multi-cell merged write

formula anchor clear

非 Owner writer

不同 Protected Range editor 組合

concurrent edit

large batch of merged anchors

merged-cell value replacement with another value type

result-unknown rollback

cross-sheet atomic repair

超出已驗證範圍時必須重新做最小 Capability revalidation，不得自動沿用成功結論。

<a id="c3-1-r05-05-10"></a>
###### **C3.1-R05.05-10｜操作適用邊界**

前節 VERIFIED_WITH_LIMITS 對應所列操作條件。當次可行性須回 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11)，且不得由歷史成功推定當前授權。

* PRODUCTION\_APPROVED：除 VERIFIED 外，另有正式授權、Recovery 與 Acceptance。

<a id="c3-1-r05-06"></a>
##### **C3.1-R05.06｜不得過度推論**

* 純文字成功不代表公式、數字、日期、空白、Note、Validation 或 Format 都成功。  
* 單區塊成功不代表多區塊 mixed batch 穩定。  
* 小範圍成功不代表大型 payload 或正式資料規模可用。  
* Sandbox 成功不代表 Production 權限與風險已核准。  
* 工具 UI 顯示完整不代表 request 沒有被轉換；UI 裁切也不代表 request 被截斷。

<a id="c3-1-r05-07"></a>
##### **C3.1-R05.07｜能力矩陣最低欄位**

* Environment、Tool／Connector、Method、Operation。  
* Request Shape／Template、資料型態、Verified Scope。  
* Readback Class、Evidence、Known Limits。  
* Last Verified Date、Formal Use Status、Revalidation Trigger。

<a id="c3-1-r05-08"></a>
##### **C3.1-R05.08｜文字、公式與 field mask 的 bounded updateCells**

文字值使用 userEnteredValue.stringValue；公式使用 userEnteredValue.formulaValue。資料型態需依目標儲存格責任明確選擇，不得把公式當成一般字串寫入。

fields 只列本次要修改的屬性；只更新值時可限定 userEnteredValue，不得為方便而同時覆寫未提供的 Note、Validation、Format 或其他 CellData。

使用數字型 sheetId 與零起算 row／column index 精準定位；endRowIndex／endColumnIndex 為不包含上界。寫入範圍不得超出 Pre-read 已確認的 Grid 邊界。

公式寫入後需同時讀回 userEnteredValue.formulaValue 與 formattedValue／effective result；公式文字正確但計算結果異常，或結果正確但公式被靜態值取代，均不得判定完成。

**返回 [B2-A](01-general-assessment.md#b2-a)｜技術方法確認後回 [B2-A.3-03](02-general-execution-and-recovery.md#b2-a-3-03) 執行；寫入完成後回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)，不在本 Rule 直接宣告任務完成。**

<a id="c3-1-r06"></a>
### **C3.1-R06｜批次操作、多區塊與 Atomicity**

本章保留可重複使用的批次操作與證據方法，不把特定 Sandbox 檔名、日期或歷史停止點當成目前施工指令。

<a id="c3-1-r06-01"></a>
##### **C3.1-R06.01｜Canonical Batch Workflow**

1\. 讀取 spreadsheet\_id、sheet\_name、sheetId、GridRange 與目前 metadata。

2\. 使用已驗證 request shape 執行 bounded batchUpdate；每個 request 使用自己的 field mask。

3\. L1 Values Readback：確認儲存格實際值或公式結果。

4\. L2 Cell Metadata Readback：確認 userEnteredValue、formula、format、dataValidation、note 等。

5\. L3 Structure Readback：以 updatedSpreadsheet 或跨 Session metadata 驗證群組、凍結、條件格式、保護與分頁結構。

6\. 保存 Expected、Actual、request hierarchy、field mask、Target Identity、Trace／Evidence 與能力邊界。

實際參數與回傳路徑查 [三層讀回](14-operational-cells-and-batches.md#three-layer-readback) 和 [同批結構讀回](13-operational-structure-and-row-groups.md#structure-readback)。Field Mask 或批次結果異常，查 [錯誤排查](14-operational-cells-and-batches.md#batch-errors)。

<a id="c3-1-r06-02"></a>
##### **C3.1-R06.02｜Request Shape 原則**

* updateCells 的 fields 應位於 updateCells 物件內，並只指定本次要修改的欄位。  
* repeatCell、updateSheetProperties、addDimensionGroup 等各自使用 bounded GridRange／Property 與精準 field mask。  
* 同一 batch 可包含不同 request type，但先個別驗證，再測試 pair／mixed batch。  
* 一次只增加一個主要變因；未知大型 mixed request 不進正式資料。

<a id="c3-1-r06-03"></a>
##### **C3.1-R06.03｜Atomicity 與部分失敗**

* 已觀察到部分非法 batch request 可使整批不留下前一合法變更，但不能推定所有工具、錯誤與外部失敗都相同。  
* 正式任務仍需 Pre-read 與 Post-read；不得依理論 Atomicity 省略 Readback。  
* 若回應不清楚，逐一確認每個目標範圍與結構物件，建立成功／失敗清單。

<a id="c3-1-r06-04"></a>
##### **C3.1-R06.04｜Connector Error Taxonomy**

* CONNECTOR\_SCHEMA\_ERROR：工具參數或 action contract 不符合。  
* GOOGLE\_API\_VALIDATION\_ERROR：Google API 驗證 request 或欄位失敗。  
* NATIVE\_BEHAVIOR：Google Sheets 原生合併、排序、群組或結構行為。  
* READBACK\_IDENTITY\_ERROR：讀回錯誤分頁、範圍、列或舊狀態。  
* PARTIAL／UNKNOWN\_RESULT：無法證明全部成功或全部失敗。  
* UI\_NOT\_VERIFIED／API\_NOT\_VERIFIED：只有單一證據軌，不能標示完整驗證。

<a id="c3-1-r06-05"></a>
##### **C3.1-R06.05｜能力使用邊界**

* 成功案例只證明相同 Environment、Method、request shape、資料型態與 Verified Scope。  
* Row Group 的相鄰群組合併等 Native Constraint 應與 Connector Bug 分開。  
* 正式使用前確認 Formal Use Status；Sandbox 證據不自動授權 Production。  
* 未完成 Append、Move、Filter、Repair、跨 Session 或大量效能測試時，保持限定能力。

多區塊 batch 可以提升效率，但必須建立在各子 request 已個別驗證、範圍明確且可逐區塊 Readback 的前提上。

<a id="c3-1-r06-06"></a>
##### **C3.1-R06.06｜Canonical 多區塊模式**

* 每個 updateCells request 有自己的 bounded start／range、rows 與 fields。  
* 不同區塊不重疊；若有依賴，拆成有順序且可驗證的多個 batch。  
* 資料型態、公式、格式與結構盡量分開，不在第一個大型測試中混合。  
* 保存每個子 request 的 Expected cell count、Target Identity 與 Readback range。  
* batch 後逐區塊讀回，不以單一 success response 宣告全部完成。

<a id="c3-1-r06-07"></a>
##### **C3.1-R06.07｜Atomicity 判定**

* 觀察到非法 request 使整個 batch 無變更，只能標示該 Environment／Method／錯誤類型的證據。  
* Connector、網路中斷、timeout、外部重試或非 API 原子流程可能產生未知或部分結果。  
* 任何錯誤後都需讀回所有目標區塊，不能假設全部 rollback。  
* 有 append／create 類操作時，另檢查重複列、重複 ID 或重複結構物件。

<a id="c3-1-r06-08"></a>
##### **C3.1-R06.08｜結構與 UI 驗證範圍**

* API／metadata 可證明結構物件與範圍；UI 可證明使用者可見與可操作結果。  
* 兩者都通過才標示 VERIFIED\_UI\_AND\_API。  
* 只有結構 metadata 時，不推論 UI 互動、權限或可存取性。  
* 只有 UI 時，不推論 request shape、完整範圍、跨 Session 或 Repair 能力。  
* Group、Protection、Conditional Formatting 等功能：Current 共通方法依 [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)；Row Group 詳細操作依 [C3.1-R08](06-rules-r07-r08.md#c3-1-r08)；操作與實測證據逐項記錄於當次任務的驗證報告。

<a id="c3-1-r06-09"></a>
##### **C3.1-R06.09｜正式使用 Gate**

* 子 request 已個別 VERIFIED。  
* mixed batch 的組合與規模已在 Candidate／Sandbox 驗證。  
* 每個區塊可讀回、可定位、可修復。  
* Atomicity／partial result 的處理已測試。  
* Production 有明確授權、Recovery Source 與停止條件。

<a id="c3-1-r06-10"></a>
##### **C3.1-R06.10｜batch\_update\_spreadsheet 多 requests 的界線**

同一目的、互相相關且各自已完成 Target、Boundary、Expected 與 Readback 規劃的 bounded requests，可在同一次 batch\_update\_spreadsheet 呼叫中依序送出。

每個 request 仍須各自保存 request type、sheetId、range／start、fields、Expected 與對應 Readback；不得只保存整批 success，而無法判斷個別區塊是否正確。

需要前一個 request 的 Actual 才能安全決定下一個 request 時，應拆成多批並於批次間重新讀取；不得為減少網路呼叫而犧牲定位、Repair 或部分成功判定。

批次完成後逐區塊驗證值、公式與必要 metadata；任一 request mismatch、結果未知或出現額外 mutation 時，停止後續批次並依已成功／未成功範圍建立最小 Repair。

**返回 [B2-A](01-general-assessment.md#b2-a)｜批次全部通過：回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；部分成功、Mismatch 或能力不明：立即轉 [B2-A.4-01](02-general-execution-and-recovery.md#b2-a-4-01)。**

### 合併格 anchor 的證據邊界

原 B2:C2 merge 的單格 B2 清除只用 `updateCells`、`rows:[{"values":[{}]}]`、fields `userEnteredValue`；讀回三種值欄消失，其他回傳 CellData 及結構不變；C2 為 non-anchor，STOP 無寫入。歷史另有兩次 bounded repair，保留 merge/validation hash、Expected/Actual。這僅支持候選、已唯一定位 top-left、單格、無 formula/validation/note/hyperlink、Owner 與即時 guard 的限定情境；多格、non-anchor、公式、其他角色、並行、大範圍、型態替換、未知 rollback／跨頁仍需各自當次證據。若 fresh read 仍是 Before，停止並確認新授權，不將成功訊息或 XLSX 缺欄位當原生證明。
