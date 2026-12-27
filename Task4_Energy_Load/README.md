# Task 4: Building Energy Load Estimation

## Problem

Estimate a building design's heating load and cooling load from eight design
features.

## Data

[Energy Efficiency, UCI](https://archive.ics.uci.edu/dataset/242/energy+efficiency):
768 simulated building designs (`ENB2012_data.xlsx`).

## Approach

- Data audit and exploratory analysis
- Baselines: mean prediction and linear regression
- Random Forest with hyperparameter tuning
- Separate models compared with one multi-output model
- Separate MAE and RMSE tables, residual plots and permutation importance
- Stress test on unseen building shapes

## Results

See the test tables and summary in `Energy_Load_Estimation.ipynb`.

## Limitations

The data is simulated, not metered. It covers only a few building shapes and
does not include weather or occupancy.

## Libraries

pandas, openpyxl, NumPy, scikit-learn, matplotlib
