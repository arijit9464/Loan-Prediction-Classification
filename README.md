# Loan Prediction using Logistic Regression

## Objective

Build a Multivariate Logistic Regression Classification model using feature selection and explain predictions using SHAP.

## Dataset

Loan Prediction Dataset

Target Variable:
Loan_Status

## Tasks Completed

- Train-Test Split
- Missing value handling using SimpleImputer
- Feature selection (Top features)
- Scaling using StandardScaler
- Logistic Regression model
- Accuracy evaluation
- Confusion Matrix
- Classification report
- SHAP explanation

## Libraries Used

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- shap

## Results

Accuracy: 0.788

Selected Features:
- Credit_History       
- Married 
- Education
- CoapplicantIncome
- LoanAmount

## Outputs

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

### SHAP Summary

![SHAP](images/shap_summary.png)