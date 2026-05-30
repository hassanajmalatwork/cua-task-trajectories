# Trajectory 04 - Python script: read a CSV, compute column averages

**Goal:** Write a short Python script that loads a CSV file, computes the
mean of each numeric column, and prints the result. Use only the standard
library.

**Preconditions:**
- Python 3.10 or newer on PATH (`python3 --version`).
- A shell that supports heredocs (bash, zsh). On Windows PowerShell, write
  the file with a text editor instead.
- Current directory is writable.

**Steps:**

1. Confirm the Python version. The script uses `statistics.fmean`, which
   needs 3.8+, but pin to 3.10+ to keep things modern.

   ```bash
   python3 --version
   ```

   - Expected output: `Python 3.10.x` or newer.
   - Verify: anything older - install a newer Python before continuing.

2. Create a small sample CSV to work against. Real data would be larger but
   the shape is the same.

   ```bash
   cat > data.csv <<'EOF'
   name,age,score,latency_ms
   alice,29,87.5,120
   bob,34,91.0,98
   carla,41,76.0,210
   dan,22,82.5,150
   ellie,37,94.5,103
   EOF
   ```

   - Expected output: no output.
   - Verify: `cat data.csv` prints six lines (header + five rows).
     `wc -l data.csv` prints `6 data.csv`.

3. Write the script. It reads the CSV with the standard `csv` module,
   detects which columns are numeric by trying to parse the first data row,
   and averages those columns using `statistics.fmean`.

   ```bash
   cat > averages.py <<'EOF'
   """Compute the mean of every numeric column in a CSV file."""

   import csv
   import statistics
   import sys
   from pathlib import Path


   def is_number(value: str) -> bool:
       try:
           float(value)
       except ValueError:
           return False
       return True


   def numeric_columns(headers, sample_row):
       return [h for h, v in zip(headers, sample_row) if is_number(v)]


   def column_averages(path: Path) -> dict[str, float]:
       with path.open(newline="") as f:
           reader = csv.reader(f)
           headers = next(reader)
           rows = list(reader)

       if not rows:
           raise ValueError(f"{path} has a header but no data rows")

       num_cols = numeric_columns(headers, rows[0])
       if not num_cols:
           raise ValueError(f"{path} has no numeric columns to average")

       col_index = {h: headers.index(h) for h in num_cols}
       buckets = {h: [] for h in num_cols}

       for row in rows:
           for h in num_cols:
               val = row[col_index[h]]
               if is_number(val):
                   buckets[h].append(float(val))

       return {h: statistics.fmean(values) for h, values in buckets.items() if values}


   def main(argv: list[str]) -> int:
       if len(argv) != 2:
           print("usage: python averages.py <csv-file>", file=sys.stderr)
           return 2

       path = Path(argv[1])
       if not path.exists():
           print(f"file not found: {path}", file=sys.stderr)
           return 1

       averages = column_averages(path)
       width = max(len(h) for h in averages)
       for col, mean in averages.items():
           print(f"{col:<{width}}  {mean:.3f}")
       return 0


   if __name__ == "__main__":
       raise SystemExit(main(sys.argv))
   EOF
   ```

   - Expected output: no output.
   - Verify: `wc -l averages.py` prints something around 50. Open the file
     in an editor (or `head -n 5 averages.py`) and confirm it looks right.

4. Syntax-check the script without running it. This catches typos before
   you waste time on a failed execution.

   ```bash
   python3 -m py_compile averages.py && echo "syntax ok"
   ```

   - Expected output: `syntax ok`.
   - Verify: any traceback here means there's a Python syntax error -
     fix it before continuing.

5. Run the script against the sample CSV.

   ```bash
   python3 averages.py data.csv
   ```

   - Expected output:

     ```
     age         32.600
     score       86.300
     latency_ms  136.200
     ```

   - Verify: three rows, aligned by column name, three decimal places. The
     `name` column should be absent because it isn't numeric.

6. Sanity-check one of the numbers by hand to be confident the script is
   actually working, not just printing something.

   ```bash
   awk -F, 'NR>1 {s+=$2} END {print s/(NR-1)}' data.csv
   ```

   - Expected output: `32.6` (the mean of the `age` column).
   - Verify: it matches the `age` row from step 5.

7. (Optional) Try the error paths so you know they work.

   ```bash
   python3 averages.py does_not_exist.csv
   echo "exit: $?"
   ```

   - Expected output: `file not found: does_not_exist.csv` and `exit: 1`.
   - Verify: a non-zero exit code is what scripts that *call* this script
     will rely on.

**Postconditions:**
- `data.csv` exists in the current directory with five sample rows.
- `averages.py` exists and is a working, syntax-clean script.
- Running `python3 averages.py data.csv` prints the per-column means.

**Common failure modes:**
- `ModuleNotFoundError` for anything -> impossible here, the script uses
  only stdlib. If you see one, you're not running the file you think you
  are. Check `pwd` and `ls`.
- `IndexError: list index out of range` -> the CSV has rows with fewer
  columns than the header. Inspect with `awk -F, '{print NF}' data.csv`.
- `statistics.StatisticsError: fmean requires at least one data point` ->
  a numeric column had no parseable values. Open the CSV and check for
  empty cells or junk like `N/A`.
- Output averages look very wrong -> almost always a CSV-quoting issue.
  Try `python3 -c "import csv; print(list(csv.reader(open('data.csv'))))"`
  to see what Python actually parsed.
- Indentation errors after copy/paste -> the heredoc preserves whatever
  whitespace you pasted. Re-paste from a plain-text source, not a chat or
  word processor.
