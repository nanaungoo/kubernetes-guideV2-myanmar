# 📙 Ingress

## Ingress ဆိုတာ ဘာလဲ

**Ingress** သည် HTTP/HTTPS traffic ကို cluster အတွင်းရှိ Service များသို့ route လုပ်ပေးပါသည်။ URL path နှင့် hostname အလိုက် routing rule များ သတ်မှတ်နိုင်ပါသည်။

## Ingress Controller

Ingress resource တစ်ခုတည်းဖြင့် ဘာမှ မလုပ်ပါ။ **Ingress Controller** လိုပါသည် —

- **NGINX Ingress Controller** (အသုံးအများဆုံး)
- **Traefik**
- **HAProxy**
- **AWS ALB Ingress Controller**

## Ingress Resource

### Basic Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /app
        pathType: Prefix
        backend:
          service:
            name: app-service
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
```

### Host-based Routing

```yaml
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-service
            port:
              number: 80
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
```

### TLS/HTTPS

```yaml
spec:
  tls:
  - hosts:
    - app.example.com
    secretName: tls-secret
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-service
            port:
              number: 80
```

TLS secret ကို ဖန်တီးပါ —

```bash
kubectl create secret tls tls-secret \
  --cert=cert.pem \
  --key=key.pem
```

## Path Types

| Type | ဖော်ပြချက် |
|------|---------|
| `Prefix` | URL prefix ကို match (`/app` = `/app`, `/app/sub`) |
| `Exact` | URL တိတိကျကျ match (`/app` = `/app` ပဲ) |
| `ImplementationSpecific` | Ingress controller ပေါ် မူတည် |

## Default Backend

Rule မကိုက်သော traffic ကို default backend သို့ route လုပ်ပါသည် —

```yaml
spec:
  defaultBackend:
    service:
      name: default-service
      port:
        number: 80
```

## Ingress Annotations

NGINX Ingress Controller အတွက် —

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/rate-limit: "10"
```

> 💡 **Note**: Kubernetes သည် Ingress API ကို frozen လုပ်ထားပြီ။ **Gateway API** ကို recommend လုပ်ပါသည်။

---

[◀ ယခင်စာ: Volumes & Storage](02-volumes-storage.md) | [▶ နောက်စာ: ReplicaSet & DaemonSet →](04-replicaset-daemonset.md)
