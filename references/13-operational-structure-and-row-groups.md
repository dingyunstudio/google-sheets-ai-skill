# Google Sheets 結構操作與 Row Group 讀回

適用於插列／刪列、建立／解除／調整 Group，或 Readback 缺少必要的結構欄位。先 [B2-B](03-multi-sheet-and-structure.md#b2-b)、[R07](06-rules-r07-r08.md#c3-1-r07)／[R08](06-rules-r07-r08.md#c3-1-r08)，並通過 [R03 原生備份](04-rules-r01-r04.md#c3-1-r03)、[R04 Readback](04-rules-r01-r04.md#c3-1-r04)、[R11](07-rules-r09-r12.md#c3-1-r11)。以下提供結構操作方法、案例及適用條件；JSON 使用示意名稱及 ID。範例僅示意指定的 Write Unit，仍需當次授權、Before 與復原準備。

<a id="missing-row-groups"></a>

## 一般 metadata 缺少 rowGroups

先辨識目前需要 **寫入前的 Before State**，還是已核准操作的 **寫入後即時讀回**。兩者需要各自的證據。

| 情境 | 方法與停點 |
|---|---|
| 尚未修改，需要 Before State | 在唯讀範圍查目前是否有原生結構讀取能明確返回目標 `sheets[].rowGroups` 及所需 row metadata。比對 action schema、實際回傳欄位、分頁身分與相鄰 Group，區分欄位未要求／被裁切與已證實無群組。Before、必要的 member visibility 或邊界仍無法確認時，在首次 mutation 前 STOP。 |
| Before 與准入都已通過，正要執行核准的結構 Write Unit | 在同一個真實 mutation request 設定回傳 Spreadsheet，解析 `updatedSpreadsheet.sheets[].rowGroups`。以下 [同批 Structure Readback](#structure-readback) 有實際參數與解析順序。 |
| 操作已送出且缺少證據、逾時或結果不明 | 依 [停止與 Recovery](02-general-execution-and-recovery.md#b2-a-4) 保存 request／response 與現場。先獨立唯讀確認 target 和 guards。禁止用重送、空 batch、假寫入或無效修改取得結構。無法證明狀態時保留證據缺口。 |

一般 metadata 曾漏回 `rowGroups`。此現象只說明該次讀取的輸出。Google 的 [spreadsheets.get](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets/get) schema 提供部分回應欄位選擇。若當次已授權工具確實可用，可唯讀查詢目標分頁及相鄰群組所需範圍，指定如 `sheets(properties(sheetId,title,gridProperties),rowGroups,data(startRow,rowMetadata(hiddenByUser,hiddenByFilter)))`。這是 API 欄位示例；須由當次 Connector 的實際唯讀回應確認 Before，操作後的同批回應不能替代。若有 `fields` selector，依 API 契約用它明列要取的 GridData 欄位。既有受控操作遇到空 request 陣列在 Connector 層被拒絕，未送到 Google；另有經核准的副本探測會送 batchUpdate，可能更新修改時間。此類探測屬寫入能力，不能當成唯讀 Before，亦不能用於正式目標的探查。讀回少一層或截斷時回到 R07／R08／R11 判定。另可查閱 [一般 metadata 不足時的精確零命中結構讀回](#zero-match-structure-readback)；它是受控寫入介面的替代方法，不是上述禁止假寫入規則的例外，也不能補足首次 mutation 所必需的唯讀 Before。

<a id="structure-readback"></a>

## 同批 Structure Readback

1. 用 Spreadsheet ID、`sheets[].properties.sheetId`、title 與 grid size 鎖定目標；從原生 Before state 記下受影響及鄰組的 range、depth、collapsed、parent／Gap，和適用的 member visibility、公式、值及其他 guards。使用 `ROWS` 區間，索引 0 起算、start 含、end 不含。例如 `[9,12)` 對應介面第 10–12 列。
2. 只送本次核准的結構 request。Connector `batch_update_spreadsheet` 使用 `spreadsheet_id`、`requests`、`include_spreadsheet_in_response=true`，按工具 schema 選填 `response_ranges` 與 `response_include_grid_data`。REST 等價旗標為 `includeSpreadsheetInResponse`、`responseRanges`、`responseIncludeGridData`，Spreadsheet ID 在路徑。
3. 例如，單獨展開已唯一定位的 depth 1 群組。REST request body 如下，對應 Connector 旗標時外層使用上一步的 snake_case。只驗證結構時可關閉 GridData。本例假設群組、鄰界及 readback 所需範圍均已納入；實際請按核准範圍調整。

```json
{
  "requests": [
    {
      "updateDimensionGroup": {
        "dimensionGroup": {
          "range": {"sheetId": 101, "dimension": "ROWS", "startIndex": 9, "endIndex": 12},
          "depth": 1,
          "collapsed": false
        },
        "fields": "collapsed"
      }
    }
  ],
  "includeSpreadsheetInResponse": true,
  "responseRanges": ["'Example'!A8:F15"],
  "responseIncludeGridData": false
}
```

4. 在回應中取 `updatedSpreadsheet`。按 `sheets[].properties.sheetId` 選目標，再逐筆讀 `rowGroups[].range`、`depth`、`collapsed`。用同一分頁的區間包含和 depth 核對父子關係與 Gap。Expected 為目標 `collapsed=false`，以本次 Before 核對同一範圍、深度、鄰組及未授權結構均如預期。凍結查 `properties.gridProperties.frozenRowCount`，依任務另讀 `conditionalFormats`、`merges`、`protectedRanges`、`basicFilter` 等。
5. `response_ranges` 是回傳限制。歷史 Sort／Filter 曾返回較廣的結構摘要又缺目標 GridData，故以實際返回為準。回應缺少 `updatedSpreadsheet`／目標分頁／所需欄位時，記錄缺漏並回 R04／R08；`replies=[{}]` 或無錯誤不能代替證據。
6. 適用時獨立執行 L1 有界 Values 與 L2 Cell Metadata；分層讀取方式見 [讀回與批次](14-operational-cells-and-batches.md#three-layer-readback)。同批 L3 證明該次操作後的結構。適用 R08.04 時，必須跨 Session 再取獨立原生結構讀回確認持久性；其他操作按當次規則與驗收要求決定。

操作案例中，`updateDimensionGroup` 只改 `collapsed` 的成功案例確實從上述回應讀到 Group range/depth 及其他結構。另一案例分別用有界 Values 讀回值與空白、CellData 讀回格式與下拉、同批回應讀回 freeze、條件格式和群組。此證據沒有以操作後回應補寫其 Before State。

<a id="row-topology"></a>

## 插列、刪列、相鄰、巢狀與 Gap

使用 native `insertDimension`／`deleteDimension`。只插入一列且合法使用 `inheritFromBefore` 時，示意 request 如下。它是替換上例 `requests` 的單一操作，請按實際邊界決定繼承來源，`startIndex=0` 時不能從前繼承。刪列則以 `deleteDimension.range` 指向已核准的 ROWS 半開區間。新增／解除群組用 `addDimensionGroup.range`／`deleteDimensionGroup.range`；只調收合用 `updateDimensionGroup`。

```json
{
  "insertDimension": {
    "range": {"sheetId": 101, "dimension": "ROWS", "startIndex": 10, "endIndex": 11},
    "inheritFromBefore": true
  }
}
```

| 已觀察的原生行為 | 使用上的限制 |
|---|---|
| 同層相鄰區間如 `[1,4)` 和 `[4,7)` 曾合併為 `[1,7)`。部分交叉曾轉成外層 union 加內層 intersection。完整包含可形成 depth 1／2。 | 用 Before 推導 Expected；逐筆讀回實際結果。UI 控制器所在列不能反推 API 群組多包含一列。 |
| Group 中間與起點插一列曾擴大 range；刪除首列、尾列或中間曾縮短，刪掉唯一列曾移除 Group。 | 刪列可改變多層群組、行鍵及公式引用。只送核准區段，讀回 rowCount、主鍵順序、群組及相鄰區域。 |
| 在既有無群組 Gap 插入 1 列或 3 列，曾讀回上組不變、下組位移。另一次在足夠寬的 Gap 建立了第三個獨立 Group。 | 操作案例中的第三群組：既有 `[1,4)`／`[12,15)`，以 `addDimensionGroup` 新增 `[6,9)`，三組均回讀 depth 1，兩段 Gap 分別有 2／3 列。實際規劃需按 Before 確認至少一列未分組 Gap，避免相鄰、包含或重疊。UI 預留兩列是歷史操作觀察。 |
| 刪除唯一 Gap 或相鄰下組首列後，歷史報告記載的 final metadata 各見單一合併 Group。 | 這是 final state 的觀察；施工時須核對 Before、Delete 及操作後結構，不以此保證所有拓撲都會合併或不合併。帶文字的單一 Divider 的 UI 觀察：Divider 位於兩組範圍外時曾維持兩組獨立，從 Divider 向上或向下插入的列也未加入群組。UI 觀察不能替代 API Before／After。 |
| 刪內層成員時相關外層／內層可同步縮短。刪外層內部且在內層之前的列時，內層曾整體位移。解除內層保留外層，解除外層後曾保留內層範圍並把 depth 2 重算為 1。 | 以更新後 group inventory 與同一批保護範圍比對；舊座標不可重用。 |

<a id="group-controller"></a>

## 控制器位置與章節標題列

操作案例使用 `updateSheetProperties`，其中 `properties: {"sheetId":101,"gridProperties":{"rowGroupControlAfter":false}}`、`fields: "gridProperties.rowGroupControlAfter"` 為參數示例。此設定作用於整個目標分頁，須個別核准並讀回。false 指控制器位於群組之前，true 指位於之後。控制器位置與群組成員仍要分別查 `gridProperties.rowGroupControlAfter` 和 `rowGroups[].range`。

章節標題／摘要可用一般資料列，放在該 Group 範圍外，讀回確認標題、空白 Gap 與明細的實際列。子群組標題可以在外層 Group 裡而不在子群組內，因此外層收合仍會影響此標題的可見性。兩列未分組區可安排一列空白、一列作下組標題。該配置的案例包含 Request 接受與有界 Values 讀回，控制器實際 UI 位置、跨 Session 狀態及收合後標題可見性須各自驗收。

<a id="member-visibility"></a>

## 收合 flag、列可見性與 Filter

`rowGroups[].collapsed` 是群組狀態。必要時獨立讀取實際成員列的 `GridData.rowMetadata[]`；由 `GridData.startRow` 加陣列偏移定位，檢查 `hiddenByUser`、`hiddenByFilter`、活躍 `basicFilter` 及父／子群組。若回應未涵蓋每個成員列或無法解釋 flag，視為缺證據。既有受控單層群組展開案例中，完整原生 JSON 省略了預設 `false` 的 `collapsed` 及 `hiddenByUser`。只有能證明完整原生欄位契約、確有同一 group／member 物件且回應未裁切時，才可保留原始回應並按已確認的預設值正規化。一般 metadata 缺群組、欄位未被實際請求或資料不全時，不得補成 false。單一 `hiddenByUser` 無法判斷是手動隱藏或收合。歷史案例收合時成員曾顯示 `hiddenByUser=true`，展開後原手動隱藏列也未能由同樣讀回辨認，僅屬限定觀察。

有界成員列例：已保存的 `GridData.startRow=4`、四筆 `rowMetadata`（各 `pixelSize:20`），前三列是群組成員、第四列是相鄰非成員。收合後 `hiddenByUser` 依序 true／true／true／省略；展開後四筆皆省略。僅在上述完整有界欄位契約、物件身分與未裁切回應確認後，才可將該例省略 flag 正規化為預設 false；缺物件、未請求欄位或未知輸出不得補值。歷史取得方式是同標題的 write probe（A5:A8），不作現行唯讀 Before，也不證明跨 Session 或 UI。

結構改動後若要求維持收合，依 R08 原順序，以更新後的範圍與 depth fresh-bind → 授權內 native reassert → fresh-read topology → 獨立驗證實際 member visibility。遇 warning、狀態不明、缺 collapsed readback 或成員仍 mixed 時 STOP。需要 UI、角色操作或協作驗收的部分另依正式 Task 確認證據，API 結構可獨立報告。

<a id="other-structure"></a>

## 移動、排序、複製、合併與保護的讀回

移動、排序及 duplicate 依下列操作方法執行，各項 Before、Request 及獨立讀回分別驗收。

| 操作 | 原驗證可重用的順序與界線 |
|---|---|
| `moveDimension` | 用移動前座標填 `source` 與 `destinationIndex`，移動後重新定位。完整群組搬到空白未分組位置曾保留值、CellData、群組。核對新舊位置、殘留、範圍及 depth，其他落點仍依 R11 判斷。 |
| `sortRange`／Basic Filter | 排序前確認 bounded range 和 sort keys，事後比代表性主鍵順序。單組內排序曾保持群組區間。Set／clear filter 使用該分頁現有 filter 清單和完整範圍，比對 `basicFilter`／`filterSpecs`、`hiddenByFilter`、群組與值。 |
| `duplicateSheet`／跨工作簿 | 分頁複製先固定 source identity，取得新 `sheetId` 後，以新分頁獨立比較值、公式、freeze、merge、Nested Groups、validation、條件格式及 sheet properties。曾在同簿模板 duplicate 保留列出的結構；原生 UI 的儲存格剪貼曾只攜帶內容，未攜帶 Group metadata。跨簿複製、結構與引用重連仍需各自證據。資料移轉用 [B2-B.4／B2-B.5](03-multi-sheet-and-structure.md#b2-b-4) 與 [建置驗收資料](11-reference-build-gates-and-acceptance.md#d4-3)。 |
| Merge／Unmerge | 核對精確 merge coordinates、Before Values 與保留策略。已觀察 merge 和 Row Group 共存、特定收合／展開及群組內插列後保留 merge。穿越 merge 邊界的 Insert／Delete 需對應證據。僅清除已知 anchor 的值依 [R05.05](05-rules-r05-r06.md#c3-1-r05-05)。 |
| 保護範圍與 Group | 兩者可共存。更新或刪除保護前以 live inventory 唯一解析 ID；讀回 range、`warningOnly`、編輯權限及未授權範圍。warning-only 的 metadata 只支持警告設定與目前帳號狀態，不足以證明別人被封鎖。 |

Undo／Redo、第二協作者同步、不同帳號封鎖及完整 UI 行為均須各自證據。若沒有該層證據，依 [R06](05-rules-r05-r06.md#c3-1-r06) 分開回報 API 與 UI。欄位結構見 [Sheets Requests](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets/request) 與 [spreadsheets.batchUpdate](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets/batchUpdate)。

<a id="rf08-before-after-acceptance"></a>
## RF08：群組 Before／After、成員可見性及持久性分層驗收

R08.04 的驗收不能以同批 rowGroups 取代跨 Session 確認。第一次 mutation 前，實際有權唯讀取得目標與鄰組 range、depth、collapsed、必要成員列可見性（含 Filter／父群組因素）；API 有欄位選擇不等於當次 Connector 有能力。必要 Before 不足即 STOP；空 batch 曾被 minItems=1 拒絕，同標題 batch 仍是 mutation，兩者均禁止當唯讀 probe。

After 使用核准的 `batch_update_spreadsheet`，`include_spreadsheet_in_response=true`；按所需 response_ranges、response_include_grid_data 及實際契約回傳。在歷史 collapse/expand request 中 grid=false，得到 `updatedSpreadsheet.sheets[].rowGroups`；另次歷史同標題 probe 的 grid=true、範圍 A5:A8 只得目標 GridData／rowMetadata、沒有 namedRanges/merges。此 probe 是寫入，不是現行建議，也不補證 Before。分別記各證據時點、scope、rowGroups range/depth/collapsed、member rowMetadata／hiddenByUser／hiddenByFilter、鄰界及其他所需結構。缺 namedRanges/merges 不能推論刪除或保留。R08.04 必須跨 Session／重新開啟後獨立驗證持久性；未取得則保留缺口，不把操作後回應當全部 R08.04 PASS。不得在 STOP 後再 mutation 取證。

證據時點例：既有專用完整 structure 讀回之後，三次後續核准 mutation 的回應中所返回的 structure 與該完整結構一致；最後一般 metadata 及有界 CellData 也相符，但在 STOP 後沒有新取得的完整 structure inventory。分別記 dedicated full read、各 write response 的時間／scope、最後一般讀回及未知欄位；不得把較早 full inventory 或三次寫入回應當作 fresh post-STOP full inventory，也不能由缺 namedRanges/merges 推論刪除或保留。

警告型保護：先讀 live inventory，`addProtectedRange:{protectedRange:{range:{sheetId:101,startRowIndex:1,endRowIndex:6,startColumnIndex:0,endColumnIndex:1},description:"Sample warning",warningOnly:true}}`。比對回覆生成 protectedRangeId 與 updatedSpreadsheet 實際 range／mode／id。歷史 replies editors={}，完整 inventory editors.users 有一名使用者（三組）；只證明不同回傳 scope 的 metadata，不證明 ACL 或其他帳號被阻擋。 該例 `requestingUserCanEdit=true` 只描述當次操作者；後續六次已回傳 inventory 在其有界範圍保持一致。另有 Drive permission metadata 由未回傳／null 變為可見一個 owner role 的記錄，保存的操作鏈未見 permission change request；可見性改變不證明 ACL 已更改、清冊完整或其他帳號被封鎖，也不證明備份的 Protection 完全等價。操作角色、UI 與持久性分開驗收。

<a id="create-and-collapse"></a>
## 建立群組後再收合：兩個相依 Write Units

若已核准建立新的 depth 1 群組，先實際唯讀取得目標、相鄰群組、成員及 Gap 的完整必要 Before；以虛構 sheetId 101、原有界 ROWS `[4,7)` 示意：`{"addDimensionGroup":{"range":{"sheetId":101,"dimension":"ROWS","startIndex":4,"endIndex":7}}}`。使用核准 batch 回應取得 actual `rowGroups`；先核對新群組真實 range/depth、父子、鄰組和未授權範圍。只有與 Expected 相符且下一步收合亦已核准，才用實際讀回 range/depth 組 `{"updateDimensionGroup":{"dimensionGroup":{"range":{"sheetId":101,"dimension":"ROWS","startIndex":4,"endIndex":7},"depth":1,"collapsed":true},"fields":"collapsed"}}`。每次 `include_spreadsheet_in_response=true`；缺群組欄位或 state 不明即 STOP，不重送。原有界操作讀到同一 range/depth、collapsed=true；member visibility 與 R08.04 跨 Session 仍各自驗證。

<a id="zero-match-structure-readback"></a>

## 一般 metadata 不足時的精確零命中結構讀回

**用途：受控替代結構讀回（使用寫入介面，須通過准入）。** 一般 metadata 未返回 `rowGroups`、`merges`、`protectedRanges` 或其他必要欄位，只能說明該次工具及回傳範圍的限制；不能直接判定所有原生工具或操作方法均無法取得結構，也不能將缺欄位視為空清冊。先查 [一般 metadata 缺少 rowGroups](#missing-row-groups)、[R04](04-rules-r01-r04.md#c3-1-r04) 的證據分級、[R06](05-rules-r05-r06.md#c3-1-r06) 的 L3 與 [R11](07-rules-r09-r12.md#c3-1-r11) 的當次能力，核對實際 action schema、欄位選擇、回傳範圍、裁切與權限；優先使用合適的原生唯讀方法。

### 操作案例與適用範圍

操作案例：一般 metadata 未取得 Row Groups 時，使用 `batch_update_spreadsheet`、精確零命中的 `findReplace`、`include_spreadsheet_in_response=true`，從 `updatedSpreadsheet` 讀取原生結構。既有使用回報記載取得 Row Groups 及 Merges，revision、modifiedTime 前後不變且無儲存格內容修改；後續核准更新的讀回顯示六個分頁共 35 個 Row Groups 保持不變。這項案例的結構結果限於 Row Groups 與 Merges；完整 Protected Ranges／Named Ranges inventory 及其他結構須各自讀回。實際執行前按下列准入、備份及精確匹配流程辦理，不以案例回報取代當次實際 Request、Response 或驗收。

### 准入與停止（先判斷，再決定是否可送出）

- 本方法使用 `batchUpdate` 寫入介面，即使預期零命中也可能產生修改時間、版本或其他副作用。未授權的探測、空 batch、同標題假寫入、無效修改、結果未知後重送仍禁止。歷史回報不建立任何新的豁免。
- 必須先按 [R03 原生備份](04-rules-r01-r04.md#c3-1-r03)、R04、R06、[R07／R08](06-rules-r07-r08.md#c3-1-r07)、R11 與 [R12 的 scope／精確比對／讀回原則](07-rules-r09-r12.md#c3-1-r12) 判定；R12 的值正規化授權本身不涵蓋零命中結構探測。具名 Candidate／Sandbox 或正式目標均需適用的明確授權（涵蓋這個寫入介面請求）、已驗證的原生備份、Current Capability、Pre-Write QA、可執行 Recovery 及全部必要 Before。不得以歷史方法代替這些條件。
- 若正式任務需要完整 Before，而目前無法以實際可用的唯讀方法取得，**首次 mutation 前 STOP**；零命中請求本身也受該閘門限制，不能用它取得其自身准入所缺的 Before。不得為補證據另送 batch 或自行建立例外；只有既有規則已允許且必要 Before 已獨立滿足、方法及授權明確時，才可能將它作為另經核准的補充讀回（例如已有充分基線的受控環境）。無法建立合法操作路徑時，回報缺少的准入條件並停止該請求。已 STOP 的任務不得以此重啟。

### Request 形狀與精確零命中準備

以下 **REST Request 範例**結合 [R12 的有界 FindReplace](14-operational-cells-and-batches.md#bounded-normalization) 與 [同批 Structure Readback](#structure-readback)。使用示意 ID、範圍、字串及回傳旗標，按當次工具契約與安全條件配置各欄位。這是參數配置示例，不是案例的原始請求；不得把 placeholder 原樣送出。

```json
{
  "requests": [
    {
      "findReplace": {
        "range": {"sheetId": 101, "startRowIndex": 4, "endRowIndex": 5, "startColumnIndex": 1, "endColumnIndex": 2},
        "find": "EXAMPLE_ABSENT_TOKEN_NOT_FOR_SUBMISSION",
        "replacement": "EXAMPLE_REPLACEMENT_NOT_FOR_SUBMISSION",
        "matchCase": true,
        "matchEntireCell": true,
        "searchByRegex": false,
        "includeFormulas": false
      }
    }
  ],
  "includeSpreadsheetInResponse": true,
  "responseRanges": ["'Example'!A5:F8"],
  "responseIncludeGridData": false
}
```

- 只選一個獨立、最小、經核准的 GridRange（0-based、半開區間）；不得使用未核准的 allSheets、整簿或整分頁 scope，不混用 `range`／`sheetId`／`allSheets`。先以唯讀 bounded L1／L2 pre-read 取得實際值、顯示值、公式、空白及 Guard，確認在工具實際匹配語意下完整搜尋字串確定不存在（Expected hit / replacement count = 0）。不可只憑隨機字串「應該不會命中」，不可用同值替換當作零命中；字串非空、整格、大小寫精確、非 regex、排除公式搜尋，若 schema 不支援精確限制或無法證明零命中，STOP。提交前重新確認身分、當前分布及無並行漂移；保留實際匹配條件與範圍。即使 pre-read 零命中，也不能保證並行更新或工具行為不造成非預期替換。
- Connector 對應使用 `spreadsheet_id`、`requests`、`include_spreadsheet_in_response=true`；依實際 schema 選擇 `response_ranges`、`response_include_grid_data`。REST 使用上例 camelCase 外層。搜尋 scope 與回傳 scope 是不同責任；`response_ranges` 只限制回傳，不能替代搜尋 GridRange。純結構可按實際契約使用 grid=false；需 CellData／成員可見性時選擇適當 ranges、grid=true（或另取獨立有界唯讀 GridData／fields）。回傳範圍不保證每種結構欄位、完整 inventory 或成員列都存在。單一 request，不混入其他 mutation。

### Actual 與安全驗收

1. 保存實際 request、工具狀態、內層錯誤及原生回應，依 [三層讀回](14-operational-cells-and-batches.md#three-layer-readback) 分開判讀。從與該 request 對應的 `replies` 中查 `findReplace` 實際 count（例如原生 schema 的 `occurrencesChanged`；如有 `valuesChanged`、`formulasChanged` 等也核對），確認實際替換數為零；只有當回傳契約明確證明省略為預設零時才可如此解讀，缺失／截斷／未知不可補零。上述欄位依實際回傳契約核對。成功訊息或零 count 不能單獨證明無副作用。
2. 取 `updatedSpreadsheet`，以 `sheets[].properties.sheetId` 與 title／gridProperties 核對目標。逐筆比對 `rowGroups[].range/depth/collapsed`、相鄰／父子／Gap；`merges` 比對 GridRange；`conditionalFormats` 比對規則順序、範圍、條件與格式。需要 Protection 時查 `sheets[].protectedRanges` 的 ID、range、warningOnly、editor metadata 及可見權限；Named Ranges 查 `updatedSpreadsheet.namedRanges` 的 ID、name、range。只宣稱實際返回且身分、範圍、完整性可核對的部分。各類結構依實際回傳分別驗收；Row Groups 與 Merges 的結果不能替代 Conditional Formats 或完整 Protection／Named Ranges 清冊。
3. 獨立唯讀比較前後 L1 值／型態與 L2 `userEnteredValue`／公式、有效與顯示結果、Note、Validation、格式及適用保護／結構邊界；核對未授權範圍、依賴及必要 revision、modifiedTime。記錄實際證據來源、時間、未返回項目與當次權限。revision 或 modifiedTime 不變不是無 mutation／無副作用的充分證據；未返回或不同步須如實列缺口。Row Group 的實際成員可見性及適用的 R08.04 跨 Session 持久性仍依 [RF08 Before／After](#rf08-before-after-acceptance) 分開驗收；After 不能倒充 Before。
4. 任何非零命中／替換、count 不明、回應缺漏影響必要驗收、未知結果、額外資料／公式／結構／權限變動或 Guard 不符，立即依 [STOP／Recovery](02-general-execution-and-recovery.md#b2-a-4) 保存現場，先獨立唯讀查 Actual，禁止盲目重送、逆向替換或補寫。缺必要證據不得放行後續正式操作或宣告完整驗收。即使成功取得部分結構也不得擴張授權或宣稱所有結構皆可讀。
