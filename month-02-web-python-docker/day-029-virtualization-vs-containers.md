# Day 029: Virtualization vs Containers | দিন ২৯: ভার্চুয়ালাইজেশন বনাম কন্টেইনার

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 028](day-028-app-architecture.md) | [🏠 Home](../README.md) | [Day 030 ➡️](day-030-docker-intro.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand virtual machines and hypervisors | ভার্চুয়াল মেশিন ও হাইপারভাইজার বোঝা
- Understand what a container really is (namespaces + cgroups) | কন্টেইনার আসলে কী (namespaces + cgroups)
- Compare VMs and containers | VM ও কন্টেইনার তুলনা
- Build a "container" by hand with Linux commands | Linux কমান্ড দিয়ে হাতে "কন্টেইনার" বানানো

---

## 📖 1. The Problem: "It Works on My Machine" | সমস্যা: "আমার মেশিনে তো চলে"

**English:** Your app runs with Python 3.12 and libpq 16 on Ubuntu 24.04. The server has Python 3.8 on CentOS. The colleague's Mac has something else. Every environment is different, so deployments break. We need a way to **package the app with everything it needs** and run it identically anywhere.

**বাংলা:** আপনার অ্যাপ Ubuntu 24.04-এ Python 3.12 ও libpq 16 দিয়ে চলে। সার্ভারে CentOS-এ Python 3.8। সহকর্মীর Mac-এ অন্য কিছু। প্রতিটি পরিবেশ আলাদা — তাই ডিপ্লয়মেন্ট ভাঙে। আমাদের দরকার **অ্যাপকে তার প্রয়োজনীয় সবকিছুসহ প্যাকেজ** করে যেকোনো জায়গায় হুবহু চালানোর উপায়।

## 🖥️ 2. Virtual Machines | ভার্চুয়াল মেশিন

**English:** A **hypervisor** splits one physical server into many **virtual machines**. Each VM has its **own full operating system** (its own kernel). AWS EC2, Azure VMs and VirtualBox all work this way.

**বাংলা:** **হাইপারভাইজার** একটি ফিজিক্যাল সার্ভারকে অনেক **ভার্চুয়াল মেশিনে** ভাগ করে। প্রতিটি VM-এর **নিজস্ব পূর্ণ অপারেটিং সিস্টেম** (নিজস্ব কার্নেল) থাকে। AWS EC2, Azure VM, VirtualBox এভাবেই কাজ করে।

| Hypervisor type | Runs on | Examples |
|-----------------|---------|----------|
| **Type 1 (bare-metal)** | Directly on hardware | VMware ESXi, KVM, Xen, AWS Nitro, Hyper-V |
| **Type 2 (hosted)** | On top of a desktop OS | VirtualBox, VMware Workstation |

## 📦 3. Containers | কন্টেইনার

**English:** A container is **just a normal Linux process** that the kernel isolates. It sees its own filesystem, network and process list, and it has limited CPU and memory. All containers **share the host's kernel**. No guest OS means they start in milliseconds and use megabytes instead of gigabytes.

**বাংলা:** কন্টেইনার হলো **একটি সাধারণ Linux প্রসেস**, যাকে কার্নেল আলাদা করে রাখে: সে নিজস্ব ফাইলসিস্টেম, নেটওয়ার্ক ও প্রসেস তালিকা দেখে, এবং তার CPU/মেমরি সীমিত। সব কন্টেইনার **হোস্টের কার্নেল শেয়ার করে**। কোনো গেস্ট OS নেই, তাই মিলিসেকেন্ডে চালু হয় এবং GB-এর বদলে MB ব্যবহার করে।

```mermaid
flowchart TB
    subgraph VM["🖥️ Virtual Machines"]
        direction TB
        VA["App A<br/>Bins/Libs"] --> GA["Guest OS (kernel) 💾 GBs"]
        VB["App B<br/>Bins/Libs"] --> GB["Guest OS (kernel) 💾 GBs"]
        GA & GB --> HV["Hypervisor"]
        HV --> HW1["Hardware"]
    end
    subgraph CT["📦 Containers"]
        direction TB
        CA["App A<br/>Bins/Libs"] --> RT["Container runtime (Docker / containerd)"]
        CB["App B<br/>Bins/Libs"] --> RT
        CC["App C<br/>Bins/Libs"] --> RT
        RT --> HOS["Host OS kernel (shared) 🐧"]
        HOS --> HW2["Hardware"]
    end
```

| | **Virtual Machine** | **Container** |
|--|---------------------|---------------|
| Isolation | Strong (separate kernel) | Process-level (shared kernel) |
| Size | GBs | MBs |
| Start time | Minutes | Milliseconds–seconds |
| Density | ~10s per host | ~100s per host |
| OS | Any (Linux VM on Windows host) | Same kernel as host (Linux containers need Linux) |
| Use case | Strong isolation, different OS, legacy | Microservices, CI, fast scaling |
| বাংলা | শক্ত বিচ্ছিন্নতা, ভারী | হালকা, দ্রুত, কার্নেল শেয়ার করে |

> 💡 **In practice both are used together**: containers run **inside** VMs (e.g. Kubernetes nodes are EC2 VMs).
> **বাস্তবে দুটো একসাথে**: কন্টেইনার VM-এর **ভেতরে** চলে (যেমন Kubernetes নোড হলো EC2 VM)।

## 🔬 4. How Containers Work: Namespaces & cgroups | কন্টেইনার কীভাবে কাজ করে

| Linux feature | What it does (EN) | কী করে (বাংলা) |
|---------------|-------------------|----------------|
| **PID namespace** | Container sees only its own processes (its app is PID 1) | শুধু নিজের প্রসেস দেখে |
| **NET namespace** | Own network interfaces, IP, ports | নিজস্ব নেটওয়ার্ক ও IP |
| **MNT namespace** | Own filesystem view (root `/`) | নিজস্ব ফাইলসিস্টেম |
| **UTS namespace** | Own hostname | নিজস্ব hostname |
| **IPC / USER namespaces** | Own IPC; map root inside → normal user outside | IPC; ভেতরের root = বাইরের সাধারণ ইউজার |
| **cgroups** | **Limit** CPU, memory, I/O | CPU, মেমরি, I/O **সীমিত** করে |
| **Union filesystem (overlayfs)** | Stack read-only image layers + a writable layer | লেয়ার করা ফাইলসিস্টেম |

```mermaid
flowchart LR
    P["🐍 Process: python app.py"] --> NS["🔒 Namespaces<br/>what it can SEE<br/>কী দেখতে পারে"]
    P --> CG["📏 cgroups<br/>what it can USE<br/>কতটা ব্যবহার করতে পারে"]
    P --> FS["🗂️ overlayfs<br/>its own filesystem"]
    NS & CG & FS --> C["= 📦 Container"]
```

## 🏛️ 5. The Container Ecosystem | কন্টেইনার ইকোসিস্টেম

| Term | Meaning |
|------|---------|
| **OCI** | Open Container Initiative, the standards for images and runtimes |
| **Image** | Read-only template (app + dependencies), like a class | 
| **Container** | Running instance of an image, like an object |
| **Docker** | Popular tool to build/run containers (Day 030) |
| **containerd / runc** | Low-level runtimes (used by Docker and Kubernetes) |
| **Podman** | Daemonless, rootless Docker alternative |
| **Registry** | Stores images (Docker Hub, GHCR, ECR, Day 035) |

---

## 🛠️ Hands-on Lab: Build a "Container" by Hand | হাতে-কলমে: হাতে "কন্টেইনার" বানানো

**English:** Let's prove that containers are just Linux features. No Docker needed!
**বাংলা:** প্রমাণ করি কন্টেইনার শুধুই Linux ফিচার — Docker লাগবে না!

### Step 1: PID & UTS namespaces | প্রসেস ও hostname আলাদা

```bash
sudo unshare --pid --fork --mount-proc --uts bash
# Now inside a new namespace | এখন নতুন namespace-এ
hostname my-container && hostname
ps aux                 # only 2 processes! bash is PID 1 🤯 | মাত্র ২টি প্রসেস!
exit
```

### Step 2: Own root filesystem | নিজস্ব রুট ফাইলসিস্টেম

```bash
mkdir -p ~/rootfs && cd ~/rootfs
# Download a tiny Alpine Linux filesystem (~3 MB) | ছোট Alpine ফাইলসিস্টেম
curl -sL https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz | tar xz
ls                      # bin etc home lib ... a whole distro | পুরো একটি ডিস্ট্রো

sudo unshare --pid --fork --mount-proc=$PWD/proc --uts --net chroot $PWD /bin/sh
cat /etc/os-release     # Alpine! (your host is Ubuntu) | হোস্ট Ubuntu কিন্তু ভেতরে Alpine!
ps                      # isolated processes
ip addr                 # only loopback: isolated network | আলাদা নেটওয়ার্ক
uname -r                # ⚠️ SAME kernel as host | হোস্টের একই কার্নেল!
exit
```

> If the Alpine URL version changes, pick the latest `alpine-minirootfs-*-x86_64.tar.gz` from [alpinelinux.org/downloads](https://alpinelinux.org/downloads/).

### Step 3: Limit memory with cgroups v2 | cgroups দিয়ে মেমরি সীমা

```bash
sudo mkdir /sys/fs/cgroup/demo
echo 50M | sudo tee /sys/fs/cgroup/demo/memory.max            # 50 MB limit | সীমা
echo 0   | sudo tee /sys/fs/cgroup/demo/memory.swap.max
sudo bash -c 'echo $$ > /sys/fs/cgroup/demo/cgroup.procs; python3 -c "x = bytearray(200*1024*1024)"'
# → Killed 💀 (OOM inside the cgroup). This is exactly what `docker run --memory 50m` does!
# ঠিক এটাই `docker run --memory 50m` করে!
sudo rmdir /sys/fs/cgroup/demo
```

**English:** 🎉 You just built a container: isolated processes + hostname + filesystem + network + memory limit. Docker automates all of this, plus images, networking and a nice CLI.
**বাংলা:** 🎉 আপনি একটি কন্টেইনার বানালেন: আলাদা প্রসেস + hostname + ফাইলসিস্টেম + নেটওয়ার্ক + মেমরি সীমা। Docker এই সবকিছু অটোমেট করে — সাথে ইমেজ, নেটওয়ার্কিং ও সুন্দর CLI।

---

## ✅ Exercises | অনুশীলন

1. Inside the `unshare` shell, run `sleep 1000`. From the host, find it with `ps aux | grep sleep`. What PID does the host see? | হোস্ট কোন PID দেখে?
2. Why can't you run a Windows container on a Linux host? | Linux হোস্টে কেন Windows কন্টেইনার চলে না?
3. List 3 scenarios where you'd still choose a VM over a container. | কখন VM বেছে নেবেন — ৩টি পরিস্থিতি।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is the difference between a VM and a container? | VM ও কন্টেইনারের পার্থক্য?
2. What are namespaces and cgroups? | namespaces ও cgroups কী?
3. Is a container less secure than a VM? Why? | কন্টেইনার কি VM-এর চেয়ে কম নিরাপদ? কেন?
4. Image vs container? | ইমেজ বনাম কন্টেইনার?
5. What is OCI? | OCI কী?

## 📚 Resources | রিসোর্স

- [Julia Evans: How Containers Work (zine)](https://wizardzines.com/zines/containers/)
- [Liz Rice: Containers from Scratch (video)](https://www.youtube.com/watch?v=8fi7uSYlOdc)
- [man 7 namespaces](https://man7.org/linux/man-pages/man7/namespaces.7.html)

---

[⬅️ Day 028](day-028-app-architecture.md) | [🏠 Home](../README.md) | [Day 030 ➡️](day-030-docker-intro.md)
