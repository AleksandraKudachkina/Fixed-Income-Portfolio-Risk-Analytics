## Fixed Income Portfolio Risk Analytics
Python-Based Bond Valuation, Interest Rate Sensitivities & Market Risk Modelling

## Overview
This project develops a Python-based analytical framework for measuring and assessing market risk in fixed-income portfolios.
The primary objective is to understand how changes in interest rates and yield curve dynamics affect bond valuations, portfolio exposures and potential financial losses.
The framework begins with fundamental bond pricing and interest rate sensitivity analysis and is designed to evolve into a broader market risk measurement system incorporating Value at Risk (VaR), Expected Shortfall (ES), stress testing and model backtesting.
The project is structured around methodologies relevant to fixed-income market risk management, portfolio analytics and quantitative risk reporting.

## Project Objectives

- Implement fixed-income valuation models using discounted cash flow techniques.
- Measure interest rate sensitivity through duration, convexity and DV01.
- Analyze the impact of interest rate shocks on bond prices and portfolio valuations.
- Extend individual instrument analytics to portfolio-level risk measurement.
- Develop and compare quantitative market risk models.
- Evaluate risk model performance through statistical backtesting.
- Produce interpretable risk metrics and analytical reports.

## Methodology
### 1. Bond Valuation
Fixed-rate bonds are valued by discounting future coupon payments and principal repayment using yield to maturity.
The initial model assumes fixed annual coupon payments, constant yield to maturity and no default risk.

### 2. Interest Rate Sensitivities
The framework calculates:

- **Macaulay Duration:** Present-value-weighted average time to receive bond cash flows.
- **Modified Duration:** First-order sensitivity of bond prices to changes in yield.
- **Convexity:** Second-order sensitivity capturing the curvature of the price-yield relationship.
- **DV01:** Approximate dollar value change associated with a one-basis-point movement in yield.

These metrics provide a foundation for understanding and quantifying interest rate risk.

### 3. Interest Rate Shock Analysis
The model evaluates bond price changes under hypothetical yield shocks ranging from −200 to +200 basis points.
Three approaches are compared:

- Exact discounted cash flow repricing.
- Duration-based linear approximation.
- Duration and convexity approximation.

The analysis demonstrates the limitations of linear risk measures under larger market movements.
*The implemented components refer to the initial notebook version. The project is being developed incrementally.*

## Technology Stack
**Language:** Python
**Libraries:** NumPy, pandas, SciPy, Matplotlib
**Environment:** Jupyter Notebook
**Data:** Hypothetical fixed-rate bond parameters. Historical US Treasury yield data from FRED is planned for subsequent development stages.

## Repository Structure
fixed-income-market-risk/
│
├── Fixed_Income_Portfolio_Risk_Analytics.ipynb
│
└── README.md

The Jupyter Notebook contains the implementation, analytical explanations, visualizations, model validation checks and interpretations of results.

## Model Assumptions & Limitations

The initial framework relies on several simplifying assumptions:

- Fixed annual coupon payments.
- Constant yield to maturity for each bond.
- Valuation on coupon payment dates.
- No accrued interest adjustments.
- No credit or default risk.
- No liquidity adjustments or transaction costs.
- No full term-structure discounting in the initial version.

Future development will introduce portfolio-level valuation, more realistic Treasury conventions and historical yield curve dynamics.

## Development Roadmap

**Phase 1 — Bond Pricing & Sensitivities**

Implement bond pricing, duration, convexity, DV01 and yield shock analysis.

**Phase 2 — Fixed Income Portfolio Construction**

Construct a hypothetical multi-maturity US Treasury portfolio and calculate instrument-level and aggregate market risk sensitivities.

**Phase 3 — Yield Curve Risk & Stress Testing**

Analyze historical yield curve movements and evaluate portfolio P&L under parallel and non-parallel interest rate shocks.

**Phase 4 — VaR & Expected Shortfall**

Implement and compare Historical Simulation, Parametric and Monte Carlo approaches to portfolio risk measurement.

**Phase 5 — Model Backtesting & Risk Reporting**

Evaluate VaR forecast performance through exception analysis and statistical tests, and consolidate risk metrics into a portfolio risk report.

## Learning Outcomes

This project is intended to demonstrate the application of financial engineering concepts to practical market risk problems, including:

- Fixed-income valuation and interest rate risk measurement.
- Quantitative modelling of financial market exposures.
- Understanding approximation error and model limitations.
- Python-based financial analytics and model validation.
- Interpretation and communication of market risk metrics.

## Disclaimer

This project is intended for educational and professional portfolio purposes. All initial bond positions and parameters are hypothetical. Results do not constitute investment advice or a production-ready market risk management system.
