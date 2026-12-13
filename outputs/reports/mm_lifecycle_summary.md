# GHPR v0.5-B MM Lifecycle & Lead-Lag Discovery

This report is Historical Lifecycle Research only. It does not create execution logic, market instructions, or financial advice.

## Executive Summary

- Data period: `2009-09-01` to `2026-12-08`.
- Latest date: `2026-12-08`.
- Latest MM percentile: `17.95%`.
- Latest MM lifecycle state: `MM_RESET`.
- Latest MM velocity 8W: `-8.97%`.
- Latest MM acceleration 8W: `26.28%`.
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

Latest 8W velocity is `-8.97%`. It describes recent positioning movement only; it does not independently determine market direction.

### 9. What does the current MM Acceleration imply?

Latest 8W acceleration is `26.28%`. It describes whether the positioning movement is speeding up or slowing down.

### 10. Which historical MM trajectories are most similar now?

| window   | historical_start_date   | historical_end_date   |   similarity_score |   historical_gold_return_1w |   historical_gold_return_2w |   historical_gold_return_4w |   historical_gold_return_8w |
|:---------|:------------------------|:----------------------|-------------------:|----------------------------:|----------------------------:|----------------------------:|----------------------------:|
| 8W       | 2012-10-30              | 2012-12-24            |            92.7692 |                 -0.00652892 |                 -0.0290364  |                 -0.0479853  |                 -0.0305687  |
| 8W       | 2012-01-31              | 2012-03-27            |            92.418  |                  0.0231372  |                 -0.00525471 |                 -0.0571908  |                 -0.0304983  |
| 8W       | 2019-02-26              | 2019-04-23            |            90.8947 |                 -0.00259306 |                 -0.026237   |                 -0.0342388  |                 -0.04211    |
| 8W       | 2013-10-01              | 2013-11-26            |            89.2718 |                 -0.0251296  |                 -0.0233656  |                 -0.0771632  |                 -0.0346812  |
| 8W       | 2023-08-22              | 2023-10-17            |            88.8457 |                  0.0322081  |                  0.0511539  |                 -0.00921329 |                  0.00503632 |
| 8W       | 2012-12-24              | 2013-02-19            |            88.7978 |                 -0.0273549  |                 -0.0411385  |                 -0.0526938  |                 -0.0331605  |
| 8W       | 2013-10-08              | 2013-12-03            |            88.0953 |                 -0.0158692  |                 -0.0406     |                 -0.0659786  |                 -0.0774052  |
| 8W       | 2010-11-09              | 2011-01-04            |            87.7812 |                 -0.0190008  |                 -0.00698743 |                 -0.0211603  |                 -0.0222018  |
| 8W       | 2018-05-15              | 2018-07-10            |            87.2607 |                  0.00175781 |                 -0.00222818 |                 -0.0318894  |                 -0.0272325  |
| 8W       | 2014-04-22              | 2014-06-17            |            87.2578 |                  0.00944587 |                  0.0220203  |                 -0.017613   |                 -0.00694989 |

### 11. What happened after the most similar historical trajectories?

- 1W: avg `-0.32%`, median `-0.29%`, win rate `45.00%`.
- 2W: avg `-1.16%`, median `-0.85%`, win rate `20.00%`.
- 4W: avg `-3.89%`, median `-4.15%`, win rate `5.00%`.
- 8W: avg `-3.34%`, median `-3.20%`, win rate `10.00%`.

### 12. Should this replace MM Percentile in the Dashboard?

No. v0.5-B adds lifecycle context around the existing 156W MM percentile. It does not replace the homepage MM definition.

### 13. Should GHPR enter a v0.6 Lifecycle Dashboard stage?

Yes, as a research page and monitoring layer. The lifecycle state, velocity, acceleration, and trajectory similarity are useful context fields, but they should stay clearly labeled as historical research.

## MM Lifecycle State Analysis

| mm_lifecycle_state   |   count |   avg_forward_return_1w |   median_forward_return_1w |   win_rate_1w |   avg_forward_return_2w |   median_forward_return_2w |   win_rate_2w |   avg_forward_return_4w |   median_forward_return_4w |   win_rate_4w |   avg_forward_return_8w |   median_forward_return_8w |   win_rate_8w |   best_return_8w |   worst_return_8w |
|:---------------------|--------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|-----------------:|------------------:|
| MM_RESET             |     217 |             -0.00638107 |                -0.00652892 |      0.359447 |             -0.0121848  |               -0.011684    |      0.308756 |             -0.02195    |                -0.0211501  |      0.239631 |              -0.0353953 |               -0.0355864   |      0.138249 |         0.180106 |        -0.14781   |
| MM_ACCUMULATION      |     135 |              0.0034119  |                 0.00494877 |      0.674074 |              0.00594031 |                0.0100067   |      0.622222 |              0.00563109 |                 0.0138323  |      0.614815 |               0.0100166 |                0.0106326   |      0.592593 |         0.142329 |        -0.135196  |
| MM_EXPANSION         |     160 |              0.00603311 |                 0.00581611 |      0.6375   |              0.0124044  |                0.010872    |      0.66875  |              0.0240605  |                 0.0247439  |      0.6875   |               0.0420188 |                0.0386433   |      0.80625  |         0.239115 |        -0.116012  |
| MM_CROWDED_EXPANSION |     106 |              0.00844219 |                 0.00883771 |      0.669811 |              0.0171738  |                0.0184207   |      0.745283 |              0.0368913  |                 0.0345373  |      0.886792 |               0.0611155 |                0.0616258   |      0.95283  |         0.18041  |        -0.0337237 |
| MM_DISTRIBUTION      |     215 |              0.0012537  |                 0.00208689 |      0.525581 |              0.00207889 |                0.000234701 |      0.506977 |              0.00550537 |                 0.00083821 |      0.502326 |               0.0166356 |                0.000825764 |      0.516279 |         0.239587 |        -0.115905  |
| MM_NEUTRAL           |      69 |              0.00613398 |                 0.00818202 |      0.661765 |              0.0106738  |                0.0163343   |      0.626866 |              0.0189686  |                 0.0294586  |      0.723077 |               0.0340008 |                0.030663    |      0.655738 |         0.173598 |        -0.106463  |

## Strongest Lead-Lag Rows

| mm_feature         | gold_horizon   |   lag_weeks |   correlation |   rank_correlation |   sample_count | interpretation                                              |   abs_rank_correlation |
|:-------------------|:---------------|------------:|--------------:|-------------------:|---------------:|:------------------------------------------------------------|-----------------------:|
| mm_velocity_4w     | 4W             |           0 |      0.48405  |           0.569179 |            847 | same_week_positive_historical_alignment                     |               0.569179 |
| mm_acceleration_4w | 4W             |          -4 |     -0.432498 |          -0.502702 |            843 | gold_or_later_mm_alignment_4w_negative_historical_alignment |               0.502702 |
| mm_acceleration_8w | 8W             |          -8 |     -0.43089  |          -0.485726 |            835 | gold_or_later_mm_alignment_8w_negative_historical_alignment |               0.485726 |
| mm_velocity_8w     | 8W             |           0 |      0.42433  |           0.473098 |            843 | same_week_positive_historical_alignment                     |               0.473098 |
| mm_velocity_4w     | 2W             |           0 |      0.335405 |           0.420137 |            847 | same_week_positive_historical_alignment                     |               0.420137 |
| mm_velocity_12w    | 8W             |           0 |      0.370175 |           0.416031 |            839 | same_week_positive_historical_alignment                     |               0.416031 |
| mm_velocity_8w     | 4W             |           0 |      0.358542 |           0.402865 |            843 | same_week_positive_historical_alignment                     |               0.402865 |
| mm_velocity_8w     | 8W             |           2 |      0.356327 |           0.402269 |            841 | mm_feature_leads_gold_2w_positive_historical_alignment      |               0.402269 |

## Method Notes

- `lag_weeks > 0` means the MM feature is shifted earlier and compared with current gold following returns.
- `lag_weeks < 0` means later MM feature values are compared with current gold following returns.
- Similarity uses MM percentile trajectory paths and excludes the most recent 52 weeks by default.
- All outputs are historical statistics / research reference only.