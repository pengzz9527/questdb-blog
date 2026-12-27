---
title: "QuestDB 预聚合与 Rollup 表：用 INSERT INTO ... SELECT + SAMPLE BY 物化汇总"
description: "QuestDB 预聚合/Rollup 表实操：CREATE TABLE AS SELECT + SAMPLE BY 物化分钟级 OHLC，INSERT INTO 按高水位增量刷新防重复，再给 CPU 均值与 p99 延迟两套 rollup 示例，让热看板查小表不扫原始大表；附刷新幂等、分区保留与五个坑。"
date: 2026-12-27
lastmod: 2026-12-27
slug: questdb-rollup-preaggregation
tags:
  - QuestDB
  - SAMPLE BY
  - 预聚合
  - Rollup
  - OHLC
categories:
  - 核心语法
toc: true
---

# QuestDB 预聚合与 Rollup 表：用 INSERT INTO ... SELECT + SAMPLE BY 物化汇总

`SAMPLE BY` 是 QuestDB 的看家本领，但有个容易被忽略的代价：每次查询都要在原始大表上重新做一遍窗口聚合。秒级 tick 攒到几亿行，看板每 5 秒刷一次、每次都重扫重算，延迟和 CPU 都会肉眼可见地涨。解法不是把查询写得更快，而是把结果算好存下来——预聚合，也就是 rollup 表。

QuestDB 没有 TimescaleDB 那种自动维护的物化连续聚合，但有等价的一套手工模式：`CREATE TABLE ... AS SELECT ... SAMPLE BY` 把汇总物化进一张小表，之后用 `INSERT INTO ... SELECT ... SAMPLE BY` 按高水位增量刷新。看板查小表，原始大表只在增量刷新时碰一次。这篇给建表、刷新、OHLC、幂等和保留策略的全套写法。

## 一、原理：为什么物化汇总能更快

QuestDB 的时序表按时间分区，底层是不可变的 Parquet 文件。`SAMPLE BY` 是查询时聚合：引擎在需要时扫描覆盖窗口的分区、按窗口算出结果。对「偶尔跑一次的分析」这完全够，代价可接受。

但热看板不是偶尔。把「每分钟一个 OHLC 点」这种汇总预先算好存成一张 `ticks_1m` 表后：

- 原始 `ticks` 表可能是几亿行、几十 GB；`ticks_1m` 是它的几万行、几 MB 量级。
- 看板查 `ticks_1m` 只扫很少的分区、很少的行，`SAMPLE BY` 的窗口也小得多。
- 原始表只在增量刷新的那个窗口里被碰一次，而不是每次看板刷新都全扫。

关键认知：**QuestDB 的 rollup 表就是一张普通表，靠 INSERT 追加维护，不是自动刷新的物化视图。**「物化」的是数据本身，「刷新」是你自己调度的动作。

## 二、建第一张 rollup 表：分钟级 OHLC

假设原始表 `ticks`：`timestamp, symbol, price, volume`。

```sql
CREATE TABLE ticks_1m PARTITION BY DAYOFMONTH AS
SELECT
    timestamp,
    symbol,
    open(symbol, price)   AS o,
    high(symbol, price)   AS h,
    low(symbol, price)    AS l,
    close(symbol, price)  AS c,
    sum(volume)           AS v
FROM ticks
SAMPLE BY 1m;
```

OHLC 四件套 `open()/high()/low()/close()` 是 QuestDB 自带的窗口聚合函数，`SAMPLE BY 1m` 把 1 分钟内的 tick 折成一个点，`sum(volume)` 顺手把量也带上。`PARTITION BY DAYOFMONTH` 让 rollup 表也按天分区，后面好做保留策略。

建完直接看结果：

```sql
SELECT * FROM ticks_1m ORDER BY symbol, timestamp LIMIT 20;
```

## 三、增量刷新：高水位防重复

`CREATE TABLE AS SELECT` 只回填了建表那一刻的历史。新数据进来后，rollup 表不会自己长，要手动追加。核心是记住一个「上次刷到哪」的高水位，只刷新窗口：

```sql
-- 1) 记录当前最高水位
SELECT max(timestamp) FROM ticks_1m;   -- 假设返回 2026-12-27T11:59:00Z

-- 2) 只刷比高水位新的窗口，追加进 rollup
INSERT INTO ticks_1m
SELECT
    timestamp,
    symbol,
    open(symbol, price)   AS o,
    high(symbol, price)   AS h,
    low(symbol, price)    AS l,
    close(symbol, price)  AS c,
    sum(volume)           AS v
FROM ticks
WHERE timestamp > '2026-12-27T11:59:00Z'
SAMPLE BY 1m;
```

把这个 `max(timestamp)` 取出来、套进下一次 `INSERT ... WHERE timestamp > <水位>`，就是一个可幂等重跑的增量刷新循环。水位用「rollup 表自己的最大时间戳」来算，而不是原始表的，这样即使原始表在刷新间隙又进了几行，下次也能补上。

## 四、非 OHLC 的汇总：均值与分位数

金融 tick 用 OHLC，监控指标多半要均值、分位数。同一套 `SAMPLE BY` 换个聚合函数就行：

```sql
-- 5 分钟粒度的 CPU 均值 / 最大值
CREATE TABLE cpu_5m PARTITION BY DAYOFMONTH AS
SELECT
    timestamp,
    host,
    avg(load_avg_1m)   AS avg_load,
    max(load_avg_1m)   AS max_load
FROM cpu_raw
SAMPLE BY 5m;

-- p99 延迟汇总（窗口内分位数）
CREATE TABLE lat_1m PARTITION BY DAYOFMONTH AS
SELECT
    timestamp,
    service_name,
    percentile_cont(0.99)(duration_s) AS p99,
    percentile_cont(0.50)(duration_s) AS p50
FROM duration_raw
SAMPLE BY 1m;
```

`percentile_cont` 配合 `SAMPLE BY`，和《CDF 分位数》一篇是同一个套路，只是这里把结果固化进表里，看板就不用每次重算。

## 五、保留策略：rollup 比原始表活得久

原始 tick 可能只留 7 天，分钟级 OHLC 往往能留一年甚至更久，因为体积小得多。用 `PARTITION BY DAYOFMONTH` 配 `DROP PARTITION` 做冷热分层：

```sql
-- 原始表只留 7 天
SELECT DROP PARTITION ticks WHERE timestamp < now() - 7 DAY;

-- rollup 留 400 天
SELECT DROP PARTITION ticks_1m WHERE timestamp < now() - 400 DAY;
```

这是「预聚合 + 分区保留」的典型组合：热数据在原始表，历史趋势在小 rollup 表，两边各留各的。细节见《时序数据压缩与保留策略》。

## 六、五个坑

1. **rollup 不是自动的。** 没有后台任务会替你刷 `ticks_1m`。刷新要你自己用 cron、K8s CronJob 或调度器按节奏跑 `INSERT ... WHERE timestamp > <水位>`。忘了刷新，看板就停在最后一次高水位。
2. **刷新窗口要幂等。** 用「rollup 自身最大时间戳」当水位、`WHERE timestamp > 水位` 追加，重跑不会重复计数。别用「原始表最大时间戳」，那样刷新间隙进来的行会漏。
3. **别在 rollup 上再套大窗口 `SAMPLE BY` 扫全表。** rollup 的意义就是让看板少扫。看板直接查 `ticks_1m`，不要再 `FROM ticks_1m ... SAMPLE BY 1h` 去扫整张 rollup。
4. **OHLC 的 `open/close` 依赖窗口内顺序。** QuestDB 按时间戳排序取开收，乱序写入（out-of-order）会扰动开收价。tick 入库前最好先按 symbol+时间整理，或接受乱序带来的开收抖动。
5. **表名和列名以实际为准。** 建 rollup 时列名是你自己起的（`o/h/l/c/v`），别假设等于原始表列名。看板查询前 `SHOW COLUMNS FROM ticks_1m` 对一遍。

## 七、下一步

- 想给 rollup 表加保留和冷热分层，看《时序数据压缩与保留策略》。
- 想取「每个 symbol 最新一行」做实时视图，配合《LATEST BY 指南》。
- 想把分钟级 rollup 直接喂给交易图表，看《从 Tick 到 K 线》。

`SAMPLE BY` 负责「算得对」，rollup 表负责「存得快」。预聚合把一次性的窗口计算变成可重复追加的小表，是 QuestDB 里最划算的一笔性能投资。
