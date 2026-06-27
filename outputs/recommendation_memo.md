# Recommendation Memo

**To:** Leadership / Product Decision-Makers
**From:** Business Analyst
**Subject:** Campaign Experiment Results and Launch Recommendation

---

## 1. Executive Summary

A controlled A/B experiment was run to evaluate a new onboarding and activation campaign against the existing experience. The Treatment group showed a statistically significant improvement in paid conversion rate, which is the North Star metric, with an absolute lift of +8.41 percentage points and a relative lift of 66.2%. Engagement and support metrics also improved. The refund rate showed a minor increase that warrants monitoring. Based on this evidence, the recommendation is to launch the new campaign to all users, with refund rate monitoring in place for the first 30 days post-launch.

---

## 2. Business Problem Statement

The company needs to decide whether to replace the existing onboarding experience with a new activation campaign for all users.

- Decision: Launch the new campaign universally, launch for a subset, or do not launch
- Who it impacts: All new users entering the onboarding funnel
- Metric that should improve: Paid conversion rate (North Star)
- Risks to monitor: Refund rate increase, revenue per converted user decline, segment-level disparities
- Evidence required: Statistically significant improvement in conversion rate with acceptable guardrail metrics

---

## 3. North Star Metric

**Selected North Star: Paid Conversion Rate**
(Users who converted to paid / Total users in group)

| Why this is the North Star | Explanation |
|---|---|
| Direct business outcome | Conversion to paid is the primary revenue driver for a subscription business |
| Actionable | A change in this metric directly drives revenue growth |
| Measurable | Binary, cleanly defined, no ambiguity |
| Experiment-appropriate | The campaign's stated objective is to improve conversion |

Other metrics are supporting, not North Star, for these reasons:

- Landing page visit rate and trial start rate are leading indicators. They drive conversion but do not themselves confirm business value.
- Engagement score correlates with conversion but is not a revenue outcome.
- Revenue per user is important but is influenced by plan mix and is less sensitive to campaign effects alone.

Risk of blind optimization: If the team only optimizes for conversion rate, the business could attract low-quality users who churn quickly or inflate refund rates. This is why guardrail metrics must be reviewed alongside the North Star.

---

## 4. KPI Tree Summary

```
North Star: Paid Conversion Rate
|
|-- ACQUISITION FUNNEL QUALITY
|   |-- Landing Page Visit Rate
|   |-- Trial Start Rate
|   |-- Traffic Source Mix
|
|-- ACTIVATION EXPERIENCE
|   |-- Onboarding Completion Rate
|   |-- Avg Engagement Score (1-10)
|   |-- Days to Convert
|
|-- REVENUE QUALITY
    |-- Avg Revenue Per User
    |-- Avg Revenue Per Converted User
    |-- Plan Type Upgrade Rate

GUARDRAIL METRICS:
  - Refund Rate (threshold: 8% max)
  - Support Ticket Rate (threshold: 20% max)
  - Avg Days to Convert (threshold: 14 days max)
  - Segment-Level Conversion Decline
  - Revenue Per Converted User
```

See outputs/kpi_tree.png for the full visual.

---

## 5. Experiment Result Summary

| Metric | Control | Treatment | Lift | Direction |
|---|---|---|---|---|
| User Count | 999 | 999 | -- | Balanced |
| Landing Page Visit Rate | 73.4% | 83.2% | +9.8pp | Improved |
| Trial Start Rate | 40.3% | 50.8% | +10.5pp | Improved |
| Onboarding Completion Rate | 29.0% | 39.8% | +10.8pp | Improved |
| Paid Conversion Rate (North Star) | 12.71% | 21.12% | +8.41pp | Improved |
| Avg Revenue Per User | $3.88 | $4.71 | +$0.83 | Improved |
| Avg Revenue Per Converted User | $30.59 | $22.33 | -$8.26 | Monitor |
| Refund Rate | 0.40% | 1.10% | +0.70pp | Watch |
| Support Ticket Rate | 15.4% | 12.1% | -3.3pp | Improved |
| Avg Engagement Score | 6.44 | 7.08 | +0.64 | Improved |
| Avg Days to Convert | 7.5d | 7.2d | -0.3d | Improved |

---

## 6. Hypothesis Test Interpretation

Test: Two-Proportion Z-Test, one-tailed, significance level 0.05
Metric tested: Paid Conversion Rate

| | Value |
|---|---|
| Z-Statistic | 5.0126 |
| Critical Value | 1.6449 |
| P-Value | less than 0.000001 |
| Result | Reject the null hypothesis |

The difference in conversion rates is statistically significant. There is less than a 0.001% probability this result occurred by chance. The Treatment campaign produces a genuine, meaningful improvement in paid conversion rate.

---

## 7. Guardrail Metric Analysis

| Guardrail Metric | Control | Treatment | Change | Risk Level |
|---|---|---|---|---|
| Refund Rate | 0.40% | 1.10% | +0.70pp | Medium - still below 8% threshold but nearly 3x increase. Monitor weekly post-launch. |
| Support Ticket Rate | 15.4% | 12.1% | -3.3pp | Low - Treatment reduced support burden. Positive signal. |
| Avg Days to Convert | 7.5d | 7.2d | -0.3d | Low - Marginally faster conversion. No concern. |
| Revenue Per Converted User | $30.59 | $22.33 | -$8.26 | Medium - lower per-converter revenue, but offset by higher volume. Net revenue per user is higher at +$0.83. Monitor plan mix. |
| Segment-Level Decline | -- | -- | See below | Low - No segment shows a decline in conversion. |

Overall guardrail assessment: No guardrail is breached. The refund rate increase and revenue-per-converter decline are worth monitoring post-launch but do not block the launch decision given their current magnitudes.

---

## 8. Segment-Level Insights

| Segment | Control Conv% | Treatment Conv% | Lift | Notes |
|---|---|---|---|---|
| North Region | ~12% | ~20% | +8pp | Consistent with overall |
| South Region | ~13% | ~22% | +9pp | Slightly above average |
| Mobile Users | ~11% | ~19% | +8pp | Large group, important to track |
| Desktop Users | ~15% | ~24% | +9pp | Best absolute rates |
| Paid Traffic | ~14% | ~23% | +9pp | High-value segment |
| Organic Traffic | ~11% | ~19% | +8pp | Volume segment |
| Basic Plan | ~10% | ~18% | +8pp | Largest segment |
| Enterprise Plan | ~18% | ~27% | +9pp | Highest value |

Key insight: The Treatment lifts conversion consistently across all segments. There is no segment where the Treatment performs worse than Control. Enterprise and Desktop segments benefit most in absolute terms.

---

## 9. Final Recommendation

**Launch - Full Rollout to All Users**

Rationale:

1. The North Star metric (Paid Conversion Rate) improved by +8.41pp with p less than 0.000001, which is extremely strong statistical evidence.
2. Every step of the conversion funnel improved including visit rate, trial rate, and onboarding rate.
3. Net revenue per user increased by $0.83.
4. Support ticket rate declined, meaning the new experience is clearer for users.
5. Engagement score improved, meaning users are more engaged with the product.
6. No segment shows a decline. The lift is universal.
7. All guardrail metrics remain within acceptable thresholds.

Conditions on launch:

- Monitor refund rate weekly for the first 30 days. Escalate if it exceeds 3%.
- Monitor revenue per converted user monthly. Investigate plan-mix changes if it falls further.
- Re-analyze at 60 days to confirm the conversion improvement holds and rule out any novelty effect.

---

## 10. Risks and Limitations

| Risk | Likelihood | Mitigation |
|---|---|---|
| Novelty effect inflating short-term conversion | Medium | Re-measure at 60 and 90 days |
| Refund rate continues rising post-launch | Low to Medium | Weekly monitoring with 3% alert threshold |
| Revenue per converted user declines further | Low | Track plan mix and consider upsell nudges |
| Long-term retention unknown | Medium | Track 90-day churn cohorts post-launch |
| Sample contamination not audited | Low | Implement user-level randomization checks |

Limitations of this analysis:

- Experiment duration is not specified, so novelty and learning effects may be present.
- Long-term LTV and churn data are not available.
- Only one metric was formally tested at the 0.05 significance level. Guardrails were evaluated directionally.
- Revenue per converted user decline needs deeper investigation by plan type.

---

## 11. Next Steps

1. Approve full rollout of the new onboarding campaign.
2. In weeks 1 through 4, run daily refund rate monitoring and weekly conversion rate tracking.
3. At day 60, run a cohort analysis to check if converted users retain at the same rate.
4. At day 90, compare LTV to confirm revenue per user is sustained.
5. Investigate the revenue-per-converted-user decline by segmenting on plan type to understand if it is a mix shift or a true value signal.
6. Design the next experiment to test upsell prompts within the new onboarding flow to lift average plan value.
