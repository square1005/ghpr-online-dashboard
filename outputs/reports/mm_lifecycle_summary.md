# GHPR v0.5-B MM Lifecycle & Lead-Lag Discovery

This report is Historical Lifecycle Research only. It does not create execution logic, market instructions, or financial advice.

## Executive Summary

- Data period: `2009-09-01` to `2026-12-01`.
- Latest date: `2026-12-01`.
- Latest MM percentile: `9.62%`.
- Latest MM lifecycle state: `MM_RESET`.
- Latest MM velocity 8W: `-23.08%`.
- Latest MM acceleration 8W: `5.77%`.
- Strongest velocity window summary: `mm_velocity_8w average absolute rank correlation 0.186`.
- State outcome note: MM_CROWDED_EXPANSION has the largest absolute 8W median following return (6.16%) in this sample.
- Lead-lag note: The strongest positive-lag row suggests MM lifecycle features have some historical lead-lag context, but it should be treated as sample evidence rather than a forecast.

## Required Research Questions

### 1. What does the current MM percentile lifecycle mean?

MM lifecycle treats `mm_net_percentile_156w` as a positioning phase variable. A low percentile with rising velocity is different from a low percentile still falling; a high percentile with rising velocity is different from a high percentile already rolling over.

### 2. What is MM Velocity?

MM Velocity measures the change in MM percentile over a trailing window. For example, `mm_velocity_8w = mm_percentile - mm_percentile.shift(8)`. Positive values mean MM positioning moved higher versus eight weeks earlier; negative values mean positioning moved lower.

### 3. What is MM Acceleration?

MM Acceleration measures whether velocity itself is increasing or fading. `mm_acceleration_8w = mm_velocity_8w - mm_velocity_8w.shift(8)`. It helps separate steady accumulation from a faster or slower positioning move.

### 4. Does MM lead gold, does gold lead MM, or is the relationship mixed?

The strongest positive-lag row suggests MM lifecycle features have some historical lead-lag context, but it should be treated as sample evidence rather than a forecast.

### 5. Which MM velocity window has the most information?

mm_velocity_8w average absolute rank correlation 0.186

### 6. Which MM Lifecycle State has the strongest historical sample tendency?

MM_CROWDED_EXPANSION has the largest absolute 8W median following return (6.16%) in this sample.

### 7. What does the current MM Lifecycle State mean?

The latest state is `MM_RESET`. This is a historical positioning label based on MM percentile and 8W velocity, not a directional instruction.

### 8. What does the current MM Velocity imply?

Latest 8W velocity is `-23.08%`. It describes recent positioning movement only; it does not independently determine market direction.

### 9. What does the current MM Acceleration imply?

Latest 8W acceleration is `5.77%`. It describes whether the positioning movement is speeding up or slowing down.

### 10. Which historical MM trajectories are most similar now?

| window   | historical_start_date   | historical_end_date   |   similarity_score |   historical_gold_return_1w |   historical_gold_return_2w |   historical_gold_return_4w |   historical_gold_return_8w |
|:---------|:------------------------|:----------------------|-------------------:|----------------------------:|----------------------------:|----------------------------:|----------------------------:|
| 8W       | 2012-10-23              | 2012-12-18            |            94.2481 |                 -0.0226554  |                 -0.0146955  |                 -0.0311629  |                  -0.0227127 |
| 8W       | 2019-02-19              | 2019-04-16            |            92.0288 |                 -0.0237054  |                 -0.0134884  |                 -0.0248276  |                  -0.0503694 |
| 8W       | 2012-12-18              | 2013-02-12            |            90.1961 |                 -0.0141713  |                 -0.00722587 |                 -0.0206131  |                  -0.0124588 |
| 8W       | 2010-11-02              | 2010-12-28            |            89.769  |                  0.0122461  |                  0.00113991 |                  0.0145848  |                   0.0359775 |
| 8W       | 2013-09-24              | 2013-11-19            |            87.2189 |                  0.00180949 |                 -0.0264526  |                 -0.0514711  |                  -0.0323708 |
| 8W       | 2018-05-08              | 2018-07-03            |            87.1902 |                 -0.00397899 |                 -0.0188147  |                 -0.0353757  |                  -0.0460366 |
| 8W       | 2018-04-24              | 2018-06-19            |            86.9623 |                 -0.0150568  |                 -0.0168786  |                 -0.0124642  |                  -0.0419108 |
| 8W       | 2010-10-26              | 2010-12-21            |            86.8999 |                 -0.0109718  |                 -0.0142726  |                  0.00776766 |                   0.0375186 |
| 8W       | 2022-05-03              | 2022-06-28            |            86.481  |                 -0.00957151 |                  0.00424591 |                 -0.0116677  |                  -0.0264087 |
| 8W       | 2021-07-27              | 2021-09-21            |            86.4414 |                 -0.0159925  |                 -0.0112872  |                 -0.0167542  |                  -0.0120014 |

### 11. What happened after the most similar historical trajectories?

- 1W: avg `-1.06%`, median `-1.46%`, win rate `20.00%`.
- 2W: avg `-1.51%`, median `-1.45%`, win rate `10.00%`.
- 4W: avg `-2.31%`, median `-2.33%`, win rate `15.00%`.
- 8W: avg `-2.32%`, median `-3.04%`, win rate `15.00%`.

### 12. Should this replace MM Percentile in the Dashboard?

No. v0.5-B adds lifecycle context around the existing 156W MM percentile. It does not replace the homepage MM definition.

### 13. Should GHPR enter a v0.6 Lifecycle Dashboard stage?

Yes, as a research page and monitoring layer. The lifecycle state, velocity, acceleration, and trajectory similarity are useful context fields, but they should stay clearly labeled as historical research.

## MM Lifecycle State Analysis

| mm_lifecycle_state   |   count |   avg_forward_return_1w |   median_forward_return_1w |   win_rate_1w |   avg_forward_return_2w |   median_forward_return_2w |   win_rate_2w |   avg_forward_return_4w |   median_forward_return_4w |   win_rate_4w |   avg_forward_return_8w |   median_forward_return_8w |   win_rate_8w |   best_return_8w |   worst_return_8w |
|:---------------------|--------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|-----------------:|------------------:|
| MM_RESET             |     216 |             -0.0066268  |                -0.0067384  |      0.356481 |             -0.0125469  |               -0.0117402   |      0.305556 |             -0.0217838  |                -0.0208816  |      0.240741 |              -0.0351378 |               -0.0354506   |      0.138889 |         0.180106 |        -0.14781   |
| MM_ACCUMULATION      |     135 |              0.0034119  |                 0.00494877 |      0.674074 |              0.00594031 |                0.0100067   |      0.622222 |              0.00563109 |                 0.0138323  |      0.614815 |               0.0100166 |                0.0106326   |      0.592593 |         0.142329 |        -0.135196  |
| MM_EXPANSION         |     160 |              0.00603311 |                 0.00581611 |      0.6375   |              0.0124044  |                0.010872    |      0.66875  |              0.0240605  |                 0.0247439  |      0.6875   |               0.0420188 |                0.0386433   |      0.80625  |         0.239115 |        -0.116012  |
| MM_CROWDED_EXPANSION |     106 |              0.00844219 |                 0.00883771 |      0.669811 |              0.0171738  |                0.0184207   |      0.745283 |              0.0368913  |                 0.0345373  |      0.886792 |               0.0611155 |                0.0616258   |      0.95283  |         0.18041  |        -0.0337237 |
| MM_DISTRIBUTION      |     215 |              0.0012537  |                 0.00208689 |      0.525581 |              0.00207889 |                0.000234701 |      0.506977 |              0.00550537 |                 0.00083821 |      0.502326 |               0.0166356 |                0.000825764 |      0.516279 |         0.239587 |        -0.115905  |
| MM_NEUTRAL           |      69 |              0.00613398 |                 0.00818202 |      0.661765 |              0.0106738  |                0.0163343   |      0.626866 |              0.0189686  |                 0.0294586  |      0.723077 |               0.0340008 |                0.030663    |      0.655738 |         0.173598 |        -0.106463  |

## Strongest Lead-Lag Rows

| mm_feature         | gold_horizon   |   lag_weeks |   correlation |   rank_correlation |   sample_count | interpretation                                              |   abs_rank_correlation |
|:-------------------|:---------------|------------:|--------------:|-------------------:|---------------:|:------------------------------------------------------------|-----------------------:|
| mm_velocity_4w     | 4W             |           0 |      0.483598 |           0.568503 |            846 | same_week_positive_historical_alignment                     |               0.568503 |
| mm_acceleration_4w | 4W             |          -4 |     -0.433565 |          -0.504899 |            842 | gold_or_later_mm_alignment_4w_negative_historical_alignment |               0.504899 |
| mm_acceleration_8w | 8W             |          -8 |     -0.430523 |          -0.485216 |            834 | gold_or_later_mm_alignment_8w_negative_historical_alignment |               0.485216 |
| mm_velocity_8w     | 8W             |           0 |      0.424445 |           0.473064 |            842 | same_week_positive_historical_alignment                     |               0.473064 |
| mm_velocity_4w     | 2W             |           0 |      0.337931 |           0.423359 |            846 | same_week_positive_historical_alignment                     |               0.423359 |
| mm_velocity_12w    | 8W             |           0 |      0.368958 |           0.414863 |            838 | same_week_positive_historical_alignment                     |               0.414863 |
| mm_velocity_8w     | 4W             |           0 |      0.358488 |           0.402637 |            842 | same_week_positive_historical_alignment                     |               0.402637 |
| mm_velocity_8w     | 8W             |           2 |      0.355691 |           0.401462 |            840 | mm_feature_leads_gold_2w_positive_historical_alignment      |               0.401462 |

## Method Notes

- `lag_weeks > 0` means the MM feature is shifted earlier and compared with current gold following returns.
- `lag_weeks < 0` means later MM feature values are compared with current gold following returns.
- Similarity uses MM percentile trajectory paths and excludes the most recent 52 weeks by default.
- All outputs are historical statistics / research reference only.