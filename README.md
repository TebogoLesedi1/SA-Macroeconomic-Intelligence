# SA Macroeconomic Intelligence
### Inflation, Monetary Policy & Exchange Rate Analysis in South Africa

## Overview

SA Macroeconomic Intelligence is an end-to-end data engineering and economic research project focused on investigating the relationship between inflation, monetary policy and exchange rate movements in South Africa.

The project examines how changes in the South African Consumer Price Index (CPI), the South African Reserve Bank (SARB) repo rate and the ZAR/USD exchange rate interact over time.

Using historical macroeconomic data from January 2000 onwards, the project aims to develop a reproducible data pipeline, conduct exploratory and econometric analysis, build short-term inflation forecasting models and communicate findings through an interactive Power BI dashboard.

Microsoft Fabric serves as the primary data platform for data ingestion, transformation, storage and analytical processing through the `lh_sa_macro` Lakehouse.

The project combines data engineering, applied economics, time-series analysis and machine learning to explore the transmission of monetary policy and exchange rate movements into consumer inflation.

---

## Project Objectives

The primary objectives are to:

- Develop an end-to-end macroeconomic data pipeline using Microsoft Fabric.
- Integrate historical South African inflation, monetary policy and exchange rate datasets.
- Implement a Medallion Architecture for structured data ingestion and transformation.
- Develop a monthly analytical dataset using a Star Schema.
- Investigate relationships between inflation, repo rate movements and exchange rate fluctuations.
- Examine potential lagged relationships and monetary policy transmission effects.
- Develop and evaluate short-term inflation forecasting models.
- Present economic trends, analytical findings and forecasting results through Power BI.

## Research Objective

To investigate the relationship between South African inflation, interest rates and exchange rate movements, and evaluate whether monetary policy and exchange rate variables improve short-term inflation forecasting.

### Research Questions

1. How has South African headline inflation evolved over time?
2. What relationship exists between rand depreciation and changes in consumer inflation?
3. How have changes in the SARB repo rate coincided with inflation movements?
4. Are there observable lagged relationships between exchange rate movements, interest rates and inflation?
5. How does monetary policy interact with inflation across different economic periods?
6. Can exchange rate and interest rate variables improve inflation forecasts compared with models using historical inflation alone?

---

## Project Status

**Current Stage:** Data Engineering and Data Validation

The project is currently focused on acquiring, validating and preparing historical South African macroeconomic datasets for integration into Microsoft Fabric.

### Development Progress

| Component | Status |
|---|---|
| Project scope and research objectives | Completed |
| CPI dataset acquisition | Completed |
| SARB repo rate dataset acquisition | Completed |
| ZAR/USD exchange rate dataset acquisition | Completed |
| Historical data validation | In Progress |
| Bronze Layer ingestion | Completed |
| Silver Layer transformations | Completed |
| Gold Layer modelling | Completed |
| Exploratory Data Analysis | In Process |
| Econometric Analysis | Planned |
| Inflation Forecasting | Planned |
| Power BI Dashboard | Planned |

![SA Macroeconomic Intelligence Pipeline — Microsoft Fabric Task Flow](image/work_flow/fabric_task_flow.png.png)

### Upcoming Milestones

1. Complete historical dataset validation and standardisation.
2. Finalise Bronze Layer ingestion into the Microsoft Fabric Lakehouse.
3. Implement Silver Layer transformations and data quality checks.
4. Develop Gold Layer analytical tables using a Star Schema.
5. Conduct exploratory and econometric analysis.
6. Develop and evaluate short-term inflation forecasting models.
7. Build an interactive Power BI dashboard.
8. Document research findings and project limitations.

*Project statuses will be updated as development progresses. Components will only be marked as completed once their implementations and outputs have been validated.*

---

## Data Sources

The project uses publicly available macroeconomic datasets from official and recognised data providers.

| Dataset | Source | Key Variables |
|---|---|---|
| Consumer Price Index (CPI) | Statistics South Africa (Stats SA) | CPI index, headline inflation, monthly inflation |
| Repo Rate | South African Reserve Bank (SARB) | Historical repo rate, prime lending rate |
| Exchange Rate | FRED / South African Reserve Bank | ZAR/USD exchange rate observations |

### Analysis Period

January 2000 onwards, subject to the latest available observations across the individual datasets.

Each source dataset retains its own observation period. The integrated Gold Layer dataset will be aligned to the latest common month with sufficiently complete observations.

### Data Preparation and Methodology

To maintain consistency and analytical reliability:

- Monthly observations will be standardised using a consistent date format.
- Repo rate observations will represent the policy rate in force at the end of each month.
- Exchange rate observations will be aggregated using documented monthly average and month-end methodologies.
- CPI inflation measures will retain their original definitions and calculation periods.
- Missing observations, duplicates and inconsistent data types will be identified during transformation.
- Source metadata and ingestion timestamps will be retained where available.
- Historical observations will be validated against their original data providers.

Historical repo rate changes will be checked against official SARB records before being treated as validated observations.

### Inflation Target Regime

South Africa's inflation-target framework changed in November 2025.

The analytical model will account for the historical and revised target regimes rather than applying one inflation target across the entire observation period.

| Period | Inflation Target |
|---|---|
| February 2000 – 11 November 2025 | 3%–6% target range |
| From 12 November 2025 | 3% point target, with a tolerance band of ±1 percentage point |

The target regime will be represented in the Gold Layer to support historical comparisons of inflation performance against the applicable target.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Data Platform | Microsoft Fabric |
| Data Ingestion | Fabric Data Factory, PySpark Notebooks |
| Data Storage | OneLake, Fabric Lakehouse, Delta Tables |
| Data Transformation | Python, SQL, PySpark |
| Data Engineering | ETL/ELT, Medallion Architecture, Star Schema |
| Data Analysis | Python, Pandas, NumPy |
| Econometric Analysis | Statsmodels, SciPy |
| Machine Learning | Scikit-learn, XGBoost |
| Data Visualisation | Power BI |
| Version Control | Git, GitHub |

---

## Data Architecture

The project follows a Medallion Architecture implemented within the Microsoft Fabric Lakehouse `lh_sa_macro`, using the `dbo` schema.

### 1. Bronze Layer: Raw Data Ingestion

Notebook: `notebooks/bronze_layer/01_ingest_sa_macro_bronze.ipynb`

The Bronze Layer stores the original macroeconomic observations ingested from the source datasets.

Responsibilities:

- Ingest raw CPI, repo rate and exchange rate datasets.
- Preserve original observations and source values.
- Retain source metadata and ingestion timestamps where available.
- Store ingested datasets as Delta tables.
- Establish a traceable foundation for downstream transformations.

Target tables:

| Table | Description |
|---|---|
| `bronze_cpi` | Raw consumer price index observations |
| `bronze_repo_rate` | Raw historical repo rate observations |
| `bronze_zar_usd_detail` | Detailed exchange rate observations |
| `bronze_zar_usd_full` | Full exchange rate dataset |

### 2. Silver Layer: Data Cleaning and Standardisation

Notebook: `notebooks/silver_layer/02_silver_transformation.ipynb`

The Silver Layer transforms raw observations into consistent, validated datasets suitable for analytical processing.

Responsibilities:

- Standardise column names and data types.
- Convert dates into a consistent monthly format.
- Create `year_month` and `month_start` fields.
- Handle missing values and duplicate observations.
- Validate measurement units and historical values.
- Identify unexpected changes and anomalous observations.
- Align CPI, repo rate and exchange rate datasets by month.

Target tables:

| Table | Description |
|---|---|
| `silver_cpi` | Cleaned CPI and inflation observations |
| `silver_repo_rate` | Standardised monthly monetary policy observations |
| `silver_exchange_rate` | Cleaned and aggregated exchange rate observations |

### 3. Gold Layer: Analytical Modelling

Notebook: `notebooks/gold_layer/03_gold_modelling.ipynb`

The Gold Layer develops curated analytical datasets using a Star Schema.

The primary objective is to create an integrated monthly macroeconomic dataset suitable for statistical analysis, forecasting and Power BI reporting.

Target tables:

| Table | Description |
|---|---|
| `gold_dim_date` | Date dimension containing calendar attributes |
| `gold_fact_macro_monthly` | Integrated monthly macroeconomic observations and analytical features |

#### Feature Engineering

The Gold Layer will include derived economic indicators and analytical features.

**Inflation Features**
- `cpi_yoy_pct`
- `cpi_mom_pct`
- `cpi_3m_rolling_avg`
- `cpi_yoy_lag3m`
- `cpi_yoy_lag6m`

**Exchange Rate Features**
- `usd_zar_monthly_avg`
- `usd_zar_month_end`
- `usd_zar_mom_pct`
- `usd_zar_yoy_pct`
- `usd_zar_yoy_lag3m`
- `usd_zar_yoy_lag6m`
- `usd_zar_12m_rolling_avg`

**Monetary Policy Features**
- `repo_rate_pct`
- `prime_rate_pct`
- `repo_rate_mom_change_bps`
- `repo_rate_lag3m`
- `repo_rate_lag6m`
- `monetary_policy_action`
- `real_repo_rate_pct`

**Inflation Target Features**
- `inflation_target_pct`
- `inflation_target_lower_pct`
- `inflation_target_upper_pct`
- `inflation_target_gap`
- `inflation_target_regime`
- `sarb_target_status`

The real repo rate will be calculated using observed inflation and clearly identified as an ex-post measure.

The monetary policy action variable will distinguish between rate increases, decreases and unchanged policy rates, while retaining the distinction between observed monthly movements and actual policy decisions.

---

## Analytical Approach

### 1. Exploratory Data Analysis

Notebook: `notebooks/econometric_analysis/04_econometric_analysis.ipynb`

Exploratory analysis will investigate the historical behaviour of the three macroeconomic indicators.

Areas of investigation:

- Historical CPI and headline inflation trends.
- Repo rate and prime lending rate movements.
- Rand appreciation and depreciation.
- Inflation target performance.
- Correlations between inflation, monetary policy and exchange rate movements.
- Economic trends across different macroeconomic regimes.

### 2. Econometric Analysis

Notebook: `notebooks/econometric_analysis/04_econometric_analysis.ipynb`

The econometric component investigates potential relationships between the selected economic variables.

Planned techniques include:

| Technique | Purpose |
|---|---|
| Pearson Correlation | Examine linear relationships |
| Augmented Dickey-Fuller (ADF) | Test for stationarity |
| KPSS Test | Complement stationarity analysis |
| Cross-Correlation | Explore potential lagged relationships |
| Granger Causality | Examine predictive precedence between variables |
| Vector Autoregression (VAR) | Investigate interactions between macroeconomic time series |
| Autoregressive Distributed Lag (ARDL) | Examine short-run and long-run relationships where appropriate |

The analysis will investigate:

- Potential exchange rate pass-through into consumer inflation.
- The relationship between repo rate changes and subsequent inflation movements.
- Lagged relationships between monetary policy and inflation.
- Differences in macroeconomic relationships across historical periods.
- The influence of structural changes and different inflation-target regimes.

Econometric results will be interpreted with consideration of stationarity, endogeneity, structural breaks and the limitations of observational data.

Granger causality will be interpreted as evidence of predictive precedence rather than proof of economic causation.

### 3. Inflation Forecasting

Notebook: `notebooks/forecasting/05_inflation_forecasting.ipynb`

The forecasting component evaluates whether incorporating exchange rate and monetary policy variables improves short-term South African inflation predictions.

#### Planned Model Comparisons

| Model | Features |
|---|---|
| Baseline Model | Naive or seasonal naive forecast |
| Model A | Historical inflation variables |
| Model B | Historical inflation and exchange rate variables |
| Model C | Historical inflation, exchange rate and repo rate variables |

Potential forecasting approaches include:

- Linear Regression
- Autoregressive models
- Random Forest
- XGBoost

#### Forecasting Evaluation

Models will be evaluated using chronological training and testing periods to avoid data leakage.

Where appropriate, rolling-origin validation will be used to assess model stability across different forecasting periods.

Evaluation metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

Forecasting experiments will consider multiple prediction horizons, including one-month, three-month and six-month forecasts.

All predictor variables will be restricted to information available at the forecast origin. Future exchange rate or repo rate observations will not be used as though they were already known.

Model performance will be compared against the baseline to determine whether additional macroeconomic variables provide measurable predictive value.

### 4. Power BI Dashboard

The final analytical outputs will be presented through an interactive Power BI dashboard connected to the Gold Layer datasets.

The dashboard will contain four analytical sections:

**Economic Overview**
- Headline inflation trends.
- CPI movements.
- Repo rate history.
- Key macroeconomic indicators.

**Exchange Rate Analysis**
- Historical ZAR/USD movements.
- Rand appreciation and depreciation.
- Monthly and annual exchange rate changes.
- Exchange rate and inflation relationships.

**Monetary Policy Analysis**
- Historical repo rate adjustments.
- Prime lending rate trends.
- Inflation relative to the applicable target.
- Real repo rate movements.
- Monetary policy and inflation relationships.

**Inflation Forecasting**
- Historical versus forecast inflation.
- Forecasting model comparisons.
- MAE and RMSE performance.
- Forecast horizon analysis.

---

## Repository Structure

```text
SA-Macroeconomic-Intelligence/
│
├── cpi_datasets/
│   └── Consumer_Price_Index_CPI.csv
│
├── repo_rate/
│   └── south_africa_repo_rates_monthly_2000_2026.csv
│
├── rand_dollar_exchange_rate/
│   └── daily-rand-dollar-exchange-rates-in-south-africa-full-dataset.csv
│
├── notebooks/
│   │
│   ├── bronze_layer/
│   │   └── 01_ingest_sa_macro_bronze.ipynb
│   │
│   ├── silver_layer/
│   │   └── 02_silver_transformation.ipynb
│   │
│   ├── gold_layer/
│   │   └── 03_gold_modelling.ipynb
│   │
│   ├── econometric_analysis/
│   │   └── 04_econometric_analysis.ipynb
│   │
│   └── forecasting/
│       └── 05_inflation_forecasting.ipynb
│
├── sql/
│   ├── validation/
│   └── analytical_queries/
│
├── src/
│   ├── ingestion/
│   ├── transformations/
│   └── forecasting/
│
├── tests/
│   ├── test_data_quality.py
│   └── test_transformations.py
│
├── docs/
│   ├── data_dictionary.md
│   ├── methodology.md
│   └── data_sources.md
│
├── powerbi/
│
├── requirements.txt
└── README.md
```

---

## Data Quality and Validation

Data quality is an important part of the project because the reliability of the economic analysis depends on the accuracy and consistency of historical observations.

The pipeline will incorporate validation checks for:

- Missing monthly observations.
- Duplicate records.
- Invalid dates and inconsistent date formats.
- Unexpected changes in repo rate values.
- CPI and inflation calculation consistency.
- Exchange rate aggregation accuracy.
- Data type and measurement unit consistency.
- Alignment of monthly observations across datasets.

Historical changes and derived economic indicators will be checked against their original source definitions.

The project will preserve raw observations separately from cleaned and transformed datasets to support reproducibility and traceability.

---

## Project Limitations

The analysis uses historical observational data and does not establish economic causality by itself.

Several external factors, including international oil prices, food prices, electricity costs, global monetary policy and supply-chain disruptions, may also influence South African inflation.

The initial project focuses on CPI, repo rate and exchange rate movements. Additional macroeconomic variables may be incorporated in future iterations.

Forecasting performance will depend on historical data quality, model assumptions, economic regime changes and the availability of predictor variables at the time forecasts are generated.

---

## Expected Outcomes

The project aims to deliver:

1. An end-to-end macroeconomic data pipeline implemented using Microsoft Fabric.
2. A structured historical dataset integrating South African inflation, monetary policy and exchange rate indicators.
3. A validated monthly analytical dataset using a Star Schema.
4. Exploratory and econometric findings on relationships between selected macroeconomic variables.
5. Comparative short-term inflation forecasting models.
6. An interactive Power BI dashboard communicating the analytical results.
7. A reproducible research workflow documenting data sources, transformations, methodologies and findings.

## Future Enhancements

Potential extensions include:

- Incorporating international oil prices and global economic indicators.
- Analysing food and energy inflation separately.
- Investigating monetary policy transmission across different economic regimes.
- Exploring additional time-series forecasting techniques.
- Automating scheduled data ingestion and pipeline monitoring.
- Implementing incremental data processing and data quality alerts.

---

## Technologies and Tools

- Microsoft Fabric
- Fabric Data Factory
- OneLake and Delta Lake
- Python and PySpark
- SQL
- Pandas and NumPy
- Statsmodels and SciPy
- Scikit-learn and XGBoost
- Power BI
- Git and GitHub

---

## Project Report

The project includes a technical and analytical report documenting the data engineering architecture, Medallion pipeline, econometric methodology and inflation forecasting experiments.

The report presents the forecasting results across 61 chronological test observations, compares the performance of persistence, Ridge Regression and HistGradientBoostingRegressor models, and discusses the implications of incorporating exchange rate and monetary policy variables into short-term inflation forecasting.

**Key finding:** A one-month inflation persistence baseline achieved the lowest forecasting error (MAE: 0.3082; RMSE: 0.4016), outperforming all evaluated supervised models.

📄 **[Read the SA Macroeconomic Intelligence Project Report](reports)**

## Author

**Tebogo Lesedi**

BSc Mathematical Sciences | Computer Science & Mathematics

Interests: Data Engineering, Applied Economics, Econometrics, Data Science and Business Intelligence.

[GitHub](https://github.com/TebogoLesedi1)

---

*SA Macroeconomic Intelligence is an independent data engineering and economic research project exploring the interaction between inflation, monetary policy and exchange rate movements in South Africa.*
