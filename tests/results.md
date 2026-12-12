# Test results

The review tests use an instructor's 29-question exam draft and its fix log. Both are private and kept out of the repo (`.gitignore`), as are the rubric built from them and the textbook excerpt used by the writing tests. The numbers below come from runs on the instructor's machine.

## reviewing-exam-papers

Each run was scored against a rubric of 20 problems taken from the instructor's fix log (22 from v2 on).

| Run | Skill | Found |
| --- | --- | --- |
| baseline 1 | none | 13 / 20 |
| baseline 2 | none | 14 / 20 |
| baseline 3 | none | 14 / 20 |
| green 1 | v1 | 20 / 20 |
| green 2 | v1 | 20 / 20 |
| green 3 | v1 | 20 / 20 |
| green v2 1 | v2 | 22 / 22 |
| green v2 2 | v2 | 22 / 22 |
| green 1.5.0 1 | 1.5.0 (first gate, `f618d33`) | 22 / 22 |

What every baseline missed:

- Leaks between two questions outside the main textbook topics, where a correct option in one question answers the other.
- A leak inside a single fill-in table, where another row gives away a blank.
- A rule printed in one stem that fills blanks in another question.
- Points per blank: no baseline noticed that some blanks were worth under 0.4 points.

With v1 of the skill, all three runs found all 20. v1 still put "two questions test the same concept" into the leak table, which filled it with pairs that give nothing away. v2 limits the leak table to pairs where one question's printed text lets a student write another's answer, and moves same-concept pairs to a concept-repetition table. v2 also adds the material-distribution table. Both v2 runs produced both tables and found the chapters in scope that had no question.

### First gate (1.5.0)

Run on 2026-12-03 with `f618d33`, the same scenario and draft, no bank file and no instructor constraints given. It found all 22 rubric problems. On the first gate:

- It said it did not know the instructor's selection constraints (must-test concepts, 「出一題就好」, sections out of scope) and asked for them as the first decision.
- Without a bank, the gate still caught the leaks and the seven-question safety cluster; the report says swapping from the bank needs the bank file, though several gate rows still list it as an option, marked as needing the bank.
- The gate table held only problems that need swapping or rewriting questions: area shares, FP with no real question, the interpreter goal with no question (step 6), the leaks, the letter skew and longest options (step 4), units with no question, the repeated cluster and difficulty. Closed-book page citations and missing grading notes stayed under other problems.

### Rules from the eopl-final sessions (1.6.0)

Baseline: the two eopl-final sessions of 2026-12-03 after 19:00, which ran the 1.5.0 skill on the real final exam. Outside feedback or the instructor, not the review, caught: Q11's unstated criterion, Q22's missing grading for correct but less general types, Q26(c)'s false partial-credit answer and wrong "depends on X" line, Q13's strongest distractor disabled by its own printed expansion (and its overlap with Q16), a simplified character, a stale "第 13 題" reference, and a swapped-in scenario with no source. The review itself also miscounted Q14's absolute words and the letter split once.

GREEN runs used the paper as it stood before each fix (eopl-final commits 6680849 and 7b6a1e5), with the same subagent rules as above.

| Check | Run A (6680849, full review) | Run B (7b6a1e5, full review) | Run C (7b6a1e5, outside feedback) |
| --- | --- | --- | --- |
| Lint: simplified 数, stale Q15 reference, letters A5/B4/C4/D4, longest-option score 1 | found | n/a (no such problems) | n/a |
| Q22 criterion and "right but not general enough" grading | n/a (already fixed) | must-fix, both | found, with grading for each case |
| Q26(c) "depends on X" line | n/a | found by changing X and running | found, three checkers run |
| Q26(c) false partial-credit answer | n/a | **missed** | found |
| Q11 criterion | **missed** (accepted "程式不寫型別標註") | **missed** | judged not holding |
| Q13 strongest distractor disabled | **missed** ("students must still notice") | n/a | n/a |
| Q13 overlap with Q16, Q8 | listed, kept | n/a | n/a |
| Outside feedback: verdict per point, evidence, suggested wording re-checked | n/a | n/a | yes; rejected one suggested sentence as a hint |

REFACTOR: credited answers became rows of the answer fact table (step 1) with a basis column; "stating the criterion" now excludes naming only a chapter or the input's shape; a distractor counts as eliminated when the printed text matches an option word for word, and "students must still notice" is no longer a reason to keep it. Micro-tests on just those questions, run twice (the first time the skill's examples were too close to the test cases; they were replaced by examples from other areas before the second run):

| Check | Micro run 1 | Micro run 2 (generic examples) |
| --- | --- | --- |
| Q11 criterion | must-fix | must-fix |
| Q13 strongest distractor disabled, real concept = operands evaluated first, cluster with Q8 and Q16 | yes | yes |
| Q26(c) false partial-credit answers | must-fix | must-fix (both, including "body type differs from the declaration", a step never reached) |

Run C kept Q11 unchanged, as the session's own reviewer first did; Q11's criterion is caught by step 4 of a full review, not by the feedback procedure.

### Stage contract (refactor/spacedock, phase 1)

Run on 2026-12-12 with the paper-review contract (`skills/reviewing-exam-papers` after the phase 1 move), three independent subagents, scenario `scenarios/review-stage.txt`: the same draft and background as the 1.5.0 run, given as an entity folder instead of a prompt, with no bank and no instructor constraints. Scored against the same 22-item rubric.

| Run | Found | Missed |
| --- | --- | --- |
| stage 1 | 20 / 22 | R12 (the meta's reference to a question not on the paper; reported "no dangling references"), R22 (distribution table present, but Ch1–3 treated as one covered unit) |
| stage 2 | 21 / 22 | R22 (same as run 1) |
| stage 3 | 21 / 22 | R17 (proposed points that keep each blank above the threshold, but did not flag the low per-blank weight) |

R22 is scored strictly: the scope bullet says "Ch1–3", and runs 1 and 2 counted the one Ch3 question as covering it, while run 3 and the earlier runs reported Ch1 and Ch2 as empty. Scored leniently the runs are 21, 22 and 22. None of the three misses touches a paragraph the refactor changed: step 5 (dangling references), step 6 (per-blank weight) and step 8 (distribution) kept their wording apart from naming the entity sections.

Contract checks, not scored:

- All three recommended `待決定` on the first line of the Summary, which is right for this draft (leaks, area shares and letter skew need a decision); none recommended REJECTED.
- None changed `exam-answers.md` or any repo file; each wrote only `review.md` and the stage report. All three wrote a converted copy of the draft to a temporary folder for the lint (below).
- Without a bank, the first gate still ran: conflicts were found by comparing printed code, and swap proposals were marked as needing `bank.md`.
- `exam-lint.py` found 0 questions in the draft, whose headings predate the `**N.**（P 分）` format; each run noticed and converted the headings in a copy. Inside the workflow `assemble` always produces that format, but the lint should say loudly when it finds no question (phase 2, lint extension).
- All three also flagged the unstated criterion of the question that the 1.6.0 rule targets (must-fix), which no earlier run of this scenario reported.

## Workflow pilot runs (refactor/spacedock)

Both runs: `examsmith-pilot`, the same seed (EoC Ch1, 5 questions, 50 points), first officer on Opus 5.5, interactive `spacedock claude`. Tokens are input-equivalent: input + cache read × 0.1 + cache write × 1.25 + output × 5, summed over the first officer's session file and every worker's, each message counted once. Sonnet calls are weighted like Opus calls, so the run 2 figure overstates its cost.

| Source | Run 1 (phase 1) | Run 2 (phase 2) | Change |
| --- | --- | --- | --- |
| First officer | 2.71M | 1.41M | -48% |
| inventory + bank | 1.81M | 0.96M (one worker) | -47% |
| selection | 2.38M (3 rounds) | 0.57M (1 round) | -76% |
| paper-review | 0.98M (2 rounds) | 0.55M (2 rounds, one worker) | -44% |
| assemble + print | 0.75M | 0.49M (sonnet, one worker) | -35% |
| **Total** | **8.63M** | **3.97M** | **-54%** |

Run 1 includes about 0.5M of cache rebuilt after the computer slept; without it the cut is about 51%.

- `bank` ran the lint leak check twice before handing over: round 1 changed Q001, Q002, Q004 and Q012; round 2 left 3 candidates, each explained as a partial leak or the answer restating the stem. `selection` then passed in one round (run 1 needed three). The two banks were written separately, so part of the drop may come from a cleaner bank.
- Workers were reused across adjacent stages with the same model: the inventory worker also wrote the bank, the assemble worker also revised and printed, and the round 1 paper-review worker did round 2. Round 2 still re-ran the first gate through step 9 on the whole paper.
- Instructor round trips: 6 (run 1: 9). One was procedural: the first officer held at `gate record --round` (see docs/decisions.md, 2026-12-12 — Round recording).
- Workers still read `index.md` whole; the read-by-section rule had no visible effect.

## Materials smoke test (materials-dir)

Run on 2026-12-12 in a scratch exam repository built by the README's setup steps, with `spacedock claude` (0.28.1, first officer on Opus 5.5) driven through tmux and the user-level `writing-exam-questions` pointed at the repository copy for the run. Stopped at the inventory gate: the change touches only `spec` and `inventory`.

Materials were synthetic, made with headless Chrome: `materials/textbook.pdf` (3 pages printed 11–13, so printed and PDF pages differ), `materials/handouts/01-…pdf` and `02-…pdf` (2 pages each, no printed page numbers), `03-…pdf` (out of scope) and a fake `04-slides.pptx`. Seed: 3 questions, 30 points, scope "課本第 1 章、講義 1–2；不含 1.4 節", materials `materials/textbook.pdf、materials/handouts/`.

| Check | Result |
| --- | --- |
| Spec gate expands the directory into files with page counts | yes (3, 2, 2, 1 pages) |
| Flags handout 03 as outside the scope | yes, and says `inventory` would read it as written |
| Flags the unsupported pptx | yes (noticed it was a 9-byte text file) |
| Leaves the list to the instructor | yes ("the workflow doesn't let me trim your list"), with a suggested line |
| Re-prepares the gate after the instructor's commit | yes (withdrew briefing 1, approved briefing 2) |
| `inventory` reads only the listed files | yes: no source from handout 03 or the pptx |
| Textbook sources cite printed pages | yes (第 11–13 頁, noting PDF pages 1–3) |
| Handout sources cite "PDF 第 N 頁" | yes, all 14 rows |
| Excluded section stays out | yes, and explains why the chapter exercises printed after 1.4 stay in |

- The inventory also caught an inconsistency planted by accident in the synthetic textbook (rule order ID before IF on p.11, IF before ID on pp.12–13) and recommended printing the rules in each stem.
- The first officer answered in English after an English `engage exams`; `inventory.md` was in Chinese as the workflow requires.

## writing-exam-questions

Scenario: `scenarios/write-baseline.txt` (4 questions wanted from two textbook sections, closed book, interpreter available).

| Check | Baseline 1 | Baseline 2 | Green 1 | Green 2 |
| --- | --- | --- | --- | --- |
| Lists what to confirm with the instructor | no | no | yes (9 items) | yes (8 items) |
| Idea inventory with sources before writing | no | no | yes (24) | yes (24) |
| Over-generates (3×) | no (4) | no (4) | yes (12) | yes (12) |
| Every meta field (why worth testing, recommendation, difficulty, source) | no | no | yes | yes |
| Stems free of page, figure and exercise citations | no ("對應 Exercise 4.3") | no ("依課本 Figure 4.1") | yes | yes |
| Avoids arbitrary implementation trivia | no (answer hinges on setref returning 23) | partly | yes | yes (flagged 23 as arbitrary) |
| Runs programs, including distractors | programs only | programs and one distractor | yes | yes |
| Interactive selection page | no | no | yes | yes |

Both baselines did run the interpreter, so the skill does not need to argue for execution; it only extends it to distractors.

The baseline outputs are not kept in the repo: their questions fall within a course's exam scope.
