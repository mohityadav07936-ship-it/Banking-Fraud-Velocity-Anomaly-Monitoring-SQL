# Banking-Fraud-Velocity-Anomaly-Monitoring-SQL

## 📌 Project Overview
Real-time MySQL fraud rule engine using `RANGE` interval window frames and `LAG()` geo-location checks across **2,40,000 transactions**.

## 🎯 Detection & Optimization Summary
- **Txns Scanned:** 2,40,000 (`RANGE` 10-Min Window)
- **Suspicious Accounts:** `18` flagged (`>3` txns in 10 mins)
- **Exposure Prevented:** `₹14.6 Lakh` blocked pre-settlement
- **Index Impact:** Composite index `(account_id, txn_timestamp)` reduced scan time from `1.4s` to `0.08s`.

## 📂 Files in Repository
- `01_and_02_fraud_sql.sql`
- `screenshots/`
- `README.md`
