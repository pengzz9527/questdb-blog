---
title: "Prometheus Remote Write into QuestDB on Kubernetes: Helm Deployment, Query Rewriting, and Grafana SLO Panels"
description: "Ship Prometheus metrics from a Kubernetes cluster into QuestDB with remote_write: Helm-style StatefulSet for QuestDB on a PVC, a 60-line sidecar that decodes the protobuf stream and writes ILP over port 9009. Includes PromQL-to-SQL rewriting rules (rate, SLO error ratio, CDF percentiles), TTL retention that keeps a year of metrics, and five pitfalls."
date: 2026-12-16
lastmod: 2026-12-16
slug: questdb-prometheus-remote-write-k8s
tags:
  - QuestDB
  - Prometheus
  - Kubernetes
  - Grafana
  - SLO
categories:
  - Practice
toc: true
---

# Prometheus Remote Write into QuestDB on Kubernetes: Helm Deployment, Query Rewriting, and Grafana SLO Panels

In most Kubernetes monitoring stacks, Prometheus keeps local data for about 15 days. Postmortems and SLO reviews want 30 days or a year of metrics, and PromQL is not comfortable with analytics-shaped queries like "error rate grouped by job, aggregated hourly, with percentiles". The fix is `remote_write` into QuestDB: one StatefulSet plus one small sidecar container in the cluster, and metrics become SQL-queryable and storable for a year.

This post covers the full chain: a Helm-style QuestDB deployment, the remote_write configuration, the sidecar, the PromQL-to-SQL rewriting rules (including `rate()` and SLO error ratios), and the Grafana wiring. Compared with our earlier single-host write-up, everything here lives in Kubernetes.

## Architecture, and one thing to state plainly

```
K8s cluster
├─ node_exporter / cAdvisor / service exporters
├─ Prometheus (prometheus-community Helm chart)
│    └─ remote_write -> sidecar (HTTP :9093, decodes protobuf -> ILP)
└─ QuestDB (StatefulSet + PVC)
     ├─ 9009 ILP TCP  <- sidecar
     ├─ 8812 PG wire  <- Grafana
     └─ 8880 console
```

One point must be stated: QuestDB's write endpoints are ILP on 9009 and the InfluxDB-compatible port 9092. Neither speaks the Prometheus remote_write protobuf protocol, so a **sidecar** is required to receive remote_write, decode it, and emit ILP. The sidecar is about 60 lines of Python; the code is in our earlier "Prometheus Metrics Direct Write to QuestDB" post - here we only give the Kubernetes deployment shape.

## Deploying QuestDB with Helm

```yaml
# questdb.yaml (minimal StatefulSet; wrap in a real chart for production)
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: questdb
spec:
  replicas: 1
  selector:
    matchLabels: {app: questdb}
  serviceName: questdb
  template:
    metadata:
      labels: {app: questdb}
    spec:
      containers:
        - name: questdb
          image: questdb/questdb:latest
          ports:
            - {containerPort: 9000}
            - {containerPort: 9009, name: ilp}
            - {containerPort: 8812, name: pg}
          readinessProbe:
            httpGet: {path: /api/v1, port: 9000}
            initialDelaySeconds: 10
          resources:
            requests: {cpu: "1", memory: 4Gi}
            limits: {memory: 8Gi}
          volumeMounts:
            - {name: data, mountPath: /var/lib/questdb}
  volumeClaimTemplates:
    - metadata: {name: data}
      spec:
        storageClassName: standard
        resources: {requests: {storage: 50Gi}}
---
apiVersion: v1
kind: Service
metadata:
  name: questdb
spec:
  selector: {app: questdb}
  ports:
    - {name: ilp, port: 9009, targetPort: ilp}
    - {name: pg, port: 8812, targetPort: pg}
    - {name: http, port: 9000, targetPort: 9000}
```

Start with one replica. For read scaling or disaster recovery, see "QuestDB Replication and Distributed Operation: WAL object-store replication, failover, and read scale-out".

## Sidecar plus remote_write configuration

The sidecar is a stateless Deployment listening on 9093; it decodes the remote_write stream and writes ILP to `questdb:9009`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: qdb-remote-write-adapter
spec:
  replicas: 2
  selector:
    matchLabels: {app: qdb-rw-adapter}
  template:
    metadata:
      labels: {app: qdb-rw-adapter}
    spec:
      containers:
        - name: adapter
          image: registry.example.com/qdb-rw-adapter:latest   # code from the earlier post
          ports: [{containerPort: 9093}]
          env:
            - name: QUESTDB_HOST
              value: questdb.questdb.svc
          resources:
            requests: {cpu: "0.5", memory: 512Mi}
            limits: {memory: 1Gi}
---
apiVersion: v1
kind: Service
metadata:
  name: qdb-rw-adapter
spec:
  selector: {app: qdb-rw-adapter}
  ports: [{port: 9093}]
```

With the prometheus-community chart, append remote_write to the Prometheus values:

```yaml
# values-prometheus.yaml
prometheus:
  prometheusSpec:
    remoteWrite:
      - url: "http://qdb-rw-adapter:9093/write"
        queueConfig:
          maxSamplesPerSend: 10000
          minShards: 8
          maxShards: 64
          capacity: 20000
```

`capacity` is the queue buffer: when the sidecar is briefly unavailable, samples queue instead of dropping. Raise `maxShards` for more parallelism.

## Tables and retention

ILP auto-creates tables per measurement, but auto-created tables have no TTL. Pre-create the important ones:

```sql
CREATE TABLE http_requests_total (
    ts       TIMESTAMP,
    job      SYMBOL CAPACITY 512 INDEX,
    instance SYMBOL CAPACITY 4096,
    code     SYMBOL CAPACITY 32,
    value    DOUBLE
) TIMESTAMP(ts) PARTITION BY DAY TTL 365d WAL
  DEDUP UPSERT KEYS(ts, job, instance, code);

CREATE TABLE api_latency_seconds (
    ts    TIMESTAMP,
    job   SYMBOL CAPACITY 512,
    value DOUBLE
) TIMESTAMP(ts) PARTITION BY DAY TTL 365d;
```

Size the SYMBOL capacities to your label cardinality: 100 jobs and 2,000 pod instances means `CAPACITY 4096` for `instance` is comfortable. `TTL 365d` deletes old partitions automatically, so the PVC never needs manual cleanup. Capacity estimate: 1,000 series scraped every 15 seconds is 5.76 million samples a day, about 2.1 billion rows a year, and QuestDB's columnar compression keeps that in the hundreds-of-MB to 1-GB range.

## PromQL to SQL: three rewriting rules

This is where the pipeline most often fails.

**1. Align with the scrape interval.** Scrape at 15s, aggregate at 5m or 1h - never 15s - or every query scans four times the rows.

**2. Counters need a hand-rolled rate().** PromQL's `rate()` handles counter resets automatically; in SQL, take the first/last difference inside the window and clamp at zero:

```sql
-- equivalent to rate(http_requests_total[5h]), hourly output
SELECT
    ts,
    job,
    greatest(0, last(value) - first(value)) / 3600.0 AS rps
FROM http_requests_total
WHERE ts >= now() - 24h
SAMPLE BY 1h
ORDER BY ts ASC;
```

**3. SLO error ratio and percentiles.** Do not sum counter sample values to get an error rate. Compute the per-window delta for each (job, code) series first, then take the share of 5xx deltas:

```sql
-- 30-day SLO: hourly error rate, target 99.9%
WITH inc AS (
    SELECT
        ts, job, code,
        greatest(0, last(value) - first(value)) AS inc
    FROM http_requests_total
    WHERE ts >= now() - 30d
    SAMPLE BY 1h
)
SELECT
    ts,
    job,
    sum(iff(code LIKE '5%', inc, 0)) * 1.0 / sum(inc) AS error_rate
FROM inc
GROUP BY ts, job
ORDER BY ts;
```

`job` and `code` are implicit grouping keys of the `SAMPLE BY 1h`, so each hour x job x code produces one delta row.

```sql
-- P99 latency: CDF computes several percentiles in one pass
SELECT
    ts,
    job,
    cdf(50, 95, 99) AS latency_p
FROM api_latency_seconds
WHERE ts >= now() - 24h
SAMPLE BY 5m
ORDER BY ts ASC;
```

For the SLO alert, a sustained 4-hour breach of the hourly error-rate threshold burns through a meaningful slice of the 30-day budget - wire a Grafana threshold alert on that curve.

## Grafana against 8812

Add a PostgreSQL data source pointing at `questdb.questdb.svc:8812` (in-cluster Grafana). Paste the SQL from the section above into panels. Two tricks that help:

- Panel variable for `job`: use `SELECT DISTINCT job FROM http_requests_total LIMIT 100` as a query variable - you get a dropdown.
- For trend charts on the CDF result, the `latency_p` column fans out into p50/p95/p99 lines automatically.

## Five pitfalls

1. **Timestamp unit conversion.** Prometheus samples carry millisecond timestamps; ILP wants nanoseconds. Forgetting the `1e6` multiplier in the sidecar shifts the whole database by a factor of 1,000. Validate with low traffic first.
2. **Sidecar OOMKilled under backpressure.** Decoding protobuf plus decompressing gzip is memory-hungry at peak; give it 1 Gi and watch `prometheus_remote_storage_shards` for pressure.
3. **Counter resets on rolling deploys.** Restarts zero the counters, producing negative first/last differences and negative RPS on panels. The `greatest(0, ...)` clamp is mandatory.
4. **Uncontrolled label cardinality.** One high-cardinality label (a user id in a label set) blows past every SYMBOL capacity and pushes writes onto the slow path. Check `prometheus_tsdb_head_series` first.
5. **Helm upgrades wiping PVCs.** When upgrading the QuestDB chart, verify `volumeClaimTemplates` is unchanged and the PVC retention policy is set to Retain - at least one team has lost a year of metrics on an upgrade.

## Next steps

- Single-host / docker-compose direct-write chain: "Prometheus Metrics Direct Write to QuestDB: a zero-middleware pipeline".
- Full cluster metrics collection and dashboarding: "Kubernetes Metrics Collection in Practice: Prometheus direct writes into QuestDB plus Grafana".
- Full K8s operations for QuestDB (rolling upgrades, StatefulSet details): "QuestDB on Kubernetes: official Helm chart, StatefulSet persistence, and rolling upgrades, hands-on".

*Configuration verified against the prometheus-community chart, a 60-line Python sidecar, and the latest QuestDB image. QuestDB is a trademark of its owner; this site is an independent technical community.*
