# Hands-on Exercises

Work through these after reading each section. All exercises work on `minikube` or `kind`.

## Prerequisites

```bash
# Start minikube
minikube start --cpus=2 --memory=4g

# Verify
kubectl cluster-info
kubectl get nodes
```

---

## Exercise 1: Deploy a Multi-Tier App

Deploy a frontend + backend + database stack from scratch.

```bash
# 1. Create a namespace
kubectl create namespace workshop

# 2. Deploy the database (postgres)
kubectl apply -f yaml-examples/07-statefulset.yaml -n workshop

# 3. Create config and secrets
kubectl create secret generic app-secrets \
  --from-literal=DB_PASSWORD=workshop123 \
  -n workshop

# 4. Deploy the app
kubectl apply -f yaml-examples/02-deployment.yaml -n workshop

# 5. Expose it
kubectl apply -f yaml-examples/03-service.yaml -n workshop

# 6. Port-forward and test
kubectl port-forward svc/my-app-svc 8080:80 -n workshop

# 7. Clean up
kubectl delete namespace workshop
```

---

## Exercise 2: Rolling Update & Rollback

```bash
# 1. Deploy v1
kubectl create deployment nginx-app --image=nginx:1.24

# 2. Watch the pods
kubectl get pods -l app=nginx-app -w &

# 3. Update to v1.25
kubectl set image deployment/nginx-app nginx-app=nginx:1.25

# 4. Watch the rolling update
kubectl rollout status deployment/nginx-app

# 5. Check history
kubectl rollout history deployment/nginx-app

# 6. Roll back
kubectl rollout undo deployment/nginx-app

# 7. Verify it's back to 1.24
kubectl describe deployment nginx-app | grep Image
```

---

## Exercise 3: ConfigMap & Secret Injection

```bash
# 1. Create a ConfigMap
kubectl create configmap myconfig \
  --from-literal=COLOR=blue \
  --from-literal=GREETING=hello

# 2. Create a Secret
kubectl create secret generic mysecret \
  --from-literal=PASSWORD=supersecret

# 3. Create a pod that uses them
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: config-test
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["sh", "-c", "echo COLOR=\$COLOR GREETING=\$GREETING; echo PASSWORD=\$PASSWORD; sleep 3600"]
    env:
    - name: COLOR
      valueFrom:
        configMapKeyRef:
          name: myconfig
          key: COLOR
    - name: GREETING
      valueFrom:
        configMapKeyRef:
          name: myconfig
          key: GREETING
    - name: PASSWORD
      valueFrom:
        secretKeyRef:
          name: mysecret
          key: PASSWORD
EOF

# 4. Check the environment variables
kubectl logs config-test
```

---

## Exercise 4: Persistent Storage

```bash
# 1. Create a PVC
kubectl apply -f yaml-examples/05-pvc.yaml

# 2. Check it's bound
kubectl get pvc app-data

# 3. Write data to it
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: writer
spec:
  containers:
  - name: writer
    image: busybox
    command: ["sh", "-c", "echo 'Hello from PVC!' > /data/hello.txt; sleep 3600"]
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: app-data
EOF

# 4. Verify the data
kubectl exec writer -- cat /data/hello.txt

# 5. Delete the pod and create a new one — data persists!
kubectl delete pod writer

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: reader
spec:
  containers:
  - name: reader
    image: busybox
    command: ["cat", "/data/hello.txt"]
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: app-data
  restartPolicy: Never
EOF

kubectl logs reader   # should print "Hello from PVC!"
```

---

## Exercise 5: RBAC

```bash
# 1. Create a ServiceAccount
kubectl create serviceaccount limited-user

# 2. Try to list secrets (should fail)
kubectl auth can-i list secrets --as=system:serviceaccount:default:limited-user

# 3. Create a role that allows listing pods only
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: limited-user-pod-reader
subjects:
- kind: ServiceAccount
  name: limited-user
  namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
EOF

# 4. Now list pods works, secrets still forbidden
kubectl auth can-i list pods --as=system:serviceaccount:default:limited-user
kubectl auth can-i list secrets --as=system:serviceaccount:default:limited-user
```

---

## Exercise 6: Debugging a Broken Deployment

```bash
# 1. Apply this intentionally broken deployment
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: broken-app
  template:
    metadata:
      labels:
        app: broken-app
    spec:
      containers:
      - name: app
        image: nginx:doesnotexist   # bad image tag
        resources:
          limits:
            memory: "64Mi"
EOF

# 2. Diagnose the problem
kubectl get pods -l app=broken-app
kubectl describe pod -l app=broken-app   # look at Events section

# 3. Fix the image tag
kubectl set image deployment/broken-app app=nginx:1.25

# 4. Watch it recover
kubectl rollout status deployment/broken-app
```

---

## Bonus: Install Helm and Deploy Postgres

```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Add bitnami repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install postgres
helm install my-db bitnami/postgresql \
  --set auth.password=mypassword \
  --set primary.persistence.size=1Gi

# Connect to it
kubectl run psql --rm -it --image=postgres:15 \
  --env=PGPASSWORD=mypassword -- \
  psql -h my-db-postgresql -U postgres

# Uninstall
helm uninstall my-db
```
