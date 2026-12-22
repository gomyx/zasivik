# vogafin

This tool checks a CSV file for rows that don't match the header row in field count.

You have this problem: your CSV file has inconsistent rows — some have too few or too many columns compared to the header. This breaks imports, scripts, or any downstream process that expects a fixed structure. vogafin finds those mismatched rows so you can fix them.

## Installation

Copy the single file `vogafin.ts` into your project folder. Run it with `npx tsx vogafin.ts` (or `tsx vogafin.ts` if tsx is installed globally). No packages or setup are needed.

## Usage

Run the tool, pointing it at your CSV file:

```shell
npx tsx vogafin.ts data.csv
```

You can adjust the delimiter, header row, and output limit:

```shell
npx tsx vogafin.ts --delimiter ';' --header-row 1 --max-report 20 data.csv
```

## Flags

- `--delimiter CHAR` — use this character to separate fields (default: `,`)
- `--header-row N` — which row to treat as the header (default: `1`, the first line)
- `--max-report N` — stop after reporting this many problem rows (default: `50`)

## Exit codes

- `0` — no rows with wrong field counts were found
- `1` — one or more rows have a different field count than the header
- `4` — the file could not be read (missing file, permission error, etc.)

## Example output

```text
vogafin: mismatched rows in data.csv

Header row (1) has 5 fields.

Problem rows:
  Row 4: 4 fields (expected 5)
  Row 7: 6 fields (expected 5)
  Row 12: 3 fields (expected 5)

Reported 3 of 3 problem rows.
```

## How it works

The tool reads the entire file line by line and splits each line into fields using the delimiter you specified (or the default comma). It counts the fields in the header row and uses that as the expected count for all other rows.

It then compares each row's field count to that expected number. Rows that don't match get added to the problem list. The tool continues until it finishes the file or reaches the `--max-report` limit.

Finally, it prints a summary showing how many problems it found and lists each problem row with its number and actual field count. If it stopped early because of the report limit, it tells you how many problems remain unreported.

The tool does not inspect the actual content of the fields — only field count. This makes it fast and simple, but it won't catch issues like invalid numbers, malformed dates, or extra spaces that don't change the field count.

## FAQ

**What if my CSV has quoted fields with commas inside them?**
The tool splits on the delimiter character only — it doesn't understand CSV quoting rules. If your file uses quotes around values containing commas (like `"Smith, John"`), the tool will treat the comma inside the quotes as a field separator and report false mismatches. For such files, use a proper CSV parser first.

**Can I run this on a very large file (hundreds of MB or more)?**
The tool reads the entire file into memory at once, so it's not ideal for very large files. If the file is too big, you might run into memory errors or slowdowns. For huge files, consider splitting them into smaller chunks or using a streaming CSV validator.

**Why does the tool only report up to 50 problem rows?**
The default limit keeps output readable and prevents printing thousands of lines when a file has many issues. You can raise or remove this limit with `--max-report`. Use `--max-report 0` to report all problems (be prepared for long output if the file is bad).
