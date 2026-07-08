# 🐳 Containerized Microservices Deployment on AKS

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

A multi-service web application containerized with **Docker**, deployed to **Azure Kubernetes Service (AKS)** using **Helm Charts**, with infrastructure provisioned via **Terraform** and real-time monitoring through **Prometheus & Grafana**.

## 🏗️ Architecture

```
┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐
│  Azure       │    │  Azure       │    │    AKS Cluster           │
│  Pipelines   │───▶│  Container   │───▶│  ┌────────┐ ┌────────┐  │
│  (CI/CD)     │    │  Registry    │    │  │ Pod 1  │ │ Pod 2  │  │
└──────────────┘    └──────────────┘    │  │Frontend│ │Backend │  │
                                        │  └────────┘ └────────┘  │
       ┌────────────────────────────────│  ┌────────┐ ┌────────┐  │
       │                                │  │ Pod 3  │ │ Pod 4  │  │
       ▼                                │  │  API   │ │  DB    │  │
┌──────────────┐                        │  └────────┘ └────────┘  │
│  Terraform   │                        └──────────────────────────┘
│  (IaC)       │                                    │
└──────────────┘                        ┌───────────▼───────────┐
                                        │ Prometheus + Grafana  │
                                        │ (Monitoring Stack)    │
                                        └───────────────────────┘
```

## ✨ Features

- **Multi-Stage Dockerfiles** — Optimized container images for minimal size and fast startup
- **Helm Charts** — Templated, repeatable Kubernetes deployments with parameterized values
- **Azure Container Registry** — Automated image tagging and push via Azure Pipelines
- **Terraform IaC** — AKS cluster and networking infrastructure provisioned as code
- **Monitoring Stack** — Prometheus metrics collection + Grafana dashboards for real-time visibility
- **Zero-Downtime Deployments** — Rolling updates and canary deployment strategies

## 🛠️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Containers** | Docker, Multi-Stage Builds |
| **Orchestration** | Kubernetes, Azure Kubernetes Service (AKS) |
| **Registry** | Azure Container Registry (ACR) |
| **Packaging** | Helm Charts |
| **IaC** | Terraform |
| **CI/CD** | Azure Pipelines |
| **Monitoring** | Prometheus, Grafana |

## 📂 Project Structure

```
├── services/
│   ├── frontend/
│   │   ├── Dockerfile              # Multi-stage build
│   │   └── src/
│   ├── backend/
│   │   ├── Dockerfile
│   │   └── src/
│   └── api-gateway/
│       ├── Dockerfile
│       └── src/
├── helm/
│   └── microservices/
│       ├── Chart.yaml
│       ├── values.yaml             # Default values
│       ├── values-dev.yaml         # Dev overrides
│       ├── values-prod.yaml        # Prod overrides
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           └── ingress.yaml
├── terraform/
│   ├── main.tf                     # AKS cluster definition
│   ├── variables.tf
│   ├── outputs.tf
│   └── networking.tf
├── monitoring/
│   ├── prometheus-config.yaml
│   └── grafana-dashboards/
├── azure-pipelines.yml
└── README.md
```

## 🚀 Deployment Strategies

```
Rolling Update                    Canary Deployment
┌─────────┐                      ┌─────────┐
│ v1 → v2 │ (gradual)           │ 90% v1  │
│ v1 → v2 │                     │ 10% v2  │ ← test traffic
│ v1 → v2 │                     │         │
└─────────┘                      └─────────┘
Zero-downtime guaranteed          Risk-controlled rollout
```

## 📖 Quick Start

```bash
# 1. Provision AKS with Terraform
cd terraform/
terraform init && terraform apply

# 2. Build & push images to ACR
az acr build --registry myacr --image frontend:v1 services/frontend/

# 3. Deploy with Helm
helm upgrade --install microservices helm/microservices/ -f helm/microservices/values-dev.yaml

# 4. Access Grafana dashboard
kubectl port-forward svc/grafana 3000:3000
```

---

**Author:** [Rasabathula Sahasra](https://github.com/rsahasra2009) | DevOps Engineer
