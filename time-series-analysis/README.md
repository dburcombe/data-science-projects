# Book Sales Forecasting with Time Series Analysis

## Business Problem
Publishers need accurate demand forecasts to make informed investment decisions
about future publications. This project applies statistical, machine learning, and
hybrid time series models to 12 years of UK sales data (2012–2024) for two
well-known books — The Very Hungry Caterpillar and The Alchemist — sourced from
Nielsen BookScan.

## Methods Used
- Auto-ARIMA, SARIMA (statistical), XGBoost, LSTM (machine learning),
  and SARIMA + LSTM hybrid models (sequential and parallel configurations)
- Hyperparameter tuning on Auto-ARIMA, XGBoost and LSTM models
- Sequential train/test splits to preserve temporal order and prevent data leakage
- Models evaluated at both weekly (32-week horizon) and monthly (8-month horizon) frequency
- Forecast accuracy measured using MAE and MAPE

## Technologies Used
- Python, pandas, statsmodels, pmdarima, XGBoost, TensorFlow/Keras, matplotlib

## Results Achieved
- XGBoost produced the most accurate forecasts for both books (lowest MAPE)
- Sequential SARIMA + LSTM outperformed standalone LSTM but not XGBoost
- Parallel hybrid configuration underperformed all standalone models,
  suggesting added complexity introduced overfitting
- Weekly frequency outperformed monthly, likely due to monthly resampling
  removing essential structure from a relatively small dataset
- The Very Hungry Caterpillar was consistently easier to forecast than
  The Alchemist, reflecting its more stable long-term sales trend