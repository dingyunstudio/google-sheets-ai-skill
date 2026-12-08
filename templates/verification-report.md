# Google Sheets 驗證報告

[Skill 入口](../SKILL.md) · [任務契約](task-contract.md) · [Readback R04](../references/04-rules-r01-r04.md#c3-1-r04) · [完成與異常](../references/02-general-execution-and-recovery.md)

報告只記錄當次實際取得的證據。空白欄、勾選、工具 success 或填好此模板均不表示已通過。

## 一般任務最小輸出

適用 minimum-first，固定回報五項即可，不因此另建外部證據工程：

| 項目 | 結果 |
|---|---|
| Backup | 修改前原生備份 ID／URL、任務資料夾與 `old` 身分、MIME／parent 與讀回結果 |
| Expected | 核准 Target 應形成的結果 |
| Actual | 實際寫入／建立的結果；尚未驗證時明示 |
| Readback | 重新讀取的 Target、PK／必要 FK 與 Guard，Expected／Actual 是否一致 |
| Final Result | PASS／STOP；需要停止時附缺口及最後停點 |

Evidence 依原規則保存於任務核准、可在新對話取得的位置。若聊天不是正式紀錄來源，不作唯一證據。

## 複雜或升級任務

以下只使用適用欄位。技術驗收、正式採用與整個任務完成分別判定。

| 面向 | 記錄 |
|---|---|
| Task／Target | 主目的、workbook／sheet／PK／range、Environment、有效授權與核准版本 |
| Method | 實際工具／schema、request type、shape、field mask、Write Unit、時間與證據位置 |
| Actual changes | 真正寫入的值、公式、metadata 或結構；列出成功與未成功區塊 |
| Protected boundaries | 已核對未改的識別欄、鄰列／鄰欄、公式、note、validation、protection、merge、group、分頁等；只列有證據的部分 |
| Readback | 實際 RB 等級、資料／公式／cell metadata／structure／UI 讀回，Expected／Actual／Mismatch |
| Dependencies | 與本次修改直接相關的下游公式、計數、排序、呈現及代表性輸出；不默認全簿掃描 |
| Capability ceiling | 此次證明的 Environment／Method／Operation／shape／type／scope／scale、驗證日期、Evidence、Known Limits；未測項分開 |
| Backup／Recovery | 修改前 native backup ID／MIME／任務資料夾與 `old` parent／可讀性、未重播 copy、Recovery Source 與有無使用 |
| Error／correction | 初始失敗、零 mutation／partial／unknown 的證據；修復條件、次數、實際變更與 fresh readback；不得隱藏原失敗 |
| Remaining Gap | 未驗證、缺證據、尚未修改或需要負責人決定的項目 |
| Final Result／Stop | PASS／STOP 或適用 Gate 的 PASS／PARTIAL／FAIL；目前狀態、最後成功讀回、下一步與所需授權 |

## 依變更選擇必要證據

- **Update：**核准欄位、唯一 PK 與必要 boundary；不能只看列號或 success。
- **Create／Append：**完整新列／物件、PK／FK、允許值與鄰界；錯誤或未知後另查重複結果。
- **Formula／Projection：**formula text、effective／formatted result、來源語意、輸出邊界、空白／錯誤與代表性下游。
- **Structure：**Before／After metadata、實際 affected scope、相鄰結構與必要 UI；Values-only 不足。
- **Row Group：**range、depth、parent、collapsed、相鄰群組與適用跨 Session／visibility 檢查；metadata PASS 不等於 presentation PASS。
- **Migration／Build：**Mapping、資料與結構差異、Reconciliation、Manifest、Acceptance、Recovery；技術通過最高 READY_FOR_RELEASE_REVIEW，正式採用另有核准。

UI／API 分別標記 VERIFIED_UI_AND_API、UI_ONLY、API_ONLY、CONFLICT 或 NOT_VERIFIED。這些是證據層的結果，不擅自改成目標工作簿的業務狀態值。

## 不能宣告完成的情況

缺少本次任務所需的事前原生備份或無法確認它位於指定任務資料夾的 `old` 時，不得宣告寫入任務 PASS。

PK 非唯一、boundary drift、Result Unknown／Partial State、額外 mutation、必要 metadata 不可得、Expected／Actual 不符且不符合一次有界修復條件、或仍有未解決關鍵異常時，停止後續批次並留下當前狀態。

同一問題最多一次符合原條件的 bounded recovery；fresh readback 後仍錯即 STOP。完整還原、擴大修復、改用新 target 或改動權限，都不能由本報告自動授權。

文件文字核對通過不等於當前工具或雲端實測通過；單一範圍成功不等於其他形狀、型態、規模、環境、權限或正式使用均已驗證。

© 2026 定沄整合設計工作室。依 [LICENSE](../LICENSE) 所列 CC BY-NC-SA 4.0。
