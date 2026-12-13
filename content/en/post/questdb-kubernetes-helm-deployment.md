---
title: "QuestDB on Kubernetes: Official Helm Chart, StatefulSet Persistence, and Rolling Upgrades"
description: "Moving QuestDB from a dev Docker box into a production K8s cluster has real traps: persistence, stable network identity, data-safe rolling upgrades, password Secrets, and resource limits. This guide wires it up with the official Helm Chart: StatefulSet + PVC so data survives, Secret for the PG password, values.yaml for ports and resources, plus helm upgrade and five deployment gotchas."
date: 2026-12-13
lastmod: 2026-12-13
slug: questdb-kubernetes-helm-deployment
tags:
  - QuestDB
  - Kubernetes
  - Helm
  - Operations
  - StatefulSet
categories:
  - Practical
toc: true
---

# QuestDB on Kubernetes: Official Helm Chart, StatefulSet Persistence, and Rolling Upgrades

QuestDB starts with one Docker command on a dev box, but getting it into a production K8s cluster is a different story: where does the data live, does the pod keep a stable network identity after restart, how do you bump the version without losing data, where does the PG password go, and how much memory do you cap at. QuestDB is a single-node stateful workload — replicas is fixed at 1, and you do not scale horizontally by adding pods — so the right shape is a `StatefulSet` plus a persistent volume: stable storage, stable identity, data survives upgrades. QuestDB ships this as an official Helm chart; this article walks from repo to rolling upgrade.

## 1. What QuestDB looks like on K8s

- **Single node**: the official chart only accepts `replicaCount: 1`; high availability comes from the replication/object-storage story (see *QuestDB Replication & Distributed*), not from extra pods.
- **Three ports**: 9000 (HTTP / REST), 8812 (PostgreSQL wire — this is what psql and Grafana use), 9009 (ILP ingest).
- **Stateful**: the data directory must sit on a persistent volume. `emptyDir` loses everything on restart; never use it in production.

## 2. Add the repo, inspect the knobs

```bash
helm repo add questdb https://helm.questdb.io/
helm repo update
helm install my-questdb questdb/questdb
```

To see every option and its default:

```bash
helm show values questdb/questdb
```

## 3. Production values.yaml

Put storage, ports, resources, and password into one `values.yaml`:

```yaml
replicaCount: 1
image:
  repository: questdb/questdb
  tag: latest
  pullPolicy: IfNotPresent
service:
  type: ClusterIP        # switch to LoadBalancer for external access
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

The PG password goes through a Secret, not plaintext in values:

```bash
kubectl create secret generic questdb-secrets \
  --from-literal=pg-password='your-strong-password'
```

The chart points `QDB_PG_PASSWORD_FILE` at the mount path `/run/secrets/pg-password`:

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

Install:

```bash
helm install my-questdb questdb/questdb -f values.yaml
```

## 4. Hand-written StatefulSet, without Helm

The core is `volumeClaimTemplates` + ports + resources:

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

## 5. Verify

```bash
kubectl get pods -n questdb -w          # wait for READY
kubectl exec -n questdb -it questdb-0 -- \
  psql -h localhost -p 8812 -U admin -c "SHOW COLUMNS FROM trades LIMIT 1;"
```

Hit the ILP port from another pod in the cluster:

```bash
curl -i 'http://questdb:9009' \
  --data-binary 'trades,price=142.5 ts=2026-12-13T00:00:00Z'
```

## 6. Rolling upgrade and uninstall

Bump the image tag and let helm roll the replacement:

```bash
helm upgrade my-questdb questdb/questdb \
  --set image.tag=<new-version> -f values.yaml
```

The `StatefulSet` update strategy defaults to `RollingUpdate`: build the new pod, then delete the old one. The PVC, named by pod (`data-questdb-0`), is bound to the pod name, so the data stays put.

On uninstall, **do not delete the PVC** or you lose the data:

```bash
helm uninstall my-questdb
# PVC data-questdb-0 is kept; delete it manually only if you are sure
kubectl delete pvc data-questdb-0 -n questdb
```

## 7. Probes and common troubleshooting

Add liveness/readiness probes to a production pod so K8s knows when to restart it:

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

QuestDB has no dedicated HTTP health endpoint (9000 is the REST query port), so a TCP probe against the PG wire port is the most reliable.

A few common troubleshooting cases:

- **Pod stuck in Pending**: usually an unbound PVC. Check `kubectl get pvc -n questdb` and confirm the `storageClass` is correct and exists.
- **CrashLoopBackOff**: read `kubectl logs` first. Common causes are a memory limit too low (OOMKill) or the PVC lacking read/write permission.
- **Cannot reach 8812 from outside the cluster**: the Service is `ClusterIP`, which is not exposed. Switch to `LoadBalancer` or use port-forwarding for external access.
- **Data "disappears" after an upgrade**: most often the PVC name changed across chart versions and a fresh empty volume got mounted. Align it with `persistence.volumeClaimName` (see the gotcha below).
- **ILP writes slow down**: confirm the storageClass is not a slow disk and check IOPS/CPU with `kubectl top pod`.
- **Leave a safety net before upgrading**: if the storage class supports it, snapshot the PVC, confirm the upgrade is clean, then release it — that is your rollback path.

## 8. Five deployment gotchas

1. **No `emptyDir` in production**: it loses data on restart; only use it for debugging, and remember `persistence.enabled=false` is the danger switch.
2. **Do not set replicas above 1**: it is a single-node design; extra pods are not HA and can corrupt writes. Use replication for real HA.
3. **PVC is ReadWriteOnce**: you cannot share-write one volume across nodes, and do not expect cross-node read scaling.
4. **Do not set the memory limit too tight**: QuestDB leans on memory caches; a low limit gets OOMKilled. Give requests/limits headroom.
5. **On upgrades, confirm the tag and PVC naming line up**: different chart versions name the volumeClaimTemplate differently (e.g. `data-questdb-0` vs `<release>-<release>-0`). When migrating across versions, align with `persistence.volumeClaimName`, or you will mount onto a fresh empty volume.

## 9. Next steps

Once it is deployed, pipe cluster metrics into it for monitoring — see *Kubernetes Metrics Collection: Prometheus Writing Directly to QuestDB with Grafana*. For read scaling and HA, see *QuestDB Replication & Distributed*. To write data, just hit the ILP port.
