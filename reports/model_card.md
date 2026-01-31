# Model Card — Fraud Detection (POC)

**Created:** 2026-01-31T20:17:05
**Model:** RandomForest (sklearn Pipeline)
**Dataset evaluated:** test

## 1) Problem & Target
- Goal: detect suspicious transactions (fraud)
- Target: `is_fraud` (1 = fraud, 0 = normal)

## 2) Data
- Nature: simulated credit card transactions (2019–2020)
- Notes: dataset is synthetic; behavior may differ from real-world fraud patterns.

## 3) Features
**Used numeric features:** ['amt', 'lat', 'long', 'merch_lat', 'merch_long', 'city_pop']
**Used categorical features:** ['merchant', 'category', 'gender', 'city', 'state', 'job']

**Dropped (leakage/PII/identifiers):** ['trans_num', 'cc_num', 'first', 'last', 'street', 'unix_time', 'trans_date_trans_time']
- Rationale: reduce leakage risk, avoid unstable identifiers, and limit privacy/bias issues.

## 4) Modeling approach
- Pipeline: preprocessing (scaling + one-hot) + RandomForestClassifier
- Reproducibility: seed=42
- Versions: python=3.12.12, sklearn=1.6.1

## 5) Performance (Test)
**PR-AUC (Average Precision):** 0.3526

### Scenario A — Security-first
- Threshold: 0.2
- Alert rate: 0.2399  (alerts=133326)
- Precision: 0.0153
- Recall: 0.9538
- F1: 0.0302
- Confusion matrix [[TN, FP], [FN, TP]]: [[422294, 131280], [99, 2046]]

**Interpretation:**
- Maximizes fraud capture (low FN), but generates many alerts (high FP).
- Suitable for human review / high-risk contexts.

### Scenario B — Customer-experience-first
- Threshold: 0.5
- Alert rate: 0.0157  (alerts=8726)
- Precision: 0.1886
- Recall: 0.7674
- F1: 0.3028
- Confusion matrix [[TN, FP], [FN, TP]]: [[546494, 7080], [499, 1646]]

**Interpretation:**
- Reduces alert volume and improves precision.
- Suitable for operational scalability / conditional blocking.

## 6) Intended use
- Risk scoring + alerting workflow.
- Threshold selection is a business decision (trade-off FP vs FN).

## 7) Limitations & risks
- Synthetic data → transfer to real data may be imperfect.
- Concept drift likely (new merchants, behavior changes).
- False positives impact customers; false negatives cause financial loss.
- Feature importance must be interpreted cautiously due to one-hot encoding.

## 8) Monitoring (minimum)
### Data drift (weekly)
- Monitor distribution shifts for:
  - `amt` (quantiles), `city_pop`
  - top categories for `merchant`, `category`, `state`, `city`
- Monitor score distribution: `predict_proba` histogram/quantiles

### Operational drift (daily)
- Alert rate (should be stable within expected range)
- Pipeline errors: missing columns, unexpected schema, null spikes

### Performance drift (when labels arrive)
- Precision/Recall/F1 at fixed threshold(s)
- PR-AUC over a rolling window
- Retraining triggers:
  - sustained metric drop
  - major score distribution shift
  - alert rate anomalies

## 9) Deployment notes (POC → PROD)
- Serialize pipeline + thresholds (joblib + json)
- Provide input schema contract and sanitation policy
- Consider Docker + API (FastAPI) or batch scoring pipeline (Airflow/dbt)
