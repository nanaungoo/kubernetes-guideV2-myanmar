# 📙 Jobs & CronJobs

## Job

**Job** သည် Pod တစ်ခု သို့မဟုတ် အမျိုးမျိုးကို task ပြီးဆုံးသည်အထိ run ပေးပါသည်။ Batch processing, data migration အတွက် သုံးပါသည်။

### Job Manifest

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: data-migration
spec:
  completions: 1        # ပြီးဆုံးရန် Pod အရေအတွက်
  parallelism: 1        # တပြိုင်နက် run သော Pod အရေအတွက်
  backoffLimit: 3       # Fail ဖြစ်လျှင် retry အကြိမ်ရေ
  template:
    spec:
      containers:
      - name: migrate
        image: my-app:1.0
        command: ["python", "migrate.py"]
      restartPolicy: Never
```

### Job သုံးပုံ

```bash
kubectl apply -f job.yaml
kubectl get jobs
kubectl logs job/data-migration
```

### Job Completion Modes

```yaml
# ပြီးဆုံးရန် 1 ကြိမ်
spec:
  completions: 1

# ပြီးဆုံးရန် 5 ကြိမ် (sequential)
spec:
  completions: 5
  parallelism: 1

# ပြီးဆုံးရန် 5 ကြိမ် (parallel)
spec:
  completions: 5
  parallelism: 5
```

### TTL After Finished

Job ပြီးနောက် automatic cleanup —

```yaml
spec:
  ttlSecondsAfterFinished: 100   # 100 စက္ကန့်အတွင်း ဖျက်ပါ
```

## CronJob

**CronJob** သည် Job ကို scheduled ဖြင့် run ပေးပါသည်။ Linux cron ကဲ့သို့ပါပဲ။

### CronJob Manifest

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-backup
spec:
  schedule: "0 2 * * *"     # နေ့တိုင်း မနက် ၂ နာရီ
  concurrencyPolicy: Forbid  # တပြိုင်နက် run ခွင့်မပြု
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: backup-tool:1.0
            command: ["sh", "-c", "backup.sh"]
          restartPolicy: OnFailure
```

### Schedule Syntax

```
┌───────────── မိနစ် (0-59)
│ ┌───────────── နာရီ (0-23)
│ │ ┌───────────── ရက် (1-31)
│ │ │ ┌───────────── လ (1-12)
│ │ │ │ ┌───────────── အပတ်နေ့ (0-6)
│ │ │ │ │
* * * * *
```

| Expression | ဖော်ပြချက် |
|-----------|---------|
| `0 2 * * *` | နေ့တိုင်း မနက် ၂ နာရီ |
| `*/5 * * * *` | ၅ မိနစ်ခြား |
| `0 0 * * 0` | တနင်္ဂနွေ မနက် ၁၂ နာရီ |
| `0 9-17 * * 1-5` | ရုံးချိန် ၁ နာရီခြား |

### Concurrency Policy

| Policy | ဖော်ပြချက် |
|--------|---------|
| `Allow` | တပြိုင်နက် run ခွင့်ပြု (default) |
| `Forbid` | တပြိုင်နက် run ခွင့်မပြု |
| `Replace` | အဟောင်းကို ဖျက်ပြီး အသစ် run |

---

[◀ ယခင်စာ: StatefulSet](05-statefulset.md) | [▶ နောက်စာ: Labels & Selectors →](07-labels-selectors.md)
