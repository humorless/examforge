# exam-md-to-print-html.py

這支工具需要 Python 3，只用標準函式庫，不連網路。`--pdf` 需要 Google Chrome 或 Chromium（依序找 `--chrome`、`$CHROME`、macOS 的標準位置、PATH），工具直接呼叫它，不經過 shell；找不到時只輸出 HTML。

```bash
python3 <這個 skill 的目錄>/scripts/exam-md-to-print-html.py exam.md -o exam-print.html --pdf exam-print.pdf
python3 <這個 skill 的目錄>/scripts/exam-md-to-print-html.py exam-answers.md \
  -o exam-answers-print.html --pdf exam-answers-print.pdf --answer-key
```

- `--answer-space 行數`：學生直接寫在試卷上。選擇題的題號下面會有作答框；問答、計算題的作答線分給每個小題（(a)、(b)…），各接在自己的小題後面；作答說明改成「請直接在本試卷上作答」。
- `--no-name-field`：不印卷頭的姓名、學號欄（預設會印）。
- `--answer-key`：批改用解答。卷首有答案速查表，每題只留**答案**與**評分建議**，題庫編號、值得考、誘答迷思、驗證都不印（它們留在解答版的 Markdown 與題庫裡）。
- `--no-answer-note`：印完整 meta 的解答版，`>` meta 會印成引用框。
- `--margin`、`--font-size`：調整版面。
- 輸入格式見 `--help`：`# 標題`、`總分 N 分`、`## 作答說明`、`## 選擇` 等大題，每題寫成 `**N.**（P 分）題幹`，選項是連續的 `(A) …` 行。
