# E-Commerce Data Cleaning Project

## Overview
This notebook performs data cleaning on a raw e-commerce orders dataset
and exports a cleaned version ready for analysis and visualization.

## Dataset
- **Source:** `Dataset for Data Analytics(1).xlsx`
- **Tool:** Microsoft Excel / pandas

## What This Notebook Does
| Step | Action |
|------|--------|
| 1 | Load raw dataset from Excel |
| 2 | Fill missing `CouponCode` values with `'NONE'` |
| 3 | Remove duplicate rows |
| 4 | Standardize `Date` column to `DD-MM-YY` format |
| 5 | Round `UnitPrice` to 2 decimal places |
| 6 | Round `TotalPrice` to 2 decimal places |
| 7 | Export cleaned data to `cleaned_dataset.xlsx` |

## Output
- `cleaned_dataset.xlsx` — cleaned, analysis-ready dataset

## Libraries Used
- `pandas` — data manipulation
- `matplotlib` — visualization (imported for downstream use)
- `seaborn` — visualization (imported for downstream use)

## How to Run
1. Place the raw Excel file in the same directory
2. Update the file path in cell 2 if needed
3. Run all cells top to bottom
