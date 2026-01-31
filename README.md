# Fraud Detection — Machine Learning POC

End-to-end fraud detection project using a highly imbalanced credit card transactions dataset.

## 🎯 Objectives
- Detect fraudulent transactions in an extreme class imbalance setting
- Use appropriate metrics (PR-AUC, Precision/Recall)
- Translate model outputs into business decisions via thresholds
- Prepare the model for industrialization (serialization, monitoring)

## 🧠 Approach
- Baseline: Logistic Regression
- Final model: Random Forest (sklearn Pipeline)
- Preprocessing embedded in pipeline (no data leakage)
- Evaluation via PR-AUC and confusion matrices
- Two decision scenarios:
  - Security-first (high recall)
  - Customer-experience-first (lower alert volume)

## 📊 Results (Test set)
- PR-AUC: ~0.35
- Security scenario:
  - Recall ≈ 95%
  - Alert rate ≈ 24%
- Customer scenario:
  - Precision ≈ 19%
  - Alert rate ≈ 1.6%

## 🏭 Industrialization readiness
- Serialized pipeline (joblib)
- Input schema validation + sanitation
- Decision thresholds documented
- Model Card and monitoring baseline provided

## ⚠️ Limitations
- Dataset is synthetic
- Performance drift expected in real-world data

## 🚀 Next step
- FastAPI inference service
- Docker containerization
