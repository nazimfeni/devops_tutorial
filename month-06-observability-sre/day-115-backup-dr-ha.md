# Day 115: Backup, Disaster Recovery & High Availability | দিন ১১৫: ব্যাকআপ, DR ও হাই অ্যাভেইলেবিলিটি

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 114](day-114-load-testing-k6.md) | [🏠 Home](../README.md) | [Day 116 ➡️](day-116-platform-engineering.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Define **RPO** and **RTO** and choose a DR strategy by cost | RPO ও RTO
- Distinguish HA (survive a failure) from DR (recover from a disaster) | HA বনাম DR
- Back up the right things: Git, data, secrets keys, cluster state | কী ব্যাকআপ করবেন
- Ship database backups off-cluster and **test restores automatically** | স্বয়ংক্রিয় রিস্টোর পরীক্ষা
- Run a timed DR drill and know Velero, etcd snapshots and PITR | DR মহড়া, Velero, etcd

---

## 🧯 1. HA vs DR, RPO vs RTO | HA বনাম DR

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| **High availability** | Keep running **through** component failures (pod, node, AZ) with redundancy | ব্যর্থতার মধ্যেও চালু থাকা |
| **Disaster recovery** | **Restore** service after a large failure (region loss, data corruption, ransomware, `DROP TABLE`) | বড় বিপর্যয়ের পর পুনরুদ্ধার |
| **RPO** (Recovery Point Objective) | Max acceptable **data loss**, measured in time ("we can lose ≤ 15 min of writes") | সর্বোচ্চ ডেটা হারানো |
| **RTO** (Recovery Time Objective) | Max acceptable **downtime** until restored ("back within 1 h") | সর্বোচ্চ ডাউনটাইম |

```mermaid
flowchart LR
    LB["last good backup"] -- "RPO: data lost" --> X["💥 disaster"]
    X -- "RTO: downtime" --> R["✅ service restored"]
```

> ⚠️ **HA is not backup.** Replication copies a `DELETE FROM notes` to every replica in milliseconds. You need **point-in-time, immutable, off-site** backups too. Follow the **3-2-1 rule**: 3 copies, 2 media/services, 1 off-site (plus 1 immutable/offline).
> রেপ্লিকেশন ভুলও কপি করে — আলাদা, অপরিবর্তনীয়, অফ-সাইট ব্যাকআপ লাগে।

### DR strategies (AWS terms) | DR কৌশল

| Strategy | How (EN) | RPO / RTO | Cost |
|----------|----------|-----------|------|
| **Backup & restore** | Backups in another region; rebuild everything with IaC when needed | hours / hours | 💲 |
| **Pilot light** | Core data replicated (e.g. DB replica) in DR region; compute off | minutes / tens of min | 💲💲 |
| **Warm standby** | Scaled-down full copy running in DR region | seconds-minutes / minutes | 💲💲💲 |
| **Multi-site active/active** | Full capacity in 2+ regions, traffic split | ~0 / ~0 | 💲💲💲💲 |

### What must be backed up in *our* platform? | আমাদের প্ল্যাটফর্মে কী ব্যাকআপ দরকার?

| Asset | Where it lives | Backup method | Restore source |
|-------|----------------|---------------|----------------|
| Manifests, policies, dashboards | `notes-gitops` (GitHub) | Git **is** the backup (+ mirror) | Argo CD |
| Infrastructure | `notes-infra` + Terraform state (S3, versioned) | S3 versioning (Day 073) | `terraform apply` |
| Images | GHCR | Registry (+ rebuild from Git tag) | Pull |
| **Postgres data** | PVC | **pg_dump / PITR → object storage** | Restore job |
| **Sealed Secrets key** | `kube-system` Secret | Export once, store **offline** | Restore before Argo CD |
| Cluster-only state (CRs made by controllers, PVs) | etcd | Velero / etcd snapshots | Velero / etcdctl |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: S3-compatible storage (simulating off-site) | ধাপ ১: S3-সামঞ্জস্যপূর্ণ স্টোরেজ

**English:** In production this is an S3 bucket in **another region/account**, with versioning and Object Lock. In the lab we run **MinIO** in its own namespace.
**বাংলা:** প্রোডাকশনে এটি **অন্য রিজিয়ন/অ্যাকাউন্টের** S3 বাকেট (ভার্সনিং ও Object Lock সহ)। ল্যাবে আলাদা namespace-এ MinIO।

`~/notes-stack/platform/minio.yaml`
```yaml
apiVersion: v1
kind: Namespace
metadata: { name: backup }
---
apiVersion: v1
kind: Secret
metadata: { name: minio-creds, namespace: backup }
stringData: { AWS_ACCESS_KEY_ID: notes-backup, AWS_SECRET_ACCESS_KEY: change-me-lab-only }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: minio, namespace: backup }
spec:
  selector: { matchLabels: { app: minio } }
  template:
    metadata: { labels: { app: minio } }
    spec:
      containers:
        - name: minio
          image: minio/minio:RELEASE.2024-12-18T13-15-44Z   # pinned (Day 110 policy); lab only, community images are no longer actively published
          args: ["server", "/data"]
          env:
            - { name: MINIO_ROOT_USER, valueFrom: { secretKeyRef: { name: minio-creds, key: AWS_ACCESS_KEY_ID } } }
            - { name: MINIO_ROOT_PASSWORD, valueFrom: { secretKeyRef: { name: minio-creds, key: AWS_SECRET_ACCESS_KEY } } }
          ports: [{ containerPort: 9000 }]
          volumeMounts: [{ name: data, mountPath: /data }]
          resources: { requests: { cpu: 50m, memory: 128Mi }, limits: { memory: 512Mi } }
      volumes:
        - name: data
          emptyDir: {}                  # lab: lost on restart, fine for drills | ল্যাবের জন্য
---
apiVersion: v1
kind: Service
metadata: { name: minio, namespace: backup }
spec:
  selector: { app: minio }
  ports: [{ port: 9000 }]
```
```bash
kubectl apply -f ~/notes-stack/platform/minio.yaml
kubectl -n backup rollout status deploy/minio
kubectl -n backup run mkbucket --rm -i --restart=Never --image=amazon/aws-cli:2.22.0 \
  --env=AWS_ACCESS_KEY_ID=notes-backup --env=AWS_SECRET_ACCESS_KEY=change-me-lab-only \
  -- --endpoint-url http://minio.backup:9000 s3 mb s3://notes-backups
```

> 🛡️ Pinned tags keep Day 110's `disallow-latest-tag` policy happy. Also add `amazon/aws-cli:*` to the `restrict-registries` allow-list for `notes-*` namespaces, otherwise the backup jobs are rejected once that policy is enforced.
> Day 110-এর পলিসির জন্য ট্যাগ পিন করা; aws-cli ইমেজ allow-list-এ যোগ করুন।

> 💡 Any S3-compatible store works the same way (SeaweedFS, Garage, Ceph RGW, or real S3). Only the endpoint URL changes.
> যেকোনো S3-সামঞ্জস্যপূর্ণ স্টোরেজে একই — শুধু endpoint বদলায়।

### Step 2: Ship backups off-cluster | ধাপ ২: ব্যাকআপ ক্লাস্টারের বাইরে পাঠান

**English:** Upgrade the Day 091 CronJob: an **init container** dumps the DB into a shared `emptyDir`, then the main container uploads it to S3. The upload credentials come from a secret in `notes-dev`. In real life use ESO/Pod Identity; for the lab, create it from the same values.
**বাংলা:** Day 091-এর CronJob উন্নত করুন: **init container** ডাম্প নেয়, মূল কন্টেইনার S3-এ আপলোড করে।

```bash
kubectl -n notes-dev create secret generic backup-s3 \
  --from-literal=AWS_ACCESS_KEY_ID=notes-backup --from-literal=AWS_SECRET_ACCESS_KEY=change-me-lab-only
```

`notes-gitops/apps/notes/base/backup-cronjob.yaml`: replace the CronJob (the PVC is no longer needed) | CronJob বদলান:
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 * * * *"                 # hourly → RPO ≤ 1 h | প্রতি ঘণ্টায়
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        metadata:
          labels: { app: db-backup, role: db-client }
        spec:
          restartPolicy: OnFailure
          automountServiceAccountToken: false
          initContainers:
            - name: dump
              image: postgres:16-alpine
              envFrom: [{ secretRef: { name: notes-db } }]
              command: ["sh", "-c"]
              args:
                - |
                  set -e
                  export PGPASSWORD="$POSTGRES_PASSWORD"
                  pg_dump -h db -U "$POSTGRES_USER" --no-owner "$POSTGRES_DB" | gzip > /dump/notes-$(date -u +%Y%m%dT%H%M%SZ).sql.gz
                  ls -lh /dump
              volumeMounts: [{ name: dump, mountPath: /dump }]
              resources: { requests: { cpu: 20m, memory: 64Mi }, limits: { memory: 256Mi } }
          containers:
            - name: upload
              image: amazon/aws-cli:2.22.0
              envFrom: [{ secretRef: { name: backup-s3 } }]
              env:
                - { name: NS, valueFrom: { fieldRef: { fieldPath: metadata.namespace } } }
              command: ["sh", "-c"]
              args:
                - aws --endpoint-url http://minio.backup:9000 s3 cp /dump/ "s3://notes-backups/$NS/" --recursive
              volumeMounts: [{ name: dump, mountPath: /dump }]
              resources: { requests: { cpu: 20m, memory: 64Mi }, limits: { memory: 256Mi } }
          volumes:
            - { name: dump, emptyDir: {} }
```

Allow egress to the backup store: add to `base/netpol-db-clients.yaml` | egress অনুমতি:
```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backup-to-s3
spec:
  podSelector:
    matchLabels: { app: db-backup }
  policyTypes: ["Egress"]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: backup }
      ports:
        - { protocol: TCP, port: 9000 }
```
```bash
cd ~/notes-gitops && git add . && git commit -m "dr: off-cluster hourly db backups" && git push && argocd app sync notes-dev
kubectl -n notes-dev create job --from=cronjob/db-backup backup-now
kubectl -n notes-dev wait --for=condition=complete job/backup-now --timeout=120s
kubectl -n notes-dev logs job/backup-now -c upload          # upload: /dump/notes-…sql.gz to s3://notes-backups/notes-dev/…
```

> 📝 `backup-s3` is created by hand here, so the prod overlay needs its own copy (or an ExternalSecret, Day 109). Also remove the old `db-backups` PVC from the base. Prune will delete it, so copy anything you want to keep first.
> prod-এর জন্যও সিক্রেট লাগবে; পুরনো PVC prune হবে — আগে দরকারি ফাইল কপি করুন।

### Step 3: "A backup you haven't restored is not a backup" | ধাপ ৩: স্বয়ংক্রিয় রিস্টোর পরীক্ষা

**English:** A weekly job downloads the **latest** dump, restores it into a **throwaway Postgres inside the job**, and checks that data is really there. If the job fails, an alert fires.
**বাংলা:** সাপ্তাহিক জব সর্বশেষ ডাম্প নামিয়ে **জবের ভেতরেই অস্থায়ী Postgres-এ** রিস্টোর করে ও ডেটা যাচাই করে; ব্যর্থ হলে অ্যালার্ট।

`notes-gitops/apps/notes/base/restore-test-cronjob.yaml`
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: restore-test
spec:
  schedule: "30 3 * * 1"                # Mondays 03:30
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      backoffLimit: 0                   # a failure is a signal, don't hide it | ব্যর্থতা লুকাবেন না
      template:
        metadata:
          labels: { app: db-backup }    # reuses the S3 egress policy
        spec:
          restartPolicy: Never
          automountServiceAccountToken: false
          initContainers:
            - name: fetch-latest
              image: amazon/aws-cli:2.22.0
              envFrom: [{ secretRef: { name: backup-s3 } }]
              env:
                - { name: NS, valueFrom: { fieldRef: { fieldPath: metadata.namespace } } }
              command: ["sh", "-c"]
              args:
                - |
                  set -e
                  S3="aws --endpoint-url http://minio.backup:9000 s3"
                  LATEST=$($S3 ls "s3://notes-backups/$NS/" | sort | tail -1 | awk '{print $4}')
                  echo "latest backup: $LATEST"
                  $S3 cp "s3://notes-backups/$NS/$LATEST" /restore/latest.sql.gz
              volumeMounts: [{ name: restore, mountPath: /restore }]
          containers:
            - name: verify
              image: postgres:16-alpine
              securityContext: { runAsUser: 70, runAsNonRoot: true }
              command: ["sh", "-c"]
              args:
                - |
                  set -e
                  export PGDATA=/restore/pgdata
                  initdb -U postgres > /dev/null
                  pg_ctl -o "-c listen_addresses=''" -w start > /dev/null
                  createdb -U postgres notes
                  gunzip -c /restore/latest.sql.gz | psql -U postgres -q -v ON_ERROR_STOP=1 notes
                  COUNT=$(psql -U postgres -At notes -c "SELECT count(*) FROM notes")
                  echo "restored rows: $COUNT"
                  [ "$COUNT" -gt 0 ] && echo "RESTORE TEST PASSED ✅"
              volumeMounts: [{ name: restore, mountPath: /restore }]
              resources: { requests: { cpu: 50m, memory: 128Mi }, limits: { memory: 512Mi } }
          volumes:
            - { name: restore, emptyDir: {} }
```

Alert when it fails: add to `platform/monitoring/notes-alerts.yaml` | ব্যর্থ হলে অ্যালার্ট:
```yaml
        - alert: NotesRestoreTestFailed
          expr: kube_job_status_failed{namespace=~"notes-.*",job_name=~"restore-test.*"} > 0
          labels: { severity: warning }
          annotations:
            summary: "Weekly restore test failed in {{ $labels.namespace }}: backups may be unusable!"
```
```bash
cd ~/notes-gitops && git add . && git commit -m "dr: weekly automated restore test" && git push && argocd app sync notes-dev
kubectl -n notes-dev create job --from=cronjob/restore-test restore-now
kubectl -n notes-dev wait --for=condition=complete job/restore-now --timeout=180s
kubectl -n notes-dev logs job/restore-now -c verify          # restored rows: N … RESTORE TEST PASSED ✅
```

### Step 4: Cluster state: etcd snapshot | ধাপ ৪: etcd স্ন্যাপশট

```bash
kubectl -n kube-system exec etcd-course-control-plane -- sh -c \
  'ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
     --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt \
     --key=/etc/kubernetes/pki/etcd/server.key snapshot save /var/lib/etcd/snap.db && \
   ETCDCTL_API=3 etcdctl --write-out=table snapshot status /var/lib/etcd/snap.db'
docker cp course-control-plane:/var/lib/etcd/snap.db ./etcd-snap-$(date +%F).db
```
**English:** Managed control planes (EKS, GKE, AKS) back up etcd for you, and you **can't** restore it yourself. There, **Velero** (Kubernetes objects + volume snapshots via CSI, e.g. EBS) is the standard tool, and GitOps covers most manifests.
**বাংলা:** ম্যানেজড কন্ট্রোল প্লেনে etcd নিজে রিস্টোর করা যায় না — সেখানে **Velero** ও GitOps।

```bash
# Velero on EKS (concept) | ধারণা
velero install --provider aws --plugins velero/velero-plugin-for-aws:<version matching your Velero> \
  --bucket notes-velero --backup-location-config region=ap-south-1 --snapshot-location-config region=ap-south-1
velero schedule create daily-notes --schedule "0 2 * * *" --include-namespaces notes-prod --ttl 720h
velero restore create --from-backup daily-notes-<ts> --namespace-mappings notes-prod:notes-restore
```

### Step 5: Timed DR drill | ধাপ ৫: সময়-মাপা DR মহড়া

**English:** Repeat Day 100 scenario 10, but **with a stopwatch** and with data restored from MinIO. MinIO lives in the cluster in our lab, so copy the latest dump to your laptop first; that's your "off-site".
**বাংলা:** Day 100-এর দৃশ্য ১০ আবার করুন — **স্টপওয়াচসহ**, MinIO থেকে ডেটা পুনরুদ্ধার। আগে সর্বশেষ ডাম্প ল্যাপটপে কপি করুন।

| Step | Started | Done | Notes |
|------|---------|------|-------|
| 0. Copy latest dump + sealed-secrets key off the cluster | | | |
| 1. `kind delete cluster --name course` 💥 | | | |
| 2. Recreate cluster (Day 082 config) | | | |
| 3. Restore sealed-secrets key, install Sealed Secrets, Traefik, Argo CD | | | |
| 4. `kubectl apply -f bootstrap/root.yaml`, wait for Healthy | | | |
| 5. Restore DB data into `notes-prod` (`psql < dump`) | | | |
| 6. Verify: note count matches, `/health` OK, dashboards green | | | |
| **RTO achieved** | | **= ?** | |
| **RPO achieved** | | **= time since last backup** | |

Write the results and the slowest step into `notes-gitops/docs/dr-drill.md`. The slowest step is your next automation target (e.g. a `bootstrap.sh`). | সবচেয়ে ধীর ধাপটি পরবর্তী অটোমেশনের লক্ষ্য।

## 🏗️ 2. HA Checklist for notes-prod | HA চেকলিস্ট

| Layer | Current | Production-grade |
|-------|---------|------------------|
| App pods | ≥ 3 replicas, PDB, spread across nodes (Day 090) | + spread across **AZs** (`topology.kubernetes.io/zone`) |
| Ingress | 1 Traefik pod | ≥ 2 replicas + PDB, cloud LB across AZs |
| Postgres | 1 pod, local PV ❌ single point of failure | **RDS Multi-AZ** or CloudNativePG 3 instances + PITR (WAL archiving to S3) |
| Redis | 1 pod (cache, OK to lose) | ElastiCache with replica, or accept degradation (Day 113 proved it's fine) |
| Cluster | kind on a laptop | EKS (multi-AZ control plane), nodes in 3 AZs |
| Region | — | DR strategy per business needs (backup & restore → pilot light) |

---

## ✅ Exercises | অনুশীলন

1. Turn on **versioning** (and Object Lock in governance mode) for the backup bucket. Why do ransomware-resistant backups need immutability? | ভার্সনিং ও Object Lock।
2. Install **CloudNativePG** with WAL archiving to MinIO and do a **point-in-time recovery** to just before a `DELETE FROM notes`. | PITR।
3. Write `bootstrap.sh` that takes a fresh kind cluster to fully-running notes-prod in one command. Measure the new RTO. | bootstrap স্ক্রিপ্ট।
4. Define RPO/RTO for notes and pick an AWS DR strategy. Estimate the monthly cost of pilot light vs warm standby. | কৌশল ও খরচ।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. RPO vs RTO? Give an example of each. | RPO বনাম RTO?
2. HA vs DR? Why isn't replication a backup? | HA বনাম DR?
3. How do you back up a Kubernetes cluster? What about stateful workloads? | K8s ব্যাকআপ কীভাবে?
4. How do you know your backups work? | ব্যাকআপ কাজ করে কিনা কীভাবে জানবেন?
5. Compare backup & restore, pilot light, warm standby and active/active. | DR কৌশলের তুলনা।

## 📚 Resources | রিসোর্স

- [AWS: Disaster recovery options in the cloud](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [Velero](https://velero.io/docs/)
- [etcd disaster recovery](https://etcd.io/docs/latest/op-guide/recovery/)
- [CloudNativePG backup & recovery](https://cloudnative-pg.io/documentation/current/backup/)
- [PostgreSQL: Continuous archiving & PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)

---

[⬅️ Day 114](day-114-load-testing-k6.md) | [🏠 Home](../README.md) | [Day 116 ➡️](day-116-platform-engineering.md)
