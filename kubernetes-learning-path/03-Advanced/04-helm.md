# 📕 Helm Charts

## Helm ဆိုတာ ဘာလဲ

**Helm** သည် Kubernetes package manager ဖြစ်ပါသည်။ Application များကို **Chart** (package) အဖြစ် bundle လုပ်ပြီး install, upgrade, manage လုပ်ပေးပါသည်။

## Helm Concepts

| Concept | ဖော်ပြချက် |
|---------|---------|
| **Chart** | Kubernetes resource package |
| **Release** | Chart ၏ running instance |
| **Repository** | Chart များ သိမ်းထားသော နေရာ |
| **Values** | Chart configuration values |

## Helm Install

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

## Chart Install

```bash
# Repository add
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Chart install
helm install my-release bitnami/nginx

# Custom values
helm install my-release bitnami/nginx \
  --set replicaCount=3 \
  --set service.type=LoadBalancer

# Values file ဖြင့်
helm install my-release bitnami/nginx -f values.yaml
```

## Helm Commands

```bash
# Release list
helm list

# Release status
helm status my-release

# Upgrade
helm upgrade my-release bitnami/nginx --set replicaCount=5

# Rollback
helm rollback my-release 1

# Uninstall
helm uninstall my-release

# Chart search
helm search repo nginx

# Chart values ကြည့်ခြင်း
helm show values bitnami/nginx
```

## Chart Structure

```
my-chart/
├── Chart.yaml          # Chart metadata
├── values.yaml         # Default values
├── templates/          # K8s manifest templates
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── _helpers.tpl
├── charts/             # Sub-charts
└── README.md
```

## Chart.yaml

```yaml
apiVersion: v2
name: my-app
description: My application chart
type: application
version: 1.0.0        # Chart version
appVersion: "2.0.0"    # App version
```

## Template Syntax

Go template ဖြင့် K8s manifest ကို dynamic generate လုပ်ပါသည် —

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-chart.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

## values.yaml

```yaml
replicaCount: 3

image:
  repository: nginx
  tag: "1.14.2"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  hosts:
  - host: app.example.com
    paths:
    - path: /
```

## Chart ဖန်တီးခြင်း

```bash
# Scaffold
helm create my-chart

# Lint
helm lint my-chart

# Template render
helm template my-chart

# Package
helm package my-chart

# Install local chart
helm install my-release ./my-chart
```

## Helm Best Practices

- Chart version ကို semver သုံးပါ
- values.yaml တွင် sensible default ထားပါ
- `_helpers.tpl` ဖြင့် template reuse လုပ်ပါ
- NOTES.txt ဖြင့် post-install message ပေးပါ

---

[◀ ယခင်စာ: CRD](03-crd.md) | [▶ နောက်စာ: Monitoring →](05-monitoring.md)
