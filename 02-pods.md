# 2. Pods

## Theory

A Pod is the **smallest deployable unit** in Kubernetes — one or more tightly-coupled containers that share:
- A **network namespace** (same IP, can talk via `localhost`)
- **Storage volumes**
- A **lifecycle** (created and destroyed together)

If two containers need to communicate via `localhost`, they belong in the same Pod. Otherwise, keep them in separate Pods.

> **Pod vs Container**: Docker gives you containers. Kubernetes gives you Pods. A Pod is a wrapper around one or more containers with shared networking and storage.

## YAML Example

```yaml
# yaml-examples/pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
  namespace: default
  labels:
    app: my-nginx        # key for selectors — use consistently
    version: "1.0"
spec:
  containers:
  - name: nginx
    image: nginx:1.25    # always pin a specific tag
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"      # 100 millicores = 0.1 CPU core
      limits:
        memory: "128Mi"
        cpu: "500m"
    readinessProbe:      # when is the pod READY to receive traffic?
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
      failureThreshold: 3
    livenessProbe:       # when should Kubernetes RESTART the container?
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 15
      periodSeconds: 20
      failureThreshold: 3
    securityContext:
      runAsNonRoot: true
      runAsUser: 101       # nginx user
      readOnlyRootFilesystem: false
```

## Multi-Container Pod (Sidecar Pattern)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-sidecar
spec:
  containers:
  - name: app
    image: my-app:1.0
    ports:
    - containerPort: 8080
  - name: log-shipper          # sidecar: ships logs to central system
    image: fluent-bit:2.0
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  volumes:
  - name: logs
    emptyDir: {}               # shared between both containers
```

## Hands-on Exercises

```bash
# 1. Create the pod
kubectl apply -f yaml-examples/pod.yaml

# 2. Watch it start up
kubectl get pods -w

# 3. Get detailed info (great for debugging)
kubectl describe pod my-nginx

# 4. View logs
kubectl logs my-nginx
kubectl logs my-nginx -f          # follow/stream
kubectl logs my-nginx --previous  # logs from last crashed container

# 5. Shell into the container
kubectl exec -it my-nginx -- bash
kubectl exec -it my-nginx -- sh   # if bash not available

# 6. Check readiness
kubectl get pod my-nginx -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}'

# 7. Port-forward to test locally
kubectl port-forward pod/my-nginx 8080:80
# Now visit http://localhost:8080

# 8. Delete
kubectl delete pod my-nginx
kubectl delete -f yaml-examples/pod.yaml
```

## Common Mistakes

| Mistake | Why It's Bad | Fix |
|---------|-------------|-----|
| Using `image: nginx:latest` | Can't roll back; unpredictable behavior | Always use `nginx:1.25` or a digest |
| No `resources` block | One bad pod can starve the node | Always set requests AND limits |
| No `readinessProbe` | Traffic sent to starting containers | Add HTTP or exec probes |
| Running as root | Security risk | `securityContext.runAsNonRoot: true` |
| Storing state in a pod | Data lost on restart | Use PersistentVolumes for state |
| Too many containers in one pod | Hard to scale, debug, and redeploy | Separate unless truly coupled |

## Pod Lifecycle

```
Pending → Running → Succeeded (job completed)
                 ↘ Failed    (non-zero exit)
                 ↘ Unknown   (node unreachable)
```

- **Pending**: Scheduled but not yet running (image pulling, resource waiting)
- **Running**: At least one container is running
- **CrashLoopBackOff**: Container keeps crashing — check `kubectl logs` and `kubectl describe`

## Real-World Best Practices

- **Never create Pods directly in production** — use Deployments, StatefulSets, or Jobs instead
- Set `terminationGracePeriodSeconds` (default 30s) to give your app time to drain connections
- Use `preStop` lifecycle hook for extra drain time before SIGTERM
- Add `startupProbe` for slow-starting apps to prevent premature liveness restarts
- Label everything: `app`, `version`, `component`, `environment`
