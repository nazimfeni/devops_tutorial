# Day 096: Kustomize | দিন ৯৬: Kustomize

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 095](day-095-helm.md) | [🏠 Home](../README.md) | [Day 097 ➡️](day-097-eks-terraform.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand Kustomize's template-free model: bases, overlays and patches | টেমপ্লেট-মুক্ত মডেল
- Use transformers: namespace, labels, images, replicas | ট্রান্সফর্মার ব্যবহার
- Generate ConfigMaps/Secrets with content hashes (automatic rollouts) | হ্যাশসহ ConfigMap জেনারেট
- Choose between Helm and Kustomize | Helm বনাম Kustomize
- Create the `notes-gitops` repository used by Argo CD on Day 098 | `notes-gitops` রিপো তৈরি

---

## 🧩 1. How Kustomize Works | Kustomize কীভাবে কাজ করে

**English:** Kustomize takes **plain, valid YAML** (the *base*) and applies **overlays**: small patches per environment. No `{{ }}` and no values file. Every file is real Kubernetes YAML you can read and validate. It's **built into kubectl** (`kubectl apply -k`, `kubectl kustomize`).
**বাংলা:** Kustomize **সাধারণ, বৈধ YAML** (*base*) নিয়ে প্রতিটি এনভায়রনমেন্টে ছোট **overlay** প্যাচ প্রয়োগ করে — কোনো `{{ }}` নেই। এটি **kubectl-এ বিল্ট-ইন**।

```mermaid
flowchart TB
    B["📁 base/<br/>api.yaml web.yaml db… + kustomization.yaml"]
    B --> D["📁 overlays/dev<br/>ns notes-dev · LOG_LEVEL=debug<br/>host dev.notes.localtest.me"]
    B --> P["📁 overlays/prod<br/>ns notes-prod · 3 web replicas<br/>pinned image 1.5.0 · bigger HPA"]
    D --> RD["kubectl kustomize overlays/dev → YAML"]
    P --> RP["kubectl kustomize overlays/prod → YAML"]
```

| Feature | `kustomization.yaml` field | What it does (EN) | কী করে (বাংলা) |
|---------|----------------------------|-------------------|----------------|
| Include files/dirs | `resources:` | Lists manifests or other kustomizations | ফাইল যুক্ত করে |
| Namespace | `namespace:` | Sets the namespace on every namespaced object | সব অবজেক্টে namespace |
| Labels | `labels:` | Adds labels (optionally to selectors) | লেবেল যোগ |
| Images | `images:` | Rewrites image name/tag **without patches** | ইমেজ/ট্যাগ পরিবর্তন |
| Replicas | `replicas:` | Overrides replica counts | রেপ্লিকা পরিবর্তন |
| Generators | `configMapGenerator`, `secretGenerator` | Builds ConfigMaps with a **hash suffix** and rewrites references | হ্যাশসহ ConfigMap |
| Patches | `patches:` | Strategic-merge or JSON6902 patches | প্যাচ |
| Components | `components:` | Reusable optional features (e.g. "with-monitoring") | পুনঃব্যবহারযোগ্য ফিচার |

---

## 🛠️ Hands-on Lab: The `notes-gitops` Repo | হাতে-কলমে: `notes-gitops` রিপো

**English:** From today, the **desired state of the cluster lives in its own Git repo**, separate from the application source (`notes-stack`). Day 098's Argo CD will watch this repo.
**বাংলা:** আজ থেকে **ক্লাস্টারের কাঙ্ক্ষিত অবস্থা আলাদা Git রিপোতে** থাকবে — অ্যাপের সোর্স (`notes-stack`) থেকে আলাদা। Day 098-এ Argo CD এই রিপো দেখবে।

### Step 1: Repository layout | ধাপ ১: রিপো কাঠামো

```
notes-gitops/
├── apps/
│   └── notes/
│       ├── base/                  # plain manifests from ~/notes-stack/k8s | সাধারণ ম্যানিফেস্ট
│       │   ├── kustomization.yaml
│       │   ├── motd.txt
│       │   ├── api.yaml  api-hpa.yaml  web.yaml  ingress.yaml
│       │   ├── db-statefulset.yaml  cache.yaml  backup-cronjob.yaml
│       │   └── pdb.yaml  netpol.yaml
│       └── overlays/
│           ├── dev/               # namespace notes-dev
│           └── prod/              # namespace notes-prod
├── platform/                      # traefik, sealed-secrets, metrics-server (Day 098)
└── argocd/                        # Argo CD Applications (Day 098)
```

```bash
mkdir -p ~/notes-gitops/apps/notes/{base,overlays/dev,overlays/prod} ~/notes-gitops/{platform,argocd}
cd ~/notes-gitops && git init -b main

# Copy the plain manifests (NOT config.yaml, sealed secret, seed job, rbac-ci) | সাধারণ ম্যানিফেস্ট কপি
cd ~/notes-stack/k8s
cp api.yaml api-hpa.yaml web.yaml ingress.yaml db-statefulset.yaml cache.yaml \
   backup-cronjob.yaml pdb.yaml netpol.yaml ~/notes-gitops/apps/notes/base/
kubectl get configmap notes-config -n notes -o jsonpath='{.data.motd\.txt}' > ~/notes-gitops/apps/notes/base/motd.txt 2>/dev/null \
  || echo "Welcome to Notes!" > ~/notes-gitops/apps/notes/base/motd.txt
cd ~/notes-gitops/apps/notes/base
sed -i '/^  namespace: notes$/d' *.yaml          # netpol.yaml (Day 094) had them | netpol.yaml-এ ছিল
grep -l "namespace: notes" *.yaml || echo "no hard-coded namespaces ✅"
```

> 📌 Base manifests must **not** hard-code `metadata.namespace`. The overlay decides. (The NetworkPolicies' `namespaceSelector`s for `traefik` and `kube-system` are labels, not metadata, so they stay.)
> base-এ namespace হার্ড-কোড করবেন না — overlay ঠিক করবে।

### Step 2: The base | ধাপ ২: base

`apps/notes/base/kustomization.yaml`
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

labels:
  - pairs:
      app.kubernetes.io/part-of: notes
    includeSelectors: false        # don't touch immutable selectors | সিলেক্টরে নয়

resources:
  - db-statefulset.yaml
  - cache.yaml
  - api.yaml
  - api-hpa.yaml
  - web.yaml
  - ingress.yaml
  - pdb.yaml
  - netpol.yaml
  - backup-cronjob.yaml

configMapGenerator:
  - name: notes-config             # → notes-config-<hash>; references in api.yaml get rewritten
    literals:
      - LOG_LEVEL=info
      - REDIS_URL=redis://cache:6379/0
      - APP_VERSION=dev
    files:
      - motd.txt

images:
  - name: notes-api                # matches "image: notes-api:dev" in api.yaml
    newTag: dev
  - name: notes-web
    newTag: dev
```

```bash
cd ~/notes-gitops/apps/notes
kubectl kustomize base | grep -E "^kind:|name: notes-config"
# kind: ConfigMap … name: notes-config-7g2f9k4b8m   ← hash suffix
# api Deployment now references notes-config-7g2f9k4b8m ✅
```

**English:** **Why the hash matters:** change `LOG_LEVEL` → new content → new name (`notes-config-<newhash>`) → the Deployment's pod template changes → **automatic rolling update**. That solves the Day 086 problem ("pods don't notice ConfigMap env changes") without Helm's checksum trick.
**বাংলা:** **হ্যাশ কেন জরুরি:** কনটেন্ট বদলালে নাম বদলায় → পড টেমপ্লেট বদলায় → **স্বয়ংক্রিয় রোলিং আপডেট**। Day 086-এর সমস্যার সমাধান।

### Step 3: Sealed secret per environment | ধাপ ৩: প্রতি এনভায়রনমেন্টে সিলড সিক্রেট

**English:** Sealed Secrets are bound to **name + namespace** by default, so each overlay needs its own. Generate random passwords that never touch Git in plain text:
**বাংলা:** Sealed Secret ডিফল্টে **নাম + namespace**-এ বাঁধা — তাই প্রতিটি overlay-তে আলাদা:

```bash
seal_db() {   # seal_db <namespace> <output-file>
  local PW; PW=$(openssl rand -hex 16)
  kubectl create secret generic notes-db -n "$1" --dry-run=client -o yaml \
    --from-literal=POSTGRES_USER=notes \
    --from-literal=POSTGRES_PASSWORD="$PW" \
    --from-literal=POSTGRES_DB=notes \
    --from-literal=DATABASE_URL="postgresql://notes:${PW}@db:5432/notes" \
  | kubeseal --format yaml > "$2"
}
cd ~/notes-gitops/apps/notes/overlays
seal_db notes-dev  dev/sealed-notes-db.yaml
seal_db notes-prod prod/sealed-notes-db.yaml
grep -c encryptedData dev/sealed-notes-db.yaml     # 1 ✅ safe to commit | কমিট নিরাপদ
```

### Step 4: The dev overlay | ধাপ ৪: dev overlay

`apps/notes/overlays/dev/kustomization.yaml`
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: notes-dev

resources:
  - namespace.yaml
  - ../../base
  - sealed-notes-db.yaml

labels:
  - pairs: { env: dev }
    includeSelectors: false

configMapGenerator:
  - name: notes-config
    behavior: merge                # change only some keys | কিছু কী বদলান
    literals:
      - LOG_LEVEL=debug

patches:
  - target: { kind: Ingress, name: notes }
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: dev.notes.localtest.me
      - op: remove
        path: /spec/tls
  - target: { kind: HorizontalPodAutoscaler, name: api }
    patch: |-
      - op: replace
        path: /spec/minReplicas
        value: 1
  - target: { kind: PodDisruptionBudget, name: api }
    patch: |-
      - op: replace
        path: /spec/minAvailable
        value: 0
```

`apps/notes/overlays/dev/namespace.yaml`
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: notes-dev
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/warn: restricted
```

> 📝 `remove /spec/tls`: the `localtest-tls` secret only exists in namespace `notes`. Exercise 2 brings TLS back with cert-manager.
> TLS সিক্রেট শুধু `notes`-এ আছে, তাই এখানে সরানো হলো।

### Step 5: The prod overlay | ধাপ ৫: prod overlay

`apps/notes/overlays/prod/kustomization.yaml`
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: notes-prod

resources:
  - namespace.yaml
  - ../../base
  - sealed-notes-db.yaml

labels:
  - pairs: { env: prod }
    includeSelectors: false

images:
  - name: notes-api
    newName: ghcr.io/your-github-user/notes-api
    newTag: "1.5.0"                 # pinned; CI bumps this on release (Day 098)
  - name: notes-web
    newName: ghcr.io/your-github-user/notes-web
    newTag: "1.5.0"

replicas:
  - name: web
    count: 3

configMapGenerator:
  - name: notes-config
    behavior: merge
    literals:
      - LOG_LEVEL=warn
      - APP_VERSION=1.5.0

patches:
  - path: api-resources.yaml        # strategic-merge patch file | স্ট্র্যাটেজিক মার্জ প্যাচ
  - target: { kind: Ingress, name: notes }
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: prod.notes.localtest.me
      - op: remove
        path: /spec/tls
  - target: { kind: HorizontalPodAutoscaler, name: api }
    patch: |-
      - op: replace
        path: /spec/minReplicas
        value: 3
      - op: replace
        path: /spec/maxReplicas
        value: 12
```

`apps/notes/overlays/prod/api-resources.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  template:
    spec:
      containers:
        - name: api                 # merged by container name | নাম দিয়ে মার্জ
          resources:
            requests: { cpu: 200m, memory: 192Mi }
            limits: { memory: 384Mi }
```

`apps/notes/overlays/prod/namespace.yaml`: same as dev with `name: notes-prod` (and `enforce: restricted` once Day 093 exercise 1 is done).

> 🏷️ **Cut the release first:** in `~/notes-stack`, run `git tag v1.5.0 && git push origin v1.5.0`. The Day 044 `release.yml` publishes it as `ghcr.io/<you>/notes-api:1.5.0` (`metadata-action`'s `{{version}}` drops the `v`).
> আগে রিলিজ ট্যাগ করুন — ইমেজ ট্যাগ হবে `1.5.0` (v ছাড়া)।

> ⚠️ The prod overlay pulls from **GHCR**. Make the `notes-api`/`notes-web` packages **public** (GitHub → Packages → Package settings), or add an `imagePullSecret`. kind nodes pull from the internet like any cluster.
> prod overlay GHCR থেকে ইমেজ টানে — প্যাকেজ public করুন বা imagePullSecret দিন।

### Step 6: Render, diff, validate, apply | ধাপ ৬: রেন্ডার, ডিফ, যাচাই, প্রয়োগ

```bash
cd ~/notes-gitops/apps/notes
diff <(kubectl kustomize overlays/dev) <(kubectl kustomize overlays/prod) | less    # env differences | পার্থক্য

# Schema validation (install kubeconform from its GitHub releases)
kubectl kustomize overlays/prod | kubeconform -strict -ignore-missing-schemas -summary

kubectl apply -k overlays/dev
kubectl -n notes-dev rollout status deploy/api
kubectl -n notes-dev get pods,svc,ingress,sealedsecret
curl -s http://dev.notes.localtest.me:8080/api/notes | jq length       # 0, fresh DB ✅

# Change config → automatic rollout | কনফিগ বদল → স্বয়ংক্রিয় রোলআউট
sed -i 's/LOG_LEVEL=debug/LOG_LEVEL=info/' overlays/dev/kustomization.yaml
kubectl diff -k overlays/dev | head -30          # shows the new ConfigMap name in the Deployment
kubectl apply -k overlays/dev && kubectl -n notes-dev rollout status deploy/api
sed -i 's/LOG_LEVEL=info/LOG_LEVEL=debug/' overlays/dev/kustomization.yaml    # put it back | ফেরত দিন
```

> 📌 Old hashed ConfigMaps are left behind after `kubectl apply -k`. Argo CD with **prune** (Day 098) cleans them up automatically.
> পুরনো হ্যাশড ConfigMap থেকে যায় — Argo CD prune পরিষ্কার করে।

### Step 7: Push to GitHub | ধাপ ৭: GitHub-এ পুশ

```bash
cd ~/notes-gitops
cat > README.md <<'EOF'
# notes-gitops
Desired state for the notes app. **Never `kubectl apply` by hand. Change Git.**
- apps/notes/base: shared manifests
- apps/notes/overlays/{dev,prod}: per-environment changes
EOF
git add . && git commit -m "feat: kustomize base + dev/prod overlays"
gh repo create notes-gitops --public --source=. --push      # or private + Argo CD credentials
```

## ⚖️ 2. Helm vs Kustomize | Helm বনাম Kustomize

| | **Helm** | **Kustomize** |
|--|----------|---------------|
| Model | Templates + values | Plain YAML + patches |
| Readability | Harder (Go templates) | Easy: everything is real YAML |
| Packaging & sharing | ✅ Charts, repos, OCI, versions | ❌ Just directories / Git refs |
| Lifecycle | Releases, hooks, rollback | None (pair with GitOps) |
| Best for | **Third-party software**, distributing apps to many users | **Your own apps**, per-environment overlays |
| Combine? | Kustomize can inflate charts (`helmCharts:`); Argo CD supports both | |

**বাংলা:** থার্ড-পার্টি সফটওয়্যারের জন্য Helm; নিজের অ্যাপ ও এনভায়রনমেন্ট overlay-এর জন্য Kustomize। অনেক টিম দুটোই ব্যবহার করে।

---

## ✅ Exercises | অনুশীলন

1. Create a **component** `components/debug-sidecar` that adds a busybox sidecar to `api`, and include it only in dev. | কম্পোনেন্ট তৈরি।
2. Install cert-manager with a self-signed ClusterIssuer and restore TLS in both overlays (Ingress annotation `cert-manager.io/cluster-issuer`). | cert-manager দিয়ে TLS।
3. Add a `staging` overlay that reuses prod but with 1 web replica. (Hint: an overlay can use another overlay as its base.) | staging overlay।
4. Convert the Day 095 Helm chart usage into Kustomize with `helmCharts:` and compare the output. | helmCharts দিয়ে তুলনা।

<details>
<summary>💡 Solution hint: Exercise 3 | সমাধানের ইঙ্গিত</summary>

```yaml
# overlays/staging/kustomization.yaml
resources: [../prod]          # inherits images, resources, etc.
namespace: notes-staging      # overrides prod's namespace
replicas:
  - { name: web, count: 1 }
# Remember: prod's namespace.yaml + sealed secret are for notes-prod, so you need
# your own namespace + sealed secret here and must drop prod's (patch with $patch: delete).
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What's the difference between a base and an overlay? | base ও overlay-এর পার্থক্য?
2. How does `configMapGenerator` trigger rollouts? | কীভাবে রোলআউট ঘটায়?
3. Strategic merge patch vs JSON6902 patch? | দুই ধরনের প্যাচের পার্থক্য?
4. When would you choose Kustomize over Helm, and vice versa? | কখন কোনটি?
5. Why keep a separate GitOps repo from the app source repo? | আলাদা GitOps রিপো কেন?

## 📚 Resources | রিসোর্স

- [Kustomize docs](https://kubectl.docs.kubernetes.io/references/kustomize/)
- [Declarative management with Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [kubeconform](https://github.com/yannh/kubeconform)

---

[⬅️ Day 095](day-095-helm.md) | [🏠 Home](../README.md) | [Day 097 ➡️](day-097-eks-terraform.md)
