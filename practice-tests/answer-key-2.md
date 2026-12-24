# Answer Key — Practice Test 2

**Q1. Correct: C**

Declining model performance over time with no code changes is the classic signature of data/concept drift, which is detected and addressed in the monitoring and maintenance phase of the data science lifecycle — the final, ongoing phase after deployment.

---

**Q2. Correct: B**

A Data Engineer's core responsibility is building and maintaining the infrastructure and pipelines (ETL/ELT) that move and transform raw data into usable, reliable formats for downstream consumers like data scientists — not model building.

---

**Q3. Correct: D**

The modeling phase is where machine learning or statistical algorithms are specifically selected, configured, and trained on the prepared dataset to generate predictions — this is the direct point where AI/ML techniques enter the lifecycle.

---

**Q4. Correct: A**

With only 40 users per group, the test has low statistical power, meaning it may fail to detect a true effect even if one exists. Failing to reject the null hypothesis does not prove the null is true — it means the evidence is inconclusive at this sample size, and the team should increase sample size before concluding there is no effect.

---

**Q5. Correct: D**

The chi-square test of independence is designed specifically to assess whether two categorical variables are associated by comparing observed frequency counts in a contingency table against expected frequencies under independence.

---

**Q6. Correct: B**

A 99% two-tailed confidence interval uses a critical z-value of approximately 2.576 (commonly rounded to 2.58), leaving 0.5% in each tail of the standard normal distribution.

---

**Q7. Correct: C**

Streaming ingestion (e.g., Kafka) handles high-velocity, continuous semi-structured events with low latency for real-time dashboards, while retaining raw JSON in a data lake preserves nested structure and flexibility for later batch ML training — matching both use cases without forcing premature schema rigidity.

---

**Q8. Correct: A**

A streaming/WebSocket feed pushes events to the client the instant they occur, enabling sub-second alert latency and eliminating the overhead/delay of repeated client-initiated polling.

---

**Q9. Correct: A**

Columnar formats like Parquet store each column contiguously, allowing queries that touch only a few columns to skip reading unrelated data, drastically reducing I/O and improving compression and aggregation performance at massive scale — the standard exam answer for wide, analytics-heavy datasets.

---

**Q10. Correct: B**

Chaining ffill then bfill propagates the last valid observation forward, and the trailing bfill catches any remaining leading NaNs by pulling the next valid observation backward, exactly matching the stated rule.

---

**Q11. Correct: C**

left_on tells pandas to match the customer_id column in transactions against right_index=True (the customers index), and how='left' preserves every transaction row regardless of a match.

---

**Q12. Correct: D**

chunksize causes read_csv to return a TextFileReader iterator that yields DataFrame chunks of the specified row count, allowing sequential processing without holding the entire file in memory.

---

**Q13. Correct: A**

The structural distinction tested on the exam is that ndarray is a raw homogeneous n-dimensional array, whereas Series adds an explicit label index on top of similarly homogeneous data, enabling alignment-based operations by label.

---

**Q14. Correct: B**

Direct arithmetic on a pandas Series is vectorized through the underlying NumPy array, executing in compiled code across the whole column without any Python-level iteration, making it the fastest option at scale.

---

**Q15. Correct: B**

The missingness depends on the unobserved value itself (higher incomes are hidden), which is the definition of Missing Not At Random (MNAR). MNAR requires explicitly modeling the mechanism — such as missing-indicators combined with multiple imputation using related variables — rather than assuming randomness.

---

**Q16. Correct: C**

Isolation Forest evaluates all features jointly and isolates points based on how easily they separate from the rest of the data, making it effective for multivariate outliers that aren't extreme in any single dimension and don't require a distributional assumption.

---

**Q17. Correct: B**

RobustScaler uses the median and IQR, both of which are resistant to extreme values, so outliers have minimal effect on the scaling parameters — the standard recommended technique when outliers are present but shouldn't dominate the transformation.

---

**Q18. Correct: C**

Target encoding compresses a high-cardinality categorical variable into a single informative numeric column based on its relationship to the target, and smoothing/regularization controls overfitting — making it well-suited for cases like 15,000-category zip codes feeding a predictive model.

---

**Q19. Correct: A**

Fitting the scaler only on training data and applying those exact parameters to the test set ensures the test set never influences the transformation, which is the correct way to prevent data leakage while keeping both sets on a consistent scale.

---

**Q20. Correct: D**

A violin plot overlays a kernel density estimate on each category's distribution, revealing bimodal or multimodal shape that a box plot's five-number summary cannot show.

---

**Q21. Correct: A**

A hexbin plot bins the 2D plane into hexagons and colors each by point density, directly solving overplotting and revealing where data concentrates.

---

**Q22. Correct: D**

Spearman rank correlation converts values to ranks and measures monotonic association, capturing non-linear but monotonic relationships that Pearson underestimates.

---

**Q23. Correct: A**

Because plotting a feature against itself in a scatter plot produces an uninformative diagonal line, seaborn's pairplot defaults diagonal cells to a univariate KDE (or histogram when no hue is set) split by the hue categories, showing each category's distribution for that feature.

---

**Q24. Correct: C**

The mean is pulled toward extreme values in a skewed distribution, while the median (the middle value) resists that influence, so comparing the two reveals the presence and direction of skew.

---

**Q25. Correct: B**

LLMs can hallucinate plausible-looking but incorrect numeric values, especially when 'computing' over tabular data via text generation rather than true execution. AT-120 teaches that any GenAI-derived statistic must be independently verified against ground-truth computation (e.g., a pivot table, groupby, or SQL query) before being trusted for decision-making or reporting.

---

**Q26. Correct: A**

AT-120 emphasizes that LLM code/query assistance is only as good as the context provided. Supplying the actual schema (tables, columns, types, relationships) grounds the model's output in the real database structure, dramatically reducing hallucinated table/column names and join errors — this is the core best practice for GenAI-assisted query generation.

---

**Q27. Correct: B**

AT-120 covers the limits and risks of AI-generated analysis, including data privacy exposure when sending sensitive data to third-party GenAI tools. The best practice is to de-identify/aggregate sensitive fields or use an enterprise/governed LLM offering with data protection guarantees, allowing the team to still leverage GenAI productivity without violating privacy obligations.

---

**Q28. Correct: C**

With severe class imbalance (0.5% positive class), Precision-Recall AUC focuses on how well the model identifies the minority (fraud) class without being skewed by the overwhelming majority of true negatives, giving a more honest picture of performance.

---

**Q29. Correct: C**

Ridge regression adds an L2 penalty on coefficient magnitude, which shrinks and stabilizes correlated coefficients, directly addressing multicollinearity without discarding features.

---

**Q30. Correct: B**

DBSCAN groups points based on local density, automatically determines the number of clusters, and can capture arbitrarily shaped (non-globular) clusters — exactly matching the stated requirements.

---

**Q31. Correct: A**

Stratified splitting preserves the original class ratio (90/10) in both the training and test sets, ensuring the minority class is proportionally represented and evaluation metrics remain reliable.

---

**Q32. Correct: B**

A large gap between near-perfect training accuracy and much lower test accuracy is the classic signature of overfitting — the model has memorized training noise instead of learning generalizable patterns. Standard remedies include regularization, reducing model complexity (e.g., pruning), or increasing training data diversity.

---

**Q33. Correct: B**

The gap between training and validation accuracy after tree 150 indicates the additional 350 trees are only fitting noise in the training set (overfitting). Early stopping halts training once validation performance stops improving, preserving the model's generalization capacity without discarding the useful early boosting rounds.

---

**Q34. Correct: C**

Nested cross-validation separates hyperparameter selection (inner loop, performed only on training folds) from performance evaluation (outer loop, on folds never used for tuning), which prevents the optimistic bias that occurs when the same data informs both tuning and evaluation.

---

**Q35. Correct: A**

L1 (Lasso) regularization adds a penalty proportional to the absolute value of the coefficients, which produces sparse solutions by shrinking many coefficients to exactly zero — effectively performing automatic feature selection, ideal when only a small subset of features matters.

---

**Q36. Correct: D**

Stacking (stacked generalization) trains diverse base models and then fits a meta-learner on their outputs to combine them optimally, which matches the described architecture of heterogeneous learners feeding into a separate combining model.

---

**Q37. Correct: D**

Dropout randomly zeroes out a fraction of neuron activations (here, 50%) during each forward pass of training, which prevents units from co-adapting too strongly and forces the network to learn redundant, more generalizable representations — acting as a form of regularization against overfitting.

---

**Q38. Correct: D**

Checking significance repeatedly before reaching the pre-registered sample size (peeking) inflates the true false positive rate far above the nominal 5%; the test must run to its planned sample size or use a formally designed sequential testing method with alpha-spending.

---

**Q39. Correct: D**

Churn-adjusted LTV combines acquisition, retention, and monetization into one cohort-based measure, exposing whether growth is sustainable — a vanity metric like MAU can rise even while the business erodes through high churn.

---

**Q40. Correct: A**

Required sample size scales roughly with the inverse square of the MDE; shrinking the MDE by a factor of 4 (2% to 0.5%) increases the required sample size by roughly 16x, far outweighing the effect of modest changes to alpha or power.

---

**Q41. Correct: A**

In frequentist statistics, the true lift is a fixed (though unknown) value, not a random variable, so probability statements apply to the long-run behavior of the interval-construction procedure across repeated samples, not to this one realized interval — a key nuance for communicating uncertainty to stakeholders.

---

**Q42. Correct: D**

Testing many metrics independently at alpha=0.05 each compounds the chance that at least one shows a 'significant' result purely by chance (family-wise error rate approaches 1 - 0.95^12 ≈ 46%), so teams must pre-specify a single primary metric or apply a multiple-comparisons correction to secondary findings.

---

**Q43. Correct: A**

A tight, BLUF-style narrative with one annotated chart per slide matches the audience's time constraint and need for a clear decision, guiding them directly from context to finding to action.

---

**Q44. Correct: C**

Grouping small multiples by product line, each on a shared y-axis across all quarters, lets the audience follow one trajectory per panel without occlusion or shifting baselines, which is the best-practice approach for tracking multiple individual trends over time.

---

**Q45. Correct: D**

BLUF delivers the recommendation and key finding immediately, which is essential when the audience has minimal time and needs to act on a decision rather than follow a developing narrative.

---

**Q46. Correct: B**

Using future information (via a random split) to compute rolling features that were not yet available at prediction time is temporal data leakage; the fix is to enforce chronological splitting and recompute features using only prior data.

---

**Q47. Correct: B**

Answering every question with a best guess first guarantees no question is left blank (a blank is scored as wrong), then revisiting flagged items maximizes the chance of improving scores on harder questions with any remaining time — standard and most effective strategy, especially with double-weighted content.

---

**Q48. Correct: C**

AT-120's GenAI-for-insights approach is to supply the assistant with data context (schema/dictionary, samples) and prompt it to generate hypotheses and recommended visualizations, which are then verified with proper statistical methods — accelerating EDA without replacing validation.

---

**Q49. Correct: C**

With severe class imbalance, accuracy is misleading (a model predicting all 'no-churn' scores 95%). Switching to recall, F1, or PR-AUC properly measures the model's ability to detect the minority class, which is the actual business concern.

---

**Q50. Correct: D**

AT-120 emphasizes that data storytelling converts analysis into a decision-focused narrative: framed around the business question, backed by evidence, and ending in an actionable recommendation — not raw technical exhaustiveness.

---

