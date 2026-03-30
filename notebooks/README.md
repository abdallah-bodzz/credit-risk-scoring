# Notebooks Overview

This folder contains the step‑by‑step analysis for the credit risk project.  
Run them in order – each notebook saves outputs that the next one expects.

## 01_eda_and_validation.ipynb  
- Load raw data, inspect structure, handle date parsing, create initial features (credit age, term months).  
- Remove identifiers, detect business‑rule violations, drop leakage columns.  
- Analyse missing values and target distribution.  
- **Output**: `data/processed/01_result_df.csv`

## 02_feature_engineering.ipynb  
- Perform final cleaning: drop redundant columns, cap outliers, create missing flags.  
- Engineer new features: ratio features (payment‑to‑income, revolving utilisation), binning (credit age), interactions (dollar risk, term‑interest), risk score.  
- One‑hot encode low‑cardinality categoricals; keep high‑cardinality for target encoding.  
- **Output**: `data/processed/02_feature_engineered_df.csv`

## 03_model_comparison.ipynb  
- Split data, target‑encode high‑cardinality features (purpose, state, emp_length).  
- Build pipelines for Logistic Regression, Random Forest, XGBoost, LightGBM.  
- Tune hyperparameters using `GridSearchCV` (optimised for PR‑AUC).  
- Evaluate models on test set (ROC, PR‑AUC, loss reduction).  
- **Outputs**: `artifacts/models/*.pkl`, `artifacts/models/test_predictions.npz`, `artifacts/models/X_test_encoded.pkl`, `artifacts/models/y_test.pkl`

## 04_calibration_and_threshold.ipynb  
- Assess raw probability calibration (reliability curves).  
- Apply Platt scaling and isotonic regression on a validation split.  
- Define business cost function (FN = default loss, FP = processing cost).  
- Find threshold that minimises total cost for each model.  
- Select best model (Logistic Regression, original).  
- **Outputs**: `artifacts/models/final_model.pkl`, `artifacts/models/optimal_threshold.txt`

## 05_business_impact.ipynb  
- Load final model and test data.  
- Compute financial impact per 10,000 loans (baseline loss, net benefit, ROI).  
- Run sensitivity analysis over LGD and FP cost ranges (heatmap).  
- Compare against simple rules (DTI, interest rate).  
- Bootstrap portfolio simulation for confidence intervals.  
- **Outputs**: `reports/business_impact_summary.md`, `artifacts/threshold_report.json`, `reports/figures/` (all figures)