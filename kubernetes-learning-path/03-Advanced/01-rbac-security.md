# 📕 RBAC & Security

## RBAC ဆိုတာ ဘာလဲ

**RBAC (Role-Based Access Control)** ဖြင့် Kubernetes API access ကို ထိန်းချုပ်ပါသည်။ ဘယ် user/service က ဘယ် resource ကို ဘာလုပ်ခွင့်ရှိလဲ သတ်မှတ်ပေးပါသည်။

## RBAC Components

```
User/Group/ServiceAccount
        │
        ▼
RoleBinding ──────▶ Role (namespace-scoped)
ClusterRoleBinding ──▶ ClusterRole (cluster-scoped)
        │
        ▼
Resource access (get, list, create, update, delete)
```

## Role (Namespace-scoped)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: development
rules:
- apiGroups: [""]        # Core API group
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list"]
```

## ClusterRole (Cluster-scoped)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "list"]
```

## RoleBinding

Role ကို user/service account သို့ bind လုပ်ပေးပါသည် —

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: development
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
- kind: ServiceAccount
  name: my-sa
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

## ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: global-secret-reader
subjects:
- kind: Group
  name: devops-team
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

## ServiceAccount

Pod များအတွက် identity ပေးပါသည် —

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-sa
  namespace: development
```

Pod တွင် သုံးခြင်း —

```yaml
spec:
  serviceAccountName: my-sa
  containers:
  - name: app
    image: my-app:1.0
```

## Built-in ClusterRoles

| Role | ဖော်ပြချက် |
|------|---------|
| `cluster-admin` | အပြည့်အစုံ access |
| `admin` | Namespace-level admin |
| `edit` | Namespace-level read/write |
| `view` | Namespace-level read-only |

## Pod Security Standards

| Level | ဖော်ပြချက် |
|-------|---------|
| **Privileged** | ကန့်သတ်မရှိ |
| **Baseline** | အခြေခံကန့်သတ်ချက် |
| **Restricted** | တင်းကျပ်သောကန့်သတ်ချက် |

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
```

## Security Context

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
  containers:
  - name: app
    image: my-app:1.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
```

---

[◀ ယခင်စာ: Resources & Limits](../02-Intermediate/08-resources-limits.md) | [▶ နောက်စာ: Network Policy →](02-network-policy.md)
