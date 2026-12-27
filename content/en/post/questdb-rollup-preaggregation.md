---
title: "QuestDB Rollup Tables: Pre-Aggregating Time Series with INSERT INTO ... SELECT and SAMPLE BY"
description: "Build QuestDB rollup and pre-aggregation tables: CREATE TABLE AS SELECT with SAMPLE BY materializes minute-level summaries, INSERT INTO with a high-watermark makes refreshes idempotent, OHLC plus avg/percentile rollups keep hot dashboards off the raw table. Covers refresh idempotency, partition retention, and five pitfalls."
date: 2026-12-27
lastmod: 2026-12-27
slug: questdb-rollup-preaggregation
tags:
  - QuestDB
  - SAMPLE BY
  - Pre-aggregation
  - Rollup
  - OHLC
categories:
  - Core Syntax
toc: true
---

# QuestDB Rollup Tables: Pre-Aggregating Time Series with INSERT INTO ... SELECT and SAMPLE BY

`SAMPLE BY` is one of QuestDB's signature features, but there is a cost that gets overlooked: every query re-runs the window aggregation over the raw table. Once per-second ticks pile up into hundreds of millions of rows and a dashboard refreshes every five seconds, the recompute shows up as real latency and CPU. The fix is not to make the query faster, it is to compute the result once and store it - a pre-aggregated, or rollup, table.

QuestDB does not have a TimescaleDB-style auto-maintained continuous aggregate, but it does have an equivalent manual pattern: `CREATE TABLE ... AS SELECT ... SAMPLE BY` materializes the summary into a small table, and you then refresh it incrementally with `INSERT INTO ... SELECT ... SAMPLE BY` using a high-watermark. The dashboard reads the small table; the raw table is touched only once, during the incremental refresh. This post covers table creation, refresh, OHLC, idempotency, and retention.

## One. Why materialized summaries are faster

QuestDB time-series tables are partitioned by time and stored as immutable Parquet files. `SAMPLE BY` is an at-query-time aggregation: the engine scans the partitions covering the window and computes the result when it needs to. For "run this analysis once in a while," that is fine.

But a hot dashboard is not "once in a while." Once you pre-compute "one OHLC point per minute" into a `ticks_1m` table:

- the raw `ticks` table may be tens of millions of rows and tens of GB; `ticks_1m` is tens of thousands of rows and a few MB.
- the dashboard reads `ticks_1m`, scanning far fewer partitions and far fewer rows, with a much smaller `SAMPLE BY` window.
- the raw table is touched only once, during the incremental refresh window, instead of on every dashboard refresh.

The key insight: **a QuestDB rollup table is just an ordinary table maintained by INSERTs, not an auto-refreshing materialized view.** What is "materialized" is the data itself; the "refresh" is an action you schedule.

## Two. Build the first rollup table: per-minute OHLC

Say the raw table `ticks` is `timestamp, symbol, price, volume`.

```sql
CREATE TABLE ticks_1m PARTITION BY DAYOFMONTH AS
SELECT
    timestamp,
    symbol,
    open(symbol, price)   AS o,
    high(symbol, price)   AS h,
    low(symbol, price)    AS l,
    close(symbol, price)  AS c,
    sum(volume)           AS v
FROM ticks
SAMPLE BY 1m;
```

The OHLC quartet `open()/high()/low()/close()` is a built-in window-aggregate function in QuestDB; `SAMPLE BY 1m` folds the ticks in each minute into a single point, and `sum(volume)` carries the volume along. `PARTITION BY DAYOFMONTH` keeps the rollup partitioned by day, which makes retention easy later.

Check the result straight away:

```sql
SELECT * FROM ticks_1m ORDER BY symbol, timestamp LIMIT 20;
```

## Three. Incremental refresh: high-watermark prevents duplicates

`CREATE TABLE AS SELECT` only backfills the history up to the moment the table was created. As new data arrives, the rollup table does not grow by itself; you append manually. The core move is to remember a high-watermark ("how far have I refreshed") and refresh only the window past it:

```sql
-- 1) record the current high-watermark
SELECT max(timestamp) FROM ticks_1m;   -- suppose it returns 2026-12-27T11:59:00Z

-- 2) refresh only windows newer than the watermark, appending into the rollup
INSERT INTO ticks_1m
SELECT
    timestamp,
    symbol,
    open(symbol, price)   AS o,
    high(symbol, price)   AS h,
    low(symbol, price)    AS l,
    close(symbol, price)  AS c,
    sum(volume)           AS v
FROM ticks
WHERE timestamp > '2026-12-27T11:59:00Z'
SAMPLE BY 1m;
```

Take that `max(timestamp)`, plug it into the next `INSERT ... WHERE timestamp > <watermark>`, and you have an idempotent incremental refresh loop. The watermark comes from "the rollup table's own max timestamp," not the raw table's, so if a few rows land in the raw table during the gap between refreshes, the next run catches them.

## Four. Summaries other than OHLC: averages and percentiles

Financial ticks use OHLC; monitoring metrics usually want averages and percentiles. Same `SAMPLE BY`, different aggregate:

```sql
-- 5-minute CPU average / max
CREATE TABLE cpu_5m PARTITION BY DAYOFMONTH AS
SELECT
    timestamp,
    host,
    avg(load_avg_1m)   AS avg_load,
    max(load_avg_1m)   AS max_load
FROM cpu_raw
SAMPLE BY 5m;

-- p99 latency rollup (in-window percentile)
CREATE TABLE lat_1m PARTITION BY DAYOFMONTH AS
SELECT
    timestamp,
    service_name,
    percentile_cont(0.99)(duration_s) AS p99,
    percentile_cont(0.50)(duration_s) AS p50
FROM duration_raw
SAMPLE BY 1m;
```

`percentile_cont` with `SAMPLE BY` is the same pattern as the CDF-percentiles post, except the result is frozen into a table so the dashboard never recomputes it.

## Five. Retention: rollups outlive the raw table

The raw ticks might live seven days, but the per-minute OHLC often lives a year or more, because it is so much smaller. Use `PARTITION BY DAYOFMONTH` with `DROP PARTITION` for a hot/cold split:

```sql
-- keep only 7 days of raw ticks
SELECT DROP PARTITION ticks WHERE timestamp < now() - 7 DAY;

-- keep the rollup for 400 days
SELECT DROP PARTITION ticks_1m WHERE timestamp < now() - 400 DAY;
```

That is the classic "pre-aggregation plus partition retention" pairing: hot data in the raw table, historical trend in the small rollup table, each with its own retention. The details are in the time-series compression and retention post.

## Six. Five pitfalls

1. **The rollup is not automatic.** No background job refreshes `ticks_1m` for you. You run the `INSERT ... WHERE timestamp > <watermark>` on a schedule - cron, a K8s CronJob, or your scheduler. Skip the refresh and the dashboard freezes at the last watermark.
2. **Keep the refresh window idempotent.** Use the rollup's own max timestamp as the watermark and append with `WHERE timestamp > watermark`, so a re-run never double-counts. Do not use the raw table's max timestamp, or rows that arrived in the gap between refreshes get skipped.
3. **Do not wrap the rollup in another big-window SAMPLE BY over the whole table.** The point of the rollup is to read less. The dashboard queries `ticks_1m` directly; do not `FROM ticks_1m ... SAMPLE BY 1h` to rescan the entire rollup.
4. **OHLC open/close depend on in-window order.** QuestDB takes open/close by timestamp order; out-of-order writes jitter the open/close. Sort ticks by symbol + time before ingestion, or accept the open/close wobble from late arrivals.
5. **Table and column names are what you named them.** Rollup column names are whatever you wrote (`o/h/l/c/v`); do not assume they match the raw table's columns. Run `SHOW COLUMNS FROM ticks_1m` before writing dashboard queries.

## Seven. Next steps

- To add retention and hot/cold tiering to the rollup table, see the time-series compression and retention post.
- To take "the latest row per symbol" for a live view, pair with the LATEST BY guide.
- To feed a per-minute rollup straight into a trading chart, see the tick-to-K-line post.

`SAMPLE BY` is responsible for computing correctly; the rollup table is responsible for being fast to read. Pre-aggregation turns a one-off window computation into a small table you can keep appending to - the cheapest performance win in QuestDB.
