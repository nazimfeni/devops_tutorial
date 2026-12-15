# Day 101: Observability Concepts: Metrics, Logs, Traces | দিন ১০১: অবজারভেবিলিটি ধারণা

> 🟠 **Level:** Advanced | **Time:** ~2-3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 100](../month-05-kubernetes-gitops/day-100-month5-project.md) | [🏠 Home](../README.md) | [Day 102 ➡️](day-102-prometheus.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Distinguish monitoring from observability | মনিটরিং বনাম অবজারভেবিলিটি
- Understand the signals: metrics, logs, traces (and events, profiles) | সিগন্যালগুলো বোঝা
- Apply the Golden Signals, RED and USE methods | Golden Signals, RED ও USE পদ্ধতি
- Read the Prometheus exposition format and know the four metric types | Prometheus ফরম্যাট ও চার ধরনের মেট্রিক
- Understand cardinality, the #1 way to break a metrics system | কার্ডিনালিটি
- See the Month 6 observability stack | মাস ৬-এর অবজারভেবিলিটি স্ট্যাক

---

## 🔭 1. Monitoring vs Observability | মনিটরিং বনাম অবজারভেবিলিটি

**English:** **Monitoring** answers questions you knew to ask in advance: *"Is CPU above 80%?"*, *"Is the site up?"*. **Observability** is a property of a system: how well you can answer **new** questions from its outputs, without shipping new code. Example: *"Why are POSTs from users in one region slow only since 14:05?"*. Monitoring tells you **that** something is wrong; observability helps you find **why**.
**বাংলা:** **মনিটরিং** আগে থেকে জানা প্রশ্নের উত্তর দেয়: *"CPU কি ৮০%-এর বেশি?"*। **অবজারভেবিলিটি** হলো সিস্টেমের একটি বৈশিষ্ট্য — নতুন কোড না পাঠিয়েই আউটপুট থেকে **নতুন** প্রশ্নের উত্তর দেওয়ার ক্ষমতা। মনিটরিং বলে **কী** ভুল; অবজারভেবিলিটি খুঁজে দেয় **কেন**।

## 📡 2. The Signals | সিগন্যালসমূহ

| Signal | What it is (EN) | কী (বাংলা) | Good for | Cost |
|--------|-----------------|------------|----------|------|
| **Metrics** | Numbers over time, aggregated (`requests_total`, `p95 latency`) | সময়ের সাথে সংখ্যা | Dashboards, alerts, trends | 💲 cheap |
| **Logs** | Timestamped events with detail (`ERROR db timeout user=42`) | বিস্তারিত ঘটনা | Debugging a specific event | 💲💲 grows with traffic |
| **Traces** | The path of **one request** across services, with timings (spans) | একটি রিকোয়েস্টের পথ | "Where did the 2 s go?" | 💲💲 (sampled) |
| **Events** | Discrete changes: deploys, K8s events, config changes | পরিবর্তনের ঘটনা | "What changed?" | 💲 |
| **Profiles** | Where CPU/memory is spent **inside** code (continuous profiling) | কোডের ভেতরে রিসোর্স খরচ | Optimization | 💲💲 |

```mermaid
flowchart LR
    A["🚨 Alert (metric)<br/>error rate 5% > SLO"] --> D["📊 Dashboard (metrics)<br/>which service? since when?"]
    D --> T["🧵 Trace<br/>slow span: SELECT … 1.8 s"]
    T --> L["📜 Logs (same trace_id)<br/>'connection pool exhausted'"]
    L --> E["📌 Event<br/>deploy v1.6.0 at 14:05"]
```

**English:** The signals are most powerful when **correlated**: an alert links to a dashboard, a latency spike links to example traces (*exemplars*), a trace links to its logs via a shared `trace_id`. By Day 105 you'll have exactly this for notes-stack.
**বাংলা:** সিগন্যালগুলো **একসাথে যুক্ত** থাকলে সবচেয়ে কার্যকর: অ্যালার্ট → ড্যাশবোর্ড → ট্রেস → একই `trace_id`-এর লগ। Day 105-এর মধ্যে notes-stack-এ ঠিক এটাই থাকবে।

## 🧭 3. What to Measure: Golden Signals, RED, USE | কী মাপবেন

| Method | Signals | Use for (EN) | কোথায় (বাংলা) |
|--------|---------|--------------|----------------|
| **Four Golden Signals** (Google SRE) | **Latency, Traffic, Errors, Saturation** | Any user-facing system | যেকোনো ব্যবহারকারী-মুখী সিস্টেম |
| **RED** | **R**ate, **E**rrors, **D**uration | Request-driven **services** (our api, web) | সার্ভিস |
| **USE** | **U**tilization, **S**aturation, **E**rrors | **Resources** (CPU, memory, disk, connection pools) | রিসোর্স |

**For notes-stack | notes-stack-এর জন্য:**

| Component | What we'll measure |
|-----------|--------------------|
| Traefik (edge) | Requests/s, 5xx ratio, p95 latency **as the user sees it** |
| api | RED per endpoint, cache hit ratio, notes created |
| db / cache | Connections, query latency, memory, evictions (via exporters, optional) |
| Kubernetes | Restarts, OOMKills, CPU throttling, pending pods, HPA replicas, node pressure |

> 💡 **Symptoms vs causes | লক্ষণ বনাম কারণ:** alert on **symptoms users feel** (errors, latency), and use cause metrics (CPU, memory) on dashboards for diagnosis. "CPU 90%" with happy users is not an emergency.
> ব্যবহারকারীর অনুভূত **লক্ষণে** অ্যালার্ট দিন; CPU-র মতো কারণ ড্যাশবোর্ডে রাখুন।

## 🔢 4. Metric Types & the Exposition Format | মেট্রিকের ধরন ও ফরম্যাট

```text
# HELP http_requests_total Total HTTP requests.
# TYPE http_requests_total counter
http_requests_total{method="GET",endpoint="/api/notes",status="200"} 1027
http_requests_total{method="POST",endpoint="/api/notes",status="201"} 31

# TYPE notes_db_pool_in_use gauge
notes_db_pool_in_use 3

# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{endpoint="/api/notes",le="0.05"} 950
http_request_duration_seconds_bucket{endpoint="/api/notes",le="0.25"} 1020
http_request_duration_seconds_bucket{endpoint="/api/notes",le="+Inf"} 1027
http_request_duration_seconds_sum{endpoint="/api/notes"} 31.4
http_request_duration_seconds_count{endpoint="/api/notes"} 1027
```

| Type | Behaviour (EN) | আচরণ (বাংলা) | Query with |
|------|----------------|--------------|------------|
| **Counter** | Only goes up (resets on restart) | শুধু বাড়ে | `rate()` / `increase()`, never the raw value |
| **Gauge** | Up and down: current value | ওঠানামা করে | Raw value, `avg_over_time()` |
| **Histogram** | Counts observations into **buckets** (`le` = "less or equal") | বাকেটে গণনা | `histogram_quantile()`: percentiles across pods ✅ |
| **Summary** | Pre-computed quantiles per process | প্রতি প্রসেসে কোয়ান্টাইল | Can't be aggregated across pods ⚠️ |

**English:** A **time series** = metric name + a unique set of **labels**. Each distinct label combination is a separate series stored in memory.
**বাংলা:** একটি **টাইম সিরিজ** = মেট্রিকের নাম + লেবেলের একটি অনন্য সেট। প্রতিটি আলাদা লেবেল সমন্বয় মেমরিতে আলাদা সিরিজ।

### ⚠️ Cardinality | কার্ডিনালিটি

```
series = methods(4) × endpoints(10) × statuses(8) × pods(10)         =      3,200  ✅
series = … × user_id(100,000)                                         = 320,000,000  💥
```

**English:** **Never** put unbounded values in labels: user IDs, emails, full URLs with IDs (`/api/notes/1234`), request IDs, timestamps. Use the **route template** (`/api/notes/<id>`) and put per-request details in **logs/traces** instead.
**বাংলা:** লেবেলে **কখনো** সীমাহীন মান দেবেন না: user ID, ইমেইল, ID-সহ URL, request ID। **রুট টেমপ্লেট** ব্যবহার করুন; প্রতি-রিকোয়েস্টের বিস্তারিত **লগ/ট্রেসে** রাখুন।

### Pull vs push | পুল বনাম পুশ

| | **Pull** (Prometheus scrapes `/metrics`) | **Push** (app sends: OTLP, StatsD, remote-write) |
|--|------------------------------------------|---------------------------------------------------|
| Pros | Knows when a target is **down** (`up == 0`); simple apps | Short-lived jobs, firewalled targets, events |
| Cons | Targets must be reachable | Need to detect "silent" senders |

## 🏗️ 5. The Month 6 Stack | মাস ৬-এর স্ট্যাক

```mermaid
flowchart LR
    subgraph APPS["notes-dev / notes-prod"]
        API["🐍 api<br/>/metrics · JSON logs · OTel SDK"]
        WEB["🌐 web"]
    end
    TR["🚦 Traefik<br/>edge metrics + access logs"]
    subgraph MON["namespace monitoring"]
        P["📈 Prometheus<br/>(+ kube-state-metrics, node-exporter)"]
        AM["🔔 Alertmanager"]
        L["📜 Loki"]
        AL["🦉 Alloy<br/>(log collector)"]
        OC["🧲 OTel Collector"]
        TE["🧵 Tempo"]
        G["📊 Grafana"]
    end
    API -- scrape --> P
    TR -- scrape --> P
    P --> AM --> N["💬 Slack / webhook / on-call"]
    API & WEB & TR -. stdout .-> AL --> L
    API -- OTLP traces --> OC --> TE
    G --> P & L & TE
```

| Day | Adds |
|-----|------|
| 102 | Prometheus (kube-prometheus-stack), `/metrics` in the api, PromQL |
| 103 | Grafana dashboards as code, alert rules, Alertmanager routing |
| 104 | JSON logs with request IDs, Loki + Alloy, LogQL |
| 105 | OpenTelemetry traces → Collector → Tempo, trace ↔ log links |

> 🧰 **Open standards matter | উন্মুক্ত মানদণ্ড:** **OpenTelemetry** (CNCF) is the vendor-neutral standard for generating and shipping telemetry. Instrument once, then send to Grafana, Datadog, New Relic, Honeycomb, CloudWatch… without re-instrumenting.
> OpenTelemetry একবার ইনস্ট্রুমেন্ট করে যেকোনো ভেন্ডরে পাঠানোর মানদণ্ড।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Part 1: Observability audit: what can you see today? | পর্ব ১: আজ কী দেখতে পান?

```bash
kubectl config use-context kind-course
kubectl top nodes && kubectl top pods -n notes-prod            # metrics-server (Day 089)
kubectl -n notes-prod logs deploy/api --tail=5                 # gunicorn access log lines
kubectl -n notes-prod get events --sort-by=.lastTimestamp | tail -10
```

Try to answer these with **only** today's tools, and write `yes/no/how` in `~/notes-stack/docs/observability-audit.md`: | শুধু আজকের টুল দিয়ে উত্তর দিন:

1. How many requests per second does `notes-prod` serve? | প্রতি সেকেন্ডে কত রিকোয়েস্ট?
2. What's the p95 latency of `GET /api/notes`? | p95 লেটেন্সি?
3. What percentage of requests failed in the last hour? | গত ঘণ্টায় কত শতাংশ ব্যর্থ?
4. What's the cache hit ratio? | ক্যাশ হিট অনুপাত?
5. Which pod restarted most in the last 24 h, and why? | কোন পড সবচেয়ে বেশি রিস্টার্ট হয়েছে?
6. A user says "it was slow at 10:42". Can you find their request? | ১০:৪২-এ ধীর — খুঁজে পাবেন?

**English:** You'll find you can answer almost none of them, and certainly not after the fact. By Day 105 every answer will be one query away.
**বাংলা:** প্রায় কোনোটিরই উত্তর দিতে পারবেন না। Day 105-এর মধ্যে প্রতিটি উত্তর এক কোয়েরি দূরে থাকবে।

### Part 2: Turn on Traefik access logs | পর্ব ২: Traefik অ্যাক্সেস লগ চালু

Append to `~/notes-stack/platform/traefik-values.yaml` | যোগ করুন:
```yaml
logs:
  access:
    enabled: true
    format: json          # structured → easy to query in Loki (Day 104) | কাঠামোবদ্ধ
```

```bash
helm upgrade traefik traefik/traefik -n traefik -f ~/notes-stack/platform/traefik-values.yaml
kubectl -n traefik rollout status deploy/traefik
curl -s http://prod.notes.localtest.me:8080/api/notes > /dev/null
kubectl -n traefik logs deploy/traefik --tail=1 | jq '{RequestHost, RequestPath, DownstreamStatus, Duration}'
```

### Part 3: Read real metrics | পর্ব ৩: আসল মেট্রিক পড়ুন

**English:** Traefik already exposes Prometheus metrics on port 9100. Look at the raw format:
**বাংলা:** Traefik আগে থেকেই পোর্ট 9100-এ মেট্রিক দেয় — কাঁচা ফরম্যাট দেখুন:

```bash
kubectl -n traefik port-forward deploy/traefik 9100:9100 &
for i in $(seq 20); do curl -s -o /dev/null http://prod.notes.localtest.me:8080/api/notes; done
curl -s localhost:9100/metrics | grep -E '^# (HELP|TYPE) traefik_service_requests_total'
curl -s localhost:9100/metrics | grep '^traefik_service_requests_total' | grep notes
curl -s localhost:9100/metrics | grep 'traefik_service_request_duration_seconds_bucket' | grep notes-prod | head
kill %1
```

Answer in your audit file | অডিট ফাইলে উত্তর দিন:
- Which **type** is `traefik_service_requests_total`? What are its labels? | কোন ধরন? লেবেল কী?
- What are the histogram's bucket boundaries (`le`)? Could you compute "% of requests faster than 300 ms" from them? | বাকেটের সীমা কী?
- Which label would explode cardinality if Traefik added it? | কোন লেবেল কার্ডিনালিটি বাড়াবে?

### Commit | কমিট

```bash
cd ~/notes-stack && git add platform docs && git commit -m "obs: traefik json access logs, observability audit"
```

---

## ✅ Exercises | অনুশীলন

1. For each notes-stack component, list 2 RED or USE metrics and say whether each should **alert** or only appear on a **dashboard**. | মেট্রিক তালিকা ও অ্যালার্ট/ড্যাশবোর্ড।
2. Calculate the series count of a metric with labels `method(5) × endpoint(12) × status(10)` across 6 pods. What happens if someone adds `path` with raw URLs? | সিরিজ গণনা।
3. Explain why averaging latency hides problems. Use an example with 99 requests at 50 ms and 1 at 10 s. | গড় কেন লুকায়?
4. Read the first chapter of the Google SRE book on monitoring and summarize "symptoms vs causes" in 5 lines. | SRE বই থেকে সারাংশ।

<details>
<summary>💡 Solution: Exercise 3 | সমাধান</summary>

Average = (99×0.05 + 10)/100 ≈ **0.15 s**: "looks fine". But p99 = **10 s**: 1 in 100 users waits 10 seconds. A page making 20 API calls hits that slow request ~18% of the time (1 − 0.99²⁰). Use **percentiles from histograms**, not averages.
গড় ০.১৫ সেকেন্ড দেখায়, কিন্তু p99 = ১০ সেকেন্ড — percentile ব্যবহার করুন।
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Monitoring vs observability? | পার্থক্য?
2. What are the four golden signals? RED vs USE? | গোল্ডেন সিগন্যাল কী?
3. Counter vs gauge vs histogram? Why not average latency? | মেট্রিকের ধরন?
4. What is cardinality and why does it matter? | কার্ডিনালিটি কী?
5. Pull vs push metrics: trade-offs? | পুল বনাম পুশ?
6. What is OpenTelemetry? | OpenTelemetry কী?

## 📚 Resources | রিসোর্স

- [Google SRE book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Prometheus: metric types](https://prometheus.io/docs/concepts/metric_types/)
- [The RED method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/) · [The USE method](https://www.brendangregg.com/usemethod.html)
- [OpenTelemetry concepts](https://opentelemetry.io/docs/concepts/)

---

[⬅️ Day 100](../month-05-kubernetes-gitops/day-100-month5-project.md) | [🏠 Home](../README.md) | [Day 102 ➡️](day-102-prometheus.md)
