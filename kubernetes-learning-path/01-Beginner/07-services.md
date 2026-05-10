# 📘 Service

## Service ဆိုတာ ဘာလဲ

**Service** သည် Pod group တစ်ခုကို network ပေါ်တွင် expose လုပ်ပေးသော abstraction ဖြစ်ပါသည်။ Pod များသည် ephemeral (ယာယီ) ဖြစ်သောကြောင့် IP ပြောင်းနိုင်ပါသည်။ Service သည် stable endpoint ပေးပါသည်။

## Service Types

### ClusterIP (Default)

Cluster အတွင်းမှသာ ဝင်ရောက်နိုင်သော internal IP ပေးပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

### NodePort

Node ၏ IP နှင့် port ဖြင့် external access ပေးပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080   # 30000-32767
```

### LoadBalancer

Cloud provider load balancer ဖန်တီးပေးပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

### ExternalName

External service သို့ CNAME record ပေးပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ExternalName
  externalName: my.database.example.com
```

## Service Discovery

### Environment Variable

Pod start သောအခါ Service များ၏ IP ကို environment variable အဖြစ် ရရှိပါသည် —

```bash
MY_SERVICE_SERVICE_HOST=10.0.0.11
MY_SERVICE_SERVICE_PORT=80
```

### DNS

Service name ကို DNS ဖြင့် resolve လုပ်နိုင်ပါသည် —

```bash
# Same namespace
http://my-service

# Different namespace
http://my-service.other-namespace

# FQDN
http://my-service.default.svc.cluster.local
```

## Headless Service

ClusterIP မပေးဘဲ Pod IP များကို တိုက်ရိုက် resolve လုပ်ပေးပါသည်။ StatefulSet အတွက် အသုံးဝင်ပါသည်။

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-headless
spec:
  clusterIP: None
  selector:
    app: my-app
  ports:
  - port: 80
```

## Multi-port Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
  - name: http
    port: 80
    targetPort: 8080
  - name: https
    port: 443
    targetPort: 8443
```

---

[◀ ယခင်စာ: Deployments](06-deployments.md) | [▶ နောက်စာ: Namespaces →](08-namespaces.md)
