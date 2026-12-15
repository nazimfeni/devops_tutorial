# Day 094: Network Policies | দিন ৯৪: নেটওয়ার্ক পলিসি

> 🟠 **Level:** Advanced | **Time:** ~2-3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 093](day-093-rbac.md) | [🏠 Home](../README.md) | [Day 095 ➡️](day-095-helm.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand the default "flat network" of Kubernetes and why it's risky | ডিফল্ট "সমতল নেটওয়ার্ক" ও ঝুঁকি
- Write ingress and egress NetworkPolicies with pod and namespace selectors | ingress ও egress পলিসি
- Implement **default deny + explicit allow** for notes-stack | **ডিফল্ট নিষেধ + স্পষ্ট অনুমতি**
- Test policies systematically | পলিসি পদ্ধতিগতভাবে পরীক্ষা

---

## 🌐 1. The Flat Network Problem | সমতল নেটওয়ার্কের সমস্যা

**English:** By default **every pod can talk to every other pod in every namespace**. If an attacker compromises the `web` container, they can connect straight to Postgres. In Compose (Day 037) you used an `internal` network. In Kubernetes, **NetworkPolicies** are the firewall between pods: Day 064's security groups, for pods.
**বাংলা:** ডিফল্টে **প্রতিটি পড সব namespace-এর সব পডের সাথে কথা বলতে পারে**। হ্যাকার `web` দখল করলে সরাসরি Postgres-এ যেতে পারে। **NetworkPolicy** হলো পডের মধ্যে ফায়ারওয়াল — পডের জন্য Day 064-এর সিকিউরিটি গ্রুপ।

```mermaid
flowchart LR
    T["🚦 traefik (ns traefik)"] -- "✅ 8080" --> W["web"]
    W -- "✅ 8000" --> A["api"]
    A -- "✅ 5432" --> D[("db")]
    A -- "✅ 6379" --> C[("cache")]
    W -. "❌ 5432" .-> D
    X["😈 random pod (ns default)"] -. "❌" .-> A & D & C
    ALL["all pods"] -- "✅ 53 DNS" --> DNS["CoreDNS (kube-system)"]
```

| Fact (EN) | তথ্য (বাংলা) |
|-----------|--------------|
| Policies are **enforced by the CNI plugin** (Calico, Cilium, kindnet ≥ v0.24, AWS VPC CNI with network policy enabled). Without support, they're silently ignored! | CNI প্রয়োগ করে — সমর্থন না থাকলে নিঃশব্দে উপেক্ষিত! |
| Policies are **additive allow-lists**. Once any policy selects a pod (for a direction), everything not allowed is denied | যোগ হয় এমন allow-list |
| Policies are **namespaced** and select pods **by label** | namespaced, লেবেল দিয়ে নির্বাচন |
| Return traffic of an allowed connection is allowed (stateful) | stateful |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 0: Does your CNI enforce policies? | ধাপ ০: CNI কি প্রয়োগ করে?

```bash
kubectl create namespace np-test
kubectl run target -n np-test --image=nginx:1.27-alpine --labels=app=target
kubectl expose pod target -n np-test --port=80
cat <<'EOF' | kubectl apply -n np-test -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: deny-all }
spec:
  podSelector: {}
  policyTypes: ["Ingress"]
EOF
kubectl run probe -n np-test --image=busybox:1.36 -it --rm --restart=Never -- wget -qO- -T 3 http://target || echo "BLOCKED ✅"
kubectl delete namespace np-test
```

> If you **don't** see `BLOCKED ✅`, your kind version's CNI doesn't enforce policies. Upgrade kind, or recreate the cluster with `networking: { disableDefaultCNI: true }` in `kind-config.yaml` and install **Calico** (see the Calico "kind" quickstart).
> `BLOCKED ✅` না দেখলে kind আপগ্রেড করুন বা Calico-সহ ক্লাস্টার তৈরি করুন।

### Step 1: A test toolbox | ধাপ ১: পরীক্ষার টুলবক্স

```bash
kubectl config set-context --current --namespace=notes
check() {   # check <from-label> <host:port>
  kubectl run "np-$RANDOM" -n notes --rm -i --restart=Never --image=busybox:1.36 \
    --labels="$1" -- sh -c "nc -z -w 3 ${2%:*} ${2#*:} && echo '✅ OPEN  $1 → $2' || echo '❌ BLOCKED $1 → $2'" 2>/dev/null | grep -E 'OPEN|BLOCKED'
}
# Before any policy: everything open | পলিসির আগে সব খোলা
check app=notes-web db:5432
check app=random    api:8000
```

> The helper starts a throwaway pod **with the label of the role you want to test** (pretending to be `web`, `api`, or a stranger). NetworkPolicies match on labels, so this simulates each component.
> হেল্পার নির্দিষ্ট লেবেলসহ অস্থায়ী পড চালায় — লেবেল দিয়েই পলিসি মেলে।

### Step 2: Default deny (ingress + egress) | ধাপ ২: ডিফল্ট নিষেধ

`netpol.yaml`
```yaml
# 1. Deny everything in and out of every pod in "notes" | সব ঢোকা-বেরোনো নিষেধ
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: notes
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
---
# 2. Allow DNS for everyone (otherwise nothing resolves!) | DNS অনুমতি
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: notes
spec:
  podSelector: {}
  policyTypes: ["Egress"]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: kube-system }
          podSelector:
            matchLabels: { k8s-app: kube-dns }
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
---
# 3. Traefik → web | ইনগ্রেস কন্ট্রোলার → web
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-ingress
  namespace: notes
spec:
  podSelector:
    matchLabels: { app: notes-web }
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: traefik }
      ports:
        - { protocol: TCP, port: 8080 }
  egress:
    - to:
        - podSelector:
            matchLabels: { app: notes-api }
      ports:
        - { protocol: TCP, port: 8000 }
---
# 4. web (and in-namespace jobs) → api; api → db & cache | web → api → db/cache
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api
  namespace: notes
spec:
  podSelector:
    matchLabels: { app: notes-api }
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: notes-web }
        - podSelector:
            matchLabels: { app: notes-seed }     # the seed Job, if you label it | seed Job
      ports:
        - { protocol: TCP, port: 8000 }
  egress:
    - to:
        - podSelector:
            matchLabels: { app: db }
      ports:
        - { protocol: TCP, port: 5432 }
    - to:
        - podSelector:
            matchLabels: { app: cache }
      ports:
        - { protocol: TCP, port: 6379 }
---
# 5. db accepts only api (+ backup job) | db শুধু api থেকে
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db
  namespace: notes
spec:
  podSelector:
    matchLabels: { app: db }
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: notes-api }
        - podSelector:
            matchLabels: { app: db-backup }
      ports:
        - { protocol: TCP, port: 5432 }
---
# 6. cache accepts only api | cache শুধু api থেকে
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cache
  namespace: notes
spec:
  podSelector:
    matchLabels: { app: cache }
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: notes-api }
      ports:
        - { protocol: TCP, port: 6379 }
---
# 7. backup job → db | ব্যাকআপ জব → db
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-backup
  namespace: notes
spec:
  podSelector:
    matchLabels: { app: db-backup }
  policyTypes: ["Egress"]
  egress:
    - to:
        - podSelector:
            matchLabels: { app: db }
      ports:
        - { protocol: TCP, port: 5432 }
```

> 📝 The policies need pods with labels `app: db-backup` and `app: notes-seed`. Add `metadata.labels` to the CronJob's **pod template** (`jobTemplate.spec.template.metadata.labels: { app: db-backup }`) and to the seed Job's template.
> CronJob ও seed Job-এর পড টেমপ্লেটে লেবেল যোগ করুন।

```bash
cd ~/notes-stack/k8s && kubectl apply -f netpol.yaml
kubectl get networkpolicy
```

### Step 3: Verify, systematically | ধাপ ৩: পদ্ধতিগত যাচাই

```bash
echo "--- should be OPEN | খোলা থাকা উচিত"
check app=notes-web api:8000
check app=notes-api db:5432
check app=notes-api cache:6379
echo "--- should be BLOCKED | বন্ধ থাকা উচিত"
check app=notes-web db:5432
check app=notes-web cache:6379
check app=random    api:8000
check app=random    db:5432
check app=notes-api example.com:443        # no internet egress for api ✅

echo "--- the real app still works | আসল অ্যাপ চলছে"
curl -s http://notes.localtest.me:8080/api/notes | jq length
```

**Expected | প্রত্যাশিত:**
```
✅ OPEN    app=notes-web → api:8000
✅ OPEN    app=notes-api → db:5432
✅ OPEN    app=notes-api → cache:6379
❌ BLOCKED app=notes-web → db:5432
❌ BLOCKED app=notes-web → cache:6379
❌ BLOCKED app=random → api:8000
❌ BLOCKED app=random → db:5432
❌ BLOCKED app=notes-api → example.com:443
```

> 🐞 **Debug tips | ডিবাগ টিপস:** forgot DNS? Everything "fails" with name resolution errors. Wrong label? `kubectl get pods --show-labels`. Probes failing? Most CNIs always allow the node (kubelet) to reach pods, but check your CNI's docs. Cilium's **Hubble** UI shows dropped flows visually.
> DNS ভুলে গেলে সব ব্যর্থ হয়; লেবেল যাচাই করুন।

### Selector logic: a common trap | সিলেক্টর লজিক: একটি সাধারণ ফাঁদ

```yaml
ingress:
  - from:
      - namespaceSelector: { matchLabels: { team: a } }   # item 1
      - podSelector:       { matchLabels: { app: x } }    # item 2 → OR (two separate peers)
---
ingress:
  - from:
      - namespaceSelector: { matchLabels: { team: a } }
        podSelector:       { matchLabels: { app: x } }    # same item → AND (pods app=x IN ns team=a)
```
**English:** One leading `-` (a list item) per peer. Two selectors in the **same item** means AND; separate items mean OR.
**বাংলা:** একই আইটেমে দুটি সিলেক্টর = AND; আলাদা আইটেম = OR।

### Commit | কমিট

```bash
git -C ~/notes-stack add k8s && git -C ~/notes-stack commit -m "feat(k8s): zero-trust network policies"
```

## 🚀 2. Beyond Standard NetworkPolicy | স্ট্যান্ডার্ডের বাইরে

| Feature | Tool |
|---------|------|
| L7 rules (allow `GET /api/*` only), DNS-name egress (`*.amazonaws.com`) | **Cilium** NetworkPolicy, service mesh (Day 099) |
| Cluster-wide admin policies that namespaces can't override | `AdminNetworkPolicy` (SIG Network, evolving), Calico GlobalNetworkPolicy |
| mTLS identity-based authorization | Service mesh (Day 099) |

---

## ✅ Exercises | অনুশীলন

1. Allow the api egress to `0.0.0.0/0` on 443 **except** private ranges (`ipBlock` with `except`). When would the API need this? | ipBlock ও except।
2. Add a policy so Prometheus in namespace `monitoring` (Month 6) can scrape `api` on port 8000. | Prometheus-এর জন্য অনুমতি।
3. Use the AND/OR trap deliberately: write a policy that you *think* allows only `monitoring/prometheus` but actually allows all of `monitoring`. Then fix it. | AND/OR ফাঁদ।
4. Draw your notes-stack policy diagram and add it to the repo README. | ডায়াগ্রাম আঁকুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What's the default network behavior between pods? | পডের মধ্যে ডিফল্ট নেটওয়ার্ক আচরণ?
2. Who enforces NetworkPolicies? | কে প্রয়োগ করে?
3. Why do you need a DNS egress rule after default-deny? | কেন DNS নিয়ম লাগে?
4. How do you allow traffic from another namespace? | অন্য namespace থেকে অনুমতি?
5. NetworkPolicy vs security groups vs service mesh authorization? | তুলনা করুন।

## 📚 Resources | রিসোর্স

- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [NetworkPolicy editor (Cilium)](https://editor.networkpolicy.io/)
- [Kubernetes network policy recipes](https://github.com/ahmetb/kubernetes-network-policy-recipes)

---

[⬅️ Day 093](day-093-rbac.md) | [🏠 Home](../README.md) | [Day 095 ➡️](day-095-helm.md)
