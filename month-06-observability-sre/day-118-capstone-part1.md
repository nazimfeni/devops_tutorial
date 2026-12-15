# Day 118: 🏆 Capstone Part 1: Design & Infrastructure | দিন ১১৮: ক্যাপস্টোন পর্ব ১

> 🔴 **Level:** Advanced | **Time:** ~6-8 hours (spread over a few days is fine) | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৬-৮ ঘণ্টা

[⬅️ Day 117](day-117-mlops-ai-devops.md) | [🏠 Home](../README.md) | [Day 119 ➡️](day-119-capstone-part2.md)

---

## 🎯 Capstone Goal | ক্যাপস্টোনের লক্ষ্য

**English:** Prove you can take a service from **design to production-grade operation**, end to end, on your own. Over two parts you'll ship **notes** as if it were a real product: designed and documented, built on reproducible infrastructure, delivered by a secure pipeline, deployed via GitOps, observable, with SLOs, and drilled for failure. This is your **portfolio centerpiece**.
**বাংলা:** প্রমাণ করুন যে আপনি একা একটি সার্ভিসকে **ডিজাইন থেকে প্রোডাকশন-মানের অপারেশন** পর্যন্ত নিতে পারেন। দুই পর্বে notes-কে আসল পণ্যের মতো চালু করবেন — ডিজাইন, পুনরুৎপাদনযোগ্য অবকাঠামো, নিরাপদ পাইপলাইন, GitOps, পর্যবেক্ষণযোগ্যতা, SLO ও ব্যর্থতার মহড়া। এটাই আপনার **পোর্টফোলিওর কেন্দ্রবিন্দু**।

| Part | Focus | Output |
|------|-------|--------|
| **118 (today)** | Design docs, ADRs, threat model, SLOs, cost; **infrastructure** & platform bootstrap | Design doc, `notes-infra/envs/capstone`, a running cluster with platform components |
| **119** | Pipeline, deployment, observability, security gates, failure drills, demo | Live system, test evidence, demo video, polished READMEs |

## 🛤️ Choose a Track | ট্র্যাক বাছাই

| | 🅰️ **Cloud track** (recommended if budget allows) | 🅱️ **Local track** ($0) |
|--|---------------------------------------------------|--------------------------|
| Cluster | EKS via Terraform (Day 097) | kind (3 nodes) |
| Database | **Amazon RDS** PostgreSQL, password managed in **Secrets Manager**, synced by **ESO** | CloudNativePG (2 instances) or the StatefulSet + off-cluster backups |
| Ingress | Traefik (Service type LoadBalancer) or AWS Load Balancer Controller | Traefik NodePort |
| DNS/TLS | Optional Route 53 domain + cert-manager (Let's Encrypt) | `*.localtest.me` + self-signed |
| Cost | ~US$0.35-0.45/h while running → **destroy every evening** (`terraform destroy` script) | Free |
| বাংলা | বাস্তবসম্মত, খরচ আছে | বিনামূল্যে |

> 💸 **Cloud track rule | নিয়ম:** set an **AWS Budget alert** (Day 078) at $20 before you start, and add `make down` to your routine. A forgotten EKS + NAT + RDS stack costs ~$250/month.
> শুরুর আগে $২০ বাজেট অ্যালার্ট; প্রতিদিন destroy।

---

## 🛠️ Part 1: Design Before Building | পর্ব ১: নির্মাণের আগে ডিজাইন

### 1.1 Design document | ডিজাইন ডকুমেন্ট

Create `notes-gitops/docs/design.md` (or a separate `notes-platform-docs` repo) with these sections | এই অংশগুলো লিখুন:

```markdown
# Notes Platform: Design Document
Status: Draft · Author: … · Reviewers: (ask a friend/mentor!) · Last updated: …

## 1. Context & problem
What notes is, who uses it, why it must be reliable.
## 2. Goals / Non-goals
Goals: 99.9% availability, p95 < 300 ms, deploy many times/day safely, RPO ≤ 1 h, RTO ≤ 1 h, < $X/month.
Non-goals: multi-region, user accounts (v2).
## 3. Architecture
C4 context + container diagrams (Mermaid), request flow, data flow, trust boundaries.
## 4. Environments & promotion
dev → prod; what triggers what; who approves.
## 5. Delivery pipeline
CI stages, security gates, artifact signing, GitOps handoff.
## 6. Observability & SLOs
SLIs/SLOs, alerting policy, dashboards, on-call.
## 7. Security
Threat model summary (STRIDE), controls by layer, secrets strategy.
## 8. Reliability & DR
HA design, backup strategy, RPO/RTO, DR runbook link.
## 9. Cost
Monthly estimate per component (Infracost / AWS calculator), cost controls.
## 10. Alternatives considered & ADR links
## 11. Risks & open questions
```

### 1.2 Architecture diagrams (C4) | আর্কিটেকচার ডায়াগ্রাম

```mermaid
flowchart TB
    subgraph CTX["C4 Level 1: Context"]
        USER["👤 User"] --> NOTES["📝 Notes platform"]
        DEVS["👩‍💻 Developers"] --> GH["GitHub (code, CI, GHCR)"]
        GH --> NOTES
        NOTES --> AWS["☁️ AWS (EKS, RDS, S3, Secrets Manager)"]
        ONCALL["📟 On-call"] <-- alerts --- NOTES
    end
```

```mermaid
flowchart LR
    subgraph AWS["AWS ap-south-1 · VPC 10.20.0.0/16 · 2-3 AZs"]
        LB["NLB/CLB"] --> TR["Traefik ×2"]
        subgraph EKS["EKS cluster"]
            TR --> WEB["web ×3"] --> API["api ×3-12 (HPA)"]
            API --> REDIS[("Redis")]
            ESO["External Secrets"] --> SEC["Secret notes-db"]
            ARGO["Argo CD"]
            MON["Prometheus · Grafana · Loki · Tempo · Alertmanager"]
            KY["Kyverno"]
        end
        API --> RDS[("RDS PostgreSQL<br/>(Multi-AZ in prod)")]
        SM["Secrets Manager<br/>(RDS-managed password)"] --> ESO
        BK["S3 backups (versioned)"]
    end
    GIT["notes-gitops"] --> ARGO
    GHCR["GHCR (signed images)"] --> EKS
```

### 1.3 Architecture Decision Records (ADRs) | ADR

**English:** An ADR captures **one decision**, its context and its consequences, so future you (and interviewers!) understand *why*. Write at least **5**. Each is short and immutable; if a decision changes, write a new ADR that supersedes the old one.
**বাংলা:** ADR একটি সিদ্ধান্ত, তার প্রেক্ষাপট ও পরিণাম লিখে রাখে — যাতে "কেন" বোঝা যায়। কমপক্ষে **৫টি** লিখুন।

`docs/adr/0003-rds-instead-of-in-cluster-postgres.md`
```markdown
# ADR 0003: Use Amazon RDS instead of in-cluster Postgres (cloud track)
Status: Accepted · Date: 2026-12-xx

## Context
The StatefulSet Postgres (Day 091) is a single pod on one EBS volume in one AZ. HA, PITR,
patching and backups would be on us. The team is one person.
## Decision
Use RDS PostgreSQL 16 with automated backups (7 days, PITR), password managed by RDS in Secrets
Manager, synced into Kubernetes by External Secrets Operator using Pod Identity.
## Consequences
+ Managed backups/PITR, patching, Multi-AZ option, no DB on-call toil.
− Costs ~$15/month (db.t4g.micro); vendor lock-in; local dev differs from prod (mitigated by
  running Postgres 16 in dev too).
## Alternatives considered
CloudNativePG (great, but more to operate); StatefulSet (no HA).
```

Other ADR ideas | অন্যান্য ADR: *0001 GitOps with Argo CD (vs push CD)* · *0002 Kustomize for apps, Helm for third-party* · *0004 Keyless signing + Kyverno verification* · *0005 Loki instead of OpenSearch* · *0006 SLO on edge metrics*.

### 1.4 Threat model, SLOs, cost | থ্রেট মডেল, SLO, খরচ

- Reuse and update the **STRIDE** table from Day 106 for the cloud design (new elements: RDS, Secrets Manager, IAM roles, public LB). | STRIDE হালনাগাদ
- Copy `docs/slo.md` from Day 111; decide the **error budget policy** you'd actually follow. | SLO
- Estimate cost | খরচের হিসাব:

| Item (cloud track) | Approx. $/hour | Approx. $/month if 24/7 |
|--------------------|----------------|--------------------------|
| EKS control plane | 0.10 | 73 |
| 2 × t3.medium nodes | ~0.09 | ~65 |
| NAT gateway (1) + data | ~0.06 | ~45 |
| RDS db.t4g.micro (single-AZ) + 20 GB | ~0.02 | ~15 |
| Load balancer | ~0.025 | ~18 |
| **Total** | **~0.30-0.40** | **~$215+** |

> Verify current prices with the AWS Pricing Calculator or `infracost breakdown` (Day 078); they vary by region and change over time.
> বর্তমান দাম AWS ক্যালকুলেটর বা Infracost দিয়ে যাচাই করুন।

---

## 🛠️ Part 2: Infrastructure (Cloud Track) | পর্ব ২: অবকাঠামো (ক্লাউড)

**English:** Start from Day 097's `envs/eks` and copy it to `envs/capstone`. Add RDS and the IAM pieces for External Secrets.
**বাংলা:** Day 097-এর `envs/eks` কপি করে `envs/capstone` বানান; RDS ও ESO-র IAM যোগ করুন।

```bash
cp -r ~/notes-infra/envs/eks ~/notes-infra/envs/capstone && cd ~/notes-infra/envs/capstone
sed -i 's#key          = "eks/terraform.tfstate"#key          = "capstone/terraform.tfstate"#' versions.tf
sed -i 's/default = "notes-eks"/default = "notes-capstone"/' variables.tf
rm -rf .terraform terraform.tfstate* tfplan
```

`rds.tf`
```hcl
resource "aws_db_subnet_group" "notes" {
  name       = var.name
  subnet_ids = module.vpc.private_subnets
}

resource "aws_security_group" "db" {
  name   = "${var.name}-db"
  vpc_id = module.vpc.vpc_id

  ingress {
    description     = "Postgres from EKS nodes/pods"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [module.eks.node_security_group_id]   # VPC CNI: pods use the node SG
  }
}

resource "aws_db_instance" "notes" {
  identifier              = var.name
  engine                  = "postgres"
  engine_version          = "16"
  instance_class          = "db.t4g.micro"
  allocated_storage       = 20
  storage_type            = "gp3"
  storage_encrypted       = true
  db_name                 = "notes"
  username                = "notes"
  manage_master_user_password = true          # RDS generates & rotates it in Secrets Manager 🔐
  db_subnet_group_name    = aws_db_subnet_group.notes.name
  vpc_security_group_ids  = [aws_security_group.db.id]
  backup_retention_period = 7                 # automated backups + PITR
  multi_az                = false             # true for real prod (ADR!)
  deletion_protection     = false             # lab: allow destroy
  skip_final_snapshot     = true              # lab only
  apply_immediately       = true
}

output "db_endpoint"   { value = aws_db_instance.notes.address }
output "db_secret_arn" { value = aws_db_instance.notes.master_user_secret[0].secret_arn }
```

`eso-pod-identity.tf`: let External Secrets read **only** that secret | শুধু ওই সিক্রেট পড়ার অনুমতি:
```hcl
resource "aws_iam_role" "eso" {
  name               = "${var.name}-external-secrets"
  assume_role_policy = data.aws_iam_policy_document.pod_identity_trust.json   # from Day 097
}

resource "aws_iam_role_policy" "eso" {
  role = aws_iam_role.eso.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"]
      Resource = aws_db_instance.notes.master_user_secret[0].secret_arn
    }]
  })
}

resource "aws_eks_pod_identity_association" "eso" {
  cluster_name    = module.eks.cluster_name
  namespace       = "external-secrets"
  service_account = "external-secrets"          # the chart's default SA name
  role_arn        = aws_iam_role.eso.arn
}
```

Enable NetworkPolicy enforcement on EKS: in `eks.tf` change the vpc-cni addon | EKS-এ NetworkPolicy চালু:
```hcl
    vpc-cni = {
      before_compute       = true
      configuration_values = jsonencode({ enableNetworkPolicy = "true" })   # otherwise policies are ignored!
    }
```

`Makefile` (in `envs/capstone`): make daily up/down painless | প্রতিদিন up/down সহজ:
```makefile
up:
	terraform init -input=false && terraform apply -auto-approve
	$$(terraform output -raw configure_kubectl)
down:
	-kubectl delete svc -A -l app.kubernetes.io/name=traefik --wait=true   # remove the AWS LB first (Day 097)
	-kubectl delete pvc -A --all --wait=false
	terraform destroy -auto-approve
```

```bash
make up            # ~20 min (EKS + RDS)
terraform output db_endpoint db_secret_arn
```

## 🛠️ Part 3: Platform Bootstrap | পর্ব ৩: প্ল্যাটফর্ম বুটস্ট্র্যাপ

**English:** Install the platform with **as few manual steps as possible**. Ideally a single `bootstrap.sh` installs Argo CD and applies the root app, and Argo CD installs everything else from `notes-gitops/platform/*` (Day 098 exercise 2, Day 100 stretch 1).
**বাংলা:** যত কম হাতের কাজে সম্ভব প্ল্যাটফর্ম ইনস্টল করুন — আদর্শভাবে একটি `bootstrap.sh` Argo CD ও root app প্রয়োগ করে, বাকি সব Argo CD ইনস্টল করে।

| Platform component | Source | Track |
|--------------------|--------|-------|
| Argo CD | Helm (bootstrap script) | both |
| Traefik | Argo CD Application → Helm chart | both |
| Sealed Secrets **or** External Secrets | Argo CD → Helm chart | 🅰️ ESO / 🅱️ either |
| kube-prometheus-stack, Loki, Alloy, Tempo, OTel Collector | Argo CD → Helm charts with values from Git (multi-source apps) | both |
| Kyverno + policies | Argo CD | both |
| metrics-server | Argo CD (EKS: add-on or chart) | both |
| gp3 StorageClass | `platform/storage` | 🅰️ |

Example of a **multi-source** platform app (chart from its repo, values from your Git) | মাল্টি-সোর্স অ্যাপ:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: platform-kps, namespace: argocd }
spec:
  project: default
  sources:
    - repoURL: https://prometheus-community.github.io/helm-charts
      chart: kube-prometheus-stack
      targetRevision: "<pinned chart version>"        # from `helm search repo … --versions`
      helm:
        valueFiles: [$values/platform/values/kps-values.yaml]
    - repoURL: https://github.com/your-github-user/notes-gitops.git
      targetRevision: main
      ref: values
  destination: { server: https://kubernetes.default.svc, namespace: monitoring }
  syncPolicy:
    automated: { prune: true, selfHeal: true }
    syncOptions: [CreateNamespace=true, ServerSideApply=true]   # big CRDs need server-side apply
```

### The app overlay for RDS (cloud track) | RDS-এর জন্য overlay

`apps/notes/overlays/aws/kustomization.yaml` (based on prod) | prod-এর ওপর ভিত্তি করে:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../prod
  - externalsecret.yaml
  - db-externalname.yaml
patches:
  - patch: |-                                # no in-cluster Postgres | ক্লাস্টারে Postgres নয়
      $patch: delete
      apiVersion: apps/v1
      kind: StatefulSet
      metadata: { name: db }
  - patch: |-                                # replaced by ExternalName below
      $patch: delete
      apiVersion: v1
      kind: Service
      metadata: { name: db }
  - patch: |-                                # secret now comes from ESO
      $patch: delete
      apiVersion: bitnami.com/v1alpha1
      kind: SealedSecret
      metadata: { name: notes-db }
```

`db-externalname.yaml`: the app keeps using host `db` | অ্যাপ `db` হোস্টই ব্যবহার করে:
```yaml
apiVersion: v1
kind: Service
metadata: { name: db }
spec:
  type: ExternalName
  externalName: notes-capstone.xxxxxxxx.ap-south-1.rds.amazonaws.com   # terraform output db_endpoint
```

`externalsecret.yaml`
```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata: { name: aws }
spec:
  provider:
    aws: { service: SecretsManager, region: ap-south-1 }    # credentials via Pod Identity
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata: { name: notes-db }
spec:
  refreshInterval: 1h
  secretStoreRef: { kind: ClusterSecretStore, name: aws }
  target:
    name: notes-db
    template:
      data:
        POSTGRES_USER: "{{ .username }}"
        POSTGRES_PASSWORD: "{{ .password }}"
        POSTGRES_DB: notes
        DATABASE_URL: "postgresql://{{ .username }}:{{ .password | urlquery }}@db:5432/notes?sslmode=require"
  dataFrom:
    - extract:
        key: "<terraform output db_secret_arn>"
```

> ⚠️ **NetworkPolicies & RDS | সতর্কতা:** the api's egress rule allows pods labelled `app: db`, but RDS isn't a pod. Add an `ipBlock` egress rule for the VPC CIDR (`10.20.0.0/16`) on port 5432 in the aws overlay. The `db-clients` and backup policies need the same.
> RDS পড নয় — VPC CIDR-এর জন্য `ipBlock` egress যোগ করুন।

---

## ✅ Part 1 Checklist | পর্ব ১ চেকলিস্ট

- [ ] `docs/design.md` complete, with C4 diagrams, SLOs, threat model and cost | ডিজাইন ডক
- [ ] ≥ 5 ADRs in `docs/adr/` | ≥৫টি ADR
- [ ] Infrastructure in Terraform, plan reviewed in a PR with CI (Day 076) | Terraform ও CI
- [ ] Budget alert set (cloud), `make up` / `make down` work | বাজেট অ্যালার্ট
- [ ] Argo CD running; **all** platform components managed from `notes-gitops` | সব প্ল্যাটফর্ম GitOps-এ
- [ ] `apps/notes/overlays/aws` (or local) renders cleanly (`kubectl kustomize` + `kubeconform` + `kyverno apply`) | overlay যাচাই
- [ ] The notes app runs and `/health` reports the DB **up** | অ্যাপ চলছে

## 🧠 Self-check Questions | আত্ম-যাচাই প্রশ্ন

1. Which of your ADRs would you most expect to revisit in a year, and why? | কোন ADR পরে বদলাতে পারে?
2. What's the single point of failure left in your design? | একক ব্যর্থতার বিন্দু কোথায়?
3. If your monthly budget were cut in half, what would you change first? | বাজেট অর্ধেক হলে?

## 📚 Resources | রিসোর্স

- [C4 model](https://c4model.com/) · [ADR templates](https://adr.github.io/)
- [Google design docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/)
- [Argo CD multiple sources](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/)
- [Amazon RDS & Secrets Manager integration](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)

---

[⬅️ Day 117](day-117-mlops-ai-devops.md) | [🏠 Home](../README.md) | [Day 119 ➡️](day-119-capstone-part2.md)
