# Day 105: Distributed Tracing (OpenTelemetry, Jaeger) | দিন ১০৫: ডিস্ট্রিবিউটেড ট্রেসিং

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 104](day-104-logging-loki.md) | [🏠 Home](../README.md) | [Day 106 ➡️](day-106-devsecops-shift-left.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand traces, spans, context propagation and sampling | ট্রেস, স্প্যান, কনটেক্সট প্রপাগেশন ও স্যাম্পলিং
- Instrument the api with the OpenTelemetry SDK (Flask, psycopg, Redis) | OpenTelemetry SDK দিয়ে ইনস্ট্রুমেন্ট
- Run an **OpenTelemetry Collector** and **Grafana Tempo** | OTel Collector ও Tempo চালানো
- Jump between **traces ↔ logs** with a shared `trace_id` | ট্রেস ↔ লগ লাফ
- Know Jaeger, and when to use head vs tail sampling | Jaeger, head বনাম tail স্যাম্পলিং

---

## 🧵 1. Traces & Spans | ট্রেস ও স্প্যান

**English:** A **trace** is the full journey of **one request**. It's a tree of **spans**; each span is one operation with a start, duration, attributes and status. Spans across services share a **trace ID**, carried in the W3C **`traceparent`** HTTP header (*context propagation*).
**বাংলা:** **ট্রেস** হলো **একটি রিকোয়েস্টের** পুরো যাত্রা — **স্প্যানের** একটি গাছ; প্রতিটি স্প্যান একটি অপারেশন (শুরু, সময়কাল, অ্যাট্রিবিউট)। সার্ভিস জুড়ে স্প্যানগুলো একটি **trace ID** শেয়ার করে, যা `traceparent` হেডারে যায়।

```text
trace 4bf92f3577b34da6a3ce929d0e0e4736                               total 182 ms
├─ GET /api/notes                         notes-api   ████████████████████ 182 ms
│  ├─ redis GET notes:all                 notes-api   █ 2 ms   (miss)
│  ├─ SELECT id, text FROM notes          notes-api   ███████████████ 151 ms  ⚠️
│  └─ redis SET notes:all                 notes-api   █ 3 ms
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ver  trace-id (16 bytes)              parent span-id     sampled
```

```mermaid
flowchart LR
    subgraph API["notes-api pod"]
        SDK["OTel SDK<br/>auto-instrumentation:<br/>Flask · psycopg · redis"]
    end
    SDK -- "OTLP/HTTP :4318" --> COL["🧲 OTel Collector<br/>batch · memory_limiter ·<br/>(tail sampling, redaction)"]
    COL -- "OTLP/gRPC :4317" --> TEMPO[("🧵 Tempo<br/>trace storage")]
    TEMPO --> G["📊 Grafana"]
    G <-- "trace_id" --> LOKI[("📜 Loki")]
```

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| **Span attributes** | Key/values: `http.route`, `db.statement`, `user.tier` | স্প্যানের তথ্য |
| **Instrumentation** | Auto (libraries patched) or manual (`tracer.start_as_current_span`) | স্বয়ংক্রিয় বা হাতে |
| **OTLP** | OpenTelemetry protocol (gRPC 4317 / HTTP 4318) | OTel প্রোটোকল |
| **Collector** | Vendor-neutral pipeline: receive → process → export | ভেন্ডর-নিরপেক্ষ পাইপলাইন |
| **Head sampling** | Decide at the start (keep 10%), cheap | শুরুতেই সিদ্ধান্ত |
| **Tail sampling** | Decide after the trace ends: keep **all errors and slow ones**, 5% of the rest | শেষে সিদ্ধান্ত: ত্রুটি/ধীর সব রাখা |

**Backends | ব্যাকএন্ড:** **Jaeger** (CNCF; v2 is built on the OTel Collector), **Grafana Tempo** (object storage, cheap), Zipkin, AWS X-Ray, Datadog, Honeycomb… With OpenTelemetry you can switch without touching app code.

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Tempo | ধাপ ১: Tempo

`~/notes-stack/platform/tempo-values.yaml`
```yaml
tempo:
  retention: 72h
  receivers:
    otlp:
      protocols:
        grpc: { endpoint: "0.0.0.0:4317" }
        http: { endpoint: "0.0.0.0:4318" }
persistence:
  enabled: true
  size: 5Gi
```
```bash
helm install tempo grafana/tempo -n monitoring -f ~/notes-stack/platform/tempo-values.yaml
kubectl -n monitoring get svc tempo          # 3200 (query), 4317, 4318 ✅
```

### Step 2: OpenTelemetry Collector | ধাপ ২: OTel Collector

`~/notes-stack/platform/otel-collector-values.yaml`
```yaml
mode: deployment
fullnameOverride: otel-collector
image:
  repository: otel/opentelemetry-collector-contrib     # contrib = extra processors (tail_sampling…)
config:
  exporters:
    otlp/tempo:
      endpoint: tempo.monitoring:4317
      tls: { insecure: true }                           # in-cluster lab | ক্লাস্টারের ভেতরে ল্যাব
  service:
    pipelines:
      traces:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [otlp/tempo]
resources:
  requests: { cpu: 50m, memory: 128Mi }
  limits: { memory: 512Mi }
```
```bash
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts && helm repo update
helm install otel-collector open-telemetry/opentelemetry-collector -n monitoring \
  -f ~/notes-stack/platform/otel-collector-values.yaml
kubectl -n monitoring get svc otel-collector   # 4317, 4318 ✅
```

### Step 3: Instrument the api | ধাপ ৩: api ইনস্ট্রুমেন্ট

```bash
cd ~/notes-stack/api && source .venv/bin/activate
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-http \
  opentelemetry-instrumentation-flask opentelemetry-instrumentation-psycopg opentelemetry-instrumentation-redis
pip freeze > requirements.txt
```

Add to `api/app.py`, **right after** `app = Flask(__name__)` | `app = Flask(...)`-এর **ঠিক পরে**:
```python
from opentelemetry import trace                                                       # 🆕
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.flask import FlaskInstrumentor
from opentelemetry.instrumentation.psycopg import PsycopgInstrumentor
from opentelemetry.instrumentation.redis import RedisInstrumentor

# Enabled only when an endpoint is configured → local dev & unit tests unaffected
# endpoint থাকলেই চালু → লোকাল ও টেস্টে প্রভাব নেই
if os.getenv("OTEL_EXPORTER_OTLP_ENDPOINT"):
    provider = TracerProvider(resource=Resource.create({          # also reads OTEL_SERVICE_NAME,
        "service.version": os.getenv("APP_VERSION", "dev"),        # OTEL_RESOURCE_ATTRIBUTES
    }))
    provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))   # endpoint from env
    trace.set_tracer_provider(provider)
    FlaskInstrumentor().instrument_app(app, excluded_urls="health,metrics")
    PsycopgInstrumentor().instrument()
    RedisInstrumentor().instrument()

tracer = trace.get_tracer("notes")
```

Put `trace_id` into every log line: extend `JsonFormatter.format()` from Day 104 | প্রতিটি লগে trace_id:
```python
        ctx = trace.get_current_span().get_span_context()                # 🆕
        if ctx.is_valid:
            entry["trace_id"] = format(ctx.trace_id, "032x")
            entry["span_id"] = format(ctx.span_id, "016x")
```

A **manual span** with a business attribute, in `add_note()` | `add_note()`-এ হাতে একটি স্প্যান:
```python
    with tracer.start_as_current_span("validate_note") as span:          # 🆕
        error = validate_note(data)
        span.set_attribute("note.length", len(data.get("text", "")))
```

```bash
cd ~/notes-stack && git add api && git commit -m "feat(api): opentelemetry tracing, trace ids in logs" && git push
```

### Step 4: Configure & allow it (GitOps) | ধাপ ৪: কনফিগ ও অনুমতি

`apps/notes/base/kustomization.yaml`: add to the `notes-config` literals | literal যোগ করুন:
```yaml
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector.monitoring:4318
      - OTEL_SERVICE_NAME=notes-api
      - OTEL_TRACES_SAMPLER=parentbased_traceidratio
      - OTEL_TRACES_SAMPLER_ARG=1.0          # dev: keep everything | সব রাখুন
```
`overlays/prod/kustomization.yaml` merge | prod-এ:
```yaml
      - OTEL_TRACES_SAMPLER_ARG=0.2          # prod: 20% head sampling | ২০%
      - OTEL_RESOURCE_ATTRIBUTES=deployment.environment=prod
```
(and `deployment.environment=dev` in the dev overlay | dev-এ `dev`)

Default-deny egress blocks OTLP. Append to `base/netpol-observability.yaml` | egress অনুমতি যোগ করুন:
```yaml
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-otlp-egress
spec:
  podSelector:
    matchLabels: { app: notes-api }
  policyTypes: ["Egress"]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: monitoring }
          podSelector:
            matchLabels: { app.kubernetes.io/name: opentelemetry-collector }
      ports:
        - { protocol: TCP, port: 4318 }
```
```bash
cd ~/notes-gitops && git add . && git commit -m "obs: otel config + otlp egress policy" && git push
```

### Step 5: Datasources with trace ↔ log links | ধাপ ৫: ট্রেস ↔ লগ লিংক

Replace `platform/monitoring/datasources-extra.yaml` | ফাইলটি বদলান:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources-extra
  namespace: monitoring
  labels: { grafana_datasource: "1" }
data:
  datasources.yaml: |
    apiVersion: 1
    datasources:
      - name: Loki
        type: loki
        uid: loki
        access: proxy
        url: http://loki.monitoring:3100
        jsonData:
          derivedFields:                         # log line → "View trace" button | লগ → ট্রেস
            - name: trace_id
              matcherRegex: '"trace_id":\s*"(\w+)"'
              datasourceUid: tempo
              url: "$${__value.raw}"              # $$ escapes $ in provisioning files
      - name: Tempo
        type: tempo
        uid: tempo
        access: proxy
        url: http://tempo.monitoring:3200
        jsonData:
          tracesToLogsV2:                        # span → "Logs for this span" | ট্রেস → লগ
            datasourceUid: loki
            spanStartTimeShift: "-5m"
            spanEndTimeShift: "5m"
            customQuery: true
            query: '{namespace=~"notes-.*"} |= "$${__trace.traceId}"'
```
```bash
cd ~/notes-gitops && git add platform && git commit -m "obs: tempo datasource with trace-log correlation" && git push
kubectl -n monitoring rollout restart deploy/kps-grafana     # reload datasources if needed
```

### Step 6: Follow a request | ধাপ ৬: একটি রিকোয়েস্ট অনুসরণ

```bash
curl -s -X POST http://dev.notes.localtest.me:8080/api/notes -H 'Content-Type: application/json' -d '{"text":"trace me"}' -D - | grep -i x-request-id
for i in $(seq 5); do curl -s -o /dev/null http://dev.notes.localtest.me:8080/api/notes; done
```

1. **Grafana → Explore → Tempo → Search**: service `notes-api`. Open a `POST /api/notes` trace and look at the spans: `validate_note`, `INSERT`, redis `DEL`. | ট্রেস খুলে স্প্যান দেখুন।
2. Click a span → **Logs for this span** → jumps to Loki filtered by its `trace_id`. | স্প্যান থেকে লগে।
3. In **Explore → Loki**, run `{app="notes-api"} | json | request_id="<your id>"`, expand the line, and click **trace_id → View trace**. | লগ থেকে ট্রেসে।
4. TraceQL: `{ resource.service.name = "notes-api" && duration > 100ms }`, then `{ span.db.system = "postgresql" } | avg(duration) > 20ms`. | TraceQL দিয়ে ধীর ট্রেস খুঁজুন।

> 🎯 **The payoff | ফলাফল:** alert (metrics, Day 103) → dashboard spike → **exemplar/trace** shows the slow SQL span → **logs** for that trace show the error. That's the full observability loop from Day 101.
> মেট্রিক → ট্রেস → লগ: Day 101-এর সম্পূর্ণ চক্র।

### Commit | কমিট

```bash
cd ~/notes-stack && git add platform && git commit -m "obs: tempo + otel collector"
```

---

## ✅ Exercises | অনুশীলন

1. Enable **Traefik tracing** (`tracing.otlp.http.endpoint` in its values → the Collector) so traces start at the edge. Does nginx pass the `traceparent` header through to the api? | Traefik থেকে ট্রেস শুরু।
2. Add the `tail_sampling` processor to the Collector: keep 100% of traces with errors or > 500 ms, and 10% of the rest. Set the prod SDK sampler to `always_on`. | tail sampling।
3. Add a `redaction`/`attributes` processor that removes `db.statement` values containing `password`. | সংবেদনশীল তথ্য মুছুন।
4. Enable Tempo's **metrics generator** (span metrics + service graph) and view the service map in Grafana. | সার্ভিস ম্যাপ।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Trace vs span? How is context propagated between services? | ট্রেস বনাম স্প্যান?
2. Why use an OpenTelemetry Collector instead of exporting directly? | Collector কেন?
3. Head vs tail sampling: trade-offs? | head বনাম tail?
4. How do you correlate logs and traces? | লগ ও ট্রেস কীভাবে যুক্ত করবেন?
5. When would tracing find a problem that metrics and logs miss? | কখন ট্রেসিং কাজে আসে?

## 📚 Resources | রিসোর্স

- [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [Grafana Tempo](https://grafana.com/docs/tempo/latest/) · [TraceQL](https://grafana.com/docs/tempo/latest/traceql/)
- [Jaeger](https://www.jaegertracing.io/) · [W3C Trace Context](https://www.w3.org/TR/trace-context/)

---

[⬅️ Day 104](day-104-logging-loki.md) | [🏠 Home](../README.md) | [Day 106 ➡️](day-106-devsecops-shift-left.md)
