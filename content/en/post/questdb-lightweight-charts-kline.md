---
title: "From Tick to Candlestick: QuestDB + Lightweight-Charts Trading Panel, End to End"
description: "A QuestDB trading chart tutorial: aggregate ticks into one-minute candles with SAMPLE BY and INTERVAL, fetch the JSON over the REST API, render candlesticks and volume with TradingView's Lightweight-Charts, and handle the timezone, empty-window and late-tick pitfalls with runnable code."
date: 2026-12-23
lastmod: 2026-12-23
slug: questdb-lightweight-charts-kline
tags:
  - QuestDB
  - Candlestick Chart
  - Lightweight-Charts
  - OHLCV
  - SAMPLE BY
  - Trading
categories:
  - In Practice
toc: true
---

# From Tick to Candlestick: QuestDB + Lightweight-Charts Trading Panel, End to End

The most common ask in a trading system: your ticks already live in QuestDB, and you now want a candlestick chart with a volume pane in the browser. The standard recipe is three steps — **aggregate ticks into 1-minute bars with `SAMPLE BY`, fetch them over REST, and render with TradingView's open-source Lightweight-Charts**. Everything below is runnable; the last section is the pitfall list.

## 1. Data model and the K-line SQL

A typical tick table:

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

Two choices matter: `symbol` as a `SYMBOL` column (low cardinality, big memory saving) plus a symbol index so filtered K-line queries actually use it; and `PARTITION BY DAY` so late data and drops stay clean.

Ticks to 1-minute candles:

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

What `SAMPLE BY` and `INTERVAL` do:

- `SAMPLE BY 1m` folds ticks into one-minute windows; the `ts` in each result row is the **window start**;
- `INTERVAL 5m` emits a row even for an empty window (aggregates come back NULL) and tolerates five minutes of late data — a tick that arrives three minutes late still lands in the minute it belongs to. For candlesticks this is the correct setting, otherwise the chart shows missing minutes or a last bar that keeps changing.

## 2. Fetching over REST

QuestDB's HTTP API (port 8812 by default) returns JSON directly:

```bash
curl -G "http://localhost:8812/api/v1/execute" \
  --data-urlencode "query=SELECT ts, first(price) AS open, last(price) AS close, min(price) AS low, max(price) AS high, sum(size) AS volume FROM ticks WHERE symbol='AAPL' AND ts >= '2026-12-22T00:00:00Z' SAMPLE BY 1m INTERVAL 5m"
```

(The legacy `/execute` endpoint still works.) Response shape:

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

Watch the layout: `values` is **column-major** — each outer array is one whole column, and the i-th element of every column forms the i-th row. The classic frontend bug is reading it as "outer = row, inner = column" and transposing the entire table.

## 3. Rendering with Lightweight-Charts

TradingView's Lightweight-Charts ships candlesticks out of the box. Its one hard requirement: `time` is a **UTC epoch-seconds number**, not a string. Frontend TypeScript:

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
      time: Math.floor(new Date(r.ts).getTime() / 1000), // UTC epoch seconds
      open: r.open, high: r.high, low: r.low, close: r.close,
    };
  });
  data.sort((a, b) => a.time - b.time);
  candles.setData(data);
};

await fetchKline('AAPL', '2026-12-22');
```

`/api/klines` is your own backend proxy that runs the REST query against QuestDB — do not expose 8812 directly to browsers.

Key points:

- **Time conversion**: QuestDB stores UTC; `new Date(ts).getTime()/1000` gives epoch seconds for the chart library;
- `setData` expects ascending, unique timestamps — `SAMPLE BY` output is already sorted;
- **Empty minutes**: with `INTERVAL`, empty windows return NULLs — drop them or forward-fill from the previous close, or you get broken candles;
- **Volume pane**: add a histogram series on its own price scale:

```ts
const volume = chart.addHistogramSeries({
  priceScaleId: 'vol', priceFormat: { type: 'volume' },
});
chart.priceScale('vol').applyOptions({ scaleMargins: { top: -0.2, bottom: 0 } });
```

## 4. Pitfall list

- **Timezones**: QuestDB stores UTC and the chart library wants epoch seconds. Mixing local time into the conversion shifts every candle by hours in a way that is hard to spot visually;
- **Empty windows**: `INTERVAL` returns NULLs for empty minutes — handle them before rendering;
- **Late ticks**: without `INTERVAL`, a tick that is three minutes late either lands in the wrong window or is dropped. With `INTERVAL 5m`, the last few bars keep moving until the window closes — expected behavior, not a bug;
- **Caching**: do not cache the live bars, or the chart tail never updates;
- **Cardinality and scan range**: for whole-market candles, always carry the symbol filter plus a partition filter (`ts >= ...`) so queries do not scan full history.

## 5. Next steps

Continuous tick streaming: see the ILP ingestion guide. Latest price per symbol: see the `LATEST_BY` guide. No frontend appetite: the Grafana dashboard post gets you a candle-like panel in ten minutes.
