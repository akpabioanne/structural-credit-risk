
# Structural Credit Risk and Corporate Bond Relative Value

**Anne Akpabio**  
David S. Kidwell Funds Enterprise  
Carlson School of Management, University of Minnesota  
*Quantitative Fixed Income Research | 2026*

### Abstract

This research examines the relationship between equity market characteristics, issuer fundamentals, and corporate credit spreads within investment-grade fixed-income markets.

Drawing on Merton's structural credit risk framework, the analysis investigates whether equity-implied and fundamental risk factors explain corporate credit spread levels, contemporaneous spread movements, and subsequent credit repricing. The research evaluates the incremental predictive contribution of structural risk factors relative to information already reflected in corporate bond spreads.

The findings support the relevance of equity volatility, financial leverage, and equity momentum in explaining credit spread behavior, while highlighting the limitations of these factors as independent forward-looking signals.

### 1. Research Background

The initial phase of this research focused on modeling investment-grade credit default swap (CDS) spreads through structural credit risk factors and econometric methods.

This earlier analysis established the theoretical and empirical foundation for the expanded corporate bond research. The framework was subsequently extended to option-adjusted spreads (OAS), enabling the examination of credit risk across individual securities, issuers, and maturity segments.

| Research Phase | Focus |
| :--- | :--- |
| CDS Spread Modeling | Structural determinants of credit default swap spreads |
| Corporate Bond Extension | Application of structural factors to corporate bond OAS |
| Dynamic Credit Analysis | Contemporaneous and lagged relationships between equity and credit markets |
| Predictive Modeling | Evaluation of forward credit spread movements |
| Relative-Value Analysis | Assessment of structural factors relative to existing spread valuation measures |

The empirical results presented in this report relate to the expanded corporate bond OAS research.

### 2. Research Objectives

- Identify structural and equity-implied determinants of corporate credit spreads.
- Quantify the direction, magnitude, and statistical significance of factor sensitivities.
- Evaluate the stability of these relationships across issuers, securities, sectors, and maturity segments.
- Examine whether equity market information anticipates subsequent corporate credit repricing.
- Assess the incremental predictive contribution of structural factors beyond existing spread valuation measures.

### 3. Theoretical Framework

The research is motivated by Merton's (1974) structural credit risk model, which characterizes corporate equity as a contingent claim on the underlying value of a firm's assets.

At debt maturity, the value of equity is given by:

```math
E_T = \max(V_T-D,\;0)
```

where:

- $E_T$ denotes equity value at debt maturity.
- $V_T$ denotes firm asset value at debt maturity.
- $D$ denotes the promised debt repayment.

Under the simplified structural framework, default occurs when firm asset value falls below its debt obligations:

```math
V_T < D
```

Credit risk is consequently influenced by firm asset value, leverage, and asset uncertainty. Because firm asset value and asset volatility are not directly observable, the empirical framework incorporates observable equity-market and balance-sheet characteristics as proxies for the underlying structural relationships.

| Risk Factor | Financial Interpretation |
| :--- | :--- |
| Financial Leverage | Debt obligations relative to the firm's asset base and financial resources |
| Equity Volatility | Market-implied uncertainty surrounding firm equity value |
| Equity Momentum | Changes in market expectations of firm value and financial prospects |
| Current OAS | Prevailing market compensation for corporate credit exposure |
| Relative OAS | Spread compensation relative to historical levels and comparable issuers |

The empirical framework is Merton-inspired rather than a calibrated structural default probability model. Equity momentum represents an empirical extension of the original theoretical framework.

### 4. Data and Research Universe

The analysis utilizes historical Bloomberg corporate bond, equity market, and issuer-level financial data covering January 2019 through September 2026.

| Dataset Characteristics | Coverage |
| :--- | ---: |
| Usable Bond-Level Observations | 853,496 |
| U.S. Corporate Bonds | 4,529 |
| Issuers | 631 |
| Weekly Observation Dates | 404 |
| Sample Period | 2019–2026 |
| Primary Data Source | Bloomberg |

#### Analytical Granularity

| Observation Level | Research Application |
| :--- | :--- |
| Issuer | Evaluation of aggregate issuer credit risk |
| Issuer–Maturity Bucket | Examination of credit risk across maturity segments |
| Individual Security | Analysis of bond-specific credit spread behavior |
| Sector and Subsector | Industry-level analysis and relative-value comparisons |

Individual regression samples vary according to the model specification, data availability, sample matching requirements, and forecasting horizon.

### 5. Quantitative Methodology

#### 5.1 Factor Construction

The explanatory variables incorporate measures of financial leverage, equity volatility, and equity price performance.

Equity returns and volatility are evaluated across multiple measurement windows. Accounting-based leverage measures are examined at quarterly frequency, with an approximate 45-day reporting lag to better reflect the availability of financial information.

Both factor levels and changes in factors are considered to distinguish existing credit risk characteristics from changes in underlying financial conditions.

#### 5.2 Econometric Framework

The empirical methodology separates three distinct questions: what explains existing credit spreads, how equity and credit markets move contemporaneously, and whether structural risk factors anticipate future credit repricing.

| Regression Framework | Dependent Variable |
| :--- | :--- |
| Spread-Level Regression | Current option-adjusted spread |
| Contemporaneous Regression | Change in OAS over the observation period |
| Forward Regression | Subsequent change in OAS over the forecast horizon |

The general panel regression specification is:

```math
Y_{i,t} = \alpha_i + \gamma_t + \boldsymbol{\beta}^{\top}\mathbf{X}_{i,t} + \varepsilon_{i,t}
```

where:

- $Y_{i,t}$ represents the credit spread measure or spread change.
- $\mathbf{X}_{i,t}$ is the vector of explanatory risk factors.
- $\alpha_i$ captures entity-specific fixed effects.
- $\gamma_t$ captures time-specific fixed effects.
- $\boldsymbol{\beta}$ represents the estimated factor sensitivities.
- $\varepsilon_{i,t}$ is the error term.

The analysis compares pooled ordinary least squares, sector and date fixed effects, and entity and date fixed effects.

Regression results are evaluated using standardized coefficients, economic sensitivities expressed in basis points, explanatory power, and statistical significance adjusted for multiple testing.

#### 5.3 Forward Credit Spread Modeling

Absolute forward credit spread changes are defined as:

```math
\Delta_h OAS_{i,t} = OAS_{i,t+h} - OAS_{i,t}
```

where $h$ represents the forecasting horizon.

The analysis evaluates forecasting horizons of 1, 4, 8, 13, 26, and 52 weeks.

Predictor lags and forecasting horizons are examined separately to assess whether structural credit signals retain predictive information as they age.


#### 5.4 Relative-Value Framework

The forecasting methodology incorporates three measures of existing credit valuation:

- Current option-adjusted spread (OAS).
- Current OAS relative to the issuer's trailing historical spread average.
- Current OAS relative to comparable issuers.

**Historical Spread Deviation**

```math
G_{i,t}^{\mathrm{hist}}
=
\mathrm{OAS}_{i,t}
-
\frac{1}{52}
\sum_{k=1}^{52}
\mathrm{OAS}_{i,t-k}
```

The expression illustrates the historical valuation gap using a complete 52-week trailing window. The implemented framework permits a minimum-observation requirement within that window and excludes the current observation.

**Peer-Relative Spread Deviation**

```math
G_{i,t}^{\mathrm{peer}}
=
\mathrm{OAS}_{i,t}
-
\mathrm{median}_{j \in \mathcal{P}_i(t)}
\left(\mathrm{OAS}_{j,t}\right)
```

The peer group consists of comparable issuers identified at the forecast origin, excluding the target issuer.

**Peer-Relative Forward Spread Change**

The absolute forward spread change over horizon $h$ is defined as:

```math
\Delta_h \mathrm{OAS}_{i,t}
=
\mathrm{OAS}_{i,t+h}
-
\mathrm{OAS}_{i,t}
```

The corresponding peer-relative forecasting target is:

```math
\Delta_h \mathrm{OAS}_{i,t}^{\mathrm{rel}}
=
\Delta_h \mathrm{OAS}_{i,t}
-
\mathrm{median}_{j \in \mathcal{P}_i(t)}
\left(\Delta_h \mathrm{OAS}_{j,t}\right)
```

These measures distinguish absolute credit spread movements from repricing relative to comparable issuers, providing a framework for evaluating relative valuation and incremental forecasting performance.

#### 5.5 Model Validation

The predictive methodology employs chronologically ordered training, validation, and holdout samples.

Model specifications, predictor lags, and directional classification thresholds are selected using validation observations before evaluation on subsequent holdout dates.

Overlapping outcome windows are purged at sample boundaries. Future date fixed effects are excluded from forecasting specifications because they are not observable at the forecast origin.

Model performance is assessed using:

- Directional accuracy
- Balanced accuracy
- Area under the ROC curve (AUC)
- Root mean squared error (RMSE)
- Out-of-sample R-squared
- Incremental performance relative to benchmark models

Balanced accuracy is calculated as:

```math
\mathrm{Balanced\ Accuracy} = \frac{1}{2}\left(\frac{TP}{TP+FN}+\frac{TN}{TN+FP}\right)
```

A balanced accuracy of 50% represents the no-skill benchmark for the binary classification of credit spread widening and tightening.

### 6. Empirical Findings

#### 6.1 Structural Determinants of Corporate Credit Spreads

The final issuer and date fixed-effects regression identifies statistically significant relationships between corporate credit spreads, financial leverage, equity volatility, and long-term equity performance.

| Risk Factor | OAS Sensitivity per 1 pp Increase | Standardized Coefficient |
| :--- | ---: | ---: |
| 30-Day Equity Volatility | +1.554 bps | +0.411 |
| Debt-to-Assets | +1.041 bps | +0.120 |
| 52-Week Equity Momentum | −0.194 bps | −0.159 |


Higher equity volatility and leverage are associated with wider corporate credit spreads, while stronger long-term equity performance is associated with tighter spreads.

Equity volatility exhibits the largest standardized coefficient among the three highlighted factors.

The estimated relationships remain statistically significant after adjustment for multiple testing. The coefficients represent conditional associations rather than causal effects.

#### 6.2 Explanatory Power Across Regression Specifications

The following results compare regression specifications using a matched sample of 60,000 weekly issuer-level observations.

| Regression Specification | Total In-Sample R² |
| :--- | ---: |
| Pooled Ordinary Least Squares | 37.81% |
| Sector and Date Fixed Effects | 56.83% |
| Issuer and Date Fixed Effects | 79.75% |

Issuer and date fixed effects alone explain 74.65% of total spread variation. Incorporating structural risk factors increases total explanatory power by 5.10 percentage points.

The combined specification explains 20.11% of the variation remaining after accounting for issuer and date fixed effects.

These results demonstrate the explanatory contribution of structural risk factors after controlling for persistent issuer differences and common market movements.

The reported R² values represent in-sample explanatory fit rather than out-of-sample predictive performance.

#### 6.3 Contemporaneous Equity–Credit Relationships

The contemporaneous regressions identify an inverse relationship between equity returns and corporate credit spread movements.

In the one-week issuer and date fixed-effects specification, a one-percentage-point increase in weekly equity return is associated with approximately 0.83 basis points of contemporaneous OAS tightening.

The relationship is consistent with the economic intuition underlying structural credit risk theory. However, contemporaneous co-movement does not establish that equity market information systematically leads corporate bond markets.

#### 6.4 Out-of-Sample Predictive Performance

The table below presents selected four-week holdout balanced accuracy results from the final predictive framework.

| Forecast Target | OAS Only | Mean Reversion | Mean Reversion + Structural Factors |
| :--- | ---: | ---: | ---: |
| Absolute — Issuer-Maturity Bucket | 54.40% | 52.45% | 52.49% |
| Absolute — Individual Security | 54.91% | 52.37% | 52.15% |
| Peer-Relative — Issuer-Maturity Bucket | 54.07% | 56.28% | 56.21% |
| Peer-Relative — Individual Security | 53.44% | 56.23% | 56.16% |


The results indicate that historical and peer-relative spread valuation measures provide a more competitive foundation for relative credit spread forecasting.

Adding structural risk factors does not consistently improve directional forecasting performance beyond the mean-reversion benchmark. The estimated incremental improvements remain statistically uncertain.

### 7. Portfolio Management Applications

The research considers how structural credit risk information can complement fundamental credit analysis and institutional fixed-income portfolio management.

| Investment Application | Research Contribution |
| :--- | :--- |
| Fundamental Credit Research | Incorporate equity-implied risk information alongside financial statement and capital structure analysis |
| Relative-Value Analysis | Examine spread compensation relative to comparable issuers and historical valuation |
| Security Selection | Evaluate securities with similar bond characteristics but different underlying risk profiles |
| Portfolio Construction | Complement assessments of issuer concentration, sector allocation, and spread risk |
| Risk Monitoring | Identify changes in structural risk that warrant further credit investigation |

A comparatively wide credit spread does not necessarily represent an attractive valuation. It may reflect deteriorating fundamentals, liquidity limitations, structural bond characteristics, or other sources of credit risk.

The framework is intended to support analyst investigation and investment judgment rather than function as an independent trading strategy.

### 8. Technical Implementation

| Category | Tools and Methods |
| :--- | :--- |
| Programming | Python |
| Data Processing | pandas, NumPy |
| Econometric Modeling | statsmodels |
| Research Environment | Jupyter Notebook |
| Financial Analysis | Microsoft Excel |
| Financial Data | Bloomberg |
| Quantitative Techniques | Panel Regression, Fixed Effects, Factor Modeling, Predictive Analytics, Backtesting |


### 9. Repository Contents

### 9. Repository Contents

The repository documents the original CDS-based structural credit research and its subsequent extension to corporate bond OAS modeling, credit spread forecasting, and relative-value analysis. Research materials include the historical datasets, Bloomberg data collection workbooks, Python research notebooks, presentations, and supporting analytical tools.

#### 9.1 Structural Credit Risk — CDS Research

| Research Material | Description | Download |
|---|---|---|
| [CDS Structural Credit Model](cds_structural_credit_model.ipynb) | Structural credit risk modeling, factor analysis, and econometric assessment of CDS spreads. | [Download](cds_structural_credit_model.ipynb?raw=true) |
| [CDS Empirical Visualizations](cds_empirical_visualizations.ipynb) | Exploratory data analysis, sector-level factor distributions, equity performance, and credit spread behavior. | [Download](cds_empirical_visualizations.ipynb?raw=true) |
| [Historical CDS Dataset](cds_historical_data.xlsx) | Historical CDS spreads, issuer fundamentals, equity volatility, and equity market data supporting the empirical analysis. | [Download](cds_historical_data.xlsx?raw=true) |
| [CDS Bloomberg Data Collection Workbook](cds_bloomberg_data_template.xlsx) | Bloomberg-linked workbook documenting the financial data collection process for the original CDS research. | [Download](cds_bloomberg_data_template.xlsx?raw=true) |
| [CDS Research Presentation](cds_research_presentation.pptx) | Research methodology, empirical findings, and conclusions from the initial structural credit risk analysis. | [Download](cds_research_presentation.pptx?raw=true) |

#### 9.2 Corporate Bond OAS and Relative-Value Research

| Research Material | Description | Download |
|---|---|---|
| [Corporate Bond OAS Model](corporate%20bond%20oas%20relative%20value%20model.ipynb) | Integrated research framework incorporating panel econometrics, structural factor analysis, forward spread forecasting, and peer-relative valuation. | [Download](corporate%20bond%20oas%20relative%20value%20model.ipynb?raw=true) |
| [Historical Corporate Bond Dataset](GVI%20MEMB%202026%20-%20Hard%20Pull%20Sept%202026.xlsx) | Historical corporate bond spreads, duration, equity market characteristics, and issuer fundamentals used in the empirical analysis. | [Download](GVI%20MEMB%202026%20-%20Hard%20Pull%20Sept%202026.xlsx?raw=true) |
| [Corporate Bond Bloomberg Data Collection Workbook](GVI%20MEMB%20-%20Updated%20Sept%202026%20-%20Live.xlsx) | Bloomberg-linked workbook supporting corporate bond data collection and historical dataset updates. | [Download](GVI%20MEMB%20-%20Updated%20Sept%202026%20-%20Live.xlsx?raw=true) |
| [Corporate Bond OAS Research Presentation](corporate_bond_oas_research_presentation.pptx) | Research methodology, empirical results, out-of-sample predictive performance, and portfolio management applications. | [Download](corporate_bond_oas_research_presentation.pptx?raw=true) |
| [Corporate Bond Relative-Value Tool](Corporate%20Bond%20Relative%20Value%20Tool.xlsm) | Excel-based analytical framework supporting corporate bond comparison and relative-value assessment. | [Download](Corporate%20Bond%20Relative%20Value%20Tool.xlsm?raw=true) |

#### 9.3 Repository Structure

```text
structural-credit-risk/
├── README.md
├── cds_structural_credit_model.ipynb
├── cds_empirical_visualizations.ipynb
├── cds_historical_data.xlsx
├── cds_bloomberg_data_template.xlsx
├── cds_research_presentation.pptx
├── corporate bond oas relative value model.ipynb
├── GVI MEMB 2026 - Hard Pull Sept 2026.xlsx
├── GVI MEMB - Updated Sept 2026 - Live.xlsx
├── corporate_bond_oas_research_presentation.pptx
└── Corporate Bond Relative Value Tool.xlsm
```

#### 9.4 Download and Reproducibility

The repository provides the historical input datasets and research notebooks supporting both phases of the analysis. The historical workbooks are intended to support empirical replication without requiring live Bloomberg connectivity, while the Bloomberg-linked workbooks document the underlying data collection process.

[Download Complete Repository (ZIP)](https://github.com/akpabioanne/structural-credit-risk/archive/refs/heads/main.zip)

##### 9.4.1 Environment Setup

The research is implemented in Python using Jupyter Notebook and supporting scientific computing, statistical modeling, and financial data processing libraries.

Install the required Python dependencies:

```bash
pip install numpy pandas scipy matplotlib openpyxl statsmodels scikit-learn threadpoolctl ipython jupyter
```

##### 9.4.2 Repository Setup

Clone the repository:

```bash
git clone https://github.com/akpabioanne/structural-credit-risk.git
cd structural-credit-risk
```

Alternatively, download and extract the complete repository using the ZIP link provided above.

Maintain the original repository structure and filenames to ensure that the notebooks can locate their corresponding input datasets.

Launch Jupyter Notebook from the repository directory:

```bash
jupyter notebook
```

##### 9.4.3 Notebook and Dataset Dependencies

| Research Notebook | Required Historical Dataset |
|---|---|
| `cds_structural_credit_model.ipynb` | `cds_historical_data.xlsx` |
| `cds_empirical_visualizations.ipynb` | `cds_historical_data.xlsx` |
| `corporate bond oas relative value model.ipynb` | `GVI MEMB 2026 - Hard Pull Sept 2026.xlsx` |

The Bloomberg-linked data collection workbooks are supplementary materials. They are not required for historical notebook execution when compatible historical data are available.

##### 9.4.4 Reproducing the CDS Research

1. Open `cds_structural_credit_model.ipynb`.
2. Confirm that `cds_historical_data.xlsx` is located in the same directory.
3. Configure the notebook's input file path as follows:

```python
file_path = "cds_historical_data.xlsx"
```

4. Restart the kernel and execute all notebook cells sequentially.
5. Open `cds_empirical_visualizations.ipynb`.
6. Configure the visualization notebook to reference the same historical CDS workbook.
7. Execute the notebook cells to generate the exploratory visualizations and supporting empirical analysis.

The original worksheet structure should be preserved to maintain compatibility with the data ingestion functions.

##### 9.4.5 Reproducing the Corporate Bond OAS Research

1. Open `corporate bond oas relative value model.ipynb`.
2. Confirm that `GVI MEMB 2026 - Hard Pull Sept 2026.xlsx` is located in the repository directory.
3. Verify that the workbook configuration is:

```python
WORKBOOK = "GVI MEMB 2026 - Hard Pull Sept 2026.xlsx"
```

4. Restart the notebook kernel and execute the integrated research cell.
5. Review the generated analytical outputs and research visualizations.

The corporate bond notebook integrates:

- Historical data ingestion and validation.
- Security-level and issuer-level panel construction.
- Structural risk factor construction.
- Pooled and fixed-effects regression analysis.
- Forward credit spread forecasting.
- Historical and peer-relative valuation analysis.
- Out-of-sample model evaluation.
- Benchmark comparisons and sensitivity analysis.
- Research visualization and reporting.

Generated analytical outputs are stored in the `GVI_Final_Research` directory.

##### 9.4.6 Computational Considerations

The corporate bond research incorporates 853,496 usable bond-level observations across 4,529 corporate bonds, 631 issuers, and 404 weekly observation dates.

The computational framework evaluates multiple analytical granularities, regression specifications, predictor lags, and forecasting horizons. Execution time and memory requirements therefore vary according to available computational resources.

The implementation incorporates checkpointing, controlled numerical threading, and fixed random seeds to improve computational efficiency and support consistency across research runs.

##### 9.4.7 Bloomberg Connectivity and Data Availability

The repository distinguishes between historical datasets and Bloomberg-linked data collection workbooks.

Historical datasets are intended for offline empirical analysis. Refreshing the Bloomberg-linked workbooks requires authorized Bloomberg access and the appropriate Microsoft Excel add-in.

Access, use, and redistribution of Bloomberg-sourced financial data remain subject to applicable licensing agreements and institutional data policies.

### 10. Reproducibility

The repository contains the historical datasets, research notebooks, and supporting analytical materials necessary to replicate the empirical methodology. The CDS and corporate bond OAS research frameworks are designed to operate independently using their corresponding historical datasets.

#### 10.1 System Requirements

- Python 3
- Jupyter Notebook
- Microsoft Excel (for reviewing supplementary analytical workbooks)

Install the required Python dependencies:

```bash
pip install numpy pandas scipy matplotlib openpyxl statsmodels scikit-learn threadpoolctl ipython jupyter
```

#### 10.2 Download and Setup

Clone the repository:

```bash
git clone https://github.com/akpabioanne/structural-credit-risk.git
cd structural-credit-risk
```

Alternatively, [download the complete repository as a ZIP file](https://github.com/akpabioanne/structural-credit-risk/archive/refs/heads/main.zip).

Launch Jupyter Notebook:

```bash
jupyter notebook
```

#### 10.3 Research Notebook Dependencies

| Research Notebook | Historical Input Dataset |
|---|---|
| `cds_structural_credit_model.ipynb` | `cds_historical_data.xlsx` |
| `cds_empirical_visualizations.ipynb` | `cds_historical_data.xlsx` |
| `corporate bond oas relative value model.ipynb` | `GVI MEMB 2026 - Hard Pull Sept 2026.xlsx` |

The notebooks and their corresponding historical datasets should remain in the same directory. Input file paths and worksheet names must match those specified in the research code.

#### 10.4 Execution Workflow

1. Install the required Python dependencies.
2. Download or clone the complete repository.
3. Open the relevant research notebook.
4. Confirm the dataset filename and input path.
5. Restart the kernel and execute all notebook cells sequentially.
6. Review the generated statistical results, visualizations, and model evaluation outputs.

The corporate bond OAS notebook generates its analytical outputs within the `GVI_Final_Research` directory.

#### 10.5 Reproducibility Controls

The corporate bond research incorporates several controls to support consistency and computational reliability:

- Fixed random seeds for sampling and model evaluation.
- Chronologically ordered training, validation, and holdout datasets.
- Purging of overlapping forecasting windows at sample boundaries.
- Validation-based model and classification threshold selection.
- Data quality checks and documented observation exclusions.
- Checkpointing and controlled numerical threading.
- Benchmark comparisons and statistical significance testing.

Computational requirements may vary depending on system memory, processing capacity, and Python library versions.

#### 10.6 Bloomberg Connectivity

Historical datasets are provided to support offline empirical analysis without requiring live Bloomberg connectivity.

The supplementary Bloomberg-linked Excel workbooks document the original data collection process. Refreshing these workbooks requires authorized Bloomberg access and the appropriate Excel add-in.

Access and redistribution of Bloomberg-sourced data remain subject to applicable licensing agreements and institutional policies.

### 11. Research Limitations

The interpretation of the empirical results is subject to several limitations.

- Observable equity and fundamental characteristics are used as structural risk proxies rather than direct estimates of firm asset values and default probabilities.
- Corporate credit spreads reflect liquidity premiums, risk compensation, market conditions, and embedded optionality in addition to structural default risk.
- Historical factor relationships may vary across economic and credit market regimes.
- Approximate financial reporting lags and historical constituent and rating snapshots limit strict point-in-time interpretation.
- Overlapping forecasting horizons and common market shocks reduce the number of independent observations.
- Repeated holdout evaluation across research iterations limits independent confirmation of predictive performance.
- Statistical significance and explanatory power do not establish causality or economic profitability.

Further research should incorporate point-in-time financial information, additional walk-forward validation, matched-security comparisons, liquidity considerations, and transaction costs.

### 12. Conclusion

The empirical findings support the relevance of equity volatility, leverage, and long-term equity momentum in explaining corporate credit spreads.

However, the explanatory contribution of structural risk factors does not consistently translate into incremental out-of-sample forecasting performance.

Existing spread valuation measures provide a more competitive starting point for directional credit spread forecasting. Structural factors are therefore most useful as complementary analytical inputs for assessing the risks underlying existing credit spread compensation.

The research illustrates the distinction between explaining credit risk and predicting credit repricing, while providing a framework for integrating equity market information into fundamental credit research and fixed-income portfolio analysis.

### Data Availability

This research utilizes proprietary Bloomberg financial data. Access and redistribution of underlying datasets are subject to applicable licensing agreements and institutional policies.

### References

Merton, R. C. (1974). On the Pricing of Corporate Debt: The Risk Structure of Interest Rates. *The Journal of Finance, 29*(2), 449–470. https://doi.org/10.1111/j.1540-6261.1974.tb03058.x


### Author

**Anne Akpabio**  
Carlson School of Management, University of Minnesota

Portfolio Construction · Quantitative Investment Research · Fixed Income · Risk Analytics

[LinkedIn](https://www.linkedin.com/in/anne-akpabio/)
