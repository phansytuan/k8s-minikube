# 12. Monitoring & Logging

## The Standard Stack

**Metrics**: Prometheus → Grafana → Alertmanager
**Logs**: Loki (or ELK stack: Elasticsearch + Logstash + Kibana)
**Traces**: Jaeger or Tempo (distributed tracing)

## Setup

```bash
# Install kube-prometheus-stack (Prometheus + Grafana + pre-built dashboards)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=admin \
  --set prometheus.prometheusSpec.retention=30d

# Access Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# Open http://localhost:3000, login: admin/admin

# Install Loki stack
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set grafana.enabled=false
```

## Exposing App Metrics

```yaml
# yaml-examples/service-with-metrics.yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-svc
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"
    prometheus.io/path: "/metrics"     # expose Prometheus metrics here
```

```yaml
# yaml-examples/servicemonitor.yaml
# ServiceMonitor: tells Prometheus which services to scrape
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app-monitor
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
  - port: http
    path: /metrics
    interval: 30s
  namespaceSelector:
    matchNames:
    - production
```

```yaml
# yaml-examples/prometheus-rule.yaml
# PrometheusRule: define alerts as code
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: my-app-alerts
  namespace: monitoring
spec:
  groups:
  - name: my-app
    rules:
    - alert: HighErrorRate
      expr: |
        sum(rate(http_requests_total{status=~"5.."}[5m]))
        / sum(rate(http_requests_total[5m])) > 0.05
      for: 2m
      labels:
        severity: critical
        team: backend
      annotations:
        summary: "Error rate above 5% for {{ $labels.deployment }}"
        runbook: "https://runbooks.example.com/high-error-rate"

    - alert: PodCrashLooping
      expr: |
        increase(kube_pod_container_status_restarts_total[15m]) > 3
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod {{ $labels.pod }} is crash-looping"

    - alert: HighMemoryUsage
      expr: |
        container_memory_usage_bytes / container_spec_memory_limit_bytes > 0.85
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Container using >85% of memory limit"
```

## Key Metrics to Alert On

| Metric | Alert condition | Severity |
|--------|----------------|----------|
| Pod restart count | > 3 in 15 min | Warning |
| HTTP 5xx rate | > 5% for 2 min | Critical |
| CPU near limit | > 85% for 5 min | Warning |
| Memory near limit | > 85% for 5 min | Warning |
| PVC disk usage | > 80% | Warning |
| Readiness probe failures | Any | Critical |
| Deployment replica mismatch | desired != ready | Critical |

## Best Practices

- Instrument your apps with Prometheus client libraries (Go, Python, Node.js, Java all have official clients)
- Set up dashboards per service: RED metrics (Rate, Errors, Duration)
- Store logs as structured JSON — makes querying in Loki/Elasticsearch much easier
- Set log retention (30 days for production, 7 days for staging)
- Use distributed tracing for microservices debugging

---
