---
title: "Debezium CDC 桥接 QuestDB：把业务表变更沉淀成时序历史"
description: "用 Debezium 捕获 PostgreSQL 的增删改，经 Kafka 由 QuestDB 官方连接器写入，把行级变更沉淀成可查询的时序历史：覆盖消息展平、Kafka 原生时间戳、DEDUP UPSERT KEYS 精确一次、死信队列兜底，附 docker-compose 与 MTTR 分析 SQL。"
date: 2026-12-30
lastmod: 2026-12-30
slug: questdb-cdc-debezium-pipeline
tags:
  - QuestDB
  - CDC
  - Debezium
  - Kafka Connect
  - 时序数据库
categories:
  - 实战
toc: true
---

# Debezium CDC 桥接 QuestDB：把业务表变更沉淀成时序历史

关系库的表只存最新状态：订单被 UPDATE 三次，表里只剩最后一次。但很多分析问题恰恰问的是"过程"——这台设备在 fault 状态停留了多久？订单从 created 到 shipped 平均走几个小时？这些答案藏在 binlog/WAL 里，CDC（Change Data Capture）把它们抽出来，而 QuestDB 作为追加型时序库，正好是这段历史的归宿：每次变更落一行，状态迁移序列天然可查。

官方推荐的链路不长：

```
PostgreSQL (WAL) → Debezium (Kafka Connect) → Kafka topic
      → QuestDB Kafka 连接器 (QWP, 端口 9000) → QuestDB 表
```

## 一、为什么不用自定义消费者

QuestDB 提供官方 Kafka 连接器（`io.questdb.kafka.QuestDBSinkConnector`，0.24 起走 QWP 二进制协议），批处理、断线重连、offset 管理都替你做了；Kafka 兼容系统（如 Redpanda）同样适用。只有当消息要做大改造（多流 join、窗口预聚合）才值得上 Flink 连接器或自写消费者。本文用连接器方案。

## 二、组件清单

| 组件 | 版本 | 作用 |
|---|---|---|
| PostgreSQL | 任意 CDC 可复制版本 | 业务表所在库 |
| Debezium | 2.x/3.x（`debezium/connect` 镜像自带） | 捕获 WAL → 发 Kafka |
| Kafka | 3.6+ | 缓冲与重放 |
| QuestDB | 10.0+ | 时序归宿（QWP 需 10.x） |
| QuestDB Kafka 连接器 | 0.24+ | 消费 Kafka → 写 QuestDB |

## 三、docker-compose 骨架

```yaml
services:
  questdb:
    image: questdb/questdb:10.3.0
    ports:
      - "9000:9000"   # REST / Web Console / QWP(WebSocket)
      - "8812:8812"   # PostgreSQL 协议查询
    volumes:
      - ./qdb:/var/lib/questdb

  kafka:
    image: bitnami/kafka:latest        # 单节点 KRaft，生产按现有集群来
    environment:
      - KAFKA_KRAFT_CLUSTER_ID=Z2mz1
      - KAFKA_KRAFT_CONTROLLERS=bootstrap:9092
    ports:
      - "9092:9092"

  connect:
    image: debezium/connect:stable     # 内含 Debezium SMT，生产请锁定具体版本
    depends_on: [kafka]
    command: >
      sh -c 'echo "bootstrap.servers=kafka:9092" >> /tmp/standalone.properties &&
             kafka-connect-start.sh --connect-config /tmp/standalone.properties'
    ports:
      - "8083:8083"
```

## 四、Debezium 连接器：把 CDC 消息拍平

Debezium 原始消息是嵌套信封（`before`/`after`/`source`/`op`），直接写进 QuestDB 会得到 `after_order_id` 这种列。加一个 SMT 把 `after` 状态抽到顶层：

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

注意两点：`schema.name` 设了之后 topic 是 `db.public.orders`；DELETE 事件默认被丢弃，想保留删除轨迹就配 Debezium 的 `delete.handling.mode=truncate`（把删除前字段留在消息里）。

## 五、QuestDB 连接器：消息进时序表

先在 QuestDB 建好目标表（生产环境别依赖自动建表，类型和分区要自己控）：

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

连接器配置（`questdb-connector.properties`）：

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

`timestamp.kafka.native=true` 是关键：用 Kafka 消息时间戳当设计时间戳。默认的服务端时间戳在重试时会变，DEDUP 键里的 `ts` 就失去稳定性；Kafka 消息时间戳重投不变，`(ts, order_id, op)` 才能稳定去重。

## 六、查询：状态停留时长与 MTTR

```sql
-- 单个订单的迁移序列
SELECT ts, order_id, new_state, op
FROM orders_events WHERE order_id = 1024 ORDER BY ts;

-- 各状态平均停留时长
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

-- 5 分钟粒度的 down 事件占比
SELECT ts,
       count(new_state) AS events,
       sum(IF(new_state = 'down', 1, 0)) AS down_events
FROM orders_events
SAMPLE BY 5m;
```

`LATEST ON ts PARTITION BY order_id` 还能随时取每个订单的最新状态，和源库对账。

### 回填与对账

首次启动 Debezium 会做一次快照再转增量，快照行的 `op` 是 `r`，天然不会污染 `i`/`u` 的统计；但要注意快照消息的 Kafka 时间戳是启动时刻，DEDUP 键里混入的 `ts` 会整体偏移——回填窗口内做去重统计时按 `op` 过滤掉 `r` 即可。对账姿势很简单：源库 `count(*)` 对比 `op IN ('i')` 行数，加上 `LATEST ON` 取每单最新状态逐字段比对，漂移基本只出现在手工 UPDATE 绕过 CDC 的通道上。

## 七、坑清单

1. **重投产生重复**：QuestDB 确认写入前连接断开，offset 不会提交，重启后重投。靠 `DEDUP UPSERT KEYS` 去重；键里的时间戳必须来自消息或 Kafka 元数据。
2. **Kafka 保留期要盖过故障窗口**：未提交的 offset 对应的消息过期了就连连接器也救不回来。
3. **JSON 类型推断**：同一字段一会儿 int 一会儿 float 会建成长整型然后报 schema 错。预建表 + `doubles=volume,price` 钉死类型。
4. **坏消息别拖垮任务**：配 DLQ（`errors.tolerance=all` + `errors.deadletterqueue.topic.name=dlq-questdb`），有效记录继续进库。
5. **反压**：`qwp.max.inflight.rows`（默认 15 万行）与 `sf_max_total_bytes`（默认 128 MiB）决定缓冲上限，高延迟链路适当调大。

## 八、下一步

官方示例工程 `kafka-questdb-connector-samples/stocks` 就是 Debezium + QuestDB 的 CDC 完整 demo，配合博客《Change Data Capture with QuestDB and Debezium》看；需要窗口聚合再入仓就上 Flink 连接器（本站《Kafka 流处理聚合》一节有对照）。组合拳是：Postgres 存当前状态，QuestDB 存全量变更史，CDC 做桥。
