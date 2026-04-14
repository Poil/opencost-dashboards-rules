# OpenCost Monitoring: Recording Rules & Dashboards

This repository contains a suite of Prometheus recording rules and Grafana dashboards designed to provide advanced cost visibility into Kubernetes clusters using OpenCost.

## 📂 Included Files

| File | Type | Description |
| :--- | :--- | :--- |
| `opencost-rules.yaml` | PrometheusRule | Custom recording rules for RAM, CPU, PVC, and GPU costs attributed by application labels. |
| `dashboard-1776158784815.json` | Grafana Dashboard | **OpenCost / Overview**: High-level cluster cost summary and variance analysis. |
| `dashboard-1776158761129.json` | Grafana Dashboard | **OpenCost / Namespace**: Detailed drill-down into namespace and pod-level spending. |
| `dashboard-1776158741033.json` | Grafana Dashboard | **OpenCost / App Cost**: Enterprise-grade application cost attribution using K8s standard labels. |

## 🚀 Key Features

### 1. Advanced Recording Rules
The rules in `opencost-rules.yaml` optimize Prometheus performance by pre-calculating costs every 15 minutes. They specifically target application-level attribution by joining OpenCost metrics with Kubernetes labels.

* **RAM Cost**: Calculates allocation multiplied by node RAM hourly rates.
* **CPU Cost**: Tracks compute spending per application.
* **PVC Cost**: Maps Persistent Volume costs back to the specific claims and applications.
* **GPU Cost**: Specialized tracking for high-cost accelerator resources.

### 2. Comprehensive Visualization
* **Cluster Overview**: Monitor daily/monthly cost projections and compare current spending against historical averages.
* **Namespace Analysis**: Breakdown of costs by resource type (CPU vs RAM vs PV) and a list of the top pods/containers.
* **Application Cost Table**: A dedicated view for service owners to see exact monthly costs for their components.

## 🛠 Installation

### Prometheus Recording Rules
Apply the rules to your cluster (assumes Prometheus Operator is used):

```bash
kubectl apply -f opencost-rules.yaml
```

> **Note**: These rules require the `kube-state-metrics` and `opencost` metrics to be present in Prometheus.

### Grafana Dashboards
1. Navigate to **Dashboards > Import** in your Grafana instance.
2. Upload the JSON files provided in this repository.
3. Select your Prometheus datasource when prompted.

## 📊 Requirements
For full functionality, ensure your Kubernetes workloads are labeled with the following standard labels:
* `app.kubernetes.io/name`
* `app.kubernetes.io/instance`

---
## 🩹 Patch Note
The dashboards included in this repository are **patched versions** of the original [opencost-mixin dashboards](https://github.com/adinhodovic/opencost-mixin/tree/main/dashboards_out). They have been modified to support specific metric renaming, deduplication, and subquery-based evaluation to ensure stable cost predictions without metric jitter.
