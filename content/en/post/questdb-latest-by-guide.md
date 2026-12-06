---
title: "QuestDB LATEST BY Complete Guide: Return the Latest Row per SYMBOL"
description: "QuestDB LATEST BY complete guide: one query returns the latest row per SYMBOL value, replacing the GROUP BY plus MAX(ts) plus join three-step. Includes runnable table creation, ILP inserts, LATEST BY usage, historical snapshots, why it is fast, comparison with GROUP BY and common pitfalls."
date: 2026-12-06
lastmod: 2026-12-06
slug: questdb-latest-by-guide
tags:
  - QuestDB
  - LATEST BY
  - Core Syntax
  - Time-Series Database
  - Querying
categories:
  - Core Syntax
toc: true
---

# QuestDB LATEST BY Complete Guide: Return the Latest Row per SYMBOL

You have ten thousand devices and you want "the current latest reading for each one" in a single shot. The naive route is `GROUP BY` to get each device's `MAX(ts)`, then join back to the table to fetch that row — three steps, a loop around, and slow. QuestDB ships a dedicated syntax for exactly this: `LATEST BY`. One query returns the latest row for each group value. This post explains it thoroughly with runnable code.

## 1. What It Does

`LATEST BY` groups by a column and, for each distinct value, returns the single row with the largest `ts`. It is the "last row per group" primitive, and it is far cleaner than hand-rolling a `GROUP BY` plus a join. QuestDB built it specifically for time-series "latest state" queries.

The syntax is plain:

```sql
SELECT *
FROM sensor
LATEST BY device_id;
```

Each `device_id` yields exactly one row — the record with the greatest timestamp.

## 2. End-to-End Example

Create the table, load data, query:

```sql
CREATE TABLE sensor (
    ts TIMESTAMP DEFAULT now(),
    device_id SYMBOL,
    temperature DOUBLE,
    location VARCHAR
);
```

```bash
# ILP inserts, several points per device
echo 'sensor,device_id=s-01 temperature=20.1 location=lab-1 1729823990000000000
sensor,device_id=s-01 temperature=20.5 location=lab-1 1729824000000000000
sensor,device_id=s-02 temperature=19.8 location=lab-2 1729823995000000000
sensor,device_id=s-02 temperature=21.0 location=lab-2 1729824001000000000' \
  | curl -T - http://localhost:9009/
```

```sql
-- Keep only the latest row per device
SELECT * FROM sensor LATEST BY device_id;
```

The result keeps s-01's `ts=...000` row (20.5) and s-02's `ts=...001` row (21.0).

## 3. Adding a Filter

`LATEST BY` supports `WHERE`, so you can narrow the time window first and then take the newest row per group:

```sql
-- Today only: each device's latest reading of the day
SELECT *
FROM sensor
WHERE ts >= today_at(0)
LATEST BY device_id;
```

## 4. Historical Snapshots

Combine `LATEST BY` with `WHERE ts < ?` to get a snapshot "before a given moment" — the newest row per group at that point in time:

```sql
-- Each device's latest reading before 10:00 this morning
SELECT *
FROM sensor
WHERE ts < today_at(10)
LATEST BY device_id;
```

This is ideal for "roll back to a moment / replay the state then": you reproduce, exactly, what every device was reporting at that instant.

## 5. Versus the GROUP BY Three-Step

Without `LATEST BY` you would write this:

```sql
-- The roundabout way: max ts per group, then join back
SELECT s.*
FROM sensor s
JOIN (
    SELECT device_id, MAX(ts) AS max_ts
    FROM sensor
    GROUP BY device_id
) m ON s.device_id = m.device_id AND s.ts = m.max_ts;
```

Three differences:

| | `LATEST BY` | GROUP BY + JOIN |
|---|---|---|
| Syntax | one line | subquery + join |
| Semantics | "last row per group", given to you | you assemble it, easy to get wrong |
| Performance | natively supported | one extra join |

## 6. Why LATEST BY Is Fast

QuestDB keeps data sorted by `ts` and organized by partition. A "latest value per group" essentially only needs to look at the last few rows of each partition per group, not scan and sort the whole table. For "current value / last value" queries it is much cheaper than sweeping the full history and joining — which is exactly why it beats the hand-rolled three-step.

## 7. Grafana Current-State Panel

Drop the `LATEST BY` query into Grafana's QuestDB data source and lay it out as a table or state panel, and you get a live "what every device reads right now" screen. Add `WHERE ts >= now() - 5m` to only keep the last five minutes, and stale, offline devices fall out of the view automatically.

## 8. When to Use Aggregation Instead of LATEST BY

`LATEST BY` returns the *whole last row* per group. If you want a statistic across many rows — a max, min, average or count per group — use `GROUP BY` with an aggregate function, not `LATEST BY`. In one line: `LATEST BY` answers "the latest state", `GROUP BY` answers "a summary"; do not use one as a substitute for the other.

## 9. Three Pitfalls

1. **The BY column cannot be NULL**: `LATEST BY` groups by the column, so NULL values are excluded.
2. **Ties on the same `ts`**: if a group has multiple rows sharing the max timestamp, you may get more than one row. Add `ORDER BY` or a tie-breaker column when needed.
3. **Do not nest `GROUP BY` around `LATEST BY`**: it already groups by the BY value to pick the latest; it is a different beast from `GROUP BY` aggregation. Do not mix them.

## What's Next

`LATEST BY` pairs well with Grafana for "current state" panels. The next post covers using QuestDB as a log store: writing application logs with ILP and aggregating by level and by service.
