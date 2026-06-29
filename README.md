# Muddleville Morning Routine Prediction

## Overview

This project predicts whether a citizen of Muddleville will have a **Good Day** or **Bad Day** based on their morning routine and daily habits.

The project demonstrates a complete end-to-end machine learning workflow, including exploratory data analysis (EDA), data preprocessing, model development, cross-validation, performance evaluation, and business insights.

> **Note:** This project uses a synthetic dataset created for assessment purposes.

---

## Business Problem

Small daily habits such as sleep duration, coffee consumption, exercise, commute distance, and screen time can influence overall productivity and mood.

The objective is to predict whether a person is likely to have a good day using these behavioral features.

---

## Dataset

- Records: 500
- Features: 13
- Target Variable:
  - `good_day`
    - 1 = Good Day
    - 0 = Bad Day

Features include:

- Sleep Hours
- Coffee Consumption
- Alarm Snoozes
- Exercise
- Mood Score
- Screen Time
- Commute Distance
- Weather
- Age Group
- Keys Found

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Machine Learning Workflow

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Feature Encoding
- Train-Test Split
- Logistic Regression
- Random Forest
- Stratified K-Fold Cross Validation
- Model Evaluation
- Business Insights

---

## Models Used

- Logistic Regression
- Random Forest Classifier

Evaluation metrics:

- Accuracy
- Precision
- Recall
- F1 Score

---

## Key Insights

- Sleep duration significantly influences daily outcomes.
- Excessive screen time negatively impacts productivity.
- Mood score and commute distance are strong predictors.
- Exercise contributes positively to the likelihood of a good day.

---

## Results

The models successfully learned behavioral patterns within the synthetic dataset and were evaluated using multiple performance metrics and cross-validation.

---

## Project Structure

```
├──README.md
├── muddleville_mornings.csv
└── surviving-morning-routine.ipynb
```

---

## Author

**Naga Vikram**

