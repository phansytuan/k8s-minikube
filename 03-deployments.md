# 3. Deployments

## Theory

You almost never create Pods directly. A `Deployment` manages a `ReplicaSet` which manages Pods.

```
Deployment → ReplicaSet → Pod Pod Pod
```

This hierarchy gives you:
- **Self-healing**: if a pod dies, the ReplicaSet creates a new one
- **Rolling updates**: update pods gradually with no downtime
- **Rollbacks**: instantly revert to any previous revision
- **Scaling**: change replica count with one command

When you update a Deployment, it creates a new ReplicaSet, scales it up gradually while scaling down the old one, then keeps the old ReplicaSet for rollback.

## YAML Example

```yaml
# yaml-examples/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: production
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app          # MUST match template labels below
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # max pods ABOVE desired during update
      maxUnavailable: 0    # zero-downtime: never remove old before new is ready
  template:
    metadata:
      labels:
        app: my-app        # MUST match selector above
        version: "1.2.0"
    spec:
      terminationGracePeriodSeconds: 60
      containers:
      - name: my-app
        image: my-registry/my-app:1.2.0
        ports:
        - containerPort: 8080
        env:
        - name: ENV
          value: "production"
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 20
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 5"]  # drain before SIGTERM
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: my-app
              topologyKey: kubernetes.io/hostname   # spread across nodes
```

## Hands-on Exercises

```bash
# 1. Deploy
kubectl apply -f yaml-examples/deployment.yaml

# 2. Watch the rollout
kubectl rollout status deployment/my-app
kubectl get pods -l app=my-app -w

# 3. Update the image (triggers rolling update)
kubectl set image deployment/my-app my-app=my-registry/my-app:1.3.0
# OR edit the YAML and re-apply

# 4. Watch the rolling update happen
kubectl get pods -w

# 5. Roll back immediately
kubectl rollout undo deployment/my-app

# 6. View revision history
kubectl rollout history deployment/my-app

# 7. Roll back to a specific revision
kubectl rollout undo deployment/my-app --to-revision=2

# 8. Scale manually
kubectl scale deployment my-app --replicas=5

# 9. Pause/resume a rollout (useful for canary testing)
kubectl rollout pause deployment/my-app
kubectl rollout resume deployment/my-app

# 10. Check the ReplicaSets created by the Deployment
kubectl get replicasets -l app=my-app
```

## Common Mistakes

| Mistake | Result | Fix |
|---------|--------|-----|
| `selector` doesn't match `template.labels` | Deployment owns no pods | Keep them in sync exactly |
| `maxUnavailable: 1` with 1 replica | Zero-downtime update is impossible | Use `maxUnavailable: 0` or add more replicas |
| No `readinessProbe` | Traffic hits starting containers | Always add a readiness probe |
| Not annotating the rollout reason | Unclear history | Use `--record` or add `kubernetes.io/change-cause` annotation |
| Forgetting `namespace` | Resources end up in `default` | Always specify namespace |

## Understanding Rolling Updates

```
Before update:  [v1] [v1] [v1]
maxSurge=1, maxUnavailable=0:

Step 1: Start new pod     [v1] [v1] [v1] [v2]   (4 pods, surge=1)
Step 2: Old pod ready?    [v1] [v1]      [v2]   (remove old after new ready)
Step 3: Start new pod     [v1] [v1] [v2] [v2]
Step 4: Remove old        [v1]      [v2] [v2]
Step 5: Done              [v2] [v2] [v2]
```

## Real-World Best Practices

- Pin image tags to a specific version or SHA — never use `latest`
- Set `revisionHistoryLimit: 5` to cap stored ReplicaSets (default is 10)
- Use `podAntiAffinity` to spread replicas across nodes and availability zones
- Add a `PodDisruptionBudget` (see Section 14) so node drains don't kill all replicas
- For critical updates, consider using a `Canary` deployment pattern with Argo Rollouts
