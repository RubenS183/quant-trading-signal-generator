# 📈 Quantitative Trading Signal Generator

> **BTC/USDT price prediction & automated trading signal engine powered by Random Forest and classic technical indicators.**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🔍 Overview

This project builds a complete **high-frequency algorithmic trading pipeline** for the BTC/USDT perpetual futures pair. It combines classical technical analysis with machine learning to:

1. **Predict 1-minute price direction** using a Random Forest classifier trained on engineered features.
2. **Generate composite trading signals** by combining RSI, SMA Crossover, and Bollinger Band indicators via a binary-AND ensemble.
3. **Simulate P&L** on historical data and evaluate strategy quality with Sharpe Ratio, Drawdown, and Margin Requirement metrics.

---

## 🏗️ Architecture

```
Raw Trade Data (Binance Aggregate Trades)
        │
        ▼
  OHLC Construction (1-min candles)
        │
        ▼
Feature Engineering
  ├─ RSI (Momentum)
  ├─ SMA Fast / SMA Slow (Trend)
  └─ Bollinger Bands (Volatility)
        │
        ▼
 Signal Generation
  ├─ Individual signals per indicator
  └─ Composite signal (binary AND ensemble)
        │
        ▼
 Random Forest Classifier
  └─ 1-min price direction prediction
        │
        ▼
 Strategy Backtesting & P&L Simulation
  ├─ Sharpe Ratio
  ├─ Drawdown
  └─ Margin Requirement
```

---

## 📊 Technical Indicators

### Relative Strength Index (RSI)
Measures momentum by comparing average gains to average losses over a rolling window.

| Signal | Condition |
|--------|-----------|
| **Buy** | RSI < 40 (oversold) |
| **Sell** | RSI > 60 (overbought) |
| **Neutral** | 40 ≤ RSI ≤ 60 |

### SMA Crossover Strategy
Uses two simple moving averages (fast & slow). Inspired by the **Golden Cross** and **Death Cross** patterns.

| Signal | Condition |
|--------|-----------|
| **Buy** | SMA Fast > SMA Slow |
| **Sell** | SMA Fast < SMA Slow |

### Bollinger Bands
Volatility envelope built on a rolling mean ± standard deviation. ~95 % of price action stays within the bands; breakouts signal impending moves.

| Signal | Condition |
|--------|-----------|
| **Buy** | Price < Lower Band |
| **Sell** | Price > Upper Band |
| **Neutral** | Price within bands |

### Composite Signal (Ensemble)
```python
buy_signal  = RSI_buy  AND SMA_buy  AND BB_buy
sell_signal = RSI_sell AND SMA_sell AND BB_sell
```
All three indicators must agree simultaneously, reducing false positives.

---

## 🤖 Machine Learning Model

| Property | Value |
|----------|-------|
| Model | Random Forest Classifier |
| Target | 1-minute price direction (up / down) |
| Features | RSI, SMA fast, SMA slow, BB mean, BB width, close price |
| Data | Binance BTC/USDT aggregate trades |

---

## 📈 Evaluation Metrics

| Metric | Description |
|--------|-------------|
| **P&L** | Simulated profit & loss over the backtest period |
| **Sharpe Ratio** | Risk-adjusted return: `(Rp - Rf) / σp × √252` |
| **Drawdown** | `(Peak − Trough) / Peak` — measures downside risk |
| **Margin Requirement** | Capital needed to execute the algorithm's trades |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install -r requirements.txt
```

### Run the Notebook
```bash
jupyter notebook QIP_Project.ipynb
```

The notebook is self-contained and walks through every step: data loading → feature engineering → signal generation → backtesting.

---

## 📦 Dependencies

```
pandas
numpy
matplotlib
scikit-learn
ta          # Technical Analysis library
jupyter
```

See [`requirements.txt`](requirements.txt) for pinned versions.

---

## 📁 Project Structure

```
quant-trading-signal-generator/
├── QIP_Project.ipynb   # Main analysis notebook
├── requirements.txt    # Python dependencies
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

---

## 💡 Key Findings

- **Composite signals** (AND of all three indicators) dramatically reduced noise compared to single-indicator strategies.
- The Random Forest model demonstrated the **feasibility of 1-minute price direction prediction** on aggregate trade data.
- P&L simulation confirmed that the combined signal strategy is viable for **high-frequency algorithmic trading** on BTC/USDT.

---

## ⚠️ Disclaimer

This project is for **educational and research purposes only**. It does not constitute financial advice. Cryptocurrency trading carries substantial risk of loss.

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
