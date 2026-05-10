# 📙 ReplicaSet & DaemonSet

## ReplicaSet

**ReplicaSet** သည် Pod replica count ကို maintain ပေးပါသည်။ Pod fail ဖြစ်လျှင် အသစ်ဖန်တီးပေးပါသည်။

> 💡 ပုံမှန်အားဖြင့် ReplicaSet ကို တိုက်ရိုက်မဖန်တီးဘဲ **Deployment** မှတဆင့် manage လုပ်ပါသည်။

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
```

### ReplicaSet vs Deployment

| Feature | ReplicaSet | Deployment |
|---------|-----------|------------|
| Rollout | ❌ | ✅ |
| Rollback | ❌ | ✅ |
| Update strategy | ❌ | ✅ Rolling/Recreate |
| Use case | Direct control | ပုံမှန်အသုံး |

## DaemonSet

**DaemonSet** သည် Pod တစ်ခုကို node တိုင်းတွင် (သို့) node အချို့တွင် run ပေးပါသည်။

Node အသစ် add လျှင် Pod အလိုအလျောက် run ပါသည်။ Node ဖျက်လျှင် Pod ကို garbage collect လုပ်ပါသည်။

### DaemonSet သုံးရန် အခြေအနေများ

- **Log collector** — node တိုင်းတွင် log စုဆောင်းခြင်း (Fluentd)
- **Node monitoring** — node တိုင်းကို monitor လုပ်ခြင်း (Node Exporter)
- **Network plugin** — CNI plugin run ခြင်း (Calico, Cilium)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
spec:
  selector:
    matchLabels:
      app: fluentd
  template:
    metadata:
      labels:
        app: fluentd
    spec:
      containers:
      - name: fluentd
        image: fluentd:latest
        volumeMounts:
        - name: varlog
          mountPath: /var/log
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
```

### nodeSelector ဖြင့် node ရွေးခြင်း

```yaml
spec:
  template:
    spec:
      nodeSelector:
        node-role.kubernetes.io/worker: ""
```

### Tolerations

Taint ထားသော node ပေါ်တွင် run လုပ်ရန် —

```yaml
spec:
  template:
    spec:
      tolerations:
      - key: node-role.kubernetes.io/master
        effect: NoSchedule
```

### Update Strategy

```yaml
spec:
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
```

---

[◀ ယခင်စာ: Ingress](03-ingress.md) | [▶ နောက်စာ: StatefulSet →](05-statefulset.md)
