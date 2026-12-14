> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="d4"></a>
# **D4｜怎麼搭建｜工作簿結構、分頁、欄位與候選建置規格**

**Rule／Case／Reference 分工**

| 類型 | 應保存的內容 |
| :---- | :---- |
| **Rule** | 確立現行操作方法、准入、授權、驗證與停止條件。 |
| **Case** | 單一具名情境的成功／失敗結果，用來說明 Rule 在特定情境中的實際結果與限制。 |
| **Reference** | 通用操作範例、Request、Readback、診斷、建置模板及既有證據的能力邊界。依本次任務或問題選讀。 |

**使用邊界｜先依適用 Rule 確認當次條件。需要具體 Request、讀回或替代方法時，依 [A1 問題分流](00-navigation.md#operational-navigation) 加讀操作 Reference；建置依 D4 指定的支援參考。授權、驗收和停止條件由適用 Rule 判定。**

##### **本段定位**

[D4](09-build-entry-r01-r12.md#d4) 用於把 [B2-B](03-multi-sheet-and-structure.md#b2-b) 已核准的工作簿設計，轉成可建立、可驗證、可重建的實體搭建規格。適用於新建正式範本、建立 Candidate Workbook、調整分頁或欄位結構、設計公式／驗證／View、準備 Migration／Mapping，以及建立 Manifest、Acceptance 與 Readback 規格。

##### **何時進入 D4**

[D4](09-build-entry-r01-r12.md#d4) 有兩種使用模式。Specification Draft 用於把已確認的需求與責任邊界整理成可核准的技術規格，只能唯讀分析、比較方案與產出草案，不得施工。Approved Build 用於依已核准規格建立或修改 Candidate，必須先通過 [B2-B](03-multi-sheet-and-structure.md#b2-b) 的治理准入 Gate，並在 [D4](09-build-entry-r01-r12.md#d4) 內完成技術建置 Gate、Readback 與 Acceptance。

##### **Specification Draft｜唯讀規劃，不施工**

適用於需求、Owner、Canonical Source 與禁止範圍已確認，但 Sheet、Field、Formula、Validation、View、Manifest 或 Mapping 尚待整理時。輸出只能標示 DRAFT\_SPEC，不得建立正式工作簿、修改 Production 或宣告技術 Gate 已通過。

##### **Approved Build｜核准後建置**

適用於 [B2-B](03-multi-sheet-and-structure.md#b2-b) 已完成治理准入，且目前使用的是核准版本、具名 Candidate、可用 Recovery Source 與明確施工授權。建置後仍需通過 [D4.3-RF04](11-reference-build-gates-and-acceptance.md#d4-3-rf04) 技術建置 Gate 與後續 Acceptance，才能返回 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) 進行發布判定。

##### **D4 主要回答**

* 工作簿、分頁與欄位應採用什麼實體結構，以及每列代表什麼。  
* Canonical Source、Projection／View、Current、Event、Registry、Link 與 System 分頁如何分工。  
* 欄位需要哪些資料型態、允許值、Null 語意、公式、驗證、保護、命名與可寫責任。  
* Candidate Workbook 應依什麼順序建立、測試、讀回與修復。  
* Migration 應如何定義 Source→Target Mapping、ID、Unknown、Provenance、批次與 Reconciliation。  
* Manifest、Acceptance Criteria、Readback Profile 與正式化前證據應包含哪些欄位。

##### **閱讀方式**

先讀 [D4.0](09-build-entry-r01-r12.md#d4-0) 確認入口與停止條件；再讀 [D4.1](09-build-entry-r01-r12.md#d4-1) Rule 取得現行搭建規格。具體操作參考請查 [結構與 Row Group](13-operational-structure-and-row-groups.md#structure-readback)、[候選建置及遷移](14-operational-cells-and-batches.md#candidate-migration-reconciliation)。需要完整清單、矩陣、Manifest、Mapping 或驗收資料時讀 [D4.3](11-reference-build-gates-and-acceptance.md#d4-3) Reference。Case 與 Reference 不得取代 Rule，也不得自行擴大為 Production 授權。

**責任邊界**

[D4](09-build-entry-r01-r12.md#d4) 不重新決定治理理由、生命週期、變更核准、正式來源權威或發布授權；這些判斷由 [B2-B](03-multi-sheet-and-structure.md#b2-b) 負責。[D4](09-build-entry-r01-r12.md#d4) 完成搭建或驗收規格後，必須返回 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6)，由 [B2-B](03-multi-sheet-and-structure.md#b2-b) 依 Actual、Evidence、Recovery 與 Gate 結果決定 Release、Return、Rollback 或 Stop。

<a id="d4-0"></a>
## **D4.0｜B2-B → D4 入口契約與總導航**

治理准入 Gate（[B2-B](03-multi-sheet-and-structure.md#b2-b)）：確認為何要做、誰核准、哪一份來源有效、允許改什麼、使用哪個 Candidate／Recovery Source，以及是否准許進入技術規格或建置。Specification Draft 可在治理問題與責任邊界已確認後進入；Approved Build 必須取得完整治理准入。

| 目前需要 | 正式入口 | 在該入口查看 | 完成後返回 |
| :---- | :---- | :---- | :---- |
| **需要直接搭建或修改工作簿結構** | [D4.1](09-build-entry-r01-r12.md#d4-1)｜Rule | 依具名 Rule 取得可直接執行的最低規格；一般施工以 Rule 為第一入口 | 完成 Specification／Build 後回 [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5) 或 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| **需要完整模板、矩陣或驗證證據** | [D4.3](11-reference-build-gates-and-acceptance.md#d4-3)｜Reference | 查 Mapping、Gate、Acceptance、狀態、Manifest、責任矩陣及詳細證據 | 回對應 [D4.1](09-build-entry-r01-r12.md#d4-1) Rule；READY\_FOR\_RELEASE\_REVIEW 後回 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| **需要平台 API／Connector 實際方法** | [C3.1](04-rules-r01-r04.md#c3-1)｜Rule | 查 Request、Metadata、Readback、Structure Operation 與 Capability Gate | 回 [D4](09-build-entry-r01-r12.md#d4) 完成搭建驗證，再回 [B2-B](03-multi-sheet-and-structure.md#b2-b) |
| **需要通用 Candidate／Migration／Row Group 實例** | [候選建置與對帳](14-operational-cells-and-batches.md#candidate-migration-reconciliation) · [結構讀回](13-operational-structure-and-row-groups.md#structure-readback) | 先建後刪、實際 ID、容量、分批對帳、群組 Before／After 與失敗停點 | 回適用 D4.1 Rule／D4.3 Acceptance；不代替 B2-B 授權 |
| **需要名詞、Alias 或命名規範** | [E5.1-R01](12-terms-and-naming.md#e5-1-r01) | 查 Current 定義、Canonical Value、Display Label、Deprecated／Superseded | 回原 [D4](09-build-entry-r01-r12.md#d4) Rule 或 [B2-B](03-multi-sheet-and-structure.md#b2-b) 判定點 |

* 停止條件：若需求目的、Owner、Canonical Source、版本、禁止範圍或治理決策不明，返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)；若只是技術欄位、方法或驗收格式尚未完成，可留在 Specification Draft，不得自行轉成 Approved Build。

| 區塊 | 正式責任 | 使用方式 |
| :---- | :---- | :---- |
| **[D4.1](09-build-entry-r01-r12.md#d4-1)｜Rule** | 已驗證後整理出的完整、可直接執行搭建方法 | 一般建置先讀 Rule；遇到具體方法、排錯或驗收問題，主動查下列操作 Reference |
| **[D4.3](11-reference-build-gates-and-acceptance.md#d4-3)｜Reference** | Rule 形成過程的完整模板、矩陣、驗證證據與能力邊界 | Mapping、建置 Gate 或驗收有需要時依規則讀取 |
| **[C3](04-rules-r01-r04.md#c3)** | 實際 Google Sheets API／Connector／Metadata／Readback 方法 | [D4](09-build-entry-r01-r12.md#d4) 需要技術施工或驗證時進入，完成後回 [D4](09-build-entry-r01-r12.md#d4) |
| **[B2-B](03-multi-sheet-and-structure.md#b2-b)** | 治理准入、Authority、Source、Candidate Gate 與 Release 決定 | [D4](09-build-entry-r01-r12.md#d4) 不能取代治理核准；完成後必須返回 |
| **[E5](12-terms-and-naming.md#e5)** | 名詞、命名、Alias 與唯一 Current 定義 | 名詞衝突時停止並查 [E5](12-terms-and-naming.md#e5) |

##### **D4 找不到答案時怎麼處理**

* 先判斷缺的是哪一類答案，不得因 [D4](09-build-entry-r01-r12.md#d4) 沒有內容就直接判定整本手冊沒有規則。  
* 缺搭建規格：先查 [D4.1](09-build-entry-r01-r12.md#d4-1) Rule，再查 [D4.3](11-reference-build-gates-and-acceptance.md#d4-3) Reference；Case 只提供情境證據，不作唯一現行定義。  
* 缺實際操作方法、Connector／API、Payload、Structure Operation 或 Recovery 技術：轉 [C3](04-rules-r01-r04.md#c3)。[D4](09-build-entry-r01-r12.md#d4) 沒有答案，不代表 [C3](04-rules-r01-r04.md#c3) 沒有已驗證方法。  
* 缺治理決策、Authority、生命週期、核准或發布判定：返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。  
* 連任務入口或應閱讀哪一段都無法判斷：返回 [A1](00-navigation.md#a1)。

##### **Rule／Case／Reference 衝突處理**

Rule 是 [D4](09-build-entry-r01-r12.md#d4) 的現行搭建原則；Reference 保存完整欄位、矩陣與清單；Case 保存具名情境與 Evidence。若三者不一致，先停止使用衝突內容，不可自行選較完整、較新或較方便的一方。先判斷是否只是操作方法差異：若是，查 [C3](04-rules-r01-r04.md#c3)；若涉及規格、Owner、Authority 或發布責任，建立 Conflict 並返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)／文件 Owner 確認唯一現行來源。

##### **D4 快速任務導航**

| 我要完成的工作 | 前往章節 | 在該章查看 |
| :---- | :---- | :---- |
| 新增或規劃分頁 | [D4.1-R01](09-build-entry-r01-r12.md#d4-1-r01)、R13 | 新增前判斷、分頁功能類型、列粒度、Source／View／System 責任。 |
| 新增欄位或調整欄位責任 | [D4.1-R02](09-build-entry-r01-r12.md#d4-1-r02)、R14 | 欄位用途、型態、Null、Owner、Writer、回填與資料結構契約。 |
| 判斷哪些範圍可以寫 | [D4.1-R03](09-build-entry-r01-r12.md#d4-1-r03) | 識別、定義、日常操作與系統衍生欄位的可寫邊界。 |
| 建立 Validation | [D4.1-R04](09-build-entry-r01-r12.md#d4-1-r04)、R05 | 共同前提、允許值、錯誤處理、套用範圍與 Readback。 |
| 建立公式或 Projection | [D4.1-R04](09-build-entry-r01-r12.md#d4-1-r04)、R06、R17 | 來源契約、公式依賴、刷新、過期、不一致與修復。 |
| 建立 View／報表 | [D4.1-R04](09-build-entry-r01-r12.md#d4-1-r04)、R07、R08、R17 | View 的資料責任、最小建置入口、衍生欄位與保護。 |
| 修改既有資料結構 | [D4.1-R09](09-build-entry-r01-r12.md#d4-1-r09)、R14 | 結構差異、相依物件、Candidate、Manifest 與驗證；[群組結構與讀回](13-operational-structure-and-row-groups.md#structure-readback)。 |
| 建立 Candidate Workbook | [D4.1-R10](09-build-entry-r01-r12.md#d4-1-r10)、R21；[D4.3-RF04](11-reference-build-gates-and-acceptance.md#d4-3-rf04)、RF06、RF07 | 候選環境、建置順序、技術 Gate、Acceptance、Readback 與完成狀態；[候選建置實例](14-operational-cells-and-batches.md#candidate-migration-reconciliation)。 |
| 建立全新工作簿 | [D4.1-R11](09-build-entry-r01-r12.md#d4-1-r11)、R20；[D4.3-RF08](11-reference-build-gates-and-acceptance.md#d4-3-rf08)～RF09 | 工作簿最低結構、命名、Manifest 與分頁責任矩陣。 |
| 建立 Migration／Mapping | [D4.1-R12](09-build-entry-r01-r12.md#d4-1-r12)、R22；[D4.3-RF01](11-reference-build-gates-and-acceptance.md#d4-3-rf01) | 唯一 Mapping Template、批次、Unknown、Provenance、Reconciliation；[跨簿遷移實例](14-operational-cells-and-batches.md#cross-workbook-migration)。 |
| 建立單一狀態欄位 | [D4.1-R15](10-build-r13-r22.md#d4-1-r15) | 狀態值、轉換規則、寫入者、證據與停止條件。 |
| 建立多軸狀態模型 | [D4.1-R16](10-build-r13-r22.md#d4-1-r16) | 工作、執行、授權、發布、驗證狀態軸與安全更新順序。 |
| 建立 Event 歷史 | [D4.1-R13.02](10-build-r13-r22.md#d4-1-r13-02)、R18 | 事件列粒度、只新增原則、分群方式與共同安全規則。 |
| 建立或拆分 Registry | [D4.1-R13.03](10-build-r13-r22.md#d4-1-r13-03)、R19 | 正式清單用途、唯一 ID、有效狀態、拆分與寫入驗證。 |
| 建立 Link 關聯 | [D4.1-R13.04](10-build-r13-r22.md#d4-1-r13-04)、R14 | 多對多關聯列、角色、順序、有效期間與正式來源。 |
| 查完整清單、矩陣或名詞 | [D4.3-RF01](11-reference-build-gates-and-acceptance.md#d4-3-rf01)、RF04、RF06～RF10 | Migration 清單、Gate、驗收、Readback、Manifest、矩陣與 [D4](09-build-entry-r01-r12.md#d4) 語彙。 |

使用方式：從下方任務導航表選擇目前要完成的工作，再進入指定 Rule；需要完整欄位、矩陣、Mapping、Manifest 或驗收條件時，再讀對應 Reference；遇到具體操作則加讀 [建置與遷移](14-operational-cells-and-batches.md#candidate-migration-reconciliation)、[群組建立與收合](13-operational-structure-and-row-groups.md#create-and-collapse) 或 [公式、Validation 與 Note](14-operational-cells-and-batches.md#formula-validation-notes)。歷史拆分與重整紀錄不作第二套入口。

<a id="d4-1"></a>
## **D4.1｜Rule｜搭建規格**

本區保存可直接套用的工作簿、分頁、欄位、公式、驗證、View、結構、Candidate 與 Mapping 搭建規則。

**[D4](09-build-entry-r01-r12.md#d4) Specification Minimum Record**

* Spec ID、名稱、版本、狀態與適用 Environment。  
* Artifact／Workbook／Sheet／Range 身分與用途。  
* 每列粒度、Canonical Source、Owner、Writer、Reviewer 與禁止範圍。  
* 欄位、資料型態、允許值、Null 語意、公式／人工維護方式。  
* Validation、Protection、View、Named Range、Group、外部依賴與 Recovery Source。  
* Candidate、Mapping／Manifest、Acceptance、Readback、停止條件與下一個允許動作。

<a id="d4-1-r01"></a>
### **D4.1-R01｜我要新增分頁**

先確認需求是否其實只需要 View、Filter View、命名範圍或既有分頁的新區塊。只有責任、粒度、Owner 或寫入模式明顯不同時才新增 Source Sheet。

建立前定義名稱、用途、每列代表什麼、欄位、主鍵、可寫者、保護、公式、驗證與資料來源；先在候選環境建立並驗證，再套用正式檔。

**下一步導航｜要選擇分頁功能與責任，讀 [D4.1-R13](10-build-r13-r22.md#d4-1-r13)；要定義欄位與結構契約，讀 R02、R14；形成草案後，Specification Draft 回 [B2-B](03-multi-sheet-and-structure.md#b2-b) 核准，Approved Build 轉 R21。**

<a id="d4-1-r02"></a>
### **D4.1-R02｜新增欄位**

確認欄位用途、Logical Name、資料型別、允許值、Null 語意、Owner、可寫者、公式／人工維護方式及既有列的回填策略。新增後檢查欄位位置、公式、驗證、保護、Filter、View 與外部引用。

**下一步導航｜要確認可寫邊界，讀 [D4.1-R03](09-build-entry-r01-r12.md#d4-1-r03)；要補資料結構契約，讀 R14；欄位涉及公式、Validation 或 View，分別轉 R04～R08、R17。**

<a id="d4-1-r03"></a>
### **D4.1-R03｜可寫範圍分類**

* 識別欄位：例如主鍵、穩定 ID、建立來源。建立後原則上受保護，除非有明確修復授權。  
* 定義欄位：例如欄位規格、狀態值定義、資料字典。只能依核准的設計或變更決策修改。  
* 日常操作欄位：任務執行時最常被更新的欄位；仍需限定列、欄與資料範圍。  
* 系統衍生欄位：例如公式結果、查詢結果、彙整值、最新狀態投影。不得用人工值覆蓋。  
* 歷史／事件紀錄：採新增而非覆寫；修正應新增更正紀錄並保留原始紀錄。  
* 結構與保護設定：包含分頁、欄位、命名範圍、資料驗證、篩選器、群組、保護與凍結窗格；需另有結構變更授權。

**下一步導航｜確認可寫範圍後，依任務轉新增欄位 R02、Validation R05、公式 R06、View R08；若權責或禁止範圍仍不明，返回 [B2-B](03-multi-sheet-and-structure.md#b2-b) 治理准入。**

<a id="d4-1-r04"></a>
### **D4.1-R04｜我要先檢查公式、Validation 與 View 的共同前提**

* □ 公式來源、填滿範圍、相對／絕對參照與錯誤值已確認。  
* □ 資料驗證的允許值、拒絕或警告模式、套用範圍已確認。  
* □ 檢視與報表沒有成為第二個人工維護來源。

**下一步導航｜Validation 讀 [D4.1-R05](09-build-entry-r01-r12.md#d4-1-r05)；公式／Projection 讀 R06、R17；View／報表讀 R07、R08、R17；共同前提不成立時停止建置。**

<a id="d4-1-r05"></a>
### **D4.1-R05｜資料驗證**

* 驗證規則依資料定義建立，不依顏色或畫面外觀判斷。  
* 主鍵、關聯欄位、必填欄位、日期、數字、枚舉值與格式限制分開驗證。  
* 資料驗證可阻擋明顯錯誤，但不能取代人工判斷與業務審核。  
* 驗證失敗時應標示問題、停止後續批次或建立例外清單，不自動改成猜測值。  
* 新增或修改驗證規則後，要測試有效值、無效值、空白、貼上與批量寫入情境。

**下一步導航｜完成 Validation 規格後，公式相依讀 R06、R17；在 Candidate 套用讀 R21；驗證結果查 [D4.3-RF06](11-reference-build-gates-and-acceptance.md#d4-3-rf06)、RF07。 涉及治理准入、正式來源或發布判定時返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="d4-1-r06"></a>
### **D4.1-R06｜公式與投影**

* 公式、QUERY、FILTER、ARRAYFORMULA、樞紐分析或彙整結果都屬衍生資料。  
* 衍生欄位必須能指出來源分頁、來源欄位、計算邏輯與最後更新時間。  
* 不得以手動輸入覆蓋公式結果來掩蓋來源錯誤。  
* 公式變更需檢查首列、末列、空白列、新增列、排序、篩選與跨分頁引用。  
* 大量重算後需確認錯誤碼、空結果、循環參照、範圍漏填與效能問題。

**下一步導航｜要建立完整 Formula／Projection 契約讀 R17；要在 Candidate 施工讀 R21；公式 Readback 與驗收查 RF06、RF07。 涉及治理准入、正式來源或發布判定時返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="d4-1-r07"></a>
### **D4.1-R07｜檢視頁與報表**

* 檢視頁只用於閱讀、篩選、排序、彙整或工作排程，不作唯一正式資料來源。  
* 需要人工輸入時，應明確標示可編輯區，並與衍生區隔離。  
* 若檢視結果與來源資料衝突，以正式來源為準；檢視頁顯示警告，不自行修正來源。  
* 建立檢視時要記錄篩選條件、排序、欄位選擇與來源範圍，避免讀者誤解為完整資料。

**下一步導航｜要新增 View 讀 [D4.1-R08](09-build-entry-r01-r12.md#d4-1-r08)；要處理公式、刷新與過期讀 R17；要確認 Source／View 分工讀 R13.05、R14。**

<a id="d4-1-r08"></a>
### **D4.1-R08｜新增 View 或檢視頁**

定位：本章是「新增 View」的最小建置入口。View／報表的資料責任與安全規則查 [D4.1-R07](09-build-entry-r01-r12.md#d4-1-r07)；公式、Projection、刷新、過期與修復的完整設計查 [D4.1-R17](10-build-r13-r22.md#d4-1-r17)。

先指定 canonical source、篩選／彙整邏輯、刷新方式、時間戳與唯讀保護。View 不得成為新的人工真實來源；與來源衝突時顯示警告，不自動覆寫來源。

**下一步導航｜先依 R07 確認 View 責任，再依 R17 定義公式、刷新、人工欄位與修復；進入建置時轉 R21。 涉及治理准入、正式來源或發布判定時返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="d4-1-r09"></a>
### **D4.1-R09｜修改資料結構**

結構包括欄位順序、主鍵、關聯、命名範圍、群組、合併、保護與資料驗證。任何變更都需 Before／After 結構清單、候選測試、Rollback 與 Readback；不得只看畫面判定成功。

**下一步導航｜先依 R14、RF08 比對核准結構與 Manifest；規格核准後在 Candidate 依 R21 建置，完成後依 RF06、RF07 驗收。 涉及治理准入、正式來源或發布判定時返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="d4-1-r10"></a>
### **D4.1-R10｜我要判斷何時需要 Candidate Workbook**

本章只判斷是否需要 Candidate，以及 Candidate 的最低身分與隔離邊界。凡涉及新工作簿、結構調整、Migration、公式／Validation／Protection 變更，或無法在單一低風險 Write Unit 完成的修改，應使用具名 Candidate；不得在 Production 逐步試作。實際建立順序、階段檢查與驗收流程統一由 [D4.1-R21](10-build-r13-r22.md#d4-1-r21) 負責。

**下一步導航｜需要 Candidate：先查 RF04 技術建置 Gate，再依 R21 施工；不需要 Candidate 的限定修改，返回 [C3](04-rules-r01-r04.md#c3) 選擇安全操作方法。涉及治理准入、正式來源或發布授權時返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="d4-1-r11"></a>
### **D4.1-R11｜建立新工作簿**

優先從已驗證範本或候選工作簿建立，不在正式資料夾中逐步拼裝。建立後確認擁有者、共享權限、分頁、命名、資料區、保護與備份策略。

**下一步導航｜先依 R13 選分頁功能、R14 定義結構、R20 定義命名；完整 Manifest 與責任矩陣查 RF08、RF09，再轉 R21 建置。 涉及治理准入、正式來源或發布判定時返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="d4-1-r12"></a>
### **D4.1-R12｜Legacy Mapping**

本章是 Mapping 的唯一現行原則入口。正式 Mapping Template 統一使用 [D4.3-RF01.03](11-reference-build-gates-and-acceptance.md#d4-3-rf01-03)；[D4.3-RF01.02](11-reference-build-gates-and-acceptance.md#d4-3-rf01-02) 只檢查遷移開始前是否已備妥必要資料，不另建立第二份 Mapping。Mapping 至少包含來源欄位、目標欄位、轉換規則、UNKNOWN／無法驗證處理、ID 保留、關聯、Provenance、版本與 Evidence；遷移途中不得靜默改規則。

<a id="d4-1-r12-01"></a>
##### **D4.1-R12.01｜Minimum Mapping Record**

* Source Workbook／Sheet／Field 與 Target Candidate／Sheet／Field 的唯一身分、Environment 與版本。  
* 每個來源欄位的處理方式：保留、轉型、正規化、合併、拆分、忽略或送人工確認。  
* ID 保留／重建規則，以及日期、狀態、布林值、空白、Unknown、Unverifiable 與 Not Applicable 的處理。  
* Before Manifest、Recovery Source、批次大小、最低 Readback、Acceptance 與 Rollback Plan。  
* 任何來源欄位沒有唯一處理方式、Target 身分不明或 Recovery 不可用時，不得開始 Migration。

**下一步導航｜正式 Mapping Template 使用 [D4.3-RF01.03](11-reference-build-gates-and-acceptance.md#d4-3-rf01-03)；開始前資料檢查用 RF01.01、RF01.02；分批遷移與 Reconciliation 轉 R22。 涉及治理准入、正式來源或發布判定時返回 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**
