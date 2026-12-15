# Day 116: Platform Engineering & Internal Developer Platforms | দিন ১১৬: প্ল্যাটফর্ম ইঞ্জিনিয়ারিং

> 🔴 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 115](day-115-backup-dr-ha.md) | [🏠 Home](../README.md) | [Day 117 ➡️](day-117-mlops-ai-devops.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain platform engineering, "platform as a product" and golden paths | প্ল্যাটফর্ম ইঞ্জিনিয়ারিং ও গোল্ডেন পাথ
- Understand IDP building blocks: catalog, templates, self-service infra, docs, scorecards | IDP-র উপাদান
- Build a **self-service golden path**: one script + one Git push → a new secure, observable service | **সেলফ-সার্ভিস গোল্ডেন পাথ**
- Register services in a **Backstage** catalog | Backstage ক্যাটালগ
- Measure platform success with DORA metrics and developer experience | DORA মেট্রিক দিয়ে সাফল্য মাপা

---

## 🛤️ 1. Why Platform Engineering? | কেন প্ল্যাটফর্ম ইঞ্জিনিয়ারিং?

**English:** Look at what one service now needs: Dockerfile, CI with tests and 5 scanners, signing, Kustomize base/overlays, sealed secrets, NetworkPolicies, ServiceMonitor, dashboards, alerts, SLOs, Argo CD apps. Asking every product team to master all of that ("you build it, you run it" taken to the extreme) creates **cognitive overload**. **Platform engineering** builds an **Internal Developer Platform (IDP)**: a curated, self-service layer where the secure, observable, compliant way is also the **easiest** way. That's the **golden path** (or paved road).
**বাংলা:** একটি সার্ভিসের জন্য এখন কত কিছু লাগে দেখুন — Dockerfile, ৫টি স্ক্যানারসহ CI, সাইনিং, Kustomize, সিক্রেট, NetworkPolicy, মনিটরিং, SLO, Argo CD। প্রতিটি টিমকে সব শেখানো = **জ্ঞানীয় চাপ**। **প্ল্যাটফর্ম ইঞ্জিনিয়ারিং** একটি **IDP** বানায় — যেখানে নিরাপদ ও পর্যবেক্ষণযোগ্য উপায়টিই **সবচেয়ে সহজ** উপায়: **গোল্ডেন পাথ**।

```mermaid
flowchart TB
    DEV["👩‍💻 Product developer<br/>'I need a new service'"] --> PORTAL["🏠 Developer portal (Backstage)<br/>catalog · templates · docs · scorecards"]
    PORTAL --> TPL["📐 Golden-path template<br/>repo + CI + manifests + monitoring + policies"]
    TPL --> GIT["📁 Git (PR)"]
    GIT --> ARGO["🐙 Argo CD / ApplicationSet"]
    GIT --> XP["☁️ Crossplane / Terraform<br/>self-service infra (DB, bucket)"]
    ARGO --> K8S["☸️ Kubernetes + guardrails<br/>(Kyverno, PSA, NetworkPolicy)"]
    K8S --> OBS["📊 Observability by default"]
    PT["🛠️ Platform team<br/>(treats the platform as a PRODUCT)"] -. builds & supports .-> PORTAL & TPL & ARGO & XP & K8S & OBS
```

| Principle (EN) | নীতি (বাংলা) |
|----------------|--------------|
| **Platform as a product**: developers are customers; do user research, have a roadmap, measure adoption | প্ল্যাটফর্ম একটি পণ্য |
| **Golden paths, not golden cages**: opinionated defaults, but escape hatches exist | খাঁচা নয়, পথ |
| **Self-service** via APIs/Git/portal, not tickets | টিকিট নয়, সেলফ-সার্ভিস |
| **Thinnest viable platform**: start with docs + templates; don't build a cloud | সবচেয়ে পাতলা কার্যকর প্ল্যাটফর্ম |
| Team Topologies: **platform team** enables **stream-aligned teams** | টিম টপোলজি |

| Building block | Tools |
|----------------|-------|
| Developer portal & software catalog | **Backstage** (CNCF), Port, Cortex |
| Templates / scaffolding | Backstage Software Templates, cookiecutter, `gh repo create --template` |
| Deployment | Argo CD/Flux + ApplicationSets |
| Self-service infrastructure | **Crossplane** (cloud resources as K8s APIs), Terraform modules + Atlantis/HCP |
| Workload spec | Score, KubeVela, Helm/Kustomize conventions |
| Scorecards | Backstage Tech Insights, OpenSSF Scorecard |

---

## 🛠️ Hands-on Lab: A Golden Path in Our Platform | হাতে-কলমে: আমাদের গোল্ডেন পাথ

**English:** Goal: any developer creates a new service with **one command and one PR**. It gets a namespace with zero-trust networking, Pod Security, resource limits, an Ingress, a ServiceMonitor and an Argo CD Application, all **automatically**.
**বাংলা:** লক্ষ্য: **একটি কমান্ড ও একটি PR**-এ নতুন সার্ভিস — namespace, জিরো-ট্রাস্ট নেটওয়ার্ক, Pod Security, লিমিট, Ingress, ServiceMonitor ও Argo CD Application **স্বয়ংক্রিয়ভাবে**।

### Step 1: ApplicationSet: every `apps/*/overlays/dev` becomes an app | ধাপ ১: ApplicationSet

`~/notes-gitops/argocd/services-dev.yaml`
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: services-dev
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - git:
        repoURL: https://github.com/your-github-user/notes-gitops.git
        revision: main
        directories:
          - path: apps/*/overlays/dev
          - path: apps/notes/overlays/dev        # notes already has its own Application
            exclude: true
  template:
    metadata:
      name: '{{ index .path.segments 1 }}-dev'          # apps/<name>/overlays/dev → <name>-dev
    spec:
      project: default
      source:
        repoURL: https://github.com/your-github-user/notes-gitops.git
        targetRevision: main
        path: '{{ .path.path }}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{ index .path.segments 1 }}-dev'
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [CreateNamespace=true]
```

### Step 2: The scaffolding script (the "template") | ধাপ ২: স্ক্যাফোল্ডিং স্ক্রিপ্ট

`~/notes-gitops/scripts/new-service.sh`
```bash
#!/usr/bin/env bash
# Usage: scripts/new-service.sh <name> <image:tag> <port> [team]
# Golden path: secure + observable defaults for a new HTTP service | নিরাপদ ও পর্যবেক্ষণযোগ্য ডিফল্ট
set -euo pipefail
NAME=${1:?name}; IMAGE=${2:?image:tag}; PORT=${3:?port}; TEAM=${4:-unknown}
[[ "$NAME" =~ ^[a-z][a-z0-9-]{1,30}$ ]] || { echo "invalid name"; exit 1; }
[[ "$IMAGE" == *:* && "$IMAGE" != *:latest ]] || { echo "image needs a pinned tag"; exit 1; }
D="apps/$NAME"
[[ -e "$D" ]] && { echo "$D exists"; exit 1; }
mkdir -p "$D/base" "$D/overlays/dev"

cat > "$D/base/kustomization.yaml" <<EOF
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
labels:
  - pairs: { app.kubernetes.io/part-of: $NAME, team: $TEAM }
    includeSelectors: false
resources: [deployment.yaml, service.yaml, ingress.yaml, netpol.yaml, servicemonitor.yaml]
EOF

cat > "$D/base/deployment.yaml" <<EOF
apiVersion: apps/v1
kind: Deployment
metadata: { name: $NAME, labels: { app: $NAME } }
spec:
  replicas: 2
  selector: { matchLabels: { app: $NAME } }
  template:
    metadata: { labels: { app: $NAME } }
    spec:
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true, runAsUser: 10001, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: app
          image: $IMAGE
          ports: [{ name: http, containerPort: $PORT }]
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 256Mi }
          readinessProbe: { httpGet: { path: /, port: http }, periodSeconds: 5 }
          livenessProbe: { httpGet: { path: /, port: http }, periodSeconds: 15 }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts: [{ name: tmp, mountPath: /tmp }]
      volumes: [{ name: tmp, emptyDir: {} }]
EOF

cat > "$D/base/service.yaml" <<EOF
apiVersion: v1
kind: Service
metadata: { name: $NAME, labels: { app: $NAME } }
spec:
  selector: { app: $NAME }
  ports: [{ name: http, port: 80, targetPort: http }]
EOF

cat > "$D/base/ingress.yaml" <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: $NAME }
spec:
  ingressClassName: traefik
  rules:
    - host: $NAME.localtest.me
      http:
        paths:
          - { path: /, pathType: Prefix, backend: { service: { name: $NAME, port: { name: http } } } }
EOF

cat > "$D/base/netpol.yaml" <<EOF
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: $NAME-allow }
spec:
  podSelector: { matchLabels: { app: $NAME } }
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: traefik } }
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: monitoring } }
      ports: [{ protocol: TCP, port: $PORT }]
  egress:
    - to:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } }
          podSelector: { matchLabels: { k8s-app: kube-dns } }
      ports: [{ protocol: UDP, port: 53 }, { protocol: TCP, port: 53 }]
EOF

cat > "$D/base/servicemonitor.yaml" <<EOF
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata: { name: $NAME }
spec:
  selector: { matchLabels: { app: $NAME } }
  endpoints: [{ port: http, path: /metrics, interval: 30s }]
EOF

cat > "$D/overlays/dev/kustomization.yaml" <<EOF
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: $NAME-dev
resources: [namespace.yaml, ../../base]
EOF

cat > "$D/overlays/dev/namespace.yaml" <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: $NAME-dev
  labels:
    zero-trust: "true"                                  # Kyverno generates default-deny (Day 110)
    team: $TEAM
    pod-security.kubernetes.io/enforce: restricted
EOF

cat > "$D/catalog-info.yaml" <<EOF
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: $NAME
  annotations: { argocd/app-name: $NAME-dev }
spec: { type: service, lifecycle: experimental, owner: $TEAM }
EOF

kubectl kustomize "$D/overlays/dev" > /dev/null && echo "✅ $D created. Commit, open a PR, merge → Argo CD deploys $NAME-dev"
```

### Step 3: Use the golden path | ধাপ ৩: গোল্ডেন পাথ ব্যবহার

```bash
cd ~/notes-gitops && chmod +x scripts/new-service.sh
scripts/new-service.sh hello ghcr.io/stefanprodan/podinfo:6.7.1 9898 team-hello
git add argocd/services-dev.yaml apps/hello scripts && git commit -m "platform: golden path + hello service" && git push

kubectl -n argocd get applications | grep hello            # hello-dev: Synced/Healthy ✅
kubectl -n hello-dev get pods,networkpolicy                 # app pods + default-deny (Kyverno) + hello-allow
curl -s http://hello.localtest.me:8080 | jq .message        # 🎉 served through Traefik
```
🌐 Prometheus → Targets: `serviceMonitor/hello-dev/hello/0` UP (podinfo exposes `/metrics`). | মনিটরিং স্বয়ংক্রিয়।

**English:** Count what the developer *didn't* have to know: NetworkPolicy syntax, PSA labels, ServiceMonitors, Argo CD, Kyverno. That's the value of a platform. Delete `apps/hello` in Git and everything is pruned.
**বাংলা:** ডেভেলপারকে কী কী জানতে **হয়নি** গুনে দেখুন — এটাই প্ল্যাটফর্মের মূল্য। Git-এ `apps/hello` মুছলে সব মুছে যায়।

### Step 4: Software catalog (Backstage) | ধাপ ৪: সফটওয়্যার ক্যাটালগ

`~/notes-stack/catalog-info.yaml`
```yaml
apiVersion: backstage.io/v1alpha1
kind: System
metadata: { name: notes, description: Personal notes product }
spec: { owner: team-notes }
---
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: notes-api
  description: Notes REST API (Flask)
  annotations:
    github.com/project-slug: your-github-user/notes-stack
    argocd/app-name: notes-prod
    backstage.io/techdocs-ref: dir:.
  links:
    - { url: "http://grafana.localtest.me:8080/d/notes-api", title: Dashboard }
    - { url: "https://github.com/your-github-user/notes-gitops/blob/main/docs/runbooks.md", title: Runbooks }
  tags: [python, flask]
spec:
  type: service
  lifecycle: production
  owner: team-notes
  system: notes
  dependsOn: [resource:notes-postgres, resource:notes-redis]
---
apiVersion: backstage.io/v1alpha1
kind: Resource
metadata: { name: notes-postgres }
spec: { type: database, owner: team-notes, system: notes }
---
apiVersion: backstage.io/v1alpha1
kind: Resource
metadata: { name: notes-redis }
spec: { type: cache, owner: team-notes, system: notes }
```

Optional: run Backstage locally (Node.js 20/22 + Yarn, ~10 minutes) | ঐচ্ছিক: লোকালি Backstage:
```bash
npx @backstage/create-app@latest      # name: my-portal
cd my-portal && yarn start             # http://localhost:3000
# Catalog → Register existing component → URL of notes-stack/catalog-info.yaml (public repo)
```

### Step 5 (concept): Self-service infrastructure with Crossplane | ধাপ ৫ (ধারণা): Crossplane

```yaml
# A developer requests a database the same way they request a Deployment | Deployment-এর মতোই DB চাওয়া
apiVersion: platform.example.org/v1alpha1
kind: PostgresInstance                  # a platform-defined API (XRD + Composition)
metadata: { name: hello-db, namespace: hello-dev }
spec:
  size: small                           # platform maps "small" → db.t4g.micro, encrypted, backups 7 d
  version: "16"
# Crossplane creates the RDS instance, subnet group, SG and a connection Secret in hello-dev.
```

## 📈 2. Measuring the Platform | প্ল্যাটফর্ম মাপা

| DORA metric | Elite-ish target | Where we measure it |
|-------------|------------------|---------------------|
| **Deployment frequency** | On demand (many/day) | Commits to `notes-gitops` overlays by CI |
| **Lead time for changes** | < 1 day | PR merge in `notes-stack` → Argo CD Healthy in prod |
| **Change failure rate** | < 15% | Reverts / incidents per deploy (Day 112 records) |
| **Time to restore** (failed deployment recovery time) | < 1 hour | Incident timelines (MTTR) |

Plus developer experience: *time to first deploy for a new service*, survey satisfaction, golden-path **adoption %**. | ডেভেলপার অভিজ্ঞতাও মাপুন।

---

## ✅ Exercises | অনুশীলন

1. Turn `new-service.sh` into a **Backstage Software Template** (`template.yaml` with parameters + `fetch:template` + `publish:github:pull-request`). | Backstage টেমপ্লেট।
2. Add a prod overlay to the golden path and a second ApplicationSet `services-prod` that only picks apps that have `overlays/prod`. | prod overlay।
3. Write a Kyverno policy that **requires** the `team` label on every Namespace except system ones (a scorecard rule). | team লেবেল বাধ্যতামূলক।
4. Calculate your own DORA metrics from Git history for the last month (`git log` on `notes-gitops`). | নিজের DORA মেট্রিক।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is platform engineering and how is it different from DevOps and SRE? | পার্থক্য?
2. What's a golden path? Why "paths, not cages"? | গোল্ডেন পাথ কী?
3. What is Backstage used for? | Backstage কীসের জন্য?
4. How would you measure whether an internal platform is successful? | সাফল্য কীভাবে মাপবেন?
5. What are the DORA metrics? | DORA মেট্রিক কী?

## 📚 Resources | রিসোর্স

- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/)
- [Backstage](https://backstage.io/docs/) · [Crossplane](https://docs.crossplane.io/)
- [Argo CD ApplicationSet: Git generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/)
- [DORA research](https://dora.dev/) · [Team Topologies](https://teamtopologies.com/)

---

[⬅️ Day 115](day-115-backup-dr-ha.md) | [🏠 Home](../README.md) | [Day 117 ➡️](day-117-mlops-ai-devops.md)
