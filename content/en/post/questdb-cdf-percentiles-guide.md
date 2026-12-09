---
title: "QuestDB Percentiles Complete Guide: Computing p95 and p99 in One SQL Query"
description: "QuestDB percentiles complete guide: approx_percentile, percentile_cont and percentile_disc side by side, covering p95 latency SLOs, per-SYMBOL grouping, SAMPLE BY daily rollups, window-function form and array multi-percentiles. Includes runnable SQL, a memory-versus-precision comparison table, common pitfalls, and how to migrate legacy CDF usage."
date: 2026-12-09
lastmod: 2026-12-09
slug: questdb-cdf-percentiles-guide
tags:
  - QuestDB
  - Percentiles
  - Core Syntax
  - Time-Series Database
  - Aggregates
categories:
  - Core Syntax
toc: true
---

# QuestDB Percentiles Complete Guide: Computing p95 and p99 in One SQL Query

Latency SLOs, quote- distribution monitoring, tick-spread dashboards: they all come down to one number, p95. QuestDB ships three percentile functions with very different costs: `approx_percentile` (fast, constant memory, approximate), `percentile_cont` (exact, interpolated), and `percentile_disc` (exact, returns a real data value). This post breaks all three down with runnable code and a decision table at the end.

## 1. What each function does

- **`approx_percentile(value, percentile [, precision])`** — approximate percentile built on HdrHistogram. Memory per group is bounded regardless of how many rows the group holds, which makes it the right tool for hundreds of thousands of rows across many groups. Limitation: input values must be non-negative; a negative value makes the query fail.
- **`percentile_cont(value, percentile)`** (alias `quantile_cont`) — exact continuous percentile, linearly interpolated between the two nearest values, following the SQL standard. For `n` values sorted ascending, the result sits at 0-based position `percentile * (n - 1)`.
- **`percentile_disc(value, percentile)`** (alias `quantile_disc`) — exact discrete percentile. The result is always a value that actually exists in the input: the `ceil(percentile * n)`-th smallest value. That matters for tick prices or integer counts where interpolation is meaningless.

The two exact functions landed in QuestDB 10.1, and they accept negative values — `approx_percentile` does not. All three accept an array of percentiles, so you can read several levels off one pass:

```sql
SELECT percentile_cont(price, ARRAY[0.5, 0.95, 0.99]) FROM trades;
```

Older tutorials show `CDF(col, n)` with n in 0–100. That was the early percentile API; current documentation and the 10.x line have replaced it with the three functions above, so don't write new code against `CDF`.

## 2. End-to-end example

Create a latency table and push a few rows over ILP:

```sql
CREATE TABLE latency (
    ts TIMESTAMP DEFAULT now(),
    host SYMBOL,
    endpoint SYMBOL,
    ms DOUBLE
) PARTITION BY DAY;
```

```bash
echo 'latency,host=h-01,endpoint=/api ms=12.4 1733750400000000000
latency,host=h-01,endpoint=/api ms=18.1 1733750401000000000
latency,host=h-01,endpoint=/api ms=450.9 1733750402000000000
latency,host=h-01,endpoint=/ws ms=3.2 1733750400000000000
latency,host=h-01,endpoint=/ws ms=5.8 1733750401000000000' \
  | curl -T - http://localhost:9009/
```

Then one query gives you p50 / p95 / p99:

```sql
SELECT endpoint,
       percentile_cont(ms, 0.5)  AS p50,
       percentile_cont(ms, 0.95) AS p95,
       percentile_disc(ms, 0.99) AS p99
FROM latency
WHERE ts >= now() - 1h
GROUP BY endpoint;
```

Or grab everything in a single column and unpack it client-side:

```sql
SELECT endpoint, percentile_cont(ms, ARRAY[0.5, 0.95, 0.99]) AS ps
FROM latency
GROUP BY endpoint;
```

The result is one `DOUBLE[]` per endpoint, which Grafana can render as a percentile step chart.

## 3. Per-day rollup: percentiles with SAMPLE BY

SLO reports usually want one p95 per day. Add `SAMPLE BY` and you're done:

```sql
SELECT date(ts) AS d,
       approx_percentile(ms, 0.95, 3) AS p95
FROM latency
SAMPLE BY 1d
FILL(null);
```

Here `precision` is 3, meaning the histogram keeps three significant digits of resolution — plenty for millisecond latencies. The approximate variant is deliberate: day-by-host grouping multiplies the number of groups, and the exact variants would have to hold every raw value per group in memory, while the approximate one holds one histogram.

## 4. Window form: attach the partition's percentile to every row

Since 10.1, `percentile_cont` and `percentile_disc` also exist as window functions. They always operate on the whole partition (no frame clause), which is exactly what you want for "compare each row against its group's distribution":

```sql
SELECT ts, symbol, price,
       percentile_cont(price, 0.99) OVER (PARTITION BY symbol) AS p99
FROM trades
WHERE ts >= now() - 1d;
```

Filtering out moves above the 99th percentile becomes one self-contained query:

```sql
SELECT * FROM (
    SELECT ts, symbol, price,
           percentile_disc(price, 0.99) OVER (PARTITION BY symbol) AS p99
    FROM trades
)
WHERE price > p99;
```

Note the window form has no frame clause — it is never "so far". A rolling-window percentile has to be built from `SAMPLE BY` buckets or an approximate stand-in.

## 5. Decision table

| | approx_percentile | percentile_cont | percentile_disc |
|---|---|---|---|
| Accuracy | Approximate (HdrHistogram) | Exact, interpolated | Exact, real value |
| Memory | Bounded per group | Scales with group size | Scales with group size |
| Negative values | No — query fails | Yes | Yes |
| Since | Old releases | 10.1 | 10.1 |
| Best for | High-cardinality, coarse SLOs | Latency SLOs, distributions | Tick prices, integer counts |

In one line: **small groups, exact results, possibly negative values → exact variant; many large groups, speed and memory matter → approximate; discrete price-like values → `percentile_disc`.**

## 6. Three pitfalls

1. **Feeding negatives to the approximate variant throws** instead of returning null. For temperature or returns that cross zero, use `percentile_cont` or shift values by a large constant and shift the result back.
2. **`precision` is not an error percentage.** It is the number of significant decimal digits the histogram resolves (0–5). Setting it to 0 for microsecond latencies gives you a p95 too coarse to be actionable.
3. **Percentiles are group-level statistics, not rolling values.** The window form always covers the entire partition; for "p95 of the last 5 minutes" you need `SAMPLE BY 5m` or a windowed subquery.

## What next

- The full window-function surface (`OVER` clause, moving averages, VWAP): see [QuestDB Window Functions in Practice](/en/post/questdb-window-functions-guide/).
- Turn a percentile threshold into an alert: [QuestDB Anomaly Detection with rolling Z-score](/en/post/questdb-anomaly-detection-zscore/).
- Don't chart raw volume — downsample first: [QuestDB SAMPLE BY Complete Guide](/en/post/questdb-sample-by-complete-guide/).

## References

- [QuestDB docs: aggregate functions (approx_percentile / percentile_cont / percentile_disc)](https://questdb.com/docs/query/functions/aggregation/)
- [QuestDB 10.1 release notes: exact percentiles](https://questdb.com/blog/questdb-10-1-release)
- [QuestDB docs: window functions reference](https://questdb.com/docs/query/functions/window-functions/)
