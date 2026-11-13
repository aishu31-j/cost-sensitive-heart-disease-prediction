# Cost-Sensitive Healthcare Classification

Exploring how asymmetric misclassification costs can influence machine learning model selection and decision thresholds in healthcare.

## Overview

This project investigates heart disease classification using machine learning, with particular emphasis on the unequal costs of false positives and false negatives.

Rather than optimising predictive accuracy alone, the project introduces a custom cost function that assigns a higher penalty to false negatives, reflecting the potential consequences of failing to identify patients at risk.

## What I Explored

- Exploratory data analysis and preprocessing
- Logistic Regression and XGBoost models
- Model evaluation using ROC-AUC
- Cost-sensitive threshold selection
- SHAP-based model interpretability

## Key Takeaway

A model's performance should be evaluated in the context of the problem it is solving. In healthcare classification, the threshold that minimises overall classification errors may not be the threshold that best reflects the relative costs of those errors.

## Limitations

This is a machine learning project using a publicly available dataset. The results are illustrative and are not intended for clinical use.