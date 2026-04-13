# Heart Disease Predictor

## Problem
Predict whether a patient has heart disease
based on 13 clinical features.

## Dataset
- Source: UCI Heart Disease
- Rows: 302 clean patients
- Features: 13

## Results
| Model               | Accuracy | ROC-AUC |
|---------------------|----------|---------|
| Logistic Regression | 80.3%    | 0.881   |
| Random Forest       | 75.4%    | 0.861   |

## Key Findings
- Younger patients (avg 52) more likely to have disease
- Max heart rate strongest predictor
- Simple model won on small dataset

## How to Run
pip install scikit-learn pandas numpy matplotlib
python heart_disease_project.py

## Tech Stack
Python, Pandas, Scikit-learn, Matplotlib