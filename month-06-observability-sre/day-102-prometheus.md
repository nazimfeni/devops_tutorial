# Day 102: Prometheus | দিন ১০২: Prometheus

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 101](day-101-observability-concepts.md) | [🏠 Home](../README.md) | [Day 103 ➡️](day-103-grafana-alertmanager.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand Prometheus architecture and the Prometheus Operator | Prometheus আর্কিটেকচার ও Operator
- Install kube-prometheus-stack on kind | kube-prometheus-stack ইনস্টল
- Instrument the notes api with `/metrics` (RED + business metrics) | api-তে `/metrics` যোগ
- Scrape with ServiceMonitors, through NetworkPolicies, via GitOps | ServiceMonitor দিয়ে স্ক্র্যাপ
- Write PromQL: `rate`, `sum by`, ratios, `histogram_quantile`; recording rules | PromQL লেখা

---

## 📈 1. Architecture | আর্কিটেকচার

```mermaid
flowchart LR
    subgraph T["Targets (/metrics)"]
        A["api pods"]
        TR["traefik"]
        KSM["kube-state-metrics<br/>(K8s object state)"]
        NE["node-exporter<br/>(DaemonSet: node CPU/mem/disk)"]
        KL["kubelet/cAdvisor<br/>(container usage)"]
    end
    OP["🤖 Prometheus Operator<br/>watches ServiceMonitor, PodMonitor,<br/>PrometheusRule CRDs"] -- "generates config" --> P
    P["📈 Prometheus<br/>scrape every 15-30s<br/>TSDB on disk"] -- pull --> A & TR & KSM & NE & KL
    P -- "rules fire" --> AM["🔔 Alertmanager"]
    G["📊 Grafana"] -- PromQL --> P
```

| Piece | Role (EN) | ভূমিকা (বাংলা) |
|-------|-----------|----------------|
| **Prometheus** | Scrapes targets, stores time series (local TSDB), evaluates rules | স্ক্র্যাপ, সংরক্ষণ, রুল মূল্যায়ন |
| **Prometheus Operator** | Turns `ServiceMonitor`/`PrometheusRule` objects into Prometheus config | CRD থেকে কনফিগ |
| **kube-state-metrics** | Object state: deployments available, pod phase, restarts | অবজেক্টের অবস্থা |
| **node-exporter** | Host metrics per node | নোড মেট্রিক |
| **kube-prometheus-stack** | Helm chart bundling all of the above + Grafana + Alertmanager + ~100 default alerts & dashboards | সব একসাথে |

> 📌 Prometheus is **one server with local storage**: simple and reliable, but not built for long-term multi-cluster storage. For that, teams add **Thanos**, **Grafana Mimir** or a managed service (Amazon Managed Prometheus, Grafana Cloud) via `remote_write`.
> দীর্ঘমেয়াদি/মাল্টি-ক্লাস্টারের জন্য Thanos, Mimir বা ম্যানেজড সার্ভিস।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Install kube-prometheus-stack | ধাপ ১: ইনস্টল

`~/notes-stack/platform/kps-values.yaml`
```yaml
fullnameOverride: kps                       # short resource names | ছোট নাম

grafana:
  adminPassword: change-me-lab              # lab only, use a Secret in real life | শুধু ল্যাবে
  ingress:
    enabled: true
    ingressClassName: traefik
    hosts: [grafana.localtest.me]

prometheus:
  ingress:
    enabled: true
    ingressClassName: traefik
    hosts: [prometheus.localtest.me]
  prometheusSpec:
    retention: 3d
    # Pick up ServiceMonitors/Rules from ANY namespace, not only ones labelled for this release
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    resources:
      requests: { cpu: 200m, memory: 512Mi }
      limits: { memory: 1536Mi }

alertmanager:
  ingress:
    enabled: true
    ingressClassName: traefik
    hosts: [alertmanager.localtest.me]

# On kind these control-plane endpoints aren't reachable for scraping.
# Disable them to avoid false "TargetDown" alerts | kind-এ মিথ্যা অ্যালার্ট এড়াতে
kubeControllerManager: { enabled: false }
kubeScheduler: { enabled: false }
kubeEtcd: { enabled: false }
kubeProxy: { enabled: false }
```

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts && helm repo update
helm install kps prometheus-community/kube-prometheus-stack -n monitoring --create-namespace \
  -f ~/notes-stack/platform/kps-values.yaml
kubectl -n monitoring get pods -w            # operator, prometheus-kps-prometheus-0, alertmanager, grafana, ksm, node-exporter ×3
kubectl get crd | grep monitoring.coreos.com # servicemonitors, prometheusrules, … ✅
```

🌐 Open **http://prometheus.localtest.me:8080** → *Status → Target health*. Everything should be **UP**. | সব টার্গেট UP।

### Step 2: Scrape Traefik (edge metrics) | ধাপ ২: Traefik স্ক্র্যাপ

Add to `traefik-values.yaml` | যোগ করুন:
```yaml
metrics:
  prometheus:
    service:
      enabled: true
    serviceMonitor:
      enabled: true          # needs the CRD from step 1 | ধাপ ১-এর CRD লাগে
```
```bash
helm upgrade traefik traefik/traefik -n traefik -f ~/notes-stack/platform/traefik-values.yaml
kubectl -n traefik get servicemonitor
```

### Step 3: Instrument the api | ধাপ ৩: api ইনস্ট্রুমেন্ট

```bash
cd ~/notes-stack/api && source .venv/bin/activate 2>/dev/null || python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt prometheus-client && pip freeze > requirements.txt
```

Add to `api/app.py` | `app.py`-তে যোগ করুন:
```python
import time                                                              # 🆕
from flask import Response, g                                            # 🆕 (add to the existing flask import)
from prometheus_client import Counter, Histogram, CONTENT_TYPE_LATEST, generate_latest   # 🆕

# ---- Metrics | মেট্রিক ----
HTTP_REQUESTS = Counter(
    "http_requests_total", "HTTP requests", ["method", "endpoint", "status"])
HTTP_LATENCY = Histogram(
    "http_request_duration_seconds", "HTTP request latency", ["method", "endpoint"],
    buckets=(0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5))
CACHE_REQUESTS = Counter("notes_cache_requests_total", "Cache lookups", ["result"])   # hit | miss | error
NOTES_CREATED = Counter("notes_created_total", "Notes created")


@app.before_request
def _start_timer():
    g.start = time.perf_counter()


@app.after_request
def _record_metrics(response):
    if request.path != "/metrics":
        # Route TEMPLATE, not the raw path → bounded cardinality | সীমিত কার্ডিনালিটি
        endpoint = request.url_rule.rule if request.url_rule else "unmatched"
        HTTP_LATENCY.labels(request.method, endpoint).observe(time.perf_counter() - g.start)
        HTTP_REQUESTS.labels(request.method, endpoint, str(response.status_code)).inc()
    return response


@app.get("/metrics")
def metrics():
    return Response(generate_latest(), mimetype=CONTENT_TYPE_LATEST)
```

And inside the existing handlers | বিদ্যমান হ্যান্ডলারে:
```python
# list_notes(): after a cache hit        → CACHE_REQUESTS.labels("hit").inc()
#               before reading the DB    → CACHE_REQUESTS.labels("miss").inc()
#               in `except redis.RedisError` → CACHE_REQUESTS.labels("error").inc()
# add_note():   after the INSERT succeeds → NOTES_CREATED.inc()
```

> ⚠️ **One process per container.** Our Dockerfile runs `gunicorn --workers 2`. Each worker is a separate process with **its own counters**, so each scrape would randomly see one worker's numbers. In Kubernetes we scale with **pods**, so run one worker with threads. Change the Dockerfile CMD to:
> ```dockerfile
> CMD ["gunicorn", "--workers", "1", "--threads", "4", "--bind", "0.0.0.0:8000", "--graceful-timeout", "20", "app:app"]
> ```
> (The alternative is `prometheus_client` **multiprocess mode** with `PROMETHEUS_MULTIPROC_DIR`.) We also dropped `--access-logfile -`, because Day 104 replaces it with structured logs.
> প্রতি কন্টেইনারে একটি প্রসেস — gunicorn-এর আলাদা worker-এর আলাদা কাউন্টার থাকে।

Test locally | লোকালি পরীক্ষা:
```bash
cd ~/notes-stack && docker compose up -d --build api
for i in $(seq 10); do curl -s localhost:8080/api/notes > /dev/null; done
docker compose exec api python -c "import urllib.request;print(urllib.request.urlopen('http://localhost:8000/metrics').read().decode())" | grep -E '^(http_requests_total|notes_cache)'
git add api && git commit -m "feat(api): prometheus metrics, single gunicorn worker" && git push
```

**English:** The push runs CI (Day 098). It builds `notes-api:sha-…`, commits the tag to `notes-gitops` dev, and Argo CD rolls it out. Note that `/metrics` is **not** reachable from outside: nginx only proxies `/api/`.
**বাংলা:** পুশ করলে CI → GitOps → Argo CD দিয়ে dev-এ রোলআউট হয়। `/metrics` বাইরে থেকে পৌঁছায় না — nginx শুধু `/api/` প্রক্সি করে।

### Step 4: ServiceMonitor + NetworkPolicy via GitOps | ধাপ ৪: GitOps দিয়ে ServiceMonitor

**English:** A **ServiceMonitor** selects **Services by their labels** and scrapes a **named port**. Our `api` Service has no labels yet. Also, the default-deny policies (Day 094) block Prometheus. Fix both in `notes-gitops`:
**বাংলা:** **ServiceMonitor** Service-কে **লেবেল দিয়ে** খোঁজে ও **নামযুক্ত পোর্ট** স্ক্র্যাপ করে। `api` Service-এ লেবেল নেই, আর NetworkPolicy Prometheus-কে আটকায় — দুটোই ঠিক করুন:

`apps/notes/base/api.yaml`: give the Service labels | Service-এ লেবেল দিন:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  labels: { app: notes-api }       # 🆕 for the ServiceMonitor
spec:
  selector: { app: notes-api }
  ports:
    - name: http
      port: 8000
      targetPort: http
```

`apps/notes/base/servicemonitor.yaml`
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: api
spec:
  selector:
    matchLabels: { app: notes-api }
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```

`apps/notes/base/netpol-observability.yaml`
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus-scrape
spec:
  podSelector:
    matchLabels: { app: notes-api }
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: monitoring }
          podSelector:
            matchLabels: { app.kubernetes.io/name: prometheus }    # AND: only Prometheus pods
      ports:
        - { protocol: TCP, port: 8000 }
```

```bash
cd ~/notes-gitops/apps/notes/base
# add servicemonitor.yaml and netpol-observability.yaml to resources: in kustomization.yaml
kubectl kustomize ../overlays/dev | grep -c "kind: ServiceMonitor"     # 1 ✅
cd ~/notes-gitops && git add . && git commit -m "obs: api servicemonitor + scrape policy" && git push
```

After Argo CD syncs: *Status → Target health* shows `serviceMonitor/notes-dev/api/0` and `…notes-prod/api/0` **UP** (prod once its image has `/metrics`). | Argo CD সিঙ্কের পর টার্গেট UP।

### Step 5: PromQL | ধাপ ৫: PromQL

Generate some traffic, then run each query in **prometheus.localtest.me:8080 → Query** (Graph tab): | ট্রাফিক তৈরি করে প্রতিটি কোয়েরি চালান:

```bash
for i in $(seq 300); do curl -s -o /dev/null http://dev.notes.localtest.me:8080/api/notes; done &
curl -s -o /dev/null http://dev.notes.localtest.me:8080/api/nope       # a 404
```

| # | Question | PromQL |
|---|----------|--------|
| 1 | Is the target up? | `up{job="api"}` |
| 2 | Requests/s per pod (counter → rate!) | `rate(http_requests_total{namespace="notes-dev"}[1m])` |
| 3 | Requests/s per endpoint & status | `sum by (endpoint, status) (rate(http_requests_total{namespace="notes-dev"}[5m]))` |
| 4 | Error ratio (5xx / all) | `sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))` |
| 5 | p95 latency per endpoint | `histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[5m])))` |
| 6 | Cache hit ratio | `sum(rate(notes_cache_requests_total{result="hit"}[5m])) / sum(rate(notes_cache_requests_total[5m]))` |
| 7 | Notes created in the last hour | `sum(increase(notes_created_total[1h]))` |
| 8 | Edge 5xx ratio (as users see it) | `sum(rate(traefik_service_requests_total{service=~"notes-prod-web.*",code=~"5.."}[5m])) / sum(rate(traefik_service_requests_total{service=~"notes-prod-web.*"}[5m]))` |
| 9 | Container restarts (last hour) | `increase(kube_pod_container_status_restarts_total{namespace=~"notes-.*"}[1h]) > 0` |
| 10 | Memory vs limit | `sum by (pod) (container_memory_working_set_bytes{namespace="notes-prod",container!=""}) / sum by (pod) (kube_pod_container_resource_limits{namespace="notes-prod",resource="memory"})` |
| 11 | CPU throttling ratio | `sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="notes-prod"}[5m])) / sum by (pod) (rate(container_cpu_cfs_periods_total{namespace="notes-prod"}[5m]))` |

> 🧠 **PromQL rules of thumb | মূল নিয়ম:** always `rate()` a counter before `sum()`. The `[5m]` window should be at least 4× the scrape interval. `sum by (le)` must keep `le` for `histogram_quantile`. A ratio of sums, not a sum of ratios.
> counter-এ আগে `rate()`, তারপর `sum()`; `histogram_quantile`-এ `le` রাখুন।

### Step 6: Recording rules | ধাপ ৬: রেকর্ডিং রুল

**English:** Pre-compute expensive or frequently used queries. Dashboards and alerts then read cheap, consistent series. Naming convention: `level:metric:operations`.
**বাংলা:** ভারী বা বারবার ব্যবহৃত কোয়েরি আগে থেকে হিসাব করে রাখুন। নামের নিয়ম: `level:metric:operations`।

**English:** Rules aggregate **across** namespaces (`by (namespace)`), so they belong in **one** place, not in every app namespace (two copies would produce duplicate series). Create a platform folder in `notes-gitops`, synced by its own Argo CD Application:
**বাংলা:** রুলগুলো সব namespace জুড়ে কাজ করে (`by (namespace)`), তাই **এক জায়গায়** রাখুন — প্রতিটি অ্যাপ namespace-এ নয়।

`notes-gitops/argocd/platform-monitoring.yaml` (app-of-apps picks it up automatically | স্বয়ংক্রিয়ভাবে যুক্ত হয়)
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: platform-monitoring
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/your-github-user/notes-gitops.git
    targetRevision: main
    path: platform/monitoring          # plain YAML directory | সাধারণ YAML ফোল্ডার
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

`notes-gitops/platform/monitoring/notes-recording-rules.yaml`
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: notes-recording
  namespace: monitoring
spec:
  groups:
    - name: notes.api.recording
      interval: 30s
      rules:
        - record: namespace_endpoint:http_requests:rate5m
          expr: sum by (namespace, endpoint, status) (rate(http_requests_total{job="api"}[5m]))
        - record: namespace:http_errors:ratio_rate5m
          expr: |
            sum by (namespace) (rate(http_requests_total{job="api",status=~"5.."}[5m]))
              / sum by (namespace) (rate(http_requests_total{job="api"}[5m]))
        - record: namespace_endpoint:http_latency_seconds:p95_5m
          expr: histogram_quantile(0.95, sum by (namespace, endpoint, le) (rate(http_request_duration_seconds_bucket{job="api"}[5m])))
```
```bash
cd ~/notes-gitops && git add argocd platform && git commit -m "obs: platform-monitoring app with recording rules" && git push
kubectl -n argocd get application platform-monitoring      # Synced/Healthy ✅
# then query: namespace_endpoint:http_latency_seconds:p95_5m
```

> 📌 **ServiceMonitors** stay per app namespace (each scrapes its own Service). **Rules and dashboards** go in `platform/monitoring` once. The Operator does *not* restrict a rule to its own namespace unless `enforcedNamespaceLabel` is configured.
> ServiceMonitor প্রতি namespace-এ; রুল ও ড্যাশবোর্ড একবার `platform/monitoring`-এ।

### Commit | কমিট

```bash
cd ~/notes-stack && git add platform && git commit -m "obs: kube-prometheus-stack values, traefik servicemonitor"
```

---

## ✅ Exercises | অনুশীলন

1. Add a `notes_db_query_duration_seconds` histogram around the SQL calls. Is the DB or the app the slow part? | DB কোয়েরির হিস্টোগ্রাম।
2. Write PromQL for "top 3 endpoints by p99 latency" (`topk`). | topk।
3. Install the **postgres-exporter** and **redis-exporter** (prometheus-community charts) for `notes-dev`, and remember the NetworkPolicies! | এক্সপোর্টার।
4. Use the `absent()` function to detect when the api target disappears entirely. Why isn't `up == 0` enough? | absent() ব্যবহার।

<details>
<summary>💡 Solution: Exercise 4 | সমাধান</summary>

If the Deployment is deleted (or the ServiceMonitor breaks), there is **no** `up{job="api"}` series at all, so `up == 0` returns nothing and never fires. `absent(up{job="api",namespace="notes-prod"})` returns 1 exactly when the series is missing.
Deployment মুছে গেলে `up` সিরিজই থাকে না — `absent()` লাগে।
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How does Prometheus discover targets in Kubernetes? | টার্গেট কীভাবে খোঁজে?
2. Why `rate()` before `sum()`? What does `rate` do with counter resets? | কেন আগে rate?
3. How do you calculate p95 latency across all pods? | সব পডের p95?
4. What is a ServiceMonitor? A recording rule? | ServiceMonitor ও recording rule কী?
5. How would you scale Prometheus for many clusters and long retention? | বড় পরিসরে স্কেলিং?

## 📚 Resources | রিসোর্স

- [Prometheus docs](https://prometheus.io/docs/introduction/overview/)
- [PromQL basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [kube-prometheus-stack chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
- [prometheus/client_python](https://github.com/prometheus/client_python)
- [PromLabs PromQL cheat sheet](https://promlabs.com/promql-cheat-sheet/)

---

[⬅️ Day 101](day-101-observability-concepts.md) | [🏠 Home](../README.md) | [Day 103 ➡️](day-103-grafana-alertmanager.md)
