# 📕 Network Policy

## Network Policy ဆိုတာ ဘာလဲ

**NetworkPolicy** ဖြင့် Pod များကြား network traffic ကို ထိန်းချုပ်ပါသည်။ Default အားဖြင့် Pod အားလုံး တစ်ခုနှင့်တစ်ခု ဆက်သွယ်နိုင်ပါသည်။

> ⚠️ Network Policy support သည် CNI plugin ပေါ် မူတည်ပါသည် (Calico, Cilium, Weave)။

## Default Deny Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

Namespace ထဲက Pod အားလုံး ingress traffic ပိတ်ပါသည်။

## Allow Specific Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-nginx-to-app
spec:
  podSelector:
    matchLabels:
      app: my-app
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: nginx
    ports:
    - protocol: TCP
      port: 8080
```

nginx Pod များမှ my-app Pod port 8080 သို့သာ ခွင့်ပြုပါသည်။

## Default Deny Egress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}
  policyTypes:
  - Egress
```

## Allow DNS + Specific Egress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-and-db
spec:
  podSelector:
    matchLabels:
      app: my-app
  policyTypes:
  - Egress
  egress:
  - to:                          # DNS ခွင့်ပြု
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
  - to:                          # DB သို့ခွင့်ပြု
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 3306
```

## Namespace-based Policy

```yaml
spec:
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          team: frontend
```

## CIDR-based Policy

```yaml
spec:
  ingress:
  - from:
    - ipBlock:
        cidr: 10.0.0.0/8
        except:
        - 10.0.1.0/24
```

## Network Policy Best Practices

1. **Default deny** ဖြင့် စတင်ပါ
2. **DNS egress** ကို အမြဲခွင့်ပြုပါ
3. Label-based policy သုံးပါ
4. Namespace isolation ထားပါ
5. Policy ကို တစ်ဆင့်ချင်း ဖွင့်ပါ

---

[◀ ယခင်စာ: RBAC & Security](01-rbac-security.md) | [▶ နောက်စာ: CRD →](03-crd.md)
