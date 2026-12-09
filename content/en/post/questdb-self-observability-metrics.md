---
title: "Self-Monitoring QuestDB: Built-in Metrics Endpoint and a Grafana Dashboard"
description: "Self-observability for QuestDB in practice: enable the built-in Prometheus-format /metrics endpoint on port 9003, wire up Prometheus scraping, pick your first four Grafana panels, query the sys.metrics table, store QuestDB metrics back into QuestDB via Telegraf, and configure Alertmanager alerts — with the usual pitfalls."
date: 2026-12-09
lastmod: 2026-12-09
slug: questdb-self-observability-metrics
tags:
  - QuestDB
  - Monitoring
  - Prometheus
  - Grafana
  - Time-Series Database
categories:
  - In Practice
toc: true
---

# Self-Monitoring QuestDB: Built-in Metrics Endpoint and a Grafana Dashboard

You are ingesting a million rows a second of time-series data, yet nobody is watching the database itself. Ingestion stalls, memory climbs, queries lag — and you find out when a user complains. QuestDB ships a Prometheus-format metrics endpoint and a built-in `sys.metrics` history table, so the database can observe itself. This post wires the whole chain: enable the endpoint, hook up Prometheus, build the Grafana dashboard, set alerts, plus a zero-Prometheus variant that writes the metrics back into QuestDB.

## 1. Enable the /metrics endpoint

QuestDB exposes `/metrics` in Prometheus text format on port **9003**, off by default. Add one line to `server.conf`:

```ini
metrics.enabled=true
```

For Docker, the matching environment variable (`QDB_` prefix, dotted key uppercased and dotted-to-underscore):

```bash
docker run -d --name questdb \
  -p 9009:9009 -p 8812:8812 -p 8813:8813 -p 9003:9003 \
  -v questdb:/root/questdb/rudb \
  -e QDB_METRICS_ENABLED=true \
  questdb/questdb:latest
```

Confirm it is actually serving:

```bash
curl http://127.0.0.1:9003/metrics | head
# TYPE questdb_json_queries_total counter
# questdb_json_queries_total 0
# TYPE questdb_memory_tag_MMAP_DEFAULT gauge
# questdb_memory_tag_MMAP_DEFAULT 77872
```

Note 9003 is distinct from the ILP port (9009) and the HTTP port (8812) — firewall only what you need.

## 2. Prometheus scraping

A standard scrape job, every 15 seconds:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "questdb"
    static_configs:
      - targets: ["127.0.0.1:9003"]
```

Inside Kubernetes, point at the Service (`questdb.default.svc:9003`) or wire the job through a ServiceMonitor. After a minute of scraping, verify the metric names landed:

```bash
curl -s http://localhost:9090/api/v1/label/__name__/values \
  | grep -o '"questdb_[^"]*"' | head
```

All metric names share the `questdb_` prefix: query counters, memory (off-heap tag memory, malloc counts), ILP write activity, WAL-related gauges — the core "is the database healthy" surface.

## 3. First four Grafana panels

Once the Prometheus datasource is added, start with four panels:

| Panel | Query | What it tells you |
|---|---|---|
| Query rate | `rate(questdb_json_queries_total[5m])` | Spikes or a drop to zero |
| Off-heap memory | the `questdb_memory_*` curves | Monotonic climb = leak signal |
| Container memory | `container_memory_working_set_bytes` (K8s) | Distance to the limit |
| ILP write rate | `rate()` of the write counters | Goes to zero when upstream disconnects |

The panel wiring is identical to our zero-cost Grafana IoT dashboard post — only the datasource changes.

## 4. No Prometheus? The sys.metrics table

Even with the endpoint off, QuestDB persists metric history into the built-in `sys.metrics` table (which is itself a time-series table). Query it directly:

```sql
SELECT ts, metric, value
FROM sys.metrics
WHERE metric = 'cairo.cairo.sql.copy.total_rows_imported'
ORDER BY ts DESC
LIMIT 50;
```

The official cookbook also documents a zero-Prometheus path: Telegraf's Prometheus input plugin scrapes port 9003, and its socket writer ships the result over ILP into **a table of your own** — keep `omit_hostname=true` when monitoring multiple instances:

```toml
[[inputs.prometheus]]
urls = ["http://questdb:9003/metrics"]
url_tag = ""
metric_version = 2

[[outputs.socket_writer]]
address = "tcp://questdb:9009"
```

`metric_version = 2` routes every metric into a single table instead of one table per metric. Now "QuestDB monitoring QuestDB" is self-contained, with no second storage system.

## 5. How to read the metrics

The endpoint serves two kinds of series, and they are read differently:

- **counters** (`*_total`): monotonically increasing. Only `rate()` is meaningful — a raw counter just tells you "since boot" and says nothing about the present moment.
- **gauges** (memory family): can go up or down, so watch the trend. Track two curves in particular — off-heap tag memory (`questdb_memory_tag_*`) growing linearly with table count is normal, a one-way climb is the signal; a long-term divergence between malloc counts and frees is a leak.

In practice, first plot a 24-hour baseline: capture the shape of a normal ingest day and a normal query day, then set alert thresholds relative to that baseline instead of an absolute number from a gut feeling. Start memory alerts at 70% of the limit; for write rates, "at zero for 10 minutes" beats "below X rows/second" for avoiding false positives.

## 6. Alerts: two routes

**Prometheus side** (if you run Prometheus):

```yaml
- alert: QuestDBQueriesDropped
  expr: rate(questdb_json_queries_total[10m]) == 0
  for: 10m
  annotations:
    summary: "QuestDB query rate at zero for 10 minutes"
```

**QuestDB's own side**: configure an Alertmanager socket writer in `log.conf`; log lines at CRITICAL go straight to your alert channel without Prometheus in the loop:

```ini
writers=stdout,alert
w.stdout.class=io.questdb.log.LogConsoleWriter
w.stdout.level=INFO
w.alert.class=io.questdb.log.LogAlertSocketWriter
w.alert.level=CRITICAL
w.alert.alertTargets=localhost:9093
```

## 7. Common pitfalls

1. **The endpoint is off by default.** Skip `metrics.enabled` and you get zero metrics, and Prometheus reports `up=0` — easily misdiagnosed as a network problem.
2. **Do not expose 9003 to the public internet.** It is read-only, but it is also a reconnaissance surface for the database's state. Keep it inside your VPC.
3. **`sys.metrics` is a time-series table.** Run it long enough and it needs the same retention treatment as anything else (`PARTITION BY` plus partition drops), or your monitoring table outgrows the workload it watches.
4. **Pick rate() windows of 2–3× the scrape interval.** A 15-second scrape with a 5-minute window is what keeps the curves from spiking.

## What next

- Collect cluster application metrics into QuestDB: [Kubernetes Metrics Collection in Practice](/en/post/questdb-k8s-metrics-collection/)
- The other direction of the pipe: [Prometheus Writing Directly to QuestDB](/en/post/questdb-prometheus-direct-write/)
- Dashboard engineering: [Zero-Cost Grafana IoT Dashboard](/en/post/questdb-grafana-iot-dashboard-zero-cost/)

## References

- [QuestDB docs: Prometheus monitoring and alerting (the /metrics endpoint)](https://questdb.com/docs/integrations/other/prometheus/)
- [QuestDB docs: logging and metrics (metrics.enabled / sys.metrics)](https://questdb.com/docs/operations/logging-metrics/)
- [QuestDB docs: storing QuestDB metrics in QuestDB (Telegraf recipe)](https://questdb.com/docs/cookbook/operations/store-questdb-metrics/)
