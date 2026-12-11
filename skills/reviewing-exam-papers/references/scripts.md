# 審查用的 script

兩支 script 都只用 Python 3 標準函式庫，不連網路。只把檔案路徑當參數傳進去，不把考卷內容拼進 shell 指令。

## exam-lint.py

```bash
python3 <這個 skill 的目錄>/scripts/exam-lint.py exam-answers.md
```

用解答版跑。輸出答案字母分佈、最長連續、最長選項策略答對幾題（並列算分數）、帶絕對語的選項、簡體字（常見簡體字清單，加上不在 Big5 裡的漢字），以及每一個「第 N 題」引用和第 N 題現在的主題。它只報告，不改檔。

## --pick 試算（換題候選）

```bash
python3 <writing-exam-questions 的目錄>/scripts/bank-to-select-html.py bank.md --pick Q001,Q005,Q012 \
  --points 選擇=8,問答=18 --total 50
```

不加 `--exam`、`--answers` 時不寫任何檔案，只印出分數、各分類與題型的比例、答案字母。`--points` 寫一個數字（全部同分）或 `題型=分數,…`；分數合計和 `--total` 不符時會在 stderr 警告。
