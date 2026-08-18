# Bank Marketing Term Deposit Prediction

## Problem
Predict whether a bank customer will subscribe to a term deposit based on marketing campaign data.

## Dataset
UCI Bank Marketing Dataset (~41,000 records, 21 features)

## Approach
- Cleaned and label-encoded categorical features
- Handled class imbalance using stratified train-test split and class weighting
- Trained and compared Logistic Regression and Random Forest classifiers
- Evaluated using precision, recall, and F1-score (accuracy alone is misleading on imbalanced data)

## Results
| Model | Accuracy | F1 (subscribed class) | Recall (subscribed class) |
|-------|----------|------------------------|------------------------------|
| Logistic Regression | 86% | 0.58 | 0.89 |
| Random Forest | 92% | 0.56 | 0.46 |

## Key Insight
Call duration was the single strongest predictor of subscription, followed by macroeconomic indicators (Euribor rate, number of employees) and customer age — suggesting campaign timing and call engagement matter more than demographics alone.

## How to Run
Open `notebook.ipynb` in Google Colab or Jupyter and run all cells.
