> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

範圍邊界｜本手冊不負責說明某個特定工作簿有哪些分頁、使用者何時應在哪一頁填寫何種業務資料；這類內容應由該工作簿自己的規格或使用說明承接。取得具體 Google Sheets 操作任務後，再依 [A1](00-navigation.md#a1) 進入本手冊。
手冊定位｜提供給需要閱讀、判斷或操作 Google Sheets 的 AI。本手冊協助辨識任務入口、確認可寫範圍、建立安全 Request／Payload、執行跨分頁與結構操作、完成 Readback，並在失敗或部分成功時停止、修復或復原。
多分頁編輯、資料傳送、結構操作、Request／Payload、Readback、失敗診斷與安全復原
# 05｜Google Sheets 操作與安全協作手冊
<a id="a1"></a>
## A1｜去哪裡｜Google Sheets 任務全文導航
本段是整本手冊唯一的第一入口。每次啟用本 Skill，先完整讀取 SKILL.md 與本段 A1.0～A1.5，了解各區責任、任務分流、閱讀順序、回退與完成條件；後續新任務再依本目錄重新分流。先判斷任務屬於一般單頁操作、多分頁／結構操作、技術方法、搭建規格或名詞查詢，再進入對應章節。不要從 Case、Reference 或歷史來源直接開始施工。任何既有 Spreadsheet 的寫入路徑，都須先完成 R03.06 的 `old` 資料夾原生整簿備份閘門。
<a id="a1-0"></a>
### A1.0｜五大區塊怎麼分工
<a id="a1-0-01"></a>
#### A1.0-01｜全文責任地圖
| 區塊 | 回答的問題 | 第一入口 | 不負責 |
| --- | --- | --- | --- |
| [B2-A](01-general-assessment.md#b2-a)｜能不能做 | 單一分頁、限定範圍的一般任務是否具備 Target、Authority、Source、Capability 與 Recovery | [B2-A.1](01-general-assessment.md#b2-a-1) | 多分頁結構規劃或 API 細節 |
| [B2-B](03-multi-sheet-and-structure.md#b2-b)｜怎麼做多分頁編輯 | 跨分頁傳送、新增分頁／欄位、結構操作、Migration、批次與失敗修復的操作順序 | [B2-B.0](03-multi-sheet-and-structure.md#b2-b-0) | 特定工作簿的業務流程與使用者填寫說明 |
| [C3](04-rules-r01-r04.md#c3)｜怎麼操作 | Request、Payload、Connector／API、Metadata、Readback、Capability、Value Normalization、錯誤與已驗證方法 | [C3](04-rules-r01-r04.md#c3) 閱讀入口／[C3.1](04-rules-r01-r04.md#c3-1) Rule | 工作簿業務設計與治理核准 |
| [D4](09-build-entry-r01-r12.md#d4)｜怎麼搭建 | 已核准的 Sheet／Field／Structure／Candidate／Migration／Acceptance 規格如何形成可施工記錄 | [D4.0](09-build-entry-r01-r12.md#d4-0) | 取代 B2 准入或 [C3](04-rules-r01-r04.md#c3) 技術方法 |
| [E5](12-terms-and-naming.md#e5)｜查什麼意思 | 名詞、Canonical Value、Display Label、Alias、Deprecated／Superseded 與命名規則 | [E5.1-R01](12-terms-and-naming.md#e5-1-r01) | 替任務決定 Authority 或操作方法 |

導航原則｜B2 決定任務路徑與前提；[C3](04-rules-r01-r04.md#c3) 提供已驗證操作方法；[D4](09-build-entry-r01-r12.md#d4) 承接已核准搭建規格；[E5](12-terms-and-naming.md#e5) 只處理名詞與命名。
<a id="a1-1"></a>
### A1.1｜依任務類型直接進入
<a id="a1-1-01"></a>
#### A1.1-01｜任務分流 Map

複合任務依實際操作類型取下表適用路徑的聯集，不因已進入結構路徑而省略資料寫入或多 requests 批次的技術規則。例如新增分頁後以 updateCells 寫值，並在同一次 batch\_update\_spreadsheet 送出多個 requests 時，須同時查 B2-B.3／R07、R05 與 R06；Readback 與 Current Capability 仍依 R04／R11。圖片或文件轉錄到新分頁，不因有多張分頁就自動視為 B2-B.4 的分頁間資料傳送。

| 我現在要做什麼 | 先讀 | 下一步 | 完成／失敗後 |
| --- | --- | --- | --- |
| 在一張分頁更新限定欄位 | [B2-A.1](01-general-assessment.md#b2-a-1) → [B2-A.2](01-general-assessment.md#b2-a-2) | [C3.1-R05](05-rules-r05-r06.md#c3-1-r05) | [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)／4-02 |
| 只讀、搜尋、摘要、理解欄位 | [B2-A.1-01](01-general-assessment.md#b2-a-1-01)／1-03 | [C3.1-R02](04-rules-r01-r04.md#c3-1-r02) | 回 [B2-A.4-02](02-general-execution-and-recovery.md#b2-a-4-02) 或回報資料缺口 |
| 調整 Display／Canonical、Projection、進度或條件格式呈現 | [B2-A.1](01-general-assessment.md#b2-a-1) → [B2-A.2](01-general-assessment.md#b2-a-2) | [C3.1-R09](07-rules-r09-r12.md#c3-1-r09)；能力不明再讀 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) | 成功回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；能力或 Readback 不明回 [B2-A.4-02](02-general-execution-and-recovery.md#b2-a-4-02) |
| 新增資料列或 Append 歷史／Evidence（不涉及結構插列） | [B2-A.3-02](02-general-execution-and-recovery.md#b2-a-3-02) | [C3.1-R05](05-rules-r05-r06.md#c3-1-r05) | [B2-A.4-02](02-general-execution-and-recovery.md#b2-a-4-02) |
| 插入／刪除整列、影響 Row Group／Gap | [B2-B.3](03-multi-sheet-and-structure.md#b2-b-3) → [R07／R08](06-rules-r07-r08.md#c3-1-r07) | [定位與結構讀回](13-operational-structure-and-row-groups.md#missing-row-groups)；核查 Before、拓撲及必要可見性 | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| 跨兩張以上分頁傳送資料 | [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2) → [B2-B.4](03-multi-sheet-and-structure.md#b2-b-4) | [C3.1-R02](04-rules-r01-r04.md#c3-1-r02)／R04／R05 | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| 多區塊／批次／Atomicity／部分成功 | [B2-A.3-02](02-general-execution-and-recovery.md#b2-a-3-02) 或 [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5) | [C3.1-R06](05-rules-r05-r06.md#c3-1-r06) | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) 或 [B2-A.4](02-general-execution-and-recovery.md#b2-a-4) |
| 新增分頁、欄位、Named Range、Validation、Protection、Merge、Freeze 或 Group | [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2) → [B2-B.3](03-multi-sheet-and-structure.md#b2-b-3) | [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)；Row Group 另讀 R08 | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| 單欄、唯一 Mapping 的 Legacy／Canonical 精確正規化 | [B2-A.1](01-general-assessment.md#b2-a-1) → [B2-A.2](01-general-assessment.md#b2-a-2) | [C3.1-R12](07-rules-r09-r12.md#c3-1-r12) | 先回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04) 完成 Immediate Readback，再依結果進 [B2-A.4](02-general-execution-and-recovery.md#b2-a-4)；大量 Migration 轉 [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5)／[B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| Migration、舊結構搬新結構 | [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5) | 結構搬移查 [C3.1-R04](04-rules-r01-r04.md#c3-1-r04)／R06／R07；若為單欄、唯一 Mapping、完整儲存格精確替換，另讀 [C3.1-R12](07-rules-r09-r12.md#c3-1-r12)；跨欄、拆分／合併、Mapping 不唯一或大量搬移維持 [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5)；規格不足時進 [D4](09-build-entry-r01-r12.md#d4) | [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| Request／Payload／Connector／API 不知道怎麼送 | [C3](04-rules-r01-r04.md#c3) 閱讀入口 | [C3.1](04-rules-r01-r04.md#c3-1) 對應 Rule；能力不明讀 R11 | 回原 B2 任務流程 |
| 工具成功但 Readback 不符、API 400、schema error | 先回該 Method 的具名 Rule | Readback／Mismatch 查 [C3.1-R04](04-rules-r01-r04.md#c3-1-r04)；Capability／Schema 查 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11)；需要 Evidence Escalation 時查 [C3.1-R10](07-rules-r09-r12.md#c3-1-r10)；完整原始證據由本次任務的已核准紀錄位置承接 | [B2-A.4](02-general-execution-and-recovery.md#b2-a-4) 或 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| 要建立正式 Sheet／Field／Candidate／Migration 規格 | 先完成 [B2-B](03-multi-sheet-and-structure.md#b2-b) 的目標與前提 | [D4.1](09-build-entry-r01-r12.md#d4-1) Rule | 回 [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5)／6 |
| 不知道某個名詞、狀態值或命名是否相同 | [E5.1-R01](12-terms-and-naming.md#e5-1-r01) | 回原任務章節 | 不得直接以顯示名稱推斷 Canonical Value |
| 要知道某個工作簿每張分頁的用途、何時在哪頁填資料 | 不在本手冊主線 | 查該工作簿使用說明 | 取得具體 Google Sheets 操作後再回本手冊 |
	導航邊界｜只清除既有 merged top-left anchor 的值，且不改變 merge structure，屬限定欄位更新，走 [B2-A](01-general-assessment.md#b2-a) → [C3.1-R05.05](05-rules-r05-r06.md#c3-1-r05-05)；新增、解除或改變 Merge 結構，才走 [B2-B](03-multi-sheet-and-structure.md#b2-b) → [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)；規格不足時再由 [B2-B](03-multi-sheet-and-structure.md#b2-b) 導入 [D4](09-build-entry-r01-r12.md#d4)。
<a id="a1-2"></a>
### A1.2｜固定閱讀順序
<a id="a1-2-01"></a>
#### A1.2-01｜一般任務
[A1](00-navigation.md#a1) → [B2-A](01-general-assessment.md#b2-a) Target／Authority／Source／Capability → [C3.1](04-rules-r01-r04.md#c3-1) 對應 Rule → Immediate Readback → [B2-A](01-general-assessment.md#b2-a) 完成／停止判定。
<a id="a1-2-02"></a>
#### A1.2-02｜多分頁或結構任務
[A1](00-navigation.md#a1) → [B2-B.1](03-multi-sheet-and-structure.md#b2-b-1) 分流 → [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2) 鎖定來源與目標 → [B2-B.3](03-multi-sheet-and-structure.md#b2-b-3)／4／5 → [C3.1](04-rules-r01-r04.md#c3-1) 技術 Rule → [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) Readback／Repair／Recovery。
<a id="a1-2-03"></a>
#### A1.2-03｜搭建規格不足
[B2-B](03-multi-sheet-and-structure.md#b2-b) 已確認目的、來源、目標與授權，但缺少正式 Sheet／Field／Mapping／Candidate／Acceptance 記錄時，進 [D4.1](09-build-entry-r01-r12.md#d4-1)；[D4](09-build-entry-r01-r12.md#d4) 完成後回 [B2-B](03-multi-sheet-and-structure.md#b2-b)，不得由 [D4](09-build-entry-r01-r12.md#d4) 自行宣告 Release。
<a id="a1-2-04"></a>
#### A1.2-04｜只在必要時讀 Case／Reference
Rule 是一般施工入口，定義准入、授權、驗證與停止條件。遇到下列任務或問題時，加讀對應的操作 Reference 取得 Request、Readback 與已知界線。
<a id="operational-navigation"></a>

#### 查具體操作與排查方式

| 問題 | 查閱路徑 |
|---|---|
| 一般 metadata 沒有 Row Group／其他結構欄位，無法定位插列／刪列、巢狀或 Gap | [Before 與結構讀回](13-operational-structure-and-row-groups.md#missing-row-groups) → [精確零命中替代方法及限制](13-operational-structure-and-row-groups.md#zero-match-structure-readback) → [R07／R08](06-rules-r07-r08.md#c3-1-r07) 與 [R11](07-rules-r09-r12.md#c3-1-r11)；缺必要 Before 仍 STOP，不把寫入當唯讀 |
| 章節標題應留在群組外，或要分辨控制器位置、空白 Gap 與標題列 | [控制器與標題列](13-operational-structure-and-row-groups.md#group-controller) → [R07／R08](06-rules-r07-r08.md#c3-1-r07) |
| 要保留收合、實際列可見性與 flag 不合，或有 Filter／手動隱藏 | [member visibility](13-operational-structure-and-row-groups.md#member-visibility) → [R08](06-rules-r07-r08.md#c3-1-r08) |
| 要搬移、排序、複製分頁、合併或保護 | [結構操作證據](13-operational-structure-and-row-groups.md#other-structure) → [R07](06-rules-r07-r08.md#c3-1-r07)；跨簿查 [遷移順序與讀回](14-operational-cells-and-batches.md#cross-workbook-migration)，再回 B2-B.4／5 及 [D4.3](11-reference-build-gates-and-acceptance.md#d4-3) |
| updateCells／repeatCell 的 Request Shape 或 Field Mask 不明 | [有界值與格式](14-operational-cells-and-batches.md#bounded-cells) → [R05／R06](05-rules-r05-r06.md#c3-1-r05) |
| Data Type、公式／顯示值、CellData 或 Structure 回傳不全 | [三層讀回](14-operational-cells-and-batches.md#three-layer-readback) → [R04](04-rules-r01-r04.md#c3-1-r04) |
| API 400、讀回範圍錯誤、Schema Error 或批次結果未知 | [批次與錯誤排查](14-operational-cells-and-batches.md#batch-errors) → [R06](05-rules-r05-r06.md#c3-1-r06)／[Recovery](02-general-execution-and-recovery.md#b2-a-4) |
| 下拉、保護或條件格式更新受限，或舊值使顯示規則失效 | [Validation 與顯示相容](14-operational-cells-and-batches.md#validation-and-presentation) → [R07](06-rules-r07-r08.md#c3-1-r07)／[R09](07-rules-r09-r12.md#c3-1-r09)／[R11](07-rules-r09-r12.md#c3-1-r11) |
| 只換單欄的完整儲存格值 | [有界精確正規化](14-operational-cells-and-batches.md#bounded-normalization) → [R12](07-rules-r09-r12.md#c3-1-r12) |

在目前授權內找可用的讀取能力並確認實際回傳，再判定是否需換環境。遇強制停止時可查方法與現況，寫入依 STOP／Recovery。仍缺必要能力時，說明查過的路徑、缺少欄位或權限及實際停點。

<a id="a1-3"></a>
### A1.3｜找不到答案或來源衝突
<a id="a1-3-01"></a>
#### A1.3-01｜回退順序
1. 先確認問題是准入、操作方法、搭建規格還是名詞問題。
2. Target／Authority／Source 不明：回 [B2-A.1](01-general-assessment.md#b2-a-1)，保持唯讀。
3. 跨分頁來源、目標、Mapping 或結構不明：回 [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2)／3／4／5。
4. Request／Payload／Metadata／Readback 不明：查 [C3.1](04-rules-r01-r04.md#c3-1)；Current 能力由 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) 判定。
5. 已核准目的但缺少施工規格：進 [D4.1](09-build-entry-r01-r12.md#d4-1)。
6. 名詞、Alias、Deprecated／Superseded 衝突：查 [E5](12-terms-and-naming.md#e5)。
7. 仍有兩個合理來源、兩套 Current 或無法唯一定位時停止，不自行選較新檔名、修改時間或較方便的資料。
<a id="a1-4"></a>
### A1.4｜新對話與交接最低資料
<a id="a1-4-01"></a>
#### A1.4-01｜Handoff Contract
| 必須攜帶 | 最低內容 |
| --- | --- |
| Target | Spreadsheet ID、Environment、分頁 title／sheetId、range／主鍵 |
| 任務 | 目的、Write Type、Expected、允許修改範圍與禁止事項 |
| Authority／Source | Owner／授權來源、Canonical Source、Candidate／Production 身分 |
| 目前狀態 | 已完成、未完成、最後成功 Readback、Remaining Gap、Stop Point |
| 技術方法 | 已使用的 Connector／API／Method、Request Shape、Known Limits |
| Evidence／Recovery | Actual、錯誤、Backup／Recovery Source、Repair／Rollback 狀態 |
	禁止事項｜不得只說『接著做』而沒有 Target、目前狀態與 Stop Point；不得把聊天摘要當作正式 Source；不得因工具曾成功就假設目前 Environment 仍可執行。
<a id="a1-5"></a>
### A1.5｜全文完成條件
<a id="a1-5-01"></a>
#### A1.5-01｜導航是否完成
只有當讀者能從 [A1](00-navigation.md#a1) 唯一走到正確 B2／[C3](04-rules-r01-r04.md#c3)／[D4](09-build-entry-r01-r12.md#d4)／[E5](12-terms-and-naming.md#e5) 入口，且每個操作章都能回到明確的 Readback、完成、停止或修復位置，全文導航才算完整。
本手冊不以『看起來完成』作結；所有寫入與結構操作都必須有 Actual、Guard、Evidence 與可追溯的下一步。

### 具體操作快速入口（先完成適用 Rule 與備份）

- XLSX 日期匯入後空白、零與公式空白：[日期／型態](14-operational-cells-and-batches.md#date-import-and-typed-blanks)。
- 公式傳送、下拉、Note、Named Range、Freeze：[公式與驗證](14-operational-cells-and-batches.md#formula-validation-notes)。
- 欄寬列高、格式 guard、解析錯誤：[格式與錯誤](14-operational-cells-and-batches.md#format-and-error-diagnosis)。
- Row Group Before、After、成員可見性及跨 Session：[RF08 驗收](13-operational-structure-and-row-groups.md#rf08-before-after-acceptance)。
- 原生候選與有限容量遷移：[候選及對帳](14-operational-cells-and-batches.md#candidate-migration-reconciliation)。
- 進度文字條：[RF01](08-reference-progress-display-profile.md#c3-3-rf01)。

Rule 提供准入與操作責任；Case／Reference 提供具體方法、歷史成敗、排錯和驗收，不是第二授權。建置規格缺口回 D4，核准後回 B2-B；AI 先查技術證據，不要求使用者填工程表。
