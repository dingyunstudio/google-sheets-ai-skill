> 定沄整合設計工作室｜Google Sheets AI Editing Skill 0.1.0。
> [Skill 入口](../SKILL.md) · [使用說明](../README.md) · [任務契約](../templates/task-contract.md) · [驗證報告](../templates/verification-report.md) · [授權](../LICENSE)
> 文件角色依原方法區分。

<a id="c3-3-rf01"></a>
### **C3.3-RF01｜進度條設定參數**

**NON-CURRENT EVIDENCE｜本節僅保存 Case／歷史證據，不得直接作為 Target、Authority、Capability 或施工授權。Current 方法一律先回 [C3.1](04-rules-r01-r04.md#c3-1) Rule；Current 能力判定一律回 [C3.1-R11](07-rules-r09-r12.md#c3-1-r11)。**

* 正式資料來源：Completed Task Count、Total Task Count、Progress Percentage。  
* 文字顯示範例：完成數／總數與百分比；本套件不保留私人工作簿實例。  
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

公開適配說明｜本節保留支援 R09 所需的通用 profile 與驗證欄位，已移除實際工作簿、公式座標、歷史樣本與回讀紀錄。它不是當前能力或已完成實測證據；100%、超過 100%、空白、零分母與呈現邊界須由當次環境實測，不能以本參考的存在判定通過。
