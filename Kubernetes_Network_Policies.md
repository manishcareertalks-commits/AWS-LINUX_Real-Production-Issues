# Kubernetes Network Policies

*Scenario-based interview revision notes | ManishCareerTalks*

## 1. Interview scenario

Three applications run in the same Kubernetes namespace: Frontend, Backend and PostgreSQL Database. Allow Frontend → Backend and Backend → Database, but block direct Frontend → Database connections.

## 2. How Network Policies work

- By default, Pods are not isolated by NetworkPolicy.
- NetworkPolicy controls ingress (incoming) and egress (outgoing) traffic at the IP and port level.
- Pod selectors identify workloads using labels.
- A compatible CNI, such as Calico or Cilium, must enforce the policy.

## 3. Architecture

<img width="664" height="374" alt="image" src="https://github.com/user-attachments/assets/d9f2c6e4-b635-4e14-946b-dcdcac3d1d3c" />


```text
Frontend Pod (app: frontend)
       | Allowed
       v
Backend Pod (app: backend)
       | Allowed: TCP 5432
       v
Database Pod (app: database)

Frontend ---> Database: BLOCKED
```

## 4. NetworkPolicy manifest

Save as `database-network-policy.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-network-policy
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
          port: 5432
```

Apply and verify in the application namespace:

```bash
kubectl apply -f database-network-policy.yaml
kubectl get networkpolicy
kubectl describe networkpolicy database-network-policy
kubectl get pods --show-labels
```

## 5. Expected results

| Source | Destination | Result |
|---|---|---|
| Frontend | Backend | Allowed |
| Backend | Database TCP 5432 | Allowed |
| Frontend | Database | Blocked |
| Other unauthorized Pods | Database | Blocked |

Assumes no other policies allow additional database ingress or restrict the required connections. Test TCP connectivity from each workload using an available tool such as `nc -vz -w 3 database 5432` (assuming a Service named `database`).

## 6. Interview points to remember

- Network policies are additive; another policy may allow additional traffic.
- A `podSelector` in an ingress peer selects Pods in the same namespace. Use `namespaceSelector` for cross-namespace access.
- This policy isolates database ingress only; it does not restrict frontend or backend egress.
- NetworkPolicy does not replace database authentication, TLS or application authorization.
- Use least-privilege rules and test connectivity after deployment.

**Official reference:** https://kubernetes.io/docs/concepts/services-networking/network-policies/
