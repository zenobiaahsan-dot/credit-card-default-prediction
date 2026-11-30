# Credit Card Default Prediction

MBA Business Analytics | BSAN 7021 | Group 4

## Project overview
Predict next-month credit card default to help a Chief Risk Officer prioritize proactive customer outreach and risk management resources.

## Dataset
The UCI Default of Credit Card Clients dataset (Yeh & Lien, 2009), obtained through Kaggle, contains 30,000 customers and 25 original columns. The observed default rate is 22.1%.

[Original UCI dataset](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

## Methodology
- Clean undocumented categorical codes and remove customer identifiers.
- Engineer MONTHS_LATE, MAX_DELAY and AVG_UTIL.
- Explore repayment behavior, demographics and credit limits.
- Use a stratified 70/30 train/test split (random state 42).
- Standardize predictors within model pipelines and dummy-encode categorical variables.
- Tune kNN using five-fold stratified cross-validation and ROC-AUC; selected k = 85.
- Compare kNN and logistic regression against a majority-class baseline.

## Held-out test results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Baseline | 0.779 | 0.000 | 0.000 | 0.000 | 0.500 |
| kNN (k=85) | 0.810 | 0.638 | 0.324 | 0.430 | 0.760 |
| Logistic regression | 0.807 | 0.636 | 0.297 | 0.405 | 0.756 |

## Key findings
- Customers late in all six months defaulted at 70.3%, versus 11.7% for customers never late.
- MONTHS_LATE had the strongest observed correlation with default (0.398).
- kNN led the evaluated models on all reported test metrics, although its recall remains limited.
- Logistic regression offers interpretable coefficients; correlated predictors complicate individual coefficient interpretation.

## Business implications
Risk scores could support targeted outreach and payment-plan offers. Before deployment, evaluate threshold trade-offs, intervention costs, fairness across groups, and performance on more recent data. This historical academic analysis is not a production lending system.

## Run locally
1. Install Python and run `pip install -r requirements.txt`.
2. Obtain the Kaggle CSV named `UCI_Credit_Card.csv` and place it beside the notebook. The raw dataset is not included.
3. Run `jupyter notebook` and open `credit_default_phase1.ipynb`.

## Scope and contributors
Phase 1 includes exploratory analysis, kNN and logistic regression. Decision tree modeling and formal demographic exclusion testing are not included in the supplied notebook.

- Rachel Gaudette — Consultant
- Zenobia Ahsanuddin — Consultant
- Soluna Lim — Client

Academic group project. Confirm contributor permission before public release.
