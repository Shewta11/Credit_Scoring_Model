# Credit Scoring Model

## 📌 Project Overview

This project builds a machine learning-based Credit Scoring Model to predict an individual's creditworthiness using historical financial data.

The model classifies customers into:

- `0` → Bad Credit
- `1` → Good Credit

Three classification algorithms were implemented and compared:

- Logistic Regression
- Decision Tree
- Random Forest

The models were evaluated using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.

---

## 🎯 Objective

The objective of this project is to predict credit risk based on customer financial and demographic information.

The model uses features such as:

- Credit amount
- Loan duration
- Age
- Credit history
- Checking account status
- Savings
- Employment duration
- Housing
- Loan purpose
- Installment rate

---

## 📊 Dataset

The project uses the German Credit dataset containing **1,000 customer records** and **20 input features**.

The target variable is:

`credit_risk`

Where:

- `0` = Bad Credit
- `1` = Good Credit

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- GitHub

---

## 🔍 Project Workflow

### 1. Data Loading

The dataset was loaded using Pandas.

### 2. Exploratory Data Analysis

The dataset was analyzed for:

- Missing values
- Duplicate records
- Data types
- Numerical statistics
- Categorical distributions
- Target distribution
- Outliers

### 3. Data Preprocessing

The following preprocessing techniques were used:

- Separation of features and target
- Train-test split
- One-Hot Encoding for categorical features
- Standard Scaling for numerical features

The data was divided into:

- 80% Training data
- 20% Testing data

### 4. Machine Learning Models

Three classification algorithms were trained:

#### Logistic Regression

Used as the baseline classification model.

#### Decision Tree

Used to model decision-making patterns through tree-based rules.

#### Random Forest

Used as an ensemble model containing multiple decision trees.

---

## 📈 Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

### Model Comparison

| Model | Accuracy | ROC-AUC | Bad Credit Recall | Bad Credit F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 70.5% | 75.94% | 45% | 48% |
| Decision Tree | 68.5% | 67.99% | 22% | 29% |
| **Random Forest** | **74.0%** | **78.54%** | 42% | **49%** |

---

## 🏆 Best Model

Random Forest achieved the best overall performance.

### Random Forest Results

- Accuracy: **74.0%**
- ROC-AUC: **78.54%**
- Bad Credit Precision: **60%**
- Bad Credit Recall: **42%**
- Bad Credit F1-Score: **49%**

Random Forest was selected as the final model because it achieved the highest accuracy and ROC-AUC among the tested models.

---

## 🔎 Feature Importance

The most important features identified by the Random Forest model included:

1. Credit Amount
2. Duration
3. Age
4. Checking Account Status
5. Installment Rate
6. Present Residence
7. Savings
8. Loan Purpose
9. Credit History

The results indicate that financial and demographic characteristics contain useful information for predicting credit risk.

---

## 🔮 Prediction

The final Random Forest model can predict the credit risk of a new customer.

Example:

```text
Credit Risk: Good Credit
Confidence: 89.0%