# Day 044: Actions — Secrets, Environments & Docker Push | দিন ৪৪: সিক্রেট, এনভায়রনমেন্ট ও Docker পুশ

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 043](day-043-actions-matrix-caching-artifacts.md) | [🏠 Home](../README.md) | [Day 045 ➡️](day-045-reusable-workflows-oidc.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Use secrets and variables safely | নিরাপদে সিক্রেট ও ভেরিয়েবল ব্যবহার
- Understand `GITHUB_TOKEN` and job `permissions` | `GITHUB_TOKEN` ও জব পারমিশন
- Build, tag, scan and push images to GHCR from CI | CI থেকে ইমেজ বিল্ড, ট্যাগ, স্ক্যান ও GHCR-এ push
- Protect deployments with Environments and required reviewers | Environments দিয়ে ডিপ্লয়মেন্ট সুরক্ষা

---

## 🔐 1. Secrets & Variables | সিক্রেট ও ভেরিয়েবল

| Type | Where (EN) | কোথায় (বাংলা) | Visible in logs? |
|------|------------|-----------------|------------------|
| **Repository secret** | Settings → Secrets and variables → Actions | রিপো সেটিং | ❌ masked `***` |
| **Environment secret** | Settings → Environments → *staging* | নির্দিষ্ট এনভায়রনমেন্টে | ❌ masked, only for jobs using that environment |
| **Organization secret** | Org settings, shared by selected repos | অর্গানাইজেশন স্তরে | ❌ |
| **Variable** (`vars.X`) | Same pages, "Variables" tab | একই পেজ | ✅ plain text (non-sensitive config) |

```yaml
steps:
  - run: ./deploy.sh
    env:
      API_KEY: ${{ secrets.API_KEY }}        # secret → env var | সিক্রেট → env
      REGION: ${{ vars.AWS_REGION }}         # non-secret variable
```

```bash
# Set secrets from the CLI | CLI দিয়ে সিক্রেট সেট
gh secret set SLACK_WEBHOOK --body "https://hooks.slack.com/..."
gh secret set SSH_KEY < ~/.ssh/deploy_key --env staging
gh variable set APP_URL --body "https://staging.example.com" --env staging
gh secret list
```

**Rules | নিয়ম:**
- ❌ Never `echo` a secret, even masked. Derived values (base64 of the secret) are **not** masked. | কখনো echo নয়
- ❌ Secrets are **not** passed to workflows triggered by PRs from **forks**. This protects you from malicious PRs. | fork PR-এ সিক্রেট যায় না
- ✅ Prefer **short-lived credentials (OIDC)** over long-lived keys (Day 045). | স্বল্পস্থায়ী ক্রেডেনশিয়াল

## 🎫 2. GITHUB_TOKEN & Permissions | GITHUB_TOKEN ও পারমিশন

**English:** Every run gets an automatic `GITHUB_TOKEN` that expires when the job ends. Its powers are set by `permissions:`. Grant only what each job needs.
**বাংলা:** প্রতিটি রান স্বয়ংক্রিয়ভাবে একটি `GITHUB_TOKEN` পায় যা জব শেষে মেয়াদোত্তীর্ণ হয়। এর ক্ষমতা `permissions:` দিয়ে নির্ধারিত — প্রতিটি জবকে শুধু প্রয়োজনীয়টুকু দিন।

```yaml
permissions:
  contents: read          # workflow default | ডিফল্ট

jobs:
  push-image:
    permissions:
      contents: read
      packages: write     # push to GHCR | GHCR-এ push
  release:
    permissions:
      contents: write     # create releases/tags
  scan:
    permissions:
      contents: read
      security-events: write   # upload SARIF to the Security tab
```

## 🏷️ 3. Smart Image Tags with metadata-action | স্মার্ট ইমেজ ট্যাগ

```mermaid
flowchart LR
    E1["push to main<br/>sha a1b2c3d"] --> T1["sha-a1b2c3d<br/>main"]
    E2["tag v1.2.0"] --> T2["1.2.0 · 1.2 · sha-xxx"]
    E3["pull_request #7"] --> T3["pr-7 (build only, no push)"]
```

```yaml
- id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/${{ github.repository_owner }}/notes-api
    tags: |
      type=sha,prefix=sha-
      type=ref,event=branch
      type=ref,event=pr
      type=semver,pattern={{version}}
      type=semver,pattern={{major}}.{{minor}}
```

## 🌍 4. Environments | এনভায়রনমেন্ট

**English:** A GitHub **Environment** (e.g. `staging`, `production`) groups its own secrets plus **protection rules**: required reviewers, a wait timer, and which branches/tags may deploy. A job that says `environment: production` pauses until approved.
**বাংলা:** GitHub **Environment** (যেমন `staging`, `production`) নিজস্ব সিক্রেট ও **সুরক্ষা নিয়ম** রাখে: নির্দিষ্ট রিভিউয়ার, অপেক্ষার সময়, কোন ব্রাঞ্চ/ট্যাগ ডিপ্লয় করতে পারবে। `environment: production` লেখা জব অনুমোদন না পাওয়া পর্যন্ত থেমে থাকে।

```mermaid
sequenceDiagram
    participant W as Workflow
    participant E as Environment "production"
    participant R as 👤 Reviewer
    W->>E: job "deploy-prod" requests environment
    E->>R: 🔔 Approval needed
    R-->>E: ✅ Approve (or ❌ Reject)
    E->>W: Secrets released, job runs 🚀
```

**Set up | সেটআপ:** Settings → Environments → **New environment** → `production` → ✅ *Required reviewers* (yourself) → *Deployment branches and tags*: only tags `v*`.

---

## 🛠️ Hands-on Lab: Build, Scan & Push Pipeline | হাতে-কলমে: বিল্ড, স্ক্যান ও পুশ পাইপলাইন

`.github/workflows/release.yml`
```yaml
name: Build & Publish

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]

permissions:
  contents: read

env:
  REGISTRY: ghcr.io
  OWNER: ${{ github.repository_owner }}

jobs:
  image:
    name: Build ${{ matrix.service }}
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
      security-events: write
    strategy:
      matrix:
        service: [api, web]
    steps:
      - uses: actions/checkout@v4

      - uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR | GHCR-এ লগইন
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}      # no personal token needed! | ব্যক্তিগত টোকেন লাগে না!

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.OWNER }}/notes-${{ matrix.service }}
          tags: |
            type=sha,prefix=sha-
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}

      - name: Build (load locally for scanning) | স্ক্যানের জন্য লোকাল বিল্ড
        uses: docker/build-push-action@v6
        with:
          context: ./${{ matrix.service }}
          load: true
          tags: scan-me:latest
          build-args: |
            VERSION=${{ steps.meta.outputs.version }}
            GIT_SHA=${{ github.sha }}
          cache-from: type=gha,scope=${{ matrix.service }}

      - name: Trivy scan (fail on CRITICAL) | Trivy স্ক্যান
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: scan-me:latest
          severity: CRITICAL
          ignore-unfixed: true
          exit-code: "1"
          format: table

      - name: Push | পুশ
        uses: docker/build-push-action@v6
        with:
          context: ./${{ matrix.service }}
          push: true
          platforms: linux/amd64,linux/arm64
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          build-args: |
            VERSION=${{ steps.meta.outputs.version }}
            GIT_SHA=${{ github.sha }}
          cache-from: type=gha,scope=${{ matrix.service }}
          cache-to: type=gha,mode=max,scope=${{ matrix.service }}

      - name: Summary | সারাংশ
        run: |
          echo "### 🐳 notes-${{ matrix.service }}" >> "$GITHUB_STEP_SUMMARY"
          echo '```' >> "$GITHUB_STEP_SUMMARY"
          echo "${{ steps.meta.outputs.tags }}" >> "$GITHUB_STEP_SUMMARY"
          echo '```' >> "$GITHUB_STEP_SUMMARY"

  deploy-staging:
    needs: image
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: ${{ vars.APP_URL }}
    steps:
      - run: echo "🚀 Would deploy sha-${GITHUB_SHA::7} to staging (real deploy on Day 054)"

  deploy-production:
    needs: image
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest
    environment:
      name: production               # ⏸️ waits for approval | অনুমোদনের অপেক্ষা
    steps:
      - run: echo "🚀 Would deploy ${GITHUB_REF_NAME} to production (real deploy on Day 054)"
```

> 📌 The Trivy action version shown is an example. Check the [trivy-action releases](https://github.com/aquasecurity/trivy-action/releases) and pin the current version, ideally by commit SHA.
> Trivy অ্যাকশনের বর্তমান ভার্সন দেখে SHA দিয়ে পিন করুন।

```bash
git add -A && git commit -m "ci: build, scan and publish images to GHCR" && git push
# → images: sha-xxxxxxx, main ; deploy-staging runs

git tag -a v1.2.0 -m "Release 1.2.0" && git push origin v1.2.0
# → images: 1.2.0, 1.2, sha-xxxxxxx ; deploy-production ⏸️ waits for YOUR approval
gh run list --workflow release.yml
```

**English:** Open the run and click **Review deployments**, then **Approve**. Check **Packages** on your profile to see the tags.
**বাংলা:** রান খুলে **Review deployments → Approve** করুন। প্রোফাইলের **Packages**-এ ট্যাগগুলো দেখুন।

---

## ✅ Exercises | অনুশীলন

1. Add a `SLACK_WEBHOOK` (or webhook.site URL) secret and send a message when `deploy-production` succeeds or fails (`if: always()`). | ডিপ্লয় হলে নোটিফিকেশন পাঠান।
2. Change Trivy to output SARIF and upload it with `github/codeql-action/upload-sarif` so results appear in the **Security** tab. | Security ট্যাবে ফলাফল দেখান।
3. Add a 5-minute wait timer to `production`. | ৫ মিনিটের অপেক্ষা যোগ করুন।
4. Prove that a fork PR can't read secrets. Explain why that matters. | fork PR সিক্রেট পায় না — কেন জরুরি?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you store and use secrets in GitHub Actions? | সিক্রেট কীভাবে সংরক্ষণ ও ব্যবহার করবেন?
2. What is `GITHUB_TOKEN`, and how do you limit it? | `GITHUB_TOKEN` কী, কীভাবে সীমিত করবেন?
3. How do you require manual approval before production? | প্রোডাকশনের আগে ম্যানুয়াল অনুমোদন কীভাবে?
4. Which tags do you give an image built from a release? | রিলিজ ইমেজে কোন ট্যাগ দেবেন?
5. Why scan before pushing instead of after? | কেন push-এর আগে স্ক্যান?

## 📚 Resources | রিসোর্স

- [Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
- [Managing environments for deployment](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment)
- [docker/metadata-action](https://github.com/docker/metadata-action)
- [Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)

---

[⬅️ Day 043](day-043-actions-matrix-caching-artifacts.md) | [🏠 Home](../README.md) | [Day 045 ➡️](day-045-reusable-workflows-oidc.md)
