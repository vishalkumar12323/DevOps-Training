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