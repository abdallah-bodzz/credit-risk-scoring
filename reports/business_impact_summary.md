# Business Impact Summary – Credit Risk Model

## Problem
A lending portfolio of 10,000 loans faces a 15.1% default rate, resulting in $5.9M expected loss.  
We built a model to reject high‑risk applications while approving as many good loans as possible.

## Model & Threshold
- **Model** : Logistic Regression (original probabilities, no calibration)  
- **Threshold** : 0.285 – optimised to minimise total cost (FN = default loss, FP = processing cost)

## Cost Assumptions
| Cost Type           | Amount   | Explanation                         |
|---------------------|----------|-------------------------------------|
| FN (missed default) | $3,884   | average loan × 35% LGD              |
| FP (rejected good)  | $300     | application processing cost only    |

## Performance (Test Set, n=11,544)
| Metric         | Value   |
|----------------|---------|
| ROC AUC        | 0.6868  |
| Recall         | 94.9%   |
| Precision      | 17.7%   |
| Approval Rate  | 84.9%   |

## Financial Impact (per 10,000 loans)
| Metric                          | Amount       |
|---------------------------------|--------------|
| Baseline loss (no model)        | $5,881,085   |
| Loss from defaults (model)      | $316,260     |
| Opportunity cost (rejected good)| $2,016,112   |
| **Total model cost**            | $2,332,372   |
| **Net benefit**                 | $3,548,713   |
| **ROI**                         | 152.2%       |
| 95% CI (bootstrap)              | $3.27M – $3.85M |

## Sensitivity
Net benefit remains positive across most realistic LGD (20–60%) and FP cost ($100–600) scenarios.  
The model adapts: threshold rises when profit margins are high, falls when LGD is high.

## Recommendations
1. **Deploy** with threshold 0.285.  
2. **Monitor** approval rate and default rate monthly.  
3. **Re‑optimise** threshold if cost assumptions change.  
4. **Retrain** quarterly or when population stability index exceeds 0.2.

---

*This model reduces expected loss by $5.56M while incurring only $2.02M in opportunity cost – a net gain of $3.55M per 10,000 loans.*