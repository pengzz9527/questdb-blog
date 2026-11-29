---
title: "时序事实表 × 维度表：QuestDB JOIN 的正确姿势（LEFT JOIN 防丢数据）"
description: "时序事实表（tick、读数、成交）常要关联维度表（设备目录、交易品种、交易所）补全属性。本文讲清 QuestDB 中事实表 join 维度表的正确写法：INNER 会悄悄丢数据、为什么用 LEFT JOIN，维度表该长什么样，以及 ASOF JOIN 和键值 join 的分界，附可运行的建表与查询。"
date: 2026-11-29
lastmod: 2026-11-29
slug: questdb-fact-dimension-join
tags:
  - QuestDB
  - JOIN
  - 事实表
  - 维度表
  - Time Series
categories:
  - 核心语法
toc: true
---

# 时序事实表 × 维度表：QuestDB JOIN 的正确姿势

跑时序系统的人迟早会碰到这个模型：一张**事实表**存高频读数（tick、传感器、成交），一张**维度表**存静态属性（设备编号、品种、交易所）。查询时想把 `host`、`symbol` 这些键翻译成"人话"（设备名、品种名、所属地区）。坑点几乎全在 `JOIN` 的写法上。这篇把正确姿势写死。

## 1. 事实表和维度表长什么样

事实表是时序表，带设计 timestamp，高频写入：

```sql
CREATE TABLE trades (
  ts    timestamp,
  symbol symbol index=3,
  side   symbol,
  price  double
);
-- 写入（ILP）
-- trades,symbol=EURUSD,side=buy price=1.083 1759603200000000000
```

维度表**不是时序表**，没有设计 timestamp，是一张普通的参考表：

```sql
CREATE TABLE fx_dim (
  symbol   symbol,
  base     symbol,
  quote    symbol,
  exchange symbol,
  region   varchar
);
INSERT INTO fx_dim VALUES
  ('EURUSD', 'EUR', 'USD', 'EBS',  'EU'),
  ('EURUSD', 'EUR', 'USD', 'LMAX', 'EU'),
  ('USDJPY', 'USD', 'JPY', 'EBS',  'APAC');
```

关键认知：**维度表就是普通 QuestDB 表**，键值 JOIN 不需要任何时间戳。`ASOF JOIN` 是另一回事（两张时序表按时间对齐），别混用。

## 2. 为什么必须用 LEFT JOIN，而不是 INNER

用 `INNER JOIN` 关联事实表和维度表，会发生静默丢数据：

```sql
-- 危险：INNER JOIN 会丢掉 fx_dim 里查不到的 symbol
SELECT t.ts, t.symbol, t.price, d.exchange, d.region
FROM trades t
JOIN fx_dim d ON (t.symbol = d.symbol)
WHERE t.ts >= ts '2026-10-04T00:00:00Z';
```

只要某笔成交的 `symbol`（比如新上的 `GBPAUD`）还没进 `fx_dim`，这笔事实行就**整行消失**，而且没有任何报错。事实表是"真相"，维度表是"注解"，注解缺失不该删真相。正确写法：

```sql
SELECT t.ts, t.symbol, t.price,
       coalesce(d.exchange, 'UNKNOWN') AS exchange,
       coalesce(d.region, 'UNKNOWN')   AS region
FROM trades t
LEFT JOIN fx_dim d ON (t.symbol = d.symbol)
WHERE t.ts >= ts '2026-10-04T00:00:00Z';
```

`LEFT JOIN` 保证每一笔事实行都在；维度缺失时补 `UNKNOWN`（`coalesce`）。聚合时也不会把缺失品种的成交量算丢。

## 3. 维度表的设计约束

- **低基数、基本静态**：维度表的行数远小于事实表（几百到几万行），更新频率低。如果"维度"本身也在高频变，那它其实是事实表，不该放维度里。
- **键要低基数并建索引**：`symbol`、`host`、`device_id` 这些列用 `symbol` 类型并给 `index`，QuestDB 用 posting 索引加速键值匹配。维度表里同样如此。
- **一维多行要意识到**：上面 `fx_dim` 里 `EURUSD` 出现两次（EBS 和 LMAX），LEFT JOIN 会让一笔成交**匹配出两行**。如果维度是多对一（一个品种多所），要么先按交易所过滤，要么把维度收敛成一对一，再 join。

## 4. 关联后聚合：按"人话"维度出报表

有了 join，报表就能按可读维度出数：

```sql
SELECT
  region,
  exchange,
  count(*)            AS trades,
  sum(1.0)            AS rows_kept,
  avg(price)          AS avg_price
FROM trades t
LEFT JOIN fx_dim d ON (t.symbol = d.symbol)
SAMPLE BY 1h
FILL(none);
```

`region` 和 `exchange` 来自维度表，聚合落在"人话"上而不是裸的 `symbol` 上。这就是星型模型（fact + dimension）在时序库里的样子。

## 5. 键值 JOIN 与 ASOF JOIN 的分界

- **事实表 join 维度表**（本文）：键值相等（`ON (a.symbol = b.symbol)`），维度表无时间戳，用 `INNER`/`LEFT`。
- **事实表 join 另一张时序表**：两条时间序列按时间戳对齐，用 `ASOF JOIN`（取"不晚于"最近的一条）或 `SPLICE`/`WINDOW`。

QuestDB 支持 `INNER`、`OUTER`（含 LEFT/RIGHT）、`CROSS` 以及时序专用的 `ASOF`、`SPLICE`、`LT`、`HORIZON`、`WINDOW`；`FULL JOIN` 目前还没实现（在路线图上）。

另外注意：**`ASOF JOIN` 假设两侧时间戳有序**，数据乱序时结果不确定——乱序数据的处理单独成篇，见 [QuestDB 乱序写入与 O3 机制](/zh/post/questdb-out-of-order-writes/)。

## 6. 坑清单

- 用 `INNER JOIN` 关联维度 → 事实行静默丢失。改用 `LEFT JOIN` + `coalesce`。
- 维度表多对一 → join 出重复行，先收敛维度。
- 维度列没上 `symbol` 索引 → 大表键值匹配变慢。
- 把"高频变化的属性"塞进维度表 → 它其实是事实表，模型就错了。

## 7. 下一步

- 按时间对齐两条时序（成交 × 报价）：[QuestDB ASOF JOIN 指南](/zh/post/questdb-asof-join-guide/)。
- 维度表里的 `symbol` 高基数如何优化：[QuestDB SYMBOL 类型与基数](/zh/post/questdb-symbol-type-vs-varchar-benchmark/)。

## 参考

- [QuestDB 文档：JOIN 关键字](https://questdb.io/docs/query/sql/join/)
- [QuestDB 文档：ASOF JOIN](https://questdb.io/docs/query/sql/asof-join/)
- [QuestDB 文档：SYMBOL 类型](https://questdb.io/docs/reference/sql/data-types/symbol/)

## 相关文章

- [QuestDB 与 ClickHouse：时序场景该选谁](/zh/post/questdb-vs-clickhouse/)
- [QuestDB 异常检测：Z-Score 与滑动窗口](/zh/post/questdb-anomaly-detection-zscore/)
