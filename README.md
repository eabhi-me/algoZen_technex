# AlgoZen Nifty 500 Trading Strategies

This repository contains a Jupyter Notebook (`nifty500.ipynb`) demonstrating automated algorithmic trading strategies applied to NIFTY 500 stocks. The implementations leverage Python, `backtrader` for the backtesting engine, `yfinance` for historical market data, and `scikit-learn` for machine-learning-based stock selection.

## 🚀 Environment Setup

To run the codes in the notebook, you need the following Python libraries installed:
```bash
pip install backtrader yfinance pandas matplotlib scikit-learn numpy
```

## 📈 Strategies Implemented

The notebook implements two distinct approaches, ranging from a baseline technical strategy to an enhanced machine-learning-driven strategy.

### 1. Baseline Sector Momentum Strategy
This is a trend-following approach that capitalizes on combined individual stock momentum and broader market momentum.

*   **Market Filter:** Ensures trades are only placed during a general market uptrend by checking the Nifty 50 Index (`^NSEI`).
*   **Entry Logic:** Buy when the target stock's closing price is above its 50-day Simple Moving Average (SMA) **AND** the broader Nifty 50 Index is above its 200-day SMA.
*   **Exit Logic:** Sell to close the position when the target stock's closing price drops below its 20-day SMA.
*   **Performance Metrics:** Evaluates CAGR, Sharpe Ratio, Max Drawdown, and Win Rate, alongside an Equity Curve plot.

### 2. Enhanced ML-Driven Momentum Strategy
This strategy improves upon the baseline by introducing dynamic stock selection using Machine Learning, followed by stricter technical entry filters.

*   **ML Stock Ranking (Random Forest):** 
    *   Evaluates a universe of top 20 NIFTY stocks (e.g., RELIANCE, TCS, INFY, HDFCBANK).
    *   Extracts features including 5-day return, 20-day return, price-to-SMA ratios (20 & 50), and 20-day volatility.
    *   Trains a `RandomForestClassifier` to predict the probability of a positive return over the next 5 days.
    *   Selects the stock with the highest predicted probability for trading.
*   **Enhanced Entry Logic:**
    *   Passes the baseline conditions (Stock > 50-day SMA & Nifty > 200-day SMA).
    *   **RSI Filter:** Requires the 14-day RSI to be between 45 and 70 to avoid entering on weak momentum or overbought conditions.
    *   **Volatility Filter:** Requires the Average True Range (ATR) percentage to be `<= 3.5%` to avoid trading highly erratic price swings.
*   **Exit Logic:** Sell when the stock drops below its 20-day SMA.

## 🛠️ Implementation Details
*   **Data Sourcing:** Historical daily OHLCV data is loaded directly from Yahoo Finance (`yfinance`). A helper function ensures data normalization (e.g., converting MultiIndex columns and formatting to lowercase) before feeding it into the backtester.
*   **Backtesting Engine:** The strategies are mapped to `bt.Strategy` classes and executed using the `backtrader.Cerebro` engine.
*   **Position Sizing:** Position size is dynamically calculated using 95% of available cash on each trade to maximize compounding while avoiding margin errors.

## 📊 How to Run
1. Open `nifty500.ipynb` in a Jupyter environment (or VS Code).
2. Run the environment setup cell to install dependencies.
3. Run the cells sequentially to download market data, execute the baseline strategy, generate trade performance metrics, and finally execute the Machine Learning pipeline and enhanced backtest.