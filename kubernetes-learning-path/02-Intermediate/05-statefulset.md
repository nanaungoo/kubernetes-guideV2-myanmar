# 📙 StatefulSet

## StatefulSet ဆိုတာ ဘာလဲ

**StatefulSet** သည် stateful application များအတွက် workload controller ဖြစ်ပါသည်။ Pod တစ်ခုချင်းစီသည် stable identity ရှိပါသည်။

## StatefulSet vs Deployment

| Feature | StatefulSet | Deployment |
|---------|-----------|------------|
| Pod identity | Stable (web-0, web-1) | Random |
| Pod order | Ordered | Random |
| Storage | Per-Pod PVC | Shared |
| Network identity | Stable DNS | Random IP |
| Use case | Database, cache | Stateless app |

## StatefulSet သုံးရန်

- Stable, unique network identifier လိုလျှင်
- Stable, persistent storage လိုလျှင်
- Ordered, graceful deployment လိုလျှင်
- Ordered, automated rolling updates လိုလျှင်

## StatefulSet Manifest

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  ports:
  - port: 80
    name: web
  clusterIP: None    # Headless Service
  selector:
    app: nginx
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  selector:
    matchLabels:
      app: nginx
  serviceName: "nginx"
  replicas: 3
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: registry.k8s.io/nginx-slim:0.24
        ports:
        - containerPort: 80
          name: web
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "standard"
      resources:
        requests:
          storage: 1Gi
```

## Pod Identity

### Ordinal Index
Pod များကို 0, 1, 2, ... ဟု နံပါတ်တပ်ပေးပါသည်။

### Stable Network ID
```
Pod name:    web-0, web-1, web-2
DNS:         web-0.nginx.default.svc.cluster.local
             web-1.nginx.default.svc.cluster.local
             web-2.nginx.default.svc.cluster.local
```

### Stable Storage
Pod တစ်ခုချင်းစီသည် PVC သီးခြားရှိပါသည် —
```
PVC: www-web-0, www-web-1, www-web-2
```

## Headless Service

StatefulSet သည် **Headless Service** (`clusterIP: None`) လိုပါသည်။ ဒါက Pod DNS ကို control လုပ်ပေးပါသည်။

## Pod Management Policy

```yaml
spec:
  podManagementPolicy: OrderedReady  # Default
  # podManagementPolicy: Parallel     # Parallel create/delete
```

## Update Strategy

```yaml
spec:
  updateStrategy:
    type: RollingUpdate    # Default
    # type: OnDelete       # Manual delete မှ update
```

RollingUpdate တွင် Pod များကို reverse ordinal order ဖြင့် update လုပ်ပါသည် (2, 1, 0)။

## Limitations

- Storage ကို PVC ဖြင့် provision လုပ်ရပါမည်
- Headless Service ကို manually ဖန်တီးရပါမည်
- Pod delete လျှင် PVC မဖျက်ပါ (data safety)
- Rolling update တွင် broken state ဖြစ်နိုင်ပါသည် (manual intervention လို)

---

[◀ ယခင်စာ: ReplicaSet & DaemonSet](04-replicaset-daemonset.md) | [▶ နောက်စာ: Jobs & CronJobs →](06-jobs-cronjobs.md)
