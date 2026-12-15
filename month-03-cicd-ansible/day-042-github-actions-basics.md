# Day 042: GitHub Actions Basics | দিন ৪২: GitHub Actions বেসিক

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 041](day-041-cicd-concepts.md) | [🏠 Home](../README.md) | [Day 043 ➡️](day-043-actions-matrix-caching-artifacts.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand workflows, events, jobs, steps, actions and runners | ওয়ার্কফ্লো, ইভেন্ট, জব, স্টেপ, অ্যাকশন ও রানার
- Write your first CI workflow for `notes-stack` | `notes-stack`-এর প্রথম CI ওয়ার্কফ্লো
- Use expressions, contexts, `needs`, `if` and outputs | এক্সপ্রেশন, কনটেক্সট, needs, if ও আউটপুট
- Make CI a required check on pull requests | PR-এ CI বাধ্যতামূলক করা

---

## 🏗️ 1. How GitHub Actions Works | GitHub Actions কীভাবে কাজ করে

```mermaid
flowchart LR
    E["⚡ Event<br/>push, pull_request,<br/>schedule, workflow_dispatch"] --> W["📄 Workflow<br/>.github/workflows/ci.yml"]
    W --> J1["🧩 Job: lint<br/>runs-on: ubuntu-latest"]
    W --> J2["🧩 Job: test"]
    J1 & J2 --> J3["🧩 Job: build<br/>needs: [lint, test]"]
    subgraph R["🖥️ Runner VM (fresh each job)"]
        S1["Step: actions/checkout"] --> S2["Step: setup-python"] --> S3["Step: run: pytest"]
    end
    J2 -.runs on.-> R
```

| Concept | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **Workflow** | YAML file in `.github/workflows/` | ওয়ার্কফ্লো YAML ফাইল |
| **Event (`on:`)** | What triggers it | কী দিয়ে চালু হয় |
| **Job** | Runs on its own fresh runner; parallel by default | নিজস্ব নতুন রানারে চলে; ডিফল্টে সমান্তরাল |
| **Step** | `run:` a shell command, or `uses:` an action | শেল কমান্ড বা অ্যাকশন |
| **Action** | Reusable step from the Marketplace (`actions/checkout@v4`) | পুনঃব্যবহারযোগ্য ধাপ |
| **Runner** | GitHub-hosted VM (Ubuntu/Windows/macOS) or self-hosted | কাজ চালানোর মেশিন |

> 💰 **Free tier:** public repos get free minutes on standard runners. Private repos have a monthly free quota. Check your plan's billing page.
> পাবলিক রিপোতে স্ট্যান্ডার্ড রানার ফ্রি; প্রাইভেট রিপোতে মাসিক ফ্রি কোটা।

---

## 🛠️ Hands-on Lab 1: Hello, Actions | হাতে-কলমে ১: হ্যালো, Actions

```bash
cd ~/notes-stack
mkdir -p .github/workflows
```

`.github/workflows/hello.yml`
```yaml
name: Hello

on:
  push:
  workflow_dispatch:            # adds a "Run workflow" button | ম্যানুয়াল চালানোর বাটন

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - name: Say hello | হ্যালো বলুন
        run: echo "Hello from GitHub Actions 👋 | GitHub Actions থেকে হ্যালো"

      - name: Show context | কনটেক্সট দেখুন
        run: |
          echo "Repo:   ${{ github.repository }}"
          echo "Branch: ${{ github.ref_name }}"
          echo "SHA:    ${{ github.sha }}"
          echo "Actor:  ${{ github.actor }}"
          echo "Runner: $RUNNER_OS"
          uname -a && nproc && free -h && docker --version
```

```bash
git add .github && git commit -m "ci: add hello workflow" && git push
```

**English:** Open your repo on GitHub → **Actions** tab → click the run → expand the steps. 🎉
**বাংলা:** GitHub-এ রিপো → **Actions** ট্যাব → রানে ক্লিক → স্টেপগুলো খুলে দেখুন। 🎉

## 🛠️ Hands-on Lab 2: Real CI for notes-stack | হাতে-কলমে ২: notes-stack-এর আসল CI

`.github/workflows/ci.yml`
```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

# Least privilege: read-only token by default | ডিফল্টে শুধু পড়ার অনুমতি
permissions:
  contents: read

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Ruff
        run: |
          pip install ruff
          cd api && ruff check . && ruff format --check .

      - name: Hadolint
        uses: hadolint/hadolint-action@v3.1.0
        with:
          dockerfile: api/Dockerfile

  unit:
    name: Unit tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install deps | ডিপেন্ডেন্সি ইনস্টল
        working-directory: api
        run: pip install -r requirements.txt pytest pytest-cov
      - name: Run unit tests | ইউনিট টেস্ট
        working-directory: api
        env:
          SKIP_DB_INIT: "1"
        run: pytest tests/test_unit.py -v --cov=app --cov-report=term-missing

  build:
    name: Docker build (no push)
    needs: [lint, unit]              # waits for both | দুটোর অপেক্ষা
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build images | ইমেজ বিল্ড
        run: |
          docker build -t notes-api:ci ./api
          docker build -t notes-web:ci ./web
```

```bash
git add .github/workflows/ci.yml && git commit -m "ci: lint, unit tests and docker build" && git push
```

```mermaid
flowchart LR
    L["Lint ✅"] --> B["Docker build ✅"]
    U["Unit tests ✅"] --> B
```

> 📌 **Pin action versions.** `@v4` is a moving major tag. For maximum supply-chain safety, pin to a full commit SHA (`actions/checkout@<40-char-sha>  # v4.x.x`) and let Dependabot update it (Day 045). Always check the Marketplace for the latest major version.
> অ্যাকশনের ভার্সন পিন করুন — সর্বোচ্চ নিরাপত্তার জন্য পূর্ণ কমিট SHA ব্যবহার করুন।

## 🔀 3. Triggers in Detail | ট্রিগার বিস্তারিত

```yaml
on:
  push:
    branches: [main, "release/**"]
    tags: ["v*"]
    paths: ["api/**", "web/**", ".github/workflows/**"]   # only when these change | শুধু এগুলো বদলালে
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 2 * * *"          # 02:00 UTC daily (Day 004 cron syntax!)
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]
```

## 🧮 4. Expressions, Conditions & Outputs | এক্সপ্রেশন, শর্ত ও আউটপুট

```yaml
jobs:
  info:
    runs-on: ubuntu-latest
    outputs:
      short_sha: ${{ steps.vars.outputs.short_sha }}
    steps:
      - id: vars
        run: echo "short_sha=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"   # set an output | আউটপুট সেট

  report:
    needs: info
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      - run: echo "Built ${{ needs.info.outputs.short_sha }}"
      - name: Only on failure | শুধু ব্যর্থ হলে
        if: failure()
        run: echo "Something failed earlier"
      - name: Job summary | জব সারাংশ
        run: echo "### ✅ Build ${{ needs.info.outputs.short_sha }} passed" >> "$GITHUB_STEP_SUMMARY"
```

| Function | Runs when (EN) | কখন চলে (বাংলা) |
|----------|----------------|------------------|
| `success()` (default) | All previous steps succeeded | আগের সব সফল |
| `failure()` | A previous step failed | আগের কোনো ধাপ ব্যর্থ |
| `always()` | Always (cleanup, reports) | সবসময় |
| `cancelled()` | Workflow was cancelled | বাতিল হলে |

## 🛡️ 5. Require CI Before Merge | মার্জের আগে CI বাধ্যতামূলক

**GitHub → Settings → Branches/Rulesets → `main` → Require status checks to pass** → select `Lint`, `Unit tests`, `Docker build (no push)`.

```bash
git switch -c test/break-ci
sed -i 's/return None$/return "oops"/' api/app.py     # break validate_note | ইচ্ছাকৃত ভুল
git commit -am "test: break CI on purpose" && git push -u origin test/break-ci
gh pr create --fill
gh pr checks --watch            # ❌ Unit tests fail → merge button blocked ✅
gh pr close --delete-branch
```

## 💻 6. Run Actions Locally (optional) | লোকালি চালানো (ঐচ্ছিক)

```bash
# https://github.com/nektos/act : runs workflows in Docker on your machine
act pull_request -j unit
```

---

## ✅ Exercises | অনুশীলন

1. Add a CI status badge to your README: `![CI](https://github.com/<you>/notes-stack/actions/workflows/ci.yml/badge.svg)`. | README-তে CI ব্যাজ যোগ করুন।
2. Add `paths-ignore: ["**.md"]` so doc-only changes don't run CI. What's the risk with required checks? | ডক পরিবর্তনে CI বন্ধ করুন — ঝুঁকি কী?
3. Add a `shellcheck` step for `scripts/*.sh`. | shellcheck স্টেপ যোগ করুন।
4. Write a job summary listing the test count and coverage %. | জব সারাংশে টেস্ট সংখ্যা ও কভারেজ দেখান।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Explain workflow, job, step and action. | চারটি ব্যাখ্যা করুন।
2. How do jobs share data? (`needs` + outputs, artifacts) | জবগুলো কীভাবে ডেটা শেয়ার করে?
3. How do you run a job only on the main branch? | শুধু main-এ জব চালাবেন কীভাবে?
4. Why set `permissions:` in a workflow? | কেন `permissions:` সেট করবেন?
5. Why pin actions to a commit SHA? | কেন কমিট SHA-তে পিন করবেন?

## 📚 Resources | রিসোর্স

- [GitHub Actions docs](https://docs.github.com/en/actions)
- [Workflow syntax reference](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [GitHub Marketplace: Actions](https://github.com/marketplace?type=actions)
- [act: run Actions locally](https://github.com/nektos/act)

---

[⬅️ Day 041](day-041-cicd-concepts.md) | [🏠 Home](../README.md) | [Day 043 ➡️](day-043-actions-matrix-caching-artifacts.md)
