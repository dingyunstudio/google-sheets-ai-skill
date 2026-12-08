> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="e5"></a>
# **E5｜查什麼意思｜名詞、命名規範與共用參考**

##### **本段定位**

[E5](12-terms-and-naming.md#e5) 是本手冊共用術語、命名規則、縮寫、狀態值與別名關係的正式查詢入口。[A1](00-navigation.md#a1)、B2、[C3](04-rules-r01-r04.md#c3)、[D4](09-build-entry-r01-r12.md#d4) 使用 Source、View、Event、Registry、Manifest、Candidate、Readback、Capability、Environment 等詞彙時，應以 [E5](12-terms-and-naming.md#e5) 的現行定義與核准對照為準。

[E5](12-terms-and-naming.md#e5) 不取代 [A1](00-navigation.md#a1) 的任務入口、B2 的治理判斷、[C3](04-rules-r01-r04.md#c3) 的實際操作方法或 [D4](09-build-entry-r01-r12.md#d4) 的搭建規格。[E5](12-terms-and-naming.md#e5) 只回答名詞代表什麼、應如何命名，以及不同名稱之間如何對照。

##### **何時查閱 E5**

* 不確定兩個相似名詞是否可以互換。  
* 不確定工作簿、分頁、欄位、ID、狀態、版本、Evidence、Capability 或 Environment 應如何命名。  
* 同一概念在不同工作簿中使用不同 Display Label。  
* Current 定義、舊名稱、Deprecated Alias 或 Superseded 定義同時存在。  
* 需要區分空白、Unknown、Unverifiable、Not Applicable、Deprecated 或其他特殊值。  
* [A1](00-navigation.md#a1)、B2、[C3](04-rules-r01-r04.md#c3)、[D4](09-build-entry-r01-r12.md#d4) 對同一名詞的使用方式疑似不一致。

##### **E5 主要回答**

* 核心術語的正式中文、英文名稱與定義。  
* 哪些詞可以作為 Alias，哪些詞不得互相替換。  
* Canonical Value、Display Label、Deprecated Alias 與歷史名稱的關係。  
* 工作簿、分頁、欄位、ID、狀態、版本、Environment、Evidence 與 Capability 的命名方式。  
* Unknown、Unverifiable、Not Applicable、空白值與其他特殊值的使用條件。  
* 新名詞如何提出、核准、版本化、取代並標示 Superseded。  
* 專案自訂名稱如何對應到全書正式語意。

##### **使用規則**

同一概念只能有一份 Current 定義。舊定義不得與新定義同時標示為 Current；被取代的名稱或定義必須標示 Deprecated 或 Superseded，並保留指向現行定義的對照。

特定工作簿可以使用符合情境的 Display Label，但不得因此改變 Canonical Value 或正式語意。AI 在讀取、寫入、Mapping、Migration、Validation 與 Readback 時，應使用核准的 Canonical Value；Display Label 只負責顯示。

專案專用縮寫不得直接升格為全書共用術語。若仍需保留，必須記錄適用工作簿、完整名稱、Owner、版本與對應的全書正式語意。

若 [E5](12-terms-and-naming.md#e5) 與其他章節的名詞定義不一致，停止使用衝突定義。先判斷是否只是 Display Label 差異；若正式語意、允許值或責任不同，建立名詞衝突紀錄，交由文件 Owner 確認唯一 Current 定義。

##### **閱讀方式**

* 查正式術語與縮寫：讀 [E5.1-R01](12-terms-and-naming.md#e5-1-r01)。  
* 查工作簿、分頁、欄位、ID、狀態與版本的命名格式：讀 [D4.1-R20](10-build-r13-r22.md#d4-1-r20)，並核對目標工作簿的核准規格。  
* 查 Canonical Value、Display Label 與 Alias：依本章原則核對該任務已提供的核准對照；本套件不另提供私人業務值域。  
* 查舊名稱與取代關係：查目標規格的 Deprecated／Superseded 紀錄；來源未提供時明示缺口，不推測現行定義。  
* 查特定操作方法：返回 [C3](04-rules-r01-r04.md#c3)。  
* 查工作簿與分頁搭建方式：返回 [D4](09-build-entry-r01-r12.md#d4)。  
* 查治理、核准與版本權威：返回 B2。  
* 無法判斷應從哪裡開始：返回 [A1](00-navigation.md#a1)。

**導航｜[E5](12-terms-and-naming.md#e5) 只提供定義、命名與對照；不得把名詞定義直接視為操作授權、建置規格或發布核准。**

<a id="e5-1"></a>
## **E5.1｜Rule｜共用名詞與命名規則**

<a id="e5-1-r01"></a>
### **E5.1-R01｜Google Sheets 工作簿、分頁與搭建名詞字典**

本章是工作簿、分頁、資料結構與搭建語彙的唯一 Current 定義入口。[D4](09-build-entry-r01-r12.md#d4) 只說明如何使用這些概念搭建；[C3](04-rules-r01-r04.md#c3) 只說明平台操作與技術方法。若其他章節與本章定義衝突，停止使用衝突定義並交由文件 Owner 確認唯一 Current 版本。

| Term | Definition |
| :---- | :---- |
| Canonical | 唯一人工維護的正式資料來源。 |
| Current | 目前狀態，不保存完整歷史。 |
| Projection | 由 Event／Registry 導出的系統自動產生的資料。 |
| Event | 不可變更的歷史紀錄，以新增取代修改。 |
| Registry | 管理可重用且具狀態流程的資料。 |
| Relationship | 兩個 Entity 間具型別與補充資訊的正式關聯。 |
| Artifact | 任何受管理的文件、試算表、程式或輸出成果。 |
| Artifact Version | Artifact 的單一版本。 |
| Evidence | 可驗證決策或操作的證據。 |
| Migration | 由舊結構轉換至新結構的受控流程。 |
| Schema | Logical 結構定義，不等於實際試算表。 |
| View | 唯讀投影，不是 Source of Truth。 |
| **名詞** | **定義** |
| Canonical Source／正式來源 | 某項人工維護資料唯一被視為正式的保存位置。 |
| Current／目前狀態 | 代表現在可操作狀態的資料；通常不保存完整歷史。 |
| Event／事件紀錄 | 按時間新增、不可靜默覆寫的歷史紀錄。 |
| Registry／登錄表 | 保存可重複引用、具版本或狀態管理的正式定義清單。 |
| Relationship／關聯 | 兩個資料實體之間的正式連結；多對多關係通常以獨立表保存。 |
| Projection／投影 | 由正式來源透過公式、查詢或自動化產生的目前結果。 |
| View／檢視頁 | 用於閱讀、篩選、排序、彙整或排程的頁面，不是正式來源。 |
| Schema／資料結構規格 | 定義分頁、欄位、型別、主鍵、關聯、空值、Owner、保護與驗證的規格。 |
| Manifest／結構清單 | 記錄工作簿分頁、欄位、公式、驗證、保護、群組等結構，用於前後比對。 |
| Candidate Workbook／候選工作簿 | 與正式版本分離、用於建置、遷移與驗證的副本。 |
| Migration／遷移 | 將舊資料或舊結構受控轉換到新工作簿／新結構的流程。 |
| Mapping／對應規則 | 說明來源欄位／值如何轉換到目標欄位／值。 |
| Provenance／來源追溯 | 可回查資料來自哪個檔案、分頁、列、ID、批次或證據。 |
| Readback／寫後讀回 | 寫入後重新讀取實際結果，以確認位置、內容與邊界。 |
| Identity Guard／識別防護 | 用主鍵或穩定識別欄確認寫入沒有落到錯誤紀錄。 |
| Boundary Guard／邊界防護 | 讀取鄰近列／欄或範圍邊界，確認寫入沒有擴散。 |
| Atomic Write／單一責任寫入 | 一次寫入只處理一個明確責任，且可獨立驗證與回復。 |
| Append-only／只新增 | 只新增新紀錄，不修改既有歷史列。 |
| Supersede／取代 | 建立新版本取代舊版本；舊版本保留並標示不再適用。 |
| Validation／驗證 | 用規則檢查資料型別、必填、唯一性、關聯、枚舉或其他條件。 |
| Verification／結果確認 | 檢查操作是否真的完成且沒有意外影響；包含 Readback 與差異比對。 |
| Stop Point／停止點 | 目前工作安全結束的位置，以及下一步前必須確認的事項。 |
| Recovery Source／復原來源 | 可用來回復的備份、候選副本、版本歷史或原始資料。 |
| Connector／連接器 | 代表 AI 或系統讀寫 Google Sheets 的工具介面；其能力必須以實際測試為準。 |
| UNKNOWN／未知 | 來源不足以確定的值；不得用猜測填補。 |
| Not Applicable／不適用 | 該欄位對此紀錄不適用，與未知或空白不同。 |

Canonical Source／正式來源

同一項資訊唯一可由人工維護的正式位置。

Current／目前資料

保存目前有效、可操作狀態的資料。

Event／事件紀錄

保存一次已發生的變更、授權、執行、驗證或發布歷史，通常只新增。

Registry／正式清單

保存可重複引用、可停用或可版本化的定義。

Link／Relationship／關聯

以獨立列保存兩個資料對象的多對多關係。

View／檢視

由正式來源篩選、彙整或呈現的閱讀入口，不是第二份正式資料。

Projection／衍生欄位

由公式、QUERY、Pivot、Script 或其他來源產生的結果。

Candidate Workbook／候選工作簿

正式採用前用來建置、測試與驗收的受控版本。

Migration／遷移

依 Mapping 把既有資料與結構安全轉換至新版本，不是逐格複製。

Mapping／對應規則

說明來源分頁／欄位／值如何轉換到目標位置。

Manifest／結構清單

記錄工作簿、分頁與重要結構物件，用於前後比對。

Bounded Write／限定範圍寫入

只修改完成任務所需的已授權範圍。

Readback／寫入後重新讀取

寫入後重新讀取實際結果，確認值與位置正確。

Guard／防錯檢查

用識別欄位、邊界、公式或結構證明沒有寫錯位置或擴大影響。

Verification／驗證

以 Expected／Actual 與證據判定結果；不等於整個任務自動完成。

Build Gate／建置門檻

開始建置、發布或進入下一階段前必須通過的條件。

Recovery Source／復原來源

發生錯誤時可用於還原或重建的已確認資料、備份或版本。

Supersede／取代

建立新版本並保留舊版本與取代關係，不直接抹除歷史。

**返回導航｜查特定操作方法：[C3](04-rules-r01-r04.md#c3)；查工作簿、分頁、欄位與 Candidate 搭建方式：[D4](09-build-entry-r01-r12.md#d4)；查治理、核准與版本權威：B2；無法判斷入口：[A1](00-navigation.md#a1)。**
