# GHPR v0.6.2 MM Velocity Window Discovery

Historical structure research only. Not a trading signal. Not financial advice.

## Executive Summary

- Data period: `2009-09-01` to `2026-11-17`.
- Best Long velocity window: `2W`.
- Best Short velocity window: `2W`.
- Best Net velocity window: `4W`.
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

`2W` based on average 4W/8W total score.

### 4. Short Velocity best window

`2W` based on average 4W/8W total score.

### 5. Net Velocity best window

`4W` based on average 4W/8W total score.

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
| long            | 2W       |           61.975  |                 50.875  |              44.5     |                    100 |
| long            | 26W      |           61.5583 |                 45.875  |              46.8333  |                    100 |
| long            | 4W       |           60.7417 |                 30.2917 |              60.5     |                    100 |
| long            | 12W      |           60.0083 |                 23.0417 |              67.1667  |                    100 |
| long            | 8W       |           50.5333 |                 13.4167 |              42.6667  |                    100 |
| net             | 4W       |           51.8833 |                 26.375  |              31.3333  |                    100 |
| net             | 2W       |           51.5417 |                 45      |              12.1667  |                    100 |
| net             | 26W      |           50.9083 |                 39.4583 |              14.5     |                    100 |
| net             | 12W      |           50.275  |                 26.8333 |              22.1667  |                    100 |
| net             | 8W       |           43.5583 |                 17.75   |               7.83333 |                    100 |
| short           | 2W       |           74.925  |                 61.7917 |              78.8333  |                    100 |
| short           | 4W       |           74.2417 |                 42.1667 |              95.5     |                    100 |
| short           | 8W       |           70.9917 |                 36.3333 |              87.8333  |                    100 |
| short           | 12W      |           69.625  |                 36.4583 |              84.1667  |                    100 |
| short           | 26W      |           64.925  |                 42      |              66.5     |                    100 |

## Top Scorecard Rows

| feature_group   | window   | feature_name          | horizon   |   correlation |   rank_correlation |   absolute_rank_correlation |   high_low_spread |   sample_count |   weekly_change_avg |   weekly_change_median |   weekly_change_std |   extreme_jump_count |   stability_score |   train_rank_corr |   test_rank_corr |   train_high_low_spread |   test_high_low_spread | direction_consistency   |   information_score |   train_test_score |   interpretability_score |   total_score | recommended   | reason                                                                                                       |
|:----------------|:---------|:----------------------|:----------|--------------:|-------------------:|----------------------------:|------------------:|---------------:|--------------------:|-----------------------:|--------------------:|---------------------:|------------------:|------------------:|-----------------:|------------------------:|-----------------------:|:------------------------|--------------------:|-------------------:|-------------------------:|--------------:|:--------------|:-------------------------------------------------------------------------------------------------------------|
| short           | 12W      | mm_short_velocity_12w | 1W        |     -0.116315 |          -0.139962 |                    0.139962 |       -0.00816371 |            867 |            0.122645 |              0.0833333 |            0.131957 |                   78 |           84.1667 |         -0.157701 |       -0.115259  |             -0.00952048 |            -0.00300175 | True                    |             97.25   |                100 |                       90 |       93.9417 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 8W       | mm_short_velocity_8w  | 1W        |     -0.111519 |          -0.147884 |                    0.147884 |       -0.0102417  |            871 |            0.123999 |              0.0811209 |            0.130666 |                   82 |           87.8333 |         -0.157403 |       -0.125846  |             -0.0086996  |            -0.0080566  | True                    |             92.75   |                100 |                       95 |       93.5583 | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| short           | 4W       | mm_short_velocity_4w  | 1W        |     -0.168472 |          -0.196932 |                    0.196932 |       -0.0113414  |            875 |            0.124492 |              0.0833333 |            0.142832 |                   78 |           95.5    |         -0.255315 |       -0.125889  |             -0.0155619  |            -0.00705256 | True                    |             83.4167 |                100 |                       85 |       90.7417 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| short           | 26W      | mm_short_velocity_26w | 1W        |     -0.12724  |          -0.129275 |                    0.129275 |       -0.00711534 |            853 |            0.116321 |              0.0769231 |            0.120324 |                   72 |           66.5    |         -0.132635 |       -0.110557  |             -0.00639511 |            -0.00881583 | True                    |            100      |                100 |                       65 |       88.125  | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 8W       | mm_short_velocity_8w  | 2W        |     -0.173931 |          -0.206349 |                    0.206349 |       -0.0179537  |            871 |            0.123999 |              0.0811209 |            0.130666 |                   82 |           87.8333 |         -0.250623 |       -0.143933  |             -0.0211944  |            -0.0128123  | True                    |             77.6667 |                100 |                       95 |       87.525  | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 12W      | mm_long_velocity_12w  | 1W        |      0.125148 |           0.161912 |                    0.161912 |        0.00869133 |            867 |            0.111746 |              0.0705128 |            0.124309 |                   76 |           67.1667 |          0.143257 |        0.182647  |              0.00596931 |             0.0114165  | True                    |             90.6667 |                100 |                       90 |       87.0583 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 12W      | mm_short_velocity_12w | 2W        |     -0.174729 |          -0.2189   |                    0.2189   |       -0.0179436  |            867 |            0.122645 |              0.0833333 |            0.131957 |                   78 |           84.1667 |         -0.265731 |       -0.1583    |             -0.019428   |            -0.013673   | True                    |             73.9167 |                100 |                       90 |       84.6083 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 2W       | mm_short_velocity_2w  | 8W        |     -0.114913 |          -0.131069 |                    0.131069 |       -0.027101   |            877 |            0.116266 |              0.074056  |            0.132226 |                   78 |           78.8333 |         -0.210588 |       -0.044013  |             -0.0297236  |            -0.0197859  | True                    |             85.5    |                100 |                       55 |       84.4083 | True          | short-term window; higher noise risk; train/test direction is consistent; historical structure research only |
| short           | 4W       | mm_short_velocity_4w  | 8W        |     -0.197974 |          -0.211235 |                    0.211235 |       -0.0404736  |            875 |            0.124492 |              0.0833333 |            0.142832 |                   78 |           95.5    |         -0.341137 |       -0.0598609 |             -0.0561075  |            -0.0207183  | True                    |             64.9167 |                100 |                       85 |       83.3417 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| short           | 26W      | mm_short_velocity_26w | 2W        |     -0.19576  |          -0.195102 |                    0.195102 |       -0.0170618  |            853 |            0.116321 |              0.0769231 |            0.120324 |                   72 |           66.5    |         -0.234339 |       -0.137506  |             -0.0212859  |            -0.0134538  | True                    |             81.5833 |                100 |                       65 |       80.7583 | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| long            | 26W      | mm_long_velocity_26w  | 1W        |      0.140463 |           0.148812 |                    0.148812 |        0.00843829 |            853 |            0.109791 |              0.0769231 |            0.11103  |                   64 |           46.8333 |          0.141939 |        0.143657  |              0.00541405 |             0.0119771  | True                    |             93.4167 |                100 |                       65 |       80.575  | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 4W       | mm_short_velocity_4w  | 2W        |     -0.272119 |          -0.307743 |                    0.307743 |       -0.0274086  |            875 |            0.124492 |              0.0833333 |            0.142832 |                   78 |           95.5    |         -0.417411 |       -0.166317  |             -0.0338571  |            -0.0181653  | True                    |             53.5    |                100 |                       85 |       78.775  | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| long            | 12W      | mm_long_velocity_12w  | 2W        |      0.216601 |           0.254098 |                    0.254098 |        0.0213503  |            867 |            0.111746 |              0.0705128 |            0.124309 |                   76 |           67.1667 |          0.238416 |        0.267362  |              0.0144699  |             0.0207143  | True                    |             67.25   |                100 |                       90 |       77.6917 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 8W       | mm_short_velocity_8w  | 4W        |     -0.2606   |          -0.285648 |                    0.285648 |       -0.0398095  |            871 |            0.123999 |              0.0811209 |            0.130666 |                   82 |           87.8333 |         -0.379557 |       -0.155075  |             -0.0488568  |            -0.0139471  | True                    |             51.4167 |                100 |                       95 |       77.025  | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 4W       | mm_long_velocity_4w   | 1W        |      0.218482 |           0.260892 |                    0.260892 |        0.0153722  |            875 |            0.111336 |              0.0734635 |            0.123718 |                   73 |           60.5    |          0.258117 |        0.262368  |              0.016024   |             0.0169725  | True                    |             70.3333 |                100 |                       85 |       76.7583 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| short           | 2W       | mm_short_velocity_2w  | 1W        |     -0.220653 |          -0.275086 |                    0.275086 |       -0.0164399  |            877 |            0.116266 |              0.074056  |            0.132226 |                   78 |           78.8333 |         -0.336663 |       -0.198164  |             -0.0179628  |            -0.00896057 | True                    |             65.9167 |                100 |                       55 |       76.575  | True          | short-term window; higher noise risk; train/test direction is consistent; historical structure research only |
| net             | 12W      | mm_net_velocity_12w   | 1W        |      0.116804 |           0.156826 |                    0.156826 |        0.00988245 |            836 |            0.102797 |              0.0705128 |            0.106206 |                   50 |           22.1667 |          0.127902 |        0.180498  |              0.00341581 |             0.0133793  | True                    |             91.1667 |                100 |                       90 |       76.0083 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| long            | 8W       | mm_long_velocity_8w   | 1W        |      0.181459 |           0.222101 |                    0.222101 |        0.0109651  |            871 |            0.105083 |              0.0641026 |            0.115895 |                   58 |           42.6667 |          0.197534 |        0.249637  |              0.0116333  |             0.0130415  | True                    |             76.4167 |                100 |                       95 |       75.7333 | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 26W      | mm_long_velocity_26w  | 2W        |      0.226692 |           0.22159  |                    0.22159  |        0.0163424  |            853 |            0.109791 |              0.0769231 |            0.11103  |                   64 |           46.8333 |          0.230446 |        0.201209  |              0.0174786  |             0.0166181  | True                    |             75.1667 |                100 |                       65 |       73.275  | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 12W      | mm_short_velocity_12w | 4W        |     -0.275784 |          -0.314155 |                    0.314155 |       -0.0395551  |            867 |            0.122645 |              0.0833333 |            0.131957 |                   78 |           84.1667 |         -0.386066 |       -0.216239  |             -0.0447451  |            -0.0269183  | True                    |             44.4167 |                100 |                       90 |       72.8083 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |

## Method Notes

- Information Score: rank correlation strength plus high-low spread strength.
- Stability Score: lower weekly velocity changes, lower volatility, and fewer >30 percentile-point jumps score higher.
- Train/Test Score: same sign rank correlation across 2009-2018 and 2019-latest scores higher.
- Interpretability Score: 4W/8W/12W score higher; 2W gets a noise penalty; 26W gets a slow-response penalty.
- Historical structure research only. Not a trading signal. Not financial advice.