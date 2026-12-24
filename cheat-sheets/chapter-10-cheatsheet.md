# Chapter 10 Cheat Sheet: Turning Analysis into Decisions

## Framing the Business Question
| Business Question | Data Question | KPI Example |
|---|---|---|
| "Are customers leaving?" | What % cancel per month? | Monthly churn rate |
| "Is the new flow better?" | Does treatment increase conversion vs control? | Conversion rate lift |
| "Is growth healthy?" | Are acquired users retained & monetized? | Retention rate, revenue/user (not raw downloads) |

## A/B Test Essentials
| Element | Rule |
|---|---|
| Control vs Treatment | Random assignment, run **concurrently**, never sequentially |
| Alpha (significance threshold) | Default 0.05; stricter (0.01) for high-cost false positives, looser (0.10) for low-stakes tests |
| Test type | Proportions (conversion) → chi-square/z-test for proportions; Means (continuous) → t-test |
| Duration | Run a full business cycle (e.g., full week) to avoid day-of-week bias |
| Decision rule | Significance (p < alpha) is necessary but not sufficient — also check practical/effect size significance |

## Statistical Errors
| Error | Definition | Trade-off |
|---|---|---|
| Type I (false positive) | Reject true null | Lowering alpha reduces this |
| Type II (false negative) | Fail to reject false null | Lowering alpha increases this |

## Communicating Uncertainty
| Term | Correct Interpretation | Common Wrong Interpretation |
|---|---|---|
| 95% Confidence Interval | 95% of such intervals (across repeated sampling) contain the true value | "95% chance true value is in this range" (WRONG) |
| p-value | P(data this extreme \| null true) | "Probability null hypothesis is true" (WRONG) |
| Margin of Error | Shrinks with √n; quadruple n to halve MoE | — |

## KPI Selection Traps
- **Vanity metric**: looks good, doesn't drive decisions (e.g., total downloads, page views)
- **Actionable metric**: ties directly to a decision (e.g., conversion rate by channel, churn rate)
- **Leading KPI**: predicts future outcome (trial signups) — use for early course correction
- **Lagging KPI**: measures past result (quarterly revenue) — use for final evaluation

## Common Decision-Making Biases
| Bias | Description |
|---|---|
| Confirmation bias | Favoring data that supports existing beliefs |
| Survivorship bias | Studying only the subset that "survived," ignoring dropouts/failures |
| Anchoring bias | Over-relying on first piece of information seen |
| Recency bias | Overweighting the most recent data points |

## Translating Model Output into Action
1. State the business decision the output informs.
2. Attach the confidence/uncertainty range to the recommendation.
3. Weigh cost of Type I vs Type II error for that specific decision.
4. Recommend action in plain business language, not statistical jargon.
