# Freight Rate Forecasting

Forecasting future freight rates from historical shipment data using time-based validation and model comparison.

## Problem
Predict December freight rates using pickup/delivery lane, distance, weight, equipment type, date, and market index.

## Data Challenges
- ~48,000 messy shipment records
- Invalid and negative weight values
- Missing weight and market_index values
- Outliers in freight rate
- 64 pickup cities and 64 delivery cities
- Market index unavailable for the future prediction period

## Approach
- Cleaned invalid weights, handled missing values, and checked duplicates and outliers
- Engineered lane, distance, equipment, and date/seasonality features
- Checked for leakage in quote-related features
- Used time-based train/validation split instead of random split, because the task is forecasting future dates
- Compared multiple models using RMSE
- Selected MA(1,12,6,44) as the best-performing model
- Generated validation predictions and December forecasts, handling the missing future market index

## Results
- Best model selected by lowest validation RMSE
- Outputs: validation_predictions.csv and December predictions

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib

## Note
Dataset is not included due to confidentiality. Code demonstrates the full cleaning, feature engineering, validation, and forecasting pipeline.
