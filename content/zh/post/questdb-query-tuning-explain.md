---
title: "QuestDB 查询调优：用 EXPLAIN 看懂执行计划，避开全表扫描与慢查询"
description: "样本量一大，SAMPLE BY 从毫秒变秒，别凭感觉猜。本文带你用 QuestDB 的 EXPLAIN 看懂执行计划：读扫描节点、判断全表扫描、用高选择性过滤触发 JIT 与二分查找，再用优化器 hint 固定策略，并说明扫描方向何时才有意义，把慢查询一条一条调快，附五个常见坑与改法，让调优从玄学变成按图索骥。"
date: 2026-12-13
lastmod: 2026-12-13
slug: questdb-query-tuning-explain
tags:
  - QuestDB
  - 性能调优
  - EXPLAIN
  - SQL
  - 时序查询
categories:
  - 核心语法
toc: true
---

# QuestDB 查询调优：用 EXPLAIN 看懂执行计划，避开全表扫描与慢查询

`SAMPLE BY` 在小表上毫秒级返回，可一旦数据堆到上亿行，同样的查询突然要跑 8 秒，你的第一反应多半是"数据库变慢了"。但多数时候慢的不是引擎，而是查询本身没有让引擎走快路径。QuestDB 给了一把很实用的钥匙：`EXPLAIN`。它不执行语句，只打印这条语句打算怎么跑——访问哪张表、用什么连接方式、哪个谓词被 JIT 编译、扫描方向是正向还是反向。看懂这张计划图，调优就从玄学变成按图索骥。

## 1. 先明白 EXPLAIN 在讲什么

QuestDB 跑一条查询分四步：解析 → 优化 → 计划 → 执行。`EXPLAIN` 把第 3 步的产物直接打印出来，是一棵节点树，每个节点带属性和子节点。典型的计划长这样：

```
| QUERY PLAN |
|---|
| Async JIT Filter |
| filter: 100 < l |
| workers: 1 |
| PageFrame |
|   Row forward scan |
|   Frame forward scan on: tab |
```

这里有 4 个节点（`Async JIT Filter`、`PageFrame`、`Row forward scan`、`Frame forward scan`），两个属性（`filter` 和 `workers`，都属于那个 JIT Filter 节点）。读法是自上而下：最外层节点先干活，逐层往下取数。

几个高频节点，认识它们就能读懂八成的计划：

- **`DataFrame` / `PageFrame`**：数据帧，是分区的一整块或一片，是取数的基本单位。
- **`Row forward scan` / `Row backward scan`**：帧内行迭代方向，正向从最老一行扫起，反向从最新一行扫起。
- **`Frame forward scan on: <table>` / `Frame backward scan`**：跨分区扫描方向。对指定了 timestamp 列的表，数据按时间有序，方向才有意义；没指定 timestamp 的普通表，方向对性能几乎无所谓。
- **`Interval scan`**：带扫描边界，比如 `intervals: [(...)]`，说明引擎只扫落在时间区间内的分区，这是你想要的信号。
- **`Async JIT Filter`**：用即时编译的字节码求值谓词，选择性高的过滤通常会走这条路，比纯解释更快。
- **`Async Hash Join Group By`**：基于哈希连接的并行 `GROUP BY`，JIT 变体在探测侧过滤被 JIT 编译时出现。

关键一点：`EXPLAIN` 为了省资源**不会真正执行**语句（尤其是有哈希连接或排序的查询， upfront 代价大），它只打开计划、跑计划里的子查询。所以它能给你一个有用的指示，但不保证就是运行时实际走的路径——运行时才确定的部分它看不到。

## 2. 实战：把一条慢查询调快

假设你有一张 tick 表 `trades`，建表时指定了 timestamp 并做了分区：

```sql
SHOW COLUMNS FROM trades;
```

现在这条查询在大表上很慢：

```sql
SELECT avg(price) FROM trades WHERE ts > now() - INTERVAL '1 hour';
```

先打印计划：

```sql
EXPLAIN
SELECT avg(price) FROM trades WHERE ts > now() - INTERVAL '1 hour';
```

如果计划里出现 `Frame forward scan` 而没有 `Interval scan`，说明引擎在做近乎全表扫描——它从最老分区一路扫到最新。这就是慢的根因。调优的核心动作就一条：**让时间过滤落到分区边界上**。用分区对齐的写法：

```sql
SELECT avg(price)
FROM trades
WHERE ts >= toTimestamp('2026-12-13T00:00:00Z')
  AND ts <  toTimestamp('2026-12-13T01:00:00Z');
```

再 `EXPLAIN` 一次，你会看到扫描节点变成带 `Interval scan` 的区间，只扫那一小时对应的分区，耗时从秒级掉到毫秒级。

## 3. 用选择性过滤触发 JIT 与二分查找

对 `ASOF JOIN` 这类带过滤的连接，选择性高的谓词会让引擎改用更快的策略。默认情况下带过滤的 `ASOF JOIN` 走"Fast"（二分查找）。你可以用优化器 hint 显式固定策略，再用 `EXPLAIN` 验证：

```sql
EXPLAIN
SELECT  *
FROM core_price
ASOF JOIN market_data
ON symbol
WHERE bids[1,1]=107.03;   -- 高选择性过滤
```

计划里出现 `Filtered AsOf Join Fast`，就确认走了二分查找；hint 生效后相关 join/sort 节点会被合并成单个节点。`EXPLAIN` 在这里的用法是"改完策略，验证计划确实变了"，而不是拍脑袋。

## 4. 五个常见坑

1. **别迷信 EXPLAIN 不执行**：它省了执行成本，但不等于零成本，超大哈希连接仍要建哈希表。真正压测要跑真实查询。
2. **扫描方向只在有 timestamp 的表上有意义**：普通表上纠结 forward/backward 是浪费时间，先保证表建对、分区对。
3. **丢分区过滤 = 全表扫描**：这是慢查询第一大来源。`SAMPLE BY` 之前先确认 WHERE 把时间框住了。
4. **选择性低的过滤不触发 JIT 快路径**：过滤几乎不筛掉行的谓词，引擎不会为它多花编译代价，这类谓词要么删掉，要么配合分区。
5. **hint 是"固定策略"不是"万能加速"**：hint 不改语义，只是让引擎按你选的策略走。数据特征变了，固定的策略可能反而更慢，改完一定要 `EXPLAIN` 复核。

## 5. 下一步

调优不是孤立动作，它和表设计是配套的：建表时选对 timestamp 类型与 `PARTITION BY` 粒度（见《QuestDB 建表与数据建模入门》），查询时让时间过滤落在分区上，连接时用 `ASOF JOIN` 而非普通 `JOIN`（见《ASOF JOIN 完全指南》），高基数标签用 `SYMBOL`（见《SYMBOL 类型 vs VARCHAR》）。把这几篇串起来，你会有一套"从建表到查询"完整的时序性能方法论，而 `EXPLAIN` 是贯穿全程的验证工具。
