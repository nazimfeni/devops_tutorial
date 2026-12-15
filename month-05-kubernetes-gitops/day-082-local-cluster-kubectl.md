# Day 082: Local Cluster (kind) & kubectl | দিন ৮২: লোকাল ক্লাস্টার (kind) ও kubectl

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 081](day-081-k8s-architecture.md) | [🏠 Home](../README.md) | [Day 083 ➡️](day-083-pods.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Create a multi-node local cluster with **kind** | **kind** দিয়ে মাল্টি-নোড লোকাল ক্লাস্টার
- Install and configure `kubectl`, contexts and kubeconfig | `kubectl`, কনটেক্সট ও kubeconfig
- Master the essential `kubectl` commands and output formats | জরুরি `kubectl` কমান্ড
- Set up productivity tools (completion, aliases, k9s, kubectx) | প্রোডাক্টিভিটি টুল

---

## 🧪 1. Local Cluster Options | লোকাল ক্লাস্টারের বিকল্প

| Tool | How it runs | Best for |
|------|-------------|----------|
| **kind** (Kubernetes IN Docker) | Each node is a Docker container | Multi-node, CI, fast create/delete ⭐ **our choice** |
| **minikube** | VM or container, many addons | Beginners, addons (`minikube addons enable ingress`) |
| **k3d / k3s** | Lightweight K3s in Docker | Low-resource machines, edge |
| **Docker Desktop / Rancher Desktop / OrbStack** | Built-in single node | Convenience |

**English:** All of them run **real, conformant Kubernetes**. What you learn transfers to EKS/AKS/GKE.
**বাংলা:** সবগুলোই **আসল, কনফর্ম্যান্ট Kubernetes** চালায় — যা শিখবেন তা EKS/AKS/GKE-তেও কাজে লাগবে।

**Requirements | প্রয়োজন:** Docker running (Day 030), ~4 GB free RAM, Linux/macOS/WSL2.

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Install the tools | ধাপ ১: টুল ইনস্টল

```bash
# kubectl (Linux amd64) | kubectl
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl && rm kubectl
kubectl version --client

# kind (check the latest release on GitHub) | সর্বশেষ রিলিজ দেখে নিন
KIND_VERSION=$(curl -s https://api.github.com/repos/kubernetes-sigs/kind/releases/latest | grep -oP '"tag_name": "\K[^"]+')
curl -Lo kind "https://kind.sigs.k8s.io/dl/${KIND_VERSION}/kind-linux-amd64"
sudo install -m 0755 kind /usr/local/bin/kind && rm kind
kind version

# Helm (used from Day 088, explained on Day 095) | Helm
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```
> macOS: `brew install kubectl kind helm`.

### Step 2: Create a 3-node cluster | ধাপ ২: ৩-নোডের ক্লাস্টার

```bash
mkdir -p ~/k8s-course && cd ~/k8s-course
```

`kind-config.yaml`
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: course
nodes:
  - role: control-plane
    extraPortMappings:            # laptop:8080 → node:30080 (used by NodePort/Ingress later)
      - containerPort: 30080
        hostPort: 8080
      - containerPort: 30443
        hostPort: 8443
  - role: worker
  - role: worker
```

```bash
kind create cluster --config kind-config.yaml      # ~1–2 min
kubectl cluster-info --context kind-course
kubectl get nodes -o wide
# NAME                   STATUS   ROLES           VERSION
# course-control-plane   Ready    control-plane   v1.3x.x
# course-worker          Ready    <none>          v1.3x.x
# course-worker2         Ready    <none>          v1.3x.x
docker ps --format '{{.Names}}'                   # each node is a container! | প্রতিটি নোড একটি কন্টেইনার
```

### Step 3: See the control plane | ধাপ ৩: কন্ট্রোল প্লেন দেখুন

```bash
kubectl get pods -n kube-system -o wide
# etcd-…, kube-apiserver-…, kube-scheduler-…, kube-controller-manager-…  ← Day 081 in real life
# coredns-… (cluster DNS), kube-proxy-… (one per node), kindnet-… (CNI)
kubectl get --raw='/readyz?verbose' | tail -3
```

### Step 4: kubeconfig & contexts | ধাপ ৪: kubeconfig ও কনটেক্সট

```bash
kubectl config view --minify          # current cluster, user, namespace
kubectl config get-contexts
kubectl config current-context        # kind-course
# Later you'll also have EKS (Day 097): switch with | পরে EKS-ও থাকবে
# kubectl config use-context kind-course
```

```mermaid
flowchart LR
    KC["📄 ~/.kube/config"] --> C1["context kind-course<br/>= cluster + user + namespace"]
    KC --> C2["context eks-notes (Day 097)"]
    C1 --> CL1["cluster: https://127.0.0.1:xxxxx"]
    C2 --> CL2["cluster: https://xxxx.eks.amazonaws.com"]
```

> ⚠️ **The #1 production accident:** running a command against the **wrong context**. Show the context in your shell prompt (kube-ps1 / starship) and use read-only users for prod.
> সবচেয়ে বড় দুর্ঘটনা: **ভুল কনটেক্সটে** কমান্ড চালানো — প্রম্পটে কনটেক্সট দেখান।

### Step 5: Essential kubectl | ধাপ ৫: জরুরি kubectl

```bash
# Create something quickly (imperative, for learning only) | দ্রুত তৈরি (শুধু শেখার জন্য)
kubectl create deployment hello --image=nginxdemos/hello --replicas=2
kubectl expose deployment hello --port=80

# READ | পড়া
kubectl get pods                       # list
kubectl get pods -o wide               # + node & IP
kubectl get deploy,rs,pods,svc         # several kinds
kubectl get pods -l app=hello          # by label | লেবেল দিয়ে
kubectl get pods -A                    # all namespaces
kubectl get pods -w                    # watch (Ctrl+C)
kubectl describe pod <name>            # details + EVENTS (debug here first!) | ইভেন্ট দেখুন
kubectl logs deploy/hello              # logs (-f follow, --previous after a crash)
kubectl get pod <name> -o yaml         # full object incl. status
kubectl get pods -o jsonpath='{.items[*].status.podIP}'; echo
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName

# INTERACT | যোগাযোগ
kubectl exec -it deploy/hello -- sh    # shell inside a container
kubectl port-forward svc/hello 9090:80 # then: curl localhost:9090 (another terminal)

# LEARN THE API | API শিখুন
kubectl api-resources | head -20       # every kind + short names (po, deploy, svc, cm…)
kubectl explain deployment.spec.strategy
kubectl explain pod.spec.containers --recursive | less

# GENERATE YAML (best trick!) | YAML তৈরি
kubectl create deployment web --image=nginx:1.27 --dry-run=client -o yaml > web.yaml

# DELETE | মুছুন
kubectl delete deployment hello && kubectl delete service hello
```

| Imperative (`kubectl create/run/scale`) | Declarative (`kubectl apply -f`) ⭐ |
|----------------------------------------|-----------------------------------|
| Quick experiments | Everything real: files in Git, reviewed, reproducible |
| No record of what you did | `kubectl diff -f` shows changes before applying |

```bash
kubectl apply -f web.yaml
sed -i 's/nginx:1.27/nginx:1.27-alpine/' web.yaml
kubectl diff -f web.yaml               # preview (like terraform plan!) | প্রিভিউ
kubectl apply -f web.yaml
kubectl delete -f web.yaml
```

### Step 6: Productivity | ধাপ ৬: প্রোডাক্টিভিটি

```bash
# Completion + short alias | অটো-কমপ্লিশন ও শর্ট অ্যালিয়াস
cat >> ~/.bashrc <<'EOF'
source <(kubectl completion bash)
alias k=kubectl
complete -o default -F __start_kubectl k
export KUBE_EDITOR="code --wait"   # or nano
EOF
source ~/.bashrc
k get no

# Optional tools | ঐচ্ছিক টুল
# k9s:      terminal UI: https://k9scli.io (brew install k9s / webinstall)
# kubectx:  fast context/namespace switching: kubectx, kubens
# stern:    tail logs from many pods: stern hello
```

### Cluster lifecycle | ক্লাস্টারের জীবনচক্র

```bash
kind get clusters
# kind delete cluster --name course     # delete everything (we'll keep it for the month!)
```

> 💡 Keep the `course` cluster for the whole month. If your laptop reboots, Docker restarts the node containers automatically. If the cluster ever breaks, delete it and recreate it in 2 minutes.
> পুরো মাস `course` ক্লাস্টার রাখুন; ভেঙে গেলে মুছে ২ মিনিটে আবার বানান।

---

## ✅ Exercises | অনুশীলন

1. Find which node each `hello` pod runs on, then `docker exec` into that **node container** and run `crictl ps`. | নোডে ঢুকে `crictl ps` চালান।
2. Use `kubectl explain` to find the field that sets a container's working directory. | working directory-র ফিল্ড।
3. Print all pod names and their images in all namespaces with `-o custom-columns`. | সব পড ও ইমেজ প্রিন্ট।
4. Create a second cluster `kind create cluster --name scratch`, switch contexts between them, then delete it. | দ্বিতীয় ক্লাস্টার ও কনটেক্সট বদল।

<details><summary>💡 Solutions | সমাধান</summary>

```bash
# 1
kubectl get pods -l app=hello -o wide
docker exec -it course-worker crictl ps
# 2
kubectl explain pod.spec.containers.workingDir
# 3
kubectl get pods -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,IMAGE:.spec.containers[*].image
# 4
kind create cluster --name scratch && kubectl config use-context kind-course && kind delete cluster --name scratch
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is a kubeconfig context? | kubeconfig কনটেক্সট কী?
2. `kubectl apply` vs `kubectl create`? | পার্থক্য?
3. How do you debug a pod that isn't starting? (first 3 commands) | পড চালু না হলে প্রথম ৩টি কমান্ড?
4. What is `kubectl port-forward` useful for? | port-forward কেন?
5. kind vs minikube vs a managed cluster: when do you use each? | কখন কোনটি?

## 📚 Resources | রিসোর্স

- [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [kubectl cheat sheet](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [k9s](https://k9scli.io/)

---

[⬅️ Day 081](day-081-k8s-architecture.md) | [🏠 Home](../README.md) | [Day 083 ➡️](day-083-pods.md)
