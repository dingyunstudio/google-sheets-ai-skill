# Google Sheets AI Editing Skill

[English](README.md) | [繁體中文](README.zh-TW.md)

[![請我喝杯咖啡](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/dingyunstudio)

**這是一套輔助 AI 操作 Google Sheets 的 Skill**，由定沄整合設計工作室整理，供 AI 讀取並依循。

協助 AI 先確認試算表、資料意義與修改範圍，再限定寫入、立即回讀、核對結果與未改動邊界。

Skill 提供方法與檢查準則；實際讀寫由當次工具執行。本套件不自帶連線、操作程式或自動建表服務，也不保證 AI 永不出錯。成果以當次操作與驗證為準。

> **版本：0.1.0。**
>
> 包含 Skill、13 份分章及兩份模板。本套件已完成 Google Sheets 原生操作實測，以及包含修改前備份與結果讀回的 ChatGPT 實機編輯測試。

**快速導覽：** [功能情境](#capabilities) · [使用方式](#usage) · [操作章節](#chapters) · [授權商用](#license)

<a id="capabilities"></a>

## 可以怎麼幫你修改 Google Sheets？

以下是方法涵蓋的需求情境，實際是否能操作，仍須確認當次工具、權限與驗證能力。在對話裡說明想做的事，AI 會先讀表、確認做法，再依核准範圍操作及檢查。

### 常見修改需求

| 你想做什麼 | 你可以怎麼說 | AI 會怎麼處理 |
|---|---|---|
| **先讀懂欄位** | 「先讀這份表，說明各欄用途，先不要改。」 | 限定唯讀探索，分清人工欄、公式欄與資料來源，指出無法確認的地方。 |
| **只改指定紀錄** | 「依編號找到這筆，只改負責人，其他不要動。」 | 以唯一主鍵定位，只寫核准欄位，立即讀回並確認身分與邊界。 |
| **跨分頁比對** | 「把兩張分頁依編號對上，先提出做法。」 | 先確認來源、目標、欄位 Mapping 與例外，再提出跨表方案；規劃期間不寫入。 |
| **新增下拉選單** | 「新增下拉選單，原本公式要保留。」 | 查明允許值與依賴，確認結構變更方案，核准後檢查 validation、公式及其他必要 metadata。 |
| **顯示選項百分比** | 「幫我加入顯示百分比的選項公式。」 | 先確認選項與百分比的對應規則、資料來源及空值處理；核准後加入公式，核對公式與顯示結果，保留原始輸入資料。 |
| **查明公式錯誤** | 「這個顯示公式有錯，幫我查來源。」 | 分別核對公式、實際結果與來源，不用固定值覆蓋公式假裝修好。 |
| **建立新版工作簿** | 「依核准規格建立新版工作簿。」 | 在具名 Candidate 建置，按結構、資料、公式、驗證及 Recovery 條件驗收，再交回正式採用決策。 |
| **查明部分寫入結果** | 「剛剛只改成功一部分，先查清楚。」 | 停止下一批，逐區塊回讀成功／未成功範圍，依原規則判斷最小修復或停止。 |

修改既有 Google 試算表前，AI 須在指定任務資料夾的 `old` 子資料夾建立並驗證一份 Google 原生整簿備份。其後一般更新仍採有界寫入與立即讀回的最小必要流程。

### 適用工作

| 你可以怎麼說 | AI 會怎麼處理 | 最後拿到什麼 |
|---|---|---|
| 「幫我看懂這份表，先不要改。」 | 讀取指定範圍，分清輸入、公式、資料來源與無法確認的地方。 | 欄位用途、已確認的事實與待確認事項。 |
| 「只把這筆資料的負責人改掉。」 | 確認唯一紀錄及核准欄位，修改後立即回讀並核對邊界。 | 該欄位的實際結果、回讀與未改動範圍的檢查結果。 |
| 「新增選項對應的百分比顯示，原始資料要保留。」 | 先確認對應規則、來源及空值處理，核准後加入公式並核對顯示結果。 | 公式與顯示結果的檢查，以及原始輸入資料的保留情況。 |
| 「依規格建立新工作簿，先讓我驗收。」 | 在具名 Candidate 建置，核對結構、資料、公式、驗證與 Recovery 條件。 | 候選工作簿、驗收結果與待決事項；是否正式採用由你決定。 |

保留原工作簿、另建新檔或正式切換，均依你確認的方案處理；未驗證或未完成的部分會明確說明。

<a id="usage"></a>

## 使用方式

### 工具與權限需求

- 可讀取完整套件與適用章節的 AI 環境。
- Google Drive／Sheets 連接工具與目標試算表權限，支援當次所需的原生讀取、修改及回讀。
- 從 GitHub 載入時，需要 GitHub 連接工具及 repository 讀取權限。

本套件不指定帳號方案；實際可用能力依當次環境、工具及權限確認。

### 第一次載入

使用 GitHub 入口時，將下列 repository 提供給可讀取它的 AI；在支援本機 Skill 的環境，也可以提供完整 google-sheets-ai-skill 資料夾。請 AI 先讀 [SKILL.md](SKILL.md)，再提供 Google Sheets 連結與需求：

```text
@github 請使用 dingyunstudio/google-sheets-ai-skill，先讀 SKILL.md。
@google drive 這是我要處理的 Google 試算表：[試算表連結]
先看內容，幫我確認如何修改；還不要動手。
```

### 同一對話繼續使用 DYS

同一對話完成首次載入後，可以用「DYS」指稱這套 Skill，例如：

```text
用 DYS 處理這份試算表：[試算表連結]
依編號找到這筆，只改負責人，其他不要動。
```

同一對話可以接著補充限制；換目標、分頁或範圍時，AI 仍需重新定位。新對話須重新取得套件與目前狀態。同時使用 Docs／Sheets 方法時，依文件 URL 與任務辨識，不單靠「DYS」品牌詞選工具。

### AI 會怎麼處理你的需求

1. **先確認目標與資料。** 技術定位由 AI 查明；真正影響範圍或業務語意的歧義才交由你決定。[任務契約](templates/task-contract.md)是 AI 工作紀錄，不是使用者必填表。
2. **提出白話方案並取得明確核准。** 讀取、規劃、修改、另建候選與正式切換分清；技術上可寫不等於已授權。
3. **先備份，再依風險選方法。** 每個操作任務先確認指定任務資料夾，在其中建立或沿用唯一的 `old`，並於首次寫入前驗證原生整簿副本。一般更新其後保留簡單寫入路徑；結構、跨表一致性、遷移或異常再升級其他適用檢查。
4. **每批寫入後立即回讀。** 核對值、公式、必要 metadata 與保護邊界；不以工具成功代替結果。
5. **交代可查證結果。** 一般更新回報 Expected／Actual／Readback／PASS 或 STOP；較複雜任務使用[驗證報告](templates/verification-report.md)，列明未完成與停點。

<a id="verification"></a>

### 實測範圍與限制

已在 Codex 進行四批隔離的 Google Sheets 後台情境實測，涵蓋限定值更新、跨分頁傳送、下拉與百分比公式、分批寫入、部分結構操作、有界修復與停止，以及五筆虛構資料的工作簿建置與遷移。結果只適用各批凍結版本、工具、資料型態及範圍。ChatGPT 實機編輯任務也已成功：修改前建立備份、修改試算表，並以目標資料讀回確認結果。該任務中 Sheets 的 `modified_time` 比資料讀回稍晚更新；原因尚未確認，因此不單靠修改時間判定寫入是否成功。

隔離情境的結構結果主要為 API／metadata 證據。畫面互動、跨 Session、權限阻擋、真實中斷／並行及完整還原尚未驗證；不代表整套 Skill 或所有環境均已通過驗收。

### 使用環境與本機安裝

- 可讀取完整套件與必要章節的 AI 環境。
- 可對目標 Google Sheets 進行所需原生讀取、修改及回讀的工具，與相應文件權限。
- 需要驗證公式、validation、protection、merge、Row Group 等時，須取得相應 cell／structure metadata；版面或互動敏感任務須另有可見結果證據。

只有純文字讀取能力時，可以理解資料、提出規劃；不能宣稱已修改或通過結構驗收。本套件不指定帳號方案，也不假定特定 Connector 在所有環境可用。各操作需按目前 schema、權限、範圍與證據重新判定。

讀得到 GitHub 不代表能寫入 Google Sheets。本機 Skill 的安裝方式依各 AI 工具支援而定；套件須保留 SKILL.md、references、templates、LICENSE、LICENSES 與 COMMERCIAL.md，讓操作導航及授權資訊可用。本機歷史備份 old 不納入安裝或公開套件。

<a id="chapters"></a>

## 章節與來源原則

### 操作章節

| 分章 | 用途 |
|---|---|
| [00 任務導航](references/00-navigation.md) | A1：依需求選路、交接與回退 |
| [01 一般准入](references/01-general-assessment.md) | B2-A.1／.2：目標、權責、來源、能力與復原 |
| [02 一般執行與異常](references/02-general-execution-and-recovery.md) | B2-A.3～.5：minimum-first、回讀、一次有界修復與停止 |
| [03 跨分頁與結構](references/03-multi-sheet-and-structure.md) | B2-B：傳送、結構、Migration 與 Recovery |
| [04 規則 R01–R04](references/04-rules-r01-r04.md) | 安全、探索、工具、原生備份與 RB1–RB5 |
| [05 規則 R05–R06](references/05-rules-r05-r06.md) | updateCells、merged anchor、batch 與 Atomicity |
| [06 規則 R07–R08](references/06-rules-r07-r08.md) | Structure、Protection 與 Row Group |
| [07 規則 R09–R12](references/07-rules-r09-r12.md) | 呈現、Projection、能力判定與精確值正規化 |
| [08 進度呈現支援參考](references/08-reference-progress-display-profile.md) | R09 所需通用 profile、數值／文字／視覺核對 |
| [09 建置入口與 R01–R12](references/09-build-entry-r01-r12.md) | D4：規格草案、核准建置、欄位與 Mapping |
| [10 建置 R13–R22](references/10-build-r13-r22.md) | 分頁功能、資料契約、Candidate 與 Reconciliation |
| [11 建置 Gate 與驗收參考](references/11-reference-build-gates-and-acceptance.md) | D4 必要 Mapping、Manifest、驗收與返回條件 |
| [12 名詞與命名](references/12-terms-and-naming.md) | E5：術語、Canonical／Display／Alias 與未知值 |

操作分章與模板以繁體中文撰寫；英文 README 提供使用介紹，並非整套英文翻譯。依需求讀取，不要求每次載入全部分章。08／11 保留支援參考的角色，並不因放在 references 目錄就成為獨立授權或歷史實測證明。

### 原方法與公開版的關係

本套件保留完整規則識別、適用條件、例外、能力限制與停止／復原邊界；移除私人識別與不必要案例，將私人跨冊依賴改由任務契約及核准規格承接。案例可以整段或局部刪除，必要方法仍留在操作規則。

使用本套件無須取得其他私人手冊或中央 Ledger，亦不要求安裝其他協作方法。業務欄位、狀態值及正式來源由各工作簿的負責人定義。

<a id="license"></a>

## 授權與商用

### 非商用使用

© 2026 定沄整合設計工作室。文字與模板採 [CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt)，逐檔範圍見 [LICENSE](LICENSE)。

### 商用授權與聯絡

本專案定位為原始內容公開、非商用免費，非 OSI 定義的開源授權。需要商用許可請見 [COMMERCIAL.md](COMMERCIAL.md)，聯絡 [dingyun.studio@gmail.com](mailto:dingyun.studio@gmail.com)。

目前歡迎提出問題與改進建議。合入第三方實質內容前，需先釐清其授權及商用再授權安排。

## ☕ 贊助支持

如果這套 Skill 對你有幫助，歡迎[請我喝杯咖啡](https://ko-fi.com/dingyunstudio)，支持後續維護。

贊助為自願支持，不包含商用授權；商用需求請見 [COMMERCIAL.md](COMMERCIAL.md)，另外聯絡工作室。
