# Day 090: Probes & Self-Healing | দিন ৯০: প্রোব ও সেলফ-হিলিং

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 089](day-089-namespaces-resources.md) | [🏠 Home](../README.md) | [Day 091 ➡️](day-091-statefulsets-daemonsets-jobs.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Use liveness, readiness and startup probes correctly | liveness, readiness ও startup প্রোব সঠিকভাবে
- Avoid the classic probe mistakes that cause outages | আউটেজ ঘটানো প্রোবের ভুল এড়ানো
- Shut down gracefully (SIGTERM, `preStop`, grace period) | সুন্দরভাবে বন্ধ হওয়া
- Survive node maintenance with PodDisruptionBudgets and spread pods across nodes | PDB ও পড ছড়িয়ে রাখা

---

## 🩺 1. Three Probes | তিনটি প্রোব

```mermaid
flowchart LR
    S["🚀 container starts"] --> SP{"startupProbe<br/>(slow boot?)"}
    SP -- "passes once" --> LIVE & READY
    LIVE{"livenessProbe<br/>'am I stuck?'"} -- "fails N times" --> RST["🔁 kubelet RESTARTS container"]
    READY{"readinessProbe<br/>'can I take traffic?'"} -- "fails" --> OUT["🚫 removed from Service endpoints<br/>(not restarted)"]
    READY -- "passes" --> IN["✅ receives traffic"]
```

| Probe | Question (EN) | প্রশ্ন (বাংলা) | On failure |
|-------|---------------|----------------|-----------|
| **startupProbe** | Has the app finished starting? | অ্যাপ চালু হয়েছে? | Keep waiting (others disabled until success); after `failureThreshold`, restart |
| **livenessProbe** | Is the process hopelessly stuck (deadlock)? | প্রসেস আটকে গেছে? | **Restart** the container |
| **readinessProbe** | Should it receive traffic **right now**? | এখন ট্রাফিক নেবে? | **Remove from Service** (no restart) |

**Probe mechanisms | প্রোবের ধরন:** `httpGet` (2xx/3xx = OK) · `tcpSocket` · `exec` (exit 0 = OK) · `grpc`.

### ⚠️ Classic mistakes | ক্লাসিক ভুল

| Mistake (EN) | Result | Fix |
|--------------|--------|-----|
| Liveness checks the **database** | DB blip → **all** API pods restart → bigger outage 🔥 | Liveness = "process alive" only; put dependency checks in **readiness** (carefully) |
| Liveness identical to readiness | Overload → restarts make it worse | Liveness more lenient (higher threshold) |
| No startup probe for slow apps | Liveness kills the app before it ever starts (CrashLoop) | `startupProbe` with a generous budget |
| No readiness probe | Traffic hits pods that aren't ready → errors during every rollout | Always add readiness for servers |
| Timeouts too tight | Random restarts under load | `timeoutSeconds` 2–5, `failureThreshold` 3+ |
| **বাংলা:** liveness-এ DB চেক করা সবচেয়ে বিপজ্জনক ভুল | | |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Part 1: Readiness in action (podinfo) | পর্ব ১: readiness দেখুন

```bash
kubectl create namespace probes
kubectl create deployment podinfo -n probes --image=ghcr.io/stefanprodan/podinfo:6.7.1 --replicas=3
kubectl patch deploy podinfo -n probes --type=json -p='[
 {"op":"add","path":"/spec/template/spec/containers/0/readinessProbe","value":{"httpGet":{"path":"/readyz","port":9898},"periodSeconds":2,"failureThreshold":1}},
 {"op":"add","path":"/spec/template/spec/containers/0/livenessProbe","value":{"httpGet":{"path":"/healthz","port":9898},"periodSeconds":5,"failureThreshold":3}}]'
kubectl expose deploy podinfo -n probes --port=9898
kubectl rollout status deploy/podinfo -n probes

POD=$(kubectl get pod -n probes -l app=podinfo -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n probes $POD -- wget -qO- --post-data='' localhost:9898/readyz/disable   # simulate "not ready"
kubectl get pods -n probes                     # that pod: READY 0/1 (still Running, NOT restarted)
kubectl get endpointslices -n probes -o jsonpath='{.items[0].endpoints[*].conditions.ready}'; echo   # one false
kubectl exec -n probes $POD -- wget -qO- --post-data='' localhost:9898/readyz/enable    # back in ✅
```

### Part 2: Liveness restarts a stuck process | পর্ব ২: liveness আটকে যাওয়া প্রসেস রিস্টার্ট করে

```bash
cat <<'EOF' | kubectl apply -n probes -f -
apiVersion: v1
kind: Pod
metadata: { name: liveness-demo }
spec:
  containers:
    - name: app
      image: busybox:1.36
      # healthy for 30s, then "deadlocks" (the health file disappears) | ৩০ সেকেন্ড পর "আটকে যায়"
      command: ["sh", "-c", "touch /tmp/healthy; sleep 30; rm /tmp/healthy; sleep 600"]
      livenessProbe:
        exec: { command: ["cat", "/tmp/healthy"] }
        periodSeconds: 5
        failureThreshold: 2
EOF
kubectl get pod liveness-demo -n probes -w     # RESTARTS 0 → 1 → 2 … (~40 s each)
kubectl describe pod liveness-demo -n probes | grep -E "Liveness probe failed|Killing"
```

### Part 3: Probes for notes-stack | পর্ব ৩: notes-stack-এর প্রোব

`api.yaml` (container section) | `api.yaml`-এ:
```yaml
          startupProbe:                 # up to 60s to boot (DB init etc.) | বুটে ৬০ সেকেন্ড পর্যন্ত
            httpGet: { path: /health, port: http }
            periodSeconds: 2
            failureThreshold: 30
          readinessProbe:               # /health checks DB → OK for READINESS | readiness-এ ঠিক আছে
            httpGet: { path: /health, port: http }
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 2
          livenessProbe:                # process alive only: /version doesn't touch the DB | শুধু প্রসেস জীবিত?
            httpGet: { path: /version, port: http }
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
```

`web.yaml`:
```yaml
          readinessProbe:
            httpGet: { path: /, port: http }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /, port: http }
            periodSeconds: 10
            failureThreshold: 3
```

`db.yaml`:
```yaml
          readinessProbe:
            exec: { command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""] }
            periodSeconds: 5
          livenessProbe:
            exec: { command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\""] }
            periodSeconds: 15
            failureThreshold: 4
```

`cache.yaml`:
```yaml
          readinessProbe:
            exec: { command: ["redis-cli", "ping"] }
            periodSeconds: 5
          livenessProbe:
            tcpSocket: { port: 6379 }
            periodSeconds: 10
```

```bash
cd ~/notes-stack/k8s && kubectl apply -f api.yaml -f web.yaml -f db.yaml -f cache.yaml
kubectl get pods -n notes
```

**Test the design | নকশা পরীক্ষা করুন:** stop the database and watch the API **stay alive but go unready**:
```bash
kubectl scale deploy/db -n notes --replicas=0
sleep 15 && kubectl get pods -n notes -l app=notes-api     # READY 0/1, RESTARTS unchanged ✅ (no restart storm)
kubectl scale deploy/db -n notes --replicas=1
sleep 30 && kubectl get pods -n notes -l app=notes-api     # READY 1/1 again ✅
```

> 💡 **Trade-off:** if `/health` checks the DB, then when the DB is down **all** API pods go unready and users get 503 from the ingress instead of a friendly error page. Some teams prefer readiness = "can serve **anything**" and let the app return partial errors. Discuss it with your team. There's no universal answer.
> DB নিচে থাকলে সব API unready হয় — কেউ কেউ readiness শুধু "কিছু পরিবেশন করতে পারে কিনা" রাখে।

## 🛑 2. Graceful Shutdown | সুন্দরভাবে বন্ধ হওয়া

```mermaid
sequenceDiagram
    participant K as Kubernetes
    participant E as Endpoints/Ingress
    participant P as Pod
    K->>P: pod marked Terminating
    par
        K->>E: remove pod from endpoints (takes a moment to propagate)
    and
        K->>P: run preStop hook (e.g. sleep 5)
    end
    K->>P: SIGTERM → app stops accepting, finishes in-flight requests
    Note over P: terminationGracePeriodSeconds (default 30)
    K->>P: SIGKILL if still running
```

```yaml
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          lifecycle:
            preStop:
              sleep:
                seconds: 5        # wait for endpoint removal to propagate (K8s ≥ 1.30; older: exec sleep)
```

**English:** Gunicorn and Nginx handle SIGTERM gracefully. Your own apps must too: stop accepting, finish work, close DB connections, exit.
**বাংলা:** Gunicorn ও Nginx SIGTERM ঠিকভাবে সামলায় — আপনার অ্যাপকেও তা করতে হবে।

## 🛡️ 3. Surviving Maintenance: PDBs & Spreading | রক্ষণাবেক্ষণে টিকে থাকা

`pdb.yaml`
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api
  namespace: notes
spec:
  minAvailable: 1                 # voluntary disruptions (drain, upgrades) keep ≥1 api pod | কমপক্ষে ১টি
  selector:
    matchLabels: { app: notes-api }
```

Spread replicas across nodes (`api.yaml`, pod spec) | নোডে ছড়িয়ে দিন:
```yaml
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname      # on EKS also: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: { app: notes-api }
```

```bash
kubectl apply -f pdb.yaml -f api.yaml
kubectl get pods -n notes -l app=notes-api -o wide          # on different nodes ✅

# Simulate node maintenance | নোড রক্ষণাবেক্ষণ অনুকরণ
kubectl drain course-worker --ignore-daemonsets --delete-emptydir-data
#   evicting pod notes/api-…  (respects the PDB: waits if eviction would break minAvailable)
kubectl get pods -n notes -o wide                            # everything moved to course-worker2
curl -s http://notes.localtest.me:8080/api/notes | jq length # still serving ✅
kubectl uncordon course-worker
```

> ⚠️ The Postgres pod uses **local-path** storage tied to one node (Day 087). If that node is drained, Postgres can't start elsewhere. That's one more reason for real network storage or managed DBs in production.
> local-path স্টোরেজের কারণে Postgres অন্য নোডে চালু হবে না।

### Commit | কমিট

```bash
git -C ~/notes-stack add k8s && git -C ~/notes-stack commit -m "feat(k8s): probes, graceful shutdown, PDB, topology spread"
kubectl delete namespace probes
```

---

## ✅ Exercises | অনুশীলন

1. Make the API's startup slow on purpose (add `sleep 40` before gunicorn via `command:`) and verify the startup probe saves it from liveness kills. Remove the startup probe and watch it CrashLoop. | ধীর স্টার্ট ও startup probe।
2. Add `/livez` and `/readyz` endpoints to `app.py` with the semantics you prefer, and update the probes. | নিজস্ব এন্ডপয়েন্ট।
3. Drain both workers. What happens to pods with a PDB of `minAvailable: 1` and only one node left? | দুটি নোড ড্রেন করুন।
4. Write a short team guideline (5 bullets) for probe design. | প্রোব নকশার নির্দেশিকা।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Liveness vs readiness vs startup probe? | পার্থক্য?
2. Why shouldn't a liveness probe check the database? | কেন liveness-এ DB নয়?
3. What happens during pod termination? How do you avoid dropped requests? | পড বন্ধের সময় কী ঘটে?
4. What is a PodDisruptionBudget? | PDB কী?
5. How do you make sure replicas don't all land on the same node/zone? | সব রেপ্লিকা এক নোডে না যাওয়া?

## 📚 Resources | রিসোর্স

- [Configure liveness, readiness and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Pod lifecycle & termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
- [Disruptions & PDBs](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)

---

[⬅️ Day 089](day-089-namespaces-resources.md) | [🏠 Home](../README.md) | [Day 091 ➡️](day-091-statefulsets-daemonsets-jobs.md)
