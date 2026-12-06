# Karpenter in Kubernetes --- Interview Notes

Instagram link https://www.instagram.com/manishcareertalks/?hl=en

Youtube link https://www.youtube.com/@ManishCareerTalks


<img width="661" height="465" alt="image" src="https://github.com/user-attachments/assets/d53a894f-ccd3-4ef5-8e23-b2a12c5ac079" />


## 1. Real-time scenario and working

An application has 3 running Pods. During a traffic spike, HPA increases replicas to 30. Assume the existing nodes have no spare capacity: 20 Pods remain Pending because they cannot be scheduled.

Karpenter is an open-source node autoscaler. It detects unschedulable Pods, evaluates resource requests and scheduling constraints, selects suitable EC2 capacity, and creates NodeClaims. New nodes join EKS; the Kubernetes scheduler places Pods on them. When demand falls, Karpenter can consolidate nodes subject to disruption constraints.

``` text
Traffic spike → Metrics → HPA → More replicas
                                 ↓
                         Unschedulable Pods
                                 ↓
                  Karpenter + NodePool + EC2NodeClass
                                 ↓
                    NodeClaim → EC2 → Ready node
                                 ↓
                    Scheduler → Running Pods
```

Karpenter is not AWS-only: Azure AKS offers Karpenter-based Node Auto Provisioning. Provider support and configuration differ by cloud.

## 2. Karpenter vs Cluster Autoscaler

  -------------------------------------------------------------------------------------------
  Feature                 Cluster Autoscaler (AWS)       Karpenter (AWS)
  ----------------------- ------------------------------ ------------------------------------
  Scaling                 Resizes existing node groups   Provisions EC2 capacity directly

  Instance selection      Preconfigured group options    Flexible families and sizes

  ASG dependency          Yes                            No

  Spot / On-Demand        Both supported                 Both supported

  Optimization            Removes unnecessary nodes      Consolidates and may replace nodes
  -------------------------------------------------------------------------------------------

Karpenter can improve provisioning speed, utilization and cost; actual results depend on workloads and configuration. Both autoscalers can coexist, but overlapping eligibility can cause overprovisioning. Separate workloads with node selectors, labels and taints/tolerations. A common design keeps a small static managed node group for critical services and the Karpenter controller, with Karpenter managing application capacity.

## 3. Setup and configuration

Prerequisites: compatible EKS cluster and Karpenter version, controller IAM permissions, node IAM role and EKS authentication, tagged subnets/security groups, and Helm-installed controller/CRDs. Keep the controller on independent capacity. See [official installation guide](https://karpenter.sh/docs/getting-started/).

**NodePool --- what to provision (`nodepool.yaml`)**

``` yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: application
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values: [amd64]
        - key: karpenter.sh/capacity-type
          operator: In
          values: [spot, on-demand]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: [c, m, r]
  limits:
    cpu: "100"
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
```

**EC2NodeClass --- how and where to provision (`ec2nodeclass.yaml`)**

``` yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiFamily: AL2023
  amiSelectorTerms:
    - alias: al2023@latest
  role: KarpenterNodeRole-my-eks-cluster
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-eks-cluster
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-eks-cluster
```

Replace example role and discovery tags with actual values. Pin a tested AMI version for production. These manifests assume prerequisites are configured; they are not a standalone installation.

## 4. Apply and verify

``` bash
kubectl apply -f ec2nodeclass.yaml
kubectl apply -f nodepool.yaml
kubectl get ec2nodeclasses,nodepools,nodeclaims
kubectl get nodes -w
kubectl get pods -A --field-selector=status.phase=Pending
```

Test by scaling a Deployment with CPU/memory requests beyond available capacity. If nodes do not appear, inspect Pod scheduling events, NodePool/EC2NodeClass readiness, controller logs, IAM, quotas and EC2 capacity.

## 5. Quick interview revision

-   **HPA:** scales Pod replicas based on configured metrics.
-   **Cluster Autoscaler:** scales existing node groups.
-   **Karpenter:** dynamically provisions and optimizes nodes.
-   **NodePool:** scheduling constraints, capacity limits and disruption policy.
-   **EC2NodeClass:** AMI, IAM role, subnets and security groups.
-   **NodeClaim:** automatically created request for individual node capacity.
-   Consolidation respects configured disruption controls; savings and speed are not guaranteed.

Reference: [Karpenter documentation](https://karpenter.sh/docs/)
