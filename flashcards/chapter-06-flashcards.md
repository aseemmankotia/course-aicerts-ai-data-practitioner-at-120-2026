## Chapter 6: Exploratory Data Analysis: Reading the Story in the Data — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | IQR outlier rule formula? | Outlier if value < Q1 - 1.5*IQR or > Q3 + 1.5*IQR. Exam tip: boxplot whiskers extend to 1.5*IQR; points beyond are plotted individually as outliers. |
| 2 | Skewness sign interpretation? | ~0 = symmetric; >0 = right-skewed (tail right, mean > median); <0 = left-skewed (tail left, mean < median). Exam tip: skew direction = tail direction, not where the data bulk sits. |
| 3 | Excess kurtosis for a normal distribution? | 0. >0 = leptokurtic (heavy tails, more outliers); <0 = platykurtic (light tails, fewer outliers). Exam tip: kurtosis measures tail weight, not symmetry. |
| 4 | df.describe() default numeric output columns? | count, mean, std, min, 25%, 50% (median), 75%, max. Exam tip: numeric-only by default; use include='all' to add categorical summaries. |
| 5 | value_counts() vs describe() — when to use each? | value_counts(): frequency counts for categorical/discrete columns. describe(): summary stats (mean, std, quartiles) for numeric columns. Exam tip: describe() on a categorical column returns count/unique/top/freq instead. |
| 6 | Boxplot vs Histogram for outlier detection? | Boxplot: outliers plotted explicitly as points beyond 1.5*IQR whiskers. Histogram: shows shape/skew but no explicit outlier marker. Exam tip: use boxplot when asked to 'identify outliers'. |
| 7 | Heatmap vs Pairplot — core difference? | sns.heatmap(df.corr()): shows correlation coefficients (summary numbers). sns.pairplot(): shows actual raw scatterplots for every variable pair plus diagonal distributions. Exam tip: heatmap = numbers, pairplot = visuals. |
| 8 | Correlation coefficient range and 'strong' threshold? | Range: -1 to +1. \|r\| > 0.7 = strong, 0.3-0.7 = moderate, < 0.3 = weak. Exam tip: correlation ≠ causation; r=1.0 between two derived features signals redundancy, not insight. |
| 9 | Syntax: annotated correlation heatmap in seaborn | sns.heatmap(df.corr(), annot=True, cmap='coolwarm'). Exam tip: annot=True prints the exact r-value per cell; without it, the exam trap is you can't confirm exact magnitudes. |
| 10 | Syntax: multivariate pairwise exploration plot | sns.pairplot(df, hue='target_column'). Exam tip: hue colors points by a categorical column to reveal class separability across all variable pairs at once. |
| 11 | Univariate vs Bivariate analysis — definitions? | Univariate: analyzing ONE variable's distribution (histogram, boxplot, describe()). Bivariate: relationship between TWO variables (scatterplot, grouped boxplot, correlation). Exam tip: wording like 'relationship between X and Y' signals bivariate analysis. |
| 12 | Syntax: value_counts(normalize=True) output? | Returns relative frequencies (proportions summing to 1.0) instead of raw counts. Exam tip: default is normalize=False (raw counts); exam tests recognition of the parameter name. |
