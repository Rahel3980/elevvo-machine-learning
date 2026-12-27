# Task 2: Loan Approval Prediction

## Problem

Predict whether a loan application will be **Approved** or **Rejected**.
Rejected is the positive class.

## Data

Loan-Approval-Prediction-Dataset (Kaggle): 4269 applications,
62% approved and 38% rejected.

## Approach

1. Data audit (28 negative residential asset values treated as missing)
2. Univariate, bivariate and correlation analysis
3. Encoding and stratified 80/20 split
4. Logistic regression and decision tree
5. Class weights and SMOTENC
6. Hyperparameter tuning and a random forest comparison

## Results (test set, Rejected class)

| Model                   | Precision | Recall    | F1        | Accuracy  |
| ----------------------- | --------- | --------- | --------- | --------- |
| Decision tree           | 0.972     | 0.950     | 0.961     | 0.971     |
| **Tuned decision tree** | **0.981** | **0.957** | **0.969** | **0.977** |

CIBIL (credit) score is the main predictor.

## Limitations

The model copies past decisions and does not measure repayment. The data may be
synthetic. The test set was used twice.

## How to run

```bash
pip install pandas numpy scikit-learn imbalanced-learn matplotlib jupyter
```

Then open `Loan_Approval.ipynb` from this folder and select **Run All**.
