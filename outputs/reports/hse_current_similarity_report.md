# GHPR v0.3 Historical Similarity Engine

Historical Statistics / Research Reference.

This engine compares the latest GHPR weekly state with past weekly states. It does not connect to TradeDock, does not place orders, and does not produce trading instructions.

Hard scope limits: no TradeDock connection, no automated order placement, no trading recommendations, no Options / OGR / MMP inputs, no AI / ML, and no optimized weights.

Version 0.3 similarity score uses only MM Percentile, Producer Percentile, and OI Percentile. Future candidates include MM Z-score, Producer Z-score, OI Z-score, Options, Max Pain, OGR, and MMP.

## Current State

- Latest date: `2026-12-01`
- Latest gold_close: `3,627.70`
- Master rows: `901`
- Historical candidates after recent-row exclusion: `849`
- Complete feature candidates: `798`
- Dropped incomplete candidates: `51`
- Excluded latest rows: `52`

## Similarity Method

Version 0.3 uses a simple percentile-distance score. It does not use AI, machine learning, parameter fitting, or optimized weights.

Distance uses only three fields: `mm_net_percentile_156w`, `producer_net_percentile_156w`, and `oi_percentile_156w`.

`distance = abs(current_mm - historical_mm) + abs(current_producer - historical_producer) + abs(current_oi - historical_oi)`

`normalized_distance = distance / 300 * 100`

`similarity_score = 100 - normalized_distance`

The engine converts dataset percentiles to 0-100 percentile points before scoring. Higher score means a closer historical match.

## Current Feature Vector

| date       | feature                      | current_value   | candidate_mean   | candidate_std   |
|:-----------|:-----------------------------|:----------------|:-----------------|:----------------|
| 2026-12-01 | mm_net_percentile_156w       | 9.62%           | 45.19%           | 32.55%          |
| 2026-12-01 | producer_net_percentile_156w | 100.00%         | 56.16%           | 31.38%          |
| 2026-12-01 | oi_percentile_156w           | 2.56%           | 47.44%           | 31.19%          |

## Top Historical Matches

|   rank | date       |   gold_close |   similarity_score |   distance |   normalized_distance | mm_net_percentile_156w   | producer_net_percentile_156w   | oi_percentile_156w   | gold_return_1w   | gold_return_2w   | gold_return_4w   | gold_return_8w   | forward_return_1w   | forward_return_2w   | forward_return_4w   | forward_return_8w   |
|-------:|:-----------|-------------:|-------------------:|-----------:|----------------------:|:-------------------------|:-------------------------------|:---------------------|:-----------------|:-----------------|:-----------------|:-----------------|:--------------------|:--------------------|:--------------------|:--------------------|
|      1 | 2013-08-20 |       1373.1 |            99.359  |     1.9231 |                0.641  | 9.62%                    | 98.08%                         | 2.56%                | 3.93%            | 7.01%            | 2.85%            | 7.71%            | 3.46%               | 2.83%               | -4.63%              | -7.29%              |
|      2 | 2013-06-11 |       1377   |            99.1453 |     2.5641 |                0.8547 | 8.97%                    | 99.36%                         | 1.28%                | -1.44%           | -0.15%           | -3.35%           | -0.71%           | -0.76%              | -7.42%              | -9.52%              | -6.81%              |
|      3 | 2013-06-04 |       1397.1 |            98.7179 |     3.8462 |                1.2821 | 8.33%                    | 99.36%                         | 0.64%                | 1.31%            | 1.40%            | -3.58%           | -11.92%          | -1.44%              | -2.18%              | -10.99%             | -5.23%              |
|      4 | 2013-07-30 |       1324   |            98.7179 |     3.8462 |                1.2821 | 10.90%                   | 100.00%                        | 5.13%                | -0.83%           | 2.57%            | 6.47%            | -5.23%           | -3.08%              | -0.21%              | 7.30%               | -0.60%              |
|      5 | 2023-08-22 |       1926   |            98.5043 |     4.4872 |                1.4957 | 8.97%                    | 97.44%                         | 3.85%                | -0.48%           | -1.73%           | -1.92%           | 0.11%            | 2.03%               | 1.38%               | 1.44%               | 0.50%               |
|      6 | 2022-08-16 |       1789.7 |            98.0769 |     5.7692 |                1.9231 | 6.41%                    | 97.44%                         | 2.56%                | -1.25%           | 0.00%            | 4.62%            | -2.67%           | -1.59%              | -2.98%              | -4.04%              | -5.79%              |
|      7 | 2013-04-16 |       1386.8 |            97.8632 |     6.4103 |                2.1368 | 7.69%                    | 100.00%                        | 7.05%                | -12.57%          | -11.95%          | -13.93%          | -13.52%          | 1.57%               | 6.16%               | 2.73%               | -0.71%              |
|      8 | 2022-08-09 |       1812.3 |            97.8632 |     6.4103 |                2.1368 | 7.05%                    | 97.44%                         | 1.28%                | 1.26%            | 5.51%            | 5.07%            | -0.07%           | -1.25%              | -2.82%              | -5.48%              | -4.51%              |
|      9 | 2022-10-11 |       1686   |            97.4359 |     7.6923 |                2.5641 | 5.77%                    | 98.08%                         | 0.64%                | -2.57%           | 3.04%            | -1.83%           | -5.79%           | -1.79%              | -1.66%              | 1.78%               | 5.72%               |
|     10 | 2013-08-13 |       1321.2 |            97.2222 |     8.3333 |                2.7778 | 3.85%                    | 98.72%                         | 3.85%                | 2.96%            | -0.21%           | 2.36%            | -3.32%           | 3.93%               | 7.52%               | 3.25%               | 0.23%               |
|     11 | 2013-09-17 |       1309.5 |            97.2222 |     8.3333 |                2.7778 | 14.74%                   | 98.08%                         | 3.85%                | -4.00%           | -7.26%           | -4.63%           | -1.92%           | 0.50%               | -1.79%              | -2.79%              | -2.93%              |
|     12 | 2022-10-04 |       1730.5 |            97.2222 |     8.3333 |                2.7778 | 4.49%                    | 98.72%                         | 0.64%                | 5.76%            | 3.55%            | 1.03%            | -4.51%           | -2.57%              | -4.32%              | -4.67%              | 1.03%               |
|     13 | 2013-06-18 |       1366.6 |            97.0085 |     8.9744 |                2.9915 | 1.28%                    | 100.00%                        | 1.92%                | -0.76%           | -2.18%           | -0.81%           | -2.98%           | -6.72%              | -9.00%              | -5.55%              | -3.32%              |
|     14 | 2013-10-15 |       1273   |            97.0085 |     8.9744 |                2.9915 | 13.46%                   | 96.79%                         | 4.49%                | -3.87%           | -1.01%           | -2.79%           | -7.29%           | 5.46%               | 5.67%               | -0.15%              | -0.83%              |
|     15 | 2022-08-23 |       1761.2 |            97.0085 |     8.9744 |                2.9915 | 3.85%                    | 97.44%                         | 3.21%                | -1.59%           | -2.82%           | 2.53%            | -3.29%           | -1.41%              | -2.74%              | -5.12%              | -5.98%              |
|     16 | 2022-08-02 |       1789.7 |            96.7949 |     9.6154 |                3.2051 | 2.56%                    | 98.08%                         | 1.92%                | 4.19%            | 4.62%            | 1.46%            | -3.37%           | 1.26%               | 0.00%               | -2.98%              | -8.58%              |
|     17 | 2022-09-27 |       1636.2 |            96.7949 |     9.6154 |                3.2051 | 0.64%                    | 100.00%                        | 3.21%                | -2.09%           | -4.73%           | -5.77%           | -8.58%           | 5.76%               | 3.04%               | 1.33%               | 6.34%               |
|     18 | 2022-10-18 |       1655.8 |            96.7949 |     9.6154 |                3.2051 | 1.92%                    | 99.36%                         | 1.28%                | -1.79%           | -4.32%           | -0.92%           | -5.98%           | 0.13%               | -0.37%              | 7.31%               | 10.25%              |
|     19 | 2013-05-28 |       1379.1 |            96.5812 |    10.2564 |                3.4188 | 4.49%                    | 98.08%                         | 5.77%                | 0.09%            | -3.20%           | -6.32%           | -12.44%          | 1.31%               | -0.15%              | -7.56%              | -3.19%              |
|     20 | 2013-06-25 |       1274.8 |            96.5812 |    10.2564 |                3.4188 | 0.64%                    | 100.00%                        | 3.85%                | -6.72%           | -7.42%           | -7.56%           | -13.41%          | -2.45%              | -2.27%              | 4.73%               | 7.71%               |

## Similar Case Forward Return Summary

| horizon   |   similar_case_count | avg_forward_return   | median_forward_return   | win_rate   | worst_forward_return   | best_forward_return   |
|:----------|---------------------:|:---------------------|:------------------------|:-----------|:-----------------------|:----------------------|
| 1W        |                   20 | 0.12%                | -0.31%                  | 50.00%     | -6.72%                 | 5.76%                 |
| 2W        |                   20 | -0.57%               | -1.01%                  | 30.00%     | -9.00%                 | 7.52%                 |
| 4W        |                   20 | -1.68%               | -2.89%                  | 40.00%     | -10.99%                | 7.31%                 |
| 8W        |                   20 | -1.20%               | -1.88%                  | 35.00%     | -8.58%                 | 10.25%                |

## Output Files

- `outputs\reports\hse_current_similarity.csv`
- `outputs\reports\hse_current_feature_vector.csv`
- `outputs\reports\hse_current_similarity_summary.csv`
- `outputs\reports\historical_similarity_report.csv`
- `outputs\reports\historical_similarity_stats.csv`
- `outputs\reports\historical_similarity_summary.md`
- `outputs\charts\historical_similarity_cases.png`
