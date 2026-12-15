# Day 104: Centralized Logging (Loki / EFK) | দিন ১০৪: কেন্দ্রীয় লগিং

> 🔴 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 103](day-103-grafana-alertmanager.md) | [🏠 Home](../README.md) | [Day 105 ➡️](day-105-tracing-opentelemetry.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Know why `kubectl logs` isn't a logging strategy | কেন `kubectl logs` যথেষ্ট নয়
- Emit **structured JSON logs** with request IDs from the api | request ID-সহ **কাঠামোবদ্ধ JSON লগ**
- Run **Loki** + **Grafana Alloy** to collect all pod logs | Loki ও Alloy দিয়ে লগ সংগ্রহ
- Query with **LogQL**: filters, JSON parsing, metrics from logs | LogQL কোয়েরি
- Compare Loki with EFK/OpenSearch and managed options | Loki বনাম EFK

---

## 📜 1. Logging in Kubernetes | Kubernetes-এ লগিং

**English:** Containers write to **stdout/stderr**. The kubelet stores those streams as files on the node (`/var/log/pods/...`), rotated and **deleted with the pod**. `kubectl logs` reads them one pod at a time. That's useless after a crash-and-reschedule, across 12 replicas, or a week later. We need a pipeline that ships logs **off the node** into searchable storage.
**বাংলা:** কন্টেইনার **stdout/stderr**-এ লেখে; kubelet নোডে ফাইল রাখে, যা **পডের সাথে মুছে যায়**। `kubectl logs` এক পড করে পড়ে — ক্র্যাশের পরে, ১২টি রেপ্লিকায় বা এক সপ্তাহ পরে অকেজো। লগকে **নোড থেকে** সার্চযোগ্য স্টোরেজে পাঠাতে হবে।

```mermaid
flowchart LR
    subgraph NODE["each node"]
        P1["api pod<br/>stdout JSON"] --> F["/var/log/pods/…"]
        P2["web pod"] --> F
    end
    F --> C["🦉 Collector<br/>(Alloy / Fluent Bit / Vector)<br/>parse · add K8s labels · filter"]
    C --> S[("📚 Storage<br/>Loki / OpenSearch / CloudWatch")]
    S --> UI["📊 Grafana / Kibana"]
    S --> AL["🔔 log-based alerts"]
```

| Option | Indexes (EN) | সূচি (বাংলা) | Cost/ops |
|--------|--------------|--------------|----------|
| **Loki** (Grafana) | Only **labels** (namespace, app…); content is grep-scanned at query time | শুধু লেবেল | 💲 cheap, object storage, simple |
| **EFK / OpenSearch** (Elasticsearch, Fluent Bit, Kibana) | **Full-text** index of every field | সম্পূর্ণ টেক্সট | 💲💲💲 fast search, heavy to run |
| **Managed** (CloudWatch Logs, Datadog, Grafana Cloud…) | Varies | ভিন্ন | 💲 per GB ingested; no ops |

> 🧩 **Collectors in 2026 | কালেক্টর:** **Grafana Alloy** (OpenTelemetry-compatible) replaced Promtail, which has reached end-of-life. **Fluent Bit** and **Vector** are popular alternatives, and the **OpenTelemetry Collector** can ship logs too.
> Promtail-এর জায়গায় এখন Grafana Alloy।

## 🧱 2. Structured Logging | কাঠামোবদ্ধ লগিং

```text
❌  2026-12-14 10:42:01 ERROR failed to add note for user 42 in 1532ms
✅  {"ts":"2026-12-14T10:42:01+0000","level":"error","msg":"add note failed","user_id":42,
     "duration_ms":1532,"request_id":"9f1c…","endpoint":"/api/notes","error":"timeout"}
```

| Rule (EN) | নিয়ম (বাংলা) |
|-----------|--------------|
| One JSON object per line, consistent field names | প্রতি লাইনে একটি JSON |
| Always: timestamp, level, message, **request_id** (later **trace_id**) | সবসময় request_id |
| Levels mean something: `error` = someone should look; `debug` off in prod | লেভেলের অর্থ আছে |
| **Never** log secrets, passwords, tokens, full card numbers or personal data | গোপন/ব্যক্তিগত তথ্য কখনো নয় |
| High-cardinality values go **in the line**, never in Loki **labels** | উচ্চ কার্ডিনালিটি লেবেলে নয় |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: JSON logs + request IDs in the api | ধাপ ১: api-তে JSON লগ

Add to `api/app.py` (no new dependencies) | যোগ করুন (নতুন dependency নেই):
```python
import logging, uuid                                                      # 🆕
from werkzeug.exceptions import HTTPException                             # 🆕


class JsonFormatter(logging.Formatter):
    def format(self, record):
        entry = {
            "ts": self.formatTime(record, "%Y-%m-%dT%H:%M:%S%z"),
            "level": record.levelname.lower(),
            "logger": record.name,
            "msg": record.getMessage(),
        }
        entry.update(getattr(record, "fields", {}))        # extra={"fields": {...}}
        if record.exc_info:
            entry["exc"] = self.formatException(record.exc_info)
        return json.dumps(entry)


_handler = logging.StreamHandler()
_handler.setFormatter(JsonFormatter())
logging.basicConfig(level=os.getenv("LOG_LEVEL", "INFO").upper(), handlers=[_handler], force=True)
log = logging.getLogger("notes")
```

Extend the Day 102 hooks | Day 102-এর হুক বাড়ান:
```python
@app.before_request
def _start_timer():
    g.start = time.perf_counter()
    g.request_id = request.headers.get("X-Request-ID") or uuid.uuid4().hex     # 🆕


@app.after_request
def _record_metrics(response):
    duration = time.perf_counter() - g.start
    endpoint = request.url_rule.rule if request.url_rule else "unmatched"
    if request.path != "/metrics":
        HTTP_LATENCY.labels(request.method, endpoint).observe(duration)
        HTTP_REQUESTS.labels(request.method, endpoint, str(response.status_code)).inc()
    response.headers["X-Request-ID"] = g.request_id                           # 🆕
    # 🆕 one access-log line per request; probes/scrapes only at DEBUG | প্রোব শুধু DEBUG-এ
    level = logging.DEBUG if request.path in ("/health", "/metrics") else logging.INFO
    log.log(level, "request", extra={"fields": {
        "method": request.method, "path": request.path, "endpoint": endpoint,
        "status": response.status_code, "duration_ms": round(duration * 1000, 1),
        "request_id": g.request_id,
        "client": request.headers.get("X-Forwarded-For", request.remote_addr),
    }})
    return response


@app.errorhandler(Exception)                                                  # 🆕
def _unhandled(e):
    if isinstance(e, HTTPException):          # 404, 405… keep Flask's normal response
        return e
    log.exception("unhandled error", extra={"fields": {"request_id": g.get("request_id")}})
    return {"error": "internal error", "request_id": g.get("request_id")}, 500
```

**English:** A user who hits an error now sees a `request_id` they can send to support. You can then find *exactly* that request in Loki.
**বাংলা:** ত্রুটিতে ব্যবহারকারী একটি `request_id` পায় — সাপোর্টে পাঠালে Loki-তে ঠিক সেই রিকোয়েস্ট খুঁজে পাবেন।

```bash
cd ~/notes-stack && docker compose up -d --build api
curl -si localhost:8080/api/notes | grep -i x-request-id
docker compose logs api --tail=3 | sed 's/^[^{]*//' | jq -c '{level,msg,endpoint,status,duration_ms,request_id}'
git add api && git commit -m "feat(api): structured json logs with request ids" && git push    # → CI → GitOps → dev
```

### Step 2: Install Loki (single binary) | ধাপ ২: Loki ইনস্টল

`~/notes-stack/platform/loki-values.yaml`
```yaml
deploymentMode: SingleBinary
loki:
  auth_enabled: false                     # single tenant lab | একক টেন্যান্ট
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem                      # production: S3/GCS/Azure object storage
  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index: { prefix: loki_index_, period: 24h }
  limits_config:
    retention_period: 72h
    allow_structured_metadata: true
  compactor:
    retention_enabled: true
    delete_request_store: filesystem
singleBinary:
  replicas: 1
  persistence: { size: 5Gi }
  resources:
    requests: { cpu: 100m, memory: 256Mi }
    limits: { memory: 1Gi }
# turn off the scalable/HA components for the lab | ল্যাবের জন্য বন্ধ
backend: { replicas: 0 }
read: { replicas: 0 }
write: { replicas: 0 }
chunksCache: { enabled: false }
resultsCache: { enabled: false }
gateway: { enabled: false }
lokiCanary: { enabled: false }
test: { enabled: false }
minio: { enabled: false }
```

```bash
helm repo add grafana https://grafana.github.io/helm-charts && helm repo update
helm install loki grafana/loki -n monitoring -f ~/notes-stack/platform/loki-values.yaml
kubectl -n monitoring rollout status statefulset/loki
kubectl -n monitoring get svc loki          # port 3100 ✅
```

> 📝 The Loki chart's values change between major versions. If the install complains, compare with the chart's *single binary / monolithic* example (`helm show values grafana/loki`).
> চার্টের values ভার্সনভেদে বদলায় — সমস্যা হলে monolithic উদাহরণ দেখুন।

### Step 3: Collect logs with Grafana Alloy | ধাপ ৩: Alloy দিয়ে লগ সংগ্রহ

`~/notes-stack/platform/alloy-values.yaml`
```yaml
controller:
  type: deployment          # lab: 1 replica tails all pods via the API server
  replicas: 1               # production: DaemonSet reading /var/log/pods on each node
alloy:
  configMap:
    content: |
      // 1. Find pods | পড খোঁজা
      discovery.kubernetes "pods" {
        role = "pod"
      }

      // 2. Turn Kubernetes metadata into a FEW low-cardinality labels | কম লেবেল
      discovery.relabel "pods" {
        targets = discovery.kubernetes.pods.targets
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_label_app"]
          target_label  = "app"
        }
      }

      // 3. Tail logs | লগ পড়া
      loki.source.kubernetes "pods" {
        targets    = discovery.relabel.pods.output
        forward_to = [loki.process.pipeline.receiver]
      }

      // 4. Parse JSON and promote ONLY "level" to a label | শুধু level লেবেলে
      loki.process "pipeline" {
        stage.json {
          expressions = { level = "level" }
        }
        stage.labels {
          values = { level = "" }
        }
        forward_to = [loki.write.default.receiver]
      }

      // 5. Ship | পাঠানো
      loki.write "default" {
        endpoint {
          url = "http://loki.monitoring:3100/loki/api/v1/push"
        }
      }
```

```bash
helm install alloy grafana/alloy -n monitoring -f ~/notes-stack/platform/alloy-values.yaml
kubectl -n monitoring logs deploy/alloy --tail=20       # no errors? ✅
```

### Step 4: Loki as a Grafana datasource (GitOps) | ধাপ ৪: Grafana datasource

`~/notes-gitops/platform/monitoring/datasources-extra.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources-extra
  namespace: monitoring
  labels: { grafana_datasource: "1" }      # picked up by Grafana's sidecar | sidecar লোড করে
data:
  datasources.yaml: |
    apiVersion: 1
    datasources:
      - name: Loki
        type: loki
        uid: loki
        access: proxy
        url: http://loki.monitoring:3100
```
```bash
cd ~/notes-gitops && git add platform && git commit -m "obs: loki datasource" && git push
# If Loki doesn't appear in Grafana within a minute: kubectl -n monitoring rollout restart deploy/kps-grafana
```

### Step 5: LogQL | ধাপ ৫: LogQL

**Grafana → Explore → Loki** (use *Code* mode) | কোড মোডে:

| # | Question | LogQL |
|---|----------|-------|
| 1 | All api logs in prod | `{namespace="notes-prod", app="notes-api"}` |
| 2 | Only errors | `{namespace="notes-prod", app="notes-api", level="error"}` |
| 3 | Parse JSON, filter by field | `{app="notes-api"} \| json \| status >= 400` |
| 4 | Slow requests, pretty-printed | `{app="notes-api"} \| json \| duration_ms > 100 \| line_format "{{.method}} {{.path}} {{.status}} {{.duration_ms}}ms {{.request_id}}"` |
| 5 | Find one request everywhere | `{namespace=~"notes-.*"} \|= "<request_id>"` |
| 6 | Requests/min by status (metric from logs!) | `sum by (status) (count_over_time({namespace="notes-prod", app="notes-api"} \| json \| __error__="" [1m]))` |
| 7 | Edge: 5xx at Traefik for prod | `{namespace="traefik"} \| json \| RequestHost="prod.notes.localtest.me" \| DownstreamStatus >= 500` |
| 8 | Top paths at the edge (15 min) | `topk(5, sum by (RequestPath) (count_over_time({namespace="traefik"} \| json [15m])))` |
| 9 | Postgres complaints | `{app="db"} \|~ "(?i)error\|fatal"` |

> 💡 In Grafana the `|` must not be escaped. The `\|` above is only for this Markdown table.
> Grafana-তে `\|` নয়, শুধু `|` লিখুন।

**English:** Query performance rule: start with the **most selective labels** `{namespace=…, app=…}`, then line filters (`|=`, cheap), then parsers (`| json`, more expensive).
**বাংলা:** আগে সবচেয়ে নির্দিষ্ট লেবেল, তারপর লাইন ফিল্টার (সস্তা), তারপর পার্সার।

### Step 6: Debug the Day 103 outage with logs | ধাপ ৬: লগ দিয়ে আউটেজ ডিবাগ

Repeat the Day 103 "bad change" (db replicas 0 in dev, via Git), then: | Day 103-এর খারাপ পরিবর্তন আবার করুন:
```logql
{namespace="notes-dev", app="notes-api"} | json | endpoint="/health"
```
Set `LOG_LEVEL=debug` in the dev overlay's `configMapGenerator` (via Git) to see health-check lines. What does the api log say about the DB? Revert both commits afterwards. | DB সম্পর্কে api লগ কী বলে? পরে revert করুন।

### Commit | কমিট

```bash
cd ~/notes-stack && git add platform && git commit -m "obs: loki + alloy"
```

---

## ✅ Exercises | অনুশীলন

1. Add a **log-based alert**: configure the Loki ruler (or a Grafana-managed alert) to fire when `count_over_time({app="notes-api",level="error"}[5m]) > 10`. | লগ-ভিত্তিক অ্যালার্ট।
2. Make Alloy **drop** debug lines from `notes-prod` before they reach Loki (`stage.drop`). Why save cost at the collector? | collector-এ ড্রপ।
3. Add a Grafana dashboard panel "Recent errors" (Logs visualization) to the **Notes API** dashboard. | "Recent errors" প্যানেল।
4. Estimate log volume: lines/s × avg bytes × 86,400 × retention days. What does that cost on CloudWatch Logs at today's price per GB? | লগের খরচ হিসাব।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do logs flow from a container to a central system in Kubernetes? | লগ কীভাবে প্রবাহিত হয়?
2. Loki vs Elasticsearch: indexing trade-offs? | তুলনা?
3. Why structured logs? What fields are mandatory? | কেন কাঠামোবদ্ধ লগ?
4. Why must request IDs (or user IDs) not be Loki labels? | কেন লেবেল নয়?
5. How do you keep secrets and personal data out of logs? | গোপন তথ্য কীভাবে বাদ রাখবেন?

## 📚 Resources | রিসোর্স

- [Kubernetes logging architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Grafana Loki docs](https://grafana.com/docs/loki/latest/) · [LogQL](https://grafana.com/docs/loki/latest/query/)
- [Grafana Alloy](https://grafana.com/docs/alloy/latest/)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

[⬅️ Day 103](day-103-grafana-alertmanager.md) | [🏠 Home](../README.md) | [Day 105 ➡️](day-105-tracing-opentelemetry.md)
