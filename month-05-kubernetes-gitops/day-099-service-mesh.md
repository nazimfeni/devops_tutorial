# Day 099: Service Mesh Intro (Istio / Linkerd) | দিন ৯৯: সার্ভিস মেশ পরিচিতি

> 🔴 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 098](day-098-gitops-argocd.md) | [🏠 Home](../README.md) | [Day 100 ➡️](day-100-month5-project.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain what a service mesh adds and what it costs | সার্ভিস মেশ কী দেয় ও খরচ কী
- Understand sidecar vs ambient (sidecar-less) data planes | সাইডকার বনাম অ্যাম্বিয়েন্ট
- Install Istio on kind and enable automatic sidecar injection | kind-এ Istio
- Enforce **mutual TLS** and identity-based authorization | **mTLS** ও পরিচয়-ভিত্তিক অনুমোদন
- Split traffic for a **canary** release | **ক্যানারি** রিলিজে ট্রাফিক ভাগ
- Compare Istio and Linkerd, and know when *not* to use a mesh | Istio বনাম Linkerd

---

## 🕸️ 1. What is a Service Mesh? | সার্ভিস মেশ কী?

**English:** As services multiply, every team re-implements the same things: retries, timeouts, TLS between services, metrics per call, traffic splitting. A **service mesh** moves them **out of the app and into the network layer**. A **data plane** of proxies (Envoy, or Linkerd's Rust proxy) handles every request, and a **control plane** configures them.
**বাংলা:** সার্ভিস বাড়লে প্রতিটি টিম একই জিনিস বারবার বানায়: retry, timeout, সার্ভিসের মধ্যে TLS, প্রতি কলের মেট্রিক, ট্রাফিক ভাগ। **সার্ভিস মেশ** এগুলো **অ্যাপ থেকে নেটওয়ার্ক স্তরে** সরায়। প্রক্সির **ডেটা প্লেন** প্রতিটি রিকোয়েস্ট সামলায়, **কন্ট্রোল প্লেন** কনফিগার করে।

```mermaid
flowchart LR
    subgraph CP["🧠 Control plane (istiod)"]
        I["config · certificates (SPIFFE identities) · service discovery"]
    end
    subgraph PodA["Pod: web"]
        A["web app"] <--> PA["🛡️ Envoy sidecar"]
    end
    subgraph PodB["Pod: api"]
        PB["🛡️ Envoy sidecar"] <--> B["api app"]
    end
    PA == "🔐 mTLS · retries · timeouts · metrics" ==> PB
    I -. "xDS config + certs" .-> PA & PB
```

| Capability | Example (EN) | উদাহরণ (বাংলা) |
|------------|--------------|-----------------|
| 🔐 **Security** | Automatic **mTLS** between all pods; "only `web` may call `api`" by **identity**, not IP | স্বয়ংক্রিয় mTLS, পরিচয়-ভিত্তিক অনুমতি |
| 🚦 **Traffic management** | Canary 90/10, header-based routing, retries, timeouts, circuit breaking, fault injection | ক্যানারি, রাউটিং, retry |
| 📊 **Observability** | Golden signals (rate, errors, latency) for **every** service pair with no code changes; tracing | কোড না বদলে মেট্রিক |

### Sidecar vs ambient | সাইডকার বনাম অ্যাম্বিয়েন্ট

| | **Sidecar** (classic) | **Ambient** (Istio, sidecar-less) |
|--|----------------------|-----------------------------------|
| How | An Envoy container in **every pod** | A per-node **ztunnel** (L4 mTLS) + optional **waypoint** proxies (L7) |
| Cost | CPU/memory × every pod; pod restart to inject | Much lower; no pod restarts |
| Maturity | Battle-tested | GA since Istio 1.24; growing fast |
| বাংলা | প্রতিটি পডে প্রক্সি | প্রতি নোডে প্রক্সি, কম খরচ |

### When NOT to use a mesh | কখন মেশ নয়

**English:** A mesh is a **distributed system you now operate**: upgrades, Envoy CPU, debugging through proxies. For our 4-service app, NetworkPolicies + app-level TLS + Prometheus (Month 6) are enough. Consider a mesh when you have **many services and teams**, a **zero-trust/mTLS compliance requirement**, or need **advanced traffic control**.
**বাংলা:** মেশ নিজেই একটি ডিস্ট্রিবিউটেড সিস্টেম যা আপনাকে চালাতে হবে। ৪টি সার্ভিসের জন্য NetworkPolicy + Prometheus যথেষ্ট। **অনেক সার্ভিস ও টিম**, **mTLS কমপ্লায়েন্স**, বা **উন্নত ট্রাফিক নিয়ন্ত্রণ** দরকার হলে মেশ বিবেচনা করুন।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

> 💻 Istio's demo profile needs ~2 GB extra RAM. If your machine is tight, free some first. Remember that Argo CD self-heal reverts `kubectl scale`, so lower replicas through Git (e.g. a `replicas:` entry and a smaller HPA `minReplicas` in `overlays/prod`), then revert the commit after this lab.
> RAM কম হলে Git দিয়ে রেপ্লিকা কমান (kubectl scale Argo CD ফিরিয়ে দেয়), ল্যাবের পরে revert করুন।

### Step 1: Install Istio | ধাপ ১: Istio ইনস্টল

```bash
cd ~ && curl -L https://istio.io/downloadIstio | sh -      # downloads the latest release
cd istio-* && export PATH="$PWD/bin:$PATH"
istioctl version
istioctl x precheck
istioctl install --set profile=demo -y
kubectl -n istio-system get pods                           # istiod, ingress & egress gateways ✅
```

### Step 2: Two versions of a service | ধাপ ২: একটি সার্ভিসের দুটি ভার্সন

```bash
kubectl create namespace mesh-demo
kubectl label namespace mesh-demo istio-injection=enabled   # auto-inject sidecars | স্বয়ংক্রিয় সাইডকার

cat <<'EOF' | kubectl apply -n mesh-demo -f -
apiVersion: apps/v1
kind: Deployment
metadata: { name: podinfo-v1 }
spec:
  replicas: 2
  selector: { matchLabels: { app: podinfo, version: v1 } }
  template:
    metadata: { labels: { app: podinfo, version: v1 } }
    spec:
      containers:
        - name: podinfo
          image: ghcr.io/stefanprodan/podinfo:6.7.0
          ports: [{ containerPort: 9898, name: http }]
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: podinfo-v2 }
spec:
  replicas: 1
  selector: { matchLabels: { app: podinfo, version: v2 } }
  template:
    metadata: { labels: { app: podinfo, version: v2 } }
    spec:
      containers:
        - name: podinfo
          image: ghcr.io/stefanprodan/podinfo:6.7.1
          ports: [{ containerPort: 9898, name: http }]
---
apiVersion: v1
kind: Service
metadata: { name: podinfo }
spec:
  selector: { app: podinfo }            # BOTH versions | দুই ভার্সনই
  ports: [{ port: 9898, name: http }]
EOF

kubectl run client -n mesh-demo --image=curlimages/curl:8.11.1 --command -- sleep 1d
kubectl get pods -n mesh-demo           # READY 2/2: app + istio-proxy ✅
```

Helper to sample 50 requests | ৫০টি রিকোয়েস্টের নমুনা:
```bash
sample() {
  kubectl exec -n mesh-demo client -c client -- sh -c \
    "for i in \$(seq 1 50); do curl -s $* http://podinfo:9898; echo; done" \
  | grep -o '"version": "[^"]*"' | sort | uniq -c
}
sample
#   34 "version": "6.7.0"      ← plain round-robin over 3 pods (2×v1, 1×v2) ≈ 2:1
#   16 "version": "6.7.1"
```

### Step 3: Canary with weights | ধাপ ৩: ওজন দিয়ে ক্যানারি

```bash
cat <<'EOF' | kubectl apply -n mesh-demo -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata: { name: podinfo }
spec:
  host: podinfo
  subsets:
    - { name: v1, labels: { version: v1 } }
    - { name: v2, labels: { version: v2 } }
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: podinfo }
spec:
  hosts: [podinfo]
  http:
    - match:
        - headers:
            x-canary: { exact: "true" }     # testers opt in | টেস্টাররা হেডার দিয়ে v2
      route:
        - destination: { host: podinfo, subset: v2 }
    - route:
        - destination: { host: podinfo, subset: v1 }
          weight: 90
        - destination: { host: podinfo, subset: v2 }
          weight: 10
      retries: { attempts: 3, perTryTimeout: 2s, retryOn: "5xx,connect-failure" }
      timeout: 5s
EOF

sample                               # ≈ 45 × 6.7.0, 5 × 6.7.1, independent of pod counts! ✅
sample -H x-canary:true              # 50 × 6.7.1 ✅
```

**English:** Without a mesh, the canary ratio = the ratio of pods (Day 084). With a mesh, **traffic share is independent of replica count**: 1% to v2 even with 10 v1 pods and 1 v2 pod. Shift 10 → 50 → 100 by editing the weights (or let **Argo Rollouts / Flagger** automate it based on error rate).
**বাংলা:** মেশ ছাড়া ক্যানারির অনুপাত = পডের অনুপাত। মেশে **ট্রাফিকের ভাগ রেপ্লিকা সংখ্যার ওপর নির্ভর করে না**। ওজন বদলে ১০ → ৫০ → ১০০ করুন।

### Step 4: Strict mutual TLS | ধাপ ৪: কঠোর mTLS

```bash
# A client OUTSIDE the mesh (no sidecar) can still call podinfo (PERMISSIVE default)
kubectl create namespace legacy
kubectl run outsider -n legacy --image=curlimages/curl:8.11.1 --command -- sleep 1d
kubectl wait -n legacy --for=condition=Ready pod/outsider
kubectl exec -n legacy outsider -- curl -s -o /dev/null -w "%{http_code}\n" http://podinfo.mesh-demo:9898   # 200

cat <<'EOF' | kubectl apply -n mesh-demo -f -
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: { name: default }
spec:
  mtls:
    mode: STRICT                     # only mTLS traffic accepted | শুধু mTLS
EOF

kubectl exec -n legacy outsider -- curl -s -o /dev/null -w "%{http_code}\n" http://podinfo.mesh-demo:9898 \
  || echo "❌ rejected: plaintext not allowed ✅"
sample | head -2                     # in-mesh client still works (mTLS automatic) ✅
```

### Step 5: Identity-based authorization | ধাপ ৫: পরিচয়-ভিত্তিক অনুমোদন

```bash
kubectl create serviceaccount trusted -n mesh-demo
cat <<'EOF' | kubectl apply -n mesh-demo -f -
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: podinfo-allow-trusted }
spec:
  selector: { matchLabels: { app: podinfo } }
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/mesh-demo/sa/trusted"]   # SPIFFE identity
      to:
        - operation: { methods: ["GET"] }
EOF

kubectl exec -n mesh-demo client -c client -- curl -s -o /dev/null -w "%{http_code}\n" http://podinfo:9898
# 403: client runs as SA "default", not allowed | অনুমতি নেই
kubectl run trusted-client -n mesh-demo --image=curlimages/curl:8.11.1 \
  --overrides='{"spec":{"serviceAccountName":"trusted"}}' --command -- sleep 1d
kubectl wait -n mesh-demo --for=condition=Ready pod/trusted-client
kubectl exec -n mesh-demo trusted-client -c trusted-client -- curl -s -o /dev/null -w "%{http_code}\n" http://podinfo:9898   # 200 ✅
```

> 🔐 Compare with Day 094: NetworkPolicies decide by **pod labels/IPs at L3/L4**. Mesh authorization decides by **cryptographic workload identity** (certificate) and can check **L7** (method, path, headers). They complement each other.
> NetworkPolicy: লেবেল/IP (L3/L4)। মেশ: ক্রিপ্টোগ্রাফিক পরিচয় ও L7। একে অপরের পরিপূরক।

### Step 6 (optional): See the mesh | ধাপ ৬ (ঐচ্ছিক): মেশ দেখুন

```bash
kubectl apply -f ~/istio-*/samples/addons/prometheus.yaml -f ~/istio-*/samples/addons/kiali.yaml
kubectl -n istio-system rollout status deploy/kiali
istioctl dashboard kiali               # graph of services, traffic %, mTLS padlocks 🔒
```

### Step 7: Clean up | ধাপ ৭: পরিষ্কার

```bash
kubectl delete namespace mesh-demo legacy
istioctl uninstall --purge -y
kubectl delete namespace istio-system
```

## ⚖️ 2. Istio vs Linkerd | তুলনা

| | **Istio** | **Linkerd** |
|--|-----------|-------------|
| Proxy | Envoy (C++), or ambient ztunnel (Rust) | linkerd2-proxy (Rust, tiny) |
| Feature set | Very broad: L7 routing, ingress/egress gateways, VMs, multi-cluster | Focused: mTLS, metrics, retries, traffic split |
| Complexity | Higher | Simpler, "just works" |
| Resource use | Higher (sidecar); low with ambient | Very low |
| Licensing note | CNCF, Apache 2.0 | CNCF; **stable releases** come from Buoyant (edge releases are open) |
| বাংলা | বিস্তৃত, জটিল | সহজ, হালকা |

**Others | অন্যান্য:** **Cilium Service Mesh** (eBPF, no sidecars, pairs with Cilium CNI), Consul, Kuma. Also the **Gateway API** (Day 088) is becoming the common config language for mesh routing (GAMMA initiative).

---

## ✅ Exercises | অনুশীলন

1. Inject a fault: make 50% of requests to v2 return HTTP 500 (`fault.abort`), and observe the retries masking it. | ফল্ট ইনজেকশন।
2. Install Istio in **ambient** mode (`--set profile=ambient`), label a namespace `istio.io/dataplane-mode=ambient`, and verify mTLS without sidecars. | অ্যাম্বিয়েন্ট মোড।
3. Install Linkerd, inject `notes-dev`, and use `linkerd viz stat deploy -n notes-dev` to see success rates and latency. Do the NetworkPolicies from Day 094 need changes? | Linkerd দিয়ে notes-dev।
4. Write a one-page recommendation: should a 6-service startup adopt a mesh? | সুপারিশ লিখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What problems does a service mesh solve? | কী সমস্যার সমাধান?
2. Data plane vs control plane in a mesh? | ডেটা প্লেন বনাম কন্ট্রোল প্লেন?
3. How does mTLS work in Istio? What is SPIFFE identity? | mTLS কীভাবে কাজ করে?
4. How would you do a canary release with a mesh? | মেশ দিয়ে ক্যানারি?
5. Sidecar vs ambient mesh trade-offs? | ট্রেড-অফ?
6. When would you **not** use a service mesh? | কখন ব্যবহার করবেন না?

## 📚 Resources | রিসোর্স

- [Istio docs](https://istio.io/latest/docs/)
- [Istio ambient mode](https://istio.io/latest/docs/ambient/)
- [Linkerd docs](https://linkerd.io/2/overview/)
- [Gateway API GAMMA](https://gateway-api.sigs.k8s.io/mesh/)

---

[⬅️ Day 098](day-098-gitops-argocd.md) | [🏠 Home](../README.md) | [Day 100 ➡️](day-100-month5-project.md)
