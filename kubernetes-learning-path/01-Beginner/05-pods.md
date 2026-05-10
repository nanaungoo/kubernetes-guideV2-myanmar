# 📘 Pod

## Pod ဆိုတာ ဘာလဲ

**Pod** သည် Kubernetes တွင် deploy လုပ်နိုင�သော အသေးဆုံး computing unit ဖြစ်ပါသည်။ Container တစ်ခု သို့မဟုတ် အမျိုးမျိုးကို စုစည်းထားခြင်းဖြစ်ပါသည်။

Pod ထဲရှိ container များသည် —
- **Shared network** — IP address တူညီခြင်း, localhost ဖြင့် ချိတ်ဆက်နိုင်ခြင်း
- **Shared storage** — Volume များ မျှဝေသုံးနိုင်ခြင်း
- **Co-located** — Node တစ်ခုတည်းတွင် run ခြင်း

## Pod YAML Manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
  labels:
    app: nginx
    tier: frontend
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

## Pod ဖန်တီးခြင်း

```bash
# YAML file ဖြင့်
kubectl apply -f pod.yaml

# Imperative
kubectl run my-nginx --image=nginx:1.14.2 --port=80
```

## Pod Lifecycle Phases

| Phase | ဖော်ပြချက် |
|-------|---------|
| `Pending` | Pod accept ပြီး, container image download ဖြစ်နေခြင်း |
| `Running` | Pod တစ်ခုထက်ပိုသော container run နေခြင်း |
| `Succeeded` | Container အားလုံး success ဖြင့် ပြီးဆုံးခြင်း |
| `Failed` | Container တစ်ခုထက်ပို fail ဖြစ်ခြင်း |
| `Unknown` | Pod status ကို မသိနိုင်ခြင်း |

## Container States

| State | ဖော်ပြချက် |
|-------|---------|
| `Waiting` | Container run နေဆဲ (image pull, secret mount) |
| `Running` | Container run နေခြင်း |
| `Terminated` | Container ပြီးဆုံး/fail ဖြစ်ခြင်း |

## Multi-container Pod Patterns

### Sidecar Pattern
Main container ကို support လုပ်သော helper container —

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
  - name: log-collector
    image: fluentd:latest
```

### Ambassador Pattern
External service သို့ proxy လုပ်ပေးသော container —

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
  - name: proxy
    image: envoy:latest
```

## Init Containers

Pod start မတိုင်မီ run လုပ်သော container များ —

```yaml
spec:
  initContainers:
  - name: init-db
    image: busybox
    command: ['sh', '-c', 'until nslookup mysql; do echo waiting; done']
  containers:
  - name: app
    image: my-app:1.0
```

## Pod ကို ဘယ်အခါ ဖန်တီးမလဲ

Pod ကို တိုက်ရိုက်မဖန်တီးဘဲ workload resource မှတဆင့် ဖန်တီးပါ —

- **Deployment** — Stateless application
- **StatefulSet** — Stateful application (database)
- **DaemonSet** — Node တိုင်းတွင် run
- **Job/CronJob** — Batch task

---

[◀ ယခင်စာ: kubectl Basics](04-kubectl-basics.md) | [▶ နောက်စာ: Deployments →](06-deployments.md)
