---
title: "QuestDB as a Log Database: Write Application Logs into Time Series with ILP"
description: "QuestDB as a log database in practice: write application log events as time series, level/host/service as SYMBOL tags, message as VARCHAR, PARTITION BY DAY with RETENTION to auto-purge old logs. Includes runnable table creation, ILP writes and log queries."
date: 2026-12-06
lastmod: 2026-12-06
slug: questdb-as-log-database
tags:
  - QuestDB
  - Logging
  - ILP
  - Time-Series Database
  - In Production
categories:
  - In Production
toc: true
---

# QuestDB as a Log Database: Write Application Logs into Time Series with ILP

A large share of application logs are timestamped, structured events — time-series data by nature. Storing logs in ELK or Loki means an entire set of components and real cost. Flip the idea: write logs as time-series events straight into QuestDB, one database that carries both metrics and logs, with old logs dropped automatically by partition retention. This post lays out a log pipeline that actually ships.

## 1. Modeling: What a Log Looks Like

Break a log entry into three kinds of fields:

- **Tags (SYMBOL)**: `service`, `host`, `level`, `endpoint`. Low cardinality, and the things you aggregate and filter on.
- **Values (VARCHAR / numeric)**: `message` (text), `latency_ms` (duration).
- **Time**: when the log happened, i.e. `ts`.

Create the table:

```sql
CREATE TABLE logs (
    ts TIMESTAMP DEFAULT now(),
    service SYMBOL,
    host SYMBOL,
    level SYMBOL,
    endpoint SYMBOL,
    latency_ms DOUBLE,
    message VARCHAR
) PARTITION BY DAY RETENTION 14;
```

`RETENTION 14` means keep 14 days of logs; older partitions are dropped automatically.

## 2. Write Logs with ILP

Each log becomes one Line Protocol line: tags first, fields after:

```
logs,service=checkout,host=web-03,level=ERROR,endpoint=/pay latency_ms=812 message="payment timeout, retry 2" 1729824000000000000
```

When a `message` contains commas or quotes, wrap the value in quotes. Batch write:

```python
import urllib.request

lines = [
    'logs,service=checkout,host=web-01,level=INFO,endpoint=/pay latency_ms=42 message="order accepted"',
    'logs,service=checkout,host=web-03,level=ERROR,endpoint=/pay latency_ms=812 message="payment timeout, retry 2"',
    'logs,service=api,host=api-02,level=WARN,endpoint=/user latency_ms=190 message="slow query 300ms"',
]
body = "\n".join(lines).encode()
req = urllib.request.Request(
    "http://localhost:9009/",
    data=body,
    headers={"Content-Type": "text/plain"},
    method="POST",
)
with urllib.request.urlopen(req) as r:
    print(r.status)
```

## 3. Common Log Queries

```sql
-- The 100 most recent ERROR rows, newest first
SELECT ts, service, host, message
FROM logs
WHERE level = 'ERROR'
ORDER BY ts DESC
LIMIT 100;

-- Errors per service, per minute
SELECT service,
       count_if(level = 'ERROR') AS errors,
       count(*) AS total
FROM logs
SAMPLE BY 1m
ORDER BY errors DESC;

-- Average and 95th-percentile latency, broken out by endpoint
SELECT endpoint,
       AVG(latency_ms) AS avg_ms,
       percentile(latency_ms, 95) AS p95_ms
FROM logs
WHERE service = 'checkout'
  AND ts >= today_at(0)
GROUP BY endpoint;
```

To pin down which machine is jittering, rerun the same query with `GROUP BY host` instead of `GROUP BY endpoint`.

## 4. The Write Side: Pipe Application Logs In

You don't have to hand-roll curl. Python's `logging` module can flush straight to QuestDB through a Handler:

```python
import logging, urllib.request, time

class QuestDBHandler(logging.Handler):
    def __init__(self, url="http://localhost:9009/", service="checkout"):
        super().__init__()
        self.url, self.service = url, service
    def emit(self, record):
        msg = record.getMessage().replace('"', "'")
        line = (f'logs,service={self.service},host=web-01,'
                f'level={record.levelname},endpoint=/api '
                f'message="{msg}" {int(time.time()*1e9)}\n')
        req = urllib.request.Request(self.url, data=line.encode(),
                headers={"Content-Type": "text/plain"}, method="POST")
        urllib.request.urlopen(req)

logging.getLogger().addHandler(QuestDBHandler())
logging.error("payment timeout, retry 2")
```

In production, do not POST one request per log line. Batch a few hundred to a few thousand lines in memory before flushing, or route logs through a Kafka sink that QuestDB ingests — otherwise log-write latency will slow the application itself.

## 5. Error Rate and Simple Alerting

Compute a per-minute error rate and use it as an alerting trigger:

```sql
-- Error rate, one bucket per minute
SELECT count_if(level = 'ERROR') AS errors,
       count(*) AS total,
       round(100.0 * count_if(level = 'ERROR') / count(*), 2) AS err_pct
FROM logs
SAMPLE BY 1m;
```

Point a Grafana alert at `err_pct` (say > 5% for three consecutive minutes) and you have a working log-based alert. Keep the log-metric window at 1–5 minutes; a larger one dilutes the spike.

## 6. Three Pitfalls

1. **Do not make `message` a SYMBOL**: log text is nearly unique per line — classic high cardinality. It must be `VARCHAR`.
2. **Keep tag cardinality in check**: `endpoint` and `level` are fine; but if you turn `user_id` or `request_id` into tags, the SYMBOL dictionary explodes. Unique values belong in `message` or a VARCHAR field.
3. **Batch at high throughput**: one POST per line cannot sustain log volume. Accumulate hundreds to thousands of lines and write in batches, or route through a Kafka pipeline.

## 7. Versus a Dedicated Log Stack

QuestDB is not chasing full-text search or deep distributed tracing. It wins on: one database holding both metrics and logs, zero-ops old-data cleanup via `PARTITION BY + RETENTION`, plain SQL for queries, and direct Grafana panels. If your log volume outgrows that and you need full-text search or cross-service tracing, reach for a dedicated log stack then.

## 8. Retention and Disk

Logs are written fast and dropped fast. `PARTITION BY DAY RETENTION 14` means at most about 14 days of logs live on disk; from day 15 the old partitions vanish automatically. If your peak is high and you want to keep more, widen to `PARTITION BY MONTH` with a larger `RETENTION`; if three days is enough, just use `RETENTION 3`. Decide it at creation time and you never hand-drop partitions later. You can also chart "log volume over time" in Grafana to double-check that the retention window is not so short that data disappears early.

## What's Next

The next post covers `LATEST BY` for "the latest reading per device" in a single query — a great fit for current-state dashboards.
