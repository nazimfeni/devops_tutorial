# Day 119: 🏆 Capstone Part 2: Pipeline, Deploy & Observe | দিন ১১৯: ক্যাপস্টোন পর্ব ২

> 🔴 **Level:** Advanced | **Time:** ~6-8 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৬-৮ ঘণ্টা

[⬅️ Day 118](day-118-capstone-part1.md) | [🏠 Home](../README.md) | [Day 120 ➡️](day-120-career.md)

---

## 🎯 Goal | লক্ষ্য

**English:** Today the platform comes alive. Every change flows through a **secure pipeline** into **GitOps**, the system is **observable against its SLOs**, and you **prove** it survives failure. You finish with a demo and portfolio material.
**বাংলা:** আজ প্ল্যাটফর্ম জীবন্ত হয় — প্রতিটি পরিবর্তন **নিরাপদ পাইপলাইন** দিয়ে **GitOps**-এ যায়, সিস্টেম **SLO অনুযায়ী পর্যবেক্ষণযোগ্য**, আর ব্যর্থতায় টিকে থাকে তার **প্রমাণ**। শেষে ডেমো ও পোর্টফোলিও।

```mermaid
flowchart LR
    PR["🔀 PR to notes-stack"] --> CI["⚙️ CI: lint · unit · integration ·<br/>SAST · SCA · secrets · IaC"]
    CI -- "merge" --> REL["🏗️ release.yml: build ·<br/>Trivy · SBOM · cosign · provenance"]
    REL --> DEVB["📝 bump overlays/dev"] --> ARGO1["🐙 Argo CD → dev"]
    ARGO1 --> SMOKE["🧪 PostSync smoke + k6 smoke"]
    TAG["🏷️ tag v*"] --> PRB["📝 PR: bump overlays/prod (needs approval)"]
    PRB --> ARGO2["🐙 Argo CD → prod"] --> KY["🛡️ Kyverno verifies signature"]
    ARGO2 --> OBS["📊 SLO dashboards · burn-rate alerts"]
```

---

## 🛠️ Milestone 1: The Delivery Pipeline | মাইলস্টোন ১: ডেলিভারি পাইপলাইন

Bring together Days 042–045, 098, 106–108, 114 | একত্র করুন:

| ✅ | Requirement | Day |
|----|-------------|-----|
| ☐ | PR checks: ruff, unit + integration tests (Compose services in CI), coverage | 039, 043 |
| ☐ | `security.yml`: CodeQL/Semgrep, pip-audit, gitleaks, Trivy fs/config; required checks | 107 |
| ☐ | Release: multi-arch build, Trivy gate, **SBOM attestation, cosign signature, SLSA provenance** | 044, 108 |
| ☐ | Dev auto-bump: CI commits `tag@digest` to `overlays/dev` | 098, 108 |
| ☐ | **Prod promotion via PR** (not direct commit): CI opens a PR to `overlays/prod` on `v*` tags; CODEOWNERS approval | 098, 106 |
| ☐ | Post-deploy verification: Argo CD **PostSync** smoke Job; a k6 smoke run against dev | 112, 114 |
| ☐ | `notes-gitops` PR checks: `kustomize build` + kubeconform + `kyverno apply` | 096, 110 |

Prod promotion PR (replace the direct prod commit from Day 098) | prod প্রোমোশন PR:
```yaml
      - name: Open promotion PR for prod
        if: startsWith(github.ref, 'refs/tags/v')
        env:
          GH_TOKEN: ${{ secrets.GITOPS_TOKEN }}           # needs "Pull requests: write" too
        run: |
          git switch -c "promote/${GITHUB_REF_NAME}"
          git commit -am "prod: notes → ${GITHUB_REF_NAME}"
          git push -u origin HEAD
          gh pr create --title "Promote ${GITHUB_REF_NAME} to prod" \
            --body "Signed images, SBOM & provenance attached. Dev has run this version since $(date -u +%F)." \
            --base main
```

## 🛠️ Milestone 2: Observability & SLOs | মাইলস্টোন ২: পর্যবেক্ষণযোগ্যতা ও SLO

| ✅ | Requirement | Day |
|----|-------------|-----|
| ☐ | api exposes RED + business metrics; ServiceMonitors for api and Traefik | 102 |
| ☐ | Dashboards as code: **Notes API**, **SLO**, k6; deploy annotations | 103, 111 |
| ☐ | JSON logs with request/trace IDs in Loki; traces in Tempo; links work both ways | 104, 105 |
| ☐ | Alerts: no ready pods, error rate, latency, backup missing, restore test failed, **burn rate** | 103, 111, 115 |
| ☐ | Alertmanager → a real channel (Slack/Discord/email) for critical alerts | 103 |
| ☐ | Runbook for every alert in `docs/runbooks.md` | 103 |

## 🛠️ Milestone 3: Security & Reliability Controls | মাইলস্টোন ৩: নিরাপত্তা ও নির্ভরযোগ্যতা

| ✅ | Requirement | Day |
|----|-------------|-----|
| ☐ | Kyverno **Enforce**: no `latest`, limits required, allowed registries, **verified signatures in prod** | 110 |
| ☐ | Pod Security `restricted` on app namespaces (db/cache fixed or on RDS) | 093 |
| ☐ | NetworkPolicies default-deny + explicit allows (incl. monitoring, OTLP, RDS ipBlock) | 094, 102, 105 |
| ☐ | Secrets via ESO (cloud) or Sealed Secrets; no plaintext secrets anywhere in Git | 086, 109 |
| ☐ | HPA + PDB + topology spread; ≥ 3 replicas in prod | 090, 092 |
| ☐ | Off-cluster backups + weekly automated restore test (or RDS PITR) | 115 |

## 🧪 Milestone 4: Prove It: The Final Exam | মাইলস্টোন ৪: চূড়ান্ত পরীক্ষা

Run each scenario, and record **commands, screenshots, timings and what alerted** in `docs/capstone-report.md`. | প্রতিটি দৃশ্য চালিয়ে প্রমাণ রাখুন।

| # | Scenario | Pass criteria | Day |
|---|----------|---------------|-----|
| 1 | Feature change: PR → merge → dev → tag → prod PR → prod | Fully automated except prod approval; `/version` shows the new tag; < 30 min lead time | 098, 119 |
| 2 | Unsigned image pushed to prod overlay | **Blocked** by Kyverno; Argo CD shows the denial; prod unaffected | 108, 110 |
| 3 | Leaked secret in a PR | Blocked by pre-commit / gitleaks CI | 106, 107 |
| 4 | Vulnerable dependency added | pip-audit fails the PR | 107 |
| 5 | Load test at 2× normal peak | SLO thresholds pass; HPA scales; no errors | 114 |
| 6 | Pod kill + node drain under load | No SLO violation | 090, 113 |
| 7 | DB latency injection (+200 ms) | Latency alert fires; traces show the slow span | 105, 113 |
| 8 | Bad config merged (Day 112 style) | Burn-rate alert pages within 5 min; revert restores within 10 min; postmortem written | 111, 112 |
| 9 | Restore drill | Data restored from backup/PITR into a scratch DB; RPO/RTO measured | 115 |
| 10 | Full rebuild | `make up` + bootstrap → working prod from Git + backups; RTO recorded | 115, 118 |

## 🎬 Milestone 5: Demo & Portfolio | মাইলস্টোন ৫: ডেমো ও পোর্টফোলিও

**Record a 5–8 minute demo video | ৫-৮ মিনিটের ডেমো ভিডিও** (Loom/OBS), following this script:
1. **The product & architecture** (diagram, 45 s)
2. **A change goes live**: small code change → PR checks → merge → Argo CD → prod PR → approve → `/version` (2 min)
3. **Security**: try deploying an unsigned image → denied (45 s)
4. **Observability**: dashboard → spike → trace → logs (1 min)
5. **Failure**: kill pods during a k6 run, show the SLO holding; show an alert + runbook (1.5 min)
6. **What you'd do next** (30 s)

**Repository READMEs | README:** each of `notes-stack`, `notes-infra`, `notes-gitops` should have:
```markdown
# notes-gitops ![badges]
> One-line value statement: "GitOps-managed, signed, observable notes platform on EKS"

## Architecture        (diagram)
## What's inside       (bullet list of capabilities, each linking to the code)
## How it works        (change flow; environments; promotion)
## Run it              (prerequisites, `make up`, bootstrap, cost warning)
## Reliability & SLOs  (SLO table, alert list, link to capstone report)
## Security            (controls by layer, link to threat model)
## Decisions           (link to ADRs)
## Demo                (video link, screenshots)
```

### 🧹 Teardown (cloud track) | ধ্বংস (ক্লাউড)

```bash
cd ~/notes-infra/envs/capstone && make down
aws ec2 describe-volumes --profile course --region ap-south-1 --filters Name=status,Values=available --query 'Volumes[].VolumeId'
aws elb describe-load-balancers --profile course --region ap-south-1 --query 'LoadBalancerDescriptions[].LoadBalancerName'
aws rds describe-db-instances --profile course --region ap-south-1 --query 'DBInstances[].DBInstanceIdentifier'
# all empty ✅. Check Cost Explorer tomorrow | আগামীকাল Cost Explorer দেখুন
```

---

## 📊 Grading Rubric (self or peer review) | মূল্যায়ন রুব্রিক

| Area | Points | Excellent looks like |
|------|--------|----------------------|
| Design & documentation | 15 | Clear design doc, ≥ 5 thoughtful ADRs, honest risks |
| Infrastructure as code | 15 | Reproducible `make up/down`, remote state, CI plan, least-privilege IAM |
| Delivery pipeline | 15 | All gates, signed artifacts, PR-based prod promotion |
| GitOps & Kubernetes | 15 | Everything from Git, no drift, policies enforced, platform as apps |
| Observability & SLOs | 15 | Correlated metrics/logs/traces, burn-rate alerts with runbooks |
| Reliability & security drills | 15 | All 10 scenarios with evidence, postmortem, measured RPO/RTO |
| Communication | 10 | Clean READMEs, demo video, explains trade-offs |
| **Total** | **100** | **≥ 80 = job-ready portfolio** 🎯 |

## 🧠 Capstone Interview Practice | ক্যাপস্টোন ইন্টারভিউ অনুশীলন

Be ready to answer these about **your** project | **আপনার** প্রজেক্ট নিয়ে প্রস্তুত থাকুন:
1. "Walk me through your architecture. Why these components?" | আর্কিটেকচার ব্যাখ্যা করুন।
2. "What happens, step by step, when you merge a PR?" | PR মার্জ হলে কী হয়?
3. "How do you know prod is healthy right now?" | prod সুস্থ কিনা কীভাবে জানেন?
4. "What's the weakest part of your system?" | সবচেয়ে দুর্বল অংশ কোনটি?
5. "What would change if this had 100× the traffic? 10 teams?" | ১০০ গুণ ট্রাফিক বা ১০টি টিম হলে?
6. "Tell me about something that went wrong while building it." | তৈরির সময় কী ভুল হয়েছিল?

## 📚 Resources | রিসোর্স

- [Argo CD resource hooks (PostSync)](https://argo-cd.readthedocs.io/en/stable/user-guide/resource_hooks/)
- [GitHub CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [Make a README](https://www.makeareadme.com/)

---

[⬅️ Day 118](day-118-capstone-part1.md) | [🏠 Home](../README.md) | [Day 120 ➡️](day-120-career.md)
