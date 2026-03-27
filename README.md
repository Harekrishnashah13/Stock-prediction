# 📈 Stock Price Prediction — Time-Series Forecasting

## Overview
End-to-end time-series forecasting project predicting stock prices using historical financial data. Applies statistical and machine learning models with full data validation and quality checks.

## Problem Statement
Predict future stock closing prices based on historical OHLCV (Open, High, Low, Close, Volume) data. Demonstrates the full analytics workflow from data ingestion through model evaluation.

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Models:** Linear Regression, Random Forest, LSTM (Long Short-Term Memory)
- **Tools:** Jupyter Notebooks, Git

## Project Structure
```
stock-prediction/
├── data/               # Raw and processed datasets
├── notebooks/          # Jupyter notebooks with analysis
├── src/                # Python scripts for pipeline steps
├── requirements.txt    # Dependencies
└── README.md
```

## Key Steps
1. **Data Collection** — Historical stock data ingestion and validation
2. **EDA** — Exploratory data analysis, trend and seasonality decomposition
3. **Feature Engineering** — Moving averages, RSI, lag features
4. **Modelling** — Regression, Random Forest, time-series forecasting
5. **Evaluation** — MAE, RMSE, MAPE metrics with visualisation
6. **Data Quality** — Validation checks and anomaly detection throughout pipeline

## Results
Models evaluated on held-out test set using RMSE and MAE. LSTM outperformed baseline regression on longer forecast horizons.

## How to Run
```bash
git clone https://github.com/Harekrishnashah13/Stock-prediction
cd Stock-prediction
pip install -r requirements.txt
jupyter notebook notebooks/stock_prediction.ipynb
```

## Skills Demonstrated
`time-series forecasting` `data validation` `feature engineering` `SQL` `Python` `data pipelines` `statistical modelling` `EDA` `data quality`
```

Then create a second file called `requirements.txt`:
```
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
scikit-learn>=1.1.0
jupyter>=1.0.0
