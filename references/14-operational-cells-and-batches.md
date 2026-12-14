# Google Sheets 儲存格寫入、批次與讀回

先確認 [R03／R04](04-rules-r01-r04.md#c3-1-r03) 的備份與 Readback、[R05／R06](05-rules-r05-r06.md#c3-1-r05) 的 Request 與 Batch 邊界，以及 [R11](07-rules-r09-r12.md#c3-1-r11) 當次能力。本頁提供儲存格與批次操作方法、案例及適用條件。範例使用示意資料與座標，原生 API schema 與當次 Connector 包裝各自核對。

<a id="bounded-cells"></a>

## 只改有界儲存格的值或格式

1. 確認 Spreadsheet ID、分頁 title／數字型 `sheetId`、主鍵、欄位、資料責任及實際 Before。用 title＋A1 給讀取 action，用 sheetId＋零起算位置／半開區間給原生 request。普通的 A1 文字搜尋結果用來定位，正式寫入以有界 readback 為準。
2. 用下列 `updateCells.range` 加逐列 `rows[].values[]` 寫值。當需要從單一確切起點展開連續資料時，可用 `start: {"sheetId":101,"rowIndex":4,"columnIndex":1}` **取代** `range`。明確 `range` 的矩陣須填滿核准 shape，API 可清除 range 內未被 RowData 涵蓋的 masked fields。要保留的格用不同 bounded requests 避開，禁止以空 CellData 當通用 NO_CHANGE。
3. 文字用 `stringValue`，數字用 `numberValue`，布林用 `boolValue`，公式用以 `=` 開頭的 `formulaValue`。前導零 ID 應保留 `stringValue`。要在已有 DATE 格式的格子更新日期，既有操作案例使用日期序號的 `numberValue`，並讀回原日期格式與該次目標日期顯示；不同格式／工作簿或匯入需另確認。只改值的 mask 在每個 `updateCells.fields`，值為 `userEnteredValue`。若只改格式，使用有界 `repeatCell` 和自己的 mask。如同一 Unit 的兩者均符合 R06，可送相同批次。以下 1×2 範例的 Expected 是 B5:C5 的文字及粗體。若任務只批准值，僅使用第一個 request。

```json
{
  "requests": [
    {
      "updateCells": {
        "range": {"sheetId": 101, "startRowIndex": 4, "endRowIndex": 5, "startColumnIndex": 1, "endColumnIndex": 3},
        "rows": [{"values": [
          {"userEnteredValue": {"stringValue": "Sample A"}},
          {"userEnteredValue": {"stringValue": "Sample B"}}
        ]}],
        "fields": "userEnteredValue"
      }
    },
    {
      "repeatCell": {
        "range": {"sheetId": 101, "startRowIndex": 4, "endRowIndex": 5, "startColumnIndex": 1, "endColumnIndex": 3},
        "cell": {"userEnteredFormat": {"textFormat": {"bold": true}}},
        "fields": "userEnteredFormat.textFormat.bold"
      }
    }
  ]
}
```

4. 寫後用 L1 確認每個值，以 L2 核對粗體、其餘格式、Note、Validation、公式與 Guard。矩陣計畫標出 STRING／FORMULA／BLANK／NO_CHANGE 等意圖，並按類型逐格讀回。既有合併格 top-left 的單值清除依 [R05.05](05-rules-r05-r06.md#c3-1-r05-05) 的專用形狀與 guard。

原單次純文字 `updateCells` 的 7×4 結果為 28／28；另一次 4×7 工具回成功但只讀到 26／28。8×4／7×5 也缺完整讀回，較大或不同形狀依 R11。曾各別成功使用 `range` 與 `start`，且 1×1／3×2 的寫值加粗體混合批次已在原範圍讀回。舊「一 batch 一列」、「3×2 最大」和「28 格上限」不再作判定。組裝長矩陣時可先列 `fields` 再列 `rows`，便於人工比對；JSON 物件欄位順序沒有 API 語意。歷史 `pasteData` 曾完成 1×4 與 3×4 小型純文字矩陣，單次寫入後讀回完整範圍並核對鄰界。此觀察限於小型純文字矩陣；分隔字元、換行與不同型態須各自判定。一般純文字採上列 canonical 方法，`pasteData` 的當次可行性回 R11。

<a id="three-layer-readback"></a>

## 寫後三層 Readback 與公式

| 要確認的事 | 有界 Actual 取得方式 | 比對要點 |
|---|---|---|
| L1 Values | `get_spreadsheet_range` 或同能力的 values read，用實際分頁 title 與 A1 邊界。 | 每一格 Expected→Actual、空白、型態、受保護鄰界。Values 可能省略每列尾端空格，依讀取起點與實際索引對位，顯示空白與原生空格另用 L2 區分。 |
| L2 Cell Metadata | `get_spreadsheet_cells` 或同能力的 CellData read。當工具可選 `cell_fields` 時，依需要取 `userEnteredValue`、`effectiveValue`、`formattedValue`、`userEnteredFormat`／`effectiveFormat`、`dataValidation`、`note`。 | 核對欄位是否實際返回。輸入型態、公式本體、計算結果、顯示文字、格式、下拉與 Note 分開比。 |
| L3 Structure | 用已核准結構寫入的 [同批回應](13-operational-structure-and-row-groups.md#structure-readback) 或獨立原生結構讀取。 | 比對群組實際範圍／深度／收合、freeze、規則順序、merge、protection、filter 等任務需要的結構。 |

公式寫入可用 `rows[].values[].userEnteredValue.formulaValue` 配合 `fields: "userEnteredValue"`。先明定來源、formula anchor 與 spill 區，禁止改寫未授權的輸出格。比對 `formulaValue`、`effectiveValue`（含 error）、`formattedValue`，另驗證投影列數、排序、代表值及應保留的空白。若只拿到目前的公式與下游輸出，可證明當前狀態；歷史 Before、完整提交 request 或 response 有缺件時，保留該限制。未能解釋的錯誤、排序或溢出漂移依 R04 停止。

若 Projection 找對 ID 但細節欄位有誤，依 [R09.08A](07-rules-r09-r12.md#c3-1-r09-08a) 先確認來源類型與唯一 ID，再從同一 canonical row 綁定各語意欄位。歷史同簿驗證使用 exact `MATCH(...,0)` 找列，`INDEX` 分別取具名欄位，保留 snapshot 與 live 區各自的寫入責任。只修誤綁的分支，核對 primary／fallback 優先序、找不到 ID、合法空白、實際輸出與下一列公式容量。row-local 預填公式可由新資料自動解析，但原驗證只支持當時有預填的範圍；其他分支未完整 runtime 走查，跨簿／擴容／多人 append 各需獨立判定。

**百分比映射示例**：既有操作曾用 exact `VLOOKUP` 將選項映射到 0、0.5、1，分開處理真空白與未對應。虛構示例 `=IF(C4="","",IFNA(VLOOKUP(C4,'Options'!$A$2:$B$4,2,FALSE),"未對應"))`。先核對來源字典與綁定，按核准範圍建公式並讀回；如需百分比顯示，另以 `repeatCell.cell.userEnteredFormat.numberFormat` 設 `{"type":"PERCENT","pattern":"0%"}`，`fields` 只列 `userEnteredFormat.numberFormat`。通過條件是公式仍存在、effectiveValue 是期望值、formattedValue 各自為 0%、50%、100%、空白或未對應，既有輸入和鄰界不受影響。跨頁後一批需要前一批的 actual formula output 時，先讀回來源 ID 和計算結果，再組目標 request。

<a id="batch-errors"></a>

## 欄位遮罩、序列、部分成功或逾時

**Connector 回應分層判讀**：既有 grouped 呼叫的外層 settled `status:fulfilled`／`value` 只表示編排收到結果。先看外層是否已 dispatch，再檢查內層 `isError`、`structuredContent`、`error_code`、`error_data` 與 schema path（例如 `clamp_errors` 中 `requests`／`minItems`），保留實際回應。歷史空 `requests` 被 Connector schema 以 INVALID_ARGUMENT 拒絕，未送原生 mutation，不得以空 batch 充當唯讀探測。即使內層無錯或顯示 Action completed，仍須確認返回的原生資源及獨立有界 Actual，依值／結構／guard 與 Expected 判定。外層 fulfilled 不等於內層成功；內層成功不等於資源已達驗收。工具送出前的 JS SyntaxError 與 schema 拒絕、HTTP failure、結果不明分開；既有報告有兩次 pre-dispatch quoting 失敗且未留副作用，先確認未 dispatch 才修正編排，已送或不明則先讀回、不盲重送。此為保存的有界經驗，不假定所有 Connector 使用相同 envelope。

| 症狀 | 診斷與唯讀核對 |
|---|---|
| `updateCells must set the top-level fields field mask` | 檢查有效序列化結構是否為 `requests[].updateCells.fields`。訊息中的 top-level 指該 operation 物件層。比對成功 shape 與實際提交結構；畫面裁切只證明可見性不足。 |
| `Invalid requests[n].repeatCell` 或 invalid field | 使用該 request 專屬 mask，例如 `userEnteredFormat.textFormat.bold`，確認路徑屬 CellData。保留原回應和陣列位置；依 R11 與 Recovery 判定是否有合法重送。 |
| Write success 但實際少列／少格 | 保存 Expected Shape、Actual Shape、缺格座標與讀回類型，確認 process status 依 R04／R06 判定。只知兩次 intended shapes 相近時，不能推定有效 payload 完全一致或判定遺失發生層級。 |
| `Unable to parse range` 發生於寫後讀取 | 先讀 metadata 確認實際 title、sheetId 及 A1 quoting，重新讀相同 target 與 guard。寫入可能已成功。 |
| `No grid with id` 發生於新分頁後的 Group | 若新結構的 actual ID 尚未取得，分成 addSheet → metadata read → 後續 Group Unit。遇錯先核查新分頁與原目標 Actual。 |
| Freeze 混批出現與意圖無關的刪列訊息 | 保留 response 與讀回，拆清 role。歷史兩兩混批曾成功，但 `updateCells + repeatCell + updateSheetProperties` 曾重現異常；不能推論所有組合可用或 API 一律不支援。 |
| `replies=[{}]`、空 response、逾時或缺回應 | 按 [Recovery](02-general-execution-and-recovery.md#b2-a-4) 讀回每個 target 與 guards。Append／Create 核對重複列／ID／物件。UNKNOWN／PARTIAL 停止後續批次與盲重送。 |

**修改時間與實際讀回分開判定（`modified_time`）**：既有 ChatGPT 實機編輯經驗中，修改前已建立原生備份、寫入並以目標資料讀回確認結果，但 Drive 的 `modified_time` 比資料讀回稍晚更新。其原因及延遲長度未確認。以實際 target、Expected、適用 Readback 和 Guard 判定結果，不單靠修改時間；時間戳尚未更新不得作為盲目重送的理由。若寫入送出或結果不明，依 R04／R06 與 Recovery 先查實際狀態，不跳過原備份或停止條件。

同一批可用 2–5 個 canonical `updateCells` 各自寫入有界區塊，原驗證曾涵蓋 5 個跨列跨欄的 1×1 targets 與合法下拉值。每個 item 獨立保存範圍、field mask、Expected、Actual、Guard。5 是既有案例規模；擴大、混用或存在 Actual 依賴仍按 R06／R11。先後依賴尚未驗證時，拆批並 fresh read。原 Sandbox 觀察到合法 request 後接非法 field mask 或無效 sheetId，同批被 400 終止且完整讀回無第一筆殘留。此為 Google batch validation error 的直接證據。網路錯誤、逾時、不同 action 或外部重試需靠 Actual 判定。

<a id="validation-and-presentation"></a>

## 下拉、條件格式、保護與顯示相容

- **下拉與既有值**：`setDataValidation` 使用核准 `range`，如 `rule: {"condition":{"type":"ONE_OF_LIST","values":[{"userEnteredValue":"Sample A"},{"userEnteredValue":"Sample B"}]},"strict":true,"showCustomUi":true}`。先讀舊 rule 與實際值分布，標記 Canonical／Legacy／Invalid／Unknown 與合法空白。non-strict 可能留有舊值，新輸入依核准清單。寫後讀回 criteria、options、strict、showCustomUi、範圍及代表性值；不可藉移除 validation 修正資料不符。
- **條件格式**：原 Sandbox 的新增案例為 `addConditionalFormatRule`，在 `rule.ranges[]` 指定 GridRange，`rule.booleanRule.condition` 使用 `TEXT_EQ` 及 `values[].userEnteredValue`，`rule.booleanRule.format.textFormat.bold` 為 true，填核准插入的 `index`。分別讀回 `conditionalFormats[]` 的規則、順序與區間，並核對代表性 cell 的 effective format。現有規則修改的 REST contract 使用 `updateConditionalFormatRule.index`、`sheetId` 及 `rule` 或 `newIndex`，各 Connector schema 須核對。讀取／新增／更新／刪除／重排能力分開；另有更新操作遇到 Connector schema 錯誤的案例；遇此情況先核對 schema 及 Actual，不由新增成功推論更新、刪除或重排能力。
- **既有規則的替代路徑**：若既有 exact-match 規則依賴英文字碼、輸入是核准的雙語 Canonical 值，且新公式及其範圍在授權內，可讓 Generated View 以 `=IF(B5="","",REGEXEXTRACT(B5,"[A-Z_]+$"))`（示例）輸出尾端穩定 token，保留原規則。先確認 token 字典與空白、核對來源和輸出的對應、列數、順序、實際命中及移除計畫。既有操作摘要保存了相容輸出與 effective formatting 的有界唯讀觀察，未證明任意自由文字、缺 token 或所有異常值。若 Token 不唯一或不匹配，回 R09／Canonical Mapping。
- **Note、格式、Freeze 與 Protection**：Note-only 用最小 `note` mask，核對值／公式及 validation 一起保留。Freeze 使用 `updateSheetProperties.properties.sheetId` 與 `properties.gridProperties.frozenRowCount`，mask 為 `gridProperties.frozenRowCount`。Bounded styles／resize／filter／banding 以 [R07](06-rules-r07-r08.md#c3-1-r07) 讀回各自 metadata，值與軌跡不可互代。保護先按 [live ID](06-rules-r07-r08.md#c3-1-r07-04) 解析；warning-only 提供警告，角色封鎖需另證。具體 Note-only／數字驗證設定及讀回、Warning-only Protection 生成 ID 與 inventory 對照請見下方 [公式、Validation 與 Note](#formula-validation-notes) 及 [結構與保護](13-operational-structure-and-row-groups.md#rf08-before-after-acceptance)。設定結果、保護邊界與實際角色行為分開驗收。

<a id="bounded-normalization"></a>

## 有界精確值正規化

先按 [R12](07-rules-r09-r12.md#c3-1-r12) 比對單欄唯一 Old→New Mapping、合法空白、大小寫及歷史值分布，記錄預期命中數與守衛範圍。下列為原生 schema 示意，保留原方法的有界、整格精確比對。依當次核准範圍配置參數並核對實際 response counts。

```json
{
  "requests": [
    {
      "findReplace": {
        "range": {"sheetId": 101, "startRowIndex": 4, "endRowIndex": 12, "startColumnIndex": 1, "endColumnIndex": 2},
        "find": "LEGACY_CODE",
        "replacement": "CANONICAL_CODE",
        "matchCase": true,
        "matchEntireCell": true,
        "searchByRegex": false,
        "includeFormulas": false
      }
    }
  ]
}
```

若目的不是正規化資料，而是一般 metadata 缺欄位時評估精確零命中的結構讀回，另查 [受控替代方法及准入限制](13-operational-structure-and-row-groups.md#zero-match-structure-readback)。它仍是寫入介面，非唯讀探測；值正規化授權、零 count 或歷史回報均不構成其施工授權。

`range`、`sheetId`、`allSheets` 是 scope 聯集。此方式限定 `range`，不能用整分頁或整簿替代。提交前確認 Connector 能限制 scope、match mode 及 formula 行為。事後將原回應中實際出現的 count 與獨立 bounded Values、Cell Metadata、Guard 和代表性下游比對。異常 count、Mapping 不唯一或 Metadata／Dependency 不符即依 R12 停止；任何重跑或逆向替換前先確認當前分布、有效授權與 Recovery。

<a id="cross-workbook-migration"></a>

## 跨分頁與跨工作簿遷移

依 [B2-B.4／B2-B.5](03-multi-sheet-and-structure.md#b2-b-4) 與 [D4.3](11-reference-build-gates-and-acceptance.md#d4-3)。既有隔離驗證先綁定來源與候選身分、欄位責任和唯一 Mapping，建好候選公式及 validation，再備份已建結構。依核准 ID 逐批遷移，只寫已映射人工欄、Note 與來源定位，保留前導零、零、空白和明示的 Unknown 決策。後批在送出前重讀來源及目標以偵測漂移。每批比對 ID 去重、逐欄型態、公式重算、Guard 與彙總；目標公式若需改用候選內參照，須依核准映射重建並讀回。

找不到 Mapping 時在送出前停。某批未驗證時保留成功／失敗 ID 清單，依原規則準備候選或復原。原實測只涵蓋小型跨簿候選遷移及預先定義的 Mapping；role enforcement、真正 partial／unknown 與 restore 未由該次實測證明，D4 完整驗收仍需另依當次證據判定。

REST 欄位可查 [Sheets Requests](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets/request)。從 [A1 任務導航](00-navigation.md#a1) 回原流程。

<a id="date-import-and-typed-blanks"></a>
## 日期匯入空白、零、空字串與有界矩陣

日期匯入案例記載 XLSX 的 `xl/worksheets/sheet*.xml` 中 `t="d"` ISO 日期值存在，匯入原生 Sheets 後目標日期卻成空白；來源 XML 與原生修正前後 projection／讀回是兩種證據，須分開核對。先保留原檔及匯入候選，讀 XML 確認來源日期確實存在，再以有界 L2 比對原生目標 `userEnteredValue`／`effectiveValue`／`formattedValue` 及 `userEnteredFormat.numberFormat`。只在核准修正範圍內，以原生日期序號 `numberValue` 寫值，使用 `fields:"userEnteredValue"`，保留原 `DATE`／`yyyy-mm-dd` 格式（缺格式另依核准 format Unit 修正）；例如 `numberValue:45292` 對應 2024-01-01（日期示例）。重新核對原日期、實際序號、有效值和顯示日期，並保護其他欄位。歷史有界修正 4/4 個原日期空白格讀回預期序號與日期，其他已回傳欄位保持；另次一格次日日期寫入及讀回成功。不能因空白而假定來源沒值；根因、跨時區和所有 XLSX 日期型態並未由此證明。不要全簿轉換日期或以字串覆蓋原生日期。

`numberValue:0` 不等於無值；真正空格無 userEnteredValue；公式空字串可能保留 `formulaValue`、effective/formatted 省略。曾提交 `stringValue:""` 而讀回該格沒有 CellData，僅屬當時表示，不證明公式可清除。清除已核准人工單格的值使用 `updateCells`、`rows:[{"values":[{}]}]`、`fields:"userEnteredValue"`，不要用空物件當 NO_CHANGE。既有 merged anchor 另遵守 R05.05。以 sheetId、`GridData.startRow/startColumn` 和 row/column offset 對位至完整已請求 shape；尾格省略與顯式 `{}` 只在同一有界 shape、同樣欄位契約且足以證明無該欄值時等價。原有界 CellData 序列化由 68→72 筆（額外空記錄），對位同一 range／fields 後只有三個核准目標值變更，其餘已觀察 CellData 無 diff。不能以 raw array length 判斷額外寫入，也不自行補不存在的 metadata；不同 scope／欄位契約不能直接套用此結論。

<a id="formula-validation-notes"></a>
## 公式傳送、下拉、Note 與數字驗證的具體流程

- 跨分頁資料傳送：分別 fresh read 來源及目標分頁、各自唯一主鍵與欄位責任，不從相同列號猜位置；讀來源 ID、effective 數字及型別（原例 20、75），在目的 2×1 寫 `numberValue` 並 mask `userEnteredValue`；獨立列出直接寫入與自然重算。歷史例有 4 直接＋2 衍生、另有 2 直接＋2 衍生的核對；讀來源／目標 formulaValue 未變、effective 和 formatted 符合 Expected，不以手工改寫下游掩蓋錯誤。 另有整數 40 與小數 0.5 的 typed transfer，可按 request 及公式推導 Expected，不能代替來源的實際讀回；目標使用 `numberValue` 而非數字字串，獨立核對來源與目標身分、型態、公式保留及自然重算。
- 百分比映射先 exact VLOOKUP FALSE、IF 空白、IFNA 未對應；試一格讀回，再擴展另外四格讀回，最後獨立 `repeatCell` 的 `userEnteredFormat.numberFormat` 為 `PERCENT`、pattern `0%`。保留原選項與 formulaValue，驗 0、50、100%、空白及未對應文字。不要在公式無法驗證時只看百分比畫面。
- 下拉只對核准 4 格 range 施作 `setDataValidation`，rule `condition:{type:"ONE_OF_LIST",values:[{userEnteredValue:"Option A"},{userEnteredValue:"Option B"}]},strict:true,showCustomUi:true`。已有 legacy 值的列若在範圍外，保留原值與 validation；寫前 fresh read 允許值，非法或未知選項在送出前 STOP。此為實際流程形狀，不外推任意多人或 UI enforcement。
- Note-only：`updateCells` bounded range，`rows:[{"values":[{"note":"Sample note"}]}]`、`fields:"note"`；確認 note 改、value/formula/validation/guard 保留。數字驗證另用 `setDataValidation` 5 格 range，`rule:{condition:{type:"NUMBER_BETWEEN",values:[{userEnteredValue:"0"},{userEnteredValue:"100"}]},strict:true,showCustomUi:false}`；歷史五個讀回物件未顯式 showCustomUi，需依該完整欄位契約判定，並非非法值已遭拒絕的證明。 該五格在已確認的完整回應契約中省略 `showCustomUi` 可依預設 false 判定；不能泛化其他缺失布林欄位。Note-only 與五格數字驗證屬已保存的 fixture setup／直接欄位讀回；後續六次操作的有界 projections 確認 Note 及 validation 保留，分開記錄 setup、保護及行為驗收，不由 setup 推論所有非法值、UI 或跨角色行為已驗證。
- Named Range：先查名稱、現有 inventory、精確 GridRange；`addNamedRange:{namedRange:{name:"sample_values",range:{sheetId:101,startRowIndex:1,endRowIndex:6,startColumnIndex:0,endColumnIndex:10}}}`。從 `replies[].addNamedRange.namedRange.namedRangeId` 與 `updatedSpreadsheet.namedRanges` 比對實際生成 ID、名稱、range，確認只新增此物件；不得猜 ID。Freeze 獨立 `updateSheetProperties` 指定 sheetId 及 `gridProperties.frozenRowCount:4`、fields `gridProperties.frozenRowCount`，原例有該值的結構讀回但無 UI 證明，勿混用 value readback。

<a id="format-and-error-diagnosis"></a>
## 表示差異、格式及中斷診斷

組裝 formula 字串曾在 JS quoting 發生 SyntaxError，發生於工具呼叫前，核對未送出後才修正編排字串並執行原核准 bounded request；與 HTTP failure、已送出無回應、未知寫入不同，後者先讀 current，禁止盲重送。`modified_time` 滯後不當作失敗或重送依據，缺 After 也不證明已送出。

`repeatCell` 可用精確 mask `userEnteredFormat.textFormat.bold,userEnteredFormat.backgroundColorStyle`；歷史要求 RGB 0.95、Actual 0.9490196（約 242/255）兩格，保留原始值、僅該有證據的表示差異，非全域容差。 另一既有 header RGB 觀察是 0.9→0.8980392；merged anchor 清除例保留已回傳 style，其餘已觀察欄位保持。這些是限定表示及保護結果，不證明 provider rounding 根因。另次格式驗收原 guard 將所有 formattedValue 變化視為非法；Actual 僅 152 個 userEnteredFormat 欄位及 3 個合法 formattedValue 改變（0/0.5/1→0%/50%/100%）。確認公式、effectiveValue、身份及其他 guards 均相符後唯讀修正判定，不重送已正確格式。 該次兩次格式讀回一致，只在證明精確三個合法顯示差異後修正原 guard 判定；保留原異常紀錄。欄寬／列高獨立 `updateDimensionProperties:{range:{sheetId:101,dimension:"COLUMNS",startIndex:1,endIndex:2},properties:{pixelSize:120},fields:"pixelSize"}`（120 為示意），改 ROWS 時按真實 range；需從實際 dimension metadata 獨立讀回，不以 CellData 或畫面代替。 即使九個 dimension requests 均已送出，也須獨立讀回 pixelSize metadata，不能以 Request 數量或成功訊息代替尺寸及視覺驗收。若不能證明僅有預期格式衍生變化，依 R04 STOP。

<a id="candidate-migration-reconciliation"></a>
## 候選原生副本、有限容量、批次 Reconciliation

先鎖定來源／目標、核准 parent、版本、Mapping、候選和 Recovery；依現行 R03.06 在任務資料夾 `old` 建立並驗證事前整簿備份。原候選案例使用 `copy_file`，先 `addSheet.properties` 指定 title/index/gridProperties(rowCount,columnCount,frozenRowCount)，逐次讀 `replies[].addSheet.properties.sheetId` 及新分頁實際身分，建立三個新分頁後才刪候選內四個已核准舊 ID（`deleteSheet.sheetId`），從不改來源；不將歷史位置慣例代替現行備份 gate。新公式／篩選／Named Range 容量獨立核對：原例 F2:G6 及 A1:J6 為固定五列，不保證新增列自動延伸。另次候選獨立 `updateSpreadsheetProperties:{properties:{timeZone:"Asia/Taipei"},fields:"timeZone"}`，原候選 America/Los_Angeles→Asia/Taipei，locale zh_TW 不變；讀回唯一核准 property 差異，原來源仍為原時區、候選後續回讀保留核准時區，候選備份反映其建立當時的候選時區；以各自 Before 分別核對來源／備份，不把候選時區改寫到來源。若身分或必要時區 metadata 不一致／不足即 STOP；日期、時區敏感公式與顯示仍需獨立驗收，不由 timezone 更新推論日期已正確轉換。

原小型遷移以 2/2/1 批次，A:E、H:J typed values 及 note mask，F/G 重建候選公式；保存來源原狀態、來源定位與 canonical mapping、前導零文字，按有效 ID 對帳。每批對照六個 summary：筆數、合計、完成數、已知映射 UNKNOWN、有效 ID 的空白數、前導零文字數；歷史數列為 [2,40,0,0,0,1]→[4,100,1,0,1,1]→[5,105,1,1,1,1]，三次有界完整 projection 一致。已明確映射 UNKNOWN 是成功筆數的子集，不可再加一次；新未定義 token 在首次 mutation 前 STOP，不當成缺列或自動 UNKNOWN。核對實際 ID set、Note、所有 formula 和 guards、來源與空候選備份的有界狀態；案例中初始備份 modified_time 為 null；不能據此判定時間戳相等或完整 ACL。規劃獨立候選從備份復原不等同已執行 restore；小型固定容量不外推真實 partial/unknown 或跨角色行為。遵守 D4 正式化 gate。 建置及分批對帳成功不等於完整 Acceptance。小型建置案例的 D4.3-RF06 Acceptance 為 PARTIAL，故維持 BUILT_UNVERIFIED，未 promotion、未正式發布。依 D4.3-RF06／RF07 及 B2-B 核對其餘驗收項目並返回適當停點。

## 建置 Candidate 的結構與容量驗收補充

核准的 Native copy 完成後，先核對 Candidate ID、parent 及原分頁實際 ID 清冊；`addSheet.properties` 逐一指定 title、index、`gridProperties.rowCount`、`columnCount`、`frozenRowCount`，從 `replies[].addSheet.properties.sheetId` 及實際讀回確認新 ID。新分頁存在且通過後才在 Candidate 刪除核准舊 ID（歷史四個舊 ID、三個新角色的有界例）；不按猜測的索引或標題刪除。新建區先驗空白及容量，歷史受控配置在 F2:G6 與 A1:J6 等精確範圍設定公式／Validation／filter／Named Range，共核對 16 個公式欄位、10 個 validation 欄位、6 個空資料指標均為 0。此為有界驗收形狀，不是任意工作簿的固定範圍或公式數。原簿及已驗證備份不得被 Candidate 結構操作觸及。
