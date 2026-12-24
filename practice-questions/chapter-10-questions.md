## Chapter 10: Turning Analysis into Decisions — Practice Questions

**Q1.** A product team runs an A/B test on a new checkout flow. After one week, treatment shows a 2.1% lift in conversion with p=0.04. The team wants to ship the change immediately company-wide. What should a data-driven decision-maker recommend BEFORE declaring a winner?

A) Ship immediately since p<0.05 confirms the result is real and permanent
B) Re-run the test with a larger alpha (e.g., 0.10) to get a stronger result
C) Switch to a one-tailed test to lower the p-value further
D) Check that the sample size was pre-determined, the test ran for a full business cycle, and the effect size is practically meaningful, not just statistically significant

<details>
<summary>Answer</summary>

**Correct: D**

Statistical significance alone doesn't guarantee a decision is sound — you must confirm adequate sample size, full weekly-cycle coverage (to avoid day-of-week bias), and that the lift is practically significant for the business, not just statistically detectable.

**Why the others are wrong:**
- p<0.05 only means the result is unlikely under the null hypothesis — it says nothing about practical significance or test validity
- Raising alpha increases false positive risk; it's the wrong direction to seek a 'stronger' result
- Switching to one-tailed after seeing data is p-hacking and invalidates the test's integrity

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A subscription company wants to reduce customer churn. Which KPI BEST frames this business question as a measurable data question?

A) Total number of customer support tickets opened per month
B) Monthly logo churn rate (% of customers who cancel in a given month)
C) Total website traffic from paid ads
D) Number of features shipped per quarter

<details>
<summary>Answer</summary>

**Correct: B**

Monthly churn rate directly measures the business problem stated (customers leaving) and can be tracked, segmented, and tied to interventions.

**Why the others are wrong:**
- Support tickets is a proxy at best and doesn't directly measure whether customers leave
- Traffic measures acquisition, not retention — unrelated to the churn question
- Feature velocity is an output metric for engineering, not a customer retention measure

</details>

---

**Q3.** A data analyst reports to a non-technical VP: 'We are 95% confident the true conversion lift is between 1% and 5%.' The VP responds, 'So there's a 95% chance the real lift is in that range, right?' What is the BEST way to correct this misunderstanding?

A) Explain that the interval itself is what varies across repeated experiments — 95% of such intervals, if we repeated the test many times, would capture the true lift, so this specific range is our best estimate of where the true effect likely falls
B) Agree with the VP since it is close enough for a business audience
C) Tell the VP to ignore confidence intervals and just look at the point estimate
D) Recommend re-running the test with a 100% confidence level to remove the ambiguity

<details>
<summary>Answer</summary>

**Correct: A**

This is the technically correct frequentist interpretation stated in business-friendly terms — the interval, not the parameter, is the random quantity across repeated sampling, and communicating this distinction prevents stakeholders from overstating certainty.

**Why the others are wrong:**
- Letting the misconception stand will lead to overconfident business decisions later
- Ignoring the interval discards the uncertainty information needed for risk-aware decisions
- A 100% confidence level is not meaningful in practice — it would require an infinitely wide interval

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** A team is comparing conversion rates (a binary outcome: purchased or not) between two landing page versions. Which statistical test is appropriate to determine significance?

A) Two-sample t-test
B) Chi-square test (or z-test for proportions)
C) Linear regression with continuous target
D) ANOVA across three or more groups

<details>
<summary>Answer</summary>

**Correct: B**

Conversion rate is a categorical/binary outcome, so a chi-square test or two-proportion z-test is the correct method to compare rates between groups.

**Why the others are wrong:**
- T-tests compare means of continuous data, not proportions of a binary outcome
- Linear regression with a continuous target doesn't match a binary conversion outcome
- ANOVA is for comparing means across 3+ groups, not for two-group binary outcome comparison

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** A growth team reports that 'total app downloads' grew 40% this quarter and wants to use this as the primary KPI for a go/no-go decision on continued ad spend. What is the main weakness of this metric choice?

A) Downloads are too difficult to measure accurately
B) Downloads cannot be tracked by any analytics platform
C) Downloads are only relevant for iOS, not Android
D) Downloads are a vanity metric that doesn't capture retention or monetization, so it can't justify continued spend on its own

<details>
<summary>Answer</summary>

**Correct: D**

Downloads measure top-of-funnel acquisition only; without pairing it with retention or revenue-per-user KPIs, it doesn't indicate whether ad spend is generating real business value — a classic vanity-metric trap.

**Why the others are wrong:**
- Downloads are generally easy to measure accurately via app stores and SDKs
- Analytics platforms track downloads routinely; this isn't a measurement limitation
- The metric applies to both platforms equally; this is not the weakness being tested

</details>

---

**Q6.** Before launching an A/B test, a team must configure the significance threshold (alpha) for their analysis. Which choice reflects standard practice for most business experiments?

A) alpha = 0.05, meaning there's a 5% risk of a false positive (Type I error)
B) alpha = 0.50, since it is easiest to reach significance
C) alpha = 0.01 always, regardless of the decision's cost of being wrong
D) There is no need to set alpha before running the test

<details>
<summary>Answer</summary>

**Correct: A**

alpha = 0.05 (95% confidence) is the standard default threshold for business A/B tests, balancing sensitivity to real effects against false-positive risk.

**Why the others are wrong:**
- alpha = 0.50 would approve results that are essentially coin-flip noise
- alpha should be chosen based on the cost of a false positive for that specific decision, not fixed universally at 0.01
- Alpha must be set BEFORE seeing results to avoid p-hacking; failing to set it invalidates the test

</details>

---

**Q7.** A fraud-detection decision carries a high cost if a false positive wrongly flags a legitimate customer. A marketing email test carries very low cost if wrong. How should the significance threshold differ between these two decisions?

A) Both should use the same alpha, since statistical rigor must always be identical
B) The fraud-detection decision should use a higher alpha to catch more cases, even if some are false
C) The fraud-detection decision should use a stricter (lower) alpha, such as 0.01, while the low-cost marketing test can use a more lenient alpha, such as 0.10
D) Alpha has no relationship to the cost of being wrong

<details>
<summary>Answer</summary>

**Correct: C**

Significance thresholds should be tuned to the cost of a Type I error for that specific business decision — high-stakes decisions need stricter thresholds to avoid costly false positives, while low-stakes decisions can tolerate a looser threshold for faster iteration.

**Why the others are wrong:**
- Treating all decisions identically ignores differing costs of being wrong, a key decision-making principle
- Raising alpha for fraud detection increases false positives, which is the opposite of what's needed given the high cost
- Alpha directly reflects acceptable false-positive risk, which should scale with decision cost

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** A team only studies customers who successfully completed onboarding to determine 'what makes customers succeed,' ignoring customers who dropped out before finishing onboarding. Which decision-making bias does this best illustrate?

A) Confirmation bias
B) Anchoring bias
C) Survivorship bias
D) Recency bias

<details>
<summary>Answer</summary>

**Correct: C**

Survivorship bias occurs when conclusions are drawn only from the subset that 'survived' a process, ignoring those who dropped out, leading to skewed insights about what truly drives success.

**Why the others are wrong:**
- Confirmation bias involves favoring data that supports a pre-existing belief, not excluding a population subset
- Anchoring bias is over-relying on an initial piece of information when making decisions
- Recency bias is overweighting the most recent data or events

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

