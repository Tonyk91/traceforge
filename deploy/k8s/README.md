# TraceForge on Kubernetes (on-prem / self-hosted)

The same container image that runs on Azure Container Apps runs unchanged on a
plain Kubernetes cluster. This directory holds the manifests and the exact steps
used to bring TraceForge up on a local single-node cluster (minikube) — a
stand-in for an on-prem cluster such as the OpenStack + Kubernetes target
environment.

No external registry is required: the image is built straight into the node's
container runtime and referenced with `imagePullPolicy: Never`.

## What gets deployed

`traceforge.yaml` is a single self-contained manifest:

- **Namespace** `traceforge`
- **Deployment** — 2 replicas, `RollingUpdate` with `maxUnavailable: 0` (zero-downtime),
  CPU/memory requests + limits, and `startup` / `readiness` / `liveness` probes on `/health`.
- **Service** — `ClusterIP` on port 80 → container port 8000.

### Security hardening (verified on the running pod)

| Control | Setting |
|---|---|
| Run as non-root | `runAsNonRoot: true`, `runAsUser: 1000` |
| No privilege escalation | `allowPrivilegeEscalation: false` |
| Immutable root filesystem | `readOnlyRootFilesystem: true` (+ writable `emptyDir` at `/tmp`) |
| Drop all Linux capabilities | `capabilities.drop: ["ALL"]` |
| Seccomp | `seccompProfile: RuntimeDefault` |

## Reproduce

```bash
# 1. Cluster
minikube start --driver=docker

# 2. Build the image directly into the node runtime (no registry push)
eval $(minikube docker-env)
docker build -t traceforge:onprem .

# 3. Deploy
kubectl apply -f deploy/k8s/traceforge.yaml
kubectl -n traceforge rollout status deploy/traceforge

# 4. Reach the service through the cluster
kubectl -n traceforge port-forward svc/traceforge 18080:80
curl -s http://localhost:18080/health
curl -s http://localhost:18080/report
```

## Verified output

```text
$ kubectl -n traceforge get pods
NAME                          READY   STATUS    RESTARTS   AGE
traceforge-8454bfbdcd-mggfk   1/1     Running   0          17s
traceforge-8454bfbdcd-s4ppj   1/1     Running   0          17s

$ curl -s http://localhost:18080/health
{"status":"ok","retrieval_backend":"local-hash"}

$ curl -s http://localhost:18080/report
{"total_requirements":24,"verified":21,"coverage":0.875, ...}

$ kubectl -n traceforge exec deploy/traceforge -- id
uid=1000(user) gid=1000(user) groups=1000(user)
```

Health and a real traceability report are both served **through the Kubernetes
Service**, from a non-root, read-only-rootfs pod — i.e. the app is genuinely
running on the cluster, not just port-forwarded from a local process.

## Teardown

```bash
kubectl delete -f deploy/k8s/traceforge.yaml
minikube stop        # or: minikube delete
```
