# Query Optimization and Performance Analysis

This repository contains the practical implementation and analysis of **query optimization, indexing, and performance evaluation** using PostgreSQL.

---

## Overview

The project explores how database systems efficiently execute queries using **query optimization techniques and indexing strategies**. Through this, I analyzed and improved query performance using real-world datasets and execution plans.

---

## Repository Structure

Query-Optimization-and-Performance-Analysis/
 ├── indexing-and-selectivity/
 │    ├── index-build-timing/            (index before vs after bulk load)
 │    ├── selectivity-and-index-usage/
 │    │    ├── selectivity-threshold/    (parameter value for a target selectivity)
 │    │    └── scan-performance/         (scan type vs selectivity, plot)
 │    └── multi-index-plans/             (plans under different index sets)
 ├── plan-switching-and-hints/
 │    ├── plan-comparison/               (structural plan equality)
 │    ├── plan-switch-detection/         (optimizer plan switches over a parameter range)
 │    ├── hinted-plans/                  (pg_hint_plan forced plans at switch points)
 │    ├── optimal-switch-points/         (measured optimal switch points)
 │    └── pg_hint_plan-REL17_1_7_1/   (third-party PostgreSQL extension, used for plan hints)

---

## Key Concepts Covered

- SQL Query Optimization (EXPLAIN ANALYZE)
- Indexing Techniques (B-Tree, index scans)
- Query Execution Plans (sequential vs index scan)
- Performance Analysis (runtime comparison)
- Database Internals (cost models, cardinality)

---

## Setup

Requires PostgreSQL 17 and Python 3.

```bash
pip install -r requirements.txt        # psycopg2-binary, matplotlib
pip install -r requirements-data.txt   # duckdb (only to generate the TPC-H data)
export PGPASSWORD=<your local postgres password>

python setup_tpch.py --scale 0.1       # creates and loads the tpch_db database (about 600k lineitem rows)
```

`setup_tpch.py` generates TPC-H data with DuckDB's built-in generator, so no separate `dbgen` is needed. The committed analyses used scale factor 10 (`indexing-and-selectivity/index-build-timing/query.sql` loads `lineitem_sf10.csv`); use `--scale 10` to match, which needs several GB of disk. Connection settings come from `PGHOST`, `PGPORT`, `PGUSER` and `PGPASSWORD` (defaults: `localhost`, `5432`, `postgres`).

`bash setup.sh` does all of the above on Ubuntu/WSL in one go: PostgreSQL 17 from the official PGDG apt repository, the vendored `pg_hint_plan` build, a Python venv with both requirements files, and the TPC-H load. It needs a password for the local `postgres` user and takes an optional scale factor:

```bash
PGPASSWORD=<choose a password> bash setup.sh          # scale 0.1
PGPASSWORD=<choose a password> bash setup.sh 10       # scale 10 as in the committed analyses (several GB)
```

The TPC-H data is generated locally by DuckDB (needs internet access for pip and DuckDB's `tpch` extension); nothing is downloaded from elsewhere.

### What runs where

Verified against a scale-0.1 database:

| Script | Result |
|---|---|
| `indexing-and-selectivity/selectivity-and-index-usage/selectivity-threshold/selectivity_threshold.py <column> <selectivity>` | runs; finds the threshold for a target selectivity |
| `indexing-and-selectivity/selectivity-and-index-usage/scan-performance/scan_performance.py` | runs; produces the performance plot |
| `plan-switching-and-hints/plan-comparison/plan_comparison.py` | runs; compares the two stored plans |
| `plan-switching-and-hints/plan-switch-detection/plan_switch_detection.py` | runs; reports plan switches per query |

`plan-switching-and-hints/optimal-switch-points/optimal_switch_points.py` also needs the `pg_hint_plan` extension (loaded via `shared_preload_libraries`) and an index on `lineitem(l_shipdate)`, and it drops OS caches and restarts PostgreSQL between runs for cold-cache timings, which requires root and a systemd-managed server (`echo 3 > /proc/sys/vm/drop_caches`). Without them it prints a warning and continues with warm caches. `plan-switching-and-hints/pg_hint_plan-REL17_1_7_1/` is a vendored copy of the third-party [pg_hint_plan](https://github.com/ossc-db/pg_hint_plan) extension and keeps its own license.

Results depend on the scale factor and machine, so plan-switch dates and timings will differ from the committed analysis PDFs (which used scale 10).

## Technologies Used

- PostgreSQL
- SQL
- Python
- JSON

---

## Highlights

- Analyzed query performance before and after indexing  
- Demonstrated improvements using optimized queries  
- Explored execution plans and optimizer decisions  
- Conducted experiments on datasets  

---

## Key Learnings

- Execution plans matter more than just SQL syntax  
- Indexes improve performance but must be used carefully  
- Optimizers rely on cost estimation and statistics  
- Understanding scans and joins is critical  

---

## Future Improvements

- Add benchmarking scripts  
- Improve visualization of query plans  
- Extend to distributed databases  

---

## Author

Krishnan R  
B.Tech CSE, IIT Hyderabad
