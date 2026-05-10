# 📘 Installation & Setup

## kubectl Install

**kubectl** သည် Kubernetes cluster နှင့် ချိတ်ဆက်ရန် command-line tool ဖြစ်ပါသည်။

### Linux

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

### macOS

```bash
brew install kubectl
```

### Windows

```powershell
choco install kubernetes-cli
```

### Verify

```bash
kubectl version --client
```

## Local Development Cluster

### Minikube

Minikube သည် single-node cluster ကို local တွင် run ပေးပါသည်။

```bash
# Install
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start cluster
minikube start

# Status
minikube status

# Dashboard
minikube dashboard
```

### kind (Kubernetes in Docker)

Docker container ဖြင့် cluster run လုပ်ပါသည်။

```bash
# Install
go install sigs.k8s.io/kind@latest

# Create cluster
kind create cluster --name my-cluster

# Delete
kind delete cluster --name my-cluster
```

### Docker Desktop

Docker Desktop တွင် built-in Kubernetes ပါဝင်ပါသည်။ Settings → Kubernetes → Enable လုပ်ပါ။

## kubectl Configuration

kubectl သည် `~/.kube/config` file ကို ဖတ်ပါသည်။

```bash
# Current context ကြည့်ခြင်း
kubectl config current-context

# Context ပြောင်းခြင်း
kubectl config use-context minikube

# Cluster များကြည့်ခြင်း
kubectl config get-contexts
```

## ပထမဆုံး Command များ

```bash
# Cluster info
kubectl cluster-info

# Node များကြည့်ခြင်း
kubectl get nodes

# Namespace များကြည့်ခြင်း
kubectl get namespaces
```

---

[◀ ယခင်စာ: Cluster Architecture](02-cluster-architecture.md) | [▶ နောက်စာ: kubectl Basics →](04-kubectl-basics.md)
