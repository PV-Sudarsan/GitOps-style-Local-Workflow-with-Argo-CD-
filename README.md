# GitOps-style Local Workflow with Argo CD (Optional)

This package includes manifests and an Argo CD Application resource to simulate GitOps locally.

## What you need
- Docker
- kubectl
- Minikube or kind
- Argo CD CLI (optional but useful)

## 1) Create local Kubernetes cluster (example with kind)
```bash
kind create cluster --name gitops-lab
```

## 2) Install Argo CD
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

Wait until pods are Running.

## 3) Build and load the sample app image
```bash
cd assessment3_gitops_argocd_local
docker build -t local/gitops-app:v1 ./app
kind load docker-image local/gitops-app:v1 --name gitops-lab
```

## 4) Push this folder to your Git repo
Argo CD watches a Git repo, so push the contents to your GitHub repository.

## 5) Update Argo CD Application manifest
Edit `argocd/application.yaml` and replace:
- `repoURL`
- `targetRevision` (if your branch is not `main`)
- `path` (if you moved the folder)

## 6) Apply the Argo CD Application
```bash
kubectl apply -f argocd/application.yaml
kubectl get applications -n argocd
```

## 7) Access Argo CD UI
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
Open:
- `https://localhost:8080`

Get admin password:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo
```

## 8) Verify deployed app
```bash
kubectl get pods -n gitops-demo
kubectl port-forward svc/gitops-app -n gitops-demo 8082:80
curl http://localhost:8082/health
```

## 9) GitOps change test
Edit `manifests/deployment.yaml` (for example replicas `1` -> `2`) and push to Git. Argo CD will sync automatically.
