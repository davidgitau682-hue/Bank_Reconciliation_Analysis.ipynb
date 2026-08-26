# Bank Reconciliation Analysis

Automated reconciliation between a company's bank statement and general ledger,
built with Python and Pandas. Matches transactions by reference number,
classifies every result, and exports a clean, audit-ready Excel report.

## Business Questions Answered
1. Which transactions appear correctly in both the bank statement and the ledger?
2. Which transactions are missing from one side or the other?
3. Where do the amounts disagree between the two records?
4. Are there duplicate entries on either side that need correcting?

## Results Summary
| Status | Count | % of Total |
|---|---|---|
| Matched | 377 | 89.1% |
| Bank Only (unmatched) | 18 | 4.3% |
| Ledger Only (unmatched) | 15 | 3.5% |
| Amount Mismatch | 13 | 3.1% |

## Files
| File | Description |
|---|---|
| `Bank_Reconciliation_Analysis.ipynb` | Full analysis notebook — cleaning, matching logic, classification, and export |
| `bank_statement.xlsx` | Source data — bank statement transactions |
| `general_ledger.xlsx` | Source data — general ledger entries |
| `Bank_Reconciliation_Results.xlsx` | Output report with 3 sheets: `Reconciliation` (full matched dataset), `Exceptions` (everything needing review), `Summary` (status counts) |

## How the Matching Works
1. Load both records and standardize date formats and amount precision.
2. Flag duplicate reference numbers on each side before matching (data entry errors).
3. Merge the two datasets on transaction **Reference** number.
4. Classify every transaction as Matched, Bank Only, Ledger Only, or Amount Mismatch.
5. Export a 3-sheet Excel workbook: full reconciliation, an exceptions-only view for quick review, and a summary table.

## Key Findings
- 89.1% of transactions reconcile cleanly — a healthy result for a working set of books.
- Unmatched items are mostly timing differences (bank fees not yet booked, cheques not yet cleared) rather than errors.
- 13 transactions have amount mismatches between the bank and ledger — these are flagged individually in the `Exceptions` sheet and need manual review, since they usually indicate a real data entry mistake rather than timing.

## Tools Used
- Python — pandas
- Excel — multi-sheet report export (openpyxl)

## How to Run
```bash
pip install pandas openpyxl
jupyter notebook Bank_Reconciliation_Analysis.ipynb
```
