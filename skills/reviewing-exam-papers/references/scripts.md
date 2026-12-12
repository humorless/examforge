# 審查用的 script

兩支 script 都只用 Python 3 標準函式庫，不連網路。只把檔案路徑當參數傳進去，不把考卷內容拼進 shell 指令。

## exam-lint.py

```bash
python3 <這個 skill 的目錄>/scripts/exam-lint.py exam-answers.md
```

用解答版跑。輸出答案字母分佈、最長連續、最長選項策略答對幾題（並列算分數）、帶絕對語的選項、簡體字（常見簡體字清單，加上不在 Big5 裡的漢字）、每一個「第 N 題」引用和第 N 題現在的主題，以及「洩答候選」：一題答案裡的程式片段（預設 8 字以上，`--min-leak` 可改）或正解選項的文字，原樣（不計空白）出現在別題或同一題印出的題面。印在三分之一以上題目裡的片段另列一段，多半是每題都印的定義。它只報告，不改檔。

選項放在程式碼區塊裡、一行一個 `(A) …` 也讀得到。讀不到任何題目（題頭不是 `**N.**（P 分）`）時，報告會明寫「沒有讀到任何題目」，exit status 是 3。

查整個題庫的洩答：先用 `--pick` 把全部題號組成解答版，再對它跑 lint：

```bash
python3 <writing-exam-questions 的目錄>/scripts/bank-to-select-html.py bank.md --pick Q001,Q002,…,Q015 \
  --points 10 --total 150 --exam /暫存資料夾/exam.md --answers /暫存資料夾/exam-answers.md
python3 <這個 skill 的目錄>/scripts/exam-lint.py /暫存資料夾/exam-answers.md
```

## --pick 試算（換題候選）

```bash
python3 <writing-exam-questions 的目錄>/scripts/bank-to-select-html.py bank.md --pick Q001,Q005,Q012 \
  --points 選擇=8,問答=18 --total 50
```

不加 `--exam`、`--answers` 時不寫任何檔案，只印出分數、各分類與題型的比例、答案字母。`--points` 寫一個數字（全部同分）或 `題型=分數,…`；分數合計和 `--total` 不符時會在 stderr 警告。
