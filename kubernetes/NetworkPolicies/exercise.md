# Hands-On Practical Lab
`Environment Setup`

## Installing calico CNI to provide NetworkPolicy enforcement
### Create a separate Minikube profile
```bash
minikube start \
  -p network-policy \
  --driver=docker \
  --nodes=2 \
  --cni=calico \
  --kubernetes-version=v1.37.0
```

### Verify the new cluster
```bash
minikube -p network-policy status
kubectl config get-contexts
```

### Create a namespace
```bash
kubectl create ns np-demo --context=network-policy
# verify
kubectl get ns --context=network-policy
```

### Create three Pods
- Frontend Pod
- Backend Pod
- Database Pod

```bash
kubectl run frontend --image=nginx --labels="app=frontend" -n np-demo --context=network-policy
```

```bash
kubectl run backend --image=nginx --labels="app=backend" -n np-demo --context=network-policy
```

```bash
kubectl run database --image=nginx --labels="app=database" -n np-demo --context=network-policy
```

### Check all Pods
```bash
kubectl get pods -n np-demo --context=network-policy
```

## Allow specific Pod-to-Pod communication
- allow-frontend-to-backend
- allow-backend-to-database

### Create allow-frontend-to-backend.yml
```bash
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: np-demo
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 80
```

### Create allow-backend-to-database.yml
```bash
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-database
  namespace: np-demo
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend
      ports:
        - protocol: TCP
          port: 80
```