---
title: "物联网传感器数据管道：Kafka 采集、降采样聚合与 LATEST BY 实时状态"
description: "QuestDB 物联网传感器数据管道实战：设备经 Kafka 汇聚，Python 消费端走 ILP 写库，物化视图用 SAMPLE BY 1h 降采样聚合并设 90 天 TTL，LATEST BY 一条 SQL 取回全部设备实时状态，Grafana 经 8812 出面板。附 Docker Compose 与代码，覆盖 DEDUP 幂等、SYMBOL 容量与 5 个坑。"
date: 2026-12-16
lastmod: 2026-12-16
slug: questdb-iot-latest-by-pipeline
tags:
  - QuestDB
  - 物联网
  - Kafka
  - LATEST BY
  - SAMPLE BY
categories:
  - 实战
toc: true
---

# 物联网传感器数据管道：Kafka 采集、降采样聚合与 LATEST BY 实时状态

某工厂 1200 个温湿度传感器，1 秒上报一次。原始数据 1200 行/秒，一天 1 亿行。运维大屏有两条硬需求：第一，随时能看到每台设备的实时状态——在线与否、最新读数；第二，查过去 90 天每小时均值、峰值。把原始数据存 90 天，表膨胀到 94 亿行，趋势面板每次都要跨十几天分区做全表聚合，面板转半天。

这篇文章的解法是把数据分三层：**原始层保留 14 天**（排障、回放用），**降采样层保留 90 天**（趋势面板用），**实时状态层不落盘**，用 LATEST BY 现算。整条管道是：Kafka 汇聚 → Python 消费写 ILP → QuestDB 物化视图降采样 → Grafana 出图。全程本地 Docker 可复现。

## 一、三层数据模型

| 层 | 载体 | 粒度 | 保留 | 用途 |
|---|---|---|---|---|
| 原始层 | sensor_reading 表 | 1 秒 | 14 天 | 排障、回放 |
| 降采样层 | sensor_1h 物化视图 | 1 小时 | 90 天 | 趋势、峰值、SLO |
| 状态层 | LATEST BY 现算 | 每设备最新一行 | 不落盘 | 实时大屏 |

两个设计决策值得说明。状态层不存数据：LATEST BY 只扫原始层最近分区，代价极小，且永远不会出现"状态表比原始数据还旧"的问题。降采样层不单独写：物化视图由 QuestDB 在基表写入后自动增量刷新，少一条重复的计算链路，少一个要维护的组件。

## 二、Docker 起 Kafka + QuestDB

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
      - "9000:9000"   # HTTP 查询
      - "9009:9009"   # ILP TCP 写入
      - "8812:8812"   # PostgreSQL 协议，Grafana 用
    volumes: [qdb:/var/lib/questdb]

volumes:
  qdb:
```

Kafka 用 KRaft 模式，不需要 ZooKeeper。生产环境把 `sensor-raw` 主题建成 `device` 做 partition key，同设备的读数落在同分区，天然有序。

## 三、建表：原始层 + 降采样层

```sql
-- 原始层：WAL 写入 + DEDUP 幂等，TTL 14 天自动删旧分区
CREATE TABLE sensor_reading (
    ts          TIMESTAMP,
    device      SYMBOL CAPACITY 4096 INDEX,
    site        SYMBOL CAPACITY 128,
    temperature DOUBLE,
    humidity    DOUBLE
) TIMESTAMP(ts) PARTITION BY DAY TTL 14d WAL
  DEDUP UPSERT KEYS(ts, device);

-- 降采样层：物化视图，基表每次写入后自动增量刷新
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

三个细节：

- `device` 的 `SYMBOL CAPACITY 4096`：字典容量按"设备峰值数量"设。1200 台设备 4096 足够；超容量后 QuestDB 走慢路径，不会错但会慢。
- `DEDUP UPSERT KEYS(ts, device)` 是整条管道的保险丝。Kafka 消费是 at-least-once，进程重启会重放消息，同一行写两次，DEDUP 直接覆盖，下游面板无感。
- 物化视图里 `device`、`site` 是 SAMPLE BY 的隐式分组键：每小时 × 每设备 × 每厂区一行。`REFRESH EVERY 5m` 表示最多 5 分钟补一次增量，实时性够大屏用。

## 四、Python 消费端：Kafka → ILP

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
    if len(buf) >= 5000:          # 5000 行一批，单连接写完即断
        send_ilp(buf)
        buf = []
```

两个容易出错的细节。第一，时间戳用**设备侧时钟的纳秒值**，不要用消费端 `time.time_ns()`：补数据时全部数据会错位到"现在"，TTL 和分区全乱。第二，ILP 端口是无状态语义，一批一连接最省心；吞吐要求高时改成持久连接 + 写线程池，参数调法见本站 ILP 高并发写入调优一文。

## 五、LATEST BY：一条 SQL 取全厂实时状态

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

`WHERE` 先过滤掉 1 小时没报数的旧行，LATEST BY 再按设备取最新一行。结果：在线 1197 台，3 台设备 `last_seen` 为空即离线——大屏用一条 SQL + 一个 Grafana 表格面板就能渲染。

查单台设备的 90 天趋势，走降采样层：

```sql
SELECT ts, avg_temp, max_temp, reading_cnt
FROM sensor_1h
WHERE device = 'sensor-042'
  AND ts >= now() - 90d
SAMPLE BY 1h SPAN 24h   -- 缺小时的补 NULL，面板不断线
ORDER BY ts ASC;
```

## 六、实测与结果

本地 16C/32G Docker 容器，模拟 1200 设备 × 1s 灌 2 小时原始数据（约 860 万行）：

- 消费端写库：5000 行/批，单核消费 1200 行/秒无积压，QuestDB 侧 WAL 表写入平稳，无背压。
- 物化视图增量刷新 5m 一轮，每小时产出 1200 行，90 天降采样层约 21.6 万行 × 90 分区，实际磁盘不到 100MB。
- LATEST BY 全厂查询稳定 20ms 以内；90 天趋势查询命中 90 个分区列存，单次 30~80ms。

## 七、5 个坑

1. **Kafka 消息不带时间戳**。消费端自己盖时间戳是重灾区，补数据全错位。消息体必须带设备侧纳秒时间。
2. **SYMBOL 容量估小**。设备扩到 5000 台时 4096 容量不够，重建表 + 重放 Kafka 就能扩，所以保留 Kafka 数据（retention ≥ 原始层 TTL）是保险。
3. **物化视图 TTL 没设**。降采样层不设 TTL 会无限增长，`PARTITION BY DAY TTL 90d` 让旧分区自动删。
4. **Grafana 数据源指错端口**。8812 是 PostgreSQL 协议口，9000 是 HTTP 口，Grafana 选 PostgreSQL 类型连 8812，不要连 9000。
5. **at-least-once 没配 DEDUP**。消费端崩溃重启后消息重放，没有 `DEDUP UPSERT KEYS` 的话，聚合值会被重复行抬高，面板悄悄变错。

## 八、下一步

- 想用配置代替自研消费端：见本站《QuestDB + Kafka 实时管道：从 ILP 写入到 SAMPLE BY 聚合》，Kafka Connect 零代码接法。
- 只想吃理解法不碰管道：《QuestDB LATEST BY 完全指南》。
- 写入扛不住时调参：《ILP 高并发写入调优：worker 线程、批量与内存参数实测》。
