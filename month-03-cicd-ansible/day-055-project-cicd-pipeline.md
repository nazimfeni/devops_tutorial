# Day 055: 🧪 Project — Full CI/CD Pipeline | দিন ৫৫: প্রজেক্ট — সম্পূর্ণ CI/CD পাইপলাইন

> 🟠 **Level:** Advanced | **Time:** ~4-5 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৪-৫ ঘণ্টা

[⬅️ Day 054](day-054-cd-to-vm.md) | [🏠 Home](../README.md) | [Day 056 ➡️](day-056-config-management-concepts.md)

---

## 🎯 Project Goal | প্রজেক্টের লক্ষ্য

**English:** Turn the pieces from Days 041–054 into **one coherent, production-grade delivery system** for `notes-stack`. PRs are verified, `main` goes to staging automatically, and tags go to production after approval. Images are built **once** and **promoted**, and failed deploys roll back by themselves.

**বাংলা:** Day 041–054-এর টুকরোগুলো মিলিয়ে `notes-stack`-এর জন্য **একটি সুসংগত, প্রোডাকশন-মানের ডেলিভারি সিস্টেম** তৈরি করুন: PR যাচাই, `main` স্বয়ংক্রিয়ভাবে স্টেজিং-এ, ট্যাগ অনুমোদনের পর প্রোডাকশনে, ইমেজ **একবার** বিল্ড করে **প্রমোট**, আর ব্যর্থ ডিপ্লয় নিজেই রোলব্যাক।

## 🏗️ Target Pipeline | লক্ষ্য পাইপলাইন

```mermaid
flowchart TB
    subgraph PR["🔀 pull_request → ci.yml"]
        L["lint + hadolint + pre-commit"] & U["unit (matrix)"] & I["integration (services)"] --> B0["docker build (no push)<br/>+ Trivy"]
    end
    subgraph MAIN["✅ push main → release.yml"]
        V["vars: short sha"] --> IMG["build + scan + push<br/>sha-abc1234 (api, web)"]
        IMG --> STG["deploy staging<br/>(_deploy.yml)"] --> SM["external smoke ✅"]
    end
    subgraph TAG["🏷️ tag v1.4.0 → release.yml"]
        PRO["promote: retag sha-abc1234 → 1.4.0<br/>(NO rebuild)"] --> APR{"👤 production approval"} --> PROD["deploy production"] --> N["🔔 notify"]
    end
    RP["🤖 release-please PR"] -. "merge creates tag" .-> TAG
```

## 📋 Requirements | প্রয়োজনীয়তা

| # | Requirement (EN) | প্রয়োজনীয়তা (বাংলা) | Day |
|---|------------------|----------------------|-----|
| 1 | PRs: lint, unit (matrix), integration, image build + Trivy; all **required checks** | PR-এ সব চেক বাধ্যতামূলক | 042–044 |
| 2 | Composite action for Python setup; reusable workflows for image and deploy | কম্পোজিট ও রিইউজেবল | 045 |
| 3 | `main`: push `sha-xxxxxxx` images, deploy to **staging** automatically | main → স্টেজিং | 044, 054 |
| 4 | Tag `vX.Y.Z`: **promote** the existing `sha-` image (no rebuild), approval, deploy **prod** | ট্যাগ → প্রমোশন → প্রোড | 038, 044 |
| 5 | Server-side `deploy.sh` with smoke test + auto-rollback; one deploy per env at a time | অটো-রোলব্যাক | 054 |
| 6 | release-please for versions + CHANGELOG | স্বয়ংক্রিয় ভার্সনিং | 053 |
| 7 | Least-privilege `permissions`, environment-scoped secrets, actions pinned | ন্যূনতম অধিকার | 044–045 |
| 8 | Dependabot for actions, pip and Docker | Dependabot | 045 |
| 9 | Notifications on prod deploy (success/failure) | নোটিফিকেশন | 044 |
| 10 | README: pipeline diagram + "How to release" + "How to roll back" | ডকুমেন্টেশন | — |

---

## 🛠️ Key Implementation: Build Once, Promote | মূল বাস্তবায়ন: একবার বিল্ড, প্রমোট

**English:** When you tag `v1.4.0`, the commit was **already built, scanned and tested on staging** as `sha-abc1234`. Rebuilding would create **different bytes** that were never tested. Instead, **add a new tag to the same image digest**.
**বাংলা:** `v1.4.0` ট্যাগ করার সময় কমিটটি ইতোমধ্যে `sha-abc1234` হিসেবে **বিল্ড, স্ক্যান ও স্টেজিং-এ টেস্ট** হয়েছে। আবার বিল্ড করলে **ভিন্ন বাইট** তৈরি হবে যা কখনো টেস্ট হয়নি। বরং **একই ইমেজ ডাইজেস্টে নতুন ট্যাগ** যোগ করুন।

`.github/workflows/release.yml`
```yaml
name: Release

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]

permissions:
  contents: read

env:
  REGISTRY: ghcr.io/${{ github.repository_owner }}

jobs:
  vars:
    runs-on: ubuntu-latest
    outputs:
      short_sha: ${{ steps.v.outputs.short_sha }}
    steps:
      - id: v
        run: echo "short_sha=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

  # ---------- main: build once ----------
  image:
    if: github.ref == 'refs/heads/main'
    needs: vars
    strategy:
      matrix:
        service: [api, web]
    uses: ./.github/workflows/_docker-image.yml
    with:
      service: ${{ matrix.service }}
      push: true
    permissions:
      contents: read
      packages: write

  deploy-staging:
    if: github.ref == 'refs/heads/main'
    needs: [vars, image]
    uses: ./.github/workflows/_deploy.yml
    with:
      environment: staging
      version: sha-${{ needs.vars.outputs.short_sha }}
    secrets: inherit

  # ---------- tag: promote, don't rebuild ----------
  promote:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: vars
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/setup-buildx-action@v3
      - name: Retag sha → version (same digest) | একই ডাইজেস্টে নতুন ট্যাগ
        run: |
          VERSION="${GITHUB_REF_NAME}"
          for svc in api web; do
            SRC="$REGISTRY/notes-$svc:sha-${{ needs.vars.outputs.short_sha }}"
            docker buildx imagetools inspect "$SRC" > /dev/null \
              || { echo "❌ $SRC not found: was this commit built on main?"; exit 1; }
            docker buildx imagetools create --tag "$REGISTRY/notes-$svc:$VERSION" "$SRC"
            echo "✅ $svc: $SRC → $VERSION" >> "$GITHUB_STEP_SUMMARY"
          done

  deploy-production:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: promote
    uses: ./.github/workflows/_deploy.yml
    with:
      environment: production
      version: ${{ github.ref_name }}
    secrets: inherit

  notify:
    if: always() && startsWith(github.ref, 'refs/tags/v')
    needs: deploy-production
    runs-on: ubuntu-latest
    steps:
      - name: Notify | নোটিফাই
        if: env.WEBHOOK != ''
        env:
          WEBHOOK: ${{ secrets.DEPLOY_WEBHOOK }}
          STATUS: ${{ needs.deploy-production.result }}
        run: |
          curl -fsS -X POST -H 'Content-Type: application/json' \
            -d "{\"text\":\"notes-stack ${GITHUB_REF_NAME} → production: ${STATUS}\"}" "$WEBHOOK"
```

> 📌 **Rule this enforces | এই নিয়ম প্রয়োগ হয়:** you can only release a commit that was merged to `main` and built there. Tagging a random branch commit fails at `promote`. ✅
> শুধু `main`-এ বিল্ড হওয়া কমিটই রিলিজ করা যায়।

> 🔧 `_docker-image.yml` (Day 045) uses `docker/metadata-action` with `type=sha,prefix=sha-`, which produces exactly the 7-char `sha-abc1234` tag that `vars` computes.

## 🧪 Test Scenarios | পরীক্ষার পরিস্থিতি

Run all five and screenshot each result for your README | পাঁচটিই চালিয়ে স্ক্রিনশট নিন:

| # | Scenario (EN) | পরিস্থিতি (বাংলা) | Expected |
|---|---------------|-------------------|----------|
| 1 | PR with a failing unit test | ফেল করা ইউনিট টেস্টসহ PR | ❌ Merge blocked |
| 2 | PR adding a CRITICAL-vulnerable base image | CRITICAL দুর্বলতাসহ PR | ❌ Trivy blocks |
| 3 | Merge a good `feat:` PR | ভালো `feat:` PR মার্জ | ✅ Staging updated in < 15 min, release-please PR opened |
| 4 | Merge the release PR → tag | রিলিজ PR মার্জ → ট্যাগ | ⏸️ Waits for approval → ✅ prod, same digest as staging |
| 5 | Release a version whose `/health` returns 500 | ভাঙা `/health` রিলিজ | ❌ Deploy fails, server auto-rolls back, site stays up |

```bash
# Verify "same digest" for scenario 4 | একই ডাইজেস্ট যাচাই
docker buildx imagetools inspect ghcr.io/<you>/notes-api:sha-abc1234 | grep Digest
docker buildx imagetools inspect ghcr.io/<you>/notes-api:v1.4.0      | grep Digest   # identical ✅
```

## 📊 Measure Your DORA Metrics | DORA মেট্রিক্স মাপুন

**English:** Your pipeline now produces data for the four DORA metrics (Day 001):
**বাংলা:** আপনার পাইপলাইন এখন চারটি DORA মেট্রিকের ডেটা তৈরি করে (Day 001):

| Metric | Where to find it |
|--------|------------------|
| Deployment frequency | `gh run list --workflow release.yml` / Environments → production history |
| Lead time for changes | Commit time → production deploy time |
| Change failure rate | Failed / total production deploys |
| Time to restore | Failed deploy → next healthy deploy (or rollback) |

```bash
gh api repos/<you>/notes-stack/deployments --jq '.[] | [.environment, .created_at, .ref] | @tsv' | head
```

## 📝 README Sections to Add | README-তে যোগ করার অংশ

```markdown
## 🚀 Releasing
1. Merge PRs with Conventional Commits (`feat:`, `fix:`)
2. Merge the release-please PR → tag `vX.Y.Z` is created
3. Approve the **production** deployment in GitHub Actions

## ⏪ Rolling back
Actions → "Rollback" workflow → environment=production, version=v1.3.0
(or on the server: `~/notes/deploy.sh v1.3.0`)
```

## 🧠 Reflection Questions | ভাবনার প্রশ্ন

1. What would you need to change to deploy to **3 production servers** instead of 1? (Hint: tomorrow's topic.) | ৩টি সার্ভারে ডিপ্লয়ের জন্য কী বদলাতে হবে?
2. Who can deploy to production today? Is that the right set of people? | এখন কে প্রোডাকশনে ডিপ্লয় করতে পারে?
3. What's the slowest part of your pipeline, and how could you make it faster? | সবচেয়ে ধীর অংশ কোনটি?

---

[⬅️ Day 054](day-054-cd-to-vm.md) | [🏠 Home](../README.md) | [Day 056 ➡️](day-056-config-management-concepts.md)
