# 📘 Cluster Architecture

## Kubernetes Cluster Structure

Kubernetes cluster တစ်ခုတွင် **Control Plane** နှင့် **Worker Nodes** များ ပါဝင်ပါသည်။

```
┌─────────────────────────────────────────────────────┐
│                  Control Plane                       │
│  ┌─────────────┐ ┌──────┐ ┌──────────┐ ┌─────────┐ │
│  │kube-apiserver│ │ etcd │ │kube-sched│ │kube-ctrl│ │
│  └─────────────┘ └──────┘ └──────────┘ └─────────┘ │
└─────────────────────────────────────────────────────┘
         │              │              │
    ┌────┴────┐    ┌────┴────┐    ┌────┴────┐
    │ Node 1  │    │ Node 2  │    │ Node 3  │
    │┌───────┐│    │┌───────┐│    │┌───────┐│
    ││kubelet││    ││kubelet││    ││kubelet││
    ││kube-p ││    ││kube-p ││    ││kube-p ││
    ││runtime││    ││runtime││    ││runtime││
    │└───────┘│    │└───────┘│    │└───────┘│
    │ Pod Pod │    │ Pod Pod │    │ Pod Pod │
    └─────────┘    └─────────┘    └─────────┘
```

## Control Plane Components

### kube-apiserver
Cluster ၏ core component ဖြစ်ပါသည်။ Kubernetes HTTP API ကို expose လုပ်ပါသည်။ လုပ်ဆောင်ချက်အားလုံးသည် API server မှတဆင့် ဖြတ်သန်းပါသည်။

### etcd
Cluster ၏ data အားလုံးကို သိမ်းဆည်းထားသော consistent, highly-available key-value store ဖြစ်ပါသည်။ Cluster state ၏ single source of truth ဖြစ်ပါသည်။

### kube-scheduler
Pod များကို node ပေါ်တွင် schedule လုပ်ပေးပါသည်။ Resource requirement, affinity, taint များကို ထည့်တွက်ပြီး သင့်တော်သော node ကို ရွေးပေးပါသည်။

### kube-controller-manager
Controller များ run လုပ်ပေးပါသည် —
- **Node controller**: Node များ၏ status ကို check
- **Replication controller**: Pod replica count ကို maintain
- **Endpoint controller**: Service endpoint များကို manage
- **Service Account controller**: Default service account ဖန်တီးပေးခြင်း

### cloud-controller-manager (Optional)
Cloud provider (AWS, GCP, Azure) specific logic ကို run လုပ်ပေးပါသည်။

## Node Components

### kubelet
Node ပေါ်ရှိ Pod များ run နေကြောင်း သေချာစေပါသည်။ Container runtime နှင့် ချိတ်ဆက်ပြီး container များကို manage လုပ်ပါသည်။

### kube-proxy (Optional)
Node ပေါ်တွင် network rules များကို maintain လုပ်ပေးပါသည်။ Service abstraction ကို implement လုပ်ပါသည်။

### Container Runtime
Container run လုပ်ပေးသော software ဖြစ်ပါသည် —
- **containerd** (recommended)
- **CRI-O**
- Docker (deprecated)

## Addons

| Addon | ရည်ရွယ်ချက် |
|-------|-----------|
| **CoreDNS** | Cluster-wide DNS resolution |
| **Dashboard** | Web UI for cluster management |
| **Metrics Server** | Container metrics collection |
| **Ingress Controller** | HTTP load balancing |

---

[◀ ယခင်စာ: What is Kubernetes](01-what-is-kubernetes.md) | [▶ နောက်စာ: Installation →](03-installation.md)
