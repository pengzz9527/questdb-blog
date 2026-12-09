---
title: "QuestDB 分位数完全指南：p95 / p99 一条 SQL 算出来"
description: "QuestDB 分位数计算完全指南：approx_percentile、percentile_cont、percentile_disc 三大函数对比，覆盖 p95 延迟 SLO、按 SYMBOL 分组、SAMPLE BY 日粒度、窗口函数形态与数组批量分位数，含可运行 SQL、选型表、常见坑与老版本 CDF 迁移说明。"
date: 2026-12-09
lastmod: 2026-12-09
slug: questdb-cdf-percentiles-guide
tags:
  - QuestDB
  - 分位数
  - 核心语法
  - 时序数据库
  - 聚合函数
categories:
  - 核心语法
toc: true
---

# QuestDB 分位数完全指南：p95 / p99 一条 SQL 算出来

做延迟 SLO、报价分布、tick 价差监控，绕不开一个问题：p95 是多少？QuestDB 里有三个分位数函数，用途和代价各不相同——`approx_percentile`（近似、内存恒定）、`percentile_cont`（精确、插值）、`percentile_disc`（精确、返回真实数据值）。这篇把它们讲透，附可运行代码，最后给一张选型表。

## 1. 三个函数各管什么

- **`approx_percentile(value, percentile [, precision])`**：基于 HdrHistogram 的近似分位数。内存占用与组内行数无关（每组一个直方图），适合百万行、上千组的场景。限制：输入必须是非负数，负值会直接报错。
- **`percentile_cont(value, percentile)`**（别名 `quantile_cont`）：精确的连续分位数，按 SQL 标准定义，在两个最近值之间线性插值。位置公式：按升序第 `percentile * (n - 1)` 处（0-based）。
- **`percentile_disc(value, percentile)`**（别名 `quantile_disc`）：精确的分位数，结果一定是输入里真实存在的值——取升序第 `ceil(percentile * n)` 个。对 tick 价格、整数计数这类"插值没意义"的场景更对味。

后两个是 QuestDB 10.1 加入的，顺手关了一个多年的 feature request；关键差异：**它们接受负值**，`approx_percentile` 不接受。三者都支持数组入参，一次算多个分位数：

```sql
SELECT percentile_cont(price, ARRAY[0.5, 0.95, 0.99]) FROM trades;
```

老教程里可能见过 `CDF(col, n)`（n 是 0–100 的百分位）的写法，那是早期版本的分位数函数；当前文档与 10.x 版本中它已被上面这套函数取代，新代码别再写 `CDF`。

## 2. 端到端示例

建一张延迟表，ILP 灌数：

```sql
CREATE TABLE latency (
    ts TIMESTAMP DEFAULT now(),
    host SYMBOL,
    endpoint SYMBOL,
    ms DOUBLE
) PARTITION BY DAY;
```

```bash
echo 'latency,host=h-01,endpoint=/api ms=12.4 1733750400000000000
latency,host=h-01,endpoint=/api ms=18.1 1733750401000000000
latency,host=h-01,endpoint=/api ms=450.9 1733750402000000000
latency,host=h-01,endpoint=/ws ms=3.2 1733750400000000000
latency,host=h-01,endpoint=/ws ms=5.8 1733750401000000000' \
  | curl -T - http://localhost:9009/
```

然后一条 SQL 出 p50 / p95 / p99：

```sql
SELECT endpoint,
       percentile_cont(ms, 0.5)  AS p50,
       percentile_cont(ms, 0.95) AS p95,
       percentile_disc(ms, 0.99) AS p99
FROM latency
WHERE ts >= now() - 1h
GROUP BY endpoint;
```

或者一行拿全，不用列三个别名：

```sql
SELECT endpoint, percentile_cont(ms, ARRAY[0.5, 0.95, 0.99]) AS ps
FROM latency
GROUP BY endpoint;
```

结果是一列 `DOUBLE[]`，Grafana 里配合数组展开或多序列查询就能画成分位数阶梯图。

## 3. 按天滚动：分位数 + SAMPLE BY

SLO 报表通常要"每天一个 p95"。把 `SAMPLE BY` 加进来即可：

```sql
SELECT date(ts) AS d,
       approx_percentile(ms, 0.95, 3) AS p95
FROM latency
SAMPLE BY 1d
FILL(null);
```

`precision` 给 3 意味着直方图保留 3 位有效数字的分辨率——毫秒级延迟完全够用。这里用近似版是有意为之：按天 × 按 host 分组时，组数一多，精确版要把每组的原始值都拉进内存，近似版每组只占一个直方图。

## 4. 窗口形式：把全组分位数贴回每一行

`percentile_cont` / `percentile_disc` 同时有窗口函数形态（10.1 起），它作用于整个分区而不是帧，专门用来"拿每一行和全组分布比"：

```sql
SELECT ts, symbol, price,
       percentile_cont(price, 0.99) OVER (PARTITION BY symbol) AS p99
FROM trades
WHERE ts >= now() - 1d;
```

再过滤出超 p99 的异常成交：

```sql
SELECT * FROM (
    SELECT ts, symbol, price,
           percentile_disc(price, 0.99) OVER (PARTITION BY symbol) AS p99
    FROM trades
)
WHERE price > p99;
```

注意窗口形态没有帧子句——它永远是整分区，不是"到当前行为止"。想要滚动窗口分位数，得用 `avg` 这类支持帧的聚合自己搭，或者降采样后近似。

## 5. 选型表

| | approx_percentile | percentile_cont | percentile_disc |
|---|---|---|---|
| 精确度 | 近似（HdrHistogram） | 精确，插值 | 精确，真实值 |
| 内存 | 每组恒定（一个直方图） | 与组内行数相关 | 与组内行数相关 |
| 负值 | 不支持，报错 | 支持 | 支持 |
| 版本 | 老版本就有 | 10.1+ | 10.1+ |
| 适用 | 大基数、粗粒度 SLO | 延迟 SLO、分布统计 | tick 价格、整数计数 |

一句话：**组不大、要精确、值可能为负 → 精确版；组很多很大、要快省内存 → 近似版；价格类离散值 → `percentile_disc`。**

## 6. 三个坑

1. **近似版喂负值直接报错**，不是返回 null。温度、收益率这类会过零的指标，用 `percentile_cont`，或者先做偏移（加一个大常数）再还原。
2. **`precision` 不是"百分比误差"**，是直方图保留的有效数字位数（0–5）。拿 0 精度去算微秒级延迟，出来的 p95 会粗得没法定级。
3. **分位数是组级统计，不是滚动值**。`percentile_cont` 窗口形态永远是整分区；要"最近 5 分钟 p95"得配合 `SAMPLE BY 5m` 或子查询切窗口。

## 下一步

- 窗口函数全貌（`OVER` 子句、移动平均、VWAP）见《[QuestDB 窗口函数实战](/zh/post/questdb-window-functions-guide/)》。
- 把分位数阈值当异常线：滚动 z-score 告警见《[QuestDB 异常检测实战](/zh/post/questdb-anomaly-detection-zscore/)》。
- 降采样画图别裸拉全量：`SAMPLE BY` 完全指南见《[QuestDB SAMPLE BY 完全指南](/zh/post/questdb-sample-by-complete-guide/)》。

## 参考

- [QuestDB 文档：聚合函数（approx_percentile / percentile_cont / percentile_disc）](https://questdb.com/docs/query/functions/aggregation/)
- [QuestDB 10.1 发布说明：精确分位数](https://questdb.com/blog/questdb-10-1-release)
- [QuestDB 文档：窗口函数参考（分位数窗口形态）](https://questdb.com/docs/query/functions/window-functions/)
