# 📘 Kubernetes ဆိုတာ ဘာလဲ

## Container Orchestration ဆိုတာ ဘာလဲ

Application များကို container ဖြင့် run လုပ်ခြင်းသည် production environment တွင် container အများအပြားကို manage လုပ်ရန် လိုအပ်လာပါသည်။ **Container Orchestration** ဆိုတာ container များကို automate, manage, scale လုပ်ပေးသော system ဖြစ်ပါသည်။

## Kubernetes ဆိုတာ ဘာလဲ

**Kubernetes** (K8s) သည် containerized workload များနှင့် services များကို manage လုပ်ပေးသော portable, extensible, open-source platform ဖြစ်ပါသည်။

- **Name**: "Kubernetes" သည် Greek စကားလုံး "helmsman" (သင်္ဘောမှူး) မှ ဆင်းသက်လာပါသည်
- **K8s**: K နှင့် s ကြား စာလုံး ၈ လုံးကို ကိုယ်စားပြုခြင်း
- **Origin**: Google မှ 2014 ခုနှစ်တွင် open-source လုပ်ပေးခဲ့ပါသည်
- **Experience**: Google ၏ 15+ နှစ် production experience (Borg system) အပေါ် အခြေခံပါသည်

## Kubernetes ဖြင့် ဘာတွေ လုပ်နိုင်လဲ

### Service Discovery & Load Balancing
Pod များကို DNS name သို့မဟုတ် IP address ဖြင့် expose လုပ်ပေးပါသည်။ Traffic များလျှင် load balance လုပ်ပေးပါသည်။

### Storage Orchestration
Local storage, cloud storage (AWS EBS, GCP PD, Azure Disk) ကို automatic mount လုပ်ပေးပါသည်။

### Automated Rollouts & Rollbacks
Desired state ကို describe လုပ်ပြီး Kubernetes က actual state ကို controlled rate ဖြင့် ပြောင်းပေးပါသည်။

### Automatic Bin Packing
CPU, memory requirement အတိုင်း container များကို node များပေါ်တွင် အကောင်းဆုံး ခွဲဝေပေးပါသည်။

### Self-healing
Fail ဖြစ်သော container များကို restart, replace လုပ်ပေးပါသည်။ Health check fail လျှင် kill ပြီး client များကို မပြပါ။

### Secret & Configuration Management
Password, token, SSH key များကို secure ဖြစ်စွာ manage လုပ်ပေးပါသည်။ Image rebuild မလိုပါ။

### Horizontal Scaling
Command တစ်ကြောင်းဖြင့် application ကို scale up/down လုပ်နိုင်ပါသည်။

## Deployment History

```
Physical Server → Virtual Machine → Container → Container Orchestration (K8s)
```

| Era | ဖော်ပြချက် |
|-----|---------|
| Physical Server | App တစ်ခုထက်ပို run လျှင် resource conflict |
| Virtual Machine | Multiple VMs on one server, better isolation |
| Container | Lightweight, shared OS, fast startup |
| K8s | Container အများအပြားကို automate manage |

## Kubernetes vs Alternatives

| Feature | Kubernetes | Docker Swarm | ECS |
|---------|-----------|--------------|-----|
| Complexity | အလွန်မြင့် | အလွန်နိမ့် | အလယ်အလတ် |
| Community | အလွန်ကြီး | အလွန်သေး | AWS-specific |
| Features | အပြည့်အစုံ | အခြေခံ | AWS-integrated |
| Self-healing | ✅ | ✅ | ✅ |
| Auto-scaling | ✅ | ❌ | ✅ |

---

[▶ နောက်စာ: Cluster Architecture →](02-cluster-architecture.md)
