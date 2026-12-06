# Egress Network Policies
Kubernetes has two direction of network communication.

## Engress
`Incoming traffic`
- Traffic entering a Pod from another Pod or external source.

## Egress
`Outgoing traffic`
- Traffic leaving a Pod toward another Pod or external destination.

- ### Important rule: `Once an Egress NetworkPolicy selects a Pod for egress isolation, all outbound traffic is denied by default unless explicitly allowed by an applicable policy.`


# Practical Lab - Default Deny Egress
Lab Architecture

```bash
                Client Pod
                BusyBox - Egress controlled

                        ↡

                Backend Pod
                Nginx - Port 80

                External internet
                Outbound access will be restricted.
```

## Namespace
```bash
kubectl create ns egress-lab
# verify
kubectl get ns
```

## Application Pod  
```bash
touch egress-pods.yml

apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: egress-lab
  labels:
    app: client
spec:
  containers:
    - name: client
      image: busybox:1.36
      command: ["sh", "-c", "sleep 36000"]
---
apiVersion: v1
kind: Pod
metadata:
  name: backend
  namespace: egress-lab
  labels:
    app: backend
spec:
  containers:
    - name: backend
      image: nginx:alpine
      ports:
        - containerPort: 80
```

## Apply and verify
```bash
kubectl apply -f egress-pods.yaml

kubectl get pods -n egress-lab -o wide
```