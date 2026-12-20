# GHPR v0.6.2 MM Velocity Window Discovery

Historical structure research only. Not a trading signal. Not financial advice.

## Executive Summary

- Data period: `2009-09-01` to `2026-12-16`.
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
| long            | 2W       |           61.975  |                 50.875  |              44.5     |                    100 |
| long            | 4W       |           60.95   |                 31.125  |              60       |                    100 |
| long            | 12W      |           59.4417 |                 21.625  |              67.1667  |                    100 |
| long            | 8W       |           50.9667 |                 14.5    |              42.6667  |                    100 |
| net             | 26W      |           51.9417 |                 39.75   |              18.1667  |                    100 |
| net             | 2W       |           51.425  |                 44.7083 |              12.1667  |                    100 |
| net             | 12W      |           51.1917 |                 26.8333 |              25.8333  |                    100 |
| net             | 4W       |           49.8333 |                 25.8333 |              24       |                    100 |
| net             | 8W       |           43.5583 |                 17.75   |               7.83333 |                    100 |
| short           | 2W       |           74.8083 |                 61.5    |              78.8333  |                    100 |
| short           | 4W       |           73.1583 |                 39.4583 |              95.5     |                    100 |
| short           | 8W       |           70.675  |                 35.5417 |              87.8333  |                    100 |
| short           | 12W      |           69.625  |                 36.4583 |              84.1667  |                    100 |
| short           | 26W      |           64.8167 |                 41.4167 |              67       |                    100 |

## Top Scorecard Rows

| feature_group   | window   | feature_name          | horizon   |   correlation |   rank_correlation |   absolute_rank_correlation |   high_low_spread |   sample_count |   weekly_change_avg |   weekly_change_median |   weekly_change_std |   extreme_jump_count |   stability_score |   train_rank_corr |   test_rank_corr |   train_high_low_spread |   test_high_low_spread | direction_consistency   |   information_score |   train_test_score |   interpretability_score |   total_score | recommended   | reason                                                                                                       |
|:----------------|:---------|:----------------------|:----------|--------------:|-------------------:|----------------------------:|------------------:|---------------:|--------------------:|-----------------------:|--------------------:|---------------------:|------------------:|------------------:|-----------------:|------------------------:|-----------------------:|:------------------------|--------------------:|-------------------:|-------------------------:|--------------:|:--------------|:-------------------------------------------------------------------------------------------------------------|
| short           | 12W      | mm_short_velocity_12w | 1W        |     -0.116359 |          -0.139882 |                    0.139882 |       -0.00768403 |            872 |            0.122442 |              0.0833333 |            0.1317   |                   78 |           84.1667 |         -0.157701 |       -0.116261  |             -0.00952048 |            -0.00297745 | True                    |             97.25   |                100 |                       90 |       93.9417 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 8W       | mm_short_velocity_8w  | 1W        |     -0.112304 |          -0.148001 |                    0.148001 |       -0.00982857 |            876 |            0.12362  |              0.0806373 |            0.130472 |                   82 |           87.8333 |         -0.157403 |       -0.127702  |             -0.0086996  |            -0.00963056 | True                    |             91.6667 |                100 |                       95 |       93.125  | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| short           | 4W       | mm_short_velocity_4w  | 1W        |     -0.165889 |          -0.195083 |                    0.195083 |       -0.0114771  |            880 |            0.124228 |              0.0833333 |            0.142529 |                   78 |           95.5    |         -0.255315 |       -0.123378  |             -0.0155619  |            -0.00580325 | True                    |             84.5    |                100 |                       85 |       91.175  | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| short           | 26W      | mm_short_velocity_26w | 1W        |     -0.125732 |          -0.128599 |                    0.128599 |       -0.00731508 |            858 |            0.116488 |              0.0769231 |            0.120316 |                   73 |           67      |         -0.132635 |       -0.110434  |             -0.00639511 |            -0.0093304  | True                    |            100      |                100 |                       65 |       88.25   | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 8W       | mm_short_velocity_8w  | 2W        |     -0.176495 |          -0.207849 |                    0.207849 |       -0.0179637  |            876 |            0.12362  |              0.0806373 |            0.130472 |                   82 |           87.8333 |         -0.250623 |       -0.149169  |             -0.0211944  |            -0.0134546  | True                    |             77.6667 |                100 |                       95 |       87.525  | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 12W      | mm_long_velocity_12w  | 1W        |      0.125408 |           0.159902 |                    0.159902 |        0.00871226 |            872 |            0.111598 |              0.0705128 |            0.124041 |                   76 |           67.1667 |          0.143257 |        0.178374  |              0.00596931 |             0.0114813  | True                    |             90.6667 |                100 |                       90 |       87.0583 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 12W      | mm_short_velocity_12w | 2W        |     -0.176715 |          -0.219665 |                    0.219665 |       -0.0170917  |            872 |            0.122442 |              0.0833333 |            0.1317   |                   78 |           84.1667 |         -0.265731 |       -0.161586  |             -0.019428   |            -0.0135792  | True                    |             73.4167 |                100 |                       90 |       84.4083 | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 2W       | mm_short_velocity_2w  | 8W        |     -0.119021 |          -0.134167 |                    0.134167 |       -0.0280801  |            882 |            0.116363 |              0.0749204 |            0.131919 |                   78 |           78.8333 |         -0.210588 |       -0.0534599 |             -0.0297236  |            -0.0204007  | True                    |             84.9167 |                100 |                       55 |       84.175  | True          | short-term window; higher noise risk; train/test direction is consistent; historical structure research only |
| short           | 4W       | mm_short_velocity_4w  | 8W        |     -0.203056 |          -0.218317 |                    0.218317 |       -0.040213   |            880 |            0.124228 |              0.0833333 |            0.142529 |                   78 |           95.5    |         -0.341137 |       -0.081104  |             -0.0561075  |            -0.0216164  | True                    |             63.8333 |                100 |                       85 |       82.9083 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| long            | 26W      | mm_long_velocity_26w  | 1W        |      0.139315 |           0.146866 |                    0.146866 |        0.00835237 |            858 |            0.109532 |              0.0769231 |            0.110781 |                   64 |           46.8333 |          0.141939 |        0.140429  |              0.00541405 |             0.0119771  | True                    |             94.5    |                100 |                       65 |       81.0083 | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 26W      | mm_short_velocity_26w | 2W        |     -0.195196 |          -0.19562  |                    0.19562  |       -0.0170655  |            858 |            0.116488 |              0.0769231 |            0.120316 |                   73 |           67      |         -0.234339 |       -0.140785  |             -0.0212859  |            -0.0140929  | True                    |             80.5    |                100 |                       65 |       80.45   | False         | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| short           | 4W       | mm_short_velocity_4w  | 2W        |     -0.270057 |          -0.306845 |                    0.306845 |       -0.0273721  |            880 |            0.124228 |              0.0833333 |            0.142529 |                   78 |           95.5    |         -0.417411 |       -0.167976  |             -0.0338571  |            -0.0168714  | True                    |             54.0833 |                100 |                       85 |       79.0083 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| long            | 8W       | mm_long_velocity_8w   | 1W        |      0.179418 |           0.218732 |                    0.218732 |        0.0107043  |            876 |            0.104944 |              0.0641026 |            0.115654 |                   58 |           42.6667 |          0.197534 |        0.241271  |              0.0116333  |             0.0125128  | True                    |             79.6667 |                100 |                       95 |       77.0333 | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 12W      | mm_long_velocity_12w  | 2W        |      0.218072 |           0.254292 |                    0.254292 |        0.0218263  |            872 |            0.111598 |              0.0705128 |            0.124041 |                   76 |           67.1667 |          0.238416 |        0.268031  |              0.0144699  |             0.0213675  | True                    |             65.5833 |                100 |                       90 |       77.025  | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 2W       | mm_short_velocity_2w  | 1W        |     -0.218892 |          -0.269489 |                    0.269489 |       -0.0163895  |            882 |            0.116363 |              0.0749204 |            0.131919 |                   78 |           78.8333 |         -0.336663 |       -0.187295  |             -0.0179628  |            -0.0088415  | True                    |             67      |                100 |                       55 |       77.0083 | True          | short-term window; higher noise risk; train/test direction is consistent; historical structure research only |
| net             | 12W      | mm_net_velocity_12w   | 1W        |      0.117491 |           0.155818 |                    0.155818 |        0.0088739  |            841 |            0.102734 |              0.0705128 |            0.105941 |                   50 |           25.8333 |          0.127902 |        0.178913  |              0.00341581 |             0.0132527  | True                    |             91.1667 |                100 |                       90 |       76.925  | False         | medium swing velocity candidate; train/test direction is consistent; historical structure research only      |
| short           | 8W       | mm_short_velocity_8w  | 4W        |     -0.264642 |          -0.289834 |                    0.289834 |       -0.0394139  |            876 |            0.12362  |              0.0806373 |            0.130472 |                   82 |           87.8333 |         -0.379557 |       -0.168689  |             -0.0488568  |            -0.022241   | True                    |             50.9167 |                100 |                       95 |       76.825  | False         | current swing velocity baseline; train/test direction is consistent; historical structure research only      |
| long            | 4W       | mm_long_velocity_4w   | 1W        |      0.213814 |           0.254581 |                    0.254581 |        0.0150238  |            880 |            0.111016 |              0.0705128 |            0.123562 |                   73 |           60      |          0.258117 |        0.24779   |              0.016024   |             0.017151   | True                    |             70.3333 |                100 |                       85 |       76.6333 | False         | short-term velocity candidate; train/test direction is consistent; historical structure research only        |
| net             | 26W      | mm_net_velocity_26w   | 1W        |      0.137267 |           0.142798 |                    0.142798 |        0.0101465  |            827 |            0.102668 |              0.0705128 |            0.100526 |                   47 |           18.1667 |          0.134141 |        0.1401    |              0.0076014  |             0.01308    | True                    |             93.25   |                100 |                       65 |       73.3417 | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |
| long            | 26W      | mm_long_velocity_26w  | 2W        |      0.225696 |           0.221915 |                    0.221915 |        0.0163005  |            858 |            0.109532 |              0.0769231 |            0.110781 |                   64 |           46.8333 |          0.230446 |        0.202606  |              0.0174786  |             0.0166181  | True                    |             74.0833 |                100 |                       65 |       72.8417 | True          | medium-term window; slower response; train/test direction is consistent; historical structure research only  |

## Method Notes

- Information Score: rank correlation strength plus high-low spread strength.
- Stability Score: lower weekly velocity changes, lower volatility, and fewer >30 percentile-point jumps score higher.
- Train/Test Score: same sign rank correlation across 2009-2018 and 2019-latest scores higher.
- Interpretability Score: 4W/8W/12W score higher; 2W gets a noise penalty; 26W gets a slow-response penalty.
- Historical structure research only. Not a trading signal. Not financial advice.