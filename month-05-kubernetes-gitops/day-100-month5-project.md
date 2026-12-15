# Day 100: 🏆 Month 5 Project: Microservices on Kubernetes via GitOps | দিন ১০০: মাস ৫ প্রজেক্ট

> 🔴 **Level:** Advanced | **Time:** ~5-6 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৫-৬ ঘণ্টা

[⬅️ Day 099](day-099-service-mesh.md) | [🏠 Home](../README.md) | [Day 101 ➡️](../month-06-observability-sre/day-101-observability-concepts.md)

---

## 🎯 Project Goal | প্রজেক্টের লক্ষ্য

**English:** Turn `notes-gitops` into a **production-grade, fully GitOps-managed** platform for the notes app:
- five workloads (web, api, Postgres, Redis, plus scheduled/one-off jobs)
- secured, autoscaled and self-healing
- deployed to `dev` and `prod` by Argo CD from Git alone

Then prove it with failure tests and document it so a stranger could run it.

**বাংলা:** `notes-gitops`-কে notes অ্যাপের জন্য **প্রোডাকশন-মানের, সম্পূর্ণ GitOps-চালিত** প্ল্যাটফর্মে রূপান্তর করুন:
- পাঁচটি ওয়ার্কলোড (web, api, Postgres, Redis, ও জব)
- সুরক্ষিত, অটোস্কেলড ও সেলফ-হিলিং
- শুধু Git থেকে Argo CD দিয়ে `dev` ও `prod`-এ ডিপ্লয়

তারপর ব্যর্থতা-পরীক্ষা দিয়ে প্রমাণ করুন ও ডকুমেন্ট করুন।

---

## 🏗️ Architecture | আর্কিটেকচার

```mermaid
flowchart TB
    U["👤 Browser"] -->|"prod.notes.localtest.me:8080"| T["🚦 Traefik Ingress (ns traefik)"]
    subgraph NS["namespace notes-prod (PSA baseline/restricted · default-deny NetworkPolicies)"]
        T --> W["🌐 web ×3<br/>nginx-unprivileged · PDB"]
        W --> A["🐍 api ×3-12<br/>HPA · PDB · probes · spread"]
        A --> C[("⚡ cache<br/>Redis")]
        A --> D[("🐘 db-0<br/>Postgres StatefulSet · PVC")]
        M["🧱 db-migrate Job<br/>(Argo CD Sync hook)"] --> D
        R["📊 notes-report CronJob<br/>(hourly)"] --> D
        B["💾 db-backup CronJob<br/>(nightly) → PVC"] --> D
        S["🔐 SealedSecret → Secret notes-db"] -.-> A & D & M & R & B
    end
    subgraph GITOPS["GitOps"]
        G["📁 notes-gitops (GitHub)"] --> ARGO["🐙 Argo CD (ns argocd)<br/>root → notes-dev, notes-prod"]
    end
    ARGO -->|"sync waves: db/cache → migrate → api/web"| NS
    CI["⚙️ notes-stack CI"] -->|"commit image tag"| G
```

## 📋 Requirements | প্রয়োজনীয়তা

| # | Requirement (EN) | প্রয়োজনীয়তা (বাংলা) | Day |
|---|------------------|----------------------|-----|
| 1 | Everything in `notes-gitops`; **no manual `kubectl apply`** to app namespaces | সব Git-এ; হাতে apply নয় | 096, 098 |
| 2 | Kustomize base + `dev`/`prod` overlays; images pinned by tag | base + overlay | 096 |
| 3 | Postgres as a StatefulSet with a PVC; Redis cache | StatefulSet ও PVC | 087, 091 |
| 4 | Schema created by a **migration Job** (not by the app at startup) | মাইগ্রেশন Job | 091, 098 |
| 5 | **Worker** workloads: hourly report CronJob + nightly backup CronJob | ওয়ার্কার CronJob | 091 |
| 6 | Requests/limits on every container; HPA on api; PDBs | রিসোর্স, HPA, PDB | 089, 090, 092 |
| 7 | Startup/readiness/liveness probes; graceful shutdown | প্রোব | 090 |
| 8 | Default-deny NetworkPolicies with explicit allows | NetworkPolicy | 094 |
| 9 | Non-root, read-only root FS, no SA token; PSA labels | পড সিকিউরিটি | 093 |
| 10 | Secrets only as SealedSecrets in Git | শুধু SealedSecret | 086 |
| 11 | Ingress with host per environment | Ingress | 088 |
| 12 | CI bumps dev on main, prod on `v*` tag | CI ট্যাগ বাম্প | 098 |
| 13 | README with diagram, runbook and test evidence | README ও রানবুক | — |

---

## 🛠️ Part 1: Migration Job (Argo CD Sync hook) | পর্ব ১: মাইগ্রেশন Job

**English:** Today the API runs `CREATE TABLE IF NOT EXISTS` on startup. With 12 replicas starting at once, that's 12 pods racing on DDL. Real migrations (adding columns, backfilling data) can't run safely that way. Move it into a **Job that runs once per sync, after the database is healthy and before the new API rolls out**.
**বাংলা:** এখন API চালু হওয়ার সময় টেবিল তৈরি করে — ১২টি রেপ্লিকা একসাথে DDL চালায়। এটি একটি **Job**-এ সরান যা প্রতি সিঙ্কে একবার চলে — DB প্রস্তুত হওয়ার **পরে**, নতুন API-র **আগে**।

`apps/notes/base/migrate-job.yaml`
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  annotations:
    argocd.argoproj.io/hook: Sync                           # runs during every sync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
    argocd.argoproj.io/sync-wave: "0"                       # after db (-1), before api (1)
spec:
  backoffLimit: 5
  activeDeadlineSeconds: 300
  template:
    metadata:
      labels: { app: db-migrate, role: db-client }
    spec:
      restartPolicy: OnFailure
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 70                                        # postgres user in the alpine image
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: migrate
          image: postgres:16-alpine
          env:
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: notes-db, key: DATABASE_URL } }
          command: ["sh", "-c"]
          args:
            - |
              set -e
              until pg_isready -d "$DATABASE_URL"; do echo "waiting for db…"; sleep 2; done
              psql "$DATABASE_URL" -v ON_ERROR_STOP=1 <<'SQL'
              CREATE TABLE IF NOT EXISTS notes (
                id SERIAL PRIMARY KEY,
                text TEXT NOT NULL,
                created_at TIMESTAMPTZ DEFAULT now()
              );
              CREATE INDEX IF NOT EXISTS notes_created_at_idx ON notes (created_at DESC);
              SQL
              echo "migrations applied ✅"
          resources:
            requests: { cpu: 10m, memory: 32Mi }
            limits: { memory: 64Mi }
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: { drop: ["ALL"] }
```

> 📌 Migrations must be **idempotent** (`IF NOT EXISTS`) and **backward-compatible**: old API pods keep running during the rollout, so add columns first and remove them in a *later* release ("expand → contract"). Real projects use a tool such as **Alembic**, Flyway or Atlas, often baked into the API image.
> মাইগ্রেশন idempotent ও পশ্চাৎ-সামঞ্জস্যপূর্ণ হতে হবে — "expand → contract"।

## 🛠️ Part 2: The Worker: Hourly Report CronJob | পর্ব ২: ওয়ার্কার CronJob

`apps/notes/base/report-cronjob.yaml`
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: notes-report
spec:
  schedule: "0 * * * *"
  timeZone: "Asia/Dhaka"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      ttlSecondsAfterFinished: 86400
      template:
        metadata:
          labels: { app: notes-report, role: db-client }
        spec:
          restartPolicy: OnFailure
          automountServiceAccountToken: false
          securityContext:
            runAsNonRoot: true
            runAsUser: 70
            seccompProfile: { type: RuntimeDefault }
          containers:
            - name: report
              image: postgres:16-alpine
              env:
                - name: DATABASE_URL
                  valueFrom: { secretKeyRef: { name: notes-db, key: DATABASE_URL } }
              command: ["sh", "-c"]
              args:
                - >-
                  psql "$DATABASE_URL" -At -c
                  "SELECT now()::timestamp(0) || ' total=' || count(*)
                   || ' last_24h=' || count(*) FILTER (WHERE created_at > now() - interval '1 day')
                   FROM notes"
              resources:
                requests: { cpu: 10m, memory: 32Mi }
                limits: { memory: 64Mi }
              securityContext:
                allowPrivilegeEscalation: false
                capabilities: { drop: ["ALL"] }
```

> 💡 In Month 6 this CronJob will push its numbers to **Prometheus** (Pushgateway) and alert if it fails. Today, `kubectl logs` is your report.
> মাস ৬-এ এটি Prometheus-এ মেট্রিক পাঠাবে।

## 🛠️ Part 3: Network Policies for DB Clients | পর্ব ৩: DB ক্লায়েন্টের নেটওয়ার্ক পলিসি

**English:** Jobs that talk to Postgres share the label `role: db-client`. One egress policy covers them all, and the `db` policy accepts them.
**বাংলা:** Postgres-এ যোগাযোগকারী জবগুলোর লেবেল `role: db-client` — একটি egress পলিসি সবার জন্য।

Add to the `db` policy's `ingress[0].from` in `base/netpol.yaml` | `db` পলিসিতে যোগ করুন:
```yaml
        - podSelector:
            matchLabels: { role: db-client }
```

`apps/notes/base/netpol-db-clients.yaml`
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-clients
spec:
  podSelector:
    matchLabels: { role: db-client }
  policyTypes: ["Egress"]
  egress:
    - to:
        - podSelector:
            matchLabels: { app: db }
      ports:
        - { protocol: TCP, port: 5432 }
```

Also add `role: db-client` to the backup CronJob's pod template labels (next to `app: db-backup`). | ব্যাকআপ CronJob-এও লেবেল দিন।

## 🛠️ Part 4: Wire it into the base | পর্ব ৪: base-এ যুক্ত করুন

`apps/notes/base/kustomization.yaml`: add the three resources and the `patches:` block, and **replace** the `configMapGenerator` with this one (new `SKIP_DB_INIT`) | তিনটি রিসোর্স ও patches যোগ করুন, configMapGenerator বদলান:
```yaml
resources:
  # …existing files…
  - migrate-job.yaml
  - report-cronjob.yaml
  - netpol-db-clients.yaml

configMapGenerator:
  - name: notes-config
    literals:
      - LOG_LEVEL=info
      - REDIS_URL=redis://cache:6379/0
      - APP_VERSION=dev
      - SKIP_DB_INIT=1               # the migration Job owns the schema now | স্কিমা Job-এর দায়িত্ব
    files:
      - motd.txt

patches:
  # Sync waves: data first, then migrate (wave 0), then the app | ক্রম: ডেটা → মাইগ্রেট → অ্যাপ
  - patch: |-
      apiVersion: apps/v1
      kind: StatefulSet
      metadata:
        name: db
        annotations: { argocd.argoproj.io/sync-wave: "-1" }
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: cache
        annotations: { argocd.argoproj.io/sync-wave: "-1" }
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: api
        annotations: { argocd.argoproj.io/sync-wave: "1" }
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
        annotations: { argocd.argoproj.io/sync-wave: "1" }
```

```bash
cd ~/notes-gitops/apps/notes
kubectl kustomize overlays/prod | kubeconform -strict -ignore-missing-schemas -summary
kubectl kustomize overlays/prod | grep -B2 -A1 "sync-wave"
git -C ~/notes-gitops add . && git -C ~/notes-gitops commit -m "feat: migration hook, report worker, db-client policies, sync waves" && git -C ~/notes-gitops push
```

Watch Argo CD run the waves | ওয়েভ দেখুন:
```bash
argocd app sync notes-prod && argocd app wait notes-prod --health --timeout 300
kubectl -n notes-prod get jobs,cronjobs
kubectl -n notes-prod logs job/db-migrate                 # migrations applied ✅
kubectl -n notes-prod create job --from=cronjob/notes-report report-now
kubectl -n notes-prod wait --for=condition=complete job/report-now --timeout=60s && kubectl -n notes-prod logs job/report-now
```

## 🛠️ Part 5: Production Hardening Checklist | পর্ব ৫: প্রোডাকশন হার্ডেনিং

Go through this list for `overlays/prod` and fix whatever is missing | প্রতিটি যাচাই করুন:

```bash
NS=notes-prod
# 1. Every container has requests & a memory limit | সব কন্টেইনারে রিসোর্স
kubectl -n $NS get deploy,sts -o json | jq -r '.items[] | .metadata.name as $n | .spec.template.spec.containers[] |
  "\($n)/\(.name): req=\(.resources.requests // "❌") lim=\(.resources.limits.memory // "❌")"'
# 2. Probes everywhere | সব জায়গায় প্রোব
kubectl -n $NS get deploy,sts -o json | jq -r '.items[] | .metadata.name as $n | .spec.template.spec.containers[] |
  "\($n): readiness=\(if .readinessProbe then "✅" else "❌" end) liveness=\(if .livenessProbe then "✅" else "❌" end)"'
# 3. Nothing runs as root (where possible) | root হিসেবে নয়
kubectl -n $NS get pods -o json | jq -r '.items[] | "\(.metadata.name): runAsNonRoot=\(.spec.containers[0].securityContext.runAsNonRoot // .spec.securityContext.runAsNonRoot // "❌")"'
# 4. Policies & budgets | পলিসি ও বাজেট
kubectl -n $NS get networkpolicy,pdb,hpa
# 5. No plain Secrets in Git | Git-এ সাধারণ Secret নেই
grep -rl "kind: Secret$" ~/notes-gitops || echo "no plain Secrets ✅"
```

**Stretch:** make `db`/`cache` pass the `restricted` Pod Security profile (Day 093 exercise 1) and set `enforce: restricted` on `notes-prod`. | db/cache-কে restricted করুন।

---

## 🚀 Part 6: Prove It: Test Scenarios | পর্ব ৬: প্রমাণ করুন

Record the command, what you observed, and a screenshot for each, in `notes-gitops/docs/test-report.md`. | প্রতিটির ফলাফল লিখে রাখুন।

| # | Scenario (EN) | পরিস্থিতি (বাংলা) | How | Expected |
|---|---------------|-------------------|-----|----------|
| 1 | Pod dies | পড মারা যায় | `kubectl -n notes-prod delete pod -l app=notes-api --wait=false` while `curl` loops | No failed requests; new pods Ready |
| 2 | Node maintenance | নোড রক্ষণাবেক্ষণ | `kubectl drain course-worker --ignore-daemonsets --delete-emptydir-data` | PDBs respected; app stays up; `uncordon` after |
| 3 | Traffic spike | ট্রাফিক বৃদ্ধি | Day 092 load generator against `api.notes-prod` | HPA 3 → up to 12; back down after load |
| 4 | DB restart | DB রিস্টার্ট | `kubectl -n notes-prod delete pod db-0` | `/health` 503 briefly, recovers, **data intact** |
| 5 | Lateral movement | পার্শ্বিক চলাচল | Day 094 `check` helper: web→db, random→api | ❌ BLOCKED |
| 6 | Manual drift | হাতের পরিবর্তন | `kubectl -n notes-prod set image deploy/api api=nginx` | Argo CD self-heals within seconds |
| 7 | Bad release | খারাপ রিলিজ | Commit a non-existent image tag to prod | Rollout stalls: new pods never become Ready, so the old ReplicaSet keeps serving; `git revert` fixes it |
| 8 | New release | নতুন রিলিজ | `git tag v1.6.0` in notes-stack | CI → GHCR → commit to overlays/prod → Argo CD → `/version` shows 1.6.0 |
| 9 | Backup & restore drill | ব্যাকআপ ও রিস্টোর মহড়া | Trigger `db-backup`, restore into `notes-dev` | Same note count in dev |
| 10 | Disaster recovery | দুর্যোগ পুনরুদ্ধার | `kind delete cluster --name course`, recreate, install Argo CD + `kubectl apply -f bootstrap/root.yaml` | Everything returns from Git* |

> \* Scenario 10 teaches the **two things Git can't hold**. First, the **Sealed Secrets private key**: back it up with `kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-key.yaml` (store it offline, never in Git!) and restore it before Argo CD syncs. Second, **data** (PVCs): that's what the backups are for. Platform charts (Traefik, Sealed Secrets) also need reinstalling, unless you made them Argo CD Applications (Day 098 exercise 2).
> দৃশ্য ১০ শেখায় Git দুটি জিনিস রাখতে পারে না: **Sealed Secrets প্রাইভেট কী** (অফলাইনে ব্যাকআপ) ও **ডেটা** (ব্যাকআপ)।

**Scenario 7 detail | বিস্তারিত:**
```bash
cd ~/notes-gitops/apps/notes/overlays/prod
# needs the standalone kustomize CLI (or edit newTag by hand) | হাতেও বদলাতে পারেন
kustomize edit set image notes-api=ghcr.io/your-github-user/notes-api:9.9.9-does-not-exist
git commit -am "prod: bad release (test)" && git push && argocd app sync notes-prod --async
kubectl -n notes-prod get pods -l app=notes-api      # new pod ImagePullBackOff; old pods still Running ✅
curl -s -o /dev/null -w "%{http_code}\n" http://prod.notes.localtest.me:8080/api/notes   # 200 ✅
git revert --no-edit HEAD && git push                # rollback = revert | রোলব্যাক
```

---

## 📁 Part 7: Deliverables | পর্ব ৭: জমা দেওয়ার বিষয়

`notes-gitops/README.md` should contain | থাকতে হবে:
- The **architecture diagram** above, adapted to your setup | আর্কিটেকচার ডায়াগ্রাম
- **Repo layout** and "how to change something" (PR → merge → Argo CD) | কীভাবে পরিবর্তন করবেন
- **Bootstrap from zero** steps (cluster → platform → Argo CD → root app → sealed key restore) | শূন্য থেকে শুরু
- **Runbook**: what to check when `/health` fails, pods crash-loop, a sync is stuck, or a migration fails | রানবুক
- Link to `docs/test-report.md` with the 10 scenarios | টেস্ট রিপোর্ট

**Runbook snippet | রানবুক নমুনা:**
```markdown
### Sync stuck on db-migrate
1. `kubectl -n notes-prod logs job/db-migrate`: SQL error? Fix the migration in Git.
2. `waiting for db…` forever? Check `kubectl -n notes-prod get pods -l app=db`, the db-clients NetworkPolicy and the notes-db secret.
3. Retry: `argocd app sync notes-prod` (BeforeHookCreation deletes the old Job).
```

## ✅ Stretch Exercises | অতিরিক্ত অনুশীলন

1. Manage **platform** components (Traefik, Sealed Secrets, metrics-server) as Argo CD Applications in `argocd/platform/`. Scenario 10 then needs only Argo CD + the sealed key. | প্ল্যাটফর্মও GitOps-এ।
2. Replace the Postgres StatefulSet with a **CloudNativePG** `Cluster` (2 instances) and repeat scenario 4. | CloudNativePG।
3. Replace the api Deployment with an **Argo Rollouts** canary (20% → pause → 50% → 100%). | Argo Rollouts ক্যানারি।
4. Deploy the prod overlay to the **EKS** cluster from Day 097 as a second Argo CD destination. Remember to destroy it! | EKS-এ prod।
5. Add a GitHub Actions workflow to `notes-gitops` that runs `kustomize build | kubeconform` on every PR. | PR-এ যাচাই।

---

## 📋 Month 5 Self-Assessment | মাস ৫ আত্ম-মূল্যায়ন

| Skill | ✅ I can… (EN) | ✅ আমি পারি… (বাংলা) |
|-------|---------------|---------------------|
| Architecture | Explain the control plane, nodes, etcd and the reconciliation loop | আর্কিটেকচার ব্যাখ্যা |
| kubectl | Navigate contexts/namespaces, inspect, debug (`describe`, `logs`, `exec`, `debug`, events) | kubectl ও ডিবাগিং |
| Workloads | Choose and write Pods, Deployments, StatefulSets, DaemonSets, Jobs, CronJobs | ওয়ার্কলোড |
| Networking | Services, DNS, Ingress/Gateway API, NetworkPolicies | নেটওয়ার্কিং |
| Config & storage | ConfigMaps, Secrets/Sealed Secrets, PV/PVC/StorageClass | কনফিগ ও স্টোরেজ |
| Reliability | Requests/limits, QoS, probes, PDBs, spread, graceful shutdown, HPA | নির্ভরযোগ্যতা |
| Security | RBAC, ServiceAccounts, securityContext, Pod Security Admission | নিরাপত্তা |
| Packaging | Write a Helm chart; build Kustomize bases/overlays; choose between them | Helm ও Kustomize |
| Cloud K8s | Provision EKS with Terraform, Pod Identity, EBS CSI, load balancers | EKS |
| GitOps | Run Argo CD, app-of-apps, sync waves/hooks, CI → GitOps handoff, rollback by revert | GitOps |
| Mesh | Explain mTLS, traffic splitting, and when a mesh is (not) worth it | সার্ভিস মেশ |

**🎯 Goal | লক্ষ্য:** 9/11 or more confident before Month 6. | মাস ৬-এর আগে কমপক্ষে ৯/১১।

## 🎤 Mock Interview | মক ইন্টারভিউ

1. "Walk me through what happens, step by step, from `git push` on the app repo to new pods serving traffic." | `git push` থেকে নতুন পড পর্যন্ত ধাপগুলো বলুন।
2. "A pod is in `CrashLoopBackOff`. How do you debug it?" | CrashLoopBackOff কীভাবে ডিবাগ করবেন?
3. "How do you run database migrations safely with rolling updates?" | রোলিং আপডেটে নিরাপদ মাইগ্রেশন?
4. "How do secrets get from a developer's laptop into a running pod in your setup?" | সিক্রেট কীভাবে পডে পৌঁছায়?
5. "Your api is slow under load. What Kubernetes-level levers do you have?" | লোডে api ধীর — কী করবেন?
6. "If the whole cluster disappeared, how long until you're back, and what would you need?" | পুরো ক্লাস্টার হারালে কীভাবে ফিরবেন?
7. "Helm or Kustomize? Defend your choice for this project." | Helm না Kustomize — যুক্তি দিন।

<details>
<summary>💡 Hints for Q1 & Q6 | ইঙ্গিত</summary>

**Q1:**
1. PR merged.
2. CI tests, builds, scans and pushes `notes-api:sha-abc1234` to GHCR.
3. CI commits the new tag to `notes-gitops/overlays/dev`.
4. Argo CD detects the commit (poll or webhook) and renders Kustomize.
5. Argo CD applies in waves: migrate Job, then a Deployment patch.
6. The Deployment controller creates a new ReplicaSet; the scheduler places the pods; kubelet pulls the image.
7. Probes pass, so the pod joins the EndpointSlices, and Traefik routes to it.
8. Old pods are removed only as new ones become Ready, and get SIGTERM after the preStop hook, so there's zero downtime.

**Q6:**
- Recreate the cluster (kind, or Terraform for EKS, ~15 min).
- Restore the Sealed Secrets key.
- Install Argo CD and apply `root.yaml`; Git restores every manifest.
- Restore DB data from the latest off-cluster backup.
- RTO is minutes to an hour; RPO equals your backup interval, which is why backups must leave the cluster.
</details>

## 🔭 Month 6 Preview | মাস ৬-এর ঝলক

**English:** Your platform runs itself, but **can you see inside it**? When `/api/notes` gets slow at 3 a.m., what tells you, and where do you look? In **Month 6: Observability, DevSecOps, SRE & Career** you'll learn:
- **Observability:** Prometheus metrics, Grafana dashboards, Alertmanager, Loki logs, OpenTelemetry traces for notes-stack
- **DevSecOps:** SAST/SCA, secret scanning, SBOMs and image signing, Vault/External Secrets, Kyverno policies
- **SRE:** SLIs/SLOs and error budgets, incident management and postmortems, chaos engineering, k6 load tests, DR
- **Capstone & career:** an end-to-end capstone, plus resume, interviews and certifications

**বাংলা:** আপনার প্ল্যাটফর্ম নিজে চলে — কিন্তু **ভেতরে কী হচ্ছে দেখতে পান কি**? রাত ৩টায় `/api/notes` ধীর হলে কে জানাবে, কোথায় খুঁজবেন? **মাস ৬: অবজারভেবিলিটি, DevSecOps, SRE ও ক্যারিয়ার**-এ শিখবেন:
- **অবজারভেবিলিটি:** Prometheus, Grafana, Alertmanager, Loki, OpenTelemetry
- **DevSecOps:** SAST/SCA, সিক্রেট স্ক্যানিং, SBOM ও ইমেজ সাইনিং, Vault, Kyverno
- **SRE:** SLI/SLO ও এরর বাজেট, ইনসিডেন্ট ম্যানেজমেন্ট, কেওস ইঞ্জিনিয়ারিং, k6, DR
- **ক্যাপস্টোন ও ক্যারিয়ার:** পূর্ণাঙ্গ ক্যাপস্টোন, রিজিউমি, ইন্টারভিউ ও সার্টিফিকেশন

```mermaid
flowchart LR
    M4["✅ Month 4<br/>AWS + Terraform"] --> M5["✅ Month 5<br/>Kubernetes + GitOps"] --> M6["🔜 Month 6<br/>Observability · DevSecOps · SRE · Career"] --> JOB["💼 DevOps Engineer"]
```

> 🎉 **Congratulations | অভিনন্দন!** You run a multi-environment, self-healing, autoscaled, policy-secured application where **Git is the only way in**. That's how modern platform teams work. Pin `notes-gitops` on your GitHub profile next to `notes-stack` and `notes-infra`. The three repos together tell the whole story: **app → infrastructure → delivery**.
> আপনি এখন এমন একটি মাল্টি-এনভায়রনমেন্ট, সেলফ-হিলিং, অটোস্কেলড, নিরাপদ অ্যাপ চালান যেখানে **Git-ই একমাত্র প্রবেশপথ**। তিনটি রিপো মিলে পুরো গল্প: **অ্যাপ → অবকাঠামো → ডেলিভারি**।

---

[⬅️ Day 099](day-099-service-mesh.md) | [🏠 Home](../README.md) | [Day 101 ➡️](../month-06-observability-sre/day-101-observability-concepts.md)
