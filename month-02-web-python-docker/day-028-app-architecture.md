# Day 028: App Architecture — Monolith, Microservices & 12-Factor | দিন ২৮: অ্যাপ আর্কিটেকচার

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 027](day-027-caching-queues.md) | [🏠 Home](../README.md) | [Day 029 ➡️](day-029-virtualization-vs-containers.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Compare monoliths, modular monoliths and microservices | মনোলিথ, মডুলার মনোলিথ ও মাইক্রোসার্ভিস তুলনা
- Understand the 3-tier architecture | ৩-স্তরের আর্কিটেকচার বোঝা
- Learn the 12-Factor App principles | 12-Factor App নীতিমালা শেখা
- Understand stateless vs stateful services | স্টেটলেস বনাম স্টেটফুল সার্ভিস

---

## 🏛️ 1. The 3-Tier Architecture | ৩-স্তরের আর্কিটেকচার

**English:** Most web applications have three layers. You've already built each one this month!
**বাংলা:** বেশিরভাগ ওয়েব অ্যাপের তিনটি স্তর। এই মাসে আপনি প্রতিটিই তৈরি করেছেন!

```mermaid
flowchart TB
    subgraph T1["1️⃣ Presentation tier | প্রেজেন্টেশন স্তর"]
        W["🟩 Nginx + static frontend<br/>(Day 021-022)"]
    end
    subgraph T2["2️⃣ Application tier | অ্যাপ্লিকেশন স্তর"]
        A1["🐍 API instance 1"]
        A2["🐍 API instance 2"]
    end
    subgraph T3["3️⃣ Data tier | ডেটা স্তর"]
        DB[("🐘 PostgreSQL<br/>Day 026")]
        R[("⚡ Redis<br/>Day 027")]
    end
    W --> A1 & A2
    A1 & A2 --> DB & R
```

## 🧱 2. Monolith vs Microservices | মনোলিথ বনাম মাইক্রোসার্ভিস

```mermaid
flowchart LR
    subgraph Mono["🧱 Monolith"]
        direction TB
        M["One app, one deploy<br/>Users + Orders + Payments + Email"] --> MDB[("One DB")]
    end
    subgraph Micro["🧩 Microservices"]
        direction TB
        GW["API Gateway"] --> U["Users svc"] --> UDB[("DB")]
        GW --> O["Orders svc"] --> ODB[("DB")]
        GW --> P["Payments svc"] --> PDB[("DB")]
        O -. "event" .-> Q["📬 Queue"] -.-> E["Email svc"]
    end
```

| | **Monolith** | **Microservices** |
|--|--------------|-------------------|
| Deploy | Whole app at once | Each service independently |
| Scaling | Scale everything together | Scale only the busy service |
| Tech | One stack | Each team picks its own |
| Failure | One bug can take down all | Isolated (if designed well) |
| Complexity | ✅ Simple to start | ❌ Networking, observability, distributed data |
| Best for | Small teams, new products | Large orgs, many teams |
| বাংলা | শুরু করা সহজ, ছোট টিমের জন্য ভালো | বড় প্রতিষ্ঠান, অনেক টিম; কিন্তু জটিল |

**English:** Most successful companies **started as a monolith** and split it later when the team or scale demanded it. A **modular monolith** (clear internal modules, one deploy) is often the best middle ground. Microservices are why we need Docker, Kubernetes, service meshes and distributed tracing. That's a lot of DevOps work!

**বাংলা:** বেশিরভাগ সফল কোম্পানি **মনোলিথ দিয়ে শুরু** করে, পরে টিম বা স্কেলের প্রয়োজনে ভাগ করেছে। **মডুলার মনোলিথ** (পরিষ্কার মডিউল, এক ডিপ্লয়) প্রায়ই সেরা মধ্যপন্থা। মাইক্রোসার্ভিসের কারণেই আমাদের Docker, Kubernetes, সার্ভিস মেশ ও ডিস্ট্রিবিউটেড ট্রেসিং দরকার — অনেক DevOps কাজ!

## 🎯 3. The 12-Factor App | 12-Factor App

**English:** The [12-Factor App](https://12factor.net/) is a methodology from Heroku for building apps that run well in the cloud and in containers. As a DevOps engineer, you'll often ask developers to follow it.
**বাংলা:** [12-Factor App](https://12factor.net/) হলো ক্লাউড ও কন্টেইনারে ভালোভাবে চলে এমন অ্যাপ তৈরির একটি পদ্ধতি। DevOps ইঞ্জিনিয়ার হিসেবে প্রায়ই ডেভেলপারদের এটি মানতে বলবেন।

| # | Factor | English | বাংলা | Our Notes app |
|---|--------|---------|-------|---------------|
| 1 | **Codebase** | One repo, many deploys | এক রিপো, অনেক ডিপ্লয় | ✅ Git |
| 2 | **Dependencies** | Declare them explicitly | ডিপেন্ডেন্সি স্পষ্টভাবে ঘোষণা | ✅ `requirements.txt` |
| 3 | **Config** | Store config in env vars | কনফিগ env var-এ | ✅ `DATABASE_URL` |
| 4 | **Backing services** | DB, cache = attached resources (swap via URL) | DB, ক্যাশ = সংযুক্ত রিসোর্স | ✅ `REDIS_URL` |
| 5 | **Build, release, run** | Separate stages | আলাদা ধাপ | 🔜 Docker + CI |
| 6 | **Processes** | Stateless processes | স্টেটলেস প্রসেস | ✅ state in DB/Redis |
| 7 | **Port binding** | App exports HTTP via a port | পোর্টে HTTP দেয় | ✅ `PORT` |
| 8 | **Concurrency** | Scale out by adding processes | প্রসেস বাড়িয়ে স্কেল | ✅ gunicorn `-w` |
| 9 | **Disposability** | Fast start, graceful shutdown | দ্রুত চালু, সুন্দরভাবে বন্ধ | 🔜 Day 032 |
| 10 | **Dev/prod parity** | Keep environments similar | পরিবেশগুলো একই রকম রাখা | 🔜 Docker Compose |
| 11 | **Logs** | Write to stdout as event streams | লগ stdout-এ | 🔜 Day 036 |
| 12 | **Admin processes** | Run migrations as one-off tasks | মাইগ্রেশন এককালীন কাজ | 🔜 |

## 🔄 4. Stateless vs Stateful | স্টেটলেস বনাম স্টেটফুল

**English:** A **stateless** service keeps nothing important in local memory or disk. Any instance can handle any request, so you can add, remove or replace instances freely. This is the key to scaling and self-healing. Put state in **backing services** (DB, Redis, S3).

**বাংলা:** **স্টেটলেস** সার্ভিস লোকাল মেমরি বা ডিস্কে গুরুত্বপূর্ণ কিছু রাখে না — যেকোনো ইনস্ট্যান্স যেকোনো রিকোয়েস্ট সামলাতে পারে, তাই ইচ্ছেমতো ইনস্ট্যান্স যোগ/বাদ/প্রতিস্থাপন করা যায়। এটাই স্কেলিং ও সেলফ-হিলিং-এর চাবিকাঠি। স্টেট রাখুন **ব্যাকিং সার্ভিসে** (DB, Redis, S3)।

```mermaid
flowchart LR
    subgraph Bad["❌ Stateful app"]
        LB1["LB"] --> X1["App 1<br/>sessions in RAM"]
        LB1 --> X2["App 2<br/>❓ doesn't know user"]
    end
    subgraph Good["✅ Stateless app"]
        LB2["LB"] --> Y1["App 1"]
        LB2 --> Y2["App 2"]
        Y1 & Y2 --> S[("⚡ Redis sessions")]
    end
```

> Remember our Day 024 Notes app stored notes in a Python list? That was **stateful**. Restart = data lost; 2 instances = different data. Days 026–027 fixed that. ✅
> Day 024-এ নোট Python লিস্টে ছিল — **স্টেটফুল**। Day 026–027-এ আমরা এটা ঠিক করেছি।

## 🌐 5. Communication Patterns | যোগাযোগের ধরন

| Pattern | Example | Pros / Cons |
|---------|---------|-------------|
| **Sync (REST/gRPC)** | Orders → `GET /users/5` | Simple / caller waits, failures cascade |
| **Async (events/queues)** | Orders → `order.created` → Email | Decoupled, resilient / harder to debug |

---

## 🛠️ Hands-on Lab: Prove Statelessness | হাতে-কলমে: স্টেটলেসনেস প্রমাণ

```bash
cd ~/notes-app && source .venv/bin/activate
# Run TWO instances of the app (Postgres + Redis running from Day 026-027)
PORT=8001 gunicorn -b 127.0.0.1:8001 app:app &
PORT=8002 gunicorn -b 127.0.0.1:8002 app:app &
sleep 2

curl -s -X POST localhost:8001/api/notes -H 'Content-Type: application/json' -d '{"text":"written via 8001"}'
curl -s localhost:8002/api/notes | jq      # ✅ 8002 sees it: shared state in Postgres
curl -s localhost:8001/health | jq .host
curl -s localhost:8002/health | jq .host
```

**Put Nginx in front (reuse Day 015) | সামনে Nginx বসান:** `/etc/nginx/conf.d/notes.conf`

```nginx
upstream notes { server 127.0.0.1:8001; server 127.0.0.1:8002; }
server {
    listen 8080;
    location / { proxy_pass http://notes; proxy_set_header Host $host; }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
for i in 1 2 3 4; do curl -s localhost:8080/api/notes | jq length; done   # same answer from both ✅
pkill -f "gunicorn -b 127.0.0.1:800"
```

🎉 **You just ran a real 3-tier, horizontally scalable architecture by hand.** Next week Docker will make this 10× easier.
🎉 **আপনি হাতে-কলমে একটি বাস্তব ৩-স্তরের, অনুভূমিকভাবে স্কেলযোগ্য আর্কিটেকচার চালালেন।** আগামী সপ্তাহে Docker এটা ১০ গুণ সহজ করবে।

---

## ✅ Exercises | অনুশীলন

1. Draw the architecture of an online shop (e.g. Daraz) as microservices. Which services? Which talk sync vs async? | একটি অনলাইন শপের মাইক্রোসার্ভিস আর্কিটেকচার আঁকুন।
2. Review the Notes app against all 12 factors. What's still missing? | 12-factor অনুযায়ী Notes অ্যাপ পর্যালোচনা করুন।
3. Give 3 reasons a startup should NOT start with microservices. | স্টার্টআপের কেন মাইক্রোসার্ভিস দিয়ে শুরু করা উচিত নয়?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Monolith vs microservices: pros and cons? | সুবিধা ও অসুবিধা?
2. Name 5 of the 12 factors and explain why they matter for containers. | ৫টি ফ্যাক্টর ব্যাখ্যা করুন।
3. Why must apps be stateless to autoscale? | অটোস্কেলের জন্য কেন স্টেটলেস হতে হয়?
4. How should config differ between dev, staging and prod? | dev, staging ও prod-এর কনফিগ কীভাবে আলাদা হবে?

## 📚 Resources | রিসোর্স

- [The Twelve-Factor App](https://12factor.net/)
- [Martin Fowler: Microservices](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler: MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)

---

[⬅️ Day 027](day-027-caching-queues.md) | [🏠 Home](../README.md) | [Day 029 ➡️](day-029-virtualization-vs-containers.md)
