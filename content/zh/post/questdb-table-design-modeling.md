---
title: "QuestDB 建表与数据建模入门：字段类型、ILP 字段映射与分区一次讲清"
description: "QuestDB 建表与数据建模入门：每张时序表都要有 TIMESTAMP ts 列做首列，字段类型、PARTITION BY 分区、保留策略与 ILP 字段映射共同决定存储占用与查询性能。本文给出可运行的 CREATE TABLE、ILP 写入示例、聚合查询和一份不踩坑的建表清单，并附 Docker 端到端运行方法。"
date: 2026-12-06
lastmod: 2026-12-06
slug: questdb-table-design-modeling
tags:
  - QuestDB
  - 数据建模
  - ILP
  - 时序数据库
  - 入门
categories:
  - 入门
toc: true
---

# QuestDB 建表与数据建模入门：字段类型、ILP 字段映射与分区一次讲清

我见过大多数"QuestDB 查得慢 / 磁盘吃得多"的吐槽，根子都不在引擎，而在建表那一刻：字段类型选错、分区没设、保留没给。时序表和关系表不是一回事，照搬 MySQL 的习惯会直接踩坑。这篇把建表的四要素——字段类型、分区、保留、ILP 字段映射——一次讲透，全部给可运行代码。

## 1. 两个硬约束

QuestDB 的表本质上是"按时间排序的列式存储"，建表有两条铁律：

1. **必须有 `ts` 时间戳列**：类型是 `TIMESTAMP`，可以加 `DEFAULT now()`，这样写入时不显式给时间戳就自动填当前时刻。
2. **`ts` 是 ILP 行里的第一个字段**：Line Protocol 写入时 `ts` 放行首，QuestDB 靠它判断行落在哪个分区、是否乱序。

最简单的表：

```sql
CREATE TABLE sensor (
    ts TIMESTAMP DEFAULT now(),
    device_id SYMBOL,
    temperature DOUBLE,
    humidity DOUBLE
);
```

## 2. 字段类型怎么选（最容易错的一环）

| 列的性质 | 推荐类型 | 原因 |
|---|---|---|
| 时间 | `TIMESTAMP` | 必须是 ts，支持 `now()` |
| 低基数标签（几千种取值以内） | `SYMBOL` | 字典编码，存储小、GROUP BY 快 |
| 连续指标值 | `DOUBLE` | 温度、湿度、价格 |
| 计数器 / 整数指标 | `LONG` / `INTEGER` | 请求数、字节数 |
| 高基数文本（消息、唯一 ID） | `VARCHAR` | 取值几乎不重复 |
| 布尔标记 | `BOOLEAN` | 0/1 标志位 |

关键判断是 **SYMBOL vs VARCHAR**：基数（去重取值数）在 1 万以内 → `SYMBOL`；超过 → `VARCHAR`。把高基数列写成 SYMBOL，字典会膨胀，聚合反而变慢，这个问题值得单独跑基准。

## 3. 分区与保留

时序数据只增不减，建表时就要定好分区和保留，后面改代价很大：

```sql
CREATE TABLE metrics (
    ts TIMESTAMP DEFAULT now(),
    host SYMBOL,
    cpu DOUBLE,
    mem DOUBLE
) PARTITION BY DAY RETENTION 30;
```

- `PARTITION BY DAY`：每天一个物理分区文件，查询和删除都以分区为单位。
- `RETENTION 30`：自动删除 30 天前的分区，不用手动清。
- 写入率低、单量大时可用 `PARTITION BY MONTH RETENTION 12`。

坑点：保留是按分区粒度生效的。用 DAY 分区时，最小保留单位是"天"，没法只留某一天的部分数据。

## 4. ILP 字段映射

建完表，数据靠 Line Protocol 进来。每行映射到表的一行，字段顺序要和表列对齐：

```
sensor,device_id=sensor-01 temperature=21.5, humidity=48.0 1729824000000000000
```

- `sensor` —— 表名
- `device_id=sensor-01` —— tag（SYMBOL 标签），用来分组
- `temperature=21.5, humidity=48.0` —— field（指标值）
- 结尾 `1729824000000000000` —— 纳秒时间戳，即 `ts`；省略则填 `now()`

两种写入方式：

```bash
# curl 逐行
echo 'sensor,device_id=sensor-01 temperature=21.5' | curl -T - http://localhost:9009/
```

```python
# Python 批量写（推荐）
import urllib.request

lines = [
    "sensor,device_id=sensor-01 temperature=21.5 humidity=48.0 1729824000000000000",
    "sensor,device_id=sensor-02 temperature=22.1 humidity=47.2 1729824000000000000",
]
body = "\n".join(lines).encode()
req = urllib.request.Request(
    "http://localhost:9009/",
    data=body,
    headers={"Content-Type": "text/plain"},
    method="POST",
)
with urllib.request.urlopen(req) as r:
    print(r.status)  # 204 表示写入成功
```

## 5. 端到端跑一遍

起容器、建表、写数、查：

```bash
docker run -d --name questdb \
  -p 8080:8080 -p 9000:9000 -p 9009:9009 \
  -v /tmp/questdb_data:/var/lib/questdb \
  questdb/questdb:latest
```

```sql
-- 验证写入
SELECT * FROM sensor ORDER BY ts DESC LIMIT 5;

-- 按设备聚合，每 10 秒一个桶
SELECT device_id,
       AVG(temperature) AS avg_t,
       MAX(temperature) AS max_t
FROM sensor
SAMPLE BY 10s
ORDER BY avg_t;
```

## 6. 时间戳精度与更多建模细节

几个容易忽略的点，建表前想清楚能少返工：

- **精度**：`TIMESTAMP` 是纳秒级，ILP 行尾时间戳也是纳秒。上游只有毫秒精度时，写入前乘 `1000000` 补齐，别指望数据库自动换算。
- **列顺序**：把低基数的 SYMBOL 列放在前面，分区裁剪和分组都更省。把高基数列、消息列放后面。
- **默认值**：除 `ts` 的 `now()` 外，其他列也能给默认值；ILP 写入时缺某个 tag/field，就用默认值补齐，方便协议演进。
- **多行 ILP**：一次请求可以带多行，每行一条记录，换行分隔。攒批再写，吞吐远高于逐行 POST。
- **建表清单**：先定 `ts` → 定 SYMBOL 标签 → 定指标列 → 定 `PARTITION BY` → 定 `RETENTION` → 定 `VARCHAR` 兜底列。顺序照做，基本不踩坑。

## 7. 三个常见坑

1. **ts 没放首列**：ILP 行首必须是 `ts`，顺序错了会乱序或分区错位。
2. **高基数列写成 SYMBOL**：订单号、trace id 这类唯一值塞进 SYMBOL，字典爆炸。用 `VARCHAR`。
3. **没设保留**：表无限增长，删旧数据得手动 drop 分区，不如建表时一次定好。

## 下一步

表结构只是起点。下一篇讲 `LATEST BY` 一条命令取"每台设备的最新读数"，以及把 QuestDB 当日志库来存应用日志。
