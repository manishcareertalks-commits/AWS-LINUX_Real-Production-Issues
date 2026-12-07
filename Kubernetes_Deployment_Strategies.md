# Kubernetes Deployment Strategies
**DevOps interview & production revision notes | ManishCareerTalks**

Instagram link https://www.instagram.com/manishcareertalks/?hl=en

Youtube link https://www.youtube.com/@ManishCareerTalks

## 1. Production scenario
An e-commerce application runs on Amazon EKS with four replicas of V1. The team releases V2. The objective is to deploy safely, minimize downtime and enable rollback.

**Common architecture:** Users → AWS Application Load Balancer (ALB) → EKS application Pods. Kubernetes Services select Pods; the AWS Load Balancer Controller can configure ALB target groups and routing rules. With IP targets, ALB sends traffic directly to registered Pod IPs.

## 2. Recreate deployment
Terminates all old Pods before creating new Pods during a Deployment update.

<img width="1386" height="463" alt="image" src="https://github.com/user-attachments/assets/b057f37c-b899-456a-9b01-48b89242828e" />


```text
[V1 V1 V1 V1] → [No serving Pods] → [V2 V2 V2 V2]
                       Downtime
```

```yaml
spec:
  replicas: 4
  strategy:
    type: Recreate
```

- **Use case:** Internal application with an approved maintenance window, or a workload whose versions cannot coexist.
- **Advantage:** Simple; avoids normal rollout overlap between versions.
- **Disadvantage:** Application downtime; rollback requires another replacement.

## 3. Rolling Update
Gradually replaces old Pods with new Pods. This is the default Kubernetes Deployment strategy.

<img width="1299" height="664" alt="image" src="https://github.com/user-attachments/assets/913bec9f-2d0c-4019-acba-af70c8c4877c" />


```text
[V1 V1 V1 V1] → [V1 V1 V1 V2] → [V1 V1 V2 V2]
              → [V1 V2 V2 V2] → [V2 V2 V2 V2]
```

The diagram shows steady-state snapshots; temporary extra Pods may exist during the rollout.

```yaml
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

- `maxSurge: 1`: Allows one additional replica above the desired count during the rollout (terminating Pods can temporarily increase resource usage further).
- `maxUnavailable: 0`: The rollout should maintain the desired number of available replicas.
- **Use case:** Regular releases of stateless microservices.
- **Production requirements:** Readiness probes, sufficient capacity, graceful termination and backward-compatible APIs/database changes. Zero downtime is a goal, not a guarantee.

## 4. Blue-Green deployment
Run two separate Deployments, typically in the same EKS cluster. Blue (V1) serves production while Green (V2) is validated through a preview endpoint.

<img width="1337" height="662" alt="image" src="https://github.com/user-attachments/assets/7ff6509a-ad23-4650-9129-b8d3b00216f3" />


```text
Before: ALB → Blue V1 (100%) | Green V2 (0%)
After:  ALB → Blue V1 (0%)   | Green V2 (100%)
```

- **Implementation:** Separate Deployments and Services; switch the production Service selector or ALB target-group routing. Argo Rollouts can automate promotion.
- **Use case:** Critical checkout application requiring rapid traffic rollback.
- **Advantage:** Test V2 before promotion; switch back quickly while V1 remains healthy.
- **Disadvantage:** Extra compute capacity for both versions; shared database changes must remain compatible.

## 5. Canary deployment
Expose a small percentage of production traffic to V2 and increase it only after validation.

<img width="1310" height="668" alt="image" src="https://github.com/user-attachments/assets/4c52c953-8edd-4634-a3e6-363040285596" />


| Stage | V1 traffic | V2 traffic |
|---|---:|---:|
| Initial | 90% | 10% |
| Expansion | 80% | 20% |
| Validation | 50% | 50% |
| Promotion | 0% | 100% |

**Architecture:** ALB → weighted target groups → V1/V2 Pods on EKS. Separate Services identify the versions. Monitor error rate, latency and business metrics using CloudWatch or Prometheus.

- **Implementation:** Argo Rollouts with a supported traffic router, ALB weighted forwarding or Istio.
- **Use case:** Introducing a new payment feature with limited initial exposure.
- **Rollback:** Set V2 weight to zero and V1 to 100% if health thresholds fail.
- **Important:** Traffic weights are not Pod replica percentages; actual short-term traffic distribution may vary.

## 6. A/B testing
An experimentation technique that compares two versions using distinct user cohorts.

<img width="1302" height="671" alt="image" src="https://github.com/user-attachments/assets/6b82281b-999e-410f-94b0-9a79ed3d79c9" />


```text
Group A → routing rule → V1 checkout page
Group B → routing rule → V2 checkout page
                       → Compare conversion rates
```

- **Implementation:** Stable cohort assignment using application logic or cookies, with header-based routing via ALB or Istio where appropriate.
- **Use case:** Determine which checkout design produces more successful purchases.
- **Metrics:** Conversion rate, completed transactions and user engagement; publish custom metrics to CloudWatch if needed.
- **Canary vs A/B:** Canary validates release safety; A/B testing evaluates business outcomes. A/B does not necessarily promote V2.

## 7. Quick comparison

| Strategy | Downtime | Resource overhead | Best suited for |
|---|---|---|---|
| Recreate | Expected | Low | Maintenance windows |
| Rolling Update | Avoidable | Low–medium | Routine releases |
| Blue-Green | Avoidable | High | Fast traffic rollback |
| Canary | Avoidable | Variable | Controlled releases |
| A/B testing | Avoidable | Variable | Business experiments |

**Interview tip:** Kubernetes natively supports only `Recreate` and `RollingUpdate` as Deployment strategy types. Blue-Green, Canary and A/B require additional resources, routing logic or delivery tools.

## 8. Useful Kubernetes commands

```bash
kubectl set image deployment/shop shop=my-image:v2
kubectl rollout status deployment/shop
kubectl rollout history deployment/shop
kubectl get pods -w
kubectl get rs
kubectl rollout undo deployment/shop
```

These commands apply to a native Deployment named `shop` with a container named `shop`. For progressive delivery, use the relevant controller or traffic-routing rollback procedure. Rolling back application code does not automatically reverse database changes.

**Production checklist:** Validate readiness, capacity, monitoring, rollback procedures and database compatibility before releasing V2.

## References
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Argo Rollouts](https://argoproj.github.io/argo-rollouts/)
- [AWS ALB listener rules](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html)
