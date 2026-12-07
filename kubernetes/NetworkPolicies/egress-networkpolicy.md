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

## Backend Service
```bash
touch backend-service.yaml


apiVersion: v1
kind: Service
metadata:
  name: backend-service
  namespace: egress-lab
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

## Apply and Verify
```bash
kubectl apply -f backend-service.yaml

kubectl get svc -n egress-lab
```

## Test 1 - Client to Backend
```bash
kubectl exec -n egress-lab client -- \
wget -qO- --timeout=5 http://backend-service
```
`Allowed`

## Test 2 — Client to external internet
```bash
kubectl exec -n egress-lab client -- \
wget -qO- --timeout=5 https://google.com
```
`Allowed`

---
## Apply Default-Deny Egress Policy
```bash
touch default-deny-egress.yaml

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: egress-lab
spec:
  podSelector:
    matchLabels:
      app: client

  policyTypes:
    - Egress
```

## Apply and Verify
```bash
kubectl apply -f default-deny-egress.yaml

kubectl get networkpolicy -n egress-lab
```
---
## Test - Client to Backend
```bash
kubectl exec -n egress-lab client -- \
wget -qO- --timeout=5 http://backend-service
```
`Blocked`

## Test — Client to external internet
```bash
kubectl exec -n egress-lab client -- \
wget -qO- --timeout=5 https://google.com
```
`Blocked`

### Because policy selects the Client Pod and doesn't define any allowed egress destinations.
---

## Allow Egress to the Backend Pod
```bash
touch allow-backend-egress.yml


apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-egress
  namespace: egress-lab
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: client

  policyTypes:
    - Egress

  egress:
    - to:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: client
      ports:
        - protocol: TCP
          port: 80

# Apply 
kubectl apply -f allow-backend-egress.yaml
``

## Test again
```bash
kubectl exec -n egress-lab client -- \
wget -qO- --timeout=5 http://backend-service
```
`Allowed`

```bash
kubectl exec -n egress-lab client -- \
wget -qO- --timeout=5 http://example.com
```
`Blocked`

---
## Allow DNS egress
```bash
touch allow-dns-egress.yml


apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: egress-lab
spec:
  podSelector:
    matchLabels:
      app: client

  policyTypes:
    - Egress

  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53

# Apply
kubectl apply -f allow-dns-egress.yaml
```

## Test DNS
```bash
kubectl exec -n egress-lab client -- \
nslookup backend-service.egress-lab.svc.cluster.local
```