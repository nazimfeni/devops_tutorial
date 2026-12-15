# Day 052: Deployment Strategies — Rolling, Blue-Green, Canary | দিন ৫২: ডিপ্লয়মেন্ট কৌশল

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 051](day-051-artifact-repositories.md) | [🏠 Home](../README.md) | [Day 053 ➡️](day-053-feature-flags-release-management.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Compare recreate, rolling, blue-green, canary, A/B and shadow deployments | ডিপ্লয়মেন্ট কৌশল তুলনা
- Choose a strategy based on risk, cost and app constraints | ঝুঁকি, খরচ ও সীমাবদ্ধতা অনুযায়ী কৌশল বাছাই
- Implement zero-downtime blue-green and a weighted canary with Nginx | Nginx দিয়ে blue-green ও canary বাস্তবায়ন
- Handle database migrations safely (expand/contract) | নিরাপদে ডেটাবেস মাইগ্রেশন

---

## 📖 1. Why Strategies Matter | কেন কৌশল জরুরি

**English:** Most outages happen **during or right after a change**. A deployment strategy controls **how** the new version replaces the old one. The goals: no downtime, a small **blast radius** if the new version is bad, and **fast rollback**.
**বাংলা:** বেশিরভাগ আউটেজ ঘটে **পরিবর্তনের সময় বা ঠিক পরে**। ডিপ্লয়মেন্ট কৌশল নির্ধারণ করে নতুন ভার্সন **কীভাবে** পুরনোটিকে প্রতিস্থাপন করবে — লক্ষ্য: ডাউনটাইম নয়, নতুন ভার্সন খারাপ হলে ক্ষতির পরিধি (**blast radius**) ছোট, এবং **দ্রুত রোলব্যাক**।

## 🔄 2. The Strategies | কৌশলসমূহ

### Recreate | রিক্রিয়েট
```mermaid
flowchart LR
    A["v1 v1 v1"] -- "stop all ⛔ downtime" --> B["(nothing)"] -- "start all" --> C["v2 v2 v2"]
```
**EN:** Simplest, but has downtime. OK for dev, batch jobs, or when two versions can't run together. **BN:** সবচেয়ে সহজ, কিন্তু ডাউনটাইম আছে।

### Rolling | রোলিং
```mermaid
flowchart LR
    A["v1 v1 v1"] --> B["v2 v1 v1"] --> C["v2 v2 v1"] --> D["v2 v2 v2"]
```
**EN:** Replace instances a few at a time, each passing health checks first. This is the Kubernetes default (Day 084). No extra capacity is needed, but v1 and v2 serve traffic **at the same time** during the rollout, and rollback is another rolling update.
**BN:** কয়েকটি করে ইনস্ট্যান্স বদলানো হয় — Kubernetes-এর ডিফল্ট। অতিরিক্ত ক্ষমতা লাগে না, কিন্তু রোলআউটের সময় v1 ও v2 একসাথে চলে।

### Blue-Green | ব্লু-গ্রিন
```mermaid
flowchart LR
    U["👥 Users"] --> R{"🔀 Router / LB"}
    R -- "100% (live)" --> B["💙 BLUE v1"]
    R -. "0% (idle → test it!)" .-> G["💚 GREEN v2"]
```
**EN:** Run two full environments. Deploy v2 to the idle one (green), test it privately, then **switch** all traffic at once. Rollback = switch back (seconds!). Costs 2× capacity during the deploy.
**BN:** দুটি পূর্ণ পরিবেশ। নিষ্ক্রিয়টিতে (green) v2 ডিপ্লয় করে গোপনে পরীক্ষা, তারপর সব ট্রাফিক একবারে **সুইচ**। রোলব্যাক = আবার সুইচ (কয়েক সেকেন্ড!)। খরচ দ্বিগুণ ক্ষমতা।

### Canary | ক্যানারি
```mermaid
flowchart LR
    U["👥 Users"] --> R{"⚖️ Weighted router"}
    R -- "95%" --> S["v1 stable"]
    R -- "5% 🐤" --> C["v2 canary"]
    C --> M["📊 Compare error rate & latency<br/>OK → 25% → 50% → 100%<br/>Bad → 0% (rollback)"]
```
**EN:** Send a **small percentage** of real traffic to v2, watch metrics, and increase gradually. It has the smallest blast radius and is the best choice for high-traffic services. It needs good monitoring (Month 6) and is automated by tools like Argo Rollouts and Flagger.
**BN:** বাস্তব ট্রাফিকের **ছোট অংশ** v2-তে পাঠিয়ে মেট্রিক দেখুন, ধীরে ধীরে বাড়ান। সবচেয়ে ছোট blast radius — কিন্তু ভালো মনিটরিং দরকার।

### Others | অন্যান্য
- **A/B testing:** route by user attribute (country, cohort) to compare **business** metrics, not safety. | ব্যবসায়িক তুলনার জন্য
- **Shadow (mirroring):** copy live traffic to v2 but discard its responses. Tests with zero user impact. | ট্রাফিক কপি, উত্তর ফেলে দেওয়া হয়
- **Feature flags:** deploy code dark, release by toggling (Day 053). | ফিচার ফ্ল্যাগ

## ⚖️ 3. Comparison | তুলনা

| Strategy | Downtime | Rollback speed | Extra cost | Blast radius | Complexity |
|----------|----------|----------------|------------|--------------|------------|
| Recreate | ❌ Yes | Slow | None | 100% | ⭐ |
| Rolling | ✅ None | Medium | Little | Grows during rollout | ⭐⭐ |
| Blue-green | ✅ None | ⚡ Instant | 2× during deploy | 100% at switch | ⭐⭐ |
| Canary | ✅ None | ⚡ Fast | Little | 🐤 Small | ⭐⭐⭐ (needs metrics) |

## 🗄️ 4. The Hard Part: Databases | কঠিন অংশ: ডেটাবেস

**English:** During rolling, blue-green and canary deploys, **v1 and v2 run against the same database at the same time**. A migration that renames a column breaks v1 instantly. Use **expand → migrate → contract**:
**বাংলা:** রোলিং/ব্লু-গ্রিন/ক্যানারিতে **v1 ও v2 একই সময়ে একই ডেটাবেস ব্যবহার করে**। কলাম রিনেম করা মাইগ্রেশন সাথে সাথে v1 ভেঙে দেয়। ব্যবহার করুন **expand → migrate → contract**:

```mermaid
flowchart LR
    E["1️⃣ EXPAND (release N)<br/>add new column `body`<br/>app writes both `text` & `body`"] --> M["2️⃣ MIGRATE<br/>backfill `body` from `text`<br/>app reads `body`"] --> C["3️⃣ CONTRACT (release N+2)<br/>drop old column `text`"]
```

**Rule | নিয়ম:** every migration must be **backward compatible** with the previous app version. Never combine "deploy code" and "destructive schema change" in one release.
প্রতিটি মাইগ্রেশন আগের অ্যাপ ভার্সনের সাথে **সামঞ্জস্যপূর্ণ** হতে হবে।

---

## 🛠️ Hands-on Lab: Blue-Green & Canary with Nginx | হাতে-কলমে: Nginx দিয়ে ব্লু-গ্রিন ও ক্যানারি

```bash
mkdir -p ~/deploy-lab/nginx && cd ~/deploy-lab
```

`compose.yaml`
```yaml
services:
  blue:
    image: hashicorp/http-echo
    command: ["-text=v1 💙 BLUE", "-listen=:5678"]
  green:
    image: hashicorp/http-echo
    command: ["-text=v2 💚 GREEN", "-listen=:5678"]
  proxy:
    image: nginx:1.27-alpine
    ports: ["8088:80"]
    volumes: ["./nginx:/etc/nginx/conf.d"]
    depends_on: [blue, green]
```

`nginx/default.conf`
```nginx
include /etc/nginx/conf.d/active.upstream;   # which color is live | কোন রঙ লাইভ

server {
    listen 80;
    location / {
        proxy_pass http://live;
        add_header X-Upstream $upstream_addr always;
    }
}
```

`nginx/active.upstream`
```nginx
upstream live { server blue:5678; }
```

> Nginx only loads `*.conf` from `conf.d`, so `active.upstream` is loaded **only** through the `include` above. That's exactly what we want.
> `active.upstream` শুধু উপরের `include` দিয়েই লোড হয়।

```bash
docker compose up -d
curl -s localhost:8088            # v1 💙 BLUE
```

### Step 1: Watch traffic continuously (terminal 2) | ধারাবাহিক ট্রাফিক দেখুন (টার্মিনাল ২)

```bash
while true; do printf "%s  " "$(date +%T)"; curl -s -m 1 localhost:8088 || echo "❌ ERROR"; sleep 0.2; done
```

### Step 2: Blue-green switch script | ব্লু-গ্রিন সুইচ স্ক্রিপ্ট

`switch.sh`
```bash
#!/bin/bash
# Usage: ./switch.sh green|blue
set -euo pipefail
TARGET="$1"
[[ "$TARGET" =~ ^(blue|green)$ ]] || { echo "usage: $0 blue|green"; exit 1; }

# 1. Test the target privately BEFORE switching | সুইচের আগে গোপনে পরীক্ষা
docker compose exec -T proxy wget -qO- "http://$TARGET:5678" >/dev/null \
  || { echo "❌ $TARGET is not healthy, aborting"; exit 1; }

# 2. Switch & validate & reload (graceful, zero downtime) | সুইচ ও রিলোড
echo "upstream live { server $TARGET:5678; }" > nginx/active.upstream
docker compose exec -T proxy nginx -t
docker compose exec -T proxy nginx -s reload
echo "✅ Live color is now: $TARGET"
```

```bash
chmod +x switch.sh
./switch.sh green      # terminal 2 flips to 💚, with no ❌ errors
./switch.sh blue       # instant rollback 💙
```

### Step 3: Canary with weighted traffic | ওজনভিত্তিক ক্যানারি

`nginx/active.upstream` (90% blue, 10% green):
```nginx
upstream live {
    server blue:5678  weight=9;
    server green:5678 weight=1;
}
```

```bash
docker compose exec -T proxy nginx -s reload
for i in $(seq 100); do curl -s localhost:8088; done | sort | uniq -c
#   90 v1 💙 BLUE
#   10 v2 💚 GREEN   🐤
```

**English:** Now increase green's weight: 25% → 50% → 100%. Each time, check error rates (with Prometheus in Month 6). If errors rise, set green's weight back to 0.
**বাংলা:** এখন green-এর ওজন বাড়ান: ২৫% → ৫০% → ১০০%। প্রতিবার এরর রেট দেখুন; বাড়লে green-এর ওজন ০ করুন।

> 💡 **Sticky canary:** with weights, a user may flip between versions on every request. Use `split_clients` on a cookie or user ID so each user consistently sees one version.
> প্রতিটি ইউজারকে একই ভার্সন দেখাতে কুকি/ইউজার ID দিয়ে `split_clients` ব্যবহার করুন।

```bash
docker compose down
```

---

## ✅ Exercises | অনুশীলন

1. Make `switch.sh` detect the current color automatically and switch to the other one (`./switch.sh` with no args). | স্বয়ংক্রিয়ভাবে বর্তমান রঙ খুঁজে অন্যটিতে সুইচ।
2. Implement a sticky canary using `split_clients "${remote_addr}" $bucket { 10% green; * blue; }`. | স্টিকি ক্যানারি তৈরি করুন।
3. Write `canary.sh` that steps 10 → 25 → 50 → 100%, running a smoke test between steps and rolling back on failure. | ধাপে ধাপে ক্যানারি স্ক্রিপ্ট লিখুন।
4. Design an expand/contract plan to rename the `notes.text` column to `notes.body` with zero downtime. | শূন্য ডাউনটাইমে কলাম রিনেমের পরিকল্পনা করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Explain blue-green vs canary deployment. | ব্লু-গ্রিন বনাম ক্যানারি?
2. Which strategy gives the fastest rollback? Which the smallest blast radius? | দ্রুততম রোলব্যাক ও ক্ষুদ্রতম blast radius?
3. How do you handle database migrations with zero-downtime deployments? | শূন্য ডাউনটাইমে DB মাইগ্রেশন কীভাবে?
4. What do you monitor during a canary rollout? | ক্যানারির সময় কী মনিটর করবেন?
5. When is a "recreate" deployment acceptable? | কখন recreate গ্রহণযোগ্য?

## 📚 Resources | রিসোর্স

- [Martin Fowler: BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html)
- [Martin Fowler: CanaryRelease](https://martinfowler.com/bliki/CanaryRelease.html)
- [Argo Rollouts](https://argoproj.github.io/rollouts/)
- [Expand and contract pattern](https://www.prisma.io/dataguide/types/relational/expand-and-contract-pattern)

---

[⬅️ Day 051](day-051-artifact-repositories.md) | [🏠 Home](../README.md) | [Day 053 ➡️](day-053-feature-flags-release-management.md)
