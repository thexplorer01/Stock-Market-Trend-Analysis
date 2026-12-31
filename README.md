# Comparing daily returns for four tech stocks

[Open the notebook](stock_trend_analysis.ipynb) to compare AAPL, GOOG, MSFT and AMZN. It downloads a rolling year of prices with yfinance, then uses pandas, Matplotlib and Seaborn to explore three questions.

1. How do closing prices change over the same dates?
2. Which daily returns tend to move together? The heatmap uses percentage changes, so share price alone does not determine the comparison.
3. How quickly do Apple's 20-day and 50-day averages respond to a change?

## Run locally

From the repository root in an activated Python environment with internet access:

```bash
python -m pip install -r requirements.txt notebook
python -m notebook stock_trend_analysis.ipynb
```

Run the cells in order. Check the downloaded date range and missing rows before comparing runs. There is no frozen input file.

## Reading the regression

The final section pairs each Apple close with the next trading day's close. It trains a linear regression on the first 80% of pairs and holds out the last 20% in date order. The printed “accuracy” is R², a regression score. It does not count how often the direction was right.

A useful next check is to compare mean absolute error against simply repeating today's close on the same dates. Record the window and data source with both results.
