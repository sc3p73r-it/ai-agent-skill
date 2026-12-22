# Troubleshooting

## Systematic flow

1. **Scope**: one pod, one deployment, one node, or cluster-wide? Check `kubectl get pods -A -o wide | grep -v Running` and recent events.
2. **Status**: `kubectl describe pod` (Events at the bottom) and container `state`/`lastState` (`reason`, `exitCode`, `message`).
3. **Logs**: current and `--previous`; add `--all-containers` for sidecars/init containers.
4. **Config**: ConfigMap/Secret names and keys, ServiceAccount, RBAC, resource requests/limits, probes.
5. **Network**: Service selectors/ports, endpointslices, NetworkPolicies, DNS, Ingress/controller logs.
6. **Node**: conditions (`MemoryPressure`, `DiskPressure`, `PIDPressure`, `Ready`), kubelet/CNI pods.
7. **Change history**: recent deploys, config changes, node rolls, cluster upgrades, cert expiry.

## Pod status matrix

| Status / event | Likely cause | What to check / do |
| --- | --- | --- |
| `Pending` — `0/N nodes are available: Insufficient cpu/memory` | Requests exceed schedulable capacity | Lower requests, add nodes, check quotas and existing usage (`kubectl top nodes`) |
| `Pending` — `node(s) had untolerated taint` | Taints on all candidate nodes | Add toleration or schedule on an untainted pool |
| `Pending` — `node affinity/selector` mismatch | Labels don't match any node | Check `nodeSelector`/affinity vs node labels |
| `Pending` — `pod has unbound immediate PersistentVolumeClaims` | PVC pending (no provisioner/default StorageClass, zone mismatch) | `kubectl describe pvc`; install CSI/default StorageClass; match AZ |
| `Pending` — `exceeded quota` | ResourceQuota in namespace | Check `kubectl describe resourcequota -n <ns>` |
| `ImagePullBackOff` / `ErrImagePull` | Bad image/tag, missing registry creds (`imagePullSecrets`), rate limit, network | Verify image exists and arch matches; check pull secret; describe pod events |
| `CreateContainerConfigError` | Missing Secret/ConfigMap key | Create the object or fix key/name/namespace |
| `CreateContainerError` / `RunContainerError` | Bad command, volume mount, security context | Describe pod; verify command/args, mounts, fsGroup/runAs |
| `CrashLoopBackOff` | App exits/crashes repeatedly | `kubectl logs --previous`; exit code 137 = SIGKILL/OOM, 1 = app error, 127 = command not found; check `lastState` |
| `OOMKilled` (exit 137) | Memory limit too low or leak | Raise memory limit/request, profile heap; check `kubectl describe` memory usage |
| `Evicted` | Node memory/disk pressure | Node conditions, `df`, kubelet eviction; lower pod density or increase node size |
| `Completed` | Job pod finished | Expected for Jobs; unexpected for long-running services (check command) |
| `Terminating` stuck | Finalizers, node unreachable, grace period | `kubectl get pod -o yaml` finalizers; check node; avoid force delete unless necessary |
| `Error` / `ContainerStatusUnknown` | Previous container failed and node/container gone | Logs may be unavailable; check node events and previous logs |
| `Running` but not Ready | Readiness probe failing | Test probe endpoint inside container; check probe port/path/timeout/dependencies |
| Pod restarts but looks fine | Liveness probe too aggressive or app slow | Check probe config, startupProbe, dependency latency, resource throttling |

## Services and ingress

| Symptom | Check |
| --- | --- |
| Connection refused/timeout to Service | Endpoints empty? `kubectl get endpointslices -l kubernetes.io/service-name=<svc>`; selector vs pod labels; targetPort vs containerPort |
| Works via port-forward but not Service | Service/Ingress path; NetworkPolicy; targetPort; readiness |
| Ingress 404 | Host/path mismatch, wrong `ingressClassName`, controller not watching namespace |
| Ingress 502/503 | Backend not Ready, port mismatch, controller can't reach pods (network policy, security groups) |
| DNS failures | CoreDNS pods, `resolv.conf`, search domains, NetworkPolicy blocking UDP/TCP 53 to kube-dns |
| Intermittent timeouts | One bad endpoint/zone, readiness flapping, LB deregistration delay vs app shutdown, ndots/Conntrack |

## HPA and scheduling

- HPA shows `<unknown>`: metrics-server missing/unhealthy, or container missing CPU/memory requests. Check `kubectl describe hpa`.
- HPA not scaling up: maxReplicas reached, metrics not crossing threshold, stabilization window on scale-down only, or HPA and GitOps/IaC fighting over replicas.
- Pods pending with enough cluster CPU: check allocatable vs requests, taints, affinity, PVC topology, max pods per node (ENI/IP limits on EKS), scheduler events.

## Node problems

```bash
kubectl describe node <node>       # Conditions, Allocatable, Non-terminating pods
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
kubectl get events -A --field-selector involvedObject.name=<node>
kubectl top node <node>
```

- `NotReady`: kubelet down, CNI not ready, disk/memory pressure, instance/network issue.
- `DiskPressure`: image/log garbage collection thresholds; check container logs and image cache.
- Don't `kubectl delete node` to fix; investigate kubelet/instance first.

## Ephemeral debugging

```bash
kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container>
kubectl debug node/<node> -it --image=busybox:1.36
kubectl run tmp --rm -it --restart=Never --image=nicolaka/netshoot -- sh
```

Ephemeral containers share the pod network namespace, so `curl`/`dig`/`tcpdump` can test connectivity; they don't see the target container's filesystem unless `--target` (process namespace sharing) and privileges allow.
