# Day 103: Grafana Dashboards & Alertmanager | দিন ১০৩: Grafana ড্যাশবোর্ড ও Alertmanager

> 🔴 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 102](day-102-prometheus.md) | [🏠 Home](../README.md) | [Day 104 ➡️](day-104-logging-loki.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Build useful dashboards, and keep them **as code** in Git | কোড হিসেবে ড্যাশবোর্ড
- Write good alert rules (symptoms, `for:`, severity, runbook links) | ভালো অ্যালার্ট রুল
- Route, group, silence and inhibit alerts with Alertmanager | Alertmanager রাউটিং
- Generate steady synthetic traffic for the rest of the month | স্থির কৃত্রিম ট্রাফিক
- Run a full alert → notification → resolve cycle | সম্পূর্ণ অ্যালার্ট চক্র

---

## 📊 1. Dashboards That Help | কাজের ড্যাশবোর্ড

| Do ✅ | Don't ❌ |
|-------|---------|
| One dashboard per **service**, top-down: health → RED → resources | 40 panels nobody understands |
| Variables (`$namespace`) instead of copies per environment | A copy per environment |
| Units set (s, %, req/s), sensible thresholds | Raw numbers without units |
| Annotations for **deploys** (Argo CD events) | Guessing "what changed?" |
| Stored in **Git** (JSON in a ConfigMap), reviewed in PRs | Hand-edited, lost when Grafana restarts |

**English:** kube-prometheus-stack ships ~25 dashboards (cluster, node, namespace, pod, workload) and a **sidecar** that loads any ConfigMap labelled `grafana_dashboard: "1"`. That's dashboards-as-code with no extra tools.
**বাংলা:** kube-prometheus-stack-এ ~২৫টি ড্যাশবোর্ড আছে, আর একটি **sidecar** `grafana_dashboard: "1"` লেবেলের যেকোনো ConfigMap লোড করে — কোনো বাড়তি টুল ছাড়াই কোড হিসেবে ড্যাশবোর্ড।

## 🔔 2. Alerting Pipeline | অ্যালার্টিং পাইপলাইন

```mermaid
flowchart LR
    R["📜 PrometheusRule<br/>expr + for: 5m"] --> P["📈 Prometheus<br/>pending → firing"]
    P --> AM["🔔 Alertmanager"]
    AM --> GR["group_by: alertname, namespace<br/>(1 message, not 50)"]
    GR --> RT{"route by labels"}
    RT -- "severity=critical" --> PG["📟 on-call pager"]
    RT -- "severity=warning" --> SL["💬 Slack/webhook"]
    RT -- "Watchdog" --> NULL["🕳️ null (heartbeat)"]
    S["🤫 Silences<br/>(maintenance)"] -.-> AM
    I["🚫 Inhibit<br/>(NodeDown hides PodDown)"] -.-> AM
```

| Good alert has (EN) | ভালো অ্যালার্টে থাকে (বাংলা) |
|---------------------|------------------------------|
| A **user-visible symptom** (errors, latency, unavailability) | ব্যবহারকারী-দৃশ্যমান লক্ষণ |
| `for:` duration to ignore blips | ছোট ঝাঁকুনি উপেক্ষা |
| `severity` label that decides routing (page vs ticket) | গুরুত্বের লেবেল |
| `summary`/`description` with values, plus a **runbook_url** | রানবুক লিংক |
| Is **actionable**: if nobody needs to act, it's a dashboard, not an alert | কাজের যোগ্য |

> 💤 **Alert fatigue | অ্যালার্ট ক্লান্তি:** every page that wasn't needed trains people to ignore pages. Page only for **urgent, user-impacting, actionable** issues; everything else goes to a ticket or a channel.
> অপ্রয়োজনীয় পেজ মানুষকে পেজ উপেক্ষা করতে শেখায়।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Steady synthetic traffic | ধাপ ১: স্থির কৃত্রিম ট্রাফিক

**English:** Dashboards and SLOs need continuous traffic. This tiny generator calls both environments **through Traefik** (in-cluster `traefik.traefik` with a Host header), so it exercises the full path.
**বাংলা:** ড্যাশবোর্ড ও SLO-র জন্য চলমান ট্রাফিক লাগে — এটি **Traefik দিয়ে** দুই এনভায়রনমেন্টে কল করে।

`~/notes-stack/platform/loadgen.yaml`
```yaml
apiVersion: v1
kind: Namespace
metadata: { name: loadgen }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: loadgen, namespace: loadgen }
spec:
  replicas: 1
  selector: { matchLabels: { app: loadgen } }
  template:
    metadata: { labels: { app: loadgen } }
    spec:
      containers:
        - name: loadgen
          image: busybox:1.36
          resources:
            requests: { cpu: 10m, memory: 16Mi }
            limits: { memory: 32Mi }
          command: ["sh", "-c"]
          args:
            - |
              i=0
              while true; do
                for h in prod.notes.localtest.me dev.notes.localtest.me; do
                  wget -q -O /dev/null -T 5 --header "Host: $h" http://traefik.traefik/api/notes || true
                  wget -q -O /dev/null -T 5 --header "Host: $h" http://traefik.traefik/ || true
                done
                i=$((i+1))
                if [ $((i % 60)) -eq 0 ]; then     # a write every ~30 s | মাঝে মাঝে লেখা
                  wget -q -O /dev/null -T 5 --header "Host: dev.notes.localtest.me" \
                    --header "Content-Type: application/json" --post-data '{"text":"loadgen"}' \
                    http://traefik.traefik/api/notes || true
                fi
                sleep 0.5
              done
```
```bash
kubectl apply -f ~/notes-stack/platform/loadgen.yaml
```

### Step 2: Explore Grafana | ধাপ ২: Grafana ঘুরে দেখুন

🌐 **http://grafana.localtest.me:8080**, user `admin`, password from `kps-values.yaml`. | ব্রাউজারে খুলুন।

- *Dashboards → Kubernetes / Compute Resources / Namespace (Pods)* → namespace `notes-prod`
- *Kubernetes / Compute Resources / Node (Pods)*, *Node Exporter / Nodes*
- *Explore* → Prometheus → paste Day 102 queries, switch between *Code* and *Builder*

### Step 3: A notes dashboard as code | ধাপ ৩: কোড হিসেবে notes ড্যাশবোর্ড

**English:** Build it in the UI first (Dashboards → New), then *Export → JSON*, and save it in Git. Here's a compact starting point with the RED panels and a `namespace` variable:
**বাংলা:** প্রথমে UI-তে বানান, তারপর JSON এক্সপোর্ট করে Git-এ রাখুন। এখানে RED প্যানেল ও `namespace` ভেরিয়েবলসহ শুরু:

`~/notes-stack/platform/dashboards/notes-api.json`
```json
{
  "title": "Notes API",
  "uid": "notes-api",
  "schemaVersion": 39,
  "time": { "from": "now-1h", "to": "now" },
  "refresh": "30s",
  "templating": {
    "list": [
      {
        "name": "namespace", "type": "query", "label": "Namespace",
        "datasource": { "type": "prometheus", "uid": "prometheus" },
        "query": "label_values(http_requests_total, namespace)",
        "current": { "text": "notes-prod", "value": "notes-prod" }
      }
    ]
  },
  "panels": [
    {
      "type": "stat", "title": "Availability (1h)", "gridPos": { "x": 0, "y": 0, "w": 6, "h": 4 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "percentunit", "decimals": 3,
        "thresholds": { "mode": "absolute", "steps": [
          { "color": "red", "value": null }, { "color": "orange", "value": 0.99 }, { "color": "green", "value": 0.999 } ] } } },
      "targets": [ { "expr": "1 - (sum(increase(http_requests_total{namespace=\"$namespace\",status=~\"5..\"}[1h])) or vector(0)) / sum(increase(http_requests_total{namespace=\"$namespace\"}[1h]))" } ]
    },
    {
      "type": "timeseries", "title": "Requests/s by endpoint", "gridPos": { "x": 6, "y": 0, "w": 18, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "reqps" } },
      "targets": [ { "expr": "sum by (endpoint) (rate(http_requests_total{namespace=\"$namespace\"}[5m]))", "legendFormat": "{{endpoint}}" } ]
    },
    {
      "type": "timeseries", "title": "Error ratio (5xx)", "gridPos": { "x": 0, "y": 8, "w": 12, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "percentunit" } },
      "targets": [ { "expr": "(sum(rate(http_requests_total{namespace=\"$namespace\",status=~\"5..\"}[5m])) or vector(0)) / sum(rate(http_requests_total{namespace=\"$namespace\"}[5m]))", "legendFormat": "5xx ratio" } ]
    },
    {
      "type": "timeseries", "title": "Latency p50 / p95 / p99", "gridPos": { "x": 12, "y": 8, "w": 12, "h": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "s" } },
      "targets": [
        { "expr": "histogram_quantile(0.50, sum by (le) (rate(http_request_duration_seconds_bucket{namespace=\"$namespace\"}[5m])))", "legendFormat": "p50" },
        { "expr": "histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{namespace=\"$namespace\"}[5m])))", "legendFormat": "p95" },
        { "expr": "histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{namespace=\"$namespace\"}[5m])))", "legendFormat": "p99" }
      ]
    },
    {
      "type": "timeseries", "title": "Cache hit ratio", "gridPos": { "x": 0, "y": 16, "w": 8, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "percentunit", "min": 0, "max": 1 } },
      "targets": [ { "expr": "sum(rate(notes_cache_requests_total{namespace=\"$namespace\",result=\"hit\"}[5m])) / sum(rate(notes_cache_requests_total{namespace=\"$namespace\"}[5m]))", "legendFormat": "hit ratio" } ]
    },
    {
      "type": "timeseries", "title": "Pods: CPU (cores)", "gridPos": { "x": 8, "y": 16, "w": 8, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [ { "expr": "sum by (pod) (rate(container_cpu_usage_seconds_total{namespace=\"$namespace\",container=\"api\"}[5m]))", "legendFormat": "{{pod}}" } ]
    },
    {
      "type": "timeseries", "title": "Pods: memory", "gridPos": { "x": 16, "y": 16, "w": 8, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "bytes" } },
      "targets": [ { "expr": "sum by (pod) (container_memory_working_set_bytes{namespace=\"$namespace\",container=\"api\"})", "legendFormat": "{{pod}}" } ]
    }
  ]
}
```

Wrap it in a ConfigMap inside the GitOps platform folder from Day 102 | Day 102-এর প্ল্যাটফর্ম ফোল্ডারে ConfigMap হিসেবে রাখুন:
```bash
cd ~/notes-stack/platform/dashboards
kubectl -n monitoring create configmap dashboard-notes-api --from-file=notes-api.json \
  --dry-run=client -o yaml | kubectl label --local -f - grafana_dashboard=1 -o yaml \
  > ~/notes-gitops/platform/monitoring/dashboard-notes-api.yaml
cd ~/notes-gitops && git add platform && git commit -m "obs: notes api dashboard" && git push
# Argo CD syncs → Grafana → Dashboards → "Notes API" within ~1 min ✅ (switch $namespace to notes-dev too)
```

> 📌 `"uid": "prometheus"` is the default Prometheus datasource UID in kube-prometheus-stack. If your panels say "datasource not found", check *Connections → Data sources → Prometheus* for its UID.
> ডিফল্ট datasource UID `prometheus`।

### Step 4: Alert rules (GitOps) | ধাপ ৪: অ্যালার্ট রুল

`notes-gitops/platform/monitoring/notes-alerts.yaml`
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: notes-alerts
  namespace: monitoring
spec:
  groups:
    - name: notes.api.alerts
      rules:
        - alert: NotesApiNoReadyPods
          expr: kube_deployment_status_replicas_available{namespace=~"notes-.*",deployment="api"} == 0
          for: 1m
          labels: { severity: critical }
          annotations:
            summary: "notes api has no ready pods in {{ $labels.namespace }}"
            description: "All api pods are unready, so users get 502/503. Check /health (DB?) and recent deploys."
            runbook_url: "https://github.com/your-github-user/notes-gitops/blob/main/docs/runbooks.md#notesapinoreadypods"
        - alert: NotesApiHighErrorRate
          expr: namespace:http_errors:ratio_rate5m > 0.05
          for: 5m
          labels: { severity: warning }
          annotations:
            summary: "notes api 5xx ratio {{ $value | humanizePercentage }} in {{ $labels.namespace }}"
            runbook_url: "https://github.com/your-github-user/notes-gitops/blob/main/docs/runbooks.md#notesapihigherrorrate"
        - alert: NotesApiSlow
          expr: namespace_endpoint:http_latency_seconds:p95_5m{endpoint="/api/notes"} > 0.5
          for: 10m
          labels: { severity: warning }
          annotations:
            summary: "p95 latency of {{ $labels.endpoint }} is {{ $value | humanizeDuration }} in {{ $labels.namespace }}"
        - alert: NotesBackupMissing
          expr: time() - kube_cronjob_status_last_successful_time{namespace=~"notes-.*",cronjob="db-backup"} > 26 * 3600
          for: 15m
          labels: { severity: warning }
          annotations:
            summary: "No successful db backup for >26h in {{ $labels.namespace }}"
```
```bash
cd ~/notes-gitops && git add platform && git commit -m "obs: notes alert rules" && git push
```
🌐 **prometheus.localtest.me:8080 → Alerts** shows the rules (inactive ✅). Default kps rules (KubePodCrashLooping, KubeDeploymentReplicasMismatch, NodeFilesystemSpaceFillingUp, …) are there too.

### Step 5: Alertmanager routing + a webhook receiver | ধাপ ৫: Alertmanager রাউটিং

A tiny receiver that prints whatever Alertmanager sends | Alertmanager যা পাঠায় তা প্রিন্ট করে:

`~/notes-stack/platform/alert-sink.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: alert-sink, namespace: monitoring }
spec:
  selector: { matchLabels: { app: alert-sink } }
  template:
    metadata: { labels: { app: alert-sink } }
    spec:
      containers:
        - name: sink
          image: python:3.12-alpine
          command: ["python", "-u", "-c"]
          args:
            - |
              import http.server, json
              class H(http.server.BaseHTTPRequestHandler):
                  def do_POST(self):
                      body = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
                      for a in body["alerts"]:
                          print(f'{a["status"].upper():8} {a["labels"].get("severity","-"):8} '
                                f'{a["labels"]["alertname"]} ns={a["labels"].get("namespace","-")} '
                                f'| {a["annotations"].get("summary","")}')
                      self.send_response(200); self.end_headers()
                  def log_message(self, *args): pass
              http.server.HTTPServer(("", 8080), H).serve_forever()
          ports: [{ containerPort: 8080 }]
          resources: { requests: { cpu: 5m, memory: 32Mi }, limits: { memory: 64Mi } }
---
apiVersion: v1
kind: Service
metadata: { name: alert-sink, namespace: monitoring }
spec:
  selector: { app: alert-sink }
  ports: [{ port: 8080 }]
```

Add to `kps-values.yaml` under `alertmanager:` | `alertmanager:`-এর নিচে যোগ করুন:
```yaml
  config:
    route:
      receiver: sink
      group_by: [alertname, namespace]
      group_wait: 30s          # wait to batch related alerts | একসাথে পাঠাতে অপেক্ষা
      group_interval: 5m
      repeat_interval: 4h
      routes:
        - receiver: "null"
          matchers: ['alertname = "Watchdog"']       # always-firing heartbeat
        - receiver: "null"
          matchers: ['alertname = "InfoInhibitor"']
        - receiver: sink
          matchers: ['severity = "critical"']
          group_wait: 10s
    inhibit_rules:
      - source_matchers: ['severity = "critical"']
        target_matchers: ['severity = "warning"']
        equal: [namespace, alertname]
    receivers:
      - name: "null"
      - name: sink
        webhook_configs:
          - url: http://alert-sink.monitoring:8080/
            send_resolved: true
        # Real life | বাস্তবে:
        # slack_configs:
        #   - api_url_file: /etc/alertmanager/secrets/slack/url
        #     channel: "#notes-alerts"
        #     send_resolved: true
```
```bash
kubectl apply -f ~/notes-stack/platform/alert-sink.yaml
helm upgrade kps prometheus-community/kube-prometheus-stack -n monitoring -f ~/notes-stack/platform/kps-values.yaml
kubectl -n monitoring logs deploy/alert-sink -f &        # keep watching | দেখতে থাকুন
```

### Step 6: Cause an incident! | ধাপ ৬: একটি ঘটনা ঘটান!

**English:** A `kubectl scale` would be undone by Argo CD self-heal within seconds (and so would pausing auto-sync, because the root app-of-apps self-heals the `notes-dev` Application too). So break it **the way real outages happen**: a bad change merged to Git.
**বাংলা:** `kubectl scale` Argo CD সাথে সাথে ফিরিয়ে দেবে — তাই **বাস্তবের মতো** ভাঙুন: Git-এ একটি খারাপ পরিবর্তন।

```bash
cd ~/notes-gitops
cat >> apps/notes/overlays/dev/kustomization.yaml <<'EOF'
replicas:
  - name: db
    count: 0          # 💥 "oops" | ভুল পরিবর্তন
EOF
git commit -am "dev: scale db (bad change, test)" && git push && argocd app sync notes-dev
# ~30-60 s: api readiness fails (/health → 503) → no ready pods
# ~1 min:   NotesApiNoReadyPods → pending → FIRING  (watch prometheus.localtest.me:8080/alerts)
# sink log: FIRING   critical NotesApiNoReadyPods ns=notes-dev | notes api has no ready pods in notes-dev
```

🌐 **alertmanager.localtest.me:8080**: see the grouped alert. Click **Silence** to try silencing it for 1 h (then expire it). | সাইলেন্স চেষ্টা করুন।

Recover the GitOps way, with a revert | GitOps উপায়ে revert দিয়ে পুনরুদ্ধার:
```bash
git revert --no-edit HEAD && git push && argocd app sync notes-dev
# db-0 starts → api ready → sink log: RESOLVED critical NotesApiNoReadyPods … ✅
```

> 📝 If your dev overlay already has a `replicas:` list (Day 098 exercise), add the `db` entry to it instead of appending a second `replicas:` key.
> dev overlay-এ আগে থেকে `replicas:` থাকলে সেখানেই যোগ করুন।

> 🎯 Look at the **Notes API** dashboard for `notes-dev` during the outage. What did each panel show? This exact flow (alert → dashboard → cause → fix → resolved) is what Day 112 turns into an incident process.
> আউটেজের সময় ড্যাশবোর্ড দেখুন — Day 112-এ এটিই ইনসিডেন্ট প্রক্রিয়া হবে।

### Commit | কমিট

```bash
cd ~/notes-stack && git add platform && git commit -m "obs: loadgen, notes dashboard, alertmanager routing, alert sink"
```

---

## ✅ Exercises | অনুশীলন

1. Add an **annotation** query to the dashboard that marks restarts of api pods (`changes(kube_pod_container_status_restarts_total[1m]) > 0`). | রিস্টার্টের annotation।
2. Write `docs/runbooks.md` in `notes-gitops` with a section per alert: meaning, impact, first 3 checks, how to mitigate. | রানবুক লিখুন।
3. Send `severity=critical` to a real Slack (or Discord/Teams) webhook, keeping the URL in a Kubernetes Secret mounted via `alertmanager.alertmanagerSpec.secrets`. | আসল চ্যানেলে পাঠান।
4. Use `amtool` (in the Alertmanager pod) to list alerts and create a silence from the CLI. | amtool ব্যবহার।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What makes a good alert? How do you avoid alert fatigue? | ভালো অ্যালার্ট কী?
2. What does `for:` do in an alert rule? | `for:` কী করে?
3. Grouping vs inhibition vs silencing in Alertmanager? | পার্থক্য?
4. How do you manage Grafana dashboards in a team? | টিমে ড্যাশবোর্ড ব্যবস্থাপনা?
5. Why have a "Watchdog" alert that always fires? | Watchdog কেন?

## 📚 Resources | রিসোর্স

- [Grafana dashboards best practices](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/best-practices/)
- [Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/)
- [Rob Ewaschuk: My Philosophy on Alerting](https://docs.google.com/document/d/199PqyG3UsyXlwieHaqbGiWVa8eMWi8zzAn0YfcApr8Q/)
- [Awesome Prometheus alerts](https://samber.github.io/awesome-prometheus-alerts/)

---

[⬅️ Day 102](day-102-prometheus.md) | [🏠 Home](../README.md) | [Day 104 ➡️](day-104-logging-loki.md)
