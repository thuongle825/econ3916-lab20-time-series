# econ3916-lab20-time-series
# Decomposing Economic Time Series

## Objective
I broke U.S. retail sales and real GDP into their trend, seasonal and residual parts, tested GDP for stationarity, and looked for structural breaks in GDP growth and in Boston home price growth.

## Methodology
- Pulled two FRED series with `fredapi`: U.S. retail sales, not seasonally adjusted (RSXFSN, [YOUR VALUE] months from January 2000), and quarterly real GDP (GDPC1, from 1990).
- Plotted retail sales and saw that the seasonal swings grow as sales rise, so I used a multiplicative decomposition.
- Ran a classical multiplicative decomposition of retail sales with `seasonal_decompose` (period 12).
- Ran STL on the log of retail sales with `robust=True`, so outliers get less weight, and compared its residual standard deviation with the classical one.
- Tested GDP for stationarity with the ADF and KPSS tests and read the result from the 2×2 decision table at the 5% level, first in levels and then after first-differencing.
- Ran the PELT algorithm (`ruptures`, `rbf` cost model, penalty 1) on quarterly GDP growth in percent to find structural breaks, and compared the number of breaks at penalties 0.5, 1 and 2.
- Finished a function, `seasonal_index()`, that rebuilds the classical seasonal factors with pandas: a centred 12-month moving average for the trend, the series divided by its trend, the mean ratio for each calendar month, and a rescaling so the twelve factors average 1.
- Bonus: pulled the Boston Case-Shiller home price index (not seasonally adjusted) from FRED, ran STL on its log, and ran PELT on its monthly growth in percent.

## Key Findings
- **Seasonality:** December had the highest seasonal factor, 1.1465 (about 15% above trend), from holiday shopping. February was the lowest at 0.8885 (about 11% below trend).
- **Classical vs STL:** STL's residual standard deviation was [YOUR VALUE], against [YOUR VALUE] for classical. With outliers downweighted, STL keeps one-time shocks like COVID-19 and 2008–2009 in the residual instead of letting them bend the trend. STL also showed the seasonal pattern changing over time, which classical decomposition cannot do.
- **Stationarity:** In levels, the 2×2 table said GDP is non-stationary (ADF failed to reject, KPSS rejected). After first-differencing, it said stationary (ADF rejected, KPSS failed to reject), so GDP is I(1).
- **Structural breaks in GDP:** PELT found four breaks: 1991-04-01, 2000-01-01, 2020-01-01 and 2021-04-01. These line up with the end of the early-1990s recession, the end of the 1990s expansion, and the start and end of the COVID-19 period. The penalty mattered a lot: penalty 0.5 gave 14 breaks, penalty 2 gave none.
- **Changing December peak:** With `seasonal_index()`, December's factor was 1.1637 in 2000–2009 and 1.1274 in 2015–2024. The holiday spike is still the largest seasonal effect, but it has become smaller relative to the rest of the year.
- **Bonus, Boston home prices:** STL on the log of the index showed a small seasonal pattern, with prices about 2% above trend at the spring and summer peak and 2–3% below in
