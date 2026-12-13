# Sweet Lift Taxi: Hourly Demand Forecasting

## Problem
Forecast the number of airport taxi orders for the next hour so the company can attract more drivers at peak times. Requirement: RMSE ≤ 48 on the test set.

## Data
Taxi orders every 10 minutes from March to August 2018, resampled to hourly totals.

## Approach
1. Trend and seasonality analysis of the hourly series.
2. Features built without leakage: calendar features, lags 1–24 and a shifted rolling mean.
3. Chronological split (last 10% as test) and model selection with time-series cross-validation.

## Results

| Metric | Value |
|---|---|
| Model | LightGBM |
| Test RMSE | 41.0 |
| Naive forecast RMSE | 57.3 |
| Requirement (≤ 48) | Met |

## Notebook
[`taxi_demand_forecasting.ipynb`](taxi_demand_forecasting.ipynb)

## How to run
The notebook loads its data directly from [ZarRomM/Datasets](https://github.com/ZarRomM/Datasets), so it runs as is:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn lightgbm catboost statsmodels
jupyter notebook taxi_demand_forecasting.ipynb
```

## Tech stack
Python · pandas · LightGBM · statsmodels · time series

---
Author: **Mauricio Zárate Romero** · [LinkedIn](https://www.linkedin.com/in/mzarom) · [GitHub](https://github.com/ZarRomM)
