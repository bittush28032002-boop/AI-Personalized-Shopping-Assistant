# AI Personalized Shopping Assistant - Industry Standard Deployment

This project follows a modern **DevSecOps** and **GitOps** architecture for high scalability, security, and observability.

## 🏗️ Architecture Diagram

```mermaid
graph TD
    User[User Browser] -->|HTTPS| Ingress[K8s Ingress]
    Ingress -->|Route| Service[AI Shop Service]
    Service -->|Load Balance| Pods[Deployment Pods]
    
    subgraph "Kubernetes Cluster (Kind)"
        Pods -->|Auth/Data| Firebase[Firebase Cloud]
        Pods -->|AI Logic| Gemini[Google Gemini API]
    end

    subgraph "CI/CD Pipeline (GitHub Actions)"
        Code[Git Repo] -->|Push| CI[Build & Test]
        CI -->|Trivy| Sec1[Image Scan]
        CI -->|SonarQube| Sec2[SAST]
        CI -->|Docker Push| Registry[Container Registry]
    end

    subgraph "GitOps (ArgoCD)"
        Registry -->|Webhook| Argo[ArgoCD]
        Argo -->|Sync| K8s[K8s Cluster]
    end

    subgraph "Monitoring"
        Prom[Prometheus] -->|Scrape| Pods
        Grafana[Grafana] -->|Visualize| Prom
    end
```

## 🚀 Step-by-Step Deployment Instructions

### 1. Prerequisites
- Docker & Kind installed
- Kubectl installed
- ArgoCD CLI

### 2. Local Cluster Setup
```bash
# Create a Kind cluster
kind create cluster --name ai-shop

# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 3. Build & Security Scan
```bash
# Build the image
docker build -t ai-shop-assistant:latest .

# Run security scans
chmod +x scripts/security-scan.sh
./scripts/security-scan.sh
```

### 4. GitOps Deployment (ArgoCD)
1. Push your code to a Git repository.
2. Create an ArgoCD Application:
```bash
argocd app create ai-shop \
    --repo https://github.com/youruser/ai-shop-assistant.git \
    --path k8s \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace default
```

### 5. Monitoring
- **Prometheus**: Scrapes `/metrics` endpoint from the Express server.
- **Grafana**: Dashboard imported from `monitoring/grafana-dashboard.json`.

## 🤖 CI/CD Pipeline (GitHub Actions)

The project includes a comprehensive GitHub Actions workflow (`.github/workflows/main.yml`) that automates the entire lifecycle:

1.  **Build & Test**: Installs dependencies, lints, and builds the app.
2.  **Security Scans**:
    *   **GitLeaks**: Scans for secrets.
    *   **Trivy**: Scans the filesystem for vulnerabilities.
    *   **SonarQube**: Static analysis for code quality.
3.  **Docker Build**: Builds and pushes the production image to Docker Hub.
4.  **GitOps Sync**: Updates the Kubernetes manifests in the `k8s/` directory, which triggers **ArgoCD** to sync the cluster.

### Required Secrets for GitHub Actions:
- `DOCKERHUB_USERNAME`: Your Docker Hub username.
- `DOCKERHUB_TOKEN`: Your Docker Hub personal access token.
- `SONAR_TOKEN`: Token from SonarQube.
- `SONAR_HOST_URL`: URL of your SonarQube instance.

## 🔐 Security Features
- **GitLeaks**: Prevents hardcoded secrets in commits.
- **Trivy**: Scans the base image for vulnerabilities.
- **SonarQube**: Deep code quality and security analysis.
- **OWASP ZAP**: Automated penetration testing on the running service.

## 🛠️ Tech Stack
- **Frontend**: React 19 + Tailwind CSS
- **Backend**: Express.js
- **Database**: Firebase Firestore
- **Orchestration**: Kubernetes (Kind)
- **GitOps**: ArgoCD
- **Monitoring**: Prometheus & Grafana
