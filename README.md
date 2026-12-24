# Database Engineering and Query Optimization

PostgreSQL projects covering relational queries, business analytics and query-performance analysis.

## Results

TPC-H `lineitem` revenue query (ship-date, discount and quantity filters), execution time per index strategy:

| Index strategy | Time (ms) |
|---|---|
| No index (sequential scan) | 480.76 |
| Best single column `(l_shipdate)` | 188.85 |
| Best 3-column `(l_discount, l_shipdate, l_quantity)` | 87.05 |
| Covering index, `INCLUDE (l_extendedprice)` | 25.49 |

Source: [multi-index-plans/analysis.pdf](Query-Optimization-and-Performance-Analysis/indexing-and-selectivity/multi-index-plans/analysis.pdf).

## Setup

Ubuntu or WSL with `sudo`. `bash setup.sh` installs PostgreSQL (`postgresql`, `postgresql-client`), starts the server, loads Chinook from `chinook/Chinook_PostgreSql.sql` (the script drops and recreates a database named `chinook`, so it overwrites an existing one with that name) and runs `query.sql`.

```bash
bash setup.sh
sudo -u postgres psql -d chinook -f query.sql    # re-run the queries later
```

The data is the bundled Chinook PostgreSQL script (no download). Tested against PostgreSQL 16 (the Ubuntu 24.04 version).

## Chinook database analysis

The root-level SQL queries use the Chinook music-store database to answer business questions with joins, subqueries, grouping and aggregation.

The ten questions cover:
- Employee reporting relationships
- Customer purchasing activity
- Average invoice totals by country
- Revenue and track counts by genre
- Playlist usage and purchase frequency
- Customer coverage across genres

### Run the queries

Requires PostgreSQL and the Chinook database dump.

```bash
# Load the Chinook database (adjust the path and role for your setup).
psql -U postgres -f chinook/Chinook_PostgreSql.sql

# Execute the query set.
psql -U postgres -d chinook -f query.sql
```

- [SQL queries](query.sql)
- [Original query version](query_original.sql)
- [Reference output](query_output.txt)
- [Report](report.pdf)

## Query optimization and performance analysis

The [Query-Optimization-and-Performance-Analysis](Query-Optimization-and-Performance-Analysis/) directory contains the separate query-optimization work. Consult its own README and experiment files for workload setup, measurements and conclusions.

## Scope

This repository contains SQL analysis and query-optimization experiments. Benchmark results should be interpreted in the context of the database, data scale, indexes, PostgreSQL configuration and hardware used.
