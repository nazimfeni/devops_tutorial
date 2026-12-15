# Day 049: GitLab CI/CD | দিন ৪৯: GitLab CI/CD

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 048](day-048-jenkins-agents-shared-libraries.md) | [🏠 Home](../README.md) | [Day 050 ➡️](day-050-code-quality-sonarqube.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand GitLab CI concepts: stages, jobs, runners, rules | GitLab CI ধারণা
- Write a `.gitlab-ci.yml` for notes-stack | notes-stack-এর `.gitlab-ci.yml`
- Use services, cache, artifacts, reports, environments and `needs` (DAG) | গুরুত্বপূর্ণ ফিচার
- Build and push images to the GitLab Container Registry | GitLab রেজিস্ট্রিতে ইমেজ push
- Compare GitHub Actions, Jenkins and GitLab CI | তিনটি টুল তুলনা

---

## 🦊 1. GitLab CI Overview | GitLab CI পরিচিতি

**English:** GitLab is an all-in-one DevOps platform: Git hosting, CI/CD, container registry, issues, security scanning and environments in one product. Many companies **self-host** GitLab for the same reasons they use Jenkins. The CI config is a single `.gitlab-ci.yml` at the repo root.
**বাংলা:** GitLab একটি অল-ইন-ওয়ান DevOps প্ল্যাটফর্ম: Git হোস্টিং, CI/CD, কন্টেইনার রেজিস্ট্রি, ইস্যু, সিকিউরিটি স্ক্যানিং ও এনভায়রনমেন্ট — একটি পণ্যে। অনেক কোম্পানি Jenkins-এর মতো একই কারণে GitLab **নিজে হোস্ট** করে।

```mermaid
flowchart LR
    subgraph P["Pipeline (one per push/MR/tag)"]
        direction LR
        subgraph S1["stage: test"]
            L["lint"]
            U["unit"]
            I["integration"]
        end
        subgraph S2["stage: build"]
            B1["build-api"]
            B2["build-web"]
        end
        subgraph S3["stage: deploy"]
            DS["deploy-staging"]
            DP["deploy-prod ▶️ manual"]
        end
        S1 --> S2 --> S3
    end
    R["🏃 GitLab Runner<br/>(shared SaaS or self-hosted)"] -.executes.-> P
```

| GitHub Actions | GitLab CI | Jenkins |
|----------------|-----------|---------|
| workflow | pipeline | pipeline |
| job | job | stage |
| step | `script:` line | step |
| `runs-on` | `tags:` / `image:` | `agent` |
| `needs` | `needs` (DAG) | stage order / `parallel` |
| `if:` | `rules:` | `when { }` |
| secrets | CI/CD **variables** (masked/protected) | credentials |
| environment approval | `when: manual` + protected environments | `input` |

---

## 🛠️ Hands-on Lab: notes-stack on GitLab | হাতে-কলমে: GitLab-এ notes-stack

**Setup | সেটআপ:** create a free account on **gitlab.com** → **New project → Import project → Repository by URL** (or push your repo to a new GitLab project):

```bash
cd ~/notes-stack
git remote add gitlab git@gitlab.com:<you>/notes-stack.git
git push gitlab main --tags
```

> 💳 gitlab.com may ask you to verify your account before you can use shared runners. Alternatively, register your own runner (Section 3).
> শেয়ার্ড রানার ব্যবহারের আগে অ্যাকাউন্ট যাচাই চাইতে পারে।

`.gitlab-ci.yml`
```yaml
stages: [test, build, deploy]

default:
  image: python:3.12-slim
  interruptible: true                   # auto-cancel when a newer pipeline starts

variables:
  PIP_CACHE_DIR: "$CI_PROJECT_DIR/.cache/pip"
  API_IMAGE: "$CI_REGISTRY_IMAGE/notes-api"     # built-in registry path | বিল্ট-ইন রেজিস্ট্রি
  WEB_IMAGE: "$CI_REGISTRY_IMAGE/notes-web"

# Run for merge requests, main and tags; skip duplicate branch pipelines
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_COMMIT_TAG

.python: &python                       # hidden template job (starts with .) | লুকানো টেমপ্লেট
  cache:
    key:
      files: [api/requirements.txt]
    paths: [.cache/pip]
  before_script:
    - cd api
    - pip install -r requirements.txt pytest pytest-cov ruff

lint:
  <<: *python
  stage: test
  script:
    - ruff check . && ruff format --check .

unit:
  <<: *python
  stage: test
  variables:
    SKIP_DB_INIT: "1"
  script:
    - pytest tests/test_unit.py --junitxml=unit.xml --cov=app --cov-report=term --cov-report=xml
  coverage: '/TOTAL.*\s+(\d+%)$/'      # shows coverage % in the MR | MR-এ কভারেজ দেখায়
  artifacts:
    when: always
    reports:
      junit: api/unit.xml               # test results in MR UI | MR-এ টেস্ট ফলাফল
      coverage_report:
        coverage_format: cobertura
        path: api/coverage.xml

integration:
  <<: *python
  stage: test
  services:                             # sidecar containers | পাশের কন্টেইনার
    - name: postgres:16
      alias: db
    - name: redis:7-alpine
      alias: cache
  variables:
    POSTGRES_USER: test
    POSTGRES_PASSWORD: test
    POSTGRES_DB: test
    DATABASE_URL: postgresql://test:test@db:5432/test
    REDIS_URL: redis://cache:6379/0
  script:
    - pytest tests/test_integration.py --junitxml=int.xml
  artifacts:
    when: always
    reports:
      junit: api/int.xml

.docker-build: &docker-build
  stage: build
  image: docker:27
  services: [docker:27-dind]            # Docker-in-Docker
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_COMMIT_TAG

build-api:
  <<: *docker-build
  needs: [lint, unit, integration]      # DAG: start as soon as these pass | এগুলো পাস হলেই শুরু
  script:
    - docker build --build-arg GIT_SHA=$CI_COMMIT_SHA -t $API_IMAGE:sha-$CI_COMMIT_SHORT_SHA ./api
    - docker push $API_IMAGE:sha-$CI_COMMIT_SHORT_SHA
    - |
      if [ -n "$CI_COMMIT_TAG" ]; then
        docker tag $API_IMAGE:sha-$CI_COMMIT_SHORT_SHA $API_IMAGE:$CI_COMMIT_TAG
        docker push $API_IMAGE:$CI_COMMIT_TAG
      fi

build-web:
  <<: *docker-build
  needs: [lint]
  script:
    - docker build -t $WEB_IMAGE:sha-$CI_COMMIT_SHORT_SHA ./web
    - docker push $WEB_IMAGE:sha-$CI_COMMIT_SHORT_SHA

deploy-staging:
  stage: deploy
  image: alpine:3.20
  needs: [build-api, build-web]
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  script:
    - echo "🚀 Deploying sha-$CI_COMMIT_SHORT_SHA to staging (Ansible on Day 060)"

deploy-prod:
  stage: deploy
  image: alpine:3.20
  needs: [build-api]
  environment:
    name: production
  rules:
    - if: $CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/
      when: manual                      # ▶️ button in the UI | UI-তে বাটন
  script:
    - echo "🚀 Deploying $CI_COMMIT_TAG to production"
```

```bash
git add .gitlab-ci.yml && git commit -m "ci: add GitLab pipeline" && git push gitlab main
```

**English:** Open **Build → Pipelines** in GitLab. You'll see stages, the job DAG, test reports and coverage. Images appear under **Deploy → Container Registry**.
**বাংলা:** GitLab-এ **Build → Pipelines** খুলুন — স্টেজ, জবের DAG, টেস্ট রিপোর্ট ও কভারেজ দেখবেন। ইমেজ পাবেন **Deploy → Container Registry**-তে।

> 💡 Validate your YAML first in **Build → Pipeline editor** (it has a "Validate" tab and a full config view).
> প্রথমে **Pipeline editor**-এ YAML যাচাই করুন।

## 🔐 2. Variables & Protection | ভেরিয়েবল ও সুরক্ষা

**Settings → CI/CD → Variables:**

| Option | Meaning (EN) | অর্থ (বাংলা) |
|--------|--------------|--------------|
| **Masked** | Hidden in job logs | লগে লুকানো |
| **Protected** | Only available on protected branches/tags (main, `v*`) | শুধু সুরক্ষিত ব্রাঞ্চ/ট্যাগে |
| **Environment scope** | Only for e.g. `production` jobs | নির্দিষ্ট এনভায়রনমেন্টে |
| **File type** | Written to a temp file (kubeconfig, SSH key) | ফাইল হিসেবে |

**English:** Mark `main` and tags `v*` as **protected** (Settings → Repository), and make prod secrets **protected**. Then a feature branch can never read production credentials.
**বাংলা:** `main` ও `v*` ট্যাগকে **protected** করুন এবং প্রোডাকশনের সিক্রেট **protected** রাখুন — তাহলে ফিচার ব্রাঞ্চ কখনো প্রোডাকশন ক্রেডেনশিয়াল পড়তে পারবে না।

## 🏃 3. GitLab Runners | GitLab রানার

```bash
# Self-hosted runner in Docker | Docker-এ সেলফ-হোস্টেড রানার
docker run -d --name gitlab-runner --restart always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v gitlab-runner-config:/etc/gitlab-runner gitlab/gitlab-runner:latest

# Project → Settings → CI/CD → Runners → New project runner → copy the token
docker exec -it gitlab-runner gitlab-runner register \
  --url https://gitlab.com --token <glrt-token> \
  --executor docker --docker-image alpine:3.20 --docker-privileged
```

| Executor | Use |
|----------|-----|
| `docker` ⭐ | Each job in a fresh container |
| `shell` | Directly on the host (simple, less isolated) |
| `kubernetes` | Each job as a pod |

## 🧩 4. Reuse: include & extends | পুনঃব্যবহার

```yaml
include:
  - project: platform/ci-templates        # shared templates repo | শেয়ার্ড টেমপ্লেট
    ref: v1.4.0
    file: /templates/docker-build.yml
  - template: Jobs/SAST.gitlab-ci.yml       # GitLab's built-in security scanning

build-api:
  extends: .docker-build                   # like YAML anchors, but across files
```

**Also:** GitLab **CI/CD Components** (a catalog of reusable pipeline pieces), similar to GitHub reusable workflows.

## 🆚 5. Which Tool When? | কোন টুল কখন?

| | GitHub Actions | GitLab CI | Jenkins |
|--|---------------|-----------|---------|
| Hosting | SaaS (+ self-hosted runners) | SaaS or fully self-hosted | Self-hosted only |
| Setup effort | ⭐ Minimal | ⭐ Minimal (SaaS) | ⭐⭐⭐ Server, plugins, upgrades |
| Flexibility | High (marketplace) | High | Highest (Groovy + plugins) |
| Built-in registry / security | GHCR, Dependabot, CodeQL | Registry, SAST/DAST, DORA metrics | Via plugins |
| Typical users | Startups, open source | All-in-one platform teams, on-prem | Enterprises, legacy, complex builds |
| বাংলা | সহজ, GitHub-কেন্দ্রিক | অল-ইন-ওয়ান, অন-প্রেম | সবচেয়ে নমনীয়, বেশি রক্ষণাবেক্ষণ |

---

## ✅ Exercises | অনুশীলন

1. Add a `trivy` job in the `build` stage that scans `$API_IMAGE:sha-$CI_COMMIT_SHORT_SHA` (image: `aquasec/trivy`, `entrypoint: [""]`). | trivy জব যোগ করুন।
2. Replace Docker-in-Docker with **Kaniko** or **Buildah** (no privileged mode). Why is that more secure? | DinD ছাড়া বিল্ড করুন।
3. Add `include: template: Jobs/Secret-Detection.gitlab-ci.yml` and inspect the report. | সিক্রেট ডিটেকশন যোগ করুন।
4. Draw your pipeline's DAG from the GitLab UI and compare it to the stage-only view. | DAG ও স্টেজ ভিউ তুলনা করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Explain stages vs `needs` in GitLab CI. | স্টেজ বনাম `needs`?
2. How do you protect production secrets in GitLab? | প্রোডাকশন সিক্রেট কীভাবে সুরক্ষিত?
3. What are GitLab Runner executors? | রানার এক্সিকিউটর কী কী?
4. Docker-in-Docker vs Kaniko: trade-offs? | DinD বনাম Kaniko?
5. How would you choose between GitHub Actions, GitLab CI and Jenkins for a new company? | নতুন কোম্পানির জন্য কোনটা বেছে নেবেন?

## 📚 Resources | রিসোর্স

- [GitLab CI/CD docs](https://docs.gitlab.com/ee/ci/)
- [`.gitlab-ci.yml` keyword reference](https://docs.gitlab.com/ee/ci/yaml/)
- [GitLab predefined variables](https://docs.gitlab.com/ee/ci/variables/predefined_variables.html)
- [GitLab Runner](https://docs.gitlab.com/runner/)

---

[⬅️ Day 048](day-048-jenkins-agents-shared-libraries.md) | [🏠 Home](../README.md) | [Day 050 ➡️](day-050-code-quality-sonarqube.md)
