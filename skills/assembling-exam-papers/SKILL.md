---
name: assembling-exam-papers
description: Use when selected exam questions must be turned into the exam and answer Markdown files (exam.md, exam-answers.md) from a question bank, or when an assembled paper must be revised according to a review's must-fix list and recorded decisions. Triggers on 組卷、選好題了、換題、改卷.
---

# 組卷與改卷

## 契約

### 讀

- 選題結果，二選一：
  - 資料夾裡已經有 `exam.md` 和 `exam-answers.md`（選題頁匯出的兩份 Markdown）；
  - `picks.md`：留下的題號與每題分數。
- `bank.md`（題庫）。
- entity 檔的「考試規格」（總分、開卷或閉卷）、「作答約定」（考試時間、每一條約定）、「決定紀錄」。
- 改卷時：退回訊息（審查的必改清單，或待決定事項 D 編號的決定）和 `review.md`。

### 產出

- `exam.md`（試卷版）、`exam-answers.md`（解答版）。
- 改卷時：先把退回訊息裡的每一個決定，逐條追加到「決定紀錄」（`日期｜gate｜編號｜決定｜理由`），再改檔。
- stage report：用了哪種選題結果；`--pick` 的完整參數與 stderr 警告；改卷時每一個決定或必改各一項，寫改了哪一題、哪個檔案。

### 缺資料時

- 兩種選題結果都沒有，或 `picks.md` 沒有每題分數：不組卷，stage report 寫 FAILED。
- `--pick` 警告「分數合計和總分不符」，或某個題號不在題庫裡：照樣寫進 stage report，不自己補分數或題號。
- 退回訊息裡的決定和「決定紀錄」對不上，或看不懂某一件 D 怎麼決定：那一件不改，stage report 寫 FAILED。

## 組卷

- **資料夾裡已經有兩份 Markdown**：原樣保留，不改寫內容。只檢查作答說明裡有沒有「作答約定」的每一條和考試時間；缺了就照下面用 `--pick` 從題庫重新產生同樣的題號與分數，並在 stage report 說明。
- **`picks.md`**：用產生器的 `--pick` 產生兩個檔案（指令見 `references/pick.md`）。考試時間用 `--minutes`，「作答約定」每一條用一個 `--instruction`，開卷考加 `--open-book`。同一題型裡個別題目分數不同時，先用該題型最常見的分數產生，再改那幾題，並在 stage report 寫出改了哪幾題。

## 改卷

- 只做退回訊息與「決定紀錄」要求的修改，不順手改別的。
- **換題**：先在 `bank.md` 確認新題存在（要改的話先改題庫），再用 `--pick` 以新的題號重新組卷，不要直接手改考卷。
- **改題或字句修正**：題庫的同一題和考卷一起改，下次組卷才不會用到舊版。改寫照 writing-exam-questions 的「題目的寫法」，並重新驗證答案；新寫或換了情境的題目附上**出處**，找不到就寫「無出處」。
- **保持原樣**：不改檔，只寫進「決定紀錄」。
- 外部意見只有「收到、待審」時：不改檔，在「決定紀錄」記一筆「feedback-NN 待審」。

## 常見錯誤

| 錯誤 | 修正 |
| --- | --- |
| 只有題號，就手動拼出考卷 | 用 `--pick` 產生試卷版與解答版 |
| 換題時直接手改考卷 | 先改題庫，再 `--pick` |
| 只改考卷，沒改題庫 | 題庫的同一題一起改 |
| 漏了 `--minutes`、`--instruction` | 「作答約定」每一條都印在作答說明 |
| 替缺的分數或題號補值 | 寫進 stage report，不自己補 |
| 順手修審查沒要求的地方 | 只做退回訊息與決定紀錄要求的修改 |
