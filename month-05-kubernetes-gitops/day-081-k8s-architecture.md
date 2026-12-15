# Day 081: Container Orchestration & Kubernetes Architecture | দিন ৮১: কন্টেইনার অর্কেস্ট্রেশন ও Kubernetes আর্কিটেকচার

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 080](../month-04-cloud-terraform/day-080-month4-project.md) | [🏠 Home](../README.md) | [Day 082 ➡️](day-082-local-cluster-kubectl.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain why we need container orchestration | কেন কন্টেইনার অর্কেস্ট্রেশন দরকার
- Describe the Kubernetes control plane and worker node components | কন্ট্রোল প্লেন ও ওয়ার্কার নোডের উপাদান
- Understand the declarative model and reconciliation loops | ডিক্লারেটিভ মডেল ও রিকনসিলিয়েশন লুপ
- Follow what happens when you run `kubectl apply` | `kubectl apply` চালালে কী ঘটে

---

## 🤔 1. Why Orchestration? | কেন অর্কেস্ট্রেশন?

**English:** On Day 080 you ran containers with `docker run` in user data, and an ASG replaced **whole VMs** to update or heal. It works, but it's coarse: one app per VM, minutes to roll out, and no smart packing. Real platforms run **hundreds of services** on **shared machines**. Someone must decide:
- Where each container runs
- How to restart it, scale it and update it with zero downtime
- How containers find each other
- How config and secrets are injected

That "someone" is a **container orchestrator**.

**বাংলা:** Day 080-এ `docker run` দিয়ে কন্টেইনার চালিয়েছেন আর ASG **পুরো VM** বদলে আপডেট/হিলিং করেছে — কাজ করে, কিন্তু মোটা দাগের: প্রতি VM-এ একটি অ্যাপ, রোলআউটে মিনিট লাগে। বাস্তব প্ল্যাটফর্ম **শেয়ার্ড মেশিনে শত শত সার্ভিস** চালায়। কাউকে ঠিক করতে হয়:
- কোন কন্টেইনার কোথায় চলবে
- কীভাবে রিস্টার্ট, স্কেল ও শূন্য ডাউনটাইমে আপডেট হবে
- কন্টেইনাররা একে অপরকে কীভাবে খুঁজবে
- কনফিগ ও সিক্রেট কীভাবে দেওয়া হবে

সেই "কেউ" হলো **কন্টেইনার অর্কেস্ট্রেটর**।

| Need (EN) | প্রয়োজন (বাংলা) | Kubernetes feature (Day) |
|-----------|-----------------|--------------------------|
| Schedule containers onto machines | মেশিনে কন্টেইনার বসানো | Scheduler (081) |
| Keep N copies running, self-heal | N টি কপি চালু রাখা | Deployments (084), probes (090) |
| Stable network names & load balancing | স্থির নাম ও লোড ব্যালান্সিং | Services (085), Ingress (088) |
| Rolling updates & rollback | রোলিং আপডেট ও রোলব্যাক | Deployments (084) |
| Config & secrets | কনফিগ ও সিক্রেট | ConfigMaps/Secrets (086) |
| Persistent storage | স্থায়ী স্টোরেজ | PV/PVC (087) |
| Autoscaling | অটোস্কেলিং | HPA, Cluster Autoscaler (092) |
| Multi-tenancy & security | মাল্টি-টেন্যান্সি ও নিরাপত্তা | Namespaces, RBAC, NetworkPolicies (089, 093, 094) |

### Orchestrators | অর্কেস্ট্রেটর

| Tool | Notes |
|------|-------|
| **Kubernetes (K8s)** | The industry standard. Born at Google (Borg), CNCF since 2015. Runs everywhere: EKS, AKS, GKE, on-prem ⭐ |
| Docker Swarm | Simple, built into Docker; small community today |
| HashiCorp Nomad | Simple, schedules containers + VMs + binaries |
| AWS ECS | AWS-only, simpler than K8s, great with Fargate |

## 🏗️ 2. Kubernetes Architecture | Kubernetes আর্কিটেকচার

```mermaid
flowchart TB
    U["👩‍💻 kubectl / CI / Argo CD"] -- "HTTPS (REST)" --> API
    subgraph CP["🧠 Control plane"]
        API["kube-apiserver<br/>the only front door"]
        ETCD[("etcd<br/>cluster state (key-value)")]
        SCH["kube-scheduler<br/>picks a node for new pods"]
        CM["kube-controller-manager<br/>reconciliation loops"]
        CCM["cloud-controller-manager<br/>LBs, volumes, nodes (cloud)"]
        API <--> ETCD
        SCH <--> API
        CM <--> API
        CCM <--> API
    end
    subgraph N1["🖥️ Worker node 1"]
        K1["kubelet<br/>runs pods via containerd"] --> P1["📦 Pod"] & P2["📦 Pod"]
        KP1["kube-proxy / CNI<br/>service networking"]
    end
    subgraph N2["🖥️ Worker node 2"]
        K2["kubelet"] --> P3["📦 Pod"]
        KP2["kube-proxy / CNI"]
    end
    K1 <--> API
    K2 <--> API
```

| Component | Role (EN) | ভূমিকা (বাংলা) |
|-----------|-----------|----------------|
| **kube-apiserver** | REST API; validates, authenticates, authorizes, stores objects. **Everything talks to it** | সবকিছু এর সাথে কথা বলে |
| **etcd** | Distributed key-value store holding the **entire cluster state**. Back it up! | পুরো ক্লাস্টারের অবস্থা |
| **kube-scheduler** | Chooses the best node for each unscheduled pod (resources, affinity, taints) | পডের জন্য নোড বাছাই |
| **kube-controller-manager** | Runs controllers (Deployment, ReplicaSet, Node, Job…) that drive actual → desired | কাঙ্ক্ষিত অবস্থায় আনা |
| **cloud-controller-manager** | Talks to the cloud: creates load balancers, attaches disks | ক্লাউডের সাথে যোগাযোগ |
| **kubelet** | Agent on every node; makes sure the pods assigned to it are running and healthy | প্রতিটি নোডের এজেন্ট |
| **Container runtime** | Actually runs containers (**containerd**, CRI-O). Docker images work everywhere | কন্টেইনার চালায় |
| **kube-proxy / CNI plugin** | Pod networking and Service routing (iptables/IPVS/eBPF: Calico, Cilium) | নেটওয়ার্কিং |

> 💡 On **managed Kubernetes** (EKS, AKS, GKE: Day 097) the cloud runs the control plane for you. You only manage worker nodes, or not even those (Fargate, Autopilot, EKS Auto Mode).
> ম্যানেজড Kubernetes-এ কন্ট্রোল প্লেন ক্লাউড চালায়।

## 🔁 3. Declarative Model & Reconciliation | ডিক্লারেটিভ মডেল ও রিকনসিলিয়েশন

**English:** You never say "start 3 containers". You submit a **desired state** ("I want 3 replicas of image X"). Controllers **continuously** compare desired vs actual and act on the difference, forever. This is the same idea as Terraform and Ansible (Day 056), but **always running**.
**বাংলা:** আপনি কখনো বলেন না "৩টি কন্টেইনার চালাও" — আপনি **কাঙ্ক্ষিত অবস্থা** জমা দেন। কন্ট্রোলাররা **নিরন্তর** কাঙ্ক্ষিত বনাম বাস্তব তুলনা করে পার্থক্য মেটায় — Terraform/Ansible-এর মতো, কিন্তু **সবসময় চলমান**।

```mermaid
flowchart LR
    D["📄 Desired (spec)<br/>replicas: 3"] --> C{"🔁 Controller loop<br/>observe → diff → act"}
    A["👀 Actual (status)<br/>2 running (one node died)"] --> C
    C -- "create 1 pod" --> A
```

### Every object has `spec` and `status` | প্রতিটি অবজেক্টে `spec` ও `status`

```yaml
apiVersion: apps/v1          # API group/version
kind: Deployment             # object type
metadata:                    # name, namespace, labels
  name: web
spec:                        # DESIRED: written by you | আপনি লেখেন
  replicas: 3
status:                      # ACTUAL: written by Kubernetes | Kubernetes লেখে
  readyReplicas: 2
```

## 🎬 4. What Happens on `kubectl apply`? | `kubectl apply` চালালে কী ঘটে?

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as API server
    participant E as etcd
    participant D as Deployment controller
    participant R as ReplicaSet controller
    participant S as Scheduler
    participant K as kubelet (node 2)
    U->>A: apply Deployment (replicas 3)
    A->>A: authn → authz (RBAC) → admission → validation
    A->>E: store Deployment
    D->>A: watch: new Deployment → create ReplicaSet
    R->>A: watch: new ReplicaSet → create 3 Pods (no node yet)
    S->>A: watch: unscheduled Pods → bind Pod-1 to node 2 ...
    K->>A: watch: Pod-1 assigned to me
    K->>K: pull image, start container (containerd), run probes
    K->>A: update Pod status: Running ✅
```

**English:** Nothing talks directly to anything else. Every component **watches the API server** and reacts. That's why Kubernetes is so extensible: you can add your own controllers (**operators**, Day 091).
**বাংলা:** কেউ সরাসরি অন্য কারো সাথে কথা বলে না — প্রতিটি উপাদান **API সার্ভারকে watch** করে প্রতিক্রিয়া দেখায়। এজন্যই Kubernetes এত সম্প্রসারণযোগ্য (নিজস্ব কন্ট্রোলার = **operator**)।

## 🧱 5. Core Objects Map (this month) | মূল অবজেক্টের মানচিত্র

```mermaid
flowchart TB
    ING["🌐 Ingress / Gateway (088)"] --> SVC["🔀 Service (085)"]
    SVC --> POD
    DEP["📋 Deployment (084)"] --> RS["ReplicaSet"] --> POD["📦 Pod (083)<br/>1+ containers"]
    STS["StatefulSet (091)"] --> POD
    CM["⚙️ ConfigMap / 🔐 Secret (086)"] -.-> POD
    PVC["💾 PVC (087)"] -.-> POD
    HPA["📈 HPA (092)"] -.-> DEP
    NS["🏷️ Namespace (089): wraps them all"]
```

---

## 🛠️ Hands-on Lab: Explore Without a Cluster | হাতে-কলমে: ক্লাস্টার ছাড়াই অনুসন্ধান

**English:** Tomorrow you'll build a cluster. Today, map Docker Compose concepts you already know onto Kubernetes. Fill in this table for `notes-stack/compose.yaml`:
**বাংলা:** আগামীকাল ক্লাস্টার বানাবেন। আজ আপনার জানা Docker Compose ধারণাগুলো Kubernetes-এ ম্যাপ করুন:

| Compose (`compose.yaml`) | Kubernetes equivalent |
|--------------------------|-----------------------|
| `services.api` (image, command, env) | **Deployment** (pod template) |
| `deploy.replicas: 3` | `spec.replicas: 3` |
| Service name DNS (`http://api:8000`) | **Service** `api` (ClusterIP) |
| `ports: ["8080:8080"]` | **Service** type NodePort/LoadBalancer, or **Ingress** |
| `environment:` / `.env` | **ConfigMap** / **Secret** |
| `volumes: pgdata:` | **PersistentVolumeClaim** |
| `healthcheck:` | **readiness/liveness probes** |
| `depends_on` | ❌ No direct equivalent: apps must **retry** (probes, init containers) |
| `networks: backend: internal` | **NetworkPolicy** |
| `restart: unless-stopped` | Default: controllers always restart |

### Read real manifests | বাস্তব ম্যানিফেস্ট পড়ুন

**English:** Open the [Kubernetes examples](https://github.com/kubernetes/examples) and the [podinfo](https://github.com/stefanprodan/podinfo/tree/master/kustomize) manifests. For each file, identify `apiVersion`, `kind`, `metadata`, `spec`, labels and selectors.
**বাংলা:** উদাহরণ ম্যানিফেস্টগুলো খুলে প্রতিটির `apiVersion`, `kind`, `metadata`, `spec`, label ও selector চিহ্নিত করুন।

---

## ✅ Exercises | অনুশীলন

1. Which component would you suspect if: (a) new pods stay `Pending` forever; (b) `kubectl` times out; (c) pods on one node never start? | কোন উপাদানে সমস্যা?
2. Why is etcd backup critical, and why does managed K8s make you worry less about it? | etcd ব্যাকআপ কেন জরুরি?
3. Explain "reconciliation loop" to a non-technical friend in two sentences (English and Bangla). | দুই বাক্যে ব্যাখ্যা করুন।
4. When would ECS or plain VMs + ASG be a better choice than Kubernetes? | কখন Kubernetes নয়?

<details><summary>💡 Solutions | সমাধান</summary>

1. (a) Scheduler / no node has enough resources (check `kubectl describe pod` events); (b) API server (or network/kubeconfig); (c) kubelet / container runtime / CNI on that node.
2. etcd **is** the cluster state; losing it means losing every object definition. Managed services run, replicate and back up the control plane for you.
3. EN: "You tell the system what you want; it keeps checking reality and fixing any difference, forever." BN: "আপনি সিস্টেমকে বলেন কী চান; সে নিরন্তর বাস্তবতা দেখে পার্থক্য ঠিক করতে থাকে।"
4. Small team, few services, AWS-only, no need for portability: ECS/Fargate or VMs are simpler and cheaper to operate.
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Describe the Kubernetes control plane components. | কন্ট্রোল প্লেনের উপাদান বর্ণনা করুন।
2. What does the kubelet do? | kubelet কী করে?
3. What is etcd and why is it important? | etcd কী ও কেন জরুরি?
4. Explain what happens when you create a Deployment. | Deployment তৈরি করলে কী ঘটে?
5. What does "declarative" mean in Kubernetes? | "ডিক্লারেটিভ" মানে কী?

## 📚 Resources | রিসোর্স

- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) (advanced)
- [The Illustrated Children's Guide to Kubernetes](https://www.cncf.io/phippy/)

---

[⬅️ Day 080](../month-04-cloud-terraform/day-080-month4-project.md) | [🏠 Home](../README.md) | [Day 082 ➡️](day-082-local-cluster-kubectl.md)
