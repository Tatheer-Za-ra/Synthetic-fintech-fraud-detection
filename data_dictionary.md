# Data Dictionary — Pakistan Fintech Fraud Detection Dataset (Synthetic)

This document defines each column in `dummy_fraud_dataset.csv`, including meaning, type, and notes for analysis.

---

## 1) Targets & Rule Flags

### `isFraud`
- **Type:** int (0/1)
- **Meaning:** Fraud label used as the ML target.
- **Values:** 0 = non-fraud, 1 = fraud
- **Note:** Label is generated probabilistically (not purely deterministic).

### `isFlaggedFraud`
- **Type:** int (0/1)
- **Meaning:** Rule-engine alert flag (noisy baseline).
- **Values:** 0 = not flagged, 1 = flagged
- **Operational meaning:** Simulates rule systems with high recall and low precision.

---

## 2) Transaction Identifiers (IDs)

### `transaction_id`
- **Type:** string / int
- **Meaning:** Unique identifier per transaction (synthetic).
- **Modeling note:** Usually excluded from features.

### `nameOrig`
- **Type:** string
- **Meaning:** Synthetic sender identifier.
- **Modeling note:** Usually excluded from features.

### `nameDest`
- **Type:** string
- **Meaning:** Synthetic recipient identifier.
- **Modeling note:** Usually excluded from features.

### `case_id`
- **Type:** string / int
- **Meaning:** Synthetic case identifier (useful for dispute/ops grouping).
- **Modeling note:** Usually excluded from features.

---

## 3) Transaction Timing & Type

### `step`
- **Type:** int
- **Meaning:** Synthetic time step index (proxy for order/time progression).

### `transaction_type`
- **Type:** category (string)
- **Meaning:** Transaction category/type.
- **Example values:** `IBFT`, `CASH_OUT`, `PAYMENT`, `TRANSFER` *(examples; use your actual set)*
- **Note:** Fraud risk can differ by type depending on generation logic.

### `channel`
- **Type:** category (string)
- **Meaning:** Channel used for the transaction.
- **Example values:** `app`, `agent`, `online` *(examples; use your actual set)*

---

## 4) Amount & Balance Fields

### `amount`
- **Type:** float
- **Meaning:** Transaction amount (synthetic scale).

### `oldbalanceOrg`
- **Type:** float
- **Meaning:** Sender balance before the transaction.

### `newbalanceOrg`
- **Type:** float
- **Meaning:** Sender balance after the transaction.

### `oldbalanceDest`
- **Type:** float
- **Meaning:** Recipient balance before the transaction.

### `newbalanceDest`
- **Type:** float
- **Meaning:** Recipient balance after the transaction.

---

## 5) Risk & Customer/Account Features

### `riskLevel`
- **Type:** category / int (depends on your generation)
- **Meaning:** Synthetic risk level indicator for the customer/transaction.
- **Example values:** `low`, `medium`, `high` *(or numeric bands)*

### `account_age_days`
- **Type:** int
- **Meaning:** Age of the originating account in days at transaction time.

### `customer_risk_score`
- **Type:** int (0–100)
- **Meaning:** Synthetic risk score representing customer risk.

### `CNIC_expiry_date`
- **Type:** date / string
- **Meaning:** Synthetic CNIC expiry date (identity document validity proxy).
- **Use:** Can support “document expired / near expiry” risk features.

---

## 6) Dispute & Resolution Fields (Ops / Post-transaction)

### `disputeFlag`
- **Type:** int (0/1)
- **Meaning:** Whether a dispute was raised for the transaction.

### `disputeStatus`
- **Type:** category (string)
- **Meaning:** Current dispute status.
- **Example values:** `open`, `in_review`, `resolved`, `rejected` *(examples)*

### `dispute_resolution`
- **Type:** category (string)
- **Meaning:** Final resolution outcome.
- **Example values:** `refunded`, `chargeback`, `no_action`, `pending` *(examples)*

---

## 7) Schema Summary Table

| Column | Type | Description |
|---|---|---|
| transaction_id | id | Unique transaction identifier (synthetic) |
| step | int | Synthetic time step index |
| transaction_type | category | Transaction type/category |
| amount | float | Transaction amount |
| nameOrig | id | Sender identifier (synthetic) |
| oldbalanceOrg | float | Sender balance before |
| newbalanceOrg | float | Sender balance after |
| nameDest | id | Recipient identifier (synthetic) |
| oldbalanceDest | float | Recipient balance before |
| newbalanceDest | float | Recipient balance after |
| channel | category | Transaction channel |
| riskLevel | category/int | Risk level indicator |
| isFraud | int | Fraud label (0/1) |
| isFlaggedFraud | int | Rule-engine flag (0/1) |
| disputeFlag | int | Dispute raised (0/1) |
| disputeStatus | category | Dispute status |
| account_age_days | int | Account age in days |
| customer_risk_score | int | Risk score (0–100) |
| CNIC_expiry_date | date/string | CNIC expiry date proxy |
| case_id | id | Case identifier for ops grouping |
| dispute_resolution | category | Final dispute outcome |

---

## Practical Modeling Notes (recommended)
- **Avoid leakage:** exclude identifiers (`transaction_id`, `nameOrig`, `nameDest`, `case_id`) from ML features.
- **Imbalance-aware metrics:** prefer Precision/Recall/F1 and consider PR-AUC.
- **Operational evaluation:** include Top-K Precision/Recall and hybrid evaluation (rule-only vs ML-only vs hybrid).