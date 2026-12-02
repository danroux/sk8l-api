# sk8l (skål)

<p align="center">
  <picture>
    <img src="https://sk8l.io/charts/logo.png" alt="sk8l Icon" width="200" />
  </picture>
</p>

<h3 align="center">
  Kubernetes CronJob and Job workload visualization and Prometheus alerting
</h3>

<p align="center">
  <a href="https://artifacthub.io/packages/helm/sk8l/sk8l"><img src="https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/sk8l" alt="Artifact Hub"></a>
  <a href="https://github.com/danroux/sk8l-api/releases/latest"><img src="https://img.shields.io/github/v/release/danroux/sk8l-api?label=release&logo=github" alt="Latest Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="https://sk8l.io"><b>Website &amp; Screenshots</b></a> ·
  <a href="https://artifacthub.io/packages/helm/sk8l/sk8l"><b>Artifact Hub</b></a> ·
  <a href="charts/sk8l/README.md"><b>Helm Chart Docs</b></a> ·
  <a href="https://github.com/danroux/sk8l-ui"><b>Frontend (sk8l-ui)</b></a> ·
  <a href="CHANGELOG.md"><b>Changelog</b></a>
</p>

`sk8l` (`skål`) monitors Kubernetes `CronJob`, `Job`, and `Pod` workloads in a namespace, pairing a focused web UI with pre-computed OpenMetrics Prometheus gauges so you can inspect batch activity and alert when scheduled jobs fail, run longer than expected, or get suspended.

## Highlights

- **Pre-computed batch metrics:** Derives each `CronJob`'s latest finished run status, execution duration, active child `Job` count, and schedule metadata directly in memory — avoiding multi-metric PromQL joins across ephemeral `Job` series in `kube-state-metrics`.
- **Single-binary deployment:** Runs as one lightweight container serving the embedded [GitHub Primer](https://primer.style/) web UI, Connect/gRPC-Web/gRPC API, health probes, and `/metrics` on port `8590` (`HTTP/1.1` + `h2c` by default, optional `HTTPS`).
- **Zero external state or CRDs:** Reads live Kubernetes `batch/v1` and `core/v1` resources in memory with read-only RBAC; execution history reflects Jobs retained by `successfulJobsHistoryLimit` and `failedJobsHistoryLimit`.
- **Turnkey Grafana dashboard:** Ships [`dashboards/sk8l-overview.json`](dashboards/sk8l-overview.json), auto-provisioned via Helm ConfigMap for Grafana sidecar discovery or copyable from the UI.

## Quickstart

Full chart documentation, configuration parameters, RBAC, TLS, NetworkPolicy, and upgrade notes are published on **[Artifact Hub (`sk8l/sk8l`)](https://artifacthub.io/packages/helm/sk8l/sk8l)** and in [`charts/sk8l/README.md`](charts/sk8l/README.md).

### Install with Helm

```bash
helm upgrade --install sk8l oci://ghcr.io/danroux/sk8l/sk8l \
  --namespace sk8l \
  --create-namespace

kubectl -n sk8l port-forward svc/sk8l 8590:8590
```

Open `http://localhost:8590` in your browser.

### Try Locally with `kind`

Spin up a local [`kind`](https://kind.sigs.k8s.io/) cluster populated with sample `CronJob` and `Job` workloads in under a minute:

```bash
kind create cluster --name sk8l-demo

helm upgrade --install sk8l oci://ghcr.io/danroux/sk8l/sk8l \
  --namespace sk8l \
  --create-namespace

kubectl apply -n sk8l \
  -f https://raw.githubusercontent.com/danroux/sk8l-api/main/testdata/sk8l-cronjobs.yml \
  -f https://raw.githubusercontent.com/danroux/sk8l-api/main/testdata/sk8l-demo-job.yml

kubectl wait -n sk8l --for=condition=ready pod -l app.kubernetes.io/pod=sk8l-api --timeout=120s
kubectl -n sk8l port-forward svc/sk8l 8590:8590
```

Visit `http://localhost:8590` to inspect the running workloads, and tear down when finished:

```bash
kind delete cluster --name sk8l-demo
```

## Prometheus Metrics

`sk8l` exposes OpenMetrics gauges on `/metrics` (port `8590`):

| Metric Name | Type | Labels | Description |
| :--- | :--- | :--- | :--- |
| `sk8l_cronjobs_count` | Gauge | `namespace`, `status` (`registered`, `running`, `failing`, `completed`) | Current count of CronJobs by namespace and status |
| `sk8l_cronjob_last_run_status` | Gauge | `namespace`, `cronjob`, `status` (`succeeded`, `failed`) | Status of the most recent finished execution (`1` if matching, `0` otherwise; `0` for both until first completion) |
| `sk8l_cronjob_last_run_duration_seconds` | Gauge | `namespace`, `cronjob` | Duration in seconds of the most recent finished execution |
| `sk8l_cronjob_active_jobs` | Gauge | `namespace`, `cronjob` | Number of currently active child Jobs |
| `sk8l_cronjob_jobs_count` | Gauge | `namespace`, `cronjob`, `status` (`succeeded`, `failed`) | Retained child Jobs count by completion status |
| `sk8l_cronjob_info` | Gauge | `namespace`, `cronjob`, `schedule`, `suspend` | CronJob schedule and suspend state (`1` constant value) |

### Example PromQL Queries

- **Alert on a failing CronJob:**
  ```promql
  sk8l_cronjob_last_run_status{status="failed"} == 1
  ```
- **Count failing CronJobs:**
  ```promql
  sum(sk8l_cronjobs_count{status="failing"})
  ```
- **Top 5 slowest CronJobs:**
  ```promql
  topk(5, sk8l_cronjob_last_run_duration_seconds)
  ```
- **Suspended CronJobs:**
  ```promql
  sk8l_cronjob_info{suspend="true"} == 1
  ```

## Grafana Dashboard

`sk8l` includes a pre-built Grafana dashboard at [`dashboards/sk8l-overview.json`](dashboards/sk8l-overview.json) with `namespace` and `cronjob` template filters, status KPIs, state timelines, and execution duration panels:

- **Automatic Helm provisioning:** Enabled by default (`grafanaDashboard.enabled: true`), creating a `ConfigMap` labeled `grafana_dashboard: "1"` for Grafana sidecar discovery (such as `kube-prometheus-stack`).
- **Manual import:** Copy the JSON from [`dashboards/sk8l-overview.json`](dashboards/sk8l-overview.json) or directly from the **Dashboard** modal in the `sk8l` web UI.

## Supported Kubernetes Versions

`sk8l` is tested in CI against the following Kubernetes versions:

| Minor Version | Tested Release |
| :--- | :--- |
| `v1.37` | `v1.37.0` |
| `v1.36` | `v1.36.4` |
| `v1.35` | `v1.35.8` |
| `v1.34` | `v1.34.11` |

## License

Licensed under the [MIT License](LICENSE).
