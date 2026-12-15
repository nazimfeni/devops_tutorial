# Day 036: Docker Security & Debugging | দিন ৩৬: Docker সিকিউরিটি ও ডিবাগিং

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 035](day-035-container-registries.md) | [🏠 Home](../README.md) | [Day 037 ➡️](day-037-project-3tier-app.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Scan images for vulnerabilities with Trivy | Trivy দিয়ে ইমেজের দুর্বলতা স্ক্যান
- Harden containers at runtime (capabilities, read-only, no-new-privileges) | রানটাইমে কন্টেইনার সুরক্ষিত করা
- Handle secrets correctly | সঠিকভাবে সিক্রেট ব্যবস্থাপনা
- Debug crashing, unhealthy and misbehaving containers systematically | কন্টেইনার পদ্ধতিগতভাবে ডিবাগ

---

## 🛡️ 1. The Container Security Layers | কন্টেইনার নিরাপত্তার স্তর

```mermaid
flowchart TB
    A["1️⃣ Image<br/>minimal base, no secrets, scanned, signed"] --> B["2️⃣ Build<br/>pinned versions, multi-stage, non-root"]
    B --> C["3️⃣ Registry<br/>private, scan on push, immutable tags"]
    C --> D["4️⃣ Runtime<br/>drop capabilities, read-only FS, limits"]
    D --> E["5️⃣ Host<br/>patched kernel, no docker.sock exposure, rootless"]
```

**English:** Containers share the host kernel (Day 029), so a weak container can become a path to the host. We apply **defense in depth**: many layers, each reducing risk.
**বাংলা:** কন্টেইনার হোস্টের কার্নেল শেয়ার করে (Day 029), তাই দুর্বল কন্টেইনার হোস্টে ঢোকার পথ হতে পারে। আমরা **ডিফেন্স ইন ডেপথ** প্রয়োগ করি — অনেক স্তর, প্রতিটি ঝুঁকি কমায়।

## 🔍 2. Vulnerability Scanning with Trivy | Trivy দিয়ে দুর্বলতা স্ক্যান

**English:** Every package in your image may have known vulnerabilities (**CVEs**). **Trivy** compares installed packages against vulnerability databases. Run it locally and in CI. Fail the build on HIGH/CRITICAL issues.
**বাংলা:** ইমেজের প্রতিটি প্যাকেজে পরিচিত দুর্বলতা (**CVE**) থাকতে পারে। **Trivy** ইনস্টল করা প্যাকেজকে দুর্বলতার ডেটাবেসের সাথে মেলায়। লোকালি ও CI-তে চালান; HIGH/CRITICAL পেলে বিল্ড ফেল করান।

```bash
# Run Trivy via Docker, no install needed | ইনস্টল ছাড়াই
alias trivy='docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v $HOME/.cache/trivy:/root/.cache aquasec/trivy:latest'

trivy image python:3.12                  # full Debian image: many CVEs 😱
trivy image python:3.12-slim             # far fewer | অনেক কম
trivy image notes-api:0.4 --severity HIGH,CRITICAL
trivy image --exit-code 1 --severity CRITICAL --ignore-unfixed notes-api:0.4 ; echo "exit=$?"   # CI gate
trivy config .                           # misconfigurations in Dockerfile/compose | কনফিগ ভুল
trivy fs --scanners secret .             # secrets accidentally in the folder | ভুলে রাখা সিক্রেট
```

| Image | Typical CVE count* |
|-------|-------------------|
| `python:3.12` | hundreds |
| `python:3.12-slim` | dozens |
| `distroless` / `alpine` | very few |

<sub>*Varies by date. Run it yourself and compare. | তারিখভেদে ভিন্ন — নিজে চালিয়ে তুলনা করুন।</sub>

> Alternatives: `docker scout cves`, Grype, Snyk. Deeper coverage on Day 108.

## 🔒 3. Runtime Hardening | রানটাইম সুরক্ষা

| Flag | What it does (EN) | কী করে (বাংলা) |
|------|-------------------|----------------|
| `--user 1000:1000` | Don't run as root | root হিসেবে নয় |
| `--read-only` | Root filesystem read-only | রুট ফাইলসিস্টেম রিড-অনলি |
| `--tmpfs /tmp` | Writable scratch in RAM | RAM-এ লেখার জায়গা |
| `--cap-drop ALL` | Remove all Linux capabilities | সব ক্ষমতা সরানো |
| `--cap-add NET_BIND_SERVICE` | Add back only what's needed | শুধু প্রয়োজনীয়টি ফেরত |
| `--security-opt no-new-privileges` | Block privilege escalation (setuid) | অধিকার বৃদ্ধি বন্ধ |
| `--memory 256m --cpus 0.5 --pids-limit 100` | Limit resources (stop DoS/fork bombs) | রিসোর্স সীমা |
| ❌ `--privileged` | Gives full host access: avoid! | হোস্টে পূর্ণ অ্যাক্সেস — এড়িয়ে চলুন! |
| ❌ `-v /var/run/docker.sock:...` | Container controls Docker = root on host | হোস্টে root-এর সমান |

```bash
docker run -d --name hardened -p 8000:8000 \
  --read-only --tmpfs /tmp \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --memory 256m --cpus 0.5 --pids-limit 100 \
  -e DATABASE_URL=postgresql://x:y@nowhere/db \
  notes-api:0.4
docker exec hardened sh -c 'touch /app/hack' ; echo "↑ Read-only file system ✅"
docker exec hardened id                       # not root ✅
docker rm -f hardened
```

**In Compose | Compose-এ:**
```yaml
services:
  api:
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    deploy:
      resources:
        limits: { memory: 256M, cpus: "0.5" }
```

## 🔑 4. Secrets: Do's and Don'ts | সিক্রেট: করণীয় ও বর্জনীয়

| ❌ Don't | ✅ Do |
|---------|------|
| `COPY .env /app/` or `ENV PASSWORD=...` in Dockerfile | Inject at runtime (`-e`, `env_file`, orchestrator secrets) |
| `ARG TOKEN` to download private packages | BuildKit secret mounts (below) |
| Commit `.env` to Git | `.env.example` + `.gitignore` + secret scanning |

```dockerfile
# syntax=docker/dockerfile:1
# Secret available only during this RUN, never saved in a layer | শুধু এই RUN-এ, লেয়ারে থাকে না
RUN --mount=type=secret,id=pip_token \
    PIP_INDEX_URL="https://user:$(cat /run/secrets/pip_token)@pypi.example.com/simple" \
    pip install private-package
```
```bash
docker build --secret id=pip_token,src=./token.txt -t app .
```

**Compose secrets (mounted as files in `/run/secrets/`) | Compose সিক্রেট:**
```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password   # many official images support *_FILE
    secrets: [db_password]
secrets:
  db_password:
    file: ./secrets/db_password.txt
```

---

## 🐞 5. Debugging Containers | কন্টেইনার ডিবাগিং

```mermaid
flowchart TD
    A["Container problem 🐛"] --> B{"docker ps -a<br/>status?"}
    B -- "Exited (1)" --> C["docker logs X<br/>app error / bad config"]
    B -- "Exited (137)" --> D["OOMKilled? docker inspect<br/>→ raise memory / fix leak"]
    B -- "Exited (127)" --> E["Command not found<br/>wrong CMD / missing binary"]
    B -- "Restarting…" --> F["Crash loop → logs + inspect<br/>RestartCount"]
    B -- "Up (unhealthy)" --> G["docker inspect → State.Health.Log"]
    B -- "Up but not reachable" --> H["Port mapping? bind 0.0.0.0?<br/>network? (Day 014)"]
```

| Exit code | Meaning (EN) | অর্থ (বাংলা) |
|-----------|--------------|--------------|
| `0` | Finished normally (is CMD a long-running process?) | স্বাভাবিকভাবে শেষ |
| `1` | Application error | অ্যাপ্লিকেশন এরর |
| `125` | Docker run itself failed | docker run ব্যর্থ |
| `126` / `127` | Not executable / not found | চালানো যায় না / পাওয়া যায়নি |
| `137` | SIGKILL: usually **OOM** or `docker kill` | সাধারণত মেমরি শেষ |
| `143` | SIGTERM: normal `docker stop` | স্বাভাবিক stop |

### Debugging toolkit | ডিবাগিং টুলকিট

```bash
docker logs --tail 50 -t <c>                                   # with timestamps
docker inspect <c> --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.RestartCount}}'
docker inspect <c> --format '{{json .State.Health}}' | jq      # health check history
docker events --since 10m                                      # what Docker did | Docker কী করেছে
docker diff <c>                                                # files changed in container
docker stats                                                   # live resources

# Image crashes immediately? Override the entrypoint and look around
# ইমেজ সাথে সাথে ক্র্যাশ করে? এন্ট্রিপয়েন্ট বদলে ভেতরে দেখুন
docker run -it --rm --entrypoint sh notes-api:0.4

# No shell in the image (distroless)? Attach a debug container to its namespaces
# ইমেজে শেল নেই? ডিবাগ কন্টেইনার যুক্ত করুন
docker run -it --rm --pid=container:<c> --network=container:<c> nicolaka/netshoot
#   → ps aux, ss -tlnp, curl localhost:8000, tcpdump, dig ...
```

## 🛠️ Hands-on Lab: Fix 4 Broken Containers | হাতে-কলমে: ৪টি ভাঙা কন্টেইনার ঠিক করুন

Run each, diagnose with the toolkit, then explain the fix. | প্রতিটি চালিয়ে কারণ খুঁজুন ও সমাধান লিখুন।

```bash
# 🐛 1
docker run -d --name bug1 python:3.12-slim python -c "import flask"
# 🐛 2
docker run -d --name bug2 --memory 30m python:3.12-slim python -c "x = 'a' * 200_000_000"
# 🐛 3
docker run -d --name bug3 -p 8095:8000 python:3.12-slim python -m http.server 8000 --bind 127.0.0.1
curl -m 3 localhost:8095
# 🐛 4
docker run -d --name bug4 nginx:1.27-alpine nginxx -g 'daemon off;'
```

<details>
<summary>✔️ Answers | উত্তর</summary>

1. Exit 1: `ModuleNotFoundError: flask`. The image lacks the dependency. Build a proper image with `requirements.txt`.
2. Exit 137, `OOMKilled: true`. Raise `--memory` or fix the memory usage.
3. Running, but curl fails: the app binds `127.0.0.1` **inside** the container. Bind `0.0.0.0`.
4. Exit 127: typo `nginxx`, command not found.

Cleanup: `docker rm -f bug1 bug2 bug3 bug4`
</details>

---

## ✅ Exercises | অনুশীলন

1. Scan `postgres:16` and `redis:7-alpine` with Trivy. Which is cleaner and why? | কোনটি পরিষ্কার ও কেন?
2. Apply all the runtime hardening options to your Notes `compose.yaml` and confirm the app still works. | Compose-এ সব হার্ডেনিং প্রয়োগ করুন।
3. Move the Postgres password to a Compose secret (`POSTGRES_PASSWORD_FILE`). | পাসওয়ার্ড Compose সিক্রেটে সরান।
4. Run `trivy config .` and fix every finding. | `trivy config` এর সব সমস্যা ঠিক করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you secure a Docker container? Give at least 6 measures. | অন্তত ৬টি নিরাপত্তা ব্যবস্থা বলুন।
2. Why is mounting `docker.sock` into a container dangerous? | কেন `docker.sock` মাউন্ট বিপজ্জনক?
3. A container exits with code 137. What do you check? | exit code 137 — কী দেখবেন?
4. How do you pass secrets at build time without leaking them? | বিল্ডের সময় সিক্রেট কীভাবে দেবেন?
5. How do you debug a distroless container that has no shell? | শেলবিহীন কন্টেইনার কীভাবে ডিবাগ করবেন?

## 📚 Resources | রিসোর্স

- [Trivy](https://trivy.dev/)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)
- [netshoot](https://github.com/nicolaka/netshoot)

---

[⬅️ Day 035](day-035-container-registries.md) | [🏠 Home](../README.md) | [Day 037 ➡️](day-037-project-3tier-app.md)
