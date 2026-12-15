# Day 034: Docker Compose | দিন ৩৪: Docker Compose

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 033](day-033-docker-volumes-networking.md) | [🏠 Home](../README.md) | [Day 035 ➡️](day-035-container-registries.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Define multi-container apps in `compose.yaml` | `compose.yaml`-এ মাল্টি-কন্টেইনার অ্যাপ
- Use `depends_on` with health checks, env files and profiles | depends_on, env ফাইল ও প্রোফাইল
- Use override files for dev vs prod | dev ও prod-এর জন্য ওভাররাইড ফাইল
- Scale services and manage the stack lifecycle | সার্ভিস স্কেল ও স্ট্যাক পরিচালনা

---

## 📖 1. What is Docker Compose? | Docker Compose কী?

**English:** Yesterday you typed many long `docker run` commands. **Compose** describes the whole application (services, networks, volumes, environment) in one YAML file. `docker compose up` starts everything, and `docker compose down` removes it. The file lives in Git: **infrastructure as code** for local environments.

**বাংলা:** গতকাল অনেক লম্বা `docker run` কমান্ড লিখেছেন। **Compose** পুরো অ্যাপ্লিকেশন (সার্ভিস, নেটওয়ার্ক, ভলিউম, এনভায়রনমেন্ট) একটি YAML ফাইলে বর্ণনা করে। `docker compose up` সব চালু করে, `docker compose down` সব মুছে দেয়। ফাইলটি Git-এ থাকে — লোকাল পরিবেশের জন্য **ইনফ্রাস্ট্রাকচার অ্যাজ কোড**।

```mermaid
flowchart LR
    F["📄 compose.yaml"] -- "docker compose up" --> S
    subgraph S["Stack: notes"]
        N["🌐 default network<br/>notes_default"]
        A["📦 api"] --- N
        D["📦 db"] --- N
        R["📦 cache"] --- N
        V[("💾 volume<br/>notes_pgdata")]
        D --- V
    end
```

> Use the modern `docker compose` (v2 plugin). The old `docker-compose` (v1, Python) is deprecated.
> আধুনিক `docker compose` (v2) ব্যবহার করুন — পুরনো `docker-compose` বাতিল।

---

## 🛠️ Hands-on Lab 1: Compose the Notes Stack | হাতে-কলমে ১: Notes স্ট্যাক

```bash
cd ~/notes-app
```

`.env`: values for variable substitution (**git-ignored!**) | ভেরিয়েবলের মান (**git-ignore করুন!**):
```dotenv
POSTGRES_USER=notes
POSTGRES_PASSWORD=change_me_please
POSTGRES_DB=notes
API_PORT=8000
```

`.env.example`: committed, shows which vars are needed | কমিট করুন, কোন ভেরিয়েবল লাগবে দেখায়:
```dotenv
POSTGRES_USER=notes
POSTGRES_PASSWORD=
POSTGRES_DB=notes
API_PORT=8000
```

`compose.yaml`
```yaml
name: notes

services:
  api:
    build: .                        # build from ./Dockerfile | Dockerfile থেকে বিল্ড
    image: notes-api:dev
    ports:
      - "${API_PORT:-8000}:8000"
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
      REDIS_URL: redis://cache:6379/0
    depends_on:
      db:
        condition: service_healthy  # wait until DB is READY, not just started | প্রস্তুত হওয়া পর্যন্ত অপেক্ষা
      cache:
        condition: service_started
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

  cache:
    image: redis:7-alpine
    command: ["redis-server", "--maxmemory", "64mb", "--maxmemory-policy", "allkeys-lru"]
    restart: unless-stopped

volumes:
  pgdata:
```

```bash
docker compose config              # validate & show the final config | যাচাই
docker compose up -d --build       # build + start in background | বিল্ড ও চালু
docker compose ps
docker compose logs -f api         # Ctrl+C to stop following
curl -s localhost:8000/health | jq
curl -s -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d '{"text":"Hello Compose!"}'
curl -s localhost:8000/api/notes | jq
```

### Why `condition: service_healthy`? | কেন?

```mermaid
sequenceDiagram
    participant C as compose
    participant DB as db
    participant API as api
    C->>DB: start
    Note over DB: initializing… (5–10s)
    loop every 5s
        C->>DB: pg_isready?
    end
    DB-->>C: ✅ healthy
    C->>API: start (DB is ready to accept connections)
```

**English:** Plain `depends_on` only waits for the container to **start**, not for the database to be **ready**. Without a health condition, the API crashes on boot with "connection refused".
**বাংলা:** সাধারণ `depends_on` শুধু কন্টেইনার **চালু** হওয়া পর্যন্ত অপেক্ষা করে, ডেটাবেস **প্রস্তুত** হওয়া পর্যন্ত নয়। হেলথ কন্ডিশন ছাড়া API "connection refused" দিয়ে ক্র্যাশ করে।

## 📋 2. Compose Commands | Compose কমান্ড

| Command | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|---------|--------------|------------------|
| `docker compose up -d` | Create & start all | সব তৈরি ও চালু |
| `docker compose up -d --build` | Rebuild images first | আগে ইমেজ রিবিল্ড |
| `docker compose ps` | Status | অবস্থা |
| `docker compose logs -f [svc]` | Logs | লগ |
| `docker compose exec db psql -U notes` | Shell/command in a service | সার্ভিসে কমান্ড |
| `docker compose run --rm api python -V` | One-off task container | এককালীন কাজ |
| `docker compose restart api` | Restart one service | একটি সার্ভিস রিস্টার্ট |
| `docker compose stop` / `start` | Stop without removing | না মুছে থামানো |
| `docker compose down` | Remove containers + network | কন্টেইনার ও নেটওয়ার্ক মুছে ফেলা |
| `docker compose down -v` | ⚠️ Also delete volumes (DATA!) | ⚠️ ভলিউমও মুছে (ডেটা!) |

```bash
docker compose exec db psql -U notes -c "SELECT * FROM notes;"
docker compose down && docker compose up -d       # data survives (volume) ✅
curl -s localhost:8000/api/notes | jq length
```

## 📈 3. Scaling | স্কেলিং

**English:** `docker compose up -d --scale api=3` runs 3 API containers. But only **one** container can bind host port 8000, so scaling a service with a fixed published port fails. The solution: publish no port on `api`, put a proxy (Nginx) in front, and let Docker DNS spread requests across the replicas. You'll build exactly this in exercise #1.

**বাংলা:** `docker compose up -d --scale api=3` তিনটি API কন্টেইনার চালায় — কিন্তু হোস্টের পোর্ট ৮০০০ মাত্র **একটি** কন্টেইনার নিতে পারে, তাই নির্দিষ্ট পোর্টসহ সার্ভিস স্কেল ব্যর্থ হয়। সমাধান: `api`-তে পোর্ট publish নয়, সামনে প্রক্সি (Nginx) বসান, Docker DNS রেপ্লিকাগুলোতে রিকোয়েস্ট ভাগ করবে — অনুশীলন #১-এ ঠিক এটাই বানাবেন।

## 🧩 4. Override Files: Dev vs Prod | ওভাররাইড ফাইল

**English:** Compose automatically merges `compose.yaml` and `compose.override.yaml`. Put **dev-only** settings in the override file: hot-reload bind mounts, debug ports, admin tools.
**বাংলা:** Compose স্বয়ংক্রিয়ভাবে `compose.yaml` ও `compose.override.yaml` মিলিয়ে নেয়। **শুধু ডেভের** সেটিং ওভাররাইডে রাখুন: হট-রিলোড মাউন্ট, ডিবাগ পোর্ট, অ্যাডমিন টুল।

`compose.override.yaml`
```yaml
services:
  api:
    volumes:
      - ./app.py:/app/app.py          # edit code without rebuilding | রিবিল্ড ছাড়া কোড এডিট
    command: ["gunicorn", "--reload", "--bind", "0.0.0.0:8000", "app:app"]
    environment:
      LOG_LEVEL: debug

  db:
    ports:
      - "5432:5432"                   # expose DB only in dev | শুধু ডেভে DB খোলা

  adminer:                            # DB web UI, dev only
    image: adminer
    ports: ["8081:8080"]
    profiles: ["tools"]               # only started with --profile tools
```

```bash
docker compose up -d                          # base + override (dev)
docker compose --profile tools up -d          # + adminer → http://localhost:8081
docker compose -f compose.yaml up -d          # base only (prod-like) | শুধু বেস
```

## ⚠️ 5. Compose in Production? | প্রোডাকশনে Compose?

**English:** Compose is perfect for **local development, CI test environments and small single-server deployments**. For multi-server, self-healing, auto-scaling production you'll use **Kubernetes** (Month 5), which builds on the same ideas.
**বাংলা:** Compose **লোকাল ডেভেলপমেন্ট, CI টেস্ট পরিবেশ ও ছোট এক-সার্ভার ডিপ্লয়মেন্টের** জন্য চমৎকার। একাধিক সার্ভার, সেলফ-হিলিং, অটো-স্কেলিং প্রোডাকশনের জন্য **Kubernetes** (মাস ৫) — একই ধারণার উপর তৈরি।

---

## ✅ Exercises | অনুশীলন

1. Add an `nginx` service in front of `api` (remove the api `ports:`), then `docker compose up -d --scale api=3` and confirm `/health` shows different hostnames. | Nginx যোগ করে API ৩টিতে স্কেল করুন।
2. Add a `worker` service from Day 027 that uses the same image with a different `command`. | একই ইমেজে worker সার্ভিস যোগ করুন।
3. Add resource limits to `api` (`deploy.resources.limits.memory: 256M`, `cpus: "0.5"`). | রিসোর্স সীমা দিন।
4. Use `docker compose run --rm db pg_dump ...` style to back up the DB to `./backups/`. | Compose দিয়ে ব্যাকআপ নিন।

<details>
<summary>✔️ Hint for #1 | ইঙ্গিত #১</summary>

```yaml
  proxy:
    image: nginx:1.27-alpine
    ports: ["8000:80"]
    volumes: ["./nginx.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on: [api]
```
`nginx.conf`: `server { listen 80; location / { proxy_pass http://api:8000; } }`. Docker DNS round-robins between the api replicas.
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What problem does Docker Compose solve? | Compose কোন সমস্যার সমাধান করে?
2. How do you make a service wait until the DB is ready? | DB প্রস্তুত হওয়া পর্যন্ত কীভাবে অপেক্ষা করাবেন?
3. What's the difference between `down` and `down -v`? | `down` ও `down -v` এর পার্থক্য?
4. How do you manage different settings for dev and prod? | dev ও prod-এর ভিন্ন সেটিং কীভাবে?
5. Would you use Compose in production? When? | প্রোডাকশনে Compose ব্যবহার করবেন? কখন?

## 📚 Resources | রিসোর্স

- [Compose file reference](https://docs.docker.com/reference/compose-file/)
- [Awesome Compose (examples)](https://github.com/docker/awesome-compose)

---

[⬅️ Day 033](day-033-docker-volumes-networking.md) | [🏠 Home](../README.md) | [Day 035 ➡️](day-035-container-registries.md)
