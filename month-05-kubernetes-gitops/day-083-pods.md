# Day 083: Pods | দিন ৮৩: পড

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 082](day-082-local-cluster-kubectl.md) | [🏠 Home](../README.md) | [Day 084 ➡️](day-084-deployments.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand what a Pod is and why it's the smallest deployable unit | পড কী ও কেন সবচেয়ে ছোট একক
- Write Pod manifests: containers, ports, env, commands, labels | পড ম্যানিফেস্ট লেখা
- Use multi-container patterns: sidecar and init containers | সাইডকার ও init কন্টেইনার
- Debug common failures: `ImagePullBackOff`, `CrashLoopBackOff`, `Pending` | সাধারণ ত্রুটি ডিবাগ
- Run the notes API image inside the cluster | ক্লাস্টারে notes API চালানো

---

## 📦 1. What is a Pod? | পড কী?

**English:** A **Pod** is one or more containers that are **always scheduled together on the same node** and **share** a network namespace (one IP, `localhost` between them) and volumes. Kubernetes never runs a bare container; it runs pods.
**বাংলা:** **পড** হলো এক বা একাধিক কন্টেইনার, যারা **সবসময় একই নোডে একসাথে** চলে এবং নেটওয়ার্ক (একটি IP, নিজেদের মধ্যে `localhost`) ও ভলিউম **শেয়ার** করে। Kubernetes কখনো খালি কন্টেইনার চালায় না — পড চালায়।

```mermaid
flowchart LR
    subgraph POD["📦 Pod 10.244.1.7"]
        C1["🐍 app container :8000"]
        C2["📜 log-shipper sidecar"]
        V[("📁 shared volume /var/log/app")]
        C1 --- V --- C2
        C1 <-. "localhost" .-> C2
    end
```

| Fact (EN) | তথ্য (বাংলা) |
|-----------|--------------|
| Pods are **ephemeral**: when one dies it's replaced by a **new** pod with a new IP | পড ক্ষণস্থায়ী: নতুন পড, নতুন IP |
| You rarely create pods directly; **Deployments** create them (Day 084) | সরাসরি পড কম তৈরি হয় |
| One main process per container; pods group **tightly coupled** helpers | একসাথে জড়িত সাহায্যকারী কন্টেইনার |

### Pod lifecycle | পডের জীবনচক্র

```mermaid
stateDiagram-v2
    [*] --> Pending: accepted, waiting for node / image pull
    Pending --> Running: containers started
    Running --> Succeeded: all exited 0 (Jobs)
    Running --> Failed: exited non-zero, no restart
    Running --> Running: container restarted (restartPolicy)
```

| Common status | Meaning (EN) | অর্থ (বাংলা) |
|---------------|--------------|--------------|
| `Pending` | Not scheduled (no resources / no matching node) | নোড পায়নি |
| `ContainerCreating` | Pulling image, mounting volumes | ইমেজ টানছে |
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name/tag or no registry access | ইমেজ টানতে ব্যর্থ |
| `CrashLoopBackOff` | Container keeps exiting; K8s backs off restarts (10s, 20s, 40s… 5 min) | বারবার ক্র্যাশ |
| `OOMKilled` | Exceeded memory limit (Day 089) | মেমরি সীমা পার |
| `Running` but not `READY` | Readiness probe failing (Day 090) | প্রস্তুত নয় |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
mkdir -p ~/k8s-course/day83 && cd ~/k8s-course/day83
kubectl config use-context kind-course
```

### Part 1: Your first Pod manifest | পর্ব ১: প্রথম পড ম্যানিফেস্ট

`redis-pod.yaml`
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis
  labels:                 # key/value tags used by selectors | সিলেক্টর যে ট্যাগ ব্যবহার করে
    app: redis
    tier: cache
  annotations:            # non-identifying metadata | অ-শনাক্তকারী তথ্য
    owner: "team-notes"
spec:
  containers:
    - name: redis
      image: redis:7-alpine
      ports:
        - containerPort: 6379
      args: ["--save", "", "--appendonly", "no"]   # cache only, no persistence
```

```bash
kubectl apply -f redis-pod.yaml
kubectl get pod redis -o wide --show-labels
kubectl describe pod redis | sed -n '/Events/,$p'     # scheduled → pulling → created → started
kubectl exec -it redis -- redis-cli ping               # PONG
kubectl logs redis | tail -3
```

### Part 2: Run the notes API in the cluster | পর্ব ২: ক্লাস্টারে notes API

**English:** Build your Month 2 images and **load them into kind**. The nodes are containers that can't see your laptop's Docker images otherwise.
**বাংলা:** Month 2-এর ইমেজ বিল্ড করে **kind-এ লোড** করুন — না হলে নোডগুলো আপনার ল্যাপটপের ইমেজ দেখতে পায় না।

```bash
cd ~/notes-stack
docker build -t notes-api:dev ./api
docker build -t notes-web:dev ./web
kind load docker-image notes-api:dev notes-web:dev --name course
docker exec course-worker crictl images | grep notes     # now on the nodes ✅
cd ~/k8s-course/day83
```

`api-pod.yaml`
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: notes-api
  labels:
    app: notes-api
spec:
  containers:
    - name: api
      image: notes-api:dev
      imagePullPolicy: IfNotPresent   # use the loaded image, don't try a registry
      ports:
        - containerPort: 8000
      env:
        - name: APP_VERSION
          value: "dev-pod"
        - name: SKIP_DB_INIT          # no database yet (Day 085) | এখনো DB নেই
          value: "1"
        - name: POD_NAME              # Downward API: info about the pod itself
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
```

```bash
kubectl apply -f api-pod.yaml
kubectl wait --for=condition=Ready pod/notes-api --timeout=60s
kubectl port-forward pod/notes-api 8000:8000 &
curl -s localhost:8000/version; echo        # {"version":"dev-pod",...} 🎉
kill %1
kubectl exec notes-api -- env | grep -E 'POD_NAME|APP_VERSION'
```

### Part 3: Sidecar + init container | পর্ব ৩: সাইডকার ও init কন্টেইনার

`multi-pod.yaml`
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-helpers
spec:
  volumes:
    - name: html
      emptyDir: {}                     # scratch volume shared by containers | শেয়ার্ড অস্থায়ী ভলিউম
  initContainers:                      # run to completion BEFORE app containers | আগে চলে শেষ হয়
    - name: render-page
      image: busybox:1.36
      command: ["sh", "-c", "echo \"<h1>Rendered at $(date) by init</h1>\" > /work/index.html"]
      volumeMounts:
        - name: html
          mountPath: /work
  containers:
    - name: web
      image: nginx:1.27-alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html
    - name: refresher                  # sidecar: keeps updating the page | সাইডকার
      image: busybox:1.36
      command: ["sh", "-c", "while true; do date >> /work/index.html; echo '<br>' >> /work/index.html; sleep 10; done"]
      volumeMounts:
        - name: html
          mountPath: /work
```

```bash
kubectl apply -f multi-pod.yaml
kubectl get pod web-with-helpers -w          # Init:0/1 → PodInitializing → Running 2/2
kubectl exec web-with-helpers -c web -- wget -qO- localhost | tail -3     # sidecar's updates ✅
kubectl logs web-with-helpers -c render-page
```

> 💡 Since Kubernetes 1.29+, **native sidecars** are init containers with `restartPolicy: Always`. They start before and stop after the main containers. Service meshes (Day 099) use this.
> নতুন সংস্করণে নেটিভ সাইডকার = `restartPolicy: Always` সহ init কন্টেইনার।

### Part 4: Break things and debug | পর্ব ৪: ভেঙে ডিবাগ করুন

```bash
# A) Wrong image tag | ভুল ইমেজ ট্যাগ
kubectl run broken-image --image=nginx:9.99-doesnotexist
kubectl get pod broken-image                       # ErrImagePull → ImagePullBackOff
kubectl describe pod broken-image | grep -A3 Events

# B) App that crashes | ক্র্যাশ করা অ্যাপ
kubectl run crasher --image=busybox:1.36 -- sh -c "echo starting; exit 1"
kubectl get pod crasher -w                         # Error → CrashLoopBackOff (RESTARTS ↑)
kubectl logs crasher --previous                    # logs of the crashed attempt | আগের চেষ্টার লগ

# C) Impossible resources | অসম্ভব রিসোর্স
kubectl run greedy --image=nginx --overrides='{"spec":{"containers":[{"name":"greedy","image":"nginx","resources":{"requests":{"cpu":"64"}}}]}}'
kubectl describe pod greedy | grep -A2 Events      # 0/3 nodes are available: Insufficient cpu

# D) Debug a running pod with an ephemeral container | এফিমেরাল কন্টেইনারে ডিবাগ
kubectl debug -it notes-api --image=busybox:1.36 --target=api -- sh
#   / # wget -qO- localhost:8000/version   (same network namespace) | একই নেটওয়ার্ক
```

**Debugging checklist | ডিবাগ চেকলিস্ট:**
```mermaid
flowchart TD
    A["kubectl get pod"] --> B{"Status?"}
    B -- "Pending" --> C["describe → Events:<br/>resources? node selector? PVC?"]
    B -- "ImagePullBackOff" --> D["describe → image name/tag?<br/>registry auth (imagePullSecrets)?"]
    B -- "CrashLoopBackOff" --> E["logs --previous<br/>command/env/config wrong?"]
    B -- "Running, not Ready" --> F["describe → probe failures (Day 090)"]
    B -- "Running" --> G["exec / port-forward / debug"]
```

### 🧹 Cleanup | ক্লিনআপ

```bash
kubectl delete pod redis notes-api web-with-helpers broken-image crasher greedy --ignore-not-found
```

---

## ✅ Exercises | অনুশীলন

1. Add the Downward API fields `NODE_NAME` (`spec.nodeName`) and `POD_IP` (`status.podIP`) to the API pod. | NODE_NAME ও POD_IP যোগ করুন।
2. Delete the `notes-api` pod. Does it come back? Why not? (This motivates tomorrow.) | পড মুছলে কি ফেরে?
3. Write a pod where an init container waits until `redis` resolves in DNS (`until nslookup redis; do sleep 2; done`). What else would you need for that name to exist? | DNS অপেক্ষার init কন্টেইনার।
4. Add `command` and `args` to a busybox container and explain how they map to Docker's `ENTRYPOINT` and `CMD`. | command/args বনাম ENTRYPOINT/CMD।

<details><summary>💡 Solutions | সমাধান</summary>

2. No: a bare pod has no controller to recreate it. A Deployment/ReplicaSet would (Day 084).
3. A **Service** named `redis` (Day 085). Pod names aren't DNS names.
4. `command` overrides `ENTRYPOINT`; `args` overrides `CMD`.
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is a Pod, and why can it contain multiple containers? | পড কী, কেন একাধিক কন্টেইনার?
2. What's an init container? A sidecar? Give a use case for each. | init কন্টেইনার ও সাইডকার?
3. How do you debug `CrashLoopBackOff`? | CrashLoopBackOff কীভাবে ডিবাগ করবেন?
4. Why shouldn't you create bare Pods in production? | কেন খালি পড নয়?
5. How do containers in the same pod communicate? | একই পডের কন্টেইনার কীভাবে যোগাযোগ করে?

## 📚 Resources | রিসোর্স

- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Debug running pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)

---

[⬅️ Day 082](day-082-local-cluster-kubectl.md) | [🏠 Home](../README.md) | [Day 084 ➡️](day-084-deployments.md)
