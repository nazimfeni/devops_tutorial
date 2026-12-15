# Day 113: Chaos Engineering | দিন ১১৩: কেওস ইঞ্জিনিয়ারিং

> 🔴 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 112](day-112-incident-management.md) | [🏠 Home](../README.md) | [Day 114 ➡️](day-114-load-testing-k6.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain chaos engineering as a **scientific experiment**, not random breakage | বৈজ্ঞানিক পরীক্ষা হিসেবে কেওস
- Define steady state, hypothesis, blast radius and abort conditions | স্থির অবস্থা, হাইপোথিসিস, ব্লাস্ট রেডিয়াস
- Run pod, network and dependency-failure experiments with **Chaos Mesh** | Chaos Mesh দিয়ে পরীক্ষা
- Turn findings into fixes | ফলাফল থেকে সমাধান

---

## 🧪 1. What is Chaos Engineering? | কেওস ইঞ্জিনিয়ারিং কী?

**English:** Systems fail in production whether you like it or not: nodes die, networks slow down, dependencies go away. **Chaos engineering** injects those failures **deliberately, in a controlled way**, to find weaknesses **before** they find you. Netflix's Chaos Monkey made it famous. Today it's standard practice for critical services, and part of AWS Well-Architected's reliability pillar.
**বাংলা:** প্রোডাকশনে ব্যর্থতা ঘটবেই — নোড মরে, নেটওয়ার্ক ধীর হয়, dependency চলে যায়। **কেওস ইঞ্জিনিয়ারিং** এগুলো **ইচ্ছাকৃতভাবে, নিয়ন্ত্রিতভাবে** ঘটায়, যাতে দুর্বলতা আগেই খুঁজে পাওয়া যায়।

```mermaid
flowchart LR
    S["📏 1. Steady state<br/>(metrics: 5xx < 0.1%, p95 < 300 ms)"] --> H["🔮 2. Hypothesis<br/>'killing a pod won't affect users'"]
    H --> E["💥 3. Experiment<br/>small blast radius, time-boxed,<br/>abort conditions"]
    E --> O["👀 4. Observe<br/>dashboards, alerts, traces"]
    O --> L{"Hypothesis held?"}
    L -- "yes ✅" --> C["more confidence → bigger scope"]
    L -- "no ❌" --> F["🔧 fix weakness → retest"]
```

| Principle (EN) | নীতি (বাংলা) |
|----------------|--------------|
| Start with a **hypothesis** about steady state, measured by **user-facing metrics** | হাইপোথিসিস দিয়ে শুরু |
| Minimize **blast radius**: one pod, one namespace, dev first | ছোট পরিসরে শুরু |
| Define **abort conditions** in advance (e.g. SLO burn > 10×) | আগে থেকে থামার শর্ত |
| Run experiments **continuously** (scheduled), not once | নিয়মিত চালান |
| Never surprise people: announce game days | আগে জানিয়ে দিন |

| Tool | Notes |
|------|-------|
| **Chaos Mesh** (CNCF) | K8s-native CRDs: Pod, Network, Stress, IO, Time, DNS, HTTP chaos; schedules & workflows |
| **LitmusChaos** (CNCF) | Experiment hub, probes, ChaosCenter UI |
| **AWS Fault Injection Service** | Managed: stop instances, throttle APIs, AZ power interruption scenarios |
| **Gremlin** | Commercial SaaS |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Install Chaos Mesh | ধাপ ১: Chaos Mesh ইনস্টল

```bash
helm repo add chaos-mesh https://charts.chaos-mesh.org && helm repo update
helm install chaos-mesh chaos-mesh/chaos-mesh -n chaos-mesh --create-namespace \
  --set chaosDaemon.runtime=containerd \
  --set chaosDaemon.socketPath=/run/containerd/containerd.sock     # kind uses containerd
kubectl -n chaos-mesh get pods          # controller-manager, chaos-daemon ×3 (DaemonSet), dashboard
```

> ⚠️ Chaos tools are powerful: they can kill any pod and change any pod's network. Restrict who may create chaos objects (RBAC) and which namespaces are targets (Chaos Mesh supports namespace annotations `chaos-mesh.org/inject=enabled` with `controllerManager.enableFilterNamespace=true`).
> কেওস টুল শক্তিশালী — RBAC ও টার্গেট namespace সীমিত করুন।

Write each experiment in `~/notes-stack/chaos/` and record results in `chaos/README.md` using this template | টেমপ্লেট:
```markdown
## Experiment: <name>
- Steady state: edge 5xx < 0.1 %, p95 < 300 ms (notes-dev dashboard)
- Hypothesis:
- Blast radius: notes-dev, <targets>, <duration>
- Abort if: 5xx > 50 % for 1 min (delete the chaos object)
- Result: ✅ held / ❌ failed: <observations, screenshots>
- Follow-up:
```

### Experiment 1: Kill an api pod | পরীক্ষা ১: api পড মারা

**Hypothesis | হাইপোথিসিস:** *"Killing one api pod causes no user-visible errors."*

`chaos/pod-kill-api.yaml`
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata: { name: kill-one-api, namespace: notes-dev }
spec:
  action: pod-kill
  mode: one                                   # just one pod | শুধু একটি পড
  selector:
    namespaces: [notes-dev]
    labelSelectors: { app: notes-api }
```
```bash
kubectl apply -f ~/notes-stack/chaos/pod-kill-api.yaml
kubectl -n notes-dev get pods -l app=notes-api -w
```

**English:** Check the dev dashboard. In `notes-dev` the HPA minimum is **1** (Day 096 overlay), so killing that one pod **causes errors** until the replacement is ready. **Hypothesis rejected.** That's a real finding: a single replica is a single point of failure. That's why prod runs ≥ 3 with a PDB. Re-run against a 2-replica setup to see the hypothesis hold.
**বাংলা:** dev-এ HPA-র ন্যূনতম **১** — একমাত্র পড মারলে **ত্রুটি হয়**। **হাইপোথিসিস ভুল** — একক রেপ্লিকা মানে একক ব্যর্থতার বিন্দু; তাই prod-এ ≥৩।

```bash
kubectl delete -f ~/notes-stack/chaos/pod-kill-api.yaml
```

### Experiment 2: Cache outage | পরীক্ষা ২: ক্যাশ বন্ধ

**Hypothesis | হাইপোথিসিস:** *"If Redis is down for 2 minutes, the api keeps serving from Postgres (slower, no 5xx). We designed for this on Day 027."*

`chaos/cache-failure.yaml`
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata: { name: cache-down, namespace: notes-dev }
spec:
  action: pod-failure                          # pod stays but its containers are made unavailable
  mode: all
  duration: "2m"
  selector:
    namespaces: [notes-dev]
    labelSelectors: { app: cache }
```
```bash
kubectl apply -f ~/notes-stack/chaos/cache-failure.yaml
for i in $(seq 20); do curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" http://dev.notes.localtest.me:8080/api/notes; sleep 3; done
```
Watch: **cache hit ratio** → 0, `notes_cache_requests_total{result="error"}` rises, latency rises slightly, 5xx stays 0 → ✅ graceful degradation. Is `/health` still 200 (cache "down" is not fatal)? | ক্যাশ হিট অনুপাত শূন্য, কিন্তু 5xx নেই?

> 🔍 Check the **traces** (Day 105) during the experiment: how long do the failing Redis calls take before the app gives up? Without a socket timeout, a "graceful" fallback can still be painfully slow. Consider `socket_timeout=0.2` in `redis.Redis.from_url`.
> ট্রেসে দেখুন Redis কলে কত সময় নষ্ট হয় — timeout সেট করুন।

### Experiment 3: Slow database network | পরীক্ষা ৩: ধীর DB নেটওয়ার্ক

**Hypothesis | হাইপোথিসিস:** *"With +200 ms latency between api and db, p95 rises but stays under 1 s, and the `NotesApiSlow` alert fires within 10 min."*

`chaos/db-latency.yaml`
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata: { name: api-to-db-latency, namespace: notes-dev }
spec:
  action: delay
  mode: all
  selector:
    namespaces: [notes-dev]
    labelSelectors: { app: notes-api }
  direction: to
  target:
    mode: all
    selector:
      namespaces: [notes-dev]
      labelSelectors: { app: db }
  delay:
    latency: "200ms"
    jitter: "50ms"
    correlation: "25"
  duration: "12m"
```
```bash
kubectl apply -f ~/notes-stack/chaos/db-latency.yaml
kubectl -n notes-dev describe networkchaos api-to-db-latency | sed -n '/Status/,$p'
```
Observe: Notes API p95 panel, Tempo traces (the SQL span grows ~200 ms+; how many DB round trips per request?), and `NotesApiSlow` in Alertmanager. Cache hits hide the problem for reads. Why? | ক্যাশ হিট কেন সমস্যা লুকায়?

### Experiment 4: Schedule it | পরীক্ষা ৪: নিয়মিত চালান

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: Schedule
metadata: { name: daily-pod-kill, namespace: notes-dev }
spec:
  schedule: "0 10 * * 1-5"           # weekdays 10:00, when people are around | কর্মদিবসে
  type: PodChaos
  historyLimit: 5
  concurrencyPolicy: Forbid
  podChaos:
    action: pod-kill
    mode: one
    selector:
      namespaces: [notes-dev]
      labelSelectors: { app: notes-api }
```

### Abort & cleanup | থামানো ও পরিষ্কার

```bash
kubectl -n notes-dev delete podchaos,networkchaos,stresschaos,schedule --all   # emergency stop | জরুরি থামানো
cd ~/notes-stack && git add chaos && git commit -m "chaos: experiments and results"
```

---

## ✅ Exercises | অনুশীলন

1. **StressChaos**: burn 2 CPUs in an api pod for 5 min. Does the HPA (Day 092) scale out? Does throttling show up? | StressChaos ও HPA।
2. Add a Redis socket timeout to the api, then re-run experiment 2 and compare p95. | Redis timeout যোগ করে আবার পরীক্ষা।
3. Run a **node failure** drill: `docker stop course-worker` (a kind node!). What happens to pods, the PDB and `db-0` (local-path PV!)? Restart the node afterwards. | নোড ব্যর্থতা।
4. Design (on paper) an AZ-failure experiment for the Day 097 EKS cluster using **AWS FIS**. | AWS FIS দিয়ে AZ পরীক্ষা।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is chaos engineering? Isn't it dangerous? | কেওস ইঞ্জিনিয়ারিং কী?
2. How do you design a chaos experiment? | পরীক্ষা কীভাবে ডিজাইন করবেন?
3. What is blast radius and how do you limit it? | ব্লাস্ট রেডিয়াস কী?
4. Give an example of a weakness chaos testing could find that normal tests wouldn't. | উদাহরণ দিন।
5. When should you **not** run chaos experiments? | কখন চালাবেন না?

## 📚 Resources | রিসোর্স

- [Principles of Chaos Engineering](https://principlesofchaos.org/)
- [Chaos Mesh docs](https://chaos-mesh.org/docs/) · [LitmusChaos](https://litmuschaos.io/)
- [AWS Fault Injection Service](https://docs.aws.amazon.com/fis/)
- [Netflix: Chaos Engineering](https://netflixtechblog.com/tagged/chaos-engineering)

---

[⬅️ Day 112](day-112-incident-management.md) | [🏠 Home](../README.md) | [Day 114 ➡️](day-114-load-testing-k6.md)
