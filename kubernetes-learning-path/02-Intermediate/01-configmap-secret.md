# 📙 ConfigMap & Secret

## ConfigMap

**ConfigMap** သည် non-confidential data ကို key-value pair ဖြင့် သိမ်းဆည်းပေးပါသည်။ Application configuration ကို container image မှ ခွဲထုတ်ပေးပါသည်။

### ConfigMap ဖန်တီးခြင်း

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_HOST: "mysql.default.svc.cluster.local"
  DATABASE_PORT: "3306"
  app.properties: |
    log.level=info
    cache.ttl=300
```

### Command ဖြင့် ဖန်တီးခြင်း

```bash
# Literal value ဖြင့်
kubectl create configmap app-config \
  --from-literal=DATABASE_HOST=mysql \
  --from-literal=DATABASE_PORT=3306

# File ဖြင့်
kubectl create configmap app-config --from-file=config.properties

# Directory ဖြင့်
kubectl create configmap app-config --from-file=config/
```

### Pod တွင် သုံးခြင်း — Environment Variable

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
    env:
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DATABASE_HOST
    envFrom:
    - configMapRef:
        name: app-config
```

### Pod တွင် သုံးခြင်း — Volume Mount

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
      readOnly: true
  volumes:
  - name: config-volume
    configMap:
      name: app-config
```

Volume mount ဖြင့် ConfigMap update လုပ်လျှင် Pod ထဲက file အလိုအလျောက် update ဖြစ်ပါသည်။ Environment variable ဖြင့်ဆိုလျှင် Pod restart လိုပါသည်။

> ⚠️ ConfigMap data size 1 MiB ထက် မကျော်ရပါ။

---

## Secret

**Secret** သည် sensitive data (password, token, SSH key) ကို သိမ်းဆည်းပေးပါသည်။ ConfigMap နှင့် တူပေမယ့် base64 encoded ဖြစ်ပါသည်။

### Secret ဖန်တီးခြင်း

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=      # base64("admin")
  password: cEBzc3cwcmQ=  # base64("p@ssw0rd")
```

### Command ဖြင့် ဖန်တီးခြင်း

```bash
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=p@ssw0rd

# File ဖြင့်
kubectl create secret generic tls-secret \
  --from-file=tls.crt=cert.pem \
  --from-file=tls.key=key.pem
```

### Pod တွင် သုံးခြင်း

```yaml
spec:
  containers:
  - name: app
    image: my-app:1.0
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secret-volume
    secret:
      secretName: db-secret
```

### Secret Types

| Type | ရည်ရွယ်ချက် |
|------|-----------|
| `Opaque` | Generic secret |
| `kubernetes.io/tls` | TLS certificate |
| `kubernetes.io/dockerconfigjson` | Docker registry auth |
| `kubernetes.io/basic-auth` | Basic auth credentials |

### Security Notes

- Secret သည် base64 encoded ဖြစ်ပြီး **encrypted မဟုတ်ပါ**
- etcd encryption ဖွင့်ထားသင့်ပါသည်
- RBAC ဖြင့် secret access ကို ကန့်သတ်ပါ
- External secret manager (Vault, AWS Secrets Manager) ကို စဉ်းစားပါ

---

[◀ ယခင်စာ: Namespaces](../01-Beginner/08-namespaces.md) | [▶ နောက်စာ: Volumes & Storage →](02-volumes-storage.md)
