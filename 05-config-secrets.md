# 5. ConfigMaps & Secrets

## Theory

Never bake configuration into your container image. That would mean rebuilding and redeploying for every config change, and you couldn't share the same image across environments.

- **ConfigMap**: Non-sensitive configuration (URLs, feature flags, config files)
- **Secret**: Sensitive data (passwords, API keys, TLS certs)

> **Important**: Secrets are only base64-encoded by default, NOT encrypted. Anyone with `kubectl get secret` access can read them. See the security section below.

## YAML Examples

```yaml
# yaml-examples/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  # Simple key-value pairs (become environment variables)
  DATABASE_HOST: "postgres.databases.svc.cluster.local"
  DATABASE_PORT: "5432"
  LOG_LEVEL: "info"
  FEATURE_FLAG_NEW_UI: "true"

  # Entire files (mounted as files in a volume)
  app.yaml: |
    server:
      port: 8080
      timeout: 30s
    cache:
      ttl: 300
      max_size: 1000
```

```yaml
# yaml-examples/secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: production
type: Opaque
data:
  # Values MUST be base64-encoded: echo -n 'myvalue' | base64
  DB_PASSWORD: cGFzc3dvcmQxMjM=
  API_KEY: c2VjcmV0a2V5YWJjZGVm
  JWT_SECRET: bXlqd3RzZWNyZXQ=
```

```yaml
# yaml-examples/secret-tls.yaml
# TLS certificate secret (used by Ingress)
apiVersion: v1
kind: Secret
metadata:
  name: api-tls-cert
type: kubernetes.io/tls
data:
  tls.crt: <base64-encoded-certificate>
  tls.key: <base64-encoded-private-key>
```

### Using ConfigMaps and Secrets in a Deployment

```yaml
# yaml-examples/deployment-with-config.yaml
spec:
  containers:
  - name: my-app
    image: my-app:1.0
    env:
    # Individual key from ConfigMap
    - name: LOG_LEVEL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: LOG_LEVEL

    # Individual key from Secret
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: app-secrets
          key: DB_PASSWORD

    envFrom:
    # Inject ALL keys from ConfigMap as env vars
    - configMapRef:
        name: app-config
    # Inject ALL keys from Secret as env vars
    - secretRef:
        name: app-secrets

    volumeMounts:
    # Mount config file into the container
    - name: app-config-volume
      mountPath: /etc/app
      readOnly: true
    # Mount secret as files (more secure than env vars)
    - name: secrets-volume
      mountPath: /etc/secrets
      readOnly: true

  volumes:
  - name: app-config-volume
    configMap:
      name: app-config
      items:
      - key: app.yaml
        path: app.yaml       # mounted at /etc/app/app.yaml
  - name: secrets-volume
    secret:
      secretName: app-secrets
      defaultMode: 0400      # read-only, owner only
```

## Hands-on Exercises

```bash
# 1. Create ConfigMap from literal values
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=DATABASE_HOST=postgres

# 2. Create ConfigMap from a file
kubectl create configmap nginx-config \
  --from-file=nginx.conf=./nginx.conf

# 3. Apply from YAML
kubectl apply -f yaml-examples/configmap.yaml

# 4. View the ConfigMap
kubectl get configmap app-config -o yaml

# 5. Create Secret (imperative — preferred, no base64 needed)
kubectl create secret generic app-secrets \
  --from-literal=DB_PASSWORD=mypassword \
  --from-literal=API_KEY=myapikey

# 6. Decode a secret value
kubectl get secret app-secrets -o jsonpath='{.data.DB_PASSWORD}' | base64 -d

# 7. Update a ConfigMap (pods need to restart to pick up changes unless using volume mounts)
kubectl edit configmap app-config
# or
kubectl create configmap app-config --from-literal=LOG_LEVEL=info --dry-run=client -o yaml | kubectl apply -f -
```

## Common Mistakes

| Mistake | Risk | Fix |
|---------|------|-----|
| Committing Secret YAML to git | Credentials exposed | Use sealed-secrets or external secrets operator |
| Using env vars for sensitive data | Leaked in crash dumps, `/proc` | Mount secrets as files instead |
| Forgetting to restart pods after ConfigMap update | Stale config | Use a Deployment rollout, or use volume mounts (auto-updates with ~60s delay) |
| Setting `defaultMode` too permissively | Other processes can read | Use `0400` for secrets |

## Security: Protecting Secrets in Production

Base64 is NOT encryption. Options for real secret management:

```bash
# Option 1: Sealed Secrets (encrypt secrets in git)
# https://github.com/bitnami-labs/sealed-secrets
helm install sealed-secrets sealed-secrets/sealed-secrets -n kube-system
kubeseal --format=yaml < secret.yaml > sealed-secret.yaml  # safe to commit!

# Option 2: External Secrets Operator (sync from AWS/GCP/Vault)
helm install external-secrets external-secrets/external-secrets -n external-secrets
```

```yaml
# ExternalSecret — pulls from AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: app-secrets
  data:
  - secretKey: DB_PASSWORD
    remoteRef:
      key: production/my-app
      property: db_password
```

## Real-World Best Practices

- Never store Secret YAML in version control — use Sealed Secrets or External Secrets
- Prefer mounting secrets as files over environment variables
- Use separate ConfigMaps/Secrets per environment (dev/staging/prod namespaces)
- Enable etcd encryption at rest on the API server
- Rotate secrets regularly and automate rotation with External Secrets
