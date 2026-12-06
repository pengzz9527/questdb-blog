---
title: "QuestDB Table Design & Data Modeling: Column Types, ILP Field Mapping and Partitioning"
description: "QuestDB table design and data modeling from scratch: every time-series table needs a TIMESTAMP ts column first, and column type, PARTITION BY, retention and ILP field mapping decide storage and query performance. Includes runnable CREATE TABLE, ILP writes and aggregation queries."
date: 2026-12-06
lastmod: 2026-12-06
slug: questdb-table-design-modeling
tags:
  - QuestDB
  - Data Modeling
  - ILP
  - Time-Series Database
  - Getting Started
categories:
  - Getting Started
toc: true
---

# QuestDB Table Design & Data Modeling: Column Types, ILP Field Mapping and Partitioning

Most "QuestDB is slow / eats disk" complaints I've seen trace back to the moment the table was created: a wrong column type, no partitioning, no retention. Time-series tables are not relational tables — copying MySQL habits straight over will bite you. This post walks through the four building blocks of table design — column types, partitioning, retention and ILP field mapping — with runnable code you can execute end to end.

## 1. Two Hard Constraints

A QuestDB table is, at its core, time-ordered columnar storage. There are two rules you cannot break:

1. **A `ts` timestamp column**: type `TIMESTAMP`, optionally with `DEFAULT now()` so rows written without an explicit timestamp are stamped with the current time.
2. **`ts` is the first field in an ILP line**: in Line Protocol, `ts` goes at the start of the line. QuestDB uses it to decide which partition the row lands in and whether it is out of order.

The simplest table:

```sql
CREATE TABLE sensor (
    ts TIMESTAMP DEFAULT now(),
    device_id SYMBOL,
    temperature DOUBLE,
    humidity DOUBLE
);
```

## 2. Choosing Column Types (The Part People Get Wrong)

| Column nature | Recommended type | Why |
|---|---|---|
| Time | `TIMESTAMP` | Must be `ts`, supports `now()` |
| Low-cardinality label (a few thousand values max) | `SYMBOL` | Dictionary-encoded, small storage, fast GROUP BY |
| Continuous metric value | `DOUBLE` | Temperature, price, latency |
| Counters / integer metrics | `LONG` / `INTEGER` | Request count, byte count |
| High-cardinality text (message, unique ID) | `VARCHAR` | Values are nearly unique |
| Boolean flag | `BOOLEAN` | 0/1 marker |

The pivotal decision is **SYMBOL vs VARCHAR**: cardinality (number of distinct values) under ~10,000 → `SYMBOL`; above that → `VARCHAR`. Forcing a high-cardinality column into SYMBOL bloats the dictionary and makes aggregation slower. That trade-off deserves its own benchmark.

## 3. Partitioning and Retention

Time-series data only grows. Decide partitioning and retention at creation time, because changing them later is painful:

```sql
CREATE TABLE metrics (
    ts TIMESTAMP DEFAULT now(),
    host SYMBOL,
    cpu DOUBLE,
    mem DOUBLE
) PARTITION BY DAY RETENTION 30;
```

- `PARTITION BY DAY`: one physical partition file per day; queries and deletes operate at partition granularity.
- `RETENTION 30`: partitions older than 30 days are dropped automatically. No manual cleanup.
- For low write rates or very large daily volume, use `PARTITION BY MONTH RETENTION 12`.

Caveat: retention works at partition granularity. With DAY partitioning, the smallest retention unit is "day" — you cannot keep part of a single day.

## 4. ILP Field Mapping

Once the table exists, data arrives via Line Protocol. Each line maps to one row, and field order must align with the table's columns:

```
sensor,device_id=sensor-01 temperature=21.5, humidity=48.0 1729824000000000000
```

- `sensor` — table name
- `device_id=sensor-01` — tag (SYMBOL), used for grouping
- `temperature=21.5, humidity=48.0` — fields (metric values)
- trailing `1729824000000000000` — nanosecond timestamp, i.e. `ts`; omit it and `now()` fills in

Two ways to write:

```bash
# curl, one line at a time
echo 'sensor,device_id=sensor-01 temperature=21.5' | curl -T - http://localhost:9009/
```

```python
# Python batch write (recommended)
import urllib.request

lines = [
    "sensor,device_id=sensor-01 temperature=21.5 humidity=48.0 1729824000000000000",
    "sensor,device_id=sensor-02 temperature=22.1 humidity=47.2 1729824000000000000",
]
body = "\n".join(lines).encode()
req = urllib.request.Request(
    "http://localhost:9009/",
    data=body,
    headers={"Content-Type": "text/plain"},
    method="POST",
)
with urllib.request.urlopen(req) as r:
    print(r.status)  # 204 means the write landed
```

## 5. Run It End to End

Spin up a container, create the table, write, query:

```bash
docker run -d --name questdb \
  -p 8080:8080 -p 9000:9000 -p 9009:9009 \
  -v /tmp/questdb_data:/var/lib/questdb \
  questdb/questdb:latest
```

```sql
-- Verify the writes
SELECT * FROM sensor ORDER BY ts DESC LIMIT 5;

-- Aggregate per device, one bucket per 10 seconds
SELECT device_id,
       AVG(temperature) AS avg_t,
       MAX(temperature) AS max_t
FROM sensor
SAMPLE BY 10s
ORDER BY avg_t;
```

## 6. Three Common Traps

1. **`ts` not first**: the first field of an ILP line must be `ts`; get the order wrong and you get out-of-order rows or the wrong partition.
2. **High-cardinality column as SYMBOL**: shoving order IDs or trace IDs into SYMBOL blows up the dictionary. Use `VARCHAR` instead.
3. **No retention**: the table grows without bound, and deleting old data means dropping partitions by hand. Set it once at creation time.

## What's Next

Schema is only the starting point. The next post covers `LATEST BY` for "the latest reading per device" in a single query, and how to use QuestDB as a log store for application logs.
