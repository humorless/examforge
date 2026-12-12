# --pick 組卷

`<writing-exam-questions 的目錄>` 是和這個 skill 放在同一個 skills 目錄下的 `writing-exam-questions/`（這個 skill 的目錄加上 `../writing-exam-questions`）。不要用其他地方的同名副本。

```bash
python3 <writing-exam-questions 的目錄>/scripts/bank-to-select-html.py bank.md --pick Q001,Q005,Q006 \
  --points 選擇=8,問答=18 --total 50 --minutes 30 \
  --instruction "寫 7 或 (num-val 7) 都給分" --exam exam.md --answers exam-answers.md
```

- `--points`：一個數字（全部同分）或 `題型=分數,…`。某個題型沒有分數時會停下來報錯。
- `--instruction`：可以重複，每一條成為作答說明的一行。
- `--open-book`：開卷考。
- 題號依 `--pick` 的順序重新編號；題幹、答案、評分建議裡的互相引用一起更新；值得考、誘答迷思、驗證保留題庫編號。
- 不加 `--exam`、`--answers` 時只試算，不寫檔。
- 和選題頁的「複製試卷版」「複製解答版」用同一套規則，兩者產生的檔案相同。
