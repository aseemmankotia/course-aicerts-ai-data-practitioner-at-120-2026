## Chapter 8 Cheat Sheet: Machine Learning Fundamentals

### Supervised vs Unsupervised
| Type | Needs Labels? | Example | Algorithms |
|---|---|---|---|
| Supervised | Yes | Predict price, classify spam | Linear/Logistic Regression |
| Unsupervised | No | Customer segmentation | K-means clustering |

### Regression vs Classification
| | Output | Example | Metric |
|---|---|---|---|
| Linear Regression | Continuous number | House price | RMSE |
| Logistic Regression | Discrete class/probability | Spam yes/no | Accuracy, Precision, Recall, F1 |

⚠️ Exam trap: 'Logistic regression' is classification, NOT regression, despite the name.

### Train/Test Split
```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```
- `test_size=0.2` → 80/20 split (common default)
- `random_state` → reproducibility (fixes shuffle seed)
- `stratify=y` → preserves class ratio in both sets

### Cross-Validation
```python
from sklearn.model_selection import cross_val_score
scores = cross_val_score(model, X, y, cv=5)
```
- k=5 or k=10 most common
- Each fold: train on k-1 parts, validate on 1 part, rotate

### Evaluation Metrics
| Metric | Formula | Use When |
|---|---|---|
| Accuracy | (TP+TN)/Total | Balanced classes |
| Precision | TP/(TP+FP) | False positives costly |
| Recall | TP/(TP+FN) | False negatives costly |
| F1 | 2*(P*R)/(P+R) | Imbalanced classes, need balance |
| RMSE | sqrt(mean((pred-actual)²)) | Regression tasks |

⚠️ Exam trap: Accuracy is misleading on imbalanced datasets (e.g. 95/5 split) — a model predicting the majority class always still scores high accuracy.

### Overfitting vs Underfitting
| Signal | Train Score | Test Score | Fix |
|---|---|---|---|
| Overfitting | High | Low (big gap) | Regularization, more data, simpler model |
| Underfitting | Low | Low | More features, more complex model |

### scikit-learn Core API
```python
model = LogisticRegression()
model.fit(X_train, y_train)      # learn parameters
preds = model.predict(X_test)    # generate predictions
```
- `.fit()` always comes before `.predict()`
- Calling `.predict()` before `.fit()` → `NotFittedError`

### Decision Rule: Precision vs Recall
- Missing a positive is costly (fraud, disease) → **prioritize Recall**
- False alarms are costly (spam blocking real email) → **prioritize Precision**
- Need single balanced score on imbalanced data → **use F1**
