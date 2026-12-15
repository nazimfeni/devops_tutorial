# Day 087: Storage: PV, PVC & StorageClass | দিন ৮৭: স্টোরেজ: PV, PVC ও StorageClass

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 086](day-086-configmaps-secrets.md) | [🏠 Home](../README.md) | [Day 088 ➡️](day-088-ingress.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Know volume types: `emptyDir`, `hostPath`, `configMap`/`secret`, persistent | ভলিউমের ধরন
- Understand PersistentVolume, PersistentVolumeClaim and StorageClass | PV, PVC ও StorageClass
- Use dynamic provisioning, access modes and reclaim policies | ডাইনামিক প্রভিশনিং, অ্যাক্সেস মোড
- Give Postgres persistent storage and prove data survives | Postgres-এ স্থায়ী স্টোরেজ

---

## 💾 1. Volumes in Kubernetes | Kubernetes-এ ভলিউম

**English:** A container's filesystem dies with the container. **Volumes** attach storage to a **pod**. Some last only as long as the pod; **persistent volumes** outlive pods entirely.
**বাংলা:** কন্টেইনারের ফাইলসিস্টেম কন্টেইনারের সাথে মরে যায়। **ভলিউম** পডে স্টোরেজ যুক্ত করে — কিছু পডের আয়ু পর্যন্ত, **persistent volume** পডের পরেও থাকে।

| Volume | Lifetime (EN) | আয়ু (বাংলা) | Use |
|--------|---------------|--------------|-----|
| `emptyDir` | Pod lifetime (`medium: Memory` = tmpfs) | পডের আয়ু | Scratch, sharing between containers (Day 083) |
| `configMap` / `secret` / `projected` | Pod lifetime (read-only) | পডের আয়ু | Config files (Day 086) |
| `hostPath` | Node's disk ⚠️ | নোডের ডিস্ক | Node agents only (security risk, pod tied to a node) |
| `persistentVolumeClaim` | **Independent of pods** | **পড থেকে স্বাধীন** | Databases, uploads ⭐ |

## 🔗 2. PV, PVC, StorageClass | PV, PVC ও StorageClass

```mermaid
flowchart LR
    POD["📦 Pod<br/>volumes: pvc db-data"] --> PVC["📝 PVC db-data<br/>'I need 1Gi, RWO,<br/>class: standard'"]
    PVC -- "bound" --> PV["💾 PV pvc-3f2a…<br/>1Gi (actual disk)"]
    SC["🏭 StorageClass standard<br/>provisioner: local-path (kind)<br/>ebs.csi.aws.com (EKS)"] -- "dynamically creates" --> PV
    PV --> DISK[("Real storage:<br/>node dir / EBS / EFS / Ceph")]
```

| Object | Who creates it (EN) | কে তৈরি করে (বাংলা) | Analogy |
|--------|---------------------|---------------------|---------|
| **StorageClass** | Cluster admin / platform | অ্যাডমিন | "Menu of disk types" |
| **PVC** | App developer | ডেভেলপার | "Order: 1 GB SSD please" |
| **PV** | Provisioner (dynamic) or admin (static) | প্রভিশনার | "The actual disk delivered" |

### Access modes | অ্যাক্সেস মোড

| Mode | Meaning (EN) | Typical backend |
|------|--------------|-----------------|
| `ReadWriteOnce` (RWO) | Mounted read-write by **one node** | EBS, local disks ⭐ |
| `ReadWriteOncePod` | One **pod** only | Strict single-writer |
| `ReadOnlyMany` (ROX) | Many nodes, read-only | — |
| `ReadWriteMany` (RWX) | Many nodes read-write | EFS, NFS, CephFS |

### Reclaim policy & binding | রিক্লেইম পলিসি

| Setting | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| `reclaimPolicy: Delete` | Deleting the PVC deletes the disk (default for dynamic) | PVC মুছলে ডিস্কও মুছে যায় |
| `reclaimPolicy: Retain` | Disk is kept for manual recovery. **Use for production DBs** | ডিস্ক থেকে যায় |
| `volumeBindingMode: WaitForFirstConsumer` | Create the disk in the **zone of the node** where the pod lands | পড যে জোনে সেখানে ডিস্ক |
| `allowVolumeExpansion: true` | Grow the PVC later by editing `storage:` | পরে আকার বাড়ানো |

---

## 🛠️ Hands-on Lab: Persistent Postgres | হাতে-কলমে: স্থায়ী Postgres

```bash
cd ~/notes-stack/k8s
kubectl get storageclass
# NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE
# standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer
```

### Step 1: Prove the problem | ধাপ ১: সমস্যা প্রমাণ

```bash
curl -s -X POST localhost:8080/api/notes -H 'Content-Type: application/json' -d '{"text":"will I survive?"}'
kubectl delete pod -l app=db
kubectl rollout status deploy/db && kubectl rollout restart deploy/api && kubectl rollout status deploy/api
curl -s localhost:8080/api/notes | jq length      # 0 😱 data gone | ডেটা নেই
```

### Step 2: PVC + mount | ধাপ ২: PVC ও মাউন্ট

Add to the top of `db.yaml` | `db.yaml`-এর শুরুতে যোগ করুন:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
---
```

Update the Deployment in `db.yaml` | Deployment আপডেট করুন:
```yaml
spec:
  replicas: 1
  strategy:
    type: Recreate                 # RWO disk: old pod must release it first | পুরনো পড আগে ছাড়বে
  selector:
    matchLabels: { app: db }
  template:
    metadata:
      labels: { app: db }
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          envFrom:
            - secretRef:
                name: notes-db
          env:
            - name: PGDATA                          # subdirectory: avoids "lost+found" init errors on real disks
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: db-data
```

```bash
kubectl apply -f db.yaml
kubectl get pvc,pv                    # PVC Bound → PV created dynamically ✅
kubectl rollout status deploy/db
kubectl rollout restart deploy/api && kubectl rollout status deploy/api
```

### Step 3: Prove persistence | ধাপ ৩: স্থায়িত্ব প্রমাণ

```bash
curl -s -X POST localhost:8080/api/notes -H 'Content-Type: application/json' -d '{"text":"I will survive 💪"}'
kubectl delete pod -l app=db
kubectl rollout status deploy/db
sleep 5; curl -s localhost:8080/api/notes | jq '.[].text'      # "I will survive 💪" ✅
```

### Step 4: Where is the data? | ধাপ ৪: ডেটা কোথায়?

```bash
PV=$(kubectl get pvc db-data -o jsonpath='{.spec.volumeName}')
kubectl get pv $PV -o jsonpath='{.spec.local.path}{.spec.hostPath.path}{"\n"}{.spec.nodeAffinity}'; echo
# local-path stores it in a directory on ONE node: pod is pinned to that node now
# local-path একটি নোডের ডিরেক্টরিতে রাখে — পড এখন সেই নোডে আটকে
```

> ⚠️ **Local storage = no HA.** If that node dies, the data is unavailable. In the cloud, PVCs become **EBS volumes** (zone-bound, survive node loss, Day 097). For production databases, consider **managed databases** (RDS, Day 066) or operators like **CloudNativePG** that handle replication and backups.
> লোকাল স্টোরেজে HA নেই। প্রোডাকশনে ম্যানেজড DB বা CloudNativePG-এর মতো অপারেটর বিবেচনা করুন।

### Step 5: Reclaim policy in action | ধাপ ৫: রিক্লেইম পলিসি

```bash
# Demo PVC with a throwaway pod | পরীক্ষামূলক PVC
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: scratch }
spec:
  accessModes: ["ReadWriteOnce"]
  resources: { requests: { storage: 100Mi } }
---
apiVersion: v1
kind: Pod
metadata: { name: writer }
spec:
  containers:
    - name: w
      image: busybox:1.36
      command: ["sh", "-c", "echo hello > /data/hi.txt && sleep 3600"]
      volumeMounts: [{ name: d, mountPath: /data }]
  volumes:
    - name: d
      persistentVolumeClaim: { claimName: scratch }
EOF
kubectl wait --for=condition=Ready pod/writer
kubectl get pv                                       # a new PV for "scratch"
kubectl delete pod writer && kubectl delete pvc scratch
kubectl get pv                                       # gone: reclaimPolicy Delete | মুছে গেছে
```

**A "Retain" StorageClass for important data | গুরুত্বপূর্ণ ডেটার জন্য Retain:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard-retain
provisioner: rancher.io/local-path
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
```

### Commit | কমিট

```bash
git -C ~/notes-stack add k8s/db.yaml && git -C ~/notes-stack commit -m "feat(k8s): persistent volume for postgres"
```

## 📸 2. Beyond Basics | মৌলিকের বাইরে

| Feature | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|---------|--------------|------------------|
| **CSI drivers** | Plugins for storage systems (EBS, EFS, Azure Disk, Ceph, Longhorn) | স্টোরেজ প্লাগইন |
| **VolumeSnapshot** | Point-in-time snapshots via CSI | স্ন্যাপশট |
| **Volume expansion** | Edit PVC `storage: 5Gi` if the class allows | আকার বাড়ানো |
| **Velero** | Back up cluster objects **and** volumes to S3 | ক্লাস্টার ও ভলিউম ব্যাকআপ |

---

## ✅ Exercises | অনুশীলন

1. Back up the DB to a file with `kubectl exec deploy/db -- pg_dump -U notes notes > backup.sql`, delete the PVC, recreate it, and restore. | pg_dump দিয়ে ব্যাকআপ ও রিস্টোর।
2. Why must the Postgres Deployment use `Recreate` with an RWO volume? What happens with `RollingUpdate`? | কেন Recreate?
3. Give Redis an `emptyDir` with `medium: Memory` and a `sizeLimit`. What's the trade-off? | Memory emptyDir।
4. Which access mode does a shared "uploads" folder used by 3 API replicas need? Which AWS service provides it? | কোন অ্যাক্সেস মোড?

<details><summary>💡 Solutions | সমাধান</summary>

2. With RollingUpdate, the new pod starts before the old one stops and can't attach the RWO disk (or, on the same node, two Postgres processes would corrupt the data). Recreate stops the old pod first.
3. Fast (RAM), but it counts against the pod's memory and is lost on restart. Fine for a cache.
4. `ReadWriteMany`: **Amazon EFS** (EFS CSI driver). Better still, store uploads in **S3**.
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. PV vs PVC vs StorageClass? | পার্থক্য?
2. What's dynamic provisioning? | ডাইনামিক প্রভিশনিং কী?
3. Explain RWO vs RWX. | RWO বনাম RWX?
4. What does `WaitForFirstConsumer` solve? | এটি কী সমাধান করে?
5. Should you run databases on Kubernetes? | Kubernetes-এ DB চালানো উচিত?

## 📚 Resources | রিসোর্স

- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [CloudNativePG](https://cloudnative-pg.io/) · [Velero](https://velero.io/)

---

[⬅️ Day 086](day-086-configmaps-secrets.md) | [🏠 Home](../README.md) | [Day 088 ➡️](day-088-ingress.md)
