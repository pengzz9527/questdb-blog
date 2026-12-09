---
title: "Bulk Import of Historical CSV and Parquet Data into QuestDB"
description: "QuestDB bulk historical data import in practice: the COPY FROM channel for CSV and the read_parquet plus INSERT INTO channel for Parquet, with Docker volume setup, partitioned parallel import, timestamp formats and ON ERROR modes, post-import row-count verification, and the usual pitfalls such as COPY being disabled by default."
date: 2026-12-09
lastmod: 2026-12-09
slug: questdb-import-csv-parquet-bulk
tags:
  - QuestDB
  - CSV Import
  - Parquet
  - Getting Started
  - Data Migration
categories:
  - Getting Started
toc: true
---

# Bulk Import of Historical CSV and Parquet Data into QuestDB

You have five years of ticks or three years of sensor readings sitting in CSV and Parquet files, and you need them inside QuestDB. Row-by-row over ILP would take forever at this scale. QuestDB provides two fast lanes for bulk import: `COPY FROM` for CSV, and `read_parquet` combined with `INSERT INTO` for Parquet. This post walks both channels from configuration to verification.

## 1. What each channel is for

- **`COPY FROM` (CSV)**: parallel import aimed at large files. When the target table is partitioned with `PARTITION BY`, the import runs in parallel at partition granularity — finer partitions mean more parallelism and more speed. The partitioned target table must be empty.
- **`read_parquet` (Parquet)**: query a Parquet file as an external table (no import needed, `SAMPLE BY` works directly on it), or combine it with `INSERT INTO` to materialize the data into a QuestDB table.

Both channels share the same security rule: files must live inside QuestDB's configured import directory (default: `import/` under the root directory, changeable via `cairo.sql.copy.root`). Path traversal is not allowed.

## 2. Getting files in, in a Docker setup

`COPY` is **disabled by default** as a security measure. Turn it on:

```bash
docker run -d --name questdb \
  -p 9009:9009 -p 8812:8812 -p 9000:9000 \
  -v questdb:/root/questdb/rudb \
  -e QDB_CAIRO_SQL_COPY_ENABLED=true \
  -e QDB_CAIRO_SQL_COPY_ROOT=/root/questdb/rudb/import \
  questdb/questdb:latest
```

Copy your CSVs into the volume-mounted `import` directory:

```bash
cp trades_2024.csv trades_2025.csv /path/to/questdb-volume/import/
```

With Docker, `COPY` reads container-side paths, so the volume mount is the only way files reach the engine.

## 3. The CSV channel: COPY FROM

The source CSV has a header row, a timestamp column named `ts`, and ISO-format times. Create the target table first (table design covered in our table-modeling post), then:

```sql
CREATE TABLE trades (
    ts TIMESTAMP,
    symbol SYMBOL,
    side SYMBOL,
    price DOUBLE,
    qty DOUBLE
) PARTITION BY MONTH;

COPY trades FROM 'trades_2024.csv'
WITH HEADER true
   TIMESTAMP 'ts'
   FORMAT 'yyyy-MM-ddTHH:mm:ss.SSSUUUZ'
   ON ERROR SKIP_ROW;
```

Option by option:

- `TIMESTAMP 'ts'`: which column holds the timestamps;
- `FORMAT`: explicit timestamp format whenever the file is not ISO by default;
- `ON ERROR`: `SKIP_ROW` drops the bad row, `SKIP_COLUMN` nulls out the bad value, `ABORT` rolls the whole import back;
- parallelism follows partition granularity: `MONTH` gives you 12 parallel jobs per year, `DAY` gives 365. The wider your data spans, the more `DAY` wins.

Next year's file goes into the same table:

```sql
COPY trades FROM 'trades_2025.csv'
WITH HEADER true TIMESTAMP 'ts' ON ERROR SKIP_ROW;
```

Partitioned targets tolerate out-of-order rows — the import sorts within partitions as it lands, so you never need to `sort` the file first.

## 4. The Parquet channel: read_parquet + INSERT

The files are Parquet (the usual export shape from Spark, Pandas, or ClickHouse). No conversion needed:

```sql
-- query the external file directly
SELECT symbol, count() AS n
FROM read_parquet('orders.parquet')
GROUP BY symbol;

-- materialize into QuestDB
INSERT INTO trades
SELECT ts, symbol, side, price, qty
FROM read_parquet('trades.parquet');
```

Two notes:

1. **Align the columns.** `INSERT INTO` matches by name or position; when the Parquet schema names differ from the table's, list the columns explicitly as above.
2. When the target table exists, the write follows the table's designated timestamp — a straight column-for-column load needs no extra timestamp handling.

Parquet's other half of the value is **export**: `COPY ... TO` writes tables or query results to Parquet, which is how you build a hot/cold tier:

```sql
COPY trades TO 'cold/trades'
WITH FORMAT PARQUET PARTITION_BY MONTH COMPRESSION_CODEC ZSTD;
```

## 5. Verify after import

Do not trust "it finished". Check three things:

```sql
-- row count
SELECT count() FROM trades;

-- time span matches the source files
SELECT min(ts), max(ts) FROM trades;

-- per-partition distribution (catches missing or duplicated months)
SELECT date_month(ts) AS m, count() FROM trades SAMPLE BY 1m;
```

If the count is off, query `sys.text_import_log` for the skipped rows — `ON ERROR SKIP_ROW` logs them there, retained by default for three days.

## 6. Common pitfalls

1. **`COPY` is off by default.** Without enabling it you get "COPY is disabled". In Docker set `QDB_CAIRO_SQL_COPY_ENABLED=true`; on a bare install edit `server.conf`.
2. **Partitioned tables import only into empty targets.** Adding data to a non-empty partitioned table is refused; use `INSERT INTO` or ILP for appends.
3. **Never point the import directory at `db` or `conf`.** A misconfigured root can make the import touch unrelated files.
4. **Wrong timestamp format silently turns the whole column into NULL.** State `FORMAT` explicitly and check `count(ts)` for nulls after import.
5. One file at a time — there is no internal queue. For many files, split by month and loop `COPY` over them.

## What next

- Table design and partitioning: [QuestDB Table Design and Modeling](/en/post/questdb-table-design-modeling/)
- Controlling storage after import: [QuestDB Time-Series Compression and Retention](/en/post/questdb-timeseries-compression-retention/)
- Keep feeding increments live over ILP: [QuestDB ILP Ingestion Complete Guide](/en/post/questdb-ilp-ingestion-guide/)

## References

- [QuestDB docs: COPY keyword (import/export)](https://questdb.com/docs/query/sql/copy/)
- [QuestDB docs: CSV import guide](https://questdb.com/docs/connect/compatibility/import-csv)
- [QuestDB docs: Parquet functions (read_parquet)](https://questdb.com/docs/query/functions/parquet/)
- [QuestDB docs: COPY configuration](https://questdb.com/docs/configuration/copy-settings/)
