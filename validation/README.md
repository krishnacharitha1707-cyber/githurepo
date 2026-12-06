#!/usr/bin/env python3
"""FleetSense Phase 1 - validation pipeline (Team 3).

Loads NYC TLC yellow-taxi Parquet files month by month into DuckDB:
  schema check -> row-level checks -> quarantine with reason code -> load -> balance check -> run log.

Usage:
  python validate_pipeline.py --data-dir data --db fleetsense.duckdb --out-dir output
  python validate_pipeline.py --data-dir data --months 1 2 3        # only some months
Requires: pip install duckdb
Expected files: <data-dir>/yellow_tripdata_<year>-MM.parquet and <data-dir>/taxi_zone_lookup.csv
Running it twice adds no rows (a month already loaded is skipped).
"""
import argparse
import os
import duckdb

# ---- Thresholds (assumptions, documented in the design document) ----
MAX_DISTANCE_MILES = 100
MAX_AMOUNT_USD = 1000
MAX_PASSENGERS = 8
MAX_DURATION_HOURS = 24

EXPECTED = {  # column -> DuckDB type (TLC yellow 2025 schema)
    'VendorID': 'INTEGER', 'tpep_pickup_datetime': 'TIMESTAMP', 'tpep_dropoff_datetime': 'TIMESTAMP',
    'passenger_count': 'BIGINT', 'trip_distance': 'DOUBLE', 'RatecodeID': 'BIGINT',
    'store_and_fwd_flag': 'VARCHAR', 'PULocationID': 'INTEGER', 'DOLocationID': 'INTEGER',
    'payment_type': 'BIGINT', 'fare_amount': 'DOUBLE', 'extra': 'DOUBLE', 'mta_tax': 'DOUBLE',
    'tip_amount': 'DOUBLE', 'tolls_amount': 'DOUBLE', 'improvement_surcharge': 'DOUBLE',
    'total_amount': 'DOUBLE', 'congestion_surcharge': 'DOUBLE', 'Airport_fee': 'DOUBLE',
    'cbd_congestion_fee': 'DOUBLE'}
COLS = list(EXPECTED)
COL_LIST = ', '.join(COLS)
COL_DDL = ', '.join(f'{c} {t}' for c, t in EXPECTED.items())
KEY_EXPR = "md5(concat_ws('|', " + ', '.join(f"coalesce(CAST({c} AS VARCHAR),'~')" for c in COLS) + "))"


def setup(con, data_dir):
    con.execute(f"""CREATE OR REPLACE TABLE dim_zone AS
        SELECT CAST(LocationID AS INTEGER) AS location_id, Borough AS borough, Zone AS zone, service_zone
        FROM read_csv_auto('{data_dir}/taxi_zone_lookup.csv')""")
    con.execute(f"CREATE TABLE IF NOT EXISTS fact_trips (trip_key VARCHAR, source_file VARCHAR, {COL_DDL})")
    con.execute(f"CREATE TABLE IF NOT EXISTS quarantine_trips "
                f"(trip_key VARCHAR, source_file VARCHAR, reason_code VARCHAR, {COL_DDL})")
    con.execute("""CREATE TABLE IF NOT EXISTS run_log (
        run_ts TIMESTAMP, source_file VARCHAR, status VARCHAR, rows_in BIGINT,
        rows_loaded BIGINT, rows_quarantined BIGINT, balance_ok BOOLEAN, note VARCHAR)""")


def log(con, name, status, rin=0, loaded=0, quar=0, ok=None, note=''):
    con.execute("INSERT INTO run_log VALUES (now(), ?, ?, ?, ?, ?, ?, ?)",
                [name, status, rin, loaded, quar, ok, note])


def process_month(con, data_dir, month, year=2025):
    name = f'yellow_tripdata_{year}-{month:02d}.parquet'
    path = f'{data_dir}/{name}'
    start = f'{year}-{month:02d}-01'

    # Idempotency: a month already loaded successfully is never loaded again
    if con.execute("SELECT count(*) FROM run_log WHERE source_file=? AND status='OK'", [name]).fetchone()[0]:
        log(con, name, 'SKIPPED_ALREADY_LOADED', note='month already loaded; 0 rows added')
        print(f'{name} -> skipped (already loaded), 0 rows added')
        return

    # 0. File must exist (lets a new month be added by simply dropping its file in the data folder)
    if not os.path.exists(path):
        log(con, name, 'FILE_NOT_FOUND', note=f'{path} not found')
        print(f'{name} -> file not found, skipped')
        return

    # 1. Schema check (file level)
    got = {r[0].lower(): r[1] for r in con.execute(f"DESCRIBE SELECT * FROM read_parquet('{path}')").fetchall()}
    want = {c.lower(): t for c, t in EXPECTED.items()}
    problems = ([f'missing {c}' for c in want if c not in got]
                + [f'unexpected {c}' for c in got if c not in want]
                + [f'{c}: expected {want[c]}, got {got[c]}' for c in want if c in got and got[c] != want[c]])
    if problems:
        log(con, name, 'FAILED_SCHEMA', note='; '.join(problems))
        print(f'{name} SCHEMA PROBLEMS: {problems}')
        return

    rows_in = con.execute(f"SELECT count(*) FROM read_parquet('{path}')").fetchone()[0]

    # 2. Row-level checks: one reason code per failing row (first failing rule wins)
    con.execute(f"""CREATE OR REPLACE TEMP TABLE chk AS
      SELECT s.*,
        CASE
          WHEN tpep_pickup_datetime IS NULL OR tpep_dropoff_datetime IS NULL
               OR PULocationID IS NULL OR DOLocationID IS NULL            THEN 'NULL_REQUIRED_FIELD'
          WHEN tpep_pickup_datetime <  DATE '{start}'
               OR tpep_pickup_datetime >= DATE '{start}' + INTERVAL 1 MONTH THEN 'PICKUP_OUTSIDE_MONTH'
          WHEN tpep_dropoff_datetime < tpep_pickup_datetime               THEN 'DROPOFF_BEFORE_PICKUP'
          WHEN tpep_dropoff_datetime - tpep_pickup_datetime > INTERVAL {MAX_DURATION_HOURS} HOUR THEN 'DURATION_TOO_LONG'
          WHEN z1.location_id IS NULL OR z2.location_id IS NULL           THEN 'UNKNOWN_ZONE'
          WHEN trip_distance < 0 OR trip_distance > {MAX_DISTANCE_MILES}  THEN 'DISTANCE_OUT_OF_RANGE'
          WHEN total_amount < 0                                           THEN 'NEGATIVE_TOTAL_AMOUNT'
          WHEN tip_amount < 0 OR tolls_amount < 0                         THEN 'NEGATIVE_TIP_OR_TOLL'
          WHEN fare_amount < 0 AND COALESCE(payment_type, -1) <> 0        THEN 'NEGATIVE_FARE'
          WHEN fare_amount > {MAX_AMOUNT_USD} OR total_amount > {MAX_AMOUNT_USD} THEN 'AMOUNT_TOO_HIGH'
          WHEN passenger_count < 0 OR passenger_count > {MAX_PASSENGERS}  THEN 'PASSENGER_COUNT_OUT_OF_RANGE'
          WHEN s.rn > 1                                                   THEN 'DUPLICATE_IN_FILE'
        END AS reason_code
      FROM (SELECT *, {KEY_EXPR} AS trip_key,
                   row_number() OVER (PARTITION BY {KEY_EXPR}) AS rn
            FROM read_parquet('{path}')) s
      LEFT JOIN dim_zone z1 ON s.PULocationID = z1.location_id
      LEFT JOIN dim_zone z2 ON s.DOLocationID = z2.location_id""")

    # 3. Load + quarantine + balance check + log, all-or-nothing
    try:
        con.execute("BEGIN")
        con.execute(f"INSERT INTO fact_trips SELECT trip_key, '{name}', {COL_LIST} FROM chk WHERE reason_code IS NULL")
        con.execute(f"INSERT INTO quarantine_trips SELECT trip_key, '{name}', reason_code, {COL_LIST} "
                    f"FROM chk WHERE reason_code IS NOT NULL")
        loaded = con.execute("SELECT count(*) FROM fact_trips WHERE source_file=?", [name]).fetchone()[0]
        quar = con.execute("SELECT count(*) FROM quarantine_trips WHERE source_file=?", [name]).fetchone()[0]
        ok = (rows_in == loaded + quar)
        if not ok:  # never keep a month that does not balance
            con.execute("ROLLBACK")
            log(con, name, 'FAILED_BALANCE', rows_in, loaded, quar, False)
            print(f'{name} DOES NOT BALANCE, rolled back')
            return
        log(con, name, 'OK', rows_in, loaded, quar, True)
        con.execute("COMMIT")
    except Exception:
        con.execute("ROLLBACK")
        raise
    print(f'{name}: in={rows_in:,} loaded={loaded:,} quarantined={quar:,} balanced={ok}')


def export_evidence(con, out_dir):
    os.makedirs(out_dir, exist_ok=True)
    con.execute(f"COPY (SELECT * FROM run_log ORDER BY run_ts) TO '{out_dir}/run_log.csv' (HEADER, DELIMITER ',')")
    con.execute(f"""COPY (SELECT source_file, reason_code, count(*) AS n FROM quarantine_trips
                    GROUP BY 1, 2 ORDER BY 1, 3 DESC) TO '{out_dir}/quarantine_summary.csv' (HEADER, DELIMITER ',')""")


def main():
    ap = argparse.ArgumentParser(description='FleetSense validation pipeline')
    ap.add_argument('--data-dir', required=True)
    ap.add_argument('--db', default='fleetsense.duckdb')
    ap.add_argument('--out-dir', default='output')
    ap.add_argument('--year', type=int, default=2025)
    ap.add_argument('--months', type=int, nargs='*', default=list(range(1, 13)))
    args = ap.parse_args()

    con = duckdb.connect(args.db)
    setup(con, args.data_dir)
    for m in args.months:
        process_month(con, args.data_dir, m, args.year)

    totals = con.execute("""SELECT sum(rows_in), sum(rows_loaded), sum(rows_quarantined),
                                   sum(rows_in) = sum(rows_loaded) + sum(rows_quarantined)
                            FROM run_log WHERE status = 'OK'""").fetchone()
    print('TOTAL rows_in, loaded, quarantined, balanced:', totals)
    export_evidence(con, args.out_dir)


if __name__ == '__main__':
    main()
