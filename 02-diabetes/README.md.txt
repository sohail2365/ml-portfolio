# Diabetes Predictor

## Problem
Predict diabetes in Pima Indian women
based on 8 medical measurements.

## Dataset
- Source: Kaggle — Pima Indians Diabetes
- Rows: 768 patients
- Features: 8

## Special Handling
- 0 values replaced with median
  (medically impossible values)
- Winsorization for outliers
  (no data lost — all 768 rows kept)
- Threshold optimized to 0.35
  (medical: missing diabetes is dangerous)

## Results
| Metric   | Score |
|----------|-------|
| Accuracy | 73.4% |
| ROC-AUC  | 0.810 |
| Recall   | 59.3% |

## Key Findings
- Glucose most important feature (35.7%)
- BMI second most important (16.9%)
- Class imbalance handled via threshold tuning

## How to Run
pip install scikit-learn pandas numpy matplotlib
python diabetes_complete_project.py

## Tech Stack
Python, Pandas, Scikit-learn, Matplotlib, Seaborn