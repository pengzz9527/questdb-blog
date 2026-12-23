---
title: "QuestDB DML in Practice: INSERT, UPDATE, DELETE and COPY FROM for Data Corrections"
description: "A QuestDB DML guide: when to use ILP versus SQL, INSERT with string timestamp literals, COPY FROM bulk backfill from Parquet and CSV, the copy-on-write cost model of UPDATE and its Parquet partition limits, DELETE versus DROP PARTITION, and a correction decision flow with a verification query."
date: 2026-12-23
lastmod: 2026-12-23
slug: questdb-dml-insert-update-delete
tags:
  - QuestDB
  - DML
  - UPDATE
  - DELETE
  - COPY FROM
  - Data Correction
categories:
  - Core Syntax
toc: true
---

# QuestDB DML in Practice: INSERT, UPDATE, DELETE and COPY FROM for Data Corrections

Almost all high-rate writing to QuestDB goes over ILP, but every operator eventually has to **fix data**: a bad price written yesterday, a duplicated row, a chunk that landed in the wrong table. SQL `INSERT` / `UPDATE` / `DELETE` and `COPY FROM` are the tools for that job — each with a completely different cost model. This post builds the "when to use what" intuition first, then gives runnable commands for each path.

## 1. Get the intuition right: each write path does one job

| Job | Recommended path | Why |
|---|---|---|
| Continuous high-rate writes (ticks, metrics) | ILP line protocol | one to two orders of magnitude faster than SQL |
| One-off backfill of millions of rows | `COPY FROM` (Parquet/CSV) | bulk, no per-row round trip |
| A handful of ad-hoc rows | `INSERT INTO ... VALUES` | simple and direct |
| Change a value in existing rows | `UPDATE` | COW rewrite; mind the disk |
| Remove rows | `DELETE` | same cost model |
| Remove a whole day or month | `DROP PARTITION` | physical removal, instant, disk reclaimed |

Core premise: SQL DML is an **administrative-plane** operation. It is fine for occasional corrections; it is not a hot write path — that belongs to ILP and `COPY`.

## 2. INSERT, in two forms

### Single or a few rows

```sql
INSERT INTO trades (ts, symbol, price, size)
VALUES
  ('2026-12-22T14:30:00.000000000Z', 'AAPL', 214.55, 100),
  ('2026-12-22T14:30:00.000000001Z', 'AAPL', 214.60, 50);
```

Two notes:

- TIMESTAMP columns take **string literals** in `'yyyy-MM-ddTHH:mm:ss[.SSS]SSS'Z'` form; QuestDB parses them to nanosecond precision;
- `now()` is a valid timestamp value, but in time-series work you almost always want an explicit ts — partitions, late data, and `LATEST_BY` all build their semantics on the ts column. Using `now()` silently mixes "write time" with "event time."

### Bulk backfill

```sql
COPY trades FROM 'backfill/2026-12-22.parquet'
```

CSV version:

```sql
COPY trades FROM 'backfill/trades.csv'
WITH (header = true, text_delimiter = ',')
```

`COPY FROM` checks types; Parquet columns match **by name**, not by position. That makes "port a historical source into QuestDB" a two-step job: convert once to Parquet, then `COPY` in batches — an order of magnitude faster than any per-row SQL.

## 3. UPDATE: copy-on-write defines the cost

```sql
UPDATE trades
SET price = 214.55
WHERE ts = '2026-12-22T14:30:00.000000000Z' AND symbol = 'AAPL';
```

Mechanics and costs:

- **Column-file-granular rewrites**: only the column files that actually change are rewritten. Updating one column touches that column's partition file and nothing else;
- **The designated timestamp column cannot be updated** — changing ts would reorder rows and possibly move them across partitions, which the COW layout does not support. To "change the time," DELETE the old row and INSERT the new one;
- **Transient disk peak**: new files coexist with old ones until the old versions are released. Budget headroom;
- **Tighter in recent releases**: on a WAL table that contains Parquet or cold-storage partitions, `UPDATE` is **rejected at compile time** (older versions compiled fine and then suspended the table at apply time). The error reads `cannot update table with parquet partitions [...]`. The escape hatch `cairo.sql.all.partition.operations.allowed` defaults to `false`, i.e. the new behavior stands.

Working habit: use `UPDATE` for small, wrong values. For wide value replacements, first `SELECT` the affected partition range, then run — never fire a full-table UPDATE blind.

## 4. DELETE: row-level vs partition-level

```sql
-- Row-level: COW rewrite, same cost model as UPDATE
DELETE FROM trades
WHERE ts >= '2026-12-22T00:00:00Z' AND symbol = 'BAD_TICKER';
```

To remove a whole day of data, do not use `DELETE` — use partition operations:

```sql
-- Table must be PARTITION BY DAY: physically remove all of November 2026
ALTER TABLE trades DROP PARTITION '2026/11'
```

`DROP PARTITION` is physical: instant, and disk is reclaimed immediately. `DELETE` rewrites the affected column files and gets slow at scale. The one-line rule: **retention policy uses `DROP PARTITION`, fixing bad rows uses `DELETE`**. For the middle case, `ALTER TABLE ... DETACH PARTITION` removes a partition without deleting it — move it out, fix it, reattach.

## 5. A correction decision flow

1. Fixing a **value** → `UPDATE` (mind disk headroom and the Parquet/cold partition limit);
2. Fixing the **timestamp** → `DELETE` the old row, `INSERT` the new one;
3. Wrong **whole day or month** → `DROP PARTITION` (or `DETACH PARTITION` first, fix outside, put it back);
4. Adding **millions of historical rows** → `COPY FROM` Parquet/CSV;
5. **Continuous new data** → ILP, never DML.

After any correction, run a sanity check so the fix does not introduce new problems:

```sql
SELECT symbol, count(*), min(ts), max(ts), avg(price)
FROM trades
WHERE ts >= '2026-12-22T00:00:00Z'
GROUP BY symbol
ORDER BY symbol;
```

## 6. Next steps

To make `DROP PARTITION` work cleanly, see the `PARTITION BY` day/month guide. To scale up bulk and continuous writes, see the ILP high-concurrency tuning guide.
