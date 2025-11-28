# 📁 Machine Learning Coursework – Final Assignments
This repository contains the completed machine learning assignments for the course.  
It includes code notebooks, final reports, dataset files (if permitted), and supporting documents.

---

# 🧠 Assignment 1 — Loan Default Prediction (FinSecure)

## 📌 Objective
Develop a predictive model to estimate whether a loan will be **paid back in full** or **default**, using borrower demographic, financial, and loan-related features.  
The business goal is to support the loan approval team with a data-driven risk assessment tool.

## 🧾 Deliverables
- `assignment1.ipynb` — Full Jupyter Notebook with preprocessing, model development, ROC-AUC evaluation, and subgroup fairness analysis.
- `FINAL PROJECT REPORT 1.pdf` — Formal write-up containing:
  - Problem formulation  
  - Preprocessing pipeline  
  - Model selection & tuning  
  - ROC-AUC evaluation  
  - Subgroup analysis (education_level + loan_purpose)  
- Dataset: `loan_data.csv` *(if allowed for submission)*

## 🛠 Methods Used
- Missing value imputation  
- One-Hot Encoding for categorical variables  
- StandardScaler for numeric features  
- Logistic Regression & Random Forest  
- RandomizedSearchCV for optimization  
- Evaluation metric: **ROC-AUC**  
- Fairness analysis by:
  - `education_level`
  - `loan_purpose` (top 3 & bottom 3)

## 🎯 Final Model
- **Random Forest Classifier**
- Achieved high ROC-AUC on test set
- Subgroup performance presented to ensure fairness

---

# 🛒 Assignment 2 — Customer Churn Prediction (Turkish E-commerce Marketplace)

## 📌 Objective
Predict which customers are at risk of **churning** (not purchasing again within 90 days).  
The goal is to enable targeted retention campaigns.

## 🧾 Deliverables
- `assignment2.ipynb` — Full churn prediction notebook with feature engineering, PR-AUC–optimized model, and fairness analysis.
- `FINAL PROJECT REPORT 2.pdf` — Formal project report including:
  - Churn definition  
  - Leakage-free snapshot creation  
  - RFM & behavioral features  
  - Preprocessing pipeline  
  - Two model families (Logistic Regression + Random Forest)  
  - PR-AUC optimization  
  - Threshold selection using Precision–Recall curve  
  - Device_Type & City subgroup evaluation  
- Dataset: `marketplace_transactions.csv` *(if allowed)*

## 🛠 Methods Used
- Snapshot creation (last transaction before cutoff: 2023-12-27)
- 90-day churn horizon  
- Feature engineering:
  - Recency, Frequency, Monetary
  - Behavior metrics (Session Duration, Pages Viewed)
  - Device usage patterns
  - Product & price features
  - Delivery time & rating
- Preprocessing using ColumnTransformer  
- Model families:
  - Logistic Regression
  - Random Forest
- Hyperparameter tuning using **PR-AUC**
- Threshold selection from Precision–Recall curve  
- Subgroup analysis:
  - `Device_Type` (Mobile, Desktop, Tablet)
  - `City` (Top 3 & Bottom 3 by PR-AUC)

## 🎯 Final Model
- **Random Forest Classifier** (best PR-AUC)
- Threshold chosen around **0.35** to optimize marketing efficiency
- Subgroup fairness metrics reported

---

# 📂 Repository Structure

├── Assignment 1/
│ ├── assignment1.ipynb
│ ├── FINAL PROJECT REPORT 1.pdf
│ ├── loan_data.csv (if allowed)
│ └── README.md

├── Assignment 2/
│ ├── assignment2.ipynb
│ ├── FINAL PROJECT REPORT 2.pdf
│ ├── marketplace_transactions.csv (if allowed)
│ └── README.md

├── Question.md
└── readme.md (this file)

yaml
Copy code

---

# ▶️ How to Run the Notebooks

1. Install dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib
Open Jupyter:

bash
Copy code
jupyter notebook
Run:

assignment1.ipynb → Loan Default Prediction

assignment2.ipynb → Churn Prediction

Ensure the CSV datasets are placed in the same folder as the notebooks.

📧 Contact
For any questions related to the assignments, please reach out to the author.
