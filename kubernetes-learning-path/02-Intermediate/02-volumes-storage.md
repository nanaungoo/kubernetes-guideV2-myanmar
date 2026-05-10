# 📙 Volumes & Storage

## Volume ဆိုတာ ဘာလဲ

Container restart ဖြစ်လျှင် container ထဲက data ဆုံးရှုံးပါသည်။ **Volume** ဖြင့် data ကို persist လုပ်နိုင်ပါသည်။

## Volume Types

### emptyDir
Pod lifetime အတွင်း ယာယီ storage —

```yaml
spec:
  volumes:
  - name: cache-volume
    emptyDir: {}
  containers:
  - name: app
    volumeMounts:
    - name: cache-volume
      mountPath: /cache
```

### hostPath
Node ၏ filesystem ကို mount လုပ်ခြင်း —

```yaml
spec:
  volumes:
  - name: host-data
    hostPath:
      path: /data
      type: DirectoryOrCreate
```

### configMap / Secret

ConfigMap နှင့် Secret ကို volume အဖြစ် mount — [ConfigMap & Secret](01-configmap-secret.md) တွင် ကြည့်ပါ။

## Persistent Volume (PV)

**PersistentVolume** သည် cluster-level storage resource ဖြစ်ပါသည်။ Admin မှ provision လုပ်ပေးပါသည်။

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: standard
  hostPath:
    path: /mnt/data
```

### Access Modes

| Mode | ဖော်ပြချက် |
|------|---------|
| `ReadWriteOnce` (RWO) | Node တစ်ခုတည်းမှ read/write |
| `ReadOnlyMany` (ROX) | Node အများမှ read-only |
| `ReadWriteMany` (RWX) | Node အများမှ read/write |
| `ReadWriteOncePod` (RWOP) | Pod တစ်ခုတည်းမှ read/write |

### Reclaim Policy

| Policy | ဖော်ပြချက် |
|--------|---------|
| `Retain` | PV delete လုပ်လျှင် data ထားပေးပါသည် |
| `Delete` | PV delete လုပ်လျှင် storage ပါ ဖျက်ပါသည် |
| `Recycle` | Data ဖျက်ပြီး PV ကို ပြန်သုံးနိုင်စေပါသည် |

## Persistent Volume Claim (PVC)

**PVC** သည် storage request ဖြစ်ပါသည်။ User မှ PV ကို request လုပ်ပုံဖြစ်ပါသည်။

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: standard
```

### Pod တွင် PVC သုံးခြင်း

```yaml
spec:
  volumes:
  - name: data-volume
    persistentVolumeClaim:
      claimName: my-pvc
  containers:
  - name: app
    volumeMounts:
    - name: data-volume
      mountPath: /data
```

## StorageClass

**StorageClass** ဖြင့် dynamic provisioning လုပ်နိုင်ပါသည်။ PV ကို manual ဖန်တီးစရာ မလိုပါ။

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  fsType: ext4
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

### Dynamic Provisioning

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast
  resources:
    requests:
      storage: 20Gi
```

PVC create လုပ်လျှင် StorageClass အတိုင်း PV အလိုအလျောက် ဖန်တီးပေးပါသည်။

---

[◀ ယခင်စာ: ConfigMap & Secret](01-configmap-secret.md) | [▶ နောက်စာ: Ingress →](03-ingress.md)
