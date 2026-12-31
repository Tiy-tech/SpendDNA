# SpendDNA – Week 2 Minor Project

A Python transaction-analytics notebook that cleans a synthetic Indian bank/UPI export, normalises merchant names, assigns spending categories, analyses monthly and hourly patterns, detects anomalies, and assigns spending archetypes.

## Files
- `SpendDNA_Tiyasha_Ghosh.ipynb` — complete notebook with labelled sections and a final reflection.
- `rahul_transactions.csv` — supplied synthetic dataset for Rahul Sharma.

## How to run
1. Download both files into the same folder.
2. Open the notebook in Google Colab or Jupyter.
3. If using Colab, upload `rahul_transactions.csv` to the session (left Files panel).
4. Run **Runtime → Run all**. The notebook reads `rahul_transactions.csv` from the current working folder.
5. Check the printed report and capture a screenshot of the final output if you want to add it to this README or use it in a showcase post.

## Features
1. Transaction parser: mixed date/amount formats, debit/credit standardisation, duplicate removal.
2. Vendor extractor: keyword-based merchant normalisation without regex.
3. Category tagger: category mapping including separate personal transfers and cash withdrawals.
4. Spending overview: credits, debits, net change, savings rate, category/vendor totals.
5. Monthly category trend matrix.
6. Time-of-day spending patterns.
7. Within-category z-score anomaly detection.
8. Spending archetype detection, including a clearly defined invented archetype.
9. Bonus: day-of-week analysis, unmapped-description audit, and NumPy-only three-month forecast.

## Constraints followed
Uses Python fundamentals, NumPy and Pandas. Does not use regex, matplotlib, seaborn, plotly, scikit-learn, scipy, statsmodels, pandas-profiling, external datasets, or transaction-parsing libraries.

## Note on the source data
The notebook reports values calculated from the supplied CSV. If any totals differ from the illustrative target values in the brief, the raw data and parsing output should be checked rather than manually changing the results.

## AI assistance disclosure
AI assistance was used to help draft and review parts of the notebook. The notebook includes an explicit disclosure comment in the first code cell. Review the logic and be prepared to explain it before submission.
