---
title: "QuestDB 上 Kubernetes：官方 Helm Chart、StatefulSet 持久化与滚动升级实操"
description: "把 QuestDB 从开发机的 Docker 搬进 K8s 集群，坑不少：持久化、稳定网络标识、滚动升级、密码 Secret、资源上限。本文用官方 Helm Chart 一套配好：StatefulSet + PVC 保证数据不丢，Secret 挂 PG 密码，附探针、滚动升级与五个部署坑，配好一套生产级部署。"
date: 2026-12-13
lastmod: 2026-12-13
slug: questdb-kubernetes-helm-deployment
tags:
  - QuestDB
  - Kubernetes
  - Helm
  - 运维部署
  - StatefulSet
categories:
  - 实战
toc: true
---

# QuestDB 上 Kubernetes：官方 Helm Chart、StatefulSet 持久化与滚动升级实操

QuestDB 在开发机上用 Docker 一条命令就能起，可一旦要进生产 K8s 集群，麻烦就来了：数据落在哪、Pod 重启后网络标识变不变、怎么不丢数据地升版本、PG 密码放哪、内存上限给多少。QuestDB 是单节点有状态负载——replicas 固定为 1，不能靠多副本做水平扩展，所以正确姿势是 `StatefulSet` + 持久卷：稳定存储、稳定网络标识、升级时数据不丢。QuestDB 官方把这套打成了 Helm Chart，本文从加仓库到滚动升级走一遍。

## 1. 先认清 QuestDB 在 K8s 里的形态

- **单节点**：官方 chart 里 `replicaCount` 只接受 1，做高可用靠复制/对象存储那套（见《QuestDB 复制与分布式》），不是靠堆 Pod。
- **三个端口**：9000（HTTP / REST）、8812（PostgreSQL 线协议，psql 和 Grafana 用它）、9009（ILP 写入）。
- **有状态**：数据目录必须挂持久卷，`emptyDir` 重启即丢，生产禁用。

## 2. 加仓库、看参数

```bash
helm repo add questdb https://helm.questdb.io/
helm repo update
helm install my-questdb questdb/questdb
```

想看 chart 支持哪些开关和默认值：

```bash
helm show values questdb/questdb
```

## 3. 用 values.yaml 配生产参数

建一个 `values.yaml`，把存储、端口、资源、密码都收敛进去：

```yaml
replicaCount: 1
image:
  repository: questdb/questdb
  tag: latest
  pullPolicy: IfNotPresent
service:
  type: ClusterIP        # 要外部访问再改 LoadBalancer
http:
  port: 9000
postgresql:
  port: 8812
ilp:
  port: 9009
persistence:
  enabled: true
  storageClass: "fast-ssd"
  accessMode: ReadWriteOnce
  size: 50Gi
resources:
  requests:
    memory: "2Gi"
    cpu: "1000m"
  limits:
    memory: "8Gi"
    cpu: "4000m"
```

PG 密码走 Secret 挂载，不写进 values 明文：

```bash
kubectl create secret generic questdb-secrets \
  --from-literal=pg-password='你的强密码'
```

chart 里对应把 `QDB_PG_PASSWORD_FILE` 指到挂载点 `/run/secrets/pg-password`：

```yaml
env:
  - name: QDB_PG_PASSWORD_FILE
    value: /run/secrets/pg-password
volumeMounts:
  - name: secrets
    mountPath: /run/secrets
    readOnly: true
volumes:
  - name: secrets
    secret:
      secretName: questdb-secrets
      items:
        - key: pg-password
          path: pg-password
```

装上去：

```bash
helm install my-questdb questdb/questdb -f values.yaml
```

## 4. 不想用 Helm，手写 StatefulSet

核心就 `volumeClaimTemplates` + 端口 + 资源：

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: questdb
  namespace: questdb
spec:
  serviceName: questdb
  replicas: 1
  selector:
    matchLabels:
      app: questdb
  template:
    metadata:
      labels:
        app: questdb
    spec:
      containers:
        - name: questdb
          image: questdb/questdb:latest
          ports:
            - { containerPort: 9000, name: http }
            - { containerPort: 8812, name: postgresql }
            - { containerPort: 9009, name: ilp }
          volumeMounts:
            - { name: data, mountPath: /var/lib/questdb }
          resources:
            requests: { memory: "2Gi", cpu: "1000m" }
            limits:   { memory: "8Gi", cpu: "4000m" }
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 100Gi
```

## 5. 验证

```bash
kubectl get pods -n questdb -w          # 等 READY
kubectl exec -n questdb -it questdb-0 -- \
  psql -h localhost -p 8812 -U admin -c "SHOW COLUMNS FROM trades LIMIT 1;"
```

ILP 口从集群内另一个 Pod 发一行验证：

```bash
curl -i 'http://questdb:9009' \
  --data-binary 'trades,price=142.5 ts=2026-12-13T00:00:00Z'
```

## 6. 滚动升级与卸载

升级镜像 tag，走 helm 滚动替换：

```bash
helm upgrade my-questdb questdb/questdb \
  --set image.tag=<新版本> -f values.yaml
```

`StatefulSet` 的更新策略默认 `RollingUpdate`：先建新 Pod、再删旧 Pod，PVC 因为按 `data-questdb-0` 命名跟 Pod 名绑定，数据不动。

卸载时**别删 PVC**，否则数据没了：

```bash
helm uninstall my-questdb
# PVC data-questdb-0 仍保留；确认不需要再手动删
kubectl delete pvc data-questdb-0 -n questdb
```

## 7. 探针与常见排障

给生产 Pod 加 liveness/readiness，让 K8s 知道何时拉起：

```yaml
livenessProbe:
  tcpSocket:
    port: 8812
  initialDelaySeconds: 30
  periodSeconds: 10
readinessProbe:
  tcpSocket:
    port: 8812
  initialDelaySeconds: 15
  periodSeconds: 5
```

QuestDB 没有独立的 HTTP 健康端点（9000 是 REST 查询口），用 TCP 探针探 PG 线协议口最稳。

几条常见排障：

- **Pod 卡在 Pending**：多为 PVC 未绑定，`kubectl get pvc -n questdb` 看是否 `storageClass` 写错或该类不存在。
- **CrashLoopBackOff**：先看 `kubectl logs`，常见是内存 limit 太低被 OOMKill，或 PVC 没读写权限。
- **8812 从集群外连不上**：Service 是 `ClusterIP` 不对外；要外部访问改 `LoadBalancer` 或走端口转发。
- **升级后数据像"没了"**：多半是 PVC 命名跨版本变化、挂到了新空卷上，用 `persistence.volumeClaimName` 对齐（见下方坑）。
- **ILP 写入变慢**：确认 storageClass 不是慢盘，`kubectl top pod` 看 IOPS 与 CPU 是否被限。
- **升级前先留底**：数据目录支持的话，用存储类的 PVC 快照做一份备份，确认升级没问题再释放，回滚才有退路。

## 8. 五个部署坑

1. **生产禁用 `emptyDir`**：重启即丢数据，只有调试才用，且记得 `persistence.enabled=false` 是危险开关。
2. **别把 replicas 调到 >1**：官方单节点设计，多副本不等于 HA，数据还会写坏。要做高可用走复制。
3. **PVC 是 ReadWriteOnce**：多节点共享写同一卷不可行，也别指望跨节点读扩展。
4. **内存 limit 别抠太紧**：QuestDB 靠内存缓存，limit 设太低会被 OOMKill，requests/limits 给够。
5. **升级先确认 tag 与 PVC 命名一致**：不同 chart 版本对 volumeClaimTemplate 命名不同（如 `data-questdb-0` vs `<release>-<release>-0`），跨版本迁移用 `persistence.volumeClaimName` 对齐，避免挂到新空卷上。

## 9. 下一步

部署好之后，把集群指标灌进来做监控，见《Kubernetes 指标采集实战：Prometheus 直写 QuestDB + Grafana 监控》；要读扩展和高可用，见《QuestDB 复制与分布式》；要写数据，ILP 口直连即可。
