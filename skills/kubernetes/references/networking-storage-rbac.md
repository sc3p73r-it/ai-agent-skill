# Networking, Storage, and RBAC

## Services and endpoints

| Type | Behavior |
| --- | --- |
| `ClusterIP` (default) | Internal virtual IP; DNS `<svc>.<ns>.svc.cluster.local` |
| `Headless` (`clusterIP: None`) | DNS returns pod IPs directly; used by StatefulSets and clients needing pod discovery |
| `NodePort` | Exposes on each node's IP at a static port |
| `LoadBalancer` | Cloud LB (in EKS via AWS Load Balancer Controller → NLB); `externalTrafficPolicy: Local` preserves client IP |
| `ExternalName` | CNAME alias to an external DNS name |

- Selector must match pod labels exactly; `kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>` shows ready endpoints. **Empty endpoints = label/port mismatch or pods not Ready.**
- `targetPort` (container) vs `port` (service) confusion is a common source of connection errors.
- Session affinity (`sessionAffinity: ClientIP`), `publishNotReadyAddresses` (rarely; e.g. StatefulSet peer discovery) are available when needed.

## Ingress and Gateway API

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing   # AWS Load Balancer Controller example
spec:
  ingressClassName: alb
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port: { number: 80 }
  tls:
    - hosts: [app.example.com]
      secretName: app-tls
```

- Ingress needs a controller (AWS Load Balancer Controller, ingress-nginx, etc.) and an `ingressClassName`. Without a controller the Ingress object exists but nothing routes.
- TLS: terminate at the LB/controller using ACM or a Kubernetes TLS Secret; check certificate expiry and hostname match.
- **Gateway API** (`GatewayClass`, `Gateway`, `HTTPRoute`) is the newer, more expressive successor — check whether your controller supports it.
- For L4 TCP/UDP use Service type LoadBalancer or Gateway API TCPRoute (controller-dependent).

## NetworkPolicy

- Default-allow unless a policy selects the pod; once selected, only allowed traffic is permitted.
- Policies are additive (union of allows). Require a CNI that enforces them (Calico/Cilium; on EKS, VPC CNI network policies must be enabled).
- Typical baseline: default-deny ingress/egress per namespace, allow DNS egress to kube-dns, allow app-specific flows.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: web-allow-ingress, namespace: web }
spec:
  podSelector: { matchLabels: { app: web } }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: { matchLabels: { app: gateway } }
      ports:
        - { protocol: TCP, port: 8080 }
```

## DNS

- CoreDNS runs in `kube-system`; check `kubectl get pods -n kube-system -l k8s-app=kube-dns`.
- FQDN form `<svc>.<ns>.svc.cluster.local`; same-namespace short names work, cross-namespace need at least `<svc>.<ns>`.
- Debug from a pod with `nslookup`/`dig`/`getent hosts` (install `nicolaka/netshoot` temporarily).
- `ndots:5` in `/etc/resolv.conf` can cause slow external lookups (multiple search domains tried first); use FQDN with trailing dot for external names in high-QPS paths.
- Headless services without ready pods resolve to nothing.

## Storage

- **StorageClass** defines the provisioner (e.g. `ebs.csi.aws.com`, `pd.csi.storage.gke.io`) and parameters; mark one default via annotation `storageclass.kubernetes.io/is-default-class: "true"`.
- **PVC** requests storage + access mode: `ReadWriteOnce` (single node), `ReadOnlyMany`, `ReadWriteMany` (needs shared FS like EFS/NFS), `ReadWriteOncePod`.
- A PVC stays `Pending` until bound; check `kubectl describe pvc` events (no provisioner, wrong StorageClass, zone/AZ mismatch).
- **StatefulSet** `volumeClaimTemplates` create one PVC per pod. Deleting a StatefulSet doesn't delete PVCs by default — clean up deliberately.
- Expansion: set `allowVolumeExpansion: true` on the StorageClass; filesystem resize may need pod restart depending on driver.
- EBS is zonal: pods using an EBS PVC must schedule in the volume's AZ (scheduler handles via volume topology).

## RBAC and ServiceAccounts

- **Role/RoleBinding** are namespace-scoped; **ClusterRole/ClusterRoleBinding** are cluster-wide. ClusterRoles can also be bound per-namespace via RoleBinding.
- Every pod gets the namespace's `default` ServiceAccount unless `serviceAccountName` is set; disable automount where the API isn't needed (`automountServiceAccountToken: false`).
- Least privilege: one ServiceAccount per workload, explicit RBAC rules, no `cluster-admin` bindings for apps.
- Aggregated ClusterRoles (`aggregationRule`) compose built-in roles like `view`/`edit`/`admin`.
- Test with `kubectl auth can-i <verb> <resource> --as=system:serviceaccount:<ns>:<sa> -n <ns>`.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: configmap-reader, namespace: web }
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: web-configmap-reader, namespace: web }
subjects:
  - kind: ServiceAccount
    name: web
    namespace: web
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: configmap-reader
```

## Scheduling controls

- `nodeSelector` (simple labels), `affinity.nodeAffinity` (required/preferred), `podAffinity`/`podAntiAffinity` (co-locate or spread from pods, e.g. spread replicas across nodes/AZs).
- `topologySpreadConstraints` for even AZ/node distribution with `maxSkew` and `whenUnsatisfiable`.
- `tolerations` allow scheduling onto tainted nodes (dedicated/Spot/GPU pools); don't tolerate everything on app pods without reason.
