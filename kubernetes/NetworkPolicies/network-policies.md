# What are NetworkPolicies?
- ### A NetworkPolicy is a kubernetes resource that controls how Pods communicate with each other and with external network endpoints.

Think of NetworkPolicies as firewall rules for kubetnetes Pods.

By default in typical kubernetes cluster Pods can communicate with other Pods across namespaces without restrictions.

## Network Policy Concepts.
- ### Ingress
    Ingress controls incoming network traffic to a Pod.

    Example:
    - Allow traffic from Frontend Pod to Backend Pod.
    - Block traffic from other Pods to Backend Pod.

- ### Igress
    Egress controls outgoing network traffic from a Pod.

    Example:
    - Allow Backend Pod to communicate with Database Pod.
    - Prevent Backend Pod from communicating with unauthorized external destinations.

- ### Pod selector
    A Pod selector identifies which Pods a NetworkPolicy applies to.

    For example:
    ```bash
    podSelector:
        matchLabels:
            app: backend
    ```

- ### Namespace Selector
    A Namespace selector identifies which namespaces are allowed to communicate.

    For example:   
    ```bash
    namespaceSelector:
        matchLabels:
            environment: production
    ```
---

## How NetworkPolicies Work
- NetworkPolicies are namespace-scoped resources.
- A NetworkPolicy can control ingress, egress, or both.
- Multiple NetworkPolicies selecting the same Pod have additive allow rules.
- If a Pod is isolated for ingress or egress, only traffic explicitly allowed by the applicable policies is     permitted in that direction.
- NetworkPolicies require a compatible network plugin (CNI) that implements NetworkPolicy enforcement.