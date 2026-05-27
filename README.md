# ASD Prediction — ML Analysis of Children's Health

## Overview
A machine learning study identifying key predictors of **Autism Spectrum Disorder (ASD)** among U.S. children using data from the **2019 National Survey of Children's Health (NSCH)**.

## Key Results
| Model | ROC-AUC | Accuracy | Recall |
|---|---|---|---|
| Logistic Regression | 0.9136 | 83.4% | 89.8% |
| LASSO | 0.9167 | 82.7% | 90.2% |
| Elastic Net | 0.9166 | 83.1% | 89.5% |
| Random Forest | 0.8369 | 88.1% | 61.5% |
| XGBoost | 0.9131 | 85.1% | 85.1% |

## Top Predictors (Consistent Across All Models)
- 🏥 **Special health care needs status** — strongest predictor
- 👶 **Child age** — ASD diagnosis increases with age
- 👦 **Sex (Male)** — 80.5% of ASD cases were male (4:1 ratio)
- 🏠 **Household language** — significant association
- 💰 **Income-to-poverty ratio** — socioeconomic factor

## Dataset
- **Source:** 2019 National Survey of Children's Health (NSCH), U.S. Census Bureau
- **Sample Size:** 29,309 children with complete outcome data
- **Outcome:** ASD diagnosis (binary: Yes/No) — variable K2Q35A
- **Prevalence:** 2.96% (868 ASD cases)

## Methods
- **Models:** Logistic Regression, LASSO, Elastic Net, Random Forest, XGBoost
- **Split:** 70/30 train-test with fixed random seed
- **Evaluation:** ROC-AUC, PR-AUC, Accuracy, Precision, Recall, Brier Score, Calibration
- **Tools:** R (`glm`, `glmnet`, `randomForest`, `xgboost`, `pROC`, `yardstick`)

## Repository Structure
```
├── FinalCode_Katta_Nikitha.Rmd       # Full R analysis code
├── FinalDataset_Katta_Nikitha.csv    # Cleaned analytic dataset
├── FinalReport_Katta_Nikitha.pdf     # Final research report
├── DataDictionary_Katta_Nikitha.xlsx # Variable definitions
└── 2019_NSCH__2_.zip                 # Raw NSCH survey data
```

## Author
**Nikitha Katta** — MS Computer & Information Sciences, University of Delaware  
[LinkedIn](https://linkedin.com/in/nikitha-k-01564722a) · [Portfolio](https://nikitha2116.github.io/-nikithakatta.github.io/)
