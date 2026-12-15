# Day 031: Docker Images & Dockerfile | দিন ৩১: Docker ইমেজ ও Dockerfile

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 030](day-030-docker-intro.md) | [🏠 Home](../README.md) | [Day 032 ➡️](day-032-dockerfile-best-practices.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand images, layers and the build cache | ইমেজ, লেয়ার ও বিল্ড ক্যাশ বোঝা
- Learn every common Dockerfile instruction | সব কমন Dockerfile নির্দেশনা শেখা
- Know `CMD` vs `ENTRYPOINT` and `COPY` vs `ADD` | `CMD` বনাম `ENTRYPOINT`, `COPY` বনাম `ADD`
- Containerize the Notes app | Notes অ্যাপ কন্টেইনারাইজ করা

---

## 🧅 1. Images are Layers | ইমেজ হলো লেয়ারের স্তূপ

**English:** An image is a stack of **read-only layers**. Each Dockerfile instruction that changes files (`RUN`, `COPY`, `ADD`) creates a new layer. When you run a container, Docker adds a thin **writable layer** on top. Layers are shared between images and cached during builds. That's why Docker is fast and storage-efficient.

**বাংলা:** ইমেজ হলো **রিড-অনলি লেয়ারের** স্তূপ। Dockerfile-এর যে নির্দেশনা ফাইল পরিবর্তন করে (`RUN`, `COPY`, `ADD`) সেটি নতুন লেয়ার তৈরি করে। কন্টেইনার চালালে Docker উপরে একটি পাতলা **লেখার যোগ্য লেয়ার** যোগ করে। লেয়ার বিভিন্ন ইমেজে শেয়ার হয় এবং বিল্ডে ক্যাশ হয় — তাই Docker দ্রুত ও কম জায়গা নেয়।

```mermaid
flowchart TB
    W["✏️ Container writable layer (deleted with container)"]
    L4["Layer 4: COPY . . (your code: changes often)"]
    L3["Layer 3: RUN pip install (dependencies)"]
    L2["Layer 2: COPY requirements.txt"]
    L1["Layer 1: python:3.12-slim (base OS + Python)"]
    W --- L4 --- L3 --- L2 --- L1
```

## ⚡ 2. The Build Cache | বিল্ড ক্যাশ

**English:** Docker reuses a cached layer if the instruction **and** its inputs haven't changed. Once one layer changes, **every layer after it** is rebuilt. Rule: **put things that change rarely first and things that change often last.**

**বাংলা:** নির্দেশনা ও তার ইনপুট না বদলালে Docker ক্যাশ করা লেয়ার ব্যবহার করে। একটি লেয়ার বদলালে **তার পরের সব লেয়ার** আবার বিল্ড হয়। নিয়ম: **কম বদলায় এমন জিনিস আগে, বেশি বদলায় এমন জিনিস পরে।**

```dockerfile
# ❌ Bad: any code change re-installs ALL dependencies (slow!)
COPY . .
RUN pip install -r requirements.txt

# ✅ Good: dependencies cached until requirements.txt changes
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

## 📜 3. Dockerfile Instructions | Dockerfile নির্দেশনা

| Instruction | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|-------------|--------------|------------------|
| `FROM image:tag` | Base image (must be first) | ভিত্তি ইমেজ |
| `WORKDIR /app` | Set & create working directory | কাজের ডিরেক্টরি |
| `COPY src dest` | Copy files from build context | ফাইল কপি |
| `ADD src dest` | Like COPY + extracts tar / URLs (prefer COPY) | COPY-এর মতো, অতিরিক্ত ক্ষমতা |
| `RUN cmd` | Execute at **build** time (creates a layer) | **বিল্ডের** সময় কমান্ড |
| `ENV KEY=value` | Environment variable (build + runtime) | এনভায়রনমেন্ট ভেরিয়েবল |
| `ARG NAME=default` | Build-time variable only | শুধু বিল্ড-টাইম ভেরিয়েবল |
| `EXPOSE 8000` | Documents the port (doesn't publish!) | পোর্ট নথিভুক্ত (publish করে না!) |
| `USER appuser` | Run as non-root user | non-root ইউজার |
| `CMD [...]` | Default command at **run** time (overridable) | চালানোর সময় ডিফল্ট কমান্ড |
| `ENTRYPOINT [...]` | Fixed executable; CMD becomes its args | স্থির এক্সিকিউটেবল |
| `HEALTHCHECK` | How Docker checks if the app is healthy | হেলথ চেক |
| `LABEL k=v` | Metadata (maintainer, version) | মেটাডেটা |

### CMD vs ENTRYPOINT | CMD বনাম ENTRYPOINT

```dockerfile
ENTRYPOINT ["ping"]
CMD ["-c", "3", "google.com"]
```

```bash
docker run myping                  # → ping -c 3 google.com
docker run myping -c 1 github.com  # → ping -c 1 github.com  (CMD replaced)
```

**English:** Use the **exec form** `["a", "b"]`, not the shell form `a b`. With the exec form your app becomes PID 1 and receives `SIGTERM` on `docker stop` for a graceful shutdown.
**বাংলা:** **exec ফর্ম** `["a", "b"]` ব্যবহার করুন, shell ফর্ম `a b` নয় — তাহলে অ্যাপ PID 1 হয় এবং `docker stop`-এ `SIGTERM` পেয়ে সুন্দরভাবে বন্ধ হয়।

---

## 🛠️ Hands-on Lab 1: Your First Image | হাতে-কলমে ১: প্রথম ইমেজ

```bash
mkdir -p ~/docker-lab/hello && cd ~/docker-lab/hello
cat > index.html <<'EOF'
<h1>🐳 Hello from my own Docker image! | আমার নিজের Docker ইমেজ থেকে হ্যালো!</h1>
EOF
cat > Dockerfile <<'EOF'
FROM nginx:1.27-alpine
LABEL maintainer="you@example.com"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
EOF

docker build -t hello-web:1.0 .
docker images hello-web
docker run -d --name hello -p 8090:80 hello-web:1.0
curl localhost:8090
docker history hello-web:1.0       # see the layers | লেয়ার দেখুন
docker rm -f hello
```

## 🛠️ Hands-on Lab 2: Containerize the Notes App | হাতে-কলমে ২: Notes অ্যাপ কন্টেইনারাইজ

```bash
cd ~/notes-app
ls        # app.py  requirements.txt  .venv/  (from Days 024–027)
```

`.dockerignore`: keeps the build context small and secret-free | বিল্ড কনটেক্সট ছোট ও সিক্রেটমুক্ত রাখে:
```text
.venv/
__pycache__/
*.pyc
.git/
.env
*.dump
```

`Dockerfile`
```dockerfile
FROM python:3.12-slim

WORKDIR /app

# 1. Dependencies first (cached) | আগে ডিপেন্ডেন্সি (ক্যাশ হবে)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 2. Then the code (changes often) | তারপর কোড
COPY . .

ENV PORT=8000
EXPOSE 8000

CMD ["gunicorn", "--workers", "2", "--bind", "0.0.0.0:8000", "app:app"]
```

```bash
docker build -t notes-api:0.1 .
docker images notes-api
```

**Run it against Postgres & Redis containers | Postgres ও Redis কন্টেইনারের সাথে চালান:**

```bash
docker run -d --name pg -e POSTGRES_USER=notes -e POSTGRES_PASSWORD=notes -e POSTGRES_DB=notes -p 5434:5432 postgres:16
docker run -d --name rd -p 6381:6379 redis:7-alpine
sleep 5

docker run -d --name api -p 8000:8000 \
  --add-host=host.docker.internal:host-gateway \
  -e DATABASE_URL=postgresql://notes:notes@host.docker.internal:5434/notes \
  -e REDIS_URL=redis://host.docker.internal:6381/0 \
  notes-api:0.1

docker logs api
curl -s localhost:8000/health | jq
curl -s -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d '{"text":"from a container 🐳"}'
curl -s localhost:8000/api/notes | jq
```

> 💡 `host.docker.internal` lets a container reach ports on the host. This is a temporary trick: on Day 033 we'll use proper Docker networks so containers find each other by name.
> এটি একটি সাময়িক কৌশল — Day 033-এ Docker নেটওয়ার্ক দিয়ে কন্টেইনারগুলো নাম ধরে একে অপরকে খুঁজে পাবে।

### Watch the cache work | ক্যাশ কাজ করছে দেখুন

```bash
echo "# comment" >> app.py
time docker build -t notes-api:0.2 .     # pip install step says CACHED ⚡
echo "requests" >> requirements.txt
time docker build -t notes-api:0.3 .     # pip install re-runs (slow) 🐢
git checkout requirements.txt 2>/dev/null || sed -i '$d' requirements.txt
```

### Tags | ট্যাগ

```bash
docker tag notes-api:0.1 notes-api:latest
docker images notes-api
```

> ⚠️ **Avoid `latest` in production.** It's mutable, so you can't tell which version is running. Use explicit versions or Git SHAs (Day 035).
> প্রোডাকশনে `latest` এড়িয়ে চলুন — পরিবর্তনশীল, কোন ভার্সন চলছে বোঝা যায় না।

### Cleanup | পরিষ্কার
```bash
docker rm -f api pg rd
```

## 🧩 4. Build Arguments | বিল্ড আর্গুমেন্ট

```dockerfile
ARG PYTHON_VERSION=3.12
FROM python:${PYTHON_VERSION}-slim
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}       # make it visible at runtime | রানটাইমে দৃশ্যমান
```

```bash
docker build --build-arg APP_VERSION=1.2.3 -t notes-api:1.2.3 .
docker run --rm notes-api:1.2.3 printenv APP_VERSION
```

> ⚠️ Never pass secrets via `ARG`/`ENV`: they're visible in `docker history`! Use BuildKit secrets (`--secret`) instead.
> `ARG`/`ENV` দিয়ে কখনো সিক্রেট দেবেন না — `docker history`-তে দেখা যায়!

---

## ✅ Exercises | অনুশীলন

1. Write a Dockerfile for your Day 024 `uptime_checker.py` with `ENTRYPOINT ["python", "uptime_checker.py"]` and `CMD ["urls.txt"]`. | uptime checker-এর Dockerfile লিখুন।
2. Run `docker history notes-api:0.1`. Which layer is the biggest? | কোন লেয়ার সবচেয়ে বড়?
3. Build the same image with `python:3.12` (non-slim). Compare sizes. | নন-slim দিয়ে বিল্ড করে আকার তুলনা করুন।
4. Override CMD at runtime: `docker run --rm notes-api:0.1 python -c "import flask; print(flask.__version__)"`. | রানটাইমে CMD বদলান।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is an image layer? How does caching work? | লেয়ার কী? ক্যাশ কীভাবে কাজ করে?
2. `CMD` vs `ENTRYPOINT`? | পার্থক্য কী?
3. `COPY` vs `ADD`? | পার্থক্য কী?
4. Why does order matter in a Dockerfile? | Dockerfile-এ ক্রম কেন গুরুত্বপূর্ণ?
5. What does `EXPOSE` actually do? | `EXPOSE` আসলে কী করে?
6. What is the build context and why use `.dockerignore`? | বিল্ড কনটেক্সট কী, `.dockerignore` কেন?

## 📚 Resources | রিসোর্স

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [dive: explore image layers](https://github.com/wagoodman/dive)

---

[⬅️ Day 030](day-030-docker-intro.md) | [🏠 Home](../README.md) | [Day 032 ➡️](day-032-dockerfile-best-practices.md)
