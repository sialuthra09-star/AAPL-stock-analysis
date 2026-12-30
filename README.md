# AAPL Quantitative Risk Analysis and Hedging Framework

Sia Luthra · Python · Data: 26 Aug 2024 to 21 Aug 2026 (499 trading days)

## Overview

This project measures the market risk of a $100,000 position in Apple Inc. (AAPL) using two years of daily price data. It covers the full risk workflow: analysing how the stock's returns behave, modelling volatility, estimating potential losses with Value at Risk (VaR) and Expected Shortfall (ES), testing those estimates on out-of-sample data, stress-testing the position against the worst observed days, and evaluating option-based hedging.

The project is an analytical exercise. It does not forecast Apple's share price and is not investment advice.

## Data

Daily adjusted prices for AAPL were downloaded from Yahoo Finance using `yfinance` for fixed dates (26 August 2024 to 21 August 2026), so every result in this document can be reproduced. Daily log returns were calculated from closing prices.

## Repository Structure

| Order | File | Purpose | Output |
|---|---|---|---|
| 1 | `data collection.py` | Downloads daily AAPL prices | `data/aapl_historical.csv` |
| 2 | `log return analysis.py` | Calculates log returns and their statistical properties | `return_distribution.png` |
| 3 | `gbm sde.py` | Simulates future price paths with Geometric Brownian Motion | `gbm_paths.png` |
| 4 | `garch volatility.py` | Models time-varying volatility with GARCH(1,1) | `garch_volatility.png` |
| 5 | `monte carlo risk.py` | Estimates one-day VaR and Expected Shortfall by simulation | `monte_carlo_var.png` |
| 6 | `Var Backsetting.py` | Backtests historical VaR on out-of-sample data | printed results |
| 7 | `Kupiec Var backset.py` | Tests the backtest result statistically (Kupiec test) | printed results |
| 8 | `historical stress testing.py` | Applies the five worst historical days to the position | printed results |
| 9 | `black scholes.py` | Prices European options with Black–Scholes | `black_scholes_sensitivity.png` |
| 10 | `monte carlo option.py` | Prices the same options by Monte Carlo simulation | `monte_carlo_option_pricing.png` |
| 11 | `option greeks.py` | Calculates the option Greeks across strikes and maturities | `option_greeks.png` |
| 12 | `Protective Put Hedge Case Study.py` | Compares a stock position with and without a protective put | printed results |

## Methodology and Results

### 1. Return Distribution

Most standard risk models assume returns follow a normal distribution. This step tests that assumption for Apple.

![AAPL daily log return distribution and normality checks](return_distribution.png)

The top-left panel shows daily returns over time, with the largest moves concentrated in April 2025. The histogram (top right) compares actual returns with a fitted normal curve: the data has a sharper peak and heavier tails. The Q-Q plot (bottom left) confirms this, with points moving away from the straight line at both ends. The 30-day rolling volatility (bottom right) rises sharply in spring 2025 before settling.

| Metric | Value |
|---|---|
| Mean daily log return | 0.064% |
| Daily volatility | 1.81% (28.8% annualised) |
| Skewness | 0.27 |
| Excess kurtosis | 10.23 |
| Worst day | −9.70% (3 April 2025) |
| Best day | +14.26% (9 April 2025) |
| Historical 95% one-day VaR | 2.77% (≈ $2,729 on $100,000) |
| Historical 99% one-day VaR | 5.11% (≈ $4,982 on $100,000) |
| Normality test (D'Agostino–Pearson) p-value | < 0.001 |

Normality is clearly rejected. The excess kurtosis of 10.2 means extreme days occur far more often than a normal distribution predicts: six days moved by more than three standard deviations, against about one expected. The largest fall and the largest gain came within a week of each other, around the US tariff announcements of April 2025.

### 2. Price Simulation (Geometric Brownian Motion)

Geometric Brownian Motion (GBM) models the price as a trend plus random daily shocks. 1,000 one-year paths were simulated from the latest price, using the annualised drift and volatility estimated from the data.

![GBM simulated price paths for AAPL](gbm_paths.png)

The chart shows 50 of the simulated paths, the mean path with a 95% band, the distribution of prices after one year, and the 10th, 50th and 90th percentile paths. The right-skewed terminal distribution is typical of GBM, as prices cannot fall below zero.

| Parameter | Value |
|---|---|
| Starting price | $309.12 |
| Annualised drift | 15.89% |
| Annualised volatility | 28.76% |
| Simulated price after one year (10th / 50th / 90th percentile) | $249.83 / $364.30 / $522.10 |
| Paths ending below the starting price | 29.7% |

GBM assumes normally distributed returns, which Section 1 rejects, so these paths illustrate the range of outcomes rather than forecast them.

### 3. Volatility Modelling (GARCH(1,1))

A GARCH(1,1) model estimates each day's volatility from the previous day's return shock and the previous day's volatility. It tests whether volatility is constant or clusters over time. The model is fitted on returns in percent, as raw daily returns are too small for the optimiser to estimate reliably.

![GARCH(1,1) conditional volatility and residual diagnostics](garch_volatility.png)

Estimated daily volatility peaks at 5.4% around 10 April 2025, roughly three times its average of 1.7%, and then decays gradually. The volatility bands (middle left) widen in turbulent periods and narrow in calm ones. The standardised residuals in the bottom row are closer to normal than raw returns but still show some extreme values.

| Parameter | Estimate | p-value |
|---|---|---|
| Mean (μ) | 0.070% per day | 0.33 |
| Omega (ω) | 0.1469 | 0.11 |
| Alpha (α₁) | 0.0810 | 0.005 |
| Beta (β₁) | 0.8744 | < 0.001 |
| Persistence (α + β) | 0.955 | |
| Half-life of a volatility shock | ≈ 15 trading days | |
| Long-run volatility | 1.81% daily (28.8% annualised) | |

Both α and β are significant, and persistence of 0.955 means volatility shocks fade slowly: half of a spike remains after about three weeks. The mean is not significant, so the model is useful for measuring risk rather than predicting the direction of returns. The long-run volatility implied by the model matches the sample volatility.

### 4. Value at Risk and Expected Shortfall

VaR is the loss that should not be exceeded on a given share of days; a 99% one-day VaR should be exceeded on about one day in 100. Expected Shortfall is the average loss on the days beyond the VaR. Both were estimated for a $100,000 position from 10,000 simulated days, using the sample mean and volatility under a normal distribution, and compared with Apple's historical returns.

![Monte Carlo VaR and Expected Shortfall for a $100,000 position](monte_carlo_var.png)

The panels show the simulated loss distribution with the 95% and 99% VaR marked, the distribution of portfolio values after one day, the cumulative loss distribution, and the 95% VaR over 1, 5, 10 and 21 trading days. VaR grows roughly with the square root of the horizon.

| One-day measure ($100,000) | Monte Carlo (normal) | Historical |
|---|---|---|
| 95% VaR | $2,891.61 | $2,729 |
| 99% VaR | $4,055.65 | $4,982 |
| 95% Expected Shortfall | $3,626.34 | |
| 99% Expected Shortfall | $4,705.85 | |

The normal model slightly overstates risk at 95% but understates it at 99%, where the historical estimate is about 19% higher. This pattern is characteristic of fat-tailed returns: more quiet days and more extreme days than a normal distribution allows.

### 5. VaR Backtesting

The sample was split into a 397-day estimation period and a 100-day test period. The 95% historical VaR from the estimation period was compared with actual returns in the test period, counting each day the loss exceeded the VaR as a breach. The Kupiec proportion-of-failures test checks whether the number of breaches is consistent with the expected 5%.

| Metric | Value |
|---|---|
| Estimation / test period | 397 / 100 days |
| 95% historical VaR (estimation period) | −2.96% |
| Expected breaches | 5 |
| Actual breaches | 3 (3.0%) |
| Kupiec LR statistic | 0.977 |
| Kupiec p-value | 0.323 |

With a p-value of 0.32, there is no statistical evidence that the VaR was miscalibrated. Given the short test window, the result supports the estimate but cannot confirm it.

### 6. Historical Stress Testing

The five worst daily returns in the sample were applied to the $100,000 position.

| Scenario | Daily return | Loss | Remaining value |
|---|---|---|---|
| 1 (3 April 2025) | −9.70% | $9,245.62 | $90,754.38 |
| 2 | −7.64% | $7,353.86 | $92,646.14 |
| 3 | −7.57% | $7,288.73 | $92,711.27 |
| 4 | −6.31% | $6,117.78 | $93,882.22 |
| 5 | −5.13% | $4,998.19 | $95,001.81 |

All five losses exceed the 99% VaR from both methods. The worst day's loss is 2.3 times the normal-model 99% VaR, which shows why stress tests are used alongside VaR.

### 7. Option Pricing

European call and put options were priced with the Black–Scholes formula and with a 100,000-path Monte Carlo simulation. The inputs are illustrative: stock price $175, strike $180, three months to expiry, 5% risk-free rate and 25% volatility.

![Black-Scholes option prices across strikes and maturities](black_scholes_sensitivity.png)

Call prices fall and put prices rise as the strike increases. Time value is highest when the strike is close to the stock price, and both options gain value with longer maturity and higher volatility.

![Monte Carlo option pricing and convergence to Black-Scholes](monte_carlo_option_pricing.png)

The simulation panels show the distribution of terminal stock prices and option payoffs, and how the Monte Carlo price and its standard error converge as the number of simulations grows.

| Option | Black–Scholes | Monte Carlo | 95% confidence interval | Probability in the money |
|---|---|---|---|---|
| Call | $7.48 | $7.4973 (SE $0.0406) | $7.4177 – $7.5769 | 42.5% |
| Put | $10.24 | $10.2378 (SE $0.0406) | $10.1583 – $10.3174 | 57.5% |

The two methods agree within a few cents, validating the simulation against the analytical solution.

### 8. Option Greeks

The Greeks measure how an option's value responds to changes in the stock price (Delta, Gamma), volatility (Vega), time (Theta) and interest rates (Rho).

| Greek | Call | Put |
|---|---|---|
| Delta | 0.4749 | −0.5251 |
| Gamma | 0.0182 | 0.0182 |
| Vega (per 1% volatility) | 0.3484 | 0.3484 |
| Theta (per day) | −0.0581 | −0.0337 |
| Rho (per 1% rate) | 0.1891 | −0.2553 |

![Option Greeks across strikes and time to expiry](option_greeks.png)

Gamma and Vega peak near the current stock price, where the option is most sensitive, and are identical for calls and puts. Theta is negative throughout, reflecting the daily loss of time value, and Vega increases with time to expiry.

### 9. Protective Put Case Study

A position of 100 shares bought at $175 ($17,500) was combined with a put at a $180 strike, costing $10.24 per share ($1,023.78 in total). Profit and loss at expiry was compared with and without the put.

| Price at expiry | Unhedged P&L | Put payoff | Hedged P&L |
|---|---|---|---|
| $140 | −$3,500 | $4,000 | −$523.78 |
| $150 | −$2,500 | $3,000 | −$523.78 |
| $160 | −$1,500 | $2,000 | −$523.78 |
| $170 | −$500 | $1,000 | −$523.78 |
| $175 | $0 | $500 | −$523.78 |
| $180 | $500 | $0 | −$523.78 |
| $190 | $1,500 | $0 | +$476.22 |
| $200 | $2,500 | $0 | +$1,476.22 |

The put caps the maximum loss at $523.78 regardless of how far the price falls, at the cost of a lower gain when the price rises. Because the strike is above the purchase price, the put is in the money at inception, so this is an illustration of the cost-versus-protection trade-off rather than a typical hedge.

## Key Findings

1. **Apple's returns are strongly non-normal.** Excess kurtosis of 10.2 and a decisive rejection of normality show that extreme daily moves occur far more often than standard models assume.
2. **Normal-based VaR understates tail risk.** At the 99% level, the normal model's one-day VaR ($4,056) is about 19% below the historical estimate ($4,982), and the worst observed loss ($9,246) is 2.3 times the model's estimate.
3. **Volatility clusters and persists.** GARCH persistence of 0.955 implies that a volatility shock takes about 15 trading days to halve, so periods of high risk tend to last for weeks.
4. **The historical VaR held up out of sample.** It produced 3 breaches against 5 expected in 100 test days, and the Kupiec test did not reject it (p = 0.32).
5. **Options can cap downside risk at a known cost.** In the case study, a protective put limited the maximum loss to $524 in exchange for a $1,024 premium.

## Conclusion

The central result is that risk measures built on the normal distribution understate the losses Apple can suffer on its worst days. A risk manager relying only on a normal-based VaR would hold too little capital against extreme moves such as April 2025. The analysis supports using historical or fat-tailed models, combining VaR with stress testing, and recognising that volatility persists after a shock. The options work shows how that tail risk can be reduced, and what the protection costs.

## Limitations

- The analysis covers one stock over two years of daily data and does not include intraday data, other assets or company fundamentals.
- The Monte Carlo VaR and GBM simulation assume normally distributed returns, which the data rejects. Fat-tailed models, such as GARCH with Student-t errors, are a natural extension.
- The backtest uses a 100-day test window, which limits the power of the Kupiec test.
- Option examples use illustrative inputs rather than Apple's market price and implied volatility.
- This is an analytical project, not a forecasting or trading system, and not investment advice.

## How to Run

```
pip install -r requirements.txt
python "data collection.py"
python "log return analysis.py"
```

`log return analysis.py` creates `data/aapl_with_returns.csv`, which the remaining scripts use. Each script can then be run individually, for example `python "garch volatility.py"`. Charts are saved to `results/`.

**Libraries:** NumPy, Pandas, SciPy, ARCH, Matplotlib, Seaborn, yfinance.
