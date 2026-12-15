# Day 050: Code Quality — Linting & SonarQube | দিন ৫০: কোড কোয়ালিটি — লিন্টিং ও SonarQube

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 049](day-049-gitlab-ci.md) | [🏠 Home](../README.md) | [Day 051 ➡️](day-051-artifact-repositories.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Know the layers of automated code quality | স্বয়ংক্রিয় কোড কোয়ালিটির স্তর
- Run SonarQube and analyze notes-stack | SonarQube চালিয়ে notes-stack বিশ্লেষণ
- Enforce Quality Gates in CI | CI-তে কোয়ালিটি গেট প্রয়োগ
- Run pre-commit hooks in CI too | CI-তেও pre-commit চালানো

---

## 🧹 1. Layers of Code Quality | কোড কোয়ালিটির স্তর

```mermaid
flowchart LR
    F["✨ Formatter<br/>ruff format, prettier, gofmt<br/>(style, no debate)"] --> L["🔎 Linter<br/>ruff, eslint, shellcheck,<br/>hadolint, yamllint"]
    L --> T["🧪 Tests + coverage<br/>pytest-cov"]
    T --> S["🧠 Static analysis platform<br/>SonarQube: bugs, smells,<br/>duplication, security hotspots"]
    S --> G{"🚦 Quality Gate"}
```

| Tool type | What it finds (EN) | কী খুঁজে পায় (বাংলা) |
|-----------|--------------------|------------------------|
| **Formatter** | Inconsistent style, so reviews focus on logic | অসামঞ্জস্যপূর্ণ স্টাইল |
| **Linter** | Unused variables, bad patterns, likely bugs | অব্যবহৃত ভেরিয়েবল, সম্ভাব্য বাগ |
| **Type checker** (mypy, tsc) | Type mismatches | টাইপের অমিল |
| **Coverage** | Untested code | টেস্টবিহীন কোড |
| **SonarQube** | Bugs, vulnerabilities, code smells, duplication, complexity, trends over time | বাগ, দুর্বলতা, কোড স্মেল, ডুপ্লিকেশন, জটিলতা |

| Sonar term | Meaning (EN) | অর্থ (বাংলা) |
|------------|--------------|--------------|
| **Bug** | Code that is likely wrong | সম্ভবত ভুল কোড |
| **Vulnerability / Security hotspot** | Security issue / code needing security review | নিরাপত্তা সমস্যা / পর্যালোচনা দরকার |
| **Code smell** | Maintainability issue (too complex, duplicated) | রক্ষণাবেক্ষণের সমস্যা |
| **Technical debt** | Estimated time to fix all smells | সব ঠিক করতে আনুমানিক সময় |
| **Quality Gate** | Pass/fail conditions (e.g. new coverage ≥ 80%) | পাস/ফেল শর্ত |
| **New code** | Code changed recently; gates focus here ("clean as you code") | নতুন কোড — গেট এখানে ফোকাস করে |

---

## 🛠️ Hands-on Lab 1: Run SonarQube | হাতে-কলমে ১: SonarQube চালান

```bash
mkdir -p ~/sonar-lab && cd ~/sonar-lab
# SonarQube uses Elasticsearch, which needs this kernel setting | কার্নেল সেটিং
sudo sysctl -w vm.max_map_count=524288
```

`compose.yaml`
```yaml
services:
  sonarqube:
    image: sonarqube:community
    ports: ["9000:9000"]
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://sonardb:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar
    volumes:
      - sonar_data:/opt/sonarqube/data
      - sonar_extensions:/opt/sonarqube/extensions
    depends_on: [sonardb]
  sonardb:
    image: postgres:16
    environment: { POSTGRES_USER: sonar, POSTGRES_PASSWORD: sonar, POSTGRES_DB: sonar }
    volumes: [sonar_db:/var/lib/postgresql/data]
volumes: { sonar_data: {}, sonar_extensions: {}, sonar_db: {} }
```

```bash
docker compose up -d
docker compose logs -f sonarqube      # wait for "SonarQube is operational" (~1-2 min)
```

**English:** Open **http://localhost:9000**, log in with `admin` / `admin` and set a new password. Then create a project manually with key **`notes-stack`**, choose **Locally**, and generate a **token**.
**বাংলা:** **http://localhost:9000** খুলুন, `admin`/`admin` দিয়ে লগইন করে নতুন পাসওয়ার্ড দিন → **Create project manually** → key **`notes-stack`** → **Locally** → **token** তৈরি করুন।

## 🛠️ Hands-on Lab 2: Analyze notes-stack | হাতে-কলমে ২: notes-stack বিশ্লেষণ

`sonar-project.properties` (repo root | রিপোর রুটে)
```properties
sonar.projectKey=notes-stack
sonar.projectName=Notes Stack
sonar.sources=api,web
sonar.exclusions=**/tests/**,**/.venv/**
sonar.tests=api/tests
sonar.python.version=3.12
sonar.python.coverage.reportPaths=api/coverage.xml
```

```bash
cd ~/notes-stack
# 1. Produce coverage (Day 039 test containers) | কভারেজ তৈরি
docker compose -f compose.test.yaml up -d --wait
(cd api && source .venv/bin/activate && pytest --cov=app --cov-report=xml)
docker compose -f compose.test.yaml down

# 2. Scan with the official scanner container | স্ক্যানার কন্টেইনার দিয়ে স্ক্যান
docker run --rm --network host \
  -e SONAR_HOST_URL=http://localhost:9000 \
  -e SONAR_TOKEN=<your-token> \
  -v "$PWD:/usr/src" sonarsource/sonar-scanner-cli
```

> ⚠️ coverage.xml contains paths relative to `api/`. If Sonar shows 0% coverage, add `--cov-config` or `sed -i 's#<source>.*</source>#<source>/usr/src/api</source>#' api/coverage.xml` before scanning.
> Sonar ০% কভারেজ দেখালে coverage.xml-এর পাথ ঠিক করুন।

**Explore the dashboard | ড্যাশবোর্ড ঘুরে দেখুন:** Bugs, Vulnerabilities, Security Hotspots, Code Smells, Coverage, Duplications. Click an issue: it shows the line, an explanation and how to fix it.

### Introduce problems on purpose | ইচ্ছাকৃত সমস্যা

```python
# api/app.py: add, scan again, observe | যোগ করে আবার স্ক্যান করুন
def debug_query(text):
    password = "admin123"                                  # 🔐 hard-coded credential
    return f"SELECT * FROM notes WHERE text = '{text}'"    # 💉 SQL injection pattern

def duplicate_a(x):
    if x > 1:
        if x > 2:
            if x > 3:
                return x * 2                               # 🧠 cognitive complexity
    return x
```

## 🚦 3. Quality Gates in CI | CI-তে কোয়ালিটি গেট

**English:** The default **"Sonar way"** gate fails if **new code** has coverage < 80%, duplication > 3%, or any new bugs or vulnerabilities. Make the pipeline **wait** for the gate result and fail on red.
**বাংলা:** ডিফল্ট **"Sonar way"** গেট ফেল করে যদি **নতুন কোডে** কভারেজ < ৮০%, ডুপ্লিকেশন > ৩%, বা নতুন বাগ/দুর্বলতা থাকে। পাইপলাইনকে গেটের ফলাফলের জন্য **অপেক্ষা** করান এবং লাল হলে ফেল করান।

```mermaid
sequenceDiagram
    participant CI as 🤖 CI job
    participant SQ as 🧠 SonarQube
    CI->>SQ: sonar-scanner (upload analysis)
    SQ->>SQ: Compute metrics, apply Quality Gate
    CI->>SQ: wait for gate result (qualitygate.wait=true)
    SQ-->>CI: ❌ FAILED: coverage on new code 42% < 80%
    CI->>CI: exit 1 → PR blocked
```

**GitHub Actions** (SonarQube server, or the free **SonarQube Cloud** for public repos):
```yaml
sonar:
  needs: [integration]
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
      with: { fetch-depth: 0 }                 # full history for "new code" detection
    - uses: actions/download-artifact@v4
      with: { name: coverage, path: api }
    - uses: SonarSource/sonarqube-scan-action@v4
      env:
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
      with:
        args: -Dsonar.qualitygate.wait=true
```

**Jenkins:** install the *SonarQube Scanner* plugin and use `withSonarQubeEnv('sonar') { sh 'sonar-scanner' }` then `waitForQualityGate abortPipeline: true`.

## 🪝 4. pre-commit in CI | CI-তে pre-commit

**English:** Your Day 019 pre-commit hooks only run if a developer installed them. Run them in CI too, so nobody can skip them.
**বাংলা:** Day 019-এর pre-commit হুক শুধু ডেভেলপার ইনস্টল করলেই চলে — CI-তেও চালান, যাতে কেউ এড়াতে না পারে।

```yaml
pre-commit:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with: { python-version: "3.12" }
    - uses: pre-commit/action@v3.0.1
```

## ⚖️ 5. Quality Without Pain | কষ্ট ছাড়া মান

- **"Clean as you code":** gate only **new** code, so legacy code doesn't block everyone on day one. | শুধু নতুন কোডে গেট
- Auto-fix what you can (`ruff --fix`, `ruff format`). Humans review logic, machines review style. | যা সম্ভব স্বয়ংক্রিয়ভাবে ঠিক করুন
- Tune noisy rules instead of ignoring the tool. | অপ্রয়োজনীয় রুল সমন্বয় করুন
- Coverage is a **signal**, not a goal. 100% coverage with bad assertions is worthless. | কভারেজ লক্ষ্য নয়, সংকেত

---

## ✅ Exercises | অনুশীলন

1. Fix every issue SonarQube found from the "on purpose" code, then rescan to green. | সব সমস্যা ঠিক করে সবুজ করুন।
2. Create a custom Quality Gate: new coverage ≥ 70%, 0 new vulnerabilities. Assign it to `notes-stack`. | কাস্টম গেট তৈরি করুন।
3. Add `yamllint` and `shellcheck` to `.pre-commit-config.yaml` and run the `pre-commit` job in CI. | pre-commit-এ নতুন হুক যোগ করুন।
4. Import your GitHub repo into [SonarQube Cloud](https://www.sonarsource.com/products/sonarcloud/) (free for public repos) and enable PR decoration. | SonarQube Cloud ব্যবহার করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Formatter vs linter vs static analysis? | তিনটির পার্থক্য?
2. What is a quality gate? Give example conditions. | কোয়ালিটি গেট কী? উদাহরণ দিন।
3. What does "clean as you code" mean? | এর মানে কী?
4. Is 100% test coverage a good goal? Why or why not? | ১০০% কভারেজ কি ভালো লক্ষ্য?
5. How do you introduce code quality checks into a large legacy codebase? | বড় পুরনো কোডবেসে কীভাবে চালু করবেন?

## 📚 Resources | রিসোর্স

- [SonarQube docs](https://docs.sonarsource.com/sonarqube-server/latest/)
- [SonarQube Docker image](https://hub.docker.com/_/sonarqube)
- [Ruff rules](https://docs.astral.sh/ruff/rules/)
- [pre-commit hooks list](https://pre-commit.com/hooks.html)

---

[⬅️ Day 049](day-049-gitlab-ci.md) | [🏠 Home](../README.md) | [Day 051 ➡️](day-051-artifact-repositories.md)
