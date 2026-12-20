# GHPR v0.3 Historical Similarity Engine

Historical Statistics / Research Reference.

This engine compares the latest GHPR weekly state with past weekly states. It does not connect to TradeDock, does not place orders, and does not produce trading instructions.

Hard scope limits: no TradeDock connection, no automated order placement, no trading recommendations, no Options / OGR / MMP inputs, no AI / ML, and no optimized weights.

Version 0.3 similarity score uses only MM Percentile, Producer Percentile, and OI Percentile. Future candidates include MM Z-score, Producer Z-score, OI Z-score, Options, Max Pain, OGR, and MMP.

## Current State

- Latest date: `2026-12-16`
- Latest gold_close: `3,638.80`
- Master rows: `904`
- Historical candidates after recent-row exclusion: `852`
- Complete feature candidates: `801`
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
| 2026-12-16 | mm_net_percentile_156w       | 26.92%          | 45.23%           | 32.50%          |
| 2026-12-16 | producer_net_percentile_156w | 99.36%          | 56.11%           | 31.34%          |
| 2026-12-16 | oi_percentile_156w           | 7.69%           | 47.42%           | 31.17%          |

## Top Historical Matches

|   rank | date       |   gold_close |   similarity_score |   distance |   normalized_distance | mm_net_percentile_156w   | producer_net_percentile_156w   | oi_percentile_156w   | gold_return_1w   | gold_return_2w   | gold_return_4w   | gold_return_8w   | forward_return_1w   | forward_return_2w   | forward_return_4w   | forward_return_8w   |
|-------:|:-----------|-------------:|-------------------:|-----------:|----------------------:|:-------------------------|:-------------------------------|:---------------------|:-----------------|:-----------------|:-----------------|:-----------------|:--------------------|:--------------------|:--------------------|:--------------------|
|      1 | 2023-09-05 |       1952.6 |            95.7265 |    12.8205 |                4.2735 | 29.49%                   | 92.95%                         | 11.54%               | -0.64%           | 1.38%            | -0.37%           | 0.80%            | -0.90%              | 0.06%               | -5.69%              | 2.14%               |
|      2 | 2013-09-03 |       1412   |            95.5128 |    13.4615 |                4.4872 | 22.44%                   | 92.95%                         | 5.13%                | -0.61%           | 2.83%            | 10.04%           | 13.33%           | -3.39%              | -7.26%              | -8.92%              | -4.73%              |
|      3 | 2013-11-05 |       1308   |            95.0855 |    14.7436 |                4.9145 | 28.85%                   | 86.54%                         | 7.69%                | -2.77%           | -2.57%           | -1.22%           | -4.11%           | -2.82%              | -2.65%              | -6.60%              | -8.11%              |
|      4 | 2023-08-29 |       1965.1 |            95.0855 |    14.7436 |                4.9145 | 22.44%                   | 94.87%                         | 13.46%               | 2.03%            | 1.55%            | -0.69%           | 1.85%            | -0.64%              | -1.53%              | -2.31%              | 1.07%               |
|      5 | 2023-09-19 |       1953.7 |            95.0855 |    14.7436 |                4.9145 | 28.85%                   | 90.38%                         | 11.54%               | 0.96%            | 0.06%            | 1.44%            | -0.51%           | -1.74%              | -5.74%              | -0.92%              | 0.66%               |
|      6 | 2013-10-01 |       1286   |            94.6581 |    16.0256 |                5.3419 | 17.95%                   | 98.08%                         | 1.92%                | -2.28%           | -1.79%           | -8.92%           | 0.22%            | 2.97%               | -1.01%              | 4.60%               | -3.47%              |
|      7 | 2013-09-24 |       1316   |            94.4444 |    16.6667 |                5.5556 | 17.95%                   | 96.79%                         | 2.56%                | 0.50%            | -3.53%           | -7.36%           | -0.60%           | -2.28%              | 0.62%               | 2.01%               | -3.24%              |
|      8 | 2013-10-08 |       1324.2 |            94.4444 |    16.6667 |                5.5556 | 23.72%                   | 92.95%                         | 0.64%                | 2.97%            | 0.62%            | -2.93%           | 0.23%            | -3.87%              | 1.38%               | -1.22%              | -7.74%              |
|      9 | 2014-02-11 |       1290.1 |            94.4444 |    16.6667 |                5.5556 | 21.79%                   | 91.67%                         | 3.85%                | 3.07%            | 3.13%            | 3.61%            | 4.78%            | 2.68%               | 4.10%               | 4.37%               | 1.44%               |
|     10 | 2023-02-07 |       1884.8 |            94.4444 |    16.6667 |                5.5556 | 32.69%                   | 91.03%                         | 5.13%                | -2.32%           | -2.61%           | 0.44%            | 3.25%            | -1.03%              | -2.24%              | -3.44%              | 8.14%               |
|     11 | 2023-08-15 |       1935.2 |            94.4444 |    16.6667 |                5.5556 | 16.03%                   | 95.51%                         | 5.77%                | -1.26%           | -2.20%           | -2.30%           | -0.64%           | -0.48%              | 1.55%               | -0.01%              | -3.10%              |
|     12 | 2013-08-27 |       1420.6 |            94.2308 |    17.3077 |                5.7692 | 20.51%                   | 93.59%                         | 2.56%                | 3.46%            | 7.52%            | 7.30%            | 14.23%           | -0.61%              | -3.98%              | -7.36%              | -5.50%              |
|     13 | 2013-09-17 |       1309.5 |            94.2308 |    17.3077 |                5.7692 | 14.74%                   | 98.08%                         | 3.85%                | -4.00%           | -7.26%           | -4.63%           | -1.92%           | 0.50%               | -1.79%              | -2.79%              | -2.93%              |
|     14 | 2013-10-22 |       1342.5 |            94.2308 |    17.3077 |                5.7692 | 21.79%                   | 89.10%                         | 9.62%                | 5.46%            | 1.38%            | 2.01%            | -5.50%           | 0.20%               | -2.57%              | -5.15%              | -8.29%              |
|     15 | 2013-09-10 |       1364.1 |            94.0171 |    17.9487 |                5.9829 | 17.95%                   | 94.87%                         | 3.21%                | -3.39%           | -3.98%           | 3.25%            | 5.68%            | -4.00%              | -3.53%              | -2.93%              | -4.11%              |
|     16 | 2013-10-29 |       1345.2 |            94.0171 |    17.9487 |                5.9829 | 33.33%                   | 87.82%                         | 7.69%                | 0.20%            | 5.67%            | 4.60%            | -4.73%           | -2.77%              | -5.51%              | -7.72%              | -10.41%             |
|     17 | 2013-07-30 |       1324   |            93.5897 |    19.2308 |                6.4103 | 10.90%                   | 100.00%                        | 5.13%                | -0.83%           | 2.57%            | 6.47%            | -5.23%           | -3.08%              | -0.21%              | 7.30%               | -0.60%              |
|     18 | 2013-10-15 |       1273   |            93.5897 |    19.2308 |                6.4103 | 13.46%                   | 96.79%                         | 4.49%                | -3.87%           | -1.01%           | -2.79%           | -7.29%           | 5.46%               | 5.67%               | -0.15%              | -0.83%              |
|     19 | 2019-04-23 |       1269.3 |            93.5897 |    19.2308 |                6.4103 | 12.82%                   | 99.36%                         | 12.82%               | -0.26%           | -2.62%           | -3.42%           | -4.21%           | 1.06%               | 1.12%               | 0.21%               | 6.09%               |
|     20 | 2021-10-05 |       1760.9 |            93.3761 |    19.8718 |                6.6239 | 26.92%                   | 97.44%                         | 25.64%               | 1.35%            | -0.97%           | -2.09%           | 1.69%            | -0.09%              | 0.55%               | 1.62%               | 0.72%               |

## Similar Case Forward Return Summary

| horizon   |   similar_case_count | avg_forward_return   | median_forward_return   | win_rate   | worst_forward_return   | best_forward_return   |
|:----------|---------------------:|:---------------------|:------------------------|:-----------|:-----------------------|:----------------------|
| 1W        |                   20 | -0.74%               | -0.77%                  | 30.00%     | -4.00%                 | 5.46%                 |
| 2W        |                   20 | -1.15%               | -1.27%                  | 40.00%     | -7.26%                 | 5.67%                 |
| 4W        |                   20 | -1.75%               | -1.76%                  | 30.00%     | -8.92%                 | 7.30%                 |
| 8W        |                   20 | -2.14%               | -3.01%                  | 35.00%     | -10.41%                | 8.14%                 |

## Output Files

- `outputs\reports\hse_current_similarity.csv`
- `outputs\reports\hse_current_feature_vector.csv`
- `outputs\reports\hse_current_similarity_summary.csv`
- `outputs\reports\historical_similarity_report.csv`
- `outputs\reports\historical_similarity_stats.csv`
- `outputs\reports\historical_similarity_summary.md`
- `outputs\charts\historical_similarity_cases.png`
