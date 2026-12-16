# CI/CD Pipeline Optimization
### Study & interview revision notes | ManishCareerTalks

Instagram link https://www.instagram.com/manishcareertalks/?hl=en

Youtube link https://www.youtube.com/@ManishCareerTalks

<img width="672" height="623" alt="image" src="https://github.com/user-attachments/assets/c683101d-234b-4971-b464-7b160e7bcf80" />


## 1. Production scenario
A Jenkins pipeline takes 30 minutes to build, validate and deploy an application to AWS EKS. The goal is to reduce execution time without bypassing tests, quality gates or security scans.

Start by measuring stage durations, agent queue time, CPU/memory utilization, cache hit rates and deployment readiness time. Identify the critical path before optimizing.

## 2. Before vs. after optimization  ( Below time duration  is just taken for an example )

| Stage | Before | After |
|---|---:|---:|
| Git checkout | 1 min | 1 min |
| Unit tests | 5 min | 4 min (parallel) |
| SonarQube + quality gate | 5 min | 4 min (parallel) |
| Docker image build | 8 min | 3 min |
| Trivy image scan | 4 min | 2 min |
| Push to AWS ECR | 3 min | 2 min |
| Helm deployment to EKS | 4 min | 3 min |
| **Total elapsed time** | **30 min** | **15 min** |

The parallel branches contribute 4 minutes, not 8, to elapsed time. These timings are illustrative, not measured production benchmarks.

```mermaid
flowchart TD
 A[Git checkout] --> B[Unit tests]
 A --> C[SonarQube + quality gate]
 B --> D{Both passed?}
 C --> D
 D -->|Yes| E[Docker build with cache]
 D -->|No| X[Fail pipeline]
 E --> F[Trivy image scan]
 F -->|Pass| G[Push to ECR]
 F -->|Fail| X
 G --> H[Helm deployment to EKS]
```

## 3. Five optimization techniques

### Parallel execution
Run independent tasks concurrently using Jenkins parallel stages and sufficient agent capacity. Both unit tests and the SonarQube quality gate must pass before building the Docker image. If SonarQube requires test-generated coverage or compiled artifacts, preserve those dependencies rather than blindly parallelizing.

### Dependency caching
Reuse Maven (`~/.m2/repository`), Gradle (`~/.gradle/caches`) or npm (`~/.npm`) caches. Use lockfiles and appropriate cache keys; isolate untrusted builds and invalidate caches when dependencies change. Ephemeral agents need persistent or remote caches.

### Docker layer caching
Copy dependency manifests before frequently changing application source files. Use BuildKit and a trusted remote cache when agents are ephemeral.

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

Illustrative frontend Dockerfile; adapt the output directory and base images to the application. Pin approved image versions or digests in production and use a `.dockerignore` file.

### Multi-stage Docker builds
Separate build and runtime environments. Copy only runtime artifacts into the final image. Smaller images can reduce ECR upload and Kubernetes pull times, and reduce attack surface.

### Security scanning and infrastructure
Persist the Trivy database cache while allowing required updates. Scan the newly built image and enforce the approved vulnerability policy before publishing.

```bash
trivy image --exit-code 1 --severity HIGH,CRITICAL myapp:${BUILD_NUMBER}
```

Right-size Jenkins agents, reduce queue contention and tune Kubernetes readiness probes and rolling-update settings based on measured application behavior. Do not weaken readiness or security checks to save time.

## 4. Jenkins implementation pattern

```groovy
stage('Quality Checks') {
    parallel {
        stage('Unit Tests') {
            steps { sh 'npm ci && npm test' }
        }
        stage('SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner'
                }
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }
}
```

This is a Jenkins declarative pipeline fragment, not a complete Jenkinsfile. Configure the scanner, SonarQube webhook, credentials and isolated workspaces as required. This example assumes analysis does not require unit-test output. Subsequent stages must build, scan, push and deploy in that order.

## 5. Interview revision

**Q: Can Docker build and Trivy image scanning run in parallel?**  
No. Trivy must have access to the completed image it is scanning.

**Q: How do you ensure quality is not compromised?**  
Keep mandatory test, quality and security gates. Fail the pipeline if any required check fails.

**Q: How do you measure improvement?**  
Compare representative builds using median and p95 duration, cache hit rate, failure rate and deployment success rate. Include cold-cache and warm-cache runs.

**Result:** (30 − 15) / 30 × 100 = **50% reduction in execution time** in this example.

**Key takeaway:** Optimize the critical path, eliminate redundant work and parallelize independent tasks — never bypass mandatory controls.
