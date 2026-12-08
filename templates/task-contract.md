# Google Sheets 任務契約

[Skill 入口](../SKILL.md) · [一般准入](../references/01-general-assessment.md) · [執行與異常](../references/02-general-execution-and-recovery.md) · [驗證報告](verification-report.md)

由 AI 承接使用者需求、已確認限制與工具讀回資料填寫。不是使用者必填表，不要求使用者提供可由工具查明的 sheetId、index、metadata 或技術分類。不能查得的必要資料明示缺口；只有影響目標、範圍或業務意義的歧義才請負責人決定。

## 一般小範圍更新

適用 B2-A.3-01.01 的 minimum-first 任務，只整理必要資訊；仍須完成 `old` 內的原生整簿備份，不強制另建外部 Task／Run／Manifest／JSON 或全工作簿盤點。

| 欄位 | 記錄 |
|---|---|
| Target | 唯一 workbook／sheet、正式 PK 或核准 bounded range；Update 的 PK hit count 必須為 1 |
| Authorization | 誰核准哪個明確方案、允許的欄位／值、不可碰的範圍；讀／寫權限與使用者核准分開 |
| Source／meaning | 正式來源、欄位意義、人工／公式責任、Allowed Values 與必要空值語意 |
| Expected／Before | 預期結果；fresh pre-read 的目前值、必要身分與邊界 |
| Method／Capability | 當前工具、schema／request shape、資料型態及已確認適用範圍；必要 Immediate Readback 可用 |
| Backup Gate | 指定任務資料夾 ID、`old` 資料夾 ID、修改前原生備份 ID／URL、MIME、parent 與讀回結果；未通過不得寫入 |
| Execution／Stop | 本批 bounded write、Readback 與 PASS／STOP；Before／可重讀 Target／明確 repair path 可承接局部修復，不取代 Backup Gate |

固定路徑：Pre-read → `old` 內原生備份及讀回 → Bounded Mutation → Immediate Readback → PASS／STOP。

只有規劃方向、技術上可編輯、歷史成功或此模板已填寫，均不構成正式寫入授權。

## 適用時增加的資料

結構／Schema／Protection／Validation／跨表一致性／Migration／Publication／大量破壞性變更、UNKNOWN／PARTIAL、額外 mutation、PK 非唯一或 boundary drift，轉入原規則完整路徑。以下按適用性記錄，不把每項當日常更新固定前置。

| 主題 | 必要內容與責任 |
|---|---|
| Objective／Scope | 要得到的結果、允許讀取與修改範圍、禁止事項、不處理項目及有效版本 |
| Identity／Source | Spreadsheet URL／ID、sheet title／sheetId、range／PK；Current／Candidate／History／View；正式來源及有衝突時由誰決定 |
| Authority | 資料定義、執行、審核與例外責任；同一人可以承接多種責任，但不可因此推測任務外授權 |
| Data contract | 每列粒度、欄位、型態、Allowed Values、Blank／Unknown／Not Applicable、公式／Projection／人工欄界線 |
| Unit／Write type | Create／Update／Append／Supersede、每批 bounded range、field mask、Expected count／values、跨區塊依賴 |
| Capability | Environment、工具／Method／Operation、schema、request shape、型態／規模、Verified Scope、Readback、Known Limits、驗證日期與證據；當次能力不能由歷史矩陣直接放行 |
| Structure／Candidate | Before 結構、受影響引用、候選身分、Manifest、核准設計版本、結構與 UI 驗收；草案不授權建置 |
| Mapping／template | 唯一核准 source template／version、Source→Target 欄位與值 mapping、ID 保留策略、unknown 處理；未唯一綁定前不實體建置 |
| Verification | RB1–RB5、所需值／公式／cell metadata／structure／UI、Identity／Boundary／dependency guards、Acceptance |
| Evidence／Handoff | 本次核准且接續對話可取得的紀錄位置、Actual／error、最後確認讀回與未完成；聊天非正式來源時不能作唯一紀錄 |
| Formal adoption | Candidate 驗收與正式採用／cutover 的授權分開；ID、權限、parent、來源或下游切換需明列 |

## 每個操作任務的原生備份與 Recovery

修改既有 Spreadsheet 時，每個操作任務在首次 Sheet Mutation 前，須在指定任務資料夾內建立或沿用唯一的 `old` 直接子資料夾，並在其中建立及驗證一份 native Spreadsheet copy。若任務資料夾無法唯一定位、`old` 身分不明，或當前工具不能完成放置及讀回，停止寫入；不得改用其他位置、Before State 或事後副本代替。

- 保存 Source ID、任務資料夾 ID、`old` ID、Backup ID／URL、名稱、parent、native MIME、時間與修改範圍；檢查身分、位置及適用內容。
- 若限制 exactly ONE，成功建立後只做 readback／驗證，不因重試或重新進場再次 copy。備份無效需另有明確 Recovery 決定或授權。
- 備份名稱須可辨識時間與任務；備份資料夾固定為指定任務資料夾內的 `old`。新任務重新備份；同一任務後續批次沿用已驗證副本。
- 完整 restore 不由一般 repair 預先授權，須考慮備份後的其他合法更新。

## 異常與接續

Mismatch 適用原 B2-A.3-04.04：affected range 明確有限、Before／backup 可確認原狀、Expected 無歧義、correction 仍在原 scope／authority，且無大量或結構 drift，才可同一問題最多一次 bounded recovery，之後 fresh readback。再次 mismatch 或 mandatory STOP 成立即停止。

UNKNOWN／PARTIAL 先保存現況與 fresh readback，不盲目重送。交接至少包含 Target、有效授權、來源、已成功／未成功範圍、最後 readback、未驗證處、Recovery 狀態與下一個停點。

© 2026 定沄整合設計工作室。依 [LICENSE](../LICENSE) 所列 CC BY-NC-SA 4.0。
