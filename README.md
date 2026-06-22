# TDA_ML_DL_Tasks
# Traffic Volume Prediction Using Ensemble Learning Algorithms (From Scratch)

## Overview

This project implements and compares three popular ensemble machine learning algorithms from scratch using only NumPy and Pandas:

* Random Forest Regressor
* AdaBoost Regressor
* XGBoost-Style Gradient Boosting Regressor

The models are trained on the Metro Interstate Traffic Volume Dataset to predict traffic volume based on weather conditions, date, and time-related features.

The objective is to understand the internal working of ensemble learning algorithms without relying on machine learning libraries such as Scikit-Learn, XGBoost, LightGBM, or CatBoost.

---

## Dataset

### Metro Interstate Traffic Volume Dataset

The dataset contains hourly traffic volume measurements collected from Interstate 94 in Minnesota along with weather and time-related information.

### Features

| Feature             | Description                |
| ------------------- | -------------------------- |
| temp                | Temperature                |
| rain_1h             | Rainfall in the last hour  |
| snow_1h             | Snowfall in the last hour  |
| clouds_all          | Cloud coverage             |
| weather_main        | Main weather category      |
| weather_description | Detailed weather condition |
| holiday             | Holiday indicator          |
| date_time           | Timestamp                  |
| traffic_volume      | Target variable            |

---

## Data Preprocessing

The following preprocessing steps were performed:

1. Missing values handled in holiday column.
2. Datetime feature converted into:

   * Hour
   * Day
   * Month
   * Weekday
3. One-Hot Encoding applied to:

   * Holiday
   * Weather Main
   * Weather Description
4. Original datetime column removed.
5. Dataset split into:

   * 80% Training Data
   * 20% Testing Data

---

## Models Implemented

### 1. Decision Tree Regressor

A custom Decision Tree Regressor was built using:

* Variance Reduction (MSE)
* Recursive Binary Splitting
* Maximum Depth Control
* Minimum Sample Split Threshold

This serves as the base learner for all ensemble methods.

---

### 2. Random Forest Regressor

Implemented using:

* Bootstrap Sampling
* Multiple Decision Trees
* Random Feature Selection
* Prediction Averaging

#### Advantages

* Reduces overfitting
* Improves generalization
* Handles non-linear relationships

---

### 3. AdaBoost Regressor (AdaBoost.R2)

Implemented using:

* Weighted Sampling
* Weak Decision Tree Learners
* Error-Based Weight Updates
* Weighted Prediction Aggregation

#### Advantages

* Focuses on difficult samples
* Improves prediction accuracy over individual trees

---

### 4. XGBoost-Style Gradient Boosting Regressor

Implemented using:

* Residual Learning
* Sequential Tree Building
* Learning Rate Shrinkage
* Gradient Boosting Framework

Note:

This implementation follows the core idea behind XGBoost but does not include advanced optimizations such as:

* Second-order gradients (Hessians)
* Regularization
* Tree Pruning
* Column Subsampling
* Sparse Data Optimization

Therefore, it is best described as:

**XGBoost-Inspired Gradient Boosting Regressor**

---

## Evaluation Metrics

The following metrics are used for comparison:

### Mean Absolute Error (MAE)

Measures average prediction error.

### Root Mean Squared Error (RMSE)

Penalizes larger prediction errors.

### R² Score

Measures how much variance in traffic volume is explained by the model.

Range:

* 1.0 → Perfect Prediction
* 0.0 → Predicting Mean Only
* Negative → Worse than Mean Prediction

---

## Results

| Model                           | MAE     | RMSE    | R² Score |
| ------------------------------- | ------- | ------- | -------- |
| Random Forest                   | 1141.35 | 1323.99 | 0.5572   |
| AdaBoost                        | 859.85  | 1040.67 | 0.7264   |
| XGBoost-Style Gradient Boosting | 427.12  | 633.22  | 0.8987   |

---

## Performance Analysis

### Random Forest

* Achieved moderate performance.
* Reduced variance compared to a single decision tree.
* Struggled to capture all complex traffic patterns.

### AdaBoost

* Improved performance significantly.
* Focused on difficult-to-predict samples.
* Produced lower prediction errors than Random Forest.

### XGBoost-Style Gradient Boosting

* Best performing model.
* Achieved the lowest MAE and RMSE.
* Explained approximately 90% of variance in traffic volume.

---

## Conclusion

Among the three ensemble methods implemented from scratch:

**XGBoost-Style Gradient Boosting Regressor achieved the best performance.**

Final Performance:

* MAE = 427.12
* RMSE = 633.22
* R² = 0.8987

The model successfully captures complex non-linear relationships in traffic data and demonstrates the effectiveness of gradient boosting techniques for regression tasks.

---

## Technologies Used

* Python
* NumPy
* Pandas

No machine learning libraries were used for model implementation.

---

## Project Structure

```text
.
├── traffic_models_from_scratch.py
├── Metro_Interstate_Traffic_Volume.csv
├── README.md
└── results/
```

---

## Future Improvements

* Full XGBoost implementation with Hessians
* Feature importance visualization
* Hyperparameter tuning
* Cross-validation
* Model serialization
* Real-time traffic prediction dashboard

---

## Author

Developed as part of a Machine Learning Week-3 Assignment focused on implementing ensemble learning algorithms from scratch and comparing their performance on a real-world traffic prediction dataset.
