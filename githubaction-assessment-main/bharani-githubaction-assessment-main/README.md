# Assessment 4 - End-to-End CI/CD with GitHub Actions + Docker + Kubernetes

This setup runs locally using a **GitHub self-hosted runner** so the workflow can access your local Docker and kind cluster.

## Why self-hosted runner?
GitHub-hosted runners cannot access your local Minikube/kind cluster. A self-hosted runner solves that.

## Prerequisites
- Docker
- kubectl
- kind
- GitHub repository
- Self-hosted GitHub Actions runner installed on your machine

## 1) Create a kind cluster (one time)
```bash
kind create cluster --name devops-lab
```

## 2) Add this project to your GitHub repo
Push `assessment4_github_actions_docker_k8s` to your repository.

## 3) Configure GitHub self-hosted runner
In your GitHub repo:
- Settings -> Actions -> Runners -> New self-hosted runner
- Follow the commands shown by GitHub on your local machine

Make sure the runner has:
- Docker access
- `kubectl` installed
- `kind` installed

## 4) Trigger the workflow
Push to `main` (or run manually from Actions tab).

Workflow path:
- `.github/workflows/local-cicd-kind.yml`

## 5) What the workflow does
1. Checks out code
2. Runs tests
3. Builds Docker image
4. Loads image into kind
5. Applies Kubernetes manifests
6. Updates deployment image tag
7. Verifies `/health` endpoint

## 6) Manual verification (optional)
```bash
kubectl get pods -n gha-demo
kubectl get svc -n gha-demo
kubectl port-forward svc/gha-sample-app -n gha-demo 8083:80
curl http://localhost:8083/health
```

## Optional secrets (only if pushing to Docker Hub)
Add repository secrets:
- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
