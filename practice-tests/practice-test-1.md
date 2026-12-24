# Practice Test 1: AI+ Data Practitioner (AT-120): Exam Prep Course

- **Questions:** 50
- **Time limit:** 90 minutes
- **Passing score:** 70%%

> Answers are in `answer-key-1.md`. Track results in `score-tracker.md`.

---

**Q1.** A startup has finished collecting raw sales data and has cleaned and transformed it into a usable format. Before building any predictive model, the team now wants to visualize distributions, check for correlations between variables, and identify outliers. Which phase of the data science lifecycle does this activity represent?

A) Data collection
B) Model deployment
C) Exploratory data analysis
D) Data storytelling

---

**Q2.** A growing analytics team needs someone to design and maintain the automated pipelines that extract data from production databases, transform it, and load it into a data warehouse so analysts can query it reliably. Which data science role is BEST suited to own this responsibility?

A) Data engineer
B) Business analyst
C) Data scientist
D) Data storyteller

---

**Q3.** A retail company wants a system that automatically learns from thousands of historical, labeled customer transactions to predict which new transactions are fraudulent, without a human manually writing rules for each case. Within the data science lifecycle, this capability is an example of which stage?

A) Data wrangling
B) Data collection
C) Data storytelling
D) Machine learning / model building

---

**Q4.** A retail analytics team wants to test whether a new checkout UI increases average order value compared to the old UI. They randomly assign 500 customers to each version and plan to compare the means using a significance level of 0.05. After running the test, they get a p-value of 0.03. Which conclusion is BEST supported by this result?

A) There is a 97% probability that the new UI causes higher order values
B) The null hypothesis of no difference in means is rejected at the 0.05 significance level
C) The test is inconclusive because the p-value is below 0.05
D) The alternative hypothesis is proven true with certainty

---

**Q5.** A data analyst computes the correlation coefficient between ice cream sales and shark attacks and finds r = 0.85, a strong positive correlation. Which statement correctly explains this finding in the context of AT-120 statistical literacy?

A) Correlation does not imply causation; a confounding variable such as warm weather likely drives both variables
B) Ice cream sales directly cause more shark attacks due to increased beach activity
C) The strong correlation proves a causal link that must be investigated further
D) Shark attacks cause people to buy more ice cream afterward as a stress response

---

**Q6.** A dataset of exam scores is approximately normally distributed with a mean of 75 and a standard deviation of 5. Using the empirical rule, approximately what percentage of scores fall between 65 and 85?

A) 68%
B) 99.7%
C) 95%
D) 50%

---

**Q7.** A retail analytics team receives customer purchase records from a point-of-sale system, each with fixed fields for date, product ID, quantity, and price, stored in neat rows and columns. Which category BEST describes this data?

A) Structured data, because it fits a predefined schema with rows and columns
B) Unstructured data, because it comes from a live system
C) Semi-structured data, because it includes multiple fields
D) Streaming data, because it originates from a POS system

---

**Q8.** A data practitioner needs to pull hierarchical, nested configuration data from a REST API where fields vary slightly between records and some records have optional nested arrays. Which format is BEST suited for representing this data?

A) CSV, because it is simple and widely supported
B) Fixed-width text, because it preserves column alignment
C) JSON, because it naturally supports nested and variable structures
D) A flat relational table, because it enforces one strict schema

---

**Q9.** Which of the following is a key exam-tested difference between batch data collection and streaming data collection?

A) Batch data is always unstructured, while streaming data is always structured
B) Batch data can only come from databases, while streaming data can only come from APIs
C) Streaming data cannot be stored, while batch data must be stored permanently
D) Streaming data is collected and processed continuously in near real time, while batch data is collected and processed at scheduled intervals

---

**Q10.** A data practitioner has a pandas DataFrame `df` with a column 'age' containing some NaN values due to missing survey responses. Before running statistical analysis, the practitioner wants to replace missing values with the column's median value. Which approach BEST accomplishes this?

A) df['age'] = df['age'].dropna()
B) df['age'] = df['age'].replace(np.nan, 0)
C) df['age'] = df['age'].fillna(df['age'].median())
D) df.drop('age', axis=1, inplace=True)

---

**Q11.** A data practitioner needs to perform element-wise multiplication on two large numeric arrays with millions of values, and performance is critical. Which library is BEST suited for this task?

A) NumPy
B) pandas
C) Matplotlib
D) collections

---

**Q12.** A practitioner is loading a CSV file where fields are separated by semicolons instead of commas, and the first column should be used as the DataFrame's index. Which pandas call correctly loads this file?

A) pd.read_csv('data.csv', delimiter=';', index_col=0)
B) pd.read_csv('data.csv', sep=',', index_col=0)
C) pd.read_csv('data.csv', sep=';', header=None)
D) pd.read_table('data.csv', sep=',')

---

**Q13.** A company has two pandas DataFrames: 'orders' containing order_id and customer_id, and 'customers' containing customer_id and customer_name. The practitioner needs a single DataFrame combining order details with customer names, keeping only rows where customer_id exists in both DataFrames. Which operation BEST achieves this?

A) pd.concat([orders, customers], axis=1)
B) orders.append(customers)
C) pd.concat([orders, customers], axis=0)
D) orders.merge(customers, on='customer_id', how='inner')

---

**Q14.** In pandas, what is the key structural difference between a Series and a DataFrame?

A) A Series is a one-dimensional labeled array, while a DataFrame is a two-dimensional labeled data structure with columns
B) A Series can only store numeric data, while a DataFrame can store any data type
C) A Series requires a NumPy array, while a DataFrame does not use NumPy at all
D) A DataFrame cannot have a custom index, while a Series always does

---

**Q15.** A dataset of customer transactions has a numeric 'age' column where 5% of values are missing completely at random (MCAR), and the distribution of age is approximately symmetric. Which imputation approach is MOST appropriate?

A) Drop all rows with missing age values
B) Impute missing values with the mean of the age column
C) Impute missing values with the mode of the age column
D) Impute missing values with the median of the age column

---

**Q16.** A dataset contains a right-skewed 'annual_income' feature with several extreme outliers that are legitimate values (not data entry errors). The data scientist wants to reduce the influence of these outliers on a downstream linear regression model without discarding the records. Which technique BEST meets this requirement?

A) Apply a log transformation to the income column
B) Replace the outlier values with the column mean
C) Convert income into a binary high/low income category
D) Remove all records with income above the 95th percentile

---

**Q17.** A categorical feature 'zip_code' contains over 15,000 unique values. The model being trained is a gradient-boosted tree ensemble. Which encoding approach is MOST appropriate to avoid excessive dimensionality while retaining predictive signal?

A) One-hot encode zip_code into 15,000 binary columns
B) Use ordinal encoding with arbitrary integer labels for each zip code
C) Use label encoding based on alphabetical order of zip codes
D) Apply target encoding using the mean of the target variable per zip code

---

**Q18.** A dataset will be used to train a k-means clustering model. The numeric features have different units and several extreme outliers. Which scaling technique is MOST appropriate before clustering?

A) Apply Min-Max scaling to compress all features to the 0 to 1 range
B) Apply standard scaling (z-score normalization) based on mean and standard deviation
C) Use RobustScaler, scaling based on the median and interquartile range
D) Skip scaling because k-means is a tree-based algorithm that is scale-invariant

---

**Q19.** Which statement correctly differentiates min-max normalization from z-score standardization?

A) Min-max scaling centers data around zero with unit variance, while z-score bounds values between 0 and 1
B) Min-max scaling rescales values to a fixed range (commonly 0 to 1), while z-score standardization centers data around a mean of 0 with a standard deviation of 1
C) Both techniques produce identical results regardless of the presence of outliers
D) Z-score standardization is only applicable to categorical features, while min-max normalization is only applicable to numeric features

---

**Q20.** A data practitioner is analyzing a dataset of employee salaries at a mid-size company. Before running further statistical tests, she needs to quickly determine whether the salary distribution is skewed and whether any outliers exist, using a single plot. Which visualization BEST meets this requirement?

A) Scatter plot of salary versus employee ID
B) Box plot of salary values
C) Pie chart showing salary brackets as percentages
D) Line chart of salary over hire date

---

**Q21.** A marketing analyst wants to examine the relationship between advertising spend and sales revenue across 200 campaigns, and also wants to visually assess whether a linear trend exists between the two continuous variables. Which plot BEST satisfies this requirement?

A) A heatmap of the correlation matrix only
B) A bar chart comparing average sales per campaign
C) A scatter plot with a fitted regression line
D) A histogram of advertising spend values

---

**Q22.** During exploratory analysis of a dataset with six numeric features, a data practitioner wants a single output that shows pairwise scatter plots between every combination of features along with the distribution of each feature on the diagonal. Which seaborn function should be used?

A) sns.pairplot()
B) sns.heatmap()
C) sns.countplot()
D) sns.barplot()

---

**Q23.** In a standard box plot, the whiskers extend to 1.5 times the interquartile range (IQR) beyond the first and third quartiles. Data points falling beyond the whiskers are typically:

A) Automatically removed from the dataset before plotting
B) Plotted individually as potential outliers
C) Used to recalculate the median of the dataset
D) Merged into the nearest quartile boundary

---

**Q24.** While performing EDA, a data practitioner computes the Pearson correlation coefficient between two numeric variables and gets a value of -0.85. What does this value indicate?

A) A strong negative linear relationship
B) A weak positive linear relationship
C) No meaningful linear relationship between the variables
D) A strong positive linear relationship

---

**Q25.** A data analyst asks a generative AI assistant to summarize key trends from a quarterly sales dataset and generate a written insight report. The AI produces a polished report citing a 34% increase in a specific region, but this figure does not appear anywhere in the source data. What is the BEST explanation and next step?

A) The AI compressed the data using statistical sampling, so the analyst should accept the figure as a reasonable estimate
B) The AI hallucinated the figure by generating plausible-sounding but unverified content, so the analyst must manually validate all numeric claims against the source data before using the report
C) The dataset must be corrupted, so the analyst should discard it and request a new export
D) The AI applied a predictive model to forecast future sales, so the figure represents a valid projection rather than an error

---

**Q26.** When prompting a generative AI tool to help write a SQL query for exploratory data analysis, which practice MOST improves the reliability of the generated query?

A) Ask the AI to write the most advanced query possible to minimize the number of follow-up prompts
B) Accept the first generated query as final to save time, since modern AI tools rarely make syntax errors
C) Omit table and column details so the AI can infer the most general-purpose query structure
D) Provide the exact table schema, column names, and data types in the prompt, then review and test the generated query against the actual database

---

**Q27.** Which statement BEST describes a fundamental limit of using generative AI tools to derive analytical insights from data?

A) Generative AI tools lack true understanding of the data's context and can produce confident but incorrect conclusions, so outputs require human review and domain validation
B) Generative AI tools can fully replace human domain expertise in interpreting statistical significance
C) Generative AI tools eliminate the need for data validation since their training data includes verified statistical methods
D) Generative AI outputs always reflect real-time data because models are automatically updated with the user's dataset

---

**Q28.** A real estate analytics team is building a model to predict the exact sale price of a house in dollars based on square footage, location, and number of bedrooms. The sale price is a continuous numeric value. Which type of machine learning approach BEST fits this requirement?

A) Classification algorithm, since the model must assign the house to a category
B) Clustering algorithm, since houses need to be grouped by similarity
C) Regression algorithm, since the output is a continuous numeric value
D) Association rule mining, since the goal is to find co-occurring features

---

**Q29.** A retail company has transaction data for 50,000 customers but no predefined labels indicating which 'type' of customer each one is. They want to discover natural groupings of customers based on purchasing behavior so marketing can target each group differently. Which approach BEST meets this need?

A) Logistic regression to classify customers into predefined categories
B) Decision tree classification trained on labeled customer segments
C) Unsupervised clustering (e.g., K-means) to group customers based on behavior patterns without predefined labels
D) Linear regression to predict each customer's total spend

---

**Q30.** A data team needs to build a model that predicts whether an incoming email is 'spam' or 'not spam' based on text features. This is a binary outcome. Which algorithm is MOST appropriate for this task?

A) Linear regression, since it predicts numeric values efficiently
B) K-means clustering, since it naturally separates data into two groups
C) Principal Component Analysis (PCA), since it reduces email text to fewer dimensions
D) Logistic regression, since it models the probability of a binary categorical outcome

---

**Q31.** A data practitioner has a dataset of 10,000 labeled records and wants to evaluate how well a trained model generalizes to data it has never seen, while still retaining enough data to train the model effectively. Which data split configuration is the standard practice for this purpose?

A) Use 50% of data for training and 50% for testing to ensure maximum fairness
B) Use approximately 80% of data for training and 20% for testing (a common train/test split ratio)
C) Use 99% of data for training and 1% for testing to maximize training data
D) Train and test on the same full dataset to make the evaluation consistent

---

**Q32.** A model achieves 98% accuracy on the training dataset but only 65% accuracy when evaluated on new, unseen test data. What phenomenon does this performance gap indicate?

A) Underfitting, because the model is too simple to capture patterns in the data
B) Cross-validation failure, because the model wasn't validated using k-folds
C) Overfitting, because the model has learned the training data too closely, including noise, and fails to generalize
D) Regularization, because the model has been penalized for having too many features

---

**Q33.** A data scientist trains a single decision tree on a customer churn dataset and observes high variance — the model performs very differently depending on which training subset is used. Which technique BEST addresses this issue while keeping the base learner as a decision tree?

A) Reduce the number of features used to train the single tree
B) Train a random forest that aggregates predictions from many trees built on bootstrapped samples
C) Increase the maximum depth of the single decision tree
D) Switch to a single linear regression model instead of a tree

---

**Q34.** A team has only 150 labeled samples for a fraud detection model and wants a reliable estimate of generalization performance before deploying. Which approach is BEST suited for this small dataset?

A) Use a single 50/50 train-test split and report that accuracy
B) Use k-fold cross-validation (e.g., k=10) to average performance across multiple folds
C) Train once on all 150 samples and report training accuracy
D) Hold out 90% of the data for testing and train on the remaining 10%

---

**Q35.** During hyperparameter tuning of a gradient boosting model, a practitioner needs to search a large space including learning rate, max depth, and number of estimators, but has limited compute budget and cannot exhaustively test every combination. Which tuning strategy is MOST appropriate?

A) Grid search over every combination of all three hyperparameters
B) Manual trial and error with no systematic search
C) Random search that samples a fixed number of random combinations from the hyperparameter space
D) Train only with default hyperparameter values and skip tuning entirely

---

**Q36.** A linear regression model is overfitting, and the data scientist wants a regularization technique that can shrink some feature coefficients exactly to zero, effectively performing feature selection. Which regularization method should be used?

A) Lasso regression (L1 regularization)
B) Ridge regression (L2 regularization)
C) No regularization, just reduce the learning rate
D) Early stopping during gradient descent

---

**Q37.** A neural network trained on a medical imaging dataset achieves 99% training accuracy but only 70% validation accuracy. Which technique is designed specifically to reduce overfitting by randomly deactivating a fraction of neurons during each training pass?

A) Batch normalization
B) Increasing the number of hidden layers
C) Using a higher learning rate
D) Dropout

---

**Q38.** An e-commerce team runs an A/B test on a checkout button color with 10,000 users per group. The control group converts at 5.0% and the test group at 5.3%, but the p-value for the difference is 0.12 (alpha = 0.05). What should the team do next?

A) Reduce the sample size to speed up the next test
B) Adopt the new button color immediately since conversion increased
C) Switch to a before-and-after test instead of A/B testing
D) Continue collecting data since the result is not statistically significant

---

**Q39.** A retail company states its goal as 'use data to improve sales.' Which of the following is the best reframing into a measurable, decision-focused question for a data-driven initiative?

A) What is our total revenue?
B) How can we use AI to improve everything?
C) What is the average order value?
D) Does offering a 10% discount to lapsed customers increase their repurchase rate within 30 days?

---

**Q40.** A subscription SaaS company wants a single top-level metric that reflects long-term business health by capturing the combined effects of acquisition, retention, and monetization. Which metric is the best choice as a North Star Metric?

A) Daily website visits
B) Monthly Recurring Revenue (MRR) growth
C) Number of marketing emails sent
D) Total signups per day

---

**Q41.** A team configures an A/B test with a significance level (alpha) of 0.05 before running it. After the test, the p-value is calculated as 0.03. Under this pre-set configuration, what is the correct interpretation?

A) The result is statistically significant because the p-value (0.03) is less than alpha (0.05)
B) The result is not significant because the p-value is low
C) The test must be rerun with alpha = 0.01
D) The null hypothesis is proven true

---

**Q42.** Which approach best communicates statistical uncertainty in A/B test results to non-technical stakeholders?

A) Report only the point estimate (e.g., 'conversion increased by 5%') without additional context
B) Present the result along with a confidence interval and explain the range of plausible effects (e.g., 'we are 95% confident the true lift is between 1% and 9%')
C) Avoid using percentages and only report raw p-values
D) State that the result is 'proven' whenever p < 0.05

---

**Q43.** A data practitioner is preparing a quarterly sales dashboard for a company's executive board, none of whom have technical backgrounds. The board has only 10 minutes to review the dashboard before a decision meeting. Which approach BEST supports persuasive, non-technical communication?

A) Include every available metric from the data warehouse so the board can explore any angle they wish
B) Present raw data tables with conditional formatting instead of charts, since tables are more precise than visualizations
C) Build a single dashboard view with 3-4 key KPIs, clear annotations highlighting the business implication, and a short headline insight for each chart
D) Use default chart colors and auto-generated titles from the BI tool to keep the dashboard objective and unbiased

---

**Q44.** A practitioner wants to show how monthly customer churn has changed over the past 24 months, while also comparing churn trends across three regions. Which visualization BEST fits this requirement?

A) A line chart with time on the x-axis, churn rate on the y-axis, and a separate line per region
B) A pie chart showing the proportion of churned vs retained customers for the most recent month only
C) A single stacked bar chart showing total churn per month with no regional breakdown
D) A table listing raw churn counts for each region and month without any chart

---

**Q45.** Which structure reflects the recommended narrative arc for presenting a data-driven finding to a non-technical stakeholder audience?

A) Methodology, data cleaning steps, statistical tests performed, then the conclusion
B) Context/problem, key insight supported by evidence, then a clear recommended action
C) A chronological walkthrough of every analysis step performed, ending with raw output
D) All visualizations first, followed by a generic conclusion that summarizes the dashboard without reference to any one insight

---

**Q46.** A retail company's capstone project requires building an end-to-end pipeline: ingest daily sales CSVs from a shared drive, clean missing values, explore seasonal trends, train a demand-forecasting model, and present findings to non-technical executives. During the EDA phase, the data practitioner discovers that 15% of 'unit_price' values are negative due to a POS system bug. Which approach BEST fits the wrangling step before proceeding to EDA?

A) Leave the negative values as-is since EDA will automatically filter them out
B) Replace negative unit_price values with the column mean without investigating the root cause
C) Delete the entire 'unit_price' column since the error rate exceeds 10%
D) Flag and correct the negative values based on the known POS bug (e.g., convert to absolute value or null them for review), then document the fix before EDA

---

**Q47.** In the final data storytelling step of the capstone, a practitioner must present a 20% projected increase in customer churn to a board of non-technical executives who have 10 minutes allocated for the presentation. Which approach BEST reflects data storytelling best practices tested on AT-120?

A) Present the full statistical model output including p-values, confidence intervals, and regression coefficients to ensure rigor
B) Email the raw dataset and Jupyter notebook beforehand so executives can review the analysis independently
C) Lead with the business implication and a single clear visualization of the churn trend, then summarize the recommended action
D) Read through every EDA chart generated during the exploratory phase to show the full analytical journey

---

**Q48.** During the modeling phase of the capstone, a practitioner needs a tool to quickly generate natural-language summaries of EDA findings (e.g., 'sales peak on weekends') to speed up the storytelling draft before final review. Which category of tool, as covered in the AT-120 generative-AI domain, is MOST appropriate for this task?

A) A traditional SQL query engine for aggregating raw transaction tables
B) A version control system for tracking changes to the Python scripts
C) A relational database management system for storing cleaned data
D) A generative-AI assistant capable of summarizing statistical patterns into draft narrative text

---

**Q49.** While taking the AT-120 exam under timed conditions, a candidate encounters a difficult capstone-style scenario question with a 90-second average pacing target per question. Which time-management strategy is recommended for this exam simulation?

A) Spend as much time as needed on every difficult question to ensure certainty before moving on
B) Flag the difficult question for review, select a best-guess answer, and move on to avoid losing time needed for remaining questions
C) Skip the question entirely and leave it blank to return to later, even if time runs out
D) Guess randomly on the first option presented without reading the full question to save time

---

**Q50.** In the capstone's exploratory data analysis (EDA) stage, a practitioner computes summary statistics and notices the mean of a 'delivery_time_days' feature is 12, while the median is 4. What does this discrepancy MOST likely indicate, per AT-120 EDA concepts?

A) The feature is normally distributed and the discrepancy is a rounding error
B) The dataset has no missing values in this feature
C) The feature should be immediately dropped from the model as it is unusable
D) The distribution is right-skewed, likely due to outliers or a long tail of unusually high delivery times

---

