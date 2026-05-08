# 1. Kubernetes Architecture

## Theory

**The core idea:** Kubernetes is a *desired-state* system. You tell it what you want ("run 3 copies of my app"), and it continuously works to make reality match that desire. This is fundamentally different from imperative scripting.

### The Two Halves of Every Cluster

```
┌──────────────────────────────────────────────────────────┐
│                     CONTROL PLANE                        │
│                                                          │
│  ┌─────────────┐  ┌──────┐  ┌───────────┐  ┌──────────┐  │
│  │  API Server │  │ etcd │  │ Scheduler │  │Controller│  │
│  │ (all traffic│  │(state│  │(node pick)│  │ Manager  │  │
│  │    hub)     │  │store)│  │           │  │(reconcile│  │
│  └─────────────┘  └──────┘  └───────────┘  └──────────┘  │
└──────────────────────────────────────────────────────────┘

┌──────────────────────┐   ┌──────────────────────┐
│    WORKER NODE 1     │   │    WORKER NODE 2     │
│                      │   │                      │
│  kubelet  kube-proxy │   │  kubelet  kube-proxy │
│  ┌──────────────┐    │   │  ┌──────────────┐    │
│  │  Pod (app)   │    │   │  │  Pod (app)   │    │
│  └──────────────┘    │   │  └──────────────┘    │
└──────────────────────┘   └──────────────────────┘
```

### Control Plane Components

| Component | Role |
|-----------|------|
| **API Server** | Every operation goes through here. `kubectl`, CI pipelines, internal components — all talk to the API server. It's stateless. |
| **etcd** | Distributed key-value store holding the entire cluster state. Treat it like a database: back it up! |
| **Scheduler** | Watches for unscheduled pods, picks the best node based on resource requests, affinity rules, taints/tolerations. |
| **Controller Manager** | Runs dozens of control loops. Deployment controller, ReplicaSet controller, Node controller — all live here. Each loop watches for drift and corrects it. |

### Worker Node Components

| Component | Role |
|-----------|------|
| **kubelet** | The node agent. Watches API server for pods assigned to its node, starts/stops containers via the container runtime. |
| **kube-proxy** | Maintains iptables/ipvs rules so Service IPs work across the cluster. |
| **Container runtime** | containerd or CRI-O (Docker is no longer used directly in modern clusters). |

## Mental Model

> Think of the control plane as a self-healing autopilot. You file a flight plan (YAML), the autopilot continuously steers toward it. If a pod crashes, the controller manager notices the drift and creates a new one.

## Key Concepts

- **Declarative vs Imperative**: You describe *what* you want, not *how* to get there.
- **Watch/Reconcile loops**: Every controller watches the API server for its resources and reconciles actual state to desired state.
- **Labels & Selectors**: The glue that connects resources (Services find Pods via labels, Deployments own ReplicaSets via labels).
- **Namespaces**: Virtual clusters within a cluster. Use them to separate environments (dev/staging/prod) or teams.

## Common Mistakes

- Running the control plane on worker nodes (for anything beyond dev)
- Not setting up etcd backups — if etcd is lost, the cluster state is gone
- Using a single control plane node in production (no HA)
- Confusing `kubectl` commands as imperative — `apply` is idempotent and declarative

## Hands-on Exercise

```bash
# Explore cluster components
kubectl cluster-info
kubectl get nodes
kubectl get nodes -o wide          # shows IP, OS, container runtime

# View control plane pods (they run in kube-system namespace)
kubectl get pods -n kube-system

# Describe a node to see its conditions and resources
kubectl describe node <node-name>

# View all API resources available in your cluster
kubectl api-resources

# View cluster events (great for debugging)
kubectl get events -n kube-system --sort-by=.lastTimestamp
```

## Real-World Best Practices

- Use **3 control plane nodes** in production for HA (etcd needs an odd quorum: 3 or 5)
- Keep the control plane on dedicated nodes — don't schedule workloads there
- Enable **etcd encryption at rest** for sensitive data
- Set up **audit logging** on the API server to track who did what
- Use **managed Kubernetes** (EKS, GKE, AKS) in production — control plane management is handled for you
