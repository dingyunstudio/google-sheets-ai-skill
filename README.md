# Google Sheets AI Editing Skill

[English](README.md) | [繁體中文](README.zh-TW.md)

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/dingyunstudio)

**A skill that guides AI agents operating on Google Sheets**, provided by 定沄整合設計工作室 (DingYun Studio).

It helps an agent identify the spreadsheet, understand data responsibilities and approved boundaries, make bounded changes, immediately read back the actual result, and check protected content.

The skill provides methods and verification criteria. Available tools perform the actual reads and writes. It includes no connector, execution program or automatic workbook-building service and does not guarantee error-free AI behavior. Results depend on the actual operation and verification.

> **Version: 0.1.0.**
>
> Includes the Skill, 13 reference chapters and two templates. The package has completed native Google Sheets operation tests and a successful live ChatGPT editing test with a pre-edit backup and result readback.

This English page covers the README. The operational chapters and templates are written in Traditional Chinese.

**Quick links:** [Editing scenarios](#capabilities) · [How to use it](#usage) · [Operating chapters](#chapters) · [License and commercial use](#license)

<a id="capabilities"></a>

## How can it help you edit Google Sheets?

These are scenarios covered by the method. Each operation still requires suitable tools, permissions and verification capabilities in the current environment. Describe what you want to do in chat. The AI reads the sheet, confirms an approach, then operates and checks the result within the approved scope.

### Common editing requests

| What you want to do | What you can say | How the AI helps |
|---|---|---|
| **Understand the columns** | “Read this sheet and explain the columns. Do not edit.” | Perform bounded read-only discovery, distinguish inputs from formulas and sources, and report uncertainties. |
| **Change a specific record** | “Find this record by ID and change only the assignee.” | Require a unique primary-key match, update approved fields, then read back identity and boundaries. |
| **Match records across tabs** | “Match these two tabs by ID. Propose an approach first.” | Confirm source, target, field mapping and exceptions; keep planning read-only. |
| **Add a dropdown** | “Add a dropdown and preserve the formulas.” | Confirm allowed values, dependencies and the structural change plan; after approval, verify validation, formulas and required metadata. |
| **Display option percentages** | “Help me add a formula that displays a percentage for each option.” | Confirm the option-to-percentage mapping, data source and blank-value handling first; after approval, add the formula, verify its formula text and displayed result, and preserve the original inputs. |
| **Investigate a formula error** | “This display formula is wrong. Check its source.” | Inspect formula text, effective results and sources; do not replace the formula with a fixed value. |
| **Build a new workbook** | “Build a new workbook from the approved specification.” | Build an identified candidate, verify data, structure, formulas, controls and recovery, then return the decision to adopt it formally. |
| **Investigate a partial write** | “Only part of the last change succeeded. Investigate first.” | Stop subsequent batches, read back each block and determine whether a bounded repair is eligible or execution must stop. |

Before editing an existing Google spreadsheet, the AI creates and verifies one native full-workbook backup in the `old` subfolder of the specified task folder. Ordinary updates then follow the minimum necessary workflow, with bounded writes and immediate readback.

### Supported workflows

| What you can say | How the AI helps | What you receive |
|---|---|---|
| “Help me understand this sheet. Do not edit yet.” | Reads the specified range, distinguishes inputs, formulas and sources, and identifies uncertainties. | Column explanations, confirmed facts and open questions. |
| “Change only the assignee for this record.” | Confirms a unique record and the approved field, then reads back immediately and checks the boundaries. | The actual field result, readback and checks on the protected content. |
| “Display a percentage for each option and preserve the original data.” | Confirms the mapping, source and blank-value handling; after approval, adds the formula and checks the displayed result. | Checks of the formula, displayed result and preservation of the original inputs. |
| “Build a new workbook from the specification so I can review it.” | Builds an identified Candidate and checks structure, data, formulas, validation and recovery conditions. | A candidate workbook, acceptance results and open decisions; you decide whether to adopt it formally. |

Keeping the existing workbook, creating another file or formally switching versions follows the plan you approve. Unverified and incomplete work is reported explicitly.

<a id="usage"></a>

## How to use it

### Required tools and permissions

- An AI environment that can read the complete package and applicable chapters.
- Google Drive/Sheets connected tools and target spreadsheet permissions supporting the native reads, writes and readback required for the task.
- A GitHub connected tool and repository read access when loading from GitHub.

The package specifies no account subscription tier. Available capabilities depend on the current environment, tools and permissions.

### First load

For GitHub loading, provide the repository below to an AI that can read it. In an environment supporting local skills, you can instead provide the entire google-sheets-ai-skill folder. Ask the AI to read [SKILL.md](SKILL.md), then provide your Google Sheets link and request:

```text
@github Use dingyunstudio/google-sheets-ai-skill and read SKILL.md first.
@google drive Here is the Google spreadsheet: [spreadsheet link]
Read it and propose the changes. Do not edit yet.
```

### Continue using DYS in the same conversation

After the first load, you can refer to this Skill as “DYS” in the same conversation, for example:

```text
Use DYS for this spreadsheet: [spreadsheet link]
Find this record by ID and change only the assignee. Leave everything else alone.
```

In the same conversation, continue with additional requirements. A new target, tab or scope requires fresh identification; a new conversation must obtain the package and current state again. When using both Docs and Sheets methods, identify the document type from the URL and task, rather than the “DYS” brand name alone.

### How the AI handles your request

1. **Identify the target and data.** The agent obtains technical identifiers; it asks you about ambiguities that affect intent, scope or business meaning. The [task contract](templates/task-contract.md) is an agent work record, not a mandatory user form.
2. **Present a concrete plan and obtain explicit approval.** Reading, planning, writing, creating a candidate and formal cutover have separate boundaries. Technical edit access does not establish authorization.
3. **Back up, then match the method to the risk.** For each editing task, identify the specified task folder, create or reuse its unique `old` subfolder, and verify a native full-workbook copy there before the first spreadsheet mutation. Ordinary updates then keep the minimum-first write path; structural changes, coherent cross-sheet writes, migration and anomalies trigger additional checks.
4. **Immediately read back each bounded write unit.** Compare values, formulas, required metadata and guards. A success response is not the result.
5. **Report verifiable outcomes.** Ordinary updates report Expected, Actual, Readback and PASS or STOP. More complex tasks use the [verification report](templates/verification-report.md), including gaps and the last safe stopping point.

<a id="verification"></a>

### Test coverage and limits

Four batches of isolated Google Sheets backend scenarios have been tested in Codex. They cover bounded value updates, cross-sheet transfers, dropdowns and percentage formulas, staged writes, selected structural operations, bounded repair and stopping behavior, and workbook construction and migration using five fictional records. Results apply only to each batch's frozen package version, tools, data types and scope. A live ChatGPT editing task also succeeded: a backup was created before editing, the spreadsheet was changed, and the result was confirmed by target readback. In that task, Sheets `modified_time` updated later than the data readback; the cause was not established, so the timestamp alone was not used to judge write success.

Structural results from the isolated scenarios are primarily API and metadata evidence. Visual interaction, cross-session behavior, permission enforcement, real interruptions or concurrent edits, and full restoration remain unverified. These results do not establish complete acceptance of the Skill or support across all environments.

### Environment and local installation

- An AI environment that can read the complete package and relevant chapters.
- Tools supporting the required native Google Sheets reads, writes and readback, with the necessary document permissions.
- Corresponding cell or structure metadata for formula, validation, protection, merge and Row Group verification; visible-result evidence when layout or interaction matters.

Plain-text access supports understanding and planning. It does not establish that edits or structural verification have been completed. No account subscription tier or universally available connector is assumed. Check the current schema, permissions, scope and evidence for each operation.

Reading GitHub does not establish Google Sheets write capability. Local installation depends on the AI tool. Keep SKILL.md, references, templates, LICENSE, LICENSES and COMMERCIAL.md together so navigation and licensing information remain available. Local historical backups in old directories are excluded from installation and public packages.

<a id="chapters"></a>

## Chapters and source principles

### Operating chapters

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

Read chapters as needed. Chapters 08 and 11 remain supporting references; their location does not make them independent authorization or evidence of historical test success. The operational chapters and templates are written in Traditional Chinese; this English introduction does not make the whole package bilingual.

### Relationship to the source method

This skill preserves qualified rule identifiers, applicability, exceptions, capability limits and stop/recovery boundaries. Private identifiers and unnecessary cases are removed, and private cross-manual dependencies are replaced with task inputs and approved specifications. Examples may be removed entirely or in part while necessary mechanics remain in the rules.

No private manuals, central ledger or separate collaboration-method installation are required. Each workbook's owner defines its business fields, status values and canonical sources.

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
