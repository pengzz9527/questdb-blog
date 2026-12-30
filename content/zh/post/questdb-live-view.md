---
title: "QuestDB LIVE VIEW：增量维护的时序聚合，免重算的移动平均与 VWAP"
description: "QuestDB 10 新增 LIVE VIEW（beta）：对 WAL 表上的窗口函数查询做增量维护，每次底表提交自动刷新，读它就像读普通表。拆解 FLUSH EVERY / IN MEMORY / START FROM 三件套，附滚动 VWAP 与会话统计示例，列出创建期会拒绝的查询形态与运维命令。"
date: 2026-12-30
lastmod: 2026-12-30
slug: questdb-live-view
tags:
  - QuestDB
  - LIVE VIEW
  - 窗口函数
  - 时序聚合
  - VWAP
categories:
  - 实战
toc: true
---

# QuestDB LIVE VIEW：增量维护的时序聚合，免重算的移动平均与 VWAP

实盘看板要显示每个标的的 300 笔移动平均、滚动一小时 VWAP。常规做法有两种，都不理想：

- **查询时现算窗口函数**：每次 `SELECT` 重放 300 行窗口，低频查询没感觉，高并发的看板就顶不住；
- **rollup 定时任务**（`SAMPLE BY` 出桶再 INSERT）：桶粒度粗，做不了"每笔成交一刷新"的逐行窗口。

QuestDB 10 引入了第三种对象：**LIVE VIEW**。它对单张 WAL 表上的窗口函数查询做增量维护——底表每次提交，视图结果自动追算，读视图和读普通表没有区别。（当前为 beta，支持的 SQL 面故意收窄，下面会列全。）

## 一、语法骨架

```sql
CREATE LIVE VIEW trades_ma
FLUSH EVERY 1s
IN MEMORY 5s
PARTITION BY HOUR
START FROM NOW
AS
SELECT timestamp, symbol, price,
  avg(price) OVER (
    PARTITION BY symbol ORDER BY timestamp ROWS 300 PRECEDING
  ) AS moving_avg
FROM trades;
```

四个部件的含义：

| 子句 | 作用 |
|---|---|
| `FLUSH EVERY 1s`（必填） | 计算行多久持久化到磁盘；管的是耐久度与崩溃恢复时长，不是读新鲜度——直接 SELECT 永远读到最新计算行。最小 100ms，默认上限 60 分钟 |
| `IN MEMORY 5s` | 最近 5 秒的产出留在 RAM 里供新鲜读，旧数据落盘。必须 ≥ `FLUSH EVERY` |
| `PARTITION BY HOUR` | 视图磁盘层的分区，缺省继承底表 |
| `START FROM NOW / BEGINNING / '2026-04-01T00:00:00Z'`（必填） | 事件时间下界。`BEGINNING` 会把建表时已存在的历史做一次**可恢复的初始种子**，然后继续追新提交 |

底表照旧建：

```sql
CREATE TABLE trades (
  symbol SYMBOL,
  side SYMBOL,
  price DOUBLE,
  amount DOUBLE,
  timestamp TIMESTAMP
) TIMESTAMP(timestamp) PARTITION BY DAY;
```

## 二、两个可以直接抄的形态

**滚动 1 小时买盘 VWAP**（时间型 `RANGE` 帧 + 过滤，卖单既不显示也不进窗口）：

```sql
CREATE LIVE VIEW trades_buy_vwap_1h
FLUSH EVERY 1s
START FROM NOW
AS
SELECT
  timestamp, symbol, price,
  sum(price * amount) OVER w / sum(amount) OVER w AS vwap_1h
FROM trades
WHERE side = 'buy'
WINDOW w AS (
  PARTITION BY symbol ORDER BY timestamp RANGE '1' HOUR PRECEDING
);
```

**纽约开盘起算的会话统计**：`ANCHOR DAILY '09:30' 'America/New_York'` 让窗口每个交易日 9:30（美东，自动跟夏令时）重置——成交序号、会话累计量、EMA、VWEMA、价差全部随开盘清零，`lag` 在每笔会话第一笔成交上返回 NULL；旁边挂一个不受锚点影响的 20 笔 SMA 对照：

```sql
CREATE LIVE VIEW trades_ny_session
FLUSH EVERY 1s
START FROM NOW
AS
SELECT
  timestamp, symbol, price,
  row_number() OVER s AS trade_seq,
  sum(amount) OVER s AS session_volume,
  avg(price, 'period', 20) OVER s AS ema20,
  avg(price, 'period', 20, amount) OVER s AS vwema20,
  price - lag(price) OVER s AS price_change,
  avg(price) OVER (PARTITION BY symbol ORDER BY timestamp ROWS 19 PRECEDING) AS sma20
FROM trades
WINDOW s AS (
  PARTITION BY symbol ORDER BY timestamp ANCHOR DAILY '09:30' 'America/New_York'
);
```

锚点还支持任意表达式：`ANCHOR EXPRESSION timestamp_floor('1h', timestamp)` 就是每小时重置。锚点窗口必须是**命名窗口**（写不进内联 `OVER (...)`）、按底表列直接 `PARTITION BY`、至少被一个窗口函数直接引用，一个视图最多一个锚点窗口。

## 三、读、运维与元数据

视图就是表：

```sql
SELECT timestamp, symbol, vwap_1h
FROM trades_buy_vwap_1h
WHERE timestamp > now() - INTERVAL 1h;
```

健康检查与开关：

```sql
SELECT view_name, base_table_name, view_status, lag_seqtxn FROM live_views();

ALTER LIVE VIEW trades_ma SUSPEND WAL;   -- 暂停 WAL 追算（排障/维护）
ALTER LIVE VIEW trades_ma RESUME WAL;     -- 恢复
DROP LIVE VIEW trades_ma;
```

`lag_seqtxn` 是视图落后底表的提交序号，追平即 0；`wal_tables()` 能列出处于 suspended 状态的视图。

## 四、创建期会拒绝什么

LIVE VIEW 在 `CREATE` 时做完整校验，过不了就建不出来——这是优点（不会建个半残视图再报错），也是约束：

- 只读**一张** WAL 底表；无 JOIN / 子查询 / CTE / 普通视图，不能读另一个 live view；
- 设计时间戳必须按原名普通列选出，不许改名、不许计算、不许在 `WHERE` 里过滤它；
- 必须含至少一个可增量维护的窗口函数；无帧或 `UNBOUNDED PRECEDING` 起头的帧必须锚点化；
- `PARTITION BY` 键不能是 VARCHAR/UUID/DECIMAL/BINARY/数组，VARCHAR 键先 `::symbol`；
- 排名函数（`row_number`/`rank`/`dense_rank`）只允许锚点窗口；`lead()` 不支持，用 `lag()`；
- `SAMPLE BY`、`GROUP BY`、`LATEST ON`、`DISTINCT`、`LIMIT`、非确定函数（`now()` 等）和绑定变量全部拒绝。

## 五、坑清单

1. **写放大**：`FLUSH EVERY` 越小越持久但写盘越频繁；单 SYMBOL 分区键还会让每个底表提交单独写盘（为迟到行修复服务），吞吐敏感就把 `cairo.live.view.checkpoint.repair.sparse.publication.enabled` 置 `false` 再建视图。
2. **beta 边界**：函数清单在扩，`percent_rank`、`cume_dist`、`ntile` 这类多趟函数暂不支持，别写进去。
3. **`START FROM NOW`** 取的是建视图瞬间的引擎时钟，别指望它"从现在开始追"。
4. **和 rollup 的分工**：LIVE VIEW 管逐行窗口（MA/VWAP/EMA），`SAMPLE BY` rollup 管粗粒度桶聚合，两者不互斥，看板上可以一起用。

## 六、下一步

乱序写入与迟到行怎么并进窗口，看本站《乱序写入》；粗粒度降采样继续用《预聚合 rollup》；服务端内存/刷新参数在官方 live-views 配置页。
