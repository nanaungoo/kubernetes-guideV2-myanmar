# 📙 Resource Management

## Resource ဆိုတာ ဘာလဲ

Container တစ်ခုချင်းစီအတွက် CPU နှင့် memory ကို ကန့်သတ်ပေးရပါသည်။ မသတ်မှတ်လျှင် container တစ်ခုက node resource အားလုံးကို ယူသုံးနိုင်ပါသည်။

## Requests & Limits

### Requests
Container အတွက် **အနည်းဆုံး** လိုအပ်သော resource ပမာဏ။ Scheduler က node ရွေးရာတွင် သုံးပါသည်။

### Limits
Container အတွက် **အများဆုံး** သုံးနိုင်သော resource ပမာဏ။ ကျော်လျှင် throttle (CPU) သို့မဟုတ် OOM kill (memory) ဖြစ်ပါသည်။

## Resource Specify ခြင်း

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "256Mi"
        cpu: "500m"
```

## CPU Units

| Unit | ဖော်ပြချက် |
|------|---------|
| `100m` | 0.1 CPU core |
| `250m` | 0.25 CPU core |
| `500m` | 0.5 CPU core |
| `1` | 1 CPU core |
| `2` | 2 CPU cores |

`m` = millicore (1000m = 1 core)

## Memory Units

| Unit | ဖော်ပြချက် |
|------|---------|
| `128Mi` | 128 Mebibytes |
| `256Mi` | 256 Mebibytes |
| `1Gi` | 1 Gibibyte |
| `128M` | 128 Megabytes |
| `1G` | 1 Gigabyte |

> ⚠️ `Mi`/`Gi` (binary) နှင့် `M`/`G` (decimal) ကွဲပါသည်။ `Mi` ကို recommend လုပ်ပါသည်။

## QoS Classes

Pod ကို resource သတ်မှတ်ပုံပေါ် မူတည်၍ QoS class ရရှိပါသည် —

| Class | Condition | Priority |
|-------|-----------|----------|
| **Guaranteed** | requests == limits (container အားလုံး) | အမြင့်ဆုံး |
| **Burstable** | requests < limits (တစ်ခုထက်ပို) | အလယ်အလတ် |
| **BestEffort** | requests/limits မသတ်မှတ် | အနိမ့်ဆုံး |

Node resource မလုံလောက်လျှင် BestEffort → Burstable → Guaranteed အစဉ်အတိုင်း evict လုပ်ပါသည်။

## Resource Quota (Namespace-level)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: development
spec:
  hard:
    requests.cpu: "10"
    requests.memory: "20Gi"
    limits.cpu: "20"
    limits.memory: "40Gi"
    pods: "50"
```

## LimitRange (Default)

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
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

Resource မသတ်မှတ်သော container အတွက် default သတ်မှတ်ပေးပါသည်။

---

[◀ ယခင်စာ: Labels & Selectors](07-labels-selectors.md) | [▶ နောက်စာ: RBAC & Security →](../../03-Advanced/01-rbac-security.md)
