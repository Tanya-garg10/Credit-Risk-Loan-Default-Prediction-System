# 📊 Credit Risk & Loan Default Prediction System

## 📌 Project Overview
This project simulates a real-world **credit risk assessment system** used by banks, NBFCs, and fintech companies to evaluate loan applications.  
The objective is to predict whether a customer will **repay the loan or default**, while also explaining **why a customer is risky**.

Unlike basic ML projects, this system focuses on:
- Risk analysis
- Feature engineering
- Model comparison
- Business-driven decision making
- Explainability (model transparency)

## 🎯 Business Objective
To help financial institutions:
- Reduce loan default risk
- Improve loan approval decisions
- Identify high-risk customers early
- Create data-driven lending policies

**Target Variable:**
- `loan_paid_back`
  - `1` → Loan Paid Back (Non-Default)
  - `0` → Loan Not Paid Back (Default)

## 📂 Dataset Description
The dataset contains customer demographic, financial, and credit behavior information.

### Key Features:
- Age  
- Gender  
- Marital Status  
- Education Level  
- Employment Status  
- Annual & Monthly Income  
- Debt-to-Income Ratio  
- Credit Score  
- Loan Amount & Purpose  
- Interest Rate & Loan Term  
- Installment Amount  
- Credit Utilization  
- Delinquency History  
- Public Records  

## 🔄 Project Workflow

### 1️⃣ Data Cleaning & Preprocessing
- Handled missing numerical values using **median**
- Handled missing categorical values using **mode**
- Ensured clean, model-ready dataset

### 2️⃣ Exploratory Data Analysis (EDA)
- Credit score vs loan repayment analysis
- Employment status vs default rate
- Income and loan distribution analysis
- Correlation heatmap for numerical features

### 3️⃣ Feature Engineering
Created risk-focused features:
- EMI to Income Ratio
- Credit Utilization Ratio
- Income Buckets (Low / Medium / High)

### 4️⃣ Model Building & Comparison
Trained and evaluated multiple models:
- Logistic Regression
- Decision Tree
- Random Forest

### 5️⃣ Model Evaluation Metrics
- Accuracy
- Precision
- Recall
- Confusion Matrix

### 6️⃣ Model Explainability
- Logistic Regression coefficients
- Random Forest feature importance
- Identification of top default risk drivers

## 📊 Model Performance (Sample)

| Model | Accuracy | Precision | Recall |
|------|----------|-----------|--------|
| Logistic Regression | 0.88 | 0.89 | 0.96 |
| Decision Tree | 0.89 | 0.89 | 0.99 |
| Random Forest | 0.89 | 0.88 | 0.99 |

**Selected Model:** Random Forest  
(Best balance of performance and stability)

## 🔍 Key Risk Indicators
- Low credit score
- High EMI-to-income ratio
- High credit utilization
- Previous delinquencies
- Longer loan tenure

## 💡 Business Recommendations
- Reject applicants with EMI-to-income ratio above 45%
- Enforce stricter checks for low credit score customers
- Apply risk-based pricing for high-risk borrowers
- Limit loan tenure for customers with weak credit profiles

## 🛠️ Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## 📁 Project Deliverables
- Jupyter Notebook (`.ipynb`)
- EDA visualizations
- Feature engineering pipeline
- Model comparison & evaluation
- Business insights & recommendations
- GitHub repository

## 🚀 Why This Project Stands Out
- Real banking & fintech use case
- Focus on **decision-making**, not just prediction
- Strong emphasis on explainability
- Industry-relevant evaluation metrics
- Excellent interview discussion project


