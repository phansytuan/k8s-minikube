
---
## Kubernetes is a babysitter for your containers

You know how Docker lets you package your app into a container? Kubernetes is the system that **runs, watches, & manages** those containers across many computers.

Imagine you're running a restaurant:

- **Docker** = the kitchen (makes the food/containers)
- **Kubernetes** = the restaurant manager (decides how many chefs work, replaces sick chefs, handles rush hour)

---

## The one idea that explains everything

Kubernetes works on a simple principle:

> **"You tell it what you want. It makes it happen — & keeps it that way."**

You say: *"I want 3 copies of my app running at all times."*
Kubernetes says: *"Got it."*

One copy crashes? Kubernetes starts a new one. Automatically. No human needed.

This is called **desired state** <br/>
— you describe the destination, Kubernetes drives.

---

## The main building blocks

**Pod** — the smallest thing Kubernetes runs. Think of it as a wrapper around one container (or a few that need to work together). Like a single employee at your restaurant.

**Deployment** — tells Kubernetes "run 3 copies of this pod, & if any die, replace them." Like hiring policy: "we always have 3 chefs on shift (làm việc theo ca)."

**Service** — a stable address for your pods. Pods come & go (new IPs every time), but the Service address never changes. Like the restaurant's phone number — even if staff changes, the number stays the same.

**ConfigMap & Secret** — **config**uration your app needs (**database URL, passwords**) stored separately from the code. Like a recipe card the chef reads, instead of memorizing everything.

**Ingress** — the front door. Routes web traffic from the internet to the right service. Like a host/hostess who directs customers to the right table.

**Volume** — persistent storage that survives container restarts. Like a filing cabinet (tủ hồ sơ) that stays even when employees leave.

---

## The two parts of every cluster

```
┌─────────────────────────────┐
│  CONTROL PLANE (the brain)  │
│  • Watches everything       │
│  • Makes decisions          │
│  • Stores the "desired state│
└─────────────┬───────────────┘
              │
              │ gives orders
              │
┌─────────────▼───────────────┐
│  WORKER NODES (the muscle)  │
│  • Actually run your apps   │
│  • Can be 2 / 2,000 servers │
└─────────────────────────────┘
```

You only ever talk to the control plane (via `kubectl`). It handles everything else.

---

## What a typical day looks like

1. You write a YAML file: *"Run my app, 3 copies, restart if it crashes, use this password"*
2. You run `kubectl apply -f myapp.yaml`
3. Kubernetes reads it, schedules pods onto worker nodes, starts your containers
4. You go to sleep
5. At 3am, one server dies
6. Kubernetes notices, moves those pods to healthy servers
7. You wake up, nothing is broken, you never got paged

---

## Why YAML everywhere?

Every Kubernetes object is defined in YAML. It feels like a lot at first, but the structure is always the same:

```yaml
apiVersion: ...   # what API version to use
kind: ...         # what type of object (Pod, Deployment, Service...)
metadata:         # name, labels
  name: my-app
spec:             # what you actually want
  replicas: 3
  ...
```

Once you read one, you can read them all.

---

## The 30-second analogy

| Kubernetes concept | Real world                                                |
|---|-----------------------------------------------------------|
| Cluster | A fleet (đội) of rental cars                              |
| Node | One car                                                   |
| Pod | A passenger in a car                                      |
| Deployment | "Always have 3 passengers moving"                         |
| Service | GPS address that always finds them                        |
| Ingress | Highway on-ramp (Lối vào)                                 |
| ConfigMap | Road (đường đi) map the passenger carries                 |
| Secret | The passenger's PIN — kept private                        |
| Volume | A backpack that survives (có thể sử dụng khi) car changes |

---

The full guide in the zip goes deep on each piece — every concept there is just an elaboration of this core idea: **you describe what you want, Kubernetes makes it real & keeps it real.**