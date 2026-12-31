# 🔄 CI/CD Pipelines & GitOps Portfolio

An end-to-end DevOps repository showcasing automated Continuous Integration (CI) with Jenkins, immutable Docker image delivery to Docker Hub, and declarative GitOps Continuous Deployment (CD) on Kubernetes using ArgoCD. Built as part of a professional DevOps engineering workflow utilizing strict execution guardrails, credential-scoped authentication, and zero-drift state reconciliation.

---

## 🗺️ Portfolio Architecture & Sub-Projects

```text
CI-CD-Pipelines/
├── .github/
│   └── workflows/
│       └── flask-app.yml
├── argocd/
│   └── application.yaml
├── docs/
│   ├── actions-success.png
│   ├── argocd-sync-success.jpeg
│   └── jenkins-build-success.png
├── jenkins/
│   ├── Jenkinsfile
│   └── README.md
├── k8s/
│   ├── deployment.yaml
│   ├── manifest.yml
│   └── service.yaml
├── app.py
└── Dockerfile
```

- **Root Application Files (`app.py`, `Dockerfile`):** Python Flask service and container build definition at the repository root used for image builds and CI/CD verification.
- **`jenkins/`:** Declarative CI pipeline automation for Flask application builds and Docker Hub delivery.
  - `jenkins/Jenkinsfile`: Declarative pipeline defining execution guardrails, metadata generation, artifact validation, Docker build, credential-scoped push (`abbasalamin/myimages`), and post cleanup.
  - `jenkins/README.md`: Detailed technical reference for stages, tags, credentials, and troubleshooting.
- **`k8s/`:** Declarative Kubernetes workload manifests tracked by ArgoCD.
  - `k8s/deployment.yaml`: Lightweight Nginx deployment controller (`nginx:alpine`) configured for rapid rollout and low resource overhead (`web-app`).
  - `k8s/service.yaml`: Internal ClusterIP service exposing the workload on port `80`.
  - `k8s/manifest.yml`: Consolidated Flask manifest (Namespace `web-app`, Deployment `web-app`, Service `flask-svc` on port `5000`).
- **`argocd/`:** GitOps application definition and automated synchronization configuration.
  - `argocd/application.yaml`: ArgoCD Application manifest (`argo-app`) targeting the `web-app` namespace with Auto-Sync, Prune, and Self-Heal policies enabled.
- **`docs/`:** Verification evidence and deployment artifacts.
  - `docs/actions-success.png`: GitHub Actions pipeline run confirmation.
  - `docs/argocd-sync-success.jpeg`: Live ArgoCD dashboard screenshot confirming `Healthy` and `Synced` state.
  - `docs/jenkins-build-success.png`: Jenkins CI build and push confirmation.
- **`.github/workflows/`:** GitHub Actions CI/CD workflow for Flask build, Docker Hub push, and ephemeral `kind` deployment/verification.
  - `.github/workflows/flask-app.yml`: Builds and pushes `<DOCKER_USER>/flask-app` (`<RUN_NUMBER>-<SHORT_SHA>` and `latest`), spins up a `kind` cluster, applies `k8s/manifest.yml`, verifies rollout, and cleans up.

---

## 🛠️ Core Concepts & Methodologies Implemented

- **Declarative CI & Immutable Delivery (Jenkins):** Automated checkout, fail-fast validation, commit-aware image tagging (`<BUILD_NUMBER>-<SHORT_SHA>`), credential-scoped Docker Hub push over `stdin`, and strict `post.always` cleanup.
- **Execution Guardrails:** Enforcing `timestamps`, `disableConcurrentBuilds`, `timeout`, and `buildDiscarder` directly inside the `Jenkinsfile` for reliable, repeatable builds.
- **Declarative GitOps Workflow (ArgoCD):**
  - **Auto-Sync:** Automatically detects commits pushed to the `k8s/` path on `main` and applies changes to the target cluster.
  - **Self-Heal:** Continuously monitors live cluster manifests and automatically reverts unauthorized manual changes back to the Git state.
  - **Prune Resources:** Safely cleans up orphaned Kubernetes resources once removed from the repository.
- **Namespace Standardization & Zero-Drift Observability:**
  - Aligning `metadata.namespace` across manifests and ArgoCD destination settings (`web-app`) to prevent synchronization conflicts and `Resource not found` errors.
  - Tracking application health (`Healthy`), sync status (`Synced`), and revision commits (`cdcad30`) directly from the ArgoCD UI and CLI.
- **Ephemeral CI/CD Verification (GitHub Actions + `kind`):** Builds and pushes immutable Flask tags, loads the image into a temporary `kind` cluster (`helm/kind-action@v1`), applies `k8s/manifest.yml`, verifies rollout status, and tears down the cluster automatically.

---

## 📂 Featured Workloads & Modules Breakdown

### 1️⃣ `jenkins` — Declarative CI Pipeline
- **Description:** Automates checkout, artifact validation, Docker build (`--pull`), immutable tagging (`${BUILD_NUMBER}-${SHORT_SHA}`), and credential-scoped push to Docker Hub (`abbasalamin/myimages`) on `main`.
- **Path:** `./jenkins/`
- **Technical Reference:** `jenkins/README.md` (stages, credentials, guardrails, and troubleshooting).

### 2️⃣ `k8s` — Target Kubernetes Workloads
- **Description:** Contains the declarative manifests continuously monitored and reconciled by ArgoCD, paired with the root `app.py` and `Dockerfile` build context.
- **Path:** `./k8s/` (build context at repository root: `./app.py`, `./Dockerfile`)
- **Key Files:** `deployment.yaml`, `service.yaml`, `manifest.yml`
- **Key Configurations:**
  - **Images:** `nginx:alpine`, `flask-app`
  - **Target Namespaces:** `web-app` (verify `argocd/application.yaml` matches `destination.namespace`)
  - **Service Exposure:** `ClusterIP` (`80 -> 80`, `5000 -> 5000`)

### 3️⃣ `argocd` — GitOps Controller Configuration
- **Description:** Defines the ArgoCD Application resource linking the GitHub repository to the local Kubernetes cluster (`https://kubernetes.default.svc`).
- **Path:** `./argocd/`
- **Key Components:**
  - **Application Name:** `argo-app`
  - **Repository URL:** `https://github.com/Abbas-Alamin/CI-CD-Pipelines.git`
  - **Target Revision:** `main`
  - **Tracked Path:** `k8s`
  - **Sync Policy:** Automated (`prune: true`, `selfHeal: true`)

### 4️⃣ `.github/workflows` — GitHub Actions CI/CD & `kind` Verification
- **Description:** Automates Flask image build, immutable tagging (`<RUN_NUMBER>-<SHORT_SHA>` and `latest`), credential-scoped Docker Hub push (`DOCKER_USER` / `DOCKER_PAT`), ephemeral `kind` cluster deployment via `k8s/manifest.yml`, rollout verification, and cleanup on `main` or `workflow_dispatch`.
- **Path:** `./.github/workflows/`
- **Key Configurations:**
  - **Image:** `<DOCKER_USER>/flask-app` (port `5000`, `imagePullPolicy: IfNotPresent`)
  - **Target Namespace:** `web-app`
  - **Service Exposure:** `ClusterIP` (`flask-svc`, `5000 -> 5000`)

### 5️⃣ `docs` — CI/CD & GitOps Verification
- **Description:** Houses visual evidence confirming successful Jenkins CI builds, GitHub Actions verification, and ArgoCD GitOps reconciliation.
- **Path:** `./docs/`

| Stage / Check | Evidence |
| :--- | :--- |
| Jenkins CI Pipeline Success | ![Jenkins Build Success](docs/jenkins-build-success.png) |
| ArgoCD Sync & Health Status | ![ArgoCD Sync Success](docs/argocd-sync-success.jpeg) |
| GitHub Actions CI/CD Verification | ![GitHub Actions Success](docs/actions-success.png) |

---

## 🚀 Quick Start Guide

### Prerequisites
- Jenkins server/agent with Docker CLI and socket permissions (`dockerhub-cred` configured).
- Active Kubernetes cluster (`kind`, Minikube, or lab environment).
- ArgoCD installed in the `argocd` namespace and `kubectl` CLI configured.

### 1. Run & Verify Jenkins CI Pipeline
1. Trigger a build on branch `main`.
2. Confirm **Compute Metadata & Validate** prints `<BUILD_NUMBER>-<SHORT_SHA>`.
3. Confirm **Push to Docker Hub** logs in via `stdin` and pushes both `${IMAGE_TAG}` and `latest`.
4. Confirm `post.always` logs out and cleans the workspace.

### 2. Deploy & Verify ArgoCD GitOps Workflow
```bash
# Apply the ArgoCD Application Manifest
kubectl apply -f [https://raw.githubusercontent.com/Abbas-Alamin/CI-CD-Pipelines/main/argocd/application.yaml](https://raw.githubusercontent.com/Abbas-Alamin/CI-CD-Pipelines/main/argocd/application.yaml)

# Verify ArgoCD Sync & Health Status
kubectl get applications -n argocd

# Verify Deployed Workloads in the Cluster
kubectl get deploy,svc,pods -n web-app

# Troubleshoot Stuck Sync Operation (If Needed)
kubectl -n argocd patch application argo-app --type merge -p '{"operation": null}'
```

### 3. Run & Verify GitHub Actions CI/CD Pipeline
1. Trigger the `flask-app.yml` workflow via `workflow_dispatch` or a push to `main`.
2. Confirm Docker build, immutable tag generation (`<RUN_NUMBER>-<SHORT_SHA>`), and Docker Hub push succeed.
3. Confirm the ephemeral `kind` cluster spins up, applies `k8s/manifest.yml`, and passes rollout verification.
4. Confirm workflow cleanup completes without leftover cluster resources.
