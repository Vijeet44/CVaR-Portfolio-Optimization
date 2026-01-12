# QMIM Project – CVaR / KDE Portfolio Backtest

This repository contains a Jupyter notebook that replicates my QMIM project:
- Download daily prices for 5 ETFs (VOO, TLT, LQD, IAU, VNQ) with `yfinance`.
- Estimate non-parametric return distributions with Gaussian KDE using multiple bandwidth rules (Silverman, Scott, LOO, custom complexity).
- Compute rolling CVaR for each asset.
- Backtest:
  - a CVaR-only portfolio,
  - a CVaR + Signals + Regime portfolio,
  - and a Markowitz Min-Variance benchmark.
- Produce visualization figures (rolling CVaR, portfolio weights, 4-panel summary plots, etc.).

All code lives in a single Jupyter Notebook (`QMIM_Project_Final.ipynb`, or similarly named).

---

## 1. Prerequisites

- Python 3.9 or later
- `pip` (comes with most Python installs)
- A working internet connection (needed for `yfinance` to download ETF prices)
- Packages in `requirements.txt`.

Optional but recommended:
- `virtualenv` or `conda` for an isolated environment.

## 2. How to run

- Make sure you have the necessary libraries installed with the given version from `requirements.txt`. Else, install it.
- Go to the Python Notebook `QMIM_Project_Final.ipynb` (Can use Jupyter or Google Colab)
- Click on `Kernal` --> `Restart & Run all` (at the top)