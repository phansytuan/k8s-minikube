# 14. Production Deployment Checklist

## Hardened Deployment Template

```yaml
# yaml-examples/deployment-production.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
spec:
  replicas: 3
  revisionHistoryLimit: 5       # keep last 5 ReplicaSets for rollback
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0          # zero-downtime updates
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
        version: "1.2.3"
    spec:
      serviceAccountName: my-app-sa   # dedicated SA, not default
      terminationGracePeriodSeconds: 60
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: my-app
        image: my-registry/my-app:1.2.3   # pinned, never latest
        ports:
        - containerPort: 8080
        resources:
          requests:              # scheduler uses these for placement
            cpu: "100m"
            memory: "128Mi"
          limits:                # container OOM-killed if exceeded
            cpu: "500m"
            memory: "256Mi"
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /live
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 20
          failureThreshold: 3
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 5"]  # allow LB to drain
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          readOnlyRootFilesystem: true
          allowPrivilegeEscalation: false
          capabilities:
            drop: ["ALL"]
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: my-app
            topologyKey: kubernetes.io/hostname   # one pod per node
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule          # spread across AZs
        labelSelector:
          matchLabels:
            app: my-app
```

## PodDisruptionBudget

```yaml
# yaml-examples/pdb.yaml
# Ensures at least N pods are available during voluntary disruptions
# (node drain, cluster upgrades)
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
  namespace: production
spec:
  minAvailable: 2            # or use maxUnavailable: 1
  selector:
    matchLabels:
      app: my-app
```

## HorizontalPodAutoscaler

```yaml
# yaml-examples/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300    # wait 5 min before scaling down
      policies:
      - type: Percent
        value: 20
        periodSeconds: 60                # remove max 20% per minute
    scaleUp:
      stabilizationWindowSeconds: 0      # scale up immediately
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15                # can double in 15 seconds
```

## Production Checklist

### Application
- [ ] Container runs as non-root
- [ ] `readOnlyRootFilesystem: true` (write to mounted volumes instead)
- [ ] Image uses a specific tag (not `latest`)
- [ ] Resource `requests` and `limits` set
- [ ] `readinessProbe` and `livenessProbe` configured
- [ ] `preStop` sleep for graceful shutdown
- [ ] `terminationGracePeriodSeconds` ≥ your app's shutdown time

### Reliability
- [ ] ≥ 3 replicas for any critical service
- [ ] `PodDisruptionBudget` set
- [ ] `podAntiAffinity` to spread across nodes
- [ ] `topologySpreadConstraints` to spread across AZs
- [ ] `HorizontalPodAutoscaler` configured
- [ ] `RollingUpdate` with `maxUnavailable: 0`

### Security
- [ ] Dedicated `ServiceAccount` (not `default`)
- [ ] RBAC with least privilege
- [ ] `NetworkPolicy` default-deny + whitelist
- [ ] Secrets from vault (not plain K8s Secrets)
- [ ] No privileged containers
- [ ] Image scanning in CI pipeline

### Observability
- [ ] Structured JSON logging
- [ ] Prometheus metrics endpoint at `/metrics`
- [ ] Alerts for error rate, latency, restart count
- [ ] Distributed tracing instrumented
- [ ] Grafana dashboards set up

### Operations
- [ ] PVC backups (Velero) configured
- [ ] `revisionHistoryLimit` set
- [ ] ArgoCD or Flux managing deployments
- [ ] Runbooks written for alerts
- [ ] On-call rotation established
