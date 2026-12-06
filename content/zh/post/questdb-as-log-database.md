---
title: "QuestDB 日志数据库实战：用 ILP 把应用日志写进时序数据库"
description: "QuestDB 日志数据库实战：把应用日志写进时序库，level、host、service 做 SYMBOL 标签，message 做 VARCHAR，PARTITION BY DAY 加 RETENTION 自动清旧日志。本文含可运行建表、ILP 写入、Python Handler、日志查询、错误率告警与保留策略。"
date: 2026-12-06
lastmod: 2026-12-06
slug: questdb-as-log-database
tags:
  - QuestDB
  - 日志
  - ILP
  - 时序数据库
  - 实战
categories:
  - 实战
toc: true
---

# QuestDB 日志数据库实战：用 ILP 把应用日志写进时序数据库

应用日志里有很大一部分是带时间戳的结构化事件，天然是时序数据。用 ELK 或 Loki 存日志要一整套组件，成本高。换个思路：直接把日志当事序事件写进 QuestDB，一个库同时扛指标和日志，旧日志靠分区保留自动清掉。这篇给一条直接能用的日志链路。

## 1. 建模：日志长什么样

一条日志拆成三类字段：

- **标签（SYMBOL）**：`service`、`host`、`level`、`endpoint`。基数低、要按它们聚合过滤。
- **值（VARCHAR / 数值）**：`message`（文本）、`latency_ms`（耗时）。
- **时间**：日志发生的时刻，即 `ts`。

建表：

```sql
CREATE TABLE logs (
    ts TIMESTAMP DEFAULT now(),
    service SYMBOL,
    host SYMBOL,
    level SYMBOL,
    endpoint SYMBOL,
    latency_ms DOUBLE,
    message VARCHAR
) PARTITION BY DAY RETENTION 14;
```

`RETENTION 14` 表示只留 14 天日志，更早的分区自动删。

## 2. 用 ILP 写日志

每条日志一行 Line Protocol，标签放前面，字段在后：

```
logs,service=checkout,host=web-03,level=ERROR,endpoint=/pay latency_ms=812 message="payment timeout, retry 2" 1729824000000000000
```

`message` 里有逗号和引号时，要用引号把值包起来。批量写：

```python
import urllib.request

lines = [
    'logs,service=checkout,host=web-01,level=INFO,endpoint=/pay latency_ms=42 message="order accepted"',
    'logs,service=checkout,host=web-03,level=ERROR,endpoint=/pay latency_ms=812 message="payment timeout, retry 2"',
    'logs,service=api,host=api-02,level=WARN,endpoint=/user latency_ms=190 message="slow query 300ms"',
]
body = "\n".join(lines).encode()
req = urllib.request.Request(
    "http://localhost:9009/",
    data=body,
    headers={"Content-Type": "text/plain"},
    method="POST",
)
with urllib.request.urlopen(req) as r:
    print(r.status)
```

## 3. 常用日志查询

```sql
-- 最近 100 条 ERROR，按时间倒序
SELECT ts, service, host, message
FROM logs
WHERE level = 'ERROR'
ORDER BY ts DESC
LIMIT 100;

-- 每个服务每小时的错误数
SELECT service,
       count_if(level = 'ERROR') AS errors,
       count(*) AS total
FROM logs
SAMPLE BY 1m
ORDER BY errors DESC;

-- 平均/95 分位耗时，按 endpoint 拆
SELECT endpoint,
       AVG(latency_ms) AS avg_ms,
       percentile(latency_ms, 95) AS p95_ms
FROM logs
WHERE service = 'checkout'
  AND ts >= today_at(0)
GROUP BY endpoint;
```

上面这条按 `endpoint` 拆；想定位到具体哪台机器在抖，把 `GROUP BY endpoint` 换成 `GROUP BY host` 再跑一遍即可。

## 4. 写入端：把应用日志接进来

不必手写 curl。Python 的 `logging` 可以用一个 Handler 直接刷到 QuestDB：

```python
import logging, urllib.request, time

class QuestDBHandler(logging.Handler):
    def __init__(self, url="http://localhost:9009/", service="checkout"):
        super().__init__()
        self.url, self.service = url, service
    def emit(self, record):
        msg = record.getMessage().replace('"', "'")
        line = (f'logs,service={self.service},host=web-01,'
                f'level={record.levelname},endpoint=/api '
                f'message="{msg}" {int(time.time()*1e9)}\n')
        req = urllib.request.Request(self.url, data=line.encode(),
                headers={"Content-Type": "text/plain"}, method="POST")
        urllib.request.urlopen(req)

logging.getLogger().addHandler(QuestDBHandler())
logging.error("payment timeout, retry 2")
```

生产上别一条日志发一次请求：在内存里攒批、几百到几千行一起刷，或者走 Kafka 由 QuestDB 从 Kafka 摄取，否则日志写入的延迟会拖慢应用本身。

## 5. 错误率与简单告警

把每分钟错误率算出来，可以直接当告警依据：

```sql
-- 每分钟错误率
SELECT count_if(level = 'ERROR') AS errors,
       count(*) AS total,
       round(100.0 * count_if(level = 'ERROR') / count(*), 2) AS err_pct
FROM logs
SAMPLE BY 1m;
```

在 Grafana 里用 QuestDB 数据源配这条查询，对 `err_pct` 设阈值（比如连续 3 分钟 > 5%）就能告警。日志类指标窗口取 1m~5m，别开太大，否则峰值会被稀释。再配一条"无数据"规则：应用静默、日志断流时同样能触发，避免"不写日志就当没事"。

## 6. 三个坑

1. **message 别写成 SYMBOL**：日志正文每行都不同，是典型高基数，必须 `VARCHAR`。
2. **标签基数要控住**：`endpoint`、`level` 没问题；如果把 `user_id`、`request_id` 当标签，SYMBOL 字典会炸。唯一值放 `message` 或 VARCHAR 字段。
3. **高吞吐要批量写**：一条一条 POST 撑不住日志量，攒批（几百到几千行）再写，或走 Kafka 管道。

## 7. 和专门日志栈的取舍

QuestDB 不追求全文检索和复杂 trace 分析，但胜在：一个库同时存指标和日志、`PARTITION BY + RETENTION` 零运维清旧数据、查询就是 SQL、直接接 Grafana 出面板。日志量大到需要全文搜索或跨服务 trace 时，再上专门的日志栈不迟。

## 8. 保留策略与磁盘

日志写得快、删得也快。`PARTITION BY DAY RETENTION 14` 意味着磁盘上最多约 14 天的日志，第 15 天起旧分区自动删。峰值很高、想留更久，就把分区放大到 `PARTITION BY MONTH` 并配更大的 `RETENTION`；只想留 3 天，直接 `RETENTION 3`。建表时定好，省掉后期手工 drop 分区的活。还可以把"日志量随时间变化"画进 Grafana，随时核对保留期设得是否太短、数据会不会提前消失。

## 下一步

下一篇讲 `LATEST BY` 一条命令取"每台设备的最新读数"，做当前状态面板非常好用。
