# Bank Term Deposit Subscription Prediction

## Project Overview

This project focuses on predicting whether a client of a Portuguese banking institution will subscribe to a term deposit. The dataset was collected from a direct marketing campaign, where each record represents a single client interaction.

The objective is to build a supervised machine learning classification model to predict the target variable `y` (subscription outcome: yes/no).

**Tech Stack:** Python, Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn  

---

## Dataset Description

- **Total Records:** 795.211  
- **Total Features:** 17 (16 predictors + 1 target variable)  
- **Data Type:** Mixed (Categorical and Numerical)  
- **Problem Type:** Binary Classification  

Each row represents a client contacted during a bank marketing campaign.

---

## Dataset Features

### Client Information

| Feature   | Description |
|------------|------------|
| age | Age of the client (numeric) |
| job | Type of job (categorical: "admin.", "blue-collar", "entrepreneur", etc.) |
| marital | Marital status ("married", "single", "divorced") |
| education | Education level ("primary", "secondary", "tertiary", "unknown") |
| default | Has credit in default? ("yes", "no") |
| balance | Average yearly balance in euros (numeric) |
| housing | Has a housing loan? ("yes", "no") |
| loan | Has a personal loan? ("yes", "no") |

---

### Campaign Information

| Feature   | Description |
|------------|------------|
| contact | Communication type ("unknown", "telephone", "cellular") |
| day | Last contact day of the month (1–31) |
| month | Last contact month ("jan"–"dec") |
| duration | Last contact duration in seconds (numeric) |
| campaign | Number of contacts during this campaign |
| pdays | Days since last contact from a previous campaign (-1 = not previously contacted) |
| previous | Number of contacts before this campaign |
| poutcome | Outcome of the previous marketing campaign ("unknown", "other", "failure", "success") |

---

## 🎯 Target Variable

| Feature | Description |
|----------|------------|
| y | Whether the client subscribed to a term deposit ("yes", "no") |

---

## Project Workflow

### 1️⃣ Exploratory Data Analysis (EDA)

- Analyzed class imbalance in the target variable  
- Visualized distributions of numerical features  
- Examined relationships between categorical features and subscription outcome  
- Identified key predictive variables  

### 2️⃣ Data Preprocessing

- Handled encoding (Binary, Ordinal, One-Hot Encoding)  
- Structured dataset for modeling  
- Train-test split  

### 3️⃣ Model Development

- Built classification models using Scikit-learn  
- Compared multiple algorithms  
- Hyperparameter tuning  
- Evaluated using:
  - Accuracy  
  - Recall   
  - Confusion Matrix  

### 4️⃣ Threshold Optimization

Instead of using the default classification threshold (0.5), the decision threshold was tuned to **0.4** to improve recall for the positive class.

**Results:**

- Recall (Positive Class): 79%  
- Improved detection of potential subscribers  

