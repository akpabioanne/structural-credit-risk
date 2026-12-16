
# Structural Credit Risk and Corporate Bond Relative Value

**Anne Akpabio | Fixed Income Quantitative Research**  
David S. Kidwell Funds Enterprise, Carlson School of Management  
2026

## Overview

This research examines the relationship between equity market characteristics, issuer fundamentals, and corporate credit spreads within investment-grade fixed-income markets.

The project draws on Merton's structural credit risk framework to investigate whether observable equity and fundamental risk factors explain differences in credit spread levels, changes in spreads, and subsequent credit repricing. The broader objective is to evaluate how these factors can inform fundamental credit research, relative-value analysis, and fixed-income portfolio management.

## Research Evolution

The initial phase of this research focused on modeling investment-grade credit default swap (CDS) spreads using structural risk factors and econometric methods.

That analysis established the theoretical and methodological foundation for the subsequent corporate bond research. The framework was then extended to option-adjusted spreads (OAS), allowing for a more direct examination of credit risk and relative value across individual securities, issuers, and maturity segments.

The expanded research progressed through the following stages:

1. Structural credit risk modeling using CDS spreads.
2. Extension of the framework to corporate bond OAS.
3. Estimation of structural factor sensitivities using cross-sectional and panel regressions.
4. Analysis of contemporaneous and forward credit spread movements.
5. Evaluation of predictive performance across forecast horizons.
6. Assessment of incremental forecasting value relative to existing credit spread and mean-reversion benchmarks.

The results presented below relate to the expanded corporate bond OAS research.

## Research Questions

- Which structural and equity-implied risk factors explain differences in corporate credit spreads?
- How do changes in equity performance, volatility, and leverage relate to credit spread movements?
- Do these relationships persist after accounting for issuer characteristics and broader market conditions?
- Can equity market information anticipate future credit repricing?
- Do structural risk factors provide incremental predictive value beyond existing spread valuation measures?

## Theoretical Framework

The research is grounded in Merton's (1974) structural credit risk model, which characterizes equity as a contingent claim on the underlying value of a firm's assets.

At debt maturity, equity value can be expressed as:

$$
E_T = \max(V_T-D,0)
$$

where:

- $E_T$ is equity value at debt maturity.
- $V_T$ is firm asset value at debt maturity.
- $D$ is the promised debt repayment.

Under the simplified structural framework, default occurs when firm asset value falls below its debt obligations. Credit risk is therefore influenced by the relationship between firm asset value, leverage, and asset uncertainty.

The empirical research uses observable equity market and balance-sheet characteristics as proxies for these underlying structural relationships.

| Factor | Economic Interpretation |
|---|---|
| Financial Leverage | Debt obligations relative to the firm's financial resources and asset base |
| Equity Volatility | Market-implied uncertainty surrounding the firm's residual equity value |
| Equity Momentum | Changes in investors' assessment of firm value and financial prospects |
| Current OAS | Prevailing market compensation for corporate credit exposure |
| Relative OAS | Spread compensation relative to historical levels and comparable issuers |

The framework is Merton-inspired rather than a calibrated structural default probability model. Equity momentum represents an empirical extension of the original theoretical framework.

## Data

The corporate bond analysis utilizes weekly Bloomberg data covering January 2019 through September 2026.

| Dataset Characteristics | Coverage |
|---|---:|
| Usable Bond-Level Observations | 853,496 |
| U.S. Corporate Bonds | 4,529 |
| Issuers | 631 |
| Weekly Observation Dates | 404 |
| Sample Period | January 2019 – September 2026 |
| Primary Data Source | Bloomberg |

The research is conducted across three principal observation levels:

| Observation Level | Research Application |
|---|---|
| Issuer | Evaluation of aggregate issuer credit risk |
| Issuer–Maturity Bucket | Analysis of credit risk across different maturity segments |
| Individual Security | Evaluation of bond-specific spread behavior |

Sector and subsector classifications are also used to examine industry-level relationships and construct relative-value comparisons.

Individual regression samples vary depending on data availability, model specification, matching requirements, and forecasting horizon.

## Methodology

### Factor Construction

The explanatory variables incorporate measures of financial leverage, equity volatility, and equity price performance.

Equity returns and volatility are evaluated across multiple measurement windows. Accounting-based leverage measures are examined at quarterly frequency to better reflect the timing of financial reporting.

Both factor levels and changes in factors are considered to distinguish existing credit risk characteristics from changes in underlying financial conditions.

### Econometric Framework

The research separates three distinct empirical questions: the determinants of existing spreads, contemporaneous spread movements, and forward credit repricing.

| Regression Framework | Dependent Variable |
|---|---|
| Spread-Level Regression | Current OAS |
| Contemporaneous Regression | Change in OAS over the observation period |
| Forward Regression | Subsequent change in OAS over the forecast horizon |

The general panel regression specification is:

$$
Y_{i,t} = \alpha_i + \gamma_t + \beta^{\top}X_{i,t} + \epsilon_{i,t}
$$

where:

- $Y_{i,t}$ represents the credit spread measure or spread change.
- $X_{i,t}$ represents the explanatory risk factors.
- $\alpha_i$ captures entity-specific fixed effects.
- $\gamma_t$ captures time-specific fixed effects.
- $\beta$ represents the estimated factor sensitivities.
- $\epsilon_{i,t}$ represents the residual.

Pooled OLS, sector and date fixed effects, and entity and date fixed effects are compared to evaluate the stability of the estimated relationships.

Regression results are assessed using standardized coefficients, basis-point sensitivities, explanatory power, and statistical significance adjusted for multiple testing.

### Spread Valuation and Relative Value

To evaluate the incremental information contained in structural risk factors, the forecasting framework incorporates three measures of existing credit valuation:

- Current option-adjusted spread.
- Current OAS relative to the issuer's historical spread average.
- Current OAS relative to comparable issuers.

The peer-relative forecasting target is defined as:

$$
\Delta OAS_{i,t+h}^{relative}
=
\Delta OAS_{i,t+h}
-
\operatorname{Median}(\Delta OAS_{peer,t+h})
$$

This specification distinguishes absolute credit spread movements from repricing relative to comparable credits.

Peer comparisons incorporate subsector and duration classifications where sufficient observations are available.

### Predictive Modeling

Forward credit spread movements are evaluated across forecast horizons of 1, 4, 8, 13, 26, and 52 weeks.

The forecasting analysis compares structural-factor models against current-OAS and mean-reversion benchmarks to determine whether equity and fundamental information improve predictive performance beyond existing credit valuation measures.

Predictor lags and forecasting horizons are evaluated separately to examine the persistence and decay of structural credit risk signals.

### Model Validation

The predictive framework employs chronological training, validation, and holdout samples.

Model specifications, predictor lags, and directional classification thresholds are selected using the validation observations before evaluation on later holdout dates. Overlapping outcome windows are purged at sample boundaries.

Performance is assessed using:

- Directional accuracy
- Balanced accuracy
- Area under the ROC curve (AUC)
- Root mean squared error (RMSE)
- Out-of-sample R-squared
- Incremental performance relative to benchmark models

Future date fixed effects are excluded from the predictive specifications because they would not be observable at the forecast origin.

## Empirical Findings

### Structural Determinants of Credit Spreads

The final issuer and date fixed-effects specification identifies statistically significant relationships between corporate credit spreads, financial leverage, equity volatility, and long-term equity performance.

| Risk Factor | OAS Sensitivity per 1 pp Increase | Standardized Coefficient |
|---|---:|---:|
| 30-Day Equity Volatility | +1.554 bps | +0.411 |
| Debt-to-Assets | +1.041 bps | +0.120 |
| 52-Week Equity Momentum | −0.194 bps | −0.159 |

The results indicate that higher equity volatility and leverage are associated with wider credit spreads, while stronger long-term equity performance is associated with tighter spreads.

Equity volatility exhibits the largest standardized coefficient among these three factors.

The highlighted relationships remain statistically significant after adjustment for multiple testing. These estimates represent conditional associations rather than causal effects.

### Explanatory Power Across Model Specifications

The following results compare regression specifications using a matched sample of 60,000 weekly issuer-level observations.

| Regression Specification | Total In-Sample R² |
|---|---:|
| Pooled OLS | 37.81% |
| Sector and Date Fixed Effects | 56.83% |
| Issuer and Date Fixed Effects | 79.75% |

Issuer and date fixed effects alone explain 74.65% of total spread variation. Including structural risk factors increases total explanatory power by 5.10 percentage points.

The combined model explains 20.11% of the variation remaining after accounting for issuer and date fixed effects.

These results demonstrate the explanatory contribution of structural risk factors after controlling for persistent issuer differences and common market movements. They do not represent out-of-sample forecasting performance.

### Equity and Credit Market Co-Movement

The contemporaneous regressions indicate an inverse relationship between equity returns and credit spread movements.

In the one-week issuer and date fixed-effects specification, a one-percentage-point increase in weekly equity return is associated with approximately 0.83 basis points of contemporaneous OAS tightening.

The relationship is consistent with the economic intuition underlying structural credit risk theory. However, contemporaneous co-movement does not establish that equity markets systematically lead corporate bond markets.

### Out-of-Sample Forecasting Performance

The table below presents selected four-week holdout balanced accuracy results from the final predictive framework.

| Forecast Target | OAS Only | Mean Reversion | Mean Reversion + Structural Factors |
|---|---:|---:|---:|
| Absolute — Issuer-Maturity Bucket | 54.40% | 52.45% | 52.49% |
| Absolute — Individual Bond | 54.91% | 52.37% | 52.15% |
| Peer-Relative — Issuer-Maturity Bucket | 54.07% | 56.28% | 56.21% |
| Peer-Relative — Individual Bond | 53.44% | 56.23% | 56.16% |

Balanced accuracy measures the average correct classification rate across spread widening and tightening observations. A value of 50% represents the no-skill benchmark.

The results suggest that historical and peer-relative spread valuation measures provide a stronger foundation for relative credit spread forecasting.

Adding structural risk factors does not consistently improve directional forecasting performance beyond the mean-reversion benchmark. Differences in incremental predictive performance remain statistically uncertain.

## Research Conclusion

The empirical results support the relevance of equity volatility, financial leverage, and equity momentum in explaining corporate credit spread behavior.

However, the ability of these variables to explain existing credit spreads does not necessarily translate into reliable forecasts of subsequent spread movements.

The predictive analysis indicates that information already embedded in credit spreads provides a more competitive forecasting benchmark. Structural factors are therefore most useful as complementary inputs for assessing the underlying risks associated with existing spread compensation.

## Portfolio Management Applications

The research examines how structural credit risk information can complement the existing fundamental and quantitative investment process.

| Application | Research Relevance |
|---|---|
| Fundamental Credit Research | Incorporate equity-implied risk information alongside issuer financial analysis |
| Relative-Value Analysis | Investigate spread differences relative to comparable issuers and historical valuation |
| Security Selection | Compare securities with similar characteristics but different underlying risk profiles |
| Portfolio Construction | Complement assessments of sector exposure, spread risk, and issuer concentration |
| Risk Monitoring | Identify changes in structural risk that warrant further credit investigation |

A comparatively wide credit spread may reflect deteriorating fundamentals, liquidity constraints, or other sources of risk rather than mispricing alone.

The framework is intended to support analyst investigation and investment judgment, rather than function as an independent trading strategy.

## Technical Implementation

- Python
- pandas
- NumPy
- statsmodels
- Jupyter Notebook
- Microsoft Excel
- Bloomberg

The analytical implementation incorporates financial data processing, factor construction, panel regression, statistical validation, and historical forecasting analysis.

## Repository Contents

The original notebooks document the CDS spread research that established the foundation of the broader structural credit risk framework.

| File | Description |
|---|---|
| [Regression V4.ipynb](Regression%20V4.ipynb) | Original regression analysis and structural factor modeling |
| [Updated Graphs.ipynb](Updated%20Graphs.ipynb) | Original research visualizations and exploratory analysis |

The expanded corporate bond OAS research is summarized in this README. The later OAS research notebooks and supporting outputs are not yet included in the public repository.

Reproduction of the complete analysis requires access to the corresponding Bloomberg data and current research code.

## Limitations

- The framework employs observable structural risk proxies rather than directly estimating firm asset values or structural default probabilities.
- Credit spreads reflect liquidity premiums, market conditions, optionality, and risk compensation in addition to default risk.
- Historical factor relationships may vary across economic and market regimes.
- Approximate financial reporting lags and historical constituent and rating snapshots limit strict point-in-time interpretation.
- Overlapping forecast horizons and common market shocks reduce the number of independent observations.
- Repeated holdout evaluation across research iterations limits independent confirmation of predictive performance.
- Statistical associations and explanatory power do not establish causality or economic profitability.

Further research should incorporate point-in-time financial information, additional walk-forward validation, transaction costs, liquidity considerations, and the stability of relative-value signals.

## Data Availability

The research utilizes proprietary Bloomberg financial data. Access and redistribution of underlying datasets are subject to applicable licensing and institutional restrictions.

## References

Merton, R. C. (1974). On the Pricing of Corporate Debt: The Risk Structure of Interest Rates. *The Journal of Finance*, 29(2), 449–470.

Akpabio, A. (2026). *Equity Signals in Credit Risk: A Merton-Inspired Approach to Corporate Bond Selection*. Fixed Income Quantitative Research, David S. Kidwell Funds Enterprise.

## Author

**Anne Akpabio**  
MS in Finance  
Carlson School of Management, University of Minnesota

[LinkedIn](https://www.linkedin.com/in/anne-akpabio/)
