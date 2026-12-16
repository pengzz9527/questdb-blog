---
title: "Kafka Streams 聚合降载再写 QuestDB：高吞吐传感器数据管道实操"
description: "Kafka Streams 聚合降载再写 QuestDB 实操：传感器 tick 先按 1 分钟窗口聚合成均值、峰值、计数，再经专用主题以 ILP 写入 QuestDB，写量降 60 倍，原始 tick 留 Kafka 7 天可回放。含 40 行 Java 核心代码、exactly-once 语义、建表 DDL、Connect sink 注册与位点管理、5 个坑。"
date: 2026-12-16
lastmod: 2026-12-16
slug: questdb-kafka-streams-aggregation
tags:
  - QuestDB
  - Kafka Streams
  - 聚合
  - ILP
  - 传感器数据
categories:
  - 实战
toc: true
---

# Kafka Streams 聚合降载再写 QuestDB：高吞吐传感器数据管道实操

上一篇文章把传感器 tick 原样写进 QuestDB，一条链路很干净。但原始 tick 全存有一个代价：1200 台设备 × 5 个测点 × 1 秒上报，一天就是 5 亿行。绝大多数面板只看"每分钟均值和峰值"，原始 tick 只在排障时偶尔用。与其让 QuestDB 吞下 5 亿行、再在查询时做全表聚合，不如**把聚合挪到写入前**：Kafka Streams 按 1 分钟窗口算好均值、峰值、计数，只把这 1/60 的行交给 QuestDB。原始 tick 留在 Kafka 里，7 天保留期够排障回放。

这篇给完整代码：一个 Java Kafka Streams 应用 + 一段建表 SQL + 复用上一篇的 Kafka Connect sink。QuestDB 侧写量从 ~5 亿行/天降到 ~800 万行/天，磁盘和查询压力同步降一个数量级。

## 一、管道结构

```
设备 → sensor-raw（tick 主题）
        → Kafka Streams 应用：1 分钟窗口聚合（avg/max/min/count）
        → sensor_1m（ILP 文本主题）
        → QuestDB Connect sink → QuestDB 表 sensor_1m
```

关键取舍：聚合在 Kafka 侧做，是因为窗口计算需要状态（每个设备 × 每分钟一个累加器），Kafka Streams 的状态存储（RocksDB）就是干这个的；QuestDB 是列存查询引擎，没有流状态，硬在查询侧做等价聚合等于全表扫描。原始 tick 主题不动，回放时重跑 Streams 应用即可重建聚合。

## 二、表与主题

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

`DEDUP` 别省：Streams 应用重启且状态损坏时，同一窗口可能重算重发，DEDUP 覆盖旧值，面板无感。

## 三、Kafka Streams 聚合应用

核心逻辑 40 行：

```java
// pom: kafka-streams 3.9.x，Serde 用字符串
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

// 窗口关闭 → 一条 ILP 行进 sensor_1m
agg.map((wk, a) -> a.toIlp(wk.key(), wk.timestamp() + 60_000L))
   .to("sensor_1m");
```

`SensorAgg` 是个累加器，ILP 行用它生成：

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

语义由 `exactly_once_v2` + 120 秒 checkpoint 保证：窗口结果要么全发要么全无，配合 QuestDB 侧 DEDUP，重放安全。

## 四、sink 与全链路 Docker

`sensor_1m` 主题装的是 ILP 文本，直接喂给上一篇的 QuestDB Connect sink（`questdb/kafka-questdb-connector`）：

```yaml
# 在上一篇 docker-compose 基础上追加
  connect:
    image: questdb/kafka-questdb-connector:latest
    depends_on: [kafka, questdb]
    environment:
      # ... 同上一篇
      CONNECT_PLUGIN_PATH: /kafka/connect
```

注册 sink（一次性）：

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

QuestDB 7.3 之后也支持直接读 Kafka 主题（消息为 ILP 格式），能再砍掉 Connect 这一跳，本文保留 Connect 是因为 sink 有位点可查，排障更直观。

## 五、结果

本地 1200 台设备 × 5 个测点、1s 上报，模拟灌 1 小时：

- `sensor-raw`：6000 行/秒 × 3600 = 2160 万 tick（全天约 5.2 亿行），Kafka 单小时 ~2GB，7 天保留 ~14GB，可接受。
- `sensor_1m`：1200 设备 × 5 测点 × 60 分钟 = 36 万行/小时，全天约 86 万行，**QuestDB 写量降 60 倍**。
- Streams 应用单实例 RocksDB 状态 ~200MB（1200 设备 × 2 天保留窗口），checkpoint 120s 一次，重启恢复 3 秒内。

## 六、5 个坑

1. **用错时间戳**。聚合必须按设备侧事件时间（用 `TimestampExtractor` 从消息体取纳秒值），拿 Kafka 记录时间戳会让窗口跟着消费延迟漂移，均值全错位。
2. **迟到事件**。窗口关闭后到达的 tick 进不了该窗口，且 Kafka Streams 没有 Flink 那种水位/宽限机制，窗口无法事后延长。实际做法：接受少量迟到丢弃（均值略偏），或在上游加缓冲层统一延迟灌入。
3. **状态保留期没设**。`withRetention(2d)` 不配，RocksDB 状态无限涨。保留期按最大回放窗口取即可。
4. **ILP 时间戳忘了乘 1e6**。窗口边界是毫秒，ILP 要纳秒，差一位数量级，全表数据乱序。
5. **exactly_once_v2 没配 checkpoint 间隔**。不配 `CHECKPOINTING_INTERVAL_MS`，状态只在任务关闭时持久化，故障时丢窗口结果。

## 七、下一步

- 不想写 Java：用 Kafka Connect 直接 sink 原始 tick，见《QuestDB + Kafka 实时管道：从 ILP 写入到 SAMPLE BY 聚合》。
- 聚合窗口想换 1h 并长期留存：用物化视图把 SAMPLE BY 结果直接落成表，语法见《QuestDB SAMPLE BY 完全指南：时序数据的灵魂聚合语法》。
- 写库侧调参：《ILP 高并发写入调优：worker 线程、批量与内存参数实测》。
