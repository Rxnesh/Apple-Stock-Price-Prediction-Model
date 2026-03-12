# Apple Stock Price Prediction Model

A Python-based stock forecasting project that uses historical Apple (AAPL) market data from Yahoo Finance to compare a traditional machine learning baseline against a deep learning TensorFlow/Keras LSTM model.

## Overview

This project explores next-day stock forecasting using technical feature engineering and time-series modeling. Instead of directly predicting the next stock price, the main deep learning model predicts the **next-day return**, which is then converted into a price estimate for visualization.

The project includes:
- Historical AAPL data collection with `yfinance`
- Feature engineering with financial indicators
- A scikit-learn baseline model
- A TensorFlow/Keras LSTM model using 30-day sequences
- Evaluation with RMSE, MAE, directional accuracy, and naive baseline comparison
- Visualizations for historical price trends, training loss, returns, and predicted vs actual prices

## Technologies Used

- Python
- pandas
- numpy
- yfinance
- scikit-learn
- TensorFlow / Keras
- matplotlib

## Data

- **Ticker:** AAPL
- **Source:** Yahoo Finance
- **Date Range:** 2021–2026 (latest available date from Yahoo Finance at runtime)

Downloaded columns:
- Open
- High
- Low
- Close
- Volume

## Feature Engineering

The project uses engineered market features instead of only raw prices. These include:
- Daily returns
- 5-day and 10-day returns
- Moving averages
- Rolling volatility
- RSI (Relative Strength Index)
- Volume change
- Volume moving average features

These features are used to build a richer representation of market behavior before training the models.

## Models

### 1. Baseline Model
A `HistGradientBoostingRegressor` from scikit-learn is used as a traditional machine learning baseline.

### 2. Deep Learning Model
A TensorFlow/Keras LSTM model is trained on **30-day sequences** of engineered features.

Architecture includes:
- LSTM layer (64 units)
- Dropout
- LSTM layer (32 units)
- Dropout
- Dense layer
- Output layer

## Prediction Target

The main model predicts:
- **Apple's next-day stock return**

Then the predicted returns are converted into:
- **Predicted next-day stock prices**

This makes the project more finance-oriented than directly predicting raw prices from the start.

## Evaluation Metrics

The project evaluates performance using:
- RMSE
- MAE
- Directional Accuracy
- Naive Baseline Comparison

Observed result highlights:
- **30-day** time-series sequences
- About **50.9%** directional accuracy
- Test RMSE of roughly **0.0177**

## Key Takeaways

- The LSTM trained successfully on sequential financial features.
- The project showed that visually strong price charts do not always mean the model is outperforming a simple benchmark.
- Predicting returns is a more realistic financial modeling target than predicting raw prices directly.
- The feature-engineered and sequence-based setup is more realistic than a basic price-only tutorial model.

## Visualizations Included

- Historical AAPL closing price chart
- LSTM training vs validation loss
- Actual vs predicted test returns
- Actual vs predicted stock prices
- Baseline comparison notes

## How to Run

1. Clone the repository.
2. Install dependencies:

```bash
pip install pandas numpy matplotlib yfinance scikit-learn tensorflow
```

3. Open the notebook in Jupyter or VS Code.
4. Run the cells in order.

## Resume-Friendly Summary

Built an Apple stock prediction pipeline using Yahoo Finance data, engineering technical indicators such as returns, moving averages, volatility, RSI, and volume-based features across **30-day** time-series windows to model next-day market behavior.

Developed and evaluated a TensorFlow/Keras LSTM alongside a scikit-learn baseline model, achieving about **50.9%** directional accuracy with a test RMSE of roughly **0.0177**, supported by predicted-vs-actual price visualizations and baseline comparison.

## Disclaimer

This project is for educational and portfolio purposes only. It is **not financial advice** and is not intended for real trading or investment decisions.
