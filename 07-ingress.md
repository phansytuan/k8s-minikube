# 7. Ingress

## Theory

Instead of creating one `LoadBalancer` Service per app (expensive and unscalable), an **Ingress** routes HTTP/HTTPS traffic from a single entry point to multiple Services based on hostname and path.

```
Internet → LoadBalancer (one!) → Ingress Controller → Service A
                                                    → Service B
                                                    → Service C
```

You need two things:
1. **Ingress Controller** — a pod that runs a reverse proxy (nginx, traefik, etc.). Installed once per cluster.
2. **Ingress resource** — rules that tell the controller where to route traffic.

## YAML Examples

```yaml
# yaml-examples/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"   # auto TLS!
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - api.example.com
    - admin.example.com
    secretName: example-tls          # cert-manager populates this automatically
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: api-v1-svc
            port:
              number: 80
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: api-v2-svc
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-v2-svc         # default fallback
            port:
              number: 80
  - host: admin.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: admin-svc
            port:
              number: 80
```

```yaml
# yaml-examples/cluster-issuer.yaml
# cert-manager ClusterIssuer for automatic Let's Encrypt TLS
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

## Setup

```bash
# Install nginx ingress controller
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace

# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml

# Apply the ClusterIssuer
kubectl apply -f yaml-examples/cluster-issuer.yaml

# Get the external IP of the ingress controller
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

## Common Mistakes

- Not installing the Ingress Controller (the Ingress resource alone does nothing)
- Mismatched `ingressClassName` (must match what the controller uses)
- TLS secret not yet created when Ingress applies (cert-manager needs a moment)
- `path: /` catching all traffic before more specific paths — put specific paths first

---
