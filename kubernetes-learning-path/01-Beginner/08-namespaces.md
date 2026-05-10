# 📘 Namespace

## Namespace ဆိုတာ ဘာလဲ

**Namespace** သည် cluster တစ်ခုထဲတွင် resource များကို အုပ်စုခွဲရန် mechanism ဖြစ်ပါသည်။ Team အမျိုးမျိုး သို့မဟုတ် environment (dev, staging, prod) အမျိုးမျိုးအတွက် သုံးပါသည်။

## Default Namespaces

| Namespace | ရည်ရွယ်ချက် |
|-----------|-----------|
| `default` | Resource မသတ်မှတ်လျှင် ဒီမှာ ရောက်ပါသည် |
| `kube-system` | Kubernetes system components |
| `kube-public` | Public access resources |
| `kube-node-lease` | Node heartbeat data |

## Namespace ဖန်တီးခြင်း

```bash
# Command ဖြင့်
kubectl create namespace development

# YAML ဖြင့်
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: development
  labels:
    env: dev
EOF
```

## Namespace သုံးခြင်း

```bash
# Namespace specify
kubectl get pods -n development
kubectl apply -f manifest.yaml -n development

# Default namespace set
kubectl config set-context --current --namespace=development
```

## Resource Quota

Namespace အတွက် resource limit သတ်မှတ်ပေးပါသည် —

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: development
spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
```

## Limit Range

Container အတွက် default resource limit —

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: development
spec:
  limits:
  - default:
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    type: Container
```

## Namespace Isolation

Network policy ဖြင့် namespace ကြား traffic ကို ထိန်းချုပ်နိုင်ပါသည်။

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-from-other-namespaces
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector: {}
```

## Namespace Best Practices

- Environment အလိုက် namespace ခွဲပါ (dev, staging, prod)
- Team အလိုက် namespace ခွဲပါ
- Resource quota ထားပါ
- RBAC ဖြင့် access control လုပ်ပါ
- Namespace-scoped resource များ: Pod, Service, Deployment, ConfigMap
- Cluster-scoped resource များ: Node, PersistentVolume, ClusterRole

---

[◀ ယခင်စာ: Services](07-services.md) | [▶ နောက်စာ: ConfigMap & Secret →](../../02-Intermediate/01-configmap-secret.md)
