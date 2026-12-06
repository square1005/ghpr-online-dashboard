# GHPR v0.6.2 MM Velocity Window Discovery

Historical structure research only. Not a trading signal. Not financial advice.

## Executive Summary

- Data period: `2009-09-01` to `2026-12-01`.
- Best Long velocity window: `26W`.
- Best Short velocity window: `2W`.
- Best Net velocity window: `26W`.
- Most stable feature/window: `short 4W` with average stability score `95.5`.
- Best 4W information row: `long 26W`.
- Best 8W information row: `short 2W`.
- Current 8W decision: `review alternative window before replacing anything`.

## Required Questions

### 1. Why not assume 8W is best?

8W is a reasonable swing window, but it is a design choice. A shorter window can react faster, while a longer window can reduce noise. This audit compares information, stability, train/test consistency, and interpretability before making any dashboard recommendation.

### 2. What market rhythm do 2W / 4W / 8W / 12W / 26W represent?

- 2W: very short-term positioning movement; responsive but noisy.
- 4W: short-term velocity; useful for faster shifts.
- 8W: swing velocity; current GHPR baseline.
- 12W: medium swing velocity; slower but often more stable than 4W.
- 26W: medium-term positioning cycle; more stable but slower to react.

### 3. Long Velocity best window

`26W` based on average 4W/8W total score.

### 4. Short Velocity best window

`2W` based on average 4W/8W total score.

### 5. Net Velocity best window

`26W` based on average 4W/8W total score.

### 6. Most stable window

`short 4W` has the highest stability score among feature/window pairs.

### 7. Best information for 4W following return

`long 26W` has the highest information score for 4W.

### 8. Best information for 8W following return

`short 2W` has the highest information score for 8W.

### 9. Train / Test consistency

Direction consistency rate: `100.00%` across all feature/window/horizon rows.

### 10. Should the Dashboard continue using 8W?

Do not replace the current 8W dashboard definition yet. If 8W remains near the top score, keep it as the baseline while reviewing this report. If an alternative clearly dominates, treat it as a v0.6.3 candidate rather than an automatic replacement.

### 11. If not 8W, should it be 4W / 12W / 26W?

The strongest overall candidate in this audit is `short 2W`. A formal replacement should wait for human review because each window captures a different market rhythm.

### 12. Should future Dashboard show short-term, swing, and medium-term velocity?

Yes, as a research layer. A compact view with 4W short-term, 8W swing, and 12W or 26W medium-term velocity can show whether positioning movement is accelerating across time scales.

### 13. Research limitations

- This audit uses historical weekly data only.
- It compares simple correlations, rank correlations, spreads, buckets, and train/test direction consistency.
- It does not include Producer, OI, Options, OGR, or MMP.
- It does not replace the existing dashboard definition.

## Recommended Window Summary

| feature_group   | window   |   avg_total_score |   avg_information_score |   avg_stability_score |   avg_train_test_score |
|:----------------|:---------|------------------:|------------------------:|----------------------:|-----------------------:|
| long            | 26W      |           62.1083 |                 47.25   |              46.8333  |                    100 |
| long            | 2W       |           61.8583 |                 50.5833 |              44.5     |                    100 |
| long            | 4W       |           60.95   |                 31.125  |              60       |                    100 |
| long            | 12W      |           59.6583 |                 22.1667 |              67.1667  |                    100 |
| long            | 8W       |           50.75   |                 13.9583 |              42.6667  |                    100 |
| net             | 26W      |           52.7417 |                 39.4583 |              21.8333  |                    100 |
| net             | 2W       |           51.2083 |                 44.1667 |              12.1667  |                    100 |
| net             | 12W      |           50.3917 |                 27.125  |              22.1667  |                    100 |
| net             | 4W       |           50.05   |                 26.375  |              24       |                    100 |
| net             | 8W       |           43.5583 |                 17.75   |               7.83333 |                    100 |
| short           | 2W       |           74.8083 |                 61.5    |              78.8333  |                    100 |
| short           | 4W       |           73.925  |                 41.375  |              95.5     |                    100 |
| short           | 8W       |           70.6583 |                 35.5    |              87.8333  |                    100 |
| short           | 12W      |           69.625  |                 36.4583 |              84.1667  |                    100 |
| short           | 26W      |           65.05   |                 42      |              67       |                    100 |

## Top Scorecard Rows

| feature_group   | window   | feature_name          | horizon   |   correlation |   rank_correlation |   absolute_rank_correlation |   high_low_spread |   sample_count |   weekly_change_avg |   weekly_change_median |   weekly_change_std |   extreme_jump_count |   stability_score |   train_rank_corr |   test_rank_corr |   train_high_low_spread |   test_high_low_spread | direction_consistency   |   information_score |   train_test_score |   interpretability_score |   total_score | recommended   | reason                                                                                                       |
|:----------------|:---------|:----------------------|:----------|--------------:|-------------------:|----------------------------:|------------------:|---------------:|--------------------:|-----------------------:|--------------------:|---------------------:|------------------:|------------------:|-----------------:|------------------------:|-----------------------:|:------------------------|--------------------:|-------------------:|-------------------------:|--------------:|:--------------|:-------------------------------------------------------------------------------------------------------------|
| short           | 12W      | mm_short_velocity_12w | 1W        |     -0.117149 |          -0.139734 |                    0.139734 |       -0.00816267 |            869 |            0.12268  |              0.0833333 |            0.131847 |                   78 |           84.1667 |         -0.157701 |       -0.115452  |             -0.00952048 |            -0.00300175 | True                    |             97.25   |                100 |                       90 |       93.9417 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 8W       | mm_short_velocity_8w  | 1W        |     -0.112747 |          -0.147795 |                    0.147795 |       -0.0102417  |            873 |            0.123847 |              0.0811209 |            0.130578 |                   82 |           87.8333 |         -0.157403 |       -0.126561  |             -0.0086996  |            -0.00935313 | True                    |             92.75   |                100 |                       95 |       93.5583 | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| short           | 4W       | mm_short_velocity_4w  | 1W        |     -0.168201 |          -0.196397 |                    0.196397 |       -0.0117205  |            877 |            0.124405 |              0.0833333 |            0.142698 |                   78 |           95.5    |         -0.255315 |       -0.125552  |             -0.0155619  |            -0.00644667 | True                    |             84.5    |                100 |                       85 |       91.175  | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| short           | 26W      | mm_short_velocity_26w | 1W        |     -0.125904 |          -0.127929 |                    0.127929 |       -0.00710854 |            855 |            0.116612 |              0.0769231 |            0.120455 |                   73 |           67      |         -0.132635 |       -0.108028  |             -0.00639511 |            -0.00851946 | True                    |            100      |                100 |                       65 |       88.25   | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 8W       | mm_short_velocity_8w  | 2W        |     -0.178028 |          -0.209871 |                    0.209871 |       -0.0183881  |            873 |            0.123847 |              0.0811209 |            0.130578 |                   82 |           87.8333 |         -0.250623 |       -0.153185  |             -0.0211944  |            -0.0136341  | True                    |             77.6667 |                100 |                       95 |       87.525  | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 12W      | mm_long_velocity_12w  | 1W        |      0.127052 |           0.162158 |                    0.162158 |        0.00869133 |            869 |            0.111592 |              0.0705128 |            0.124221 |                   76 |           67.1667 |          0.143257 |        0.183379  |              0.00596931 |             0.0114165  | True                    |             90.6667 |                100 |                       90 |       87.0583 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 12W      | mm_short_velocity_12w | 2W        |     -0.179168 |          -0.222418 |                    0.222418 |       -0.0179537  |            869 |            0.12268  |              0.0833333 |            0.131847 |                   78 |           84.1667 |         -0.265731 |       -0.167004  |             -0.019428   |            -0.013673   | True                    |             72.8333 |                100 |                       90 |       84.175  | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 2W       | mm_short_velocity_2w  | 8W        |     -0.120692 |          -0.135902 |                    0.135902 |       -0.0283592  |            879 |            0.116242 |              0.074056  |            0.132108 |                   78 |           78.8333 |         -0.210588 |       -0.0565321 |             -0.0297236  |            -0.0205662  | True                    |             84.9167 |                100 |                       55 |       84.175  | True          | short-term window; higher noise risk; train/test direction is consistent; historical structure research only |
| short           | 4W       | mm_short_velocity_4w  | 8W        |     -0.200727 |          -0.214574 |                    0.214574 |       -0.0404897  |            877 |            0.124405 |              0.0833333 |            0.142698 |                   78 |           95.5    |         -0.341137 |       -0.0698689 |             -0.0561075  |            -0.0222718  | True                    |             64.4167 |                100 |                       85 |       83.1417 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| long            | 26W      | mm_long_velocity_26w  | 1W        |      0.140336 |           0.148219 |                    0.148219 |        0.00843829 |            855 |            0.109639 |              0.0769231 |            0.110948 |                   64 |           46.8333 |          0.141939 |        0.142713  |              0.00541405 |             0.0119771  | True                    |             93.4167 |                100 |                       65 |       80.575  | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 26W      | mm_short_velocity_26w | 2W        |     -0.196729 |          -0.197284 |                    0.197284 |       -0.017208   |            855 |            0.116612 |              0.0769231 |            0.120455 |                   73 |           67      |         -0.234339 |       -0.143584  |             -0.0212859  |            -0.0140684  | True                    |             80.5    |                100 |                       65 |       80.45   | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 4W       | mm_short_velocity_4w  | 2W        |     -0.273611 |          -0.310662 |                    0.310662 |       -0.0279743  |            877 |            0.124405 |              0.0833333 |            0.142698 |                   78 |           95.5    |         -0.417411 |       -0.175153  |             -0.0338571  |            -0.0183994  | True                    |             53      |                100 |                       85 |       78.575  | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| long            | 12W      | mm_long_velocity_12w  | 2W        |      0.220234 |           0.257268 |                    0.257268 |        0.0217174  |            869 |            0.111592 |              0.0705128 |            0.124221 |                   76 |           67.1667 |          0.238416 |        0.274195  |              0.0144699  |             0.021092   | True                    |             66.1667 |                100 |                       90 |       77.2583 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 8W       | mm_short_velocity_8w  | 4W        |     -0.263683 |          -0.288739 |                    0.288739 |       -0.0406802  |            873 |            0.123847 |              0.0811209 |            0.130578 |                   82 |           87.8333 |         -0.379557 |       -0.164224  |             -0.0488568  |            -0.0192006  | True                    |             50.8333 |                100 |                       95 |       76.7917 | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 4W       | mm_long_velocity_4w   | 1W        |      0.216493 |           0.25942  |                    0.25942  |        0.0151436  |            877 |            0.111133 |              0.0718051 |            0.123652 |                   73 |           60      |          0.258117 |        0.259231  |              0.016024   |             0.0169725  | True                    |             70.3333 |                100 |                       85 |       76.6333 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| long            | 8W       | mm_long_velocity_8w   | 1W        |      0.18132  |           0.222272 |                    0.222272 |        0.0109651  |            873 |            0.104953 |              0.0641026 |            0.115802 |                   58 |           42.6667 |          0.197534 |        0.250055  |              0.0116333  |             0.0130415  | True                    |             78.5833 |                100 |                       95 |       76.6    | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| short           | 2W       | mm_short_velocity_2w  | 1W        |     -0.221863 |          -0.274701 |                    0.274701 |       -0.0164399  |            879 |            0.116242 |              0.074056  |            0.132108 |                   78 |           78.8333 |         -0.336663 |       -0.198525  |             -0.0179628  |            -0.00916261 | True                    |             65.9167 |                100 |                       55 |       76.575  | True          | short-term window; higher noise risk; train/test direction is consistent; historical structure research only |
| net             | 12W      | mm_net_velocity_12w   | 1W        |      0.11939  |           0.156922 |                    0.156922 |        0.00937817 |            838 |            0.102697 |              0.0705128 |            0.106099 |                   50 |           22.1667 |          0.127902 |        0.181047  |              0.00341581 |             0.0137849  | True                    |             91.1667 |                100 |                       90 |       76.0083 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| net             | 26W      | mm_net_velocity_26w   | 1W        |      0.137992 |           0.143132 |                    0.143132 |        0.010759   |            824 |            0.102769 |              0.0705128 |            0.100639 |                   47 |           21.8333 |          0.134141 |        0.140207  |              0.0076014  |             0.0115461  | True                    |             93.25   |                100 |                       65 |       74.2583 | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| long            | 26W      | mm_long_velocity_26w  | 2W        |      0.22693  |           0.222934 |                    0.222934 |        0.0163424  |            855 |            0.109639 |              0.0769231 |            0.110948 |                   64 |           46.8333 |          0.230446 |        0.204823  |              0.0174786  |             0.0166181  | True                    |             74.0833 |                100 |                       65 |       72.8417 | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |

## Method Notes

- Information Score: rank correlation strength plus high-low spread strength.
- Stability Score: lower weekly velocity changes, lower volatility, and fewer >30 percentile-point jumps score higher.
- Train/Test Score: same sign rank correlation across 2009-2018 and 2019-latest scores higher.
- Interpretability Score: 4W/8W/12W score higher; 2W gets a noise penalty; 26W gets a slow-response penalty.
- Historical structure research only. Not a trading signal. Not financial advice.