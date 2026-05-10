# 📕 Auto-scaling

## Auto-scaling ဆိုတာ ဘာလဲ

Kubernetes တွင် auto-scaling အမျိုးအစား ၃ မျိုးရှိပါသည် —

```
┌─────────────────────────────────────────┐
│            Cluster Autoscaler           │  ← Node အရေအတွက်
├─────────────────────────────────────────┤
│     Horizontal Pod Autoscaler (HPA)     │  ← Pod အရေအတွက်
├─────────────────────────────────────────┤
│      Vertical Pod Autoscaler (VPA)      │  ← Pod resource size
└─────────────────────────────────────────┘
```

## HPA (Horizontal Pod Autoscaler)

Pod အရေအတွက်ကို CPU/Memory usage အလိုက် auto-scale လုပ်ပေးပါသည်။

### Metrics Server Install

HPA အတွက် metrics server လိုပါသည် —

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### HPA ဖန်တီးခြင်း

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
```

### Command ဖြင့်

```bash
# ဖန်တီး
kubectl autoscale deployment my-app --min=2 --max=10 --cpu-percent=70

# ကြည့်ခြင်း
kubectl get hpa
kubectl describe hpa my-app-hpa
```

### Custom Metrics

```yaml
metrics:
- type: Pods
  pods:
    metric:
      name: requests_per_second
    target:
      type: AverageValue
      averageValue: "1000"
```

## VPA (Vertical Pod Autoscaler)

Pod ၏ CPU/Memory request ကို auto-adjust လုပ်ပေးပါသည်။

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: app
      minAllowed:
        cpu: 100m
        memory: 64Mi
      maxAllowed:
        cpu: 2
        memory: 2Gi
```

> ⚠️ VPA သည် Pod restart လုပ်ပါသည်။ HPA နှင့် တပြိုင်နက် မသုံးပါနှင့်။

## Cluster Autoscaler

Node အရေအတွက်ကို auto-scale လုပ်ပေးပါသည်။

### Cloud Provider Setup

**AWS** —

```bash
# Auto Scaling Group ဖြင့်
# Cluster Autoscaler deployment
kubectl apply -f cluster-autoscaler.yaml
```

```yaml
spec:
  containers:
  - name: cluster-autoscaler
    image: k8s.gcr.io/autoscaling/cluster-autoscaler:v1.28.0
    command:
    - ./cluster-autoscaler
    - --v=4
    - --cloud-provider=aws
    - --skip-nodes-with-local-storage=false
    - --expander=least-waste
    - --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/my-cluster
```

### Karpenter (AWS)

Modern alternative to Cluster Autoscaler —

```bash
helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter \
  --version v0.30.0 \
  --namespace karpenter --create-namespace
```

## Scaling Best Practices

- HPA min replicas ≥ 2 (availability)
- Stabilization window ထားပါ (flapping ကာကွယ်ရန်)
- Resource request ကို accurate သတ်မှတ်ပါ
- PDB (PodDisruptionBudget) ထားပါ
- Custom metrics ဖြင့် business logic scale လုပ်ပါ

---

[◀ ယခင်စာ: CI/CD & GitOps](06-cicd-gitops.md) | [▶ နောက်စာ: Production Best Practices →](08-production.md)
