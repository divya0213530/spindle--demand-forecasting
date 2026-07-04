<<<<<<< HEAD
# Spindle Demand Forecasting using GRU

## Overview
This project forecasts spindle demand using a GRU (Gated Recurrent Unit) neural network built with TensorFlow.

## Dataset
- mocked.csv

## Technologies
- Python
- TensorFlow
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Results
The notebook generates:
- Training loss curve
- Forecast plot
=======
# spindle--demand-forecasting

# Spindle Demand Forecasting using GRU

Time-series forecasting of weekly spindle demand in a manufacturing/inventory
setting, using a GRU-based recurrent neural network.

## Overview
- Loads transaction-level data, filters positive quantities, aggregates to weekly demand
- Removes outliers (5th–95th percentile capping) and smooths with a 3-week rolling mean
- Builds 4-week input sequences to predict the next week's demand
- Trains a GRU(64) -> Dropout -> Dense(1) model
- Evaluates with RMSE, forecasts 4 weeks ahead

## Results
- RMSE: ~90.99 (spindles/week)
- RMSE %: ~3.74% of average weekly demand

## Usage
```bash
pip install -r requirements.txt
python spindle_gru_forecasting.py
```

## Files
- `spindle_gru_forecasting.py` — full pipeline (preprocessing, model, evaluation, plots)
- `mocked.csv` — sample transaction dataset
- `forecast_results.png`, `loss_curve.png` — output plots
