# 📕 Custom Resource (CRD)

## CRD ဆိုတာ ဘာလဲ

**CustomResourceDefinition (CRD)** ဖြင့် Kubernetes API ကို extend လုပ်နိုင်ပါသည်။ Built-in resource (Pod, Service) မဟုတ်သော custom resource type ဖန်တီးနိုင်ပါသည်။

## CRD Definition

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backups.mycompany.com
spec:
  group: mycompany.com
  names:
    kind: Backup
    plural: backups
    singular: backup
    shortNames:
    - bk
  scope: Namespaced
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              schedule:
                type: string
              retention:
                type: integer
```

## Custom Resource ဖန်တီးခြင်း

```yaml
apiVersion: mycompany.com/v1
kind: Backup
metadata:
  name: daily-backup
spec:
  schedule: "0 2 * * *"
  retention: 7
```

## Operator Pattern

CRD + Controller = **Operator**။ Operator သည် custom resource များကို watch လုပ်ပြီး application-specific logic run ပေးပါသည်။

```
┌──────────────┐     Watch      ┌──────────────┐
│   Operator   │◀──────────────│  Custom      │
│  Controller  │               │  Resource    │
└──────┬───────┘               └──────────────┘
       │
       │ Create/Update/Delete
       ▼
┌──────────────┐
│  Built-in    │
│  Resources   │
│ (Pod, SVC..) │
└──────────────┘
```

### Operator ဥပမာ

- **Prometheus Operator** — Prometheus monitoring stack manage
- **MySQL Operator** — MySQL cluster manage
- **Cert-Manager** — TLS certificate manage

## Controller Runtime

Go ဖြင့် controller ရေးရန် —

```go
// Reconcile function
func (r *BackupReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    backup := &mycompanyv1.Backup{}
    if err := r.Get(ctx, req.NamespacedName, backup); err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }
    // Custom logic here
    return ctrl.Result{}, nil
}
```

## CRD သုံးပုံ

```bash
# CRD ဖန်တီး
kubectl apply -f backup-crd.yaml

# Custom resource ဖန်တီး
kubectl apply -f my-backup.yaml

# ကြည့်ခြင်း
kubectl get backups
kubectl describe backup daily-backup
```

## Aggregated API Server

CRD ထက် ပိုပြီး complex API လိုလျှင် Aggregated API Server ကို သုံးနိုင်ပါသည်။

---

[◀ ယခင်စာ: Network Policy](02-network-policy.md) | [▶ နောက်စာ: Helm →](04-helm.md)
