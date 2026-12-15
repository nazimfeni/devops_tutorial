# Day 056: Configuration Management Concepts | দিন ৫৬: কনফিগারেশন ম্যানেজমেন্টের ধারণা

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 055](day-055-project-cicd-pipeline.md) | [🏠 Home](../README.md) | [Day 057 ➡️](day-057-ansible-basics.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain why manual server setup doesn't scale ("snowflake servers") | কেন ম্যানুয়াল সেটআপ স্কেল করে না
- Understand idempotency, declarative vs imperative, push vs pull | idempotency, declarative বনাম imperative, push বনাম pull
- Know mutable vs immutable infrastructure and configuration drift | mutable বনাম immutable ও কনফিগারেশন ড্রিফট
- Compare Ansible, Puppet, Chef and Salt, and see where Terraform fits | টুল তুলনা ও Terraform-এর অবস্থান

---

## ❄️ 1. The Problem: Snowflake Servers | সমস্যা: স্নোফ্লেক সার্ভার

**English:** On Day 020 you wrote `bootstrap.sh` to harden one server. Now imagine **50 servers**:
- Someone SSHs into server #17 and "quickly fixes" a config.
- Server #32 was built a year ago with an older script.
- Nobody knows exactly what's on each one, and rebuilding any of them is scary.

Each server becomes a unique **snowflake**. Configuration management (CM) describes the desired state **as code** and applies it to every server, **repeatably**.

**বাংলা:** Day 020-এ একটি সার্ভার হার্ডেন করতে `bootstrap.sh` লিখেছিলেন। এখন **৫০টি সার্ভার** কল্পনা করুন:
- কেউ #১৭-এ SSH করে "দ্রুত ঠিক" করল।
- #৩২ এক বছর আগে পুরনো স্ক্রিপ্টে তৈরি।
- কেউ জানে না কোথায় ঠিক কী আছে।

প্রতিটি সার্ভার একেকটা অনন্য **স্নোফ্লেক**। কনফিগারেশন ম্যানেজমেন্ট কাঙ্ক্ষিত অবস্থা **কোড হিসেবে** লিখে প্রতিটি সার্ভারে **পুনরাবৃত্তিযোগ্যভাবে** প্রয়োগ করে।

```mermaid
flowchart LR
    subgraph Before["😱 Manual / scripts"]
        A1["srv1 ❄️"] ~~~ A2["srv2 ❄️"] ~~~ A3["srv3 ❄️"]
    end
    subgraph After["😌 Configuration as code"]
        G["📁 Git: desired state<br/>(reviewed via PR)"] --> T["⚙️ CM tool"]
        T --> B1["srv1 ✅"] & B2["srv2 ✅"] & B3["srv3 ✅"]
    end
    Before -- "Infrastructure as Code" --> After
```

## 🔁 2. Idempotency | আইডেমপোটেন্সি

**English:** An operation is **idempotent** if running it **once or 100 times** gives the same result. This is the most important property of CM: you can re-run it safely at any time to fix drift.
**বাংলা:** কোনো অপারেশন **একবার বা ১০০ বার** চালালে একই ফল দিলে সেটি **idempotent**। CM-এর সবচেয়ে গুরুত্বপূর্ণ বৈশিষ্ট্য — যেকোনো সময় নিরাপদে আবার চালিয়ে ড্রিফট ঠিক করা যায়।

| ❌ Not idempotent (shell) | ✅ Idempotent |
|---------------------------|---------------|
| `echo "vm.swappiness=10" >> /etc/sysctl.conf` (adds a line **every** run) | `grep -q '^vm.swappiness' … \|\| echo …` or Ansible `lineinfile` |
| `useradd deploy` (fails 2nd time) | `id deploy \|\| useradd deploy` or Ansible `user: name=deploy state=present` |
| `mkdir /opt/app` (error if exists) | `mkdir -p /opt/app` or `file: state=directory` |

**English:** Good CM tools are idempotent **by design**. Each module checks the current state first and only changes what differs, then reports `ok` (nothing to do) or `changed`.
**বাংলা:** ভালো CM টুল **ডিজাইনগতভাবেই** idempotent — প্রতিটি মডিউল আগে বর্তমান অবস্থা দেখে, শুধু পার্থক্য বদলায়, এবং `ok` বা `changed` রিপোর্ট করে।

## 📜 3. Declarative vs Imperative | ডিক্লারেটিভ বনাম ইম্পেরেটিভ

| | **Imperative** (how) | **Declarative** (what) |
|--|----------------------|------------------------|
| You write | Steps: "install nginx, then copy file, then restart" | End state: "nginx present, file has this content, service running" |
| Tool figures out | Nothing, it runs the steps | How to get from current → desired |
| Examples | Bash scripts | Puppet, Terraform, Kubernetes YAML, Ansible modules (mostly) |
| বাংলা | কীভাবে করতে হবে | কী অবস্থা চাই |

> Ansible is **procedural in order** (tasks run top to bottom) but **declarative per task** (`state: present`). A hybrid that's easy to read.
> Ansible টাস্কের ক্রমে procedural, কিন্তু প্রতিটি টাস্কে declarative।

## 📤 4. Push vs Pull | পুশ বনাম পুল

```mermaid
flowchart LR
    subgraph PUSH["PUSH (Ansible)"]
        C["💻 Control node"] -- "SSH" --> N1["node"] & N2["node"]
    end
    subgraph PULL["PULL (Puppet, Chef, Salt minion)"]
        M["🖥️ Master / server"]
        A1["agent (every 30 min)"] -- "fetch config" --> M
        A2["agent"] -- "fetch config" --> M
    end
```

| | Push | Pull |
|--|------|------|
| Agent on nodes | ❌ None (just SSH + Python) | ✅ Agent daemon |
| When it runs | When you (or CI) run it | Continuously, every N minutes |
| Drift correction | Only when re-run | Automatic |
| Scale | Great to ~1000s (with forks) | Very large fleets |
| বাংলা | আপনি চালালে চলে | এজেন্ট নিজে নিয়মিত টেনে নেয় |

## 🌊 5. Configuration Drift | কনফিগারেশন ড্রিফট

**English:** **Drift** means a server's actual state slowly diverging from its defined state through hotfixes, manual edits or partial failures. It can be detected (`ansible-playbook --check --diff`, Puppet reports) and corrected (re-apply). Better still, it can be **prevented**: no SSH for humans, and all changes go through Git.
**বাংলা:** **ড্রিফট** = হটফিক্স, ম্যানুয়াল এডিট বা আংশিক ব্যর্থতায় সার্ভারের আসল অবস্থা ধীরে ধীরে সংজ্ঞায়িত অবস্থা থেকে সরে যাওয়া। শনাক্ত করুন (`--check --diff`), সংশোধন করুন (আবার প্রয়োগ), সবচেয়ে ভালো **প্রতিরোধ** করুন: মানুষের SSH নয়, সব পরিবর্তন Git দিয়ে।

## 🧱 6. Mutable vs Immutable Infrastructure | মিউটেবল বনাম ইমিউটেবল

| | **Mutable** | **Immutable** |
|--|-------------|---------------|
| Update | Change the running server in place (`apt upgrade`, Ansible run) | Build a **new** image (AMI / container), replace the old server |
| Drift | Possible | Impossible (servers are never changed) |
| Rollback | Re-apply old config (may not fully undo) | Switch back to the old image |
| Tools | Ansible, Puppet, Chef | Packer + Terraform, Docker, Kubernetes |
| বাংলা | চলমান সার্ভার বদলানো | নতুন ইমেজ দিয়ে প্রতিস্থাপন |

**English:** You've already done immutable deploys with containers (Month 2). Real systems mix both: **Ansible configures the hosts** (users, Docker, firewall, monitoring agents), and **containers run the apps immutably** on top.
**বাংলা:** কন্টেইনার দিয়ে আপনি ইতোমধ্যে immutable ডিপ্লয় করেছেন। বাস্তবে দুটোই মেশানো হয়: **Ansible হোস্ট কনফিগার করে**, আর তার উপর **কন্টেইনার অ্যাপ চালায়**।

## 🧰 7. Tools Compared | টুল তুলনা

| Tool | Language | Model | Agent | Notes |
|------|----------|-------|-------|-------|
| **Ansible** (Red Hat) | YAML | Push | ❌ Agentless | Easiest to learn, huge module library ⭐ **our choice** |
| **Puppet** | Puppet DSL | Pull | ✅ | Mature, strong in enterprises |
| **Chef** | Ruby DSL | Pull | ✅ | Very flexible, steeper learning curve |
| **Salt** | YAML + Jinja | Both | ✅ (or SSH) | Fast event-driven at scale |

### Where does Terraform fit? | Terraform কোথায়?

```mermaid
flowchart LR
    TF["🏗️ Terraform (Month 4)<br/>PROVISION: create VPCs, VMs, DBs, LBs"] --> AN["⚙️ Ansible (Days 057–060)<br/>CONFIGURE: users, packages, Docker, app"] --> APP["🐳 Containers / K8s<br/>RUN the app"]
```

**English:** **Terraform provisions** infrastructure (creates the servers). **Ansible configures** what's inside them. They're complementary, not competitors.
**বাংলা:** **Terraform** অবকাঠামো তৈরি করে (সার্ভার বানায়), **Ansible** ভিতরে কী থাকবে তা কনফিগার করে — এরা পরিপূরক, প্রতিযোগী নয়।

---

## 🛠️ Hands-on Lab: Make Bash Idempotent (and Feel the Pain) | হাতে-কলমে: Bash-কে idempotent করুন

```bash
mkdir -p ~/cm-lab && cd ~/cm-lab
cat > naive.sh <<'EOF'
#!/bin/bash
echo "export APP_ENV=prod" >> ./profile
echo "127.0.0.1 notes.local" >> ./hosts
EOF
chmod +x naive.sh
./naive.sh; ./naive.sh; ./naive.sh
cat profile hosts        # 😱 3 copies of each line | প্রতিটি লাইন ৩ বার
```

Now write `idempotent.sh` | এবার idempotent সংস্করণ:
```bash
cat > idempotent.sh <<'EOF'
#!/bin/bash
set -euo pipefail
ensure_line() {            # ensure_line <file> <line> | লাইন নিশ্চিত করুন
  local file="$1" line="$2"
  touch "$file"
  if grep -qxF "$line" "$file"; then
    echo "ok:      $file"
  else
    echo "$line" >> "$file"; echo "changed: $file"
  fi
}
ensure_line ./profile2 "export APP_ENV=prod"
ensure_line ./hosts2   "127.0.0.1 notes.local"
EOF
chmod +x idempotent.sh
./idempotent.sh    # changed, changed
./idempotent.sh    # ok, ok ✅
```

**English:** That's ~15 lines for **one** resource type, with no diff, no dry-run, no parallel hosts and no rollback. Tomorrow, Ansible gives you all of this built in: `lineinfile`, `--check`, `--diff`, and forks.
**বাংলা:** **একটি** রিসোর্সের জন্যই ~১৫ লাইন — diff, dry-run, একাধিক হোস্ট কিছুই নেই। আগামীকাল Ansible এসব বিল্ট-ইন দেবে।

---

## ✅ Exercises | অনুশীলন

1. Find three non-idempotent commands in your Day 020 `bootstrap.sh` and rewrite them idempotently. | `bootstrap.sh`-এ ৩টি non-idempotent কমান্ড খুঁজে ঠিক করুন।
2. Classify each as declarative or imperative: Dockerfile, compose.yaml, Jenkinsfile, Kubernetes Deployment, Makefile. | ডিক্লারেটিভ না ইম্পেরেটিভ?
3. Your team has 200 VMs that must self-correct drift every 30 minutes. Push or pull? Why? | পুশ না পুল?
4. Draw the "Terraform → Ansible → Docker" flow for deploying `notes-stack` on 3 new cloud VMs. | ফ্লো আঁকুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is idempotency and why does it matter in configuration management? | Idempotency কী ও কেন জরুরি?
2. Declarative vs imperative: give examples. | উদাহরণসহ পার্থক্য।
3. Ansible vs Puppet: push vs pull, agent vs agentless? | Ansible বনাম Puppet?
4. What is configuration drift and how do you prevent it? | ড্রিফট কী ও কীভাবে প্রতিরোধ?
5. Mutable vs immutable infrastructure? | Mutable বনাম immutable?
6. Terraform vs Ansible: when do you use each? | Terraform বনাম Ansible?

## 📚 Resources | রিসোর্স

- [Ansible: How it works](https://www.ansible.com/how-ansible-works)
- [Martin Fowler: SnowflakeServer](https://martinfowler.com/bliki/SnowflakeServer.html)
- [Martin Fowler: ImmutableServer](https://martinfowler.com/bliki/ImmutableServer.html)

---

[⬅️ Day 055](day-055-project-cicd-pipeline.md) | [🏠 Home](../README.md) | [Day 057 ➡️](day-057-ansible-basics.md)
