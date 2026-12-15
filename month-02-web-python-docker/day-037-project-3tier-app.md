# Day 037: 🧪 Project — Containerize a 3-Tier App | দিন ৩৭: প্রজেক্ট — ৩-স্তরের অ্যাপ কন্টেইনারাইজ

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~4 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৪ ঘণ্টা

[⬅️ Day 036](day-036-docker-security-debugging.md) | [🏠 Home](../README.md) | [Day 038 ➡️](day-038-build-tools-versioning.md)

---

## 🎯 Project Goal | প্রজেক্টের লক্ষ্য

**English:** Combine everything from Weeks 5–8 into one production-style stack: a web frontend, the Notes API, PostgreSQL and Redis. Use **network segmentation**, health checks, non-root images, hardening, persistent volumes and a `Makefile`, all started with one command.

**বাংলা:** সপ্তাহ ৫–৮-এর সবকিছু একটি প্রোডাকশন-স্টাইল স্ট্যাকে মিলিয়ে নিন: ওয়েব ফ্রন্টএন্ড, Notes API, PostgreSQL ও Redis — **নেটওয়ার্ক বিভাজন**, হেলথ চেক, non-root ইমেজ, হার্ডেনিং, স্থায়ী ভলিউম ও `Makefile`সহ, এক কমান্ডে চালু।

## 🏗️ Architecture | আর্কিটেকচার

```mermaid
flowchart LR
    U["👤 Browser"] -- ":8080" --> WEB
    subgraph FE["🌐 network: frontend"]
        WEB["🟩 web<br/>Nginx (non-root)<br/>static UI + /api proxy"]
        API["🐍 api<br/>Gunicorn + Flask"]
    end
    subgraph BE["🔒 network: backend (internal: true)"]
        API2["🐍 api"]
        DB[("🐘 db<br/>PostgreSQL")]
        RC[("⚡ cache<br/>Redis")]
    end
    WEB -- "/api/* → api:8000" --> API
    API -.same container.- API2
    API2 --> DB
    API2 --> RC
    DB --- V[("💾 pgdata")]
```

**English:** The `backend` network is **internal**: it has no route to the internet, and `web` can't reach the database at all. Only `web` publishes a port. This is the same pattern as public/private subnets in a cloud VPC (Day 011, Month 4).

**বাংলা:** `backend` নেটওয়ার্কটি **internal** — ইন্টারনেটে কোনো রুট নেই, আর `web` ডেটাবেসে পৌঁছাতেই পারে না। শুধু `web` পোর্ট publish করে। ক্লাউড VPC-এর পাবলিক/প্রাইভেট সাবনেটের একই প্যাটার্ন (Day 011, মাস ৪)।

## 📁 Project Structure | প্রজেক্ট কাঠামো

```text
notes-stack/
├── api/
│   ├── app.py               # from Day 027 | Day 027 থেকে
│   ├── requirements.txt
│   ├── Dockerfile           # from Day 032 (multi-stage, non-root, healthcheck)
│   └── .dockerignore
├── web/
│   ├── index.html           # 🆕 simple UI
│   ├── nginx.conf           # 🆕 static + reverse proxy
│   └── Dockerfile           # 🆕
├── compose.yaml             # 🆕
├── .env.example
├── .gitignore
├── Makefile                 # 🆕
└── README.md
```

```bash
mkdir -p ~/notes-stack/{api,web} && cd ~/notes-stack
cp ~/notes-app/{app.py,requirements.txt,Dockerfile,.dockerignore} api/
git init
```

---

## 🛠️ Step 1: The Frontend | ধাপ ১: ফ্রন্টএন্ড

`web/index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>📝 Notes | নোটস</title>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 640px; margin: 3rem auto; padding: 0 1rem; }
    form { display: flex; gap: .5rem; } input { flex: 1; padding: .6rem; } button { padding: .6rem 1rem; }
    li { padding: .4rem 0; border-bottom: 1px solid #eee; } small { color: #888; }
  </style>
</head>
<body>
  <h1>📝 Notes | নোটস</h1>
  <form id="f"><input id="t" placeholder="Write a note… | একটি নোট লিখুন…" required><button>Add</button></form>
  <ul id="list"></ul>
  <small id="meta"></small>
  <script>
    async function load() {
      const r = await fetch('/api/notes');
      const notes = await r.json();
      document.getElementById('list').innerHTML =
        notes.map(n => `<li>#${n.id} ${n.text.replace(/</g, '&lt;')}</li>`).join('');
      document.getElementById('meta').textContent = 'cache: ' + r.headers.get('X-Cache');
    }
    document.getElementById('f').onsubmit = async (e) => {
      e.preventDefault();
      const t = document.getElementById('t');
      await fetch('/api/notes', { method: 'POST', headers: {'Content-Type': 'application/json'},
                                  body: JSON.stringify({ text: t.value }) });
      t.value = ''; load();
    };
    load();
  </script>
</body>
</html>
```

`web/nginx.conf`
```nginx
server {
    listen 8080;                          # non-root can't bind 80 | non-root ৮০ বাইন্ড করতে পারে না
    server_tokens off;
    root /usr/share/nginx/html;

    location / {
        try_files $uri /index.html;
    }

    location /api/ {
        proxy_pass http://api:8000;       # Docker DNS name | Docker DNS নাম
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location = /health {
        proxy_pass http://api:8000/health;
    }
}
```

`web/Dockerfile`
```dockerfile
FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s CMD wget -qO- http://localhost:8080/ >/dev/null || exit 1
```

## 🛠️ Step 2: Compose File | ধাপ ২: Compose ফাইল

`compose.yaml`
```yaml
name: notes

x-hardening: &hardening                  # YAML anchor (Day 025) | পুনঃব্যবহার
  read_only: true
  tmpfs: [/tmp]
  cap_drop: [ALL]
  security_opt: ["no-new-privileges:true"]
  restart: unless-stopped

services:
  web:
    <<: *hardening
    build: ./web
    image: notes-web:${VERSION:-dev}
    ports: ["${WEB_PORT:-8080}:8080"]
    tmpfs: [/tmp, /var/cache/nginx, /var/run]   # nginx needs writable dirs | nginx-এর লেখার জায়গা
    depends_on:
      api: { condition: service_healthy }
    networks: [frontend]

  api:
    <<: *hardening
    build: ./api
    image: notes-api:${VERSION:-dev}
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
      REDIS_URL: redis://cache:6379/0
    depends_on:
      db: { condition: service_healthy }
      cache: { condition: service_healthy }
    deploy:
      resources:
        limits: { memory: 256M, cpus: "0.5" }
    networks: [frontend, backend]

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes: [pgdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      retries: 10
    restart: unless-stopped
    networks: [backend]

  cache:
    image: redis:7-alpine
    command: ["redis-server", "--maxmemory", "64mb", "--maxmemory-policy", "allkeys-lru"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
    restart: unless-stopped
    networks: [backend]

networks:
  frontend:
  backend:
    internal: true                       # no internet, not reachable from web | ইন্টারনেট নেই

volumes:
  pgdata:
```

`.env.example` (copy to `.env` and set a real password | `.env`-এ কপি করে পাসওয়ার্ড দিন)
```dotenv
POSTGRES_USER=notes
POSTGRES_PASSWORD=
POSTGRES_DB=notes
WEB_PORT=8080
VERSION=dev
```

`.gitignore`
```gitignore
.env
__pycache__/
.venv/
backups/
```

## 🛠️ Step 3: Makefile, One-Word Commands | ধাপ ৩: Makefile

**English:** A `Makefile` gives everyone on the team (and CI) the same short commands. No one has to remember long flags.
**বাংলা:** `Makefile` টিমের সবাইকে (ও CI-কে) একই ছোট কমান্ড দেয় — কাউকে লম্বা ফ্ল্যাগ মনে রাখতে হয় না।

`Makefile` (⚠️ recipe lines must start with a **TAB** | রেসিপি লাইন **TAB** দিয়ে শুরু)
```makefile
.PHONY: help up down logs ps build scan backup clean

help:            ## Show this help | সাহায্য
	@grep -E '^[a-z]+:.*##' $(MAKEFILE_LIST) | awk -F':.*## ' '{printf "  \033[36m%-10s\033[0m %s\n", $$1, $$2}'

.env:
	@cp .env.example .env && sed -i "s/^POSTGRES_PASSWORD=$$/POSTGRES_PASSWORD=$$(openssl rand -hex 16)/" .env
	@echo "Created .env with a random password"

up: .env         ## Build & start the stack | চালু
	docker compose up -d --build
	@echo "👉 http://localhost:8080"

down:            ## Stop & remove containers | বন্ধ
	docker compose down

logs:            ## Follow logs | লগ
	docker compose logs -f

ps:              ## Show status | অবস্থা
	docker compose ps

scan:            ## Scan images with Trivy | স্ক্যান
	docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image --severity HIGH,CRITICAL notes-api:dev
	docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image --severity HIGH,CRITICAL notes-web:dev

backup:          ## Dump the database to ./backups | ব্যাকআপ
	@mkdir -p backups
	docker compose exec -T db sh -c 'pg_dump -U "$$POSTGRES_USER" -Fc "$$POSTGRES_DB"' > backups/notes_$$(date +%F_%H%M).dump
	@ls -lh backups | tail -1

clean:           ## ⚠️ Remove everything including data | সব মুছে ফেলুন
	docker compose down -v --rmi local
```

## 🛠️ Step 4: Run & Verify | ধাপ ৪: চালু ও যাচাই

```bash
make help
make up
make ps                     # all services (healthy) ✅
# Open http://localhost:8080 in the browser and add notes | ব্রাউজারে খুলে নোট যোগ করুন
curl -s localhost:8080/health | jq
curl -s localhost:8080/api/notes | jq
```

**Verify the security design | নিরাপত্তা নকশা যাচাই:**

```bash
# 1. web cannot even resolve the database name | web ডেটাবেসের নামই খুঁজে পায় না
docker compose exec web sh -c 'wget -qT2 -O- http://db:5432' ; echo "↑ should fail: bad address 'db' ✅"
# 2. db & cache (backend only) have no internet | শুধু backend-এ থাকা সার্ভিসের ইন্টারনেট নেই
docker compose exec cache sh -c 'wget -qT3 -O- https://example.com >/dev/null' ; echo "↑ should fail ✅"
#    (api CAN reach the internet, because it is also on 'frontend'. See reflection question 1.)
#    (api ইন্টারনেটে যেতে পারে, কারণ এটি 'frontend'-এও আছে — ভাবনার প্রশ্ন ১ দেখুন)
# 3. containers are not root and read-only | root নয়, রিড-অনলি
docker compose exec api id
docker compose exec api sh -c 'touch /app/x' ; echo "↑ read-only ✅"
# 4. data survives a full restart | পুরো রিস্টার্টেও ডেটা থাকে
make down && make up && curl -s localhost:8080/api/notes | jq length
make backup
make scan
```

---

## 🌟 Stretch Goals | অতিরিক্ত চ্যালেঞ্জ

1. Scale the API to 3 replicas (`docker compose up -d --scale api=3`) and show `/health` hostnames rotating. | API ৩টিতে স্কেল করুন।
2. Add the Day 027 `worker` service and an endpoint that enqueues a job. | worker ও জব এন্ডপয়েন্ট যোগ করুন।
3. Use Compose `secrets:` for the DB password instead of `.env`. | Compose secrets ব্যবহার করুন।
4. Add a `restore` target to the Makefile, then test a full backup → `make clean` → restore cycle. | রিস্টোর টার্গেট যোগ করে পরীক্ষা করুন।

## 📤 Submit | জমা দিন

**English:** Push `notes-stack` to GitHub with branch protection and a README showing the architecture diagram, `make up` usage and a screenshot of the UI.
**বাংলা:** `notes-stack` GitHub-এ push করুন — README-তে আর্কিটেকচার ডায়াগ্রাম, `make up` ব্যবহার ও UI-এর স্ক্রিনশট দিন।

## 🧠 Reflection Questions | ভাবনার প্রশ্ন

1. Why is the `backend` network `internal: true`? Why can `api` still reach the internet while `db` and `cache` cannot? Is that what you want? | `api` কেন ইন্টারনেটে যেতে পারে কিন্তু `db`/`cache` পারে না? এটা কি কাঙ্ক্ষিত?
2. Why does `web` use port 8080 instead of 80? | কেন ৮০৮০?
3. What single points of failure remain in this design? | কোন single point of failure রয়ে গেছে?

---

[⬅️ Day 036](day-036-docker-security-debugging.md) | [🏠 Home](../README.md) | [Day 038 ➡️](day-038-build-tools-versioning.md)
