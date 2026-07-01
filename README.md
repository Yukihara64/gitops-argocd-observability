# Cloud Native GitOps Continuous Delivery & Observability Stack (ArgoCD, Kubernetes & Prometheus)

[![ArgoCD](https://img.shields.io/badge/ArgoCD-v2.10%2B-ef7b4d?logo=argo&logoColor=white)](https://argoproj.github.io/cd/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28%2B-326ce5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-e6522c?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Observability-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![Helm](https://img.shields.io/badge/Helm-v3-0f1689?logo=helm&logoColor=white)](https://helm.sh/)

## 📌 Executive Summary

This repository demonstrates a production-grade **GitOps Continuous Delivery and Full-Stack Observability platform** for Kubernetes. Leveraging **ArgoCD** with the **App-of-Apps architecture pattern**, automated Helm deployments, and an integrated **kube-prometheus-stack** (Prometheus, Grafana, Alertmanager), this architecture ensures self-healing zero-downtime releases and comprehensive SRE telemetry.

---

## 🏗️ GitOps Architecture & Data Flow

By adopting the GitOps workflow, Git serves as the single source of truth for all Kubernetes desired states. When a developer merges code or configuration changes into GitHub, ArgoCD detects the drift and automatically synchronizes the live cluster without manual human intervention.

```mermaid
graph TD
    subgraph Git_Repository ["📚 GitHub GitOps Source of Truth"]
        Repo["GitOps Repository<br/>(Helm Charts & Manifests)"]
        RootApp["👑 Root App-of-Apps<br/>(root-application.yaml)"]
    end

    subgraph Kubernetes_Cluster ["☸️ Amazon EKS / Kubernetes Cluster"]
        subgraph ArgoCD_Namespace ["🚀 ArgoCD Namespace"]
            ArgoController["ArgoCD Application Controller<br/>(Continuous Drift Detection)"]
        end

        subgraph Monitoring_Namespace ["📊 Observability Namespace"]
            Prometheus["🔥 Prometheus Server<br/>(Scraping Metrics & SLAs)"]
            Grafana["📈 Grafana Dashboards<br/>(SRE & RED Metrics)"]
            Alertmanager["🚨 Alertmanager<br/>(Slack & PagerDuty Alerts)"]
        end

        subgraph Production_Namespace ["🏢 Workloads Namespace"]
            Microservice["📦 Microservice Pods<br/>(Auto-scaled via HPA)"]
            Ingress["🌐 NGINX / ALB Ingress Controller<br/>(TLS Terminated)"]
        end
    end

    Developer["👨‍💻 DevOps / SRE Engineer"] -->|"1. Git Push / Merge PR"| Repo
    Repo --->|"2. Pull Desired State"| ArgoController
    ArgoController -->|"3. Automated Sync & Heal"| RootApp
    RootApp -->|"4. Orchestrate Child Apps"| Microservice & Prometheus
    Prometheus -->|"5. Scrape ServiceMonitors"| Microservice
    Grafana -->|"6. Query Visualizations"| Prometheus
    Alertmanager -.->|"7. Trigger Incident Notification"| PagerDuty["📱 PagerDuty / Slack"]
```

---

## ✨ Key GitOps & SRE Highlights

| Feature | Implementation | Engineering Benefit |
| :--- | :--- | :--- |
| **👑 App-of-Apps Pattern** | A single root ArgoCD Application (`root-application.yaml`) manages all child microservices and infrastructure tools. | 1-click cluster bootstrap and clean multi-tenant management. |
| **🤖 Self-Healing & Auto-Sync** | Configured with `prune: true` and `selfHeal: true`. Any manual `kubectl edit` in the cluster is automatically reverted within 3 minutes. | Prevents configuration drift and unauthorized production alterations. |
| **📈 RED & USE Observability** | Automated deployment of **Prometheus ServiceMonitors** monitoring Request rate, Errors, and Duration (RED metrics), plus Node CPU/Memory utilization (USE metrics). | Immediate visibility into system health and SLO/SLA compliance. |
| **⚖️ Automated Scaling (HPA)** | Horizontal Pod Autoscalers dynamically scale replica counts between 2 and 20 pods based on CPU/Memory utilization and custom Prometheus metrics. | High resilience under traffic spikes with zero manual scaling. |

---

## 📂 Repository Structure

```text
├── apps/
│   ├── root-application.yaml        # ArgoCD App-of-Apps bootstrap manifest
│   └── microservices/
│       └── demo-app-chart/          # Production Helm Chart for cloud microservices
│           ├── Chart.yaml           # Helm metadata
│           ├── values.yaml          # Parameterized environment variables & resource limits
│           └── templates/
│               ├── deployment.yaml  # Pod specifications with security contexts & probes
│               ├── service.yaml     # ClusterIP networking
│               ├── ingress.yaml     # ALB/NGINX Ingress routing with TLS cert-manager
│               ├── hpa.yaml         # Horizontal Pod Autoscaler (CPU/Memory scaling)
│               └── servicemonitor.yaml # Prometheus metric scraper configuration
├── monitoring/
│   └── prometheus-grafana-values.yaml # Custom values for kube-prometheus-stack
└── .github/
    └── workflows/
        └── gitops-lint.yml          # Automated CI/CD validation (helm lint, kubeval, pluto)
```

---

## 🛠️ Bootstrap & Installation Guide

### Prerequisites
- A running Kubernetes cluster (EKS, GKE, AKS, or local K3s/Minikube)
- `kubectl` configured to access the cluster
- `helm` CLI installed

### 1. Install ArgoCD in Kubernetes
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for ArgoCD pods to be ready
kubectl wait --for=condition=available deployment/argocd-server -n argocd --timeout=300s
```

### 2. Retrieve Initial Admin Password
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### 3. Deploy the GitOps App-of-Apps Stack
To bootstrap the entire microservice and observability infrastructure with a single command:
```bash
kubectl apply -f apps/root-application.yaml
```
ArgoCD will now automatically pull the Helm charts from this repository, create the necessary namespaces (`monitoring`, `prod-workloads`), and synchronize all Kubernetes resources!

---

## 📊 Observability & Grafana Access
Once synchronized by ArgoCD, access the Grafana dashboard:
```bash
kubectl port-forward svc/prometheus-grafana 3000:80 -n monitoring
```
Open your browser at `http://localhost:3000` (Default credentials: `admin` / `prom-operator-secret`).

---
*Created as part of an Advanced DevOps & Cloud Engineering Portfolio showcase.*
