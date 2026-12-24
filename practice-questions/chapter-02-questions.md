## Chapter 2: Statistical Literacy Behind the Analysis — Practice Questions

**Q1.** A quality analyst tests a new manufacturing process. The null hypothesis states the defect rate is unchanged (5%). After sampling 200 units, she calculates a p-value of 0.03 using alpha = 0.05. What should she conclude?

A) Accept the null hypothesis because the defect rate is proven to be 5%
B) The test is inconclusive because p is close to alpha
C) Reject the alternative hypothesis because p < alpha
D) Reject the null hypothesis; there is statistically significant evidence the defect rate changed

<details>
<summary>Answer</summary>

**Correct: D**

p (0.03) < alpha (0.05) means the observed result is unlikely under the null, so you reject the null in favor of the alternative. This does not 'prove' anything — it's statistical evidence.

**Why the others are wrong:**
- Null hypotheses are never 'accepted' or 'proven true' — you only fail to reject or reject them.
- 0.03 vs 0.05 is a clear, standard decision boundary; it is not ambiguous in formal hypothesis testing.
- You never reject the alternative hypothesis directly — decisions are always framed around the null.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A dataset of employee salaries has a strong right skew due to a few executives earning extremely high pay. Which measure of central tendency BEST represents a 'typical' employee's salary?

A) Mean, because it uses every data point
B) Median, because it is resistant to extreme outliers
C) Mode, because it shows the most common exact salary
D) Standard deviation, because it shows salary spread

<details>
<summary>Answer</summary>

**Correct: B**

In skewed distributions, the mean is pulled toward the outliers (high executive salaries), so the median better reflects the typical value.

**Why the others are wrong:**
- Using every data point is exactly why the mean is distorted by outliers in skewed data.
- Mode only works well for discrete, repeating values; salaries are often continuous with few exact repeats.
- Standard deviation measures spread, not central tendency, so it doesn't answer 'typical value'.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A researcher observes that cities with more ice cream shops also have higher rates of drowning. She concludes ice cream causes drowning. What is the flaw in this conclusion?

A) The sample size was too small to calculate correlation
B) She should have used the mode instead of a correlation coefficient
C) The p-value was not reported, so no conclusion is valid
D) She confused correlation with causation; a confounding variable (summer heat) likely explains both

<details>
<summary>Answer</summary>

**Correct: D**

Classic confounding variable example: hot weather increases both ice cream sales and swimming (and thus drowning). Correlation does not imply causation.

**Why the others are wrong:**
- Sample size isn't the issue described in the scenario — the reasoning error is causal, not statistical power.
- Mode is irrelevant to measuring a relationship between two variables.
- A missing p-value isn't the core flaw; the flaw is the causal leap from an observed association.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** A test scores dataset is normally distributed with mean 75 and standard deviation 5. Approximately what percentage of scores fall between 70 and 80?

A) 68%
B) 50%
C) 95%
D) 99.7%

<details>
<summary>Answer</summary>

**Correct: A**

70 to 80 is exactly one standard deviation below and above the mean (75 ± 5), and the empirical rule states ~68% of data falls within ±1 SD in a normal distribution.

**Why the others are wrong:**
- 50% would correspond to one side of the mean only, not a full ±1 SD range.
- 95% corresponds to ±2 standard deviations (65 to 85), not ±1.
- 99.7% corresponds to ±3 standard deviations (60 to 90), not ±1.

</details>

---

**Q5.** An analyst needs to determine whether a new website layout (categorical: old vs new) is associated with a binary purchase outcome (yes/no). Which statistical method is MOST appropriate?

A) Pearson correlation coefficient
B) Standard deviation comparison
C) Chi-square test of independence
D) Linear regression

<details>
<summary>Answer</summary>

**Correct: C**

Chi-square tests of independence are designed for examining relationships between two categorical variables, which matches layout (old/new) and purchase (yes/no).

**Why the others are wrong:**
- Pearson correlation requires continuous numeric variables, not categorical ones.
- Standard deviation measures spread of a single numeric variable, not association between two variables.
- Linear regression is built for continuous outcome variables, not binary categorical outcomes without modification (e.g., logistic regression).

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** A pollster wants a 95% confidence interval for a proportion. Which z-value should be used in the standard formula CI = p̂ ± z * SE?

A) 1.28
B) 1.645
C) 1.96
D) 2.58

<details>
<summary>Answer</summary>

**Correct: C**

The z-value 1.96 corresponds to a 95% confidence level under the standard normal distribution — this is one of the most heavily tested numeric facts in this domain.

**Why the others are wrong:**
- 1.28 corresponds to roughly an 80% confidence level, not 95%.
- 1.645 corresponds to a 90% confidence level (or one-tailed 95%), not two-tailed 95%.
- 2.58 corresponds to approximately a 99% confidence level, not 95%.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** A researcher sets alpha = 0.01 instead of the more common 0.05 for a clinical trial. What is the direct effect of this change?

A) It increases the chance of a Type I error (false positive)
B) It eliminates the possibility of a Type II error
C) It has no effect on hypothesis testing decisions
D) It decreases the chance of a Type I error but requires stronger evidence to reject the null

<details>
<summary>Answer</summary>

**Correct: D**

A smaller alpha (0.01 vs 0.05) is a stricter significance threshold, reducing the probability of falsely rejecting a true null hypothesis (Type I error), but it requires a smaller p-value to reject.

**Why the others are wrong:**
- This is the opposite effect — lowering alpha decreases, not increases, Type I error risk.
- Lowering alpha typically increases Type II error risk (failing to detect a true effect), it does not eliminate it.
- Alpha directly determines the threshold for rejecting the null hypothesis, so it absolutely affects decisions.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** What does a correlation coefficient (r) of -0.85 between two variables indicate?

A) A weak, unpredictable relationship between the variables
B) The two variables have no statistical relationship
C) A strong negative linear relationship — as one variable increases, the other tends to decrease
D) One variable directly causes the other to decrease

<details>
<summary>Answer</summary>

**Correct: C**

r values close to -1 indicate a strong negative linear relationship; magnitude (0.85) shows strength, sign (-) shows direction.

**Why the others are wrong:**
- An r of 0.85 in magnitude is considered strong, not weak — closer to ±1 means stronger relationship.
- An r near 0 would indicate no relationship; -0.85 is far from zero.
- Correlation never establishes causation on its own, regardless of coefficient strength.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

