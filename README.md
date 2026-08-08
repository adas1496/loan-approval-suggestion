# Loan Approval Prediction

**Predicting Loan Default Risk using Machine Learning Algorithms**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-35495E?style=for-the-badge&logo=xgboost&logoColor=white)

---

## 📋 Project Overview

This project predicts whether a borrower will default on a loan (`not.fully.paid`) using a real-world lending dataset.  

I systematically implemented and compared multiple algorithms starting from basic Decision Trees to advanced Boosting methods, while also handling class imbalance.

**Dataset:** Lending Club Loan Data (9,578 records)

---

## 🔍 Key Algorithms Covered

- Decision Tree (Gini Index vs Entropy)
- Random Forest
- AdaBoost
- Gradient Boosting
- XGBoost

---

## 📊 Model Comparison

| Model                    | Accuracy | Class 1 Recall | Notes |
|-------------------------|----------|----------------|-------|
| Decision Tree (Gini)    | 84%      | 0.04           | Baseline |
| Decision Tree (Entropy) | 83%      | 0.01           | Slightly worse than Gini |
| Random Forest           | 84%      | 0.00           | Heavily biased towards majority class |
| AdaBoost                | 84%      | 0.01           | Weak performance on minority class |
| Gradient Boosting       | 83%      | 0.04           | Similar to Decision Tree |
| **XGBoost**             | **84%**  | **0.09**       | Best among all models |

> **Note:** The dataset is highly imbalanced (Default rate ≈ 16%). Improving Class 1 (Default) Recall was the main challenge.

---

## 🛠️ Techniques Used

- Feature Engineering (`log_int_rate`, `credit_history_length`)
- One-Hot Encoding for categorical features
- Class Imbalance Handling (Class Weight + Threshold Tuning)
- Model Evaluation using Classification Report, Confusion Matrix, and Precision-Recall Curve

---

## 📈 Key Insights

- Higher interest rates and more recent credit inquiries increase the chance of default.
- Small business loans have the highest default rate.
- High FICO score and meeting credit policy significantly reduce default risk.
- Tree-based models struggle with highly imbalanced data without proper handling.

---

## 🗂️ Project Structure
loan-approval-prediction/
├── notebooks/
│   └── Loan_Approval_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore

---

## 🚀 How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/adas1496/loan-approval-prediction.git
   cd loan-approval-prediction

2. Install dependencies
   pip install -r requirements.txt

3. Open and run the notebook
   jupyter notebook notebooks/Loan_Approval_Prediction.ipynb

👤 Author
Aman Das
Aspiring AI/ML Engineer

 ⭐**Show Your Support**
 
 If you found this project useful, please give it a star!⭐ 
