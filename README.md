---
title: BikeSharingDemand
emoji: 🚲
colorFrom: green
colorTo: blue
sdk: docker
app_port: 8501
tags:
- streamlit
pinned: false
short_description: App that predicts hourly bike rental demand using XGBoost
license: mit
---

# Bike Sharing Demand Forecast (XGBoost)

This Streamlit app predicts hourly bike rental demand (`count`) using an XGBoost regression model.

## What this app does
- Takes weather + time features as input
- Performs feature engineering from `datetime` (hour, weekday, month, year)
- Creates extra binary features: `frequently`, `weekend`, `windy`, `best_temp`
- Predicts demand using a trained **XGBoostRegressor**
- Converts predictions back from log-scale (`expm1`)
- Clips to non-negative and rounds to integer

## Files in this repo
- `app.py` → Streamlit application
- `xgb_model.pkl` → trained model (required)
- `requirements.txt` → Python dependencies

## Input format for batch predictions
Upload a CSV with these columns:

`datetime, season, holiday, workingday, weather, temp, atemp, humidity, windspeed`

Example datetime format:
- `2011-01-20 00:00:00`

## How to run locally
```bash
pip install -r requirements.txt
streamlit run app.py