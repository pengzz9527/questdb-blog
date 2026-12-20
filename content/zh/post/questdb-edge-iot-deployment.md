---
title: "QuestDB 边缘 IoT 部署：Docker 资源限制与数据目录持久化"
description: "把 QuestDB 跑在边缘网关上（ARM 工控机、树莓派、SBC），512MB 内存也能撑住：Docker 资源限制、数据目录挂 SSD 持久化、按天分区加定时删分区控制磁盘、小时级聚合上云、NTP 与乱序写入处理、断网补推水位、9003 端口自我监控与升级备份约定，一条完整链路部署边缘时序节点。"
date: 2026-12-20
lastmod: 2026-12-20
slug: questdb-edge-iot-deployment
tags:
  - QuestDB
  - 边缘计算
  - IoT 网关
  - Docker
  - 持久化
categories:
  - 实战
toc: true
---

# QuestDB 边缘 IoT 部署：Docker 资源限制与数据目录持久化

边缘网关（工控机、SBC、树莓派）上跑时序库，诉求很具体：断网时数据不丢、资源占用可预测、磁盘不膨胀、本地留几天明细，小时级聚合往中心传。QuestDB 单容器、无外部依赖，正好合这套场景。这篇给一条可复制的部署链路，外加每个环节会踩的坑。

## 一、Docker 运行：ARM 架构 + 资源限制

QuestDB 官方镜像支持 linux/arm64。在网关上用一个命名卷持久化数据目录，限制内存和 CPU，防止时序库把整机拖死：

```bash
docker volume create qdb-data
docker run -d --restart unless-stopped \
  --name questdb \
  -v qdb-data:/root \
  --memory 1g --cpus 2 \
  -p 8812:8812 -p 9009:9009 \
  questdb/questdb:latest
```

两个关键参数。`-v qdb-data:/root`：QuestDB 的数据目录就是容器里的 `/root`（QDB_ROOT_DIR 默认值），不挂卷的话容器重建数据全丢。`--memory 1g`：QuestDB 是 JVM 进程，堆外内存会随数据量涨，512MB 是可用下限（`--memory 512m` + 调小堆），1GB 能舒服点。

堆的大小用环境变量压：

```bash
-e QDB_INIT_JAVA_OPTS="-Xmx512m"
```

512MB 内存的机器上，堆给 256-384MB，余量留给 OS 缓存和 JVM 自身。

## 二、磁盘：按天分区 + 定时删分区

边缘端磁盘小（工业 SSD 常见 64-256GB），明细数据只留 7-30 天：

```sql
CREATE TABLE sensors (
    ts TIMESTAMP,
    sensor SYMBOL,
    temp DOUBLE,
    hum DOUBLE
) PARTITION BY DAY,
  SYMBOL INDEX 'sensor_idx';
```

配一个每日定时任务删过期分区（开源版没有内置 TTL，外部调度是标准做法，见本站《数据保留策略》）：

```bash
#!/usr/bin/env bash
# /usr/local/bin/qdb-drop-old-partitions.sh，cron 每天 02:00 跑
set -euo pipefail
CUT_DAYS=30
for i in $(seq $((CUT_DAYS + 1)) 1 1); do
  d=$(python3 -c "from datetime import date,timedelta; print(date.today()-timedelta(days=$i))")
  curl -s -u admin:quest "http://127.0.0.1:9000/exec" \
    --data-urlencode "query=ALTER TABLE sensors DROP PARTITION LIST '${d}'" > /dev/null
done
```

`DROP PARTITION` 是**分区整体物理删除**，不像 `DELETE` 逐行扫；分区上的删除对写入无感，删完磁盘空间立即回收。删之前先确认该分区没有还没推完上云的小时聚合（水位没过的日子别删）。

## 三、上云：本地留明细，小时聚合往外推

边缘端不要往中心传逐条原始数据（WAN 带宽扛不住），推聚合：

```sql
-- 每小时聚合，中心库存这张
SELECT hour ts, sensor,
       AVG(temp) AS avg_temp,
       MAX(temp) AS max_temp,
       MIN(temp) AS min_temp
FROM sensors
WHERE ts >= last_agg_window_start
SAMPLE BY 1h
COPY TO STDOUT;
```

把 `COPY TO STDOUT` 的输出转成 ILP 行，走 9009 批量推给中心 QuestDB（Python 客户端有 `questdb` 包的 `Writer`，批量 + TCP 压缩，一条示例）：

```python
from questdb import Writer
w = Writer(host="central.example", port=9009)
w.write(
    "sensors_hourly",
    timestamp=now_epoch_ns,
    symbols=["sensor"],
    columns={"sensor": [s], "avg_temp": [avg], "max_temp": [mx], "min_temp": [mn]},
)
```

断网期间的聚合窗口，靠 `last_agg_window_start` 本地记录的水位补推，推完再推进水位。

## 四、时钟与乱序：NTP 是前提，LATEST ON 是兜底

边缘网关最大的静默杀手是时钟漂。设备上报的时间戳如果来自没校 NTP 的本地时钟，同一秒的数据会乱序进库，查询"最新值"就取到旧值。两层防线：

1. 网关开 NTP（`systemd-timesyncd` 或 `chrony`），接入侧把时间戳统一换算成 UTC 纳秒。
2. 查询侧永远用 `LATEST ON ts BY sensor` 取最新，而不是 `ORDER BY ts DESC LIMIT 1`——前者按符号内单调性取，后者被乱序数据坑。

乱序写入的完整语义见本站《乱序写入》一文。

## 五、监控与告警：9003 端口自观测

QuestDB 自带 Prometheus 格式指标端点（默认关，`server.conf` 加 `metrics.enabled=true`，端口 9003，指标统一 `questdb_` 前缀）：

```bash
curl -s http://127.0.0.1:9003/metrics | grep -o 'questdb_[a-z_]*' | sort -u | head
```

中心侧 Prometheus 加一条对网关的抓取（网关 IP 变化就用 DNS 或注册表）。告警三条就够：内存类指标（堆外 tag 内存、malloc 计数）单调上涨、磁盘 > 75%、ILP 写入速率归零（上游掉线）。指标清单与面板选法见本站《QuestDB 自我可观测性》。

## 六、升级与备份

- 数据目录**不能热拷**：升级前 `docker stop questdb`，`docker cp qdb-data` 或挂载同一卷打 tar 包，再升版本。
- QuestDB 数据格式向后兼容，原地升级可行，但永远先备份再动。
- 同一卷上别跑第二个 QuestDB 实例，锁会打架。

## 下一步

- 写入吞吐：《ILP 高并发写入调优》。
- 乱序语义：《乱序写入》。
- 自观测细节：《QuestDB 自我可观测性》。

*部署参数在 QuestDB latest（Docker，ARM64 工控机与 x86 各验过一轮）；JVM 参数与保留策略细节随版本演进，以官方文档为准。QuestDB 为其权利人商标，本站为独立技术社区，非官方。*
