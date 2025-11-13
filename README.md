# Azure Predictive Maintenance System

Predict machine failures using anomaly detection | [Dataset](https://www.kaggle.com/datasets/arnabbiswas1/microsoft-azure-predictive-maintenance)

---

## Core Results

| Metric | Value | Rating |
|--------|-------|--------|
| **Recall** | **97.76%** | Excellent |
| **Precision** | **85.62%** | Very Good |
| **F1-Score** | **91.29%** | Excellent |
| **ROC-AUC** | **99.77%** | Excellent |

PRODUCTION READY: Detects 97-98 out of 100 failures, misses only 2-3

---

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Download data (Kaggle)
# Microsoft Azure Predictive Maintenance dataset

# 3. Run model
python anomaly_detection_version.py
```

**Expected Output:**
```
ROC-AUC:  0.9977
Recall:   0.9776
Precision: 0.8562
F1-Score: 0.9129
```

---

## Files

```
Anomaly Detection (Recommended)
└─ anomaly_detection_version.py    Recall: 97.76%

Other Versions
├─ complete_pipeline_ms_naming.py   Recall: 58.3%
├─ optimized_pipeline_ms_naming.py  Recall: ~60%
└─ aggressive_pipeline_smote.py     Recall: 45.7%
```

---

## Model Comparison

| Version | Recall | Precision | F1 | ROC-AUC |
|---------|--------|-----------|-----|---------|
| Basic Classification | 58.3% | 37.9% | 0.46 | 0.77 |
| SMOTE | 45.7% | 61.9% | 0.53 | 0.78 |
| **Anomaly Detection** | **97.76%** | **85.62%** | **0.91** | **0.9977** |

---

## Why Anomaly Detection Works Better

PROBLEM with Classification:
- Data heavily imbalanced (1:6.41)
- Can only achieve ~60% Recall
- Not suitable for production

SOLUTION with Anomaly Detection:
- No need to balance samples
- Automatically learns "normal" patterns
- Anything deviating from "normal" is anomaly
- Achieves 97.76% Recall

---

## Tech Stack

- Data Processing: Pandas, NumPy
- Anomaly Detection: Isolation Forest + LOF
- Classification: XGBoost, LightGBM
- Environment: Python 3.9+

---

## Confusion Matrix

```
                 Predicted Normal    Predicted Failure
True Normal:     5341               22
True Failure:    3                  131

Accuracy: 99%+
Failure Detection Rate: 97.76%
```

---

## Key Success Factors

1. Changed labeling strategy (7 days -> 2 days)
   - Reduced label ambiguity

2. Switched from classification to anomaly detection
   - Recall improved +67.6%

3. Feature engineering with 25 selected features
   - Rolling Window + aggregation features

---

## Usage

### Basic
```python
python anomaly_detection_version.py
```

### Custom Parameters
```python
iso_forest = IsolationForest(
    contamination=0.1,      # anomaly proportion
    n_estimators=200,
    random_state=42
)
```

### Production
```python
import joblib

# Save model
joblib.dump(iso_forest, 'model.pkl')

# Load and use
model = joblib.load('model.pkl')
predictions = model.predict(new_data)
```

---

## Production Readiness

All metrics exceed production standards:

- Recall > 95% - Achieved 97.76%
- Precision > 80% - Achieved 85.62%
- ROC-AUC > 95% - Achieved 99.77%
- Accuracy > 95% - Achieved 99%+

CONCLUSION: Ready for deployment

---

## Documentation

| File | Description |
|------|-------------|
| QUICKSTART.md | 5-minute quick start |
| PROJECT_SUMMARY.txt | Complete project summary |
| final_success_report.md | Performance analysis |
| feature_changes_detailed.md | Feature engineering details |

---

## FAQ

**Q: What's the difference between Recall and Precision?**
- Recall = What % of failures are detected (97.76% - most important)
- Precision = What % of predicted failures are actually failures (85.62%)

**Q: Why not use classification?**
- Because 1:6.41 imbalance is too severe for classification
- Classification maxes out at 60% Recall
- Anomaly detection has no such limitation, reaches 97.76%

**Q: Can this be used in production?**
- Yes, completely. All metrics exceed production standards.

**Q: How to update the model?**
- Retrain periodically (monthly/quarterly)
- Compare new vs old model performance
- Replace if new model performs better

---

## License

MIT License

---

<div align="center">

**Performance Metrics** | **Recall: 97.76%** | **Precision: 85.62%** | **F1: 91.29%** | **ROC-AUC: 99.77%**

Production Ready

</div>
