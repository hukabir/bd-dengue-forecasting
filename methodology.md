# Methodology: Bangladesh Dengue Forecasting & Severity Analysis

## 1. Refined Research Question
How accurately can lagged meteorological and historical surveillance features forecast dengue case counts/severity in Bangladesh, and how do linear/tree-based models compare across evaluation metrics?

## 2. Dataset Description
- **Source:** Repository `data/` directory (verify exact filenames in the notebook).
- **Features:** Date/time indicators, climate/weather variables (temperature, rainfall/precipitation, humidity), and prior case/severity indicators.
- **Target:** Dengue case count or severity indicator (confirm exact column name after inspection).
- **Size & Limitations:** Reporting delays, under-reporting of mild/untested cases, missing socioeconomic or vector-control variables, and leakage risk if lags are not computed chronologically.

## 3. Data Cleaning Plan
- Parse dates, sort chronologically, and check duplicates/missing values.
- Impute or drop missing values without leaking future observations.
- Standardize column names and numeric dtypes.

## 4. Feature Engineering Plan
- Add calendar features (month, quarter) if applicable.
- Build lag features (1-, 2-, 3-month lags) and rolling averages/sums.
- Use a strict time-based train/test split (no random shuffle).

## 5. Models & Rationale
- **Model 1:** Ridge / Linear Regression — fast, interpretable baseline.
- **Model 2:** Random Forest or HistGradientBoostingRegressor — captures non-linearities and lag interactions.

## 6. Evaluation Metrics
- **RMSE:** Penalizes large surge errors heavily.
- **MAE:** Shows average error in original case/severity units.
