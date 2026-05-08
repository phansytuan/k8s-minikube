# 11. RBAC

## Theory

RBAC controls who can do what. Three objects:
- **Role / ClusterRole**: defines allowed actions
- **ServiceAccount / User / Group**: the identity
- **RoleBinding / ClusterRoleBinding**: connects identity to role

`Role` + `RoleBinding` = namespace-scoped
`ClusterRole` + `ClusterRoleBinding` = cluster-wide

## YAML Examples

```yaml
# yaml-examples/rbac-developer.yaml
# Role: read/write access to common resources in staging
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: staging
rules:
- apiGroups: ["", "apps", "batch"]
  resources: ["pods", "deployments", "services", "jobs", "cronjobs"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
- apiGroups: [""]
  resources: ["pods/log", "pods/exec"]
  verbs: ["get", "create"]
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list"]
# Note: no access to secrets, no delete
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: alice-developer
  namespace: staging
subjects:
- kind: User
  name: alice@company.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

```yaml
# yaml-examples/rbac-ci-deployer.yaml
# ServiceAccount for CI/CD pipeline
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
  namespace: production
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "update", "patch"]
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "update", "patch", "create"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer-binding
  namespace: production
subjects:
- kind: ServiceAccount
  name: ci-deployer
  namespace: production
roleRef:
  kind: Role
  name: deployer
  apiGroup: rbac.authorization.k8s.io
```

## Hands-on Exercises

```bash
# Check what you can do
kubectl auth can-i --list
kubectl auth can-i --list --as=alice@company.com
kubectl auth can-i create pods -n staging --as=alice@company.com

# View cluster roles
kubectl get clusterroles
kubectl describe clusterrole cluster-admin   # the most powerful role

# Find all bindings for a user
kubectl get rolebindings,clusterrolebindings -A \
  -o json | jq '.items[] | select(.subjects[]?.name=="alice@company.com")'
```

## Common Mistakes

- Using `ClusterRole` when a `Role` would do (over-privilege)
- Granting `*` verbs — creates an admin without intending to
- Forgetting to bind a ServiceAccount — pod uses `default` which has no permissions
- `ClusterRoleBinding` to a namespace-scoped Role — doesn't work

## Best Practices

- Start with read-only, add permissions as needed
- Use `Role` not `ClusterRole` unless the resource is cluster-wide
- Create dedicated ServiceAccounts per application — never use `default`
- Audit permissions regularly: `kubectl auth can-i --list`
- Enable Kubernetes audit logs to track API calls

---
