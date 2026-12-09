---
title: "QuestDB 自我可观测性：用内置指标端点与 Grafana 监控数据库自身"
description: "QuestDB 自我可观测性实战：开启 9003 端口内置 /metrics 端点（Prometheus 格式），Prometheus 抓取配置、Grafana 面板选型建议、sys.metrics 查历史、Telegraf 把指标写回 QuestDB，外加告警配置与常见坑，让时序库自身也可被监控。"
date: 2026-12-09
lastmod: 2026-12-09
slug: questdb-self-observability-metrics
tags:
  - QuestDB
  - 监控
  - Prometheus
  - Grafana
  - 实战
categories:
  - 实战
toc: true
---

# QuestDB 自我可观测性：用内置指标端点与 Grafana 监控数据库自身

存了百万行/秒时序数据，却没人盯着数据库本身——写入掉了、内存涨了、查询卡了，全等用户先投诉才发现。QuestDB 自带一个 Prometheus 格式的指标端点，加上内置的 `sys.metrics` 历史表，数据库自己就能被时序化监控。这篇把链路搭起来：开端点、接 Prometheus、上 Grafana、配告警，外加一个"指标写回 QuestDB"的零 Prometheus 方案。

## 1. 开启 /metrics 端点

QuestDB 在 **9003 端口**暴露 `/metrics`（Prometheus 文本格式），默认关闭。在 `server.conf` 里加一行：

```ini
metrics.enabled=true
```

Docker 部署用环境变量对应键（`QDB_` 前缀 + 大写点转下划线）：

```bash
docker run -d --name questdb \
  -p 9009:9009 -p 8812:8812 -p 8813:8813 -p 9003:9003 \
  -v questdb:/root/questdb/rudb \
  -e QDB_METRICS_ENABLED=true \
  questdb/questdb:latest
```

验证端点在吐数据：

```bash
curl http://127.0.0.1:9003/metrics | head
# TYPE questdb_json_queries_total counter
# questdb_json_queries_total 0
# TYPE questdb_memory_tag_MMAP_DEFAULT gauge
# questdb_memory_tag_MMAP_DEFAULT 77872
```

注意 9003 和 ILP（9009）、HTTP（8812）是不同端口，防火墙只放行你需要的。

## 2. Prometheus 抓取

标准 scrape 配置，15 秒一次：

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "questdb"
    static_configs:
      - targets: ["127.0.0.1:9003"]
```

K8s 里换成 Service 地址（`questdb.default.svc:9003`），或者把 job 挂到 sidecar/ServiceMonitor。抓一分钟后确认指标名都在：

```bash
curl -s http://localhost:9090/api/v1/label/__name__/values \
  | grep -o '"questdb_[^"]*"' | head
```

指标前缀统一是 `questdb_`：查询计数、内存（堆外 tag 内存、malloc 计数）、ILP 写入、WAL 相关等，覆盖"数据库健康"的核心面。

## 3. Grafana 面板选型

Grafana 加 Prometheus 数据源后，建议四块面板起步：

| 面板 | 查询 | 看什么 |
|---|---|---|
| 查询速率 | `rate(questdb_json_queries_total[5m])` | 查询量突增/归零 |
| 堆外内存 | `questdb_memory_tag_MMAP_DEFAULT` 等 memory_* 曲线 | 是否单调上涨（泄漏信号） |
| 内存使用率 | `container_memory_working_set_bytes`（K8s） | 离 limit 多远 |
| ILP 写入速率 | 写入类 counter 的 `rate()` | 上游掉线时曲线归零 |

面板接法与《零成本自建 Grafana IoT 仪表板》一文完全同构，只是数据源换成 Prometheus。

## 4. 不装 Prometheus 的替代：sys.metrics 表

即使不开端点，QuestDB 也会把指标历史持久化到内置表 `sys.metrics`（本身就是张时序表）。直接 SQL 查：

```sql
SELECT ts, metric, value
FROM sys.metrics
WHERE metric = 'cairo.cairo.sql.copy.total_rows_imported'
ORDER BY ts DESC
LIMIT 50;
```

更进一步——官方 cookbook 给了个零 Prometheus 方案：用 Telegraf 的 Prometheus input 插件抓 9003，再经 socket_writer 以 ILP 写进**你自己的一张表**，多实例时加 `omit_hostname=true` 保留实例维度：

```toml
[[inputs.prometheus]]
urls = ["http://questdb:9003/metrics"]
url_tag = ""
metric_version = 2

[[outputs.socket_writer]]
address = "tcp://questdb:9009"
```

`metric_version = 2` 让所有指标进同一张表而不是每个指标一张表。这样"监控 QuestDB 的 QuestDB"自成一环，不引入第二套存储。

## 5. 指标怎么读

端点吐出来的指标分两类，读法不同：

- **counter**（`*_total` 后缀）：单调递增，只有取 `rate()` 才有意义。裸看 counter 永远是"从启动到现在"，不告诉你当下快不快。
- **gauge**（memory 类）：可升可降，直接看趋势。重点盯两条曲线——堆外 tag 内存（`questdb_memory_tag_*`）随表数量线性增长是正常的，单调不回头才是信号；malloc 计数与释放计数长期背离就是泄漏。

实操上先画 24 小时基线：正常写入日、正常查询日的形态各拍一张，之后告警阈值按"偏离基线"定，而不是拍脑袋定绝对值。内存类告警用 70% limit 起步，写入速率用"归零 10 分钟"比"低于 X 行/秒"更能避开误报。

## 6. 告警：两条路

**Prometheus 侧**（装了 Prometheus 就走这条）：

```yaml
- alert: QuestDBQueriesDropped
  expr: rate(questdb_json_queries_total[10m]) == 0
  for: 10m
  annotations:
    summary: "QuestDB 查询速率归零 10 分钟"
```

**QuestDB 自身侧**：`log.conf` 里配一个 Alertmanager socket writer，日志打到 CRITICAL 级时直推告警通道，不依赖 Prometheus：

```ini
writers=stdout,alert
w.stdout.class=io.questdb.log.LogConsoleWriter
w.stdout.level=INFO
w.alert.class=io.questdb.log.LogAlertSocketWriter
w.alert.level=CRITICAL
w.alert.alertTargets=localhost:9093
```

## 7. 常见坑

1. **端点默认关**，`metrics.enabled` 不显式开就是 0 个指标，Prometheus 侧报 up=0 还以为是网络问题。
2. **9003 别裸露公网**。它是只读指标口，但也是数据库状态侦察面，放内网/VPC 内。
3. **`sys.metrics` 是时序表**，长期跑也要考虑它的保留（`PARTITION BY` + DROP PARTITION），不然"监控表"比业务表还占盘。
4. **rate() 窗口要大于抓取间隔的 2–3 倍**，15s 抓取用 5m 窗口才不出毛刺。

## 下一步

- K8s 集群里采集应用指标进 QuestDB：《[Kubernetes 指标采集实战](/zh/post/questdb-k8s-metrics-collection/)》
- 指标反方向用：Prometheus 直写 QuestDB 做长期存储：《[Prometheus 指标直写 QuestDB](/zh/post/questdb-prometheus-direct-write/)》
- 面板工程化：《[零成本自建 Grafana IoT 仪表板](/zh/post/questdb-grafana-iot-dashboard-zero-cost/)》

## 参考

- [QuestDB 文档：Prometheus 监控与告警（/metrics 端点）](https://questdb.com/docs/integrations/other/prometheus/)
- [QuestDB 文档：日志与指标（metrics.enabled / sys.metrics）](https://questdb.com/docs/operations/logging-metrics/)
- [QuestDB 文档：把 QuestDB 指标存进 QuestDB（Telegraf 配方）](https://questdb.com/docs/cookbook/operations/store-questdb-metrics/)
