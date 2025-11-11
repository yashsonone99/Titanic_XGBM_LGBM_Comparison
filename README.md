# Titanic_XGBM_LGBM_Comparison
🚀 Comparative analysis of XGBoost and LightGBM models on the Titanic dataset — exploring feature engineering, model tuning, and performance evaluation for binary classification.
# 🚢 Titanic Survival Prediction using XGBoost & LightGBM

> **A comparative study of two powerful gradient boosting algorithms — XGBoost and LightGBM — applied on the Titanic dataset for survival prediction.**

---

## 🧭 Project Overview

This project demonstrates how **ensemble boosting models** like **XGBoost** and **LightGBM** can be leveraged for binary classification tasks.  
Using the Titanic dataset, we perform data preprocessing, exploratory data analysis (EDA), and model evaluation to compare both algorithms’ accuracy and efficiency.

---

## 🎯 Objectives

- Perform **EDA** to understand survival patterns.  
- Clean and preprocess categorical and numerical data.  
- Train models using **LightGBM** and **XGBoost**.  
- Evaluate and compare their performance using multiple metrics.  
- Visualize model comparison through bar charts.

---

## ⚙️ Tech Stack

| Category | Tools / Libraries |
|-----------|------------------|
| Language | Python |
| ML Models | XGBoost, LightGBM |
| Libraries | pandas, numpy, seaborn, matplotlib, scikit-learn |
| IDE / Platform | Google Colab / Jupyter Notebook |

---

## 📂 Files Included

| File | Description |
|------|-------------|
| `XGBM_AND_LGBM.ipynb` | Main notebook containing full workflow |
| `Titanic_train.csv` | Training dataset |
| `Titanic_test.csv` | Optional test dataset |
| `README.md` | This project documentation file |

---

## 🧪 Key Steps

### 1. Data Loading & Exploration
- Load the Titanic dataset.  
- Check data structure, missing values, and descriptive statistics.

### 2️. EDA (Exploratory Data Analysis)
- Visualized **Age**, **Fare**, and **Survival** distributions.  
- Plotted **Survival Rate by Sex, Class, and Embarkation Port**.  
- Explored correlations between numeric features.

### 3️. Data Preprocessing
- Imputed missing values.  
- Encoded categorical features using **Label Encoding**.  
- Split dataset into **train (80%)** and **test (20%)** sets.

### 4️. Model Training
- Built and trained **LightGBM** and **XGBoost** classifiers.  
- Compared accuracy, precision, recall, and F1-score.

### 5️. Evaluation & Comparison
- Generated classification reports.  
- Visualized performance comparison in a grouped bar chart.

---

## 📊 Model Performance Summary

| Metric | LightGBM | XGBoost |
|---------|-----------|----------|
| Accuracy | ~0.83 | ~0.82 |
| Precision | ~0.81 | ~0.80 |
| Recall | ~0.79 | ~0.77 |
| F1-Score | ~0.80 | ~0.78 |

> ⚡ **Insight:** LightGBM showed slightly better performance and faster training, while XGBoost handled complex interactions more robustly.
