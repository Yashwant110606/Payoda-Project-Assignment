# Spaceship Titanic Prediction using XGBoost

## Project Overview

This project predicts whether passengers aboard the Spaceship Titanic were transported to an alternate dimension using machine learning. The solution uses the XGBoost Classifier with feature engineering, missing value handling, and model evaluation techniques.

---

## Dataset

Competition: Spaceship Titanic

Dataset Files:
- train.csv
- test.csv
- sample_submission.csv

Target Variable:
- Transported (True / False)

---

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Google Colab

---

## Machine Learning Algorithm

- XGBoost Classifier (Extreme Gradient Boosting)

---

## Feature Engineering

The following features were created during preprocessing:

- GroupSize from PassengerId
- Deck, CabinNum, and Side from Cabin
- TotalSpend from spending-related features
- IsAlone feature
- Surname extracted from Name
- Label Encoding for categorical variables

---

## Missing Value Handling

- Numerical features filled using Median
- Categorical features filled using Mode
- Spending columns filled with 0 where applicable

---

## Model Evaluation

The model was evaluated using:

- Validation Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Log Loss

Cross Validation:
- Stratified 5-Fold Cross Validation

---

## Project Workflow

1. Load Dataset
2. Data Preprocessing
3. Handle Missing Values
4. Feature Engineering
5. Label Encoding
6. Train-Test Split
7. Model Training using XGBoost
8. Model Evaluation
9. Cross Validation
10. Generate submission.csv
11. Submit to Kaggle

---

## Output

The model generates:

submission.csv

Format:

PassengerId,Transported

---

## How to Run

1. Open Google Colab.
2. Upload:
   - train.csv
   - test.csv
   - sample_submission.csv
3. Run all notebook cells.
4. Download the generated submission.csv.
5. Submit the file to Kaggle.

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Log Loss

---

## Author

Yashwanth
