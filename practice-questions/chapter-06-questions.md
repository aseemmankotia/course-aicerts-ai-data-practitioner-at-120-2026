## Chapter 6: Exploratory Data Analysis: Reading the Story in the Data — Practice Questions

**Q1.** A dataset has a numeric column 'income' with extreme outliers. An analyst wants to visualize the distribution AND detect outliers in a single plot. Which plot is BEST suited for this?

A) Histogram
B) Scatterplot
C) Pairplot
D) Boxplot

<details>
<summary>Answer</summary>

**Correct: D**

Boxplots explicitly show quartiles, the IQR box, whiskers (1.5*IQR), and plot points beyond the whiskers as individual outliers.

**Why the others are wrong:**
- Histogram shows shape and skew but doesn't explicitly flag individual outlier points.
- Scatterplot requires two variables, not suited for single-column outlier detection.
- Pairplot is for multivariate exploration across many columns, overkill for one variable.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A correlation heatmap shows a value of 1.0 between 'temp_C' and 'temp_F' in the dataset. What does this indicate?

A) A measurement error in the data collection process
B) The two features are unrelated to the target variable
C) The data needs to be normalized before correlation is meaningful
D) A perfect linear relationship because one feature is a direct linear transform of the other (redundant feature)

<details>
<summary>Answer</summary>

**Correct: D**

temp_F = temp_C * 9/5 + 32 is a linear transform of the same underlying measurement, producing perfect correlation and signaling redundancy/multicollinearity.

**Why the others are wrong:**
- This is expected behavior, not a data error.
- The statement is irrelevant — correlation here is about the two features themselves, not the target.
- Pearson correlation is scale-invariant; normalizing would not change the coefficient.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A histogram of 'age' shows most values clustered at the low end with a long tail extending to the right, and the boxplot confirms outliers above the upper whisker. How should this distribution be described?

A) Positively skewed (right-skewed)
B) Negatively skewed (left-skewed)
C) Symmetric/normal
D) Bimodal

<details>
<summary>Answer</summary>

**Correct: A**

A long tail extending to the right with mean greater than median is the definition of positive (right) skew.

**Why the others are wrong:**
- Left skew would have the long tail extending to the left, not the right.
- A symmetric distribution has no pronounced tail or outlier cluster on one side.
- Bimodal refers to two distinct peaks, which is not described here.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** An analyst wants to explore the relationship between two continuous numeric variables and check for a linear or nonlinear trend. Which plot is most appropriate?

A) Bar chart
B) Boxplot
C) Scatterplot
D) Histogram

<details>
<summary>Answer</summary>

**Correct: C**

Scatterplots are the standard tool for visualizing the relationship/trend between two continuous variables.

**Why the others are wrong:**
- Bar charts are used for categorical counts/comparisons, not continuous bivariate relationships.
- Boxplots compare distributions across groups, not trends between two continuous variables.
- Histograms display the distribution of a single variable, not a relationship between two.

</details>

---

**Q5.** A dataset has 6 numeric columns. The analyst wants a single visualization showing pairwise scatter relationships AND individual distributions for initial multivariate EDA. Which tool fits best?

A) df.describe()
B) sns.heatmap()
C) sns.pairplot()
D) value_counts()

<details>
<summary>Answer</summary>

**Correct: C**

sns.pairplot() generates a grid of scatterplots for every pair of numeric columns, with histograms/KDEs on the diagonal.

**Why the others are wrong:**
- describe() produces only a numeric summary table, no visuals.
- heatmap() shows correlation coefficients, not raw pairwise scatter data or distributions.
- value_counts() is for frequency counts of a single categorical column.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** What does the output of df['category_column'].value_counts(normalize=True) represent?

A) Raw counts of each category
B) Proportions (relative frequencies) summing to 1
C) Cumulative counts across categories
D) Categories sorted alphabetically

<details>
<summary>Answer</summary>

**Correct: B**

normalize=True converts the raw counts into relative frequencies that sum to 1.0.

**Why the others are wrong:**
- Raw counts are the default output when normalize=False.
- Cumulative values require chaining .cumsum(), which is not implied by normalize=True.
- value_counts() sorts by frequency (descending) by default, not alphabetically.

</details>

---

**Q7.** In the call sns.heatmap(df.corr(), annot=True, cmap='coolwarm'), what does the annot=True parameter control?

A) Displays the numeric correlation coefficient values as text inside each cell
B) Adds a colorbar legend to the plot
C) Clusters similar rows and columns together
D) Masks the upper triangle of the heatmap

<details>
<summary>Answer</summary>

**Correct: A**

annot=True overlays the actual numeric value from the underlying data (here, the correlation coefficient) as text in each heatmap cell.

**Why the others are wrong:**
- The colorbar is displayed by default via the cbar parameter, unrelated to annot.
- Clustering rows/columns requires sns.clustermap(), not heatmap() with annot.
- Masking the upper triangle requires a separate mask= parameter with a boolean array.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** A distribution has an excess kurtosis value significantly greater than 0. What does this indicate compared to a normal distribution?

A) A flatter distribution with fewer outliers (platykurtic)
B) A perfectly symmetric distribution
C) The distribution has two distinct peaks
D) Heavier tails and more extreme outliers (leptokurtic)

<details>
<summary>Answer</summary>

**Correct: D**

Positive excess kurtosis indicates a leptokurtic distribution with heavier tails and more extreme values than normal.

**Why the others are wrong:**
- A flatter, lighter-tailed distribution corresponds to negative excess kurtosis (platykurtic), the opposite case.
- Symmetry is measured by skewness, not kurtosis.
- Bimodality (two peaks) is a shape feature not captured by the kurtosis statistic.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

