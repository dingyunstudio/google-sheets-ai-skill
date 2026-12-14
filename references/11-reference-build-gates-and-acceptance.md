> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="d4-3"></a>
## **D4.3｜Reference｜完整清單、矩陣與驗收資料**

本區保存完整輸入清單、Mapping／Manifest 欄位、Entry Gate、驗收矩陣與最低 Readback 資料。

<a id="d4-3-rf01"></a>
### **D4.3-RF01｜Migration Readiness、Inventory 與 Canonical Mapping**

本章是 [D4](09-build-entry-r01-r12.md#d4) 唯一的 Migration 準備與 Mapping Reference。依使用情境分成三種模式：先判斷是否可開始、再確認 Source／Target 輸入完整，最後建立唯一 Canonical Mapping Template。三種模式可依任務階段查閱，但不得各自維護平行 Mapping。

<a id="d4-3-rf01-01"></a>
##### **D4.3-RF01.01｜模式 A：Migration Readiness Checklist**

* 來源與目標欄位對應表已完成，且每個來源欄位都有處理方式。  
* 主鍵、外鍵、重複資料、空值語意與狀態值轉換規則已確認。  
* 備份、候選副本、回復方式與停止點已準備。  
* 公式、資料驗證、保護、篩選、群組、條件格式等非純資料項目已列入驗證範圍。  
* 已定義批次大小、Readback 級別、例外處理與接受門檻。  
* 正式版本不會因搬移而破壞既有連結、權限或下游自動化。

<a id="d4-3-rf01-02"></a>
##### **D4.3-RF01.02｜模式 B：Source／Target Inventory 與開始前資料**

* 來源工作簿與版本已鎖定，原始檔保持不可變並有可用備份。  
* 來源分頁、欄位與目標分頁、欄位之間的 Mapping 已逐項確認。  
* 識別碼保留、重新建立或對照的規則已說明。  
* UNKNOWN、無法驗證、空白與不適用資料的處理方式已定義。  
* 公式、資料驗證、命名範圍、保護、群組與隱藏狀態已納入 Manifest。  
* 已有驗收清單、停止條件與 Rollback 來源。

<a id="d4-3-rf01-03"></a>
##### **D4.3-RF01.03｜模式 C：Canonical Mapping Template 與遷移輸入**

* 來源工作簿與目標 Candidate 的唯一檔案 ID、環境與版本。  
* 來源分頁、欄位、資料型態、公式、驗證、保護、群組與外部依賴清單。  
* Source → Target 分頁／欄位 Mapping，以及每一欄位的轉換規則。  
* ID 保留或重新建立規則；狀態值、日期、空值與布林值的正規化規則。  
* Unknown、Unverifiable、Not Applicable 與無法重建歷史的處理方式。  
* Before Manifest、Backup／Recovery Source、Acceptance Criteria 與 Rollback Plan。

**返回導航｜先依 R12 確認 Mapping 原則；RF01.01 判斷是否可開始，RF01.02 確認輸入完整，RF01.03 建立唯一 Mapping；完成後依 R22 分批遷移與 Reconciliation。治理權限不足時返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="d4-3-rf04"></a>
### **D4.3-RF04｜Approved Build 技術建置 Gate**

本 Gate 只判斷核准規格是否已具備安全施工與驗證條件，不取代 [B2-B](03-multi-sheet-and-structure.md#b2-b) 的治理准入 Gate。Specification Draft 不需要通過本 Gate；只有要建立或修改 Candidate 的 Approved Build 才需逐項通過。

* 目標、範圍、Owner、授權、環境與禁止事項明確。  
* 工作簿結構、欄位定義、允許值、公式來源與保護需求已有核准版本。  
* Candidate、Backup／Recovery Source 與測試資料已準備。  
* Acceptance Criteria、Readback 等級、Manifest 與失敗停止條件已定義。  
* 既有正式工作簿不會被拿來當逐步試作場所。

**返回導航｜Specification Draft 不使用本 Gate；Approved Build 全項通過後轉 [D4.1-R21](10-build-r13-r22.md#d4-1-r21) 或 R22，任一項未通過則停止施工。**

<a id="d4-3-rf06"></a>
### **D4.3-RF06｜候選工作簿驗收門檻與完整驗收**

本章同時承接原驗收門檻與候選工作簿完整驗收，不再維護空白或平行 Gate。驗收結果只能是 PASS、PARTIAL 或 FAIL；未完成必要 Readback、存在未解決的關鍵差異、越界修改、來源不可追溯或 Recovery 不可用時，不得判定 PASS。

<a id="d4-3-rf06-01"></a>
##### **D4.3-RF06.01｜驗收判定門檻**

* PASS：所有必要結構、資料、公式、Validation、Protection、View、Readback、Manifest、追溯與 Recovery 條件均通過，且沒有未解決的關鍵差異。  
* PARTIAL：只有部分檢查通過，或仍有非關鍵但未完成項目；必須列出 Remaining Gap、Owner 與下一步，不得推進發布審查。  
* FAIL：任一必要條件失敗、越界、來源不明、Readback 不足、關鍵差異未解決或 Recovery 不可用；立即停止並返回對應 Rule 修復。  
* 即使結果為 PASS，也只能推進至 VERIFIED\_CANDIDATE 或 READY\_FOR\_RELEASE\_REVIEW；[D4](09-build-entry-r01-r12.md#d4) 不直接宣告 RELEASED。

| 面向 | 最低驗收要求 |
| :---- | :---- |
| 結構 | 必要分頁與欄位存在；名稱、順序與資料型別符合規格 |
| 資料 | 筆數合理；主鍵唯一；必要關聯、狀態與空值處理正確 |
| 公式／投影 | 公式範圍完整，沒有錯誤值或人工覆寫 |
| 驗證／保護 | 資料驗證、保護範圍、凍結、篩選與群組符合預期 |
| 來源追溯 | 可從目標資料回查來源與轉換規則 |
| 可復原性 | 保留原始來源與候選版本，已確認回復步驟 |
| 正式化 | 讀回與差異檢查通過，使用者已核准投入正式使用 |

* 所有核准分頁、標題、欄位、Named Range 與必要 View 存在。  
* 主鍵唯一、關聯可解析、必要欄位與資料型態符合規則。  
* 資料驗證、公式、保護、群組、凍結與條件格式符合預期。  
* 公式與 View 可涵蓋預期資料範圍，沒有把衍生結果變成人工正式來源。  
* 核心使用情境可執行，且未授權範圍保持不變。  
* Readback、Guard、Manifest、錯誤情境與 Recovery 測試完成。

<a id="d4-3-rf06-02"></a>
##### **D4.3-RF06.02｜Readback、追溯與正式化條件**

29. 抽樣與整批 Readback，確認資料邊界及來源可追溯。  
30. 通過驗收後才建立或切換正式工作簿。

只有完成抽樣與整批 Readback、確認資料邊界與來源可追溯，並通過其餘候選驗收條件後，才能將狀態推進為 READY\_FOR\_RELEASE\_REVIEW；不得在 [D4](09-build-entry-r01-r12.md#d4) 直接標示 RELEASED。

**返回導航｜先依本章判定 PASS／PARTIAL／FAIL；技術 Readback 等級查 [C3.1-R04.01](04-rules-r01-r04.md#c3-1-r04-01)，完成狀態與是否可返回 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) 查 RF07。不得在 [D4](09-build-entry-r01-r12.md#d4) 直接宣告 RELEASED。**

<a id="d4-3-rf07"></a>
### **D4.3-RF07｜D4 完成狀態與發布返回條件**

本章不定義技術 Readback 等級。RB1～RB5 與實際讀回範圍統一查 [C3.1-R04.01](04-rules-r01-r04.md#c3-1-r04-01)；本章只根據規格核准、Candidate 建置、RF06 驗收與 Evidence 完整度，判定 [D4](09-build-entry-r01-r12.md#d4) 的完成狀態及是否可返回 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6)。

| 操作 | 最低讀回內容 |
| :---- | :---- |
| Create | 完整新列、主識別欄位、必要關聯欄位 |
| Update | 識別欄位、實際更新欄位、左右邊界 Guard |
| Append | 完整新增列與其識別或時間欄位 |
| 公式／驗證 | 目標範圍、公式或規則內容、實際顯示結果 |
| 結構操作 | 變更前後 Manifest 或同等結構清單 |

**[D4](09-build-entry-r01-r12.md#d4) 完成狀態**

* DRAFT\_SPEC：技術規格草案，可供比較與核准；禁止施工。  
* APPROVED\_SPEC：規格已核准，但尚未建立 Candidate。  
* BUILT\_UNVERIFIED：Candidate 已建置，Readback／Acceptance 尚未完成。  
* VERIFIED\_CANDIDATE：Candidate 的資料、結構、公式、驗證、權限與 Recovery 已通過。  
* READY\_FOR\_RELEASE\_REVIEW：技術證據完整，可返回 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) 進行發布判定；此狀態本身不等於 RELEASED。

**返回導航｜技術 Readback 不足：回 [C3.1-R04.01](04-rules-r01-r04.md#c3-1-r04-01) 與對應 [C3](04-rules-r01-r04.md#c3) Rule；RF06 未達 PASS：回對應 [D4](09-build-entry-r01-r12.md#d4) Rule 修復；只有 READY\_FOR\_RELEASE\_REVIEW 可返回 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6)，由 B2 決定 Release、Return、Rollback 或 Stop。**

<a id="d4-3-rf08"></a>
### **D4.3-RF08｜核准工作簿結構與 Manifest**

工作簿的正式結構不能以固定分頁數量、舊截圖或記憶判斷。實際分頁名稱、順序、用途與保護方式，應以目前核准的結構清單或 Manifest 為準。

<a id="d4-3-rf08-01"></a>
##### **D4.3-RF08.01｜Manifest 最低內容**

* 工作簿名稱、檔案 ID、環境與版本識別。  
* 每張分頁的正式名稱、sheetId、順序與主要責任。  
* 是否為 Source、View、System、Archive 或暫存／測試分頁。  
* 主要列粒度、主鍵、可寫模式、Owner 與保護要求。  
* 重要公式區、Named Range、資料驗證、群組、凍結列欄與條件格式。  
* 建立日期、最後驗證日期及對應的 Recovery Source。

<a id="d4-3-rf08-02"></a>
##### **D4.3-RF08.02｜操作前後使用方式**

* 操作前先讀取目前實際結構，與核准 Manifest 比對。  
* 新增、刪除、改名、移動或複製分頁前，先確認是否已有明確授權。  
* 結構操作完成後重新讀取分頁清單與受影響結構，不只確認畫面看起來正確。  
* 若實際結構與 Manifest 不一致，先停止並回報差異；不得自行把其中一方視為最新版本。  
* 歷史上曾有多少張分頁只能作背景資料，不能直接當成目前施工規格。

**返回導航｜規劃新工作簿讀 [D4.1-R11](09-build-entry-r01-r12.md#d4-1-r11)、R13、R14、R20；結構變更讀 R09；核准 Manifest 後轉 R21 建置。**

<a id="d4-3-rf09"></a>
### **D4.3-RF09｜分頁責任矩陣**

每張正式分頁應有一個可查閱的責任定義。矩陣不是固定要求工作簿一定要有多少張 Sheet，而是協助 AI 在操作前快速判斷：這張表保存什麼、誰能寫、應怎麼驗證，以及失敗時去哪裡復原。

<a id="d4-3-rf09-01"></a>
##### **D4.3-RF09.01｜建議矩陣欄位**

* 正式分頁名稱與 sheetId。  
* 主要責任與每列代表的對象／事件。  
* 分類：Current、Event、Registry、Link、View、System、Archive 或 Temporary。  
* Source／Derived、Canonical Source 與主要 Consumer。  
* 主鍵、主要外鍵或關聯鍵。  
* 寫入模式：Create、Bounded Update、Append、Supersede、Read-only 或 Structure-controlled。  
* Owner、Writer、Reviewer 與保護方式。  
* 最低 Readback、結構驗證與 Recovery Source。  
* 相關公式、驗證、Named Range、群組或外部依賴。

<a id="d4-3-rf09-02"></a>
##### **D4.3-RF09.02｜操作前使用方式**

* 先在矩陣中找到目標分頁，確認任務是否符合它的主要責任。  
* 確認目標欄位屬於人工輸入、受保護定義、歷史事件或衍生內容。  
* 依寫入模式選擇對應操作規則，不因畫面可編輯就直接寫入。  
* 矩陣與實際工作簿不一致時，先停止並讀取／回報差異。

<a id="d4-3-rf09-03"></a>
##### **D4.3-RF09.03｜維護與重新驗證**

* 新增、刪除、改名、移動、拆分或合併分頁後更新矩陣。  
* 欄位責任、Owner、公式來源、保護或寫入模式改變後重新驗證。  
* 定期檢查沒有 Owner、沒有正式來源、同時被多處人工維護或已無 Consumer 的分頁。  
* 矩陣只能記錄已核准的目前結構；候選設計與未決問題應分開標示。

**返回導航｜用矩陣確認每張分頁的 Source／View／System、粒度、Owner 與寫入模式；需要分頁細項轉 [D4.1-R13](10-build-r13-r22.md#d4-1-r13)。**

<a id="d4-3-rf10"></a>
### **D4.3-RF10｜名詞與命名查詢入口**

[D4](09-build-entry-r01-r12.md#d4) 不另行維護名詞定義。工作簿、分頁、Current、Event、Registry、Link、View、System、Mapping、Manifest、Candidate、Migration、Readback、Gate、Recovery 與 Supersede 等正式語意，統一查閱 [E5.1-R01](12-terms-and-naming.md#e5-1-r01)。

**下一步導航｜查名詞定義、中文／英文對照、Alias 或正式語意：前往 [E5.1-R01](12-terms-and-naming.md#e5-1-r01)；查這些名詞如何搭建：返回 [D4.1](09-build-entry-r01-r12.md#d4-1) 對應 Rule；查平台操作方法：前往 [C3](04-rules-r01-r04.md#c3)。**

### Reconciliation 計數約束

同一批 source rows 以成功、失敗、跳過等互斥 outcome 對帳；若某來源值已明確核准映射 UNKNOWN 且成功寫入，UNKNOWN 是成功子集（另列狀態分布），不能再加到總筆數。新未映射值另列 STOP，送出前不得寫。具體批次、型別、公式、Note 與來源追溯方法見 [候選及遷移對帳](14-operational-cells-and-batches.md#candidate-migration-reconciliation)。
