# examforge: Exam Papers from Course Materials, as a Spacedock Workflow

examforge turns course materials into a printed exam that has been reviewed as a whole paper. It is a [Spacedock](https://github.com/spacedock-dev/spacedock) workflow plus four Claude Code skills. Spacedock runs the steps, stops at the points where the instructor decides, and sends rejected work back. The skills hold the craft: how to write questions, check a bank, review a paper and print it.

> **Version 2.0.0**: examsmith 1.x rebuilt as a Spacedock workflow. It needs Spacedock; the skills are no longer meant to be run on their own. The skills-only version stays at [humorless/examsmith](https://github.com/humorless/examsmith) (1.6.1).

## Why a Workflow?

Writing a question is cheap for AI. The instructor's time should go into judging which questions to keep, and into catching problems that only appear once the questions sit together on one paper: one question's answer printed in another, the correct option always the longest, a stem citing a page number.

examsmith 1.x put both the craft and the process in two long skills. Its record shows where that broke: almost every process failure happened at a hand-off, such as picking questions for the instructor instead of stopping, leaving the paper in the chat with no next step, printing before asking how students answer, or forgetting a constraint the instructor gave earlier in the chat. Each was patched with more prose. examforge moves the process into the workflow, where it is enforced, not described:

- **Stops are gates.** The workflow cannot pick questions or print without the instructor's decision.
- **Intent lives in the exam's file.** Exam conditions, answer conventions and the instructor's constraints are fixed sections of the exam's `index.md`, so every step, in any session, reads the same ones.
- **The reviewer is independent.** Selection and paper review start in a fresh context, not in the one that wrote the questions.
- **Rejected work goes back and is reviewed again from the top.** A failed review returns to the step that can fix it, then the whole paper is reviewed again.

## How It Works

```mermaid
flowchart TD
    A["spec (gate)<br/>instructor writes and approves the exam's spec"] --> B["inventory (gate)<br/>ideas worth testing, each with a source"]
    B --> C["bank<br/>3x questions with meta, run and lint-checked"]
    C --> D["selection (fresh, gate)<br/>leak check, selection page, suggested picks"]
    D -- "bank problems" --> C
    D -- "instructor picks" --> E["assemble<br/>exam.md and exam-answers.md"]
    E --> F["paper-review (fresh, gate)<br/>whole-paper review"]
    F -- "must-fix or instructor's decisions" --> E
    F -- "approve" --> G["print<br/>exam PDF and grading copy"]
    G --> H["done<br/>archived"]
```

| Stage | What happens | Skill |
| --- | --- | --- |
| `spec` | The instructor writes the exam's spec in `index.md` and approves it at the gate | none |
| `inventory` | Lists the ideas worth testing, each with a source (file and printed page), in `inventory.md` | `writing-exam-questions` |
| `bank` | Writes 3× the final number of questions with meta, runs every program, and clears the lint's leak candidates before handing over | `writing-exam-questions` |
| `selection` | A fresh reviewer compares every question with every other for leaks and duplicates, builds `select.html` and suggests picks | `writing-exam-questions`, `reviewing-exam-papers` |
| `assemble` | Builds `exam.md` and `exam-answers.md` from the picks; applies the instructor's decisions after a review | `assembling-exam-papers` |
| `paper-review` | A fresh reviewer checks the whole paper and writes `review.md`: PASSED, REJECTED (must-fix only) or needs decisions | `reviewing-exam-papers` |
| `print` | Makes the A4 exam PDF and, if asked, a grading copy, and checks every page | `printing-exam-papers` |

The workflow definition is [`workflow-template/README.md`](workflow-template/README.md) (in Chinese): stages, the fixed sections of an exam, what each stage reads and writes, what the gates show, and what agents may decide without the instructor.

## Installation

### 1. Spacedock

examforge needs Spacedock 0.28.1 or later, with its Claude Code plugins:

```bash
# macOS with Homebrew
brew trust spacedock-dev/tap
brew install --cask spacedock-dev/tap/spacedock

# Linux, or macOS without Homebrew
curl -fsSL https://raw.githubusercontent.com/spacedock-dev/spacedock/main/install.sh | sh

# Then connect Claude Code and check the setup
spacedock install --host claude
spacedock doctor
```

See the [Spacedock installation guide](https://spacedock.md/docs/get-started/install/) for details.

### 2. The skills

```bash
npx skills install -g humorless/examforge
```

This installs the four skills for your user: `writing-exam-questions`, `assembling-exam-papers`, `reviewing-exam-papers` and `printing-exam-papers`. Install them with `-g`, because the exams live in their own repository. If you have examsmith 1.x installed, remove it first: a user-level skill with the same name takes precedence over a project's copy, and the 1.x skills still contain the old process.

To update: `npx skills update -g --source humorless/examforge`.

### 3. Other requirements

- Python 3, for the bundled scripts (selection page, lint, print version).
- Google Chrome or Chromium, for PDFs; without one, print the HTML from a browser.
- An environment that runs the course's code, if questions contain programs (for example Racket for a programming languages course).

## Usage

### Set up an exam repository once

Exams run in their own git repository, not in this one.

```bash
mkdir my-exams && cd my-exams && git init
mkdir -p exams materials/handouts
curl -fsSL https://raw.githubusercontent.com/humorless/examforge/main/workflow-template/README.md -o exams/README.md
cp ~/courses/compilers/textbook.pdf materials/              # the course materials
cp ~/courses/compilers/handouts/*.pdf materials/handouts/   # 01-lexing.pdf, 02-…
git add . && git commit -m "examforge workflow"
```

Course materials go in `materials/`, shared by every exam in the repository:

- **Formats**: PDF, Markdown and plain text are read directly. Convert pptx and docx to PDF first; for a video, add a transcript `.txt` with timestamps.
- **Handouts**: start each file name with a two-digit number (`03-parsing.pdf`), so "handouts 1–4" in an exam's scope maps to files.
- **Sources**: questions cite the printed page number; slides by slide number, handouts without printed page numbers by PDF page, videos by timestamp.
- **Copyright**: keep the repository private, or add `materials/` to `.gitignore`; no stage needs the materials committed.

### Start an exam

1. Download the seed file: `curl -fsSL https://raw.githubusercontent.com/humorless/examforge/main/workflow-template/exam-seed.md -o seed.md`.
2. Fill it in. For materials (教材), list the files or directories in scope, relative to the repository root, for example `materials/textbook.pdf、materials/handouts/01-lexing.pdf … 04-parsing.pdf`; a directory stands for every supported file in it. List only what is in scope: `inventory` reads every file listed. A note beside each item says whether it is required (必填), has a default (預設) or is optional (選填), with an example. Nine items are required: purpose and focus, scope, materials, points by topic, points by question type, number of questions and total, difficulty, exam time, and where students write their answers. Items with a default can stay blank (closed book, a grading copy printed, and so on); optional ones can be left out.
3. Create the exam and commit it, then start Spacedock in the repository and tell the first officer to engage:

```bash
spacedock new --folder ch1-quiz < seed.md
git add exams && git commit -m "seed: ch1-quiz"
spacedock claude
```

```text
engage exams
```

At the spec gate you see only the required items still blank, the defaults that will apply, and the materials expanded into a file list with page counts, with any mismatch against the scope.

### At each gate

| Gate | You see | You reply |
| --- | --- | --- |
| `spec` | Required items still blank, the defaults that will apply, and the materials as a file list | `approve`, or revise with what to change |
| `inventory` | The idea inventory (`inventory.md`) | `approve`, or revise with what to add or drop |
| `selection` | `select.html` opened in the browser, `candidates.md`, one or two suggested picks | Pick on the page and save the two exports as `exam.md` and `exam-answers.md` in the exam's folder, or write the IDs and points in `picks.md`, or accept a suggested pick; then `approve` |
| `paper-review` | "Ready to print", or "not yet" with numbered decisions D1, D2… | `approve` to print, or revise with your decisions, for example `revise: D1 swap in Q012, D2 keep as is` |

The stages between gates run on their own. Everything lands in the exam's folder (`bank.md`, `select.html`, `exam.md`, `exam-answers.md`, `review.md`, the PDFs), and every step is a git commit. At `done` the folder moves to `exams/_archive/<slug>/`. To pick up later, run `spacedock claude` again in the repository; the state is in the files, not in the chat.

Outside feedback on a paper (from a colleague, say) goes in the exam's folder as `feedback-01.md`; revise at the paper-review gate with "handle feedback-01" and the next review checks it point by point.

### Cost

A 5-question, 50-point quiz used about 4M input-equivalent tokens end to end (input + cache read × 0.1 + cache write × 1.25 + output × 5), down from 8.6M before the bank started checking its own leaks; about a third is the first officer. Expect more for a longer exam, mostly in `bank` and `selection`. Starting Spacedock with a cheaper model for the first officer (`spacedock claude -- --model sonnet`) is possible but untested.

## Validation

- **Paper review**: on a 29-question draft with 22 known problems (from an instructor's fix log), runs without a skill found 13–14 of the first 20. examsmith 1.5.0 found 22/22; the examforge paper-review stage found 20, 21 and 21 in three runs, the misses in steps whose wording did not change.
- **Workflow pilot**: two end-to-end runs of a 5-question quiz on chapter 1 of a compilers textbook. Both stopped at every gate, sent leaks found by the selection reviewer back to the bank, carried the instructor's decisions into the paper, re-reviewed it from the first check, and printed it. The second run, with the lint's leak check in `bank`, passed selection in one round instead of three and took 6 instructor round trips instead of 9.
- **Question writing** (1.x): without the skill, runs wrote exactly the questions asked for, with no inventory and with exercise citations in the stems; with it, 24 sourced ideas, 12 questions with full meta, and a working selection page.

Scenarios and results are in [`tests/`](tests/results.md); design decisions, with their evidence, are in [`docs/decisions.md`](docs/decisions.md); [`MIGRATION.md`](MIGRATION.md) maps every part of the 1.x skills to where it went. The exam draft, its fix log, the rubric and the textbook excerpt are private and not in the repository.

## Design Philosophy

- **Unit Tests and Integration Tests**: Per-question meta is a unit test; the paper-level review is the integration test
- **Sources, Not Memory**: Every idea worth testing points to where the course taught it
- **Generate Cheaply, Judge Carefully**: AI writes three times as many questions as needed; the instructor selects
- **Run What Can Be Run**: Answers and distractors that come from programs are executed, not reasoned about
- **Numbers, Not Impressions**: Reviews report counts and tables (letter distribution, points per unit), not "too many B answers"
- **Process in the Topology, Craft in the Skills**: Where to stop, who reviews and where rejected work goes are workflow settings; a skill says only what its stage reads, writes and what good looks like

## Changelog

### Unreleased

- New exams start from `workflow-template/exam-seed.md` with `spacedock new --folder`; the template block at the end of the workflow README is gone
- Spec items are required (9, including exam time and where students write), have a default (closed book, grading copy printed, partial credit by the grading notes, no pseudocode, no delegated picks) or are optional; the spec gate asks only for blank required items
- Stems never cite page numbers, figures or exercise numbers, open book or not
- Course materials go in `materials/`; the materials item takes files or directories, lists only what is in scope, and the spec gate shows it expanded into a file list checked against the scope
- Sources cite printed page numbers where the material has them; handouts without them cite the PDF page

### 2.0.0 (2026-12-12)

- Renamed to examforge and rebuilt as a Spacedock workflow (`workflow-template/README.md`): spec → inventory → bank → selection → assemble → paper-review → print → done, with gates at spec, inventory, selection and paper-review, and fresh reviewers at selection and paper-review
- Stage skills are contracts: what to read, what to write, what the stage report says; no stage hands off to another and none asks the instructor directly
- New skills `assembling-exam-papers` and `printing-exam-papers`, split out of the two 1.x skills; the instructor-message rules moved to the workflow's Gate content
- `exam-lint.py` lists leak candidates (an answer fragment or correct option printed in another question), reads options inside code blocks, and exits 3 when it finds no question; `bank` clears the candidates before handing over
- From its second round, `selection` re-checks only the changed questions
- Per-stage models: Opus for inventory, bank, selection and paper-review; Sonnet for assemble and print
- No standalone mode: the skills expect the workflow's exam folder

### 1.x (examsmith)

#### 1.6.1 (2026-12-03)

- **reviewing-exam-papers**: `exam-lint.py` also flags Han characters that are not in Big5, alongside its list of common simplified characters

#### 1.6.0 (2026-12-03)

- **reviewing-exam-papers**
  - `scripts/exam-lint.py` does the mechanical checks: letters, longest run, longest-option score, absolute words, simplified characters, and "question N" references that no longer match
  - The deepest reader challenges the stem's criterion and checks that the strongest distractor survives a full reading; repetition is grouped by what a question really tells apart
  - Grading notes must cover answers that are right but not general enough; every answer given credit, and every "depends on X" line, is verified
  - Rewritten questions need a source for their scenario
  - New section on outside feedback
- **writing-exam-questions**
  - Stems state their criterion; scenarios need a source; explanations and figures must not disable a distractor
  - Grading notes cover answers that are right but not general enough

#### 1.5.0 (2026-12-03)

- **reviewing-exam-papers**
  - A first gate checks the selection itself: selection-related problems (coverage gaps, concentration, leaks, duplicates, lopsided letters or difficulty) become a decision: swap from the bank, edit, or keep
  - The first gate also checks the instructor's stated constraints, and compares printed code and rules itself when the bank has no 「不能一起選」 column
  - Takes the bank as input; checks that the answer conventions are printed
  - Longest-option ties count as fractions
- **writing-exam-questions**
  - The correct option must not tie for longest
  - A question leaked by most other candidates is rewritten or dropped

#### 1.4.0 (2026-12-03)

- **writing-exam-questions**
  - Distractors: no absolute words or self-refuting reasons; the strongest one is marked
  - Application questions preferred; recall questions at most a third of the bank
  - Fill-in questions get grading notes (points per blank, accepted alternatives, partial credit)
  - Asks for answer conventions; `--instruction` adds them to the paper's instructions
  - 「不能一起選」 also marks duplicates; `--pick` without output files prints a pick's shares
- **reviewing-exam-papers**
  - The test-wise student also eliminates by absolute words and false reasons
  - Options written as 甲乙丙丁 are measured by their lines in the code block
  - All partial leaks go to the instructor as one decision
  - Fill-in grading notes are checked

#### 1.3.0 (2026-12-03)

- **writing-exam-questions**
  - Asks up front where students write and whether to print a grading copy
  - The candidate list marks questions that leak into each other; suggested picks include what the instructor asked for and contain no such pair
  - `--minutes` adds the exam time to the paper
  - Renumbering leaves bank IDs in 值得考, 誘答迷思 and 驗證
- **reviewing-exam-papers**
  - Name and ID line on the printout; with `--answer-space`, answer boxes for choice questions and writing lines after each part
  - `--answer-key` prints a grading copy: answer key table, then only the answer and grading notes per question
  - The full review goes to `<paper>-review.md`; the message carries the conclusion and the decisions
  - Swapping a question means editing the bank and running `--pick` again

#### 1.2.0 (2026-12-03)

- **writing-exam-questions**
  - Points per question type (`--points 選擇=8,問答=18`) on the selection page and in `--pick`; category and type shares are shares of points
  - Hands over a short question list and target-matching picks with the selection page
  - New section on writing messages for the instructor
  - Long expressions go in code blocks; bank headings pass markdownlint; textbook-only inventories; full verification paths; edits after review go back to the bank
- **reviewing-exam-papers**
  - Prints the answer version too; `--answer-space` leaves writing lines; short inline code no longer breaks across lines
  - Asks where students write before printing, and checks every page after
  - Review output puts the instructor's decisions right after the conclusion; checks fit small quizzes; partial leaks are recorded

#### 1.1.0 (2026-12-03)

- **writing-exam-questions**
  - Bundled `scripts/bank-to-select-html.py`: builds the selection page from the bank (filters, target bands, offline, system fonts)
  - Opens the selection page locally (artifact only on request) and stops until the instructor selects
  - `--pick` builds the exam and answer files from question IDs; after selection the files are saved and the review starts without another prompt
  - Outputs go to the directory the instructor names, or next to the course materials
  - Sources cite printed page numbers; missing course support code is replaced by a stated stand-in
  - Bank template: blank line after the question heading
- **Both skills**: course materials and papers are treated as data, and scripts get file paths, not content
- **README**: how to update an installed copy

#### 1.0.0 (2026-12-03)

- **writing-exam-questions**: initial release
  - Idea inventory with sources, 3× over-generation, per-question meta, verification, interactive selection page
- **reviewing-exam-papers**: initial release
  - Leak table, two simulated students, closed-book and scoring checks, concept-repetition and material-distribution tables, bundled print script (`exam-md-to-print-html.py`)

## License

[MIT](LICENSE) © 2026 Laurence Chen
