# Forecasting CPI and Market Volatility

## Objective

I diagnosed and repaired a CPI forecasting pipeline, modeled stock-market volatility, and compared forecasters using expanding-window backtests.

## Methodology

- I corrected a reversed ADF decision that incorrectly treated CPI levels as stationary.
- I excluded each model’s start-up residuals before applying the Ljung-Box test.
- I added annual seasonality using SARIMA(2,1,1)(1,1,1,12).
- I fitted GARCH(1,1) to daily S&P 500 log returns and calculated volatility persistence and shock half-life.
- I implemented an expanding-window backtest using only past observations for each training window and its MASE scale.
- I included the reusable functions in `src/forecast_evaluation.py`.

## Key Findings

The fitted GARCH model had persistence of 0.9826, implying a variance-shock half-life of approximately 39.5 trading days.

The lab’s reference CPI backtest results are:

| Forecaster | Mean MASE |
|---|---:|
| SARIMA | 0.4719 |
| ARIMA(2,1,1) | 0.6178 |
| Seasonal naive | 1.6324 |

In those reference results, SARIMA beats ARIMA at 8 of 11 forecast origins. However, SARIMA’s Ljung-Box p-values of 0.0144 and 0.0183 still indicate residual dependence.

The comparison has limitations: model orders were selected using the complete series, and October 2025 CPI was interpolated.

## Validation Status

The GARCH section was executed on the fingerprint-verified course data. The backtest function passed both supplied synthetic test cases.

The CPI-dependent cells still require a full Colab run using my FRED key. The CPI figures above are the lab’s reference results and must be checked against that run.

## Files

- `Lab21_Completed.ipynb`: notebook containing the analysis and written answers.
- `src/forecast_evaluation.py`: reusable forecasting and backtesting functions.
- `README.md`: project description and running instructions.

