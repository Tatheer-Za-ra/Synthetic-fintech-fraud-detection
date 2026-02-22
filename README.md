# 💳 Pakistan Digital Wallet Fraud Detection (Synthetic) — Rules + ML Hybrid

**A synthetic transaction dataset + notebook demonstrating fraud scoring, Top-K alerting, and a hybrid Rule → ML escalation workflow.**

This project simulates how fraud teams work in practice: rules generate noisy alerts, machine learning re-scores them, and only the highest-risk cases are escalated.

---



![Project Thumbnail](Thumbnail.png)

---

## 🎯 Project Objective
Build an educational fraud detection pipeline on synthetic digital-wallet transactions to demonstrate:
- **Imbalanced fraud classification**
- **Operational evaluation using Top-K alerts**
- **Hybrid fraud workflow** (Rule flag → ML ranking → analyst escalation)
- **False-positive reduction** through ML re-scoring

---

## 🔑 Key Components
- **Rule Engine Flag:** `isFlaggedFraud` (high recall, low precision baseline)
- **ML Risk Scoring:** probability-based fraud score (`predict_proba`)
- **Top-K Alerting:** treats only the top K highest-risk transactions as alerts
- **Hybrid Escalation:** rank rule-flagged alerts by ML score and escalate Top-K

---

## 🧩 Dataset Overview

**File:** `dummy_fraud_dataset.csv`  
**Target:** `isFraud` (0/1)  
**Rule Flag:** `isFlaggedFraud` (0/1)

### Columns

| Column | Description |
|---|---|
| **transaction_id** | Unique synthetic transaction ID |
| **step** | Synthetic time-step index (proxy for ordering/time) |
| **transaction_type** | Transaction category/type (e.g., IBFT-style transfers) |
| **amount** | Transaction amount (synthetic scale) |
| **nameOrig** | Synthetic sender identifier |
| **oldbalanceOrg** | Sender balance before transaction |
| **newbalanceOrg** | Sender balance after transaction |
| **nameDest** | Synthetic recipient identifier |
| **oldbalanceDest** | Recipient balance before transaction |
| **newbalanceDest** | Recipient balance after transaction |
| **channel** | Transaction channel (app/agent/online etc.) |
| **riskLevel** | Risk level indicator (synthetic) |
| **isFraud** | Fraud label (0/1) |
| **isFlaggedFraud** | Rule-based alert flag (0/1) |
| **disputeFlag** | Whether a dispute was raised (0/1) |
| **disputeStatus** | Current dispute status |
| **account_age_days** | Account age in days at transaction time |
| **customer_risk_score** | Synthetic customer risk score (0–100) |
| **CNIC_expiry_date** | CNIC expiry date proxy (identity validity feature) |
| **case_id** | Case identifier for dispute/ops grouping |
| **dispute_resolution** | Final dispute outcome/resolution |

> Full definitions and notes: `data_dictionary.md`

---

## ⚙️ Tools & Techniques
- **Python**
  - pandas, numpy
  - scikit-learn (preprocessing, Random Forest, metrics)
  - imbalanced-learn (SMOTE — optional)
  - xgboost (optional)
- **Preprocessing**
  - Numeric → `StandardScaler`
  - Categorical → `OneHotEncoder(handle_unknown="ignore")`
- **Leakage avoidance**
  - Identifier-like columns are excluded from ML features:  
    `transaction_id`, `nameOrig`, `nameDest`, `case_id`

---

## 🧠 Models & Evaluation
### Models
- **Random Forest** (class-weighted baseline)
- **Random Forest + SMOTE** (optional)
- **XGBoost** (optional with `scale_pos_weight`)

### Evaluation
- Standard: ROC-AUC, Precision, Recall, F1, Confusion Matrix  
- Operational: **Precision@K, Recall@K, FraudCaught** (Top-K alerting)

---

## 🧭 Workflow Summary
1) Load data and inspect fraud imbalance  
2) Train/test split with stratification  
3) Preprocess numeric + categorical features  
4) Train models and compute fraud risk scores  
5) Evaluate using Top-K alerting across multiple K values  
6) Hybrid simulation:
   - filter rule alerts (`isFlaggedFraud = 1`)
   - rank by ML risk score
   - escalate Top-K to reduce false positives

---

## 🚀 How to Use
1) Place files as follows:
   - `dummy_fraud_dataset.csv`
   - `Fraud_Detection_Project_cleaned.ipynb`
   
2) Open the notebook and update the dataset path if needed.
3) Run all cells to reproduce training, Top-K evaluation, and hybrid escalation.

---

## 📌 License
**CC0 / Public Domain** — free to use, modify, and share without restriction (attribution appreciated but not required).
