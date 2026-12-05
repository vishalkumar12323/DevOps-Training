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
