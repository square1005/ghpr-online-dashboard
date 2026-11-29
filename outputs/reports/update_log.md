# GHPR Update Log

- Status: `success`
- Update mode: `full`
- Started UTC: `2026-11-29T00:00:04.548312+00:00`
- Finished UTC: `2026-11-29T00:01:55.189349+00:00`
- Latest dataset date before update: `2026-11-17`
- Latest dataset date after update: `2026-11-17`
- Latest CFTC available date: `2026-11-17`
- Data is current: `true`
- Stale reason: `N/A`
- Runtime note: `Cloud runtime file writes may be ephemeral; commit refreshed outputs to GitHub for durable deployment data.`
- Scope: `Historical statistics / research reference only.`

## Steps

### Build master weekly dataset

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/build_master_dataset.py`
- Exit code: `0`
- Elapsed seconds: `21.31`

#### stdout

```text
Built 899 rows
Output: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\data\processed\ghpr_master_weekly.csv
```

#### stderr

```text
N/A
```

### Run single-factor analysis

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/factor_analysis.py`
- Exit code: `0`
- Elapsed seconds: `21.92`

#### stdout

```text
Built 160 factor bucket rows
CSV: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\single_factor_decile_analysis.csv
Markdown: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\single_factor_decile_analysis.md
Train/Test CSV: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\single_factor_train_test_analysis.csv
Regime CSV: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\single_factor_regime_analysis.csv
```

#### stderr

```text
N/A
```

### Regenerate charts

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/plot_engine.py`
- Exit code: `0`
- Elapsed seconds: `10.30`

#### stdout

```text
Created 6 charts
D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\charts\gold_price_vs_mm_net_percentile.png
D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\charts\gold_price_vs_producer_net_percentile.png
D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\charts\gold_price_vs_total_oi_percentile.png
D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\charts\forward_return_by_mm_percentile_bucket.png
D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\charts\forward_return_by_producer_percentile_bucket.png
D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\charts\forward_return_by_oi_percentile_bucket.png
```

#### stderr

```text
Matplotlib is building the font cache; this may take a moment.
```

### Generate factor research report

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/report_engine.py`
- Exit code: `0`
- Elapsed seconds: `11.26`

#### stdout

```text
Report: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\ghpr_factor_report.md
```

#### stderr

```text
N/A
```

### Run historical similarity engine

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/historical_similarity_engine.py`
- Exit code: `0`
- Elapsed seconds: `3.47`

#### stdout

```text
Wrote D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\hse_current_similarity.csv
Wrote D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\hse_current_similarity_report.md
```

#### stderr

```text
N/A
```

### Run MM lifecycle research

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/mm_lifecycle_research.py`
- Exit code: `0`
- Elapsed seconds: `13.79`

#### stdout

```text
Wrote MM lifecycle dataset: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\data\processed\mm_lifecycle_dataset.csv
Wrote MM lifecycle summary: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\mm_lifecycle_summary.md
Rows: 899
Scope: historical statistics / research reference only
```

#### stderr

```text
N/A
```

### Run MM structure lifecycle research

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/mm_structure_lifecycle_research.py`
- Exit code: `0`
- Elapsed seconds: `10.17`

#### stdout

```text
Wrote MM structure lifecycle dataset: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\data\processed\mm_structure_lifecycle_dataset.csv
Wrote MM structure lifecycle summary: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\mm_structure_lifecycle_summary.md
Rows: 899
Scope: historical structure research only
```

#### stderr

```text
N/A
```

### Run MM velocity window discovery

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/mm_velocity_window_discovery.py`
- Exit code: `0`
- Elapsed seconds: `10.43`

#### stdout

```text
Wrote velocity window dataset: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\data\processed\mm_velocity_window_dataset.csv
Wrote velocity window summary: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\mm_velocity_window_summary.md
Rows: 899
Scope: historical structure research only
```

#### stderr

```text
N/A
```

### Run MM velocity reading layer

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/mm_velocity_reading_layer.py`
- Exit code: `0`
- Elapsed seconds: `1.65`

#### stdout

```text
Wrote velocity reading layer dataset: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\data\processed\mm_velocity_reading_layer.csv
Wrote velocity reading layer report: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\mm_velocity_reading_layer.md
Rows: 899
Latest date: 2026-11-17
Scope: historical structure research only
```

#### stderr

```text
N/A
```

### Run MM weekly change layer

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/mm_weekly_change_layer.py`
- Exit code: `0`
- Elapsed seconds: `1.61`

#### stdout

```text
Wrote weekly change dataset: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\data\processed\mm_weekly_change_dataset.csv
Wrote weekly change summary: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\mm_weekly_change_summary.md
Latest date: 2026-11-17
Scope: Historical COT Weekly Change Research only. Not a trading signal.
```

#### stderr

```text
N/A
```

### Export hub summary

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/export_hub_summary.py`
- Exit code: `0`
- Elapsed seconds: `1.53`

#### stdout

```text
Wrote hub summary: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\ghpr_summary_for_hub.json
Summary date: 2026-11-17
Scope: historical statistics / research reference only
```

#### stderr

```text
N/A
```

### Run data freshness diagnostics

- Command: `C:\Users\Administrator\AppData\Local\Programs\Python\Python314\python.exe src/data_freshness_diagnostics.py --strict`
- Exit code: `0`
- Elapsed seconds: `1.60`

#### stdout

```text
Wrote diagnostics: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\data_freshness_diagnostics.json
Wrote diagnostics: D:\Codex\GHPR_ReadOnly_Diagnosis_20261004\implementation\runtime\runs\20261129T000000Z-f09f20be\stage\outputs\reports\data_freshness_diagnostics.md
Overall freshness status: AWAITING_RELEASE
Expected latest date: 2026-11-17
```

#### stderr

```text
N/A
```
