## Chapter 6 Cheat Sheet: EDA — Reading the Story in the Data
**Exam Domain:** Exploratory Data Analysis (12%)

### Plot Selection Table
| Goal | Plot | Variables |
|---|---|---|
| Single variable distribution + shape | Histogram | 1 numeric |
| Single variable outliers + quartiles | Boxplot | 1 numeric (optionally grouped by category) |
| Relationship/trend between 2 numeric vars | Scatterplot | 2 numeric |
| Category frequency | Bar chart / value_counts() | 1 categorical |
| All pairwise relationships + distributions | Pairplot | 3+ numeric |
| Correlation strength across many variables | Heatmap (df.corr()) | All numeric |

### Summary Stats Commands
| Command | Purpose |
|---|---|
| `df.describe()` | Numeric summary: count, mean, std, min, 25/50/75%, max |
| `df.describe(include='all')` | Adds categorical: count, unique, top, freq |
| `df['col'].value_counts()` | Raw category frequency counts |
| `df['col'].value_counts(normalize=True)` | Proportions summing to 1 |
| `df.corr()` | Pairwise Pearson correlation matrix |
| `df['col'].skew()` | Skewness value |
| `df['col'].kurt()` | Excess kurtosis value |

### Interpreting Boxplots
- Box = IQR (Q1–Q3); line in box = median
- Whiskers = 1.5 * IQR from box edges
- Points beyond whiskers = outliers
- Long upper tail/whisker → right (positive) skew
- Long lower tail/whisker → left (negative) skew

### Skewness & Kurtosis Reference
| Statistic | Value | Meaning |
|---|---|---|
| Skew | ≈ 0 | Symmetric |
| Skew | > 0 | Right-skewed, tail right, mean > median |
| Skew | < 0 | Left-skewed, tail left, mean < median |
| Excess kurtosis | ≈ 0 | Normal-like tails |
| Excess kurtosis | > 0 | Leptokurtic — heavy tails, more outliers |
| Excess kurtosis | < 0 | Platykurtic — light tails, fewer outliers |

### Correlation Heatmap Reading
- Diagonal always = 1.0 (variable vs itself)
- |r| > 0.7 → strong; 0.3–0.7 → moderate; < 0.3 → weak
- r = 1.0 between two non-identical columns → likely redundant/derived feature (multicollinearity) — consider dropping one
- `sns.heatmap(df.corr(), annot=True, cmap='coolwarm')` — `annot=True` prints exact r-values in cells

### Common Exam Traps
- Confusing skew direction with where data is clustered (skew points toward the tail, not the bulk)
- Confusing skewness (symmetry) with kurtosis (tail weight)
- Mistaking heatmap (numeric correlation summary) for pairplot (actual scatter relationships)
- Forgetting `normalize=True` changes value_counts() output from counts to proportions
- Assuming high correlation implies causation
