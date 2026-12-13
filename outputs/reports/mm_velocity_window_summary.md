# GHPR v0.6.2 MM Velocity Window Discovery

Historical structure research only. Not a trading signal. Not financial advice.

## Executive Summary

- Data period: `2009-09-01` to `2026-12-08`.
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
| long            | 4W       |           60.7333 |                 30.5833 |              60       |                    100 |
| long            | 12W      |           59.4417 |                 21.625  |              67.1667  |                    100 |
| long            | 8W       |           50.9667 |                 14.5    |              42.6667  |                    100 |
| net             | 26W      |           52.7417 |                 39.4583 |              21.8333  |                    100 |
| net             | 2W       |           50.9917 |                 43.625  |              12.1667  |                    100 |
| net             | 12W      |           50.3917 |                 27.125  |              22.1667  |                    100 |
| net             | 4W       |           49.8333 |                 25.8333 |              24       |                    100 |
| net             | 8W       |           43.5583 |                 17.75   |               7.83333 |                    100 |
| short           | 2W       |           74.5917 |                 60.9583 |              78.8333  |                    100 |
| short           | 4W       |           73.375  |                 40      |              95.5     |                    100 |
| short           | 8W       |           70.675  |                 35.5417 |              87.8333  |                    100 |
| short           | 12W      |           69.5083 |                 36.1667 |              84.1667  |                    100 |
| short           | 26W      |           65.05   |                 42      |              67       |                    100 |

## Top Scorecard Rows

| feature_group   | window   | feature_name          | horizon   |   correlation |   rank_correlation |   absolute_rank_correlation |   high_low_spread |   sample_count |   weekly_change_avg |   weekly_change_median |   weekly_change_std |   extreme_jump_count |   stability_score |   train_rank_corr |   test_rank_corr |   train_high_low_spread |   test_high_low_spread | direction_consistency   |   information_score |   train_test_score |   interpretability_score |   total_score | recommended   | reason                                                                                                       |
|:----------------|:---------|:----------------------|:----------|--------------:|-------------------:|----------------------------:|------------------:|---------------:|--------------------:|-----------------------:|--------------------:|---------------------:|------------------:|------------------:|-----------------:|------------------------:|-----------------------:|:------------------------|--------------------:|-------------------:|-------------------------:|--------------:|:--------------|:-------------------------------------------------------------------------------------------------------------|
| short           | 12W      | mm_short_velocity_12w | 1W        |     -0.1144   |          -0.137018 |                    0.137018 |       -0.00792335 |            870 |            0.122657 |              0.0833333 |            0.131773 |                   78 |           84.1667 |         -0.157701 |       -0.109477  |             -0.00952048 |            -0.00281772 | True                    |             98.3333 |                100 |                       90 |       94.375  | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 8W       | mm_short_velocity_8w  | 1W        |     -0.111051 |          -0.145728 |                    0.145728 |       -0.0100749  |            874 |            0.123881 |              0.0816046 |            0.130507 |                   82 |           87.8333 |         -0.157403 |       -0.121622  |             -0.0086996  |            -0.0080566  | True                    |             92.75   |                100 |                       95 |       93.5583 | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| short           | 4W       | mm_short_velocity_4w  | 1W        |     -0.165235 |          -0.193403 |                    0.193403 |       -0.011333   |            878 |            0.124278 |              0.0833333 |            0.142667 |                   78 |           95.5    |         -0.255315 |       -0.118948  |             -0.0155619  |            -0.00584079 | True                    |             85.5833 |                100 |                       85 |       91.6083 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| short           | 26W      | mm_short_velocity_26w | 1W        |     -0.124093 |          -0.126022 |                    0.126022 |       -0.00730828 |            856 |            0.116663 |              0.0769231 |            0.120394 |                   73 |           67      |         -0.132635 |       -0.103718  |             -0.00639511 |            -0.00851946 | True                    |            100      |                100 |                       65 |       88.25   | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 8W       | mm_short_velocity_8w  | 2W        |     -0.176136 |          -0.207644 |                    0.207644 |       -0.0180599  |            874 |            0.123881 |              0.0816046 |            0.130507 |                   82 |           87.8333 |         -0.250623 |       -0.147944  |             -0.0211944  |            -0.0134546  | True                    |             77.6667 |                100 |                       95 |       87.525  | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 12W      | mm_long_velocity_12w  | 1W        |      0.125622 |           0.160235 |                    0.160235 |        0.00871226 |            870 |            0.111619 |              0.0705128 |            0.124152 |                   76 |           67.1667 |          0.143257 |        0.178947  |              0.00596931 |             0.0114813  | True                    |             90.6667 |                100 |                       90 |       87.0583 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 12W      | mm_short_velocity_12w | 2W        |     -0.17619  |          -0.219467 |                    0.219467 |       -0.0179436  |            870 |            0.122657 |              0.0833333 |            0.131773 |                   78 |           84.1667 |         -0.265731 |       -0.16057   |             -0.019428   |            -0.0136393  | True                    |             73.9167 |                100 |                       90 |       84.6083 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 2W       | mm_short_velocity_2w  | 8W        |     -0.121342 |          -0.137248 |                    0.137248 |       -0.0283592  |            880 |            0.116285 |              0.0744371 |            0.132039 |                   78 |           78.8333 |         -0.210588 |       -0.0602088 |             -0.0297236  |            -0.0213466  | True                    |             83.8333 |                100 |                       55 |       83.7417 | True          | short-term window; higher noise risk; train/test direction is consistent; historical structure research only |
| short           | 4W       | mm_short_velocity_4w  | 8W        |     -0.20237  |          -0.216574 |                    0.216574 |       -0.0414686  |            878 |            0.124278 |              0.0833333 |            0.142667 |                   78 |           95.5    |         -0.341137 |       -0.0755295 |             -0.0561075  |            -0.0238253  | True                    |             63.8333 |                100 |                       85 |       82.9083 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| short           | 26W      | mm_short_velocity_26w | 2W        |     -0.194702 |          -0.195205 |                    0.195205 |       -0.0172116  |            856 |            0.116663 |              0.0769231 |            0.120394 |                   73 |           67      |         -0.234339 |       -0.138991  |             -0.0212859  |            -0.0140684  | True                    |             81.5833 |                100 |                       65 |       80.8833 | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| long            | 26W      | mm_long_velocity_26w  | 1W        |      0.139475 |           0.147406 |                    0.147406 |        0.00835237 |            856 |            0.10963  |              0.0769231 |            0.110883 |                   64 |           46.8333 |          0.141939 |        0.140816  |              0.00541405 |             0.0119771  | True                    |             93.4167 |                100 |                       65 |       80.575  | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 4W       | mm_short_velocity_4w  | 2W        |     -0.270269 |          -0.307354 |                    0.307354 |       -0.0274305  |            878 |            0.124278 |              0.0833333 |            0.142667 |                   78 |           95.5    |         -0.417411 |       -0.167964  |             -0.0338571  |            -0.0181653  | True                    |             54.0833 |                100 |                       85 |       79.0083 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| long            | 12W      | mm_long_velocity_12w  | 2W        |      0.21855  |           0.255169 |                    0.255169 |        0.0218263  |            870 |            0.111619 |              0.0705128 |            0.124152 |                   76 |           67.1667 |          0.238416 |        0.269367  |              0.0144699  |             0.0213675  | True                    |             66.6667 |                100 |                       90 |       77.4583 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 2W       | mm_short_velocity_2w  | 1W        |     -0.220343 |          -0.27235  |                    0.27235  |       -0.0164399  |            880 |            0.116285 |              0.0744371 |            0.132039 |                   78 |           78.8333 |         -0.336663 |       -0.193478  |             -0.0179628  |            -0.00896057 | True                    |             67      |                100 |                       55 |       77.0083 | True          | short-term window; higher noise risk; train/test direction is consistent; historical structure research only |
| short           | 8W       | mm_short_velocity_8w  | 4W        |     -0.264354 |          -0.28971  |                    0.28971  |       -0.0398493  |            874 |            0.123881 |              0.0816046 |            0.130507 |                   82 |           87.8333 |         -0.379557 |       -0.167443  |             -0.0488568  |            -0.0199003  | True                    |             50.9167 |                100 |                       95 |       76.825  | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 4W       | mm_long_velocity_4w   | 1W        |      0.215831 |           0.258587 |                    0.258587 |        0.0151436  |            878 |            0.111006 |              0.0705128 |            0.123638 |                   73 |           60      |          0.258117 |        0.25701   |              0.016024   |             0.0169725  | True                    |             70.3333 |                100 |                       85 |       76.6333 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| net             | 12W      | mm_net_velocity_12w   | 1W        |      0.11658  |           0.154093 |                    0.154093 |        0.00937817 |            839 |            0.102704 |              0.0705128 |            0.106036 |                   50 |           22.1667 |          0.127902 |        0.1748    |              0.00341581 |             0.0133793  | True                    |             91.1667 |                100 |                       90 |       76.0083 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| long            | 8W       | mm_long_velocity_8w   | 1W        |      0.181113 |           0.222375 |                    0.222375 |        0.0107043  |            874 |            0.104965 |              0.0641026 |            0.115736 |                   58 |           42.6667 |          0.197534 |        0.249912  |              0.0116333  |             0.0130415  | True                    |             77      |                100 |                       95 |       75.9667 | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| net             | 26W      | mm_net_velocity_26w   | 1W        |      0.136507 |           0.141431 |                    0.141431 |        0.010759   |            825 |            0.102831 |              0.0705128 |            0.100593 |                   47 |           21.8333 |          0.134141 |        0.13634   |              0.0076014  |             0.0115461  | True                    |             92.6667 |                100 |                       65 |       74.025  | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| long            | 26W      | mm_long_velocity_26w  | 2W        |      0.225846 |           0.222019 |                    0.222019 |        0.0163005  |            856 |            0.10963  |              0.0769231 |            0.110883 |                   64 |           46.8333 |          0.230446 |        0.20267   |              0.0174786  |             0.0166181  | True                    |             75.1667 |                100 |                       65 |       73.275  | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |

## Method Notes

- Information Score: rank correlation strength plus high-low spread strength.
- Stability Score: lower weekly velocity changes, lower volatility, and fewer >30 percentile-point jumps score higher.
- Train/Test Score: same sign rank correlation across 2009-2018 and 2019-latest scores higher.
- Interpretability Score: 4W/8W/12W score higher; 2W gets a noise penalty; 26W gets a slow-response penalty.
- Historical structure research only. Not a trading signal. Not financial advice.