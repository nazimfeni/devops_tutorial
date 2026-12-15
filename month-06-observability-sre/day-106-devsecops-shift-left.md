# Day 106: DevSecOps & Shift-Left Security | দিন ১০৬: DevSecOps ও শিফট-লেফট

> 🟠 **Level:** Advanced | **Time:** ~2-3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 105](day-105-tracing-opentelemetry.md) | [🏠 Home](../README.md) | [Day 107 ➡️](day-107-sast-sca-secrets.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain DevSecOps and "shift left" (and "shield right") | DevSecOps ও শিফট-লেফট
- Map security controls onto every stage of the delivery pipeline | পাইপলাইনের প্রতিটি ধাপে নিরাপত্তা
- Threat-model notes-stack with STRIDE | STRIDE দিয়ে থ্রেট মডেলিং
- Know the frameworks: OWASP Top 10, SLSA, NIST SSDF, CIS | ফ্রেমওয়ার্ক
- Set up pre-commit hooks, Dependabot and repository guardrails | pre-commit, Dependabot ও গার্ডরেল

---

## 🛡️ 1. What is DevSecOps? | DevSecOps কী?

**English:** In the old model, a security team reviewed the system **just before release**. Findings came late, fixes were expensive, and security became "the department of no". **DevSecOps** makes security **everyone's job** and **automates** it into the pipeline. **Shift left** means finding problems as early as possible: in the IDE, the commit, the PR. **Shield right** means still protecting and detecting in production.
**বাংলা:** পুরনো মডেলে রিলিজের **ঠিক আগে** নিরাপত্তা পর্যালোচনা হতো — দেরিতে, ব্যয়বহুল। **DevSecOps** নিরাপত্তাকে **সবার দায়িত্ব** করে ও পাইপলাইনে **স্বয়ংক্রিয়** করে। **Shift left** = যত আগে সম্ভব সমস্যা ধরা; **Shield right** = প্রোডাকশনেও সুরক্ষা ও শনাক্তকরণ।

```mermaid
flowchart LR
    IDE["💻 IDE<br/>linters, AI review,<br/>secret detection"] --> PC["🪝 pre-commit<br/>gitleaks · ruff ·<br/>hadolint"]
    PC --> PR["🔀 Pull request<br/>SAST · SCA · IaC scan ·<br/>review · CODEOWNERS"]
    PR --> B["🏗️ Build<br/>image scan · SBOM ·<br/>sign · provenance"]
    B --> D["🚪 Deploy (admission)<br/>Kyverno: signed images,<br/>no root, limits"]
    D --> R["🏃 Runtime<br/>NetworkPolicy · Falco ·<br/>audit logs · WAF"]
    R -. "findings feed back" .-> IDE
    style IDE fill:#d4edda
    style PC fill:#d4edda
    style PR fill:#d4edda
    style R fill:#f8d7da
```

| Stage | Day | Control |
|-------|-----|---------|
| Commit | 106 | pre-commit: secrets, lint, Dockerfile lint |
| PR | 107 | SAST (Semgrep/CodeQL/Bandit), SCA (pip-audit/Trivy), secret scanning, IaC scanning |
| Build | 108 | Image scanning, minimal base images, SBOM, cosign signing, SLSA provenance |
| Config | 109 | Secrets managers (Vault, External Secrets), no secrets in Git or images |
| Deploy | 110 | Admission policies (Kyverno/OPA), Pod Security, image verification |
| Runtime | 093, 094, 110 | RBAC, NetworkPolicies, Falco, audit logs |

> 💸 **Cost of a bug by stage | ধাপভেদে খরচ:** a leaked key caught by pre-commit costs 10 seconds. The same key pushed to a public repo gets scraped by bots within **minutes**, and then costs a rotation, an investigation and maybe a cloud bill.
> pre-commit-এ ধরা পড়লে ১০ সেকেন্ড; পাবলিক রিপোতে গেলে মিনিটেই বট খুঁজে নেয়।

## 📚 2. Frameworks You'll Hear About | পরিচিত ফ্রেমওয়ার্ক

| Framework | What it is (EN) | কী (বাংলা) |
|-----------|-----------------|------------|
| **OWASP Top 10** | Most critical web app risks: broken access control, injection, misconfiguration, vulnerable components… | ওয়েব অ্যাপের প্রধান ঝুঁকি |
| **OWASP ASVS** | Detailed verification checklist for app security | বিস্তারিত চেকলিস্ট |
| **SLSA** ("salsa") | Supply-chain levels: build provenance, hardened builds | সাপ্লাই চেইন স্তর |
| **NIST SSDF** (SP 800-218) | Secure software development practices; often required by governments/enterprises | নিরাপদ ডেভেলপমেন্ট অনুশীলন |
| **CIS Benchmarks** | Hardening guides: Linux, Docker, Kubernetes, AWS | হার্ডেনিং গাইড |
| **MITRE ATT&CK** | Catalogue of attacker techniques (incl. containers/K8s) | আক্রমণকারীর কৌশল |

**Software supply chain attacks | সাপ্লাই চেইন আক্রমণ:** compromised dependencies (typosquatted packages, hijacked maintainers), compromised build systems, and tampered images. Days 107–110 defend each link: **know what you use** (SBOM), **scan it**, **prove where it came from** (signing/provenance), and **only run what you trust** (admission).

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Part 1: Threat model notes-stack (STRIDE) | পর্ব ১: থ্রেট মডেল

**English:** Threat modeling asks four questions: *What are we building? What can go wrong? What are we going to do about it? Did we do a good job?* Draw the data flow, mark **trust boundaries**, then walk STRIDE per element.
**বাংলা:** থ্রেট মডেলিং চারটি প্রশ্ন করে: *কী বানাচ্ছি? কী ভুল হতে পারে? কী করব? ঠিকমতো করেছি কি?* ডেটা প্রবাহ আঁকুন, **ট্রাস্ট বাউন্ডারি** চিহ্নিত করুন, তারপর STRIDE প্রয়োগ করুন।

```mermaid
flowchart LR
    U["👤 Internet user"] -- "① HTTPS" --> T["Traefik"]
    subgraph K8S["🔒 cluster trust boundary"]
        T --> W["web"] --> A["api"]
        A --> D[("Postgres")]
        A --> C[("Redis")]
    end
    DEV["👩‍💻 developer"] -- "② git push" --> GH["GitHub + Actions"]
    GH -- "③ image" --> REG["GHCR"]
    GH -- "④ tag commit" --> GO["notes-gitops"]
    GO --> ARGO["Argo CD"] --> K8S
    REG --> K8S
```

Create `~/notes-stack/docs/threat-model.md` and complete this table (examples given) | টেবিলটি পূর্ণ করুন:

| STRIDE | Threat to notes-stack | Existing control | Gap / action |
|--------|-----------------------|------------------|--------------|
| **S**poofing | Anyone can POST notes, no auth | — | Add authentication (OIDC) before real users |
| **T**ampering | Malicious image pushed to GHCR | GHCR token scoped to CI | **Sign images, verify at admission** (Days 108, 110) |
| **R**epudiation | Who changed prod config? | Git history, Argo CD | Require signed commits + PR reviews |
| **I**nformation disclosure | DB password in Git | Sealed Secrets | Rotate regularly; consider Vault (Day 109) |
| **D**enial of service | Flood `POST /api/notes` | HPA, limits | Rate limiting at Traefik (middleware) |
| **E**levation of privilege | RCE in api → reach Postgres directly | NetworkPolicy, non-root, read-only FS | Runtime detection (Falco) |

### Part 2: pre-commit hooks | পর্ব ২: pre-commit হুক

```bash
pip install pre-commit        # or: pipx install pre-commit
cd ~/notes-stack
```

`.pre-commit-config.yaml`
```yaml
# Versions are examples. Run `pre-commit autoupdate` to pin the latest | সর্বশেষ ভার্সন পেতে autoupdate
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: check-yaml
        args: [--allow-multiple-documents]
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: check-added-large-files
        args: [--maxkb=500]
      - id: detect-private-key
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.24.0
    hooks:
      - id: gitleaks
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.9.0
    hooks:
      - id: ruff
        args: [--fix]
  - repo: https://github.com/hadolint/hadolint
    rev: v2.12.0
    hooks:
      - id: hadolint-docker       # runs hadolint in Docker, no local install | Docker-এ চলে
```

```bash
pre-commit autoupdate
pre-commit install                 # adds .git/hooks/pre-commit
pre-commit run --all-files         # fix what it finds (whitespace, Dockerfile warnings…)

# 🧪 Try to commit a (fake) GitHub token | নকল টোকেন কমিটের চেষ্টা
echo "GITHUB_TOKEN=ghp_$(openssl rand -hex 18)" > leaked.env
git add leaked.env && git commit -m "oops"
# gitleaks....Failed  → RuleID: github-pat … commit blocked ✅
git reset leaked.env && rm leaked.env
```

> ⚠️ Hooks run on the developer's machine and can be skipped (`--no-verify`). They're a **fast feedback** layer, not a control. CI must run the same checks again (Day 107), and GitHub **push protection** should be on too.
> হুক এড়ানো যায় — CI-তে আবার চালাতে হবে; GitHub push protection চালু রাখুন।

### Part 3: Dependabot | পর্ব ৩: Dependabot

`.github/dependabot.yml`
```yaml
version: 2
updates:
  - package-ecosystem: pip
    directory: /api
    schedule: { interval: weekly }
    groups:
      opentelemetry:
        patterns: ["opentelemetry-*"]       # one PR for the whole OTel family | একটি PR
  - package-ecosystem: docker
    directories: [/api, /web]
    schedule: { interval: weekly }
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: weekly }
```

**English:** Dependabot opens PRs for outdated or vulnerable dependencies. Your CI (tests + scans) decides whether they're safe to merge. Prefer **Renovate** if you need richer grouping, auto-merge rules or other platforms.
**বাংলা:** Dependabot পুরনো বা ঝুঁকিপূর্ণ dependency-র জন্য PR খোলে; CI নিরাপদ কিনা ঠিক করে।

### Part 4: Repository guardrails | পর্ব ৪: রিপোজিটরি গার্ডরেল

On GitHub → **Settings** for `notes-stack` **and** `notes-gitops` | দুই রিপোতেই:

- [ ] **Rulesets / branch protection** on `main`: PR required, 1 approval, status checks must pass, no force-push | PR ও চেক বাধ্যতামূলক
- [ ] **Code security**: Dependabot alerts, **secret scanning** + **push protection**, code scanning (Day 107) | সিক্রেট স্ক্যানিং
- [ ] `CODEOWNERS`: e.g. `apps/notes/overlays/prod/ @your-github-user` so prod changes need your review | prod পরিবর্তনে রিভিউ
- [ ] Actions: *Workflow permissions → Read repository contents* by default; jobs request more explicitly | ন্যূনতম অনুমতি
- [ ] Pin third-party actions to a **commit SHA** for critical workflows (tags can be moved) | SHA দিয়ে পিন
- [ ] 2FA / passkeys on your GitHub account; **signed commits** (SSH signing is easy: `git config gpg.format ssh`) | 2FA ও সাইনড কমিট

### Commit | কমিট

```bash
cd ~/notes-stack && git add .pre-commit-config.yaml .github/dependabot.yml docs/threat-model.md
git commit -m "sec: pre-commit hooks, dependabot, threat model" && git push
```

---

## ✅ Exercises | অনুশীলন

1. Finish the STRIDE table with at least 2 threats per letter, and rank them by likelihood × impact. | STRIDE সম্পূর্ণ করুন।
2. Add a Traefik **rate-limit middleware** to the prod Ingress (via Git) and test it with a burst of `curl`s. | রেট লিমিট।
3. Enable **SSH commit signing** and make the ruleset require signed commits on `notes-gitops`. | সাইনড কমিট।
4. Read the OWASP Top 10 and map each item to a control in this course (or "missing"). | OWASP ম্যাপিং।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is DevSecOps? What does "shift left" mean? | DevSecOps কী?
2. Which security checks would you put in a CI/CD pipeline, and where? | পাইপলাইনে কোন চেক কোথায়?
3. How do you threat-model a system? What is STRIDE? | থ্রেট মডেলিং কীভাবে?
4. What is a software supply chain attack? Give examples. | সাপ্লাই চেইন আক্রমণ কী?
5. Why aren't pre-commit hooks enough on their own? | কেন pre-commit যথেষ্ট নয়?

## 📚 Resources | রিসোর্স

- [OWASP Top 10](https://owasp.org/www-project-top-ten/) · [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)
- [SLSA](https://slsa.dev/) · [NIST SSDF](https://csrc.nist.gov/Projects/ssdf)
- [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/)
- [pre-commit](https://pre-commit.com/) · [gitleaks](https://github.com/gitleaks/gitleaks)

---

[⬅️ Day 105](day-105-tracing-opentelemetry.md) | [🏠 Home](../README.md) | [Day 107 ➡️](day-107-sast-sca-secrets.md)
