# Day 076: Terraform in CI/CD & Testing | দিন ৭৬: CI/CD-তে Terraform ও টেস্টিং

> 🟠 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 075](day-075-terraform-workspaces-environments.md) | [🏠 Home](../README.md) | [Day 077 ➡️](day-077-azure-gcp.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Build a Terraform pipeline: fmt → validate → lint → security scan → plan → approve → apply | Terraform পাইপলাইন
- Authenticate GitHub Actions to AWS with OIDC (no stored keys) | OIDC দিয়ে AWS-এ প্রমাণীকরণ
- Post the plan on pull requests | PR-এ প্ল্যান পোস্ট
- Write `terraform test` tests with mocked providers; detect drift on a schedule | `terraform test` ও ড্রিফট শনাক্তকরণ

---

## 🔄 1. The Infrastructure Pipeline | অবকাঠামো পাইপলাইন

```mermaid
flowchart LR
    subgraph PR["🔀 Pull request"]
        F["fmt -check"] --> V["validate"] --> TL["tflint"] --> SEC["trivy config<br/>(misconfig scan)"] --> T["terraform test"] --> P["plan (read-only role)<br/>💬 comment on PR"]
    end
    subgraph MAIN["✅ merge to main"]
        P2["plan -out=tfplan"] --> AP{"👤 environment approval<br/>(prod)"} --> A["apply tfplan<br/>(apply role)"]
    end
    subgraph CRON["⏰ nightly"]
        D["plan -detailed-exitcode<br/>exit 2 → 🚨 drift alert"]
    end
    PR --> MAIN
```

| Practice (EN) | অনুশীলন (বাংলা) |
|---------------|-----------------|
| **No human applies to prod from a laptop.** All changes go through PRs | ল্যাপটপ থেকে prod-এ apply নয় |
| Two roles: **plan** (read-only) for PRs, **apply** (write) only on `main` | দুটি রোল: plan ও apply |
| Apply the **saved plan** that was reviewed | রিভিউ করা প্ল্যানই apply |
| One state lock = one pipeline at a time (`concurrency`) | একসাথে একটি পাইপলাইন |
| Scan IaC for misconfigurations before they exist (shift left) | আগেই ভুল কনফিগ স্ক্যান |

---

## 🛠️ Hands-on Lab 1: OIDC Roles for GitHub Actions | হাতে-কলমে ১: OIDC রোল

**English:** On Day 045 you saw OIDC in theory. Now create it **with Terraform** in the `bootstrap` config. GitHub issues a short-lived token, AWS trusts it for **your repo only**, and there are no access keys anywhere.
**বাংলা:** Day 045-এ OIDC তত্ত্বে দেখেছেন; এখন `bootstrap`-এ **Terraform দিয়ে** তৈরি করুন — শুধু **আপনার রিপোর** জন্য বিশ্বস্ত, কোথাও অ্যাক্সেস কী নেই।

Push `~/notes-infra` to a GitHub repo `notes-infra` first, then add to `bootstrap/oidc.tf` | প্রথমে `notes-infra` রিপো GitHub-এ পুশ করুন:

```hcl
variable "github_repo" {
  description = "owner/repo, e.g. your-user/notes-infra"
  type        = string
}

resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

locals {
  oidc_sub_prefix = "repo:${var.github_repo}"
}

# ---- PLAN role: any branch / PR, read-only + state access ----
resource "aws_iam_role" "tf_plan" {
  name = "gha-terraform-plan"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = { "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com" }
        StringLike   = { "token.actions.githubusercontent.com:sub" = "${local.oidc_sub_prefix}:*" }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "tf_plan_ro" {
  role       = aws_iam_role.tf_plan.name
  policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}

# ---- APPLY role: ONLY main branch or approved environment ----
resource "aws_iam_role" "tf_apply" {
  name = "gha-terraform-apply"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Action    = "sts:AssumeRoleWithWebIdentity"
      Condition = {
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
          # Jobs that use `environment:` get sub = repo:OWNER/REPO:environment:NAME
          "token.actions.githubusercontent.com:sub" = "${local.oidc_sub_prefix}:environment:dev"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "tf_apply_admin" {
  role       = aws_iam_role.tf_apply.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess" # lab only! scope it down in real life
}

# Both roles need the state bucket (plan role writes the lock file) | স্টেট বাকেট অ্যাক্সেস
resource "aws_iam_role_policy" "state_access" {
  for_each = { plan = aws_iam_role.tf_plan.name, apply = aws_iam_role.tf_apply.name }
  name     = "tfstate-access"
  role     = each.value
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      { Effect = "Allow", Action = ["s3:ListBucket"], Resource = aws_s3_bucket.state.arn },
      { Effect = "Allow", Action = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"], Resource = "${aws_s3_bucket.state.arn}/notes/*" }
    ]
  })
}

output "plan_role_arn" {
  value = aws_iam_role.tf_plan.arn
}

output "apply_role_arn" {
  value = aws_iam_role.tf_apply.arn
}
```

```bash
cd ~/notes-infra/bootstrap
terraform apply -var github_repo=your-user/notes-infra
```

> ⚠️ The plan role can read everything (`ReadOnlyAccess`), including some sensitive data such as S3 objects. For real projects, scope it down and require PRs from forks to be approved before workflows run.
> plan রোল সব পড়তে পারে — বাস্তবে সীমিত করুন।

> 💡 `AdministratorAccess` on the apply role is the lab shortcut. In production, grant only the services your stack manages, and use a **separate account** for prod (Day 075/079).
> বাস্তবে apply রোলকে শুধু প্রয়োজনীয় অধিকার দিন।

In GitHub: **Settings → Environments → `dev`** (add required reviewers for `prod` later). Then add repository **variables** `AWS_PLAN_ROLE`, `AWS_APPLY_ROLE` and `TF_STATE_BUCKET`.
GitHub-এ `dev` environment ও ভেরিয়েবল যোগ করুন।

## 🛠️ Hands-on Lab 2: The Workflow | হাতে-কলমে ২: ওয়ার্কফ্লো

`.github/workflows/terraform.yml`
```yaml
name: Terraform

on:
  pull_request:
    paths: ["envs/**", "modules/**", ".github/workflows/terraform.yml"]
  push:
    branches: [main]
    paths: ["envs/**", "modules/**"]
  schedule:
    - cron: "0 2 * * *"            # nightly drift check (UTC) | রাতের ড্রিফট চেক
  workflow_dispatch:

permissions:
  contents: read

env:
  TF_IN_AUTOMATION: "true"
  AWS_REGION: ap-south-1
  WORKDIR: envs/dev

concurrency:
  group: terraform-dev
  cancel-in-progress: false         # never kill an apply halfway | apply মাঝপথে থামাবেন না

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: "~1.13" }
      - run: terraform fmt -check -recursive
      - name: Validate modules + env
        run: |
          for d in modules/* envs/dev; do
            (cd "$d" && terraform init -backend=false -input=false >/dev/null && terraform validate)
          done
      - uses: terraform-linters/setup-tflint@v4
      - run: tflint --recursive
      - name: Misconfiguration scan (Trivy)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: config
          scan-ref: .
          severity: HIGH,CRITICAL
          exit-code: "1"
      - name: terraform test (modules, mocked)
        run: cd modules/network && terraform init -backend=false >/dev/null && terraform test

  plan:
    needs: checks
    if: github.event_name == 'pull_request' || github.event_name == 'schedule'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write                # OIDC
      pull-requests: write           # comment
      issues: write                  # drift issue
    defaults:
      run:
        working-directory: ${{ env.WORKDIR }}
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "~1.13"
          terraform_wrapper: false
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_PLAN_ROLE }}
          aws-region: ${{ env.AWS_REGION }}
      - run: terraform init -input=false -backend-config="bucket=${{ vars.TF_STATE_BUCKET }}"
      - id: plan
        run: |
          set +e
          terraform plan -input=false -no-color -lock=false -detailed-exitcode -out=tfplan > plan.txt 2>&1
          code=$?
          echo "exitcode=$code" >> "$GITHUB_OUTPUT"
          cat plan.txt
          [ $code -eq 1 ] && exit 1 || exit 0     # 0 = no changes, 2 = changes
      - name: Comment plan on PR | PR-এ প্ল্যান মন্তব্য
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            let plan = fs.readFileSync('${{ env.WORKDIR }}/plan.txt', 'utf8');
            if (plan.length > 60000) plan = plan.slice(-60000);   // GitHub comment limit
            const summary = (plan.match(/Plan: .*|No changes\..*/) || ['(see logs)'])[0];
            await github.rest.issues.createComment({
              ...context.repo, issue_number: context.issue.number,
              body: `### 🏗️ Terraform plan: \`${{ env.WORKDIR }}\`\n**${summary}**\n<details><summary>Show plan</summary>\n\n\`\`\`hcl\n${plan}\n\`\`\`\n</details>`
            });
      - name: Drift alert | ড্রিফট সতর্কতা
        if: github.event_name == 'schedule' && steps.plan.outputs.exitcode == '2'
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.create({ ...context.repo,
              title: `🚨 Terraform drift detected in ${{ env.WORKDIR }}`,
              body: `Nightly plan found changes. Run: ${context.serverUrl}/${context.repo.owner}/${context.repo.repo}/actions/runs/${context.runId}` });

  apply:
    needs: checks
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: dev                  # → OIDC sub = repo:…:environment:dev (matches apply role)
    permissions:
      contents: read
      id-token: write
    defaults:
      run:
        working-directory: ${{ env.WORKDIR }}
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: "~1.13" }
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_APPLY_ROLE }}
          aws-region: ${{ env.AWS_REGION }}
      - run: terraform init -input=false -backend-config="bucket=${{ vars.TF_STATE_BUCKET }}"
      - run: terraform plan -input=false -out=tfplan
      - run: terraform apply -input=false tfplan
```

> 📌 **Notes | নোট:**
> - `-lock=false` on PR plans lets read-only plans run in parallel with an apply. The trade-off is a possibly stale plan, which is acceptable for review. | PR প্ল্যানে লক নয়
> - Remove the `bucket = ...` line from `backend.hcl` usage in CI; it's passed with `-backend-config`. | CI-তে bucket আলাদা করে দেওয়া হয়
> - For prod, add a second job/env (`envs/prod`, `environment: prod` with required reviewers, a prod apply role trusting `environment:prod`). | prod-এর জন্য আলাদা জব

## 🧪 2. Testing Terraform | Terraform টেস্টিং

| Level | Tool | Catches (EN) | ধরে (বাংলা) |
|-------|------|--------------|-------------|
| Static | `fmt`, `validate`, **tflint** | Syntax, typos, invalid instance types, deprecated args | সিনট্যাক্স, টাইপো |
| Security/policy | **Trivy** / Checkov / OPA (conftest), Sentinel | Public buckets, open SGs, unencrypted disks | নিরাপত্তা ভুল |
| Unit-ish | **`terraform test`** with `command = plan` + **mock providers** | Logic: counts, CIDRs, names, conditionals | লজিক |
| Integration | `terraform test` with `command = apply` (real cloud) / Terratest (Go) | Real behavior; costs time & money | বাস্তব আচরণ |
| Cost | **Infracost** | "This PR adds $85/month" | খরচ |

### `terraform test` with a mocked AWS provider | মক প্রোভাইডারসহ টেস্ট

`modules/network/tests/network.tftest.hcl`
```hcl
mock_provider "aws" {
  mock_data "aws_availability_zones" {
    defaults = {
      names = ["ap-south-1a", "ap-south-1b", "ap-south-1c"]
    }
  }
}

variables {
  name = "test"
  cidr = "10.9.0.0/16"
}

run "two_azs_by_default" {
  command = plan

  assert {
    condition     = length(aws_subnet.public) == 2 && length(aws_subnet.private) == 2
    error_message = "Expected 2 public and 2 private subnets."
  }

  assert {
    condition     = aws_subnet.public["ap-south-1a"].cidr_block == "10.9.1.0/24"
    error_message = "Public subnet CIDR math is wrong."
  }

  assert {
    condition     = length(aws_nat_gateway.this) == 0
    error_message = "NAT must be off by default (cost)."
  }
}

run "nat_when_enabled" {
  command = plan
  variables {
    enable_nat = true
    az_count   = 3
  }

  assert {
    condition     = length(aws_nat_gateway.this) == 1 && length(aws_subnet.private) == 3
    error_message = "Expected one NAT and 3 private subnets."
  }
}

run "rejects_one_az" {
  command = plan
  variables {
    az_count = 1
  }
  expect_failures = [var.az_count] # validation must fail ✅
}
```

```bash
cd ~/notes-infra/modules/network
terraform init -backend=false && terraform test
# tests/network.tftest.hcl... in progress
#   run "two_azs_by_default"... pass
#   run "nat_when_enabled"... pass
#   run "rejects_one_az"... pass
# Success! 3 passed, 0 failed.  (no AWS credentials needed 🎉)
```

### tflint & Trivy locally | লোকালি চালান

```bash
curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash
cat > ~/notes-infra/.tflint.hcl <<'EOF'
plugin "aws" {
  enabled = true
  version = "0.38.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}
EOF
cd ~/notes-infra && tflint --init && tflint --recursive
docker run --rm -v "$PWD:/src" aquasec/trivy config /src --severity HIGH,CRITICAL
# e.g. AVD-AWS-0107: Security group rule allows ingress from public internet (0.0.0.0/0) ← expected for an ALB
```

**English:** Accept a finding **deliberately** with an inline ignore and a reason, e.g. `#trivy:ignore:AVD-AWS-0107 public ALB by design`.
**বাংলা:** কোনো ফাইন্ডিং জেনেশুনে মেনে নিলে কারণসহ ইনলাইন ignore দিন।

---

## ✅ Exercises | অনুশীলন

1. Add an `envs/staging` job that runs **after** dev applies successfully, with required reviewers. | dev-এর পরে staging জব।
2. Add **Infracost** to PRs (`infracost/actions/setup`) and see the monthly cost diff of enabling NAT. | Infracost যোগ করুন।
3. Write a test for `modules/web` asserting the security group only opens port 80. | web মডিউলের টেস্ট।
4. Make the apply role least-privilege: which services does `envs/dev` actually need? | apply রোল সীমিত করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Describe a safe CI/CD pipeline for Terraform. | নিরাপদ Terraform পাইপলাইন বর্ণনা করুন।
2. Why separate plan and apply roles? | কেন আলাদা রোল?
3. How do you detect drift automatically? | স্বয়ংক্রিয়ভাবে ড্রিফট শনাক্ত?
4. How do you test Terraform code? | Terraform কোড কীভাবে টেস্ট করবেন?
5. How does GitHub OIDC restrict which branch/environment can assume a role? | OIDC কীভাবে ব্রাঞ্চ সীমিত করে?

## 📚 Resources | রিসোর্স

- [Terraform tests](https://developer.hashicorp.com/terraform/language/tests)
- [Mock providers](https://developer.hashicorp.com/terraform/language/tests/mocking)
- [GitHub OIDC with AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [tflint](https://github.com/terraform-linters/tflint) · [Trivy IaC](https://trivy.dev/latest/docs/scanner/misconfiguration/) · [Infracost](https://www.infracost.io/)

---

[⬅️ Day 075](day-075-terraform-workspaces-environments.md) | [🏠 Home](../README.md) | [Day 077 ➡️](day-077-azure-gcp.md)
