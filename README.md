# Lenovo and Geely stock analysis (pandas)

Two Jupyter notebooks (2020) that look at the share price history of Lenovo and Geely, downloaded from Yahoo Finance, to compare performance before and after their M&A deals.

## Notebooks

- `Geely and lenovo.ipynb`: downloads daily prices for both companies from 2000 to May 2019, prints summary statistics and plots the closing prices together (HK$).
- `Geely stock performance before and after the M&A deal-20200503.ipynb`: the same for Geely alone, from 2005 to May 2020.

## Tech stack

Python, pandas, pandas-datareader, yfinance, matplotlib, Jupyter.

## Running

```bash
pip install pandas pandas-datareader yfinance matplotlib jupyter
jupyter notebook
```

The notebooks use `yf.pdr_override()`, which newer versions of yfinance no longer provide, so they may need small changes to run today.
