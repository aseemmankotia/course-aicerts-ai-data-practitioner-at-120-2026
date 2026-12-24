## Chapter 8: Machine Learning Fundamentals — Practice Questions

**Q1.** A bank's fraud detection model flags transactions as fraudulent or legitimate. Missing an actual fraud case (false negative) costs the bank far more than investigating a false alarm (false positive). Which metric should the team prioritize when tuning the classification threshold?

A) Maximize precision, since false alarms waste investigator time
B) Maximize accuracy, since it reflects overall correctness
C) Maximize RMSE, since it penalizes large prediction errors
D) Maximize recall, since missing fraud is the costlier error

<details>
<summary>Answer</summary>

**Correct: D**

Recall = TP/(TP+FN) measures how many actual fraud cases are caught. When false negatives are costlier than false positives, you tune the threshold to favor recall even if precision drops.

**Why the others are wrong:**
- Precision minimizes false positives, which is the cheaper error here — optimizing it increases missed fraud (false negatives), the opposite of the business goal.
- Accuracy is misleading on imbalanced datasets like fraud (often <1% positive class) — a model predicting 'no fraud' always can score 99%+ accuracy while catching zero fraud.
- RMSE is a regression metric for continuous outputs, not applicable to a binary classification problem.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A data scientist is building a model to predict a house's sale price in dollars based on square footage, location, and age. Which type of model should be used?

A) Logistic regression, because it outputs probabilities between 0 and 1
B) K-means clustering, because there is no labeled target
C) Classification with F1 score as the evaluation metric
D) Linear regression, because the target is a continuous numeric value

<details>
<summary>Answer</summary>

**Correct: D**

Predicting a continuous numeric value (price) is a regression problem. Linear regression fits a continuous output and is typically evaluated with RMSE, not classification metrics.

**Why the others are wrong:**
- Logistic regression is for classification (discrete classes like yes/no), not continuous dollar amounts, despite its probabilistic output.
- K-means is unsupervised clustering — this problem has labeled training data (known past sale prices), so it's supervised, not unsupervised.
- F1 score applies to classification (precision/recall), not to continuous-valued regression predictions.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A model achieves 98% accuracy on the training set but only 62% accuracy on the test set. What is the most likely explanation and the standard first fix?

A) Underfitting — add more features and increase model complexity
B) Overfitting — the model memorized training data; add regularization or more training data
C) The train/test split was performed incorrectly and should be reversed
D) The evaluation metric (accuracy) is wrong and RMSE should be used instead

<details>
<summary>Answer</summary>

**Correct: B**

A large gap between high training accuracy and much lower test accuracy is the textbook signature of overfitting — the model learned noise/patterns specific to training data that don't generalize. Fixes include regularization, simplifying the model, cross-validation, or gathering more data.

**Why the others are wrong:**
- Underfitting shows the opposite pattern: poor performance on BOTH training and test sets, since the model is too simple to capture patterns.
- Reversing the split doesn't address the root cause — the model still wouldn't generalize; split size/ratio isn't the issue here.
- Accuracy is still a valid classification metric; switching to RMSE (a regression metric) doesn't address the overfitting problem and may not even be applicable.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** A spam filter dataset has 95% legitimate email and 5% spam. Which single metric BEST reflects model performance given this class imbalance?

A) Accuracy
B) F1 score
C) RMSE
D) R-squared

<details>
<summary>Answer</summary>

**Correct: B**

F1 is the harmonic mean of precision and recall, giving a balanced single score when classes are imbalanced — it won't reward a model that just predicts the majority class.

**Why the others are wrong:**
- Accuracy is misleading here — predicting 'not spam' for everything yields 95% accuracy while catching zero spam.
- RMSE measures continuous prediction error and does not apply to a binary classification task.
- R-squared is a regression goodness-of-fit metric, not used for classification problems.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** A retailer wants to group customers into segments based on purchasing behavior, but has no predefined labels for what each segment should be. Which approach fits this requirement?

A) Supervised classification using logistic regression
B) Unsupervised learning, such as clustering
C) Supervised regression using RMSE as the evaluation metric
D) Cross-validation with a labeled train/test split

<details>
<summary>Answer</summary>

**Correct: B**

With no labeled target variable, this is an unsupervised learning problem. Clustering algorithms group similar data points without needing predefined categories.

**Why the others are wrong:**
- Logistic regression is supervised and requires labeled classes to train on — none exist here.
- Regression requires a labeled continuous target, which isn't available in this unlabeled segmentation task.
- Cross-validation and train/test splitting are supervised learning techniques that depend on having ground-truth labels to validate against.

</details>

---

**Q6.** When calling scikit-learn's `train_test_split(X, y, test_size=0.2, random_state=42)`, what is the purpose of the `random_state` parameter?

A) It controls what percentage of data goes into the test set
B) It automatically balances class distribution between train and test sets
C) It ensures the split is reproducible by fixing the random shuffle seed
D) It sets the number of folds used in cross-validation

<details>
<summary>Answer</summary>

**Correct: C**

random_state fixes the seed for the internal random shuffle, so running the split multiple times produces the exact same train/test partition — critical for reproducible results and debugging.

**Why the others are wrong:**
- test_size (not random_state) controls the proportion of data allocated to the test set — here that's 0.2 (20%).
- random_state does not perform stratification; use the separate stratify=y parameter to preserve class proportions.
- Cross-validation fold count is set separately, e.g. in cross_val_score(..., cv=5) or KFold(n_splits=5), not via random_state.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** A team sets up 5-fold cross-validation on a 1,000-row dataset. How is the data used during each fold?

A) All 1,000 rows are used for training and testing simultaneously in every fold
B) 5 completely separate datasets are required, one per fold
C) The dataset is split into 5 equal parts; each fold trains on 4 parts (800 rows) and tests on the remaining 1 part (200 rows), rotating which part is held out
D) The model is trained once on all data, then evaluated 5 times for consistency

<details>
<summary>Answer</summary>

**Correct: C**

K-fold cross-validation partitions data into k equal folds. With k=5 and 1,000 rows, each fold trains on 80% (800 rows) and validates on the remaining 20% (200 rows), rotating through all 5 folds so every row is used for validation exactly once.

**Why the others are wrong:**
- Training and testing on identical data in every fold would produce inflated, meaningless performance estimates with no validation purpose.
- Cross-validation reuses one dataset, partitioned differently each fold — it does not require 5 separate datasets.
- Training once and re-evaluating 5 times on the same fixed split isn't cross-validation; it would just repeat identical results and defeats the purpose of estimating variance across different splits.

</details>

---

**Q8.** In scikit-learn, what is the correct relationship between the `.fit()` and `.predict()` methods on a model object?

A) `.predict()` must be called first to initialize the model before `.fit()` trains it
B) `.fit()` and `.predict()` perform the same operation and are interchangeable
C) `.fit()` is only used for classification models; `.predict()` is only used for regression models
D) `.fit()` trains the model on labeled data, and `.predict()` is then called on new data to generate outputs using the learned parameters

<details>
<summary>Answer</summary>

**Correct: D**

The standard scikit-learn API workflow is model = Model(); model.fit(X_train, y_train) to learn parameters, then model.predict(X_test) to generate predictions on unseen data using those learned parameters.

**Why the others are wrong:**
- predict() requires a model that has already been fit — calling it before fit() raises a NotFittedError.
- fit() and predict() serve distinct purposes (training vs. inference) and are never interchangeable.
- Both methods are used identically across regression and classification estimators in scikit-learn — the split described doesn't exist.

</details>

---

