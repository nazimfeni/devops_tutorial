# Day 073: Terraform State & Remote Backend | দিন ৭৩: Terraform স্টেট ও রিমোট ব্যাকএন্ড

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 072](day-072-terraform-providers-variables.md) | [🏠 Home](../README.md) | [Day 074 ➡️](day-074-terraform-modules.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand what state is, why it exists and why it's sensitive | স্টেট কী, কেন, ও কেন সংবেদনশীল
- Move state to S3 with native locking | নেটিভ লকিংসহ S3-এ স্টেট
- Use `state` commands, `import`, `moved` and `removed` blocks | স্টেট কমান্ড, import, moved
- Detect and handle drift | ড্রিফট শনাক্ত ও সমাধান

---

## 🗂️ 1. What is State? | স্টেট কী?

**English:** `terraform.tfstate` is Terraform's **memory**: a JSON map from each resource in your code to the real object's ID and attributes. Without it, Terraform wouldn't know that `aws_vpc.this` **is** `vpc-0abc123`.
**বাংলা:** `terraform.tfstate` হলো Terraform-এর **স্মৃতি** — কোডের প্রতিটি রিসোর্স থেকে বাস্তব অবজেক্টের ID ও অ্যাট্রিবিউটের JSON ম্যাপ। এটি ছাড়া Terraform জানত না `aws_vpc.this` **আসলে** `vpc-0abc123`।

```json
{
  "resources": [{
    "type": "aws_vpc", "name": "this",
    "instances": [{ "attributes": { "id": "vpc-0abc123", "cidr_block": "10.0.0.0/16", "...": "..." } }]
  }]
}
```

| Why state matters (EN) | কেন জরুরি (বাংলা) |
|------------------------|-------------------|
| Maps code ↔ real resources | কোড ↔ বাস্তব রিসোর্স |
| Tracks dependencies for correct destroy order | মোছার ক্রম |
| Caches attributes (performance) | পারফরম্যান্স |
| ⚠️ **Contains secrets in plain text** (DB passwords, keys) | ⚠️ **সাধারণ লেখায় সিক্রেট থাকে** |

### Problems with local state | লোকাল স্টেটের সমস্যা

```mermaid
flowchart LR
    A["👩 Alice laptop<br/>tfstate v5"] -- "apply" --> AWS["☁️ AWS"]
    B["👨 Bob laptop<br/>tfstate v3 (old!)"] -- "apply at same time" --> AWS
    AWS --> X["💥 Duplicates, conflicts,<br/>resources 'forgotten'"]
```

**Solution | সমাধান: remote backend** with
1. **shared storage** (S3) | শেয়ার্ড স্টোরেজ
2. **locking** (one apply at a time) | লকিং
3. **versioning** (undo a corrupted state) | ভার্সনিং
4. **encryption + restricted IAM** | এনক্রিপশন ও সীমিত অ্যাক্সেস

```mermaid
flowchart LR
    A["👩 Alice"] & B["👨 Bob"] & CI["🤖 CI"] --> L{"🔒 lock<br/>(.tflock object in S3)"}
    L --> S3["🪣 S3: notes/dev/terraform.tfstate<br/>versioned · encrypted · private"]
```

> 📌 Since Terraform **1.10**, the S3 backend supports **native locking** (`use_lockfile = true`). The older DynamoDB lock table is deprecated, but you'll still see it in existing projects.
> Terraform 1.10 থেকে S3 নিজেই লক করতে পারে; পুরনো প্রজেক্টে DynamoDB লক টেবিল দেখবেন।

---

## 🛠️ Hands-on Lab 1: Bootstrap the State Bucket | হাতে-কলমে ১: স্টেট বাকেট তৈরি

**English:** The chicken-and-egg problem: the bucket that stores state must exist first. Create it with a small, separate Terraform config that uses **local** state, which you keep safe or commit.
**বাংলা:** মুরগি-ডিম সমস্যা: স্টেট রাখার বাকেট আগে থাকতে হবে। একটি ছোট আলাদা কনফিগ (লোকাল স্টেট) দিয়ে তৈরি করুন।

```bash
mkdir -p ~/notes-infra/bootstrap && cd ~/notes-infra/bootstrap
export AWS_PROFILE=course
```

`main.tf`
```hcl
terraform {
  required_version = ">= 1.10"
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

data "aws_caller_identity" "me" {}

resource "aws_s3_bucket" "state" {
  bucket = "tfstate-${data.aws_caller_identity.me.account_id}-ap-south-1"

  lifecycle {
    prevent_destroy = true # never delete by accident | ভুল করে মুছবে না
  }
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256" # or aws:kms with a CMK
    }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket                  = aws_s3_bucket.state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

output "state_bucket" {
  value = aws_s3_bucket.state.bucket
}
```

```bash
terraform init && terraform apply
terraform output -raw state_bucket
```

## 🛠️ Hands-on Lab 2: Migrate Day 072 to the Remote Backend | হাতে-কলমে ২: রিমোট ব্যাকএন্ডে স্থানান্তর

```bash
cd ~/notes-infra/day72
terraform apply -auto-approve          # recreate the Day 72 stack if you destroyed it | আবার তৈরি
```

Backend blocks **can't use variables**, so use a **partial configuration** file | ব্যাকএন্ডে ভেরিয়েবল চলে না, তাই আংশিক কনফিগ:

`backend.tf`
```hcl
terraform {
  backend "s3" {
    key          = "notes/dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true # native S3 locking (TF ≥ 1.10)
  }
}
```

`backend.hcl` (per account/env) | অ্যাকাউন্ট/এনভায়রনমেন্টভেদে
```hcl
bucket = "tfstate-123456789012-ap-south-1"   # from bootstrap output | বুটস্ট্র্যাপ আউটপুট থেকে
```

```bash
terraform init -backend-config=backend.hcl -migrate-state
# Do you want to copy existing state to the new backend? yes ✅
ls terraform.tfstate*                    # local file now empty/backup; delete after verifying
aws s3 ls s3://$(cd ../bootstrap && terraform output -raw state_bucket)/notes/dev/
terraform plan                           # No changes ✅ (same state, new home)
```

### See locking work | লকিং দেখুন

```bash
# Terminal 1 | টার্মিনাল ১
terraform apply -var instance_count=3     # leave it at the "yes" prompt (holds the lock)
# Terminal 2 | টার্মিনাল ২
terraform plan
# ╷ Error: Error acquiring the state lock ... Lock Info: ID ..., Who: you@laptop ✅
```
> If a crash leaves a stale lock: `terraform force-unlock <LOCK_ID>`. Only do this when you're **sure** no one else is running!
> নিশ্চিত হলেই কেবল `force-unlock`!

## 🧰 3. State Commands | স্টেট কমান্ড

```bash
terraform state list
terraform state show 'aws_subnet.public["ap-south-1a"]'
terraform show -json | jq '.values.root_module.resources | length'
terraform state pull > backup.tfstate         # manual backup | ম্যানুয়াল ব্যাকআপ
```

| Command | Use (EN) | ব্যবহার (বাংলা) |
|---------|----------|-----------------|
| `state mv A B` | Rename/move without recreating (prefer `moved` blocks) | রিনেম, পুনঃতৈরি ছাড়া |
| `state rm A` | "Forget" a resource (it keeps existing in AWS) | ভুলে যাওয়া (AWS-এ থাকে) |
| `import` | Adopt an existing resource into state | বিদ্যমান রিসোর্স গ্রহণ |
| `plan -refresh-only` | Show drift without changing infra | শুধু ড্রিফট দেখা |

### Refactoring with `moved` blocks (code-reviewed, ⭐ preferred) | `moved` ব্লক

Rename `aws_security_group.web` → `aws_security_group.http` in `main.tf` and update references, then add:
```hcl
moved {
  from = aws_security_group.web
  to   = aws_security_group.http
}
```
```bash
terraform plan    # "aws_security_group.web has moved to aws_security_group.http" (0 to add, 0 to destroy) ✅
```

### Import existing resources (`import` block, TF ≥ 1.5) | বিদ্যমান রিসোর্স ইমপোর্ট

```bash
# Someone created a bucket by hand | কেউ হাতে বাকেট বানিয়েছে
aws s3 mb s3://clickops-$(date +%s) && BUCKET=$(aws s3 ls | awk '/clickops-/{print $3}' | tail -1)
cat > import.tf <<EOF
import {
  to = aws_s3_bucket.legacy
  id = "$BUCKET"
}
EOF
terraform plan -generate-config-out=generated.tf     # writes HCL for you! | HCL নিজেই লিখে দেয়
cat generated.tf                                     # review & clean it up | পরিষ্কার করুন
terraform apply                                      # 1 imported, 0 added ✅
```

### Stop managing without destroying (`removed` block, TF ≥ 1.7) | না মুছে ব্যবস্থাপনা বন্ধ

```hcl
removed {
  from = aws_s3_bucket.legacy
  lifecycle {
    destroy = false # forget it, leave it in AWS | AWS-এ রেখে ভুলে যান
  }
}
```
(Delete `generated.tf` and `import.tf` at the same time.)

## 🌊 4. Drift | ড্রিফট

```bash
SG=$(terraform state show aws_security_group.http | awk '/^ *id /{print $3}' | tr -d '"')
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 22 --cidr 0.0.0.0/0   # 😱 manual change
terraform plan -refresh-only     # shows the out-of-band change | বাইরের পরিবর্তন দেখায়
terraform apply                  # removes the rogue rule (code wins) | কোড জেতে
```

> 💡 Run `terraform plan -detailed-exitcode` on a **schedule** in CI. Exit code `2` means drift, so alert on it (Day 076).
> CI-তে নিয়মিত চালান; exit code 2 মানে ড্রিফট।

### 🧹 Cleanup | ক্লিনআপ

```bash
cd ~/notes-infra/day72
aws s3 rb "s3://$BUCKET"          # the "legacy" bucket we only forgot | ভুলে যাওয়া বাকেট
terraform destroy
# KEEP the bootstrap state bucket: Days 074–080 use it (cost ≈ $0) | স্টেট বাকেট রাখুন
```

---

## ✅ Exercises | অনুশীলন

1. Corrupt the state on purpose (`state pull`, edit, `state push`… in a sandbox only!), then restore a previous version from S3 versioning. | S3 ভার্সন থেকে স্টেট পুনরুদ্ধার।
2. Write an IAM policy that lets CI read/write only `notes/*` keys in the state bucket (and the `.tflock` files). | সীমিত IAM পলিসি।
3. Import the `notes-ec2-role` IAM role from Day 062 into a Terraform config. | IAM রোল ইমপোর্ট।
4. Why is `terraform_remote_state` often discouraged? What could you use instead? (Hint: SSM Parameter Store outputs) | বিকল্প কী?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is Terraform state and why is it needed? | স্টেট কী ও কেন?
2. Why use a remote backend? What does locking prevent? | রিমোট ব্যাকএন্ড ও লকিং কেন?
3. Your state contains a database password. How do you protect it? | স্টেটে পাসওয়ার্ড — কীভাবে রক্ষা?
4. How do you bring a manually created resource under Terraform? | হাতে তৈরি রিসোর্স কীভাবে Terraform-এ আনবেন?
5. `moved` block vs `terraform state mv`? | পার্থক্য?

## 📚 Resources | রিসোর্স

- [State](https://developer.hashicorp.com/terraform/language/state)
- [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Import blocks](https://developer.hashicorp.com/terraform/language/import)
- [Refactoring with moved](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)

---

[⬅️ Day 072](day-072-terraform-providers-variables.md) | [🏠 Home](../README.md) | [Day 074 ➡️](day-074-terraform-modules.md)
