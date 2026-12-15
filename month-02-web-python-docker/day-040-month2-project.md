# Day 040: 🏆 Month 2 Project — Production-Ready Containerized App | দিন ৪০: মাস ২ প্রজেক্ট — প্রোডাকশন-প্রস্তুত কন্টেইনারাইজড অ্যাপ

> 🟠 **Level:** Advanced | **Time:** ~5-6 hours (+ weekend) | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৫-৬ ঘণ্টা (+ সপ্তাহান্ত)

[⬅️ Day 039](day-039-testing-in-devops.md) | [🏠 Home](../README.md) | [Month 3: Day 041 ➡️](../month-03-cicd-ansible/day-041-cicd-concepts.md)

---

## 🎉 Congratulations! | অভিনন্দন!

**English:** Two months done! You went from serving a static page with Nginx to a **tested, versioned, hardened, multi-container application** published to a registry. Today you'll polish `notes-stack` into a **portfolio project** and deploy it to a real Linux server, the "old way", by hand. That will show you why Month 3 (CI/CD and Ansible) exists.

**বাংলা:** দুই মাস শেষ! Nginx-এ স্ট্যাটিক পেজ থেকে শুরু করে আপনি এখন একটি **টেস্টেড, ভার্সনযুক্ত, সুরক্ষিত, মাল্টি-কন্টেইনার অ্যাপ্লিকেশন** রেজিস্ট্রিতে প্রকাশ করছেন। আজ `notes-stack`-কে একটি **পোর্টফোলিও প্রজেক্টে** পরিণত করবেন এবং একটি আসল Linux সার্ভারে হাতে-কলমে ("পুরনো পদ্ধতিতে") ডিপ্লয় করবেন — তখনই বুঝবেন মাস ৩ (CI/CD ও Ansible) কেন দরকার।

## 🎯 Final Architecture | চূড়ান্ত আর্কিটেকচার

```mermaid
flowchart LR
    subgraph DEV["💻 Your laptop | আপনার ল্যাপটপ"]
        C["Code + tests"] -- "make test" --> B["make release<br/>build · tag · push"]
    end
    B -- "push v1.1.0 + sha-xxx" --> REG["☁️ GHCR<br/>notes-api / notes-web"]
    subgraph SRV["🖥️ Linux server (VM)"]
        direction TB
        H["🔒 Host: ufw 22/80/443, SSH keys only<br/>(Month 1 hardening)"]
        CMP["docker compose<br/>(prod: pull images, no build)"]
        CMP --> W["web"] & A["api"] & D[("db")] & R[("cache")]
        T["⏰ systemd timer<br/>nightly make backup"]
    end
    REG -- "docker compose pull" --> CMP
    U["👥 Users"] -- "http(s)://server" --> W
```

---

## ✅ Part 1: Repository Requirements | পর্ব ১: রিপোজিটরির প্রয়োজনীয়তা

| # | Requirement (EN) | প্রয়োজনীয়তা (বাংলা) | From |
|---|------------------|----------------------|------|
| 1 | `api/` and `web/` with multi-stage, non-root, health-checked Dockerfiles | মাল্টি-স্টেজ, non-root, হেলথ-চেক Dockerfile | Day 032, 037 |
| 2 | `compose.yaml` (base) + `compose.override.yaml` (dev) + `compose.prod.yaml` (prod) | তিনটি Compose ফাইল | Day 034 |
| 3 | Segmented networks, hardened containers, resource limits | নেটওয়ার্ক বিভাজন ও হার্ডেনিং | Day 036, 037 |
| 4 | Secrets via `.env` (git-ignored) or Compose secrets; `.env.example` committed | সিক্রেট ব্যবস্থাপনা | Day 036 |
| 5 | Pinned base images + lock file for Python deps | পিন করা ইমেজ ও লক ফাইল | Day 038 |
| 6 | `/version` endpoint + OCI labels | ভার্সন এন্ডপয়েন্ট ও লেবেল | Day 038 |
| 7 | Unit + integration tests + lint; `make test` passes | টেস্ট পাস | Day 039 |
| 8 | Trivy: **0 CRITICAL** vulnerabilities (fixable) | কোনো CRITICAL দুর্বলতা নেই | Day 036 |
| 9 | `make release` pushes `vX.Y.Z` + `sha-xxxx` tags to GHCR | রিলিজ টার্গেট | Day 035, 038 |
| 10 | README with diagram, quick start, make targets, screenshot | চমৎকার README | — |

### `compose.prod.yaml`: pull versioned images, never build on the server | সার্ভারে বিল্ড নয়, ইমেজ pull

```yaml
# Used as: docker compose -f compose.yaml -f compose.prod.yaml up -d
services:
  web:
    image: ghcr.io/<you>/notes-web:${VERSION:?set VERSION}
    build: !reset null               # disable build from base file | বিল্ড বন্ধ
    ports: !override ["80:8080"]
  api:
    image: ghcr.io/<you>/notes-api:${VERSION:?set VERSION}
    build: !reset null
  db:
    deploy:
      resources:
        limits: { memory: 512M }
```

> `!reset` / `!override` need Docker Compose ≥ 2.24. `${VERSION:?...}` fails loudly if VERSION is missing. No silent `latest`!
> VERSION না দিলে জোরে ফেল করে — চুপচাপ `latest` চলবে না!

### `make release` | রিলিজ টার্গেট

```makefile
.PHONY: release
release: test    ## Test, build & push a release (requires a clean git tag) | রিলিজ
	@git diff --quiet || { echo "❌ Uncommitted changes"; exit 1; }
	@echo "$(VERSION)" | grep -Eq '^v[0-9]+\.[0-9]+\.[0-9]+$$' || { echo "❌ HEAD is not on a vX.Y.Z tag"; exit 1; }
	for svc in api web; do \
	  docker build --build-arg VERSION=$(VERSION) --build-arg GIT_SHA=$(GIT_SHA) --build-arg BUILD_DATE=$(BUILD_DATE) \
	    -t $(REGISTRY)/notes-$$svc:$(VERSION) -t $(REGISTRY)/notes-$$svc:sha-$(GIT_SHA) ./$$svc && \
	  docker push $(REGISTRY)/notes-$$svc:$(VERSION) && \
	  docker push $(REGISTRY)/notes-$$svc:sha-$(GIT_SHA) ; \
	done
	@echo "🚀 Released $(VERSION)"
```

```bash
git tag -a v1.1.0 -m "Month 2 release"
make release
```

## 🖥️ Part 2: Deploy to a Real Server, by Hand | পর্ব ২: হাতে আসল সার্ভারে ডিপ্লয়

**English:** Use any Linux VM: a cloud free-tier VM, Multipass, or a VirtualBox VM. Reuse your Month 1 `bootstrap.sh` to harden it first!
**বাংলা:** যেকোনো Linux VM ব্যবহার করুন — ক্লাউড ফ্রি-টিয়ার, Multipass বা VirtualBox। আগে মাস ১-এর `bootstrap.sh` দিয়ে সুরক্ষিত করুন!

```bash
# 1. Harden the server (Day 020) | সার্ভার সুরক্ষিত
scp server-setup/bootstrap.sh ~/.ssh/id_ed25519.pub myserver:/tmp/
ssh myserver 'sudo bash /tmp/bootstrap.sh -k /tmp/id_ed25519.pub -u deploy -p 80,443'

# 2. Install Docker (Day 030) on the server, add 'deploy' to the docker group
# 3. Copy ONLY what's needed to run, no source code | শুধু চালানোর ফাইল, সোর্স কোড নয়
ssh deploy@myserver 'mkdir -p ~/notes'
scp compose.yaml compose.prod.yaml Makefile .env.example deploy@myserver:~/notes/

# 4. On the server | সার্ভারে
ssh deploy@myserver
cd ~/notes && cp .env.example .env && nano .env              # set a strong password | শক্ত পাসওয়ার্ড
echo $GHCR_TOKEN | docker login ghcr.io -u <you> --password-stdin   # if packages are private
export VERSION=v1.1.0
docker compose -f compose.yaml -f compose.prod.yaml pull
docker compose -f compose.yaml -f compose.prod.yaml up -d
docker compose ps
curl -s localhost/version
```

**5. Nightly backups with a systemd timer (Day 007) | systemd টাইমারে রাতের ব্যাকআপ:** create `notes-backup.service` running `make -C /home/deploy/notes backup` and a `notes-backup.timer` with `OnCalendar=daily`.

**6. Upgrade to a new version | নতুন ভার্সনে আপগ্রেড:**
```bash
export VERSION=v1.1.1
docker compose -f compose.yaml -f compose.prod.yaml pull && docker compose -f compose.yaml -f compose.prod.yaml up -d
bash scripts/smoke.sh http://localhost      # copy smoke.sh too | smoke.sh-ও কপি করুন
```

**7. Rollback | রোলব্যাক:** `export VERSION=v1.1.0` and run the same two commands. That's possible because you **never used `latest`**. 🎯

## 🤔 Part 3: Reflect, the Pain Points | পর্ব ৩: ভাবুন — কষ্টের জায়গাগুলো

**English:** Write down everything that felt manual, slow or risky. Here's what you'll probably list, and **where each one gets fixed in this course**:
**বাংলা:** যা কিছু হাতে-করা, ধীর বা ঝুঁকিপূর্ণ মনে হলো লিখুন। সম্ভবত এগুলো লিখবেন — আর **কোর্সের কোথায় সমাধান হবে**:

| Pain point (EN) | কষ্ট (বাংলা) | Solved in |
|-----------------|--------------|-----------|
| I must remember to run tests before releasing | রিলিজের আগে টেস্ট চালাতে মনে রাখতে হয় | **Month 3: CI (GitHub Actions)** |
| Building & pushing from my laptop | ল্যাপটপ থেকে বিল্ড ও push | **Month 3: CI/CD** |
| SSH-ing in to deploy, by hand | হাতে SSH করে ডিপ্লয় | **Month 3: CD + Ansible** |
| Server setup is a long script | সার্ভার সেটআপ লম্বা স্ক্রিপ্ট | **Month 3: Ansible** |
| Creating the VM by clicking in a console | কনসোলে ক্লিক করে VM তৈরি | **Month 4: Terraform** |
| One server = single point of failure | এক সার্ভার = একক ব্যর্থতার বিন্দু | **Month 4–5: AWS + Kubernetes** |
| How do I know it's healthy at 3 AM? | রাত ৩টায় সুস্থ কিনা কীভাবে জানব? | **Month 6: Prometheus & alerts** |

---

## ✅ Self-Assessment: Month 2 Checklist | স্ব-মূল্যায়ন: মাস ২ চেকলিস্ট

- [ ] Configure Nginx for static sites, reverse proxy, HTTPS and rate limiting | Nginx কনফিগ
- [ ] Write a Python CLI tool with argparse, logging, requests and retries | পাইথন CLI টুল
- [ ] Query JSON/YAML with jq/yq | jq/yq ব্যবহার
- [ ] Create DB users, back up and restore PostgreSQL | DB ব্যাকআপ ও রিস্টোর
- [ ] Explain cache-aside, TTL and message queues | ক্যাশ ও কিউ ব্যাখ্যা
- [ ] Explain 12-factor and stateless apps | 12-factor ব্যাখ্যা
- [ ] Explain namespaces and cgroups; VM vs container | কন্টেইনার কীভাবে কাজ করে
- [ ] Write an optimized multi-stage, non-root Dockerfile from scratch | Dockerfile লেখা
- [ ] Use volumes, user-defined networks and Compose with health checks | ভলিউম, নেটওয়ার্ক, Compose
- [ ] Push versioned (and multi-arch) images to a registry | রেজিস্ট্রিতে push
- [ ] Scan images and harden containers; debug exit codes 1/127/137 | স্ক্যান, হার্ডেন ও ডিবাগ
- [ ] Write unit and integration tests and wire them into `make test` | টেস্ট লেখা

**English:** 10+ checked? You're ready for Month 3 🚀
**বাংলা:** ১০টির বেশি টিক? মাস ৩-এর জন্য প্রস্তুত 🚀

## 🧠 Mock Interview: Month 2 | মক ইন্টারভিউ

1. Walk me through how you'd containerize a Python web app for production. | প্রোডাকশনের জন্য পাইথন অ্যাপ কন্টেইনারাইজ করার ধাপ বলুন।
2. Your image is 1.5 GB. How do you shrink it? | ইমেজ ১.৫ GB — কীভাবে ছোট করবেন?
3. The API container keeps restarting. How do you debug it? | API কন্টেইনার বারবার রিস্টার্ট হচ্ছে — কীভাবে ডিবাগ করবেন?
4. How do containers in Compose discover each other? | Compose-এ কন্টেইনারগুলো কীভাবে একে অপরকে খুঁজে পায়?
5. How do you roll back a bad release? | খারাপ রিলিজ কীভাবে রোলব্যাক করবেন?
6. Where do you store secrets for a containerized app? | কন্টেইনারাইজড অ্যাপের সিক্রেট কোথায় রাখবেন?
7. Explain the test pyramid and which tests run in CI. | টেস্ট পিরামিড ও CI-তে কোন টেস্ট চলে?

## 📣 Share Your Progress | অগ্রগতি শেয়ার করুন

**English:** Post your `notes-stack` repo with the architecture diagram: "Month 2 of my DevOps journey: Nginx, Python, Docker, Compose, testing & security scanning."
**বাংলা:** আর্কিটেকচার ডায়াগ্রামসহ `notes-stack` রিপো শেয়ার করুন!

---

## 🔜 Next: Month 3 Preview | পরবর্তী: মাস ৩-এর ঝলক

**CI/CD and configuration management.** Every push to `notes-stack` will automatically lint, test, scan, build and push images (GitHub Actions and Jenkins). Deployments will use safe strategies (rolling, blue-green, canary), and Ansible will configure your servers.
**CI/CD ও কনফিগারেশন ম্যানেজমেন্ট** — প্রতিটি push-এ স্বয়ংক্রিয়ভাবে লিন্ট, টেস্ট, স্ক্যান, বিল্ড ও push (GitHub Actions ও Jenkins); নিরাপদ ডিপ্লয়মেন্ট কৌশল এবং Ansible দিয়ে সার্ভার কনফিগারেশন।

---

[⬅️ Day 039](day-039-testing-in-devops.md) | [🏠 Home](../README.md) | [Month 3: Day 041 ➡️](../month-03-cicd-ansible/day-041-cicd-concepts.md)
