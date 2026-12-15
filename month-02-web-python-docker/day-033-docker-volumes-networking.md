# Day 033: Docker Volumes & Networking | দিন ৩৩: Docker ভলিউম ও নেটওয়ার্কিং

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 032](day-032-dockerfile-best-practices.md) | [🏠 Home](../README.md) | [Day 034 ➡️](day-034-docker-compose.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Persist data with volumes and bind mounts | ভলিউম ও বাইন্ড মাউন্ট দিয়ে ডেটা সংরক্ষণ
- Back up and restore a volume | ভলিউম ব্যাকআপ ও রিস্টোর
- Understand Docker network drivers | Docker নেটওয়ার্ক ড্রাইভার বোঝা
- Connect containers by name with user-defined networks | নাম ধরে কন্টেইনার সংযোগ

---

## 💾 1. The Problem: Containers are Ephemeral | সমস্যা: কন্টেইনার ক্ষণস্থায়ী

**English:** Anything written to a container's writable layer **disappears when the container is removed**. For databases, uploads and other data you need storage that lives **outside** the container.
**বাংলা:** কন্টেইনারের লেখার যোগ্য লেয়ারে যা লেখা হয়, কন্টেইনার মুছলে **তা হারিয়ে যায়**। ডেটাবেস, আপলোড ইত্যাদির জন্য কন্টেইনারের **বাইরে** থাকা স্টোরেজ দরকার।

```mermaid
flowchart LR
    subgraph C["📦 Container"]
        A["/var/lib/postgresql/data"]
        B["/app/config"]
        T["/tmp/cache"]
    end
    A -- "named volume" --> V[("🗄️ pgdata<br/>/var/lib/docker/volumes/...<br/>managed by Docker")]
    B -- "bind mount" --> H["📁 ./config on host<br/>(you manage it)"]
    T -- "tmpfs" --> M["🧠 RAM only"]
```

| Type | Syntax | Best for (EN) | কোথায় ভালো (বাংলা) |
|------|--------|---------------|---------------------|
| **Named volume** | `-v pgdata:/var/lib/postgresql/data` | Databases, persistent app data | ডেটাবেস, স্থায়ী ডেটা |
| **Bind mount** | `-v $(pwd)/src:/app` | Dev hot-reload, config files | ডেভেলপমেন্ট, কনফিগ ফাইল |
| **tmpfs** | `--tmpfs /tmp` | Temporary, sensitive scratch data | অস্থায়ী, সংবেদনশীল ডেটা |

---

## 🛠️ Hands-on Lab 1: Volumes | হাতে-কলমে ১: ভলিউম

```bash
# ❌ Without a volume: data lost | ভলিউম ছাড়া: ডেটা হারায়
docker run -d --name pg1 -e POSTGRES_PASSWORD=pw postgres:16
sleep 5 && docker exec pg1 psql -U postgres -c "CREATE TABLE t(x int); INSERT INTO t VALUES (42);"
docker rm -f pg1
docker run -d --name pg1 -e POSTGRES_PASSWORD=pw postgres:16
sleep 5 && docker exec pg1 psql -U postgres -c "SELECT * FROM t;"    # ERROR: relation "t" does not exist 😱
docker rm -f pg1

# ✅ With a named volume: data survives | নেমড ভলিউমে: ডেটা থেকে যায়
docker volume create pgdata
docker run -d --name pg2 -e POSTGRES_PASSWORD=pw -v pgdata:/var/lib/postgresql/data postgres:16
sleep 5 && docker exec pg2 psql -U postgres -c "CREATE TABLE t(x int); INSERT INTO t VALUES (42);"
docker rm -f pg2
docker run -d --name pg2 -e POSTGRES_PASSWORD=pw -v pgdata:/var/lib/postgresql/data postgres:16
sleep 5 && docker exec pg2 psql -U postgres -c "SELECT * FROM t;"    # 42 ✅

docker volume ls
docker volume inspect pgdata          # Mountpoint on host | হোস্টে অবস্থান
```

### Back up & restore a volume | ভলিউম ব্যাকআপ ও রিস্টোর

```bash
# Backup: a throwaway container mounts the volume + current dir, then tars it
# ব্যাকআপ: একটি অস্থায়ী কন্টেইনার ভলিউম ও বর্তমান ফোল্ডার মাউন্ট করে tar করে
docker stop pg2
docker run --rm -v pgdata:/data -v "$(pwd)":/backup alpine tar czf /backup/pgdata.tar.gz -C /data .
ls -lh pgdata.tar.gz

# Restore into a new volume | নতুন ভলিউমে রিস্টোর
docker volume create pgdata_restored
docker run --rm -v pgdata_restored:/data -v "$(pwd)":/backup alpine tar xzf /backup/pgdata.tar.gz -C /data
docker rm -f pg2
```

> 💡 For databases, a logical dump (`pg_dump`, Day 026) is usually safer than copying raw files. Use `docker exec pg2 pg_dump ...`.
> ডেটাবেসের জন্য সাধারণত `pg_dump` বেশি নিরাপদ।

### Bind mount for development | ডেভেলপমেন্টের জন্য বাইন্ড মাউন্ট

```bash
mkdir -p ~/docker-lab/site && echo "<h1>v1</h1>" > ~/docker-lab/site/index.html
docker run -d --name dev -p 8091:80 -v ~/docker-lab/site:/usr/share/nginx/html:ro nginx:1.27-alpine
curl localhost:8091                               # v1
echo "<h1>v2: edited on host!</h1>" > ~/docker-lab/site/index.html
curl localhost:8091                               # v2, no rebuild needed ⚡
docker rm -f dev
```

> `:ro` = read-only. The container can't modify your files. | কন্টেইনার আপনার ফাইল বদলাতে পারবে না।

## 🌐 2. Docker Networking | Docker নেটওয়ার্কিং

| Driver | What it does (EN) | কী করে (বাংলা) |
|--------|-------------------|----------------|
| **bridge** (default) | Private network on the host; NAT to outside | হোস্টে প্রাইভেট নেটওয়ার্ক |
| **user-defined bridge** ⭐ | Like bridge + **automatic DNS by container name** | কন্টেইনারের নাম দিয়ে **স্বয়ংক্রিয় DNS** |
| **host** | Shares the host's network stack (no isolation) | হোস্টের নেটওয়ার্ক শেয়ার |
| **none** | No networking | নেটওয়ার্ক নেই |
| **overlay** | Spans multiple hosts (Swarm) | একাধিক হোস্ট জুড়ে |

```mermaid
flowchart TB
    U["🌐 Users"] -- ":8000 (published)" --> API
    subgraph NET["🔒 user-defined network: notes-net (172.20.0.0/16)"]
        API["📦 api<br/>172.20.0.4"] -- "postgres://db:5432" --> DB["📦 db<br/>172.20.0.2"]
        API -- "redis://cache:6379" --> RC["📦 cache<br/>172.20.0.3"]
    end
    NOTE["db & cache have NO published ports:<br/>unreachable from outside ✅"]
```

**English:** On a **user-defined network**, Docker runs an embedded DNS server (`127.0.0.11`), so containers reach each other by **name** (`db`, `cache`). IPs can change, but names don't. Only publish ports (`-p`) for services that must be reachable from outside.

**বাংলা:** **ইউজার-ডিফাইনড নেটওয়ার্কে** Docker একটি এমবেডেড DNS সার্ভার (`127.0.0.11`) চালায় — তাই কন্টেইনারগুলো **নাম** দিয়ে (`db`, `cache`) একে অপরকে খুঁজে পায়। IP বদলাতে পারে, নাম নয়। শুধু বাইরে থেকে দরকারি সার্ভিসের পোর্ট (`-p`) publish করুন।

## 🛠️ Hands-on Lab 2: Notes App on a Docker Network | হাতে-কলমে ২: Docker নেটওয়ার্কে Notes অ্যাপ

```bash
docker network create notes-net
docker network ls

# Database: volume, no published port | ভলিউমসহ, পোর্ট publish নেই
docker run -d --name db --network notes-net \
  -e POSTGRES_USER=notes -e POSTGRES_PASSWORD=notes -e POSTGRES_DB=notes \
  -v notes-pgdata:/var/lib/postgresql/data postgres:16

# Cache
docker run -d --name cache --network notes-net redis:7-alpine

# API: the only published port | শুধু এটির পোর্ট publish
sleep 5
docker run -d --name api --network notes-net -p 8000:8000 \
  -e DATABASE_URL=postgresql://notes:notes@db:5432/notes \
  -e REDIS_URL=redis://cache:6379/0 \
  notes-api:0.4

sleep 3
curl -s localhost:8000/health | jq
curl -s -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d '{"text":"containers talk by name!"}'
curl -s localhost:8000/api/notes | jq
docker ps                                # api shows (healthy) ✅
```

**Explore the network | নেটওয়ার্ক পরিদর্শন:**

```bash
docker network inspect notes-net | jq '.[0].Containers[] | {Name, IPv4Address}'
docker run --rm --network notes-net alpine nslookup db        # DNS works ✅
docker run --rm --network notes-net alpine ping -c 2 cache
docker run --rm alpine nslookup db                            # ❌ default bridge: no name DNS
```

**Prove the data persists | ডেটা স্থায়ী প্রমাণ:**
```bash
docker rm -f api db cache
# ...recreate the three containers with the same commands as above...
# curl localhost:8000/api/notes → the note is still there ✅ (notes-pgdata volume)
```

Notice how many long commands that was? **Tomorrow, Docker Compose turns it all into one file.**
কতগুলো লম্বা কমান্ড লাগল দেখলেন? **আগামীকাল Docker Compose এগুলো একটি ফাইলে নিয়ে আসবে।**

### Cleanup | পরিষ্কার
```bash
docker rm -f api db cache
docker network rm notes-net
docker volume rm pgdata pgdata_restored        # keep notes-pgdata for tomorrow if you like
```

---

## ✅ Exercises | অনুশীলন

1. Run 2 API containers (`api1`, `api2`) on `notes-net` and an Nginx container in front of them that load-balances using the names `api1`/`api2` (Day 015 config). | দুটি API-র সামনে Nginx লোড ব্যালান্সার চালান।
2. Run a container with `--network host` and compare `ip addr` with a normal one. | host নেটওয়ার্ক তুলনা করুন।
3. Run a container with `--read-only --tmpfs /tmp`. Why is this good for security? | রিড-অনলি কন্টেইনার কেন নিরাপদ?
4. Write `volume-backup.sh <volume>` that creates a timestamped tar.gz backup. | ভলিউম ব্যাকআপ স্ক্রিপ্ট লিখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Volume vs bind mount: when do you use each? | কখন কোনটা?
2. How do containers find each other by name? | কন্টেইনার কীভাবে নাম দিয়ে একে অপরকে খুঁজে পায়?
3. Why shouldn't you publish the database port? | কেন ডেটাবেস পোর্ট publish করবেন না?
4. What happens to data in a container's writable layer when it is removed? | কন্টেইনার মুছলে ডেটার কী হয়?
5. How do you back up a Docker volume? | Docker ভলিউম কীভাবে ব্যাকআপ করবেন?

## 📚 Resources | রিসোর্স

- [Docker: Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker: Networking overview](https://docs.docker.com/engine/network/)

---

[⬅️ Day 032](day-032-dockerfile-best-practices.md) | [🏠 Home](../README.md) | [Day 034 ➡️](day-034-docker-compose.md)
