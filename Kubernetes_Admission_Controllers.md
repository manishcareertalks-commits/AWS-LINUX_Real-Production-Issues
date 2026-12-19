# Kubernetes Admission Controllers

# Instagram link https://www.instagram.com/manishcareertalks/?hl=en

# Youtube link https://www.youtube.com/@ManishCareerTalks

## Production scenario
Developers deploy applications to Amazon EKS. Enforce non-root execution, prohibit privileged containers, restrict image registries and require resource limits at the API level, even when CI/CD is bypassed.

<img width="671" height="528" alt="image" src="https://github.com/user-attachments/assets/ad4b4457-f634-4294-87ee-9115516c9fc9" />

## Admission workflow
Developer / CI → Kubernetes API server → Authentication → Authorization → Mutating admission → Validating admission → Persist accepted object in etcd. Rejected requests return an error. Workload controllers and the scheduler subsequently create and schedule accepted workloads.

| Type | Purpose | Example |
|---|---|---|
| Mutating | Modify incoming objects | Inject resource defaults |
| Validating | Accept or reject objects | Block privileged containers |

Options include Pod Security Admission, ValidatingAdmissionPolicy, Kyverno and OPA Gatekeeper.

## Hands-on demonstration: Kyverno

### 1. Install using Helm
```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace --wait
kubectl get pods -n kyverno
```
Choose a chart version compatible with your cluster.

### 2. Create security-policy.yaml
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-privileged-containers
spec:
  background: true
  rules:
    - name: check-privileged
      match:
        any:
          - resources:
              kinds:
                - Pod
      validate:
        failureAction: Enforce
        message: Privileged containers are not allowed.
        pattern:
          spec:
            containers:
              - =(securityContext):
                  =(privileged): false
            =(initContainers):
              - =(securityContext):
                  =(privileged): false
            =(ephemeralContainers):
              - =(securityContext):
                  =(privileged): false
```
This example uses the Kyverno ClusterPolicy API with rule-level failureAction. Check compatibility with the installed release.

### 3. Apply the policy
```bash
kubectl apply -f security-policy.yaml
kubectl get clusterpolicy
```
Wait until the policy is ready before testing.

### 4. Create insecure-pod.yaml
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: insecure-app
spec:
  containers:
    - name: nginx
      image: nginx:1.28
      securityContext:
        privileged: true
```

### 5. Test enforcement
```bash
kubectl apply -f insecure-pod.yaml
kubectl get pod insecure-app
```
Expected result: admission webhook denies the request; the Pod is not created. Change `privileged: true` to `privileged: false` and retry to demonstrate compliance with this particular policy. Other cluster policies may still reject the request.

## Production considerations
- Start in Audit mode and review policy reports before enforcing.
- Existing noncompliant workloads are not automatically deleted by validation policies.
- Restrict RBAC permissions to change policies and webhook configurations.
- Configure webhook availability and failure behavior deliberately.
- Test policies against system workloads and define narrowly scoped exceptions.
- Add separate policies for non-root users, trusted registries, signed images and resource limits. Blocking privileged mode alone does not make a container secure.
- Admission is not a substitute for runtime security or vulnerability scanning.

## References
- https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/
- https://kubernetes.io/docs/concepts/security/pod-security-admission/
- https://kyverno.io/docs/

*ManishCareerTalks — DevOps study notes. Commands and expected outputs are illustrative, not tested against a live cluster.*
