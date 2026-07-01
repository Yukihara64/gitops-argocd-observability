# Kubernetes GitOps & Observability Stack

[![GitOps CI/CD](https://github.com/Yukihara64/gitops-argocd-observability/actions/workflows/gitops-lint.yml/badge.svg)](https://github.com/Yukihara64/gitops-argocd-observability/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## Overview
This project configures a continuous delivery and monitoring workflow for Kubernetes using GitOps principles. By using ArgoCD as the deployment controller and the kube-prometheus-stack for observability, declarative configuration files stored in Git automatically reflect inside the cluster.

## Architecture & Features

| Component | Technology | Role in Stack |
| :--- | :--- | :--- |
| **Continuous Delivery** | ArgoCD | Synchronizes cluster state with Git repositories using the App-of-Apps architecture pattern. |
| **Package Management** | Helm | Manages deployment manifests and parameterized dependencies for cluster workloads. |
| **Metrics & Telemetry** | Prometheus | Scrapes node, pod, and application metrics across the Kubernetes cluster. |
| **Visualization** | Grafana | Provides visual dashboards for CPU, memory, networking, and cluster health monitoring. |

## Repository Structure
```text
├── apps/             # Application manifests and Helm chart configurations
├── bootstrap/        # Root ArgoCD application setup for the App-of-Apps pattern
├── monitoring/       # Values and configurations for Prometheus and Grafana
└── .github/          # CI workflows for automated YAML and Helm linting
```

## Getting Started
Apply the bootstrap manifest to an existing Kubernetes cluster with ArgoCD installed:

```bash
# Apply the root application manifest
kubectl apply -f bootstrap/root-app.yaml

# Check ArgoCD application synchronization status
argocd app list
```
