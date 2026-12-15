# Day 041: CI/CD Concepts | দিন ৪১: CI/CD ধারণা

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 040](../month-02-web-python-docker/day-040-month2-project.md) | [🏠 Home](../README.md) | [Day 042 ➡️](day-042-github-actions-basics.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand Continuous Integration, Delivery and Deployment | CI, কন্টিনিউয়াস ডেলিভারি ও ডিপ্লয়মেন্ট বোঝা
- Know the stages of a pipeline and what each one guards against | পাইপলাইনের ধাপ ও প্রতিটির উদ্দেশ্য
- Learn pipeline vocabulary: trigger, job, step, runner, artifact, environment | পাইপলাইনের পরিভাষা
- Compare popular CI/CD tools | জনপ্রিয় CI/CD টুল তুলনা

---

## 📖 1. The Problem CI/CD Solves | CI/CD কোন সমস্যার সমাধান করে

**English:** At the end of Month 2 you released by hand: run tests (if you remembered), build on your laptop, push, SSH into the server, pull, restart, check. Every manual step is slow and error-prone, and it depends on one person. **CI/CD automates the whole path from commit to production**, the same way every time.

**বাংলা:** মাস ২-এর শেষে আপনি হাতে রিলিজ করেছেন: টেস্ট চালানো (মনে থাকলে), ল্যাপটপে বিল্ড, push, সার্ভারে SSH, pull, রিস্টার্ট, চেক। প্রতিটি হাতের ধাপ ধীর, ভুলপ্রবণ এবং একজন মানুষের উপর নির্ভরশীল। **CI/CD কমিট থেকে প্রোডাকশন পর্যন্ত পুরো পথ স্বয়ংক্রিয় করে** — প্রতিবার একইভাবে।

## 🔁 2. CI vs CD vs CD | CI বনাম CD বনাম CD

```mermaid
flowchart LR
    subgraph CI["🔵 Continuous Integration"]
        A["git push"] --> B["Build"] --> C["Unit tests"] --> D["Lint / scan"]
    end
    subgraph CDel["🟣 Continuous Delivery"]
        E["Package artifact"] --> F["Deploy to staging"] --> G["Integration / E2E"] --> H{"👤 Manual approval"}
    end
    subgraph CDep["🔴 Continuous Deployment"]
        I["🚀 Auto-deploy to production"]
    end
    D --> E
    H -- "Delivery: human clicks" --> P["🚀 Production"]
    G -- "Deployment: no human" --> I
```

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| **Continuous Integration** | Developers merge small changes to `main` often; every merge is automatically built and tested | ঘন ঘন ছোট পরিবর্তন মার্জ, প্রতিটি স্বয়ংক্রিয়ভাবে বিল্ড ও টেস্ট |
| **Continuous Delivery** | Every change that passes is **ready** to release; production deploy needs one click | প্রতিটি পরিবর্তন রিলিজের জন্য **প্রস্তুত**; প্রোডাকশনে এক ক্লিক |
| **Continuous Deployment** | Every change that passes goes to production **automatically** | পাস করা প্রতিটি পরিবর্তন **স্বয়ংক্রিয়ভাবে** প্রোডাকশনে |

## 🧱 3. Anatomy of a Pipeline | পাইপলাইনের গঠন

```mermaid
flowchart LR
    T["⚡ Trigger<br/>push / PR / tag / schedule"] --> S1
    subgraph S1["Stage: test"]
        J1["Job: lint"]
        J2["Job: unit"]
    end
    subgraph S2["Stage: build"]
        J3["Job: docker build + push"]
    end
    subgraph S3["Stage: deploy"]
        J4["Job: deploy staging"] --> J5["Job: deploy prod<br/>(approval)"]
    end
    S1 --> S2 --> S3
```

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| **Trigger** | Event that starts a pipeline | পাইপলাইন চালু করার ঘটনা |
| **Stage** | Group of jobs; stages run in order | জবের দল; ক্রমানুসারে চলে |
| **Job** | Unit of work on one runner; jobs can run in parallel | একটি রানারে কাজের একক |
| **Step** | One command/action inside a job | জবের ভেতরে একটি কমান্ড |
| **Runner / Agent** | Machine that executes jobs | জব চালানোর মেশিন |
| **Artifact** | File produced by a job (report, binary, image) | জবের তৈরি ফাইল |
| **Cache** | Saved dependencies to speed up later runs | গতি বাড়াতে সংরক্ষিত ডিপেন্ডেন্সি |
| **Environment** | Deploy target (dev, staging, prod) with its own secrets/rules | ডিপ্লয়ের লক্ষ্য |
| **Secret** | Encrypted credential injected at runtime | এনক্রিপ্টেড গোপন তথ্য |
| **Gate** | A check that must pass to continue (tests, approval, scan) | এগোনোর আগে পাস করতে হবে এমন চেক |

## 🛡️ 4. What Each Stage Protects Against | প্রতিটি ধাপ কী থেকে রক্ষা করে

| Stage | Catches (EN) | ধরে ফেলে (বাংলা) | Our `notes-stack` |
|-------|--------------|-------------------|-------------------|
| Lint / format | Style issues, obvious bugs | স্টাইল ও স্পষ্ট বাগ | `ruff`, `hadolint` |
| Unit tests | Logic errors | লজিকের ভুল | `pytest tests/test_unit.py` |
| Integration tests | Broken DB/cache interaction | DB/ক্যাশের সমস্যা | `pytest` + Postgres/Redis |
| Security scan | Vulnerable deps, leaked secrets | দুর্বল ডিপেন্ডেন্সি, সিক্রেট ফাঁস | Trivy, gitleaks |
| Build & push | "Works on my machine" | "আমার মেশিনে চলে" | Docker → GHCR |
| Deploy staging + smoke | Config/environment errors | কনফিগ বা পরিবেশের ভুল | `smoke.sh` |
| Approval | Business timing, risk | ব্যবসায়িক সময়, ঝুঁকি | GitHub Environments |

## 🏆 5. Pipeline Principles | পাইপলাইনের মূলনীতি

1. **Fast feedback:** CI on a PR should finish in **< 10 minutes**. Run fast checks first and fail fast. | দ্রুত ফিডব্যাক
2. **Pipeline as code:** the pipeline lives in the repo (`.github/workflows/`, `Jenkinsfile`, `.gitlab-ci.yml`) and is reviewed like code. | পাইপলাইন কোড হিসেবে
3. **Build once, deploy many** (Day 038): promote the **same** image through environments. | একবার বিল্ড
4. **Reproducible & hermetic:** pinned tools, clean runners, no hidden state. | পুনরুৎপাদনযোগ্য
5. **Everything is visible:** red builds are fixed immediately ("stop the line"). | লাল বিল্ড সাথে সাথে ঠিক করা
6. **Least privilege:** each job gets only the permissions and secrets it needs. | ন্যূনতম অধিকার
7. **Easy rollback:** deploying the previous version is one action. | সহজ রোলব্যাক

## 🧰 6. CI/CD Tools Landscape | CI/CD টুলের তালিকা

| Tool | Type | Config file | Notes (EN) |
|------|------|-------------|-----------|
| **GitHub Actions** | SaaS (+ self-hosted runners) | `.github/workflows/*.yml` | Built into GitHub, huge marketplace (Days 042–045) |
| **Jenkins** | Self-hosted, open source | `Jenkinsfile` | Most flexible, very common in enterprises (Days 046–048) |
| **GitLab CI/CD** | SaaS or self-hosted | `.gitlab-ci.yml` | Integrated DevOps platform (Day 049) |
| **Azure DevOps Pipelines** | SaaS | `azure-pipelines.yml` | Microsoft ecosystem |
| **CircleCI, Buildkite, Bitbucket Pipelines** | SaaS | YAML | Alternatives |
| **Argo CD / Flux** | GitOps CD for Kubernetes | Git manifests | Pull-based deploys (Day 098) |

**English:** The concepts transfer. Once you know one tool well, learning another takes days, not months.
**বাংলা:** ধারণাগুলো সব টুলে একই — একটি ভালো করে জানলে অন্যটি শিখতে কয়েক দিন লাগে, মাস নয়।

## 🗺️ 7. Our Month 3 Target | মাস ৩-এর লক্ষ্য

```mermaid
flowchart LR
    PR["🔀 Pull Request"] --> CI["CI: lint · unit · integration · scan"]
    M["✅ Merge to main"] --> B["Build & push image<br/>sha-xxxx"] --> STG["Deploy staging<br/>(Ansible) + smoke"]
    TAG["🏷️ Tag v1.2.0"] --> REL["Release image<br/>v1.2.0"] --> APP{"👤 Approve"} --> PROD["🚀 Deploy prod + smoke<br/>auto-rollback on failure"]
```

---

## 🛠️ Hands-on Lab: Design Before You Build | হাতে-কলমে: বানানোর আগে নকশা

**English:** Great pipelines are designed on paper first. Fill this table for `notes-stack`. You'll implement it over the next 2 weeks.
**বাংলা:** ভালো পাইপলাইন আগে কাগজে নকশা করা হয়। `notes-stack`-এর জন্য এই টেবিলটি পূরণ করুন — আগামী ২ সপ্তাহে বাস্তবায়ন করবেন।

| Trigger | Jobs | Must pass to merge/deploy? | Target time |
|---------|------|----------------------------|-------------|
| Pull request | ? | ? | < 8 min |
| Push to `main` | ? | ? | < 15 min |
| Tag `v*` | ? | ? | ? |
| Nightly schedule | ? (hint: full Trivy scan, dependency updates) | ? | — |

Then answer | তারপর উত্তর দিন:
1. Which secrets does each job need? (registry token? SSH key? none?) | কোন জবের কোন সিক্রেট লাগবে?
2. What happens if staging smoke tests fail? | স্টেজিং স্মোক টেস্ট ফেল করলে কী হবে?
3. How will you roll back production? | প্রোডাকশন কীভাবে রোলব্যাক করবেন?

<details>
<summary>✔️ Example answer | উদাহরণ উত্তর</summary>

| Trigger | Jobs | Gate | Time |
|---------|------|------|------|
| PR | lint, unit, integration, hadolint, trivy fs, docker build (no push) | All required for merge | ~6 min |
| main | all of the above + push `sha-xxx` + deploy staging + smoke | Smoke fail → staging stays on old version, alert | ~12 min |
| tag `v*` | retag `sha-xxx` → `vX.Y.Z`, wait for approval, deploy prod, smoke | Approval + smoke; auto-rollback | ~5 min + approval |
| nightly | full image scan, dependency update PRs (Dependabot) | Report only | — |

Secrets: PR jobs need **none** (safe for forks); push jobs need `GITHUB_TOKEN` (packages:write); deploy jobs need an SSH key scoped to their environment.
</details>

---

## ✅ Exercises | অনুশীলন

1. Find the CI config of 2 famous open-source projects (e.g. `kubernetes/kubernetes`, `docker/compose`) and list their triggers and jobs. | ২টি বিখ্যাত প্রজেক্টের CI কনফিগ বিশ্লেষণ করুন।
2. Explain Continuous Delivery vs Continuous Deployment to a non-technical friend. | অপ্রযুক্তিগত বন্ধুকে পার্থক্য বোঝান।
3. List 3 reasons a team might choose Delivery (with approval) over full Deployment. | কেন কেউ approval রাখবে — ৩টি কারণ।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is the difference between CI, Continuous Delivery and Continuous Deployment? | পার্থক্য কী?
2. Describe a CI/CD pipeline you would build for a containerized web app. | একটি পাইপলাইন বর্ণনা করুন।
3. How do you keep pipelines fast? | পাইপলাইন দ্রুত রাখবেন কীভাবে?
4. What does "build once, deploy many" mean? | এর মানে কী?
5. What is a quality gate? | কোয়ালিটি গেট কী?

## 📚 Resources | রিসোর্স

- [Martin Fowler: Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
- [Continuous Delivery (book by Humble & Farley)](https://continuousdelivery.com/)
- [DORA: CI/CD capabilities](https://dora.dev/capabilities/)

---

[⬅️ Day 040](../month-02-web-python-docker/day-040-month2-project.md) | [🏠 Home](../README.md) | [Day 042 ➡️](day-042-github-actions-basics.md)
