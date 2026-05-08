# 10. Networking & NetworkPolicy

## The Four Kubernetes Networking Rules

1. Every Pod gets its own IP
2. Every Pod can talk to every other Pod without NAT
3. Nodes can talk to Pods without NAT
4. The Pod's IP is the same inside and outside the cluster

## NetworkPolicy

By default, all pods can talk to all other pods. NetworkPolicy adds firewall rules.

```yaml
# yaml-examples/netpol-default-deny.yaml
# Best practice: deny all, then whitelist
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}       # applies to ALL pods in namespace
  policyTypes:
  - Ingress
  - Egress
```

```yaml
# yaml-examples/netpol-api.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-network-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: my-api
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: production
    - podSelector:
        matchLabels:
          role: frontend
    ports:
    - port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - port: 5432
  - ports:                  # allow DNS — CRITICAL, don't forget this
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP
```

## CNI Plugins

The Container Network Interface plugin implements the actual networking:

| Plugin | NetworkPolicy | Performance | Notes |
|--------|--------------|-------------|-------|
| Calico | Yes | Good | Most popular; feature-rich |
| Cilium | Yes | Excellent | eBPF-based; best for observability |
| Flannel | No | Good | Simple; no NetworkPolicy support |
| Weave | Yes | Good | Easy setup |

## DNS

Kubernetes runs CoreDNS for internal DNS resolution. Debug DNS issues:

```bash
# Test DNS from inside the cluster
kubectl run dns-test --rm -it --image=busybox -- nslookup kubernetes.default

# Check CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns
```

---
