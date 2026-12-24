## Chapter 2 Cheat Sheet — Statistical Literacy

### Descriptive Statistics
| Measure | Formula/Note | When to Use |
|---|---|---|
| Mean | Sum ÷ N | Symmetric data, no outliers |
| Median | Middle value (sorted) | Skewed data, outliers present |
| Mode | Most frequent value | Categorical/discrete data |
| Variance | Avg squared deviation from mean | Measures spread (squared units) |
| Std Dev | √variance | Spread in original units |

**Sample vs Population SD**: Sample divides by (n−1) — Bessel's correction. Population divides by N.

### Normal Distribution — Empirical Rule
| Range | % of Data |
|---|---|
| ±1 SD | 68% |
| ±2 SD | 95% |
| ±3 SD | 99.7% |

### Confidence Interval Z-Values
| Confidence Level | Z-value |
|---|---|
| 90% | 1.645 |
| 95% | 1.96 |
| 99% | 2.58 |

Formula: **CI = point estimate ± z × SE**, where **SE = σ ÷ √n**

### Hypothesis Testing
- **Null (H0)**: no effect/no difference (status quo)
- **Alternative (H1)**: effect/difference exists
- **Alpha (α)**: significance threshold, default **0.05**
- **Decision rule**: if p-value < α → reject H0; otherwise fail to reject H0 (never "accept" H0)
- **Type I error**: false positive (reject true H0) — probability = α
- **Type II error**: false negative (fail to reject false H0) — probability = β
- Lower α → fewer Type I errors, but more Type II errors (tradeoff)

### Correlation vs Causation
- Correlation coefficient **r** ranges **-1 to +1**
- |r| close to 1 = strong relationship; r near 0 = weak/no linear relationship
- Correlation ≠ causation — always consider **confounding variables**
- Classic exam trap: strong correlation in observational data presented as proof of cause

### Choosing the Right Test
| Variable Types | Test |
|---|---|
| Two continuous variables | Pearson correlation / linear regression |
| Two categorical variables | Chi-square test of independence |
| Continuous vs binary categorical | Logistic regression / t-test |

### Common Exam Traps
1. Treating "fail to reject H0" as "H0 is proven true"
2. Confusing confidence level with probability that the true parameter is in one specific interval
3. Assuming correlation implies causation without checking for confounders
4. Using mean on heavily skewed data instead of median
5. Mixing up z-values for 90%/95%/99% confidence levels
