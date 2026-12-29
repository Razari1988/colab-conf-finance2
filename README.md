# colab-conf-finance2

Experimental financial forecasting and modeling notebook (`gonbad2.ipynb`) developed in Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Razari1988/colab-conf-finance2/blob/main/gonbad2.ipynb)

## Contents
- `gonbad2.ipynb`: Data retrieval via `yfinance` (e.g., `TSLA` daily data), preprocessing/scaling, cross-validation, and baseline/ML modeling (`scikit-learn`, `LightGBM`).
- `.gitignore`: Ignores untracked local artifacts and temporary files.

## Quick Start
1. Click **Open In Colab** above or open `gonbad2.ipynb` directly in Google Colab.
2. Verify date ranges, ticker symbols, and any local/Drive file paths before running all cells.
3. Install any missing packages in the runtime if needed (e.g., `yfinance`, `lightgbm`, `scikit-learn`).

## Notes
- Raw exported datasets (such as `dataset.csv`) and local credentials are intentionally excluded from version control.
- Results depend on live market data availability and runtime package versions.
