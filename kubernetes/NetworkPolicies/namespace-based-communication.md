# Namespace Based Communication
- ### Allow communication between selected namespaces without individually selecting every source Pod.
```bash
namespaceSelector:
  matchLabels:
    environment: production
```
This allows traffic from Pods belonging to namespaces labelled.

`If both selectors appear together in the same from entry, they work as an AND condition.`

Example:

```bash
from:
  - namespaceSelector:
      matchLabels:
        environment: production
    podSelector:
      matchLabels:
        app: frontend
```
---
## Build a multi-namespace application
```bash
                Frontend-team
            namespace label: team-frontend
                frontend test pod

                        ↡ allowed

                Backend-team
            namespace label: team-backend
                backend pod + service


                untrusted-team
            Unauthorized namespace
                Unauthorized test Pod
                    blocked
```

### Requirments
- Pods in frontend-team can access Backend.
- Pods in untrusted-team cannot access Backend.
- All other incoming traffic to Backend is denied.
---
### Create three namespaces
```bash
kubectl --context=network-policy create namespace frontend-team

kubectl --context=network-policy create namespace backend-team

kubectl --context=network-policy create namespace untrusted-team
```

### Label the frontend namespace
```bash
kubectl --context=network-policy label namespace frontend-team team=frontend
# verify
kubectl --context=network-policy get namespaces --show-labels
```

### Create the backend Pod
```bash
kubectl --context=network-policy run backend \
    --image=nginx:latest
    --labels="app=backend"
    -n backend-team
```
### Create service for backend Pod
```bash
kubectl --context=network-policy expose pod backend \
    --port=80 \
    --target-port=80 \
    -n backend-team
```
### Verify
```bash
kubectl --context=network-policy get pods,svc -n backend-team
```
---

### Apply Default Deny Ingress
```bash
touch backend-default-deny.yml

apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-default-deny
  namespace: backend-team
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress

# Apply
kubectl --context=network-policy apply -f backend-default-deny.yaml
```

### Allow traffic from frontend team
```bash
touch allow-frontend-namespace.yaml


apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-namespace
  namespace: backend-team
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              team: frontend
      ports:
        - protocol: TCP
          port: 80

# Apply
kubectl --context=network-policy apply -f allow-frontend-namespace.yaml
```
---

## Test the policies
### Test A: frontend namespace - backend
```bash
kubectl --context=network-policy run test-frontend \
  --rm -i \
  --restart=Never \
  --image=curlimages/curl \
  -n frontend-team \
  -- curl -m 5 -I http://backend.backend-team.svc.cluster.local
```

### Test B: Unauthorized namespace → Backend
```bash
kubectl --context=network-policy run test-untrusted \
  --rm -i \
  --restart=Never \
  --image=curlimages/curl \
  -n untrusted-team \
  -- curl -m 5 -I http://backend.backend-team.svc.cluster.local
```

### Test C: Inspect the NetworkPolicies
```bash
kubectl --context=network-policy get networkpolicies -n backend-team

kubectl --context=network-policy describe networkpolicy allow-frontend-namespace -n backend-team
```