# Machine Learning Prediction of Residential Property Sale Prices in Greater London

## Project Overview

This research investigates the predictive performance of linear and nonlinear machine learning regression models for residential property sale prices in Greater London using HM Land Registry Price Paid Data 2025.

## Dataset

- Source: HM Land Registry Price Paid Data 2025
- Original transactions: 1,004,363
- Greater London transactions: 111,360
- Final analytical dataset: 87,733 residential transactions
- Target variable: Residential property sale price (GBP)

Official dataset: https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads

## Machine Learning Models

- Linear Regression
- Random Forest Regression
- XGBoost Regression
- HistGradientBoosting Regression

## Chronological Data Partitioning

| Partition | Period | Observations |
|---|---|---:|
| Training | January–September 2025 | 66,572 |
| Validation | October–November 2025 | 14,762 |
| Testing | December 2025 | 6,399 |

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)
- Residual Analysis
- Geographical Prediction Error Analysis

## Experimental Results

| Model | Test MAE (£) | Test RMSE (£) | R² |
|---|---:|---:|---:|
| Linear Regression | 261,790.95 | 671,262.74 | 0.2580 |
| Random Forest | 236,701.24 | 650,643.27 | 0.3029 |
| XGBoost | 223,608.10 | 607,125.16 | 0.3930 |
| HistGradientBoosting | 213,087.76 | 653,772.89 | 0.2962 |

HistGradientBoosting achieved the lowest validation and independent test MAE, while XGBoost achieved the lowest test RMSE and highest R².

## Explainable Artificial Intelligence

SHAP was implemented to investigate global feature importance, individual feature contributions and local prediction explanations.

## Software and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- SciPy
- SHAP
- Joblib

## Repository Contents

- Python implementation
- Jupyter Notebook
- 40 experimental visualisations
- Experimental result tables
- Dataset acquisition instructions

## Reproducibility

Download the official 2025 Price Paid Data CSV, install the required Python libraries and execute the supplied notebook in Google Colab. The experimental random seed is fixed at 42.

## Research Limitations

The dataset excludes structural property attributes such as floor area, bedroom count, building condition and renovation quality. The experiment is also limited to transactions occurring during 2025.

## Acknowledgements

HM Land Registry is acknowledged for providing publicly available Price Paid Data.

This repository supports an academic dissertation in Data Science and Computational Intelligence at Coventry University.
