# GHPR v0.3 Historical Similarity Engine

Historical Statistics / Research Reference.

This engine compares the latest GHPR weekly state with past weekly states. It does not connect to TradeDock, does not place orders, and does not produce trading instructions.

Hard scope limits: no TradeDock connection, no automated order placement, no trading recommendations, no Options / OGR / MMP inputs, no AI / ML, and no optimized weights.

Version 0.3 similarity score uses only MM Percentile, Producer Percentile, and OI Percentile. Future candidates include MM Z-score, Producer Z-score, OI Z-score, Options, Max Pain, OGR, and MMP.

## Current State

- Latest date: `2026-11-17`
- Latest gold_close: `3,864.20`
- Master rows: `899`
- Historical candidates after recent-row exclusion: `847`
- Complete feature candidates: `796`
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
| 2026-11-17 | mm_net_percentile_156w       | 20.51%          | 45.18%           | 32.59%          |
| 2026-11-17 | producer_net_percentile_156w | 100.00%         | 56.20%           | 31.41%          |
| 2026-11-17 | oi_percentile_156w           | 21.15%          | 47.54%           | 31.16%          |

## Top Historical Matches

|   rank | date       |   gold_close |   similarity_score |   distance |   normalized_distance | mm_net_percentile_156w   | producer_net_percentile_156w   | oi_percentile_156w   | gold_return_1w   | gold_return_2w   | gold_return_4w   | gold_return_8w   | forward_return_1w   | forward_return_2w   | forward_return_4w   | forward_return_8w   |
|-------:|:-----------|-------------:|-------------------:|-----------:|----------------------:|:-------------------------|:-------------------------------|:---------------------|:-----------------|:-----------------|:-----------------|:-----------------|:--------------------|:--------------------|:--------------------|:--------------------|
|      1 | 2021-08-10 |       1731.7 |            95.7265 |    12.8205 |                4.2735 | 21.79%                   | 91.67%                         | 24.36%               | -4.54%           | -3.78%           | -4.32%           | -6.72%           | 3.24%               | 4.43%               | 3.86%               | 1.69%               |
|      2 | 2011-02-15 |       1373.6 |            95.6349 |    13.0952 |                4.3651 | 15.58%                   | 97.40%                         | 15.58%               | 0.75%            | 2.54%            | 0.40%            | -1.05%           | 1.96%               | 4.16%               | 1.38%               | 5.77%               |
|      3 | 2019-05-07 |       1283.5 |            95.5128 |    13.4615 |                4.4872 | 18.59%                   | 90.38%                         | 23.08%               | 0.05%            | 1.12%            | -1.53%           | -0.99%           | 0.87%               | -0.90%              | 3.11%               | 9.44%               |
|      4 | 2021-10-05 |       1760.9 |            95.5128 |    13.4615 |                4.4872 | 26.92%                   | 97.44%                         | 25.64%               | 1.35%            | -0.97%           | -2.09%           | 1.69%            | -0.09%              | 0.55%               | 1.62%               | 0.72%               |
|      5 | 2022-06-07 |       1852.1 |            95.0855 |    14.7436 |                4.9145 | 10.90%                   | 95.51%                         | 21.79%               | 0.51%            | -0.71%           | 0.60%            | -6.27%           | -2.08%              | -0.72%              | -4.76%              | -3.37%              |
|      6 | 2023-08-29 |       1965.1 |            95.0855 |    14.7436 |                4.9145 | 22.44%                   | 94.87%                         | 13.46%               | 2.03%            | 1.55%            | -0.69%           | 1.85%            | -0.64%              | -1.53%              | -2.31%              | 1.07%               |
|      7 | 2023-09-12 |       1935.1 |            94.6581 |    16.0256 |                5.3419 | 17.95%                   | 93.59%                         | 14.10%               | -0.90%           | -1.53%           | -0.01%           | -2.31%           | 0.96%               | -0.79%              | -3.09%              | 1.98%               |
|      8 | 2019-04-23 |       1269.3 |            94.4444 |    16.6667 |                5.5556 | 12.82%                   | 99.36%                         | 12.82%               | -0.26%           | -2.62%           | -3.42%           | -4.21%           | 1.06%               | 1.12%               | 0.21%               | 6.09%               |
|      9 | 2021-09-28 |       1737.5 |            94.2308 |    17.3077 |                5.7692 | 15.38%                   | 98.08%                         | 31.41%               | -2.29%           | -3.85%           | -4.43%           | -4.22%           | 1.35%               | 1.25%               | 3.22%               | 2.66%               |
|     10 | 2021-10-12 |       1759.3 |            94.0171 |    17.9487 |                5.9829 | 28.21%                   | 94.23%                         | 25.64%               | -0.09%           | 1.25%            | -2.65%           | -1.59%           | 0.64%               | 1.94%               | 4.06%               | 1.44%               |
|     11 | 2011-07-05 |       1512.3 |            93.6712 |    18.9863 |                6.3288 | 19.59%                   | 86.60%                         | 16.49%               | 0.84%            | -2.18%           | -2.01%           | -0.28%           | 3.28%               | 5.86%               | 8.57%               | 20.79%              |
|     12 | 2012-12-31 |       1674.8 |            93.5897 |    19.2308 |                6.4103 | 10.90%                   | 91.67%                         | 19.87%               | 0.98%            | 0.32%            | -1.16%           | -2.29%           | -0.79%              | 0.51%               | -0.84%              | -3.56%              |
|     13 | 2019-04-02 |       1290   |            93.5897 |    19.2308 |                6.4103 | 21.15%                   | 89.74%                         | 12.82%               | -1.85%           | -1.15%           | 0.62%            | -1.84%           | 1.05%               | -1.35%              | -0.56%              | -1.05%              |
|     14 | 2021-09-21 |       1778.2 |            93.5897 |    19.2308 |                6.4103 | 23.72%                   | 95.51%                         | 32.69%               | -1.60%           | -1.13%           | -1.68%           | -1.20%           | -2.29%              | -0.97%              | -0.43%              | 4.27%               |
|     15 | 2021-10-19 |       1770.5 |            93.3761 |    19.8718 |                6.6239 | 26.92%                   | 92.95%                         | 27.56%               | 0.64%            | 0.55%            | -0.43%           | -2.10%           | 1.29%               | 1.07%               | 4.72%               | 0.10%               |
|     16 | 2014-01-21 |       1242.3 |            93.1624 |    20.5128 |                6.8376 | 7.05%                    | 96.15%                         | 24.36%               | -0.23%           | 1.05%            | 3.09%            | 0.07%            | 0.70%               | 0.76%               | 6.63%               | 9.39%               |
|     17 | 2019-04-09 |       1303.5 |            93.1624 |    20.5128 |                6.8376 | 26.92%                   | 89.10%                         | 17.95%               | 1.05%            | -0.82%           | 0.56%            | -0.44%           | -2.37%              | -2.62%              | -1.53%              | 1.53%               |
|     18 | 2013-01-29 |       1660.7 |            92.9487 |    21.1538 |                7.0513 | 3.85%                    | 95.51%                         | 21.15%               | -1.90%           | -1.35%           | -0.84%           | -1.99%           | 0.70%               | -0.72%              | -2.74%              | -3.91%              |
|     19 | 2013-04-30 |       1472.2 |            92.735  |    21.7949 |                7.265  | 4.49%                    | 100.00%                        | 15.38%               | 4.52%            | 6.16%            | -6.53%           | -6.50%           | -1.58%              | -3.23%              | -6.32%              | -13.41%             |
|     20 | 2019-04-16 |       1272.6 |            92.735  |    21.7949 |                7.265  | 13.46%                   | 92.95%                         | 13.46%               | -2.37%           | -1.35%           | -2.48%           | -5.04%           | -0.26%              | 0.80%               | 1.74%               | 4.23%               |

## Similar Case Forward Return Summary

| horizon   |   similar_case_count | avg_forward_return   | median_forward_return   | win_rate   | worst_forward_return   | best_forward_return   |
|:----------|---------------------:|:---------------------|:------------------------|:-----------|:-----------------------|:----------------------|
| 1W        |                   20 | 0.35%                | 0.70%                   | 60.00%     | -2.37%                 | 3.28%                 |
| 2W        |                   20 | 0.48%                | 0.53%                   | 55.00%     | -3.23%                 | 5.86%                 |
| 4W        |                   20 | 0.83%                | 0.80%                   | 55.00%     | -6.32%                 | 8.57%                 |
| 8W        |                   20 | 2.29%                | 1.61%                   | 75.00%     | -13.41%                | 20.79%                |

## Output Files

- `outputs\reports\hse_current_similarity.csv`
- `outputs\reports\hse_current_feature_vector.csv`
- `outputs\reports\hse_current_similarity_summary.csv`
- `outputs\reports\historical_similarity_report.csv`
- `outputs\reports\historical_similarity_stats.csv`
- `outputs\reports\historical_similarity_summary.md`
- `outputs\charts\historical_similarity_cases.png`
