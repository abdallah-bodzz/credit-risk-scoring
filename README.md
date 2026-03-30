# Credit Risk Scoring System

## Problem  
A lending portfolio with a 15.1% default rate leads to significant losses. Approving everyone is costly; rejecting everyone loses profit.  
The goal: **approve low‑risk applicants and decline high‑risk ones** to maximise net financial benefit.

## Data  
- Source: [Loan Default Dataset (Kaggle)](https://www.kaggle.com/datasets/joebeachcapital/loan-default)  
- 38,479 loans, 26 features after cleaning  
- Target: `repay_fail` (1 = default, 0 = repaid)

## Approach  

We structured the analysis as five sequential notebooks.  
A modular `src/` folder was planned but skipped to keep the narrative clear and the notebooks self‑contained. The code within each notebook follows best practices (functions, comments, reproducibility).

1. **Data Validation & EDA** (`01_eda_and_validation.ipynb`)  
   - Check data types, identify anomalies, handle date parsing, create initial features (credit age, term months).  
   - Remove identifiers, enforce business rules (positive income, valid loan amounts, etc.), drop leakage columns.  
   - Analyse missing values and target distribution.

2. **Feature Engineering** (`02_feature_engineering.ipynb`)  
   - Final cleaning: drop redundant columns, cap outliers, create missing flags.  
   - Engineer ratio features (payment‑to‑income, revolving utilisation), binning (credit age), interactions (dollar risk, term‑interest), risk score.  
   - One‑hot encode low‑cardinality categoricals; keep high‑cardinality for target encoding.

3. **Model Comparison** (`03_model_comparison.ipynb`)  
   - Target‑encode high‑cardinality features (purpose, state, emp_length).  
   - Build pipelines for Logistic Regression, Random Forest, XGBoost, LightGBM.  
   - Tune hyperparameters with `GridSearchCV` (optimised for PR‑AUC).  
   - Evaluate on test set (ROC, PR‑AUC, loss reduction).  
   - Save all models and test predictions.

4. **Calibration & Threshold Optimisation** (`04_calibration_and_threshold.ipynb`)  
   - Assess raw probability calibration (reliability curves).  
   - Apply Platt scaling and isotonic regression on a validation split.  
   - Define business cost function:  
     - **FN (missed default)** = average loan × LGD (35%) ≈ $3,884  
     - **FP (rejected good)** = application processing cost ≈ $300  
   - Find threshold that minimises total cost for each model.  
   - Select best model: Logistic Regression (original) with threshold **0.285**.  
   - Save final model and threshold.

5. **Business Impact** (`05_business_impact.ipynb`)  
   - Scale results to a portfolio of 10,000 loans.  
   - Compute baseline loss, net benefit, ROI.  
   - Run sensitivity analysis over LGD (20–60%) and FP cost ($100–600).  
   - Compare against simple rules (DTI >30%, int_rate >15%).  
   - Bootstrap portfolios to derive 95% confidence intervals.  
   - Generate `business_impact_summary.md` and `threshold_report.json`.

## Key Insights  

- **Optimal threshold is 0.285** (not 0.5) because a missed default costs 13× more than a rejected good loan.  
- **Net benefit per 10,000 loans**: $3.55M, with **152% ROI**.  
- **95% confidence interval** ($3.27M – $3.85M) confirms the benefit is statistically robust.  
- **Sensitivity**: positive net benefit across realistic LGD and FP cost ranges. The model adapts: threshold rises when profit margins are high, falls when LGD is high.  
- The ML model outperforms simple rules (DTI >30%, int_rate >15%) by capturing non‑linear risk combinations.

## Tools Used  

- Python 3.10+  
- pandas, numpy, scikit‑learn  
- XGBoost, LightGBM  
- category_encoders  
- matplotlib, seaborn  
- joblib, PyYAML  

## How to Run  

1. Clone the repository and navigate to the project root.  
2. Install dependencies:  
   ```bash
   pip install -r requirements.txt
   ```
3. Place the Kaggle CSV in `data/raw/Anonymize_Loan_Default_data.csv`.  
4. Run the notebooks in order:  
   - `01_eda_and_validation.ipynb`  
   - `02_feature_engineering.ipynb`  
   - `03_model_comparison.ipynb`  
   - `04_calibration_and_threshold.ipynb`  
   - `05_business_impact.ipynb`  

All outputs (cleaned data, models, figures, reports) are saved to `data/processed/`, `artifacts/`, and `reports/`.

## Project Structure  

```
credit-risk-scoring/
│
├── data/
│   ├── raw/                    # original CSV (gitignored)
│   └── processed/              # cleaned data from notebooks
│
├── notebooks/
│   ├── 01_eda_and_validation.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_model_comparison.ipynb
│   ├── 04_calibration_and_threshold.ipynb
│   ├── 05_business_impact.ipynb
│   └── README.md               # describes each notebook
│
├── artifacts/                  # saved models, scaler, threshold report
│   ├── models/
│   │   ├── final_model.pkl
│   │   ├── optimal_threshold.txt
│   │   ├── X_test_encoded.pkl
│   │   ├── y_test.pkl
│   │   └── ... (other model files)
│   ├── scaler.pkl
│   └── threshold_report.json
│
├── reports/
│   ├── figures/                # all plots (PNG)
│   └── business_impact_summary.md
│
├── config.yaml                 # parameters (paths, costs, thresholds)
├── requirements.txt
└── README.md
```

## Future Improvements  

A modular `src/` folder was part of the original plan but omitted to keep the focus on a clear analytical narrative. In a production setting, we would refactor:

- `src/validation.py` – data validation rules  
- `src/features.py` – feature engineering logic  
- `src/model.py` – training, evaluation, calibration  
- `src/business_metrics.py` – cost functions, threshold optimisation  

This would make the code easier to test and maintain, while the notebooks would then serve as documentation that imports and calls these modules.

---

**This project demonstrates a complete credit risk pipeline with a strong business focus – from raw data to deployable model with measurable financial impact.**