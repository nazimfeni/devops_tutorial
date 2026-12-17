# 🚀 DevOps in 6 Months — Beginner to Advanced
# 🚀 ৬ মাসে DevOps — শুরু থেকে অ্যাডভান্সড

> A practical, day-by-day DevOps learning path in **English** and **বাংলা (Bangla)**.
> প্রতিদিনের হাতে-কলমে শেখার একটি DevOps গাইড — **ইংরেজি** ও **বাংলা** দুই ভাষায়।

![Level](https://img.shields.io/badge/Level-Beginner%20→%20Advanced-blue)
![Duration](https://img.shields.io/badge/Duration-6%20Months%20%7C%20120%20Days-green)
![Language](https://img.shields.io/badge/Language-English%20%7C%20Bangla-orange)
![Status](https://img.shields.io/badge/Status-Complete%20(120%20days)-brightgreen)

---

## 📌 About This Tutorial | এই টিউটোরিয়াল সম্পর্কে

**English:** This repository teaches DevOps from zero to advanced in **24 weeks**. There are **5 lesson days per week (120 days in total)**. Weekends are for revision and practice. Every lesson has an explanation, diagrams, a hands-on lab, exercises with solutions and interview questions. Each week ends with a **mini project**, and each month ends with a **portfolio project** you can push to GitHub.

**বাংলা:** এই রিপোজিটরিতে **২৪ সপ্তাহে** শূন্য থেকে অ্যাডভান্সড পর্যন্ত DevOps শেখানো হয়েছে। প্রতি সপ্তাহে **৫ দিন পাঠ (মোট ১২০ দিন)**, আর সপ্তাহান্ত রিভিশন ও প্র্যাকটিসের জন্য। প্রতিটি পাঠে আছে ব্যাখ্যা, ডায়াগ্রাম, হাতে-কলমে ল্যাব, সমাধানসহ অনুশীলন ও ইন্টারভিউ প্রশ্ন। প্রতি সপ্তাহ শেষে একটি **মিনি প্রজেক্ট** এবং প্রতি মাস শেষে একটি **পোর্টফোলিও প্রজেক্ট**, যা আপনি নিজের GitHub-এ রাখতে পারবেন।

---

## 📚 Topic Guides | টপিক গাইড

**English:** Want to go deeper on one subject? **[Topic Guides](topics/README.md)** are optional, stand-alone tutorials (for example [Cron & Crontab](topics/linux/cron-crontab.md)). Lessons link to them where the topic comes up.

**বাংলা:** কোনো একটি বিষয় আরও গভীরে শিখতে চান? **[টপিক গাইড](topics/README.md)** হলো ঐচ্ছিক, আলাদা টিউটোরিয়াল (যেমন [ক্রন ও ক্রনট্যাব](topics/linux/cron-crontab.md))। পাঠের যেখানে বিষয়টি আসে, সেখান থেকে লিংক দেওয়া আছে।

---

## 🗺️ 6-Month Roadmap | ৬ মাসের রোডম্যাপ

```mermaid
flowchart LR
    M1["🟢 Month 1<br/>Linux, Networking & Git"] --> M2["🔵 Month 2<br/>Web, Python & Docker"]
    M2 --> M3["🟣 Month 3<br/>CI/CD & Ansible"]
    M3 --> M4["🟡 Month 4<br/>AWS Cloud & Terraform"]
    M4 --> M5["🟠 Month 5<br/>Kubernetes & GitOps"]
    M5 --> M6["🔴 Month 6<br/>Observability, Security & SRE"]
```

## 🔄 The DevOps Lifecycle | DevOps লাইফসাইকেল

```mermaid
flowchart LR
    Plan --> Code --> Build --> Test --> Release --> Deploy --> Operate --> Monitor --> Plan
```

## 📆 Weekly Rhythm | সাপ্তাহিক রুটিন

| Day | Activity (English) | কাজ (বাংলা) |
|-----|--------------------|-------------|
| Mon–Fri | New lesson + lab (1–3 hrs) | নতুন পাঠ + ল্যাব (১–৩ ঘণ্টা) |
| Sat | Revise the week, redo labs without looking | সপ্তাহের রিভিশন, না দেখে ল্যাব আবার করা |
| Sun | Rest or write a blog/LinkedIn post on what you learned | বিশ্রাম অথবা যা শিখলেন তা নিয়ে ব্লগ/লিংকডইন পোস্ট |

---

## 📅 Full Syllabus | সম্পূর্ণ পাঠ্যসূচি

> ✅ = published: all 120 days are available 🎉
> ✅ = প্রকাশিত: ১২০ দিনের সবগুলোই উপলব্ধ 🎉

### 🟢 Month 1: Linux, Networking & Git Foundations | মাস ১: লিনাক্স, নেটওয়ার্কিং ও গিট

| Day | Topic | বিষয় | |
|-----|-------|-------|--|
| **Week 1** | **Linux Essentials** | **লিনাক্স মূল বিষয়** | |
| 001 | [What is DevOps?](month-01-foundations/day-001-what-is-devops.md) | DevOps কী? | ✅ |
| 002 | [Linux Basics & File System](month-01-foundations/day-002-linux-basics.md) | লিনাক্স বেসিক ও ফাইল সিস্টেম | ✅ |
| 003 | [Users, Permissions & Processes](month-01-foundations/day-003-linux-permissions-processes.md) | ইউজার, পারমিশন ও প্রসেস | ✅ |
| 004 | [Bash Shell Scripting](month-01-foundations/day-004-shell-scripting.md) | ব্যাশ শেল স্ক্রিপ্টিং | ✅ |
| 005 | [Text Processing: grep, sed, awk](month-01-foundations/day-005-text-processing.md) | টেক্সট প্রসেসিং | ✅ |
| **Week 2** | **Linux Administration** | **লিনাক্স অ্যাডমিনিস্ট্রেশন** | |
| 006 | [Advanced Bash Scripting](month-01-foundations/day-006-advanced-bash.md) | অ্যাডভান্সড ব্যাশ স্ক্রিপ্টিং | ✅ |
| 007 | [Packages, systemd & Services](month-01-foundations/day-007-packages-systemd.md) | প্যাকেজ, systemd ও সার্ভিস | ✅ |
| 008 | [Disks, Storage & LVM](month-01-foundations/day-008-disk-storage-lvm.md) | ডিস্ক, স্টোরেজ ও LVM | ✅ |
| 009 | [Logs & Linux Troubleshooting](month-01-foundations/day-009-linux-troubleshooting.md) | লগ ও লিনাক্স ট্রাবলশুটিং | ✅ |
| 010 | [🧪 Project: Server Health Monitor](month-01-foundations/day-010-project-health-monitor.md) | প্রজেক্ট: সার্ভার হেলথ মনিটর | ✅ |
| **Week 3** | **Networking** | **নেটওয়ার্কিং** | |
| 011 | [Networking Fundamentals: OSI, TCP/IP, Subnets](month-01-foundations/day-011-networking-fundamentals.md) | নেটওয়ার্কিং মূল বিষয় | ✅ |
| 012 | [DNS, HTTP/HTTPS & TLS](month-01-foundations/day-012-dns-http-tls.md) | DNS, HTTP/HTTPS ও TLS | ✅ |
| 013 | [SSH & Remote Access](month-01-foundations/day-013-ssh.md) | SSH ও রিমোট অ্যাক্সেস | ✅ |
| 014 | [Firewalls & Network Troubleshooting](month-01-foundations/day-014-firewalls-network-tools.md) | ফায়ারওয়াল ও নেটওয়ার্ক ট্রাবলশুটিং | ✅ |
| 015 | [Load Balancers, Proxies & CDN](month-01-foundations/day-015-load-balancers-proxies.md) | লোড ব্যালান্সার, প্রক্সি ও CDN | ✅ |
| **Week 4** | **Git & GitHub** | **গিট ও গিটহাব** | |
| 016 | [Git Fundamentals](month-01-foundations/day-016-git-basics.md) | গিট মূল বিষয় | ✅ |
| 017 | [Branching, Merging & Rebasing](month-01-foundations/day-017-git-branching-merging.md) | ব্রাঞ্চিং, মার্জিং ও রিবেস | ✅ |
| 018 | [GitHub Workflow & Pull Requests](month-01-foundations/day-018-github-workflow.md) | গিটহাব ওয়ার্কফ্লো ও পুল রিকোয়েস্ট | ✅ |
| 019 | [Advanced Git & Branching Strategies](month-01-foundations/day-019-git-advanced.md) | অ্যাডভান্সড গিট ও ব্রাঞ্চিং কৌশল | ✅ |
| 020 | [🏆 Month 1 Project: DevOps Toolkit Repo](month-01-foundations/day-020-month1-project.md) | মাস ১ প্রজেক্ট | ✅ |

### 🔵 Month 2: Web Servers, Python & Docker | মাস ২: ওয়েব সার্ভার, পাইথন ও ডকার

| Day | Topic | বিষয় | |
|-----|-------|-------|--|
| **Week 5** | **Web & Automation** | **ওয়েব ও অটোমেশন** | |
| 021 | [Web Servers & Nginx](month-02-web-python-docker/day-021-nginx-web-servers.md) | ওয়েব সার্ভার ও Nginx | ✅ |
| 022 | [Nginx Reverse Proxy & HTTPS (Let's Encrypt)](month-02-web-python-docker/day-022-nginx-reverse-proxy-https.md) | Nginx রিভার্স প্রক্সি ও HTTPS | ✅ |
| 023 | [Python for DevOps: Basics](month-02-web-python-docker/day-023-python-basics.md) | DevOps-এর জন্য পাইথন: বেসিক | ✅ |
| 024 | [Python Automation Scripts](month-02-web-python-docker/day-024-python-automation.md) | পাইথন অটোমেশন স্ক্রিপ্ট | ✅ |
| 025 | [YAML, JSON, REST APIs, curl & jq](month-02-web-python-docker/day-025-yaml-json-apis.md) | YAML, JSON, REST API, curl ও jq | ✅ |
| **Week 6** | **Apps & Data** | **অ্যাপ ও ডেটা** | |
| 026 | [Databases for DevOps (PostgreSQL/MySQL)](month-02-web-python-docker/day-026-databases.md) | DevOps-এর জন্য ডেটাবেস | ✅ |
| 027 | [Caching & Message Queues (Redis, RabbitMQ)](month-02-web-python-docker/day-027-caching-queues.md) | ক্যাশিং ও মেসেজ কিউ | ✅ |
| 028 | [App Architecture: Monolith, Microservices, 12-Factor](month-02-web-python-docker/day-028-app-architecture.md) | অ্যাপ আর্কিটেকচার | ✅ |
| 029 | [Virtualization vs Containers](month-02-web-python-docker/day-029-virtualization-vs-containers.md) | ভার্চুয়ালাইজেশন বনাম কন্টেইনার | ✅ |
| 030 | [Introduction to Docker](month-02-web-python-docker/day-030-docker-intro.md) | Docker পরিচিতি | ✅ |
| **Week 7** | **Docker Core** | **ডকার মূল বিষয়** | |
| 031 | [Docker Images & Dockerfile](month-02-web-python-docker/day-031-dockerfile-images.md) | Docker ইমেজ ও Dockerfile | ✅ |
| 032 | [Dockerfile Best Practices & Multi-stage Builds](month-02-web-python-docker/day-032-dockerfile-best-practices.md) | Dockerfile বেস্ট প্র্যাকটিস | ✅ |
| 033 | [Docker Volumes & Networking](month-02-web-python-docker/day-033-docker-volumes-networking.md) | Docker ভলিউম ও নেটওয়ার্কিং | ✅ |
| 034 | [Docker Compose](month-02-web-python-docker/day-034-docker-compose.md) | Docker Compose | ✅ |
| 035 | [Container Registries (Docker Hub, GHCR, ECR)](month-02-web-python-docker/day-035-container-registries.md) | কন্টেইনার রেজিস্ট্রি | ✅ |
| **Week 8** | **Production Containers** | **প্রোডাকশন কন্টেইনার** | |
| 036 | [Docker Security & Debugging](month-02-web-python-docker/day-036-docker-security-debugging.md) | Docker সিকিউরিটি ও ডিবাগিং | ✅ |
| 037 | [🧪 Project: Containerize a 3-Tier App](month-02-web-python-docker/day-037-project-3tier-app.md) | প্রজেক্ট: ৩-স্তরের অ্যাপ কন্টেইনারাইজ | ✅ |
| 038 | [Build Tools, Artifacts & Semantic Versioning](month-02-web-python-docker/day-038-build-tools-versioning.md) | বিল্ড টুল, আর্টিফ্যাক্ট ও ভার্সনিং | ✅ |
| 039 | [Testing in DevOps (Test Pyramid)](month-02-web-python-docker/day-039-testing-in-devops.md) | DevOps-এ টেস্টিং | ✅ |
| 040 | [🏆 Month 2 Project](month-02-web-python-docker/day-040-month2-project.md) | মাস ২ প্রজেক্ট | ✅ |

### 🟣 Month 3: CI/CD & Configuration Management | মাস ৩: CI/CD ও কনফিগারেশন ম্যানেজমেন্ট

| Day | Topic | বিষয় | |
|-----|-------|-------|--|
| **Week 9** | **GitHub Actions** | **GitHub Actions** | |
| 041 | [CI/CD Concepts](month-03-cicd-ansible/day-041-cicd-concepts.md) | CI/CD ধারণা | ✅ |
| 042 | [GitHub Actions Basics](month-03-cicd-ansible/day-042-github-actions-basics.md) | GitHub Actions বেসিক | ✅ |
| 043 | [Actions: Matrix, Caching & Artifacts](month-03-cicd-ansible/day-043-actions-matrix-caching-artifacts.md) | ম্যাট্রিক্স, ক্যাশিং ও আর্টিফ্যাক্ট | ✅ |
| 044 | [Actions: Secrets, Environments & Docker Push](month-03-cicd-ansible/day-044-actions-secrets-environments-docker.md) | সিক্রেট, এনভায়রনমেন্ট ও Docker পুশ | ✅ |
| 045 | [Reusable Workflows & OIDC](month-03-cicd-ansible/day-045-reusable-workflows-oidc.md) | রিইউজেবল ওয়ার্কফ্লো ও OIDC | ✅ |
| **Week 10** | **Jenkins & GitLab CI** | **Jenkins ও GitLab CI** | |
| 046 | [Jenkins Introduction & Setup](month-03-cicd-ansible/day-046-jenkins-intro.md) | Jenkins পরিচিতি ও সেটআপ | ✅ |
| 047 | [Jenkins Pipelines (Jenkinsfile)](month-03-cicd-ansible/day-047-jenkins-pipelines.md) | Jenkins পাইপলাইন | ✅ |
| 048 | [Jenkins Agents & Shared Libraries](month-03-cicd-ansible/day-048-jenkins-agents-shared-libraries.md) | Jenkins এজেন্ট ও শেয়ার্ড লাইব্রেরি | ✅ |
| 049 | [GitLab CI/CD](month-03-cicd-ansible/day-049-gitlab-ci.md) | GitLab CI/CD | ✅ |
| 050 | [Code Quality: Linting & SonarQube](month-03-cicd-ansible/day-050-code-quality-sonarqube.md) | কোড কোয়ালিটি | ✅ |
| **Week 11** | **Release Engineering** | **রিলিজ ইঞ্জিনিয়ারিং** | |
| 051 | [Artifact Repositories (Nexus/Artifactory)](month-03-cicd-ansible/day-051-artifact-repositories.md) | আর্টিফ্যাক্ট রিপোজিটরি | ✅ |
| 052 | [Deployment Strategies: Rolling, Blue-Green, Canary](month-03-cicd-ansible/day-052-deployment-strategies.md) | ডিপ্লয়মেন্ট কৌশল | ✅ |
| 053 | [Feature Flags & Release Management](month-03-cicd-ansible/day-053-feature-flags-release-management.md) | ফিচার ফ্ল্যাগ ও রিলিজ ম্যানেজমেন্ট | ✅ |
| 054 | [Continuous Deployment to a VM](month-03-cicd-ansible/day-054-cd-to-vm.md) | VM-এ কন্টিনিউয়াস ডিপ্লয়মেন্ট | ✅ |
| 055 | [🧪 Project: Full CI/CD Pipeline](month-03-cicd-ansible/day-055-project-cicd-pipeline.md) | প্রজেক্ট: সম্পূর্ণ CI/CD পাইপলাইন | ✅ |
| **Week 12** | **Ansible** | **Ansible** | |
| 056 | [Configuration Management Concepts](month-03-cicd-ansible/day-056-config-management-concepts.md) | কনফিগারেশন ম্যানেজমেন্ট ধারণা | ✅ |
| 057 | [Ansible Basics & Inventory](month-03-cicd-ansible/day-057-ansible-basics.md) | Ansible বেসিক ও ইনভেন্টরি | ✅ |
| 058 | [Ansible Playbooks, Variables & Templates](month-03-cicd-ansible/day-058-ansible-playbooks-templates.md) | প্লেবুক, ভেরিয়েবল ও টেমপ্লেট | ✅ |
| 059 | [Ansible Roles, Galaxy & Vault](month-03-cicd-ansible/day-059-ansible-roles-vault.md) | রোল, গ্যালাক্সি ও ভল্ট | ✅ |
| 060 | [🏆 Month 3 Project: CI/CD + Ansible Deploy](month-03-cicd-ansible/day-060-month3-project.md) | মাস ৩ প্রজেক্ট | ✅ |

### 🟡 Month 4: AWS Cloud & Infrastructure as Code | মাস ৪: AWS ক্লাউড ও IaC

| Day | Topic | বিষয় | |
|-----|-------|-------|--|
| **Week 13** | **AWS Core** | **AWS মূল বিষয়** | |
| 061 | [Cloud Computing Concepts](month-04-cloud-terraform/day-061-cloud-computing-concepts.md) | ক্লাউড কম্পিউটিং ধারণা | ✅ |
| 062 | [AWS Account, IAM & CLI](month-04-cloud-terraform/day-062-aws-iam-cli.md) | AWS অ্যাকাউন্ট, IAM ও CLI | ✅ |
| 063 | [EC2, AMIs & EBS](month-04-cloud-terraform/day-063-ec2-ami-ebs.md) | EC2, AMI ও EBS | ✅ |
| 064 | [VPC Networking](month-04-cloud-terraform/day-064-vpc-networking.md) | VPC নেটওয়ার্কিং | ✅ |
| 065 | [S3 & CloudFront](month-04-cloud-terraform/day-065-s3-cloudfront.md) | S3 ও CloudFront | ✅ |
| **Week 14** | **AWS Services** | **AWS সার্ভিস** | |
| 066 | [RDS & DynamoDB](month-04-cloud-terraform/day-066-rds-dynamodb.md) | RDS ও DynamoDB | ✅ |
| 067 | [Load Balancers & Auto Scaling](month-04-cloud-terraform/day-067-load-balancers-auto-scaling.md) | লোড ব্যালান্সার ও অটো স্কেলিং | ✅ |
| 068 | [Route 53 & Certificate Manager](month-04-cloud-terraform/day-068-route53-acm.md) | Route 53 ও সার্টিফিকেট ম্যানেজার | ✅ |
| 069 | [CloudWatch & SNS](month-04-cloud-terraform/day-069-cloudwatch-sns.md) | CloudWatch ও SNS | ✅ |
| 070 | [Serverless: Lambda & API Gateway](month-04-cloud-terraform/day-070-lambda-api-gateway.md) | সার্ভারলেস | ✅ |
| **Week 15** | **Terraform** | **Terraform** | |
| 071 | [IaC Concepts & Terraform Intro](month-04-cloud-terraform/day-071-terraform-intro.md) | IaC ধারণা ও Terraform পরিচিতি | ✅ |
| 072 | [Providers, Resources, Variables & Outputs](month-04-cloud-terraform/day-072-terraform-providers-variables.md) | প্রোভাইডার, রিসোর্স, ভেরিয়েবল | ✅ |
| 073 | [Terraform State & Remote Backend](month-04-cloud-terraform/day-073-terraform-state-backend.md) | Terraform স্টেট ও রিমোট ব্যাকএন্ড | ✅ |
| 074 | [Terraform Modules](month-04-cloud-terraform/day-074-terraform-modules.md) | Terraform মডিউল | ✅ |
| 075 | [Workspaces & Multiple Environments](month-04-cloud-terraform/day-075-terraform-workspaces-environments.md) | ওয়ার্কস্পেস ও একাধিক এনভায়রনমেন্ট | ✅ |
| **Week 16** | **Cloud at Scale** | **বড় পরিসরে ক্লাউড** | |
| 076 | [Terraform in CI/CD & Testing](month-04-cloud-terraform/day-076-terraform-cicd-testing.md) | CI/CD-তে Terraform ও টেস্টিং | ✅ |
| 077 | [Azure & GCP for AWS Engineers](month-04-cloud-terraform/day-077-azure-gcp.md) | AWS ইঞ্জিনিয়ারদের জন্য Azure ও GCP | ✅ |
| 078 | [Cloud Cost Management (FinOps)](month-04-cloud-terraform/day-078-finops-cost.md) | ক্লাউড খরচ ব্যবস্থাপনা | ✅ |
| 079 | [Cloud Security & Well-Architected Framework](month-04-cloud-terraform/day-079-cloud-security-well-architected.md) | ক্লাউড সিকিউরিটি | ✅ |
| 080 | [🏆 Month 4 Project: AWS 3-Tier Infra with Terraform](month-04-cloud-terraform/day-080-month4-project.md) | মাস ৪ প্রজেক্ট | ✅ |

### 🟠 Month 5: Kubernetes & GitOps | মাস ৫: Kubernetes ও GitOps

| Day | Topic | বিষয় | |
|-----|-------|-------|--|
| **Week 17** | **Kubernetes Core** | **Kubernetes মূল বিষয়** | |
| 081 | [Container Orchestration & K8s Architecture](month-05-kubernetes-gitops/day-081-k8s-architecture.md) | কন্টেইনার অর্কেস্ট্রেশন ও আর্কিটেকচার | ✅ |
| 082 | [Local Cluster (kind/minikube) & kubectl](month-05-kubernetes-gitops/day-082-local-cluster-kubectl.md) | লোকাল ক্লাস্টার ও kubectl | ✅ |
| 083 | [Pods](month-05-kubernetes-gitops/day-083-pods.md) | পড | ✅ |
| 084 | [ReplicaSets & Deployments](month-05-kubernetes-gitops/day-084-deployments.md) | রেপ্লিকাসেট ও ডিপ্লয়মেন্ট | ✅ |
| 085 | [Services](month-05-kubernetes-gitops/day-085-services.md) | সার্ভিস | ✅ |
| **Week 18** | **Config & Networking** | **কনফিগ ও নেটওয়ার্কিং** | |
| 086 | [ConfigMaps & Secrets](month-05-kubernetes-gitops/day-086-configmaps-secrets.md) | ConfigMap ও Secret | ✅ |
| 087 | [Storage: PV, PVC & StorageClass](month-05-kubernetes-gitops/day-087-storage.md) | স্টোরেজ | ✅ |
| 088 | [Ingress & Ingress Controllers](month-05-kubernetes-gitops/day-088-ingress.md) | Ingress | ✅ |
| 089 | [Namespaces, Requests, Limits & Quotas](month-05-kubernetes-gitops/day-089-namespaces-resources.md) | নেমস্পেস ও রিসোর্স লিমিট | ✅ |
| 090 | [Probes & Self-Healing](month-05-kubernetes-gitops/day-090-probes-self-healing.md) | প্রোব ও সেলফ-হিলিং | ✅ |
| **Week 19** | **Advanced Kubernetes** | **অ্যাডভান্সড Kubernetes** | |
| 091 | [StatefulSets, DaemonSets, Jobs & CronJobs](month-05-kubernetes-gitops/day-091-statefulsets-daemonsets-jobs.md) | স্টেটফুলসেট, ডেমনসেট, জব | ✅ |
| 092 | [Autoscaling: HPA, VPA & Cluster Autoscaler](month-05-kubernetes-gitops/day-092-autoscaling.md) | অটোস্কেলিং | ✅ |
| 093 | [RBAC & Service Accounts](month-05-kubernetes-gitops/day-093-rbac.md) | RBAC ও সার্ভিস অ্যাকাউন্ট | ✅ |
| 094 | [Network Policies](month-05-kubernetes-gitops/day-094-network-policies.md) | নেটওয়ার্ক পলিসি | ✅ |
| 095 | [Helm](month-05-kubernetes-gitops/day-095-helm.md) | Helm | ✅ |
| **Week 20** | **Production Kubernetes** | **প্রোডাকশন Kubernetes** | |
| 096 | [Kustomize](month-05-kubernetes-gitops/day-096-kustomize.md) | Kustomize | ✅ |
| 097 | [Amazon EKS with Terraform](month-05-kubernetes-gitops/day-097-eks-terraform.md) | Terraform দিয়ে EKS | ✅ |
| 098 | [GitOps with Argo CD](month-05-kubernetes-gitops/day-098-gitops-argocd.md) | Argo CD দিয়ে GitOps | ✅ |
| 099 | [Service Mesh Intro (Istio/Linkerd)](month-05-kubernetes-gitops/day-099-service-mesh.md) | সার্ভিস মেশ পরিচিতি | ✅ |
| 100 | [🏆 Month 5 Project: Microservices on K8s via GitOps](month-05-kubernetes-gitops/day-100-month5-project.md) | মাস ৫ প্রজেক্ট | ✅ |

### 🔴 Month 6: Observability, DevSecOps, SRE & Career | মাস ৬: অবজারভেবিলিটি, DevSecOps, SRE ও ক্যারিয়ার

| Day | Topic | বিষয় | |
|-----|-------|-------|--|
| **Week 21** | **Observability** | **অবজারভেবিলিটি** | |
| 101 | [Observability Concepts: Metrics, Logs, Traces](month-06-observability-sre/day-101-observability-concepts.md) | অবজারভেবিলিটি ধারণা | ✅ |
| 102 | [Prometheus](month-06-observability-sre/day-102-prometheus.md) | Prometheus | ✅ |
| 103 | [Grafana Dashboards & Alertmanager](month-06-observability-sre/day-103-grafana-alertmanager.md) | Grafana ড্যাশবোর্ড ও অ্যালার্ট | ✅ |
| 104 | [Centralized Logging (Loki / EFK)](month-06-observability-sre/day-104-logging-loki.md) | কেন্দ্রীয় লগিং | ✅ |
| 105 | [Distributed Tracing (OpenTelemetry, Jaeger)](month-06-observability-sre/day-105-tracing-opentelemetry.md) | ডিস্ট্রিবিউটেড ট্রেসিং | ✅ |
| **Week 22** | **DevSecOps** | **DevSecOps** | |
| 106 | [DevSecOps & Shift-Left Security](month-06-observability-sre/day-106-devsecops-shift-left.md) | DevSecOps ও শিফট-লেফট | ✅ |
| 107 | [SAST, SCA & Secret Scanning](month-06-observability-sre/day-107-sast-sca-secrets.md) | SAST, SCA ও সিক্রেট স্ক্যানিং | ✅ |
| 108 | [Image Security: Trivy, SBOM & Signing](month-06-observability-sre/day-108-image-security-sbom-signing.md) | ইমেজ সিকিউরিটি | ✅ |
| 109 | [Secrets Management (Vault, External Secrets)](month-06-observability-sre/day-109-secrets-management.md) | সিক্রেট ম্যানেজমেন্ট | ✅ |
| 110 | [Kubernetes Security & Policy (Kyverno/OPA)](month-06-observability-sre/day-110-k8s-security-policy.md) | Kubernetes সিকিউরিটি ও পলিসি | ✅ |
| **Week 23** | **SRE** | **SRE** | |
| 111 | [SRE Principles: SLI, SLO, SLA & Error Budgets](month-06-observability-sre/day-111-sre-slo-error-budgets.md) | SRE নীতিমালা | ✅ |
| 112 | [Incident Management & Postmortems](month-06-observability-sre/day-112-incident-management.md) | ইনসিডেন্ট ম্যানেজমেন্ট | ✅ |
| 113 | [Chaos Engineering](month-06-observability-sre/day-113-chaos-engineering.md) | কেওস ইঞ্জিনিয়ারিং | ✅ |
| 114 | [Load & Performance Testing (k6)](month-06-observability-sre/day-114-load-testing-k6.md) | লোড ও পারফরম্যান্স টেস্টিং | ✅ |
| 115 | [Backup, Disaster Recovery & High Availability](month-06-observability-sre/day-115-backup-dr-ha.md) | ব্যাকআপ, DR ও হাই অ্যাভেইলেবিলিটি | ✅ |
| **Week 24** | **Capstone & Career** | **ক্যাপস্টোন ও ক্যারিয়ার** | |
| 116 | [Platform Engineering & Internal Developer Platforms](month-06-observability-sre/day-116-platform-engineering.md) | প্ল্যাটফর্ম ইঞ্জিনিয়ারিং | ✅ |
| 117 | [MLOps & AI in DevOps](month-06-observability-sre/day-117-mlops-ai-devops.md) | MLOps ও DevOps-এ AI | ✅ |
| 118 | [🏆 Capstone Part 1: Design & Infrastructure](month-06-observability-sre/day-118-capstone-part1.md) | ক্যাপস্টোন পর্ব ১ | ✅ |
| 119 | [🏆 Capstone Part 2: Pipeline, Deploy & Observe](month-06-observability-sre/day-119-capstone-part2.md) | ক্যাপস্টোন পর্ব ২ | ✅ |
| 120 | [Career: Resume, Interviews & Certifications](month-06-observability-sre/day-120-career.md) | ক্যারিয়ার: রিজিউমি, ইন্টারভিউ ও সার্টিফিকেশন | ✅ |

---

## 🧰 Prerequisites | পূর্বশর্ত

**English:**
- A computer with 8 GB+ RAM (16 GB recommended for Kubernetes labs)
- Linux, macOS, or Windows with **WSL2** (Windows Subsystem for Linux)
- Free accounts: [GitHub](https://github.com), [Docker Hub](https://hub.docker.com), [AWS Free Tier](https://aws.amazon.com/free/) (needed from Month 4)
- Basic computer knowledge. No programming experience is needed.

**বাংলা:**
- ৮ GB+ RAM সহ একটি কম্পিউটার (Kubernetes ল্যাবের জন্য ১৬ GB ভালো)
- Linux, macOS, অথবা **WSL2** সহ Windows
- ফ্রি অ্যাকাউন্ট: GitHub, Docker Hub, AWS Free Tier (মাস ৪ থেকে লাগবে)
- সাধারণ কম্পিউটার জ্ঞান। প্রোগ্রামিং অভিজ্ঞতা লাগবে না।

> ⚠️ **Cloud cost warning | ক্লাউড খরচ সতর্কতা:** Always delete cloud resources after each lab. AWS can charge you if you leave things running.
> প্রতিটি ল্যাব শেষে ক্লাউড রিসোর্স মুছে ফেলুন। চালু রেখে দিলে AWS বিল করতে পারে।

---

## 📖 How to Use | কীভাবে ব্যবহার করবেন

1. **Read** the concept section (English, Bangla, or both). | ধারণা অংশটি পড়ুন।
2. **Study** the diagram. | ডায়াগ্রামটি ভালো করে বুঝুন।
3. **Do** the hands-on lab yourself and type the commands, don't copy-paste. | ল্যাবটি নিজে করুন — কপি-পেস্ট নয়, টাইপ করুন।
4. **Solve** the exercises before opening the solutions. | সমাধান দেখার আগে নিজে অনুশীলন করুন।
5. **Answer** the interview questions out loud. | ইন্টারভিউ প্রশ্নগুলোর উত্তর জোরে বলুন।
6. **Push** your lab work to your own GitHub repo. | নিজের GitHub রিপোতে ল্যাবের কাজ push করুন।

## 📁 Repository Structure | রিপোজিটরি কাঠামো

```text
devops_tutorial/
├── README.md                       # You are here | আপনি এখানে
├── GLOSSARY.md                     # DevOps terms EN ↔ BN | শব্দকোষ
├── topics/                         # Topic guides (deep dives) | টপিক গাইড
├── CONTRIBUTING.md
├── LICENSE
├── month-01-foundations/           # Day 001–020
├── month-02-web-python-docker/     # Day 021–040
├── month-03-cicd-ansible/          # Day 041–060
├── month-04-cloud-terraform/       # Day 061–080
├── month-05-kubernetes-gitops/     # Day 081–100
└── month-06-observability-sre/     # Day 101–120
```

---

## 📚 Extra Resources | অতিরিক্ত রিসোর্স

- [Glossary / শব্দকোষ](GLOSSARY.md): DevOps terms explained in both languages
- [Topic Guides / টপিক গাইড](topics/README.md): optional deep dives on single topics
- [roadmap.sh/devops](https://roadmap.sh/devops)

## 🤝 Contributing | অবদান

Found a mistake or want to improve a translation? Pull requests are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md).
কোনো ভুল পেয়েছেন বা অনুবাদ আরও ভালো করতে চান? Pull Request স্বাগতম!

## 📄 License | লাইসেন্স

[MIT](LICENSE): free to use, share and modify. | বিনামূল্যে ব্যবহার, শেয়ার ও পরিবর্তন করা যাবে।

---

⭐ **If this helps you, please give it a star!** | **উপকারী মনে হলে একটি স্টার দিন!** ⭐
