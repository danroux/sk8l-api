# sk8l Helm Chart

[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/sk8l)](https://artifacthub.io/packages/helm/sk8l/sk8l)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/danroux/sk8l-api/blob/main/LICENSE)

Helm chart for **[sk8l (skål)](https://sk8l.io)** — Kubernetes `CronJob` and `Job` workload visualization and OpenMetrics Prometheus exporter.

- **Website & Screenshots:** https://sk8l.io
- **Backend Source:** https://github.com/danroux/sk8l-api
- **Frontend Source:** https://github.com/danroux/sk8l-ui
- **Changelog:** https://github.com/danroux/sk8l-api/blob/main/CHANGELOG.md

## Components Installed

This chart deploys `sk8l` into the target namespace:

- **`Deployment/sk8l-api` & `Service/sk8l`:** Single Go container serving the embedded web UI, Connect/gRPC-Web/gRPC API, `/healthz` and `/readyz` probes, and `/metrics` on port `8590` (`HTTP/1.1` + `h2c` by default, optional `HTTPS`).
- **RBAC & `ServiceAccount`:** Read-only permissions (`get`, `list`, `watch`) on `CronJob`, `Job`, and `Pod` resources.
- **`NetworkPolicy` resources** *(when `networkPolicy.enabled=true`)*: Default-deny and explicit ingress/egress rules for port `8590` and Kubernetes API server access.
- **Grafana Dashboard `ConfigMap`** *(when `grafanaDashboard.enabled=true`)*: Provisions `sk8l-overview.json` labeled `grafana_dashboard: "1"` for automatic Grafana sidecar discovery.

## Prerequisites

- **Kubernetes:** `>= 1.29` (tested in CI against `v1.34`–`v1.37`)
- **Helm:** `v3.8+` (for OCI registry support)

## Install

By default (`tls.enabled: false`), `sk8l` installs with zero external certificate prerequisites:

```bash
helm upgrade --install sk8l oci://ghcr.io/danroux/sk8l/sk8l \
  --namespace sk8l \
  --create-namespace
```

To pin a specific chart version or inspect default values before installing:

```bash
helm show values oci://ghcr.io/danroux/sk8l/sk8l

helm upgrade --install sk8l oci://ghcr.io/danroux/sk8l/sk8l \
  --version 0.30.1 \
  --namespace sk8l \
  --create-namespace \
  -f values.yaml
```

Access the UI locally via `kubectl port-forward`:

```bash
kubectl -n sk8l port-forward svc/sk8l 8590:8590
```

Open `http://localhost:8590` (or `https://localhost:8590` when `tls.enabled: true`).

## Upgrade

```bash
helm upgrade sk8l oci://ghcr.io/danroux/sk8l/sk8l \
  --namespace sk8l \
  -f values.yaml
```

> **Note — Image tag pinning:** If your custom `values.yaml` or `--set` flags explicitly override `sk8lApi.imageTag`, subsequent `helm upgrade` runs keep that pinned tag even when the chart advances. Remove or update `sk8lApi.imageTag` in your overrides when upgrading to a new release.

## Uninstall

```bash
helm uninstall sk8l --namespace sk8l
```

Manually created Kubernetes Secrets (such as `sk8l-server-cert-secret`) are not deleted by `helm uninstall`.

## Operational Guide

### RBAC and Namespace Scope

When `rbac.create: true` (default), the chart grants strictly read-only verbs (`get`, `list`, `watch`) on:

- `core` (`""`): `pods`, `pods/log`
- `batch`: `cronjobs`, `jobs`

By default (`rbac.clusterWide: false`), the chart creates a namespaced `Role` and `RoleBinding` in the release namespace, and `sk8l-api` monitors workloads in that same namespace. Keep `sk8lApi.targetNamespace` empty (`""`) or matching the release namespace when `rbac.clusterWide` is `false`. Setting `rbac.clusterWide: true` provisions a `ClusterRole` and `ClusterRoleBinding` (requiring cluster-scoped RBAC privileges from the installer).

### Network Exposure

The chart creates a `ClusterIP` Service by default (`service.type: ClusterIP`). `sk8l` exposes workload details — including `CronJob`, `Job`, and `Pod` YAML manifests — without built-in authentication:

- **Local workstation access:** Use `kubectl -n sk8l port-forward svc/sk8l 8590:8590`.
- **Shared or external access:** Front `svc/sk8l:8590` with an authenticating Ingress controller, Gateway API route, or service mesh, and block `/metrics`, `/healthz`, and `/readyz` on public Ingress rules so internal endpoints are not exposed externally. Only use `LoadBalancer` or `NodePort` on trusted networks.

### Cross-Origin Access (CORS)

CORS is disabled by default (`sk8lApi.corsAllowedOrigins: []`) because the embedded UI is served from the same origin as the API. If you run a separate UI on another origin (for example a local Vite dev server), allow exact `scheme://host[:port]` origins explicitly:

```bash
helm upgrade --install sk8l oci://ghcr.io/danroux/sk8l/sk8l \
  --namespace sk8l \
  --set 'sk8lApi.corsAllowedOrigins={http://localhost:5173}'
```

Wildcards (`*`) are rejected.

### Optional In-Pod TLS and Certificate Rotation

By default (`tls.enabled: false`), `sk8l-api` serves HTTP/1.1 and unencrypted HTTP/2 (`h2c`) on port `8590` (ideal when terminating TLS at an Ingress, Gateway API route, or service mesh).

To enable HTTPS directly on the `sk8l-api` pod:

1. Create a Kubernetes `tls` Secret in the release namespace:
   ```bash
   kubectl create secret tls -n sk8l sk8l-server-cert-secret \
     --cert=path/to/tls.crt \
     --key=path/to/tls.key
   ```
2. Enable TLS in Helm:
   ```bash
   helm upgrade --install sk8l oci://ghcr.io/danroux/sk8l/sk8l \
     --namespace sk8l \
     --create-namespace \
     --set tls.enabled=true \
     --set tls.secretName=sk8l-server-cert-secret
   ```

> **Note:** TLS encrypts traffic to the pod (`TLS 1.2`–`1.3`), without client certificate authentication (mTLS). `sk8l-api` loads `tls.crt` and `tls.key` once at startup — after rotating `sk8l-server-cert-secret`, restart the deployment with `kubectl -n sk8l rollout restart deploy/sk8l-api`.

### NetworkPolicy

`networkPolicy.enabled` is `true` by default. Deploy `sk8l` in a dedicated namespace (`--namespace sk8l`) when NetworkPolicies are enabled, as `sk8l-egress-allow-internal-only` restricts egress across the release namespace. Use `networkPolicy.ingressFrom` to restrict which pods/namespaces can reach port `8590`, and adjust `networkPolicy.apiserverPolicy` to match your cluster's Kubernetes API server CIDR if your CNI enforces egress policies.

### Prometheus and Grafana Integration

Point Prometheus to `/metrics` on `svc/sk8l:8590` (`HTTP` by default, or `HTTPS` when `tls.enabled: true`). Pods also carry the annotation `sk8l.io/api-scrape-port: "8590"` for Prometheus `kubernetes_sd_configs` (`role: pod`):

```yaml
kubernetes_sd_configs:
  - role: pod
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_annotation_sk8l_io_api_scrape_port]
    action: keep
    regex: (\d{4})
  - source_labels: [__address__, __meta_kubernetes_pod_annotation_sk8l_io_api_scrape_port]
    action: replace
    regex: ([^:]+)(?::\d+)?;(\d+)
    replacement: $1:$2
    target_label: __address__
```

When `grafanaDashboard.enabled: true` (default), the chart creates a `ConfigMap` containing `sk8l-overview.json` with label `grafana_dashboard: "1"` and folder annotation `sk8l` so Grafana sidecars (such as `kube-prometheus-stack`) import the dashboard automatically. Set `grafanaDashboard.enabled: false` if you manage dashboards externally.

## Values Reference

### Application and TLS

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `sk8lApi.image` | string | `"danroux/sk8l-api"` | Container image repository for `sk8l-api` |
| `sk8lApi.imageTag` | string | `"v0.26.1"` | Container image tag for `sk8l-api` |
| `sk8lApi.imagePullPolicy` | string | `""` | Image pull policy (defaults to `"IfNotPresent"` in template) |
| `sk8lApi.targetNamespace` | string | `""` | Namespace watched by `sk8l-api` (defaults to release namespace when `rbac.clusterWide=false`, or all namespaces when `true`) |
| `sk8lApi.apiURL` | string | `""` | Optional `VITE_SK8L_API_URL` override for the embedded UI (`""` uses same-origin) |
| `sk8lApi.corsAllowedOrigins` | list | `[]` | Exact `scheme://host[:port]` origins allowed cross-origin API access (wildcards rejected) |
| `sk8lApi.logLevel` | string | `""` | Logger level (`trace`, `debug`, `info`, `warn`, `error`, `disabled`; defaults to `info`) |
| `sk8lApi.autoscaling.enabled` | bool | `true` | Set explicit `spec.replicas` on `Deployment/sk8l-api` |
| `sk8lApi.autoscaling.replicaCount` | int | `1` | Replica count when `sk8lApi.autoscaling.enabled` is `true` |
| `sk8lApi.volumeMounts` | list | `[]` | Extra `volumeMounts` appended to the `sk8l-api` container |
| `sk8lApi.volumes` | list | `[]` | Extra `volumes` appended to the `sk8l-api` pod spec |
| `tls.enabled` | bool | `false` | Serve HTTPS on port `8590` using `tls.secretName` (`false` serves `HTTP/1.1` + `h2c`) |
| `tls.secretName` | string | `"sk8l-server-cert-secret"` | Kubernetes `tls` Secret (`tls.crt` and `tls.key`) mounted when `tls.enabled=true` |

### Namespace, RBAC, and ServiceAccount

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `namespace.create` | bool | `false` | Create a Kubernetes `Namespace` resource via the chart |
| `namespace.name` | string | `""` | Override `.Release.Namespace` when set |
| `namespace.labels` | object | `{}` | Labels added to the chart-managed `Namespace` |
| `rbac.create` | bool | `true` | Create `Role`/`ClusterRole` and `RoleBinding`/`ClusterRoleBinding` |
| `rbac.clusterWide` | bool | `false` | Create `ClusterRole`/`ClusterRoleBinding` instead of namespaced `Role`/`RoleBinding` |
| `serviceAccount.create` | bool | `true` | Create a dedicated `ServiceAccount` |
| `serviceAccount.metadata.name` | string | `"sk8l"` | Name of the `ServiceAccount` to create or bind |
| `serviceAccount.metadata.labels` | object | `{name: "sk8l"}` | Labels added to the `ServiceAccount` |
| `serviceAccount.metadata.annotations` | object | `{}` | Annotations added to the `ServiceAccount` |

### Service and NetworkPolicy

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `service.annotations` | list/object | `[]` | Annotations added to `Service/sk8l` |
| `service.type` | string | `"ClusterIP"` | Kubernetes `Service` type (`ClusterIP`, `NodePort`, `LoadBalancer`) |
| `service.labels` | object | `{"app.kubernetes.io/name": "sk8l"}` | Labels added to `Service/sk8l` |
| `service.ports` | list | `[{name: "http", port: 8590, ...}]` | Port definitions exposed by `Service/sk8l` |
| `networkPolicy.enabled` | bool | `true` | Render `NetworkPolicy` resources in the release namespace |
| `networkPolicy.ingressFrom` | list | `[]` | `from` peers allowed to reach TCP port `8590` (`[]` allows any in-cluster source) |
| `networkPolicy.apiserverPolicy` | object | *(see `values.yaml`)* | Ingress/egress rules for Kubernetes API server connectivity |

### Grafana Dashboard

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `grafanaDashboard.enabled` | bool | `true` | Create Grafana sidecar `ConfigMap` containing `sk8l-overview.json` |
| `grafanaDashboard.namespace` | string | `""` | Namespace for the dashboard `ConfigMap` (`""` uses the release namespace) |
| `grafanaDashboard.labels` | object | `{grafana_dashboard: "1"}` | Labels applied to the dashboard `ConfigMap` |
| `grafanaDashboard.folder` | string | `"sk8l"` | Value set on `grafana_folder` annotation |
| `grafanaDashboard.annotations` | object | `{}` | Extra annotations added to the dashboard `ConfigMap` |

### Pod Security and Scheduling

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `securityContext.pod` | object | `{runAsNonRoot: true}` | Pod-level security context |
| `securityContext.container` | object | *(restricted)* | Container security context (`readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, drop `ALL`, `RuntimeDefault`) |
| `resources` | object | `{}` | CPU and memory requests/limits for `sk8l-api` |
| `nodeSelector` | object | `{}` | Node labels for pod scheduling |
| `tolerations` | list | `[]` | Pod scheduling tolerations |
| `affinity` | object | `{}` | Pod scheduling affinity rules |
| `updateStrategy` | object | `{}` | Deployment rollout strategy |

## Troubleshooting

- **Inspect pod status and logs:**
  ```bash
  kubectl -n sk8l get pods -l app.kubernetes.io/pod=sk8l-api
  kubectl -n sk8l logs deploy/sk8l-api
  ```
- **Readiness probe (`503` on `/readyz`):** Verify the `ServiceAccount` has permission to watch `CronJob`, `Job`, and `Pod` resources in the target namespace:
  ```bash
  kubectl auth can-i list cronjobs.batch \
    --as=system:serviceaccount:sk8l:sk8l \
    -n sk8l
  ```
- **Pod stuck in `ContainerCreating` when `tls.enabled=true`:** Confirm `sk8l-server-cert-secret` exists in the release namespace (`kubectl -n sk8l get secret sk8l-server-cert-secret`).
- **Report issues:** https://github.com/danroux/sk8l-api/issues
