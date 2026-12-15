# Day 092: Autoscaling: HPA, VPA & Cluster Autoscaler | দিন ৯২: অটোস্কেলিং

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 091](day-091-statefulsets-daemonsets-jobs.md) | [🏠 Home](../README.md) | [Day 093 ➡️](day-093-rbac.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand the three layers of Kubernetes autoscaling | Kubernetes অটোস্কেলিং-এর তিন স্তর
- Configure a HorizontalPodAutoscaler with scaling behavior | HPA কনফিগার
- Load-test and watch scale-out/scale-in live | লোড টেস্ট ও লাইভ স্কেলিং
- Know VPA, KEDA, Cluster Autoscaler and Karpenter | VPA, KEDA, Cluster Autoscaler ও Karpenter

---

## 📈 1. Three Layers | তিন স্তর

```mermaid
flowchart TB
    L["📊 Load ↑"] --> HPA["↔️ HPA: more PODS<br/>(replicas 2 → 8)"]
    HPA -- "new pods Pending:<br/>no room on nodes" --> CA["🖥️ Cluster Autoscaler / Karpenter:<br/>more NODES"]
    VPA["↕️ VPA: bigger/smaller PODS<br/>(right-size requests)"] -.-> HPA
    KEDA["⚡ KEDA: scale on EVENTS<br/>(queue length, cron, Kafka lag)<br/>even to zero"] -.-> HPA
```

| Autoscaler | Scales (EN) | কী স্কেল করে (বাংলা) | Based on |
|------------|-------------|----------------------|----------|
| **HPA** (built-in) | Number of pods | পডের সংখ্যা | CPU/memory utilization **vs requests**, custom/external metrics |
| **VPA** (add-on) | Requests/limits of pods | পডের রিসোর্স | Historical usage |
| **KEDA** (add-on) | Pods (via HPA), incl. **to zero** | পড, শূন্য পর্যন্ত | 60+ event sources |
| **Cluster Autoscaler / Karpenter** | Nodes | নোড | Pending pods / underutilized nodes |

> ⚠️ **HPA percent targets are relative to requests.** "CPU 60%" means 60% of `requests.cpu`. No requests means the HPA can't work. (Day 089 pays off!)
> HPA-র শতাংশ requests-এর তুলনায় — requests না থাকলে HPA কাজ করে না।

## ⚙️ 2. How HPA Decides | HPA কীভাবে সিদ্ধান্ত নেয়

```
desiredReplicas = ceil( currentReplicas × currentMetric / targetMetric )
e.g.  ceil( 2 × 150% / 60% ) = ceil(5) = 5 pods
```

**English:** Every 15 seconds the HPA reads metrics from **metrics-server** (installed on Day 089), computes the desired count, and applies **behavior** rules (stabilization windows, rate limits) to avoid flapping.
**বাংলা:** প্রতি ১৫ সেকেন্ডে HPA **metrics-server** থেকে মেট্রিক পড়ে, কাঙ্ক্ষিত সংখ্যা হিসাব করে, এবং ওঠানামা এড়াতে **behavior** নিয়ম প্রয়োগ করে।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
cd ~/notes-stack/k8s
kubectl config set-context --current --namespace=notes
kubectl top pods          # metrics-server works? (Day 089) | কাজ করছে?
```

### Step 1: Hand replicas over to the HPA | ধাপ ১: রেপ্লিকা HPA-কে দিন

**English:** Remove `replicas: 2` from `api.yaml`. Otherwise every `kubectl apply` (or Argo CD sync) fights the HPA.
**বাংলা:** `api.yaml` থেকে `replicas: 2` মুছুন — না হলে প্রতিটি `apply` HPA-র সাথে লড়বে।

```bash
sed -i '/^  replicas: 2$/d' api.yaml && grep -n replicas api.yaml || echo "replicas removed ✅"
```

### Step 2: HPA manifest | ধাপ ২: HPA ম্যানিফেস্ট

`api-hpa.yaml`
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2                       # HA floor | ন্যূনতম
  maxReplicas: 8                       # cost ceiling | খরচের সীমা
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60       # % of requests.cpu (100m) → 60m per pod
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0    # react fast to load | দ্রুত বাড়ান
      policies:
        - { type: Percent, value: 100, periodSeconds: 30 }   # at most double every 30s
    scaleDown:
      stabilizationWindowSeconds: 120  # wait 2 min of low load before shrinking | ধীরে কমান
      policies:
        - { type: Pods, value: 1, periodSeconds: 60 }        # remove 1 pod per minute
```

```bash
kubectl apply -f api.yaml -f api-hpa.yaml
kubectl get hpa api            # TARGETS cpu: 2%/60%, REPLICAS 2
```

### Step 3: Generate load | ধাপ ৩: লোড তৈরি

Terminal 2: watch | টার্মিনাল ২: পর্যবেক্ষণ
```bash
watch -n 5 'kubectl get hpa api; echo; kubectl top pods -l app=notes-api'
```

Terminal 1: load generator inside the cluster | টার্মিনাল ১: ক্লাস্টারের ভেতরে লোড
```bash
kubectl create deployment load --image=busybox:1.36 --replicas=4 -- \
  sh -c 'while true; do wget -qO- http://api:8000/api/notes >/dev/null 2>&1; done'
```

**English:** Within 1–2 minutes the HPA scales `api` up (2 → 4 → 8). Some pods may stay `Pending` if the kind nodes are full. In the cloud, that's exactly the signal for the **Cluster Autoscaler/Karpenter** to add nodes.
**বাংলা:** ১-২ মিনিটে HPA `api` বাড়াবে (২ → ৪ → ৮)। kind নোড ভরে গেলে কিছু পড `Pending` থাকবে — ক্লাউডে এটাই নতুন নোড যোগের সংকেত।

```bash
kubectl get pods -l app=notes-api -o wide
kubectl describe hpa api | sed -n '/Events/,$p'
# Normal  SuccessfulRescale  New size: 4; reason: cpu resource utilization (percentage of request) above target
```

Stop the load and watch the slow scale-down | লোড থামিয়ে ধীর স্কেল-ডাউন দেখুন:
```bash
kubectl delete deployment load
# after ~2 min stabilization → 1 pod removed per minute → back to 2 | ধীরে ২-এ ফেরে
```

> 💡 Redis caching means `/api/notes` is cheap. To burn more CPU per request, `POST` notes in the loop instead. Either way, the API pods' CPU rises.
> বেশি CPU খরচ করাতে লুপে POST করুন।

### Step 4: Memory-based and multiple metrics | ধাপ ৪: মেমরি ও একাধিক মেট্রিক

```yaml
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 60 } }
    - type: Resource
      resource: { name: memory, target: { type: Utilization, averageUtilization: 75 } }
# HPA takes the MAX recommendation across metrics | সর্বোচ্চ সুপারিশ নেয়
```

> ⚠️ Memory-based HPA works poorly for apps that never release memory (JVM, Python caches). Scaling out doesn't reduce per-pod memory. CPU or request rate is usually a better signal.
> যে অ্যাপ মেমরি ছাড়ে না, তাতে মেমরি-ভিত্তিক HPA ভালো কাজ করে না।

### Step 5 (optional): VPA in recommendation mode | ধাপ ৫ (ঐচ্ছিক): VPA

```bash
git clone --depth 1 https://github.com/kubernetes/autoscaler.git /tmp/autoscaler
cd /tmp/autoscaler/vertical-pod-autoscaler && ./hack/vpa-up.sh
cat <<'EOF' | kubectl apply -n notes -f -
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata: { name: web }
spec:
  targetRef: { apiVersion: apps/v1, kind: Deployment, name: web }
  updatePolicy:
    updateMode: "Off"            # recommend only, never restart pods | শুধু সুপারিশ
EOF
sleep 120 && kubectl describe vpa web -n notes | sed -n '/Recommendation/,$p'
```

> Don't let VPA (in Auto mode) and HPA both act on **CPU/memory** of the same Deployment. They'll fight. Use VPA "Off" for right-sizing advice.
> একই Deployment-এ VPA (Auto) ও HPA একসাথে CPU/মেমরিতে নয়।

### Commit | কমিট

```bash
cd ~/notes-stack && git add k8s && git commit -m "feat(k8s): HPA for api"
```

## ⚡ 3. KEDA & Node Autoscaling | KEDA ও নোড অটোস্কেলিং

**KEDA example (concept) | উদাহরণ:** scale a worker on Redis list length, down to **zero** when idle. | Redis লিস্টের দৈর্ঘ্য অনুযায়ী, অলস হলে শূন্যে।
```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: notes-worker
spec:
  scaleTargetRef: { name: worker }
  minReplicaCount: 0
  maxReplicaCount: 20
  triggers:
    - type: redis
      metadata:
        address: cache.notes:6379
        listName: email-queue
        listLength: "10"           # 1 pod per 10 queued jobs | প্রতি ১০টি জবে ১টি পড
```

| | **Cluster Autoscaler** | **Karpenter** ⭐ (AWS, now also others) |
|--|------------------------|--------------------------------------|
| Unit | Node groups (ASGs) of fixed instance types | Picks the **best instance type per pending pods** |
| Speed | Minutes | Faster (direct EC2 API) |
| Cost features | Basic | Consolidation, Spot + On-Demand mix, bin-packing |
| বাংলা | নির্দিষ্ট নোড গ্রুপ | প্রতি প্রয়োজনে সেরা ইনস্ট্যান্স |

**English:** On Day 097 the EKS cluster uses a managed node group. Karpenter (or **EKS Auto Mode**, which includes it) is the natural next step.
**বাংলা:** Day 097-এ EKS ম্যানেজড নোড গ্রুপ ব্যবহার করবে; পরের ধাপ Karpenter বা EKS Auto Mode।

---

## ✅ Exercises | অনুশীলন

1. Add an HPA for `web` (min 2, max 5, CPU 70%) and load-test through the Ingress (`notes.localtest.me:8080`). | web-এর HPA।
2. What happens if you set `minReplicas: 1` and the only pod is being restarted? How does that interact with the PDB from Day 090? | minReplicas ১ ও PDB।
3. Install KEDA and scale a busybox "worker" Deployment to zero with a `cron` trigger (on 09:00–17:00 only). | KEDA cron ট্রিগার।
4. Explain why scale-down is usually slower than scale-up. | কেন স্কেল-ডাউন ধীর?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How does the HPA work? What does it need? | HPA কীভাবে কাজ করে?
2. HPA vs VPA vs Cluster Autoscaler? | পার্থক্য?
3. Why might an HPA show `<unknown>` targets? | `<unknown>` কেন?
4. How would you scale workers based on queue length? | কিউ দৈর্ঘ্য অনুযায়ী স্কেলিং?
5. What's Karpenter and how is it different from Cluster Autoscaler? | Karpenter কী?

## 📚 Resources | রিসোর্স

- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [VPA](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)
- [KEDA](https://keda.sh/) · [Karpenter](https://karpenter.sh/)

---

[⬅️ Day 091](day-091-statefulsets-daemonsets-jobs.md) | [🏠 Home](../README.md) | [Day 093 ➡️](day-093-rbac.md)
