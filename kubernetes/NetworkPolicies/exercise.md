# Hands-On Practical Lab
`Environment Setup`

## Create a namespace
```bash
kubectl create ns np-demo
# verify
kubectl get ns
```

## Create three Pods
- Frontend Pod
- Backend Pod
- Database Pod

```bash
kubectl run frontend --image=nginx --label="app=frontend" -n np-demo
```

```bash
kubectl run backend --image=nginx --label="app=backend" -n np-demo
```

```bash
kubectl run database --image=nginx --label="app=database" -n np-demo
```

## Check all Pods
```bash
kubectl get pods -n np-demo
```