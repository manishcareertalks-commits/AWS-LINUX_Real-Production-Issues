# Kubernetes Troubleshooting: ImagePullBackOff vs CrashLoopBackOff
**ManishCareerTalks | Production troubleshooting & interview notes**

Instagram link https://www.instagram.com/manishcareertalks/?hl=en

Youtube link https://www.youtube.com/@ManishCareerTalks


## 1. Quick comparison

| Parameter | ImagePullBackOff | CrashLoopBackOff |
|---|---|---|
| Failure stage | Image retrieval | Container execution/restart |
| Container | Cannot start because image pull fails | Repeatedly terminates or is killed |
| Retry | Image pull with backoff | Container restart with backoff |
| First check | Pod events | Previous logs and termination details |
| Common causes | Wrong tag, permissions, registry/network | Configuration, dependencies, memory, probes |

Both are container waiting reasons, not formal Pod phases. Backoff means Kubernetes delays subsequent attempts after repeated failures.

## 2. ImagePullBackOff

### Production scenario: AWS EKS + ECR
A Java Deployment references `123456789012.dkr.ecr.ap-south-1.amazonaws.com/java-app:v1`, but the tag does not exist in ECR. The kubelet attempts to pull the image through the container runtime. The pull fails (`ErrImagePull`), and repeated attempts lead to `ImagePullBackOff`.

<img width="1181" height="666" alt="image" src="https://github.com/user-attachments/assets/a1415ddd-ab72-44bb-a444-7d7be8967fd5" />


### Step-by-step investigation

```bash
kubectl get pods -n production -o wide
kubectl describe pod <pod-name> -n production
kubectl get events -n production --sort-by=.lastTimestamp
kubectl get pod <pod-name> -n production -o jsonpath='{.spec.containers[*].image}'
```

Illustrative terminal output:

```text
NAME             READY   STATUS             RESTARTS
java-app-abc     0/1     ImagePullBackOff   0

Events:
Warning  Failed   Failed to pull image: manifest not found
Warning  BackOff  Back-off pulling image
```

Check the exact failing container, including init containers, in `kubectl describe pod`.

### Root causes and fixes

| Error or symptom | Investigation / fix |
|---|---|
| Manifest unknown / not found | Verify repository, account, region, image name and tag/digest. Confirm CI pushed the image. |
| Unauthorized / access denied | Verify registry authentication and pull permissions. For EKS managed/self-managed EC2 nodes, check node IAM role; for Fargate, check Pod execution role. |
| FailedToRetrieveImagePullSecret | Verify secret exists in the same namespace, is correctly referenced and has valid registry credentials. |
| Timeout / DNS failure | Check node DNS, routes, NAT, firewall, proxy, security groups and registry endpoints. |
| TLS / certificate error | Verify registry certificate chain, trusted CA and node clock. Do not disable TLS verification. |
| Too many requests / 429 | Check registry rate limits; use authenticated pulls or an approved mirror/cache. |
| No matching manifest | Verify image supports node architecture (amd64/arm64) and OS. |
| Disk space / unpack failure | Check node disk space, inodes and container runtime health. |

### AWS ECR-specific checks

```bash
aws ecr describe-images --repository-name java-app \
  --image-ids imageTag=v1 --region ap-south-1
aws ecr list-images --repository-name java-app --region ap-south-1
```

These commands require AWS CLI credentials; success from your laptop does not prove the node has pull access. Check `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` and `ecr:BatchCheckLayerAvailability` on the appropriate execution identity. Cross-account pulls also require appropriate repository access. For private networking, verify ECR API/DKR interface endpoints and S3 connectivity (or a working NAT route), DNS and endpoint policies. IRSA/EKS Pod Identity is generally not the identity used for the kubelet's initial ECR image pull.

### Apply the fix and verify
Assuming `v2` exists and is the approved release:

```bash
kubectl set image deployment/java-app \
  java-app=123456789012.dkr.ecr.ap-south-1.amazonaws.com/java-app:v2 \
  -n production
kubectl rollout status deployment/java-app -n production
kubectl get pods -n production
```

Update the Helm values or GitOps source of truth as well; prefer the normal release pipeline in production. Use immutable tags or digests. Deleting a Pod alone does not fix an incorrect image reference.

## 3. CrashLoopBackOff

### Production scenario: Java application cannot connect to PostgreSQL
The image is available and the container starts, but the Java process exits when its connection to `db-service:5432` fails. Kubernetes restarts the container according to its restart policy. Repeated termination causes restart backoff.


<img width="1199" height="674" alt="image" src="https://github.com/user-attachments/assets/86481c1b-274a-4ea8-b136-aba1879eea15" />

### Step-by-step investigation

```bash
kubectl get pods -n production -o wide
kubectl describe pod <pod-name> -n production
kubectl logs <pod-name> -n production --previous
kubectl logs <pod-name> -n production --tail=100
# For a multi-container Pod:
kubectl logs <pod-name> -c java-app -n production --previous
```

Illustrative terminal output:

```text
NAME          READY   STATUS             RESTARTS
java-app-xyz  0/1     CrashLoopBackOff   5

Last State: Terminated
Reason:     Error
Exit Code:  1

ERROR Failed to connect to database
java.sql.SQLException: Connection refused (db-service:5432)
```

`--previous` retrieves logs from the previous terminated container instance, if available. Inspect the last state, exit code, restart count, events and probe failures. Check init containers and sidecars separately where applicable.

### Root causes and fixes

| Cause | Investigation / fix |
|---|---|
| Application startup exception | Read stack trace; fix code or roll back a faulty release. |
| Incorrect env vars / configuration | Verify Deployment, ConfigMap, Secret references and mounted files. Avoid exposing secret values. |
| Database or external API unavailable | Verify DNS, service endpoints, ports, credentials, network policies and dependency health. |
| OOMKilled | Check memory limits, usage and application heap; fix leaks or right-size memory. |
| Liveness/startup probe failure | Check path, port, timeout, thresholds and startup duration. Configure startup probe for slow applications. |
| Wrong command/args | Verify ENTRYPOINT, CMD, executable path and permissions. |
| Volume/file permission errors | Check mounts, securityContext, ownership and read-only filesystem settings. |
| Process exits normally | Ensure long-running workloads stay in foreground; use a Job for finite tasks. |
| Node/runtime problems | Inspect node conditions and events; escalate runtime or infrastructure failures. |

Readiness probe failures remove a Pod from ready service endpoints but do not themselves restart the container. Missing mandatory Secret/ConfigMap references may instead produce `CreateContainerConfigError` before startup.

### Database troubleshooting

```bash
kubectl get svc db-service -n production
kubectl get endpointslices -n production \
  -l kubernetes.io/service-name=db-service
kubectl get networkpolicy -n production
# From an approved debug Pod with the necessary tools:
nslookup db-service.production.svc.cluster.local
nc -vz db-service.production.svc.cluster.local 5432
```

Use a debug environment with equivalent network access to the application. Connection refused may indicate no listener, wrong port or unhealthy backend; timeout may indicate network filtering or routing. Successful TCP connectivity does not prove database authentication works. Check DB logs, credentials and TLS configuration separately.

### Memory, probes and exit codes

```bash
kubectl top pod <pod-name> -n production --containers
kubectl describe node <node-name>
kubectl get deployment java-app -n production -o yaml
```

`kubectl top` requires Metrics Server and may not capture a short-lived container's peak; check historical monitoring too.

| Exit code / reason | Meaning |
|---|---|
| 0 | Successful exit; may still restart under Always policy |
| 1 | General application error |
| 126 / 127 | Common shell codes: cannot execute / command not found |
| 137 | SIGKILL; check whether reason is OOMKilled |
| 139 | Commonly SIGSEGV |
| 143 | SIGTERM; investigate shutdown context |

Exit codes are clues, not definitive diagnoses. CPU throttling can indirectly contribute to probe failures but does not itself cause OOMKilled.

### Apply the fix and verify
Correct the application configuration or dependency through the approved release process. If configuration is injected as environment variables, recreate the affected Pods to load the new values. For a Deployment, if appropriate:

```bash
kubectl rollout restart deployment/java-app -n production
kubectl rollout status deployment/java-app -n production
kubectl get pods -n production -w
```

If a recent Deployment revision caused the issue, consider an approved rollback (`kubectl rollout undo deployment/java-app -n production`); this does not necessarily revert external configuration or database changes. Confirm readiness, stable restart counts, application logs and actual service health.

## 4. Production checklist & interview takeaway

- Identify the affected namespace, workload, container and recent changes.
- Capture events and previous logs before restarting or deleting Pods.
- ImagePullBackOff: investigate image reference, registry, authentication and node-to-registry connectivity.
- CrashLoopBackOff: investigate exit reason, application logs, configuration, dependencies, resources and probes.
- Fix the underlying cause through CI/CD, Helm or GitOps; verify rollout and monitor for recurrence.
- Prevent recurrence with image validation, least-privilege IAM, immutable image references, startup tests, appropriate probes, resource sizing and alerts.

**Interview answer:** ImagePullBackOff occurs when Kubernetes cannot retrieve a required container image. CrashLoopBackOff occurs when a container repeatedly terminates and Kubernetes backs off restarting it. For the former, start with `kubectl describe pod` and events; for the latter, use `kubectl logs --previous` and inspect termination details.

References: [Kubernetes images](https://kubernetes.io/docs/concepts/containers/images/) · [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) · [Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) · [ECR on EKS](https://docs.aws.amazon.com/AmazonECR/latest/userguide/ECR_on_EKS.html)

*All terminal outputs and AWS identifiers are illustrative, not captured from a live production cluster. Replace placeholders and namespace with your environment's values.*
