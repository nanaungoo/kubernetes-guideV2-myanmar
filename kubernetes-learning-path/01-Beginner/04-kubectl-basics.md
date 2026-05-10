# 📘 kubectl အခြေခံ

## kubectl ဆိုတာ ဘာလဲ

**kubectl** သည် Kubernetes cluster ကို control လုပ်ရန် command-line tool ဖြစ်ပါသည်။ API server သို့ HTTP request များ ပို့ပေးပါသည်။

## Command Structure

```
kubectl [command] [TYPE] [NAME] [flags]
```

## Resource Types

| Short | Full | ဖော်ပြချက် |
|-------|------|---------|
| `po` | `pod` | Container များ run သော unit |
| `svc` | `service` | Network endpoint |
| `deploy` | `deployment` | ReplicaSet management |
| `rs` | `replicaset` | Pod replica maintenance |
| `ds` | `daemonset` | Node တိုင်းတွင် run |
| `sts` | `statefulset` | Stateful application |
| `ns` | `namespace` | Resource isolation |
| `cm` | `configmap` | Configuration data |
| `secret` | `secret` | Sensitive data |
| `ing` | `ingress` | HTTP routing |
| `no` | `node` | Worker machine |
| `pvc` | `persistentvolumeclaim` | Storage request |

## အဓိက Commands

### Get — Resource ကြည့်ခြင်း

```bash
kubectl get pods                    # Pod အားလုံး
kubectl get pods -n kube-system     # Namespace specify
kubectl get pods -o wide            # အသေးစိတ်
kubectl get pods -o yaml            # YAML format
kubectl get all                     # Resource အားလုံး
kubectl get deploy,svc              # Multiple types
kubectl get pods -l app=nginx       # Label filter
kubectl get pods --field-selector status.phase=Running
```

### Describe — အသေးစိတ်ကြည့်ခြင်း

```bash
kubectl describe pod my-pod
kubectl describe svc my-service
kubectl describe node my-node
```

### Create & Apply — Resource ဖန်တီးခြင်း

```bash
# File မှ create
kubectl apply -f manifest.yaml

# Inline create
kubectl create deployment nginx --image=nginx

# Multiple files
kubectl apply -f dir/
kubectl apply -f f1.yaml -f f2.yaml
```

### Delete — Resource ဖျက်ခြင်း

```bash
kubectl delete pod my-pod
kubectl delete -f manifest.yaml
kubectl delete pods --all
kubectl delete pods -l app=test
```

### Logs & Debug

```bash
# Pod log ကြည့်ခြင်း
kubectl logs my-pod
kubectl logs my-pod -c my-container   # Specific container
kubectl logs -f my-pod                 # Follow/stream
kubectl logs --previous my-pod         # Previous container

# Pod ထဲတွင် command run
kubectl exec -it my-pod -- /bin/bash
kubectl exec my-pod -- ls /app

# Port forwarding
kubectl port-forward pod/my-pod 8080:80
kubectl port-forward svc/my-service 8080:80

# Copy file
kubectl cp my-pod:/app/logs.txt ./logs.txt
```

### Edit — Resource ပြင်ခြင်း

```bash
kubectl edit deployment my-deploy
kubectl patch deployment my-deploy -p '{"spec":{"replicas":5}}'
kubectl set image deployment/my-deploy nginx=nginx:1.16
```

## Output Formatting

```bash
# Custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase

# JSONPath
kubectl get pods -o jsonpath='{.items[*].metadata.name}'

# Sort
kubectl get pods --sort-by=.metadata.creationTimestamp
```

## Context & Config

```bash
kubectl config current-context
kubectl config use-context prod-cluster
kubectl config get-contexts
kubectl config set-context --current --namespace=production
```

---

[◀ ယခင်စာ: Installation](03-installation.md) | [▶ နောက်စာ: Pods →](05-pods.md)
