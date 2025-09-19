# Wine Quality Prediction - APR Assignment

## Ujjawal Sinha

## 2201CS73

## Overview

This project aims to build and evaluate machine learning models to predict wine quality. Using two datasets (red wine and white wine), we analyze:

- The distribution of wine quality ratings
- Correlations among physicochemical properties
- A binary classification: whether a wine is “good” (quality ≥ 7) or not
- Comparison of Logistic Regression vs Gaussian Naive Bayes
- Learning curves to analyze bias vs variance

---

## Dataset

- **Red Wine** and **White Wine** datasets
- Combined into a single table, with added “type” (red/white) column
- Binary target created: `good = 1` if quality ≥ 7, else `0`

---

## Steps to run

- Clone the repository
- Ensure the datasets are in Dataset/ folder (as CSV files).
- Run the Jupyter notebook wine-quality-prediction.ipynb.
