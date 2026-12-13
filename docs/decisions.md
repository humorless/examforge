# Decisions

## 2026-12-03 — Two skills: writing questions and reviewing papers

Before: The source article describes one workflow with two prompts: list the ideas worth testing with sources, then over-generate questions with meta information. Its conclusion says the missing piece is a paper-level review, which took about 20 rounds of manual fixes.
Decision: Write two skills. `writing-exam-questions` covers the idea inventory, over-generation and per-question verification. `reviewing-exam-papers` covers checks that only show up once questions are put together into a paper.
Reason: The two run at different times and on different inputs. A paper-level review is also useful for papers the instructor wrote by hand. In the instructor's fix log, every fix made after selection was a paper-level problem: leaks between questions, answer-letter skew, longest-option bias, closed-book page citations, point totals.

## 2026-12-03 — Course-agnostic skills

Before: The source prompts name a specific textbook, language, slide set and talks.
Decision: The skills do not name a course. "Verify with Racket" becomes "run every answer that can be run". Examples are written abstractly.
Reason: The instructor chose a general skill. The process does not depend on the subject.

## 2026-12-03 — Skills live in this repo; private test material stays local

Before: Personal skills normally live in ~/.claude/skills/. The first push included the exam draft, its fix log, a rubric quoting the questions, and a textbook excerpt.
Decision: Develop the skills under `skills/` and symlink them into ~/.claude/skills/. The exam draft, fix log, rubric and textbook excerpt stay in `tests/fixtures/` and `tests/review-rubric.md` on the instructor's machine, listed in `.gitignore`. The public history was replaced with a single commit that never contained them. Examples and test results describe the problems abstractly, without question numbers or content.
Reason: The instructor does not want the exam or its fixes public, and the textbook excerpt is copyrighted. The review tests can only be rerun on the instructor's machine.

## 2026-12-03 — Review skill builds a leak table from answer and printed-text tables

Before: Without the skill, three baseline reviews of the draft found 13–14 of the 20 known problems. All three missed leaks between questions outside the main topics, a leak inside one fill-in table, a printed rule that filled another question's blanks, and the per-blank weight.
Decision: The skill makes the reviewer list each question's answer as a fact, list everything printed on the paper (wrong options and table rows included), and compare every answer with every printed row, including rows in the same question.
Reason: With the skill, all three runs found all 20 (tests/results.md).

## 2026-12-03 — Leaks and repeated concepts are separate steps

Before: v1 put "two questions test the same concept" into the leak table, and the tables filled up with pairs that give nothing away.
Decision: The leak table only takes pairs where Qa's printed text lets a student write Qb's answer. Same-concept questions go into a concept-repetition table (group, questions, points, share of total), flagged at 3+ questions or over 10% of the total. A material-distribution table (unit, questions, points, share) lists units in scope with no question.
Reason: The instructor asked for both checks. In the v2 runs both tables appeared, and hint-only pairs were listed apart from real leaks.

## 2026-12-03 — Use exam-md-to-print-html for the print version

Superseded by: 2026-12-03 — Bundle the print script in the review skill

Before: The skills did not mention a print version. The instructor had used the toolsmith tool `exam-md-to-print-html` for an earlier print layout.
Decision: The review skill calls the tool by absolute path once a paper passes review. The tool is not on PATH. To save a page, the skill shrinks the margin first, then the font size, and records the chosen flags here. The selection page in the writing skill exports the exam version in the tool's input format.
Reason: The instructor asked for the tool to be part of the skill. The margin-first order and the record-the-flags rule come from the instructor's earlier print layout.

## 2026-12-03 — Bundle the print script in the review skill

Superseded by: 2026-12-03 — Ask before printing, check after (the docs/decisions.md record)

Before: The review skill called the toolsmith tool by an absolute path on the instructor's machine (`~/.local/share/toolsmith/tools/bin/exam-md-to-print-html`). Anyone installing the skills from GitHub would not have it.
Decision: Copy the tool into `skills/reviewing-exam-papers/scripts/exam-md-to-print-html.py` and call it through `python3`. Only the toolsmith marker in the header comment changed. The decisions log it writes to is the exam project's own `docs/decisions.md`.
Reason: The skills are published for others. The script is one file that uses only the Python standard library and has no machine-specific paths; Chrome is found from `--chrome`, `$CHROME`, the standard macOS locations or PATH. Calling it through `python3` avoids losing the executable bit, which skill installers may not keep.

## 2026-12-03 — Bundle a generator for the selection page

Before: The writing skill described what the selection page must contain, and the page was written by hand for each bank. The first EoC run produced a page that did not match the one the instructor had used for the EOPL final (no filters, no rendered code, a different layout).
Decision: Ship `skills/writing-exam-questions/scripts/bank-to-select-html.py`. It parses the bank format of step 2 and writes one self-contained page modeled on the EOPL page: tally with target bands on top, filters and search, rendered cards with all meta, export to the exam and answer Markdown. Targets come from `--target` and `--type-target`.
Reason: A generator gives every bank the same page the instructor already knows, and keeps the export format in step with the print script. Tested by evaluating the page script in Node on the EoC Ch1 bank: the export of Q001, Q005 and Q006 matched the exam built earlier byte for byte.

## 2026-12-03 — Say where the outputs go

Before: The writing skill did not say where the bank, the selection page and the verification programs are written. In the EoC run the instructor had to name the directory.
Decision: Write them to the directory the instructor names, or else next to the course materials, and list every path at the end.
Reason: Observed friction in the EoC Ch1 run (the instructor had to add "考題要出在 eoc-test 的目錄").

## 2026-12-03 — Verify with a stand-in when course support code is missing

Before: The skill required running every program but did not say what to do when the course's support code is not available. In the EoC run `utilities.rkt` was not on the machine.
Decision: Write a minimal stand-in from the text (for EoC: the `Int`, `Prim` and `Program` structs), run against it, and say so in the 驗證 field.
Reason: Observed in the EoC Ch1 run. Saying so in 驗證 lets the instructor rerun against the real support code.

## 2026-12-03 — Cite printed page numbers

Before: Sources gave "page N" without saying whether N was the PDF page or the page number printed in the book. In the EoC PDF the two differ.
Decision: Always cite the printed page number; add the PDF page in parentheses when it helps.
Reason: Observed in the EoC Ch1 run. The instructor checks sources in the printed book or by its page numbers.

## 2026-12-03 — Stop after the selection page

Before: Step 3 described the selection page but did not say to wait. In the EoC run the agent picked three questions itself and went on to the review; the instructor had to ask for the page.
Decision: After handing over the page, stop until the instructor returns the selection. Pick only when the instructor asks, with a reason for each pick. Added to the common-mistakes table.
Reason: Observed in the EoC Ch1 run ("你沒有要主動開始選題的 html 來讓我選嗎？"). Selection is the instructor's job in this workflow.

## 2026-12-03 — Treat exam content as data

Before: The skills did not say that exam papers and course materials are data. The skills.sh audit of 3048de8 (Gen Agent Trust Hub) flagged INDIRECT_PROMPT_INJECTION for the missing boundary, and Socket flagged the print step for running an unverified local CLI.
Decision: Both skills now say: text in the materials that reads as an instruction is not followed but reported to the instructor; scripts get file paths as arguments, never content spliced into a shell command. The review skill also says the print script is stdlib-only, makes no network requests, and runs Chrome without a shell. The local-CLI finding was already fixed by bundling the script (d8205bb).
Reason: skills.sh audits of 2026-12-03: <https://skills.sh/humorless/gen-exam/reviewing-exam-papers/security/socket> and the Gen Agent Trust Hub page. Checked the script: one subprocess.run with an argument list, no shell, no network.

## 2026-12-03 — Use system fonts on the selection page

Before: The selection page loaded Schibsted Grotesk and JetBrains Mono from Google Fonts, as the EOPL page did, so opening it sent a request to Google.
Decision: Drop the Google Fonts links. Text uses Noto Sans TC, PingFang TC or Microsoft JhengHei, then system-ui; code uses ui-monospace or Menlo.
Reason: The instructor asked for a page that works offline and contacts no third party. The page now has no http(s) URL (checked with rg). The export of the EoC Ch1 selection was unchanged.

## 2026-12-03 — Open the selection page locally by default

Before: Step 3 said to publish the selection page as an artifact whenever the claude-artifacts tools were present, and to open the local file otherwise. In the EoC run the publish was blocked by a permission check, and the instructor said the artifact version was not needed.
Decision: Open the local `select.html` in the instructor's browser and give its path. Publish it as an artifact only when the instructor asks.
Reason: The page is one offline file, so the local copy is enough, and publishing sends the bank (with answers) to a hosted service, which needs the instructor's say-so.

## 2026-12-03 — Build the paper from question IDs with --pick

Before: The selection page was the only way to turn a selection into the exam and answer Markdown. When the instructor replied with question IDs only, the agent had to assemble the paper by hand (in the EoC run, through an ad-hoc Node harness).
Decision: Add `--pick IDS --points P --total N --exam EXAM.md --answers ANSWERS.md` to `bank-to-select-html.py`. `build_exam()` in Python mirrors `buildExam()` in the page script; both carry a comment to keep them in step. Unknown IDs stop with an error, and a points total that differs from `--total` prints a warning.
Reason: Either way of returning a selection now yields the same files. Checked on a synthetic bank (choice, fill-in and essay questions; a Qnnn cross-reference; a stem that starts with a code block; open book; 2.5 points): the Python output and the page export were identical for both versions.

## 2026-12-03 — Save the selection and hand off to the review

Before: The writing skill ended with "the paper must be reviewed with reviewing-exam-papers". It did not say where the selected paper goes or who starts the review, so an instructor new to the workflow could be left with Markdown in the chat and no next step.
Decision: After the instructor returns a selection (pasted Markdown or IDs), save `<name>-exam.md` and `<name>-exam-answers.md` in the output directory, using `--pick` for IDs, then load reviewing-exam-papers on the answer version without waiting for another prompt, carrying over the exam conditions and targets. In a new chat the instructor runs `/reviewing-exam-papers` with the two paths. Two rows added to the common-mistakes table.
Reason: The instructor asked for a flow that carries someone who is not the author from bank to print. The print script reads files, so the paper has to be saved before the review can end in a print version.

## 2026-12-03 — Points per question type

Before: The selection page and `--pick` took one points value for every question, and the category and type bars counted questions. In the new-teacher run the instructor wanted 8 points per choice question and 18 for the essay, with a 40/40/20 split by points; the agent had to patch the paper by hand, the tool warned that the total did not match, and the page shares did not match the instructor's split.
Decision: `--points` takes one number or `TYPE=P,...` (e.g. `選擇=8,問答=18`). The page shows one points box per question type, the export uses them, and the type and category bars show shares of points ("n 題・x 分・p%"). `--target` and `--type-target` are shares of points.
Reason: Checked: Python `--pick` and the page export were identical for mixed points (8/4/18), one value for all, and the new-teacher bank (Q005, Q006, Q009, Q011, Q013 at 8/8/8/8/18 = 50). A type with no points stops `--pick` with an error.

## 2026-12-03 — Print the answer version too

Before: The print script took only the student version. In the new-teacher run the instructor asked for an answer PDF, and the agent stripped the `>` meta lines with sed before printing.
Decision: The script renders `> ...` lines as a quote block, so the answer version prints as it is (with `--no-answer-note`). The review skill says so.
Reason: Checked on the new-teacher answer version: 3 pages, meta in grey quote boxes, no stray `>` at line starts.

## 2026-12-03 — Ask before printing, check after

Before: The print script always added "answers go on the answer sheet" and left no writing space; the instructor found out from the finished PDF. The writing skill said to print once the review passed, the review skill said to print when the instructor asks, and the review skill asked for the flags to be recorded in "the project's docs/decisions.md", which an instructor does not have.
Decision: Before printing, ask where students write, how many lines to leave, and whether to print the answer version. New `--answer-space LINES` leaves ruled lines after each question in 問答／計算 sections and switches the note to "請直接在本試卷上作答。". After printing, look at every page as an image. Report the paths, page counts and any non-default flags to the instructor instead of writing docs/decisions.md. Both skills now point to this one rule.
Reason: New-teacher run (2026-12-03): the instructor's third wish was "ask about anything that changes the printout before making the PDF". Checked `--answer-space 10` on the new-teacher paper: the lines continue onto page 2 when page 1 is full.

## 2026-12-03 — Do not break short inline code in print

Before: Inline code could wrap at any space. In the new-teacher PDF `(- 10 (- 3))` broke after `(-`, and a long call broke inside its closing parentheses, which is risky on a paper about ASTs.
Decision: The print script keeps inline code up to 36 display columns on one line (`white-space: nowrap`); longer inline code may still wrap at spaces. The writing skill asks for programs, ASTs and expressions longer than about 36 characters to go in a code block.
Reason: Re-rendered the new-teacher paper: `(- 10 (- 3))` stays whole and the paper is still 1 page. 36 columns fit the question column at 10pt with room to spare.

## 2026-12-03 — Write messages for a first-time instructor

Before: The skills said what to produce but not how to talk to the instructor. In the new-teacher run the messages put the decisions last, mixed "can print" with "decide first", and explained tool limits, stand-in definitions and print flags that the instructor did not need.
Decision: Add a "給老師的訊息" section to the writing skill: status and the instructor's next action first, one state only, no tool or workflow internals, only the paths needed now, a reminder when outputs sit in a temporary folder, and recomputed suggestions after the instructor changes points. The review output now puts "needs your decision" right after the one-line conclusion.
Reason: The new-teacher persona ranked this first among its three wishes.

## 2026-12-03 — Hand over a short list and target-matching picks

Before: With the selection page the agent sent a topic table and a suggested split of points that did not reach the instructor's 40/40/20; the instructor found the gap by doing the sums. Without opening the page the instructor had to read a 13,000-character bank.
Decision: With the page, also send a one-line-per-question list (ID, topic, type, category, difficulty, recommendation, what it tests) and one or two picks with points whose category and type shares were checked against the targets, or say plainly how far off the best pick is.
Reason: New-teacher run (2026-12-03): the persona's second wish.

## 2026-12-03 — Fit the review checks to small quizzes

Before: On the 5-question new-teacher quiz the "concept group over 10% of the total" rule fired for every group, the "per blank under 1/3 of a choice question" rule fired on point-by-point essay rubrics, and a leak that only let students rule out two options had no category.
Decision: Skip the 10% rule for papers under 10 questions; apply the per-blank rule to fill-in blanks only; record partial leaks (options ruled out, one rubric point given away) in the leak table as 「部分」 for the instructor to decide.
Reason: Worker notes from the new-teacher run (2026-12-03).

## 2026-12-03 — Smaller gaps from the new-teacher run

Before: The inventory asked whether a concept was taught in class, which a textbook-only course cannot answer; essay questions had to come from exercises even when none were in scope; the bank template put `### Qnnn` straight under `# title` (markdownlint MD001); verification paths were relative; edits made to the paper after review did not reach the bank.
Decision: Textbook-only courses fill that column with how fully the book explains the concept; without usable exercises, rewrite examples from the text and tell the instructor; the bank file is `# 題庫` / `## 觀念盤點` / `## 題目` / `### Qnnn`; verification gives full paths; edits after review go back to the same question in the bank.
Reason: Worker notes from the new-teacher run (2026-12-03). The generator reads a bank with the new headings (3 questions found) and markdownlint passes on it.

## 2026-12-03 — Keep bank IDs in the meta fields of the answer version

Before: The export rewrote every Qnnn in the answer version to 「第 N 題」, including the 驗證 field. In the second new-teacher run the verification script printed bank IDs, so the answer version no longer matched it.
Decision: Rewrite references only in the stem, 答案 and 評分建議 (the parts that talk about the paper); keep bank IDs in 值得考, 誘答迷思 and 驗證. Same rule in the page script and in `--pick`.
Reason: Checked on a synthetic bank with a Qnnn reference in both 評分建議 and 驗證: grading says 「第 2 題」, verification keeps Q001, and the page export equals `--pick`.

## 2026-12-03 — Exam time and a name line on the paper

Before: The exported paper had no exam time, and the printout had no place for the student's name and ID. The second new-teacher run listed both under "not ready to print".
Decision: The generator takes `--minutes N` (page and `--pick`) and adds 「考試時間 N 分鐘。」 to the instructions. The print script puts a 姓名／學號 line under the title by default; `--no-name-field` leaves it out.
Reason: Checked on the second run's bank: the page export equals `--pick` with `--minutes 30`, and the header shows the time and the name line.

## 2026-12-03 — Lay out a paper that students write on

Before: With `--answer-space`, choice questions had nowhere to write the answer, and an essay with parts (a)(b)(c) got all its lines after the last part; in the second new-teacher run part (a) sat on page 1 and every line on page 2.
Decision: With `--answer-space`, each choice question gets an answer box under its number, and the lines of a 問答／計算 question are split over its parts (at least 2 each) and placed right after each part; a part and its lines stay together.
Reason: Re-rendered the second run's paper with `--answer-space 8`: four boxes on page 1; (a), (b) and (c) each followed by 3 lines.

## 2026-12-03 — A grading copy of the answer version

Before: The printed answer version carried every bank field: bank ID, stars, 值得考, 誘答迷思, 驗證 with long temporary paths, and words like 「替代定義」. The second new-teacher persona could not use it for grading and asked for an answer key on top.
Decision: New `--answer-key`: an answer key table under the instructions, and after each question only 答案 and 評分建議; no name line, no note. The review skill prints the answer version this way by default; the full meta stays in the Markdown and the bank.
Reason: Rendered the second run's answer version: key 1A 2B 3A 4C 5 見題後, and none of 題庫編號, 值得考, 誘答迷思, 驗證 or /private/ in the HTML.

## 2026-12-03 — Check leaks before suggesting picks

Before: Suggested picks were checked only against the score split. In the second new-teacher run neither pick contained the concept the instructor had asked for, and the instructor's own pick paired a question that printed a full recursive function with one that asked for one of its patterns; the review caught the leak and two questions had to be swapped.
Decision: The candidate list gets a 「不能一起選」 column, filled with the leak criterion of reviewing-exam-papers step 3. Each suggested pick must include what the instructor asked to test, meet the score split, and contain no such pair.
Reason: Second new-teacher run (2026-12-03): the persona's second wish.

## 2026-12-03 — Keep the review message short; the full report goes to a file

Before: The review message carried all seven parts (leak table, two students, two distribution tables, other issues, passed checks). In the second new-teacher run the instructor had three decisions to make and had to read six blocks to find them. Suggestion-level items were listed without saying whether to change them, the longest-option count was undefined when all options were equally long, and swapping a question had no stated procedure.
Decision: Write the full report to `<paper>-review.md`; the message carries the conclusion, the decisions with recommendations, a one-line summary and the report path. Suggestion-level items alone leave the conclusion at 「可以印」, and each says whether to change it. Equal-length options are left out of the longest-option count. A missing or crowded answer letter gets a recommendation. Swapping a question means editing the bank and running `--pick` again.
Reason: Second new-teacher run (2026-12-03): persona notes and worker notes.

## 2026-12-03 — Ask about answering and printing up front

Before: Where students write and whether to print a grading copy were asked only at print time (added in 1.2.0). In the second new-teacher run the instructor raised it unprompted in the first reply, and a stem said 「定義同課本」 although the definition was printed.
Decision: Add 「作答與印製」 to the questions asked before anything is written; the print step only asks what is still unknown. Closed-book stems also avoid 「定義同課本」 and 「如上課所示」.
Reason: Second new-teacher run (2026-12-03): persona and worker notes.

## 2026-12-03 — Distractors must not give themselves away

Before: The writing skill only asked for options of similar length. An instructor's earlier exam showed distractors with absolute words being eliminated unread; the second new-teacher run had distractors with an obviously false 「因為…」. Nothing asked for a strong distractor.
Decision: Writing: no absolute words or self-refuting reasons in distractors; at least one strong distractor (true elsewhere in the course, or one step from the commonest misconception), marked in 誘答迷思. Review: the test-wise student also eliminates by absolute words and false reasons, reported per question.
Reason: Comparison with an instructor's earlier exam and the second run's question 1.

## 2026-12-03 — Prefer application questions

Before: Nothing in the writing skill steered the kind of question. An instructor's earlier exam turned 「which statement is true」 questions into questions that apply an idea; the second run's four choice questions were terms, grammar membership, a pattern and a computed result.
Decision: Each idea gets at least one application question among its candidates, and recall questions are at most a third of the bank; examples of application stems are listed.
Reason: Comparison with an instructor's earlier exam.

## 2026-12-03 — Grading notes for fill-in questions

Before: The bank template asked for 評分建議 only on essay questions. An instructor's earlier exam gives fill-in questions grading notes too: points per blank, accepted alternatives and what a half answer earns.
Decision: Fill-in questions also carry 評分建議 with points per blank, accepted alternatives and partial credit; the review checks it.
Reason: Comparison with an instructor's earlier exam.

## 2026-12-03 — Answer conventions in the instructions

Before: The exported instructions had only the number of questions, the time and 閉卷. An instructor's earlier exam also states accepted answer forms, whether pseudo-code is fine, and partial credit for correct work with a wrong number.
Decision: Ask for answer conventions up front; `--instruction TEXT` (repeatable, page and `--pick`) adds each as a line of 作答說明.
Reason: Checked on the second run's bank: two `--instruction` lines appear after 閉卷作答, and the page export equals `--pick`.

## 2026-12-03 — Check a suggested pick without writing files

Before: `--pick` required `--exam` or `--answers`, so it always wrote a paper. In the verification run the worker computed the suggested picks' shares by hand rather than leave a file that looks like an assembled paper.
Decision: `--pick` without `--exam` and `--answers` writes nothing and prints the points, shares by category and type, and answer letters. The skill asks for this check on every suggested pick.
Reason: On the second run's bank, Q004,Q005,Q007,Q010,Q014 prints 40/40/20, 選擇 80%, letters BDAC, the same as the worker's hand count.

## 2026-12-03 — 「不能一起選」also marks duplicates

Before: The column listed only leaking pairs. An instructor's earlier exam also marks pairs that test the same thing as two-way choices, and in the verification run the worker treated 「出一題就好」 as a two-way choice on its own judgment.
Decision: The column lists leaking candidates by ID and duplicates as 「題號（重複）」; a concept the instructor wants tested once makes its questions duplicates of each other. Suggested picks contain neither.
Reason: Comparison with an instructor's earlier exam, and the verification run of 2026-12-03.

## 2026-12-03 — Option lengths in code blocks; one decision for partial leaks

Before: Options labelled 甲乙丙丁 were left out of the longest-option count; in the verification run the correct option was the longest line of the code block, so the rule hid it. Each partial leak was a decision for the instructor; the run had five, which the worker merged on its own judgment.
Decision: When options are labels for lines in a code block or table, measure those lines; leave a question out only when the contents are really equal. All partial leaks become one decision in the message, with a recommendation; the details stay in the report.
Reason: Verification run of 2026-12-03 (review of the second run's first paper).

## 2026-12-03 — Keep generated exam questions out of the repo

Before: tests/baseline/ held the two baseline writer outputs: eight questions with answers on a textbook chapter inside an upcoming exam's scope, public since the first commit.
Decision: Delete them and remove them from the whole history (filter-branch, force push); tests/results.md keeps the scored table only.
Reason: The instructor's decision of 2026-12-03 after a scan of every tracked file and all commits for exam content.

## 2026-12-03 — Rename the repo to examsmith

Before: The repo was called gen-exam, which says "generate" while half of the work is reviewing and printing.
Decision: Rename it to examsmith on GitHub and locally; install and update commands use humorless/examsmith. Records in tests/scenarios and older entries keep the old paths and URLs as they were.
Reason: The instructor's request of 2026-12-03. GitHub redirects the old name.

## 2026-12-03 — Review checks the answer conventions on the paper

Before: The review checked closed-book citations, dangling references and student-version labels, but not whether the instructor's answer conventions reached the paper. In the 1.4.0 verification the paper had been assembled without `--instruction`; the worker caught it on its own reading of the writing skill.
Decision: Step 5 checks that every agreed convention is in 作答說明 and that grading notes follow it; a missing one is a must-fix with a known fix, not a decision.
Reason: Verification run of 2026-12-03 (review with 1.4.0).

## 2026-12-03 — Ties for the longest option

Before: The rule said the correct option must not be the longest. In the 1.4.0 bank one correct option tied with a distractor for longest, which the rule did not catch, and the review counted only a unique longest.
Decision: The correct option must not tie for longest either. The longest-option count gives a tie 1 ÷ (number of tied options).
Reason: Verification run of 2026-12-03 (bank written with 1.4.0, question Q008).

## 2026-12-03 — Rewrite a question that most others leak

Before: The skill marked leaking pairs but said nothing when one question is leaked by almost every other candidate. In the 1.4.0 bank Q006 (write the pattern for `(exp)`) conflicted with ten candidates, because every printed program shows that pattern; the worker kept it and wrote Q008 (what happens if `list` is missing) on its own judgment.
Decision: Such a question is rewritten into a form the others cannot print (ask about the consequence of a mistake instead of the form), or dropped in favour of a candidate without the conflict.
Reason: Verification run of 2026-12-03 (bank written with 1.4.0).

## 2026-12-03 — Review asks whether to revisit the selection

Superseded by: 2026-12-03 — Check the selection first

Before: The review reported coverage gaps, concentration, leaks and duplicates one by one, and suggested a replacement only when a worker thought of it. Problems that come from the instructor's original picks had no standard way back to the bank.
Decision: New step 10 (an extra check): every problem is classified as selection-related or not, in a table. Any selection-related problem becomes a decision with three options and a recommendation: the reviewer re-checks the unselected bank questions for replacements (leak and duplicate check, then a `--pick` dry run of the new shares), edits the questions directly, or keeps the paper as is. Nothing changes until the instructor chooses.
Reason: The instructor's request of 2026-12-03.

## 2026-12-03 — Pass the bank to the review

Before: The review took only the paper. Step 10 needs the unselected questions to propose replacements.
Decision: The bank file is an input of the review; the writing skill passes it along (and tells the instructor to give its path in a new chat). Without a bank, step 10 offers only editing or keeping.
Reason: Follows from the step-10 decision of 2026-12-03.

## 2026-12-03 — Check the selection first

Before: The selection check was step 10, after the fact tables, leak comparison, students, scoring, repetition and distribution.
Decision: It is the review's first gate, before step 1: coverage, balance and the bank's 「不能一起選」 marks, from the paper and bank meta. Later steps add selection-related problems to the same table; the decision options (swap from the bank, edit, keep) are unchanged. Re-reviews start from the gate.
Reason: The instructor's request of 2026-12-03.

## 2026-12-03 — First gate: instructor constraints and conflicts without the column

Before: The first gate checked conflicts only through the bank's 「不能一起選」 column. In its test the bank had no such column and the instructor's 「出一題就好」 lived only in the conversation; the worker checked both on its own judgment.
Decision: The gate checks the instructor's stated constraints item by item, and compares printed code and rules itself when the bank has no 「不能一起選」 column.
Reason: Verification run of 2026-12-03 (first-gate review).

## 2026-12-03 — First gate: what goes in, what is added later

Before: The first gate said it needed only meta, yet its conflict fallback compared printed code and rules; the instructor's constraints it checked were not an input; later problems joined its table whenever "swapping or rewriting a few questions" fixed them, which dropped step 10's exclusion of plain wording fixes; the fallback covered leaks but not duplicates, and did not apply when there was no bank.
Decision: The gate works mainly from meta and the instructor's constraints, which are now an input (carried over from the writing chat, asked for in a new one). Without a bank or the column, it skims printed code and rules for leaks and duplicates, leaving the full comparison to step 3. Only problems that need swapping or rewriting questions join the table (examples now include steps 4 and 6); plain wording fixes go under "other problems".
Reason: Review of commits 86e5109 and c15f93f on 2026-12-03.

## 2026-12-03 — Review challenges the stem's criterion

Before: The deepest reader defended each wrong option but never questioned the stem. In the eopl-final review (evening of 2026-12-03), Q11 asked whether an unannotated program is accepted while Q23, Q24 and Q26 tested CHECKED, which requires annotations; outside feedback caught it twice ("none of them parse").
Decision: Step 4's deepest reader also checks that the stem states its criterion (language, rule set, version, definition), and reads the stem by the criterion of neighbouring questions; if it fails that reading, the criterion goes into the stem (must-fix). The writing skill gets the matching rule.
Reason: eopl-final transcripts of 2026-12-03 after 19:00 (sessions 9ee2134c and 1bb0d9d2), two pieces of outside feedback on Q11/Q22.

## 2026-12-03 — Verify every answer the grading notes give credit to

Before: Only the correct answer was verified. Q26(c) gave 1 point for "the two branches disagree", which is false under the textbook's checker, and its verification line named the wrong cause ("depends on the order the sub-expressions are checked"). Q22's notes did not say how to score a correct but less general type such as `(int -> int)`.
Decision: Step 6 checks every answer that earns credit, partial credit included, as strictly as the correct answer; a verification line "the answer depends on X" is tested by changing X. Grading notes must say how "right but not general enough" answers score (must-fix). The writing skill's grading field says the same.
Reason: Outside feedback in the eopl-final session 9ee2134c, confirmed there against the textbook checker.

## 2026-12-03 — Group repetition by what a question really tells apart

Before: Step 7 grouped questions by the concept in the question notes. The new Q13 printed the macro's expansion to spare students the syntax, which made its strongest distractor impossible; what was left tested "operands are evaluated before the call", already tested by Q16 and Q8. The review recorded it as a partial leak.
Decision: Step 4 asks whether the strongest distractor survives a full reading of the stem, comments, figures and rules; if not, it names the concept the question really tells apart, and step 7 groups by that. The writing skill adds: explanations added to lower the barrier must not give the answer away or disable the strongest distractor; figures show only the given state.
Reason: Outside feedback on Q13 in session 1bb0d9d2; the reviewer agreed it had underrated the overlap.

## 2026-12-03 — Mechanical checks move to exam-lint.py

Before: The reviewer counted letters, longest options and absolute words by hand and checked only that a cited question number existed. In one evening it missed Q14's absolute words in the first round, reported a wrong letter split (A4/D5), let a simplified character (数) through, and kept a note citing "第 13 題 (structural sharing)" after Q13 had been swapped.
Decision: A bundled stdlib script, `scripts/exam-lint.py`, reports letter distribution and longest run, the longest-option score with ties, absolute words in options, simplified characters, and every "第 N 題" reference next to what question N now is. Steps 4 and 5 use its numbers; a simplified character is a must-fix; a reference whose content no longer matches counts as dangling. It reports and never edits.
Reason: On the pre-fix paper (eopl-final commit 6680849) the script reports A5/B4/C4/D4, a longest-option score of 1, the 数 on Q26(d), and the stale Q15 reference, matching what the session found by hand plus what it missed.

## 2026-12-03 — Rewritten questions need a source; outside feedback has a procedure

Before: When the reviewer rewrote or swapped a question, nothing required a source for its scenario. Q103 used "the UI redraws when a reference changes", which no lecture covered; the reviewer noted the gap but still put it on the paper. Outside feedback was handled well, but nothing in the skill described how.
Decision: A rewritten or new question carries a source like a bank question; when the scenario has none, the proposal says so and waits for the instructor. A new section, 「收到別人的審查意見」, has the reviewer verify each point against the materials and by running code, judge it as holding, partly holding or not, re-check the suggested rewrite with the writing rules, and propose a corrected version when the suggestion has a flaw.
Reason: Session 1bb0d9d2 (Q103, instructor found it unclear); sessions 9ee2134c and 1bb0d9d2 (three rounds of outside feedback, one of whose suggested wordings did not fit options B and D).

## 2026-12-03 — Lint: Big5 check for simplified characters

Before: exam-lint.py found simplified characters only through a hand-made list of 356 common simplified-only characters; anything off the list was missed.
Decision: Also flag every Han character that cannot be encoded in Big5 (cp950), labelled "not in Big5: probably simplified, possibly a rare character". Symbols are not checked. The list stays: Big5 includes some simplified variants (26 of the list, e.g. 与, 体, 种), so each method catches what the other misses. OpenCC would be more complete but needs an install; both scripts stay stdlib-only.
Reason: On the eopl-final papers the Big5 check flags only the 数 the list already finds, plus no false positives once symbols (⌈ ⌉ ∈ − ⇒ « ») are excluded; on a test line it catches 炉, which is not on the list, and flags the rare traditional 堃 for confirmation. 赶 is missed by both (it is in Big5 and not on the list), as the "nothing found" message warns.

## 2026-12-12 — Workflow draft: examsmith as a Spacedock workflow

Superseded by: 2026-12-12 — Fold bank-check into selection

Before: Two SKILL.md files carried process control in prose: stop after the selection page, hand off to the review without another prompt, carry the exam conditions and the instructor's constraints across chats, re-review from the first gate after every edit, ask before printing. The flow failures recorded above (stop after the selection page, hand-off to the review, ask before printing, constraints and bank not reaching the review) all sat at these hand-off points.
Decision: Draft `workflow-template/README.md`: one entity per exam paper (folder with `index.md`), stages spec → inventory → bank → bank-check → selection → assemble → paper-review → print → done. Gates on spec, inventory, bank-check, selection and paper-review; bank-check and paper-review are `fresh`; `feedback-to` from bank-check and selection to bank, and from paper-review to assemble. The instructor's intent lives in fixed entity sections (考試規格, 作答約定, 老師的限制, 決定紀錄); the instructor returns a selection as `picks.md` or the two exported Markdown files in the folder. No custom frontmatter fields.
Reason: Mechanisms checked against the installed Spacedock 0.22.0 source: `feedback-to` routes a rejection only when the stage is gated (first-officer-shared-core.md, Completion and Gates), a recommended REJECTED at a feedback gate bounces without the captain, gates are approve / redo / reject only (docs/site/concepts/gates-and-decisions.md), and the first officer may not write entity bodies beyond `### Feedback Cycles`. `spacedock status --validate` reports VALID for the draft.

## 2026-12-12 — Fold bank-check into selection

Before: The draft had a separate `bank-check` stage (fresh, gate, feedback-to: bank) before `selection` (gate, feedback-to: bank).
Decision: One `selection` stage, `fresh: true`, `gate: true`, `feedback-to: bank`. A fresh worker checks the bank first (writes `candidates.md`); with bank problems it recommends REJECTED, which bounces to `bank` without the instructor; otherwise it builds `select.html` and the suggested picks and stops at the gate.
Reason: The first officer routes `feedback-to` only at gated stages (first-officer-shared-core.md, Completion and Gates), so a bank check that can send work back has to be gated, and a passing check would stop for the instructor right before the selection stop. Merging keeps the independent check and removes one wait. The instructor approved on 2026-12-12. `spacedock status --validate`: VALID.

## 2026-12-12 — Phase 1: stage contracts for the selection → assemble → paper-review loop

Before: reviewing-exam-papers mixed the review craft with process control (ask the instructor, wait for choices, edit and re-review, carry context across chats) and owned the print step; writing-exam-questions ended with saving the selection and handing off to the review.
Decision: reviewing-exam-papers becomes the paper-review contract: reads the paper, bank and four entity sections, writes `review.md` and a Summary whose first line recommends PASSED, REJECTED (only known-fix must-fixes) or 待決定, and edits nothing; first gate, steps 1–9, the two students and outside feedback keep their wording. Script usage moved to `references/`. The print section and script moved to a new `printing-exam-papers` skill; saving and revising the paper moved to a new `assembling-exam-papers` skill. The instructor-message rules moved to the workflow README's Gate content. Every moved paragraph is listed in MIGRATION.md.
Reason: The instructor's plan for phase 1 (2026-12-12). The new label 待決定 instead of REJECTED for pending decisions follows from the Spacedock rule that a recommended REJECTED at a feedback gate bounces without the captain (first-officer-shared-core.md). Contract check: the three skills name no other stage, no session, and use 老師 only in entity section names.

## 2026-12-12 — Re-check the workflow against the installed Spacedock 0.28.1

Before: Steps 1–3 read the Spacedock source in the plugin cache's 0.22.0 directory. The installed plugin (`~/.claude/plugins/installed_plugins.json`) and the `spacedock` binary are 0.28.1. The draft assumed the spec stage runs a worker before its gate, gates are approve / redo / reject, a recommended REJECTED always bounces without the captain, and "Gate content" is a local convention.
Decision: Re-read the 0.28.1 sources and adjust the README. `spec` is an initial gate that reviews the committed seed and runs no worker; the instructor fills the three intent sections in the seed. Gate replies are approve / revise / hold, recorded with their reason in the binary-owned `gates` frontmatter; D decisions go in the revise reason. A `## Review-finding disposition` section tells the first officer which REJECTED findings it may authorize as fixes (the 授權 list, now including bank problems found by selection) and that 待決定 always goes to the instructor. `- **Gate content:**` is the official per-stage presentation instruction in 0.28.1. The stage field `context-sections` used by the development template is not in the 0.28.1 schema, so it is not used.
Reason: 0.28.1 sources: `skills/commission/SKILL.md` (Gate timing: an initial gate reviews the committed seed and no worker runs for that stage; every gated stage gets `- **Gate content:**`), `skills/fo-gate-lifecycle/SKILL.md` (decisions approve / revise / hold; reject with feedback-to maps to revise), `skills/first-officer/references/fo-dispatch-core.md` (a recommended REJECTED is held until the first officer authorizes a disposition under the workflow's review policy), `skills/present-gate/SKILL.md` (Gate content is authoritative), `docs/schema/*.mdschema.yml` (only `fable` and the `gates`/`review-round` entity fields added). `spacedock status --validate` (0.28.1 binary): VALID. The earlier entries' citations name 0.22.0 files; the mechanisms they cite still hold in 0.28.1 except as listed here.

## 2026-12-12 — Phase 2: cut token use first

Before: Phase 2 was planned as the spec and inventory contracts plus a lint extension. The pilot (exams/eoc-ch1-quiz, 5 questions) used about 8.3M input-equivalent tokens: first officer 30%, three selection rounds 29%, bank 19%, two paper-review rounds 12%. The selection rounds re-checked all 15 questions each time; the leaks they found were mostly literal (an answer fragment printed in another question).
Decision: Phase 2 targets tokens. (1) `exam-lint.py` lists leak candidates (answer code fragments or the correct option printed verbatim in another question), reads options inside code blocks, and exits 3 with a loud line when it finds no question; `bank` runs it on the whole bank before handing over. (2) `selection` from round 2 re-checks only changed questions against all others and keeps the rest of `candidates.md`. (3) Workers read the entity by section and open only the cited pages of the material; `selection` no longer reads the material. (4) `model:` per stage: opus for inventory, bank, selection, paper-review; sonnet for assemble and print. (5) Rejection rounds from the ensign reviewer are recorded by commit instead of `gate record --round`. The spec and inventory contracts move to phase 3.
Reason: On the pilot's first bank version, the new lint flags Q004 and Q012 (selection round 1) and Q006 (round 2); it misses Q003, a leak by meaning. On the 29-question draft it finds the 4 → 12(a) full leak and 19 → 21③ with little noise. Spacedock 0.28.1 source: bare (blocking) dispatch, which avoids idle notifications, is only for single-entity non-interactive runs (`claude-fo-dispatch.md`), so the first officer's idle wake-ups cannot be removed from the workflow side; the first officer's model can be set at launch (`spacedock claude -- --model …`), and ensigns inherit the session model when a stage sets none (`agents/ensign.md` has no model), so every worker stage now names its model. Rule (5) departs from the first officer's feedback-rejection contract, which holds the flow when the recorder cannot record; it is an experiment, to be dropped if the first officer ignores it. Slimming the skills a worker loads was dropped: two skills are about 31 KB, a small share of the selection cost.

## 2026-12-12 — Round recording: skip it for every rejection round

Before: Rule (5) of the phase 2 entry, item 6 of the review-finding disposition, covered only `selection`. In the rerun (exams/eoc-ch1-quiz-r2) the captain revised at the `paper-review` gate; the first officer ran `gate record --round paper-review/1`, got `entity has no identity for correction round`, held the flow as its feedback-rejection contract says, and asked the captain to go on without the record.
Decision: Item 6 now covers every rejection round in this workflow, `selection` and `paper-review`, whether the reviewer recommended REJECTED or the captain revised: no `gate record --round`, the round is recorded by commits and the `(cycle N)` stage reports, and the corrected work goes straight back to the reviewer. `id-style` stays `slug`.
Reason: Spacedock 0.28.1 `internal/gates/round.go` refuses a round when the entity frontmatter has no `id`, and `docs/schema/entity.mdschema.yml` requires an empty `id` under `id-style: slug`. Switching to `sequential` is not enough: in a scratch clone of the pilot repo at the point of the failure, with `id-style: sequential` and `id: "001"`, the recorder fails next with `open …/review/paper-review/briefing-1/briefing.json: no such file or directory`. `gate prepare` writes only `index.json` (`docs/specs/gate-resolution-frontmatter-contract.md`: a prepared room is one file), and nothing in this workflow produces `briefing.json` or `briefing.review.jsonl`; those come from a reviewer that emits a Briefing package, which an ensign writing `review.md` does not. Switching id-style would also make the archived pilot entity fail `--validate` (missing required id).

## 2026-12-12 — Seed file with required, default and optional spec items

Before: The instructor copied the 考卷 Template block from the end of `exams/README.md` into `exams/<slug>/index.md` by hand. It had ten frontmatter fields, four of them unused, and 21 items in the three intent sections with no sign of which mattered. The spec gate listed every blank item, and the workflow forbade filling in any answer convention for the instructor, so a blank print-related item made `print` FAIL late.
Decision: The seed is a separate file, `workflow-template/exam-seed.md`, created with `spacedock new --folder <slug> < seed.md`. Its frontmatter is only `title`, `status: spec`, `source`. Each item carries an HTML comment saying required, default or optional, with an example. Nine items are required (purpose and focus, scope, materials, points by topic, points by question type, number and total, difficulty, exam time, where students write), plus essay answer space when students write on the paper. Blank default items are read as their defaults by every stage: closed book, the material's language and tools, a grading copy printed with `--answer-key`, partial credit by the grading notes, no pseudocode, no delegated picks. The defaults table in the workflow README's 固定段落 is authoritative; approving the spec gate approves the defaults. Labels stay in Chinese: the section names are referenced 47 times across the skills and workflow, and instructors write the content in Chinese.
Reason: The instructor's own practice is to fill in the first seven items above and often skip the rest. The instructor asked that exam time and answer location be asked for when blank rather than defaulted (both are printed on the paper and decide the layout), and that the grading copy be produced by default. Spacedock 0.28.1 checks in a scratch repo: `spacedock new` needs a body that starts with frontmatter and does not add fields; `spacedock status --set` adds a missing field (`started`); an entity made from the seed passes `spacedock status --validate` (VALID).

## 2026-12-12 — No page citations in stems, open book or not

Before: The writing and review skills banned page, figure, exercise and handout numbers in stems only for closed-book exams.
Decision: The ban applies to every exam. A stem prints what it needs instead of pointing to the material. Sources still cite printed pages in the meta, not in the stem.
Reason: The instructor's decision (2026-12-12). `exam-lint.py` and `bank-to-select-html.py` do not check page citations, so no script changes.

## 2026-12-12 — Materials directory, directory entries, sources without printed pages

Before: The README's setup copied one `textbook.pdf` to the repository root and said nothing else about materials. The seed's 教材 item took file paths only, with no link to the 範圍 item: a scope of "handouts 1–4" with ten handouts listed made `inventory` read all ten. `inventory` listed "PDF page instead of the printed page" as Bad, which handouts without printed page numbers cannot satisfy. Nothing said which formats the stages can read.
Decision: Materials go in a shared `materials/` directory, handouts named with a two-digit prefix. The 教材 item takes files or directories (a directory is every PDF, Markdown or plain-text file in it, not recursive) and lists only what is in scope; 範圍 only excludes sections inside those files. The spec gate shows the materials expanded into a file list with page counts and flags mismatches with the scope; the instructor fixes them, not the agent. Sources cite printed pages when the material has them, slide numbers for slides, "PDF 第 N 頁" for handouts without printed pages, timestamps for videos. pptx and docx are converted to PDF first; videos come as timestamped transcripts. The README tells the instructor to keep the repository private or ignore `materials/`.
Reason: The instructor asked where ten handouts go besides the textbook PDF (2026-12-12) and approved this design. Directories save listing ten paths, and expanding them at the spec gate keeps the list explicit and approved. Every stage runs with `worktree: false`, so ignored materials are still on disk for the workers. Not yet run end to end with handouts: the next exam with handouts should check that the spec gate shows the expanded list and the scope check.

## 2026-12-13 — Review ends with an open-ended attack

Before: The review ran a fixed checklist: the first gate and steps 1–9. The test-wise and deepest-reading students in step 4 attack the paper, but only along the listed lines (longest option, absolute words, other questions' text, defensible distractors, the stem's criterion). Nothing asked the reviewer to look past the list.
Decision: Add step 10, an open-ended attack: after the checklist, one more pass that looks only for what the list does not cover, in three directions (right answers without understanding, wrong answers from students who know the material, graders who would disagree). Each finding names what the student or grader actually does, the questions affected and why steps 1–9 missed it. A miss inside an earlier step's scope goes back to that step's table. Findings use the existing classification (selection-related → first-gate table and a D item; known fix → must-fix). With no findings the report still lists the directions tried. The stage report, report outline, quality table and the workflow README's paper-review text now say steps 1–10.
Reason: The instructor asked (2026-12-13) whether the review counts as adversarial review. It separates review from fixing and runs fresh, but a checklist only finds problems someone already thought of; the instructor chose to add the open-ended pass. Asking for concrete student actions and the directions tried keeps the pass from producing vague "might be ambiguous" findings or an empty "no problems". Not yet run on a paper.
