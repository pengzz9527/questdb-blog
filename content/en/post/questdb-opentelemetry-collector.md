---
title: "Writing OpenTelemetry APM Metrics into QuestDB with the Collector"
description: "Ship OpenTelemetry metrics into QuestDB: the Collector ingests OTLP and pushes them via the prometheusremotewrite exporter to QuestDB port 9002, turning APM latency, throughput and error rates into SQL. Includes collector config, table layout, p99 and RED queries, a Grafana panel, and five pitfalls on cardinality and sampling."
date: 2026-12-27
lastmod: 2026-12-27
slug: questdb-opentelemetry-collector
tags:
  - QuestDB
  - OpenTelemetry
  - Observability
  - APM
  - Grafana
categories:
  - In Practice
toc: true
---

# Writing OpenTelemetry APM Metrics into QuestDB with the Collector

Your services are instrumented with the OpenTelemetry SDK. Metrics, traces and logs all land in a Collector. But where do they live long-term? Jaeger keeps spans, Prometheus keeps roughly fifteen days, and Elasticsearch is heavy and expensive. If you want a place where observability data is SQL-queryable, retained for a year, and compressed hard, a time-series database is the natural home. QuestDB slots in as the long-term store behind the OpenTelemetry Collector.

This post covers the full chain: the Collector receives data over OTLP, the `prometheusremotewrite` exporter pushes metrics into QuestDB's remote-write port 9002, and your APM numbers become plain SQL. You also get the trace-side approach, p99 and RED queries, a Grafana panel, and the cardinality and sampling traps that bite in practice.

## One. What QuestDB is for in this pipeline

```
Service (OTel SDK)
   |  OTLP (gRPC 4317 / HTTP 4318)
   v
OpenTelemetry Collector
   |- receivers: otlp
   |- processors: memory_limiter / batch / tail sampling
   |- exporters:
        |- prometheusremotewrite --> QuestDB :9002 (metrics)
        |- questdb (contrib, spans/logs)
                                      |
                                      v
                          QuestDB (9009 ILP / 8812 PG / 9002 RW)
                              |- 8812  <-- Grafana (PG plugin)
                              |- 9002  <-- Collector remote write
```

Two things to state plainly.

First, QuestDB's native entry point for metrics is the Prometheus remote-write protocol, on port 9002. It does not speak OTLP, so a Collector in the middle rewrites OTel metrics into Prometheus semantics (OTel metric names are mapped to underscore-separated names). The `prometheusremotewrite` exporter does exactly that.

Second, traces and logs are a separate matter. The metric path over 9002 is the supported primary route. For spans, the community contrib `questdb` exporter writes spans into QuestDB tables; I give the idea and a config skeleton here, but check the contrib docs for the exact fields, because its config keys have changed between versions.

## Two. Bring up a QuestDB instance

```bash
docker run -d --name questdb \
  -p 9009:9009 -p 9002:9002 -p 8812:8812 -p 8880:8880 \
  -v $(pwd)/questdb_data:/var/lib/questdb/root \
  -e QUESTDB_ROOT=questdb -e QUESTDB_ADMIN_PASSWORD=admin \
  questdb/questdb:latest
```

Port 9009 is ILP, 9002 is Prometheus remote-write, 8812 is the Postgres wire protocol, 8880 is the web console. This post only uses 9002 and 8812.

## Three. Configure the Collector

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    limit_mib: 512
    spike_limit_mib: 128
  batch:
    timeout: 5s
    send_batch_size: 1024

exporters:
  # metrics: to Prometheus semantics, remote-write into QuestDB 9002
  prometheusremotewrite:
    remote_write:
      endpoint: "http://localhost:9002/"
  # traces: contrib questdb exporter (fields per contrib docs)
  questdb:
    endpoint: "http://localhost:9009"

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheusremotewrite]
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [questdb]
```

The `prometheusremotewrite` config key has moved between Collector versions: newer builds use `remote_write.endpoint`, older ones a top-level `endpoint`. If you get an "unknown field" error, match the key to the schema of your specific version instead of copy-pasting blindly.

Start the Collector:

```bash
docker run -d --name otelcol -p 4317:4317 -p 4318:4318 \
  -v $(pwd)/otel-collector-config.yaml:/etc/otelcol/config.yaml \
  otel/opentelemetry-collector-contrib:latest \
  --config /etc/otelcol/config.yaml
```

## Four. What lands in QuestDB

After `prometheusremotewrite` writes in, QuestDB creates a table per metric name and turns resource attributes into columns. A latency histogram, for example, looks like this:

```sql
SHOW TABLES;
-- e.g. http_server_duration_bucket / http_server_duration_count ...

SELECT * FROM http_server_duration_bucket
WHERE timestamp > now() - INTERVAL 10 MINUTE
ORDER BY timestamp DESC
LIMIT 20;
```

Resource attributes (`service.name`, `http.request.method`, etc.) are mapped to underscore column names, and dots in metric names become underscores. Table and column names vary by what you actually have, so run `SHOW COLUMNS FROM <table>` first and line up the names.

## Five. Turn metrics into analytics

With the tables in place, the usual APM numbers come out of SQL:

```sql
-- p99 latency over the last hour (cumulative buckets, or _quantile if already stored)
SELECT
    service_name,
    http_request_method,
    percentile_cont(0.99)(value) OVER (ORDER BY timestamp) AS p99
FROM http_server_duration_bucket
WHERE timestamp > now() - INTERVAL 1 HOUR
SAMPLE BY 1m;

-- The RED trio: Rate / Errors / Duration, grouped by service
SELECT
    service_name,
    sum(rate)                              AS requests_per_sec,
    avg(duration_s)                         AS avg_duration,
    sum(error_count) / nullif(sum(rate),0)  AS error_ratio
FROM apm_metrics_1m
WHERE timestamp > now() - INTERVAL 15 MINUTE
SAMPLE BY 1m;
```

Percentiles come from `percentile_cont` plus `SAMPLE BY`, the same pattern as the CDF-percentiles post. The point is that these queries run directly on QuestDB, where data can live for a long time, and the analytics-shaped query that PromQL handles poorly - "group by service, aggregate hourly, then take p99" - is just ordinary SQL here.

## Six. Grafana panel

Point a Grafana PostgreSQL datasource at QuestDB port 8812 (as in the Postgres-wire post: host `localhost`, port `8812`, database `root`, user `admin`). Panel query:

```sql
SELECT timestamp, p99 FROM (
  SELECT timestamp, percentile_cont(0.99)(value) AS p99
  FROM http_server_duration_bucket
  WHERE timestamp > $__timeFilter(timestamp)
  SAMPLE BY 1m
) ORDER BY timestamp;
```

Overlay error rate, QPS and latency on one dashboard and you have a minimal usable APM view.

## Seven. Five pitfalls

1. **High-cardinality resource attributes.** Things like `pod.name` or `trace.id`, which are unique per request, will explode cardinality and wreck compression if they become columns. Demote or drop them in the Collector with the `resource`/`attributes` processors and keep only low-cardinality dimensions.
2. **Histograms vs summaries.** OTel ships histograms (buckets) by default; p99 has to be computed in QuestDB with `percentile_cont` over the buckets. If the upstream already emits summaries (`_quantile` metrics), querying those is easier, but summaries do not aggregate correctly across instances.
3. **Collector memory.** With many metrics, omitting `memory_limiter` will OOM the Collector. Start at 512 MiB and watch `otelcol_processor_refused_items` before tuning.
4. **Span table fields change by version.** The contrib `questdb` exporter's config keys are not stable; check the docs for the contrib version you run instead of trusting an old example.
5. **9002 is not 9009.** The remote-write endpoint is 9002 (Prometheus semantics); ILP is 9009. `prometheusremotewrite` points at 9002, not 9009, or it will not connect.

## Eight. Next steps

- To add percentile retention and hot/cold tiering to the metrics, see the time-series compression and retention post.
- To auto-alert on a latency spike instead of only drawing panels, see the QuestDB + Grafana alerting post.
- To store traces fully and do call-chain analysis, use the contrib `questdb` exporter to write spans into a table, then align metric and span timestamps with an `ASOF JOIN`.

OpenTelemetry makes sure you collect everything; QuestDB makes sure it is stored for a long time and queried fast. The Collector in between is the bridge between the two rivers.
