# Day 085: Services | দিন ৮৫: সার্ভিস

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 084](day-084-deployments.md) | [🏠 Home](../README.md) | [Day 086 ➡️](day-086-configmaps-secrets.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand why pods need Services (stable name + load balancing) | কেন পডের Service দরকার
- Use ClusterIP, NodePort, LoadBalancer, ExternalName and headless Services | Service-এর ধরন
- Understand cluster DNS and EndpointSlices | ক্লাস্টার DNS ও EndpointSlice
- **Run the full notes-stack on Kubernetes for the first time** | **প্রথমবার পুরো notes-stack Kubernetes-এ**

---

## 🔀 1. Why Services? | কেন Service?

**English:** Pods come and go with new IPs (Day 083). A **Service** gives a **stable virtual IP and DNS name** in front of a changing set of pods, which it selects **by label**, and load-balances across the **ready** ones.
**বাংলা:** পড আসে-যায়, নতুন IP নিয়ে। **Service** একটি পরিবর্তনশীল পডের দলের সামনে **স্থির ভার্চুয়াল IP ও DNS নাম** দেয় — পড বাছাই করে **লেবেল দিয়ে** — এবং **ready** পডগুলোর মধ্যে লোড ভাগ করে।

```mermaid
flowchart LR
    C["📦 web pod<br/>http://api:8000"] -- "DNS: api.notes.svc.cluster.local<br/>→ 10.96.12.34 (ClusterIP)" --> S["🔀 Service api<br/>selector: app=notes-api"]
    S -- "kube-proxy rules" --> P1["📦 api 10.244.1.5 ✅ ready"]
    S --> P2["📦 api 10.244.2.9 ✅ ready"]
    S -. "excluded" .-> P3["📦 api 10.244.2.11 ❌ not ready"]
```

**DNS names | DNS নাম:** `<service>` (same namespace) · `<service>.<namespace>` · `<service>.<namespace>.svc.cluster.local` (full).

## 🧭 2. Service Types | সার্ভিসের ধরন

| Type | Reachable from (EN) | কোথা থেকে (বাংলা) | Use case |
|------|---------------------|-------------------|----------|
| **ClusterIP** (default) | Inside the cluster only | শুধু ক্লাস্টারের ভেতর | api, db, redis ⭐ |
| **NodePort** | `<any-node-IP>:30000–32767` | যেকোনো নোডের পোর্ট | Labs, bare metal |
| **LoadBalancer** | A cloud load balancer (ELB on EKS) | ক্লাউড লোড ব্যালান্সার | Exposing to the internet on cloud |
| **ExternalName** | DNS CNAME to an outside name | বাইরের DNS নামের CNAME | `db` → RDS endpoint |
| **Headless** (`clusterIP: None`) | DNS returns **pod IPs** directly | সরাসরি পড IP | StatefulSets (Day 091) |

```mermaid
flowchart TB
    LB["☁️ LoadBalancer<br/>(cloud LB → NodePort → ClusterIP)"] --> NP["🚪 NodePort :30080 on every node"] --> CIP["🔒 ClusterIP 10.96.x.x:80"] --> PODS["📦 pods :8080"]
```

**English:** Each type **builds on** the previous one. In production you usually expose many services through **one Ingress/Gateway** (Day 088) instead of one LoadBalancer per service.
**বাংলা:** প্রতিটি ধরন আগেরটির **উপর** তৈরি। প্রোডাকশনে সাধারণত প্রতিটি সার্ভিসে আলাদা LoadBalancer না দিয়ে **একটি Ingress/Gateway** ব্যবহার হয়।

### Ports vocabulary | পোর্টের শব্দভাণ্ডার

```yaml
ports:
  - name: http
    port: 80          # the Service's port (what clients call) | ক্লায়েন্ট যে পোর্টে ডাকে
    targetPort: 8080  # the container's port (can be a name) | কন্টেইনারের পোর্ট
    nodePort: 30080   # NodePort only | শুধু NodePort-এ
```

---

## 🛠️ Hands-on Lab: notes-stack on Kubernetes | হাতে-কলমে: Kubernetes-এ notes-stack

**English:** We'll create the `k8s/` folder in `notes-stack` and grow it all month. Today: four Deployments + four Services. Postgres has **no persistence yet** (Day 087) and the password is **plain env** (Day 086 fixes it).
**বাংলা:** `notes-stack`-এ `k8s/` ফোল্ডার বানাব, যা পুরো মাস বাড়বে। আজ: ৪টি Deployment + ৪টি Service। Postgres-এ এখনো **স্থায়িত্ব নেই** (Day 087), পাসওয়ার্ড **সাধারণ env** (Day 086 ঠিক করবে)।

```mermaid
flowchart LR
    U["💻 localhost:8080"] -- "kind port map" --> NP["Service web<br/>NodePort 30080"] --> W["📦 web ×2<br/>nginx :8080"]
    W -- "http://api:8000" --> SA["Service api"] --> A["📦 api ×2 :8000"]
    A -- "db:5432" --> SD["Service db"] --> D["📦 postgres ×1"]
    A -- "cache:6379" --> SC["Service cache"] --> R["📦 redis ×1"]
```

> Service names `db`, `cache`, `api` match the hostnames used in `compose.yaml`, so **the app and the Nginx config don't change at all**.
> Service-এর নাম compose-এর হোস্টনেমের সাথে মেলে, তাই অ্যাপ বা Nginx কনফিগ বদলাতে হয় না।

```bash
mkdir -p ~/notes-stack/k8s && cd ~/notes-stack/k8s
kubectl create namespace notes
kubectl config set-context --current --namespace=notes      # default ns for this context
```

### `db.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
  labels: { app: db }
spec:
  replicas: 1
  selector:
    matchLabels: { app: db }
  template:
    metadata:
      labels: { app: db }
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          env:
            - { name: POSTGRES_USER, value: notes }
            - { name: POSTGRES_PASSWORD, value: notes-dev-only }   # ⚠️ Day 086 → Secret
            - { name: POSTGRES_DB, value: notes }
---
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  selector: { app: db }
  ports:
    - port: 5432
      targetPort: 5432
```

### `cache.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cache
  labels: { app: cache }
spec:
  replicas: 1
  selector:
    matchLabels: { app: cache }
  template:
    metadata:
      labels: { app: cache }
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          args: ["--save", "", "--appendonly", "no"]
          ports:
            - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: cache
spec:
  selector: { app: cache }
  ports:
    - port: 6379
```

### `api.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels: { app: notes-api }
spec:
  replicas: 2
  selector:
    matchLabels: { app: notes-api }
  template:
    metadata:
      labels: { app: notes-api }
    spec:
      containers:
        - name: api
          image: notes-api:dev
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8000
          env:
            - { name: DATABASE_URL, value: "postgresql://notes:notes-dev-only@db:5432/notes" }
            - { name: REDIS_URL, value: "redis://cache:6379/0" }
            - { name: APP_VERSION, value: "k8s-dev" }
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: { app: notes-api }
  ports:
    - name: http
      port: 8000
      targetPort: http          # refers to the named container port | নামযুক্ত পোর্ট
```

### `web.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: { app: notes-web }
spec:
  replicas: 2
  selector:
    matchLabels: { app: notes-web }
  template:
    metadata:
      labels: { app: notes-web }
    spec:
      containers:
        - name: web
          image: notes-web:dev
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: NodePort
  selector: { app: notes-web }
  ports:
    - name: http
      port: 80
      targetPort: http
      nodePort: 30080           # kind maps localhost:8080 → 30080 (Day 082) | kind পোর্ট ম্যাপ
```

### Deploy | ডিপ্লয়

```bash
kubectl apply -f db.yaml -f cache.yaml
kubectl rollout status deploy/db && kubectl rollout status deploy/cache
kubectl apply -f api.yaml -f web.yaml
kubectl get deploy,svc,pods -o wide
```

> 💡 If `api` starts before Postgres is ready it may crash once and restart. That's fine: Kubernetes retries. Kubernetes has no `depends_on`; apps should **retry** connections. Probes (Day 090) make this clean.
> Kubernetes-এ `depends_on` নেই — অ্যাপকে retry করতে হবে।

### Test | পরীক্ষা

```bash
open http://localhost:8080 2>/dev/null || echo "Open http://localhost:8080 in your browser"
curl -s -X POST localhost:8080/api/notes -H 'Content-Type: application/json' -d '{"text":"hello from Kubernetes ☸️"}'
curl -s localhost:8080/api/notes | jq
curl -sI localhost:8080/api/notes | grep -i x-cache      # MISS → HIT
```

🎉 **notes-stack runs on Kubernetes!** | **notes-stack Kubernetes-এ চলছে!**

### Explore Services & DNS | সার্ভিস ও DNS অনুসন্ধান

```bash
kubectl get endpointslices -l kubernetes.io/service-name=api    # the pod IPs behind "api"
kubectl run dns-test --image=busybox:1.36 -it --rm --restart=Never -- sh -c '
  nslookup api; nslookup db.notes.svc.cluster.local; cat /etc/resolv.conf'

# Load balancing: which api pod answered? | কোন পড উত্তর দিল?
kubectl scale deploy/api --replicas=3
kubectl run lb-test --image=busybox:1.36 -it --rm --restart=Never -- sh -c \
  'for i in 1 2 3 4 5 6; do wget -qO- http://api:8000/version; echo; done'
```

> If your `/version` doesn't include the hostname, add `"host": socket.gethostname()` to it in `app.py`. It's very handy on Kubernetes.
> `/version`-এ হোস্টনেম যোগ করলে কোন পড উত্তর দিল বোঝা যায়।

### Pod dies → Service adapts | পড মরলে সার্ভিস মানিয়ে নেয়

```bash
kubectl get endpointslices -l kubernetes.io/service-name=api -o jsonpath='{.items[0].endpoints[*].addresses}'; echo
kubectl delete pod -l app=notes-api --wait=false
sleep 15
kubectl get endpointslices -l kubernetes.io/service-name=api -o jsonpath='{.items[0].endpoints[*].addresses}'; echo
# New IPs, same Service name: clients never noticed | নতুন IP, একই নাম
```

### ExternalName example (concept) | ExternalName উদাহরণ

```yaml
# Point "db" at RDS (Day 066) instead of an in-cluster Postgres | ক্লাস্টারের বাইরের DB
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  type: ExternalName
  externalName: notes-db.abc123.ap-south-1.rds.amazonaws.com
```

### Commit | কমিট

```bash
cd ~/notes-stack && git add k8s && git commit -m "feat(k8s): run notes-stack on Kubernetes (deployments + services)"
```

> Keep the stack running. Tomorrow you'll improve it in place.
> স্ট্যাক চালু রাখুন — আগামীকাল এটিকেই উন্নত করবেন।

---

## ✅ Exercises | অনুশীলন

1. Change `api` Service's selector to `app: wrong`. What happens to the web UI? Check the EndpointSlices. Fix it. | ভুল সিলেক্টরে কী হয়?
2. Make the `web` Service `ClusterIP` and reach it with `kubectl port-forward svc/web 8081:80`. | port-forward দিয়ে পৌঁছান।
3. Create a headless Service for `api` (`clusterIP: None`) named `api-headless` and compare `nslookup api` vs `nslookup api-headless`. | headless তুলনা।
4. Add `sessionAffinity: ClientIP` to `api`. What changes? When is it (not) a good idea? | session affinity।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. ClusterIP vs NodePort vs LoadBalancer? | পার্থক্য?
2. How does a Service know which pods to send traffic to? | সার্ভিস কীভাবে পড চেনে?
3. How does service discovery work in Kubernetes? | সার্ভিস ডিসকভারি কীভাবে?
4. What is a headless Service and when do you need it? | headless সার্ভিস কী?
5. Why do non-ready pods not receive traffic? | কেন non-ready পডে ট্রাফিক যায় না?

## 📚 Resources | রিসোর্স

- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)

---

[⬅️ Day 084](day-084-deployments.md) | [🏠 Home](../README.md) | [Day 086 ➡️](day-086-configmaps-secrets.md)
