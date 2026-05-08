# Kubernetes from Scratch — Complete Learning Guide

> Prerequisites: Docker basics, basic Linux command line

---

## 🗺️ Learning Roadmap

| Phase | Sections | Topics |
|-------|----------|--------|
| **Phase 1 — Foundations** | 1–5 | Architecture, Pods, Deployments, Services, Config & Secrets |
| **Phase 2 — Storage & Traffic** | 6–8 | Volumes, Ingress, StatefulSets |
| **Phase 3 — Operations** | 9–11 | Helm, Networking, RBAC |
| **Phase 4 — Production** | 12–14 | Monitoring, CI/CD, Production Patterns |

---

## Contents

1. [Kubernetes Architecture](./01-architecture.md)
2. [Pods](./02-pods.md)
3. [Deployments](./03-deployments.md)
4. [Services](./04-services.md)
5. [ConfigMaps & Secrets](./05-config-secrets.md)
6. [Volumes & Persistent Storage](./06-volumes.md)
7. [Ingress](./07-ingress.md)
8. [StatefulSets](./08-statefulsets.md)
9. [Helm](./09-helm.md)
10. [Networking & NetworkPolicy](./10-networking.md)
11. [RBAC](./11-rbac.md)
12. [Monitoring & Logging](./12-monitoring.md)
13. [CI/CD](./13-cicd.md)
14. [Production Deployment Checklist](./14-production.md)

---

## Quick Reference Cheat Sheet

| Task | Command |
|------|---------|
| Apply any resource | `kubectl apply -f file.yaml` |
| View all resources in namespace | `kubectl get all -n <ns>` |
| Debug a pod | `kubectl describe pod <name>` |
| Stream logs | `kubectl logs -f <pod> -c <container>` |
| Shell into pod | `kubectl exec -it <pod> -- bash` |
| View events | `kubectl get events --sort-by=.lastTimestamp` |
| Dry run (preview changes) | `kubectl apply -f file.yaml --dry-run=client` |
| Diff against live state | `kubectl diff -f file.yaml` |
| Port forward | `kubectl port-forward svc/my-svc 8080:80` |
| Copy files to/from pod | `kubectl cp pod:/path ./local` |
| Check RBAC permissions | `kubectl auth can-i --list --as=alice@company.com` |
| Watch pods in real time | `kubectl get pods -w` |
| Rollout status | `kubectl rollout status deployment/my-app` |
| Roll back deployment | `kubectl rollout undo deployment/my-app` |

---

## Local Setup

```bash
# Install minikube (local cluster)
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start a cluster
minikube start --cpus=2 --memory=4g

# Or use kind (Kubernetes in Docker)
go install sigs.k8s.io/kind@latest
kind create cluster --name my-cluster

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -sL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl
```
