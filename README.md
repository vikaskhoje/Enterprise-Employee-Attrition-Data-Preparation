# Assignment 3541 — Enterprise Data Preparation for Employee Attrition

## Dataset
IBM HR Analytics Employee Attrition and Performance. Raw data: 1470 rows × 35 columns.

## Files
- `raw_employee_hr_dataset.csv` — original input dataset
- `clean_employee_hr_dataset.csv` — cleaned data plus engineered features
- `processed_employee_hr_dataset.csv` — scaled numeric and one-hot encoded categorical features; Attrition retained separately
- `missing_values_audit.csv` — missing-value audit
- `outlier_audit.csv` — IQR outlier audit
- `Data_Cleaning_Report.docx` — data cleaning report
- `Feature_Engineering_Report.docx` — feature engineering report
- `Pipeline_Documentation.md` — pipeline details and reuse instructions
- `employee_preprocessing_pipeline.joblib` — fitted sklearn preprocessing transformer
- `Enterprise_Data_Preparation_Assignment_3541.ipynb` — reproducible Google Colab notebook

## Important
The workflow documents the actual missing/duplicate checks. It does not fabricate deleted rows. Outliers are detected and reported, not automatically deleted. For machine-learning evaluation, fit preprocessing on training data only to avoid leakage.
