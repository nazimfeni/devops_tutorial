# Day 093: RBAC, Service Accounts & Pod Security | দিন ৯৩: RBAC, সার্ভিস অ্যাকাউন্ট ও পড সিকিউরিটি

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 092](day-092-autoscaling.md) | [🏠 Home](../README.md) | [Day 094 ➡️](day-094-network-policies.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand authentication vs authorization in Kubernetes | অথেন্টিকেশন বনাম অথরাইজেশন
- Write Roles, ClusterRoles and bindings with least privilege | ন্যূনতম অধিকারসহ Role ও binding
- Use ServiceAccounts for CI and apps; test with `kubectl auth can-i` | ServiceAccount ও `can-i`
- Harden pods with `securityContext` and Pod Security Admission | securityContext ও Pod Security Admission

---

## 🔐 1. Who Can Do What? | কে কী করতে পারে?

```mermaid
flowchart LR
    R["Request: PATCH deployment api in ns notes"] --> AUTHN{"🪪 Authentication<br/>who are you?"}
    AUTHN -- "user / group / ServiceAccount" --> AUTHZ{"📜 Authorization (RBAC)<br/>are you allowed?"}
    AUTHZ -- "yes" --> ADM{"🛂 Admission<br/>is the object acceptable?<br/>(Pod Security, policies)"}
    ADM -- "yes" --> OK["✅ stored in etcd"]
    AUTHZ -- "no" --> X["❌ 403 Forbidden"]
    ADM -- "no" --> X
```

| Identity | Managed by (EN) | কে পরিচালনা করে (বাংলা) |
|----------|-----------------|------------------------|
| **Users / groups** | **Outside** Kubernetes: certificates, OIDC (Google, Entra, Okta), **IAM on EKS** | Kubernetes-এর **বাইরে** |
| **ServiceAccounts** | **Inside** Kubernetes (namespaced objects) for pods & automation | Kubernetes-এর **ভেতরে** |

> There's no `kubectl create user`. Kubernetes trusts an external identity provider and only stores **permissions**.
> Kubernetes-এ ইউজার অবজেক্ট নেই — বাইরের পরিচয় বিশ্বাস করে, শুধু অনুমতি রাখে।

## 📜 2. RBAC Objects | RBAC অবজেক্ট

```mermaid
flowchart LR
    subgraph WHAT["WHAT (permissions) | কী"]
        RO["Role (namespaced)"]
        CR["ClusterRole (cluster-wide or reusable)"]
    end
    subgraph WHO["WHO | কে"]
        U["👤 User / 👥 Group"]
        SA["🤖 ServiceAccount"]
    end
    RB["RoleBinding<br/>(grants in ONE namespace)"]
    CRB["ClusterRoleBinding<br/>(grants EVERYWHERE)"]
    RO --> RB
    CR --> RB
    CR --> CRB
    RB --> U & SA
    CRB --> U & SA
```

```yaml
rules:
  - apiGroups: ["apps"]                       # "" = core (pods, services, secrets…)
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "patch"]  # create, update, delete, …
    resourceNames: ["api", "web"]             # optional: only these objects
```

**Built-in ClusterRoles | বিল্ট-ইন ClusterRole:** `cluster-admin` (everything ⚠️), `admin` (everything in a namespace), `edit` (no RBAC changes), `view` (read-only, **no Secrets**).

> ⚠️ **Dangerous permissions | বিপজ্জনক অনুমতি:**
> - `get secrets`: reads every credential
> - `create pods`: can mount any Secret or ServiceAccount in the namespace
> - `pods/exec`: shell into anything
> - `escalate`/`bind`/`impersonate`: grant yourself more
> - wildcards `*`
>
> Treat these like admin.

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
mkdir -p ~/notes-stack/k8s && cd ~/notes-stack/k8s
kubectl config set-context --current --namespace=notes
kubectl auth can-i --list | head        # you are cluster-admin on kind | আপনি অ্যাডমিন
```

### Part 1: A least-privilege CI deployer | পর্ব ১: ন্যূনতম-অধিকারের CI ডিপ্লয়ার

**English:** A CI pipeline should be able to **update images of Deployments in `notes`**, and nothing else.
**বাংলা:** CI পাইপলাইন শুধু `notes`-এ Deployment-এর ইমেজ আপডেট করতে পারবে — আর কিছু নয়।

`rbac-ci.yaml`
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: notes
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
  namespace: notes
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "patch"]
  - apiGroups: ["apps"]
    resources: ["replicasets"]
    verbs: ["get", "list", "watch"]          # needed by `kubectl rollout status`
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer
  namespace: notes
subjects:
  - kind: ServiceAccount
    name: ci-deployer
    namespace: notes
roleRef:
  kind: Role
  name: deployer
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f rbac-ci.yaml
SA=system:serviceaccount:notes:ci-deployer
kubectl auth can-i patch deployments --as=$SA -n notes        # yes ✅
kubectl auth can-i delete deployments --as=$SA -n notes       # no
kubectl auth can-i get secrets --as=$SA -n notes              # no ✅
kubectl auth can-i patch deployments --as=$SA -n default      # no (other namespace)
```

### Part 2: Use it like CI would | পর্ব ২: CI-এর মতো ব্যবহার

```bash
# Short-lived token (1h) for the ServiceAccount | স্বল্পমেয়াদি টোকেন
TOKEN=$(kubectl create token ci-deployer -n notes --duration=1h)
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
CA=$(kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')

cat > /tmp/ci-kubeconfig <<EOF
apiVersion: v1
kind: Config
clusters: [{name: kind, cluster: {server: $SERVER, certificate-authority-data: $CA}}]
users: [{name: ci, user: {token: $TOKEN}}]
contexts: [{name: ci, context: {cluster: kind, user: ci, namespace: notes}}]
current-context: ci
EOF

export KUBECONFIG=/tmp/ci-kubeconfig
kubectl set image deploy/web web=notes-web:dev        # ✅ allowed
kubectl rollout status deploy/web
kubectl get secrets                                   # ❌ Forbidden
kubectl delete deploy web                             # ❌ Forbidden
unset KUBECONFIG
```

> 💡 **On EKS (Day 097)**, CI doesn't use ServiceAccount tokens at all. GitHub OIDC → IAM role → an **EKS access entry** mapped to a Kubernetes group bound with RBAC. No secrets anywhere. With **GitOps** (Day 098), CI doesn't touch the cluster at all.
> EKS-এ CI: OIDC → IAM রোল → EKS access entry → RBAC। GitOps-এ CI ক্লাস্টার স্পর্শই করে না।

### Part 3: Read-only access for developers | পর্ব ৩: ডেভেলপারদের রিড-অনলি অ্যাক্সেস

```yaml
# Bind the built-in "view" ClusterRole in ONE namespace to a group from your IdP
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: devs-view
  namespace: notes
subjects:
  - kind: Group
    name: notes-developers                  # from OIDC / EKS access entry
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io
```
```bash
kubectl auth can-i list pods -n notes --as=alice --as-group=notes-developers     # after applying: yes
kubectl auth can-i get secrets -n notes --as=alice --as-group=notes-developers   # no ✅
```

### Part 4: App ServiceAccounts | পর্ব ৪: অ্যাপের ServiceAccount

**English:** Every pod runs as a ServiceAccount (`default` if unspecified), and by default its API token is **mounted into the pod**. Our apps never call the Kubernetes API, so don't give them a token at all:
**বাংলা:** প্রতিটি পড একটি ServiceAccount হিসেবে চলে, ডিফল্টে API টোকেন পডে মাউন্ট হয়। আমাদের অ্যাপ Kubernetes API ডাকে না, তাই টোকেনই দেবেন না:

```yaml
# in api.yaml / web.yaml pod spec | পড স্পেকে
    spec:
      automountServiceAccountToken: false
```
```bash
kubectl exec deploy/api -- ls /var/run/secrets/kubernetes.io/serviceaccount 2>&1 | head -2   # before: token present
```

## 🛡️ 3. Pod Security | পড সিকিউরিটি

### `securityContext`: least privilege for containers | কন্টেইনারের ন্যূনতম অধিকার

Add to the `api` and `web` containers | `api` ও `web` কন্টেইনারে যোগ করুন:
```yaml
          securityContext:
            runAsNonRoot: true                 # refuse to start as root | root হিসেবে চলবে না
            runAsUser: 10001                   # api only: see note below | শুধু api: নিচের নোট দেখুন
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true       # write only to mounted volumes | শুধু ভলিউমে লেখা
            capabilities:
              drop: ["ALL"]
            seccompProfile:
              type: RuntimeDefault
```

> ⚠️ **Gotcha:** our api Dockerfile (Day 032) says `USER app`, a *name*. With `runAsNonRoot: true`, the kubelet can't prove a name isn't root and refuses to start the pod (`CreateContainerConfigError: image has non-numeric user (app), cannot verify user is non-root`). Fix: set a numeric `runAsUser` (as above), or use `USER 10001` in the Dockerfile. `nginx-unprivileged` already uses the numeric UID 101, so `web` needs no `runAsUser`.
> api ইমেজে `USER app` নাম — kubelet যাচাই করতে পারে না; সংখ্যাসূচক `runAsUser` দিন। web (UID 101) ঠিক আছে।

**English:** `readOnlyRootFilesystem` breaks apps that write temp files. Mount an `emptyDir` at `/tmp` (and for nginx-unprivileged, at `/tmp` where it keeps its cache/pid).
**বাংলা:** `readOnlyRootFilesystem` টেম্প ফাইল লেখা অ্যাপ ভাঙে — `/tmp`-এ `emptyDir` মাউন্ট করুন।

```yaml
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
      volumes:
        - { name: tmp, emptyDir: {} }
```

```bash
kubectl apply -f api.yaml -f web.yaml
kubectl rollout status deploy/api && kubectl rollout status deploy/web
kubectl exec deploy/api -- sh -c 'id; touch /should-fail' 2>&1    # uid≠0, Read-only file system ✅
curl -s http://notes.localtest.me:8080/api/notes | jq length       # still works ✅
```

### Pod Security Admission (PSA) | পড সিকিউরিটি অ্যাডমিশন

**English:** Built-in admission control that checks pods against the **Pod Security Standards**: `privileged` → `baseline` → `restricted`. You configure it with **namespace labels**:
**বাংলা:** বিল্ট-ইন অ্যাডমিশন যা পডকে **Pod Security Standards** অনুযায়ী যাচাই করে — **namespace লেবেল** দিয়ে কনফিগার:

```bash
kubectl label namespace notes \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted --overwrite

kubectl rollout restart deploy/api deploy/web sts/db deploy/cache
# Warning: would violate PodSecurity "restricted:latest": ... (for db/cache: they run as root)
# Pods still start: baseline is enforced, restricted only WARNS | baseline প্রয়োগ, restricted সতর্ক করে

kubectl run priv-test --image=busybox:1.36 --overrides='{"spec":{"containers":[{"name":"p","image":"busybox:1.36","securityContext":{"privileged":true}}]}}'
# ❌ Error: violates PodSecurity "baseline:latest": privileged ✅ blocked
```

> 🎯 Goal: make **every** workload pass `restricted`, then switch `enforce` to `restricted`. For Postgres/Redis, set `runAsUser`/`fsGroup` to the image's non-root UID (e.g. 70 for postgres-alpine, 999 for redis) and add the remaining fields.
> লক্ষ্য: সব ওয়ার্কলোড `restricted` পাস করানো, তারপর enforce করা।

**Beyond PSA | PSA-র বাইরে:** policy engines **Kyverno** or **OPA Gatekeeper** enforce custom rules: "images only from ghcr.io/acme", "every pod has resource limits", "no `latest` tag".

### Commit | কমিট

```bash
git -C ~/notes-stack add k8s && git -C ~/notes-stack commit -m "feat(k8s): rbac for ci, hardened security contexts, pod security labels"
```

---

## ✅ Exercises | অনুশীলন

1. Make `db` and `cache` pass the `restricted` profile, then set `enforce=restricted` on `notes`. | db ও cache-কে restricted করুন।
2. Create a ClusterRole `pod-logs-reader` (get/list pods, get pods/log) and bind it to group `support` in all namespaces. | সাপোর্ট টিমের লগ পড়ার অনুমতি।
3. Use `kubectl auth can-i --list --as=system:serviceaccount:notes:default` to see what the default SA can do. | ডিফল্ট SA কী পারে?
4. Install Kyverno and write a policy that rejects images using the `:latest` tag. | Kyverno পলিসি।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Role vs ClusterRole? RoleBinding vs ClusterRoleBinding? | পার্থক্য?
2. How are users authenticated in Kubernetes? | ইউজার কীভাবে প্রমাণিত হয়?
3. What is a ServiceAccount and when do pods need its token? | ServiceAccount কী?
4. Which RBAC permissions are effectively admin? | কোন অনুমতি কার্যত অ্যাডমিন?
5. How do you prevent privileged containers in a namespace? | privileged কন্টেইনার কীভাবে ঠেকাবেন?

## 📚 Resources | রিসোর্স

- [RBAC authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kyverno](https://kyverno.io/)

---

[⬅️ Day 092](day-092-autoscaling.md) | [🏠 Home](../README.md) | [Day 094 ➡️](day-094-network-policies.md)
