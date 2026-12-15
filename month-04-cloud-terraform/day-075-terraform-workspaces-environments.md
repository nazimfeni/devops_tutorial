# Day 075: Workspaces & Multiple Environments | দিন ৭৫: ওয়ার্কস্পেস ও একাধিক এনভায়রনমেন্ট

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 074](day-074-terraform-modules.md) | [🏠 Home](../README.md) | [Day 076 ➡️](day-076-terraform-cicd-testing.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Compare ways to manage dev/staging/prod with Terraform | dev/staging/prod পরিচালনার উপায় তুলনা
- Use CLI workspaces and know their limits | CLI ওয়ার্কস্পেস ও তার সীমাবদ্ধতা
- Build the **directory-per-environment** layout with shared modules | ডিরেক্টরি-প্রতি-এনভায়রনমেন্ট কাঠামো
- Isolate blast radius (state, accounts, permissions) | ক্ষতির পরিধি আলাদা করা

---

## 🌍 1. The Goal | লক্ষ্য

**English:** Dev, staging and prod should be **built from the same code** (so staging really predicts prod) but with **different sizes and settings**, and with **separate state** so a mistake in dev can never touch prod.
**বাংলা:** dev, staging ও prod **একই কোড** থেকে তৈরি হবে (যাতে staging সত্যিই prod-এর পূর্বাভাস দেয়), কিন্তু **ভিন্ন আকার ও সেটিং** এবং **আলাদা স্টেট** সহ — যাতে dev-এর ভুল কখনো prod স্পর্শ না করে।

| Setting | dev | staging | prod |
|---------|-----|---------|------|
| AZs | 2 | 2 | 3 |
| Instance type | `t3.micro` | `t3.small` | `t3.medium` |
| Instances | 1 | 2 | 3+ (ASG) |
| NAT gateways | 0 | 1 | 1 per AZ |
| RDS | single-AZ micro | single-AZ small | **Multi-AZ**, deletion protection |
| CIDR | `10.0.0.0/16` | `10.1.0.0/16` | `10.2.0.0/16` |

## ⚖️ 2. Three Approaches | তিনটি পদ্ধতি

### A. CLI Workspaces | CLI ওয়ার্কস্পেস

```mermaid
flowchart LR
    CODE["📁 one directory"] --> W1["workspace: dev → state env:/dev/…"]
    CODE --> W2["workspace: prod → state env:/prod/…"]
```

**English:** One directory, several named states. `terraform.workspace` tells the code which one is active.
**বাংলা:** একটি ডিরেক্টরি, কয়েকটি নামযুক্ত স্টেট; `terraform.workspace` বলে কোনটি সক্রিয়।

```hcl
locals {
  settings = {
    dev  = { instance_type = "t3.micro", count = 1 }
    prod = { instance_type = "t3.medium", count = 3 }
  }
  env = local.settings[terraform.workspace]
}
```

| ✅ Pros | ❌ Cons |
|---------|---------|
| Quick, no code duplication | **Invisible**: it's easy to `apply` in the wrong workspace 😱 |
| Good for short-lived copies (feature branches, tests) | Same backend & credentials for all envs (no strong isolation) |
| | Envs can't differ structurally (prod-only resources get messy) |

### B. Directory per environment ⭐ | ডিরেক্টরি-প্রতি-এনভায়রনমেন্ট

```mermaid
flowchart TB
    MOD["📦 modules/<br/>network · web · database"]
    subgraph ENVS["envs/"]
        D["📁 dev/<br/>backend key notes/dev<br/>dev.tfvars"]
        S["📁 staging/<br/>backend key notes/staging"]
        P["📁 prod/<br/>backend key notes/prod<br/>(prod account / role)"]
    end
    MOD --> D & S & P
```

| ✅ Pros | ❌ Cons |
|---------|---------|
| **Explicit**: `cd envs/prod` is a conscious act | Some duplication (small root modules) |
| Separate backends/accounts/credentials per env | Must remember to update each env |
| Envs can differ (prod-only WAF, alarms) | |
| Promote changes env by env (module versions) | |

### C. Tools on top: Terragrunt / HCP Terraform / Spacelift | উপরের টুল

**English:** **Terragrunt** removes the duplication of approach B (DRY backends and inputs, dependencies between stacks). **HCP Terraform** (formerly Terraform Cloud), Spacelift, env0 and Atlantis add remote runs, policies, approvals and UIs. Learn plain B first.
**বাংলা:** **Terragrunt** পদ্ধতি B-র পুনরাবৃত্তি কমায়; HCP Terraform, Spacelift, Atlantis রিমোট রান ও অনুমোদন যোগ করে। আগে সাধারণ B শিখুন।

> 🏢 **Best practice at scale | বড় পরিসরে সেরা চর্চা:** a **separate AWS account per environment** (AWS Organizations, Day 079). Then even a leaked dev credential can't touch prod.
> প্রতিটি এনভায়রনমেন্টের জন্য **আলাদা AWS অ্যাকাউন্ট**।

---

## 🛠️ Hands-on Lab 1: Workspaces (quick demo) | হাতে-কলমে ১: ওয়ার্কস্পেস

```bash
mkdir -p ~/notes-infra/ws-demo && cd ~/notes-infra/ws-demo
export AWS_PROFILE=course
cat > main.tf <<'EOF'
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

locals {
  sizes = { default = 1, dev = 1, prod = 3 }
}

resource "aws_ssm_parameter" "demo" {
  count = local.sizes[terraform.workspace]
  name  = "/ws-demo/${terraform.workspace}/item-${count.index}"
  type  = "String"
  value = "workspace=${terraform.workspace}"
}
EOF
terraform init
terraform workspace new dev  && terraform apply -auto-approve     # 1 param
terraform workspace new prod && terraform apply -auto-approve     # 3 params
terraform workspace list                                          # * prod
ls terraform.tfstate.d/                                           # dev/ prod/  (local state per workspace)
aws ssm get-parameters-by-path --path /ws-demo --recursive --query 'Parameters[].Name'

# Clean both | দুটোই মুছুন
terraform destroy -auto-approve && terraform workspace select dev && terraform destroy -auto-approve
```

> 😱 Notice the prompt never told you which workspace you were in. Add `$(terraform workspace show)` to your shell prompt if you use workspaces.
> কোন ওয়ার্কস্পেসে আছেন তা প্রম্পট বলেনি — সতর্ক থাকুন!

## 🛠️ Hands-on Lab 2: Directory per Environment | হাতে-কলমে ২: ডিরেক্টরি-প্রতি-এনভায়রনমেন্ট

```bash
cd ~/notes-infra/envs
# remove the moved blocks from dev/main.tf now that Day 074's refactor is done | moved ব্লক মুছুন
sed -i '/^# ---- Refactor safely/,$d' dev/main.tf
cp -r dev staging
```

### Make the environments differ only through inputs | শুধু ইনপুটে পার্থক্য

`envs/dev/terraform.tfvars`
```hcl
env            = "dev"
vpc_cidr       = "10.0.0.0/16"
instance_count = 1
message        = "DEV environment 🧪"
```

`envs/staging/terraform.tfvars`
```hcl
env            = "staging"
vpc_cidr       = "10.1.0.0/16"
instance_count = 2
message        = "STAGING environment 🎭"
```

`envs/staging/backend.tf`: **different state key** | **ভিন্ন স্টেট কী**
```hcl
terraform {
  backend "s3" {
    key          = "notes/staging/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Expose env-specific knobs as variables in the root module, e.g. `enable_nat`, `az_count`, `instance_type`, and pass them through to the modules. | পরিবেশভেদে ভিন্ন মানগুলো ভেরিয়েবল হিসেবে দিন।

```bash
cd ~/notes-infra/envs/staging
rm -rf .terraform .terraform.lock.hcl          # copied from dev; re-init for the new key | নতুন কী-এর জন্য
terraform init -backend-config=backend.hcl
terraform apply

cd ../dev && terraform init -backend-config=backend.hcl && terraform apply
aws s3 ls "s3://$(cd ../../bootstrap && terraform output -raw state_bucket)/notes/" --recursive
#  notes/dev/terraform.tfstate
#  notes/staging/terraform.tfstate     ← fully separate ✅ | সম্পূর্ণ আলাদা
```

### A safety net: guard the environment | নিরাপত্তা জাল

Add a check so a root module can't be pointed at the wrong account | ভুল অ্যাকাউন্টে চালানো ঠেকান:

```hcl
# envs/prod/guard.tf
data "aws_caller_identity" "current" {}

check "correct_account" {
  assert {
    condition     = data.aws_caller_identity.current.account_id == "222222222222"
    error_message = "This is the PROD config but you're not in the prod account!"
  }
}
```

Even stronger: pin the provider itself | আরও শক্তিশালী:
```hcl
provider "aws" {
  region              = var.region
  allowed_account_ids = ["222222222222"] # provider refuses any other account | অন্য অ্যাকাউন্টে চলবেই না
}
```

## 🚀 3. Promoting Changes | পরিবর্তন প্রমোট করা

```mermaid
flowchart LR
    PR["🔀 PR changes modules/web"] --> D["envs/dev<br/>plan + apply"] --> S["envs/staging<br/>plan + apply"] --> P["envs/prod<br/>plan → 👤 approve → apply"]
    TAG["🏷️ modules v1.3.0"] -.-> P
```

**English:** With **versioned modules** (git tags, Day 074), prod can stay on `?ref=v1.2.0` while dev tries `v1.3.0`, the same promote-what-you-tested idea as Day 055, applied to infrastructure. Tomorrow you automate this in CI.
**বাংলা:** **ভার্সনযুক্ত মডিউল** দিয়ে prod `v1.2.0`-এ থাকতে পারে, dev `v1.3.0` পরীক্ষা করে — Day 055-এর মতো পরীক্ষিতটাই প্রমোট, এবার অবকাঠামোতে। আগামীকাল CI-তে অটোমেট করবেন।

### 🧹 Cleanup | ক্লিনআপ

```bash
cd ~/notes-infra/envs/staging && terraform destroy
cd ../dev && terraform destroy
```

---

## ✅ Exercises | অনুশীলন

1. Create `envs/prod` with 3 AZs, `enable_nat = true`, and `allowed_account_ids`. Run only `plan` (don't apply: NAT costs money). | prod তৈরি করে শুধু plan।
2. Write a `Makefile` with `make plan ENV=dev` and `make apply ENV=staging` that `cd` into the right folder and refuse `ENV=prod` locally. | Makefile লিখুন।
3. Rewrite `envs/` with **Terragrunt** (`terragrunt.hcl` with `remote_state` + `inputs`) and compare the line count. | Terragrunt দিয়ে লিখুন।
4. When would workspaces be the *right* choice? | কখন ওয়ার্কস্পেস সঠিক?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you manage multiple environments in Terraform? | একাধিক এনভায়রনমেন্ট কীভাবে?
2. Workspaces vs separate directories: trade-offs? | ওয়ার্কস্পেস বনাম ডিরেক্টরি?
3. How do you prevent applying dev changes to prod by mistake? | ভুলে prod-এ apply ঠেকাবেন কীভাবে?
4. Why use separate AWS accounts per environment? | কেন আলাদা অ্যাকাউন্ট?
5. What problem does Terragrunt solve? | Terragrunt কী সমাধান করে?

## 📚 Resources | রিসোর্স

- [Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces)
- [Terragrunt](https://terragrunt.gruntwork.io/)
- [Checks (custom conditions)](https://developer.hashicorp.com/terraform/language/checks)
- [AWS multi-account strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)

---

[⬅️ Day 074](day-074-terraform-modules.md) | [🏠 Home](../README.md) | [Day 076 ➡️](day-076-terraform-cicd-testing.md)
