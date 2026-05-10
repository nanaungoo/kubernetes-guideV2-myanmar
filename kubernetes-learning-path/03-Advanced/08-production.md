# 📕 Production Best Practices

## Production Readiness Checklist

Kubernetes cluster ကို production အတွက် ready ဖြစ်မဖြစ် စစ်ဆေးရန် —

## High Availability

### Control Plane HA

```yaml
# Multi-master setup
# Load balancer ဖြင့် API server များကို expose
# etcd cluster (3 or 5 nodes)
```

### Pod Disruption Budget (PDB)

Node maintenance အတွင်း minimum available pod count သတ်မှတ်ပေးပါသည် —

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: my-app
```

### Anti-affinity

Pod များကို node အမျိုးမျိုးတွင် spread လုပ်ပါ —

```yaml
spec:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: my-app
          topologyKey: kubernetes.io/hostname
```

## Resource Management

```yaml
# Container တိုင်းအတွက် resource specify
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"

# Namespace quota
# LimitRange default
```

## Security

- RBAC ဖြင့် access control လုပ်ပါ
- NetworkPolicy ဖြင့် traffic isolate လုပ်ပါ
- Pod Security Standards enforce လုပ်ပါ
- Secret management (Vault, sealed-secrets)
- Image scanning (Trivy, Snyk)
- Container image sign (Cosign)

## Monitoring & Alerting

- Prometheus + Grafana stack
- Log aggregation (EFK/Loki)
- Alert rules သတ်မှတ်ပါ
- SLO/SLI define လုပ်ပါ

## Backup & Disaster Recovery

### etcd Backup

```bash
# etcd snapshot
ETCDCTL_API=3 etcdctl snapshot save backup.db
```

### Velero

Cluster backup အတွက် Velero သုံးပါ —

```bash
velero backup create my-backup
velero restore create --from-backup my-backup
```

## Multi-cluster Strategy

```
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│  Primary    │   │  Secondary  │   │  DR         │
│  Cluster    │   │  Cluster    │   │  Cluster    │
│  (Region A) │   │  (Region B) │   │  (Region C) │
└─────────────┘   └─────────────┘   └─────────────┘
```

- DNS-based traffic routing
- State replication
- Failover automation

## Cost Optimization

- Resource request ကို accurate သတ်မှတ်ပါ
- Cluster Autoscaler သုံးပါ
- Spot/Preemptible instances သုံးပါ
- Unused resource များကို ရှင်းပါ
- Namespace quota ထားပါ

## Upgrade Strategy

```
1. Staging cluster တွင် upgrade test
2. etcd backup
3. Control plane upgrade (one at a time)
4. Node upgrade (rolling)
5. Application verify
```

---

[◀ ယခင်စာ: Autoscaling](07-autoscaling.md) | [🏠 ပင်မစာမျက်နှာ](../../README.md)
