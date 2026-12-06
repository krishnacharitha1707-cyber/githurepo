# FleetSense Phase 1 - Validation suite (Team 3)

Validates and loads NYC TLC yellow-taxi trip records (2025) into DuckDB. Failing rows go to a quarantine table with a reason code, and every run is logged.

## Run
```
pip install duckdb
python validate_pipeline.py --data-dir data --db fleetsense.duckdb --out-dir output
```
`data/` must contain `yellow_tripdata_2025-01.parquet` ... `yellow_tripdata_2025-12.parquet` and `taxi_zone_lookup.csv`, downloaded from the NYC TLC Trip Record Data page. These files are large and are not stored in this repository.

## What it does, per monthly file
1. Skips the file if it was already loaded (a second run adds 0 rows).
2. Checks the file schema against the expected 20 columns and types.
3. Applies row-level checks (null fields, dates outside the month, dropoff before pickup, duration, unknown zones, distance, negative amounts, amount and passenger ranges, duplicates). The first failing rule gives the reason code.
4. Loads passing rows to `fact_trips` and failing rows to `quarantine_trips`.
5. Checks that rows in = rows loaded + rows quarantined, otherwise rolls the month back.
6. Writes one line to `run_log`.

## Outputs
`output/run_log.csv` and `output/quarantine_summary.csv`.

## Results (2025, 12 months)
48,722,602 rows in = 47,743,298 loaded + 979,304 quarantined. See the design document for rules, thresholds and findings.
