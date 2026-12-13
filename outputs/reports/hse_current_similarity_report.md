# GHPR v0.3 Historical Similarity Engine

Historical Statistics / Research Reference.

This engine compares the latest GHPR weekly state with past weekly states. It does not connect to TradeDock, does not place orders, and does not produce trading instructions.

Hard scope limits: no TradeDock connection, no automated order placement, no trading recommendations, no Options / OGR / MMP inputs, no AI / ML, and no optimized weights.

Version 0.3 similarity score uses only MM Percentile, Producer Percentile, and OI Percentile. Future candidates include MM Z-score, Producer Z-score, OI Z-score, Options, Max Pain, OGR, and MMP.

## Current State

- Latest date: `2026-12-08`
- Latest gold_close: `3,797.10`
- Master rows: `902`
- Historical candidates after recent-row exclusion: `850`
- Complete feature candidates: `799`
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
| 2026-12-08 | mm_net_percentile_156w       | 17.95%          | 45.20%           | 32.53%          |
| 2026-12-08 | producer_net_percentile_156w | 100.00%         | 56.14%           | 31.37%          |
| 2026-12-08 | oi_percentile_156w           | 3.85%           | 47.39%           | 31.20%          |

## Top Historical Matches

|   rank | date       |   gold_close |   similarity_score |   distance |   normalized_distance | mm_net_percentile_156w   | producer_net_percentile_156w   | oi_percentile_156w   | gold_return_1w   | gold_return_2w   | gold_return_4w   | gold_return_8w   | forward_return_1w   | forward_return_2w   | forward_return_4w   | forward_return_8w   |
|-------:|:-----------|-------------:|-------------------:|-----------:|----------------------:|:-------------------------|:-------------------------------|:---------------------|:-----------------|:-----------------|:-----------------|:-----------------|:--------------------|:--------------------|:--------------------|:--------------------|
|      1 | 2013-10-01 |       1286   |            98.7179 |     3.8462 |                1.2821 | 17.95%                   | 98.08%                         | 1.92%                | -2.28%           | -1.79%           | -8.92%           | 0.22%            | 2.97%               | -1.01%              | 4.60%               | -3.47%              |
|      2 | 2013-09-24 |       1316   |            98.5043 |     4.4872 |                1.4957 | 17.95%                   | 96.79%                         | 2.56%                | 0.50%            | -3.53%           | -7.36%           | -0.60%           | -2.28%              | 0.62%               | 2.01%               | -3.24%              |
|      3 | 2013-09-17 |       1309.5 |            98.2906 |     5.1282 |                1.7094 | 14.74%                   | 98.08%                         | 3.85%                | -4.00%           | -7.26%           | -4.63%           | -1.92%           | 0.50%               | -1.79%              | -2.79%              | -2.93%              |
|      4 | 2013-09-10 |       1364.1 |            98.0769 |     5.7692 |                1.9231 | 17.95%                   | 94.87%                         | 3.21%                | -3.39%           | -3.98%           | 3.25%            | 5.68%            | -4.00%              | -3.53%              | -2.93%              | -4.11%              |
|      5 | 2013-07-30 |       1324   |            97.2222 |     8.3333 |                2.7778 | 10.90%                   | 100.00%                        | 5.13%                | -0.83%           | 2.57%            | 6.47%            | -5.23%           | -3.08%              | -0.21%              | 7.30%               | -0.60%              |
|      6 | 2013-10-15 |       1273   |            97.2222 |     8.3333 |                2.7778 | 13.46%                   | 96.79%                         | 4.49%                | -3.87%           | -1.01%           | -2.79%           | -7.29%           | 5.46%               | 5.67%               | -0.15%              | -0.83%              |
|      7 | 2023-08-15 |       1935.2 |            97.2222 |     8.3333 |                2.7778 | 16.03%                   | 95.51%                         | 5.77%                | -1.26%           | -2.20%           | -2.30%           | -0.64%           | -0.48%              | 1.55%               | -0.01%              | -3.10%              |
|      8 | 2013-08-27 |       1420.6 |            96.5812 |    10.2564 |                3.4188 | 20.51%                   | 93.59%                         | 2.56%                | 3.46%            | 7.52%            | 7.30%            | 14.23%           | -0.61%              | -3.98%              | -7.36%              | -5.50%              |
|      9 | 2013-08-20 |       1373.1 |            96.1538 |    11.5385 |                3.8462 | 9.62%                    | 98.08%                         | 2.56%                | 3.93%            | 7.01%            | 2.85%            | 7.71%            | 3.46%               | 2.83%               | -4.63%              | -7.29%              |
|     10 | 2023-02-21 |       1842.5 |            96.1538 |    11.5385 |                3.8462 | 17.31%                   | 91.67%                         | 1.28%                | -1.23%           | -2.24%           | -4.80%           | 1.06%            | -0.31%              | -1.22%              | 5.35%               | 9.62%               |
|     11 | 2023-08-22 |       1926   |            96.1538 |    11.5385 |                3.8462 | 8.97%                    | 97.44%                         | 3.85%                | -0.48%           | -1.73%           | -1.92%           | 0.11%            | 2.03%               | 1.38%               | 1.44%               | 0.50%               |
|     12 | 2013-06-11 |       1377   |            95.9402 |    12.1795 |                4.0598 | 8.97%                    | 99.36%                         | 1.28%                | -1.44%           | -0.15%           | -3.35%           | -0.71%           | -0.76%              | -7.42%              | -9.52%              | -6.81%              |
|     13 | 2014-02-11 |       1290.1 |            95.9402 |    12.1795 |                4.0598 | 21.79%                   | 91.67%                         | 3.85%                | 3.07%            | 3.13%            | 3.61%            | 4.78%            | 2.68%               | 4.10%               | 4.37%               | 1.44%               |
|     14 | 2013-09-03 |       1412   |            95.7265 |    12.8205 |                4.2735 | 22.44%                   | 92.95%                         | 5.13%                | -0.61%           | 2.83%            | 10.04%           | 13.33%           | -3.39%              | -7.26%              | -8.92%              | -4.73%              |
|     15 | 2022-12-13 |       1825.5 |            95.7265 |    12.8205 |                4.2735 | 17.95%                   | 87.82%                         | 3.21%                | 2.42%            | 4.41%            | 2.74%            | 10.25%           | -0.01%              | -0.13%              | 2.79%               | 3.25%               |
|     16 | 2013-04-16 |       1386.8 |            95.5128 |    13.4615 |                4.4872 | 7.69%                    | 100.00%                        | 7.05%                | -12.57%          | -11.95%          | -13.93%          | -13.52%          | 1.57%               | 6.16%               | 2.73%               | -0.71%              |
|     17 | 2013-06-04 |       1397.1 |            95.5128 |    13.4615 |                4.4872 | 8.33%                    | 99.36%                         | 0.64%                | 1.31%            | 1.40%            | -3.58%           | -11.92%          | -1.44%              | -2.18%              | -10.99%             | -5.23%              |
|     18 | 2023-02-14 |       1865.4 |            95.5128 |    13.4615 |                4.4872 | 20.51%                   | 91.67%                         | 1.28%                | -1.03%           | -3.32%           | -2.33%           | 2.19%            | -1.23%              | -1.54%              | 2.44%               | 8.23%               |
|     19 | 2023-02-28 |       1836.7 |            95.5128 |    13.4615 |                4.4872 | 14.10%                   | 91.67%                         | 2.56%                | -0.31%           | -1.54%           | -4.81%           | -0.51%           | -0.91%              | 4.04%               | 7.45%               | 9.14%               |
|     20 | 2014-01-28 |       1251   |            95.2991 |    14.1026 |                4.7009 | 16.67%                   | 89.74%                         | 6.41%                | 0.70%            | 0.47%            | 4.09%            | 2.40%            | 0.06%               | 3.13%               | 7.35%               | 4.83%               |

## Similar Case Forward Return Summary

| horizon   |   similar_case_count | avg_forward_return   | median_forward_return   | win_rate   | worst_forward_return   | best_forward_return   |
|:----------|---------------------:|:---------------------|:------------------------|:-----------|:-----------------------|:----------------------|
| 1W        |                   20 | 0.01%                | -0.40%                  | 40.00%     | -4.00%                 | 5.46%                 |
| 2W        |                   20 | -0.04%               | -0.17%                  | 45.00%     | -7.42%                 | 6.16%                 |
| 4W        |                   20 | 0.03%                | 1.73%                   | 55.00%     | -10.99%                | 7.45%                 |
| 8W        |                   20 | -0.58%               | -1.88%                  | 35.00%     | -7.29%                 | 9.62%                 |

## Output Files

- `outputs\reports\hse_current_similarity.csv`
- `outputs\reports\hse_current_feature_vector.csv`
- `outputs\reports\hse_current_similarity_summary.csv`
- `outputs\reports\historical_similarity_report.csv`
- `outputs\reports\historical_similarity_stats.csv`
- `outputs\reports\historical_similarity_summary.md`
- `outputs\charts\historical_similarity_cases.png`
