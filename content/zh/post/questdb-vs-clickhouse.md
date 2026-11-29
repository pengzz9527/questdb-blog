---
title: "QuestDB vs ClickHouse：时序场景下到底该选谁？（附 SQL 与写入对比）"
description: "QuestDB 与 ClickHouse 都是列式数据库，但定位完全不同：QuestDB 面向时序写入（ILP、SAMPLE BY、ASOF JOIN、分区保留），ClickHouse 面向通用 OLAP。本文用同一段建表与降采样查询，逐项对比两者在时序场景的写法、性能取向与选型边界，帮你决定数据该落哪。"
date: 2026-11-29
lastmod: 2026-11-29
slug: questdb-vs-clickhouse
tags:
  - QuestDB
  - ClickHouse
  - Time Series
  - OLAP
  - 选型对比
categories:
  - 实战
toc: true
---

# QuestDB vs ClickHouse：时序场景下到底该选谁

"我已经有 ClickHouse 了，时序数据直接写进去不就行了？" 这是时序团队最常问的一句话。两个都是列式数据库，都快，但它们的"快"来自完全不同的设计取向。把时序负载硬塞进 ClickHouse 能用，却会丢掉 QuestDB 那套围绕时间戳优化的语法和写入路径；反过来，ClickHouse 的通用 OLAP 能力，QuestDB 也没打算覆盖。这篇用同一段建表加降采样查询，把两者的差异摆到桌面上。

## 1. 架构取向：时序专用 vs 通用 OLAP

QuestDB 的存储引擎（Cairo）从第一天就围绕"时间有序"设计：

- 表以设计 timestamp 列为骨架，按 `PARTITION BY` 的周期切成目录，冷分区可以直接删。
- 提供时序原生算子：`SAMPLE BY`（降采样）、`LATEST ON`（取每个序列最新值）、`ASOF / WINDOW / HORIZON JOIN`（按时间对齐关联）。
- 乱序数据（O3）在引擎内处理，迟到的数据自动并进正确的时间位置，不需要应用层排序。

ClickHouse 是通用 OLAP 列式引擎，核心是 MergeTree 表族（MergeTree、SummingMergeTree、ReplacingMergeTree 等），靠物化视图做预聚合。它没有 `SAMPLE BY`，也没有 `ASOF JOIN`，时序问题要用 `toStartOfInterval`、`argMin`、`any` 或自连接绕出来。

一句话：**QuestDB 把"按时间聚合"做成了关键字，ClickHouse 需要你手写出时间逻辑。**

## 2. 建表与写入：同一份数据的两种写法

假设同一份 CPU 使用率时序，两种库的建表和写入：

QuestDB（时序表加 ILP 行协议）：

```sql
CREATE TABLE cpu (
  ts   timestamp,
  host symbol index=5,
  usage double
) PARTITION BY DAY;
```

```bash
# ILP 写入（9009 端口，InfluxDB 行协议）
curl -X POST 'http://localhost:9009' -d 'cpu,host=srv01 usage=0.62 1759603200000000000'
curl -X POST 'http://localhost:9009' -d 'cpu,host=srv02 usage=0.41 1759603200000000000'
```

ClickHouse（MergeTree，按天分区）：

```sql
CREATE TABLE cpu (
  ts    DateTime,
  host  String,
  usage Float64
) ENGINE = MergeTree
PARTITION BY toYYYYMMDD(ts)
ORDER BY (host, ts);
```

```sql
INSERT INTO cpu VALUES
  ('2026-10-04 16:00:00', 'srv01', 0.62),
  ('2026-10-04 16:00:00', 'srv02', 0.41);
```

差别：QuestDB 写入走 ILP 或 QWP 二进制协议，客户端一行一行灌入即可；ClickHouse 走 SQL `INSERT`，大批量插入效率更高（它不喜欢小批量高频写）。这是最本质的取向差异——**QuestDB 为高频小批量时序流优化，ClickHouse 为大批量分析优化。**

## 3. 降采样：一个关键字 vs 一段表达式

"把 1 秒粒度降采样到 1 分钟，取每分钟平均值"，两边的写法：

QuestDB（`SAMPLE BY` 关键字，语义直白）：

```sql
SELECT
  ts,
  host,
  avg(usage) AS avg_usage
FROM cpu
SAMPLE BY 1m
FILL(none);
```

`SAMPLE BY 1m` 把时间轴切成 1 分钟桶，`FILL` 控制空桶如何补齐（`none`、`prev`、`linear` 或固定值）。

ClickHouse（表达式加聚合函数）：

```sql
SELECT
  toStartOfInterval(ts, INTERVAL 1 MINUTE) AS ts,
  host,
  avg(usage) AS avg_usage
FROM cpu
GROUP BY ts, host
ORDER BY ts;
```

要"取每桶最新值"得换 `anyLast`，要做线性插值基本得自己写，`argMin`/`argMax` 也只按单列聚合。

## 4. 取"每序列最新值"：LATEST ON vs 窗口函数

"我要每个 host 最新的那条"：

QuestDB（`LATEST ON`）：

```sql
SELECT * FROM (
  LATEST ON ts PARTITION BY host SELECT * FROM cpu
);
```

ClickHouse（窗口函数或 ReplacingMergeTree 预聚合）：

```sql
SELECT * FROM (
  SELECT host, usage, ts,
         row_number() OVER (PARTITION BY host ORDER BY ts DESC) AS rn
  FROM cpu
) WHERE rn = 1;
```

## 5. 选型边界（不吹不黑）

**选 QuestDB，当你的负载是：**

- 高频、小批量的时序流（IoT 传感器、交易 tick、监控指标、遥测）。
- 需要原生 `SAMPLE BY`、`LATEST ON`、`ASOF JOIN`，SQL 越短越好。
- 关心乱序/迟到数据自动并入（O3），不想在应用层做时间排序。
- 单节点或中小集群，追求开箱即用的写入吞吐。

**选 ClickHouse，当你的负载是：**

- 通用 OLAP：日志、事件流、用户行为、点击流，字段宽且多样。
- 需要丰富的物化视图、二次函数、跨库 Join 与集群拓扑。
- 数据是大批量、批量导入（ETL 导入），不是高频小写。
- 团队已深度使用 ClickHouse 的物化视图与集群工具。

**混合也常见**：时序热数据进 QuestDB（低延迟摄入加时序查询），冷数据与聚合报表下沉 ClickHouse 做宽表分析，两者不冲突。

## 6. 三个容易踩的坑

- **别把 ClickHouse 当时序库高频小写**：它对小批量、每秒几千次的 `INSERT` 不友好，会触发频繁 merge，磁盘放大严重。
- **别指望 QuestDB 覆盖所有 OLAP**：它的强项是"按时间"，复杂的跨主题分析、宽表 join 还是 ClickHouse 顺手。
- **时间戳语义要对齐**：QuestDB 的 `timestamp` 默认微秒精度，ClickHouse 的 `DateTime`/`DateTime64` 精度不同，跨库同步时单位写错就是数据错。

## 7. 下一步

- 想把两条时间序列按时间对齐（每笔成交匹配最近一档报价）：看 [QuestDB ASOF JOIN 指南](/zh/post/questdb-asof-join-guide/)。
- 迟到数据、补数据怎么处理：看 [QuestDB 乱序写入与 O3 机制](/zh/post/questdb-out-of-order-writes/)。
- 建维度表给 tick 打标签：看 [事实表 × 维度表 JOIN](/zh/post/questdb-fact-dimension-join/)。

## 参考

- [QuestDB 文档：SAMPLE BY](https://questdb.io/docs/query/sql/sample/)
- [QuestDB 博客：Which time-series join?](https://questdb.com/blog/questdb-time-series-joins-guide/)
- [ClickHouse 文档：MergeTree 引擎](https://clickhouse.com/docs/en/stable/engines/table-engines/mergetree/)

## 相关文章

- [QuestDB 与 DuckDB 与 TimescaleDB 三大对比](/zh/post/questdb-vs-duckdb-vs-timescaledb/)
- [QuestDB 时序压缩与保留策略](/zh/post/questdb-timeseries-compression-retention/)
