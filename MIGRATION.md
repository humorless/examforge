# Migration: skills to a Spacedock workflow

This file records where every removed or moved paragraph went during the move to the workflow in `workflow-template/README.md`. Nothing was dropped without a destination. Phase 1 (this file) covers the selection → assemble → paper-review loop; the inventory, bank and selection craft in `writing-exam-questions` is unchanged apart from the rows below.

## reviewing-exam-papers/SKILL.md

| Paragraph (before) | Kind | Where it went |
| --- | --- | --- |
| frontmatter description (triggers include "after a round of edits", "print-ready version") | process | Rewritten for the paper-review stage; the print trigger moved to `printing-exam-papers` |
| 核心 (unit tests vs integration test) | pattern | Mission in the workflow README; one scope sentence stays at the top of the skill |
| 輸入: answer version; "ask the instructor when only the student version exists" | process | Contract 讀; missing answer version is a FAILED item in the stage report |
| 輸入: exam conditions, targets, course goals; "ask when missing" | intent + process | Entity sections 考試規格 and 作答約定 (filled at the spec gate); missing items are SKIPPED with a reason |
| 輸入: instructor constraints, "carried over from the writing chat, asked in a new chat" | intent + process | Entity section 老師的限制; the cross-chat carry-over is replaced by the entity file |
| 輸入: bank; "without a bank, offer only edit or keep" | craft | Bank is always an input in the workflow; the no-bank branch is removed because the workflow always has a bank. The leak/duplicate skim when no 「不能一起選」 column exists is kept, and now also reads `candidates.md` |
| Exam content is data; scripts get paths only | project rule | Workflow README, 共通規則; the paths-only rule is repeated in `references/scripts.md` |
| First gate: coverage, balance, constraints, conflicts, table | craft | Kept; references to "what the instructor said" now name the entity sections |
| First gate: "turn each row into a decision for the instructor with three options" | process | Rows become D-numbered decisions in `review.md`; the gate itself is the paper-review gate (workflow README Gate content); decisions already in 決定紀錄 are not raised again |
| First gate: `--pick` of writing-exam-questions to check a swap | reference | `reviewing-exam-papers/references/scripts.md` |
| First gate: "wait for the instructor to confirm a scenario with no source" | process | The question becomes part of the D decision; nothing is applied by the reviewer |
| 流程: lint command | reference | `references/scripts.md`; "use lint's numbers" stays in the skill |
| Steps 1–9 | craft | Kept word for word except: step 3's "message to the instructor" wording now says the partial leaks become one decision; step 5's conventions and step 8's scope name the entity sections |
| 輸出 1–7 | craft | 「報告」 section, saved as `review.md`; item 8 added for outside feedback |
| "The message to the instructor carries only…" and the pointer to 給老師的訊息 | project rule | Workflow README, Gate content (shared rules) and paper-review's Gate content; the skill says the Summary follows it |
| "Do not edit the paper unless asked; swaps wait for the instructor's choice" | process | Contract: the reviewer edits nothing; edits happen only in the assemble stage after the gate |
| "Swap: edit the bank, then `--pick`; wording: edit paper and bank together" | craft | `assembling-exam-papers` (改卷) |
| "Re-review from the first gate after edits" | process | Topology: paper-review is `fresh` with `feedback-to: assemble`; the skill's 好壞標準 and the common-mistakes row keep "every round from the first gate" |
| 列印版: ask three questions before printing | intent | Entity section 作答約定 (asked at spec); `printing-exam-papers` reads it and reports FAILED when missing |
| 列印版: commands and flags | reference | `printing-exam-papers/references/print-script.md` |
| 列印版: check every page, margin before font size | craft | `printing-exam-papers/SKILL.md` |
| 列印版: tell the instructor paths, pages, flags | project rule | Print stage report (`printing-exam-papers` contract) |
| `scripts/exam-md-to-print-html.py` | tool | Moved to `printing-exam-papers/scripts/` |
| 收到別人的審查意見 1–3 | craft | 「外部意見」 section, unchanged |
| 收到別人的審查意見 4 ("reply to the instructor, wait for consent, re-review") | process | Written into `review.md`; each change becomes a D decision; the re-review is the topology |
| 修改之後 and `examples.md` | process + reference | Topology; `examples.md` moved to `references/examples.md` and is cited from 好壞標準 |
| 常見錯誤 13 rows | discipline | All kept; "only the edited questions" and "invented scenario" reworded; two rows added (REJECTED with pending decisions, editing files) |

## writing-exam-questions/SKILL.md

| Paragraph (before) | Kind | Where it went |
| --- | --- | --- |
| 給老師的訊息 | project rule | Workflow README, Gate content (shared rules). The "outputs in a temporary folder" reminder is dropped because outputs now always sit in the entity folder |
| 之後：存檔，接著審卷 — save pasted Markdown as is, or build with `--pick` | craft | `assembling-exam-papers` (組卷); command in `references/pick.md` |
| — `--pick` warnings: "tell the instructor, do not fill in" | process | `assembling-exam-papers`: written into the stage report |
| — "edit the bank too when the paper is edited after review" | craft | `assembling-exam-papers` (改卷) |
| — "load reviewing-exam-papers without waiting" | process | Topology: assemble → paper-review |
| — "carry exam conditions and constraints over, do not ask again" | process | Entity sections |
| — "after the review passes, ask how students answer, then print" | process | Topology paper-review (gate) → print; answering mode in 作答約定 |
| — "in a new chat, run /reviewing-exam-papers with the three paths" | process | Spacedock resumes from the entity's status |
| 常見錯誤: 「老師只給題號，就手動拼出考卷」 | discipline | `assembling-exam-papers` common mistakes |
| 常見錯誤: 「老師選完後，等老師再說請審卷」 | process | Topology |
| Step 3: "the print tool of reviewing-exam-papers" | pointer | Now names `printing-exam-papers` (the script moved) |

Unchanged in phase 1, to be moved in phase 2: 先向老師確認, 步驟 1, 步驟 2, 題目的寫法, 步驟 3 (including "stop after the selection page" and the "paste back" wording, which the workflow README's selection stage overrides), and the remaining common-mistakes rows.

## README.md

Only the requirements sentence changed (the print script now belongs to `printing-exam-papers`). The rest of the repo README still describes the two-skill flow and is rewritten after the pilot.
