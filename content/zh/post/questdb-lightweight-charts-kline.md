---
title: "从 Tick 到 K 线：QuestDB + Lightweight-Charts 交易图表实战"
description: "QuestDB 交易图表实战：tick 数据用 SAMPLE BY + INTERVAL 聚合成 1 分钟 K 线，REST API 取 JSON，TradingView Lightweight-Charts 渲染 K 线与成交量，覆盖时区、空窗口、迟到 tick 三大坑、5 秒轮询实时刷新、成交量副图对齐与后端代理写法，前端代码可直接跑。"
date: 2026-12-23
lastmod: 2026-12-23
slug: questdb-lightweight-charts-kline
tags:
  - QuestDB
  - K 线图
  - Lightweight-Charts
  - OHLCV
  - SAMPLE BY
  - 交易面板
categories:
  - 实战
toc: true
---

# 从 Tick 到 K 线：QuestDB + Lightweight-Charts 交易图表实战

交易系统里最常见的需求：tick 已经存进 QuestDB，现在要一个浏览器里的 K 线图加成交量。标准解法三步走——**`SAMPLE BY` 把 tick 聚合成 1 分钟 K 线、REST 取数、TradingView 开源的 Lightweight-Charts 渲染**。全程代码可跑，最后一节是踩坑清单。

## 一、数据模型与 K 线 SQL

典型的 tick 表：

```sql
CREATE TABLE ticks
(
    ts TIMESTAMP,
    symbol SYMBOL CAPACITY 256,
    price DOUBLE,
    size DOUBLE,
    PARTITION BY DAY,
    INDEX idx_symbol ON symbol (symbol)
);
```

两个选择值得注意：`symbol` 用 `SYMBOL` 类型（低基数，省内存），并建 symbol 索引让带过滤的 K 线查询走索引；按天分区，迟到数据与删数据都干净。

tick 到 1 分钟 K 线：

```sql
SELECT
    ts,
    first(price) AS open,
    last(price)  AS close,
    min(price)   AS low,
    max(price)   AS high,
    sum(size)    AS volume,
    count(*)     AS tick_count
FROM ticks
WHERE symbol = 'AAPL'
  AND ts >= '2026-12-22T00:00:00Z'
SAMPLE BY 1m INTERVAL 5m
```

`SAMPLE BY` 和 `INTERVAL` 在做什么：

- `SAMPLE BY 1m`：把 tick 折进 1 分钟窗口，结果行的 `ts` 是**窗口起点**；
- `INTERVAL 5m`：窗口内没有 tick 也输出一行（聚合列为 NULL），并容忍 5 分钟内的迟到数据——晚到 3 分钟的 tick 仍归入它该在的那一分钟。做 K 线这是正确姿势，否则图上会出现「缺分钟」或「最后一根 K 线一直在变」。

## 二、REST 取数

QuestDB 的 HTTP API（默认 8812）直接返回 JSON：

```bash
curl -G "http://localhost:8812/api/v1/execute" \
  --data-urlencode "query=SELECT ts, first(price) AS open, last(price) AS close, min(price) AS low, max(price) AS high, sum(size) AS volume FROM ticks WHERE symbol='AAPL' AND ts >= '2026-12-22T00:00:00Z' SAMPLE BY 1m INTERVAL 5m"
```

（老版本的 `/execute` 端点同样可用。）响应结构：

```json
{
  "columns": [
    {"name": "ts"}, {"name": "open"}, {"name": "close"}, {"name": "high"},
    {"name": "low"}, {"name": "volume"}
  ],
  "values": [
    ["2026-12-22T00:00:00.000000000Z", 214.1, 214.3, 214.5, 214.0, 8341.2],
    ["2026-12-22T00:01:00.000000000Z", 214.3, 214.2, 214.4, 214.1, 5120.0]
  ]
}
```

注意 `values` 是**列优先**数组：每个外层数组是一整列，各列的第 i 个元素组成第 i 行。前端解析时最常见的 bug 就是当成「外层是行、内层是列」，结果整张表串位。

## 三、Lightweight-Charts 渲染

TradingView 的开源库 Lightweight-Charts 原生支持 K 线，唯一硬要求：**time 传 UTC 秒级 UNIX 时间戳**，不是字符串。前端 TypeScript：

```ts
import { createChart, ColorType } from 'lightweight-charts';

const chart = createChart(document.body, {
  autoSize: true,
  layout: { background: ColorType.Solid, color: '#0e1117' },
});

const candles = chart.addCandlestickSeries({
  upColor: '#26a69a', downColor: '#ef5350',
  borderUpColor: '#26a69a', borderDownColor: '#ef5350',
  wickUpColor: '#26a69a', wickDownColor: '#ef5350',
});

const fetchKline = async (symbol: string, day: string) => {
  const { columns, values } =
    await (await fetch(`/api/klines?symbol=${symbol}&day=${day}`)).json();
  const names = columns.map((c: { name: string }) => c.name);
  const data = values.map((row: any[]) => {
    const r: Record<string, any> = {};
    names.forEach((n, i) => (r[n] = row[i]));
    return {
      time: Math.floor(new Date(r.ts).getTime() / 1000), // UTC 秒
      open: r.open, high: r.high, low: r.low, close: r.close,
    };
  });
  data.sort((a, b) => a.time - b.time);
  candles.setData(data);
};

await fetchKline('AAPL', '2026-12-22');
```

`/api/klines` 是你自己的后端代理：内部对 QuestDB 发起上面的 REST 查询，避免把 8812 直接暴露到浏览器。

几个要点：

- **时间换算**：QuestDB 的 ts 是 UTC，`new Date(ts).getTime()/1000` 得到秒级 UNIX 时间戳，直接传给图表库；
- `setData` 要求时间升序且唯一——`SAMPLE BY` 的输出天然满足；
- **空分钟**：带 `INTERVAL` 时空窗口的 open/close 是 NULL，渲染前要么过滤掉，要么用前一根收盘价填充，否则画出断头 K 线；
- **成交量副图**：加一个 histogram 系列，挂独立价格轴：

```ts
const volume = chart.addHistogramSeries({
  priceScaleId: 'vol', priceFormat: { type: 'volume' },
});
chart.priceScale('vol').applyOptions({ scaleMargins: { top: -0.2, bottom: 0 } });
// 成交量与 K 线逐行对齐：从列优先 values 里取 volume 列
const volIdx = names.indexOf('volume');
volume.setData(
  data.map((d, i) => ({ time: d.time, value: values[i][volIdx] as number }))
);
```

## 四、实时刷新：轮询就够，不需要 WebSocket

QuestDB 没有推送接口，面板的实时化通常就是简单轮询：

```ts
const REFRESH_MS = 5000;

const refreshLast = async (symbol: string) => {
  const { columns, values } =
    await (await fetch(`/api/klines-live?symbol=${symbol}`)).json();
  const names2 = columns.map((c: { name: string }) => c.name);
  // 只处理最后 3 根：用 update 替换/追加单根，不整段重 set
  for (let i = Math.max(0, values[0].length - 3); i < values[0].length; i++) {
    const r: Record<string, any> = {};
    names2.forEach((n, j) => (r[n] = values[j][i]));
    candles.update({
      time: Math.floor(new Date(r.ts).getTime() / 1000),
      open: r.open, high: r.high, low: r.low, close: r.close,
    });
  }
};

setInterval(() => refreshLast('AAPL'), REFRESH_MS);
```

两个要点：

- 实时 bar 用 `update` 而不是 `setData`：`setData` 每次都重建整个系列，`update` 只替换/追加一根 bar，长时间挂着的 CPU 开销小得多；
- 后端的 `/api/klines-live` 就是对前面的 SQL 加一个 `ts >= now() - 3m` 过滤，只取最近几根；配合 `INTERVAL 5m`，实时 bar 会在窗口关闭前持续被修正，行为和静态 K 线一致，用户看到的图不会跳。

## 五、坑位清单

- **时区**：QuestDB 存 UTC，图表库要秒级 UNIX 时间戳。换算里混进本地时区，整根 K 线平移几小时，肉眼难查；
- **空窗口**：`INTERVAL` 下空分钟返回 NULL，渲染前必须处理；
- **迟到 tick**：不加 `INTERVAL`，晚到 3 分钟的 tick 要么进错窗口要么被丢；加了 `INTERVAL 5m`，图上前 5 分钟的 K 线会「还在动」直到窗口关闭——这是预期行为不是 bug；
- **缓存**：别把最新几根 K 线缓存住，否则图尾永远不更新；
- **基数与扫描范围**：全市场画 K 线时一定带上 symbol 过滤 + 分区过滤（`ts >= ...`），别让查询扫全表历史。

## 六、下一步

tick 要持续灌进来：读《QuestDB ILP 摄入指南》；要查「每个 symbol 的最新价」：读《LATEST_BY 实战指南》；不想写前端，读《Grafana IoT 仪表板》十分钟出一个类似面板。
