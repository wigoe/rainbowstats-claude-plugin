---
name: rainbowstats-time-series
description: "Use for regressions, structural breaks such as COVID, transfer functions, regime splits, ARIMA forecasts or model discovery on time series (FRED-style data) with the RainbowStats connector."
---

# RainbowStats: time series

Load `rainbowstats-core` first for syntax and reporting rules.

## 1. Check trends and residual dependence
- `REGRESSION(LIST(UNRATE,PAYEMS))` on levels can look fine and mean nothing.
  Check the Durbin-Watson statistic: a value near 0 means severe autocorrelation and
  untrustworthy standard errors.
- Compare economically meaningful transformations. Changes: `DIFF(UNRATE)`. Growth: `LOGDIFF(PAYEMS)*100`.
- Compare R², Durbin-Watson and N across the levels and changes versions, and say why
  they differ.

## 2. Windows and excluded periods
- `SERIES_BETWEEN(series,start,end)` selects a date window. Both ends are inclusive;
  use `YYYYMMDD`.
- Apply `DIFF` or `LOGDIFF` before clipping so the first observation in the window
  has its history.
- A window is one contiguous block. A dummy and interaction retain 2020 observations. Report them as a separate regime test. For actual exclusion, verify the omitted dates and avoid joining lags across the gap.

## 3. Structural shocks (COVID and similar)
- `REGRESSION_COVID(list)` adds one COVID-onset term. Use it only when the sample
  spans March 2020. It does not fix a change in slope.
- To test a changed slope, add a dummy and an interaction:
  ```
  D=DATE_DUMMY(x,20200101,20201231)
  I=x*D
  REGRESSION(LIST(y,x,D,I))
  ```
  The slope inside the window is the x coefficient plus the interaction coefficient.
  The window you choose changes the answer, so state it.
- Compare models with AIC and BIC on the same observations only.

## 4. Lag structure
- `TRANSFER_FUNCTION(y,x)` prewhitens x, fits a model for y, then regresses the
  residuals. It uses the last 500 observations. Cut the sample with `SERIES_BETWEEN`
  to avoid a shock dominating it.
- Inspect the ARIMA tables. Standard errors of 0.0000, or a payroll model that
  differenced twice, mean the prewhitening is unreliable. Say so rather than
  interpreting the lags.
- The beta table lists only the strongest lag terms. A sum of the listed lags is
  approximate.

## 5. Regimes
- `BINARY_SPLIT(y,x)` splits the sample into regimes with different slopes. Regimes
  are chosen to differ, so their t-stats are optimistic. Treat them as descriptive.
- Output can be truncated. Run date windows (`SERIES_BETWEEN`) to see later regimes.

## 6. Forecasts
- `m=SPECTRAL_ARIMA(series,0,24,12)` then `EXTRACT(m,"model")` and `EXTRACT(m,"forecast")`.
  Arguments are period (0 = automatic), maximum candidate models, and horizon.
- A near-unit AR coefficient with a fixed mean produces a forecast that drifts to
  the sample mean. Explain how mean reversion shapes the forecast.
- Uncertainty bands exclude parameter and model-selection uncertainty. Say so.
- One holdout split is not rolling validation.

## 7. Model discovery
- `m=DISCOVER_MODEL(LIST(y,x1,x2,...))` runs genetic search, a random forest and
  OLS, with an untouched chronological test. Observation lags are limited to 0 or 1.
- With one candidate predictor, the search has nothing to choose between. Supply
  several.
- Report validation RMSE and test RMSE against the mean-only baseline. The test
  period may include a shock such as 2020.
- Extracts: `summary`, `genetic_summary`, `selected`, `regression_results`,
  `importance`, `test_rmse`.

## 8. Checklist before you answer
- Sample dates and N, frequency, units, differencing applied.
- Durbin-Watson and whether the transformation fixed it.
- Whether a search chose the model, and if so the held-out result.
- Any gap or break in the series that the command reported.
