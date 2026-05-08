# 8. StatefulSets

## Theory

`Deployments` are for **stateless** apps. `StatefulSets` are for **stateful** apps that need:
- **Stable, unique pod names**: `redis-0`, `redis-1`, `redis-2`
- **Stable DNS per pod**: `redis-0.redis.default.svc.cluster.local`
- **Ordered startup/shutdown**: 0→1→2 up, 2→1→0 down
- **Individual PersistentVolumes** per pod (via `volumeClaimTemplates`)

Use for: databases, Kafka, Zookeeper, Redis clusters, Elasticsearch.

## YAML Example

```yaml
# yaml-examples/statefulset.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: databases
spec:
  serviceName: redis-headless    # MUST reference a Headless Service
  replicas: 3
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
      - name: redis
        image: redis:7
        ports:
        - containerPort: 6379
          name: redis
        command: ["redis-server", "--appendonly", "yes"]
        volumeMounts:
        - name: data
          mountPath: /data
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
  volumeClaimTemplates:          # creates redis-data-redis-0, redis-data-redis-1, etc.
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3
      resources:
        requests:
          storage: 10Gi
---
# Headless Service — required for stable pod DNS
apiVersion: v1
kind: Service
metadata:
  name: redis-headless
  namespace: databases
spec:
  clusterIP: None              # headless: no VIP, no load balancing
  selector:
    app: redis
  ports:
  - port: 6379
    name: redis
---
# Regular Service for client access (load balances across all replicas)
apiVersion: v1
kind: Service
metadata:
  name: redis
  namespace: databases
spec:
  selector:
    app: redis
  ports:
  - port: 6379
    name: redis
```

## Key Differences from Deployments

| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Pod names | Random suffix (`my-app-abc123`) | Ordinal (`redis-0`, `redis-1`) |
| DNS | Service IP only | Per-pod DNS via headless service |
| PVCs | Shared or none | One unique PVC per pod |
| Startup order | Parallel | Sequential (0, 1, 2...) |
| Deletion order | Parallel | Reverse sequential (2, 1, 0) |

## Common Mistakes

- Missing the `headless Service` — StatefulSet won't work without it
- Setting `serviceName` to the wrong service name
- Using `ReadWriteMany` when you want per-pod isolation — use `ReadWriteOnce`
- Deleting a StatefulSet doesn't delete its PVCs — clean them up separately

---
