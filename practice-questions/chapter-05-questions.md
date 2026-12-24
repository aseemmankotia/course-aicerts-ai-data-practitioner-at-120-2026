## Chapter 5: Cleaning and Preparing Data for Analysis — Practice Questions

**Q1.** A numeric column in a 50,000-row training dataset has 4% missing values, confirmed to be Missing Completely At Random (MCAR). Which approach BEST handles this before model training?

A) Drop every row that contains a missing value in that column
B) Drop the entire column from the dataset
C) Replace missing values with zero
D) Impute with the column mean or median

<details>
<summary>Answer</summary>

**Correct: D**

At low missingness (<5%) with MCAR, mean/median imputation preserves sample size with minimal bias introduced.

**Why the others are wrong:**
- Dropping rows at only 4% missingness unnecessarily discards usable data when imputation is low-risk
- Dropping the whole column is wasteful at such low missingness and destroys a potentially predictive feature
- Replacing with zero fabricates an artificial value that is not statistically justified unless zero is a valid domain value

</details>

---

**Q2.** A column has 55% missing values and the missingness pattern correlates with a specific business process (Missing Not At Random). Which strategy is MOST appropriate?

A) Impute with the column mean to preserve all rows
B) Use z-score outlier removal on the column first
C) One-hot encode the missing values as a new category
D) Drop the column or create a binary 'missingness' indicator feature instead

<details>
<summary>Answer</summary>

**Correct: D**

At >40% missing and MNAR, the missingness itself carries signal; dropping the column or encoding a missingness indicator avoids injecting fabricated values that distort the distribution.

**Why the others are wrong:**
- Mean imputation at 55% missing severely distorts variance and ignores that the missingness is informative, not random
- Z-score outlier removal is unrelated to handling missing values
- One-hot encoding missing as a category applies to categorical variables, not a general strategy for high-missingness numeric data

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A data scientist fits a StandardScaler on the full dataset, then splits into train and test sets, then trains a model. What is the problem with this workflow, and what should be done instead?

A) No problem — scaling before or after splitting produces identical results
B) StandardScaler cannot be used on numeric data; use OneHotEncoder instead
C) Data leakage occurs; split first, fit the scaler on training data only, then transform both sets
D) The scaler should be fit on the test set only to ensure unbiased evaluation

<details>
<summary>Answer</summary>

**Correct: C**

Fitting the scaler on the full dataset lets statistics from the test set leak into training, inflating model evaluation metrics. Correct order: split, fit on train only, transform train and test.

**Why the others are wrong:**
- Scaling order does matter — fitting on the full set leaks test set statistics into the scaler parameters
- StandardScaler is designed for numeric data; OneHotEncoder is for categorical data and does not solve the leakage issue
- Fitting on the test set alone is backwards and still causes a form of leakage plus an unrepresentative scaler

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** A categorical feature 'Country' has 8 unique nominal values with no inherent order. Which encoding technique is BEST suited for a linear regression model?

A) Label encoding
B) One-hot encoding
C) Log transform
D) Min-max scaling

<details>
<summary>Answer</summary>

**Correct: B**

One-hot encoding avoids implying a false numeric ordering between nominal categories, which is critical for linear models that interpret feature magnitude.

**Why the others are wrong:**
- Label encoding assigns arbitrary integers that imply ordinal relationships the model will misinterpret as having mathematical meaning
- Log transform is for skewed numeric data, not categorical encoding
- Min-max scaling applies to numeric features, not categorical labels

</details>

---

**Q5.** A feature 'Education Level' has values Low, Medium, High with a natural order. Which encoding approach is MOST appropriate?

A) One-hot encoding
B) Label/ordinal encoding mapping Low=0, Medium=1, High=2
C) Z-score standardization
D) IQR-based binning

<details>
<summary>Answer</summary>

**Correct: B**

Ordinal encoding preserves the meaningful rank order of the categories, which one-hot encoding would discard.

**Why the others are wrong:**
- One-hot encoding treats the categories as unordered, losing the ordinal relationship and adding unnecessary dimensionality
- Z-score standardization applies to continuous numeric features, not categorical labels
- IQR-based binning is an outlier/numeric technique, not a categorical encoding method

</details>

---

**Q6.** Using the z-score method for outlier detection on an approximately normally distributed feature, which threshold is the standard convention tested on the exam?

A) |z| > 3
B) |z| > 1
C) |z| > 2
D) |z| > 5

<details>
<summary>Answer</summary>

**Correct: A**

A z-score magnitude greater than 3 standard deviations from the mean is the conventional threshold for flagging outliers in normally distributed data.

**Why the others are wrong:**
- |z| > 1 flags roughly 32% of normal data as outliers — far too aggressive
- |z| > 2 flags about 5% of data, which is a looser convention sometimes used but not the standard default
- |z| > 5 is overly conservative and would miss many true outliers

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** Using the IQR method, Q1 = 20 and Q3 = 50 for a feature. What is the upper bound beyond which a value is considered an outlier?

A) 95
B) 65
C) 50
D) 80

<details>
<summary>Answer</summary>

**Correct: A**

IQR = Q3 - Q1 = 30. Upper bound = Q3 + 1.5*IQR = 50 + 45 = 95.

**Why the others are wrong:**
- 65 incorrectly uses only half of 1.5*IQR or miscalculates IQR
- 50 is simply Q3 with no adjustment applied, ignoring the IQR multiplier
- 80 would result from using 1.0*IQR instead of the standard 1.5*IQR multiplier

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** Which scaling technique transforms a feature to have a mean of 0 and a standard deviation of 1?

A) Min-max scaling
B) Standardization (z-score scaling)
C) Label encoding
D) Log transform

<details>
<summary>Answer</summary>

**Correct: B**

Standardization subtracts the mean and divides by the standard deviation, resulting in mean=0 and std=1.

**Why the others are wrong:**
- Min-max scaling rescales values to a fixed range (typically 0 to 1), not mean 0/std 1
- Label encoding converts categories to integers and has nothing to do with numeric scaling
- Log transform reduces skewness but does not guarantee mean 0 or std 1

</details>

---

