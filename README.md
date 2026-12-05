# Task 01 - Clean Transaction Records (Excel only)

Data Analyst Internship (Swynex) - practice project.
All data is **synthetic / fictional practice data**. Only Microsoft Excel was used (no code).

## Files
| File | What it is |
|---|---|
| `Task01_Clean_Transactions.xlsx` | Main workbook (all sheets below) |
| `retail-sales-raw.csv` | Original input, not changed |
| `clean_transactions.csv` | Clean CSV (483 rows) saved from the Clean_Data sheet |
| `quality_log.csv` | Quality log saved from the Quality_Log sheet |

Sheets: README, Raw_Data, Working, Clean_Data, Quarantined, Duplicates_Removed, Quality_Log, Test_Data, Validation.

## Steps
1. Original data is in `Raw_Data` and is never edited.
2. Data was copied into `Working` and check columns were added with formulas:
   - Duplicate check: all 8 fields joined into one key (`&`), then `COUNTIF` counts repeats. First copy is kept.
   - Category: `PROPER(TRIM(...))` (so `home ` becomes `Home`).
   - Date check: must be a real date in YYYY-MM-DD format (`DATE`, `TEXT`, `IFERROR`).
   - Price check: blank price = "Missing price".
   - Status: Duplicate / Quarantine / Accepted, plus a reason column.
3. Filter the Status column and copy rows (paste as values) to `Clean_Data`, `Quarantined` and `Duplicates_Removed`.
4. Revenue = quantity x unit_price (0 for returned rows).
5. `Quality_Log` counts each step with formulas and checks the totals match.
6. `Clean_Data` was saved as CSV (File > Save As > CSV) to get `clean_transactions.csv`.

## Results
| Item | Rows |
|---|---|
| Raw rows | 525 |
| Exact duplicates removed | 25 |
| Quarantined (10 invalid dates, 8 missing prices, 1 row with both) | 17 |
| **Clean rows** | **483** |
| Check: 483 + 25 + 17 | 525 |

Total revenue of clean non-returned rows: 699,180.

## Validation
8 test cases are on the `Validation` sheet (expected, observed, pass/fail, evidence). The Pass/Fail cells are formulas.
Tests T01-T04 use small synthetic rows on the `Test_Data` sheet (normal case, blank row, bad values, duplicate).
Tests T05-T08 check the real data.

## Assumptions
- Duplicate = all 8 fields the same, first copy kept.
- Bad date or missing price rows are quarantined, not guessed.
- Returned orders stay in the clean data with revenue 0.
- Extra check: quantity is a whole number of 1 or more (no row failed it).

## Limitations
- Real dates of the `invalid-date` rows are unknown, so those rows are left out.
- Missing prices were not filled in.
- COUNTIF is not case sensitive (did not matter here, all duplicates are exact copies).
- The three result sheets are pasted values; if the raw data changes they must be copied again.
- Tested only on this one file.
