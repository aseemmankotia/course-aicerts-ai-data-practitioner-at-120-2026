# Answer Key — Practice Test 1

**Q1. Correct: C**

Exploratory data analysis (EDA) is the lifecycle phase where cleaned data is visualized and summarized to uncover patterns, relationships, and anomalies before modeling begins.

---

**Q2. Correct: A**

The data engineer builds and maintains the infrastructure and pipelines (ETL/ELT processes) that move and prepare data so it is reliably available for downstream analysis and modeling.

---

**Q3. Correct: D**

Automatically learning patterns from labeled historical data to make predictions on new data is the defining activity of the machine learning / model-building stage of the lifecycle, which is where AI/ML techniques are applied.

---

**Q4. Correct: B**

A p-value of 0.03 is less than the chosen alpha of 0.05, so the result is statistically significant and the null hypothesis (no difference between means) is rejected.

---

**Q5. Correct: A**

Correlation measures the strength of a linear relationship between two variables but does not establish causation. In this classic example, a lurking/confounding variable (warm weather increasing both beach attendance and ice cream sales) explains the association.

---

**Q6. Correct: C**

65 and 85 are each two standard deviations from the mean of 75 (75 - 2(5) = 65, 75 + 2(5) = 85). The empirical rule states that approximately 95% of data in a normal distribution falls within two standard deviations of the mean.

---

**Q7. Correct: A**

Data organized into a fixed schema with clearly defined fields (rows/columns) that can be directly loaded into relational tables is the definition of structured data.

---

**Q8. Correct: C**

JSON is a semi-structured format that uses key-value pairs and nested objects/arrays, making it ideal for data with variable fields and hierarchical relationships — exactly what most REST APIs return.

---

**Q9. Correct: D**

Batch processing collects and processes data in groups at defined intervals (e.g., nightly jobs), whereas streaming processing ingests and processes data continuously as it arrives, enabling near real-time insights.

---

**Q10. Correct: C**

fillna() with median() imputes missing values using the column's central tendency, preserving all rows while reducing distortion from missing data.

---

**Q11. Correct: A**

NumPy is optimized for fast, vectorized numerical operations on arrays using C-based implementations, making it ideal for large-scale element-wise computations.

---

**Q12. Correct: A**

Setting delimiter=';' correctly parses semicolon-separated fields, and index_col=0 sets the first column as the DataFrame index.

---

**Q13. Correct: D**

merge() with how='inner' on the shared 'customer_id' column joins matching rows from both DataFrames based on key values, exactly as a relational join would.

---

**Q14. Correct: A**

A Series is a one-dimensional labeled array capable of holding any data type, while a DataFrame is a two-dimensional structure composed of multiple Series-like columns.

---

**Q15. Correct: B**

Because the missingness is MCAR and the distribution is symmetric, mean imputation preserves the overall distribution and introduces minimal bias, making it the statistically justified choice.

---

**Q16. Correct: A**

A log transformation compresses large values and reduces skew, lowering the influence of extreme outliers while retaining all records and preserving the continuous signal needed for regression.

---

**Q17. Correct: D**

Target encoding maps each high-cardinality category to a numeric value derived from the target variable, avoiding the dimensionality explosion of one-hot encoding while preserving meaningful predictive signal for tree-based models.

---

**Q18. Correct: C**

RobustScaler uses the median and interquartile range, both of which are resistant to outliers, preventing extreme values from distorting the scaled feature space before applying a distance-based algorithm like k-means.

---

**Q19. Correct: B**

Min-max normalization rescales feature values into a fixed bounded range such as 0 to 1, while z-score standardization transforms data to have a mean of 0 and a standard deviation of 1, correctly describing the mechanics of each technique.

---

**Q20. Correct: B**

A box plot displays the median, quartiles, and whiskers in one view, making skewness (asymmetric box/whiskers) and outliers (points beyond 1.5x IQR) immediately visible — exactly the summary EDA needs before deeper analysis.

---

**Q21. Correct: C**

A scatter plot shows the actual paired values of two continuous variables, and overlaying a regression line (e.g., seaborn's regplot) visually confirms the direction and strength of a linear trend — the standard EDA technique for examining bivariate relationships.

---

**Q22. Correct: A**

sns.pairplot() automatically generates a grid of scatter plots for every pair of numeric variables with histograms or KDE plots on the diagonal, making it the standard tool for exploring multivariate relationships quickly.

---

**Q23. Correct: B**

Box plots conventionally plot points beyond 1.5x IQR from Q1/Q3 as individual dots, flagging them as potential outliers for further investigation — the plot does not delete or alter the underlying data.

---

**Q24. Correct: A**

Pearson's r ranges from -1 to +1; a value of -0.85 is close to -1, indicating a strong negative linear relationship, meaning as one variable increases, the other tends to decrease consistently.

---

**Q25. Correct: B**

Large language models can hallucinate — generating fluent, confident-sounding outputs that are not grounded in the actual input data. A core risk taught in this domain is that AI-generated analysis must always be fact-checked against the source dataset before being trusted or shared.

---

**Q26. Correct: D**

Effective prompting for code/query assistance requires giving the AI concrete context — schema, column names, and types — so the generated query matches the real structure, and the output must still be tested before trusting results, since AI-generated code can contain logical or syntax errors.

---

**Q27. Correct: A**

A key principle taught in this domain is that generative AI tools generate statistically plausible text patterns without genuine comprehension of the underlying data context, meaning their conclusions can be confidently wrong and must be validated by a human analyst with domain knowledge.

---

**Q28. Correct: C**

Regression predicts continuous numeric outputs (like price in dollars), which matches the stated requirement exactly.

---

**Q29. Correct: C**

Since there are no predefined labels and the goal is to discover natural groupings, unsupervised clustering like K-means is the correct approach.

---

**Q30. Correct: D**

Logistic regression is designed specifically for binary classification problems, modeling the probability that an instance belongs to one of two classes (spam vs. not spam).

---

**Q31. Correct: B**

An 80/20 (or similar, e.g., 70/30) train/test split is the standard practice that balances having enough data to train the model while reserving a representative, unseen subset to evaluate generalization performance.

---

**Q32. Correct: C**

A large gap between high training accuracy and much lower test accuracy is the classic signature of overfitting — the model memorizes training data details/noise instead of learning generalizable patterns.

---

**Q33. Correct: B**

Random forests are an ensemble bagging method: each tree is trained on a bootstrapped sample with random feature subsets, and averaging/voting across many trees reduces variance without increasing bias much.

---

**Q34. Correct: B**

K-fold cross-validation maximizes use of limited data by rotating which subset is held out for validation, producing a more stable and less variance-prone estimate of generalization performance than a single split.

---

**Q35. Correct: C**

Random search samples a limited number of combinations from the hyperparameter space, often finding near-optimal settings faster than exhaustive grid search when compute is constrained and the space is large.

---

**Q36. Correct: A**

Lasso (L1) regularization adds a penalty proportional to the absolute value of coefficients, which can drive some coefficients exactly to zero, effectively performing automatic feature selection.

---

**Q37. Correct: D**

Dropout randomly disables a fraction of neurons during each forward/backward pass in training, preventing the network from co-adapting too heavily on specific neurons and reducing overfitting.

---

**Q38. Correct: D**

With p = 0.12 > alpha = 0.05, the observed lift could easily be due to random chance, so the test is underpowered or inconclusive — the correct action is to gather more data before making a business decision.

---

**Q39. Correct: D**

This question is specific, measurable, time-bound, and tied directly to a testable business action (a discount), making it suitable for framing into a hypothesis and an experiment.

---

**Q40. Correct: B**

MRR growth inherently reflects new customer acquisition, upsells, and churn (retention) simultaneously, making it a composite indicator of overall business health rather than a single funnel stage.

---

**Q41. Correct: A**

Since p-value (0.03) is less than the pre-defined alpha threshold (0.05), the team rejects the null hypothesis at the chosen significance level, meaning the observed difference is considered statistically significant.

---

**Q42. Correct: B**

Presenting a confidence interval in plain language conveys both the estimated effect and the range of uncertainty around it, giving stakeholders a realistic picture for decision-making rather than a false sense of precision.

---

**Q43. Correct: C**

Effective data storytelling for executive, time-constrained audiences prioritizes a small number of relevant KPIs with explicit annotated takeaways, guiding the viewer directly to the business implication rather than requiring interpretation.

---

**Q44. Correct: A**

Line charts are the standard best-practice choice for showing trends over a continuous time axis, and using one line per region allows direct visual comparison of trend shape and magnitude across categories — exactly the requirement stated.

---

**Q45. Correct: B**

Best-practice data storytelling follows a narrative arc of setting context, presenting the central insight with supporting evidence, and closing with an actionable recommendation — this mirrors how stakeholders make decisions and is the structure emphasized in the AT-120 storytelling domain.

---

**Q46. Correct: D**

Root-cause-informed correction (absolute value or flag-for-review) preserves data integrity and is documented, which is the standard data wrangling practice tested in AT-120 before moving to EDA.

---

**Q47. Correct: C**

Data storytelling for non-technical audiences emphasizes a clear narrative: lead with the 'so what,' use one focused visualization, and end with an actionable recommendation, tailored to the audience and time constraint.

---

**Q48. Correct: D**

AT-120 covers generative-AI tools specifically for deriving and drafting narrative insights from EDA output, which directly matches the task of turning statistical patterns into readable summaries.

---

**Q49. Correct: B**

Standard exam time-management strategy is to flag-and-move: select a reasoned best guess, mark for review if time remains, and preserve pacing across all questions rather than risk running out of time.

---

**Q50. Correct: D**

When the mean is substantially greater than the median, this is a classic indicator of right-skew caused by outliers or a long tail, a core EDA concept tested on AT-120 regarding distribution shape.

---

