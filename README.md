# A/B Test Analysis: Mobile Game Gate Placement

## Overview
Analysis of an A/B test on a mobile game (Cookie Cats). Players were randomly split into two groups: the first progression gate placed at level 30 (control) or at level 40 (test). The goal was to find out whether moving the gate changes player retention.

## Data
- Source: Mobile Games A/B Testing (Cookie Cats) dataset from Kaggle
- 90,189 players: 44,700 in gate_30 and 45,489 in gate_40
- Columns: user ID, test version, number of game rounds played, retention after 1 day, retention after 7 days

## Methodology
- Data checks: no missing values, no duplicate players, group sizes balanced
- Outlier handling: removed one player with 49,854 rounds (the next highest was 2,961), most likely a bot or logging error
- Retention compared between groups for both horizons
- Statistical significance tested with a two-proportion z-test (statsmodels), 5% significance level

## Results

![Retention by gate position](retention_by_version.png)

| Metric | gate_30 | gate_40 | p-value |
|---|---|---|---|
| 1-day retention | 44.8% | 44.2% | 0.074 |
| 7-day retention | 19.0% | 18.2% | 0.002 |

## Conclusion
- 1-day retention: the difference is not statistically significant at the 5% level.
- 7-day retention: moving the gate to level 40 lowers retention, and the difference is statistically significant.
- Recommendation: keep the gate at level 30.
- The effect is small (under one percentage point), but with 90K players it can be measured reliably.

## Tools
Python (pandas, statsmodels, matplotlib)
