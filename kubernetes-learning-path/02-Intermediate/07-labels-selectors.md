# 📙 Labels & Selectors

## Labels

**Labels** သည် resource များကို organize လုပ်ရန် key-value pair များဖြစ်ပါသည်။

```yaml
metadata:
  labels:
    app: nginx
    environment: production
    tier: frontend
```

### Label Convention

| Key | ဥပမာ |
|-----|------|
| `app.kubernetes.io/name` | `nginx` |
| `app.kubernetes.io/version` | `1.14.2` |
| `app.kubernetes.io/component` | `frontend` |
| `app.kubernetes.io/part-of` | `my-app` |
| `app.kubernetes.io/managed-by` | `terraform` |

## Selectors

**Selector** ဖြင့် label အလိုက် resource များကို filter လုပ်နိုင်ပါသည်။

### Equality-based

```bash
kubectl get pods -l app=nginx
kubectl get pods -l app!=nginx
kubectl get pods -l environment=production,tier=frontend
```

### Set-based

```bash
kubectl get pods -l 'app in (nginx, apache)'
kubectl get pods -l 'app notin (test, debug)'
kubectl get pods -l 'app'
kubectl get pods -l '!deprecated'
```

## Label သုံးသော နေရာများ

### Service Selector

```yaml
spec:
  selector:
    app: nginx    # ဒီ label ပါသော Pod များကို target
```

### Deployment Selector

```yaml
spec:
  selector:
    matchLabels:
      app: nginx
```

### Node Selector

```yaml
spec:
  nodeSelector:
    disktype: ssd    # ဒီ label ပါသော node ပေါ်တွင် schedule
```

## Annotations

Label ထက် ပိုကြီးသော data အတွက် annotation သုံးပါသည် —

```yaml
metadata:
  annotations:
    description: "Production web server"
    contact: "team@example.com"
    last-updated: "2024-01-15"
```

Annotation သည် selector ဖြင့် filter လုပ်၍ မရပါ။

---

[◀ ယခင်စာ: Jobs & CronJobs](06-jobs-cronjobs.md) | [▶ နောက်စာ: Resources & Limits →](08-resources-limits.md)
