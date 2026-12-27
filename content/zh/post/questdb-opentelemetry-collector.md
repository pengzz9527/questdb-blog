---
title: "OpenTelemetry Collector 将 APM 指标写入 QuestDB：可观测性数据进时序库"
description: "OpenTelemetry 指标进 QuestDB 实操：Collector 收 OTLP，prometheusremotewrite 导出器指向 QuestDB 9002，APM 延迟吞吐错误率变 SQL；附 collector 配置、表结构、p99 与 RED 查询、Grafana 面板、高基数与采样五个坑。"
date: 2026-12-27
lastmod: 2026-12-27
slug: questdb-opentelemetry-collector
tags:
  - QuestDB
  - OpenTelemetry
  - 可观测性
  - APM
  - Grafana
categories:
  - 实战
toc: true
---

# OpenTelemetry Collector 将 APM 指标写入 QuestDB：可观测性数据进时序库

应用埋好 OpenTelemetry SDK，指标、追踪、日志三路数据都进了 Collector。可问题来了：这些数据往哪存？Jaeger 只存 trace，Prometheus 默认十五天，Elasticsearch 又贵又重。想要一份「能查 SQL、能留一年、压缩率高」的归宿，时序数据库是对的选择。QuestDB 在这条链路上的位置，是 OpenTelemetry Collector 的长期存储后端。

这篇给完整链路：Collector 用 OTLP 收数据，走 `prometheusremotewrite` 导出器把指标写进 QuestDB 的 9002 远程写入口，指标从此 SQL 可查、可留一年、可算分位数。再附 trace 侧的处理思路、p99 与 RED 查询、Grafana 面板接法，以及高基数、采样、collector 内存这几个坑。

## 一、先说清楚 QuestDB 在这一段的角色

```
应用（OTel SDK）
   │  OTLP（gRPC 4317 / HTTP 4318）
   ▼
OpenTelemetry Collector
   ├─ receivers: otlp
   ├─ processors: memory_limiter / batch / tail sampling
   └─ exporters:
        ├─ prometheusremotewrite ──> QuestDB :9002（指标）
        └─ questdb（contrib，span/日志）
                                      │
                                      ▼
                          QuestDB（9009 ILP / 8812 PG / 9002 RW）
                              ├─ 8812  ← Grafana（PG 插件）
                              └─ 9002  ← Collector 远程写入
```

两个必须说清的点：

第一，QuestDB 对指标的原生入口是 Prometheus 远程写入协议，端口 9002。它不讲 OTLP，所以中间必须有一个 Collector 把 OTel 指标转成 Prometheus 语义（名字带 `otel_` 前缀的指标会被映射成带下划线的指标名）。Collector 的 `prometheusremotewrite` 导出器干的就是这件事。

第二，trace（span）和日志是另一回事。指标走 9002 是官方支持的主路径；span 侧社区有 contrib 的 `questdb` 导出器把 span 写进 QuestDB 表，这里给思路与配置骨架，具体字段以 contrib 文档为准，因为它的配置键名随版本变过。

## 二、起一个 QuestDB 实例

```bash
docker run -d --name questdb \
  -p 9009:9009 -p 9002:9002 -p 8812:8812 -p 8880:8880 \
  -v $(pwd)/questdb_data:/var/lib/questdb/root \
  -e QUESTDB_ROOT=questdb -e QUESTDB_ADMIN_PASSWORD=admin \
  questdb/questdb:latest
```

9009 是 ILP、9002 是 Prometheus 远程写入、8812 是 Postgres 线协议、8880 是 Web 控制台。这里只用到 9002 和 8812。

## 三、Collector 配置

```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    limit_mib: 512
    spike_limit_mib: 128
  batch:
    timeout: 5s
    send_batch_size: 1024

exporters:
  # 指标：转成 Prometheus 语义，远程写入 QuestDB 9002
  prometheusremotewrite:
    remote_write:
      endpoint: "http://localhost:9002/"
  # trace：contrib 的 questdb 导出器（字段以 contrib 文档为准）
  questdb:
    endpoint: "http://localhost:9009"

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheusremotewrite]
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [questdb]
```

注意 `prometheusremotewrite` 的配置键名随 Collector 版本变过：较新的构建用 `remote_write.endpoint`，更老的用顶层 `endpoint`。跑起来报「unknown field」就对照你那个版本的 schema 改，别硬套。

起 Collector：

```bash
docker run -d --name otelcol -p 4317:4317 -p 4318:4318 \
  -v $(pwd)/otel-collector-config.yaml:/etc/otelcol/config.yaml \
  otel/opentelemetry-collector-contrib:latest \
  --config /etc/otelcol/config.yaml
```

## 四、QuestDB 里落成了什么

`prometheusremotewrite` 写进来后，QuestDB 会按指标名建表，资源属性变成列。典型一张延迟直方图会长这样：

```sql
SHOW TABLES;
-- 例如 http_server_duration_bucket / http_server_duration_count ...

SELECT * FROM http_server_duration_bucket
WHERE timestamp > now() - INTERVAL 10 MINUTE
ORDER BY timestamp DESC
LIMIT 20;
```

资源属性（`service.name`、`http.request.method` 之类）被映射成下划线列名，指标名里的点变成下划线。表名和列名以你实际看到的为准，先 `SHOW COLUMNS FROM <表>` 对一遍。

## 五、把指标变分析查询

有了表，APM 常见的几个数都能 SQL 出来：

```sql
-- 过去 1 小时 p99 延迟（直方图分桶累加，或若已存 _quantile 直接用）
SELECT
    service_name,
    http_request_method,
    percentile_cont(0.99)(value) OVER (ORDER BY timestamp) AS p99
FROM http_server_duration_bucket
WHERE timestamp > now() - INTERVAL 1 HOUR
SAMPLE BY 1m;

-- RED 三件套：Rate / Errors / Duration，按 service 分组
SELECT
    service_name,
    sum(rate)                              AS requests_per_sec,
    avg(duration_s)                         AS avg_duration,
    sum(error_count) / nullif(sum(rate),0)  AS error_ratio
FROM apm_metrics_1m
WHERE timestamp > now() - INTERVAL 15 MINUTE
SAMPLE BY 1m;
```

分位数用 `percentile_cont` 配合 `SAMPLE BY`，和《CDF 分位数》一篇是一个套路。这里的关键是：这些查询直接跑在 QuestDB 上，数据能留很久，PromQL 做不了的「按 service 分组、按小时聚合、再算 p99」在这里就是普通 SQL。

## 六、Grafana 面板

Grafana 用 PostgreSQL 数据源插件连 QuestDB 8812（和《Postgres 线协议》一篇一样：host 填 `localhost`、port `8812`、database `root`、user `admin`）。面板查询：

```sql
SELECT timestamp, p99 FROM (
  SELECT timestamp, percentile_cont(0.99)(value) AS p99
  FROM http_server_duration_bucket
  WHERE timestamp > $__timeFilter(timestamp)
  SAMPLE BY 1m
) ORDER BY timestamp;
```

错误率、QPS、延迟三条曲线叠在一个仪表盘里，就是最小可用的 APM 视图。

## 七、五个坑

1. **高基数资源属性**。`pod.name`、`trace.id` 这类每请求唯一的属性一旦进列，基数爆炸、压缩率塌。进时序库前在 Collector 用 `resource` / `attributes` 处理器把它们降级或丢弃，只留低基数的维度。
2. **直方图 vs 摘要**。OTel 默认上报直方图（bucket），p99 要 QuestDB 侧用 `percentile_cont` 在桶上算；若上游已经是摘要（`_quantile` 指标），直接查更省事，但摘要不能跨实例二次聚合。
3. **Collector 内存**。指标多时 `memory_limiter` 不配上，Collector 会 OOM。先用 512 MiB 起步，看 `otelcol_processor_refused_items` 再调。
4. **span 写表字段随版本变**。contrib 的 `questdb` 导出器配置键名不是稳定的，配之前对着你用的 contrib 版本查文档，别照搬旧例。
5. **9002 不是 9009**。远程写入口径是 9002（Prometheus 语义），ILP 是 9009。`prometheusremotewrite` 指向 9002，别写成 9009，否则连不上。

## 八、下一步

- 想给指标加分位数保留策略和冷热分层，看《时序数据压缩与保留策略》。
- 想做「延迟突增自动告警」而不是只画面板，看《QuestDB + Grafana 异常告警》。
- 想把 trace 也完整落库做调用链分析，按 contrib `questdb` 导出器把 span 写表，再用 `ASOF JOIN` 把指标和 span 时间戳对齐。

OpenTelemetry 负责「采得齐」，QuestDB 负责「存得久、查得快」。中间那个 Collector，就是两条河之间的桥。
