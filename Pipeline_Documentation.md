# Pipeline Documentation — Assignment 3541

## Project
Enterprise Data Preparation for Employee Attrition

## Dataset profile
- Source: IBM HR Analytics Employee Attrition and Performance CSV
- Raw shape: 1470 rows × 35 columns
- Duplicate rows detected: 0
- Missing cells before cleaning: 0
- Cleaned shape: 1470 rows × 40 columns (includes engineered features)

## Processing sequence
1. Load the source CSV with pandas.
2. Audit missing values and exact duplicate rows.
3. Remove exact duplicate rows only; do not invent missing-value fixes when none are needed.
4. Impute numeric columns with the median and categorical columns with the most frequent value if missing values exist.
5. Detect numeric outliers using the 1.5×IQR rule. Outliers are retained and reported rather than automatically deleted because valid employee values may be extreme.
6. Create available derived features: Age_Group, Tenure_Group (when YearsAtCompany exists), Income_Per_Year_of_Tenure (when MonthlyIncome and YearsAtCompany exist), Promotion_Wait_Flag, and Overtime_Flag (when source columns exist).
7. Exclude identifier/constant columns from the feature transformer: EmployeeNumber, EmployeeCount, Over18, StandardHours (when present).
8. Apply median imputation + StandardScaler to numeric predictors.
9. Apply most-frequent imputation + OneHotEncoder(handle_unknown='ignore') to categorical predictors.
10. Keep Attrition as an unscaled target column.
11. Export raw, cleaned, and transformed datasets and persist the fitted preprocessing transformer with joblib.

## Leakage note
The exported full-dataset transformed file is for this data-preparation assignment. For predictive modelling, split the data first and fit the preprocessing pipeline only on training data, then transform validation/test data.

## Reuse
```python
import joblib, pandas as pd
prep = joblib.load("employee_preprocessing_pipeline.joblib")
new_data = pd.read_csv("new_employee_rows.csv")
X_new = new_data.drop(columns=["Attrition", "EmployeeNumber", "EmployeeCount", "Over18", "StandardHours"], errors="ignore")
X_ready = prep.transform(X_new)
```
