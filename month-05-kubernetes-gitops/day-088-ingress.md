# Day 088: Ingress, Ingress Controllers & Gateway API | দিন ৮৮: Ingress, Ingress কন্ট্রোলার ও Gateway API

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 087](day-087-storage.md) | [🏠 Home](../README.md) | [Day 089 ➡️](day-089-namespaces-resources.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand Ingress resources vs Ingress controllers | Ingress রিসোর্স বনাম কন্ট্রোলার
- Install Traefik and route by host and path | Traefik ইনস্টল ও হোস্ট/পাথ রাউটিং
- Terminate TLS at the ingress (self-signed now, cert-manager concept) | ইনগ্রেসে TLS
- Know the **Gateway API**, the successor to Ingress | Ingress-এর উত্তরসূরি **Gateway API**

---

## 🌐 1. Why Ingress? | কেন Ingress?

**English:** A `LoadBalancer` Service per app means **one cloud load balancer per service**: expensive, and no host/path routing or central TLS. **Ingress** gives you **one entry point** with L7 rules: `notes.example.com → web`, `api.example.com/v1 → api`. This is Day 022's Nginx reverse proxy, managed by Kubernetes.
**বাংলা:** প্রতিটি অ্যাপে `LoadBalancer` মানে **প্রতি সার্ভিসে একটি ক্লাউড LB** — ব্যয়বহুল। **Ingress** দেয় **একটি প্রবেশপথ** ও L7 নিয়ম — Day 022-এর Nginx রিভার্স প্রক্সি, Kubernetes দিয়ে পরিচালিত।

```mermaid
flowchart LR
    U["👥 Users"] --> LB["☁️ 1 Load balancer<br/>(or kind port 8080)"] --> IC["🚦 Ingress controller<br/>(Traefik pods)"]
    IC -- "Host: notes.localtest.me" --> W["Service web"]
    IC -- "Host: podinfo.localtest.me" --> P["Service podinfo"]
    IC -- "notes.localtest.me/api/*" --> A["Service api"]
    IR["📄 Ingress objects<br/>(rules you write)"] -. "watched by" .-> IC
```

| Piece | What it is (EN) | কী (বাংলা) |
|-------|-----------------|-------------|
| **Ingress** (resource) | Your routing rules (YAML) | আপনার রাউটিং নিয়ম |
| **Ingress controller** | Proxy pods that read Ingresses and route traffic. **Not installed by default!** | Ingress পড়ে রাউট করা প্রক্সি (ডিফল্টে নেই!) |
| **IngressClass** | Which controller handles which Ingress | কোন কন্ট্রোলার কোন Ingress |

**Controllers | কন্ট্রোলার:** Traefik, HAProxy, Contour, Kong, NGINX Gateway Fabric, AWS Load Balancer Controller (ALB), cloud-native GKE/AKS ones.

> 📌 **Note on ingress-nginx:** the community `ingress-nginx` controller, the most famous one for years, was **retired by Kubernetes SIG Network** (maintenance ended in 2026). You'll still meet it in existing clusters, but for new work choose a maintained controller and move towards the **Gateway API** (Section 4).
> বহুল পরিচিত `ingress-nginx` অবসরপ্রাপ্ত — নতুন কাজে রক্ষণাবেক্ষণকৃত কন্ট্রোলার ও **Gateway API** বেছে নিন।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Free port 30080 | ধাপ ১: পোর্ট ৩০০৮০ খালি করুন

**English:** Our `web` Service is a NodePort on 30080. The ingress controller will take that port, and `web` becomes internal.
**বাংলা:** `web` এখন NodePort ৩০০৮০ — সেটি ইনগ্রেস কন্ট্রোলার নেবে, `web` ভেতরের হবে।

In `~/notes-stack/k8s/web.yaml`, change the Service | Service বদলান:
```yaml
spec:
  type: ClusterIP             # was NodePort | আগে NodePort ছিল
  selector: { app: notes-web }
  ports:
    - name: http
      port: 80
      targetPort: http
```
```bash
cd ~/notes-stack/k8s
kubectl delete svc web && kubectl apply -f web.yaml     # type change: recreate | ধরন বদলাতে মুছে আবার
```

### Step 2: Install Traefik | ধাপ ২: Traefik ইনস্টল

`~/notes-stack/platform/traefik-values.yaml` (Helm values, not a manifest, so keep it **outside** `k8s/`) | `k8s/`-এর বাইরে রাখুন
```yaml
service:
  type: NodePort
ports:
  web:
    nodePort: 30080          # → localhost:8080 (kind port map) | kind পোর্ট ম্যাপ
  websecure:
    nodePort: 30443          # → localhost:8443
ingressClass:
  enabled: true
  isDefaultClass: true
```

```bash
helm repo add traefik https://traefik.github.io/charts && helm repo update
mkdir -p ~/notes-stack/platform   # save the values file above here | উপরের ফাইলটি এখানে রাখুন
helm install traefik traefik/traefik -n traefik --create-namespace -f ~/notes-stack/platform/traefik-values.yaml
kubectl -n traefik rollout status deploy/traefik
kubectl get ingressclass                 # traefik (default) ✅
curl -s -o /dev/null -w "%{http_code}\n" localhost:8080      # 404 from Traefik (no routes yet) ✅
```

### Step 3: Host-based routing for notes | ধাপ ৩: হোস্ট-ভিত্তিক রাউটিং

> 💡 `*.localtest.me` is a public DNS wildcard that resolves to **127.0.0.1**, which is perfect for local host-based routing without editing `/etc/hosts`.
> `*.localtest.me` সবসময় 127.0.0.1-এ রিজলভ হয়।

`ingress.yaml`
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: notes
spec:
  ingressClassName: traefik
  rules:
    - host: notes.localtest.me
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  name: http
```

```bash
kubectl apply -f ingress.yaml
kubectl get ingress
curl -s http://notes.localtest.me:8080/api/notes | jq length       # ✅ through Traefik → web → api
curl -s -o /dev/null -w "%{http_code}\n" http://other.localtest.me:8080   # 404: no rule for this host
```

### Step 4: Second app + path routing | ধাপ ৪: দ্বিতীয় অ্যাপ ও পাথ রাউটিং

```bash
kubectl create deployment podinfo --image=ghcr.io/stefanprodan/podinfo:6.7.1 -n default
kubectl expose deployment podinfo --port=9898 -n default
cat <<'EOF' | kubectl apply -n default -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: podinfo
spec:
  ingressClassName: traefik
  rules:
    - host: podinfo.localtest.me
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: podinfo, port: { number: 9898 } }
    - host: notes.localtest.me
      http:
        paths:
          - path: /podinfo            # path-based on the same host | একই হোস্টে পাথ-ভিত্তিক
            pathType: Prefix
            backend:
              service: { name: podinfo, port: { number: 9898 } }
EOF
curl -s http://podinfo.localtest.me:8080 | jq .message
curl -s http://notes.localtest.me:8080/podinfo/version | jq .version
```

> **Ingress backends must be in the same namespace as the Ingress.** That's why the podinfo Ingress lives in `default`. Rules from several Ingresses are merged by the controller.
> Ingress-এর ব্যাকএন্ড একই namespace-এ থাকতে হবে।

### Step 5: TLS | ধাপ ৫: TLS

```bash
# Self-signed wildcard cert for the lab | ল্যাবের জন্য self-signed সার্টিফিকেট
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=*.localtest.me" \
  -addext "subjectAltName=DNS:*.localtest.me,DNS:localtest.me"
kubectl create secret tls localtest-tls --cert=tls.crt --key=tls.key -n notes
rm tls.key
```

Add to `ingress.yaml` under `spec` | `spec`-এর নিচে যোগ করুন:
```yaml
  tls:
    - hosts: [notes.localtest.me]
      secretName: localtest-tls
```

```bash
kubectl apply -f ingress.yaml
curl -sk https://notes.localtest.me:8443/api/notes | jq length       # 🔒 TLS at the edge ✅
curl -sv https://notes.localtest.me:8443 -k 2>&1 | grep -E "subject|issuer"
```

**Real certificates: cert-manager | আসল সার্টিফিকেট: cert-manager**

**English:** In real clusters, **cert-manager** requests and renews Let's Encrypt certificates automatically (Day 022's certbot, as a controller). You annotate the Ingress, and a Secret appears and stays renewed.
**বাংলা:** বাস্তবে **cert-manager** Let's Encrypt সার্টিফিকেট স্বয়ংক্রিয়ভাবে নেয় ও নবায়ন করে।

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
    - hosts: [notes.example.com]
      secretName: notes-example-com-tls    # created & renewed by cert-manager
```

### Commit | কমিট

```bash
git -C ~/notes-stack add k8s/web.yaml k8s/ingress.yaml platform/traefik-values.yaml
git -C ~/notes-stack commit -m "feat(k8s): traefik ingress with host routing and TLS"
```

## 🚪 4. Gateway API: the Successor | Gateway API: উত্তরসূরি

**English:** Ingress is simple but limited: TLS and routing details hide in vendor-specific **annotations**, and it handles only HTTP. The **Gateway API** (`gateway.networking.k8s.io`) is the official, richer and role-oriented successor. It's supported by Traefik, Envoy Gateway, Istio, Cilium, NGINX Gateway Fabric, and cloud LBs (AWS, GKE).
**বাংলা:** Ingress সহজ কিন্তু সীমিত — বিস্তারিত লুকিয়ে থাকে ভেন্ডরের **annotation**-এ। **Gateway API** হলো অফিসিয়াল, সমৃদ্ধ ও ভূমিকাভিত্তিক উত্তরসূরি।

```mermaid
flowchart LR
    GC["🏭 GatewayClass<br/>(infra provider)"] --> GW["🚪 Gateway<br/>listeners :80/:443, TLS<br/>(platform team)"]
    GW --> R1["🛣️ HTTPRoute notes<br/>(app team, ns notes)"]
    GW --> R2["🛣️ HTTPRoute podinfo<br/>(app team, ns default)"]
    R1 --> S1["Service web"]
    R1 -- "weight 90/10 🐤" --> S2["Service web-canary"]
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: notes
  namespace: notes
spec:
  parentRefs:
    - name: public-gateway         # a Gateway owned by the platform team
      namespace: infra
  hostnames: ["notes.example.com"]
  rules:
    - matches:
        - path: { type: PathPrefix, value: /api }
      backendRefs:
        - { name: api, port: 8000 }
    - backendRefs:                 # built-in weighted canary, no annotations! | বিল্ট-ইন ক্যানারি
        - { name: web, port: 80, weight: 90 }
        - { name: web-canary, port: 80, weight: 10 }
```

| | Ingress | Gateway API |
|--|---------|-------------|
| Roles | One object for everything | GatewayClass / Gateway / Routes split by **role** |
| Traffic splitting, header matching, rewrites | Vendor annotations | ✅ Standard fields |
| Protocols | HTTP(S) | HTTP, gRPC, TLS, TCP, UDP |
| Cross-namespace | ❌ | ✅ (with ReferenceGrant / allowedRoutes) |
| Status | Stable, frozen | **The future** ⭐ |

> 🧪 **Try it | চেষ্টা করুন:** install the Gateway API CRDs, enable Traefik's `kubernetesGateway` provider (see the Traefik docs for current Helm values), and recreate the notes route as an `HTTPRoute`.
> Gateway API CRD ইনস্টল করে Traefik-এর Gateway প্রোভাইডার চালু করুন ও HTTPRoute তৈরি করুন।

---

## ✅ Exercises | অনুশীলন

1. Add an Ingress rule `api.localtest.me` → Service `api` directly. Why might you (not) expose the API separately? | API আলাদা হোস্টে।
2. Use a Traefik `Middleware` (CRD) to add basic auth or rate limiting to `podinfo.localtest.me`. | Traefik মিডলওয়্যার।
3. Redirect HTTP → HTTPS for `notes.localtest.me` (Traefik entrypoint redirect or middleware). | HTTP → HTTPS।
4. Install **cert-manager** and create a self-signed `ClusterIssuer`. Let it issue the `localtest-tls` certificate. | cert-manager দিয়ে সার্টিফিকেট।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Ingress vs Service of type LoadBalancer? | পার্থক্য?
2. What is an Ingress controller and why isn't one installed by default? | Ingress কন্ট্রোলার কী?
3. How do you do TLS for many hostnames in Kubernetes? | অনেক হোস্টে TLS?
4. What problems does the Gateway API solve over Ingress? | Gateway API কী সমাধান করে?
5. How does a request reach a pod from the internet on EKS? (trace every hop) | ইন্টারনেট থেকে পড পর্যন্ত পথ।

## 📚 Resources | রিসোর্স

- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Gateway API](https://gateway-api.sigs.k8s.io/)
- [Traefik Kubernetes docs](https://doc.traefik.io/traefik/providers/kubernetes-ingress/)
- [cert-manager](https://cert-manager.io/docs/)

---

[⬅️ Day 087](day-087-storage.md) | [🏠 Home](../README.md) | [Day 089 ➡️](day-089-namespaces-resources.md)
