# Day 030: Introduction to Docker | দিন ৩০: Docker পরিচিতি

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 029](day-029-virtualization-vs-containers.md) | [🏠 Home](../README.md) | [Day 031 ➡️](day-031-dockerfile-images.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Install Docker and understand its architecture | Docker ইনস্টল ও আর্কিটেকচার বোঝা
- Run, stop, inspect and remove containers | কন্টেইনার চালানো, থামানো, দেখা ও মুছে ফেলা
- Use port mapping, env vars, detached mode and resource limits | পোর্ট ম্যাপিং, env var, ব্যাকগ্রাউন্ড মোড ও রিসোর্স সীমা
- Debug containers with logs and exec | logs ও exec দিয়ে ডিবাগ

---

## 🐳 1. Docker Architecture | Docker আর্কিটেকচার

```mermaid
flowchart LR
    subgraph Client["💻 Docker client (CLI)"]
        C1["docker run"]
        C2["docker build"]
        C3["docker pull"]
    end
    subgraph Host["🐧 Docker host"]
        D["⚙️ dockerd (daemon)"] --> CT["containerd → runc"]
        CT --> K1["📦 Container 1"]
        CT --> K2["📦 Container 2"]
        D --> IMG["🖼️ Local images"]
    end
    R["☁️ Registry<br/>Docker Hub / GHCR / ECR"]
    Client -- "REST API (/var/run/docker.sock)" --> D
    D -- "pull / push" --> R
```

**English:** The `docker` CLI talks to the **Docker daemon** (`dockerd`). The daemon pulls **images** from a **registry**, then creates **containers** using `containerd` and `runc`. Those use the namespaces and cgroups from Day 029.
**বাংলা:** `docker` CLI **Docker daemon** (`dockerd`)-এর সাথে কথা বলে। daemon **রেজিস্ট্রি** থেকে **ইমেজ** আনে এবং `containerd`/`runc` দিয়ে **কন্টেইনার** তৈরি করে — Day 029-এর namespaces ও cgroups ব্যবহার করে।

## 🔄 2. Container Lifecycle | কন্টেইনারের জীবনচক্র

```mermaid
stateDiagram-v2
    [*] --> Created: docker create
    Created --> Running: docker start
    [*] --> Running: docker run
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Exited: docker stop / process ends
    Exited --> Running: docker start
    Exited --> [*]: docker rm
```

---

## 🛠️ Hands-on Lab 1: Install Docker | হাতে-কলমে ১: Docker ইনস্টল

**Ubuntu (official repo, as you practiced on Day 007) | Ubuntu:**

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Run docker without sudo | sudo ছাড়া docker
sudo usermod -aG docker $USER
newgrp docker            # or log out & in | অথবা লগআউট করে আবার লগইন
docker version
docker run hello-world   # 🎉
```

> **Windows/Mac:** install [Docker Desktop](https://www.docker.com/products/docker-desktop/) (it uses WSL2 on Windows).
> ⚠️ **Security note:** members of the `docker` group effectively have **root** on the host. Only add trusted users.
> `docker` গ্রুপের সদস্যরা কার্যত হোস্টে **root** — শুধু বিশ্বস্ত ইউজার যোগ করুন।

## 🛠️ Hands-on Lab 2: Running Containers | হাতে-কলমে ২: কন্টেইনার চালানো

```bash
# Interactive container | ইন্টারঅ্যাক্টিভ কন্টেইনার
docker run -it --rm alpine sh
#   -i interactive, -t terminal, --rm delete when done | শেষে মুছে ফেলো
cat /etc/os-release; exit

# Web server in the background with port mapping | ব্যাকগ্রাউন্ডে ওয়েব সার্ভার
docker run -d --name web -p 8080:80 nginx:1.27
#   -d detached (background) | ব্যাকগ্রাউন্ড
#   -p HOST_PORT:CONTAINER_PORT | হোস্ট_পোর্ট:কন্টেইনার_পোর্ট
curl -I localhost:8080
docker ps                      # running containers | চলমান কন্টেইনার
docker ps -a                   # all, including stopped | থেমে থাকাসহ সব
```

```mermaid
flowchart LR
    U["curl localhost:8080"] --> H["🐧 Host :8080"] -- "-p 8080:80<br/>(iptables NAT)" --> C["📦 nginx container :80"]
```

```bash
# Environment variables | এনভায়রনমেন্ট ভেরিয়েবল
docker run -d --name db -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=notes -p 5433:5432 postgres:16
docker logs -f db              # wait for "ready to accept connections" | প্রস্তুত হওয়া পর্যন্ত
# (Ctrl+C to stop following)

# Resource limits: cgroups from Day 029! | রিসোর্স সীমা
docker run -d --name limited --memory 128m --cpus 0.5 nginx:1.27
docker stats --no-stream       # live CPU / memory usage | লাইভ ব্যবহার
```

## 🛠️ Hands-on Lab 3: Inspect & Debug | হাতে-কলমে ৩: পরিদর্শন ও ডিবাগ

```bash
docker logs web                          # stdout/stderr of the container | কন্টেইনারের লগ
docker logs --tail 20 -f web
docker exec -it web bash                 # shell inside a running container | ভেতরে শেল
#   ls /usr/share/nginx/html; cat /etc/nginx/conf.d/default.conf; exit
docker exec db psql -U postgres -d notes -c "SELECT version();"
docker inspect web | jq '.[0].NetworkSettings.IPAddress'
docker inspect -f '{{.State.Status}} {{.RestartCount}}' web
docker top web                           # processes inside | ভেতরের প্রসেস
docker cp web:/etc/nginx/nginx.conf .    # copy file out | ফাইল বাইরে কপি
docker port web
```

## 🛠️ Hands-on Lab 4: Lifecycle & Cleanup | হাতে-কলমে ৪: জীবনচক্র ও পরিষ্কার

```bash
docker stop web                # SIGTERM, then SIGKILL after 10s | সুন্দরভাবে বন্ধ
docker start web
docker restart web
docker rm -f limited           # force remove a running container | জোর করে মুছুন

# Restart policies | রিস্টার্ট পলিসি
docker run -d --name always --restart unless-stopped nginx:1.27
sudo systemctl restart docker && docker ps   # 'always' came back ✅

# Images | ইমেজ
docker images
docker pull redis:7-alpine
docker image rm redis:7-alpine

# Clean everything unused | অব্যবহৃত সব পরিষ্কার
docker system df               # disk usage | ডিস্ক ব্যবহার
docker rm -f web db always
docker system prune            # stopped containers, dangling images, unused networks
```

## 📋 3. Cheat Sheet | চিটশিট

| Command | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|---------|--------------|------------------|
| `docker run -d -p 80:80 --name x img` | Start a container | কন্টেইনার চালু |
| `docker ps [-a]` | List containers | তালিকা |
| `docker logs -f x` | Follow logs | লগ দেখা |
| `docker exec -it x sh` | Shell inside | ভেতরে শেল |
| `docker stop/start/rm x` | Lifecycle | জীবনচক্র |
| `docker images` / `pull` / `rmi` | Manage images | ইমেজ |
| `docker inspect x` | Full JSON details | বিস্তারিত তথ্য |
| `docker stats` | Live resource usage | রিসোর্স ব্যবহার |
| `docker system prune` | Cleanup | পরিষ্কার |

---

## ✅ Exercises | অনুশীলন

1. Run Redis in a container on port 6380 and connect with `redis-cli -p 6380`. | কন্টেইনারে Redis চালিয়ে কানেক্ট করুন।
2. Run 3 Nginx containers on ports 8081–8083 with a Bash loop. | লুপ দিয়ে ৩টি Nginx চালান।
3. Run `docker run --memory 50m python:3.12-slim python -c "x=bytearray(200*1024*1024)"`. What happens? Check `docker inspect` → `OOMKilled`. | কী ঘটে? OOMKilled চেক করুন।
4. Point your Notes app (Day 027) to Postgres and Redis running **in containers** instead of on the host. | Notes অ্যাপকে কন্টেইনারের Postgres ও Redis-এ যুক্ত করুন।

<details>
<summary>✔️ Hints | ইঙ্গিত</summary>

```bash
# 2
for p in 8081 8082 8083; do docker run -d --name web$p -p $p:80 nginx:1.27; done
# 4
docker run -d --name pg -e POSTGRES_USER=notes -e POSTGRES_PASSWORD=notes -e POSTGRES_DB=notes -p 5434:5432 postgres:16
docker run -d --name rd -p 6381:6379 redis:7-alpine
DATABASE_URL=postgresql://notes:notes@localhost:5434/notes REDIS_URL=redis://localhost:6381/0 python app.py
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Explain Docker's architecture (client, daemon, registry). | Docker আর্কিটেকচার ব্যাখ্যা করুন।
2. What does `-p 8080:80` mean? | `-p 8080:80` মানে কী?
3. Difference between `docker stop` and `docker kill`? | stop ও kill এর পার্থক্য?
4. How do you debug a container that keeps restarting? | বারবার রিস্টার্ট হওয়া কন্টেইনার কীভাবে ডিবাগ করবেন? *(logs, inspect → ExitCode/OOMKilled, run with sh)*
5. Why is access to the Docker socket dangerous? | Docker socket অ্যাক্সেস কেন বিপজ্জনক?

## 📚 Resources | রিসোর্স

- [Docker docs: Get started](https://docs.docker.com/get-started/)
- [Play with Docker (free browser lab)](https://labs.play-with-docker.com/)
- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)

---

[⬅️ Day 029](day-029-virtualization-vs-containers.md) | [🏠 Home](../README.md) | [Day 031 ➡️](day-031-dockerfile-images.md)
