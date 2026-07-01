# Kubernetes GitOps & Observability Stack (ArgoCD, Prometheus & Grafana)

[![GitOps CI/CD](https://github.com/Yukihara64/gitops-argocd-observability/actions/workflows/gitops-lint.yml/badge.svg)](https://github.com/Yukihara64/gitops-argocd-observability/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## Overview
This project configures a continuous delivery and monitoring workflow for Kubernetes using GitOps principles. By using ArgoCD as the deployment controller and the kube-prometheus-stack for observability, declarative configuration files stored in Git automatically reflect inside the cluster.

## Features
* **ArgoCD App-of-Apps Pattern**: Uses a root application manifest to manage and synchronize multiple microservices and monitoring tools from a single repository.
* **Automated Helm Deployments**: Manages application packages and monitoring dependencies using Helm charts.
* **Cluster Monitoring**: Automatically deploys Prometheus for scraping cluster metrics and Grafana for visualizing CPU, memory, and pod health dashboards.
* **Manifest Linting**: Integrated with GitHub Actions to validate Helm chart syntax and Kubernetes YAML files on every commit.

## Repository Structure
* pps/ - Application manifests and Helm chart configurations.
* ootstrap/ - Root ArgoCD application setup for the App-of-Apps architecture.
* monitoring/ - Values and configurations for Prometheus, Grafana, and alerting rules.
* .github/workflows/ - CI pipeline for automated YAML and Helm linting.

## Getting Started
Apply the bootstrap manifest to an existing Kubernetes cluster with ArgoCD installed:
`ash
# Apply the root application
kubectl apply -f bootstrap/root-app.yaml

# Check ArgoCD application synchronization status
argocd app list
`
