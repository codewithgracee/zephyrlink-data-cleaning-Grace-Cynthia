# Zephyrlink Customer Data Cleaning & Structural Validation

**Workora Data Analytics — Task 1**

This repository contains the cleaned dataset, reproducible Python cleaning notebook, and documented cleaning log for the Zephyrlink Fibre customer export.

## Files
- `zephyrlink_customers_clean.csv` — Cleaned dataset (4,000 rows, 21 columns)
- `zephyrlink_cleaning.ipynb` — Google Colab / Jupyter notebook with full cleaning & validation code
- `Grace Cynthia_Workora Data Analytics Task 1.pdf` — Cleaning log documenting all issues, missing values, standardisation, and checks

## Row Count Summary
- Raw file: **4,038** rows (18 columns)
- Exact duplicates removed: **30**
- Repeated `CustomerID` extra rows removed: **8**
- Clean file: **4,000** rows (21 columns, including 3 flag columns: `AvgDataFlagged`, `ChurnFlagged`, `MonthlyChargeFilled`)

## Key Validation Highlights
- Unique `CustomerID`: 4,000 / 4,000 (`True`)
- Dates normalised to ISO `YYYY-MM-DD`; 0 invalid dates
- Standardised text categories (41 cities, 21 states, 4 payment methods, 3 contract types)
- All numeric values pass range and billing ratio checks (0.97–1.00)
