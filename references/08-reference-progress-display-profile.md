> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="c3-3-rf01"></a>
### **C3.3-RF01｜進度條設定參數**

**OPERATIONAL REFERENCE｜保存已累積的文字進度條、視覺呈現操作方法及有界歷史觀察，供 AI 依問題查閱及使用。歷史觀察不是當次 Target、Authority、Capability 或施工授權；先讀 [C3.1](04-rules-r01-r04.md#c3-1) Rule，當次工具能力、必要讀回與限制依 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11) 判定。**

* 正式資料來源：Completed Task Count、Total Task Count、Progress Percentage。  
* 文字顯示範例：完成數／總數與百分比。  
* 視覺條可使用 Google Sheets SPARKLINE bar 或等價公式。  
* 視覺條只屬 View／Formula Presentation，不是 Canonical Source，不得取代 Task Status。  
* 黑白列印、顏色失效或公式未載入時，仍必須看得到 Completed／Total 與百分比文字。  
* 若進度條公式或來源 projection stale，Dashboard 顯示 warning，不直接改來源資料。

<a id="c3-3-rf01-01"></a>
##### **C3.3-RF01.01｜Textual Progress Formula Profile**

Evidence Scope｜本節保存文字型進度呈現的完整公式輪廓與 Readback 項目；Current 使用仍回 [C3.1-R09](07-rules-r09-r12.md#c3-1-r09)。

Canonical Inputs｜Completed Task Count、Total Task Count、Progress Percentage。不得由文字條或顏色反推正式進度。

Google Sheets 可用實作例｜使用 REPT 或等價文字公式，將比例轉成固定長度的實心／空心字元；公式只負責 Presentation，不改來源狀態。

空值與邊界｜Total 為空或 0 時不得除以 0；Progress 空白不得自動改寫成 0；低於 0 或高於 100% 的值應顯示 warning 或停止，不得靜默截斷後宣稱正常。

Readback｜同時核對來源數字、百分比文字、視覺條長度與代表性 Dashboard 顯示；公式未載入、投影 stale 或文字／數字不一致時，狀態不得宣稱完成。

<a id="c3-3-rf01-02"></a>
##### **C3.3-RF01.02｜Numeric／Text／Visual Readback Matrix**

驗證矩陣至少包含：Completed、Total、Percentage、正式狀態文字、文字視覺條、Expected、Actual、Mismatch Class 與是否需停止。

無障礙證據｜黑白列印、顏色失效、字型替換或公式暫未載入時，仍須可從數字與正式文字理解進度；顏色與字元條只作輔助。

操作邊界｜當次 100%、超過 100%、空白、零分母與其他呈現邊界仍須依 R09／R11 判定，不能以歷史樣本取代必要的當次驗收。

### 文字條公式及樣本讀回

原公式（A2 為說明性座標）：`=IF(A2="","",TEXT(A2,"0%")&"｜"&REPT("█",ROUND(A2*10,0))&REPT("░",10-ROUND(A2*10,0)))`。先驗來源數字屬 0–1、分母有效；公式本身沒有非法值 guard。空白顯示空白，0 為十個空心，25% 四捨五入成三個實心，50% 五個實心；SPARKLINE bar 可作替代顯示而非資料來源。另有歷史 20 格長度的樣本，公式、effective 和 formatted 讀回相符；同一四捨五入規則的計算示例：32%→6/20、46%→9/20、18%→4/20。保留數值與文字，不能由 bar 反推精確比例。公式推導與實際 Before/After 分開驗收；100%、超過100% 等邊界須依上述空值與邊界規則個別核對。保護來源，若 stale 顯示警告。

完整數字／文字／視覺對位（計算示例）：先由 Completed／Total 得精確比例，再顯示整數百分比，20 格的長度按 `ROUND(比例*20,0)` 及其餘空格計算。

| Completed | Total | 實際比例 | 百分比文字 | 20 格文字條（實心／空心） |
|---:|---:|---:|---:|---|
| 2 | 16 | 12.5% | 13% | 3／17：`███░░░░░░░░░░░░░░░░░` |
| 5 | 10 | 50% | 50% | 10／10：`██████████░░░░░░░░░░` |
| 3 | 4 | 75% | 75% | 15／5：`███████████████░░░░░` |

12.5% 的顯示取整與 2.5 格取整各自進位，不能由 3/20 推論真實比例 15%，也不能把整數文字 13% 當正式數值。核對 Completed、Total、原比例、公式、effectiveValue、formattedValue、實心及空心格數、正式狀態文字與 Expected／Actual；分母無效、stale、非法比例或不一致依 R09 STOP／warning，不能修改來源來配合顯示。
