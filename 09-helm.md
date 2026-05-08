# 9. Helm

## Theory

Helm is to Kubernetes what `apt` is to Ubuntu. It packages Kubernetes manifests into reusable **charts** with:
- **Templating**: `{{ .Values.image.tag }}` substitutes values at deploy time
- **Versioning**: charts have versions; releases can be upgraded/rolled back
- **Repositories**: public charts for common software (postgres, nginx, etc.)

## Using Helm

```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Add repos
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Search for a chart
helm search repo bitnami/postgresql

# Inspect default values
helm show values bitnami/postgresql

# Install (creates a "release")
helm install my-postgres bitnami/postgresql \
  --namespace databases --create-namespace \
  --set auth.password=mysecretpassword \
  --set primary.persistence.size=20Gi \
  --set primary.resources.requests.memory=256Mi

# List releases
helm list -A

# Upgrade
helm upgrade my-postgres bitnami/postgresql \
  --set image.tag=15.2.0

# Rollback
helm rollback my-postgres 1    # revision 1

# Uninstall
helm uninstall my-postgres -n databases
```

## Creating Your Own Chart

```bash
helm create my-app
# Creates:
#   Chart.yaml         — metadata
#   values.yaml        — default values
#   templates/
#     deployment.yaml
#     service.yaml
#     ingress.yaml
#     hpa.yaml
#     _helpers.tpl     — reusable template snippets
#     NOTES.txt        — post-install instructions
```

```yaml
# values.yaml — configurable defaults
replicaCount: 3

image:
  repository: my-registry/my-app
  tag: "1.0.0"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  className: nginx
  host: api.example.com
  tls: true

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70
```

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        resources:
          {{- toYaml .Values.resources | nindent 12 }}
```

```bash
# Deploy with environment-specific values
helm install my-app ./my-app \
  -f values.yaml \
  -f values.production.yaml \
  --namespace production --create-namespace

# Dry run to preview rendered YAML
helm install my-app ./my-app --dry-run --debug
```

## Common Mistakes

- Modifying `templates/` without updating `values.yaml` schema
- Using `helm install` when you mean `helm upgrade --install` (idempotent)
- Not using `--create-namespace` — install fails if namespace doesn't exist
- Hardcoding values in templates instead of `values.yaml`

---
