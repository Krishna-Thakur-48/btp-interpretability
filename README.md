# Interpretability vs Performance in Tabular ML

## Overview
This project studies the trade-off between interpretability and predictive performance in tabular machine learning using the NHANES dataset. The task is to predict diabetes status using a small set of clinically meaningful features.

The goal is to evaluate whether interpretable models can achieve performance comparable to black-box models.

---

## Dataset
- Source: NHANES 2017–2018
- Samples: ~2500
- Features:
  - Age
  - Gender
  - BMI
  - Systolic BP
  - Diastolic BP
- Target: Diabetes (binary)

---

## Models Used
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Explainable Boosting Machine (EBM)

---

## Evaluation Metrics
- Accuracy
- ROC AUC
- Precision
- Recall
- F1 Score

Threshold tuning was applied due to class imbalance.

---

## Key Results

| Model                  | Accuracy | ROC AUC | F1 Score |
|------------------------|----------|---------|----------|
| Logistic Regression    | 0.72     | 0.82    | 0.42     |
| Decision Tree          | 0.66     | 0.78    | 0.40     |
| Random Forest          | 0.83     | 0.82    | 0.48     |
| XGBoost                | 0.77     | 0.82    | 0.44     |
| EBM                    | 0.76     | 0.82    | 0.46     |

**Observation:**  
Interpretable models (especially Logistic Regression and EBM) perform competitively with black-box models.

---

## Project Structure

```bash
btp-interpretability/
│
├── data/              # Raw and processed datasets
├── notebooks/         # Jupyter notebooks (EDA, modeling)
├── results/           # Plots and outputs
├── report/            # Final LaTeX report
├── src/               # Utility scripts (if any)
├── requirements.txt
└── README.md