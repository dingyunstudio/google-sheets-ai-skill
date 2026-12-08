> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="b2-a"></a>
# **B2-A｜能不能做｜一般 Google Sheets 任務綜合評估**

##### **定位：**

[A1](00-navigation.md#a1) 已完成任務辨識與路由。進入本區後，依序完成「準備 → 准入 → 執行 → 驗證／異常處理 → 下一步導航」。一般任務不必同時閱讀所有章節；每一步通過後再進下一步，遇到停止條件就停止。

**第二大段-A｜一般任務前置、准入與安全處理**

本段從「任務目的已確定」之後開始。先確認目標、授權、正式來源、工具能力與復原條件；再判斷任務是否屬一般操作；通過後以 bounded Write Unit 執行，並立即 Readback。驗證不通過時停止並保存現場；需要技術方法時進 [C3](04-rules-r01-r04.md#c3)，涉及工作簿長期結構時轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)。

## **快速判斷摘要**

確認目標、授權與正式來源 → 確認工具、Readback 與 Recovery Source → 通過准入檢查 → 選擇 Write Mode 與最小 Write Unit → 執行並立即 Readback → 驗證通過後繼續；不通過就停止並轉入異常處理。

<a id="b2-a-1"></a>
## **B2-A.1｜開始前要準備什麼**

<a id="b2-a-1-00"></a>
### **B2-A.1-00｜準備順序與分流導航**

開始入口：先進入 [B2-A.1-01](01-general-assessment.md#b2-a-1-01) 建立 Target Contract。完成後依結果進入 [B2-A.1-02](01-general-assessment.md#b2-a-1-02)，或使用 [B2-A.1-01.02](01-general-assessment.md#b2-a-1-01-02) 的受限唯讀探索分支。四份最低契約依序為 Target → Authority → Source → Capability／Recovery；前一份尚未完整時，不跳到下一份，也不進正式寫入。

| 檢查問題 | 通過 | 不通過 |
| :---- | :---- | :---- |
| 先完成 [B2-A.1-01](01-general-assessment.md#b2-a-1-01)：Target 與 Expected 是否可唯一描述？ | 進 [B2-A.1-02](01-general-assessment.md#b2-a-1-02) | Target 不明：回 [A1](00-navigation.md#a1)；Target 已知但 Authority／Source 待查：進 [B2-A.1-01.02](01-general-assessment.md#b2-a-1-01-02)，完成後回 [B2-A.1-02](01-general-assessment.md#b2-a-1-02)。 |
| Target 的 Owner、Writer、Reviewer 與授權是否明確？ | 進 [B2-A.1-03](01-general-assessment.md#b2-a-1-03) | 保持唯讀；列出缺少的 Authority。 |
| Canonical Source、版本、欄位語意與資料責任是否明確？ | 進 [B2-A.1-04](01-general-assessment.md#b2-a-1-04) | 一般衝突轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)；資料不足時只可做 [B2-A.1-01.02](01-general-assessment.md#b2-a-1-01-02) 的受限唯讀探索。 |
| Environment、Method、Readback 與 Recovery Source 是否可用？ | 進 [B2-A.2](01-general-assessment.md#b2-a-2) | 只可唯讀或在核准 Sandbox／候選副本做最小測試。 |
| 是否涉及刪除、共享、移動、長期結構或大量不可逆變更？ | 轉 [B2-B](03-multi-sheet-and-structure.md#b2-b) | 若否，留在 [B2-A](01-general-assessment.md#b2-a) 進准入。 |

* 停止原則：只要缺少 Target、Authority、Source 或 Capability／Recovery 其中一項，就應明確指出缺哪一份契約，而不是籠統回覆「無法執行」。

<a id="b2-a-1-01"></a>
### **B2-A.1-01｜建立 Target Contract（目標契約）**

先把任務轉成一個可唯一定位、可驗收的 Target。Target Contract 只回答「要處理哪裡、要得到什麼結果、哪些範圍不得動」，不在本節提前判斷 Owner、正式來源或工具能力。

* 確認工作簿、分頁、範圍、欄位、主鍵或結構位置。  
* 確認預期結果、禁止範圍與本次不處理的事項。  
* 目標、範圍或預期結果無法唯一描述時，停止並補齊。

<a id="b2-a-1-01-01"></a>
##### **B2-A.1-01.01｜Target Contract 最低欄位與停止條件**

* 缺少工作簿或分頁的唯一定位資料。  
* Target Contract 至少包含：工作簿／Artifact 身分、分頁、主鍵或 [A1](00-navigation.md#a1) Range、欄位／結構位置、Expected、禁止範圍與本次不處理事項。  
* 無法唯一描述 Target、Expected 或禁止範圍時停止；不得用目前選取列、顯示順序或模糊的「整張表」代替。

<a id="b2-a-1-01-02"></a>
##### **B2-A.1-01.02｜受限唯讀探索分支**

* 適用情況：Target 已知，但 Owner、正式來源、欄位語意或目前版本尚待查證。  
* 允許動作：唯讀查看工作簿 metadata、分頁、欄名、資料型別、公式、驗證、保護、主鍵與必要範圍。  
* 必須區分原始資料、公式／Projection、View、人工備註與候選／歷史版本；搜尋結果只能定位，不能直接當正式判定。  
* 輸出：列出已確認事實、仍缺的 Authority／Source、限制與推論。不得寫入；完成後回 [B2-A.1-02](01-general-assessment.md#b2-a-1-02)，而不是直接進入執行。

**導航｜Target 不明：退回 [A1](00-navigation.md#a1)；Target 已知但 Authority／Source 待查：執行受限唯讀探索，完成後回 [B2-A.1-02](01-general-assessment.md#b2-a-1-02)。**

**導航｜Target Contract 完整：進 [B2-A.1-02](01-general-assessment.md#b2-a-1-02)；Target 不明：回 [A1](00-navigation.md#a1)；Target 已知但 Authority／Source 待查：進 [B2-A.1-01.02](01-general-assessment.md#b2-a-1-01-02)，探索完成後回 [B2-A.1-02](01-general-assessment.md#b2-a-1-02)。**

<a id="b2-a-1-02"></a>
### **B2-A.1-02｜建立 Authority Contract（權責與授權契約）**

針對已鎖定的 Target，確認誰定義資料、誰可執行、誰負責審核，以及誰處理例外。技術上可編輯不代表已授權；顏色、位置、是否可輸入或既有習慣都不能代替 Authority Contract。

* 資料定義責任：確認誰決定欄位意義、允許值、業務狀態與例外處理方式。  
* 本次操作授權：確認誰提出任務、允許修改哪個工作簿、分頁、列、欄或結構，以及明確禁止觸碰的範圍。  
* 系統維護與審核責任：確認公式、Projection、時間戳、主鍵、歷史紀錄及其他系統產生內容由誰維護；高風險變更需要由誰核准與驗證。任一責任或授權無法確認時，保持唯讀並回報缺口。

<a id="b2-a-1-02-01"></a>
##### **B2-A.1-02.01｜Owner／Writer／Reviewer／Exception Handler**

每個 Target 都必須能回答：Owner 誰決定業務意義與允許值；Writer 誰可在何種範圍執行；Reviewer 誰依 Readback、Guard 與完成條件判定；Exception Handler 誰處理衝突、例外與高風險決策。

* 若 Target 與公式、保護、資料驗證或群組重疊，先確認這些區域的 Owner、Writer 與處理授權；未明確前不得寫入。

<a id="b2-a-1-02-02"></a>
##### **B2-A.1-02.02｜可寫範圍與受保護內容**

* 保護是降低誤改風險，不是權限規格本身；授權仍需由文件或任務明確說明。  
* 公式、唯一識別欄位、系統欄位、正式對照表及歷史紀錄應優先保護。  
* 暫時解除保護時，必須限縮範圍、記錄原因，完成後恢復並驗證。  
* 無法確認 Owner 或寫入權限時，只可讀取與回報，不可推測授權。

<a id="b2-a-1-02-03"></a>
##### **B2-A.1-02.03｜高風險操作與 B2-B 分流 Gate**

下列情況不只需要額外核准，也可能已超出一般任務。若會改變長期結構、來源、共享、位置或版本，停止 [B2-A](01-general-assessment.md#b2-a) 並轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)。

* 刪除分頁、欄列或命名範圍。  
* 更改主鍵、欄位意義、允許值或資料類型。  
* 解除保護、改變共享權限或移動正式工作簿。  
* 大量覆寫、清空、排序整張來源表或套用會影響資料位置的結構操作。

<a id="b2-a-1-02-04"></a>
##### **B2-A.1-02.04｜Owner／Writer／Update Policy／Protection 對照**

| 角色 | 主要責任 | 通常可做的事 |
| :---- | :---- | :---- |
| 需求提出者／使用者 | 決定任務目的、優先順序與是否核准高風險變更 | 核准範圍、接受結果、決定是否繼續 |
| 資料內容負責人 | 確認資料定義、欄位意義與正確性 | 核准內容更新與例外處理 |
| 執行者／操作 AI | 依已授權範圍讀取、寫入、驗證與回報 | 執行限定範圍操作，不自行擴張任務 |
| 系統／公式／自動化 | 維護公式、投影、時間戳與系統產生欄位 | 依既定規則自動更新，不接受人工直接覆寫 |
| 審核者 | 檢查結果、證據、邊界與完成條件 | 確認是否通過、退回或要求補驗證 |
| 遷移／結構管理者 | 在明確核准下調整分頁、欄位、驗證、保護與結構 metadata | 執行候選建置、結構比對與回復 |

| 資料類型 | Owner／建立責任 | Writer／更新方式 | Protection／限制 |
| :---- | :---- | :---- | :---- |
| Current Identity | 由資料或規格 Owner 定義與建立 | 建立後原則上不直接改；更正需另經核准 | 高保護；不得因搬移或排序而改變識別 |
| Current Operation | 由資料 Owner 定義欄位意義與允許值 | 授權內的執行者以限定欄位群組更新 | 只更新核准欄位；完成後立即 Readback |
| Projection／Formula | 由系統、公式或自動化依正式來源產生 | 只修正來源、公式或重算流程，不人工覆寫顯示值 | 唯讀；來源不一致時顯示 Warning／STALE |
| Event／History | 由核准流程建立新事件 | Append-only；更正以新事件說明 | 不得直接修改既有歷史列 |
| Registry Version | 由定義 Owner 建立與核准 | 重大變更建立新版或 Supersede 舊版 | 保留舊版與替代關係，不直接覆蓋 |
| Schema／Structure | 由規格或結構 Owner 定義 | 只由核准的 Migration／結構任務修改 | 需 Candidate、Manifest、結構 Readback 與 Recovery Source |

**導航｜Authority 不完整：保持唯讀並列出缺少的 Owner／Writer／Reviewer／授權範圍；高風險且影響長期結構：轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)；其餘通過後：[B2-A.1-03](01-general-assessment.md#b2-a-1-03)。**

<a id="b2-a-1-03"></a>
### **B2-A.1-03｜建立 Source Contract（正式來源與資料責任契約）**

針對已授權的 Target，確認哪個位置是 Canonical Source、目前讀到的是 Current／Candidate／History／View 中哪一類，以及欄位語意、Allowed Values、Null Semantics 與資料責任由哪份核准規格定義。本手冊只規定 Google Sheets 的安全操作，不改寫專案業務定義。

* Source Contract 至少包含：Canonical Source、Current Version／Status、欄位與狀態語意、人工／公式／系統責任、衝突時的停止與查證來源。  
* 無法判斷正式來源、欄位語意或目前有效版本時停止；不得以 Modified Time、檔名、View 或公式顯示結果自行選擇。  
* 不得把 View、Dashboard 或公式結果當成第二套人工正式來源。  
* 欄位意義、允許值、空白語意或目前有效版本不明時停止。  
* 先讀取目前值、公式、驗證、保護與必要邊界。

**導航｜Source 衝突、正式來源需變更或涉及長期結構：轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)；資料不足但 Target 已知：回 [B2-A.1-01.02](01-general-assessment.md#b2-a-1-01-02) 唯讀探索；Source Contract 完整後：[B2-A.1-04](01-general-assessment.md#b2-a-1-04)。**

<a id="b2-a-1-04"></a>
### **B2-A.1-04｜建立 Capability／Recovery Contract（能力與復原契約）**

最後確認本次 Target 在目前 Environment 中可用哪個 Method、能讀回哪些 Evidence、有哪些 Known Limits，以及失敗時如何復原。Authority 已在 1-02 判定；本節不重複決定授權，只確認實際能力與 Recovery。

* Capability／Recovery Contract 至少包含：Environment、Tool／Connector、Method、Verified Scope、Readback Class、Known Limits、指定任務資料夾 ID、`old` 資料夾 ID、原生 Backup ID／驗證結果、Recovery Source、Stop Condition。

Minimum-first boundary｜一般 Current update、單格修正或 Canonical Value 修正，仍須先完成 R03.06 的原生整簿備份，並確認本次 Method、Immediate Readback 與停止條件；不因而要求額外 Drive Evidence、SHA-256、Manifest 或完整 Recovery Package。出現 escalation trigger 時，才升級其他 Recovery／Evidence 要求。

* 必要時在具名 Sandbox、候選副本或明確核准的非正式範圍做最小無害測試；正式資料不得作未知 Method 的探索場。  
* 確認工具可用後，仍要核對 Environment、Method、核准範圍、Readback 方法、Known Limits 與 Recovery Source。  
* 若仍無法確認能力，回報已檢查的 action、缺少的授權或證據，以及目前可安全進行的唯讀／測試範圍；不得猜測工具能力或自行改用未授權方法。  
* 工具回傳成功不能取代實際讀回。  
* 修改既有 Spreadsheet 一律先完成原生整簿備份；高風險操作另依適用規則準備候選副本、版本歷史或其他可復原來源。  
* 無法讀回必要證據時，不得宣告完成。

本節只建立能力與復原前提；一次一種責任、bounded Write、Immediate Readback 與停止下一批等執行邊界，統一由 [B2-A.2](01-general-assessment.md#b2-a-2)／[B2-A.3](02-general-execution-and-recovery.md#b2-a-3) 管理。

**導航｜Capability／Recovery 不完整：只可唯讀或在核准 Sandbox／候選副本做最小測試；完整後：[B2-A.2](01-general-assessment.md#b2-a-2) 准入檢查。**

<a id="b2-a-2"></a>
## **B2-A.2｜怎麼判斷現在能不能做**

<a id="b2-a-2-01"></a>
### **B2-A.2-01｜通過一般任務准入檢查**

只有下列條件同時成立，才可進入一般任務執行：目標可唯一定位、授權明確、正式來源可辨識、工具與 Readback 可用、停止條件與 Recovery Source 已知；若會修改既有 Spreadsheet，還須完成指定任務資料夾之 `old` 內的原生整簿備份及讀回驗證。

Minimum-first interpretation｜一般低風險 bounded update 仍可用已讀取的 Before、可重讀的 Current Target 與明確 Stop／repair path 執行局部修復；這些資料不能取代首次 Mutation 前必須完成的原生整簿備份，也不要求其他外部 Recovery Artifact。

* 所有必要資訊齊全才可繼續。  
* 任一關鍵項目不明，先列出缺件並停止。  
* 工作簿長期結構、分頁、來源、Migration 或發布任務轉入 [B2-B](03-multi-sheet-and-structure.md#b2-b)。

**導航｜准入未通過：停止並列出缺件；通過後：[B2-A.2-02](01-general-assessment.md#b2-a-2-02)。**

<a id="b2-a-2-02"></a>
### **B2-A.2-02｜確認任務屬於一般操作而非結構變更**

[B2-A](01-general-assessment.md#b2-a) 處理已確定目的的一般 Google Sheets 任務；若工作會改變長期分頁、欄位責任、正式來源或生命週期，應轉入 [B2-B](03-multi-sheet-and-structure.md#b2-b)。

* 一般內容更新、限定欄位修正、既有模式內補齊可留在 [B2-A](01-general-assessment.md#b2-a)。  
* 新增／刪除分頁、改欄位語意、改來源、改發布方式等轉入 [B2-B](03-multi-sheet-and-structure.md#b2-b)。  
* 不確定是否為結構變更時，先停止正式施工。

**導航｜結構／Migration／發布任務：轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)；一般任務：[B2-A.2-03](01-general-assessment.md#b2-a-2-03)。**

<a id="b2-a-2-03"></a>
### **B2-A.2-03｜作出准入決定**

准入結果只有三種：通過並進入 [B2-A.3](02-general-execution-and-recovery.md#b2-a-3)；缺少資料則退回補齊；發現結構或長期來源問題則轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)。尚未執行寫入時，不在本節處理故障修復。

* 只有規劃方向、沒有正式改檔授權，不得開始。

**導航｜准入通過：[B2-A.3](02-general-execution-and-recovery.md#b2-a-3)；資料不足：回報缺件並停止；結構／來源／Migration／發布：轉 [B2-B](03-multi-sheet-and-structure.md#b2-b)。**
