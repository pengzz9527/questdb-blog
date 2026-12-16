---
title: "K8s Prometheus 远程写入 QuestDB：Helm 部署、查询改写与 Grafana SLO 面板"
description: "K8s 集群 Prometheus 远程写入 QuestDB 实操：StatefulSet 加 PVC 部署 QuestDB 并暴露 8812，remote_write 指向边车，边车解码后走 ILP 写 9009；附 Grafana SLO 面板 SQL、CDF 分位数、rate 改写、TTL 一年保留策略与 5 个坑，一年指标磁盘只占几百兆。"
date: 2026-12-16
lastmod: 2026-12-16
slug: questdb-prometheus-remote-write-k8s
tags:
  - QuestDB
  - Prometheus
  - Kubernetes
  - Grafana
  - SLO
categories:
  - 实战
toc: true
---

# K8s Prometheus 远程写入 QuestDB：Helm 部署、查询改写与 Grafana SLO 面板

K8s 集群的监控链路，Prometheus 本地存储默认只留 15 天。SLO 复盘要拉 30 天甚至 1 年的指标曲线，PromQL 又写不了"错误率按 job 分组、按小时聚合、再算分位数"这种分析型查询。解法：`remote_write` 把指标流一份写进 QuestDB，集群里跑一个 2 行的 Helm 部署加一个边车容器，指标从此 SQL 可查、可留一年。

这篇给全链路：Helm 装 QuestDB、remote_write 配置、边车部署、PromQL 到 SQL 的改写规则（包括 `rate()` 和 SLO 错误率），以及 Grafana 面板接法。与上一篇《Prometheus 指标直写 QuestDB》的区别：这篇全程在 K8s 里部署，不碰单机的 docker-compose。

## 一、架构与一个必须说明的点

```
K8s 集群
├─ node_exporter / cAdvisor / 服务 exporter
├─ Prometheus（prometheus-community Helm chart）
│    └─ remote_write ──> 边车（HTTP :9093，解码 protobuf → ILP）
└─ QuestDB（StatefulSet + PVC）
     ├─ 9009 ILP TCP  ← 边车
     ├─ 8812 PG 协议  ← Grafana
     └─ 8880 控制台
```

必须说清的一点：QuestDB 的写入口是 ILP（9009）和 InfluxDB 兼容口（9092），都不说 Prometheus remote_write 的 protobuf 协议。所以中间需要一个**边车**收 remote_write、解码、翻成 ILP 写 9009。这个边车约 60 行 Python，代码在上一篇《Prometheus 指标直写 QuestDB》方案 A 里，这里只给 K8s 部署形态。

## 二、Helm 装 QuestDB

```yaml
# questdb.yaml（最小可用 StatefulSet，生产请套完整 values）
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: questdb
spec:
  replicas: 1
  selector:
    matchLabels: {app: questdb}
  serviceName: questdb
  template:
    metadata:
      labels: {app: questdb}
    spec:
      containers:
        - name: questdb
          image: questdb/questdb:latest
          ports:
            - {containerPort: 9000}
            - {containerPort: 9009, name: ilp}
            - {containerPort: 8812, name: pg}
          readinessProbe:
            httpGet: {path: /api/v1, port: 9000}
            initialDelaySeconds: 10
          resources:
            requests: {cpu: "1", memory: 4Gi}
            limits: {memory: 8Gi}
          volumeMounts:
            - {name: data, mountPath: /var/lib/questdb}
  volumeClaimTemplates:
    - metadata: {name: data}
      spec:
        storageClassName: standard
        resources: {requests: {storage: 50Gi}}
---
apiVersion: v1
kind: Service
metadata:
  name: questdb
spec:
  selector: {app: questdb}
  ports:
    - {name: ilp, port: 9009, targetPort: ilp}
    - {name: pg, port: 8812, targetPort: pg}
    - {name: http, port: 9000, targetPort: 9000}
```

单副本起步。要读扩展或容灾，参考《QuestDB 复制与分布式：WAL 对象存储复制、主从切换与读扩展》。

## 三、边车 + remote_write 配置

边车是个无状态 Deployment，监听 9093 收 remote_write，转 ILP 打到 `questdb:9009`：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: qdb-remote-write-adapter
spec:
  replicas: 2
  selector:
    matchLabels: {app: qdb-rw-adapter}
  template:
    metadata:
      labels: {app: qdb-rw-adapter}
    spec:
      containers:
        - name: adapter
          image: registry.example.com/qdb-rw-adapter:latest   # 上一篇的方案 A 代码
          ports: [{containerPort: 9093}]
          env:
            - name: QUESTDB_HOST
              value: questdb.questdb.svc
          resources:
            requests: {cpu: "0.5", memory: 512Mi}
            limits: {memory: 1Gi}
---
apiVersion: v1
kind: Service
metadata:
  name: qdb-rw-adapter
spec:
  selector: {app: qdb-rw-adapter}
  ports: [{port: 9093}]
```

Prometheus 用 prometheus-community chart 装，追加 remote_write：

```yaml
# values-prometheus.yaml
prometheus:
  prometheusSpec:
    remoteWrite:
      - url: "http://qdb-rw-adapter:9093/write"
        queueConfig:
          maxSamplesPerSend: 10000
          minShards: 8
          maxShards: 64
          capacity: 20000
```

`capacity` 是队列缓冲，边车短暂不可用时指标在这里排队而不是丢弃；`maxShards` 调大提高并发。

## 四、建表与保留策略

ILP 按 measurement 自动建表，但自动建的表没有 TTL。核心指标建议**预建**：

```sql
CREATE TABLE http_requests_total (
    ts       TIMESTAMP,
    job      SYMBOL CAPACITY 512 INDEX,
    instance SYMBOL CAPACITY 4096,
    code     SYMBOL CAPACITY 32,
    value    DOUBLE
) TIMESTAMP(ts) PARTITION BY DAY TTL 365d WAL
  DEDUP UPSERT KEYS(ts, job, instance, code);

CREATE TABLE api_latency_seconds (
    ts    TIMESTAMP,
    job   SYMBOL CAPACITY 512,
    value DOUBLE
) TIMESTAMP(ts) PARTITION BY DAY TTL 365d;
```

`job`/`instance` 的 SYMBOL 容量按标签基数设：100 个 job、2000 个 Pod 实例，`CAPACITY 4096` 够用。`TTL 365d` 让旧分区自动删除，PVC 不用手动清。容量估算：1000 个 series、15 秒抓取，一天 576 万样本，一年约 21 亿行，QuestDB 列存压缩后磁盘几百 MB 到 1GB 量级。

## 五、PromQL 到 SQL 的改写规则

这是整条链路最容易翻车的地方，三条规则：

**1. 抓取周期对齐**。Prometheus 15 秒抓一次，SAMPLE BY 粒度取 5m/1h，别取 15s，查询会扫 4 倍行数。

**2. 计数器要手算 rate()**。PromQL 的 `rate()` 自动处理 counter reset，SQL 里做窗口首末差，并对 reset 取正：

```sql
-- 等价 rate(http_requests_total[5m])，每小时输出
SELECT
    ts,
    job,
    greatest(0, last(value) - first(value)) / 3600.0 AS rps
FROM http_requests_total
WHERE ts >= now() - 24h
SAMPLE BY 1h
ORDER BY ts ASC;
```

**3. SLO 错误率与分位数**。错误率不能直接对计数器的采样值求和——要按小时窗口先算每个 (job, code) 序列的增量（首末差，reset 取 0 兜底），再算 5xx 增量占比：

```sql
-- 30 天 SLO：每小时错误率，目标 99.9%
WITH inc AS (
    SELECT
        ts, job, code,
        greatest(0, last(value) - first(value)) AS inc
    FROM http_requests_total
    WHERE ts >= now() - 30d
    SAMPLE BY 1h
)
SELECT
    ts,
    job,
    sum(iff(code LIKE '5%', inc, 0)) * 1.0 / sum(inc) AS error_rate
FROM inc
GROUP BY ts, job
ORDER BY ts;
```

`SAMPLE BY 1h` 里 `job`、`code` 是隐式分组键，每个小时 × job × code 出一行增量。

```sql
-- P99 延迟（CDF 一条 SQL 算多档分位数）
SELECT
    ts,
    job,
    cdf(50, 95, 99) AS latency_p
FROM api_latency_seconds
WHERE ts >= now() - 24h
SAMPLE BY 5m
ORDER BY ts ASC;
```

错误预算告警：`error_rate` 连续 4 小时 > 0.001 即烧穿 30 天预算的 1/720×2880，Grafana 里对这条曲线加阈值告警即可。

## 六、Grafana 接 8812

数据源类型选 PostgreSQL，主机填 `questdb.questdb.svc:8812`（Grafana 也在集群内时）。面板查询直接贴第五节的 SQL，两个实用技巧：

- 面板变量 `job`：查询写 `SELECT DISTINCT job FROM http_requests_total LIMIT 100`，下拉框出来。
- 趋势图用 `api_latency_seconds` 的 CDF 结果，`latency_p` 列会自动展开成 p50/p95/p99 三条线。

## 七、5 个坑

1. **时间戳换算**。Prometheus 样本时间是毫秒，ILP 要纳秒，边车里忘乘 `1e6` 全库数据错位 1000 倍，先小流量验证。
2. **边车内存超限被 OOMKill**。remote_write 高峰时 protobuf 解码 + gzip 解压吃内存，`limits.memory` 给到 1Gi，看 Grafana 的 `prometheus_remote_storage_shards` 判断背压。
3. **counter reset 没处理**。部署滚动重启会让计数器归零，首末差为负值，面板出现负 RPS，用 `greatest(0, ...)` 兜底。
4. **标签基数失控**。加一个带高基数标签的指标（比如把 user id 塞进 label），`instance`/`code` 的 SYMBOL 容量全被打穿，写入走慢路径，先查 Prometheus 侧的 `prometheus_tsdb_head_series`。
5. **Helm 升级删 PVC**。升级 QuestDB 的 Chart 时确认 `volumeClaimTemplates` 没被改、PVC 保留策略是 Retain，见过一次升级把 1 年指标清光的事故。

## 八、下一步

- 单机 / docker-compose 形态的直写链路：《Prometheus 指标直写 QuestDB：零中间件采集链路实操》。
- 集群指标采集与 Grafana 监控面板全貌：《Kubernetes 指标采集实战：Prometheus 直写 QuestDB + Grafana 监控》。
- QuestDB 在 K8s 的完整运维（滚动升级、StatefulSet 细节）：《QuestDB 上 Kubernetes：官方 Helm Chart、StatefulSet 持久化与滚动升级实操》。
