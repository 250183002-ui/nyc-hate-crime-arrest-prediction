# nyc-hate-crime-arrest-prediction
# NYC Hate Crime Arrest Prediction

## Overview
This project uses logistic regression to predict whether an NYC hate-crime complaint has a recorded arrest ID based on complaint-related features.

The dataset was obtained from NYC Open Data (NYPD Hate Crimes).

## Objectives
- Explore and prepare the dataset.
- Define a binary target variable based on recorded arrest IDs.
- Compare a simple logistic regression model with a full model.
- Evaluate model performance using accuracy, precision, recall, F1-score and specificity.
- Apply L2 regularization and compare different values of C using cross-validation.
- Analyze the impact of classification thresholds.

## Methods
- Data cleaning and preprocessing
- Complaint-level aggregation
- Stratified train-test split (70/30)
- StandardScaler
- One-hot encoding
- Logistic Regression
- L2 regularization
- 5-fold stratified cross-validation
- Confusion matrix and classification metrics

## Main Results
- Test accuracy: 74.17%
- Precision: 71.6%
- Recall: 62.48%
- F1-score: 0.667
- Selected regularization parameter: C = 1

The full model outperformed the majority-class baseline of 58.53% accuracy.

## Files
- `HW2_Aitzhanova_Ayazhan.ipynb` — notebook with data preprocessing, model training, evaluation and analysis.
- `report.pdf` — detailed project report.

## Data Source
[NYPD Hate Crimes – NYC Open Data](https://data.cityofnewyork.us/Public-Safety/NYPD-Hate-Crimes/bqiq-cu78/about_data)

## Limitations
A recorded arrest ID does not necessarily mean that an arrest did not occur when the ID is missing. The target reflects recorded data in the downloaded dataset. This model identifies statistical patterns and does not establish causality or assess individual cases.

---

*Academic project for SDS 307 – Modern Regression Analysis.*
