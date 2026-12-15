# Day 084: ReplicaSets & Deployments | দিন ৮৪: রেপ্লিকাসেট ও ডিপ্লয়মেন্ট

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 083](day-083-pods.md) | [🏠 Home](../README.md) | [Day 085 ➡️](day-085-services.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand labels, selectors and the Deployment → ReplicaSet → Pod chain | লেবেল, সিলেক্টর ও Deployment চেইন
- Scale, self-heal and do rolling updates with zero downtime | স্কেল, সেলফ-হিল ও রোলিং আপডেট
- Tune `maxSurge` / `maxUnavailable` and use `Recreate` | রোলআউট কৌশল টিউন
- Inspect history and roll back | ইতিহাস দেখা ও রোলব্যাক

---

## 🔗 1. The Chain | চেইন

```mermaid
flowchart LR
    D["📋 Deployment web<br/>image v2, replicas 3<br/>strategy: RollingUpdate"] --> RS2["ReplicaSet web-7f9c (v2)<br/>desired 3"]
    D -. "old, scaled to 0<br/>(kept for rollback)" .-> RS1["ReplicaSet web-5d4b (v1)<br/>desired 0"]
    RS2 --> P1["📦 pod"] & P2["📦 pod"] & P3["📦 pod"]
```

| Object | Responsibility (EN) | দায়িত্ব (বাংলা) |
|--------|--------------------|------------------|
| **Pod** | Run containers | কন্টেইনার চালানো |
| **ReplicaSet** | Keep exactly N pods matching a selector running | ঠিক N টি পড চালু রাখা |
| **Deployment** | Manage ReplicaSets over time: rollouts, rollback, history | সময়ের সাথে ReplicaSet ব্যবস্থাপনা |

**English:** You almost never create ReplicaSets yourself. Create a **Deployment** for any **stateless** app (web, API, workers).
**বাংলা:** ReplicaSet নিজে প্রায় কখনো তৈরি করবেন না — যেকোনো **stateless** অ্যাপের জন্য **Deployment** তৈরি করুন।

### Labels & selectors: the glue | লেবেল ও সিলেক্টর: আঠা

**English:** Controllers find "their" pods **by label**, not by name. The Deployment's `spec.selector` must match `spec.template.metadata.labels`. Services (tomorrow) use the same mechanism.
**বাংলা:** কন্ট্রোলার "নিজের" পড খোঁজে **লেবেল দিয়ে**, নাম দিয়ে নয়। `spec.selector` অবশ্যই `template.metadata.labels`-এর সাথে মিলতে হবে।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

**English:** We'll use **podinfo**, a tiny Go web app built for Kubernetes demos. It shows its version and hostname and has health endpoints.
**বাংলা:** আমরা **podinfo** ব্যবহার করব — Kubernetes ডেমোর জন্য তৈরি ছোট অ্যাপ, যা ভার্সন ও হোস্টনেম দেখায়।

```bash
mkdir -p ~/k8s-course/day84 && cd ~/k8s-course/day84
```

`podinfo.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: podinfo
  labels:
    app: podinfo
spec:
  replicas: 3
  revisionHistoryLimit: 5          # how many old ReplicaSets to keep | কতগুলো পুরনো RS রাখবে
  selector:
    matchLabels:
      app: podinfo                 # must match the template labels ↓ | নিচের লেবেলের সাথে মিলবে
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                  # at most 1 extra pod during update | সর্বোচ্চ ১টি বাড়তি
      maxUnavailable: 0            # never go below 3 ready pods | কখনো ৩-এর কম নয়
  template:                        # the Pod template | পড টেমপ্লেট
    metadata:
      labels:
        app: podinfo
    spec:
      containers:
        - name: podinfo
          image: ghcr.io/stefanprodan/podinfo:6.7.0
          ports:
            - containerPort: 9898
          readinessProbe:          # ready only when /readyz OK (Day 090) | প্রস্তুতি যাচাই
            httpGet:
              path: /readyz
              port: 9898
            periodSeconds: 3
```

```bash
kubectl apply -f podinfo.yaml
kubectl get deploy,rs,pods -l app=podinfo
kubectl rollout status deploy/podinfo
```

### Part 1: Self-healing | পর্ব ১: সেলফ-হিলিং

```bash
kubectl delete pod -l app=podinfo --wait=false          # kill ALL pods 💥 | সব পড মুছুন
kubectl get pods -l app=podinfo -w                       # new ones appear immediately ✅
# Also try: docker stop course-worker2   (a whole node!) → pods reschedule after ~5 min (node timeout)
#           docker start course-worker2
```

### Part 2: Scaling | পর্ব ২: স্কেলিং

```bash
kubectl scale deploy/podinfo --replicas=6               # imperative (quick) | দ্রুত
kubectl get pods -l app=podinfo -o wide                  # spread across workers
# Declarative: edit replicas: 6 in the YAML and `kubectl apply` (preferred) | ফাইলে বদলান (পছন্দনীয়)
kubectl scale deploy/podinfo --replicas=3
```

> ⚠️ Mixing imperative `scale` with declarative files causes drift: the next `apply` resets replicas. When an HPA owns scaling (Day 092), **remove `replicas`** from your manifest.
> imperative ও declarative মেশালে ড্রিফট হয়।

### Part 3: Rolling update with zero downtime | পর্ব ৩: শূন্য ডাউনটাইমে রোলিং আপডেট

Terminal 2: continuous traffic | টার্মিনাল ২: ধারাবাহিক ট্রাফিক
```bash
# A client INSIDE the cluster, calling a quick Service (explained on Day 085)
# ক্লাস্টারের ভেতরের ক্লায়েন্ট, দ্রুত তৈরি Service-কে ডাকছে
kubectl expose deploy/podinfo --port=9898
kubectl run load --image=busybox:1.36 -it --rm -- sh -c \
  'while true; do wget -qO- -T1 http://podinfo:9898/version || echo "❌"; echo; sleep 0.3; done'
```

Terminal 1: update the image | টার্মিনাল ১: ইমেজ আপডেট
```bash
sed -i 's/podinfo:6.7.0/podinfo:6.7.1/' podinfo.yaml
kubectl apply -f podinfo.yaml
kubectl rollout status deploy/podinfo
kubectl get rs -l app=podinfo        # old RS → 0, new RS → 3
```

**English:** Terminal 2 shows the version switching from `6.7.0` to `6.7.1` with **no ❌**. `maxUnavailable: 0` plus the readiness probe guarantees capacity never drops.
**বাংলা:** টার্মিনাল ২-এ `6.7.0` থেকে `6.7.1`-এ বদল দেখাবে, **কোনো ❌ ছাড়া** — `maxUnavailable: 0` ও readiness probe ক্ষমতা কমতে দেয় না।

```mermaid
flowchart LR
    S0["v1 v1 v1"] --> S1["v1 v1 v1 + v2(starting)"] --> S2["v1 v1 v2 ✅"] --> S3["v1 v1 v2 + v2(starting)"] --> S4["v1 v2 v2 ✅"] --> S5["v2 v2 v2 ✅"]
```

### Part 4: History & rollback | পর্ব ৪: ইতিহাস ও রোলব্যাক

```bash
kubectl annotate deploy/podinfo kubernetes.io/change-cause="upgrade podinfo to 6.7.1" --overwrite
kubectl rollout history deploy/podinfo
kubectl rollout history deploy/podinfo --revision=2

# Ship a broken version | ভাঙা ভার্সন পাঠান
kubectl set image deploy/podinfo podinfo=ghcr.io/stefanprodan/podinfo:0.0.0-broken
kubectl rollout status deploy/podinfo --timeout=30s     # ❌ stuck: new pod ImagePullBackOff
kubectl get pods -l app=podinfo                          # still 3 old pods serving ✅ (maxUnavailable 0)
kubectl rollout undo deploy/podinfo                      # back to previous revision | আগের রিভিশনে
kubectl rollout status deploy/podinfo
```

**English:** Because `maxUnavailable: 0`, the broken rollout **never took capacity away**. Users noticed nothing. Add `progressDeadlineSeconds` (default 600) so CI can detect a stuck rollout: `kubectl rollout status` exits non-zero.
**বাংলা:** `maxUnavailable: 0`-এর কারণে ভাঙা রোলআউট **কখনো ক্ষমতা কমায়নি** — ব্যবহারকারীরা কিছু টেরও পায়নি।

> 📌 In GitOps (Day 098), "rollback" means **reverting the Git commit**, not `rollout undo` (which would drift from Git).
> GitOps-এ রোলব্যাক = Git কমিট রিভার্ট।

### Part 5: Recreate strategy | পর্ব ৫: Recreate কৌশল

```yaml
strategy:
  type: Recreate      # kill all old pods, then start new ones (downtime!) | ডাউনটাইম আছে
```
**Use when | কখন:** two versions must never run together (e.g. an app that holds an exclusive lock on a single-writer volume).

### Part 6: Pause/resume to batch changes | পর্ব ৬: একাধিক পরিবর্তন একসাথে

```bash
kubectl rollout pause deploy/podinfo
kubectl set image deploy/podinfo podinfo=ghcr.io/stefanprodan/podinfo:6.7.0
kubectl set env deploy/podinfo PODINFO_UI_MESSAGE="hello from k8s"
kubectl rollout resume deploy/podinfo                    # ONE rollout with both changes | একটি রোলআউট
```

### 🧹 Cleanup | ক্লিনআপ

```bash
kubectl delete deploy podinfo && kubectl delete svc podinfo
```

---

## ✅ Exercises | অনুশীলন

1. Set `maxSurge: 0, maxUnavailable: 1` and roll out again. How does the sequence differ? When would you choose this? | ভিন্ন রোলআউট সেটিং।
2. Change only a **label** in `metadata.labels` (top level) and apply. Does a rollout happen? Now change a label in the **pod template**. Why the difference? | কোন পরিবর্তনে রোলআউট হয়?
3. Try changing `spec.selector` of an existing Deployment. What error do you get and why? | সিলেক্টর বদলালে কী হয়?
4. Write a Deployment for `notes-web:dev` with 2 replicas. (It will fail to become healthy until the `api` Service exists. Read its logs to find out why!) | notes-web Deployment।

<details><summary>💡 Solutions | সমাধান</summary>

1. It removes one old pod first, then adds a new one: no extra capacity needed, but you temporarily run at N-1. Use it for tight clusters.
2. Only changes to `spec.template` create a new ReplicaSet/rollout. Top-level metadata doesn't affect pods.
3. `field is immutable`: changing the selector could orphan pods. Delete and recreate instead.
4. Nginx fails with `host not found in upstream "api"`. It resolves upstreams at startup, and there's no `api` Service yet (Day 085).
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Deployment vs ReplicaSet vs Pod? | পার্থক্য?
2. How does a rolling update work? What do `maxSurge` and `maxUnavailable` control? | রোলিং আপডেট কীভাবে কাজ করে?
3. How do you roll back a Deployment? | রোলব্যাক কীভাবে?
4. What triggers a new rollout? | কী রোলআউট ট্রিগার করে?
5. Why are labels and selectors so central in Kubernetes? | লেবেল ও সিলেক্টর কেন কেন্দ্রীয়?

## 📚 Resources | রিসোর্স

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [podinfo](https://github.com/stefanprodan/podinfo)

---

[⬅️ Day 083](day-083-pods.md) | [🏠 Home](../README.md) | [Day 085 ➡️](day-085-services.md)
