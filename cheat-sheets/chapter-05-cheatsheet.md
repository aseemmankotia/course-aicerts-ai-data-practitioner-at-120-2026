# Chapter 5 Cheat Sheet: Cleaning & Preparing Data
**Domain: Data Wrangling and Preprocessing (10%)**

## Missing Data: Impute vs Delete
| Missingness % | Pattern | Action |
|---|---|---|
| <5% | MCAR | Row deletion (dropna) is safe |
| 5–40% | MCAR/MAR | Impute: mean/median (numeric), mode (categorical), or model-based (KNN/MICE) |
| >40% | Often MNAR | Drop column OR add binary 'missingness' indicator feature |

**Commands:**
```python
df.dropna()                          # drop rows with any NaN
df.dropna(how='all')                 # drop only fully-empty rows
df['col'].fillna(df['col'].median()) # median safer than mean w/ outliers
```
**Exam note:** Mean imputation distorts variance at higher missingness — prefer median when skewed/outlier-prone.
**Common mistake:** Always dropping rows regardless of % missing, losing unnecessary data.

## Outlier Detection
| Method | Rule | Best for |
|---|---|---|
| Z-score | \|z\| > 3 | Roughly normal distributions |
| IQR | < Q1-1.5*IQR or > Q3+1.5*IQR | Skewed distributions, robust to extreme values |

**Exam note:** IQR multiplier of 3.0 = 'extreme' outlier threshold (vs standard 1.5).
**Common mistake:** Using z-score on heavily skewed data — mean/std are distorted by the skew itself.

## Feature Scaling
| Technique | Formula | Result | Use When |
|---|---|---|---|
| Standardization | (x-mean)/std | mean=0, std=1 | Linear models, SVM, PCA, roughly normal data |
| Min-Max (Normalization) | (x-min)/(max-min) | Range [0,1] | Neural nets, distance-based models, no normality assumption |

**Exam note:** Fit scaler on TRAINING data only; transform both train and test — fitting on full data before split = data leakage.
```python
scaler = StandardScaler().fit(X_train)
X_train_s = scaler.transform(X_train)
X_test_s = scaler.transform(X_test)  # never fit() on test
```

## Encoding Categorical Variables
| Technique | Use Case | Risk if Misused |
|---|---|---|
| One-hot encoding | Nominal (no order), e.g. Country, Color | Adds dimensionality; fine for linear models |
| Label/Ordinal encoding | Ordinal (has order), e.g. Low/Medium/High | Implies false numeric distance if used on nominal data |

**Common mistake:** Label-encoding nominal categories, causing the model to assume a false rank order.

## Transformations
- **Log transform**: fixes right-skew (income, counts). Use `log1p` for zero values; cannot apply to negatives.
- **Binning**: continuous → discrete categories. Equal-width for uniform data; equal-frequency (quantile) for skewed data.

## Train/Test Split Order (CRITICAL)
1. Split data first
2. Fit imputer/scaler/encoder on training set ONLY
3. Transform both train and test using the fitted objects

**Exam trap:** Scaling/imputing before splitting leaks test-set statistics into training → inflated evaluation metrics.
