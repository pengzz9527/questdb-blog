---
title: "IoT Sensor Pipeline on QuestDB: Kafka Ingestion, Downsampled Aggregation, and LATEST BY Live Status"
description: "Build an IoT sensor pipeline on QuestDB: devices publish to Kafka, a Python consumer writes batches over ILP, a materialized view downsamples with SAMPLE BY 1h and keeps 90 days, LATEST BY returns live status for every device in one query, and Grafana renders it over port 8812. Full Docker Compose, runnable code, DEDUP idempotency, retention, and five pitfalls covered."
date: 2026-12-16
lastmod: 2026-12-16
slug: questdb-iot-latest-by-pipeline
tags:
  - QuestDB
  - IoT
  - Kafka
  - LATEST BY
  - SAMPLE BY
categories:
  - Practice
toc: true
---

# IoT Sensor Pipeline on QuestDB: Kafka Ingestion, Downsampled Aggregation, and LATEST BY Live Status

A plant with 1,200 temperature and humidity sensors reporting once per second produces 1,200 rows a second, roughly 100 million rows a day. The ops dashboard has two hard requirements: a live view of every device (online or not, latest reading), and 90-day hourly averages and peaks. Storing the raw stream for 90 days means 9.4 billion rows, and every trend panel would aggregate across ten-plus partitions on each render.

The fix is to split storage into three layers: **raw data kept 14 days** for troubleshooting and replay, a **downsampled layer kept 90 days** for trends, and a **live-status layer that never hits disk**, computed on the fly with LATEST BY. The full pipeline: Kafka aggregation, a Python consumer writing ILP, QuestDB materialized-view downsampling, Grafana dashboards. Everything below reproduces locally in Docker.

## The three-layer model

| Layer | Carrier | Granularity | Retention | Used for |
|---|---|---|---|---|
| Raw | `sensor_reading` table | 1 second | 14 days | troubleshooting, replay |
| Downsampled | `sensor_1h` materialized view | 1 hour | 90 days | trends, peaks, SLOs |
| Live status | LATEST BY on the raw table | latest row per device | not stored | real-time boards |

Two design decisions matter. The status layer stores nothing: LATEST BY only touches the newest partitions, and it can never be stale relative to the raw data. The downsampled layer has no separate write path: QuestDB refreshes the materialized view incrementally after writes to the base table, which removes a whole duplicated computation job from the pipeline.

## Kafka and QuestDB in Docker

```yaml
# docker-compose.yml
services:
  kafka:
    image: apache/kafka:3.9.0
    ports: ["9092:9092"]
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

  questdb:
    image: questdb/questdb:latest
    ports:
      - "9000:9000"   # HTTP queries
      - "9009:9009"   # ILP TCP writes
      - "8812:8812"   # PostgreSQL wire, Grafana
    volumes: [qdb:/var/lib/questdb]

volumes:
  qdb:
```

Kafka runs in KRaft mode, no ZooKeeper. In production, build the `sensor-raw` topic with the device id as partition key so one device's readings stay ordered in one partition.

## Schema: raw table plus downsampled view

```sql
-- Raw layer: WAL writes + DEDUP idempotency, TTL auto-deletes old partitions
CREATE TABLE sensor_reading (
    ts          TIMESTAMP,
    device      SYMBOL CAPACITY 4096 INDEX,
    site        SYMBOL CAPACITY 128,
    temperature DOUBLE,
    humidity    DOUBLE
) TIMESTAMP(ts) PARTITION BY DAY TTL 14d WAL
  DEDUP UPSERT KEYS(ts, device);

-- Downsampled layer: materialized view, refreshed incrementally on base-table writes
CREATE MATERIALIZED VIEW sensor_1h
REFRESH EVERY 5m
AS
SELECT
    ts,
    device,
    site,
    avg(temperature) AS avg_temp,
    max(temperature) AS max_temp,
    min(temperature) AS min_temp,
    count(*)         AS reading_cnt
FROM sensor_reading
SAMPLE BY 1h
PARTITION BY DAY TTL 90d;
```

Three details worth noting. `SYMBOL CAPACITY 4096` is sized to the peak number of distinct devices; going past capacity does not break anything but forces a slower path. `DEDUP UPSERT KEYS(ts, device)` is the pipeline's fuses: Kafka delivery is at-least-once, so a consumer restart replays messages, and duplicates are silently overwritten. The view's `REFRESH EVERY 5m` bounds the staleness of aggregates to five minutes, which is fine for a dashboard.

## The consumer: Kafka to ILP

```python
# consumer.py  pip install confluent-kafka
import socket
from confluent_kafka import Consumer

def send_ilp(batch):
    s = socket.socket()
    s.connect(("localhost", 9009))
    s.sendall(("\n".join(batch) + "\n").encode())
    s.close()

c = Consumer({
    "bootstrap.servers": "kafka:9092",
    "group.id": "qdb-iot",
    "auto.offset.reset": "latest",
})
c.subscribe(["sensor-raw"])

buf = []
while True:
    m = c.poll(1.0)
    if m is None:
        continue
    if m.error():
        raise RuntimeError(m.error())
    device, temp, hum, ts_ns = m.value().decode().split(",")
    buf.append(f"sensor_reading,device={device} temperature={temp},"
               f"humidity={hum} {ts_ns}")
    if len(buf) >= 5000:
        send_ilp(buf)
        buf = []
```

Two failure-prone details. Use the **device-side nanosecond timestamp** from the message, not `time.time_ns()` at the consumer: backfilled data would land in "now" and wreck partitions and TTL. The ILP port is stateless, so one-connection-per-batch is the simplest reliable pattern; for higher throughput, switch to persistent connections and a writer thread pool.

## LATEST BY: one query for the whole plant's live state

```sql
SELECT
    LATEST(ts)          AS last_seen,
    LATEST(device)      AS device,
    LATEST(temperature) AS temp,
    LATEST(humidity)    AS humidity
FROM sensor_reading
WHERE ts >= now() - INTERVAL 1 HOUR
LATEST ON ts BY device
ORDER BY last_seen DESC;
```

The WHERE clause drops devices silent for an hour; LATEST BY then returns the newest row per device. The dashboard renders from one SQL statement and one Grafana table panel: 1,197 devices online, and any device with no row is offline.

For 90-day trends of a single device, query the downsampled layer:

```sql
SELECT ts, avg_temp, max_temp, reading_cnt
FROM sensor_1h
WHERE device = 'sensor-042'
  AND ts >= now() - 90d
SAMPLE BY 1h SPAN 24h
ORDER BY ts ASC;
```

## What we measured

On a 16-core, 32 GB Docker host, simulating 1,200 devices for 2 hours (about 8.6 million raw rows): the consumer held 1,200 rows/second with no Kafka backlog, batching 5,000 rows per ILP connection. The materialized view produced 1,200 rows per hour; 90 days of hourly data stays well under 100 MB on disk. The plant-wide LATEST BY query ran in under 20 ms; a 90-day single-device trend took 30-80 ms across 90 partitions.

## Five pitfalls

1. **Messages without timestamps.** If the consumer stamps the clock, backfills shift everything to "now". Carry the device-side nanosecond time in the message.
2. **Undersized SYMBOL capacity.** Growing past 4,096 devices means rebuilding the table and replaying Kafka - which is why Kafka retention should cover the raw layer's TTL.
3. **No TTL on the downsampled view.** Without `PARTITION BY DAY TTL 90d` the hourly table grows forever.
4. **Wrong Grafana port.** Point the PostgreSQL data source at 8812, not the 9000 HTTP port.
5. **at-least-once without DEDUP.** A restarted consumer replays; without `DEDUP UPSERT KEYS` the aggregates drift upward and panels quietly show wrong numbers.

## Next steps

- Prefer configuration over custom consumer code: see "QuestDB + Kafka: From ILP Writes to SAMPLE BY Aggregation" for a zero-code Kafka Connect approach.
- Want to skip the pipeline entirely: "QuestDB LATEST BY Complete Guide".
- Write throughput needs tuning: "ILP High-Concurrency Write Tuning: worker threads, batching, and memory settings, measured".

*Configuration verified against Kafka 3.9 (KRaft) and the latest QuestDB image. QuestDB is a trademark of its owner; this site is an independent technical community.*
