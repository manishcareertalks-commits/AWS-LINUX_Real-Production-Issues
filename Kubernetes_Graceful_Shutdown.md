# Kubernetes Graceful Shutdown

Instagram link https://www.instagram.com/manishcareertalks/?hl=en

Youtube link https://www.youtube.com/@ManishCareerTalks

## 1. Production scenario
An application runs with three replicas. During a rolling deployment or scale-down, one Pod is terminated while users have active requests. Graceful shutdown allows in-flight requests to finish before the container exits.

<img width="675" height="668" alt="image" src="https://github.com/user-attachments/assets/6b2b8222-2f6e-4567-a17d-55fde65ac9d7" />


## 2. Termination lifecycle
1. Kubernetes marks the Pod for deletion and starts the termination grace period. EndpointSlice updates mark the terminating endpoint as not ready; traffic routing updates happen concurrently with container shutdown.
2. The kubelet executes the `preStop` hook, if configured. A short delay can allow routing changes to propagate while the application continues serving requests.
3. After the hook finishes, the container runtime normally sends SIGTERM to the main process. The application must handle this signal, stop accepting new work, finish in-flight requests and release resources.
4. If the process exits within the grace period, termination completes safely. Otherwise, remaining processes are forcibly stopped with SIGKILL.

## 3. Example Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: java-app
  template:
    metadata:
      labels:
        app: java-app
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: java-app
          image: java-app:v1
          ports:
            - containerPort: 8080
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 10"]
```
The example assumes the image contains a shell and sleep command. Replace the image with your own application image.

### Spring Boot application.properties
```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=40s
```
Ensure the Java process receives SIGTERM (for example, use an exec-form container entrypoint).

## 4. Example shutdown timeline
| Time | Event |
|---|---|
| 0s | Termination begins; endpoint update and preStop start |
| 0–10s | Illustrative routing propagation delay |
| ~10s | SIGTERM delivered; application drains requests |
| Before 60s | Application should exit safely |
| ~60s | Remaining processes may be forcibly killed |

The default Kubernetes termination grace period is 30 seconds. The preStop hook consumes part of that budget. A 60-second period with a 10-second hook leaves approximately 50 seconds for shutdown. Spring's timeout is per shutdown phase, not necessarily the total shutdown duration.

## 5. Verification
```bash
kubectl get pods -l app=java-app -w
kubectl get endpointslices -l kubernetes.io/service-name=java-app -w
kubectl logs -f <pod-name>
kubectl delete pod <pod-name>
```
Run these in separate terminals in a test environment with a matching Service and continuous test traffic. Observe endpoint changes, shutdown logs and request success rates.

## 6. Production best practices
- Tune the grace period and preStop delay using measured request duration and routing propagation times.
- Align ingress and external load balancer connection draining with Pod shutdown.
- Use readiness probes and appropriate rolling-update settings to maintain available replicas.
- Store session state externally (e.g. Redis) or use stateless authentication; graceful shutdown alone does not preserve in-memory sessions.
- Use idempotency for payment retries and other sensitive operations.
- Graceful shutdown reduces request failures during planned termination; it cannot guarantee zero failures during crashes, forced deletion or node loss.

## References
- https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination
- https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/
- https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html

*ManishCareerTalks | Kubernetes production notes*
