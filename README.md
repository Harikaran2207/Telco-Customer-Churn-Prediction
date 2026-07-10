# 📊 Telco Customer Churn Prediction

## 📌 Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. Predicting which customers are likely to leave helps businesses take proactive measures to improve customer retention.

This project performs an end-to-end analysis of customer churn using the IBM Telco Customer Churn dataset. It includes data cleaning, exploratory data analysis, feature engineering, machine learning model development, and business recommendations.

---

## 🎯 Objectives

- Analyze customer behavior and identify factors influencing churn.
- Perform comprehensive Exploratory Data Analysis (EDA).
- Build predictive machine learning models.
- Compare model performance.
- Generate business insights to support customer retention strategies.

---

## 📂 Dataset

**Dataset:** IBM Telco Customer Churn Dataset

The repository contains:

- **Original Dataset (.xlsx)** – Raw dataset downloaded from Kaggle.
- **Cleaned Dataset (.csv)** – Dataset after preprocessing and cleaning.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

# 📋 Project Workflow

### 1. Data Cleaning

- Checked dataset structure
- Identified missing values
- Removed duplicate records
- Converted data types
- Removed unnecessary and data leakage columns

---

### 2. Exploratory Data Analysis

The following factors were analyzed:

- Customer Churn Distribution
- Gender
- Senior Citizen
- Partner
- Dependents
- Contract Type
- Internet Service
- Payment Method
- Tenure
- Monthly Charges
- Tech Support
- Online Security
- Online Backup
- Streaming TV
- Streaming Movies
- Paperless Billing

Each analysis includes business observations and actionable insights.

---

### 3. Feature Engineering

- Converted categorical variables using One-Hot Encoding
- Split dataset into training and testing sets
- Standardized numerical features for Logistic Regression

---

### 4. Machine Learning Models

Three classification models were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

---

## 📈 Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | **80.53%** |
| Random Forest | **79.25%** |
| Decision Tree | **72.07%** |

**Best Performing Model:** Logistic Regression

---

## 📊 Key Business Insights

- Customers with **month-to-month contracts** have the highest churn rate.
- **Short-tenure customers** are more likely to leave.
- Customers without **Tech Support**, **Online Security**, and **Online Backup** churn significantly more often.
- **Electronic Check** users exhibit the highest churn among payment methods.
- Higher monthly charges are associated with increased churn.
- Demographic features such as **Gender** have minimal impact on churn.

---

## 💡 Business Recommendations

- Encourage customers to choose long-term contracts.
- Improve onboarding for new customers.
- Promote Tech Support and Online Security services.
- Encourage automatic payment methods.
- Offer personalized retention plans for high-risk customers.

---

## 📷 Project Visualizations

The project includes visualizations such as:

- Customer Churn Distribution
- Contract vs Churn
- Payment Method vs Churn
- Monthly Charges Distribution
- Feature Importance
- ROC Curve
- Model Accuracy Comparison

---

## 📁 Repository Structure

```
Telco-Customer-Churn-Prediction/
│
├── data/
│   ├── telco_customer_churn_original.xlsx
│   └── telco_customer_churn_cleaned.csv
│
├── images/
│   ├── churn_distribution.png
│   ├── contract_vs_churn.png
│   ├── payment_method_vs_churn.png
│   ├── feature_importance.png
│   ├── model_comparison.png
│   └── roc_curve.png
│
├── Telco_Customer_Churn.ipynb
├── README.md
└── requirements.txt
```

---

## ⭐ Project Highlights

- End-to-end Data Science workflow from raw data to predictive modeling.
- Comprehensive Exploratory Data Analysis with business insights.
- Comparison of multiple machine learning algorithms.
- Identification of key customer churn drivers.
- Professional project documentation and reproducible workflow.
- Actionable business recommendations for customer retention.

---

## Feature Importance

![Feature Importance](images/feature_importance.png)

---

## Model Comparison

![Model Comparison](images/model_comparison.png)

---

## ROC Curve

![ROC Curve](images/roc_curve.png)

---

## 📌 Conclusion

This project demonstrates a complete machine learning workflow for customer churn prediction. From data preprocessing and exploratory analysis to predictive modeling and business recommendations, the project provides insights that can help telecom companies identify customers at risk of churning and develop effective retention strategies.

---

## ⭐ If you found this project useful, consider giving the repository a star!