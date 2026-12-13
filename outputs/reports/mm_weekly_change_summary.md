# MM Weekly Change Summary

Historical COT Weekly Change Research only. Not a trading signal. Not financial advice.

## Dataset

- Source: `data/processed/ghpr_master_weekly.csv`
- Output: `data/processed/mm_weekly_change_dataset.csv`
- Data period: `2009-09-01` to `2026-12-08`
- Rows: `902`

## Latest Weekly Change

- Latest date: `2026-12-08`
- Previous date: `2026-12-01`
- MM Long: `124,338`
- MM Short: `25,487`
- MM Net: `98,851`
- Long 1W change: `3,514` (2.91%)
- Short 1W change: `-3,043` (-10.67%)
- Net 1W change: `6,557` (7.10%)
- Weekly structure state: `LONG_BUILDING_SHORT_COVERING`

## Classification Rules

- `LONG_BUILDING_SHORT_COVERING`: long change > 0 and short change < 0.
- `LONG_BUILDING_SHORT_BUILDING`: long change > 0 and short change > 0.
- `LONG_LIQUIDATION_SHORT_COVERING`: long change < 0 and short change < 0.
- `LONG_LIQUIDATION_SHORT_BUILDING`: long change < 0 and short change > 0.
- `NET_UP`: net change > 0 when long/short structure is neutral.
- `NET_DOWN`: net change < 0 when long/short structure is neutral.
- `NEUTRAL`: other cases or insufficient prior-week data.

## State Counts

| State | Count |
| --- | ---: |
| `LONG_LIQUIDATION_SHORT_BUILDING` | 300 |
| `LONG_BUILDING_SHORT_COVERING` | 280 |
| `LONG_BUILDING_SHORT_BUILDING` | 173 |
| `LONG_LIQUIDATION_SHORT_COVERING` | 148 |
| `NEUTRAL` | 1 |

## Interpretation Limit

This layer shows the latest COT report versus the prior report. It is a weekly positioning-change lens, not a forecast and not an execution rule.
