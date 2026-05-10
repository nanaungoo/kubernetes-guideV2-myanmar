# 📕 Monitoring & Logging

## Monitoring ဘာကြောင့် အရေးကြီးလဲ

Production Kubernetes cluster တွင် resource usage, application health, alert များကို စောင့်ကြည့်ရပါမည်။

## Metrics Server

**Metrics Server** သည် cluster-level resource metrics စုဆောင်းပေးပါသည်။ HPA (Horizontal Pod Autoscaler) အတွက် လိုပါသည်။

```bash
# Install
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# သုံးခြင်း
kubectl top nodes
kubectl top pods
```

## Prometheus + Grafana

### Prometheus

Metrics collection, alerting အတွက် standard tool —

```bash
# Helm ဖြင့် install
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack
```

### Grafana

Dashboard, visualization tool —

- CPU/Memory usage
- Pod status
- Network traffic
- Custom application metrics

### Prometheus Metrics

```yaml
# ServiceMonitor (Prometheus Operator)
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
spec:
  selector:
    matchLabels:
      app: my-app
  endpoints:
  - port: metrics
    interval: 15s
```

Application တွင် `/metrics` endpoint expose လုပ်ပါ။

## Logging

### EFK Stack

| Component | ရည်ရွယ်ချက် |
|-----------|-----------|
| **Elasticsearch** | Log storage, search |
| **Fluentd/Fluent Bit** | Log collection, forwarding |
| **Kibana** | Log visualization |

```bash
# Fluentd DaemonSet (node တိုင်းမှ log စု)
kubectl apply -f fluentd-daemonset.yaml
```

### Loki + Grafana

Lightweight logging stack —

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack
```

## kubectl ဖြင့် Debug

```bash
# Pod events
kubectl describe pod my-pod

# Pod logs
kubectl logs my-pod -f
kubectl logs my-pod --previous

# Container exec
kubectl exec -it my-pod -- /bin/sh

# Resource usage
kubectl top pods -n my-namespace

# Node conditions
kubectl describe node my-node
```

## Health Checks

### Liveness Probe

Container အသက်ရှင်မရှင် check —

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

### Readiness Probe

Traffic လက်ခံနိုင်/မနိုင် check —

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 3
```

### Startup Probe

Application start ပြီး/မပြီး check —

```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 30
  periodSeconds: 5
```

---

[◀ ယခင်စာ: Helm](04-helm.md) | [▶ နောက်စာ: CI/CD & GitOps →](06-cicd-gitops.md)
