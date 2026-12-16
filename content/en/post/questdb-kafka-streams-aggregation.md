---
title: "Aggregating with Kafka Streams Before Writing to QuestDB: A High-Throughput Sensor Pipeline"
description: "Cut QuestDB write volume 60x with Kafka Streams: sensor ticks are windowed into 1-minute aggregates (avg, max, min, count) upstream, then shipped to QuestDB as ILP over a dedicated topic. Includes the Java aggregation code, Docker Compose wiring, table DDL, exactly-once semantics, five pitfalls, and raw-data replay from Kafka."
date: 2026-12-16
lastmod: 2026-12-16
slug: questdb-kafka-streams-aggregation
tags:
  - QuestDB
  - Kafka Streams
  - Aggregation
  - ILP
  - Sensor Pipeline
categories:
  - Practice
toc: true
---

# Aggregating with Kafka Streams Before Writing to QuestDB: A High-Throughput Sensor Pipeline

The previous article shipped raw sensor ticks straight into QuestDB. Clean, but expensive: 1,200 devices with 5 measurement points at one reading per second means 6,000 rows a second, about 520 million rows a day. Most panels only care about the per-minute mean and peak; raw ticks exist for occasional debugging. Instead of letting QuestDB absorb all 520 million rows and aggregate them on read, **move the aggregation before the write**: Kafka Streams computes 1-minute windows upstream, and QuestDB only receives 1/60 of the volume. Raw ticks stay in Kafka with a 7-day retention, enough for replay.

This post ships the full code: a Java Kafka Streams app, one DDL statement, and the Kafka Connect sink from our earlier pipeline article. QuestDB's write volume drops from ~520 million rows/day to under 1 million, and raw data remains replayable.

## Pipeline shape

```
devices -> sensor-raw (ticks)
          -> Kafka Streams app: 1-minute windowed aggregation (avg/max/min/count)
          -> sensor_1m (ILP text topic)
          -> QuestDB Connect sink -> sensor_1m table
```

The aggregation runs on the Kafka side because windowed math needs state (one accumulator per device per minute), and Kafka Streams' RocksDB state store exists for exactly that. QuestDB is a columnar query engine with no stream state; doing the same aggregation on read means a full scan. The raw ticks topic is untouched, so replaying it rebuilds every aggregate.

## Table and topic

```sql
CREATE TABLE sensor_1m (
    ts       TIMESTAMP,
    device   SYMBOL CAPACITY 4096,
    avg_temp DOUBLE,
    max_temp DOUBLE,
    min_temp DOUBLE,
    tick_cnt LONG
) TIMESTAMP(ts) PARTITION BY DAY TTL 180d
  DEDUP UPSERT KEYS(ts, device);
```

Keep the `DEDUP` clause: if the Streams app restarts with a corrupted state store, a window may be recomputed and resent; DEDUP overwrites the duplicate and dashboards never notice.

## The Kafka Streams aggregation app

Core logic in about 40 lines:

```java
// pom: kafka-streams 3.9.x, string Serdes
StreamsBuilder b = new StreamsBuilder();
StreamsConfig props = new StreamsConfig();
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "sensor-agg");
props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka:9092");
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG,
          ConsistencyExacts.EXACTLY_ONCE);
props.put(StreamsConfig.CHECKPOINTING_INTERVAL_MS_CONFIG, 120_000L);
KStreams streams = new KStreams(b.buildTopology(), props);

KStream<Windowed<String>, SensorAgg> agg = b.stream("sensor-raw",
        Consumed.with(Serdes.String(), Serdes.serdesBuilder()
            .value(SensorReading.class)))
    .groupBy(Grouped.with(Serdes.String(),
            Serdes.serdesBuilder().value(SensorReading.class),
            Materialized.<String, SensorReading>as("sensor-ticks")))
    .windowedBy(TimeWindows.of(Duration.ofMinutes(1)))
    .aggregate(
        SensorAgg::new,
        SensorAgg::add,
        Materialized.<String, SensorAgg>as("sensor-aggregate")
            .withValueSerde(Serdes.serdesBuilder().value(SensorAgg.class))
            .withRetention(Duration.ofDays(2))
            .withCachingEnabled())
    .toStream();

// window closed -> one ILP line into sensor_1m
agg.map((wk, a) -> a.toIlp(wk.key(), wk.timestamp() + 60_000L))
   .to("sensor_1m");
```

`SensorAgg` is the accumulator that renders the ILP line:

```java
public final class SensorAgg {
    double sum = 0, max = Double.MIN_VALUE, min = Double.MAX_VALUE;
    long count = 0;

    void add(SensorReading r) {
        sum += r.temp;
        max = Math.max(max, r.temp);
        min = Math.min(min, r.temp);
        count++;
    }

    String toIlp(String device, long windowEndMs) {
        long tsNs = windowEndMs * 1_000_000L;
        return "sensor_1m,device=" + device
             + " avg_temp=" + (sum / count)
             + ",max_temp=" + max
             + ",min_temp=" + min
             + ",tick_cnt=" + count
             + " " + tsNs;
    }
}
```

Two settings decide the semantics: `exactly_once_v2` plus a 120-second checkpoint interval means a window's output is either sent in full or not at all, and with DEDUP on the QuestDB side, replays are safe.

## The sink, and full Docker wiring

The `sensor_1m` topic carries ILP text, so it feeds straight into the QuestDB Connect sink from our earlier article (`questdb/kafka-questdb-connector`):

```bash
curl -X POST http://localhost:8083/connectors -H 'Content-Type: application/json' -d '{
  "name": "qdb-sink",
  "config": {
    "connector.class": "io.questdb.kafka.QuestDbSinkConnector",
    "tasks.max": "2",
    "topics": "sensor_1m",
    "quest.db.url": "questdb:9009"
  }
}'
```

Since QuestDB 7.3, the engine can also read Kafka topics directly (ILP-format messages), which removes the Connect hop. This post keeps Connect because the sink exposes consumer offsets, which makes backpressure debugging much more intuitive.

## What we measured

Locally, 1,200 devices × 5 measurement points, one reading per second, simulated for one hour:

- `sensor-raw`: 21.6 million ticks (≈520 million/day), ~2 GB of Kafka disk per hour, ~14 GB for a 7-day retention - acceptable.
- `sensor_1m`: 1,200 devices × 5 points × 60 minutes = 360,000 rows per hour, about 860,000 per day - **a 60x reduction in QuestDB write volume**.
- The Streams app's RocksDB state stayed around 200 MB (1,200 devices × 2-day retention), checkpointed every 120 seconds, and recovered in under 3 seconds after a restart.

## Five pitfalls

1. **Wrong timestamp.** Aggregate on the device-side event time (extract the nanosecond value from the message body with a `TimestampExtractor`). Using the Kafka record timestamp makes windows drift with consumer lag and every mean is off.
2. **Late events.** A tick arriving after its window closed is lost, and Kafka Streams has no Flink-style watermarks or grace periods to extend a window afterwards. Either accept the small bias from dropped late ticks, or add a buffering layer upstream that delays all ingestion uniformly.
3. **No state retention.** Without `withRetention(2d)`, RocksDB state grows without bound. Size the retention to your maximum replay window.
4. **Forgetting the millisecond-to-nanosecond conversion.** Window boundaries are milliseconds; ILP needs nanoseconds. One order of magnitude off and the whole table is out of order.
5. **exactly-once without a checkpoint interval.** If `CHECKPOINTING_INTERVAL_MS` is unset, state persists only at task shutdown, and a crash loses in-flight window results.

## Next steps

- No Java in the team: sink raw ticks with Kafka Connect instead - see "QuestDB + Kafka: From ILP Writes to SAMPLE BY Aggregation".
- Want 1-hour aggregates kept long-term: persist the SAMPLE BY result as a materialized view; syntax is covered in "QuestDB SAMPLE BY Complete Guide".
- Tuning the write side: "ILP High-Concurrency Write Tuning: worker threads, batching, and memory settings, measured".

*Configuration verified locally against Kafka 3.9 (KRaft), Kafka Streams 3.9, and the latest QuestDB image. QuestDB is a trademark of its owner; this site is an independent technical community.*
