AAPL Quantitative Risk Analysis and Hedging Framework
Measuring, Validating, Stress-Testing, and Managing Single-Stock Risk Using Statistical and
Derivative-Pricing Models
Prepared by: Sia Luthra | Date: August 2026
1. Project Overview
This project is an independent, Python-based quantitative risk analysis of Apple Inc. (AAPL) common stock.
It uses approximately two years of daily historical market data to build an end-to-end workflow that
measures the stock's return and volatility behaviour, quantifies potential portfolio losses, statistically
validates those risk estimates, stress-tests them against historical extreme events, and evaluates a
representative options-based hedge. The work is an academic and analytical exercise — it does not predict
AAPL's future price and is not a live trading, forecasting, or investment-advisory system.
2. Objective
The objective was to move beyond calculating risk statistics in isolation and instead build a coherent
workflow that mirrors how a risk function would actually use them — to measure risk, check whether that
measurement is trustworthy, examine how it holds up in extreme conditions, and assess a practical option
for managing it. Specifically, the project set out to answer:
• How has AAPL's stock behaved historically, and are its daily returns normally distributed?
• How persistent is AAPL's volatility — do turbulent periods continue, or dissipate quickly?
• For a hypothetical portfolio, how much capital could be at risk under normal and adverse
conditions (Value at Risk and Expected Shortfall)?
• Do the estimated risk figures hold up when tested against real out-of-sample data (backtesting)?
• How large could losses be under genuine historical worst-case scenarios (stress testing)?
• What would an AAPL-linked option be worth, and how sensitive is that value to changes in market
conditions?
• Could a protective option position meaningfully offset downside losses, and at what cost?
3. Methodology
The analysis followed a sequential, modular pipeline, with each stage building on the outputs of the
previous one:
• Data collection and cleaning — sourcing daily AAPL price data via the yfinance library.
• Return-distribution analysis — computing daily log returns and testing their statistical properties.
• Volatility modelling — estimating how volatility evolves over time using a GARCH(1,1) model, and
simulating future price paths using Geometric Brownian Motion (GBM).
• Portfolio risk quantification — estimating Value at Risk (VaR) and Expected Shortfall (ES) both
directly from historical returns and via Monte Carlo simulation.
• Risk validation — backtesting the historical VaR estimate against out-of-sample data using the
Kupiec proportion-of-failures test.
• Stress testing — applying the worst historical daily return scenarios to a hypothetical position to
assess tail losses beyond VaR.
• Options analysis — pricing a representative European option using Black–Scholes and Monte Carlo
simulation, and calculating the Option Greeks.
• Hedging case study — evaluating how a protective put position would affect the profit-and-loss
profile of a hypothetical AAPL holding.
4. Tools and Technologies
The project was implemented as a Python-based codebase. Key libraries used include:
Category Tools / Libraries
Programming language Python
Numerical computing NumPy, SciPy
Data handling Pandas
Volatility modelling ARCH
Visualization Matplotlib, Seaborn
Data source Yahoo Finance (via yfinance)
5. Analysis, Models, and Methods Applied
5.1 Data and Return Distribution Analysis
Daily AAPL data covering 499 trading days, from 26 August 2024 to 21 August 2026, was analysed. Daily
log returns were calculated and their statistical distribution was examined. The returns showed a positive
skew and pronounced excess kurtosis, together with a normality test result indicating a significant and
clear departure from a normal (bell-curve) distribution. In practical terms, most days show relatively small
movements, but large moves — in both directions — occur more often than a normal-distribution
assumption would suggest, which has direct implications for how risk should be measured.
5.2 Volatility Modelling: GBM and GARCH(1,1)
Geometric Brownian Motion (GBM) was used to simulate 1,000 possible one-year future price paths for
AAPL, based on its estimated annualised drift and volatility — producing a distribution of plausible
outcomes rather than a single forecast. A GARCH(1,1) model was separately applied to test whether
AAPL's volatility is constant or tends to cluster over time. The model's alpha and beta coefficients were
both statistically significant, together indicating strong volatility persistence: periods of elevated volatility
tend to continue rather than dissipate immediately. The model's mean-return parameter, by contrast,
was not statistically significant, indicating that GARCH did not find a reliable average daily drift distinct
from noise — the model's value lies in its volatility estimate, not in forecasting returns.
5.3 Portfolio Risk Quantification: VaR and Expected Shortfall
Value at Risk (VaR) was estimated in two ways for a hypothetical $100,000 AAPL position: directly from
the empirical distribution of historical daily returns, and via 10,000 Monte Carlo simulations built from
the sample's estimated daily mean and volatility. Expected Shortfall (ES) was also estimated from the
Monte Carlo simulations, giving the average loss in the scenarios beyond the VaR threshold. Reporting
both a historical and a simulation-based estimate, side by side, allows the two to be cross-checked against
one another rather than relying on a single method.
5.4 Risk Validation: VaR Backtesting
A risk estimate is only useful if it can be shown to hold up against real data. The sample was split 80/20
into a training period (397 observations) and an out-of-sample testing period (100 observations). The 95%
historical VaR estimated from the training period was then tested against the 100 out-of-sample days by
counting how many days the actual loss exceeded the VaR threshold (“breaches”), and comparing the
observed breach rate to the theoretically expected rate using the Kupiec proportion-of-failures test.
5.5 Historical Stress Testing
Beyond statistical VaR, the five worst historical daily returns in the sample were applied directly to the
hypothetical $100,000 position to show what genuine historical tail events would have meant in dollar
terms — a complement to VaR that does not rely on distributional assumptions.
5.6 Options Analysis: Black–Scholes, Monte Carlo, and the Greeks
A representative European option was priced using both the Black–Scholes analytical formula and a
100,000-path Monte Carlo simulation, using illustrative input parameters independent of the GBM-
simulated AAPL price levels above. The Option Greeks — Delta, Gamma, Vega, Theta, and Rho — were
then calculated to characterise how the option's value would respond to changes in the underlying price,
volatility, time to expiry, and interest rates, and this sensitivity analysis was extended across a range of
strike prices and maturities.
5.7 Illustrative Put-Hedge Case Study
To connect the options analysis back to portfolio risk, a hypothetical 100-share AAPL holding was paired
with a protective put position, and the resulting profit-and-loss profile was compared with and without
the hedge across a range of possible terminal stock prices. Note that because the illustrative put strike
($180) sits above the assumed entry price ($175), the put is already in-the-money at initiation; this
example should therefore be read as an illustrative hedging case study rather than a conventional out-of-
the-money protective-put structure.
6. Key Results and Findings
6.1 Return Distribution Statistics
Metric Value
Mean daily log return 0.0637%
Daily standard deviation (volatility) 1.81%
Skewness 0.2728
Excess kurtosis 10.2349
Minimum daily return −9.7013%
Maximum daily return +14.2617%
Historical 95% VaR (1-day) −2.7670%
Historical 99% VaR (1-day) −5.1107%
Normality test p-value 0.0000 (significant deviation from normal
distribution)
6.2 GBM Simulation Parameters
Parameter Value
Starting price $309.35
Annualised drift 15.89%
Annualised volatility 28.76%
Number of simulated paths 1,000
Simulation horizon 1 year
6.3 GARCH(1,1) Volatility Parameters
Parameter Estimate Statistical Significance
Mean (μ) ≈ 0.000660 p ≈ 0.37 (not significant)
Omega (ω) 3.2753 × 10⁻⁵ —
Alpha (α₁) 0.1000 p ≈ 0.0125 (significant)
Beta (β₁) 0.8000 p ≈ 4.7 × 10⁻¹⁰⁶ (significant)
Persistence (α + β) 0.90 —
6.4 Monte Carlo Portfolio Risk (10,000 simulations, $100,000 position)
Metric 1-Day Estimate
95% Value at Risk (VaR) $2,925.44
99% Value at Risk (VaR) $4,148.19
95% Expected Shortfall (ES) $3,655.80
99% Expected Shortfall (ES) $4,754.49
These figures are model-based estimates derived from the sample's historical mean and volatility, not guarantees
of maximum possible loss.
6.5 VaR Backtest Results
Metric Value
Training observations 397
Testing observations (out-of-sample) 100
95% historical VaR (from training data) −2.9584%
Expected breaches (at 95% confidence) 5
Actual breaches observed 3
Actual breach rate 3.00%
Kupiec LR statistic 0.9769
Kupiec p-value 0.3230
A Kupiec p-value of 0.3230 indicates no statistically significant evidence that the observed breach frequency
differed from the expected 5% rate in this test sample — this supports, but does not prove, the reliability of the VaR
estimate.
6.6 Historical Stress Test (Five Worst Historical Daily Returns)
Scenario Return Loss ($100,000 position) Remaining Value
1 −9.70% $9,245.62 $90,754.38
2 −7.64% $7,353.86 $92,646.14
3 −7.57% $7,288.73 $92,711.27
4 −6.31% $6,117.77 $93,882.23
5 −5.13% $4,998.18 $95,001.82
6.7 Option Pricing Results
Input parameters: stock price $175, strike price $180, time to expiry 0.25 years, risk-free rate 5%, volatility
25%.
Option Type Black–Scholes Price Monte Carlo Price MC 95% CI Probability
ITM
Call $7.50 $7.4973 (SE $0.0406) $7.4177 – $7.5769 42.54%
Option Type Black–Scholes Price Monte Carlo Price MC 95% CI Probability
ITM
Put $10.24 $10.2378 (SE $0.0406) $10.1583 – $10.3174 57.46%
The Monte Carlo estimates (100,000 simulations) are extremely close to the Black–Scholes values, providing an
independent numerical cross-check under the same model assumptions.
6.8 Option Greeks
Greek Call Put
Delta 0.474936 −0.525064
Gamma 0.018201 0.018201
Vega 0.348385 0.348385
Theta −0.058085 −0.033734
Rho 0.189092 −0.255318
Sensitivity was also examined across a range of strike prices and maturities to observe how the Greeks
evolve as these inputs change.
6.9 Illustrative Put-Hedge Case Study
Hypothetical position: 100 AAPL shares at an entry price of $175 (initial value $17,500), hedged with a put
at a $180 strike priced at $10.2378 per share (total premium $1,023.78).
Terminal Price Unhedged P&L Put Payoff Hedged P&L
$140 −$3,500 $4,000 −$523.78
$150 −$2,500 $3,000 −$523.78
$160 −$1,500 $2,000 −$523.78
$170 −$500 $1,000 −$523.78
$175 $0 $500 −$523.78
$180 $500 $0 −$523.78
$190 $1,500 $0 +$476.22
$200 $2,500 $0 +$1,476.22
The put position caps downside losses at approximately $523.78 across all terminal prices at or below the
$180 strike, in exchange for the $1,023.78 upfront premium; above the strike, the hedged position forgoes
the put's cost but keeps the underlying stock's upside. This illustrates the basic cost-versus-protection
trade-off of hedging, rather than a claim that hedging is unconditionally beneficial.
7. Practical and Real-World Relevance
The project does not forecast AAPL's future price or manage any actual portfolio. Its demonstrated
contribution is turning raw market data into measurable risk information — estimating potential losses,
validating those estimates against real data, examining extreme scenarios, and evaluating how a
derivative position could offset downside exposure. This workflow is directly relevant to:
• Market risk analysts — measuring and validating VaR and Expected Shortfall for a position.
• Quantitative and quantitative risk analysts — combining statistical, stochastic, and simulation-
based methods to characterise an asset's risk profile.
• Portfolio managers — understanding potential loss exposure and volatility persistence for a
holding.
• Risk managers — stress-testing risk estimates against genuine historical extreme events.
• Derivatives and options analysts — pricing options, calculating sensitivities, and assessing hedge
cost-effectiveness.
8. My Specific Contribution
I independently designed and built the full analytical workflow described in this document. This included:
• Sourcing and cleaning approximately two years of daily AAPL market data via yfinance.
• Conducting return-distribution analysis, including volatility, skewness, kurtosis, and normality
diagnostics.
• Implementing GBM price-path simulation and a GARCH(1,1) volatility model, and interpreting
parameter significance.
• Estimating historical and Monte Carlo VaR and Expected Shortfall for a hypothetical portfolio.
• Designing and running the VaR backtest, including the train/test split and the Kupiec test
calculation and interpretation.
• Constructing the historical stress test using the sample's worst observed daily returns.
• Implementing Black–Scholes and Monte Carlo option pricing, the Option Greeks, and
strike/maturity sensitivity analysis.
• Building and interpreting the illustrative put-hedge case study, including identifying and noting the
in-the-money technical caveat.
• Writing the full Python codebase using NumPy, Pandas, SciPy, ARCH, Matplotlib, and Seaborn.
9. Limitations
• The analysis is based on roughly two years of daily data and does not incorporate intraday data,
macroeconomic indicators, or company-specific fundamentals.
• The GARCH model's mean-return parameter was not statistically significant, so the model's reliable
contribution is to volatility estimation rather than return forecasting.
• The backtest is based on a relatively small out-of-sample window (100 trading days); a non-
significant Kupiec test result in this sample does not guarantee the VaR model would remain well-
calibrated over a longer period or a different market regime.
• VaR and Expected Shortfall are model- and sample-based estimates; actual losses in future adverse
conditions could differ from these figures.
• The options-pricing example uses illustrative input parameters that are independent of the GBM-
simulated AAPL price levels used elsewhere in the project.
• The put-hedge case study uses a strike price above the assumed entry price, meaning the put is in-
the-money at initiation; it should be read as an illustrative example rather than a conventional out-
of-the-money hedge structure.
• The project is an academic and analytical exercise; it is not a predictive, automated, or production-
deployed trading or investment system, and does not constitute investment advice.
10. Conclusion
This project builds a complete quantitative risk workflow for a single volatile stock: historical data is used
to characterise return behaviour, model volatility persistence, and estimate potential portfolio losses
through both historical and Monte Carlo Value at Risk and Expected Shortfall. Those risk estimates are
then validated through out-of-sample backtesting and stress-tested against genuine historical extreme
events, before the analysis extends into derivatives — pricing a representative option, calculating its
sensitivities, and evaluating an illustrative hedge against the underlying position. Rather than predicting
AAPL's future price, the project demonstrates how statistical and simulation-based methods can turn raw
market data into risk information that is measured, checked, stress-tested, and connected to a practical
risk-management decision 