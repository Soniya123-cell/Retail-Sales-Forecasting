# Retail-Sales-Forecasting
Monthly retail sales forecasting in Python using time-series transformation, ADF testing, AIC/BIC selection, and SARIMA

Time-series analysis and forecasting of monthly retail sales built in Python on Google Colab. I started this project to work through the full end-to-end process of turning raw transaction records into a stationary series, testing seasonal patterns, fitting SARIMA models, and checking how well the forecast holds up against a simple baseline. The dataset consisted of 5699 rows and 3 columns-'Order Date', 'Sales', 'Profit'.

## What This Project Does

- Aggregates raw transaction data ('5,699' daily transactions) into a regular '48' month retail sales time series.
- Explores trend, seasonality, and noise using seasonal decomposition and visual diagnostics.
- Stabilizes variance and achieves stationarity using log / Box-Cox transformations, differencing, and Augmented Dickey-Fuller (ADF) tests ('p < 0.001').
- Compares candidate SARIMA specifications using diagnostic checks and information criteria (AIC / BIC).
- Evaluates out-of-sample forecast accuracy on a hold-out window using RMSE and MAPE against a seasonal-naive baseline ('42%' RMSE reduction from '19.2K' to '11.2K', and MAPE reduced from '22.8%' to '18.4%').

## Tech Stack, Libraries & Environment

- Language & Platform: Python, Google Colab
- Data Manipulation & Numerical Computing: pandas, numpy
- Time-Series & Statistical Modeling: statsmodels (seasonal decomposition, ADF stationarity testing, SARIMA, AIC/BIC)
- Metrics & Evaluation: 'scikit-learn' (RMSE / error evaluation alongside custom MAPE calculation)
- Visualization: matplotlib, seaborn
  
## Dataset Note

The raw dataset file is not uploaded directly to this repository. The notebook expects retail transaction/sales records aggregated to a monthly series ('48' monthly observations derived from '5,699' daily transactions). If you open the notebook in Colab, upload or point the data-loading cell to your dataset file with the expected date and sales columns. The dataset consisted of 5699 rows and 3 columns-'Order Date', 'Sales', 'Profit'

## How to Run

1. Open the '.ipynb' notebook in **Google Colab** (or Jupyter).
2. Make sure the required libraries ('pandas', 'numpy', 'statsmodels', 'scikit-learn', 'matplotlib', 'seaborn') are available.
3. Provide the dataset in the data-loading step and run the cells sequentially from top to bottom.
   
## Results

Key Results: Improved stationarity (ADF $p < 0.001$) and reduced forecast RMSE by 42% (19.2K to 11.2K) and MAPE (22.8% to 18.4%) vs. a seasonal-naive baseline on a hold-out window.
