# GHPR v0.6 MM Long / Short Structure Lifecycle Research

Historical structure research only. Not a trading signal. Not financial advice.

## Executive Summary

- Data period: `2009-09-01` to `2026-12-16`.
- Latest date: `2026-12-16`.
- Latest MM Long / Short / Net: `131,231` / `24,321` / `106,910`.
- Latest MM Long / Short / Net percentile: `25.64%` / `32.69%` / `26.92%`.
- Latest Long / Short / Net velocity 8W: `16.67%` / `17.31%` / `2.56%`.
- Latest structure state: `MM_STRUCTURE_LOW_PARTICIPATION`.
- Latest contribution state: `MIXED_LONG_AND_SHORT_UP`.
- Structure state note: MM_STRUCTURE_CROWDED_LONG has the largest absolute 8W median following return (4.49%) in this sample.
- Contribution note: LONG_BUILDING has the largest absolute 8W median following return (5.33%) in this sample.

## Required Research Questions

### 1. Why is MM Net alone incomplete?

MM Net equals MM Long minus MM Short. A rising net position can come from new long exposure, short reduction, or both. A falling net position can come from long liquidation, short building, or both. The structure layer separates those paths.

### 2. What do MM Long / Short / Net each represent?

MM Long describes long-side exposure, MM Short describes short-side exposure, and MM Net summarizes their difference. The three series can move together or diverge, so Net should be read with its component structure.

### 3. When Net rises, is it driven by Long building or Short covering?

Latest 8W changes: Long `8,723`, Short `7,375`, Net `1,348`. Latest contribution label is `MIXED_LONG_AND_SHORT_UP`.

### 4. When Net falls, is it driven by Long liquidation or Short building?

The contribution analysis table separates long-side reduction from short-side increase. This distinction matters because both can produce lower Net while describing different participation behavior.

### 5. Which has more information: Long Velocity, Short Velocity, or Net Velocity?

- Long: mm_long_velocity_4w vs 4W at lag 0W has rank correlation 0.561.
- Short: mm_short_velocity_4w vs 4W at lag 0W has rank correlation -0.426.
- Net: mm_net_velocity_4w vs 4W at lag 0W has rank correlation 0.568.

### 6. Does Long lead Gold?

mm_long_velocity_4w vs 4W at lag 0W has rank correlation 0.561.

### 7. Does Short lead Gold?

mm_short_velocity_4w vs 4W at lag 0W has rank correlation -0.426.

### 8. Is Net mainly a Long or Short outcome?

Net is a component outcome. The current 8W reconciliation confirms `mm_net_change_8w = mm_long_change_8w - mm_short_change_8w`, with any residual shown in `mm_net_change_8w_reconciliation_error`.

### 9. What is the current MM Structure State?

The current MM Structure State is `MM_STRUCTURE_LOW_PARTICIPATION`. This is a historical structure label, not a market instruction.

### 10. What do the current structure fields mean?

- MM Long Percentile: `25.64%`.
- MM Short Percentile: `32.69%`.
- MM Net Percentile: `26.92%`.
- Long Velocity 8W: `16.67%`.
- Short Velocity 8W: `17.31%`.
- Net Velocity 8W: `2.56%`.

### 11. Should GHPR Dashboard v0.6 add Long / Short / Net structure?

Yes, as a research layer. It improves explainability of the existing MM Net signal by showing whether long-side or short-side positioning is driving the structure.

### 12. Should Producer / OI lifecycle be added next?

Potentially, but this v0.6 module intentionally stays MM-only. Producer and OI lifecycle research should be separate modules so their definitions do not blur the MM structure study.

### 13. Current research conclusion

MM structure adds useful decomposition around MM Net. The dashboard should display it as historical structure research, with the existing MM Net percentile preserved as the current core positioning reference.

## MM Structure State Analysis

| mm_structure_state                |   count |   avg_forward_return_1w |   median_forward_return_1w |   win_rate_1w |   avg_forward_return_2w |   median_forward_return_2w |   win_rate_2w |   avg_forward_return_4w |   median_forward_return_4w |   win_rate_4w |   avg_forward_return_8w |   median_forward_return_8w |   win_rate_8w |   best_return_8w |   worst_return_8w |
|:----------------------------------|--------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|-----------------:|------------------:|
| MM_STRUCTURE_ACCUMULATION         |     187 |             0.00483206  |                 0.00581463 |      0.636364 |             0.0117224   |                 0.0124645  |      0.68984  |              0.0220352  |                 0.0258927  |      0.737968 |              0.0394784  |                 0.0378672  |      0.850267 |        0.142329  |        -0.135196  |
| MM_STRUCTURE_SHORT_COVERING_RALLY |      54 |             0.000424144 |                 0.00244548 |      0.592593 |             2.68613e-05 |                -0.00179082 |      0.481481 |             -0.00701579 |                -0.00887337 |      0.407407 |             -0.00623099 |                -0.00400469 |      0.37037  |        0.0816615 |        -0.119216  |
| MM_STRUCTURE_LONG_LIQUIDATION     |     293 |            -0.00265262  |                -0.00356619 |      0.433447 |            -0.00620571  |                -0.00689225 |      0.392491 |             -0.0100147  |                -0.0114929  |      0.341297 |             -0.0150194  |                -0.0230715  |      0.290102 |        0.239587  |        -0.141753  |
| MM_STRUCTURE_SHORT_BUILDING       |      39 |            -0.00367702  |                -0.00146849 |      0.410256 |            -0.00524069  |                -0.00385505 |      0.333333 |             -0.0102687  |                -0.0189264  |      0.282051 |             -0.0211194  |                -0.0255492  |      0.179487 |        0.120818  |        -0.136609  |
| MM_STRUCTURE_CROWDED_LONG         |     156 |             0.00546397  |                 0.00772644 |      0.615385 |             0.0118098   |                 0.0132346  |      0.660256 |              0.0257963  |                 0.0243997  |      0.788462 |              0.0467741  |                 0.044928   |      0.820513 |        0.18041   |        -0.0721955 |
| MM_STRUCTURE_LOW_PARTICIPATION    |      69 |            -0.00291241  |                -0.00216723 |      0.478261 |            -0.00629839  |                -0.00558041 |      0.449275 |             -0.0101469  |                -0.0135731  |      0.376812 |             -0.00633943 |                -0.0185736  |      0.405797 |        0.207895  |        -0.14781   |
| MM_STRUCTURE_NEUTRAL              |     106 |             0.00879391  |                 0.00956677 |      0.733333 |             0.0146332   |                 0.0173229  |      0.692308 |              0.0237176  |                 0.0292887  |      0.735294 |              0.0370013  |                 0.0292694  |      0.653061 |        0.239115  |        -0.1255    |

## MM Structure Contribution Analysis

| mm_structure_contribution_state   |   count |   avg_forward_return_1w |   median_forward_return_1w |   win_rate_1w |   avg_forward_return_2w |   median_forward_return_2w |   win_rate_2w |   avg_forward_return_4w |   median_forward_return_4w |   win_rate_4w |   avg_forward_return_8w |   median_forward_return_8w |   win_rate_8w |   best_return_8w |   worst_return_8w |
|:----------------------------------|--------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|------------------------:|---------------------------:|--------------:|-----------------:|------------------:|
| LONG_BUILDING                     |     191 |              0.00689527 |                 0.00800128 |      0.628272 |             0.0152881   |                 0.0171047  |      0.675393 |              0.0296555  |                 0.0318246  |      0.801047 |              0.0526927  |                0.0532884   |      0.921466 |         0.207895 |         -0.135196 |
| SHORT_COVERING                    |      99 |              0.00374932 |                 0.00654504 |      0.686869 |             0.00932083  |                 0.0103795  |      0.737374 |              0.0176909  |                 0.0218626  |      0.686869 |              0.0348306  |                0.0338164   |      0.777778 |         0.142329 |         -0.116224 |
| LONG_LIQUIDATION                  |     214 |             -0.00382081 |                -0.00409383 |      0.443925 |            -0.00534794  |                -0.00621594 |      0.378505 |             -0.00848894 |                -0.0111124  |      0.350467 |             -0.013077   |               -0.025997    |      0.275701 |         0.239587 |         -0.133908 |
| SHORT_BUILDING                    |     121 |             -0.00396916 |                -0.00490007 |      0.438017 |            -0.0107111   |                -0.00993871 |      0.355372 |             -0.0199548  |                -0.0198937  |      0.289256 |             -0.0286142  |               -0.0336915   |      0.214876 |         0.152911 |         -0.14781  |
| MIXED_LONG_AND_SHORT_UP           |     140 |              0.00631151 |                 0.00570214 |      0.628571 |             0.0109696   |                 0.0137941  |      0.614286 |              0.0217759  |                 0.0243642  |      0.692857 |              0.029864   |                0.0249617   |      0.635714 |         0.239115 |         -0.136609 |
| MIXED_LONG_AND_SHORT_DOWN         |     131 |              0.00153915 |                 0.00208689 |      0.541985 |            -6.78328e-05 |                 0.00224127 |      0.549618 |             -0.00202867 |                -0.00363299 |      0.480916 |              0.00667488 |               -0.000661677 |      0.48855  |         0.197196 |         -0.119216 |
| NEUTRAL_STRUCTURE                 |       8 |              0.0150236  |                 0.00915424 |      0.714286 |             0.0285532   |                 0.0212724  |      0.833333 |              0.0457257  |                 0.0418876  |      1        |            nan          |              nan           |    nan        |       nan        |        nan        |

## Strongest Lead-Lag Rows

| mm_feature           | gold_horizon   |   lag_weeks |   correlation |   rank_correlation |   sample_count | interpretation                          |   abs_rank_correlation |
|:---------------------|:---------------|------------:|--------------:|-------------------:|---------------:|:----------------------------------------|-----------------------:|
| mm_net_velocity_4w   | 4W             |           0 |      0.48317  |           0.567524 |            849 | same_week_positive_historical_alignment |               0.567524 |
| mm_long_velocity_4w  | 4W             |           0 |      0.473714 |           0.560861 |            880 | same_week_positive_historical_alignment |               0.560861 |
| mm_long_velocity_8w  | 8W             |           0 |      0.42165  |           0.473047 |            876 | same_week_positive_historical_alignment |               0.473047 |
| mm_net_velocity_8w   | 8W             |           0 |      0.421845 |           0.47008  |            845 | same_week_positive_historical_alignment |               0.47008  |
| mm_long_velocity_12w | 8W             |           0 |      0.380632 |           0.426647 |            872 | same_week_positive_historical_alignment |               0.426647 |
| mm_short_velocity_4w | 4W             |           0 |     -0.400039 |          -0.425589 |            880 | same_week_negative_historical_alignment |               0.425589 |
| mm_long_velocity_4w  | 2W             |           0 |      0.341577 |           0.425185 |            880 | same_week_positive_historical_alignment |               0.425185 |
| mm_long_velocity_8w  | 4W             |           0 |      0.374131 |           0.422273 |            876 | same_week_positive_historical_alignment |               0.422273 |
| mm_net_velocity_4w   | 2W             |           0 |      0.334512 |           0.41847  |            849 | same_week_positive_historical_alignment |               0.41847  |
| mm_net_velocity_12w  | 8W             |           0 |      0.370475 |           0.416926 |            841 | same_week_positive_historical_alignment |               0.416926 |

## Method Notes

- MM Long and MM Short percentiles use prior-only rolling 156-week windows with a 20-observation minimum.
- MM Net percentile uses the existing `mm_net_percentile_156w` from the master weekly dataset.
- Positive lag means the MM feature is shifted earlier against gold following returns.
- All outputs are historical structure research only.