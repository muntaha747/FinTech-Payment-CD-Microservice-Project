<div align="center">

# 🚀 FinTech Payment Service — CD (GitOps)

### Helm chart + Argo CD ApplicationSet deploying the Payment Service to five environments with blue-green rollouts and a manual-sync release.

![Helm](https://img.shields.io/badge/Helm-chart-0F1689?style=for-the-badge&logo=helm) ![Argo CD](https://img.shields.io/badge/Argo%20CD-ApplicationSet-EF7B4D?style=for-the-badge&logo=argo) ![Rollouts](https://img.shields.io/badge/Rollouts-blue-green-7C3AED?style=for-the-badge) ![Vault](https://img.shields.io/badge/Vault-secrets-FFEC6E?style=for-the-badge&logo=vault)

</div>

---

## 📖 Overview

This repo is the GitOps source of truth for deploying the Payment Service. One Helm chart serves all five environments; an Argo CD ApplicationSet generates one Application per environment into `payment-<env>` namespaces. Deployments use Argo Rollouts blue-green with manual promotion, Vault-delivered database secrets, and MySQL (`paymentdb`) through an ExternalName service.

## 🏗️ Architecture

![Architecture](docs/diagrams/payment-gitops-deployment.svg)

## 🔄 How It Works

1. CI pushes a new image to ECR and triggers `deploy.yml` in this repo.
2. The workflow updates the image tag in `envs/<env>/values.yaml` and commits.
3. Argo CD detects the Git change and syncs the environment (auto-sync except release).
4. Argo Rollouts creates the preview ReplicaSet behind `payment-preview-svc`.
5. A human promotes the preview; the active service `payment-svc` switches traffic.
6. Rollback is one Rollouts `undo` — in release it sticks because auto-sync and selfHeal are off.

## 🧰 Tech Stack

| Component | Technology |
|---|---|
| Packaging | Helm chart (`mychart/`) |
| GitOps | Argo CD ApplicationSet |
| Delivery | Argo Rollouts blue-green |
| Secrets | Vault + Vault Secrets Operator |
| Database | MySQL `paymentdb` via `mysql-svc` |
| Scaling | HPA 1–5 pods, memory 70% |

## 📁 Repository Structure

```text
mychart/                         Helm chart (Rollout, Service, ConfigMap, HPA, policies)
envs/<env>/values.yaml           per-environment image tag + NodePort
payment-microservice-applicationset.yaml  AppProject + ApplicationSet
.github/workflows/deploy.yml     receives image tag from CI
```

## ⚙️ Environments & Configuration

| Environment | Namespace | NodePort | Sync |
|---|---|---|---|
| `functional` | payment-functional | 30015 | auto-sync + selfHeal |
| `integration` | payment-integration | 30016 | auto-sync + selfHeal |
| `regression` | payment-regression | 30017 | auto-sync + selfHeal |
| `uat` | payment-uat | 30018 | auto-sync + selfHeal |
| `release` | payment-release | 30019 | manual sync, selfHeal OFF |

## 🚀 CI/CD & GitOps Flow

![Flow](docs/diagrams/release-safety-model.svg)

Every environment auto-syncs with prune + selfHeal **except release**, which is manual-sync only with selfHeal off — production changes always need a human. `ignoreDifferences` stops Argo CD fighting Rollouts service selectors and HPA replica counts.

## 🔐 Security

Default-deny NetworkPolicy with explicit allows (DNS, MySQL 3306, Vault 8200), ResourceQuota per namespace, DB credentials only from Vault (`secret/payment/rds`), ECR image pull secret, non-root distroless image.

## 📊 Observability

ServiceMonitor scraping `/metrics`, liveness `/healthz`, readiness `/readyz`, Grafana dashboards via kube-prometheus-stack.

## 🏁 Getting Started

```bash
kubectl apply -f payment-microservice-applicationset.yaml
kubectl argo rollouts get rollout payment -n payment-functional --watch
```

## 🏆 Project Highlights

- ⭐ Five environments from one chart and one ApplicationSet
- ⭐ Blue-green with manual promotion — zero-downtime releases
- ⭐ Release environment protected: no auto-sync, no selfHeal
- ⭐ Rollback through Argo Rollouts, not pipeline hacks

---

<div align="center">

**Part of the FinTech Enterprise Platform** — microservices, GitOps delivery, and a full Kubernetes platform, built end to end.

</div>
