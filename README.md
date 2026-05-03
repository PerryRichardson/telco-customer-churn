# Telco Customer Churn Prediction

A machine learning project that predicts customer churn for a telecom
company using the IBM Telco Customer Churn dataset.

## Overview

Customer churn happens when a subscriber cancels their service. This
project builds and compares two classification models, logistic regression
and random forest, to identify customers likely to churn. The goal is to
give the business enough warning to step in before losing those customers.

## Dataset

- Source: IBM Telco Customer Churn dataset
- 7032 customer records after cleaning
- 20 features including tenure, monthly charges, and service type
- Target variable: Churn (1 = churned, 0 = stayed)

## What the notebook covers

- Data inspection and cleaning
- Feature engineering and dummy variable encoding
- Correlation heatmap, tenure histogram, scatter plot, and box plot
- Min-max scaling and train/test split (75/25)
- Logistic regression and random forest models
- Confusion matrix, precision, and recall comparison

## Results

| Model               | Accuracy | Precision | Recall |
|---------------------|----------|-----------|--------|
| Logistic Regression | 79.12%   | 0.619     | 0.518  |
| Random Forest       | 79.35%   | 0.648     | 0.454  |

Logistic regression is the better fit for this task. Its higher recall
means it catches more actual churners, which matters more than avoiding
the occasional false alarm in a retention context.

## Requirements

- Python 3.x
- pandas, numpy, matplotlib, seaborn, scikit-learn

## Usage

Open `telco_customer_churn.ipynb` in Jupyter or VS Code and run all cells.