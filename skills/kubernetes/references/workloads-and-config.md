# Workloads and Configuration

## Deployment essentials

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: web
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      serviceAccountName: web
      terminationGracePeriodSeconds: 30
      containers:
        - name: web
          image: registry.example.com/web:1.4.0
          ports:
            - containerPort: 8080
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits:   { cpu: 500m, memory: 256Mi }
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /healthz, port: 8080 }
            initialDelaySeconds: 15
            periodSeconds: 20
          startupProbe:
            httpGet: { path: /healthz, port: 8080 }
            failureThreshold: 30
            periodSeconds: 2
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "sleep 5"] }
```

- `maxUnavailable: 0` + `maxSurge: 1` gives zero-downtime rolling updates if readiness probes are correct.
- `startupProbe` protects slow-starting apps from liveness restarts.
- Keep `terminationGracePeriodSeconds` ≥ app shutdown time; pair `preStop` sleep with load balancer deregistration delay.

## StatefulSet and Jobs

- **StatefulSet**: stable network IDs (`<pod>.<svc>` via a headless Service with `clusterIP: None`), ordered rollout, `volumeClaimTemplates` for per-pod PVCs. Scale-down does not delete PVCs by default.
- **DaemonSet**: one pod per eligible node (tolerations for node taints); used for CNI, CSI, log/metrics agents.
- **Job**: `completions`, `parallelism`, `backoffLimit`, `activeDeadlineSeconds`; `restartPolicy: Never` or `OnFailure`.
- **CronJob**: `schedule` (cron, cluster timezone unless `timeZone` set), `concurrencyPolicy: Forbid|Replace|Allow`, `startingDeadlineSeconds`, `successfulJobsHistoryLimit`.

## ConfigMaps and Secrets

```yaml
envFrom:
  - configMapRef: { name: web-config }
  - secretRef: { name: web-secrets }
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef: { name: web-secrets, key: db-password }
```

- ConfigMap/Secret updates do **not** restart pods using env vars; volume-mounted updates propagate eventually (unless `subPath`). Use checksum annotations on the pod template or `kubectl rollout restart` (via GitOps) to trigger rollout.
- `immutable: true` prevents accidental updates and reduces API server load.
- Kubernetes Secrets are only base64-encoded — enable encryption at rest and RBAC restrictions; prefer external secret stores.
- Keep Secrets out of Git or use Sealed Secrets/SOPS/External Secrets.

## Resource sizing and autoscaling

- Requests determine scheduling and HPA utilization; limits determine throttling/OOM. CPU limits cause throttling — some teams set CPU requests only and memory requests+limits.
- QoS: **Guaranteed** (requests == limits for all), **Burstable**, **BestEffort** (no requests/limits; first to evict).
- HPA:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: web }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: web }
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 70 }
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

- HPA needs metrics-server (or custom/external metrics adapter) and resource requests on containers. Avoid also managing `replicas` from GitOps/IaC if HPA owns it.
- **PodDisruptionBudget**:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: web }
spec:
  minAvailable: 2
  selector:
    matchLabels: { app: web }
```

- Cluster autoscaling (Karpenter/Cluster Autoscaler) reacts to unschedulable pods; ensure PDBs don't block drains entirely.

## Namespaces and quotas

- `ResourceQuota` caps aggregate requests/limits and object counts per namespace; `LimitRange` sets defaults/max per pod/container. Pods without requests get defaults or fail admission if quota requires requests.
- Use dedicated namespaces per app/team with NetworkPolicies and RBAC for isolation.

## Graceful shutdown checklist

1. App handles `SIGTERM` and stops accepting new work.
2. Readiness fails quickly (or preStop sleep) so endpoints remove the pod before shutdown.
3. In-flight requests complete within `terminationGracePeriodSeconds`.
4. Long-lived connections (WebSockets, queue consumers) drain and checkpoint.
