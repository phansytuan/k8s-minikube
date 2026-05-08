# 4. Services

## Theory

Pods get **new IPs every time** they're created. A `Service` provides:
- A **stable IP** (ClusterIP) that never changes
- A **stable DNS name** (`my-svc.namespace.svc.cluster.local`)
- **Load balancing** across all matching pods

Services use **label selectors** to find their pods. If a pod's labels match the selector, it becomes an endpoint.

### Service Types

| Type | Reachable from | Use case |
|------|---------------|----------|
| `ClusterIP` | Inside the cluster only | Internal microservices |
| `NodePort` | Any node's IP + static port | Dev/testing only |
| `LoadBalancer` | Internet (via cloud LB) | Single-service public access |
| `ExternalName` | CNAME alias | Redirect to external DNS |

## YAML Examples

```yaml
# yaml-examples/service-clusterip.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-svc
  namespace: production
spec:
  type: ClusterIP     # default — internal only
  selector:
    app: my-app       # routes to pods with this label
  ports:
  - name: http
    port: 80          # port clients connect to
    targetPort: 8080  # port your container listens on
    protocol: TCP
```

```yaml
# yaml-examples/service-nodeport.yaml
# Good for development, NOT for production
apiVersion: v1
kind: Service
metadata:
  name: my-app-nodeport
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080    # optional; auto-assigned if omitted (range: 30000-32767)
```

```yaml
# yaml-examples/service-loadbalancer.yaml
# Provisions a real cloud load balancer (AWS ELB, GCP LB, etc.)
apiVersion: v1
kind: Service
metadata:
  name: my-app-lb
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"  # AWS NLB
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

```yaml
# yaml-examples/service-headless.yaml
# No ClusterIP — for StatefulSets and direct pod DNS
apiVersion: v1
kind: Service
metadata:
  name: my-db-headless
spec:
  clusterIP: None     # headless: each pod gets individual DNS
  selector:
    app: my-db
  ports:
  - port: 5432
```

## DNS Within the Cluster

Every Service gets an automatic DNS name:

```
<service-name>.<namespace>.svc.cluster.local

Examples:
  my-app-svc.production.svc.cluster.local
  postgres.databases.svc.cluster.local

Short forms (within same namespace):
  my-app-svc          (same namespace)
  postgres.databases  (cross-namespace)
```

## Hands-on Exercises

```bash
# 1. Apply a service
kubectl apply -f yaml-examples/service-clusterip.yaml

# 2. Inspect the service
kubectl get services
kubectl describe service my-app-svc

# 3. Check endpoints (should list pod IPs)
kubectl get endpoints my-app-svc

# 4. Debug: if endpoints are empty, labels don't match!
kubectl get pods -l app=my-app    # verify pods exist with this label

# 5. Test from inside the cluster
kubectl run test --rm -it --image=busybox -- wget -qO- http://my-app-svc

# 6. Port-forward a service locally
kubectl port-forward svc/my-app-svc 8080:80
curl http://localhost:8080

# 7. Get the external IP of a LoadBalancer service
kubectl get svc my-app-lb -w      # watch until EXTERNAL-IP is assigned
```

## Common Mistakes

| Mistake | Result | Fix |
|---------|--------|-----|
| Label selector mismatch | Empty endpoints, 502 errors | Check `kubectl get endpoints` |
| Using `LoadBalancer` for every service | Expensive cloud LBs per service | Use Ingress (Section 7) |
| Wrong `targetPort` | Connection refused | Match your container's `containerPort` |
| Service in wrong namespace | Can't reach it by short name | Be explicit with `namespace` |

## Real-World Best Practices

- Use `ClusterIP` + Ingress for HTTP/HTTPS traffic (one LB for all services)
- Use `LoadBalancer` only for non-HTTP protocols (TCP, UDP) or a single entry point
- Always name your ports (`name: http`) for readability and Istio compatibility
- Use `sessionAffinity: ClientIP` if your app requires sticky sessions (but prefer stateless apps)
- Monitor endpoints: an empty endpoint list means your service has no healthy pods
