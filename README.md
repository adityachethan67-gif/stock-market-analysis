# 📈 Stock Market Analysis Using Python

## Project Overview

This project analyzes historical stock market data for Apple (AAPL), Microsoft (MSFT), and Tesla (TSLA) using Python, Pandas, Matplotlib, and yFinance.

---

# Week 1: Exploratory Data Analysis

## Tasks Completed

✅ Downloaded 2 years of historical stock data using yFinance

✅ Inspected the dataset using `.head()` and `.info()`

✅ Verified the index as a `DatetimeIndex`

✅ Visualized closing prices for AAPL, MSFT, and TSLA

✅ Calculated daily percentage returns

✅ Created a histogram of Tesla daily returns

✅ Calculated 20-day and 50-day moving averages

✅ Compared stock volatility using standard deviation

## Key Findings

- TSLA showed the highest volatility among the selected stocks.
- AAPL and MSFT demonstrated relatively stable price movements.
- Moving averages helped identify longer-term trends by smoothing short-term fluctuations.

---

# Week 2: Feature Engineering & Signal Analysis

## Tasks Completed

✅ Checked for missing trading days and documented handling decisions

✅ Created an `add_features()` function

✅ Added:
- `return_1d`
- `ma_20`
- `ma_50`
- `lag_1`

✅ Generated moving-average crossover signals

✅ Created:
- Bullish Signal (1)
- Bearish Signal (-1)

✅ Counted bullish and bearish signals for each stock

✅ Visualized crossover signals on price charts

✅ Exported engineered datasets to CSV files

## Key Findings

- Moving-average crossovers successfully identified potential trend changes.
- Signal visualizations confirmed accurate crossover detection.
- Feature-engineered datasets are ready for future machine learning and forecasting projects.

---

## Technologies Used

- Python
- Pandas
- Matplotlib
- NumPy
- yFinance
- Jupyter Notebook

---

## Files Included

```text
Stock_Market_Analysis.ipynb
README.md
requirements.txt
data/
├── AAPL_features.csv
├── MSFT_features.csv
└── TSLA_features.csv
```

---

## Disclaimer

This project is for educational purposes only and does not constitute financial advice.
