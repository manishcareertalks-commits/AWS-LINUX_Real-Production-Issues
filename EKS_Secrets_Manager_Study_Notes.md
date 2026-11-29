# Kubernetes Pods with AWS Secrets Manager
**ManishCareerTalks | DevOps Study Notes**

**Instagram Link**
https://www.instagram.com/manishcareertalks/?hl=en

**Youtube Link**
https://www.youtube.com/@ManishCareerTalks

## 1. Scenario and architecture
A Java application running on Amazon EKS needs RDS database credentials. We will implement secure file-based secret retrieval using IRSA and the Secrets Store CSI Driver with AWS Secrets and Configuration Provider (ASCP).

<img width="665" height="668" alt="image" src="https://github.com/user-attachments/assets/f926ab46-5edb-463d-b572-f3ef6c6ad97e" />


**Flow:** Pod → CSI Driver / AWS provider → STS (assume IAM role using ServiceAccount token) → Secrets Manager → read-only mounted file → application.

- IRSA provides temporary AWS credentials; no static access keys.
- SecretProviderClass defines which secret to retrieve.
- No native Kubernetes Secret is required for file-based mounting.
- Prerequisites: EKS with Linux EC2 workers, IAM OIDC provider, AWS CLI, kubectl, Helm, and connectivity to regional STS and Secrets Manager (NAT or interface VPC endpoints).
- IAM, STS and Secrets Manager are AWS managed services outside the VPC boundary; interface endpoints reside inside the VPC.

## 2. Create the secret and configure IAM
Create `prod/db-credentials` in AWS Secrets Manager in `ap-south-1` using dummy values for practice:
```json
{"username":"dbadmin","password":"DEMO_ONLY"}
```
Create `iam-policy.json` (replace the example account ID; preferably use the exact secret ARN):
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
    "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:prod/db-credentials-*"
  }]
}
```
Create the policy and associate an IAM role with a ServiceAccount using eksctl (which configures the IRSA trust policy). Replace cluster name and account ID:
```bash
aws iam create-policy --policy-name EKSDBSecretsPolicy \
  --policy-document file://iam-policy.json

eksctl utils associate-iam-oidc-provider \
  --cluster my-eks --region ap-south-1 --approve
kubectl create namespace production

eksctl create iamserviceaccount --cluster my-eks \
  --region ap-south-1 --namespace production --name app-sa \
  --role-name eks-secrets-role \
  --attach-policy-arn arn:aws:iam::123456789012:policy/EKSDBSecretsPolicy \
  --approve
```
The resulting ServiceAccount has this configuration (reference only; eksctl creates it):
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: production
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/eks-secrets-role
```
The role trust policy permits `sts:AssumeRoleWithWebIdentity` through the cluster OIDC provider, with audience `sts.amazonaws.com` and subject `system:serviceaccount:production:app-sa`.

## 3. Install CSI driver and configure the secret
```bash
helm repo add aws-secrets-manager \
  https://aws.github.io/secrets-store-csi-driver-provider-aws
helm repo update
helm upgrade --install secrets-provider-aws \
  aws-secrets-manager/secrets-store-csi-driver-provider-aws \
  -n kube-system
```
The AWS provider chart installs the CSI driver as a dependency by default. If already installed, avoid duplicate driver installation.

**secretproviderclass.yaml**
```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: aws-db-secrets
  namespace: production
spec:
  provider: aws
  parameters:
    region: ap-south-1
    usePodIdentity: "false"
    objects: |
      - objectName: "prod/db-credentials"
        objectType: "secretsmanager"
        objectAlias: "db-credentials"
```

## 4. Deploy and verify
**deployment.yaml** (BusyBox is used for a reproducible mount test; replace with the Java application image for real workloads.)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      serviceAccountName: app-sa
      containers:
        - name: app
          image: busybox:1.36
          command: ["sleep", "3600"]
          volumeMounts:
            - name: secrets-store
              mountPath: /mnt/secrets-store
              readOnly: true
      volumes:
        - name: secrets-store
          csi:
            driver: secrets-store.csi.k8s.io
            readOnly: true
            volumeAttributes:
              secretProviderClass: aws-db-secrets
```
```bash
kubectl apply -f secretproviderclass.yaml
kubectl apply -f deployment.yaml
kubectl rollout status deployment/java-app -n production
kubectl exec -n production deploy/java-app -- \
  ls -l /mnt/secrets-store
```
Expected filename: `db-credentials`. The application must read and parse the JSON file; mounting alone does not configure Spring Boot.

## 5. Production and troubleshooting
- `FailedMount`: run `kubectl describe pod -n production <pod-name>`; check CSI/provider pods, region, secret name, IAM trust and permissions, and network connectivity.
- Customer-managed KMS key: grant `kms:Decrypt` on the specific key and ensure its key policy permits access.
- Enable CSI rotation if required using the AWS chart values `secrets-store-csi-driver.enableSecretRotation=true` and `secrets-store-csi-driver.rotationPollInterval=2m`. The application must reload changed credentials and refresh database connections.
- Never print real secrets in logs or terminals. Restrict pod exec access and use least-privilege IAM.
- CloudTrail audits AWS API calls; CloudWatch can collect operational logs and metrics when configured.

**References:** [AWS EKS secret management](https://docs.aws.amazon.com/eks/latest/userguide/manage-secrets.html) | [AWS CSI provider](https://github.com/aws/secrets-store-csi-driver-provider-aws)

*Practice example; not executed against a live cluster. Replace placeholders before deployment.*
