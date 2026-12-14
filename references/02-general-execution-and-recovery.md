> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="b2-a-3"></a>
## **B2-A.3｜一般任務怎麼進行**

<a id="b2-a-3-01"></a>
### **B2-A.3-01｜依固定順序執行一般任務**

准入通過後，依固定順序執行；不要重新建立另一份 Pre-flight，也不要跳過 Readback。

<a id="b2-a-3-01-01"></a>
##### **B2-A.3-01.01｜DEFAULT \= MINIMUM-FIRST EXECUTION PATH**

適用｜一般 Current update、單格修正、Canonical Value 修正，以及不涉及 Structure／Schema／Protection／Validation／Cross-sheet coherent write／Migration／Publication／large or destructive write 的小範圍 Create／Update。

最低契約｜1. Canonical Target：Workbook／Sheet／PK；2. User Authorization；3. Allowed fields／values；4. Before；5. 指定任務資料夾 `old` 內已驗證的原生整簿備份；6. Bounded write；7. Immediate Readback。Update 的 PK hit count 必須等於 1。

固定路徑｜Pre-write Target Readback → 建立／核對 `old` → 原生整簿 Copy 與備份 Readback → Bounded Mutation → Immediate Readback → PASS／STOP。

禁止預設擴張｜除本 Skill 要求的 `old` 與原生整簿備份外，不得因 AI 希望「更完整」而自行建立額外任務／執行／業務事件紀錄、外部 JSON、Drive Evidence、SHA-256、Manifest、Recovery Artifact、完整 Recovery Package、全工作簿掃描，或無關分頁／鄰列比對。

Escalation triggers｜Structure／Schema change、Protection change、Validation change、Cross-sheet coherent write、Migration／Publication、large or destructive write、Result Unknown、Partial State、unexpected mutation、PK hit count ≠ 1、boundary drift。出現任一項即停止 Minimum-first，轉入既有完整安全路徑。

* 1\. 鎖定本批 Write Unit：工作簿、分頁、主鍵／範圍、Write Type 與 Expected。  
* 2\. Pre-read：讀取目標、識別欄位、公式、驗證、保護及 Boundary Guard。  
* 3\. 執行：只修改本批核准範圍，不順手處理其他問題。  
* 4\. Immediate Readback：讀回 Actual，與 Expected、Identity Guard、Boundary Guard 比對。  
* 5\. 決定下一步：通過才進下一批；不通過立即轉 [B2-A.4](02-general-execution-and-recovery.md#b2-a-4)。  
* 6\. 回報：記錄實際修改、未修改邊界、Evidence、Remaining Gap 與 Stop Point。

**導航｜共用流程確認完成後：[B2-A.3-02](02-general-execution-and-recovery.md#b2-a-3-02)；遇到工作簿／結構任務：轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**

<a id="b2-a-3-02"></a>
### **B2-A.3-02｜選擇寫入模式與最小工作單位**

依 Create、Update、Append 或 Supersede 選擇資料行為，並把任務拆成可獨立驗證的小批次。

* 一次只處理一張分頁、一種責任與一段清楚範圍。  
* 資料值、公式、格式、驗證、保護與結構不要混成同一未知操作。  
* 上一批未驗證前不進入下一批。

<a id="b2-a-3-02-01"></a>
##### **B2-A.3-02.01｜寫入模式與可驗證的小批次操作**

Google Sheets 的寫入應依目的分成建立、更新、附加與取代。無論透過 Connector、API、Apps Script 或人工操作，完成條件都是實際結果被讀回並符合授權範圍。

<a id="b2-a-3-02-02"></a>
##### **B2-A.3-02.02｜四種基本寫入模式**

| 模式 | 適用情境 | 主要限制 |
| :---- | :---- | :---- |
| Create／建立 | 建立一筆新的正式資料 | 必須產生或確認穩定識別值，不覆蓋既有列 |
| Update／更新 | 修改既有資料的允許欄位 | 只寫授權欄位群組，不整列覆蓋 |
| Append／附加 | 新增歷史、紀錄、證據或驗證結果 | 只新增，不修改既有歷史列 |
| Supersede／取代 | 以新版本取代舊版本 | 保留舊資料並明確標示已被取代 |

* Create（建立）：建立新的 Canonical Record 或新列，不覆蓋既有資料；完成後讀回完整新列、主鍵與必要關聯。  
* Update（更新）：只更新已授權的欄位群組，不整列覆寫；完成後讀回更新欄位、識別欄位與 Boundary Guard。  
* Append（附加）：Event、Evidence、Verification 等歷史資料一律新增，不回寫既有紀錄；更正以新的 Correction／補充紀錄表達。  
* Supersede（取代）：重大定義或版本變更時建立新 Record，舊版保留並標示被取代；不得直接覆蓋而失去版本關係。

<a id="b2-a-3-02-03"></a>
##### **B2-A.3-02.03｜Bounded Write**

* 一次寫入只處理一個明確責任與一個可描述的範圍。  
* 優先使用連續欄位或連續列；若任務跨多個不連續區塊，拆成可個別驗證的步驟。  
* 不得以整列、整欄或整張分頁覆寫來取代精準更新，除非任務本身就是已核准的完整重建。  
* 寫入前記錄目標範圍、預期值與不應改變的邊界。

<a id="b2-a-3-02-04"></a>
##### **B2-A.3-02.04｜Least Necessary Write**

每次只修改完成任務所需的最小範圍，不因方便擴大寫入。

**導航｜選定 Write Mode 與 Write Unit 後：[B2-A.3-03](02-general-execution-and-recovery.md#b2-a-3-03)。**

<a id="b2-a-3-03"></a>
### **B2-A.3-03｜先讀取，再執行有界操作**

正式寫入前讀取目標、識別欄位、相鄰邊界、公式與必要 metadata；執行時只修改核准範圍。

* 排序、篩選或插列風險存在時，以主鍵重新定位。

涉及 merged range 的單值修改時，先確認完整 merge coordinates，以及 Target 是否為 top-left value anchor。若只需清除 anchor 的值且不改變 merge structure，技術方法依 [C3.1-R05.05](05-rules-r05-r06.md#c3-1-r05-05)；若 Target 不是 anchor 或任務需要改變 merge structure，停止並重新分流。

<a id="b2-a-3-03-01"></a>
##### **B2-A.3-03.01｜PB-02｜一般資料寫入**

* 確認工作簿、分頁、列／主鍵、欄位與允許的寫入模式。  
* 依本區固定順序執行 Pre-read、單一 bounded write、Immediate Readback 與 Guard 比對；需要技術方法時依任務類型進入 [C3.1-R02](04-rules-r01-r04.md#c3-1-r02)／R05／R06。  
* 每批完成後才進下一批；任一批讀回不一致立即停止。  
* 完成後列出實際修改範圍、未修改範圍與驗證結果。

<a id="b2-a-3-03-02"></a>
##### **B2-A.3-03.02｜PB-03｜新增列／附加紀錄**

* 確認新增位置、主鍵生成方式、必要欄位與重複檢查。  
* 附加後讀回完整新列、主鍵、關聯欄位與鄰近列。  
* 歷史型資料只新增，不修改既有紀錄；更正以新紀錄說明。  
* 若排序、篩選或公式可能改變實際列位置，必須用主鍵重新定位。

**導航｜一般資料或新增列：先讀 [C3.1-R02](04-rules-r01-r04.md#c3-1-r02)〈工作簿探索、欄位責任與寫入規劃〉；使用 updateCells 時再讀 [C3.1-R05](05-rules-r05-r06.md#c3-1-r05)；多區塊或批次操作讀 [C3.1-R06](05-rules-r05-r06.md#c3-1-r06)。每個 Write Unit 完成後回到 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)。**

<a id="b2-a-3-04"></a>
### **B2-A.3-04｜寫入後立即 Readback 與 Guard 比對**

每個 Write Unit 完成後立即重新讀取，使用 Expected／Actual 與 Guard 確認沒有額外變更。

* 值、公式、驗證、保護或結構依任務風險讀回。  
* 工具成功訊息不能取代 Actual State。  
* 證據不足時標示未完成，不連續補寫掩蓋第一次失敗。

<a id="b2-a-3-04-01"></a>
##### **B2-A.3-04.01｜Immediate Readback**

寫入後立即重新讀取，不等待下一個任務或人工發現錯誤。Readback 必須取得實際儲存值；涉及公式時同時確認公式文字與計算結果；涉及格式、驗證、保護、群組或結構時，使用相應的 metadata／structure readback。

<a id="b2-a-3-04-02"></a>
##### **B2-A.3-04.02｜選擇正確的 Readback 層級**

**導航｜RB1～RB5 的正式定義、適用範圍與最低輸出位於 [C3.1-R04.01](04-rules-r01-r04.md#c3-1-r04-01)；選定級別後回本節，繼續建立 Evidence 與完成／停止判定。**

依變更類型與風險，前往 [C3.1-R04.01](04-rules-r01-r04.md#c3-1-r04-01) 選擇 RB1～RB5。若同一任務同時符合多個級別，採最高級別；涉及結構、Protection、Validation、Group、Named Range、Merge、Freeze 或整體工作簿完整性時，不得只做 Values Readback。

若本次操作依 [C3.1-R05.05](05-rules-r05-r06.md#c3-1-r05-05) 執行，Readback 除 Target value 外，還必須確認完整 merge coordinates、format、validation、neighbour／identity guards 與必要 structure guard 均未改變。

<a id="b2-a-3-04-03"></a>
##### **B2-A.3-04.03｜最低證據要求**

Evidence 保存要求｜Evidence 必須保存於本任務已核准、可在新對話重新取得的持久位置，例如正式操作報告、交接文件、核准的 Evidence Sheet 或可保留的 Connector／API trace。若聊天回覆不是正式紀錄來源，不得作為唯一 Evidence。

依變更類型選擇 Values、完整列、關聯、公式、Cell Metadata、Structure Metadata 或 Workbook Integrity Readback。Evidence 至少記錄目標、時間、方法、Expected、Actual、Guard 與結果；工具成功訊息不能代替 Evidence。

<a id="b2-a-3-04-04"></a>
##### **B2-A.3-04.04｜完成與停止判定**

通過：Actual 與 Expected 一致、Guard 未改變、必要結構可驗證。停止：任何不符合下述 bounded recovery 條件的 mismatch、部分成功、讀回不足、額外變更或無法確認的狀態。

Bounded mismatch clarification｜Immediate readback 若 Expected ≠ Actual，不因首次 mismatch 自動 STOP。當 affected range 明確且有限、backup／pre-write evidence 足以可靠確認原狀、Expected 無歧義、correction 仍在原 Task scope／authority，且未發現大量或結構性 drift 時，Execution 可在同一 Task Unit 內進行一次 bounded recovery cycle。本 Skill 只規定 outcome boundary，不預先指定必須先改哪一格、使用哪個 API、如何縮小 Write Unit 或採何種 recovery technique；具體 HOW 由 Execution 依當下 evidence 選擇合規方式。

Safety limiter｜同一問題最多一次 bounded recovery cycle；完成後必須 fresh readback。若同一問題仍 mismatch，立即 STOP → 保留現況與 evidence → Return Planning，不得反覆試修或擴大 recovery scope。

Mandatory STOP｜affected range 無法可靠確定；unexpected changes 涵蓋大量 rows／columns／sheets；formula／validation／protection／format／Row Group／Schema 或其他結構發生非預期 drift；backup／pre-write evidence 無法可靠確認原狀；correction 超出原 Task scope／authority；或判斷 full backup restore 可能比局部 repair 更安全。完整 restore 不在此規則預先授權，因可能覆蓋 backup 建立後的其他合法更新。

Safety baseline｜不得盲目重送整批；先建立最小修復計畫。

**導航｜驗證通過：繼續下一個核准批次；不通過：[B2-A.4-01](02-general-execution-and-recovery.md#b2-a-4-01)。**

<a id="b2-a-3-05"></a>
### **B2-A.3-05｜執行時應避免的高風險做法**

本節是執行前與執行中的禁止清單；問題已發生時，不在此繼續分析，直接轉 [B2-A.4](02-general-execution-and-recovery.md#b2-a-4)。

* 不整列覆寫、不直接改公式結果、不修改既有歷史列。  
* 不用顏色、列號或逗號字串取代正式狀態與關聯。  
* 未知資料保持 Unknown，不為了完整外觀自行補值。

<a id="b2-a-3-05-01"></a>
##### **B2-A.3-05.01｜不得採用的寫入方式**

* 以整列 payload 覆蓋只需修改的少數欄位。  
* 直接修改公式或投影結果以掩蓋來源資料問題。  
* 修改既有歷史列來假裝修正過去；應新增更正紀錄。  
* 只依工具回傳成功訊息，不讀回工作簿。

Google Sheets 的 API、Connector 或自動化工具回報成功，只表示請求可能已送出或被接受，不代表資料、公式、格式與結構已正確落在預期位置。正式寫入必須以重新讀取後的實際結果為完成依據。

<a id="b2-a-3-05-02"></a>
##### **B2-A.3-05.02｜已否決或不建議的平台做法**

| 不建議做法 | 主要風險 | 較安全替代方式 |
| :---- | :---- | :---- |
| 把目前狀態與完整歷史放在同一列 | 列會持續變寬，歷史可被覆寫 | 目前表保存現況；歷史以新增列保存 |
| 用逗號在一格保存多個 ID | 難以驗證、查詢及維護關係 | 建立關聯分頁，一個關係一列 |
| 讓 Dashboard 或 View 成為人工來源 | 來源與顯示互相衝突 | 只在正式來源維護，View 唯讀 |
| 用顏色代表唯一狀態 | 程式與 AI 無法可靠判讀，格式容易遺失 | 保留明確文字值，顏色只作輔助 |
| 整列覆蓋既有資料 | 容易清掉公式、識別欄位或未授權欄位 | 只更新限定欄位群組並 Readback |
| 直接修改既有歷史紀錄 | 破壞稽核與時間順序 | 新增更正或取代紀錄 |
| 在正式工作簿邊做邊試大型結構 | 失敗時難以還原 | 先用候選副本或 Sandbox 驗證 |
| 未知資料自行猜測補齊 | 形成看似完整但不可追溯的錯誤資料 | 保留 UNKNOWN、來源與待確認狀態 |
| 把工具成功訊息當作完成 | 實際工作簿可能未寫入或只部分成功 | 立即讀回資料與結構證據 |

* 不建立單一超寬 Universal Event Log 來混放不同責任、頻率與狀態流程的事件。  
* 不把完整歷史塞回 Current／目前狀態資料；歷史應以 Event 或其他不可直接覆寫的紀錄保存。  
* 不以逗號或複合字串在單一欄位保存多個正式 ID；多對多關係應使用正式 Link／Relationship 結構。  
* 不把 Dashboard、View、報表或 Projection 當成可人工維護的正式資料來源。  
* 不只依檔名、Modified Time、列號或目前顯示順序判斷 Current Version 或正式目標。  
* Migration 不補造不存在的歷史事件、日期、ID 或狀態；未知資料保持 Unknown／Unverifiable。  
* 不以顏色、底色、位置或是否可輸入作為唯一權限依據；授權與可寫範圍必須有正式規格。

<a id="b2-a-3-05-03"></a>
##### **B2-A.3-05.03｜例外採用前的必要條件**

若專案確實需要採用上述某種模式，必須先說明使用理由、適用範圍、替代方案、驗證方式、失敗後果與復原方法，並取得明確授權。不得因既有表格曾經這樣設計，就默認它仍是安全做法。

| 禁止模式 | 為什麼危險 | 正確做法 |
| :---- | :---- | :---- |
| 整列或整表覆寫 | 容易破壞公式、識別欄、驗證、格式與未授權資料 | 只寫必要的連續欄位群組並讀回 |
| 直接改公式／投影結果 | 掩蓋來源錯誤並建立第二套真相 | 修正正式來源或公式 |
| 修改既有歷史紀錄 | 失去稽核與時間順序 | 新增更正／撤銷／取代紀錄 |
| 用顏色判斷權限或狀態 | 顏色可能過時、被複製或無法被工具可靠讀取 | 使用明確欄位與規則 |
| 用列號當穩定 ID | 排序、插入、刪除後會失效 | 使用穩定主鍵 |
| 把多個 ID 塞進單一儲存格 | 難以驗證、查詢與維護 | 使用獨立關聯表或一列一關係 |
| 從空白正式工作簿逐步施工 | 長時間處於半完成狀態且難回復 | 先建候選工作簿 |
| API 回傳成功就宣告完成 | 可能寫錯位置、部分失敗或未保存結構 | 立即 Readback |
| 遇到未知值自行補猜 | 產生無來源的假資料 | 保留未知並列入例外 |
| 只更新檢視不更新來源 | 報表與正式資料分裂 | 以正式來源為準並重建檢視 |
| 未完成原生整簿備份就寫入既有工作簿 | 無法確認修改前完整狀態，錯誤可能無法完整回復 | 先在指定任務資料夾的 `old` 建立並驗證副本；結構操作另備 Before 結構清單 |
| 順手修改任務外資料 | 超出授權且增加無法解釋的差異 | 嚴守任務邊界 |

**導航｜能力、限制或例外判斷：先讀 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11)〈Current Capability Matrix〉，再依需要讀 [C3.1-R03](04-rules-r01-r04.md#c3-1-r03) 或 [C3.1-R10](07-rules-r09-r12.md#c3-1-r10)。歷史案例不能取代本次任務證據或授權。發生異常時轉 [B2-A.4](02-general-execution-and-recovery.md#b2-a-4)。**

<a id="b2-a-4"></a>
## **B2-A.4｜完成或異常時怎麼處理**

<a id="b2-a-4-01"></a>
### **B2-A.4-01｜異常時停止並保留現場**

寫錯位置、部分成功、公式被覆寫、驗證／保護阻擋或 Unknown 被要求補齊時，先停止下一批。

* 保存 Actual、錯誤訊息、請求與受影響範圍。  
* 判斷未寫入、部分寫入、錯位、值轉型、公式解析或結構漂移。  
* 不要用更多寫入掩蓋第一次失敗。

<a id="b2-a-4-01-01"></a>
##### **B2-A.4-01.01｜我遇到問題了｜先停止、保留現場並判斷問題類型**

本節處理已經發生的異常：立即停止新的寫入，保存請求、錯誤訊息、受影響範圍、Actual、Guard 與 Recovery Source，再依症狀選擇檢查與修復路徑。

<a id="b2-a-4-01-02"></a>
##### **B2-A.4-01.02｜寫入位置不確定**

* 症狀：排序、篩選或插入列後，目標列可能已移動。  
* 立即動作：停止寫入；重新讀取主鍵與前後 Boundary Guard。  
* 不得做：依舊列號繼續批次更新。

<a id="b2-a-4-01-03"></a>
##### **B2-A.4-01.03｜工具回報成功，但資料不一致**

* 症狀：寫入值、公式結果或實際列數與 Expected 不符。  
* 立即動作：保存 Actual，判斷未寫入、部分寫入、錯位或值轉型問題。  
* 下一步：先讀 [C3.1-R04](04-rules-r01-r04.md#c3-1-r04)；若涉及批次、部分成功或 Connector 錯誤，再讀 [C3.1-R06](05-rules-r05-r06.md#c3-1-r06)。不連續補寫掩蓋錯誤。

<a id="b2-a-4-01-04"></a>
##### **B2-A.4-01.04｜公式或 Projection 被覆寫**

* 症狀：衍生欄位變成固定值、公式範圍中斷或新列未被涵蓋。  
* 立即動作：保留錯誤現場，讀取原公式來源與依賴。  
* 下一步：修正來源或公式模式；不要手動填值冒充修復。

<a id="b2-a-4-01-05"></a>
##### **B2-A.4-01.05｜資料驗證或保護阻擋寫入**

* 症狀：輸入被拒絕、值變空白、保護錯誤或只能部分寫入。  
* 立即動作：讀取允許值、驗證範圍、Owner 與保護規則。  
* 不得做：自行移除驗證或解除保護，除非任務明確授權。

<a id="b2-a-4-01-06"></a>
##### **B2-A.4-01.06｜大量寫入部分成功**

* 症狀：部分區塊已寫入、部分失敗或回報不清楚。  
* 立即動作：停止下一批；逐區塊 Readback 並建立成功／失敗清單。  
* 下一步：確認是否可安全重試，避免重複新增或覆寫成功內容。

<a id="b2-a-4-01-07"></a>
##### **B2-A.4-01.07｜未知資料被要求補齊**

* 症狀：來源沒有值，但可從上下文猜測。  
* 立即動作：保留 Unknown／Unverifiable，回報缺少來源。  
* 不得做：為了讓表格完整而偽造歷史、日期、ID 或狀態。

<a id="b2-a-4-01-08"></a>
##### **B2-A.4-01.08｜看到 merged range 就直接 unmerge 或清除整個 merge coordinates**

Pitfall｜看到 merged range 就直接 unmerge，或清除整個 merge coordinates。

Risk｜破壞版面與結構、擴大 mutation boundary，造成鄰格、格式、Validation 或 row identity drift，並使單一 value correction 變成 structure change。

Correct Response｜停止擴大寫入範圍，保存 merge、Target、Before value 與 Guard。若 Target 為 top-left anchor 且只需清除其值，轉 [C3.1-R05.05](05-rules-r05-r06.md#c3-1-r05-05) 判定與執行；若涉及 merge／unmerge 或其他結構變更，返回 [B2-B](03-multi-sheet-and-structure.md#b2-b) 重新確認授權與規格。

Stop｜Target 不是 anchor、Before 漂移、active dependency 未確認，或 readback 不足。

導航｜符合單一 merged anchor value-only clear 邊界：[C3.1-R05.05](05-rules-r05-r06.md#c3-1-r05-05)；需要 merge／unmerge 或其他結構修改：[B2-B](03-multi-sheet-and-structure.md#b2-b) → [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)；缺少核准搭建規格：[D4](09-build-entry-r01-r12.md#d4)。修復前 Evidence／Readback 查 [C3.1-R04](04-rules-r01-r04.md#c3-1-r04)；批次、部分成功或 Connector 錯誤查 [C3.1-R06](05-rules-r05-r06.md#c3-1-r06)。修復完成後必須回到 [B2-A.4-02](02-general-execution-and-recovery.md#b2-a-4-02) 重新驗收；仍無法確認時停止並回報。

<a id="b2-a-4-02"></a>
### **B2-A.4-02｜只有證據通過才宣告完成**

只有同時證明「目標結果正確、未越界、必要結構正常、Evidence 可追溯、需要時可復原」，才能宣告本批完成。

* 回報實際修改範圍、未修改邊界與驗證結果。  
* 保留 Evidence、Remaining Gap、Stop Point 與 Recovery Source。  
* 無法證明恢復或完成時，明確標示未完成。

<a id="b2-a-4-02-00"></a>
##### **B2-A.4-02.00｜Minimum Output**

一般 Minimum-first 任務固定只回報下列五項；既有完整輸出格式仍保留，只有任務或 escalation trigger 明確要求時才使用。

Backup｜修改前原生備份 ID、指定任務資料夾與 `old` 的位置及讀回結果。

Expected｜本次核准 Target 應形成的結果。

Actual｜實際寫入或建立的結果。

Readback｜重新讀取的 Target、PK／FK 與必要 Guard。

Final Result｜PASS／STOP。

<a id="b2-a-4-02-01"></a>
##### **B2-A.4-02.01｜一般資料寫入**

* □ 已 Pre-read 目標列的 ID、關鍵欄位與邊界。  
* □ 寫入只涵蓋已授權的連續欄位群組，不整列覆寫。  
* □ 寫入後立即 Readback，核對目標值、ID 與相鄰保護欄位。

<a id="b2-a-4-02-02"></a>
##### **B2-A.4-02.02｜新增列或附加紀錄**

* □ 已確認這是 Create／Append，而不是誤把 Update 當新增。  
* □ 主鍵、外鍵、必填欄位、允許值與公式填入方式均已確認。  
* □ 新列完整讀回，且沒有覆蓋原資料或破壞排序／群組。

<a id="b2-a-4-02-03"></a>
##### **B2-A.4-02.03｜Traceability**

重要資料、決策、Mapping、寫入與驗證可查回來源、時間、執行者與理由。

**導航｜完成後：[B2-A.5](02-general-execution-and-recovery.md#b2-a-5)；證據不足：不得宣告完成。**

<a id="b2-a-5"></a>
## **B2-A.5｜接下來要看哪一章**

<a id="b2-a-5-00"></a>
### **B2-A.5-00｜B2-A → C3 總導航速查表**

使用方式：先依任務類型讀「主要入口」；遇到具體方法、Request、讀回、失敗、修復或驗收問題時，依 [A1 操作導航](00-navigation.md#operational-navigation) 主動加讀對應的 Case／Reference；不得把歷史觀察當成本次施工授權。完成後必須回到指定的 [B2-A](01-general-assessment.md#b2-a) 判定點。

| 任務類型 | 主要正式入口 | 需要時再讀／轉向 | 完成後回到 |
| :---- | :---- | :---- | :---- |
| **一般讀取、欄位理解、寫入規劃** | [C3.1-R02](04-rules-r01-r04.md#c3-1-r02)｜工作簿探索、欄位責任與寫入規劃 | 能力判定查 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11)；名詞不明查 [E5.1-R01](12-terms-and-naming.md#e5-1-r01) | [B2-A.3-02](02-general-execution-and-recovery.md#b2-a-3-02)／[B2-A.3-03](02-general-execution-and-recovery.md#b2-a-3-03) |
| **一般資料更新或新增列** | [C3.1-R05](05-rules-r05-r06.md#c3-1-r05)｜updateCells 標準模式與能力邊界 | 先核對 [C3.1-R02](04-rules-r01-r04.md#c3-1-r02)；非 updateCells 方法仍由 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) 判定 | [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04) |
| **多區塊、批次、部分成功或 Atomicity** | [C3.1-R06](05-rules-r05-r06.md#c3-1-r06)｜批次操作、多區塊與 Atomicity | Evidence／Readback 查 [C3.1-R04](04-rules-r01-r04.md#c3-1-r04) | [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；失敗轉 [B2-A.4-01](02-general-execution-and-recovery.md#b2-a-4-01) |
| **Google 雲端、Connector、Native Action** | [C3.1-R03](04-rules-r01-r04.md#c3-1-r03)｜Google 雲端、Native Action 與 Connector 選擇 | Current 可行性由 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11)｜Current Capability Gate 判定 | [B2-A.2-03](01-general-assessment.md#b2-a-2-03) 或 [B2-A.3-03](02-general-execution-and-recovery.md#b2-a-3-03) |
| **Readback、Evidence、完成判定** | [C3.1-R04](04-rules-r01-r04.md#c3-1-r04)｜Request Evidence、Readback 與完成判定 | 特殊 Method 的能力邊界查 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) | [B2-A.3-04.04](02-general-execution-and-recovery.md#b2-a-3-04-04) 或 [B2-A.4-02](02-general-execution-and-recovery.md#b2-a-4-02) |
| **一般 Structure Operations** | [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)｜Structure Operations 必要輸入、Metadata 與 Readback | 涉及長期分頁／欄位／來源設計時先轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)，不直接施工 | [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；長期結構轉 [B2-B](03-multi-sheet-and-structure.md#b2-b) |
| Display／Canonical、Projection、進度與條件格式呈現 | [C3.1-R09](07-rules-r09-r12.md#c3-1-r09)｜進度條、條件格式與無障礙呈現 | 結構 Metadata／Readback 查 [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)；Current Capability 查 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) | [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04) |
| **Row Group／Native Structure** | [C3.1-R08](06-rules-r07-r08.md#c3-1-r08)｜Row Group 與 Native Structure | 共通 Structure Operation 資料查 [C3.1-R07](06-rules-r07-r08.md#c3-1-r07)；長期設計先轉 [B2-B](03-multi-sheet-and-structure.md#b2-b) | [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；結構任務轉 [B2-B](03-multi-sheet-and-structure.md#b2-b) |
| Legacy／Canonical Value 精確正規化 | [C3.1-R12](07-rules-r09-r12.md#c3-1-r12)｜Bounded Find／Replace Value Normalization | Mapping、Request 與 Readback 依本 Rule 及本次任務證據；大量 Migration 或跨欄 Mapping 轉 [B2-B.5](03-multi-sheet-and-structure.md#b2-b-5) | 限定正規化回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；Migration 回 [B2-B.6](03-multi-sheet-and-structure.md#b2-b-6) |
| **未知 Method、Payload 放大、能力升級** | [C3.1-R10](07-rules-r09-r12.md#c3-1-r10)｜Payload 與證據升級 | 先查 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11)；依問題查 [操作 Reference 導航](00-navigation.md#operational-navigation)，取得方法、已知限制與讀回；未知當次能力仍保持唯讀 | [B2-A.2-03](01-general-assessment.md#b2-a-2-03) 或 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04) |
| **名詞、Canonical Value、Alias 或定義衝突** | [E5.1-R01](12-terms-and-naming.md#e5-1-r01)｜Google Sheets 工作簿、分頁與搭建名詞字典 | 若是正式來源、Owner 或版本衝突，回 [B2-A.1-03](01-general-assessment.md#b2-a-1-03) 或轉 [B2-B.2](03-multi-sheet-and-structure.md#b2-b-2) | 回原 [B2-A](01-general-assessment.md#b2-a) 判定點 |

* 停止條件：速查表無法唯一對應、[C3.1](04-rules-r01-r04.md#c3-1) Rule 與 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) Current Capability Gate 衝突，或只能找到歷史 Case／Reference 時，保持唯讀並回到 [B2-A.2-03](01-general-assessment.md#b2-a-2-03)。

<a id="b2-a-5-01"></a>
### **B2-A.5-01｜進入 C3 正式操作規格**

[B2-A](01-general-assessment.md#b2-a) 已完成準備與准入判定後，依任務類型進入 [C3.1](04-rules-r01-r04.md#c3-1) 的具名 Rule。案例或歷史紀錄不作第一入口。

* 一般資料讀寫、公式、格式、驗證與修復依 [C3](04-rules-r01-r04.md#c3) 對應章節執行。  
* 不得用 [B2-A](01-general-assessment.md#b2-a) 的判斷摘要取代 [C3](04-rules-r01-r04.md#c3) 的正式操作規格。

**導航｜依本章速查表進入具名 [C3](04-rules-r01-r04.md#c3) Rule；操作案例與 Reference 提供具體方法，依 [A1 操作導航](00-navigation.md#operational-navigation) 主動查閱具體方法、排錯及驗收。Rule 仍是准入、授權及停止條件的第一入口。執行完成回 [B2-A.3-04](02-general-execution-and-recovery.md#b2-a-3-04)；異常修復完成回 [B2-A.4-02](02-general-execution-and-recovery.md#b2-a-4-02)。**

<a id="b2-a-5-02"></a>
### **B2-A.5-02｜工作簿層或長期結構任務轉入 B2-B**

只要任務會改變工作簿長期結構、欄位責任、正式來源、Candidate／Migration、版本生命週期或發布方式，就停止 [B2-A](01-general-assessment.md#b2-a) 的一般任務流程，轉入 [B2-B](03-multi-sheet-and-structure.md#b2-b) 評估。

* [B2-B](03-multi-sheet-and-structure.md#b2-b) 通過後，再依需要進入 [C3](04-rules-r01-r04.md#c3) 或 [D4](09-build-entry-r01-r12.md#d4)。  
* 不要把工作簿設計需求當成一般資料寫入直接施工。

<a id="b2-a-5-02-01"></a>
##### **B2-A.5-02.01｜轉入 B2-B 前需攜帶的資訊**

* 攜帶目前工作簿／分頁身分、變更目的、受影響範圍、正式來源、Owner、已知依賴與目前 Stop Point。  
* 列出可能影響的公式、驗證、保護、篩選、群組、命名範圍、View、下游連結及 Recovery Source。  
* 不要在 [B2-A](01-general-assessment.md#b2-a) 先施工；由 [B2-B](03-multi-sheet-and-structure.md#b2-b) 決定 Candidate、Manifest、Migration、RB5／Acceptance 與發布路徑。  
* 若只是查詢或呈現需求，也先由 [B2-B](03-multi-sheet-and-structure.md#b2-b) 判斷能否使用既有 View／Projection，而不是直接建立新 Source。

**導航｜一般操作技術：[C3](04-rules-r01-r04.md#c3)；工作簿／分頁／結構／Migration／Release：[B2-B](03-multi-sheet-and-structure.md#b2-b)；需要建立正式規格：[D4](09-build-entry-r01-r12.md#d4)。**

### 有界修正實例

小型唯一欄位的 Mapping 錯置，如果受影響格唯一且有限、Before／備份證實原值、Expected 清楚、行 ID／公式／結構未受影響、同一授權涵蓋修正，依 B2-A.3-04.04 最多一次 bounded recovery，再 fresh readback；再次 mismatch 即 STOP。不是每一個局部錯誤都要自動轉大型規劃，也不能拿此例授權廣泛修復。受控操作案例中一例更正人工值後衍生值 0→1；另一例衍生值仍 0 觸發 STOP，之後無寫入；最終有界格狀態一致；完整 post-STOP 結構 inventory 與 ACL 須獨立核對，不以格狀態代替。

歷史受控操作記錄有六個 API-only 結果、一次依原授權的有界修正和兩次 expected STOP；當時並非所有操作都取得完整原始回應。保留 STOP 為正確安全結果，不把預期停止寫成產品無效或已證明所有實際能力。
