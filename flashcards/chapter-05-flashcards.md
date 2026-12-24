## Chapter 5: Cleaning and Preparing Data for Analysis — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | Z-score outlier threshold commonly used in practice? | \|z\| > 3 (three standard deviations from mean). Exam tip: assumes roughly normal distribution — use IQR instead for skewed data. |
| 2 | IQR outlier bound formula? | Lower = Q1 - 1.5*IQR, Upper = Q3 + 1.5*IQR, where IQR = Q3 - Q1. Exam tip: 1.5 is standard; 3.0 multiplier flags only 'extreme' outliers. |
| 3 | Standardization vs Normalization (min-max) — when to use each? | Standardization (mean=0, std=1): use when data is roughly normal or algorithm assumes it (linear regression, SVM, PCA). Normalization (scales to [0,1]): use with no distribution assumption and bounded-range requirement (neural nets, distance-based models). |
| 4 | One-hot encoding vs Label encoding — when to use each? | One-hot: nominal categories (no order) — avoids implying false ranking. Label encoding: ordinal categories with true order, or tree-based models tolerant of arbitrary integer labels. |
| 5 | Imputation vs deletion — rule of thumb by missingness %? | <5% missing + MCAR → row deletion is safe. 5–40% missing → impute (mean/median/mode or model-based). >40% missing → consider dropping the column or adding a missingness indicator feature. |
| 6 | Pandas: drop rows with missing values — syntax? | df.dropna() — drops any row with at least one NaN. Exam tip: dropna(how='all') drops only fully-empty rows; use subset= to limit to specific columns. |
| 7 | Pandas: fill missing values with the column mean — syntax? | df['col'].fillna(df['col'].mean(), inplace=True). Exam tip: use median instead of mean when the column has outliers or skew. |
| 8 | Scikit-learn: standardize a feature — syntax and rule? | StandardScaler().fit_transform(X_train) computes (x-mean)/std. Exam tip: fit() only on training data; use transform() (not fit) on the test set to avoid leakage. |
| 9 | Correct workflow order: split data vs scale/encode data? | Split FIRST, then fit scaler/encoder on training data only, then transform both train and test. Exam tip: fitting on the full dataset before splitting causes data leakage — a commonly tested trap. |
| 10 | Log transform — when is it applied and what's the gotcha? | Applied to right-skewed numeric data (income, counts) to reduce skew and stabilize variance. Exam tip: cannot apply log() directly to zero or negative values — use log1p or add a constant first. |
| 11 | Binning — purpose, and which type for skewed data? | Converts continuous values into discrete categories (e.g., age groups), reducing noise/outlier impact but losing granularity. Exam tip: use equal-frequency (quantile) binning for skewed data instead of equal-width binning. |
| 12 | Computational cost ranking of imputation methods (cheap → expensive)? | Mean/median/mode (cheapest) < KNN imputation (moderate) < Model-based/MICE/iterative imputation (most expensive). Exam tip: 'large dataset, limited compute' scenario points to mean/median imputation. |
