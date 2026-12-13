---
title: "QuestDB Query Tuning: Read EXPLAIN Plans to Avoid Full Scans and Slow Queries"
description: "A SAMPLE BY query that was instant now takes seconds on a big table. Stop guessing. This guide shows how to use QuestDB EXPLAIN to read the execution plan, spot full scans, trigger JIT and binary-search paths with selective filters, pin strategies with optimizer hints, and fix five common slow-query traps."
date: 2026-12-13
lastmod: 2026-12-13
slug: questdb-query-tuning-explain
tags:
  - QuestDB
  - Performance
  - EXPLAIN
  - SQL
  - Time Series
categories:
  - Core SQL
toc: true
---

# QuestDB Query Tuning: Read EXPLAIN Plans to Avoid Full Scans and Slow Queries

`SAMPLE BY` returns in milliseconds on a small table, but once the data climbs past a hundred million rows the same query suddenly takes eight seconds. Your first instinct is that "the database got slow." More often, the engine is just not on its fast path because the query did not hand it the right hints. QuestDB gives you a very practical key to unlock this: `EXPLAIN`. It does not execute the statement. It only prints how the statement *would* run: which table is touched, which join method is chosen, which predicates get JIT-compiled, and whether the scan goes forward or backward. Read that plan and tuning stops being guesswork.

## 1. What EXPLAIN is actually telling you

QuestDB runs a query in four phases: parse, optimize, plan, execute. `EXPLAIN` prints the output of phase three, as a tree of nodes where each node carries properties and child nodes. A typical plan looks like this:

```
| QUERY PLAN |
|---|
| Async JIT Filter |
| filter: 100 < l |
| workers: 1 |
| PageFrame |
|   Row forward scan |
|   Frame forward scan on: tab |
```

There are four nodes here (`Async JIT Filter`, `PageFrame`, `Row forward scan`, `Frame forward scan`) and two properties (`filter` and `workers`, both belonging to the JIT Filter node). Read top-down: the outermost node works first, pulling data from the layers below it.

A few high-frequency nodes let you read most plans:

- **`DataFrame` / `PageFrame`** — data frames, a whole partition slice, the basic unit of data access.
- **`Row forward scan` / `Row backward scan`** — row iteration direction inside a frame.
- **`Frame forward scan on: <table>` / `Frame backward scan`** — cross-partition scan direction. On a table with a designated timestamp column the data is time-ordered, so direction matters. On a plain table with no designated timestamp, direction is essentially irrelevant.
- **`Interval scan`** — carries explicit scan bounds. This is the signal you want: the engine is only reading the partitions inside a time range.
- **`Async JIT Filter`** — evaluates predicates with just-in-time-compiled bytecode; high-selectivity filters usually take this route.
- **`Async Hash Join Group By`** — a parallel `GROUP BY` over a hash join.

One important caveat: to keep cost down, `EXPLAIN` does **not** execute the statement (especially expensive hash joins and sorts). It only opens the plan and runs its subqueries. So it gives a useful indication, but it is not guaranteed to match the runtime path, because some elements are only decided during execution.

## 2. Making a slow query fast

Suppose you have a tick table `trades` built with a designated timestamp and partitioning. This query is slow at scale:

```sql
SELECT avg(price) FROM trades WHERE ts > now() - INTERVAL '1 hour';
```

Print the plan:

```sql
EXPLAIN
SELECT avg(price) FROM trades WHERE ts > now() - INTERVAL '1 hour';
```

If the plan shows `Frame forward scan` with no `Interval scan`, the engine is doing a near-full scan from the oldest partition to the newest. That is the root cause. The core fix is one thing: **make the time filter land on partition boundaries**. Write it with a partition-aligned range:

```sql
SELECT avg(price)
FROM trades
WHERE ts >= toTimestamp('2026-12-13T00:00:00Z')
  AND ts <  toTimestamp('2026-12-13T01:00:00Z');
```

Run `EXPLAIN` again and the scan node becomes an `Interval scan` over just that hour, and the query drops from seconds to milliseconds.

## 3. Selective filters trigger JIT and binary search

For a filtered `ASOF JOIN`, a highly selective predicate makes the engine switch to the faster strategy. By default a filtered `ASOF JOIN` uses the Fast (binary-search) algorithm. You can pin a strategy with optimizer hints and verify with `EXPLAIN`:

```sql
EXPLAIN
SELECT  *
FROM core_price
ASOF JOIN market_data
ON symbol
WHERE bids[1,1]=107.03;   -- highly selective filter
```

Seeing `Filtered AsOf Join Fast` confirms the binary-search path. Once a hint is applied, the related join/sort nodes collapse into a single node. The value of `EXPLAIN` here is not a hunch but "did the plan actually change after my change."

## 4. Five common traps

1. **Do not assume EXPLAIN is free.** It skips execution, but a large hash join still builds the hash table. Benchmark with real runs.
2. **Scan direction only matters on timestamped tables.** Do not burn time debating forward/backward on a plain table; get the schema and partitioning right first.
3. **Losing the partition filter means a full scan.** This is the number-one cause of slow queries. Before `SAMPLE BY`, confirm the WHERE clause bounds the time.
4. **Low-selectivity filters do not take the JIT fast path.** A predicate that filters out almost nothing will not justify compile cost; remove it or combine it with partitioning.
5. **Hints pin a strategy, they do not universally speed things up.** Hints do not change semantics. If the data's characteristics shift, a pinned strategy can become slower — always re-check with `EXPLAIN`.

## 5. Next steps

Tuning is not a standalone act; it is paired with table design. Pick the right timestamp type and `PARTITION BY` grain when you build the table, let the time filter land on partitions when you query, prefer `ASOF JOIN` over a plain `JOIN` for alignment, and use `SYMBOL` for high-cardinality labels. String those articles together and you have a full "schema-to-query" time-series performance method, with `EXPLAIN` as the verification tool that runs through the whole thing.
