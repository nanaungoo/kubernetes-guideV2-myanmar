# 📕 CI/CD & GitOps

## GitOps ဆိုတာ ဘာလဲ

**GitOps** သည် Git repository ကို infrastructure နှင့် application ၏ single source of truth အဖြစ် သုံးသော practice ဖြစ်ပါသည်။ Git ထဲကို push လုပ်လျှင် cluster ကို automatic sync လုပ်ပေးပါသည်။

## CI/CD Pipeline

```
Developer → Git Push → CI Build → Container Image → GitOps Repo → K8s Cluster
```

## ArgoCD

**ArgoCD** သည် GitOps tool ဖြစ်ပြီး Git repo မှ K8s cluster ကို sync လုပ်ပေးပါသည်။

### Install

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### Application ဖန်တီးခြင်း

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/k8s-manifests.git
    targetRevision: HEAD
    path: production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### ArgoCD Commands

```bash
# App list
argocd app list

# Sync
argocd app sync my-app

# Status
argocd app get my-app
```

## Flux

**Flux** သည် CNCF GitOps tool ဖြစ်ပါသည်။

```bash
# Install
flux install

# Source ဖန်တီး
flux create source git my-app \
  --url=https://github.com/org/k8s-manifests \
  --branch=main

# Kustomization ဖန်တီး
flux create kustomization my-app \
  --source=my-app \
  --path="./production" \
  --prune=true
```

## GitHub Actions + K8s

```yaml
name: Deploy to K8s
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    - name: Build Image
      run: |
        docker build -t my-app:${{ github.sha }} .
        docker push my-app:${{ github.sha }}

    - name: Update Manifest
      run: |
        kubectl set image deployment/my-app \
          my-app=my-app:${{ github.sha }}

    - name: Deploy
      uses: Azure/k8s-deploy@v4
      with:
        manifests: k8s/
        images: my-app:${{ github.sha }}
```

## GitOps Best Practices

- Git repo ကို single source of truth အဖြစ် သုံးပါ
- PR review workflow ထားပါ
- Automated sync ဖွင့်ပါ (self-heal, prune)
- Environment အလိုက် branch/directory ခွဲပါ
- Secret ကို sealed-secret သို့မဟုတ် external secret manager သုံးပါ

---

[◀ ယခင်စာ: Monitoring](05-monitoring.md) | [▶ နောက်စာ: Autoscaling →](07-autoscaling.md)
