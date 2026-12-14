# Google Sheets AI Editing Skill

[English](README.md) | [繁體中文](README.zh-TW.md)

[![請我喝杯咖啡](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/dingyunstudio)

**讓 AI 有方法地操作 Google Sheets：先讀規則、先備份，再精確修改與驗證。**

由定沄整合設計工作室整理，將實際操作 Google Sheets 累積的有效方法、排錯經驗與驗證準則，整理為 AI 可讀取並依循的 Skill。適用於日常資料維護、公式與呈現、跨分頁整理、結構調整及工作簿建置。

> 版本：0.1.0｜包含 SKILL.md、15 份操作章節與參考、兩份模板。

**快速導覽：** [核心特色](#features) · [快速開始](#usage) · [可以做什麼](#capabilities) · [操作流程](#workflow) · [操作文件](#chapters) · [授權商用](#license)

<a id="features"></a>

## 核心特色

- **先讀規則**：依任務讀取 SKILL.md、任務導航與適用技術，不憑印象直接操作或從頭試錯。
- **修改前原生備份**：每個修改既有試算表的操作任務，對每份目標工作簿建立並驗證一份原生整簿副本；同一任務後續批次沿用該備份。
- **精確修改**：確認紀錄身分、資料來源與核准範圍，保護原有公式、格式與結構。
- **立即讀回**：以實際值、公式、必要 metadata 與保護邊界驗證結果，不以工具回傳成功代替驗收。
- **有方法地排錯**：遇到異常先查實際狀態，依既有方法有界修復或停止，不盲目重送。

<a id="usage"></a>

## 快速開始

### 第一次使用

將本 repository 或完整 Skill 資料夾提供給可讀取它的 AI，再提供試算表連結與需求。例如，在支援 GitHub／Google Drive 連接的環境：

```text
@github 請使用 dingyunstudio/google-sheets-ai-skill。
先完整讀取 SKILL.md、A1 任務導航與本次適用章節，依其規則處理。
@google drive 這是我要處理的 Google 試算表：[試算表連結]
先看內容，提出修改方案；還不要動手。
```

### 同一對話繼續使用 DYS

首次載入完成後，同一對話可以用「DYS」指稱本 Skill，不需要每次重貼完整指令。

```text
用 DYS 處理這份試算表：[試算表連結]
依編號找到這筆，只改負責人，其他不要動。
```

同一對話的新任務仍須依 A1 重新分流；換目標、分頁或範圍時重新定位。新對話需重新取得 Skill 與目前狀態。若同時使用 Docs／Sheets 方法，以文件 URL 與實際任務辨識，不單靠 DYS 品牌詞選工具。

<a id="capabilities"></a>

## 可以做什麼？

| 需求 | 可以這樣說 | AI 依 Skill 處理 |
|---|---|---|
| 唯讀理解資料 | 「先讀懂欄位，先不要改。」 | 分清輸入、公式、資料來源及待確認事項。 |
| 精確更新紀錄 | 「依編號找到這筆，只改負責人。」 | 確認唯一主鍵、核准欄位與未改動邊界。 |
| 跨分頁整理 | 「依編號比對兩張分頁，先提出做法。」 | 確認來源、目標、Mapping 與例外；規劃期間不寫入。 |
| 下拉與條件格式 | 「新增下拉選單，原本公式要保留。」 | 確認允許值、依賴與結構；核准後驗證 rule、公式及 metadata。 |
| 公式與百分比 | 「依選項顯示百分比，保留原始輸入。」 | 核對 Mapping、空白、公式本體、實際數值與顯示結果。 |
| 分頁與 Row Group | 「整理群組，保留標題列與原有收合。」 | 依結構規則核對 Before／After、群組範圍、成員可見性及必要持久性。 |
| 建立與遷移工作簿 | 「依核准規格建立新版，先讓我驗收。」 | 建立具名 Candidate，核對結構、資料、公式、驗證、Mapping 與 Recovery，正式採用由你決定。 |
| 排查公式或寫入異常 | 「剛才只成功一部分，先查清楚。」 | 分開核對公式與結果，停止後續批次，依規則判斷修復或停止。 |

這些是 Skill 提供的操作方法；當次能否執行，依實際工具、權限、授權及必要驗證能力確認。保留原工作簿、另建檔案或正式切換，均依核准方案處理。

<a id="workflow"></a>

## AI 如何處理你的需求？

1. **讀取方法**：先取得 [SKILL.md](SKILL.md)、[A1 任務導航](references/00-navigation.md#a1) 及本次適用規則／操作參考；必要正文未取得前不施工。
2. **確認目標及授權**：AI 查明目標、識別欄、範圍、資料責任及工具能力，提出白話方案並取得明確核准；唯讀與規劃不寫入。[任務契約](templates/task-contract.md) 是 AI 工作紀錄，不是使用者必填表。
3. **先備份**：修改每份既有試算表前，在指定任務資料夾的唯一 `old` 子資料夾建立 Google 原生整簿副本，確認備份身分、位置及必要內容，簡短回報後才修改。無法驗證備份就不寫入；同一任務後續批次不重複 Copy。
4. **精確操作並讀回**：依核准範圍與風險選擇方法，每個 Write Unit 後立即核對實際結果及 Guard；異常依規則修復或停止。
5. **回報結果**：一般修改固定回報 Backup／Expected／Actual／Readback／PASS 或 STOP；複雜任務使用 [驗證報告](templates/verification-report.md)，明確說明實際缺口與停點。

<a id="verification"></a>

**驗收依當次結果判定。** 已累積的操作知識不因新對話而失效；AI 仍應核對本次工具、資料與適用條件，而非直接套用其他環境的結果。未完成的當次工作如實回報。

## 使用環境

- 可讀取完整 Skill 與必要章節的 AI 環境。
- 可執行當次所需 Google Drive／Sheets 原生讀取、修改、備份與讀回的工具，以及相應文件權限。
- 公式、validation、protection、merge、Row Group 等驗收須能取得適用 cell／structure metadata；版面或互動敏感任務須另有可見結果證據。

本套件不自帶 Connector、執行程式或自動建表服務，不指定帳號方案，也不保證 AI 永不出錯。純文字讀取可用於理解與規劃，不代表具備寫入或結構驗收能力。從 GitHub 載入需要 repository 讀取權限；本機安裝依各 AI 工具支援。保留 SKILL.md、references、templates、LICENSE、LICENSES 與 COMMERCIAL.md 一同使用，不納入本機歷史備份 `old`。

<a id="chapters"></a>

## 操作文件

從 [SKILL.md](SKILL.md) 與 A1 進場，按任務讀取適用章節；不必每次讀完全部 Reference。Rule 定義准入及停止邊界，操作參考提供實際方法、Request、讀回及排錯，不構成獨立授權。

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
| [13 結構與 Row Group 實務](references/13-operational-structure-and-row-groups.md) | Before／After、群組與可見性、結構操作及排錯 |
| [14 儲存格與批次實務](references/14-operational-cells-and-batches.md) | Request、Field Mask、公式、讀回、批次錯誤與遷移 |

操作章節與模板以繁體中文撰寫；英文 README 提供使用介紹。08／11 為必要支援參考，13／14 提供具體操作方法。無須其他私人手冊、中央 Ledger 或協作方法；各工作簿負責人定義業務欄位、狀態與正式來源。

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
