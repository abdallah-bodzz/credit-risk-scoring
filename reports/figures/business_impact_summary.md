# Business Impact Summary — Credit Risk Model

**Model:** Logistic Regression (Original)
**Decision threshold:** 0.28
**Cost assumptions:** FN = $3,884 (default loss) | FP = $300 (processing cost)

## Performance (test set, n=11,544)

| Metric | Value |
|--------|-------|
| ROC AUC | 0.6868 |
| PR AUC | 0.27411095341587133 |
| Brier Score | 0.2207 |
| Precision | 17.68% |
| Recall (defaults caught) | 94.85% |
| Approval rate | 84.86% |

## Financial Impact (per 10,000 loans)

| Metric | Value |
|--------|-------|
| Baseline loss (no model) | $5,881,085 |
| Defaults caught | 1433 (94.6%) |
| Good loans rejected | 6720 |
| Net benefit after FP cost | $3,548,713 |
| ROI | 152.2% |
| 95% CI (bootstrap) | $3,271,407 – $3,848,035 |

## Sensitivity Note
Net benefit varies with LGD and application processing cost assumptions.
Sensitivity heatmap saved to reports/figures/sensitivity_heatmap.png.
Baseline scenario: LGD = 35%, FP cost = $300.

## Feature Integrity
This is an origination-time model. All features were available at loan
application. Post-origination payment fields (total_pymnt, last_pymnt_amnt,
total_rec_prncp, etc.) were excluded in Notebook 01.

## Statistical Note
Both bounds positive — model benefit is statistically robust.

## Recommendations
1. Deploy with threshold 0.28. Monitor approval rate and default rate monthly.
2. Re-optimise threshold if cost assumptions change (use NB04 cost function).
3. Retrain quarterly or when PSI (population stability index) > 0.2.
4. Next iteration: add external credit bureau scores (expected +0.05–0.10 AUC).
