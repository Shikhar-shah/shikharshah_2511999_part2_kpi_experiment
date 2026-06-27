# Part 2: KPI Framework, Business Experiment Analysis and Decision Recommendation

## Business Context

A subscription-based digital product company launched a new onboarding and activation campaign. Users were split into two groups:

- Control: Existing onboarding experience (999 users)
- Treatment: New campaign experience (999 users)

Leadership needs a data-backed decision on whether to launch the new campaign to all users.

---

## Dataset Description

| Property | Value |
|---|---|
| File | data/campaign_experiment_data.xlsx |
| Total Records | 2,000 rows |
| Columns | 15 |
| Groups | Control (999), Treatment (999) |

Columns: user_id, group, region, device_type, traffic_source, plan_type, visited_landing_page, started_trial, completed_onboarding, converted_to_paid, revenue, days_to_convert, refund_requested, support_ticket, engagement_score

---

## North Star Metric Selected

**Paid Conversion Rate** - proportion of users who converted to a paid subscription.

Selected because it is the direct revenue outcome the campaign aims to improve. All other metrics such as visit rate, trial rate, and engagement score are supporting drivers or guardrail metrics.

---

## KPI Tree Summary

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
|   |-- Avg Engagement Score
|   |-- Days to Convert
|
|-- REVENUE QUALITY
    |-- Avg Revenue Per User
    |-- Avg Revenue Per Converted User
    |-- Plan Type Upgrade Rate

GUARDRAIL METRICS:
  - Refund Rate
  - Support Ticket Rate
  - Days to Convert
  - Segment-Level Conversion Decline
  - Revenue Per Converted User
```

See outputs/kpi_tree.png for the full visual.

---

## Experiment Analysis Approach

Data quality checks performed in analysis/experiment_analysis.xlsx:

- Group counts: Control = 999, Treatment = 999. Groups are balanced.
- Missing values: 3 missing revenue values, 2 missing converted_to_paid, 1 missing engagement_score. All excluded from their respective metric calculations.
- Duplicate user IDs: 4 duplicate IDs found. First occurrence kept and duplicates flagged.
- Invalid binary values: All binary columns validated. No invalid values found.
- Revenue outliers: Values above the 99th percentile were capped. 3 outliers found in the revenue field.
- Segment distribution: All segments including region, device, source, and plan are balanced across groups with differences below 5%.

All 11 required metrics were computed for Control vs Treatment overall, plus segment breakdowns by Region, Device Type, Traffic Source, and Plan Type in outputs/experiment_summary.xlsx.

---

## Hypothesis Test Summary

| Parameter | Value |
|---|---|
| Test | Two-Proportion Z-Test, one-tailed |
| Null hypothesis | Treatment conversion rate is less than or equal to Control |
| Alternate hypothesis | Treatment conversion rate is greater than Control |
| Significance level | 0.05 |
| Z-Statistic | 5.0126 |
| P-Value | less than 0.000001 |
| Decision | Reject the null hypothesis. Statistically significant improvement confirmed. |

---

## Guardrail Metrics Considered

| Metric | Control | Treatment | Verdict |
|---|---|---|---|
| Refund Rate | 0.40% | 1.10% | Monitor - still below 8% threshold |
| Support Ticket Rate | 15.4% | 12.1% | Improved |
| Avg Days to Convert | 7.5d | 7.2d | Improved |
| Revenue Per Converted User | $30.59 | $22.33 | Monitor - offset by higher volume |
| Segment-Level Decline | -- | -- | No segment declined |

---

## Final Recommendation

**Launch - Full rollout to all users.**

The Treatment group's paid conversion rate of 21.12% significantly outperforms Control at 12.71% with p less than 0.000001. Every funnel step improved. Support tickets declined. No guardrail was breached. The evidence strongly supports a full launch.

Post-launch conditions: Monitor refund rate weekly with an alert at 3%. Re-analyze retention at 60 and 90 days.

---

## Assumptions and Limitations

- Users are assumed to be independent with no cross-contamination between groups.
- Experiment duration effects such as novelty are not controlled for. Re-measure at 60 days.
- Only the primary metric was formally tested at the 0.05 significance level.
- Long-term LTV and churn data are not available.
- Revenue per converted user decline needs further investigation by plan mix.

---

## Screenshots Included

| File | Shows |
|---|---|
| screenshots/summary_metrics.png | Control vs Treatment comparison table for all metrics |
| screenshots/hypothesis_test_output.png | Z-test statistics table and Z-distribution curve with p-value |
| screenshots/kpi_tree_preview.png | Full KPI tree visual |
