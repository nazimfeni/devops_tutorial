# Day 107: SAST, SCA & Secret Scanning | দিন ১০৭: SAST, SCA ও সিক্রেট স্ক্যানিং

> 🔴 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 106](day-106-devsecops-shift-left.md) | [🏠 Home](../README.md) | [Day 108 ➡️](day-108-image-security-sbom-signing.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Distinguish SAST, SCA, secret scanning, IaC scanning and DAST | বিভিন্ন স্ক্যানের পার্থক্য
- Find a real SQL injection with Bandit and Semgrep, then fix it | SQL ইনজেকশন খুঁজে ঠিক করা
- Audit dependencies with pip-audit / OSV / Trivy | dependency অডিট
- Scan Git history for secrets, and know what to do when one leaks | ফাঁস হওয়া সিক্রেটে কী করবেন
- Scan Terraform and Kubernetes manifests | IaC স্ক্যান
- Build a `security.yml` workflow with results in GitHub's Security tab | security.yml ওয়ার্কফ্লো

---

## 🔍 1. The Scanner Family | স্ক্যানারের পরিবার

| Type | Looks at (EN) | কী দেখে (বাংলা) | Finds | Tools |
|------|---------------|-----------------|-------|-------|
| **SAST** (static application security testing) | **Your source code**, without running it | আপনার সোর্স কোড | Injection, unsafe deserialization, weak crypto | Semgrep, CodeQL, Bandit, SonarQube |
| **SCA** (software composition analysis) | **Your dependencies** vs vulnerability databases | dependency | Known CVEs in libraries, licenses | pip-audit, OSV-Scanner, Trivy, Dependabot, Snyk |
| **Secret scanning** | Code **and Git history** | কোড ও Git ইতিহাস | API keys, tokens, private keys | gitleaks, TruffleHog, GitHub secret scanning |
| **IaC scanning** | Terraform, K8s YAML, Dockerfiles, Helm | IaC ফাইল | Public buckets, root containers, open SGs | Trivy config, Checkov, KICS, tfsec→Trivy |
| **DAST** (dynamic) | The **running app**, from outside | চলমান অ্যাপ | XSS, auth issues, misconfig headers | OWASP ZAP, Burp |

```mermaid
flowchart LR
    PR["🔀 Pull request"] --> S1["SAST<br/>Semgrep · CodeQL"] & S2["SCA<br/>pip-audit · Trivy fs"] & S3["Secrets<br/>gitleaks"] & S4["IaC<br/>Trivy config · Checkov"]
    S1 & S2 & S3 & S4 --> SARIF["📄 SARIF reports"] --> TAB["🛡️ GitHub Security tab<br/>+ PR annotations"]
    S1 & S2 & S3 & S4 --> GATE{"❗ new HIGH/CRITICAL?"}
    GATE -- yes --> BLOCK["❌ block merge"]
    GATE -- no --> OK["✅ merge"]
```

> ⚖️ **False positives are the #1 reason teams ignore scanners.** Start in report-only mode, tune rules, block only on **new, high-confidence, high-severity** findings, and give every suppression a reason.
> ভুল সতর্কতাই স্ক্যানার উপেক্ষার প্রধান কারণ — ধীরে ধীরে কঠোর করুন।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
cd ~/notes-stack && git checkout -b sec/scanning
python3 -m venv /tmp/sec && source /tmp/sec/bin/activate
pip install bandit semgrep pip-audit checkov
```

### Part 1: SAST catches an injection | পর্ব ১: SAST ইনজেকশন ধরে

**English:** Imagine a teammate "simplified" the Day 053 search query. Introduce it on purpose:
**বাংলা:** ধরুন একজন সহকর্মী Day 053-এর সার্চ কোয়েরি "সহজ" করেছেন — ইচ্ছাকৃতভাবে যোগ করুন:

```python
# api/app.py: list_notes() search branch, VULNERABLE version ❌ | ঝুঁকিপূর্ণ সংস্করণ
        rows = conn.execute(
            f"SELECT id, text FROM notes WHERE text ILIKE '%{q}%' ORDER BY id").fetchall()
```

```bash
bandit -r api -x api/tests -ll
#  >> Issue: [B608:hardcoded_sql_expressions] Possible SQL injection vector through string-based query construction.
semgrep scan --config p/python --config p/flask --error api/
#  ❯❯❱ python.lang.security.audit.formatted-sql-query … (or a sqlalchemy/psycopg rule)
```

What would an attacker send? | আক্রমণকারী কী পাঠাবে?
```text
GET /api/notes?q=%' UNION SELECT 1, current_user || ':' || version() --
```

Fix: **parameterize** (the original Day 053 code was already correct) | সমাধান: **প্যারামিটার**:
```python
        rows = conn.execute("SELECT id, text FROM notes WHERE text ILIKE %s ORDER BY id",
                            (f"%{q}%",)).fetchall()                         # ✅ driver escapes
```
```bash
bandit -r api -x api/tests -ll && semgrep scan --config p/python --config p/flask --error api/ && echo "clean ✅"
```

> 📝 Need to suppress a finding? Use `# nosec B608  # reason: table name from allow-list` (Bandit) or `# nosemgrep: rule-id` with a **reason**, and review suppressions in PRs.
> সাপ্রেস করলে কারণসহ লিখুন।

### Part 2: SCA: vulnerable dependencies | পর্ব ২: ঝুঁকিপূর্ণ dependency

```bash
pip-audit -r api/requirements.txt                     # your real deps → hopefully clean
printf "flask==2.2.0\nrequests==2.25.0\n" > /tmp/old-reqs.txt
pip-audit -r /tmp/old-reqs.txt
# Name     Version ID                  Fix Versions
# flask    2.2.0   GHSA-m2qf-hxjv-5gpq 2.2.5,2.3.2
# requests 2.25.0  GHSA-j8r2-6x86-q33q 2.31.0   …   (abbreviated | সংক্ষিপ্ত)
```

Alternatives that scan many ecosystems at once | একসাথে অনেক ইকোসিস্টেম:
```bash
docker run --rm -v "$PWD:/src" ghcr.io/google/osv-scanner:latest scan source -r /src
docker run --rm -v "$PWD:/src" aquasec/trivy:latest fs --scanners vuln,secret,misconfig /src
```

**English:** A CVE in a dependency doesn't always mean *you* are exploitable (is the vulnerable function reachable?). Still, **patching is usually cheaper than proving you're safe**. Track a fix SLA: e.g. critical 7 days, high 30 days.
**বাংলা:** dependency-তে CVE মানেই আপনি ঝুঁকিতে নন — তবে সাধারণত **প্যাচ করা প্রমাণের চেয়ে সস্তা**। SLA রাখুন: critical ৭ দিন, high ৩০ দিন।

### Part 3: Secrets in Git history | পর্ব ৩: Git ইতিহাসে সিক্রেট

```bash
cd ~/notes-stack
docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:latest git -v /repo      # whole history | পুরো ইতিহাস
cd ~/notes-gitops
docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:latest git -v /repo      # SealedSecrets are fine ✅
```

> 📌 Older gitleaks versions use `detect --source /repo` instead of `git /repo`.
> পুরনো ভার্সনে `detect --source` ব্যবহার করুন।

**🚨 A secret leaked: what now? | সিক্রেট ফাঁস — এখন কী?**

1. **Revoke/rotate it immediately.** Assume it's compromised; bots scrape public GitHub in minutes. | **সাথে সাথে বাতিল/পরিবর্তন**
2. Check usage logs (CloudTrail, GitHub audit log) for abuse since the leak. | অপব্যবহারের লগ দেখুন
3. *Then* clean history (`git filter-repo`) if needed. Cleaning alone is **not** a fix: forks and caches keep it. | তারপর ইতিহাস পরিষ্কার
4. Write a short postmortem (Day 112): why did pre-commit or push protection miss it? | পোস্টমর্টেম

### Part 4: IaC scanning | পর্ব ৪: IaC স্ক্যান

```bash
docker run --rm -v ~/notes-gitops:/src aquasec/trivy:latest config /src/apps
docker run --rm -v ~/notes-infra:/src aquasec/trivy:latest config --severity HIGH,CRITICAL /src
checkov -d ~/notes-infra/modules --compact --quiet
checkov -d ~/notes-gitops/apps --framework kubernetes --compact --quiet
```

**English:** Expect findings like *"container db running as root"* (Day 093 exercise!), *"no readOnlyRootFilesystem on cache"*, or *"S3 bucket without access logging"*. Fix real issues, and add **documented skips** for accepted risks (`#checkov:skip=CKV_K8S_40:reason`).
**বাংলা:** "db root হিসেবে চলছে"-এর মতো ফলাফল আসবে। আসল সমস্যা ঠিক করুন, গ্রহণযোগ্য ঝুঁকিতে **কারণসহ skip** দিন।

### Part 5: `security.yml` in CI | পর্ব ৫: CI-তে security.yml

`~/notes-stack/.github/workflows/security.yml`
```yaml
name: Security

on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "0 3 * * 1"          # weekly: new CVEs appear in old code | সাপ্তাহিক

permissions:
  contents: read

jobs:
  codeql:
    name: SAST (CodeQL)
    runs-on: ubuntu-latest
    permissions: { contents: read, security-events: write }
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v4
        with: { languages: python, queries: security-extended }
      - uses: github/codeql-action/analyze@v4

  semgrep:
    name: SAST (Semgrep)
    runs-on: ubuntu-latest
    container: semgrep/semgrep
    steps:
      - uses: actions/checkout@v4
      - run: semgrep scan --config p/python --config p/flask --error api/

  sca:
    name: SCA (pip-audit)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install pip-audit && pip-audit -r api/requirements.txt --strict

  secrets:
    name: Secrets (gitleaks)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }                     # full history | পুরো ইতিহাস
      - run: docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:latest git --redact -v /repo

  iac:
    name: IaC & filesystem (Trivy)
    runs-on: ubuntu-latest
    permissions: { contents: read, security-events: write }
    steps:
      - uses: actions/checkout@v4
      - uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: fs
          scanners: vuln,misconfig,secret
          severity: HIGH,CRITICAL
          format: sarif
          output: trivy.sarif
      - uses: github/codeql-action/upload-sarif@v4
        if: always()
        with: { sarif_file: trivy.sarif, category: trivy }
```

```bash
git add -A && git commit -m "ci: security workflow (codeql, semgrep, pip-audit, gitleaks, trivy)"
git push -u origin sec/scanning && gh pr create --fill
```

Then add the jobs as **required status checks** in the `main` ruleset (Day 106). Open **Security → Code scanning** to see the findings. | required check করুন ও Security ট্যাবে ফলাফল দেখুন।

> 💡 Use the **same** scanners and versions locally (pre-commit / make target) and in CI. Nothing frustrates developers more than "passes on my machine, fails in CI".
> লোকাল ও CI-তে একই স্ক্যানার ব্যবহার করুন।

---

## ✅ Exercises | অনুশীলন

1. Write a **custom Semgrep rule** that flags `conn.execute(f"...")` anywhere in the api. | কাস্টম Semgrep রুল।
2. Run **OWASP ZAP baseline** (DAST) against `dev.notes.localtest.me:8080` from Docker and fix one finding (e.g. missing security headers in nginx). | ZAP baseline।
3. Add a `license` check (e.g. `pip-licenses --fail-on "GPL"`) and discuss why licenses matter for companies. | লাইসেন্স চেক।
4. Configure a GitHub **custom secret pattern** or gitleaks rule for a made-up internal token format `notes_[a-z0-9]{32}`. | কাস্টম সিক্রেট প্যাটার্ন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. SAST vs DAST vs SCA? Where does each run? | পার্থক্য?
2. How would you prevent SQL injection? | SQL ইনজেকশন কীভাবে ঠেকাবেন?
3. A developer committed an AWS key to a public repo. Walk me through your response. | কী ফাঁস হলে কী করবেন?
4. How do you deal with false positives without ignoring the scanner? | ভুল সতর্কতা কীভাবে সামলাবেন?
5. Should a high CVE in a dependency block a release? | high CVE কি রিলিজ আটকাবে?

## 📚 Resources | রিসোর্স

- [Semgrep](https://semgrep.dev/docs/) · [CodeQL](https://codeql.github.com/docs/) · [Bandit](https://bandit.readthedocs.io/)
- [pip-audit](https://github.com/pypa/pip-audit) · [OSV-Scanner](https://google.github.io/osv-scanner/)
- [Trivy](https://trivy.dev/) · [Checkov](https://www.checkov.io/)
- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

---

[⬅️ Day 106](day-106-devsecops-shift-left.md) | [🏠 Home](../README.md) | [Day 108 ➡️](day-108-image-security-sbom-signing.md)
