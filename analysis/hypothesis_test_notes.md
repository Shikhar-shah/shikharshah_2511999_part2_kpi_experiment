# Hypothesis Test Notes - Campaign Experiment Analysis

## 1. Business Context

The company ran an A/B experiment testing a new onboarding and activation campaign (Treatment) against the existing onboarding experience (Control). Leadership needs statistical evidence before deciding whether to roll out the new campaign to all users.

---

## 2. Metric Being Tested

**Paid Conversion Rate** - the proportion of users in each group who converted to a paid subscription.

Reason for choosing this metric:

- It is the North Star metric for this experiment.
- It directly measures whether the campaign achieves its primary business objective of converting trial users to paying customers.
- It is binary (converted = 1, not converted = 0), making it suitable for a proportion test.
- It is actionable. A statistically significant improvement here directly supports the launch decision.

---

## 3. Hypotheses

**Null Hypothesis (H0):**
The paid conversion rate of the Treatment group is less than or equal to the paid conversion rate of the Control group.

H0: p_treatment <= p_control

**Alternate Hypothesis (H1):**
The paid conversion rate of the Treatment group is greater than the paid conversion rate of the Control group.

H1: p_treatment > p_control

---

## 4. Test Design

| Parameter | Value |
|---|---|
| Test type | Two-Proportion Z-Test |
| Tails | One-tailed |
| Significance level | 0.05 |
| Minimum detectable effect | +3 percentage points |
| Statistical power target | 80% |
| Randomization | Users randomly assigned to Control or Treatment |

Why one-tailed: The business decision is directional. We only launch if Treatment improves conversion. A two-tailed test would be appropriate if we also wanted to detect a decline, but the actionable outcome here is only an improvement.

Why Z-test for proportions: The outcome variable is binary. Sample sizes are large (n = 999 per group), satisfying the normal approximation condition. Groups are independent.

---

## 5. Test Inputs

| Input | Control | Treatment |
|---|---|---|
| Total users (N) | 999 | 999 |
| Converted users | 127 | 211 |
| Conversion rate | 12.71% | 21.12% |
| Absolute lift | -- | +8.41 pp |
| Relative lift | -- | +66.2% |

Pooled proportion: p_pooled = (127 + 211) / (999 + 999) = 338 / 1998 = 0.1692

Standard error: SE = sqrt(0.1692 x 0.8308 x (1/999 + 1/999)) = 0.01675

---

## 6. Test Output

| Output | Value |
|---|---|
| Z-Statistic | 5.0126 |
| Critical value at alpha 0.05, one-tailed | 1.6449 |
| P-Value | less than 0.000001 |
| Decision | Reject the null hypothesis |

---

## 7. Interpretation

Statistical result: Z = 5.0126 is much greater than the critical value of 1.6449. The p-value is essentially zero, which is far below 0.05. We reject the null hypothesis with very strong statistical evidence.

Business interpretation: The Treatment group's paid conversion rate of 21.12% is significantly higher than the Control group's rate of 12.71%. This result is not due to random chance. The new campaign generates an absolute lift of +8.41 percentage points and a relative improvement of 66.2% in paid conversion rate.

---

## 8. Limitations

- Multiple testing: Only the primary metric was formally tested. If multiple metrics were tested at 0.05, the family-wise error rate increases. Guardrail metrics were evaluated directionally, not with formal tests.
- Duration: Experiment duration and any novelty effects are not controlled for in this analysis.
- Sample contamination: Users are assumed to be independent. Cross-group contamination was not audited.
- Long-term effects: Conversion rate is measured within the experiment window only. Long-term retention and lifetime value effects are unknown.
