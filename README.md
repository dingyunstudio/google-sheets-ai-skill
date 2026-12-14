# Google Sheets AI Editing Skill

[English](README.md) | [繁體中文](README.zh-TW.md)

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/dingyunstudio)

**A practical way for AI to work with Google Sheets: read the rules, back up first, then edit precisely and verify.**

Created by 定沄整合設計工作室 (DingYun Studio), this Skill brings together effective Google Sheets operating methods, troubleshooting experience and verification practices developed through actual use. It supports everyday data maintenance, formulas and presentation, cross-tab workflows, structural changes and workbook building.

> Version: 0.1.0 | Includes SKILL.md, 15 operating chapters and references, and two templates.

**Quick links:** [Key features](#features) · [Quick start](#usage) · [What you can do](#capabilities) · [Workflow](#workflow) · [Operating documents](#chapters) · [License and commercial use](#license)

<a id="features"></a>

## Key features

- **Read the rules first:** obtain SKILL.md, task navigation and applicable operating methods rather than acting from memory or starting from scratch.
- **Native pre-edit backup:** create and verify one full-workbook native copy for each existing spreadsheet to be changed in an editing task. Reuse that backup for later batches in the same task.
- **Precise edits:** establish record identity, data sources and approved boundaries; protect existing formulas, formats and structures.
- **Immediate readback:** verify actual values, formulas, required metadata and protected boundaries rather than treating tool success as acceptance.
- **Structured troubleshooting:** inspect current state, use established bounded recovery methods or stop; do not blindly replay writes.

<a id="usage"></a>

## Quick start

### First use

Provide this repository or the complete Skill folder to an AI that can read it, then supply your spreadsheet link and request. For example, in an environment with GitHub and Google Drive connections:

```text
@github Use dingyunstudio/google-sheets-ai-skill.
Read SKILL.md, A1 task navigation and the applicable chapters in full first, then follow their rules.
@google drive Here is my Google spreadsheet: [spreadsheet link]
Read it and propose the changes. Do not edit yet.
```

### Continue using DYS in the same conversation

After loading the Skill, refer to it as “DYS” in the same conversation without repeating the entire instruction.

```text
Use DYS for this spreadsheet: [spreadsheet link]
Find this record by ID and change only the assignee. Leave everything else alone.
```

Route each new task through A1 again; identify any new target, tab or scope afresh. A new conversation must obtain the Skill and current state again. When using both Docs and Sheets methods, select the method by document URL and actual task, not the DYS brand name alone.

<a id="capabilities"></a>

## What you can do

| Request | What you can say | How the Skill guides the AI |
|---|---|---|
| Read-only discovery | “Explain these columns. Do not edit yet.” | Distinguish inputs, formulas, data sources and open questions. |
| Precise record updates | “Find this record by ID and change only the assignee.” | Confirm a unique primary key, approved fields and protected boundaries. |
| Cross-tab workflows | “Match these tabs by ID and propose an approach first.” | Confirm sources, targets, mappings and exceptions; keep planning read-only. |
| Dropdowns and conditional formatting | “Add a dropdown and preserve the existing formulas.” | Confirm allowed values, dependencies and structures; after approval, verify rules, formulas and metadata. |
| Formulas and percentages | “Show a percentage for each option and preserve the original inputs.” | Check mappings, blanks, formula text, actual values and displayed results. |
| Tabs and Row Groups | “Organize the groups while preserving headers and collapsed states.” | Check Before/After, group ranges, member visibility and required persistence. |
| Workbook building and migration | “Build a new workbook from the approved specification for review.” | Build an identified Candidate; verify structure, data, formulas, controls, mapping and recovery; formal adoption remains your decision. |
| Formula or write troubleshooting | “Only part of the last change succeeded. Investigate first.” | Check formulas and results separately, stop subsequent batches, and determine whether bounded recovery is eligible or execution must stop. |

These are operating methods provided by the Skill. Actual execution depends on current tools, permissions, authorization and verification capability. Keeping the original workbook, creating another file or formally switching versions follows the approved plan.

<a id="workflow"></a>

## How the AI handles your request

1. **Read the methods:** obtain [SKILL.md](SKILL.md), [A1 task navigation](references/00-navigation.md#a1) and the applicable rules and operational references before proceeding; no execution without required content.
2. **Confirm target and authorization:** identify the target, record keys, scope, data responsibilities and tool capability; present a concrete plan and obtain explicit approval. Read-only and planning tasks do not write. The [task contract](templates/task-contract.md) is an AI work record, not a mandatory user form.
3. **Back up first:** before modifying each existing spreadsheet, create a native full-workbook copy in the unique `old` subfolder of the specified task folder. Verify its identity, location and required contents, then report a brief confirmation before editing. Do not write if the backup cannot be verified; reuse it for later batches of the same task.
4. **Edit precisely and read back:** choose a method appropriate to the approved scope and risk. Immediately check actual results and guards after each Write Unit; use the applicable recovery or stop rule if an anomaly appears.
5. **Report outcomes:** ordinary edits report Backup, Expected, Actual, Readback and PASS or STOP. More complex tasks use the [verification report](templates/verification-report.md) and state actual gaps and the stopping point.

<a id="verification"></a>

**Acceptance is based on the current task's result.** Established operating knowledge remains useful in a new conversation; the AI still checks the current tools, data and applicability rather than assuming another environment's results apply. Report incomplete work in the current task accurately.

## Environment

- An AI environment that can read the complete Skill and applicable chapters.
- Tools and document permissions supporting the necessary native Google Drive/Sheets reads, edits, backups and readback.
- Relevant cell/structure metadata for formulas, validation, protection, merges and Row Groups; visible-result evidence for layout- or interaction-sensitive tasks.

The package includes no connector, execution program or automatic workbook-building service, specifies no subscription tier and does not guarantee error-free AI behavior. Plain-text access supports understanding and planning, not write or structural verification capability. GitHub loading requires repository read access; local installation depends on the AI tool. Keep SKILL.md, references, templates, LICENSE, LICENSES and COMMERCIAL.md together. Exclude local historical `old` backups from installation.

<a id="chapters"></a>

## Operating documents

Start with [SKILL.md](SKILL.md) and A1, then read applicable chapters rather than loading every reference for every task. Rules define admission and stopping boundaries. Operational references provide concrete methods, requests, readback and troubleshooting; they are not independent authorization.

| Chapter | Purpose |
|---|---|
| [00 Task navigation](references/00-navigation.md) | A1: routes, handoff and return paths |
| [01 General admission](references/01-general-assessment.md) | B2-A.1/.2: target, authority, source, capability and recovery |
| [02 Execution and recovery](references/02-general-execution-and-recovery.md) | B2-A.3–.5: minimum-first, readback, one bounded recovery cycle and stops |
| [03 Cross-sheet and structure](references/03-multi-sheet-and-structure.md) | B2-B: transfer, structural operations, migration and recovery |
| [04 Rules R01–R04](references/04-rules-r01-r04.md) | Safety, discovery, tools, native backup and RB1–RB5 |
| [05 Rules R05–R06](references/05-rules-r05-r06.md) | updateCells, merged anchors, batches and atomicity |
| [06 Rules R07–R08](references/06-rules-r07-r08.md) | Structure, protection and Row Group |
| [07 Rules R09–R12](references/07-rules-r09-r12.md) | Presentation, projections, capability gates and exact normalization |
| [08 Progress profile](references/08-reference-progress-display-profile.md) | Supporting R09 parameters and numeric/text/visual verification |
| [09 Build entry and R01–R12](references/09-build-entry-r01-r12.md) | D4: draft specification, approved build, fields and mapping |
| [10 Build R13–R22](references/10-build-r13-r22.md) | Sheet responsibilities, data contracts, candidates and reconciliation |
| [11 Build gates and acceptance](references/11-reference-build-gates-and-acceptance.md) | Required mapping, manifests, acceptance and return conditions |
| [12 Terms and naming](references/12-terms-and-naming.md) | E5: terms, canonical/display/alias and unknown values |
| [13 Structure and Row Group operations](references/13-operational-structure-and-row-groups.md) | Before/After, groups, visibility, structural operations and troubleshooting |
| [14 Cell and batch operations](references/14-operational-cells-and-batches.md) | Requests, field masks, formulas, readback, batch errors and migration |

Operating chapters and templates are written in Traditional Chinese; the English README is a user introduction. Chapters 08 and 11 are supporting references; 13 and 14 provide concrete operating methods. No private manuals, central ledger or separate collaboration-method installation are required. Each workbook owner defines business fields, status values and canonical sources.

<a id="license"></a>

## License and commercial use

### Noncommercial use

© 2026 定沄整合設計工作室. Documentation and prose templates use [CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt); see [LICENSE](LICENSE) for file scope.

### Commercial permission and contact

The project makes its source content available for noncommercial use; it is not offered under an OSI-approved open-source license. For separate commercial permission, see [COMMERCIAL.md](COMMERCIAL.md) and contact [dingyun.studio@gmail.com](mailto:dingyun.studio@gmail.com).

Questions and improvement suggestions are welcome. Before accepting substantive third-party contributions, clarify their license and commercial sublicensing arrangements.

## ☕ Support

If this Skill helps you, you are welcome to [buy me a coffee](https://ko-fi.com/dingyunstudio) to support ongoing maintenance.

Support is voluntary and does not include commercial permission. For commercial use, see [COMMERCIAL.md](COMMERCIAL.md) and contact the studio separately.
