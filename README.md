# Semiconductor Yield Analysis & Prediction

## Overview

This project analyzes semiconductor manufacturing data to identify the key process parameters affecting wafer yield and builds machine learning models to predict manufacturing yield before final testing.

The project follows an end-to-end data analytics workflow including data cleaning, exploratory data analysis (EDA), statistical testing, SQL analysis, feature engineering, regression modeling, model explainability, and business insights.

---

## Business Objectives

The analysis aims to answer the following questions:

- Which manufacturing tools are associated with the lowest yields?
- Does defect density increase with certain process parameters?
- Which technology node has the highest average yield?
- Which variables have the strongest relationship with final yield?
- Can wafers at high risk of failure be identified before final testing?

## Dataset
- Source: Kaggle
- Dataset: Semiconductor Yield Dataset
- Records: 1,250 wafers
- Features: 28 manufacturing and electrical parameters

Key variables include:

- Technology Node
- Manufacturing Tools
- Temperature
- Pressure
- Etch Rate
- Deposition Rate
- Defect Count
- Defect Density
- Critical Dimension
- Oxide Thickness
- Threshold Voltage (Vth)
- Leakage Current
- Yield

## Project Workflow

### 1. Data Cleaning

- Checked missing values
- Verified data types
- Converted process dates
- Removed identifier columns
- Checked duplicate records

### 2. Exploratory Data Analysis

- Distribution analysis
- Outlier detection
- Correlation analysis
- Manufacturing tool comparison
- Technology node comparison
- Defect analysis
- Yield distribution

### 3. Statistical Analysis

Performed statistical tests including:

- Shapiro-Wilk Test
- Kruskal-Wallis Test
- Chi-Square Test
- Spearman Correlation

### 4. SQL Analysis

Performed business-oriented SQL analysis using:

- Window Functions
- Common Table Expressions (CTEs)
- Ranking Functions
- Aggregate Analysis
- Manufacturing Tool Performance
- Technology Node Comparison

### 5. Feature Engineering

Created features using manufacturing process knowledge:

- Exposure × Dose
- Implant Energy × Tilt Angle
- Etch Rate / Deposition Rate
- Date-based features
- One-hot encoding for categorical variables

### 6. Machine Learning Models

The following regression models were evaluated:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

Evaluation metrics:

- MAE
- RMSE
- R² Score
- Adjusted R²
- 5-Fold Cross Validation

### 7. Model Explainability

Model interpretation performed using:

- XGBoost Feature Importance
- Permutation Importance
- SHAP Analysis

---

## Model Performance

| Model             | Test R² | Test RMSE | Test MAE |
|-------------------|---------|-----------|----------|
| Linear Regression | 0.607   | 0.1149    | 0.0909   |
| Random Forest     | 0.679   | 0.1038    | 0.0862   |
| Gradient Boosting | 0.689   | 0.1023    | 0.0841   |
| XGBoost           | 0.689   | 0.1022    | 0.0840   |

XGBoost achieved the best predictive performance and was selected as the final model.

---

## Key Findings

- Critical Dimension was the strongest predictor of semiconductor yield.
- Threshold Voltage (Vth) showed significant influence on yield prediction.
- Defect Count and Defect Density were strongly associated with reduced yield.
- Thickness Uniformity and Oxide Thickness were important manufacturing quality indicators.
- Tree-based ensemble models outperformed Linear Regression, indicating nonlinear relationships between manufacturing parameters and yield.
