# British Airways Customer Booking Prediction

## Project Overview

This project was completed as part of the **British Airways Data Science Virtual Experience Program on Forage**.

The objective is to build a machine learning model that predicts whether a customer will complete a flight booking based on historical booking information.

The project covers data exploration, preprocessing, Random Forest classification, model evaluation, cross-validation, and feature importance analysis.

## Business Objective

The goal is to understand customer booking behavior and identify factors that can help predict booking completion.

This can help British Airways improve customer targeting and develop more effective marketing strategies.

## Dataset

The dataset contains **50,000 customer booking records** with 14 features, including:

* Number of passengers
* Sales channel
* Trip type
* Purchase lead
* Length of stay
* Flight hour
* Flight day
* Route
* Booking origin
* Extra baggage preference
* Preferred seat selection
* In-flight meal preference
* Flight duration

### Target Variable

`booking_complete`

* `0` → Booking not completed
* `1` → Booking completed

The dataset contains approximately **85% incomplete bookings and 15% completed bookings**, indicating class imbalance.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook / Google Colab

## Exploratory Data Analysis

The project explored:

* Booking completion distribution
* Purchase lead distribution
* Sales channel
* Trip type
* Number of passengers
* Flight duration
* Booking origin
* Customer preferences

## Machine Learning

A **Random Forest Classifier** was used to predict booking completion.

### Workflow

```text
Data Exploration
       ↓
Data Preprocessing
       ↓
Feature / Target Separation
       ↓
One-Hot Encoding
       ↓
Train-Test Split
       ↓
Random Forest Classifier
       ↓
Model Evaluation
       ↓
Cross Validation
       ↓
Feature Importance
```

## Model Evaluation

The model was evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix
* 5-Fold Cross Validation

Because the dataset is imbalanced, accuracy was not considered the only measure of model performance.

## Feature Importance

The Random Forest identified the following as the top predictive features:

1. Purchase Lead
2. Flight Hour
3. Length of Stay
4. Number of Passengers
5. Flight Duration
6. Booking Origin – Malaysia
7. Wants In-Flight Meals
8. Booking Origin – Australia
9. Wants Preferred Seat
10. Flight Day – Monday

`purchase_lead` was the most influential feature in the trained Random Forest model.

## Business Insights

* Purchase lead was the most influential feature in the model.
* Flight hour and length of stay were also important predictors.
* Number of passengers and flight duration contributed to booking prediction.
* Booking origin, particularly Malaysia and Australia, appeared among the top predictive features.
* Customer preferences such as in-flight meals and preferred seats also contributed to the model's predictions.

These insights can help British Airways better understand customer booking behavior and support more targeted marketing strategies.

## Future Improvements

* Handle class imbalance using SMOTE or class weighting.
* Tune Random Forest hyperparameters.
* Compare additional models such as Logistic Regression, XGBoost, and LightGBM.
* Perform additional feature engineering.
* Explore additional evaluation metrics and model optimization.

## Skills Demonstrated

* Exploratory Data Analysis
* Data Cleaning
* Data Preprocessing
* One-Hot Encoding
* Machine Learning
* Random Forest Classification
* Model Evaluation
* Cross Validation
* Feature Importance Analysis
* Business Insight Generation

## Acknowledgement

This project was completed as part of the **British Airways Data Science Virtual Experience Program hosted on Forage**.
