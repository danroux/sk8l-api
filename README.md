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
  <a href="https://github.com/danroux/sk8l-api/actions/workflows/golang.yml"><img src="https://github.com/danroux/sk8l-api/actions/workflows/golang.yml/badge.svg?branch=main" alt="Go CI"></a>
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

`sk8l` (`skål`) monitors Kubernetes `CronJob`, `Job`, and `Pod` activity in a namespace, with a web UI built on [GitHub Primer](https://primer.style/) and Prometheus metrics for alerting when scheduled jobs fail, run slow, or are suspended.

- Inspect `CronJob` schedules, active and historical `Job` runs, and `Pod` configurations in the UI
- Alert on failed runs, slow executions, and suspended schedules using Prometheus gauges (without multi-metric PromQL joins across child `Job` series)
- Use the included Grafana dashboard via automatic Helm sidecar provisioning or JSON import
- Runs on `linux/amd64` and `linux/arm64` with no external database or CRDs

<p align="center">
  <a href="https://sk8l.io">
    <img src="https://sk8l.io/imgs/sk8l-01-cronjobs-overview.png" alt="sk8l CronJobs Overview" width="100%" />
  </a>
</p>

## Quickstart

See [Artifact Hub](https://artifacthub.io/packages/helm/sk8l/sk8l) or [`charts/sk8l/README.md`](charts/sk8l/README.md) for chart configuration and values.

### Install with Helm

```bash
helm upgrade --install sk8l oci://ghcr.io/danroux/sk8l/sk8l \
  --namespace sk8l \
  --create-namespace

kubectl -n sk8l port-forward svc/sk8l 8590:8590
```

Open `http://localhost:8590` in your browser.

### Try Locally with `kind`

Spin up a local [`kind`](https://kind.sigs.k8s.io/) cluster with sample `CronJob` and `Job` workloads in under a minute:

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

`sk8l` exposes OpenMetrics gauges on `/metrics` (port `8590`). See [`charts/sk8l/README.md`](charts/sk8l/README.md#prometheus-and-grafana-integration) for Prometheus scrape configuration.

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

`sk8l` includes a Grafana dashboard at [`dashboards/sk8l-overview.json`](dashboards/sk8l-overview.json) with `namespace` and `cronjob` filters, status KPIs, state timelines, and execution duration panels:

- **Automatic Helm provisioning:** Enabled by default (`grafanaDashboard.enabled: true`), creating a `ConfigMap` labeled `grafana_dashboard: "1"` for Grafana sidecar discovery (such as `kube-prometheus-stack`).
- **Manual import:** Copy the JSON from [`dashboards/sk8l-overview.json`](dashboards/sk8l-overview.json) or from the **Dashboard** modal in the `sk8l` web UI.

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
