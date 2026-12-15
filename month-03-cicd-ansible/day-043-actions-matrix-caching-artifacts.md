# Day 043: Actions — Matrix, Caching, Artifacts & Service Containers | দিন ৪৩: ম্যাট্রিক্স, ক্যাশিং, আর্টিফ্যাক্ট ও সার্ভিস কন্টেইনার

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 042](day-042-github-actions-basics.md) | [🏠 Home](../README.md) | [Day 044 ➡️](day-044-actions-secrets-environments-docker.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Test across versions with a matrix | ম্যাট্রিক্স দিয়ে একাধিক ভার্সনে টেস্ট
- Speed up pipelines with dependency and Docker layer caching | ক্যাশিং দিয়ে পাইপলাইন দ্রুত করা
- Save and share files with artifacts | আর্টিফ্যাক্ট দিয়ে ফাইল সংরক্ষণ ও শেয়ার
- Run integration tests with service containers (Postgres, Redis) | সার্ভিস কন্টেইনারে ইন্টিগ্রেশন টেস্ট
- Control concurrency and timeouts | কনকারেন্সি ও টাইমআউট নিয়ন্ত্রণ

---

## 🧮 1. Matrix Builds | ম্যাট্রিক্স বিল্ড

**English:** A matrix runs the same job with different parameters **in parallel**: multiple Python versions, operating systems or databases. One job definition becomes many.
**বাংলা:** ম্যাট্রিক্স একই জবকে ভিন্ন প্যারামিটারে **সমান্তরালে** চালায় — একাধিক Python ভার্সন, OS বা ডেটাবেস। একটি জব সংজ্ঞা থেকে অনেক জব।

```mermaid
flowchart LR
    M["matrix:<br/>python: [3.11, 3.12, 3.13]<br/>os: [ubuntu, windows]"] --> A["3.11 · ubuntu"]
    M --> B["3.12 · ubuntu"]
    M --> C["3.13 · ubuntu"]
    M --> D["3.11 · windows"]
    M --> E["3.12 · windows"]
    M --> F["3.13 · windows"]
```

```yaml
unit:
  runs-on: ${{ matrix.os }}
  strategy:
    fail-fast: false                  # let all combos finish | সব কম্বিনেশন শেষ হতে দাও
    matrix:
      os: [ubuntu-latest]
      python: ["3.11", "3.12", "3.13"]
      include:                        # add one extra combo | একটি অতিরিক্ত কম্বিনেশন
        - os: windows-latest
          python: "3.12"
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: ${{ matrix.python }}
    - run: pip install -r api/requirements.txt pytest
    - run: pytest api/tests/test_unit.py
      env: { SKIP_DB_INIT: "1" }
```

## ⚡ 2. Caching | ক্যাশিং

**English:** Every job starts on a **fresh VM**, so `pip install` downloads everything again. A cache saves `~/.cache/pip` (or `node_modules`, `~/.m2`, Docker layers) keyed by a **hash of the lock file**. If the lock file changes, the cache key changes and the cache is rebuilt.

**বাংলা:** প্রতিটি জব **নতুন VM**-এ শুরু হয়, তাই `pip install` আবার সব ডাউনলোড করে। ক্যাশ `~/.cache/pip` (বা `node_modules`, `~/.m2`, Docker লেয়ার) সংরক্ষণ করে, **লক ফাইলের হ্যাশ** অনুযায়ী কী দিয়ে। লক ফাইল বদলালে কী বদলায়, ক্যাশ নতুন করে তৈরি হয়।

```mermaid
flowchart LR
    A["Job starts"] --> K{"Cache key<br/>pip-Linux-{hash(requirements.txt)}<br/>exists?"}
    K -- "HIT ⚡" --> R["Restore ~/.cache/pip<br/>install in 5s"]
    K -- "MISS" --> D["Download all<br/>install in 60s"] --> S["Save cache at job end"]
```

**Easiest: built into setup actions | সবচেয়ে সহজ: setup অ্যাকশনে বিল্ট-ইন:**
```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
    cache-dependency-path: api/requirements.txt
```

**Generic `actions/cache` | সাধারণ ক্যাশ:**
```yaml
- uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: pip-${{ runner.os }}-${{ hashFiles('api/requirements.txt') }}
    restore-keys: pip-${{ runner.os }}-
```

**Docker layer cache with Buildx | Docker লেয়ার ক্যাশ:**
```yaml
- uses: docker/setup-buildx-action@v3
- uses: docker/build-push-action@v6
  with:
    context: ./api
    push: false
    tags: notes-api:ci
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

## 📦 3. Artifacts | আর্টিফ্যাক্ট

**English:** **Artifacts** are files you keep after a job: test reports, coverage, binaries. You can download them from the run page, or pass them to later jobs. A **cache** is for speed. An **artifact** is for output.
**বাংলা:** **আর্টিফ্যাক্ট** হলো জব শেষে রাখা ফাইল — টেস্ট রিপোর্ট, কভারেজ, বাইনারি। রান পেজ থেকে ডাউনলোড বা পরের জবে পাঠানো যায়। **ক্যাশ** গতির জন্য, **আর্টিফ্যাক্ট** আউটপুটের জন্য।

```yaml
- run: pytest --junitxml=report.xml --cov=app --cov-report=xml
- uses: actions/upload-artifact@v4
  if: always()                     # upload even if tests failed | ফেল করলেও আপলোড
  with:
    name: test-reports-${{ matrix.python }}
    path: |
      api/report.xml
      api/coverage.xml
    retention-days: 7
```

```yaml
# In a later job | পরের জবে
- uses: actions/download-artifact@v4
  with:
    name: test-reports-3.12
```

## 🐘 4. Service Containers | সার্ভিস কন্টেইনার

**English:** GitHub can start Docker containers (Postgres, Redis) next to your job, the CI version of `compose.test.yaml` from Day 039.
**বাংলা:** GitHub আপনার জবের পাশে Docker কন্টেইনার (Postgres, Redis) চালু করতে পারে — Day 039-এর `compose.test.yaml`-এর CI রূপ।

```mermaid
flowchart LR
    subgraph Runner["🖥️ ubuntu-latest runner"]
        J["🧪 pytest<br/>(job steps)"] -- "localhost:5432" --> P[("🐘 postgres:16<br/>service")]
        J -- "localhost:6379" --> R[("⚡ redis:7<br/>service")]
    end
```

---

## 🛠️ Hands-on Lab: Upgrade ci.yml | হাতে-কলমে: ci.yml উন্নত করুন

Replace `.github/workflows/ci.yml` | পরিবর্তন করুন:

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

# Cancel older runs of the same branch/PR | একই ব্রাঞ্চের পুরনো রান বাতিল
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install ruff && cd api && ruff check . && ruff format --check .
      - uses: hadolint/hadolint-action@v3.1.0
        with: { dockerfile: api/Dockerfile }

  unit:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    strategy:
      fail-fast: false
      matrix:
        python: ["3.11", "3.12", "3.13"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
          cache: pip
          cache-dependency-path: api/requirements.txt
      - working-directory: api
        run: pip install -r requirements.txt pytest pytest-cov
      - working-directory: api
        env: { SKIP_DB_INIT: "1" }
        run: pytest tests/test_unit.py --junitxml=unit-${{ matrix.python }}.xml
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: unit-report-${{ matrix.python }}
          path: api/unit-${{ matrix.python }}.xml

  integration:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U test"
          --health-interval 5s --health-timeout 3s --health-retries 10
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
        options: --health-cmd "redis-cli ping" --health-interval 5s
    env:
      DATABASE_URL: postgresql://test:test@localhost:5432/test
      REDIS_URL: redis://localhost:6379/0
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: api/requirements.txt
      - working-directory: api
        run: pip install -r requirements.txt pytest pytest-cov
      - working-directory: api
        run: pytest tests/test_integration.py -v --cov=app --cov-report=xml
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: api/coverage.xml

  build:
    needs: [lint, unit, integration]
    runs-on: ubuntu-latest
    timeout-minutes: 15
    strategy:
      matrix:
        service: [api, web]
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          context: ./${{ matrix.service }}
          push: false
          tags: notes-${{ matrix.service }}:ci
          cache-from: type=gha,scope=${{ matrix.service }}
          cache-to: type=gha,mode=max,scope=${{ matrix.service }}
```

> ⚠️ The Day 039 `test_integration.py` used ports 55432/56379. Here the env vars point at 5432/6379, and the test file uses `os.environ.setdefault`, so CI values win. ✅
> Day 039-এর টেস্ট `setdefault` ব্যবহার করে, তাই CI-এর env মানই প্রাধান্য পায়।

```bash
git add -A && git commit -m "ci: matrix, caching, artifacts, integration services" && git push
```

```mermaid
flowchart LR
    L["lint"] --> B
    U1["unit 3.11"] & U2["unit 3.12"] & U3["unit 3.13"] --> B
    I["integration<br/>+ postgres + redis"] --> B
    B["build api / web<br/>(GHA layer cache)"]
```

**Measure it | মেপে দেখুন:** push twice without changing `requirements.txt` and compare the step times. The second run should show **"Cache restored"** and a much faster Docker build.
`requirements.txt` না বদলে দুবার push করে সময় তুলনা করুন।

---

## ✅ Exercises | অনুশীলন

1. Update branch protection: required checks are now `lint`, `unit (3.11)`, `unit (3.12)`, `unit (3.13)`, `integration`, `build (api)`, `build (web)`. | branch protection আপডেট করুন।
2. Add a `coverage` job that downloads the coverage artifact and fails if coverage < 70% (`coverage report --fail-under=70`). | কভারেজ গেট যোগ করুন।
3. Add `ubuntu-24.04-arm` (ARM runner) to a matrix, if available for your account. | ARM রানার যোগ করুন।
4. What's the difference between cache and artifact? When would you use each? | পার্থক্য ব্যাখ্যা করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you speed up a slow CI pipeline? Give 5 techniques. | ৫টি উপায় বলুন।
2. Cache vs artifact? | ক্যাশ বনাম আর্টিফ্যাক্ট?
3. How do you run integration tests needing a database in GitHub Actions? | DB-সহ ইন্টিগ্রেশন টেস্ট কীভাবে?
4. What does `fail-fast: false` do? | `fail-fast: false` কী করে?
5. What does `concurrency` with `cancel-in-progress` solve? | এটি কোন সমস্যার সমাধান করে?

## 📚 Resources | রিসোর্স

- [Using a matrix](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/running-variations-of-jobs-in-a-workflow)
- [Caching dependencies](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/caching-dependencies-to-speed-up-workflows)
- [Service containers](https://docs.github.com/en/actions/use-cases-and-examples/using-containerized-services/about-service-containers)

---

[⬅️ Day 042](day-042-github-actions-basics.md) | [🏠 Home](../README.md) | [Day 044 ➡️](day-044-actions-secrets-environments-docker.md)
