# Forecasting Next-Week Stock Volatility on the S&P 500

CS1090A Final Project, Group 51: Amalia Andersen, Cole Simon, Ethan Bysfield

## Contents

- `cs1090a_ms4_main_group51.ipynb`: the main notebook, covering data collection, cleaning, EDA, models, results and the AI statement.
- `data/`: the cached raw data the notebook was run on (see below).
- `requirements.txt`: the Python packages the notebook uses.

## How to run

The notebook uses relative paths only (`./data`). `USE_GOOGLE_DRIVE` is set to `False`. We only turned it on for our own Colab runs.

## Data

All data comes from public sources, and no API keys are needed:

- historical S&P 500 membership (fja05680/sp500 on GitHub)
- daily prices from Yahoo Finance (via `yfinance`)
- VIX, 3-month T-bill and 10y-2y spread from FRED
- company financials and earnings-release filings from SEC EDGAR

`data/raw/` holds the files exactly as we downloaded them. When a cached file is present, the notebook reads it and doesn't download it again. This matters because Yahoo revises old prices and drops delisted tickers, so a fresh download would not match our numbers exactly. The notebook rebuilds everything in `data/clean/` and `data/reports/` from `data/raw/`, so those folders are not in the repository.

The only download on every run is the five-stock Yahoo test in section 2a, which needs an internet connection. If a raw file is missing, the notebook downloads it again from the original source.

## Downloading the data again

To rebuild the dataset from the original sources, delete or rename `data/raw/` and run the notebook. Each source is downloaded in its own section (1: S&P 500 membership, 2: Yahoo prices, 8: FRED, 9a and the earnings section: SEC EDGAR) and saved to `data/raw/`. Before running, set `SEC_EMAIL` in section 9a to your own email, since the SEC asks for a contact in the User-Agent. A full download takes a few hours because of the pauses between requests, and the results can differ slightly from ours because Yahoo revises past prices and drops delisted tickers.
