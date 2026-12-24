# Practice Test 2: AI+ Data Practitioner (AT-120): Exam Prep Course

- **Questions:** 50
- **Time limit:** 90 minutes
- **Passing score:** 70%%

> Answers are in `answer-key-2.md`. Track results in `score-tracker.md`.

---

**Q1.** A retail company deployed a machine learning model six months ago to predict customer churn. The model performed well initially, but the data science team now notices prediction accuracy has steadily declined even though no code changes were made. Customer behavior patterns have shifted due to new market conditions. Which phase of the data science lifecycle addresses this situation, and what is the BEST next step?

A) Return to the data collection phase and gather an entirely new dataset before taking any further action
B) Rerun exploratory data analysis on the original training dataset to recheck summary statistics
C) This is a monitoring and maintenance issue caused by data drift; the team should investigate drift and schedule model retraining
D) Redeploy the existing model to a different infrastructure environment to restore accuracy

---

**Q2.** A data team is scoping a new hire. The person needed will design and maintain automated pipelines that extract data from transactional databases, transform it, and load it into a centralized warehouse so that data scientists have clean, reliable data to work with. This person will NOT build or train predictive models. Which role BEST fits this description?

A) Machine Learning Engineer
B) Data Engineer
C) Data Scientist
D) Business Intelligence Analyst

---

**Q3.** Within the standard data science lifecycle taught in AT-120 (problem definition, data collection, data preparation, exploratory analysis, modeling, evaluation, deployment, monitoring), which phase is most directly where machine learning algorithms are selected and trained to produce a predictive output from already-cleaned data?

A) Data preparation phase
B) Business/problem understanding phase
C) Monitoring phase
D) Modeling phase

---

**Q4.** A data team runs an A/B test on a new checkout flow with only 40 users per group. The observed conversion lift is 3 percentage points, but the p-value is 0.18. Which interpretation of this result is BEST?

A) The test likely lacks statistical power due to the small sample size, so a non-significant result does not confirm there is no effect — a larger sample is needed before drawing conclusions
B) The result proves the new checkout flow has no effect on conversion, since p is greater than 0.05
C) Since the p-value is relatively low, the team should treat it as marginally significant and ship the change
D) The p-value shows there is an 18% chance that the null hypothesis is true

---

**Q5.** An analyst wants to test whether there is a significant relationship between customer region (Northeast, South, Midwest, West) and preferred payment method (Credit Card, Debit Card, Digital Wallet). Both variables are categorical. Which statistical test should be used?

A) Pearson correlation coefficient
B) One-way ANOVA
C) Independent samples t-test
D) Chi-square test of independence

---

**Q6.** A data practitioner constructs a 99% confidence interval for the mean delivery time of an e-commerce platform using the standard normal distribution. Which z-score value should be used in the margin-of-error calculation?

A) 1.64
B) 2.58
C) 2.33
D) 1.96

---

**Q7.** A retail analytics team ingests continuous clickstream events from a web app. Each event is semi-structured JSON containing nested arrays (cart items) and arrives at high velocity around the clock. The team needs the data available for a real-time dashboard AND for later batch ML model training. Which data handling strategy BEST fits these requirements?

A) Convert every nested JSON event into XML before storage to guarantee a strictly structured format for compliance
B) Insert each event directly into a relational database, flattening all nested arrays into separate normalized tables before every write
C) Write events into a streaming platform (e.g., Kafka) for low-latency real-time processing, then persist the raw JSON into a data lake for downstream batch analytics
D) Export events into hourly CSV files and load them manually into a spreadsheet for review

---

**Q8.** A developer must collect stock price updates that change roughly every second from a financial data provider. The goal is to trigger alerts within 200ms of a price change, with continuous delivery rather than the client repeatedly asking for updates. Which data source type BEST matches this requirement?

A) A streaming API/WebSocket feed that pushes price updates to the client as events occur
B) A nightly batch file export (flat CSV) delivered via the provider's FTP server
C) A relational database read-replica queried by the client every 5 minutes
D) A paginated REST API that the client polls with a GET request every 30 seconds

---

**Q9.** A data practitioner must choose a storage format for a large structured dataset with 200 columns and billions of rows. Analytical queries typically select only a handful of columns at a time for aggregation. Which format choice is correct, and why?

A) Columnar format such as Parquet, because it reads and compresses only the needed columns, minimizing I/O for column-based aggregations
B) Row-based CSV, because human-readability matters more than query performance at this scale
C) XML, because strict schema validation is mandatory for datasets with billions of rows
D) JSON, because its nested hierarchical structure makes column-level aggregation faster

---

**Q10.** A data scientist has a pandas DataFrame with a DateTimeIndex and a 'temperature' column containing scattered missing values, including some gaps at the very start of the series. The team wants each missing value filled using the most recent prior valid reading, except where no prior valid reading exists — in that case the next valid reading should be used instead. Which approach BEST meets these requirements?

A) df['temperature'].fillna(method='ffill')
B) df['temperature'].fillna(method='ffill').fillna(method='bfill')
C) df['temperature'].interpolate(method='linear')
D) df['temperature'].fillna(df['temperature'].mean())

---

**Q11.** A 'transactions' DataFrame (indexed by transaction_id) includes a customer_id column. A separate 'customers' DataFrame is indexed by customer_id itself rather than having it as a regular column. The combined result must preserve every transaction row even when no matching customer record exists. Which call correctly produces this result?

A) pd.concat([transactions, customers], axis=1)
B) transactions.merge(customers, on='customer_id', how='inner')
C) transactions.merge(customers, left_on='customer_id', right_index=True, how='left')
D) transactions.join(customers, on='customer_id', how='right')

---

**Q12.** A practitioner must read a 50 GB CSV file into pandas on a machine with 16 GB RAM, processing it in manageable pieces without loading the full file into memory at once. Which pd.read_csv() parameter directly enables this?

A) dtype='category'
B) low_memory=False
C) engine='pyarrow'
D) chunksize=100000

---

**Q13.** Which statement correctly differentiates a NumPy ndarray from a pandas Series?

A) An ndarray requires homogeneous-type elements, while a pandas Series wraps similarly homogeneous data with an explicit index that enables label-based alignment
B) An ndarray supports only numeric dtypes, while a pandas Series cannot hold NaN values
C) A pandas Series cannot be converted back into a NumPy array
D) ndarray operations are always slower than equivalent Series operations because of pandas' indexing overhead

---

**Q14.** A DataFrame with 5 million rows has a 'price' column. A practitioner needs to create a new column equal to price squared minus 10, computed as efficiently as possible at this scale. Which approach is BEST for performance?

A) df['new'] = df['price'].apply(lambda x: x**2 - 10)
B) df['new'] = df['price']**2 - 10
C) df['new'] = df.apply(lambda row: row['price']**2 - 10, axis=1)
D) df['new'] = [x**2 - 10 for x in df['price']]

---

**Q15.** A researcher is studying household income using a national survey. Respondents with very high incomes are significantly more likely to leave the income field blank than other respondents, and no other recorded variable explains this pattern. Which approach correctly addresses this missing data mechanism?

A) Apply mean imputation, since the missingness pattern is effectively random across the dataset
B) Explicitly model the missingness (e.g., add a missing-indicator flag and use methods designed for data missing not at random, such as multiple imputation incorporating auxiliary information)
C) Drop all rows with missing income values to keep the dataset simple
D) Use listwise deletion, since the data is missing at random relative to observed variables

---

**Q16.** A dataset contains 50 numeric features with complex nonlinear relationships. Some data points are anomalous only when considering combinations of features together — no single feature value is extreme on its own. Which outlier detection approach is most appropriate?

A) Apply the IQR method independently to each feature and flag any row with one out-of-range value
B) Apply a Z-score threshold of 3 to each column separately
C) Train an Isolation Forest on all features jointly to detect multivariate anomalies
D) Remove any point where a single feature exceeds 1.5 times the IQR

---

**Q17.** A dataset of transaction amounts contains a long right tail with a small number of extreme high-value outliers. These features will be used in a K-Nearest Neighbors model, which is sensitive to feature scale. Which scaling approach best minimizes the influence of the outliers while still standardizing the feature range?

A) StandardScaler, which centers using the mean and scales using the standard deviation
B) RobustScaler, which centers using the median and scales using the interquartile range
C) MinMaxScaler, which rescales values into a fixed 0–1 range
D) L2 normalization applied per sample (row-wise) instead of per feature

---

**Q18.** A tabular dataset includes a 'zip_code' categorical feature with 15,000 unique values and will be used to train a gradient boosting model to predict loan default. The team is concerned about dimensionality explosion and overfitting from this high-cardinality feature. Which encoding approach is the best fit?

A) One-hot encoding, to preserve every category as a separate binary column
B) Label encoding, assigning each zip code an arbitrary integer
C) Target encoding, replacing each category with a smoothed/regularized mean of the target variable for that category
D) Binary encoding, representing each category as a short bit sequence

---

**Q19.** A data scientist splits a dataset into training and test sets before building a model that uses scaled numeric features. Which scaling workflow correctly avoids data leakage?

A) Fit the scaler only on the training set, then use those same fitted parameters to transform both the training and test sets
B) Fit two separate scalers independently — one on the training set and one on the test set — then transform each set with its own scaler
C) Split the data first, but compute scaling statistics using the test set, then apply them to both sets
D) Fit the scaler on the combined training and test data, then transform both sets using that single scaler

---

**Q20.** You are performing EDA on a numeric feature and suspect it has a bimodal distribution within each of 5 category groups. You need to compare the distributions across categories in a way that reveals multimodal shape, not just quartiles. Which plot type is BEST suited for this?

A) Box plot
B) Bar chart of group means
C) Histogram overlay with scatter points
D) Violin plot

---

**Q21.** You are plotting two continuous variables from a dataset of 50,000 records, but the resulting scatter plot is a solid blob due to overplotting, and no relationship pattern is visible. Which technique BEST reveals the underlying density relationship?

A) Hexbin plot (2D density binning)
B) Increase the marker size on the scatter plot
C) Line plot connecting points in dataset order
D) Pie chart of correlation bins

---

**Q22.** An analyst wants to quantify the strength of a monotonic but clearly non-linear relationship between two variables, where a linear correlation measure appears to understate the true association seen in the scatter plot. Which measure should be used instead?

A) Pearson correlation coefficient
B) Covariance
C) R² from a linear regression fit
D) Spearman rank correlation

---

**Q23.** You run sns.pairplot(df, hue='species') on a dataset with 4 numeric features and 3 categories. What does seaborn draw by default on the diagonal cells of the resulting grid, where a feature would otherwise be plotted against itself?

A) KDE (or histogram) plot of the feature split by hue category
B) Scatter plot of the feature against itself
C) Correlation heatmap cell
D) Box plot of the feature

---

**Q24.** In an EDA summary of transaction amounts (a classic right-skewed real-world numeric variable), why does the exam emphasize reporting the median alongside the mean rather than relying on the mean alone?

A) Median is always mathematically larger than the mean for skewed data
B) Mean and median are always equal for skewed data, so reporting both is redundant
C) Mean is heavily influenced by outliers and skew, while median is robust, so reporting both gives a more complete picture of central tendency
D) Median cannot be computed for continuous data, so mean must be used instead

---

**Q25.** A financial analyst uploads a company's quarterly transactions CSV into a public LLM chat tool and asks it to compute total revenue by region and write a narrative summary. The LLM returns a narrative with specific regional totals, but when the analyst checks the figures against a pivot table built directly from the CSV, several totals do not match. What is the BEST practice to prevent this issue in future GenAI-assisted analysis?

A) Trust the LLM's output since large language models are trained on extensive numerical data and rarely make computational errors
B) Always validate any numeric claims or statistics generated by the LLM against calculations performed directly on the actual dataset before using them in reports
C) Ask the LLM to regenerate the analysis three times and average the three sets of totals to cancel out errors
D) Switch to a longer, more detailed prompt with extra adjectives describing the desired tone of the narrative

---

**Q26.** A data team wants an LLM to generate an accurate SQL query against a 15-table sales database to answer a specific business question. Which prompting approach is MOST likely to produce a correct, executable query on the first attempt?

A) Include the exact relevant table names, column names, data types, and relationships directly in the prompt alongside the specific business question
B) Give the LLM only the business question in plain English and let it infer table and column names from common naming conventions
C) Ask the LLM to first guess what the schema probably looks like, then write the query based on that guess
D) Use a long chain-of-thought prompt that asks the LLM to reason step by step, but omit any schema details to keep the prompt short

---

**Q27.** A data team wants to use a public, internet-hosted generative AI tool to speed up exploratory analysis on a dataset that includes customer names, email addresses, and account numbers. Which approach BEST balances the productivity benefits of GenAI tools with data privacy and governance requirements?

A) Upload the complete raw dataset, including all PII fields, to the public tool to get the fastest and most complete analysis
B) Mask or remove PII fields (or use aggregated/summarized data) before sharing with the public tool, or use an enterprise-tier LLM service with contractual data governance and no-training guarantees
C) Avoid using any generative AI tools for this project entirely, since any dataset containing PII cannot be analyzed with AI assistance
D) Encrypt the CSV file before uploading it, since the public LLM tool will automatically decrypt and securely process encrypted files without exposing the data

---

**Q28.** A fraud detection model flags transactions, but only 0.5% of all transactions in the dataset are actually fraudulent. Which evaluation metric BEST assesses this model's real-world performance?

A) Accuracy
B) ROC AUC
C) Precision-Recall AUC
D) R-squared

---

**Q29.** A regression model has several highly correlated input features. Coefficient estimates swing wildly with small changes in the training data, making the model unstable and hard to interpret. What is the BEST remedy?

A) Increase training data by duplicating existing rows
B) Switch to k-means clustering to identify and remove outliers
C) Apply Ridge regression (L2 regularization) to stabilize the coefficients
D) Remove the train/test split entirely so the model trains on 100% of the data

---

**Q30.** A data scientist needs to segment customers into unsupervised groups but does not know the number of clusters in advance, and exploratory analysis shows the natural groupings are non-globular (irregularly shaped, with varying density). Which algorithm is the BEST fit?

A) K-means clustering requiring a predefined k
B) DBSCAN clustering based on density
C) Decision tree regression
D) Linear discriminant analysis

---

**Q31.** A binary classification dataset has a 90/10 class split. After performing a standard random 80/20 train-test split, the test set ends up with only 2% minority-class samples, making evaluation metrics unreliable. Which split configuration should be used instead?

A) Use a stratified train-test split preserving the original class proportions
B) Increase the test set to 50% of the total data
C) Apply min-max scaling to the labels before splitting
D) Use k-fold cross-validation with k=2 only

---

**Q32.** A model achieves 99% accuracy on the training set but only 65% accuracy on the held-out test set. What is this phenomenon called, and what is the appropriate remedy?

A) Underfitting — the model should be made more complex
B) Overfitting — apply regularization, prune the model, or gather more training data
C) Data leakage — duplicate rows must be removed from the test set
D) Class imbalance — apply oversampling to the minority class

---

**Q33.** A data scientist trains a gradient boosting model with 500 trees and a learning rate of 0.01, using no early stopping. Training accuracy reaches 99.8%, but validation accuracy plateaus at 82% after roughly 150 trees are added. Which single adjustment BEST addresses this problem?

A) Increase the learning rate to 0.5 to speed up convergence
B) Implement early stopping monitored on the validation set with a patience of roughly 20 rounds
C) Increase max_depth of each tree to capture more feature interactions
D) Switch to a single deep decision tree for simplicity

---

**Q34.** A team wants to tune hyperparameters via grid search while also obtaining an unbiased estimate of the final model's generalization performance, with no leakage from the tuning process into the performance estimate. Which approach correctly achieves both goals?

A) Split the data once into train/test, and tune hyperparameters using test-set accuracy as feedback
B) Perform grid search using 10-fold cross-validation on the entire dataset, then report the best CV score as the final performance estimate
C) Use nested cross-validation: an outer loop for performance estimation and an inner loop for hyperparameter selection
D) Use leave-one-out cross-validation only on the held-out test set

---

**Q35.** A linear model is being built on a dataset with 10,000 features, where domain knowledge suggests only around 50 features are actually relevant. Which regularization technique should be applied so the model automatically performs feature selection by driving irrelevant coefficients exactly to zero?

A) L1 (Lasso) regularization
B) L2 (Ridge) regularization
C) Elastic Net with l1_ratio = 0 (pure L2 penalty)
D) No regularization — rely on feature scaling instead

---

**Q36.** A company trains several heterogeneous base learners — logistic regression, an SVM, and a neural network — on the same dataset, then trains a separate meta-model that takes these base learners' predictions as input to produce a final, improved prediction. Which ensemble technique is being described?

A) Bagging
B) Random Forest
C) AdaBoost
D) Stacking

---

**Q37.** During training of a feedforward neural network, dropout with rate 0.5 is applied to a hidden layer. What is the PRIMARY purpose of this technique?

A) Speed up convergence by reducing the number of weight updates per epoch
B) Reduce the vanishing gradient problem in deep networks
C) Normalize the input distribution of each layer
D) Prevent overfitting by randomly deactivating neurons during each training pass, forcing redundant representations

---

**Q38.** A product team runs an A/B test on a redesigned signup flow with a pre-calculated required sample size of 40,000 users per variant (based on alpha=0.05, power=80%, baseline=10%, MDE=1%). After only 8,000 users per variant, the dashboard shows p=0.04 favoring the treatment. The team wants to ship immediately. What is the correct recommendation?

A) Ship the treatment immediately since p<0.05 confirms statistical significance
B) Switch to a one-tailed test to reach significance faster with the current sample
C) Average the p-values from this point forward with the final p-value to decide
D) Continue the test to the pre-calculated sample size, since stopping early on a significant p-value inflates the false positive rate (repeated significance testing / peeking problem)

---

**Q39.** A subscription streaming company tracks Monthly Active Users (MAU), which has grown 15% quarter-over-quarter. Leadership wants to use a single metric to represent genuine long-term product health, since MAU growth has coincided with a rising cancellation rate among new cohorts. Which metric BEST serves this purpose?

A) Total cumulative signups since launch
B) Average session duration per active user
C) Monthly Active Users (MAU) growth rate
D) Churn-adjusted customer lifetime value (LTV) computed per cohort

---

**Q40.** An analyst is planning a sample size calculation for an A/B test with alpha=0.05 and power=80%. Which single change to the test parameters would require the LARGEST increase in the required sample size per variant?

A) Reducing the minimum detectable effect (MDE) from 2% to 0.5%
B) Increasing the significance level (alpha) from 0.05 to 0.10
C) Increasing statistical power from 80% to 85%
D) Switching from a two-tailed to a one-tailed hypothesis test

---

**Q41.** A stakeholder reviewing an experiment report says: 'The 95% confidence interval for the lift is [1%, 9%], so there is a 95% probability that the true lift is between 1% and 9%.' From a frequentist statistics standpoint used in AT-120 decision-making content, what is wrong with this interpretation?

A) A frequentist confidence interval means that 95% of such intervals, if the experiment were repeated many times, would contain the true fixed parameter — it does not assign a probability to this specific interval containing the true value
B) The interval should have been reported as a single point estimate instead
C) Nothing is wrong; this is the correct textbook interpretation of a confidence interval
D) The interval should be converted to a p-value before stakeholders can interpret it correctly

---

**Q42.** A team runs one A/B test but monitors 12 different secondary metrics (revenue, CTR, time-on-page, retention, etc.) for significance at alpha=0.05 each, in addition to the single pre-registered primary metric. Without any adjustment, what is the main statistical risk introduced by monitoring these 12 additional metrics?

A) The test automatically gains more statistical power as more metrics are tracked
B) Tracking additional metrics has no effect on the statistical validity of any individual metric's p-value
C) The sample size requirement for the primary metric is automatically reduced
D) The overall probability of observing at least one false-positive significant result by chance rises well above 5%, a multiple comparisons problem requiring correction (e.g., Bonferroni) or pre-specification of the primary metric

---

**Q43.** A regional sales director must present Q4 underperformance in one specific territory to the executive committee, who will decide whether to close that territory, within a 15-minute meeting with no time for pre-reading. The director has a live Power BI dashboard with 12 interactive visuals covering all territories. Which approach BEST meets the audience's needs?

A) Build a three-slide narrative: context (territory trend), key finding (root-cause call-out on the specific decline driver), and a recommended action, each with one annotated chart
B) Share the full interactive dashboard link before the meeting and let executives explore the data at their own pace
C) Project the live dashboard and switch between the 12 visuals during the meeting
D) Export all 12 visuals onto a single static one-pager grid for quick scanning

---

**Q44.** A data storyteller wants to show how five product lines' market share evolved across 8 consecutive quarters, while making it easy for a non-technical audience to track each product line's individual trajectory over time. Which visualization is the correct choice?

A) A single pie chart updated per quarter and animated across the 8 quarters
B) A 100% stacked area chart with 5 bands representing the product lines
C) Small multiples: five separate line charts, one per product line, each spanning all eight quarters, with a shared y-axis
D) Small multiples: eight separate line charts, one per quarter, each showing all five product lines

---

**Q45.** Which narrative structure is MOST appropriate for a data story delivered to a C-suite audience that has only five minutes and needs to immediately grasp the recommended decision?

A) A chronological walkthrough of the full analysis process from data collection to conclusion
B) Three-act structure (setup, rising conflict, resolution) mirroring traditional storytelling
C) A Socratic structure that poses a series of open questions for the audience to answer collaboratively
D) BLUF (Bottom-Line-Up-Front): lead with the key finding and recommendation, then supply supporting evidence

---

**Q46.** A capstone team predicting customer churn randomly splits train/test data before computing rolling-average features that incorporate future timestamps relative to each row. During the exam simulation, this scenario is designed to test recognition of a specific pitfall. What is the issue and the single best fix?

A) Overfitting — fix by adding L2 regularization to the model
B) Data leakage — fix by recomputing features using only past data and splitting chronologically instead of randomly
C) Multicollinearity — fix by dropping highly correlated features
D) Underfitting — fix by increasing model complexity

---

**Q47.** During the AT-120 exam simulation, you have 90 minutes for 60 questions, with a double-weighted scenario/code section near the end. At the 60-minute mark you are only on question 45. What is the BEST exam time-management strategy?

A) Slow down to guarantee perfect accuracy on remaining questions, even if some are left unanswered
B) Flag difficult questions, submit a best-guess answer for every remaining item on the first pass, then return to flagged items if time remains
C) Submit the exam early to avoid any scoring penalty for unanswered questions
D) Skip the double-weighted section entirely to protect time for the easier questions

---

**Q48.** In the capstone's EDA phase, you want to use a generative-AI tool to surface non-obvious correlations and propose hypotheses across a 50-column mixed numeric/categorical dataset without hand-coding every pairwise test. Which approach BEST reflects the AT-120 GenAI-for-insights workflow?

A) Manually write custom pandas profiling scripts to test every possible column pair before considering GenAI
B) Use a GenAI image-generation tool to produce marketing visuals representing the dataset
C) Feed the GenAI assistant a summarized data dictionary and representative sample rows, then prompt it to propose correlation hypotheses and suggest visualizations to verify them
D) Ask the GenAI tool to output a final certified statistical result directly, without providing it any data context

---

**Q49.** A capstone churn model has classes split 95% no-churn / 5% churn. The team reports 95% accuracy, but stakeholders say the model is useless in production because it never flags churners. Which single change to the evaluation configuration BEST addresses this?

A) Increase the number of trees in the ensemble model
B) Reduce the size of the test set so reported accuracy improves
C) Replace accuracy with recall, F1-score, or precision-recall AUC to properly evaluate performance on the minority churn class
D) Normalize all numeric features before training

---

**Q50.** In the capstone's final data storytelling deliverable, which principle differentiates an exam-ready data story from a plain EDA report, per AT-120's data storytelling guidance?

A) Including every statistical test performed during EDA regardless of its relevance to the business question
B) Presenting raw code and log output so technical reviewers can audit the analysis without any narrative explanation
C) Maximizing the number of charts included to demonstrate the thoroughness of the analysis
D) Structuring a clear narrative arc around the business question, supported by evidence-backed insights and a specific recommended action

---

