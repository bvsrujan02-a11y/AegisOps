# AegisOps — GitOps & Canary Continuous Delivery on Kubernetes

Declarative GitOps delivery pipeline combining Terraform infrastructure provisioning, Helm packaging, Argo CD pull reconciliation, and Argo Rollouts canary deployments with Prometheus observability.

## Architecture Overview

```mermaid
flowchart LR
    Dev[Developer Push] --> GHA[GitHub Actions CI<br/>Unit Tests + Trivy Scan]
    GHA --> Registry[(Container Registry)]
    GHA --> GitOps[(GitOps Manifests<br/>Helm / Kustomize)]
    GitOps -->|Pull Sync| ArgoCD[Argo CD]
    ArgoCD --> Rollouts[Argo Rollouts<br/>Canary 20% -> 50% -> 100%]
    Rollouts --> K8s[Kubernetes Cluster]
    K8s --> Prom[Prometheus + cAdvisor<br/>HTTP 5xx Gate]
    Prom -->|Auto-Rollback if Error > 1%| Rollouts
```

## Tech Stack
* **Infrastructure as Code:** Terraform (HCL)
* **Containerization & Orchestration:** Docker, Kubernetes (Minikube / EKS), Helm
* **GitOps & Progressive Delivery:** Argo CD, Argo Rollouts
* **Monitoring:** Prometheus, Node Exporter, cAdvisor

## Quickstart & Verification

```bash
# 1. Verify Argo CD application synchronization
kubectl get applications -n argocd

# 2. Check active pods and canary rollout health
kubectl get pods -n aegis-dev
kubectl argo rollouts get rollout aegis-service -n aegis-dev
```
