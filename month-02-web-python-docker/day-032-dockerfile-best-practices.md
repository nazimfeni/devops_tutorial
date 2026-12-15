# Day 032: Dockerfile Best Practices & Multi-stage Builds | দিন ৩২: Dockerfile বেস্ট প্র্যাকটিস ও মাল্টি-স্টেজ বিল্ড

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 031](day-031-dockerfile-images.md) | [🏠 Home](../README.md) | [Day 033 ➡️](day-033-docker-volumes-networking.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Make images small, fast to build and secure | ইমেজ ছোট, দ্রুত বিল্ড ও নিরাপদ করা
- Use multi-stage builds | মাল্টি-স্টেজ বিল্ড ব্যবহার
- Run as non-root, add health checks, handle signals | non-root, হেলথ চেক, সিগন্যাল হ্যান্ডলিং
- Lint Dockerfiles with hadolint | hadolint দিয়ে Dockerfile যাচাই

---

## 📖 Why It Matters | কেন জরুরি

**English:** A 1.2 GB image takes longer to push, pull and scale, costs more storage, and usually contains hundreds of unnecessary packages, each one a potential **vulnerability**. A good image is **small, reproducible, non-root and minimal**.

**বাংলা:** ১.২ GB ইমেজ push/pull ও স্কেল করতে বেশি সময় নেয়, বেশি স্টোরেজ খরচ করে, এবং সাধারণত শত শত অপ্রয়োজনীয় প্যাকেজ রাখে — প্রতিটিই সম্ভাব্য **নিরাপত্তা দুর্বলতা**। ভালো ইমেজ হলো **ছোট, পুনরুৎপাদনযোগ্য, non-root ও ন্যূনতম**।

## 🏆 1. The Best-Practice Checklist | বেস্ট প্র্যাকটিস চেকলিস্ট

| # | Practice (EN) | অনুশীলন (বাংলা) |
|---|---------------|-----------------|
| 1 | Use small, official base images (`-slim`, `-alpine`, distroless) | ছোট অফিসিয়াল বেস ইমেজ |
| 2 | **Pin versions** (`python:3.12.7-slim`, not `python`) | ভার্সন নির্দিষ্ট করুন |
| 3 | Order layers for caching (deps before code) | ক্যাশের জন্য লেয়ার ক্রম |
| 4 | Use `.dockerignore` | `.dockerignore` ব্যবহার |
| 5 | Combine `RUN` steps and clean up in the **same** layer | একই লেয়ারে RUN ও ক্লিনআপ |
| 6 | **Multi-stage builds**: build tools don't ship | বিল্ড টুল ফাইনাল ইমেজে নয় |
| 7 | Run as a **non-root USER** | non-root ইউজার |
| 8 | Use the exec form `CMD ["..."]` for signals | সিগন্যালের জন্য exec ফর্ম |
| 9 | Add a `HEALTHCHECK` | হেলথ চেক |
| 10 | No secrets in images; log to stdout | ইমেজে সিক্রেট নয়; লগ stdout-এ |

### #5: Clean up in the same layer | একই লেয়ারে পরিষ্কার

```dockerfile
# ❌ The apt cache stays in layer 1 forever (deleting later doesn't shrink the image)
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*

# ✅ One layer, cache never saved | এক লেয়ার, ক্যাশ সংরক্ষিত হয় না
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```

## 🏗️ 2. Multi-stage Builds | মাল্টি-স্টেজ বিল্ড

**English:** Use one stage with compilers and build tools to **build**, and a second clean, minimal stage to **run**. Only the needed artifacts are copied across. Compilers, caches and source code don't ship.

**বাংলা:** একটি স্টেজে কম্পাইলার ও বিল্ড টুল দিয়ে **বিল্ড** করুন, দ্বিতীয় পরিষ্কার ও ন্যূনতম স্টেজে **চালান**। শুধু প্রয়োজনীয় আর্টিফ্যাক্ট কপি হয় — কম্পাইলার, ক্যাশ ও সোর্স কোড যায় না।

```mermaid
flowchart LR
    subgraph S1["🏗️ Stage 1: builder (~1 GB)"]
        A["Compilers, headers,<br/>pip cache, source"] --> B["📦 Built artifact<br/>(wheels / binary)"]
    end
    subgraph S2["🚀 Stage 2: runtime (~60 MB)"]
        C["Minimal base"] --> D["Only the artifact"]
    end
    B -- "COPY --from=builder" --> D
```

## 🛠️ Hands-on Lab 1: Dramatic Example with Go | হাতে-কলমে ১: Go দিয়ে নাটকীয় উদাহরণ

```bash
mkdir -p ~/docker-lab/goapp && cd ~/docker-lab/goapp
cat > main.go <<'EOF'
package main
import ("fmt"; "net/http")
func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintln(w, "Hello from a tiny Go container! 🐹") })
    http.ListenAndServe(":8080", nil)
}
EOF
cat > go.mod <<'EOF'
module goapp
go 1.23
EOF
```

`Dockerfile.single`
```dockerfile
FROM golang:1.23
WORKDIR /src
COPY . .
RUN go build -o /app .
CMD ["/app"]
```

`Dockerfile.multi`
```dockerfile
# ---- build stage ----
FROM golang:1.23 AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /app .

# ---- runtime stage ----
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /app /app
USER nonroot
EXPOSE 8080
ENTRYPOINT ["/app"]
```

```bash
docker build -f Dockerfile.single -t goapp:single .
docker build -f Dockerfile.multi  -t goapp:multi .
docker images goapp
# goapp  single  ~850MB  😱
# goapp  multi   ~  8MB  🤯  (100x smaller!)
docker run -d --rm -p 8085:8080 --name go goapp:multi && curl localhost:8085 && docker stop go
```

> **Distroless** images have no shell and no package manager, just your app. That means a tiny attack surface.
> **Distroless** ইমেজে শেল বা প্যাকেজ ম্যানেজার নেই — শুধু আপনার অ্যাপ। আক্রমণের সুযোগ খুব কম।

## 🛠️ Hands-on Lab 2: Production-grade Notes Dockerfile | হাতে-কলমে ২: প্রোডাকশন-মানের Notes Dockerfile

```bash
cd ~/notes-app
```

`Dockerfile`
```dockerfile
# syntax=docker/dockerfile:1

# ======== Stage 1: build wheels | হুইল বিল্ড ========
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

# ======== Stage 2: runtime | রানটাইম ========
FROM python:3.12-slim

# Python behaviour for containers | কন্টেইনারের জন্য পাইথন সেটিং
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=8000

# Non-root user | non-root ইউজার
RUN groupadd --system app && useradd --system --gid app --no-create-home app

WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels

COPY --chown=app:app app.py .

USER app
EXPOSE 8000

# slim has no curl → use Python for the health check | curl নেই তাই Python
HEALTHCHECK --interval=15s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/health', timeout=2).status == 200 else 1)"

# exec form → gunicorn is PID 1 and gets SIGTERM | exec ফর্ম
CMD ["gunicorn", "--workers", "2", "--bind", "0.0.0.0:8000", "--access-logfile", "-", "--graceful-timeout", "20", "app:app"]
```

```bash
docker build -t notes-api:0.4 .
docker images notes-api            # compare 0.1 vs 0.4 | তুলনা করুন
docker run --rm notes-api:0.4 id   # uid=... (app), NOT root ✅
```

| Line | Why (EN) | কেন (বাংলা) |
|------|----------|-------------|
| `PYTHONUNBUFFERED=1` | Logs appear immediately in `docker logs` | লগ সাথে সাথে দেখা যায় |
| `USER app` | A container breakout doesn't give root | কন্টেইনার ভাঙলেও root পাবে না |
| `HEALTHCHECK` | `docker ps` shows `(healthy)`; Compose can wait for it | Compose অপেক্ষা করতে পারে |
| `--access-logfile -` | Access logs to stdout (12-factor #11) | লগ stdout-এ |
| `--graceful-timeout` | Finish in-flight requests on stop | চলমান রিকোয়েস্ট শেষ করে বন্ধ |

## 🚦 3. Signals & Graceful Shutdown | সিগন্যাল ও সুন্দরভাবে বন্ধ

```mermaid
sequenceDiagram
    participant D as docker stop
    participant P as PID 1 (gunicorn)
    D->>P: SIGTERM
    P->>P: stop accepting, finish current requests
    P-->>D: exit 0 ✅ (fast)
    Note over D,P: If PID 1 ignores SIGTERM → after 10s Docker sends SIGKILL 💀
```

**English:** With the **shell form** (`CMD gunicorn ...`), PID 1 is `/bin/sh`, which does **not** forward signals. Your app gets killed hard after 10 s. Always use the exec form. If your entrypoint must be a script, end it with `exec "$@"`.
**বাংলা:** **shell ফর্মে** PID 1 হয় `/bin/sh`, যা সিগন্যাল পাঠায় **না** — ১০ সেকেন্ড পর অ্যাপ জোর করে বন্ধ হয়। সবসময় exec ফর্ম ব্যবহার করুন। এন্ট্রিপয়েন্ট স্ক্রিপ্ট হলে শেষে `exec "$@"` দিন।

## 🔍 4. Lint with hadolint | hadolint দিয়ে যাচাই

```bash
docker run --rm -i hadolint/hadolint < Dockerfile
docker run --rm -i hadolint/hadolint < ~/docker-lab/goapp/Dockerfile.single
```

---

## ✅ Exercises | অনুশীলন

1. Build `notes-api` with `python:3.12-alpine` as the runtime. Does `psycopg[binary]` work? What problems appear? (Hint: musl vs glibc.) | alpine দিয়ে বিল্ড করে সমস্যা খুঁজুন।
2. Fix every hadolint warning in your Dockerfiles. | সব hadolint সতর্কতা ঠিক করুন।
3. Use `dive notes-api:0.4` to find wasted space. | dive দিয়ে নষ্ট জায়গা খুঁজুন।
4. Time `docker stop` on an image using the shell-form CMD vs the exec form. | shell বনাম exec ফর্মে stop-এর সময় মাপুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you reduce Docker image size? Give 5 ways. | ইমেজের আকার কমানোর ৫টি উপায়।
2. What is a multi-stage build? | মাল্টি-স্টেজ বিল্ড কী?
3. Why should containers not run as root? | কেন root হিসেবে চালানো উচিত নয়?
4. Why does `docker stop` sometimes take 10 seconds? | `docker stop` কেন কখনো ১০ সেকেন্ড নেয়?
5. What are distroless images? | distroless ইমেজ কী?

## 📚 Resources | রিসোর্স

- [Docker: Building best practices](https://docs.docker.com/build/building/best-practices/)
- [hadolint](https://github.com/hadolint/hadolint)
- [Distroless images](https://github.com/GoogleContainerTools/distroless)

---

[⬅️ Day 031](day-031-dockerfile-images.md) | [🏠 Home](../README.md) | [Day 033 ➡️](day-033-docker-volumes-networking.md)
