# 📘 Deployment

## Deployment ဆိုတာ ဘာလဲ

**Deployment** သည် Pod များကို declarative ဖြင့် manage လုပ်ပေးပါသည်။ ReplicaSet ကို create/update လုပ်ပြီး Pod replica count ကို maintain ပေးပါသည်။

## Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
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
        ports:
        - containerPort: 80
```

## Deployment ဖန်တီးခြင်း

```bash
kubectl apply -f deployment.yaml

# သို့မဟုတ် imperative
kubectl create deployment nginx --image=nginx:1.14.2 --replicas=3
```

## Deployment Status ကြည့်ခြင်း

```bash
kubectl get deployments
kubectl rollout status deployment/nginx-deployment
kubectl describe deployment nginx-deployment
```

## Scaling

```bash
# Command ဖြင့်
kubectl scale deployment nginx-deployment --replicas=5

# YAML ပြင်၍
kubectl edit deployment nginx-deployment
# spec.replicas: 5
```

## Update — Image ပြောင်းခြင်း

```bash
# Method 1
kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1

# Method 2
kubectl edit deployment/nginx-deployment
# image: nginx:1.16.1

# Method 3
kubectl apply -f updated-deployment.yaml
```

Deployment သည် **Rolling Update** strategy ကို default သုံးပါသည် —
- Pod အဟောင်းများကို တစ်ပြိုင်နက် မဖျက်ဘဲ အသစ်များနှင့် အစားထိုးပါသည်
- Default: max unavailable 25%, max surge 25%

## Rollout History

```bash
# History ကြည့်ခြင်း
kubectl rollout history deployment/nginx-deployment

# Specific revision
kubectl rollout history deployment/nginx-deployment --revision=2
```

## Rollback

```bash
# နောက်ဆုံး revision သို့ rollback
kubectl rollout undo deployment/nginx-deployment

# Specific revision သို့
kubectl rollout undo deployment/nginx-deployment --to-revision=2
```

## Rollout Strategy

### RollingUpdate (Default)

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
```

### Recreate

```yaml
spec:
  strategy:
    type: Recreate
```

ဟောင်းအားလုံးကို အရင်ဖျက်ပြီးမှ အသစ်များ ဖန်တီးပါသည်။ Downtime ရှိပါသည်။

## Pod Template Update

Deployment တွင် Pod template ပြောင်းလဲလျှင် rollout trigger ဖြစ်ပါသည် —

- Container image ပြောင်းခြင်း
- Label ပြောင်းခြင်း
- Resource ပြောင်းခြင်း

Scaling (replica count ပြောင်းခြင်း) သည် rollout မဖြစ်ပါ။

---

[◀ ယခင်စာ: Pods](05-pods.md) | [▶ နောက်စာ: Services →](07-services.md)
