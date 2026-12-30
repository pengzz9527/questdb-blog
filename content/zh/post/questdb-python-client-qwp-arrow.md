---
title: "QuestDB 10 Python 客户端 QWP：查询结果流式读进 Pandas 与 Polars"
description: "QuestDB 10 的 Python 客户端走 QWP WebSocket 通道：查询结果以 Arrow 记录批流式返回，to_pandas / to_polars 一行物化，iter_pandas 分批消费，polars 可零 pyarrow 直读。含连接串、DataFrame 入仓、生产形态与 5 个常见坑。"
date: 2026-12-30
lastmod: 2026-12-30
slug: questdb-python-client-qwp-arrow
tags:
  - QuestDB
  - Python
  - QWP
  - Arrow
  - Polars
categories:
  - 核心语法
toc: true
---

# QuestDB 10 Python 客户端 QWP：查询结果流式读进 Pandas 与 Polars

Python 生态的数据面是 pandas/polars。QuestDB 10 之前，把查询结果搬进 DataFrame 的路径是 PG 协议（psycopg2 逐行 fetch）或 REST 的 JSON 端点——大结果集要么慢，要么把内存吃满。QuestDB 10 起官方客户端改走 **QWP**（QuestDB Wire Protocol，WebSocket 上的二进制协议）：结果以 **Arrow 记录批**流式返回，不经过 JSON 序列化，polars 甚至可以不装 pyarrow 直接消费。

前置条件：Python ≥ 3.10，QuestDB ≥ 10.0。

```bash
python3 -m pip install -U questdb pandas   # polars / pyarrow 按需加
```

## 一、连接

```python
import questdb

db = questdb.connect("ws::addr=localhost:9000;")            # 明文 WebSocket
# 带认证与 TLS：
db = questdb.connect("wss::addr=db.example.com:9000;username=admin;password=quest;")
# 也可以关键词形式：questdb.connect(host="localhost", port=9000, tls=False, sender_pool_max=8)
```

连接串只认 `ws::` / `wss::`；旧的 ILP 方案（`http::`、`tcp::`）属于遗留 Sender。`connect()` 是进程级句柄：一个进程建一个，跨线程共享，每次操作从池里借连接。

## 二、写：row 与 dataframe 两条路

事件一条条来，用 sender：

```python
from questdb import TimestampNanos

with db.sender() as sender:
    for sym, px, amt in [("ETH-USDT", 2615.54, 0.00044), ("BTC-USDT", 65432.10, 0.00120)]:
        sender.row(
            "trades",
            symbols={"symbol": sym},
            columns={"price": px, "amount": amt},
            at=TimestampNanos.now(),
        )
    sender.flush(wait=True)   # 等服务器确认，不是只确认本地入队
```

数据已经在 DataFrame 里，整列一次编码更快，走 `db.dataframe()`：

```python
import pandas as pd

df = pd.DataFrame({
    "symbol": pd.Categorical(["ETH-USDT", "BTC-USDT"]),
    "price": [2615.54, 65432.10],
    "amount": [0.00044, 0.00120],
    "timestamp": pd.to_datetime(["2025-01-01T00:00:00Z", "2025-01-01T00:00:01Z"]),
})

with questdb.connect("ws::addr=localhost:9000;") as db:
    db.dataframe(df, table_name="trades", symbols="symbol", at="timestamp")
```

`symbols=` 声明哪些列建为 SYMBOL 类型，`at=` 指定设计时间戳列。注意 DataFrame 里的 naive 时间戳按 UTC 解释，别依赖本机时区。

## 三、读：Arrow 记录批是主角

```python
with db.query(
    "SELECT ts, symbol, price, amount FROM trades "
    "WHERE ts > now() - INTERVAL 1h",
    [],
) as result:
    df = result.to_pandas()        # 一次性物化
```

绑定参数用 `$1` 风格：`db.query("SELECT price FROM trades WHERE symbol = $1", ["AAPL"])`。

结果太大就分批消费，内存不随结果集线性增长：

```python
total = 0.0
with db.query("SELECT price, amount FROM trades", []) as result:
    for chunk in result.iter_pandas():
        total += (chunk["price"] * chunk["amount"]).sum()
```

Polars 有两条路：`result.to_polars()`（内部走 pyarrow 缓冲），或者完全不装 pyarrow——客户端实现了 Arrow C stream 协议，`polars.from_arrow(result)` 直接读：

```python
import polars as pl

with db.query("SELECT ts, symbol, price FROM trades LIMIT 1000", []) as result:
    out = pl.from_arrow(result)
```

连续跑多条查询用 reader 租约，固定一条读连接、严格顺序执行：

```python
with db.reader() as r:
    a = r.query("SELECT count() FROM t1").to_pandas()
    b = r.query("SELECT count() FROM t2").to_pandas()
```

## 四、生产形态：TLS、多节点、断点续传

生产连接串把安全与可靠性一次配齐（多节点故障切换为 Enterprise 能力）：

```python
conf = (
    "wss::addr=db-primary.example.com:9000,db-replica.example.com:9000;"
    "token=YOUR_BEARER_TOKEN;"
    "tls_ca=os_roots;"
    "sf_dir=/var/spool/questdb;"
    "sender_id=ingest-01;"
)
```

要点：

- **池参数**：`sender_pool_max` / `query_pool_min` / `query_pool_max`（读连接默认 1/4）、`acquire_timeout_ms`（借不到连接时等待上限，0 即快速失败）；
- **`sf_dir`**：未确认的行落盘 spool，进程以同一 `sender_id` 重启后自动补发，避免崩溃即丢数据；
- **`db.server_info()`**：快照服务端握手信息（集群角色 Standalone/Primary/Replica、failover epoch、能力集），服务启动时打印一遍，排障省事；
- **fork 之后别复用**：客户端与连接池不要跨 `fork()`，用 `spawn` 或 `forkserver` 在子进程里新建。

## 五、错误与幂等

所有失败都抛 `QuestDBError`，按 `e.code` 分派，别靠消息文本：

| 场景 | 行为 |
|---|---|
| `flush(wait=True)` 无进展超时 | 抛 `FailoverRetry`；**行还在队列里**，重试等待即可，不要重发 |
| `iter_*` / `polars.DataFrame(result)` 中途 failover | 抛 `FailoverWouldDuplicate`；丢弃已消费部分，整条查询重跑 |
| `to_pandas()` 等一次性物化 | 部分结果被透明丢弃重放，你拿到的是完整结果 |
| 写入侧 `e.in_doubt is True` | 该行可能已经送达，盲重试会产生重复——表上开 `DEDUP UPSERT KEYS` 兜底 |

## 六、坑清单

1. **服务端版本**：QWP 需要 QuestDB ≥ 10。老服务器在 WebSocket 升级时就会失败（`ProtocolVersionError`），别拿新客户端连 9.x。
2. **`to_pandas()` 是全量物化**：十亿行别这么读，用 `iter_pandas()` 边读边归约。
3. **SYMBOL 列**：`to_arrow().to_pandas()` 走字典编码，需要较新的 pyarrow；要纯 pandas 语义直接用默认 `to_pandas()`。
4. **关闭语义**：`close()` 只做 5 秒尽力排空，未确认的行会丢。进程退出前要 `flush(wait=True)`；要重启可重放就配 `sf_dir` 落盘 spool，同一 `sender_id` 重启后自动补发。
5. **遗留 ILP Sender** 仍可用（`questdb.Sender`），但定位是兼容路径，新代码一律 QWP。

## 七、下一步

Polars 深度集成见官方《Polars》集成页；其他语言（Rust、Go、.NET、Java、Ruby）都有同族 QWP 客户端。想跨语言统一读 Arrow，可以看 ADBC 桥接方案。写查询本身别忘了本站的《QuestDB SQL 速查表》。
