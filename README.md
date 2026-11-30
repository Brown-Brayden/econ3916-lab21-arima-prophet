# econ3916-lab21-arima-prophet
# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I compared how well ARIMA and Prophet forecast monthly U.S. CPI over a 24-month holdout, and tested whether ARIMA beats a naive forecast when both forecast one month ahead.

## Methodology
- I pulled monthly CPI for all urban consumers (FRED series CPIAUCSL) from January 1990 to July 2026.
- October 2025 had no value, so I filled that one month before modeling.
- I took logs of CPI, so the first difference of the series is roughly the monthly inflation rate.
- I held out the last 24 months as a test set and fit every model on the earlier months only.
- I let auto_arima choose the ARIMA order on the training months. It picked ARIMA(0,1,2), with an AIC of -3821.21.
- I ran Ljung-Box tests on the ARIMA residuals at lags 6, 12, 18 and 24 to check for leftover autocorrelation.
- I fit Prophet on the same training months.
- I made a 24-month forecast with each model and scored both with MASE (mean absolute scaled error). MASE divides a model's forecast MAE by the in-sample MAE of a naive forecast, where the naive forecast for each month is the previous month's value.
- I wrote a function, `expanding_mae()`, that works through the 24 test months one at a time. For each month it refits ARIMA on all data up to that point and forecasts one month ahead. I compared its MAE with the naive forecast's MAE on the same months.
- **Challenge:** I repeated the comparison on the U.S. unemployment rate. I also forced d=0 in auto_arima, and I recomputed the MASE denominator with the 2020 months left out.

## Key Findings
- **ARIMA beat Prophet on the 24-month CPI forecast**, with a MASE of 1.2564 against 1.9529. Both scores are above 1, so over the 24-month horizon both models made larger errors than the average one-month change in the training data. Some of that is expected, because a 24-month forecast runs far past the last observed month while the MASE scale comes from one-step naive errors.
- **The residual checks are mixed.** At lag 6 the Ljung-Box p-value is 0.5803, so I see no sign of leftover autocorrelation at short lags. At lags 12, 18 and 24 the p-values are 0.0034, 0.0013 and 0.0022, all well below the usual significance levels. ARIMA(0,1,2) leaves structure at the yearly lag and beyond. A larger model might capture some of it, but I did not test that here.
- **One month ahead, ARIMA beats the naive forecast.** Refitted before each test month, ARIMA had a one-month-ahead MAE of 0.00140, about half the naive forecast's 0.00283 on the same 24 months. Because the series is in logs, these errors read roughly as proportional errors in the CPI level. So the MASE above 1 for the 24-month forecast comes from comparing a long horizon with a one-month scale, not from ARIMA losing to a random walk.

### Challenge: Unemployment Rate
- auto_arima chose ARIMA(0,1,0) with no intercept, which is a random walk: every forecast month equals the last observed value. Its MASE was 0.6643, the best of the three models.
- When I forced d=0, auto_arima chose ARIMA(2,0,1), with a MASE of 4.0728. Prophet scored 5.3815. Both did far worse than the random walk. A model without differencing pulls its forecasts back toward the long-run average, and that hurt it here.
- **The 2020 months inflate the MASE scale.** The 2020 jump in unemployment makes the average monthly change in the training data larger. With those months included the MASE denominator is 0.1599. Without them it falls to 0.1162, and the random walk's MASE rises from 0.6643 to 0.9143. The random walk still scores below 1, but by a much smaller margin. One unusual period in the training data can make every model's MASE look better than it is.
