# Day 095: Helm | দিন ৯৫: Helm

> 🟠 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 094](day-094-network-policies.md) | [🏠 Home](../README.md) | [Day 096 ➡️](day-096-kustomize.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand charts, releases, values and repositories (incl. OCI) | চার্ট, রিলিজ, ভ্যালু ও রিপোজিটরি
- Install, upgrade, roll back and inspect third-party charts | থার্ড-পার্টি চার্ট ব্যবহার
- Write your own chart for the notes app tier | নিজস্ব চার্ট লেখা
- Use helpers, conditionals, checksums and hooks; lint and test | হেল্পার, শর্ত, checksum ও hook
- Publish a chart to GHCR as an OCI artifact | GHCR-এ OCI চার্ট প্রকাশ

---

## ⎈ 1. What is Helm? | Helm কী?

**English:** You now have ~12 YAML files for one app. For dev, staging and prod you'd copy them three times and edit image tags, replica counts and hostnames by hand. **Helm** is Kubernetes' **package manager**: a **chart** is a folder of **templated** manifests plus default **values**. Installing it creates a versioned **release** you can upgrade and roll back.
**বাংলা:** এখন একটি অ্যাপের জন্য ~১২টি YAML ফাইল। **Helm** হলো Kubernetes-এর **প্যাকেজ ম্যানেজার** — **চার্ট** মানে **টেমপ্লেটেড** ম্যানিফেস্ট + ডিফল্ট **values**। ইনস্টল করলে একটি ভার্সনযুক্ত **release** তৈরি হয়, যা আপগ্রেড ও রোলব্যাক করা যায়।

```mermaid
flowchart LR
    CH["📦 Chart notes 0.1.0<br/>templates/*.yaml + values.yaml"] --> R["⚙️ helm upgrade --install<br/>-f values-prod.yaml --set image.tag=1.5.0"]
    V["📝 values overrides"] --> R
    R --> M["📄 rendered manifests"] --> K["☸️ cluster"]
    R --> H["🗂️ release 'notes' revision 3<br/>(stored as a Secret in the namespace)"]
```

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| **Chart** | Package: templates + `values.yaml` + `Chart.yaml` | প্যাকেজ |
| **Values** | Inputs: defaults overridden by `-f file` / `--set` | ইনপুট |
| **Release** | An installed instance of a chart (name + namespace) | ইনস্টলকৃত চার্ট |
| **Revision** | Each upgrade/rollback creates one | প্রতিটি আপগ্রেডে একটি |
| **Repository** | HTTP index or **OCI registry** (GHCR, ECR, Docker Hub) | চার্টের ভাণ্ডার |

---

## 🛠️ Hands-on Lab 1: Use Charts | হাতে-কলমে ১: চার্ট ব্যবহার

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm repo update
helm search repo podinfo
helm show values podinfo/podinfo | head -40      # what can I configure? | কী কনফিগার করা যায়?

kubectl create namespace helm-demo
helm install demo podinfo/podinfo -n helm-demo \
  --set replicaCount=2 --set ui.message="Hello from Helm"
helm list -n helm-demo
helm get values demo -n helm-demo          # your overrides | আপনার পরিবর্তন
helm get manifest demo -n helm-demo | head -30

# Upgrade, history, rollback | আপগ্রেড, ইতিহাস, রোলব্যাক
helm upgrade demo podinfo/podinfo -n helm-demo --reuse-values --set replicaCount=3
helm history demo -n helm-demo
helm rollback demo 1 -n helm-demo
helm history demo -n helm-demo             # revision 3 = rollback to 1 | রোলব্যাক নতুন রিভিশন

# Render locally without installing (great for review/GitOps) | ইনস্টল ছাড়া রেন্ডার
helm template demo podinfo/podinfo --set replicaCount=5 | grep -A2 "kind: Deployment"
helm uninstall demo -n helm-demo && kubectl delete namespace helm-demo
```

> 💡 You've already used Helm: **Sealed Secrets** (Day 086) and **Traefik** (Day 088). Platform components are almost always installed from their official charts.
> Sealed Secrets ও Traefik-এ আগেই Helm ব্যবহার করেছেন।

> ⚠️ **Third-party charts run in your cluster with the permissions they create.** Pin chart versions (`--version`), review `helm template` output, and prefer official/vendor charts. Some popular community chart catalogues have changed licensing or image availability over the years.
> থার্ড-পার্টি চার্টের ভার্সন পিন করুন ও রেন্ডার করা আউটপুট দেখুন।

## 🛠️ Hands-on Lab 2: Write the `notes` Chart | হাতে-কলমে ২: `notes` চার্ট লেখা

**English:** We'll chart the **app tier** (api, web, config, ingress, HPA). Postgres/Redis stay as separate manifests, as data services usually live in their own lifecycle (or come from an operator or managed service).
**বাংলা:** **অ্যাপ স্তরের** (api, web, config, ingress, HPA) চার্ট বানাব; Postgres/Redis আলাদা থাকবে।

```bash
cd ~/notes-stack && mkdir -p charts && cd charts
helm create notes && cd notes
rm -rf templates/* charts && mkdir templates
```

### `Chart.yaml`
```yaml
apiVersion: v2
name: notes
description: Notes app tier (api + web) | নোটস অ্যাপ স্তর
type: application
version: 0.1.0          # chart version (bump when the chart changes) | চার্টের ভার্সন
appVersion: "1.5.0"     # default image tag (metadata-action drops the "v") | ডিফল্ট ট্যাগ
```

### `values.yaml`
```yaml
image:
  registry: ghcr.io/your-github-user     # or "" for kind-loaded images
  tag: ""                                # defaults to .Chart.AppVersion
  pullPolicy: IfNotPresent

api:
  replicas: 2
  resources:
    requests: { cpu: 100m, memory: 128Mi }
    limits: { memory: 256Mi }
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 8
    cpu: 60

web:
  replicas: 2
  resources:
    requests: { cpu: 20m, memory: 32Mi }
    limits: { memory: 64Mi }

config:
  logLevel: info
  redisUrl: redis://cache:6379/0

database:
  existingSecret: notes-db              # created by Sealed Secrets (Day 086)
  urlKey: DATABASE_URL

ingress:
  enabled: true
  className: traefik
  host: notes.localtest.me
  tlsSecret: ""                         # e.g. localtest-tls
```

### `templates/_helpers.tpl`
```yaml
{{/* Common labels | সাধারণ লেবেল */}}
{{- define "notes.labels" -}}
app.kubernetes.io/name: notes
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ include "notes.tag" . | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version }}
{{- end }}

{{- define "notes.tag" -}}
{{- .Values.image.tag | default .Chart.AppVersion -}}
{{- end }}

{{/* Image reference: registry/notes-<component>:tag */}}
{{- define "notes.image" -}}
{{- $reg := .root.Values.image.registry -}}
{{- if $reg -}}{{ $reg }}/{{- end -}}notes-{{ .component }}:{{ include "notes.tag" .root }}
{{- end }}
```

### `templates/configmap.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-config
  labels: {{- include "notes.labels" . | nindent 4 }}
data:
  LOG_LEVEL: {{ .Values.config.logLevel | quote }}
  REDIS_URL: {{ .Values.config.redisUrl | quote }}
  APP_VERSION: {{ include "notes.tag" . | quote }}
```

### `templates/api.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels: {{- include "notes.labels" . | nindent 4 }}
spec:
  {{- if not .Values.api.autoscaling.enabled }}
  replicas: {{ .Values.api.replicas }}
  {{- end }}
  selector:
    matchLabels: { app: notes-api }
  template:
    metadata:
      labels:
        app: notes-api
        {{- include "notes.labels" . | nindent 8 }}
      annotations:
        # config changed → checksum changed → pods roll automatically (Day 086!) | কনফিগ বদলালে রোলআউট
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      automountServiceAccountToken: false
      containers:
        - name: api
          image: {{ include "notes.image" (dict "root" . "component" "api") }}
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - { name: http, containerPort: 8000 }
          envFrom:
            - configMapRef: { name: {{ .Release.Name }}-config }
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.database.existingSecret }}
                  key: {{ .Values.database.urlKey }}
          resources: {{- toYaml .Values.api.resources | nindent 12 }}
          startupProbe:
            httpGet: { path: /health, port: http }
            periodSeconds: 2
            failureThreshold: 30
          readinessProbe:
            httpGet: { path: /health, port: http }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /version, port: http }
            periodSeconds: 10
          securityContext:
            runAsNonRoot: true
            runAsUser: 10001          # image uses a named user (Day 093 gotcha)
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
            seccompProfile: { type: RuntimeDefault }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
      volumes:
        - { name: tmp, emptyDir: {} }
---
apiVersion: v1
kind: Service
metadata:
  name: api
  labels: {{- include "notes.labels" . | nindent 4 }}
spec:
  selector: { app: notes-api }
  ports:
    - { name: http, port: 8000, targetPort: http }
{{- if .Values.api.autoscaling.enabled }}
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
  labels: {{- include "notes.labels" . | nindent 4 }}
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api }
  minReplicas: {{ .Values.api.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.api.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: {{ .Values.api.autoscaling.cpu }} }
{{- end }}
```

### `templates/web.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: {{- include "notes.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.web.replicas }}
  selector:
    matchLabels: { app: notes-web }
  template:
    metadata:
      labels:
        app: notes-web
        {{- include "notes.labels" . | nindent 8 }}
    spec:
      automountServiceAccountToken: false
      containers:
        - name: web
          image: {{ include "notes.image" (dict "root" . "component" "web") }}
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - { name: http, containerPort: 8080 }
          resources: {{- toYaml .Values.web.resources | nindent 12 }}
          readinessProbe:
            httpGet: { path: /, port: http }
          livenessProbe:
            httpGet: { path: /, port: http }
            periodSeconds: 10
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
            seccompProfile: { type: RuntimeDefault }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }
      volumes:
        - { name: tmp, emptyDir: {} }
---
apiVersion: v1
kind: Service
metadata:
  name: web
  labels: {{- include "notes.labels" . | nindent 4 }}
spec:
  selector: { app: notes-web }
  ports:
    - { name: http, port: 80, targetPort: http }
```

### `templates/ingress.yaml`
```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: notes
  labels: {{- include "notes.labels" . | nindent 4 }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  {{- with .Values.ingress.tlsSecret }}
  tls:
    - hosts: [{{ $.Values.ingress.host | quote }}]
      secretName: {{ . }}
  {{- end }}
  rules:
    - host: {{ .Values.ingress.host | quote }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port: { name: http }
{{- end }}
```

### `templates/NOTES.txt`
```
🎉 notes {{ include "notes.tag" . }} installed as release "{{ .Release.Name }}".
{{- if .Values.ingress.enabled }}
Open: http://{{ .Values.ingress.host }}:8080 (kind) | খুলুন
{{- end }}
```

### Lint, render, install | লিন্ট, রেন্ডার, ইনস্টল

```bash
cd ~/notes-stack/charts
helm lint notes
helm template notes ./notes --set image.registry="" --set image.tag=dev | less     # review! | রিভিউ করুন

# Replace the hand-applied app-tier objects with the Helm release | হাতে বানানো অবজেক্ট বদলান
kubectl delete -n notes deploy/api deploy/web svc/api svc/web hpa/api ingress/notes configmap/notes-config --ignore-not-found
helm upgrade --install notes ./notes -n notes \
  --set image.registry="" --set image.tag=dev --set ingress.tlsSecret=localtest-tls
helm status notes -n notes
curl -s http://notes.localtest.me:8080/api/notes | jq length      # ✅ app served by the Helm release
```

> 📌 `kubectl delete` first, because Helm refuses to adopt objects it didn't create (they lack Helm's ownership labels). Keep the db/cache/netpol/sealed-secret manifests as they are.
> Helm নিজের তৈরি নয় এমন অবজেক্ট গ্রহণ করে না — তাই আগে মুছুন।

### Per-environment values | এনভায়রনমেন্টভেদে values

`charts/notes/values-prod.yaml`
```yaml
api:
  autoscaling: { minReplicas: 3, maxReplicas: 20 }
  resources:
    requests: { cpu: 250m, memory: 256Mi }
    limits: { memory: 512Mi }
web:
  replicas: 3
config:
  logLevel: warn
ingress:
  host: notes.example.com
  tlsSecret: notes-example-com-tls
```
```bash
helm template notes ./notes -f notes/values-prod.yaml --set image.tag=1.5.0 | grep -E "image:|replicas:|host:"
```

### Hooks: migrations before upgrade (concept) | Hook: আপগ্রেডের আগে মাইগ্রেশন

```yaml
# templates/migrate-job.yaml
metadata:
  annotations:
    "helm.sh/hook": pre-upgrade,pre-install
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
```

### Publish the chart to GHCR (OCI) | GHCR-এ চার্ট প্রকাশ

```bash
helm package notes                                   # → notes-0.1.0.tgz
echo "$GHCR_TOKEN" | helm registry login ghcr.io -u your-github-user --password-stdin
helm push notes-0.1.0.tgz oci://ghcr.io/your-github-user/charts
helm show chart oci://ghcr.io/your-github-user/charts/notes --version 0.1.0
```

### Commit | কমিট

```bash
cd ~/notes-stack && git add charts && git commit -m "feat(helm): notes app-tier chart"
```

## ⚖️ 2. Helm: Pros & Cons | সুবিধা ও অসুবিধা

| ✅ Pros | ❌ Cons |
|---------|---------|
| Package & share apps; huge ecosystem | Go templates in YAML get hard to read (`nindent` everywhere) |
| Releases, history, rollback | Release state lives in the cluster, separate from Git (unless GitOps renders it) |
| Hooks, dependencies, `values.schema.json` validation | Easy to over-template ("a value for every field") |

**English:** Tomorrow's **Kustomize** takes the opposite approach: **no templates**, just plain YAML plus patches. Many teams use both: Helm for third-party software, Kustomize for their own apps and environment overlays.
**বাংলা:** আগামীকালের **Kustomize** উল্টো পথে — **টেমপ্লেট নেই**, শুধু সাধারণ YAML + প্যাচ। অনেক টিম দুটোই ব্যবহার করে।

---

## ✅ Exercises | অনুশীলন

1. Add `values.schema.json` so `api.replicas` must be an integer ≥ 1 and `ingress.host` a string. Test with a bad `--set`. | values স্কিমা।
2. Add a `podDisruptionBudget` template controlled by `api.pdb.enabled`. | PDB টেমপ্লেট।
3. Change `config.logLevel` with `helm upgrade` and confirm the api pods rolled automatically (checksum). | checksum রোলআউট যাচাই।
4. Add a GitHub Actions job that runs `helm lint` and `helm template | kubeconform` on every PR. | CI-তে চার্ট যাচাই।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is Helm and what problems does it solve? | Helm কী?
2. Chart vs release vs revision? | পার্থক্য?
3. How do you manage environment-specific values? | এনভায়রনমেন্টভেদে values?
4. How do you make pods restart when a ConfigMap changes in Helm? | ConfigMap বদলে পড রিস্টার্ট?
5. What are Helm hooks used for? | Helm hook কীসের জন্য?

## 📚 Resources | রিসোর্স

- [Helm docs](https://helm.sh/docs/)
- [Chart best practices](https://helm.sh/docs/chart_best_practices/)
- [Helm OCI registries](https://helm.sh/docs/topics/registries/)
- [Artifact Hub](https://artifacthub.io/)

---

[⬅️ Day 094](day-094-network-policies.md) | [🏠 Home](../README.md) | [Day 096 ➡️](day-096-kustomize.md)
