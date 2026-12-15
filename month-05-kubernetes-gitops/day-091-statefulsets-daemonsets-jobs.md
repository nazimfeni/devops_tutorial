# Day 091: StatefulSets, DaemonSets, Jobs & CronJobs | দিন ৯১: স্টেটফুলসেট, ডেমনসেট, জব ও ক্রনজব

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 090](day-090-probes-self-healing.md) | [🏠 Home](../README.md) | [Day 092 ➡️](day-092-autoscaling.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Choose the right workload controller for each job | সঠিক ওয়ার্কলোড কন্ট্রোলার বাছাই
- Run Postgres as a StatefulSet with a headless Service and `volumeClaimTemplates` | StatefulSet-এ Postgres
- Run per-node agents with DaemonSets | DaemonSet দিয়ে প্রতি নোডে এজেন্ট
- Run one-off and scheduled work with Jobs and CronJobs (nightly backups) | Job ও CronJob (রাতের ব্যাকআপ)
- Understand operators | অপারেটর বোঝা

---

## 🧰 1. Workload Controllers | ওয়ার্কলোড কন্ট্রোলার

| Controller | Pods are… (EN) | পড… (বাংলা) | Use for |
|------------|----------------|-------------|---------|
| **Deployment** | Interchangeable, random names | বিনিময়যোগ্য | Stateless web/API/workers |
| **StatefulSet** | **Stable identity** (`db-0`, `db-1`), own disk each, ordered start/stop | **স্থির পরিচয়**, নিজস্ব ডিস্ক | Databases, Kafka, ZooKeeper, Elasticsearch |
| **DaemonSet** | **One per node** (or per matching node) | **প্রতি নোডে একটি** | Log shippers, monitoring agents, CNI, CSI |
| **Job** | Run **to completion** (retries on failure) | শেষ পর্যন্ত চলে | Migrations, batch, seeding |
| **CronJob** | Creates Jobs **on a schedule** | সময়সূচিতে Job | Backups, reports, cleanups |

```mermaid
flowchart TB
    subgraph STS["StatefulSet db (headless Service db)"]
        D0["db-0<br/>💾 data-db-0"] --> D1["db-1<br/>💾 data-db-1"] --> D2["db-2<br/>💾 data-db-2"]
    end
    subgraph DS["DaemonSet node-agent"]
        N1["agent on node 1"] ~~~ N2["agent on node 2"] ~~~ N3["agent on node 3"]
    end
    CJ["⏰ CronJob 0 2 * * *"] --> J["Job (tonight)"] --> P["pod → exit 0 ✅"]
```

### StatefulSet guarantees | StatefulSet-এর নিশ্চয়তা

| Guarantee (EN) | নিশ্চয়তা (বাংলা) |
|----------------|-------------------|
| Stable names: `db-0`, `db-1`… survive rescheduling | স্থির নাম |
| Stable DNS per pod: `db-0.db.notes.svc.cluster.local` (via **headless** Service) | প্রতি পডে স্থির DNS |
| Stable storage: a PVC per pod from `volumeClaimTemplates`, **re-attached** to the same identity | প্রতি পডে নিজস্ব PVC |
| Ordered, one-at-a-time create/update/delete (by default) | ক্রমানুসারে |

> ⚠️ A StatefulSet does **not** make Postgres replicate. `replicas: 3` gives you three **independent** databases. Replication and failover need the database's own mechanisms, which is what **operators** (CloudNativePG, Zalando, Strimzi for Kafka) automate.
> StatefulSet নিজে রেপ্লিকেশন করে না — এজন্য **অপারেটর** লাগে।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
cd ~/notes-stack/k8s
kubectl config set-context --current --namespace=notes
```

### Part 1: Migrate Postgres to a StatefulSet | পর্ব ১: Postgres-কে StatefulSet-এ সরান

```bash
# 1. Back up | ব্যাকআপ
kubectl exec deploy/db -- sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > /tmp/notes-backup.sql
wc -l /tmp/notes-backup.sql

# 2. Remove the old Deployment + PVC + Service | পুরনোটা মুছুন
kubectl delete deploy db && kubectl delete pvc db-data && kubectl delete svc db
git mv db.yaml db-statefulset.yaml
```

`db-statefulset.yaml` (replace the content) | কনটেন্ট বদলান
```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None                  # headless: DNS → pod IPs (db-0.db) | হেডলেস
  selector: { app: db }
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db                  # the headless Service that gives pods DNS names
  replicas: 1
  selector:
    matchLabels: { app: db }
  template:
    metadata:
      labels: { app: db }
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          envFrom:
            - secretRef: { name: notes-db }
          env:
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { memory: 512Mi }
          readinessProbe:
            exec: { command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""] }
            periodSeconds: 5
          livenessProbe:
            exec: { command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\""] }
            periodSeconds: 15
            failureThreshold: 4
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:            # one PVC per pod: data-db-0, data-db-1… | প্রতি পডে একটি PVC
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

```bash
kubectl apply -f db-statefulset.yaml
kubectl rollout status sts/db
kubectl get sts,pods,pvc -l app=db         # pod db-0, PVC data-db-0 ✅

# 3. Restore | রিস্টোর
kubectl exec -i db-0 -- sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB"' < /tmp/notes-backup.sql
kubectl rollout restart deploy/api && kubectl rollout status deploy/api
curl -s http://notes.localtest.me:8080/api/notes | jq length      # your notes are back ✅

# Stable identity | স্থির পরিচয়
kubectl delete pod db-0 && kubectl get pods -l app=db -w           # comes back as db-0 with data-db-0
kubectl run dns --image=busybox:1.36 -it --rm --restart=Never -- nslookup db-0.db
```

> 📌 `volumeClaimTemplates` PVCs are **not deleted** when you delete the StatefulSet. That's a safety feature. Delete them explicitly when you really mean it.
> StatefulSet মুছলে PVC মুছে যায় না — নিরাপত্তার জন্য।

### Part 2: Job: seed sample data | পর্ব ২: Job দিয়ে নমুনা ডেটা

`seed-job.yaml`
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: seed-notes
spec:
  backoffLimit: 3                  # retries on failure | ব্যর্থ হলে পুনরায় চেষ্টা
  activeDeadlineSeconds: 120       # give up after 2 min | ২ মিনিট পর হাল ছাড়ে
  ttlSecondsAfterFinished: 600     # auto-delete 10 min after finishing | শেষে স্বয়ংক্রিয় মুছে ফেলা
  template:
    spec:
      restartPolicy: Never         # Jobs: Never or OnFailure
      containers:
        - name: seed
          image: curlimages/curl:8.11.1
          command: ["sh", "-c"]
          args:
            - |
              for t in "Learn Pods" "Learn Services" "Learn StatefulSets"; do
                curl -fsS -X POST http://api:8000/api/notes \
                  -H 'Content-Type: application/json' -d "{\"text\":\"$t\"}" || exit 1
              done
              echo "seeded ✅"
```

```bash
kubectl apply -f seed-job.yaml
kubectl wait --for=condition=complete job/seed-notes --timeout=60s
kubectl logs job/seed-notes
```

> 💡 **Database migrations** are a classic Job, run before a new version rolls out. You'll see this as a Helm hook (Day 095) or an Argo CD **PreSync hook** (Day 098).
> DB মাইগ্রেশন একটি ক্লাসিক Job — Helm hook বা Argo CD PreSync hook হিসেবে চলে।

### Part 3: CronJob: nightly backups | পর্ব ৩: CronJob দিয়ে রাতের ব্যাকআপ

`backup-cronjob.yaml`
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-backups
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests: { storage: 1Gi }
---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"            # 02:00 every day
  timeZone: "Asia/Dhaka"
  concurrencyPolicy: Forbid        # never two backups at once | একসাথে দুটি নয়
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: postgres:16-alpine
              envFrom:
                - secretRef: { name: notes-db }
              command: ["sh", "-c"]
              args:
                - |
                  set -e
                  export PGPASSWORD="$POSTGRES_PASSWORD"
                  F=/backups/notes-$(date +%Y%m%d-%H%M%S).sql.gz
                  pg_dump -h db -U "$POSTGRES_USER" "$POSTGRES_DB" | gzip > "$F"
                  ls -t /backups/*.sql.gz | tail -n +8 | xargs -r rm -f    # keep 7 | ৭টি রাখুন
                  ls -lh /backups
              volumeMounts:
                - name: backups
                  mountPath: /backups
          volumes:
            - name: backups
              persistentVolumeClaim:
                claimName: db-backups
```

```bash
kubectl apply -f backup-cronjob.yaml
kubectl create job --from=cronjob/db-backup backup-now     # trigger manually to test | হাতে চালান
kubectl wait --for=condition=complete job/backup-now --timeout=90s
kubectl logs job/backup-now
```

> ⚠️ Backups on a PVC in the **same cluster** aren't real disaster recovery. In production, upload to **S3** (with a role via IRSA/Pod Identity, Day 097) and **test restores** regularly.
> একই ক্লাস্টারের PVC-তে ব্যাকআপ আসল DR নয় — S3-এ পাঠান ও নিয়মিত রিস্টোর পরীক্ষা করুন।

### Part 4: DaemonSet: one agent per node | পর্ব ৪: DaemonSet

```bash
cat <<'EOF' | kubectl apply -n kube-system -f -
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-reporter
spec:
  selector:
    matchLabels: { app: node-reporter }
  template:
    metadata:
      labels: { app: node-reporter }
    spec:
      tolerations:                         # also run on the control-plane node | কন্ট্রোল প্লেনেও
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: reporter
          image: busybox:1.36
          env:
            - name: NODE
              valueFrom: { fieldRef: { fieldPath: spec.nodeName } }
          command: ["sh", "-c", "while true; do echo \"$(date +%T) node=$NODE load=$(cut -d' ' -f1 /host/proc/loadavg)\"; sleep 30; done"]
          volumeMounts:
            - { name: proc, mountPath: /host/proc, readOnly: true }
          resources:
            requests: { cpu: 5m, memory: 8Mi }
            limits: { memory: 32Mi }
      volumes:
        - name: proc
          hostPath: { path: /proc }
EOF
kubectl get ds node-reporter -n kube-system          # DESIRED 3 = number of nodes ✅
kubectl logs -n kube-system -l app=node-reporter --prefix --tail=1
kubectl delete ds node-reporter -n kube-system
```

**English:** Real DaemonSets you'll install: **Fluent Bit / Alloy** (logs), **node-exporter** (metrics, Month 6), CNI and CSI drivers, kube-proxy.
**বাংলা:** বাস্তবের DaemonSet: Fluent Bit (লগ), node-exporter (মেট্রিক), CNI, CSI, kube-proxy।

## 🤖 2. Operators | অপারেটর

**English:** An **operator** = a **CustomResourceDefinition** (new kind, e.g. `Cluster`) + a **controller** that encodes human operational knowledge (failover, backups, upgrades). You declare *"I want a 3-node Postgres cluster with daily S3 backups"* and it handles the rest.
**বাংলা:** **অপারেটর** = **CRD** (নতুন kind) + **কন্ট্রোলার** যা মানুষের অপারেশনাল জ্ঞান কোডে রূপান্তর করে (ফেইলওভার, ব্যাকআপ, আপগ্রেড)।

```yaml
# CloudNativePG example (concept) | উদাহরণ
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: notes-pg
spec:
  instances: 3                     # primary + 2 replicas, automatic failover
  storage:
    size: 10Gi
  backup:
    barmanObjectStore:
      destinationPath: s3://notes-backups/pg
```

### Commit | কমিট

```bash
git -C ~/notes-stack add k8s && git -C ~/notes-stack commit -m "feat(k8s): postgres statefulset, seed job, backup cronjob"
```

---

## ✅ Exercises | অনুশীলন

1. Restore from one of the CronJob's backup files into a fresh `db-restore` StatefulSet. | ব্যাকআপ থেকে রিস্টোর।
2. Make the seed Job **idempotent** (skip if notes already exist). | seed Job idempotent করুন।
3. Write a Job with `completions: 6` and `parallelism: 2`. Observe how pods run. | completions ও parallelism।
4. Install CloudNativePG on kind and create a 2-instance cluster. Kill the primary and watch failover. | CloudNativePG ফেইলওভার।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Deployment vs StatefulSet? | পার্থক্য?
2. Why does a StatefulSet need a headless Service? | কেন headless Service?
3. When would you use a DaemonSet? | কখন DaemonSet?
4. How do you run DB migrations in Kubernetes? | DB মাইগ্রেশন কীভাবে?
5. What is a Kubernetes operator? | অপারেটর কী?

## 📚 Resources | রিসোর্স

- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) · [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) · [CloudNativePG](https://cloudnative-pg.io/)

---

[⬅️ Day 090](day-090-probes-self-healing.md) | [🏠 Home](../README.md) | [Day 092 ➡️](day-092-autoscaling.md)
