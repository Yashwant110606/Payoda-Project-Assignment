# 🚀 Kaggle Machine Learning Projects

This repository contains solutions for two Kaggle Machine Learning competitions built using **Python**, **Scikit-learn**, and **XGBoost**. Each project follows a complete machine learning pipeline, including data preprocessing, feature engineering, model training, evaluation, and Kaggle submission generation.

---

# 📂 Projects Included

## 1️⃣ Spaceship Titanic

### 📖 Overview

The objective of this project is to predict whether passengers were transported to an alternate dimension during the Spaceship Titanic accident using passenger information and travel details.

### 🎯 Problem Type

Binary Classification

### 🧠 Model

- XGBoost Classifier

### 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

### ⚙️ Workflow

- Data Loading
- Feature Engineering
- Missing Value Handling
- Label Encoding
- Train-Test Split
- XGBoost Model Training
- Cross Validation
- Model Evaluation
- Feature Importance Analysis
- Submission File Generation

### 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Log Loss

### 📄 Output

```
submission.csv
```

---

## 2️⃣ House Prices – Advanced Regression Techniques

### 📖 Overview

This project predicts residential house prices using various property features. The solution includes preprocessing, feature engineering, model training using XGBoost, model evaluation, and Kaggle submission generation.

### 🎯 Problem Type

Regression

### 🧠 Model

- XGBoost Regressor

### 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib

### ⚙️ Workflow

- Data Loading
- Outlier Removal
- Target Transformation (`log1p`)
- Feature Engineering
- Missing Value Imputation
- One-Hot Encoding
- Pipeline Construction
- Model Training
- 5-Fold Cross Validation
- Model Evaluation
- Feature Importance Analysis
- Submission File Generation

### 🛠 Feature Engineering

Created a new feature:

```
TotalSF = TotalBsmtSF + 1stFlrSF + 2ndFlrSF
```

### 📊 Evaluation Metrics

- RMSE
- RMSLE
- MAE
- R² Score

### 📄 Output

```
submission.csv
```

---

# 💻 Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

---

# 📁 Repository Structure

```
Kaggle-ML-Projects/
│
├── SpaceShip_Titanic.ipynb
├── House_Prices.ipynb
├── README.md
│
├── Spaceship Titanic/
│   ├── train.csv
│   ├── test.csv
│   └── submission.csv
│
└── House Prices/
    ├── train.csv
    ├── test.csv
    └── submission.csv
```

---

# ▶️ Getting Started

### Clone the Repository

```bash
git clone https://github.com/your-username/Kaggle-ML-Projects.git
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

### Run the Projects

1. Open the notebooks in **Google Colab** or **Jupyter Notebook**.
2. Install the required libraries.
3. Upload the Kaggle datasets (`train.csv` and `test.csv`).
4. Run all notebook cells sequentially.
5. Generate the `submission.csv` file.
6. Submit the generated file to the corresponding Kaggle competition.

---

# 🔄 Machine Learning Pipeline

- Data Collection
- Data Preprocessing
- Missing Value Handling
- Feature Engineering
- Feature Encoding
- Model Building
- Cross Validation
- Model Evaluation
- Feature Importance Analysis
- Prediction Generation
- Kaggle Submission

---

# 🚀 Future Improvements

- Hyperparameter tuning using Optuna or GridSearchCV
- Ensemble models using XGBoost, LightGBM, and CatBoost
- SHAP-based model explainability
- Automated feature selection
- MLflow experiment tracking

---

# 🎯 Skills Demonstrated

- Machine Learning
- Classification
- Regression
- Data Preprocessing
- Feature Engineering
- Model Evaluation
- Cross Validation
- XGBoost
- Scikit-learn Pipelines
- Google Colab
- Kaggle Competition Workflow

---

# 👨‍💻 Author

**Yashwanth**

Machine Learning | Data Science | Python | XGBoost | Scikit-learn

This repository showcases practical end-to-end machine learning solutions for real-world Kaggle competitions using industry-standard workflows, from data preprocessing and feature engineering to model evaluation and submission generation.
