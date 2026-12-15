# Day 089: Namespaces, Requests, Limits & Quotas | দিন ৮৯: নেমস্পেস, রিকোয়েস্ট, লিমিট ও কোটা

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 088](day-088-ingress.md) | [🏠 Home](../README.md) | [Day 090 ➡️](day-090-probes-self-healing.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Use namespaces to separate teams and environments | নেমস্পেস দিয়ে টিম ও এনভায়রনমেন্ট আলাদা
- Set CPU/memory **requests** and **limits** correctly | সঠিক রিকোয়েস্ট ও লিমিট
- Understand scheduling, CPU throttling, OOMKilled and QoS classes | শিডিউলিং, থ্রটলিং, OOMKilled ও QoS
- Enforce defaults and budgets with LimitRange and ResourceQuota | LimitRange ও ResourceQuota

---

## 🏷️ 1. Namespaces | নেমস্পেস

**English:** A **namespace** is a virtual cluster inside the cluster: a scope for names, RBAC, quotas and network policies. Most objects are namespaced (Pods, Services, Deployments). Some are cluster-wide (Nodes, PersistentVolumes, StorageClasses, ClusterRoles).
**বাংলা:** **নেমস্পেস** হলো ক্লাস্টারের ভেতরের ভার্চুয়াল ক্লাস্টার — নাম, RBAC, কোটা ও নেটওয়ার্ক পলিসির পরিসর।

```bash
kubectl get namespaces
kubectl api-resources --namespaced=false | head     # cluster-scoped kinds | ক্লাস্টার-স্তরের
```

| Pattern | Example | Notes |
|---------|---------|-------|
| Per team / app | `notes`, `payments` | Common ⭐ |
| Per environment in one cluster | `notes-dev`, `notes-staging` | OK for non-prod; **prod usually gets its own cluster** |
| System | `kube-system`, `traefik`, `monitoring` | Platform components |

> ⚠️ Namespaces are **not a hard security boundary** by themselves. Combine them with RBAC (Day 093), NetworkPolicies (Day 094) and Pod Security.
> নেমস্পেস একা শক্ত নিরাপত্তা সীমানা নয়।

## ⚖️ 2. Requests & Limits | রিকোয়েস্ট ও লিমিট

```yaml
resources:
  requests:            # guaranteed reservation; used by the SCHEDULER | শিডিউলার ব্যবহার করে
    cpu: 100m          # 0.1 core (m = millicores)
    memory: 128Mi
  limits:              # hard ceiling enforced by the kernel (cgroups) | সর্বোচ্চ সীমা
    memory: 256Mi
    # cpu limit often omitted (see below) | CPU লিমিট প্রায়ই বাদ
```

```mermaid
flowchart LR
    subgraph NODE["🖥️ Node allocatable: 2 CPU, 4Gi"]
        A["pod A<br/>req 500m / 1Gi"]
        B["pod B<br/>req 1 / 2Gi"]
        F["free: 500m / 1Gi"]
    end
    NEW["📦 new pod req 1 CPU"] -. "❌ doesn't fit → other node or Pending" .-> NODE
```

| | **CPU** (compressible) | **Memory** (incompressible) |
|--|------------------------|-----------------------------|
| Over the **limit** | **Throttled** (slower, not killed) | **OOMKilled** 💥 (container restarted) |
| Request used for | Scheduling + share under contention | Scheduling + eviction ranking |
| Common practice (EN) | Set requests; many teams **skip CPU limits** to avoid needless throttling | **Always** set memory limit (often = request) |

### QoS classes | QoS শ্রেণি

| Class | Rule | Evicted first? |
|-------|------|----------------|
| **Guaranteed** | requests == limits for CPU **and** memory, all containers | Last ✅ |
| **Burstable** | Some requests/limits set | Middle |
| **BestEffort** | Nothing set | **First** ❌ |

**English:** When a node runs out of memory, the kubelet evicts BestEffort pods first, then Burstable pods using the most above their request. **Pods without requests are second-class citizens.**
**বাংলা:** নোডে মেমরি ফুরালে আগে BestEffort, তারপর রিকোয়েস্টের চেয়ে বেশি ব্যবহারকারী Burstable পড উচ্ছেদ হয় — **রিকোয়েস্টহীন পড দ্বিতীয় শ্রেণির নাগরিক।**

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Part 1: metrics-server + `kubectl top` | পর্ব ১: metrics-server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# kind's kubelets use self-signed certs → allow insecure TLS (lab only!) | শুধু ল্যাবে
kubectl -n kube-system patch deploy metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl -n kube-system rollout status deploy/metrics-server
sleep 30
kubectl top nodes
kubectl top pods -n notes
```

### Part 2: Right-size notes-stack | পর্ব ২: notes-stack-এর সঠিক আকার

**English:** Use `kubectl top` numbers plus headroom. Add a `resources` block to each container:
**বাংলা:** `kubectl top`-এর সংখ্যা + অতিরিক্ত জায়গা রেখে প্রতিটি কন্টেইনারে `resources` যোগ করুন:

| Container | requests (cpu / mem) | limits (mem) |
|-----------|---------------------|--------------|
| api (gunicorn) | `100m` / `128Mi` | `256Mi` |
| web (nginx) | `20m` / `32Mi` | `64Mi` |
| db (postgres) | `100m` / `256Mi` | `512Mi` |
| cache (redis) | `20m` / `32Mi` | `128Mi` |

Example for `api.yaml` | `api.yaml`-এর উদাহরণ:
```yaml
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              memory: 256Mi
```

```bash
cd ~/notes-stack/k8s
kubectl apply -f api.yaml -f web.yaml -f db.yaml -f cache.yaml
kubectl get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
kubectl describe node course-worker | sed -n '/Allocated resources/,/Events/p'
```

### Part 3: Watch an OOMKill | পর্ব ৩: OOMKill দেখুন

```bash
kubectl create namespace playground
cat <<'EOF' | kubectl apply -n playground -f -
apiVersion: v1
kind: Pod
metadata: { name: memory-hog }
spec:
  containers:
    - name: hog
      image: polinux/stress
      command: ["stress"]
      args: ["--vm", "1", "--vm-bytes", "200M", "--vm-hang", "1"]
      resources:
        requests: { memory: 50Mi }
        limits:   { memory: 100Mi }     # tries 200M > 100Mi limit
EOF
kubectl get pod memory-hog -n playground -w      # OOMKilled → CrashLoopBackOff
kubectl describe pod memory-hog -n playground | grep -A3 "Last State"    # Reason: OOMKilled, Exit Code 137
```

### Part 4: Watch CPU throttling | পর্ব ৪: CPU থ্রটলিং দেখুন

```bash
kubectl run cpu-burner -n playground --image=busybox:1.36 \
  --overrides='{"spec":{"containers":[{"name":"cpu-burner","image":"busybox:1.36","command":["sh","-c","while true; do :; done"],"resources":{"requests":{"cpu":"100m"},"limits":{"cpu":"200m"}}}]}}'
sleep 40 && kubectl top pod cpu-burner -n playground     # ~200m: capped, NOT killed | সীমিত, মারা যায়নি
```

### Part 5: LimitRange & ResourceQuota | পর্ব ৫: LimitRange ও ResourceQuota

`playground-policies.yaml`
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: playground
spec:
  limits:
    - type: Container
      defaultRequest:          # applied when a container sets none | না দিলে স্বয়ংক্রিয়
        cpu: 50m
        memory: 64Mi
      default:                 # default limits | ডিফল্ট লিমিট
        memory: 128Mi
      max:
        memory: 512Mi          # no container may ask for more | এর বেশি নয়
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-budget
  namespace: playground
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.memory: 2Gi
    pods: "10"
    services.loadbalancers: "0"      # no expensive cloud LBs here | ব্যয়বহুল LB নয়
    persistentvolumeclaims: "2"
```

```bash
kubectl delete pod memory-hog cpu-burner -n playground
kubectl apply -f playground-policies.yaml
kubectl run defaulted -n playground --image=nginx:1.27-alpine
kubectl get pod defaulted -n playground -o jsonpath='{.spec.containers[0].resources}'; echo   # defaults injected ✅
kubectl create deployment flood -n playground --image=nginx:1.27-alpine --replicas=30
kubectl get deploy flood -n playground                     # READY stops well below 30
kubectl get events -n playground --field-selector reason=FailedCreate | tail -2   # exceeded quota ✅
kubectl describe resourcequota team-budget -n playground
kubectl delete namespace playground                        # deletes EVERYTHING inside | ভেতরের সব মুছে যায়
```

### Commit | কমিট

```bash
git -C ~/notes-stack add k8s && git -C ~/notes-stack commit -m "feat(k8s): resource requests and limits"
```

---

## ✅ Exercises | অনুশীলন

1. Make the `db` pod **Guaranteed** QoS. What did you have to change? | db-কে Guaranteed করুন।
2. Add a LimitRange and ResourceQuota to the `notes` namespace that fit the current workload with 50% headroom. | notes-এ কোটা।
3. Scale `api` to 20 replicas. How many get scheduled on your kind nodes, and why? | ২০টি রেপ্লিকায় কী হয়?
4. Research: why do many teams set CPU **requests** but not CPU **limits**? When would you still set a CPU limit? | কেন CPU লিমিট বাদ?

<details><summary>💡 Solutions | সমাধান</summary>

1. Set `limits.cpu` == `requests.cpu` and `limits.memory` == `requests.memory`.
3. As many as fit the **requests** against node allocatable; the rest stay `Pending` (`Insufficient cpu/memory`). The Cluster Autoscaler (Day 092) would add nodes in the cloud.
4. CPU limits throttle even when the node has idle CPU, which adds latency. Requests already guarantee fair share. Set limits for noisy or untrusted multi-tenant workloads or benchmarks.
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Requests vs limits? | রিকোয়েস্ট বনাম লিমিট?
2. What happens when a container exceeds its memory limit? Its CPU limit? | মেমরি ও CPU লিমিট পার হলে?
3. Explain the QoS classes. | QoS শ্রেণি ব্যাখ্যা করুন।
4. What's the difference between LimitRange and ResourceQuota? | পার্থক্য?
5. A pod is `Pending` with "Insufficient memory" but nodes show low usage. Why? | কেন Pending?

## 📚 Resources | রিসোর্স

- [Resource management for pods](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Pod QoS classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Resource quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)

---

[⬅️ Day 088](day-088-ingress.md) | [🏠 Home](../README.md) | [Day 090 ➡️](day-090-probes-self-healing.md)
