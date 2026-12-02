---
title: "金融 Tick 回测流水线：QuestDB 把 Tick 重采样成 Bar，再喂给 Python 策略"
description: "量化回测最常见的做法是把 tick 全量导进 pandas，内存直接爆掉。这条流水线把重采样层放进 QuestDB：tick 用 ILP 写入一张 SYMBOL 表，SQL 里 SAMPLE BY 出 1 秒 / 1 分钟 bar，Python 只取 bar 做策略与净值曲线，附可运行脚本与三个防未来函数的细节。"
date: 2026-12-02
lastmod: 2026-12-02
slug: questdb-financial-tick-backtesting
tags:
  - QuestDB
  - 量化回测
  - Tick数据
  - 重采样
  - Python
categories:
  - 实战
toc: true
---

# 金融 Tick 回测流水线：QuestDB 把 Tick 重采样成 Bar，再喂给 Python 策略

一条 L2 行情一天能产生几千万行 tick，全量拉进 pandas 做回测，内存和速度都会先于你的策略崩溃。常见的折中是把重采样（tick → 1s/1m bar）也交给 Python 做，结果瓶颈只是从"策略太慢"挪到了"聚合太慢"。

QuestDB 适合把这条线切在中间：**tick 的存储与重采样交给数据库，策略逻辑与净值计算交给 Python**。bar 级数据只有 tick 的几千分之一，Python 拿得动、转得快，而 QuestDB 对聚合的吞吐正是它的强项。整条流水线长这样：

```
行情源 → ILP 写入 ticks 表 → SQL: SAMPLE BY 出 1s/1m bar（OHLCV）
        → Python 拉 bar（REST / iob 客户端）→ 策略逐 bar 循环 → 净值曲线
```

## 1. 表设计：一表多品种，SYMBOL 打底

```sql
CREATE TABLE ticks (
    symbol   SYMBOL,     -- 高基数字符串用 SYMBOL，存储和 join 都更省
    price    DOUBLE,
    size     DOUBLE,
    side     CHAR       -- 'B' 买 'S' 卖
) TIMESTAMP (ts) PARTITION BY DAY;

CREATE TABLE bars_1m (
    symbol   SYMBOL,
    open     DOUBLE,
    high     DOUBLE,
    low      DOUBLE,
    close    DOUBLE,
    volume   DOUBLE
) TIMESTAMP (ts) PARTITION BY DAY;
```

tick 按天分区，热数据留本地、冷数据转 Parquet 的对象存储，是时序保留策略的标准三件套，前一篇保留策略文里讲过。多品种共用一张 tick 表，靠 `symbol` 这一列（SYMBOL 类型）区分。

写入用 ILP，带纳秒时间戳：

```
ILP: ticks,5000 symbol=600519.SS price=1688.50 size=100 side=B ts=1753344000000000000
```

## 2. SQL 重采样：SAMPLE BY 出 bar

```sql
-- 1 分钟 OHLCV，按品种分组
INSERT INTO bars_1m
SELECT symbol,
       first(price) AS open,
       max(price)   AS high,
       min(price)   AS low,
       last(price)  AS close,
       sum(size)    AS volume
FROM ticks
WHERE ts IN '2026-07-24'
GROUP BY symbol, SAMPLE BY 1m;
```

注意 `GROUP BY symbol, SAMPLE BY 1m` 的写法：先按品种分，再在每种内部按 1 分钟切窗，不会把两个品种的 bar 混在一起。

跨时区回测时给 SAMPLE BY 带时区，避免 UTC 切窗切错交易所时段：

```sql
SELECT symbol, ts, close
FROM bars_1m
WHERE ts IN '$last 90d'
SAMPLE BY 1d TIMEZONE('Asia/Shanghai');
```

指标也可以顺手在 SQL 里算好再交给 Python，比如 20 根 bar 的滚动波动：

```sql
SELECT ts, symbol, close,
       stddev(close, 20) OVER (
           PARTITION BY symbol ORDER BY ts
           RANGE BETWEEN '19' MINUTE PRECEDING AND CURRENT ROW
       ) AS roll_vol
FROM bars_1m
WHERE symbol = '600519.SS';
```

## 3. Python 侧：拉 bar、跑策略、出净值

用 REST 端点把 bar 取成 DataFrame（`pip install pandas requests` 即可）：

```python
import requests, pandas as pd, io

URL = "http://localhost:8812"

def fetch_bars(symbol: str, since: str) -> pd.DataFrame:
    q = (f"SELECT ts, open, high, low, close, volume FROM bars_1m "
         f"WHERE symbol='{symbol}' AND ts IN '{since}' ORDER BY ts")
    r = requests.get(f"{URL}/query", params={"query": q, "type": "csv"}, timeout=30)
    r.raise_for_status()
    return pd.read_csv(io.StringIO(r.text))

def backtest_ma(df: pd.DataFrame, fast=5, slow=20, fee=0.0003):
    df = df.sort_values("ts").reset_index(drop=True)
    df["ma_fast"] = df.close.rolling(fast).mean()
    df["ma_slow"] = df.close.rolling(slow).mean()
    df["pos"] = (df.ma_fast > df.ma_slow).shift(1).astype(int)  # 关键：shift(1)
    df["ret"] = df.close.pct_change().fillna(0)
    df["strat_ret"] = df.pos * df.ret - (df.pos != df.pos.shift(1)).abs() * fee
    df["equity"] = (1 + df.strat_ret).cumprod()
    return df

df = fetch_bars("600519.SS", "2026-09-01")
res = backtest_ma(df)
print(res.equity.iloc[-1], "终值倍数;  最大回撤:",
      (res.equity / res.equity.cummax() - 1).min())
```

`shift(1)` 是这条流水线的命门：第 t 根 bar 收盘后才知道 t+1 根该持有什么仓位，信号必须滞后一根，否则就是未来函数，回测曲线好看得没有意义。

## 4. 三个容易翻车的细节

**① bar 的时间戳口径。** `SAMPLE BY` 产出的 bar 时间戳是窗口起点，而很多数据商给的是窗口结束时间。跨数据源对齐前先统一口径，否则 1 分钟 bar 整体错位 1 分钟，策略触发全乱。

**② 首根 bar 不完整。** 数据缺失时第一根 1m bar 可能只有 30 秒的量，直接参与均值会系统性偏低。回测里常见处理：`WHERE count() > N` 过滤掉残缺窗口，或在 SQL 里先 `SELECT count(*) AS n ... GROUP BY symbol, SAMPLE BY 1m` 打标记。

**③ 费用与滑点别省。** 上面的 `fee=0.0003` 只是单边佣金，高频换手策略还要加滑点项。回测里成本假设越乐观，实盘差距越大，这是老生常谈但真没人改。

## 5. 性能与容量怎么估

QuestDB 的强项就是这里：单节点 ILP 写入百万行/秒量级，而 bar 聚合是 SQL 内置操作，不需要把中间数据搬进 Python。经验值：一天的 tick 存盘后（Parquet 冷数据）大约几 GB 到几十 GB，重采样成 1m bar 后数据量掉到原来的 1/500 以下，Python 端一条请求几毫秒拿回整月 bar。

想再进一步，把 ASOF JOIN 接进来做"下单时刻对齐成交价"的撮合模拟，把信号 bar 和 tick 对齐计算滑点——那是另一篇文章的主题。

## 下一步

- 数据保留与冷热分层：`TO PARQUET` 转冷 + TTL，见《时序数据压缩与保留》。
- 指标告警与异常检测：滚动 z-score 在 QuestDB 里一条 SQL 出结果。
- 把 bar 表接 Grafana，净值曲线直接上图。
