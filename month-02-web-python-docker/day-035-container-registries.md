# Day 035: Container Registries (Docker Hub, GHCR, ECR) | দিন ৩৫: কন্টেইনার রেজিস্ট্রি

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 034](day-034-docker-compose.md) | [🏠 Home](../README.md) | [Day 036 ➡️](day-036-docker-security-debugging.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand registries, repositories, tags and digests | রেজিস্ট্রি, রিপোজিটরি, ট্যাগ ও ডাইজেস্ট
- Push images to Docker Hub and GitHub Container Registry | Docker Hub ও GHCR-এ push
- Choose a good tagging strategy | ভালো ট্যাগিং কৌশল
- Run a private registry and build multi-arch images | প্রাইভেট রেজিস্ট্রি ও মাল্টি-আর্ক ইমেজ

---

## 📦 1. What is a Registry? | রেজিস্ট্রি কী?

**English:** A **registry** is a server that stores and distributes images, like GitHub for container images. Your CI pipeline **builds and pushes** images, and servers and Kubernetes **pull** them.
**বাংলা:** **রেজিস্ট্রি** হলো ইমেজ সংরক্ষণ ও বিতরণের সার্ভার — কন্টেইনার ইমেজের জন্য GitHub-এর মতো। CI পাইপলাইন ইমেজ **বিল্ড ও push** করে, সার্ভার ও Kubernetes **pull** করে।

```mermaid
flowchart LR
    Dev["👩‍💻 Developer / CI"] -- "docker build + push" --> R["☁️ Registry"]
    R -- "docker pull" --> S1["🖥️ Server"]
    R -- "pull" --> K["☸️ Kubernetes"]
    R -- "pull" --> D2["💻 Teammate"]
```

### Anatomy of an image name | ইমেজ নামের গঠন

```text
ghcr.io / my-org / notes-api : 1.2.0 @sha256:9f86d08...
  │          │         │        │        └── digest: immutable content hash | অপরিবর্তনীয় হ্যাশ
  │          │         │        └─────────── tag: mutable label | পরিবর্তনযোগ্য লেবেল
  │          │         └──────────────────── repository | রিপোজিটরি
  │          └────────────────────────────── namespace (user/org)
  └───────────────────────────────────────── registry host (default: docker.io)
```

**English:** `nginx` is really `docker.io/library/nginx:latest`. **Tags can be moved** to point at a different image. **Digests never change.** For maximum safety, deploy by digest.
**বাংলা:** `nginx` আসলে `docker.io/library/nginx:latest`। **ট্যাগ সরানো যায়** অন্য ইমেজে; **ডাইজেস্ট কখনো বদলায় না**। সর্বোচ্চ নিরাপত্তার জন্য ডাইজেস্ট দিয়ে ডিপ্লয় করুন।

## 🏪 2. Popular Registries | জনপ্রিয় রেজিস্ট্রি

| Registry | Host | Notes (EN) | নোট (বাংলা) |
|----------|------|-----------|-------------|
| **Docker Hub** | `docker.io` | Default; public images; pull rate limits | ডিফল্ট; pull সীমা আছে |
| **GitHub Container Registry** | `ghcr.io` | Integrated with GitHub Actions & repos | GitHub Actions-এর সাথে যুক্ত |
| **AWS ECR** | `<acct>.dkr.ecr.<region>.amazonaws.com` | For EKS/ECS; IAM auth | AWS-এর জন্য (মাস ৪) |
| **Google Artifact Registry / Azure ACR** | — | Their clouds | তাদের ক্লাউড |
| **Harbor** | self-hosted | Open source, scanning, RBAC | নিজে হোস্ট করা |

## 🏷️ 3. Tagging Strategy | ট্যাগিং কৌশল

| Tag | Example | Use (EN) | ব্যবহার (বাংলা) |
|-----|---------|----------|-----------------|
| **SemVer** | `1.4.2`, `1.4`, `1` | Releases | রিলিজ |
| **Git SHA** | `sha-a1b2c3d` | Every CI build, exact traceability | প্রতিটি বিল্ড, সঠিক ট্রেসেবিলিটি |
| **Branch** | `main`, `develop` | Latest build of a branch (mutable) | ব্রাঞ্চের সর্বশেষ বিল্ড |
| `latest` | `latest` | ⚠️ Convenience only, **never deploy it** | শুধু সুবিধার জন্য, ডিপ্লয় নয় |

**English:** A common pattern: CI tags every image with the **Git SHA**, and release builds are additionally tagged with **SemVer**. Then you always know exactly which commit is running in production.
**বাংলা:** কমন প্যাটার্ন: CI প্রতিটি ইমেজে **Git SHA** ট্যাগ দেয়; রিলিজ বিল্ডে অতিরিক্ত **SemVer** ট্যাগ। তাহলে প্রোডাকশনে ঠিক কোন কমিট চলছে সবসময় জানা যায়।

---

## 🛠️ Hands-on Lab 1: Push to Docker Hub | হাতে-কলমে ১: Docker Hub-এ push

```bash
# Create a free account at hub.docker.com and an Access Token
# (Account Settings → Personal access tokens). Don't use your password!
# অ্যাক্সেস টোকেন তৈরি করুন — পাসওয়ার্ড নয়!
docker login -u <dockerhub-user>          # paste the token | টোকেন পেস্ট করুন

cd ~/notes-app
SHA=$(git rev-parse --short HEAD 2>/dev/null || echo manual)
docker build -t <dockerhub-user>/notes-api:0.5.0 -t <dockerhub-user>/notes-api:sha-$SHA .
docker push <dockerhub-user>/notes-api:0.5.0
docker push <dockerhub-user>/notes-api:sha-$SHA

# Prove it: delete locally and pull back | লোকালি মুছে আবার pull
docker image rm <dockerhub-user>/notes-api:0.5.0
docker pull <dockerhub-user>/notes-api:0.5.0
docker inspect --format '{{index .RepoDigests 0}}' <dockerhub-user>/notes-api:0.5.0   # the digest
```

## 🛠️ Hands-on Lab 2: Push to GitHub Container Registry | হাতে-কলমে ২: GHCR-এ push

```bash
# Create a GitHub Personal Access Token (classic) with scope: write:packages
# write:packages স্কোপসহ GitHub টোকেন তৈরি করুন
export CR_PAT=<your-token>
echo $CR_PAT | docker login ghcr.io -u <github-user> --password-stdin

docker tag <dockerhub-user>/notes-api:0.5.0 ghcr.io/<github-user>/notes-api:0.5.0
docker push ghcr.io/<github-user>/notes-api:0.5.0
```

**English:** Find it under your GitHub profile → **Packages**. Link it to your repo and set its visibility. In Month 3, GitHub Actions will push here automatically using the built-in `GITHUB_TOKEN`, with no personal token needed.
**বাংলা:** GitHub প্রোফাইল → **Packages**-এ খুঁজুন। মাস ৩-এ GitHub Actions বিল্ট-ইন `GITHUB_TOKEN` দিয়ে স্বয়ংক্রিয়ভাবে এখানে push করবে।

> 🔐 Credentials are stored in `~/.docker/config.json`. Use a credential helper on shared machines and run `docker logout` when done.
> শেয়ার্ড মেশিনে credential helper ব্যবহার করুন এবং শেষে `docker logout` করুন।

## 🛠️ Hands-on Lab 3: Run Your Own Private Registry | হাতে-কলমে ৩: নিজের প্রাইভেট রেজিস্ট্রি

```bash
docker run -d --name registry -p 5000:5000 -v registry-data:/var/lib/registry registry:2
docker tag notes-api:0.4 localhost:5000/notes-api:0.4
docker push localhost:5000/notes-api:0.4
curl -s localhost:5000/v2/_catalog | jq                   # {"repositories":["notes-api"]}
curl -s localhost:5000/v2/notes-api/tags/list | jq
docker rm -f registry
```

> In production, put TLS and authentication in front of it, or use Harbor or a cloud registry.
> প্রোডাকশনে TLS ও অথেনটিকেশন দিন, অথবা Harbor/ক্লাউড রেজিস্ট্রি ব্যবহার করুন।

## 🛠️ Hands-on Lab 4: Multi-architecture Images | হাতে-কলমে ৪: মাল্টি-আর্কিটেকচার ইমেজ

**English:** Apple Silicon Macs and AWS Graviton servers use **ARM64**, while most servers use **AMD64**. An image built only for amd64 won't run natively on ARM. **buildx** builds both and pushes one tag with a **manifest list**.
**বাংলা:** Apple Silicon Mac ও AWS Graviton **ARM64** ব্যবহার করে; বেশিরভাগ সার্ভার **AMD64**। শুধু amd64-এর ইমেজ ARM-এ সরাসরি চলে না। **buildx** দুটোই বিল্ড করে একটি ট্যাগে push করে।

```mermaid
flowchart LR
    T["notes-api:0.5.0<br/>(manifest list)"] --> A["linux/amd64 image"]
    T --> B["linux/arm64 image"]
    P1["💻 Intel server"] -- pulls --> A
    P2["🍎 Mac M-series / Graviton"] -- pulls --> B
```

```bash
docker buildx create --name multi --use
docker buildx build --platform linux/amd64,linux/arm64 \
  -t ghcr.io/<github-user>/notes-api:0.5.0 --push .
docker buildx imagetools inspect ghcr.io/<github-user>/notes-api:0.5.0
```

## 🧹 4. Registry Hygiene | রেজিস্ট্রি পরিচ্ছন্নতা

- **Retention policies:** delete untagged and old SHA images automatically (ECR lifecycle rules, GHCR cleanup actions) | পুরনো ইমেজ স্বয়ংক্রিয়ভাবে মুছুন
- **Immutable tags** (ECR setting): a release tag can never be overwritten | রিলিজ ট্যাগ ওভাররাইট নিষেধ
- **Scan on push** for vulnerabilities (Day 036, Day 108) | push-এ স্ক্যান
- **Mirror/cache** Docker Hub images to avoid rate limits | rate limit এড়াতে মিরর

---

## ✅ Exercises | অনুশীলন

1. Update your `compose.yaml` to use `image: ghcr.io/<you>/notes-api:0.5.0` (no `build:`) and run it on a fresh machine or VM. | ইমেজ ব্যবহার করে অন্য মেশিনে চালান।
2. Push `0.5.1` and move the `latest` tag. Then pull by **digest** and explain why the digest is safer. | ডাইজেস্ট কেন নিরাপদ ব্যাখ্যা করুন।
3. Write `release.sh <version>` that builds, tags (version + SHA) and pushes to GHCR. | রিলিজ স্ক্রিপ্ট লিখুন।
4. Check your Docker Hub pull limit: `curl` the rate-limit headers (see Docker docs). | pull সীমা চেক করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Tag vs digest? | ট্যাগ বনাম ডাইজেস্ট?
2. Why shouldn't you deploy `latest`? | কেন `latest` ডিপ্লয় করবেন না?
3. What tagging strategy do you use in CI? | CI-তে কোন ট্যাগিং কৌশল?
4. How do you build an image that runs on both Intel and ARM? | Intel ও ARM দুটোতে চলে এমন ইমেজ কীভাবে?
5. How do CI pipelines authenticate to a registry securely? | CI কীভাবে নিরাপদে রেজিস্ট্রিতে লগইন করে?

## 📚 Resources | রিসোর্স

- [GHCR docs](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Docker buildx multi-platform](https://docs.docker.com/build/building/multi-platform/)
- [Harbor](https://goharbor.io/)

---

[⬅️ Day 034](day-034-docker-compose.md) | [🏠 Home](../README.md) | [Day 036 ➡️](day-036-docker-security-debugging.md)
