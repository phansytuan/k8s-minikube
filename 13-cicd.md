# 13. CI/CD

## GitOps Flow

```
Developer pushes code
    → CI: build image, run tests
    → CI: push image to registry with SHA tag
    → CI: update image tag in GitOps repo
    → ArgoCD detects git change
    → ArgoCD syncs cluster to new state
```

## GitHub Actions Example

```yaml
# .github/workflows/deploy.yaml
name: Build and Deploy
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: my-org/my-app

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    outputs:
      image-tag: ${{ steps.meta.outputs.version }}
    steps:
    - uses: actions/checkout@v4

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Log in to registry
      uses: docker/login-action@v3
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Build and push
      uses: docker/build-push-action@v5
      with:
        push: ${{ github.ref == 'refs/heads/main' }}
        tags: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
        cache-from: type=gha
        cache-to: type=gha,mode=max

  update-gitops:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
    - name: Checkout GitOps repo
      uses: actions/checkout@v4
      with:
        repository: my-org/k8s-config
        token: ${{ secrets.GITOPS_TOKEN }}

    - name: Update image tag
      run: |
        cd helm/my-app
        yq e -i '.image.tag = "${{ github.sha }}"' values.production.yaml
        git config user.email "ci@company.com"
        git config user.name "CI Bot"
        git add -A
        git commit -m "ci: update my-app to ${{ github.sha }}"
        git push
```

## ArgoCD Setup

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

# Access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Open https://localhost:8080
```

```yaml
# yaml-examples/argocd-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/my-org/k8s-config
    targetRevision: HEAD
    path: helm/my-app
    helm:
      valueFiles:
      - values.yaml
      - values.production.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true          # delete resources removed from git
      selfHeal: true       # revert manual kubectl changes
    syncOptions:
    - CreateNamespace=true
    - PrunePropagationPolicy=foreground
  ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
    - /spec/replicas        # ignore HPA-managed replica count
```

## Best Practices

- Use image SHA tags (not `latest`) for reproducible deployments
- Separate application code repo from infrastructure/config repo (GitOps pattern)
- Use ArgoCD's `ignoreDifferences` for HPA-managed fields
- Set up branch protection: require CI to pass before merging
- Use environments/approvals for production deployments

---
