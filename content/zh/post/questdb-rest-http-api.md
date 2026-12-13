---
title: "QuestDB REST / HTTP API：不用客户端查时序数据，curl 与 Python 一步接入"
description: "想在浏览器、curl 或应用里查时序数据，又不想开 SQL 客户端？QuestDB 自带 REST/HTTP API：9000 端口跑 SQL 直接回 JSON，/imp 还能传 CSV 入库，支持 basic auth 与 fmt=json。本文给 curl 与 Python 完整接入、JSON 结构、认证与 5 个接入坑。"
date: 2026-12-13
lastmod: 2026-12-13
slug: questdb-rest-http-api
tags:
  - QuestDB
  - REST API
  - HTTP
  - Python
  - 数据接入
categories:
  - 实战
toc: true
---

# QuestDB REST / HTTP API：不用客户端查时序数据，curl 与 Python 一步接入

时序数据的常见消费姿势是：工程师在 Grafana 看大盘，但偶尔你想从一段脚本、一个后端接口、甚至浏览器地址栏里直接把结果拿出来。这时候开一个 SQL 客户端很别扭。QuestDB 在 9000 端口（HTTP）上内置了 REST / HTTP API：你发 SQL，它回 JSON；你传 CSV，它帮你入库。整条链路只用 `curl` 和标准 HTTP 客户端就能打通，不用装任何数据库驱动。

## 1. 接口有哪些

QuestDB 的 HTTP 面主要三个入口点：

| 入口 | 方法 | 作用 |
|---|---|---|
| `/api/v1/sql/execute?query=...` | GET | 跑一条 SQL，返回 JSON 结果集 |
| `/exec` | POST | 跑一条 SQL，返回结果（历史别名，写法同上） |
| `/imp` | POST | 上传 CSV 导入数据 |

响应默认是给"人看"的表格样式，加 `fmt=json` 就拿到结构化 JSON，方便程序解析。

## 2. 用 curl 查数据

最基本的查询——GET，把 SQL 放进 URL 编码的 `query` 参数：

```bash
curl -G \
  --data-urlencode "query=SELECT timestamp, price FROM trades LIMIT 2;" \
  --data-urlencode "count=true" \
  http://localhost:9000/api/v1/sql/execute
```

HTTP 200 时返回体长这样：

```json
{
  "query": "SELECT timestamp, price FROM trades LIMIT 2;",
  "columns": [
    { "name": "timestamp", "type": "TIMESTAMP" },
    { "name": "price", "type": "DOUBLE" }
  ],
  "timestamp": 0,
  "dataset": [
    ["2024-01-01T00:00:00.000000Z", 142.5],
    ["2024-01-01T00:00:01.000000Z", 142.75]
  ],
  "count": 2
}
```

`columns` 给列名和类型，`dataset` 是二维数组（行 × 列），`count` 是行数。想再拿执行耗时，加上 `timings=true`，响应里会出现 `timings: { compiler, count, execute }`。

开启认证后，把 basic auth 带上即可：

```bash
curl -G --data-urlencode "query=SELECT 1;" \
  -u "my_user:my_password" \
  http://localhost:9000/api/v1/sql/execute
```

## 3. 用 /imp 传 CSV 入库

不想写 ILP，直接把一张 CSV 表灌进去：

```bash
curl -F data=@weather.csv \
  'http://localhost:9000/imp?overwrite=true&name=new_table&timestamp=ts&partitionBy=MONTH'
```

程序化上传时把响应解析成 JSON 更省事，加 `fmt=json`：

```json
{
  "status": "OK",
  "location": "new_table",
  "rowsRejected": 0,
  "rowsImported": 3,
  "header": false,
  "columns": [
    { "name": "col1", "type": "SYMBOL", "size": 4, "errors": 0 },
    { "name": "col2", "type": "DOUBLE", "size": 8, "errors": 0 }
  ]
}
```

`rowsRejected` 不为 0 时先看 `columns` 里哪列 `errors` 有值，通常是时间戳格式或字段类型对不上。

## 4. 用 Python 接入

后端脚本里，`requests` 一行搞定查询：

```python
import requests

host = "http://questdb-host:9000"
sql  = "SELECT symbol, count() AS cnt FROM trades WHERE ts > now() - INTERVAL '1h' LATEST ON ts PARTITION BY symbol"

r = requests.get(f"{host}/api/v1/sql/execute", params={"query": sql})
r.raise_for_status()
data = r.json()
for row in data["dataset"]:
    print(row)
```

长查询、含中文或带换行的 SQL 走 POST 更稳：

```python
import requests

host = "http://questdb-host:9000"
sql  = "SELECT count() FROM trades WHERE ts > now() - INTERVAL '1h'"

r = requests.post(f"{host}/exec", params={"query": sql}, auth=("my_user", "my_password"))
rows = r.json()["dataset"]
```

## 5. 三条数据通道怎么选

QuestDB 其实给了三条进出的路：REST/HTTP、ILP、PostgreSQL 线协议。选错通道是最常见的性能事故。

| 通道 | 端口 | 适合 | 不适合 |
|---|---|---|---|
| REST/HTTP | 9000 | 即席查询、脚本、小批 CSV 导入 | 高吞吐实时写 |
| ILP | 9009 | 高吞吐流式/批量写入 | 读查询 |
| PG 线协议 | 8812 | psql、Grafana、ORM、复杂 SQL | 批量灌数 |

三条原则：

1. **写走 ILP，读走 PG 或 REST。** ILP 是纯写入通道（Line Protocol），没有查询能力；一说"写时序数据"，第一反应应该是 9009，不是 9000。
2. **REST 是轻读通道。** 一次性被脚本或后端调用，REST 够用；要频繁交互式探索，用 Grafana 或 psql 走 PG 线协议，别拿 REST 循环打。
3. **CSV 导入是一次性迁移工具。** `/imp` 适合灌历史数据，实时流一律走 ILP，不要循环 POST CSV。

分清这三条，"该打哪个端口"就不再是猜。

## 6. 五个接入坑

1. **GET 的 SQL 塞在 URL 里，有长度上限**：长查询、带 `SAMPLE BY` 大模板的，改走 POST，别硬塞 `--data-urlencode`。
2. **默认没有认证，靠网络隔离**：生产环境务必开 basic auth 并把 9000 端口放进内网/安全组，不要直接暴露公网。
3. **REST 适合读，别用来写海量数据**：高吞吐写入走 ILP（9009）；`/imp` 只适合一次性批量灌 CSV，不适合实时流。
4. **`/imp` 的时间戳格式要对齐 schema**：`rowsRejected` 非零多半是时间戳 pattern 或类型不符，先在 query 里用 `toTimestamp` 核对格式。
5. **`fmt=json` 才方便程序解析**：默认响应是给人看的，脚本解析记得加这个参数，否则要去拆表格文本。

## 7. 下一步

REST API 解决的是"轻查询 + 轻导入"。要交互式探索，给 Grafana 装 QuestDB 官方驱动，直接在浏览器里写 SQL（见《零成本自建：QuestDB + Grafana 构建 IoT 传感器仪表板》）；要程序化高速写入，用 ILP 或 Python 客户端（见《QuestDB Python 客户端实战》）；要读懂慢查询，用 `EXPLAIN`（见《QuestDB 查询调优》）。三条路各管一段，拼起来就是完整的"写入 → 查询 → 可视化"链路。
