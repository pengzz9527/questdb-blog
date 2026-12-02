---
title: "QuestDB 窗口函数实战：OVER 子句、移动平均与 VWAP 一次讲清"
description: "移动平均、累计量、VWAP、逐行排名、取前一行——时序分析里最高频的活儿，QuestDB 都能纯 SQL 干完。本文把 OVER 子句拆成 PARTITION/ORDER/frame 三块，讲清 ROWS 与 RANGE 帧的区别、CUMULATIVE 简写、命名窗口，附 VWAP 与滚动波动的可运行 SQL，以及 WHERE 里写窗口函数等常见坑。"
date: 2026-12-02
lastmod: 2026-12-02
slug: questdb-window-functions-guide
tags:
  - QuestDB
  - 窗口函数
  - OVER子句
  - 移动平均
  - VWAP
categories:
  - 核心语法
toc: true
---

# QuestDB 窗口函数实战：OVER 子句、移动平均与 VWAP

"过去 20 根 bar 的平均价是多少？今天累计成交了多少？每只票的换手率排第几？"——这类问题在时序分析里出现的频率，大概高于其他所有 SQL 功能。传统写法要么把数据导出到 pandas 做 rolling，要么写自关联子查询。QuestDB 的窗口函数把这件事拉回 SQL 里：`函数(...) OVER (...)`，一行算完，结果逐行保留。

## 1. OVER 子句的三块积木

窗口函数的通用形态是：

```sql
函数(参数) OVER (
    [PARTITION BY 列]        -- 分组：每组独立重算
    [ORDER BY 列]            -- 组内顺序
    [帧子句]                 -- 当前行前后取多少行
);
```

三块积木各管一件事：

- **PARTITION BY** 把表切成若干组，窗口函数在每组内独立计算。多标的混存一张表时，必须用它把 BTC 和 ETH 隔开，否则累计量会把所有品种搅在一起。
- **ORDER BY** 定义组内行的逻辑顺序，与查询外层的 ORDER BY 无关。
- **帧子句（frame）** 决定相对当前行取哪些行，比如 `ROWS BETWEEN 3 PRECEDING AND CURRENT ROW` 就是"当前行加前 3 行"。

QuestDB 对时序表有个针对性优化：当窗口 ORDER BY 的列就是表的指定时间戳（designated timestamp）时，数据本来就按时间有序，引擎会跳过冗余排序，这部分没有额外开销。

## 2. ROWS 帧与 RANGE 帧

两种帧的语义差别很大，选错会得到完全不同的结果：

```sql
-- ROWS：按物理行数
sum(price) OVER (ORDER BY timestamp ROWS BETWEEN 2 PRECEDING AND CURRENT ROW);

-- RANGE：按时间戳值
sum(price) OVER (ORDER BY timestamp RANGE BETWEEN '1' MINUTE PRECEDING AND CURRENT ROW);
```

ROWS 帧精确取 3 行；RANGE 帧取"当前时刻往前 1 分钟内"的所有行——行情稀疏时是 1 行，密集时可能是几百行。时序场景里"过去 1 分钟的波动"基本都应该用 RANGE。

还有一个易踩的坑：RANGE 帧遇到同一时间戳的"并列行"（peers）时，QuestDB 目前把它们当独立行处理，不产生 SQL 标准要求的一致结果，上游已在跟踪这个问题。如果你的 tick 里同一纳秒有多行，别依赖 RANGE 帧的精确语义，先用 SAMPLE BY 降采样。

## 3. 高频函数速查

| 类别 | 函数 | 说明 |
| --- | --- | --- |
| 偏移 | `lag` / `lead` | 取前一行 / 后一行（支持 IGNORE NULLS） |
| 排名 | `rank` / `dense_rank` / `row_number` / `ntile` | 组内排名 |
| 聚合 | `sum` / `avg` / `min` / `max` / `count` / `stddev` / `variance` / `covar_samp` / `corr` | 窗口内聚合 |
| 百分位 | `percentile_cont` / `percentile_disc` / `cume_dist` / `percent_rank` | 组级分布 |
| 精度 | `ksum` | Kahan 补偿求和，长序列累加更稳 |

注意 `lag`、`lead`、排名类函数不看帧子句，只看 PARTITION 和 ORDER；`avg`、`sum`、`stddev` 这些才吃帧。

## 4. 四个可运行示例

先起一个实例灌点数据：

```bash
docker run -t -i --rm \
  -p 8812:8812 -p 9009:9009 -p 8817:8817 -p 8900-8999:8900-8999 \
  -v $(pwd):/var/lib/questdb questdb/questdb:latest
```

```sql
CREATE TABLE ticks (
    symbol SYMBOL,
    price DOUBLE,
    volume DOUBLE
) TIMESTAMP (ts) PARTITION BY DAY;

ILP: ticks,30s symbol=BTC-USDT price=101320.5 volume=1.2 ts=1753000000000000000
ILP: ticks,30s symbol=BTC-USDT price=101400.0 volume=0.8 ts=1753000010000000000
ILP: ticks,30s symbol=BTC-USDT price=101350.0 volume=1.5 ts=1753000020000000000
```

**① 移动平均（ROWS 帧）**：当前行加前 3 行的均价。

```sql
SELECT symbol, price, ts,
       avg(price) OVER (
           PARTITION BY symbol
           ORDER BY ts
           ROWS BETWEEN 3 PRECEDING AND CURRENT ROW
       ) AS moving_avg_4
FROM ticks;
```

**② 累计量**：QuestDB 提供 `CUMULATIVE` 简写，等价于 `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`。

```sql
SELECT ts, volume,
       sum(volume) OVER (ORDER BY ts CUMULATIVE) AS running_total
FROM ticks;
```

**③ VWAP**：先 SAMPLE BY 出 1 分钟 OHLCV，再用命名窗口做日内累计加权均价。窗口函数之间的算术运算（如 `sum(...) / sum(...)`）需要 9.3.1+，旧版本要套 CTE。

```sql
WITH ohlcv AS (
    SELECT ts, symbol,
           first(price) AS open,
           max(price)   AS high,
           min(price)   AS low,
           last(price)  AS close,
           sum(volume)  AS volume
    FROM ticks
    SAMPLE BY 1m
)
SELECT ts, symbol, open, high, low, close, volume,
       sum((high + low + close) / 3 * volume) OVER w
           / sum(volume) OVER w AS vwap
FROM ohlcv
WINDOW w AS (ORDER BY ts CUMULATIVE)
ORDER BY ts;
```

**④ 取前一行算价格变动**：

```sql
SELECT ts, price,
       lag(price) OVER (PARTITION BY symbol ORDER BY ts) AS prev_price,
       price - lag(price) OVER (PARTITION BY symbol ORDER BY ts) AS delta
FROM ticks;
```

## 5. 两个必踩的坑

**坑一：窗口函数不能写在 WHERE 里。** `WHERE avg(price) OVER (...) > 100` 会直接报错。正确姿势是 CTE 先算出来再过滤：

```sql
WITH x AS (
    SELECT ts, avg(price) OVER (ORDER BY ts CUMULATIVE) AS cum
    FROM ticks
)
SELECT * FROM x WHERE cum > 1000;
```

**坑二：漏写 ORDER BY 不等于"从头累计"，而是整组同一个值。** `avg(price) OVER (PARTITION BY symbol)` 对每行返回的是全组均值，四行全是 101。想要"到当前行为止"的语义必须显式写 `ORDER BY ts`。

## 6. QuestDB 独有点：SUBSAMPLE keep flag

除了标准窗口函数，QuestDB 还有一组时序专属的降采样保留标记函数：`cadence`（每 N 行取一行）、`lttb`（最小三角形算法，图表降采样）、`minmax`（每桶保极值，不丢高低价）、`m4`（每桶保首末极值）、`sdt`（Swinging Door Trending，误差有界）、`uniform`（等间隔取行）。它们返回的是"保留哪些行"的标记，配合外层过滤可以把百万行 tick 压成几千行再画图，这些函数会拒绝显式帧子句。

## 下一步

- 窗口函数只算单表；要拿另一张表的数据进窗口聚合，用 QuestDB 的 `WINDOW JOIN`，概念完全不同，别混用。
- 信号对齐（"下单时刻的最近成交价"）请上 ASOF JOIN，那篇文章里有一对一的例子。
- 窗口结果要实时刷新，看 `LIVE` 查询加 `REFRESH EVERY`。
