# NSE Monthly Seasonality Research

**A large-scale quantitative investigation of monthly seasonality across 772 Indian market instruments, examining historical returns, drawdowns, statistical significance, market regimes and systematic portfolio performance.**

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/nse-monthly-seasonality-research/blob/main/NSE_Monthly_Seasonality_Research.ipynb)
![Python](https://img.shields.io/badge/Python-Quantitative%20Research-blue)
![Market](https://img.shields.io/badge/Market-NSE%20India-orange)
![Instruments](https://img.shields.io/badge/Instruments-772-blue)
![Analysis](https://img.shields.io/badge/Analysis-Monthly%20Seasonality-green)
![Validation](https://img.shields.io/badge/Validation-Out%20of%20Sample-purple)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/TusharQLab/nse-monthly-seasonality-research)](https://github.com/TusharQLab/nse-monthly-seasonality-research/stargazers)

---

## Overview

**NSE Monthly Seasonality Research** is an empirical quantitative research project designed to investigate whether Indian stocks and indices exhibit statistically meaningful and historically persistent calendar-month patterns.

Rather than simply identifying which stocks performed best in particular months, the research investigates whether those patterns survive statistical testing, changing market conditions, transaction costs and out-of-sample evaluation.

The research covers:

- Monthly seasonality across stocks, sectoral indices and broad-market indices.
- Historical returns, win rates and drawdowns.
- Statistical significance and multiple-testing corrections.
- Benchmark-relative performance.
- Monthly momentum and mean-reversion behaviour.
- Market regime-dependent seasonality.
- Historical pattern stability.
- Systematic portfolio backtesting.
- Random selection and placebo testing.
- Transaction-cost sensitivity.

**Research report:** [Download Complete HTML Research Report](https://github.com/TusharQLab/nse-monthly-seasonality-research/releases/tag/v1.0.0)

**Research notebook:** [NSE_Monthly_Seasonality_Research.ipynb](NSE_Monthly_Seasonality_Research.ipynb)

---

## Research at a Glance

| Research parameter | Coverage |
|---|---:|
| NSE stocks and REITs | 749 |
| Indices, including India VIX | 23 |
| Total instruments | 772 |
| Daily OHLCV observations | 2,898,113 |
| Method B statistical tests | 7,355 |
| Calendar months analysed | 12 |
| Systematic strategy frameworks | 7 |
| Random portfolio simulations | 200 |
| Wrong-month placebo tests | 11 |
| Bootstrap resamples | 2,000 |
| Main research charts | 24 |
| Instrument-level chart sets | 83 |
| Data frequency | Daily |
| Data source | Yahoo Finance |
| Data cutoff | 22 December 2026 |
| Last completed month | November 2026 |

Historical coverage varies according to instrument-level data availability.

---

## Key Research Findings

### 1. Most Apparent Seasonal Patterns Fail Statistical Validation

One of the most important discoveries was the substantial difference between apparently significant historical patterns and patterns surviving multiple-testing correction.

| Statistical filter | Method B results |
|---|---:|
| Instrument-month hypotheses tested | 7,355 |
| Unadjusted statistical significance | 11.7% |
| Survived Benjamini–Hochberg correction | 7 |
| Survived Holm correction | 3 |

Only approximately 0.095% of the tested instrument-month combinations survived Benjamini–Hochberg correction.

Six of these seven patterns occurred in April.

**Research implication:** Attractive average historical returns alone provide insufficient evidence of a genuine trading edge. Statistical significance, sample size, stability and multiple testing must be considered together.

### 2. Historical NIFTY 50 Monthly Seasonality

Selected Method B results:

| Month | Average return | Win rate | Average drawdown | Observations |
|---|---:|---:|---:|---:|
| April | +2.97% | 68.4% | -3.47% | 19 |
| July | +2.30% | 73.7% | -3.56% | 19 |
| May | +1.75% | 57.9% | -4.48% | 19 |
| August | -0.20% | 57.9% | -4.44% | 19 |
| February | -1.14% | 47.4% | -5.36% | 19 |
| January | -1.59% | 26.3% | -5.99% | 19 |

April and July exhibited comparatively favourable historical return and risk characteristics.

However, **none of the 12 NIFTY 50 calendar-month patterns survived Benjamini–Hochberg correction**.

These findings are descriptive historical observations, not independently established trading signals.

### 3. Seasonal Stock Selection vs Equal-Weight Exposure

The research evaluated a monthly portfolio selecting up to 20 stocks using seasonal statistics calculated exclusively from prior years.

| Performance metric | Seasonal selection | Equal-weight stocks |
|---|---:|---:|
| Full-period CAGR | 22.71% | 14.92% |
| Out-of-sample CAGR | 30.79% | 19.57% |
| Maximum drawdown, full period | -60.95% | -69.56% |
| Sharpe ratio, full period | 0.87 | 0.66 |
| Calmar ratio, full period | 0.37 | 0.21 |
| Profit factor, full period | 1.96 | 1.68 |

Results include an assumed transaction cost of 0.10% per side, excluding taxes.

Despite favourable historical relative performance, the strategy experienced substantial drawdowns. Survivorship bias also limits the reliability of absolute performance estimates.

A separately tested trailing-12-month momentum baseline performed better than seasonal selection.

### 4. Random and Placebo Testing

The seasonal stock-selection strategy was compared against alternative portfolio-selection methods.

| Robustness experiment | Historical result |
|---|---|
| Random 20-stock portfolio simulations | 200 |
| Random portfolios outperformed | 99.5% |
| Wrong-month placebo tests | 11 |
| Wrong-month placebos outperformed | 11 of 11 |
| Median wrong-month placebo CAGR | 17.2% |
| Seasonal selection CAGR | 22.71% |

These comparisons suggest that the calendar-month information contributed to historical portfolio performance within the tested universe.

They do not establish a proven live trading edge.

### 5. Transaction Costs Materially Affect Performance

The strategy was evaluated under different hypothetical execution-cost assumptions.

| Transaction cost per side | Seasonal selection CAGR |
|---|---:|
| 0.00% | 25.69% |
| 0.05% | 24.19% |
| 0.10% | 22.71% |
| 0.20% | 19.80% |
| 0.30% | 16.96% |
| 0.50% | 11.48% |

Higher transaction costs substantially reduced historical compounded returns.

The results highlight the importance of turnover, execution quality and realistic cost modelling.

---

## Research Methodology

### Market Data Collection

- Historical daily open, high, low, close and volume data.
- Maximum available history for each instrument.
- Automated data retrieval through `yfinance`.
- Validation of missing observations, abnormal price movements and OHLC inconsistencies.
- Exclusion of incomplete months and identified suspect periods.
- No interpolation or artificial filling of missing prices.

### Monthly Return Calculation

Two separate return methodologies are used throughout the research.

| Method | Calculation | Purpose |
|---|---|---|
| Method A | Previous month-end close to current month-end close | Calendar-month return analysis |
| Method B | First trading session open to final trading session close | Trade-oriented return analysis |

The two methodologies are evaluated separately to avoid mixing calendar returns with assumed trading returns.

### Chronological Validation

| Research period | Historical coverage |
|---|---|
| In-sample | 2005–2012 |
| Validation | 2013–2018 |
| Out-of-sample | 2019–2026 |

Instrument-level seasonality also uses a chronological 70% in-sample and 30% out-of-sample split.

Backtest selections are calculated using information from prior years only. The out-of-sample results represent retrospective historical validation rather than a live forward test.

### Statistical Validation

| Statistical method | Purpose |
|---|---|
| One-sample t-test | Evaluate average return significance |
| Wilcoxon signed-rank test | Non-parametric statistical inference |
| Binomial test | Evaluate historical win rates |
| Wilson confidence interval | Estimate win-rate uncertainty |
| Block bootstrap | Account for dependence in historical observations |
| Benjamini–Hochberg correction | Control false discovery rate |
| Holm correction | Control family-wise statistical error |
| Rolling-period analysis | Evaluate historical pattern stability |
| Walk-forward analysis | Evaluate chronological portfolio performance |
| Placebo testing | Investigate whether seasonality adds information |
| Random portfolio testing | Compare results against random selection |

---

## Quantitative Metrics

The research evaluates multiple groups of financial and statistical metrics.

| Category | Metrics evaluated |
|---|---|
| Returns | Mean, median, compounded return, highest and lowest return |
| Probability | Win rate, loss rate, positive-month frequency |
| Expectancy | Expected return, average win, average loss, profit factor |
| Risk | Volatility, downside risk, average and maximum drawdown |
| Trade excursions | Maximum adverse excursion, maximum favourable excursion |
| Recovery | Drawdown recovery time and unrecovered events |
| Risk-adjusted performance | Sharpe, Sortino and Calmar ratios |
| Distribution | Standard deviation, skewness, kurtosis and tail-risk statistics |
| Statistical evidence | p-values, adjusted q-values and confidence intervals |
| Stability | Rolling-period performance and in-sample/out-of-sample consistency |
| Relative performance | NIFTY 50 excess returns and outperformance probability |
| Portfolio evaluation | CAGR, turnover, exposure, equity curve and cost sensitivity |

---

## Backtesting Framework

Seven systematic strategy frameworks are evaluated.

| Strategy | Description |
|---|---|
| A | Trade every calendar month |
| B | Trade only the strongest historical month |
| C | Trade the three strongest historical months |
| D | Trade months satisfying predefined statistical thresholds |
| E | Exclude months with negative historical average returns |
| F | Combine seasonality with the NIFTY 50 200-day moving average |
| G | Select up to 20 stocks using prior-year monthly seasonal statistics |

### Simulation Assumptions

| Parameter | Configuration |
|---|---|
| Initial capital | ₹10,00,000 |
| Base transaction cost | 0.10% per side |
| Portfolio weighting | Equal weight |
| Rebalancing | Monthly |
| Entry | First trading session open |
| Exit | Final trading session close |
| Idle capital return | 0% |
| Benchmark | NIFTY 50 price index |
| Taxes | Not modelled |

Additional experiments include parameter sensitivity, transaction-cost sensitivity, random portfolio comparisons and wrong-month placebo tests.

---

## Research Report Structure

The final research report is an offline, navigable HTML document containing market-level and individual instrument-level analysis.

| Section | Contents |
|---|---|
| Executive Summary | Major findings and research conclusions |
| Research Methodology | Return calculations and statistical framework |
| Data Coverage & Quality | Instrument availability, historical coverage and validation |
| NIFTY 50 Analysis | Monthly returns, win rates, drawdowns and historical heatmaps |
| Cross-Sectional Rankings | Monthly rankings by return, win rate, risk and statistical evidence |
| Backtesting & Robustness | Strategy comparisons, performance metrics and sensitivity tests |
| Market Regime Analysis | Bullish, bearish, sideways and volatility-dependent behaviour |
| Research Charts | Heatmaps, equity curves, statistical comparisons and risk visualisations |
| Research Limitations | Biases, assumptions and interpretation constraints |
| Instrument Directory | Alphabetical navigation across covered instruments |
| Individual Instrument Analysis | Available monthly statistics, year-wise returns, stability and benchmark comparisons |

### How to Access the Report

1. Visit the [GitHub Releases page](https://github.com/TusharQLab/nse-monthly-seasonality-research/releases/tag/v1.0.0).
2. Download the HTML report from the release assets.
3. Open the downloaded file in Chrome, Edge or another modern web browser.
4. Use the instrument directory or browser search to find individual stocks and indices.

**[Download the Full Research Report](https://github.com/TusharQLab/nse-monthly-seasonality-research/releases/tag/v1.0.0)**

---

## Repository Structure

```text
nse-monthly-seasonality-research/
│
├── data/
├── NSE_Monthly_Seasonality_Research.ipynb
├── README.md
└── LICENSE
```

The complete HTML research report is distributed separately through GitHub Releases because of its file size.

| Resource | Description |
|---|---|
| `NSE_Monthly_Seasonality_Research.ipynb` | Main quantitative research notebook |
| `data/` | Supporting repository data directory |
| `README.md` | Research documentation |
| `LICENSE` | MIT License |
| [GitHub Release v1.0.0](https://github.com/TusharQLab/nse-monthly-seasonality-research/releases/tag/v1.0.0) | Complete HTML research report |

---

## Getting Started

### Google Colab (Recommended)

No local Python installation is required.

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/nse-monthly-seasonality-research/blob/main/NSE_Monthly_Seasonality_Research.ipynb)

1. Open the research notebook in Google Colab.
2. Execute the dependency installation and configuration cell.
3. Upload your stock universe when requested.
4. Execute the remaining cells sequentially.
5. Review the calculated statistics, charts and backtesting results.
6. Download the generated research report before the temporary Colab runtime ends.

Historical data availability and market-data provider revisions may cause results to differ from the published research report.

### Clone the Repository

```bash
git clone https://github.com/TusharQLab/nse-monthly-seasonality-research.git
```

```bash
cd nse-monthly-seasonality-research
```

The notebook can also be opened using a compatible local Jupyter environment with the required dependencies installed.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Quantitative research framework |
| Pandas | Financial data processing |
| NumPy | Numerical computations |
| SciPy | Statistical analysis |
| Statsmodels | Statistical inference and multiple-testing correction |
| DuckDB | Analytical data processing |
| Parquet / PyArrow | Efficient historical data storage |
| Matplotlib | Research visualisation |
| yfinance | Historical market-data retrieval |
| Google Colab / Jupyter | Research execution environment |
| HTML | Navigable research report |

---

## Limitations & Research Considerations

| Limitation | Research implication |
|---|---|
| Survivorship bias | Historical stock universe excludes certain delisted and failed companies |
| Limited sample sizes | Each calendar month generally has relatively few yearly observations |
| Multiple testing | Attractive patterns may occur purely by chance |
| Market-data quality | Yahoo Finance may contain missing or inaccurate historical observations |
| Dividend exclusion | Primary statistics use price returns rather than total returns |
| Benchmark limitations | Monthly open-to-close index returns are not continuous buy-and-hold total returns |
| Transaction-cost assumptions | Actual brokerage, taxes, slippage and market impact may differ |
| Execution assumptions | Trading at historical opening and closing prices is not assured |
| Changing market regimes | Historical seasonal relationships may weaken or disappear |
| Retrospective validation | Out-of-sample results do not constitute live performance |

Statistical significance does not necessarily imply economic significance or future profitability.

---

## Future Research Directions

| Research direction | Objective |
|---|---|
| Point-in-time stock universe | Reduce survivorship bias |
| Seasonality + Momentum | Evaluate combined selection rules |
| Seasonality + Relative Strength | Investigate benchmark-relative performance |
| Sector Rotation | Study calendar-month sector allocation |
| Liquidity Filters | Improve execution realism |
| Advanced Portfolio Optimisation | Evaluate risk-adjusted allocation |
| Forward Testing | Evaluate persistence using genuinely unseen market data |

---

## Author

**Tushar | TusharQLab**

Independent quantitative research focused on Indian financial markets, systematic trading, statistical analysis and market-data research.

- **GitHub:** [@TusharQLab](https://github.com/TusharQLab)
- **LinkedIn:** [TusharQLab](https://www.linkedin.com/in/tusharqlab-~-2a96b1253/)

Research discussions, constructive feedback, methodological improvements and independent replication are welcome.

---

## Support the Research

If you find this project useful:

- ⭐ Star this repository.
- 🍴 Fork the project to conduct independent research.
- 🔔 Follow [TusharQLab on GitHub](https://github.com/TusharQLab).
- 🤝 Connect with me on [LinkedIn](https://www.linkedin.com/in/tusharqlab-~-2a96b1253/).

## License

This project is licensed under the [MIT License](LICENSE). Third-party market data remains subject to its respective provider's terms.

---

## Disclaimer

This project is intended exclusively for educational, statistical and quantitative research purposes.

Nothing in this repository constitutes investment advice, stock recommendations, buy or sell signals, or a guarantee of future profitability.

Historical and backtested performance may not reflect actual trading results. Independent research, validation and risk assessment are essential.

---

*Built for empirical market research, systematic analysis and evidence-based financial decision-making.*

**Research before assumptions. Evidence before conviction.**
