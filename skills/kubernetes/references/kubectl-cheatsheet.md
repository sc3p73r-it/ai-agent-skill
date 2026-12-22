# kubectl Cheatsheet

Alias `k = kubectl` in examples below only if you have it configured; commands are written in full.

## Context and namespace

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context>
kubectl config set-context --current --namespace=<ns>
kubectl config view --minify --output 'jsonpath={..namespace}'
kubectl cluster-info
kubectl get nodes -o wide
kubectl api-resources | grep <kind>
kubectl explain deployment.spec.template.spec.containers --recursive
```

## Inspecting resources

```bash
kubectl get pods -A -o wide
kubectl get pods -n <ns> -l app=<name> --show-labels
kubectl get all -n <ns>
kubectl describe pod <pod> -n <ns>
kubectl get events -n <ns> --sort-by=.lastTimestamp | tail -30
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp | tail -30
kubectl get deployment <name> -n <ns> -o yaml
kubectl get pod <pod> -n <ns> -o jsonpath='{.status.containerStatuses[*].restartCount}'
kubectl top pods -n <ns>
kubectl top nodes
```

## Logs and exec

```bash
kubectl logs <pod> -n <ns> --all-containers --timestamps --since=15m
kubectl logs <pod> -n <ns> --previous          # crashed container's last logs
kubectl logs -f deploy/<name> -n <ns>
kubectl logs -l app=<name> -n <ns> --prefix --tail=100
kubectl exec -it <pod> -n <ns> -- sh
kubectl exec <pod> -n <ns> -- printenv
kubectl debug -it <pod> -n <ns> --image=busybox:1.36 --target=<container>
kubectl debug node/<node> -it --image=busybox:1.36     # node debug pod (privileged)
kubectl port-forward svc/<service> 8080:80 -n <ns>
kubectl cp <ns>/<pod>:/path/file ./file
```

## Applying and diffing

```bash
kubectl diff -f manifest.yaml
kubectl apply --dry-run=server -f manifest.yaml
kubectl apply -f manifest.yaml
kubectl apply -k overlays/prod
kubectl delete -f manifest.yaml            # confirm target/namespace first
kubectl kustomize overlays/prod            # render locally without cluster
```

## Scaling and rollouts

```bash
kubectl scale deployment/<name> --replicas=3 -n <ns>
kubectl set image deployment/<name> <container>=<image>:<tag> -n <ns>   # prefer Git for lasting change
kubectl rollout status deployment/<name> -n <ns>
kubectl rollout history deployment/<name> -n <ns>
kubectl rollout undo deployment/<name> -n <ns> [--to-revision=<n>]
kubectl rollout restart deployment/<name> -n <ns>
```

## Nodes, taints, drains

```bash
kubectl describe node <node>
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data   # respects PDBs
kubectl uncordon <node>
kubectl taint nodes <node> key=value:NoSchedule
kubectl taint nodes <node> key=value:NoSchedule-                 # remove
kubectl label node <node> workload=general
```

## RBAC and access checks

```bash
kubectl auth whoami
kubectl auth can-i list pods --all-namespaces
kubectl auth can-i delete pods -n <ns>
kubectl auth can-i create pods --as=system:serviceaccount:<ns>:<sa> -n <ns>
kubectl get role,rolebinding,clusterrole,clusterrolebinding -n <ns>
kubectl create serviceaccount <sa> -n <ns>
kubectl create rolebinding <name> --role=<role> --serviceaccount=<ns>:<sa> -n <ns>
```

## Helm (if installed)

```bash
helm list -A
helm status <release> -n <ns>
helm get values <release> -n <ns>
helm get manifest <release> -n <ns>
helm template <release> <chart> -f values.yaml      # render locally
helm diff upgrade <release> <chart> -f values.yaml  # requires helm-diff plugin
helm rollback <release> <revision> -n <ns>
```

## Quick debugging sequence

```bash
kubectl get pods -n <ns> -o wide
kubectl describe pod <pod> -n <ns>            # Events section at the bottom
kubectl logs <pod> -n <ns> --previous --tail=200
kubectl get events -n <ns> --sort-by=.lastTimestamp
kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>
kubectl run tmp --rm -it --restart=Never --image=nicolaka/netshoot -n <ns> -- sh
```
