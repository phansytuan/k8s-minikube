# 6. Volumes & Persistent Storage

## Theory

Containers are **ephemeral** — their filesystem disappears when the container exits. If your app needs to persist data (databases, uploads, logs), you need Volumes.

### Volume Types

| Type | Persists beyond pod? | Use case |
|------|---------------------|----------|
| `emptyDir` | No | Scratch space, shared between containers in pod |
| `hostPath` | Yes (on same node) | DaemonSets, node-level access. Dangerous! |
| `configMap` / `secret` | N/A | Config files injected into container |
| `PersistentVolumeClaim` | Yes (independent of pod) | Databases, stateful apps |
| `nfs` / `cephfs` | Yes | Shared storage across many pods |

### The PV / PVC Architecture

```
StorageClass (defines HOW to provision)
    ↓
PersistentVolume (the actual storage resource)
    ↓
PersistentVolumeClaim (your request for storage)
    ↓
Pod (mounts the PVC)
```

With dynamic provisioning (standard in cloud), you just create a PVC — the StorageClass automatically provisions the PV.

## YAML Examples

```yaml
# yaml-examples/pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
  namespace: databases
spec:
  accessModes:
  - ReadWriteOnce         # one node can read/write at a time
  resources:
    requests:
      storage: 20Gi
  storageClassName: gp3   # AWS EBS gp3. Use "standard" for minikube
```

```yaml
# yaml-examples/storageclass.yaml
# Custom StorageClass for AWS EBS
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
reclaimPolicy: Retain     # keep PV when PVC is deleted (safer for prod)
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer  # provision on the same AZ as the pod
```

```yaml
# yaml-examples/pod-with-pvc.yaml
apiVersion: v1
kind: Pod
metadata:
  name: postgres
spec:
  containers:
  - name: postgres
    image: postgres:15
    env:
    - name: POSTGRES_PASSWORD
      valueFrom:
        secretKeyRef:
          name: postgres-secrets
          key: password
    volumeMounts:
    - name: data
      mountPath: /var/lib/postgresql/data
    - name: init-scripts
      mountPath: /docker-entrypoint-initdb.d
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: postgres-data      # references the PVC above
  - name: init-scripts
    configMap:
      name: postgres-init           # SQL init scripts from ConfigMap
```

```yaml
# yaml-examples/pod-emptydir.yaml
# emptyDir: shared scratch space between containers
apiVersion: v1
kind: Pod
metadata:
  name: web-with-cache
spec:
  containers:
  - name: app
    image: my-app:1.0
    volumeMounts:
    - name: cache
      mountPath: /tmp/cache
  - name: cache-warmer
    image: cache-warmer:1.0
    volumeMounts:
    - name: cache           # same volume — shared between containers
      mountPath: /cache
  volumes:
  - name: cache
    emptyDir:
      sizeLimit: 500Mi      # optional cap
```

## Access Modes

| Mode | Abbreviation | Meaning |
|------|-------------|---------|
| `ReadWriteOnce` | RWO | One node can read/write |
| `ReadOnlyMany` | ROX | Many nodes can read |
| `ReadWriteMany` | RWX | Many nodes can read/write (NFS, CephFS, EFS) |
| `ReadWriteOncePod` | RWOP | One pod can read/write (Kubernetes 1.22+) |

## Hands-on Exercises

```bash
# 1. List storage classes
kubectl get storageclasses

# 2. Create a PVC
kubectl apply -f yaml-examples/pvc.yaml

# 3. Check PVC status (should go Pending → Bound)
kubectl get pvc -n databases -w

# 4. Describe the PVC to see its PersistentVolume
kubectl describe pvc postgres-data -n databases

# 5. List PersistentVolumes
kubectl get pv

# 6. Expand a PVC (StorageClass must have allowVolumeExpansion: true)
kubectl patch pvc postgres-data -p '{"spec":{"resources":{"requests":{"storage":"30Gi"}}}}'

# 7. Check disk usage from inside the pod
kubectl exec -it postgres -- df -h /var/lib/postgresql/data
```

## Common Mistakes

| Mistake | Result | Fix |
|---------|--------|-----|
| Using `emptyDir` for database data | Data lost on pod restart | Use a PVC |
| `ReadWriteOnce` + multiple pods | Only first pod can attach | Use `ReadWriteMany` (NFS/EFS) or rethink architecture |
| `reclaimPolicy: Delete` in prod | PV (and data!) deleted with PVC | Use `Retain` for databases |
| Not setting `storageClassName` | May use unexpected default | Always be explicit |
| Moving RWO PVC pod across nodes | Pod stuck Pending (PV bound to old node AZ) | Use `WaitForFirstConsumer` binding mode |

## Real-World Best Practices

- Use `reclaimPolicy: Retain` for databases — lost data is unrecoverable
- Take regular backups (Velero is the standard K8s backup tool)
- Use `WaitForFirstConsumer` so volumes are provisioned in the same AZ as the pod
- Size volumes with headroom — running out of disk kills pods
- Use the `allowVolumeExpansion: true` on your StorageClass so you can grow PVCs without downtime
