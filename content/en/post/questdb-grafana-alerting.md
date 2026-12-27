---
title: "QuestDB and Grafana Alerting: From SAMPLE BY Aggregates to Threshold Alerts"
description: "A full QuestDB + Grafana alerting pipeline: Grafana reaches QuestDB port 8812 through the PostgreSQL plugin and runs SAMPLE BY aggregate queries, applies threshold plus for-duration checks, uses a z-score baseline for relative anomalies, and routes notifications to Slack or email. Includes datasource setup, alert SQL, de-bouncing, and five pitfalls."
date: 2026-12-27
lastmod: 2026-12-27
slug: questdb-grafana-alerting
tags:
  - QuestDB
  - Grafana
  - Alerting
  - Anomaly Detection
  - SAMPLE BY
categories:
  - In Practice
toc: true
---

# QuestDB and Grafana Alerting: From SAMPLE BY Aggregates to Threshold Alerts

A dashboard is only useful if someone is watching it. What you actually want is: when CPU stays elevated, when the error rate crosses a line, when p99 latency jumps, someone gets paged. QuestDB does not ship an alert engine - it stores the data fast and queries it fast, and alerting belongs to Grafana. The pipeline is: Grafana reaches QuestDB port 8812 through the PostgreSQL plugin, runs a `SAMPLE BY` aggregate query, applies a threshold plus a `for` duration, and routes the result to Slack, email, or a webhook.

This post covers the full chain: datasource setup, alert query SQL, thresholds and de-bouncing, a z-score baseline for relative anomalies, and notification routing - plus five pitfalls.

## One. Architecture: alert logic in Grafana, data in QuestDB

```
Grafana
  |- datasource (PostgreSQL plugin -> QuestDB 8812)
  |- alert: run SQL -> scalar -> threshold + for-duration -> OK / Pending / Alerting
  |- notification: route to Slack / email / PagerDuty / webhook
        |
        v  queried once per evaluation
  QuestDB (8812 PG wire, database root)
        |  stores the time series that SAMPLE BY can scan
```

The key insight: **QuestDB has no native alert engine.** The judgment (threshold, sustained duration, anomaly baseline) all lives on the Grafana side, where Grafana periodically runs a SQL statement against QuestDB as a datasource. The upside is that routing, escalation, silencing and channel management are all handled by Grafana; QuestDB just stores the data. The downside is that evaluation state lives in Grafana's own store, not in QuestDB.

## Two. Wire up the datasource first

Add a PostgreSQL datasource in Grafana (same wiring as the Postgres-wire post):

- Type: PostgreSQL
- Host: `localhost` (or the QuestDB container name)
- Port: `8812`
- Database: `root`
- User: `admin`
- Password: `admin`

Once added, run `SELECT count(*) FROM ticks` in the Query box to verify connectivity. QuestDB speaks the Postgres wire protocol, so the standard PG plugin connects directly - no dedicated QuestDB plugin is needed.

## Three. Threshold alerting: the basic kind

For a hard-threshold alert like "CPU average above 90% for 5 minutes":

```sql
-- alert query: the CPU average over the last 5 minutes
SELECT avg(load_avg_1m) FROM cpu_raw
WHERE timestamp > now() - INTERVAL 5 MINUTE
SAMPLE BY 1m;
```

Grafana alert condition: `result > 0.9`, with `for: 5m` (it must hold for five minutes before entering Alerting, to avoid a single spike). `SAMPLE BY 1m` folds the samples in that window down to a single scalar, and Grafana compares that scalar against the threshold.

Hard thresholds are simple and direct, but for a service whose normal load is already 0.8, a 0.9 line will false-alarm for weeks - which is where a baseline comes in.

## Four. Relative anomaly: a z-score baseline instead of a fixed line

The problem with a fixed threshold is that the "normal baseline" itself moves. More robust is to compare against history: is the last-5-minute value a few standard deviations away from the mean of the last hour? One SQL expresses it:

```sql
-- last-5-minute mean, as a z-score against the last-hour baseline
WITH base AS (
    SELECT avg(load_avg_1m) AS mu,
           stddev_samp(load_avg_1m) AS sd
    FROM cpu_raw
    WHERE timestamp > now() - INTERVAL 1 HOUR
      AND timestamp <= now() - INTERVAL 5 MINUTE
),
recent AS (
    SELECT avg(load_avg_1m) AS recent
    FROM cpu_raw
    WHERE timestamp > now() - INTERVAL 5 MINUTE
)
SELECT
    recent.recent,
    (recent.recent - base.mu) / nullif(base.sd, 0) AS z
FROM base, recent;
```

Alert condition: `z > 3` (three standard deviations from the baseline). A "normally high" service no longer false-alarms, and a jump from a normal 0.2 to 0.7 still fires. This z-score idea is the same one as in the anomaly-detection post; here it is wrapped into a single scalar Grafana can judge.

## Five. Notification routing

Grafana's alert state machine is `OK -> Pending -> Alerting -> (recovered) OK`, and the `for` duration sets the gate from `Pending` to `Alerting`. Once fired, it routes by notification policy:

- **Slack / email / webhook:** Grafana Contact Points, split by label (e.g. `service=payment`) so payment-service alerts hit the urgent channel and logging metrics hit a normal one.
- **PagerDuty / phone escalation:** for on-call, wire PagerDuty and split "work hours to Slack, off-hours to phone."
- **Silencing:** during release windows or known incidents, silence by label to avoid a wall of alerts.

Routing, escalation, and silencing are all managed on the Grafana side; QuestDB is not involved. That is the value of keeping alerting in Grafana.

## Six. Five pitfalls

1. **The alert query must return a scalar (one row, one column).** Grafana's threshold alert compares the query result against a threshold, so the query must fold to a single number. Use `SAMPLE BY` or `avg()` to get one row; do not `GROUP BY` into many rows. For per-row judgment, use Grafana's table alerts instead of mixing them in.
2. **Do not skip the `for` duration.** Without a sustained duration, a single noisy sample fires Alerting. Time-series data is noisy; `for: 5m` is the minimum de-bounce.
3. **Queries must be time-bounded and cheap.** Alerts run on a schedule; do not write a full-table scan. A bounded window like `WHERE timestamp > now() - INTERVAL 5 MINUTE`, combined with partition pruning, keeps the cost under control.
4. **The z-score denominator can divide by zero.** When `stddev_samp` is 0 (no historical variation), z goes infinite. Guard with `nullif(base.sd, 0)` so the denominator of zero does not fire an alert during a data gap.
5. **Do not stuff alert logic into QuestDB.** QuestDB has no native alerting; writing "if it exceeds then..." inside SQL just becomes a `SELECT` nobody executes. Judgment and routing stay in Grafana; QuestDB only supplies data.

## Seven. Next steps

- To see how to draw metric panels and compute p99, read the compression-and-retention and CDF-percentiles posts.
- For a concrete "latency spike" alert, apply the z-score from section four to `duration_s` and change the condition to `z > 3`.
- To wire on-call, replace the Contact Point in the Grafana notification policy with PagerDuty and route by service label to the owning on-call group.

A dashboard is for people to read; an alert is for watching in their place. QuestDB stores the data and queries it fast, and Grafana decides "when to call someone" - the two each own a segment, and together they form one complete observability chain.
