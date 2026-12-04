# stock-market-analysis
# Stock Market Analysis Using Python

## Project Overview

This project analyzes historical stock market data using Python and the yfinance library. The analysis includes data collection, visualization, daily return calculations, moving averages, and volatility comparison for multiple stocks.

### Stocks Analyzed

- Apple (AAPL)
- Microsoft (MSFT)
- Tesla (TSLA)

---

## Libraries Used

- yfinance
- pandas
- matplotlib

Install dependencies:

```bash
pip install yfinance pandas matplotlib
```

or

```bash
python -m pip install yfinance pandas matplotlib
```

---

## Objectives

1. Download 2 years of daily stock data.
2. Inspect the dataset using `.head()` and `.info()`.
3. Verify the index is a DatetimeIndex.
4. Plot stock closing prices.
5. Calculate daily percentage returns.
6. Plot a return distribution histogram.
7. Create 20-day and 50-day moving averages.
8. Compare stock volatility using standard deviation.

---

## Python Code

```python
import yfinance as yf
import pandas as pd
import matplotlib.pyplot as plt

tickers = ["AAPL", "MSFT", "TSLA"]

data = yf.download(
    tickers,
    period="2y",
    auto_adjust=True
)

print(data.head())
print(data.info())

print(type(data.index))

close_prices = data["Close"]

plt.figure(figsize=(12,6))

for ticker in tickers:
    plt.plot(close_prices.index,
             close_prices[ticker],
             label=ticker)

plt.title("Closing Prices Over Time")
plt.xlabel("Date")
plt.ylabel("Price (USD)")
plt.legend()
plt.grid(True)
plt.show()

returns = close_prices.pct_change()

plt.figure(figsize=(10,5))
returns["TSLA"].dropna().hist(
    bins=50,
    edgecolor="black"
)

plt.title("Distribution of Daily Returns - TSLA")
plt.xlabel("Daily Return")
plt.ylabel("Frequency")
plt.show()

aapl = close_prices["AAPL"]

ma20 = aapl.rolling(window=20).mean()
ma50 = aapl.rolling(window=50).mean()

plt.figure(figsize=(12,6))

plt.plot(aapl.index, aapl, label="AAPL Close")
plt.plot(ma20.index, ma20, label="20-Day MA")
plt.plot(ma50.index, ma50, label="50-Day MA")

plt.title("AAPL Price with Moving Averages")
plt.xlabel("Date")
plt.ylabel("Price (USD)")
plt.legend()
plt.grid(True)

plt.show()

volatility = returns.std()

volatility_table = pd.DataFrame({
    "Ticker": volatility.index,
    "Volatility": volatility.values
})

volatility_table = volatility_table.sort_values(
    by="Volatility",
    ascending=False
)

print(volatility_table)
```

---

## Analysis

Based on the standard deviation of daily returns, TSLA typically exhibits higher volatility than AAPL and MSFT. The wider distribution of Tesla's daily returns indicates larger day-to-day price movements.

AAPL and MSFT generally show smoother price trends and lower volatility. Moving-average analysis helps identify longer-term trends by reducing short-term fluctuations.

Historical performance does not guarantee future results.

## Disclaimer

**This project is for educational purposes only and does not constitute financial advice.**


