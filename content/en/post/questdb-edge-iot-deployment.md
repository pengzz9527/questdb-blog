---
title: "QuestDB Edge IoT Deployment: Docker Resource Limits and Data Directory Persistence"
description: "Running QuestDB on an edge gateway (ARM industrial box, Raspberry Pi, SBC) with 512MB of RAM: Docker resource limits, an SSD-backed data directory, day partitions with scheduled partition drops, hourly rollups shipped upstream, NTP and out-of-order handling, and the 9003 self-monitoring endpoint, one complete edge time-series node."
date: 2026-12-20
lastmod: 2026-12-20
slug: questdb-edge-iot-deployment
tags:
  - QuestDB
  - Edge computing
  - IoT gateway
  - Docker
  - Persistence
categories:
  - In Practice
toc: true
---

# QuestDB Edge IoT Deployment: Docker Resource Limits and Data Directory Persistence

An edge gateway (industrial PC, SBC, Raspberry Pi) running a time-series database has a very concrete set of requirements: survive offline periods, hold resource usage to a predictable number, never let the disk grow without bound, keep raw detail for a week or a month locally, and ship hourly rollups upstream. QuestDB is a single container with no external dependencies, which fits this scenario exactly. This post gives a reproducible deployment chain, with the pitfall at each stage.

## Docker on ARM with resource limits

The official QuestDB image supports linux/arm64. Persist the data directory on a named volume and cap memory and CPU so the database cannot take the whole gateway down with it:

```bash
docker volume create qdb-data
docker run -d --restart unless-stopped \
  --name questdb \
  -v qdb-data:/root \
  --memory 1g --cpus 2 \
  -p 8812:8812 -p 9009:9009 \
  questdb/questdb:latest
```

Two parameters matter. `-v qdb-data:/root`: QuestDB's data directory is `/root` inside the container (the default `QDB_ROOT_DIR`); without the volume, any container rebuild deletes every row. `--memory 1g`: QuestDB is a JVM process whose heap and off-heap memory grow with data volume; 512MB is the practical floor, 1GB is comfortable.

Size the heap with an environment variable:

```bash
-e QDB_INIT_JAVA_OPTS="-Xmx512m"
```

On a 512MB machine, give the heap 256-384MB and leave the rest for the OS and the JVM itself.

## Disk: day partitions plus scheduled drops

Edge disks are small (industrial SSDs are usually 64-256GB), so keep raw detail for 7-30 days:

```sql
CREATE TABLE sensors (
    ts TIMESTAMP,
    sensor SYMBOL,
    temp DOUBLE,
    hum DOUBLE
) PARTITION BY DAY,
  SYMBOL INDEX 'sensor_idx';
```

A daily job drops expired partitions (the open-source build has no built-in TTL clause, so an external scheduler is the standard approach, as in our data retention post):

```bash
#!/usr/bin/env bash
# /usr/local/bin/qdb-drop-old-partitions.sh, runs daily at 02:00 via cron
set -euo pipefail
CUT_DAYS=30
for i in $(seq $((CUT_DAYS + 1)) 1 1); do
  d=$(python3 -c "from datetime import date,timedelta; print(date.today()-timedelta(days=$i))")
  curl -s -u admin:quest "http://127.0.0.1:9000/exec" \
    --data-urlencode "query=ALTER TABLE sensors DROP PARTITION LIST '${d}'" > /dev/null
done
```

`DROP PARTITION` is a physical, whole-partition delete, not a row scan; it does not block writers and disk space is reclaimed immediately. Before dropping a partition, confirm that day's hourly rollups have actually been shipped upstream (do not drop a day whose ship watermark has not advanced past it).

## Upstream: keep raw detail locally, ship hourly rollups

Do not push raw rows over the WAN; push aggregates:

```sql
-- hourly rollup, mirrored in the central database
SELECT hour ts, sensor,
       AVG(temp) AS avg_temp,
       MAX(temp) AS max_temp,
       MIN(temp) AS min_temp
FROM sensors
WHERE ts >= last_agg_window_start
SAMPLE BY 1h
COPY TO STDOUT;
```

Convert the `COPY TO STDOUT` output into ILP lines and push them in batches to the central QuestDB on port 9009 (the Python `questdb` client's `Writer` handles batching and TCP compression):

```python
from questdb import Writer
w = Writer(host="central.example", port=9009)
w.write(
    "sensors_hourly",
    timestamp=now_epoch_ns,
    symbols=["sensor"],
    columns={"sensor": [s], "avg_temp": [avg], "max_temp": [mx], "min_temp": [mn]},
)
```

During outages, the local `last_agg_window_start` watermark tracks how far shipping has progressed; catch up after reconnect, then advance the watermark.

## Clock and out-of-order: NTP is the precondition, LATEST ON is the backstop

The silent killer on a gateway is clock drift. If device timestamps come from a local clock that has not been NTP-synchronized, rows land out of order and "latest value" queries return stale data. Two lines of defense:

1. Run NTP on the gateway (`systemd-timesyncd` or `chrony`) and normalize all ingest timestamps to UTC nanoseconds at the access layer.
2. In queries, always use `LATEST ON ts BY sensor` for the latest reading, never `ORDER BY ts DESC LIMIT 1` — the former follows symbol-level monotonicity, the latter falls over on out-of-order rows.

The full out-of-order semantics are in our out-of-order writes post.

## Monitoring: the 9003 self-observability endpoint

QuestDB ships a Prometheus-format metrics endpoint, disabled by default; add `metrics.enabled=true` to `server.conf` and it listens on 9003 with the unified `questdb_` prefix:

```bash
curl -s http://127.0.0.1:9003/metrics | grep -o 'questdb_[a-z_]*' | sort -u | head
```

Point a central Prometheus scrape at each gateway (a DNS name or registry if the IP changes). Three alerts are enough: memory metrics trending upward (off-heap tag memory, malloc counters), disk above 75%, and ILP write rate at zero (upstream link down). For the metric inventory and panel choices, see our self-observability post.

## Upgrades and backups

- The data directory is **not safe to copy hot**. Before an upgrade: `docker stop questdb`, tar the volume, then upgrade.
- QuestDB data formats are backward-compatible, so in-place upgrades work — but back up first, every time.
- Never run two QuestDB instances against the same volume; the locks will fight.

## Where to go next

- Write throughput: the ILP high-concurrency tuning guide.
- Out-of-order semantics: the out-of-order writes post.
- Self-monitoring detail: the QuestDB self-observability post.

*Deployment parameters verified on QuestDB latest (Docker, both an ARM64 industrial box and x86); JVM parameters and retention details evolve with releases, official docs are authoritative. QuestDB is a trademark of its owner; this site is an independent technical community, not official.*
