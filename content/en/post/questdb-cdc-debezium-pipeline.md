---
title: "Piping Debezium CDC into QuestDB: Row Changes as Queryable Time-Series History"
description: "Capture PostgreSQL changes with Debezium, stream them through Kafka into QuestDB's official Kafka connector over QWP, and turn row-level changes into queryable time-series history. Covers ExtractNewRecordState flattening, Kafka-native timestamps for stable dedup, DEDUP UPSERT KEYS, a dead-letter queue, and SQL for dwell time and MTTR."
date: 2026-12-30
lastmod: 2026-12-30
slug: questdb-cdc-debezium-pipeline
tags:
  - QuestDB
  - CDC
  - Debezium
  - Kafka Connect
  - Change Data Capture
categories:
  - In Practice
toc: true
---

# Piping Debezium CDC into QuestDB: Row Changes as Queryable Time-Series History

A relational table only keeps the latest state: an order updated three times leaves one row behind. But many analytics questions are about the *process* — how long did this device sit in `fault`? How many hours did orders take from `created` to `shipped`? The answers live in the WAL/binlog. CDC (change data capture) extracts them, and QuestDB, an append-only time-series engine, is a natural home: one row per change, so the full state-transition sequence is queryable.

The official path is short:

```
PostgreSQL (WAL) -> Debezium (Kafka Connect) -> Kafka topic
      -> QuestDB Kafka connector (QWP, port 9000) -> QuestDB table
```

## 1. Why not a custom consumer

QuestDB ships an official Kafka connector (`io.questdb.kafka.QuestDBSinkConnector`, QWP-based since 0.24) that handles batching, reconnects, and offset management for you. Kafka-compatible systems such as Redpanda work too. Only reach for the Flink connector or a hand-rolled consumer when you need real transformations — multi-stream joins, windowed pre-aggregation.

## 2. Components

| Component | Version | Role |
|---|---|---|
| PostgreSQL | any CDC-replicable version | source of truth |
| Debezium | 2.x/3.x (shipped in the `debezium/connect` image) | capture WAL, emit to Kafka |
| Kafka | 3.6+ | buffer and replay |
| QuestDB | 10.0+ | time-series sink (QWP requires 10.x) |
| QuestDB Kafka connector | 0.24+ | consume Kafka, write QuestDB |

## 3. docker-compose skeleton

```yaml
services:
  questdb:
    image: questdb/questdb:10.3.0
    ports:
      - "9000:9000"   # REST / Web Console / QWP (WebSocket)
      - "8812:8812"   # PostgreSQL wire queries
    volumes:
      - ./qdb:/var/lib/questdb

  kafka:
    image: bitnami/kafka:latest        # single-node KRaft; use your cluster in prod
    environment:
      - KAFKA_KRAFT_CLUSTER_ID=Z2mz1
      - KAFKA_KRAFT_CONTROLLERS=bootstrap:9092
    ports:
      - "9092:9092"

  connect:
    image: debezium/connect:stable     # includes Debezium SMTs; pin a version in prod
    depends_on: [kafka]
    command: >
      sh -c 'echo "bootstrap.servers=kafka:9092" >> /tmp/standalone.properties &&
             kafka-connect-start.sh --connect-config /tmp/standalone.properties'
    ports:
      - "8083:8083"
```

## 4. Debezium: flatten the CDC envelope

Raw Debezium messages are a nested envelope (`before`/`after`/`source`/`op`). Written as-is, they'd produce `after_order_id` columns. Add the SMT that lifts the new state to the top level:

```json
{
  "name": "orders_cdc",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "pg", "database.port": "5432",
    "database.user": "cdc", "database.password": "cdc_pass",
    "table.include.list": "public.orders",
    "topic.prefix": "db", "schema.name": "public",
    "slot.name": "questdb_slot", "plugin.name": "pgoutput",
    "transforms": "ExtractNewRecordState",
    "transforms.ExtractNewRecordState.type":
      "org.apache.kafka.connect.transform.debezium.ExtractNewRecordState"
  }
}
```

Two things to note: with `schema.name` set, the topic is `db.public.orders`; and DELETE events are dropped by default — set Debezium's `delete.handling.mode=truncate` if you want to keep a trace of deletes.

## 5. QuestDB connector: message into a time-series table

Pre-create the target table in QuestDB (production should not rely on auto-creation; you control types and partitioning):

```sql
CREATE TABLE orders_events (
    ts        TIMESTAMP,
    order_id  BIGINT,
    old_state VARCHAR,
    new_state VARCHAR,
    operator  VARCHAR,
    op        VARCHAR
) TIMESTAMP(ts) PARTITION BY DAY
DEDUP UPSERT KEYS(ts, order_id, op);
```

Connector configuration (`questdb-connector.properties`):

```properties
name=questdb-sink
connector.class=io.questdb.kafka.QuestDBSinkConnector
client.conf.string=ws::addr=questdb:9000;
topics=db.public.orders
table=orders_events
key.converter=org.apache.kafka.connect.storage.StringConverter
value.converter=org.apache.kafka.connect.json.JsonConverter
value.converter.schemas.enable=false
include.key=false
timestamp.kafka.native=true
```

`timestamp.kafka.native=true` is the subtle part: it makes the Kafka message timestamp the designated timestamp. The default server-assigned timestamp changes on retry, which would make `ts` unstable inside the DEDUP key. Kafka-native timestamps survive redelivery, so `(ts, order_id, op)` dedupes deterministically.

## 6. Querying: dwell time and MTTR

```sql
-- transition sequence for one order
SELECT ts, order_id, new_state, op
FROM orders_events WHERE order_id = 1024 ORDER BY ts;

-- average time spent in each state
WITH spans AS (
  SELECT order_id, new_state,
         ts AS started,
         LEAD(ts) OVER (PARTITION BY order_id ORDER BY ts) AS next_ts
  FROM orders_events WHERE op IN ('i', 'u')
)
SELECT new_state,
       count() AS transitions,
       avg(next_ts - started) AS avg_dwell
FROM spans GROUP BY new_state;

-- down-event share per 5-minute bucket
SELECT ts,
       count(new_state) AS events,
       sum(IF(new_state = 'down', 1, 0)) AS down_events
FROM orders_events
SAMPLE BY 5m;
```

`LATEST ON ts PARTITION BY order_id` gives you the current state of every order whenever you need to reconcile against the source database.

## 7. Pitfall list

1. **Redelivery duplicates**: if the connection drops before QuestDB confirms a batch, the offset is not committed and the records are redelivered. `DEDUP UPSERT KEYS` absorbs the duplicates; keep the timestamp in the key sourced from the message or Kafka metadata.
2. **Kafka retention must cover outage windows**: uncommitted offsets whose records have expired cannot be recovered by any connector.
3. **JSON type inference**: a field that is sometimes an int and sometimes a float gets created as LONG and then fails on the double. Pre-create tables and pin fields with `doubles=volume,price`.
4. **Bad records must not stall the task**: configure a dead-letter queue (`errors.tolerance=all` plus `errors.deadletterqueue.topic.name=dlq-questdb`) so valid records keep flowing.
5. **Backpressure**: `qwp.max.inflight.rows` (default 150k) and `sf_max_total_bytes` (default 128 MiB) bound buffered rows; raise them on high-latency links.

## 8. Next steps

The official sample `kafka-questdb-connector-samples/stocks` is a complete Debezium-to-QuestDB CDC demo, and pairs well with the QuestDB blog post "Change Data Capture with QuestDB and Debezium". If you need windowed aggregation before ingestion, move to the Flink connector. The combination to remember: PostgreSQL holds current state, QuestDB holds the complete change history, and CDC is the bridge between them.
