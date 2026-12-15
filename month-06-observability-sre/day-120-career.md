# Day 120: Career: Resume, Interviews & Certifications | দিন ১২০: ক্যারিয়ার: রিজিউমি, ইন্টারভিউ ও সার্টিফিকেশন

> 🎓 **Final day! | শেষ দিন!** | **Time:** ~3-4 hours | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 119](day-119-capstone-part2.md) | [🏠 Home](../README.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand DevOps-family roles and pick a target | DevOps-পরিবারের ভূমিকা ও লক্ষ্য নির্বাচন
- Turn your 120 days into a strong resume, GitHub and LinkedIn profile | রিজিউমি, GitHub ও LinkedIn
- Prepare for each interview stage: screening, technical, troubleshooting, system design, behavioral | প্রতিটি ইন্টারভিউ ধাপের প্রস্তুতি
- Choose certifications strategically | কৌশলগতভাবে সার্টিফিকেশন বাছাই
- Plan your continued learning | ভবিষ্যৎ শেখার পরিকল্পনা

---

## 🧭 1. Roles in the DevOps Family | DevOps পরিবারের ভূমিকা

| Role | Focus (EN) | ফোকাস (বাংলা) | Emphasize from this course |
|------|------------|----------------|-----------------------------|
| **DevOps Engineer** | CI/CD, IaC, containers, cloud, automation | CI/CD, IaC, ক্লাউড | Months 3-5, capstone pipeline |
| **Cloud Engineer** | Designing/operating AWS/Azure/GCP infrastructure | ক্লাউড অবকাঠামো | Month 4, EKS/RDS, FinOps |
| **Site Reliability Engineer (SRE)** | Reliability, SLOs, observability, incidents, automation; often stronger coding | নির্ভরযোগ্যতা | Month 6, Python, SLOs, postmortems |
| **Platform Engineer** | Internal platforms, Kubernetes, golden paths, developer experience | অভ্যন্তরীণ প্ল্যাটফর্ম | Month 5, Day 116 |
| **DevSecOps / Cloud Security** | Supply chain, policy, IAM, scanning, compliance | নিরাপত্তা | Days 106-110, 079 |
| **MLOps Engineer** | ML pipelines, model serving, GPU infra | ML অপারেশন | Day 117 + ML fundamentals |

> 🎯 **Entry path tip | প্রবেশের পরামর্শ:** many people enter via **junior DevOps/cloud support/sysadmin/QA automation/backend** roles and move in within 1-2 years. Your portfolio is what shortens that path.
> অনেকে জুনিয়র ভূমিকা দিয়ে শুরু করে ১-২ বছরে DevOps-এ যায় — পোর্টফোলিও পথ ছোট করে।

## 📄 2. Your Resume | আপনার রিজিউমি

**Rules | নিয়ম:**
- **1 page** (2 max with real experience), clean single-column layout (ATS-friendly: no tables or images for key info) | ১ পৃষ্ঠা, ATS-বান্ধব
- Top: name, title ("DevOps Engineer"), location/remote, email, **GitHub**, LinkedIn | উপরে GitHub লিংক
- **Skills** grouped: Cloud · IaC · Containers/K8s · CI/CD · Observability · Security · Languages | দক্ষতা গোষ্ঠীবদ্ধ
- **Projects** section (crucial without DevOps job experience): your 3 repos + capstone | প্রজেক্ট অংশ জরুরি
- Bullets as **"Did X, using Y, resulting in Z"** with numbers | সংখ্যাসহ বুলেট

**Weak → strong bullets | দুর্বল → শক্তিশালী বুলেট:**

| ❌ Weak | ✅ Strong |
|--------|----------|
| "Worked with Kubernetes" | "Deployed a 5-component app to Kubernetes via **Argo CD GitOps** with Kustomize overlays, HPA, PDBs and default-deny NetworkPolicies; zero-downtime releases verified under k6 load" |
| "Used Terraform" | "Provisioned **EKS + RDS** with Terraform modules, S3-locked remote state and PR-based plans in GitHub Actions via **OIDC** (no static keys); full environment up/down in ~20 min" |
| "Set up monitoring" | "Built **SLO-based** alerting (multi-window burn rate) on Prometheus, with Grafana dashboards-as-code and Loki/Tempo correlation; cut detection time in game days to < 3 min" |
| "Did security scanning" | "Hardened the supply chain: Trivy/CodeQL/gitleaks gates, **SBOMs, keyless cosign signing and SLSA provenance**, enforced at admission with **Kyverno**" |

> ⚠️ **Be truthful | সত্য বলুন:** label project work as projects. Interviewers *will* go deep on anything you list. "I built this in my lab and here's what broke" is a great story; exaggeration isn't.
> প্রজেক্টকে প্রজেক্ট হিসেবেই লিখুন — যা লিখবেন তা নিয়ে গভীর প্রশ্ন হবে।

## 🌐 3. GitHub & LinkedIn | GitHub ও LinkedIn

- **Pin** `notes-stack`, `notes-infra`, `notes-gitops` (+ this course's notes if you forked it). Each needs a great README (Day 119) | রিপো পিন করুন
- GitHub profile README: who you are, stack badges, link to the demo video | প্রোফাইল README
- Green squares don't matter, **depth** does: clear commits, PRs with descriptions, issues you closed | গভীরতা গুরুত্বপূর্ণ
- LinkedIn: headline "DevOps Engineer · AWS · Kubernetes · Terraform · GitOps"; a featured post about your capstone with the diagram + video | LinkedIn হেডলাইন ও পোস্ট
- **Write** 3-5 short blog posts (Dev.to, Hashnode, Medium, LinkedIn): e.g. "Keyless image signing with cosign + Kyverno on kind", "My first postmortem". Writing proves understanding | ব্লগ লিখুন

## 🎤 4. The Interview Process | ইন্টারভিউ প্রক্রিয়া

```mermaid
flowchart LR
    A["📞 Recruiter screen<br/>motivation, basics, salary"] --> B["💻 Technical screen<br/>Linux, networking, coding,<br/>CI/CD, cloud, K8s Qs"]
    B --> C["🛠️ Practical / take-home /<br/>live troubleshooting"]
    C --> D["🏗️ System design<br/>(infra/reliability)"]
    D --> E["🤝 Behavioral<br/>(STAR stories)"]
    E --> F["🎉 Offer & negotiation"]
```

### Technical fundamentals checklist | প্রযুক্তিগত মৌলিক চেকলিস্ট

Re-read your **interview questions** from every day. The most frequently asked topics: | প্রতিটি দিনের প্রশ্ন আবার পড়ুন:

| Area | Classic questions |
|------|-------------------|
| Linux | What happens when you type a command? Processes vs threads, signals, permissions, `top` load average, disk full but `df` vs `du` disagree |
| Networking | What happens when you type a URL? DNS, TCP handshake, TLS, HTTP status codes, subnets/CIDR, load balancers L4 vs L7 |
| Git & CI/CD | Merge vs rebase, branching strategies, pipeline design, secrets in CI, artifact promotion |
| Containers | Image layers, multi-stage builds, non-root, container vs VM, PID 1 & signals |
| Kubernetes | Pod lifecycle, Services & DNS, probes, requests/limits & OOMKill, rolling updates, RBAC, debugging CrashLoopBackOff |
| Cloud/IaC | VPC design, IAM roles vs users, Terraform state/locking, modules, drift, cost |
| Observability/SRE | Golden signals, SLO/error budget, alert design, incident response |
| Security | Least privilege, supply chain, secrets management, shift left |

### Live troubleshooting: think out loud | লাইভ ট্রাবলশুটিং: জোরে ভাবুন

**Example | উদাহরণ:** *"Users report the site is slow."*
1. **Clarify** scope: all users? since when? which pages? any recent deploys? | পরিধি স্পষ্ট করুন
2. **Check the golden signals** at the edge: latency, errors, traffic, saturation | গোল্ডেন সিগন্যাল
3. **Narrow** by component: edge → web → api → DB/cache (dashboards, traces) | উপাদান অনুযায়ী সংকুচিত
4. **Form a hypothesis**, test it with one command/query, iterate | হাইপোথিসিস ও পরীক্ষা
5. **Mitigate** (rollback/scale) before perfect root cause; then fix + postmortem | আগে প্রশমন

Practice on real broken systems: **SadServers** (Linux scenarios), the **Killercoda** playgrounds, and Day 112-style game days with a friend. | বাস্তব ভাঙা সিস্টেমে অনুশীলন।

### System design (infrastructure flavour) | সিস্টেম ডিজাইন

**Prompt | প্রশ্ন:** *"Design the infrastructure for a URL shortener with 10k requests/s, 99.95% availability."* Use this structure | এই কাঠামো:
1. Requirements & numbers (read/write ratio, storage growth, latency SLO, regions) | প্রয়োজনীয়তা ও সংখ্যা
2. High-level diagram (CDN → LB → stateless app (autoscaled, multi-AZ) → cache → DB) | উচ্চ-স্তরের ডায়াগ্রাম
3. Data layer choices & scaling (replicas, partitioning, caching strategy) | ডেটা স্তর
4. Reliability: multi-AZ, failure modes, backups, DR strategy, RPO/RTO | নির্ভরযোগ্যতা
5. Delivery & ops: IaC, CI/CD, GitOps, observability, SLOs & alerts, on-call | ডেলিভারি ও অপারেশন
6. Security & cost: IAM, network boundaries, secrets, WAF; rough monthly cost | নিরাপত্তা ও খরচ
7. Trade-offs and what you'd do differently at 10× | ট্রেড-অফ

### Behavioral: STAR stories | আচরণগত: STAR গল্প

Prepare **5 stories** using **S**ituation, **T**ask, **A**ction, **R**esult. Your capstone gives you plenty: | ক্যাপস্টোন থেকে ৫টি গল্প প্রস্তুত করুন:
- A difficult bug/outage you debugged (e.g. the Day 112 NetworkPolicy incident) | কঠিন বাগ
- A time you automated toil | টয়েল অটোমেশন
- A trade-off decision (an ADR!) | ট্রেড-অফ সিদ্ধান্ত
- Learning something hard quickly | দ্রুত শেখা
- Disagreeing/collaborating (code review, open source PR) | মতভেদ ও সহযোগিতা

## 🏅 5. Certifications | সার্টিফিকেশন

**English:** Certifications **open doors** (especially for recruiters and ATS filters) but don't replace projects. Pick 1-2 aligned with your target role, in this order:
**বাংলা:** সার্টিফিকেশন **দরজা খোলে** (বিশেষ করে রিক্রুটার ও ATS), কিন্তু প্রজেক্টের বিকল্প নয়। লক্ষ্য অনুযায়ী ১-২টি বাছুন:

| Cert | Type | Good for | Suggested order |
|------|------|----------|-----------------|
| **AWS Certified Solutions Architect – Associate** | Multiple choice | Cloud/DevOps roles everywhere | ⭐ 1st (cloud) |
| **CKA** (Certified Kubernetes Administrator) | **Hands-on** exam, 2 h | DevOps/platform/SRE | ⭐ 1st (K8s) |
| **HashiCorp Terraform Associate** | Multiple choice | IaC-heavy roles | 2nd |
| **CKAD** / **CKS** | Hands-on | Developers on K8s / K8s security | Later |
| **AWS DevOps Engineer – Professional** | Hard, scenario-based | Senior AWS DevOps | After experience |
| **KCNA / AWS Cloud Practitioner** | Entry-level | Absolute beginners | Optional |

> 💡 Exam details, prices and versions change. Always check the official pages. Watch for vendor discounts (e.g. during KubeCon or Cyber Monday for Linux Foundation exams).
> পরীক্ষার তথ্য ও দাম বদলায় — অফিসিয়াল পেজ দেখুন; ছাড়ের সুযোগ নিন।

## 🔍 6. Job Search Strategy | চাকরি খোঁজার কৌশল

| Tactic (EN) | কৌশল (বাংলা) |
|-------------|--------------|
| Target 15-20 companies whose stack matches yours; tailor the resume top section to each | মিলে যাওয়া কোম্পানিতে লক্ষ্য |
| **Referrals** beat cold applications: engage in communities (CNCF/AWS user groups, local DevOps meetups and Facebook/LinkedIn groups, Discord/Slack communities) | রেফারেল সবচেয়ে কার্যকর |
| Remote roles: highlight async communication, documentation (your READMEs/ADRs prove it), time-zone overlap | রিমোট: লিখিত যোগাযোগ দেখান |
| Contribute to open source: docs fixes, Helm chart improvements, good-first-issues in CNCF projects | ওপেন সোর্সে অবদান |
| Track applications in a spreadsheet; follow up after 1 week; review every rejection for lessons | আবেদন ট্র্যাক করুন |
| Negotiate: research market ranges, consider total compensation, get offers in writing | দর-কষাকষি |

---

## 🛠️ Final Lab: Your Launch Kit | শেষ ল্যাব: আপনার লঞ্চ কিট

- [ ] Resume v1 using the bullet formula; ask 2 people to review it | রিজিউমি
- [ ] 3 repos pinned with polished READMEs; demo video linked | রিপো ও ভিডিও
- [ ] LinkedIn updated; capstone post published | LinkedIn
- [ ] 5 STAR stories written | STAR গল্প
- [ ] Mock interview with a friend using questions from Days 001-119 (record yourself!) | মক ইন্টারভিউ
- [ ] Certification chosen and exam date booked (a deadline makes it real) | সার্টিফিকেশনের তারিখ
- [ ] Weekly learning plan for the next 3 months | ৩ মাসের শেখার পরিকল্পনা

## 📋 Month 6 Self-Assessment | মাস ৬ আত্ম-মূল্যায়ন

| Skill | ✅ I can… (EN) | ✅ আমি পারি… (বাংলা) |
|-------|---------------|---------------------|
| Metrics | Instrument an app, write PromQL, recording rules, ServiceMonitors | মেট্রিক |
| Dashboards & alerts | Dashboards as code, actionable alerts, Alertmanager routing | ড্যাশবোর্ড ও অ্যালার্ট |
| Logs & traces | Structured logs, Loki/LogQL, OpenTelemetry tracing, correlation | লগ ও ট্রেস |
| DevSecOps | Threat model, SAST/SCA/secrets/IaC scanning in CI | DevSecOps |
| Supply chain | SBOMs, keyless signing, provenance, admission verification | সাপ্লাই চেইন |
| Secrets & policy | Vault/ESO, dynamic secrets, Kyverno validate/mutate/generate | সিক্রেট ও পলিসি |
| SRE | SLIs/SLOs, error budgets, burn-rate alerts, toil reduction | SRE |
| Incidents | Run an incident, mitigate first, blameless postmortems | ইনসিডেন্ট |
| Resilience | Chaos experiments, load tests, backups with restore tests, DR drills | স্থিতিস্থাপকতা |
| Platform & AI | Golden paths, catalogs, DORA; MLOps basics; safe AI usage | প্ল্যাটফর্ম ও AI |

## 🗺️ The Journey: 120 Days | যাত্রা: ১২০ দিন

```mermaid
flowchart LR
    M1["🐧 Month 1<br/>Linux · Networking · Git"] --> M2["🐳 Month 2<br/>Web · Python · Docker"]
    M2 --> M3["⚙️ Month 3<br/>CI/CD · Ansible"]
    M3 --> M4["☁️ Month 4<br/>AWS · Terraform"]
    M4 --> M5["☸️ Month 5<br/>Kubernetes · GitOps"]
    M5 --> M6["🔭 Month 6<br/>Observability · DevSecOps · SRE"]
    M6 --> YOU["💼 You: DevOps Engineer"]
```

**English:** 120 days ago you opened a terminal. Since then you've built an app, containerized it, automated its delivery, provisioned cloud infrastructure as code, run it on Kubernetes via GitOps, secured its supply chain, and learned to observe it, measure it against SLOs, break it on purpose and recover it. That's the real job. **Keep building, keep writing about what you learn, and help the next person.** That's how this field grows.
**বাংলা:** ১২০ দিন আগে আপনি একটি টার্মিনাল খুলেছিলেন। এরপর অ্যাপ বানিয়েছেন, কন্টেইনারাইজ করেছেন, ডেলিভারি স্বয়ংক্রিয় করেছেন, কোড দিয়ে ক্লাউড অবকাঠামো তৈরি করেছেন, GitOps দিয়ে Kubernetes-এ চালিয়েছেন, সাপ্লাই চেইন সুরক্ষিত করেছেন, আর পর্যবেক্ষণ, SLO মাপা, ইচ্ছাকৃত ভাঙা ও পুনরুদ্ধার শিখেছেন। এটাই আসল কাজ। **বানাতে থাকুন, যা শিখছেন তা লিখুন, আর পরের জনকে সাহায্য করুন।**

> 🎓 **Congratulations on completing the course! | কোর্স সম্পন্ন করার জন্য অভিনন্দন!** 🎉
> If this tutorial helped you, ⭐ star the repo, share it, and consider contributing fixes or translations (see [CONTRIBUTING.md](../CONTRIBUTING.md)).
> এই টিউটোরিয়াল কাজে লাগলে রিপোতে ⭐ দিন, শেয়ার করুন, এবং সংশোধন বা অনুবাদে অবদান রাখুন।

## 📚 Resources | রিসোর্স

- [roadmap.sh: DevOps](https://roadmap.sh/devops)
- [Tech Interview Handbook: behavioral](https://www.techinterviewhandbook.org/behavioral-interview/)
- [SadServers](https://sadservers.com/) · [Killercoda](https://killercoda.com/)
- [Linux Foundation certifications (CKA/CKAD/CKS)](https://training.linuxfoundation.org/certification-catalog/)
- [AWS Certification](https://aws.amazon.com/certification/) · [HashiCorp certifications](https://developer.hashicorp.com/certifications)
- [CNCF Landscape](https://landscape.cncf.io/)

---

[⬅️ Day 119](day-119-capstone-part2.md) | [🏠 Home](../README.md)
