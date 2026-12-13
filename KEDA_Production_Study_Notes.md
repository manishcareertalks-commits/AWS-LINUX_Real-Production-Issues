# KEDA in Kubernetes — Production Study Notes

*ManishCareerTalks | DevOps & Kubernetes Interview Preparation*

## 1. KEDA and the production scenario

KEDA (Kubernetes Event-Driven Autoscaling) scales Kubernetes workloads using external events such as Amazon SQS queue depth, Kafka consumer lag, RabbitMQ messages and Prometheus metrics.

<img width="669" height="669" alt="image" src="https://github.com/user-attachments/assets/5bef7c15-1c20-451f-886c-98c664d1d564" />


### E-commerce flash sale on Amazon EKS

An order API receives customer requests and publishes order messages to Amazon SQS. A separate order-processing Deployment consumes these messages asynchronously. During a flash sale, the backlog grows rapidly, even if worker CPU utilization remains low (for example, when workers wait for external APIs).

A CPU-based HPA may not respond adequately to this backlog. KEDA makes queue depth available as an external scaling metric.

```text
Customers → E-commerce website
                ↓
Route 53 (DNS) → CloudFront (with AWS WAF)
                ↓
               ALB
                ↓
       EKS: Order API Deployment
                ↓ Publish messages
           Amazon SQS ───────────→ Dead-letter queue
                ↑                         (failed messages)
                │ Poll / delete after success
       EKS: Order Processor Deployment → Database
                ↑ Scale replicas
               HPA
                ↑ External metrics
       KEDA metrics API server
                ↑ Queue metrics
           Amazon SQS

ScaledObject → KEDA operator → Manages HPA / activation
```

Route 53 resolves the hostname; it is not an inline HTTP proxy. SQS is an AWS managed service outside the EKS cluster. The order API and consumer are separate deployments; scaling consumers to zero must not stop the website.

## 2. How KEDA works

- **KEDA operator:** reconciles ScaledObjects, manages the HPA and handles activation from zero and deactivation to zero.
- **KEDA metrics API server:** exposes external metrics to Kubernetes HPA.
- **ScaledObject:** defines the target workload, trigger, replica limits and scaling settings.
- **TriggerAuthentication:** defines how KEDA authenticates to the event source.
- **HPA:** adjusts active replicas based on external metrics.

### Example scaling behavior

Assume a target of 100 messages per replica, minimum 0 and maximum 20 replicas.

| Approximate queue depth | Desired replicas (illustrative) |
|---:|---:|
| 0 | 0 after cooldown |
| 200 | 2 |
| 1,000 | 10 |
| 10,000 | 20 (maximum cap) |

Approximate desired replicas = ceiling(queue depth / target queue length), bounded by configured limits. Actual scaling is subject to activation, HPA policies, metric timing and available cluster capacity. Queue depth is not the same as orders per minute. By default, the SQS scaler includes visible and in-flight messages.

| Feature | Traditional CPU-based HPA | KEDA |
|---|---|---|
| Scaling signal | CPU / memory | Events and external metrics |
| Queue-based scaling | Requires external metrics integration | Built-in SQS scaler |
| Scale to zero | Not typical | Supported when configured |
| Scaling controller | HPA | KEDA + HPA |

KEDA scales workloads, not EC2 nodes. Use Karpenter or Cluster Autoscaler when additional node capacity is needed.

## 3. Installation and manifests

### Install KEDA using Helm

```bash
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
helm upgrade --install keda kedacore/keda \
  --namespace keda --create-namespace
kubectl get pods -n keda
kubectl create namespace orders
```

For production, pin a tested chart version. Helm installs the operator, metrics API server, CRDs and required RBAC. Assume the `order-processor` Deployment already exists in the `orders` namespace.

### AWS authentication (IRSA example)

<img width="673" height="664" alt="image" src="https://github.com/user-attachments/assets/20f0820f-e263-492f-8543-a43da33d3817" />


Configure the EKS OIDC provider and an IAM role trusted by the KEDA operator service account. Configure that service account with the role ARN using the Helm chart's supported settings. Grant the role `sqs:GetQueueAttributes` on the target queue. The consumer needs its own IAM permissions for receiving and deleting messages (and changing visibility if required).

`trigger-auth.yaml`:

```yaml
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: aws-credentials
  namespace: orders
spec:
  podIdentity:
    provider: aws
    identityOwner: keda
```

`scaledobject-sqs.yaml`:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: order-consumer-scaler
  namespace: orders
spec:
  scaleTargetRef:
    name: order-processor
  minReplicaCount: 0
  maxReplicaCount: 20
  pollingInterval: 30
  cooldownPeriod: 300
  triggers:
    - type: aws-sqs-queue
      authenticationRef:
        name: aws-credentials
      metadata:
        queueURL: https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue
        queueLength: "100"
        awsRegion: ap-south-1
```

Replace the example account ID and queue URL. The ScaledObject and TriggerAuthentication must be in the workload namespace. The cooldown controls scaling to zero, not all HPA scale-down operations. Polling is particularly relevant when replicas are zero; HPA also queries metrics while replicas are active.

## 4. Validation, troubleshooting and interview revision

```bash
kubectl apply -f trigger-auth.yaml
kubectl apply -f scaledobject-sqs.yaml
kubectl get scaledobject,hpa -n orders
kubectl get pods -n orders -w
kubectl describe scaledobject order-consumer-scaler -n orders
kubectl logs -n keda deployment/keda-operator
```

In a test environment, publish sample messages and observe the queue backlog, HPA metrics and replica counts. After processing completes, verify scale-down following the configured cooldown.

| Problem | What to check |
|---|---|
| Pods do not scale | ScaledObject Ready/Active status, queue URL, IAM permissions, operator logs |
| HPA metrics unknown | KEDA metrics API server, APIService availability, authentication |
| New pods remain Pending | Node capacity, resource requests, scheduling constraints |
| Queue never drains | Consumer errors, processing throughput, replica cap, downstream bottlenecks |
| Duplicate orders | Idempotent processing, visibility timeout, delete only after success |

### Production best practices

- Monitor queue depth, oldest message age, processing errors and replica counts.
- Configure retries, visibility timeout and a dead-letter queue.
- Tune queueLength and replica limits using load tests and downstream capacity.
- Use least-privilege IAM and avoid static AWS credentials.
- Ensure graceful worker shutdown; keep minimum replicas above zero if cold-start latency is unacceptable.
- Avoid a second HPA managing the same deployment.

**Interview takeaway:** KEDA enables event-driven scaling by monitoring an external event source and integrating with HPA. For an SQS-based order-processing workload, it scales consumers according to backlog rather than relying solely on CPU utilization, and can scale to zero when idle.

### Official references

- https://keda.sh/docs/
- https://keda.sh/docs/latest/scalers/aws-sqs/
- https://keda.sh/docs/latest/authentication-providers/aws/
- https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
