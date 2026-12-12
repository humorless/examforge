---
name: printing-exam-papers
description: Use when a reviewed exam paper (exam.md, exam-answers.md) must be turned into print-ready A4 PDF files — the student paper and a grading copy with an answer key — and every page checked. Triggers on 列印版、付印、印考卷、批改用解答、PDF.
---

# 產生列印版

## 契約

### 讀

- `exam.md`（學生版）、`exam-answers.md`（解答版）。
- entity 檔的「作答約定」：學生在哪裡作答（另發答案卷或直接寫在試卷上）、寫在試卷上時問答題留幾行、要不要印批改用解答、要不要姓名欄。

### 產出

- `exam-print.pdf`（和同名 HTML），用學生版印。
- 「作答約定」要批改用解答時（留白就是要），`exam-answers-print.pdf`（和同名 HTML），用解答版加 `--answer-key` 印。
- stage report：每個 PDF 的路徑與頁數；用了哪些非預設參數（方便下次重印）；逐頁檢查的結果。

### 缺資料時

- 「作答約定」的批改用解答留白時照 workflow 的預設值：要印（`--answer-key`），stage report 寫出用了預設值。
- 「作答約定」沒寫學生在哪裡作答，或寫在試卷上卻沒寫留幾行：不要自己決定，stage report 寫 FAILED，列出缺哪一項。
- 找不到 Chrome 或 Chromium：只會產生 HTML。stage report 寫明只有 HTML，需要用瀏覽器列印。

## 怎麼印

指令與參數見 `references/print-script.md`。

- 另發答案卷是預設：卷上會加一條「所有答案請寫在答案卷上」。直接寫在試卷上時加 `--answer-space 行數`。
- 試卷一定用學生版印；解答版只用來印批改用解答。
- 批改用解答預設用 `--answer-key`：卷首有答案速查表，每題只留**答案**與**評分建議**。「作答約定」要求完整 meta 的紙本時，改用 `--no-answer-note`。

## 產生後自己檢查

把 PDF 每一頁轉成圖片看過（例如 `pdftoppm -png`）。確認程式、AST 與式子沒有在中間斷行，題目沒有被切到兩頁，最後一頁不是只有幾行。最後一頁只有幾行時，先縮小邊界（`--margin`），不夠再縮小字級（`--font-size`），每試一次都看頁數。

## 常見錯誤

| 錯誤 | 修正 |
| --- | --- |
| 用解答版印試卷 | 試卷用 `exam.md` |
| 沒看頁面就交出 | 每一頁轉成圖片看過 |
| 最後一頁只有幾行就先縮字級 | 先縮邊界，不夠再縮字級 |
| 作答位置或留幾行沒寫就自己決定 | 寫成 FAILED，列出缺的項目 |
