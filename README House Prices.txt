# House Prices Prediction using XGBoost

## Project Overview

This project predicts house sale prices using the Kaggle **House Prices - Advanced Regression Techniques** dataset. The objective is to build a regression model that accurately estimates house prices based on various property features.

The project includes data preprocessing, feature engineering, model training using XGBoost, evaluation, and generation of predictions for Kaggle submission.

---

## Dataset

Dataset: House Prices - Advanced Regression Techniques

Files Used:
- train.csv
- test.csv

Target Variable:
- SalePrice

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib

---

## Model Used

- XGBoost Regressor

Reason for Choosing XGBoost:
- High prediction accuracy
- Handles non-linear relationships effectively
- Works well with tabular datasets
- Provides feature importance
- Widely used in Kaggle competitions

---

## Data Preprocessing

The following preprocessing steps were performed:

- Removed duplicate records (if any)
- Handled missing values
- Applied median imputation for numerical features
- Applied most frequent imputation for categorical features
- One-Hot Encoding for categorical variables
- Removed significant outliers based on GrLivArea
- Applied log1p transformation to SalePrice

---

## Feature Engineering

A new feature was created:

TotalSF = TotalBsmtSF + 1stFlrSF + 2ndFlrSF

This feature represents the total usable floor area of the house.

---

## Model Training

The dataset was divided into:

- 80% Training Data
- 20% Validation Data

Cross Validation:

- 5-Fold Cross Validation

Model Parameters:

- n_estimators = 1000
- learning_rate = 0.03
- max_depth = 3
- subsample = 0.8
- colsample_bytree = 0.8
- random_state = 42

---

## Evaluation Metrics

The model was evaluated using:

- Cross Validation RMSE
- Validation RMSLE
- Mean Absolute Error (MAE)
- R² Score

---

## Feature Importance

The project extracts the top important features from the trained XGBoost model to understand which variables have the greatest impact on predicting house prices.

---

## Output

The trained model generates:

submission.csv

Format:

Id,SalePrice

This file can be directly submitted to the Kaggle competition.

---

## Project Structure

```
House-Prices/
│
├── train.csv
├── test.csv
├── submission.csv
├── README.md
└── HousePrices_XGBoost.ipynb
```

---

## How to Run

1. Open the notebook in Google Colab.
2. Install required libraries.
3. Upload train.csv and test.csv.
4. Run all notebook cells sequentially.
5. Generate submission.csv.
6. Submit the generated file to Kaggle.

---

## Future Improvements

- Hyperparameter tuning using GridSearchCV or Optuna
- Ensemble learning using LightGBM and CatBoost
- Advanced feature engineering
- Stacking multiple regression models

---

## Conclusion

This project demonstrates an end-to-end machine learning regression pipeline for predicting house prices using XGBoost. The workflow includes preprocessing, feature engineering, model training, evaluation, and prediction generation suitable for Kaggle submission.
