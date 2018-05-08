## 1.Types of Stationary Time Series
- Stationary Process: A process that generates a stationary series of observations.
- Stationary Model: A model that describes a stationary series of observations.
- Trend Stationary: A time series that does not exhibit a trend.
- Seasonal Stationary: A time series that does not exhibit seasonality.
- Strictly Stationary: A mathematical definition of a stationary process, specifically that the joint distribution of observations is invariant to time shift.

## 2. Checks for Stationarity

### 2.1 Summary Statistics
- We can split your time series into two (or more) partitions and compare the mean and variance of each group. If they differ and the difference is statistically significant, the time series is likely non-stationary.
- Gaussian-like or Uniform-like distribution of values.

### 2.2 Augmented Dickey-Fuller test
- Null Hypothesis (H0): If accepted, it suggests the time series has a unit root, meaning it is non-stationary. It has some time dependent structure.
- Alternate Hypothesis (H1): The null hypothesis is rejected; it suggests the time series does not have a unit root, meaning it is stationary. It does not have time-dependent structure.

- A p-value below a threshold (such as 5% or 1%) suggests we reject the null hypothesis (stationary)
- p-value > 0.05: Accept the null hypothesis (H0), the data has a unit root and is non-stationary.
```
from statsmodels.tsa.stattools import adfuller
result = adfuller(ts.values)
p_value = result[1]
```