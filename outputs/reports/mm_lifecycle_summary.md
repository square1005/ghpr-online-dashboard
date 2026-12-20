# GHPR v0.5-B MM Lifecycle & Lead-Lag Discovery

This report is Historical Lifecycle Research only. It does not create execution logic, market instructions, or financial advice.

## Executive Summary

- Data period: `2009-09-01` to `2026-12-16`.
- Latest date: `2026-12-16`.
- Latest MM percentile: `26.92%`.
- Latest MM lifecycle state: `MM_ACCUMULATION`.
- Latest MM velocity 8W: `2.56%`.
- Latest MM acceleration 8W: `36.54%`.
- Strongest velocity window summary: `mm_velocity_8w average absolute rank correlation 0.185`.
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

mm_velocity_8w average absolute rank correlation 0.185

### 6. Which MM Lifecycle State has the strongest historical sample tendency?

MM_CROWDED_EXPANSION has the largest absolute 8W median following return (6.16%) in this sample.

### 7. What does the current MM Lifecycle State mean?

The latest state is `MM_ACCUMULATION`. This is a historical positioning label based on MM percentile and 8W velocity, not a directional instruction.

### 8. What does the current MM Velocity imply?

Latest 8W velocity is `2.56%`. It describes recent positioning movement only; it does not independently determine market direction.

### 9. What does the current MM Acceleration imply?

Latest 8W acceleration is `36.54%`. It describes whether the positioning movement is speeding up or slowing down.

### 10. Which historical MM trajectories are most similar now?

| window   | historical_start_date   | historical_end_date   |   similarity_score |   historical_gold_return_1w |   historical_gold_return_2w |   historical_gold_return_4w |   historical_gold_return_8w |
|:---------|:------------------------|:----------------------|-------------------:|----------------------------:|----------------------------:|----------------------------:|----------------------------:|
| 8W       | 2018-12-18              | 2019-02-12            |            93.3375 |                -0.0038046   |                 0.000764409 |                  0.0178821  |                  0.0480307  |
| 8W       | 2023-09-05              | 2023-10-31            |            87.5801 |                 0.00412873  |                 0.0302733   |                  0.0829759  |                  0.0213562  |
| 8W       | 2019-03-12              | 2019-05-07            |            87.3742 |                 0.000545643 |                 0.0111872   |                 -0.0153433  |                 -0.00987429 |
| 8W       | 2019-02-05              | 2019-04-02            |            86.2811 |                -0.018489    |                -0.0114943   |                  0.00624025 |                 -0.0184142  |
| 8W       | 2019-03-26              | 2019-05-21            |            86.2199 |                -0.017533    |                -0.00895988  |                  0.00212712 |                 -0.0321845  |
| 8W       | 2014-10-07              | 2014-12-02            |            85.4249 |                 0.00175422  |                 0.00208908  |                  0.02724    |                 -0.0103161  |
| 8W       | 2012-04-17              | 2012-06-12            |            84.963  |                -0.0015478   |                 0.0413922   |                  0.0359069  |                 -0.0227838  |
| 8W       | 2015-08-11              | 2015-10-06            |            84.9092 |                 0.0174785   |                 0.0193778   |                  0.023563   |                  0.0353919  |
| 8W       | 2012-10-02              | 2012-11-27            |            84.8971 |                 0.011026    |                 0.0104396   |                  0.0182944  |                 -0.0172054  |
| 8W       | 2021-08-24              | 2021-10-19            |            84.6405 |                 0.00636614  |                 0.00545174  |                 -0.00433019 |                 -0.0210119  |

### 11. What happened after the most similar historical trajectories?

- 1W: avg `0.07%`, median `-0.02%`, win rate `50.00%`.
- 2W: avg `1.48%`, median `1.08%`, win rate `70.00%`.
- 4W: avg `1.85%`, median `1.81%`, win rate `70.00%`.
- 8W: avg `0.18%`, median `-1.31%`, win rate `35.00%`.

### 12. Should this replace MM Percentile in the Dashboard?

No. v0.5-B adds lifecycle context around the existing 156W MM percentile. It does not replace the homepage MM definition.

### 13. Should GHPR enter a v0.6 Lifecycle Dashboard stage?

Yes, as a research page and monitoring layer. The lifecycle state, velocity, acceleration, and trajectory similarity are useful context fields, but they should stay clearly labeled as historical research.

## MM Lifecycle State Analysis

| mm_lifecycle_state   |   count |   avg_forward_return_1w |   median_forward_return_1w |   win_rate_1w |   avg_forward_return_2w |   median_forward_return_2w |   win_rate_2w |   avg_forward_return_4w |   median_forward_return_4w |   win_rate_4w |   avg_forward_return_8w |   median_forward_return_8w |   win_rate_8w |   best_return_8w |   worst_return_8w |
|:---------------------|--------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|-----------------:|------------------:|
| MM_RESET             |     217 |             -0.00638107 |                -0.00652892 |      0.359447 |             -0.0121848  |               -0.011684    |      0.308756 |             -0.02195    |                -0.0211501  |      0.239631 |             -0.0353953  |               -0.0355864   |      0.138249 |         0.180106 |        -0.14781   |
| MM_ACCUMULATION      |     137 |              0.00305494 |                 0.00488534 |      0.664234 |              0.00567384 |                0.0100067   |      0.620438 |              0.00537667 |                 0.0138323  |      0.613139 |              0.00829145 |                0.0103438   |      0.583942 |         0.142329 |        -0.135196  |
| MM_EXPANSION         |     160 |              0.00603311 |                 0.00581611 |      0.6375   |              0.0124044  |                0.010872    |      0.66875  |              0.0240605  |                 0.0247439  |      0.6875   |              0.0420188  |                0.0386433   |      0.80625  |         0.239115 |        -0.116012  |
| MM_CROWDED_EXPANSION |     106 |              0.00844219 |                 0.00883771 |      0.669811 |              0.0171738  |                0.0184207   |      0.745283 |              0.0368913  |                 0.0345373  |      0.886792 |              0.0611155  |                0.0616258   |      0.95283  |         0.18041  |        -0.0337237 |
| MM_DISTRIBUTION      |     215 |              0.0012537  |                 0.00208689 |      0.525581 |              0.00207889 |                0.000234701 |      0.506977 |              0.00550537 |                 0.00083821 |      0.502326 |              0.0166356  |                0.000825764 |      0.516279 |         0.239587 |        -0.115905  |
| MM_NEUTRAL           |      69 |              0.00613398 |                 0.00818202 |      0.661765 |              0.0106738  |                0.0163343   |      0.626866 |              0.0189686  |                 0.0294586  |      0.723077 |              0.0340008  |                0.030663    |      0.655738 |         0.173598 |        -0.106463  |

## Strongest Lead-Lag Rows

| mm_feature         | gold_horizon   |   lag_weeks |   correlation |   rank_correlation |   sample_count | interpretation                                              |   abs_rank_correlation |
|:-------------------|:---------------|------------:|--------------:|-------------------:|---------------:|:------------------------------------------------------------|-----------------------:|
| mm_velocity_4w     | 4W             |           0 |      0.48317  |           0.567524 |            849 | same_week_positive_historical_alignment                     |               0.567524 |
| mm_acceleration_4w | 4W             |          -4 |     -0.431541 |          -0.503517 |            845 | gold_or_later_mm_alignment_4w_negative_historical_alignment |               0.503517 |
| mm_acceleration_8w | 8W             |          -8 |     -0.432698 |          -0.487804 |            837 | gold_or_later_mm_alignment_8w_negative_historical_alignment |               0.487804 |
| mm_velocity_8w     | 8W             |           0 |      0.421845 |           0.47008  |            845 | same_week_positive_historical_alignment                     |               0.47008  |
| mm_velocity_4w     | 2W             |           0 |      0.334512 |           0.41847  |            849 | same_week_positive_historical_alignment                     |               0.41847  |
| mm_velocity_12w    | 8W             |           0 |      0.370475 |           0.416926 |            841 | same_week_positive_historical_alignment                     |               0.416926 |
| mm_velocity_8w     | 8W             |           2 |      0.357143 |           0.403507 |            843 | mm_feature_leads_gold_2w_positive_historical_alignment      |               0.403507 |
| mm_velocity_8w     | 4W             |           0 |      0.358029 |           0.401904 |            845 | same_week_positive_historical_alignment                     |               0.401904 |

## Method Notes

- `lag_weeks > 0` means the MM feature is shifted earlier and compared with current gold following returns.
- `lag_weeks < 0` means later MM feature values are compared with current gold following returns.
- Similarity uses MM percentile trajectory paths and excludes the most recent 52 weeks by default.
- All outputs are historical statistics / research reference only.