# Day 071: IaC Concepts & Terraform Intro | দিন ৭১: IaC ধারণা ও Terraform পরিচিতি

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 070](day-070-lambda-api-gateway.md) | [🏠 Home](../README.md) | [Day 072 ➡️](day-072-terraform-providers-variables.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain Infrastructure as Code and why "ClickOps" fails | IaC ও কেন "ClickOps" ব্যর্থ
- Understand how Terraform works: providers, state, plan/apply | Terraform কীভাবে কাজ করে
- Install Terraform and run the core workflow | ইনস্টল ও মূল ওয়ার্কফ্লো
- Read a plan: create, update in-place, replace, destroy | প্ল্যান পড়া

---

## 🏗️ 1. Infrastructure as Code | কোড হিসেবে অবকাঠামো

**English:** For a week you created AWS resources by CLI and console. Remember the Day 064 VPC: ~20 commands to create, ~10 to delete in the right order, and IDs copied by hand. Now imagine doing that for dev, staging and prod, identically, every time. **IaC** means describing infrastructure in **version-controlled files** that a tool turns into real resources.

**বাংলা:** এক সপ্তাহ CLI ও কনসোল দিয়ে AWS রিসোর্স বানিয়েছেন — Day 064-এর VPC মনে করুন: তৈরিতে ~২০টি কমান্ড, সঠিক ক্রমে মুছতে ~১০টি, হাতে কপি করা ID। এখন dev, staging ও prod-এ হুবহু একইভাবে কল্পনা করুন। **IaC** মানে অবকাঠামো **ভার্সন-নিয়ন্ত্রিত ফাইলে** বর্ণনা করা, যা টুল বাস্তব রিসোর্সে পরিণত করে।

| ❌ ClickOps / scripts | ✅ IaC |
|-----------------------|--------|
| "Who changed that security group?" | `git log` / PR review |
| Dev ≠ prod (drift) | Same code, different variables |
| Rebuild after disaster = days | `terraform apply` = minutes |
| Teardown forgets things 💸 | `terraform destroy` |
| Knowledge in one person's head | Documentation **is** the code |

## ⚙️ 2. How Terraform Works | Terraform কীভাবে কাজ করে

```mermaid
flowchart LR
    CODE["📄 *.tf files<br/>(desired state)"] --> CORE
    STATE["🗂️ terraform.tfstate<br/>(what Terraform created)"] <--> CORE["⚙️ Terraform core<br/>builds dependency graph<br/>& diff"]
    CORE <--> P["🔌 Provider plugin<br/>hashicorp/aws"]
    P <--> API["☁️ AWS APIs<br/>(real world)"]
    CORE --> PLAN["📋 plan:<br/>+ create  ~ update  -/+ replace  - destroy"]
```

| Concept | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **HCL** | HashiCorp Configuration Language, declarative | ডিক্লারেটিভ কনফিগ ভাষা |
| **Provider** | Plugin that talks to an API (AWS, Azure, GitHub, Cloudflare, Kubernetes… thousands) | API-র সাথে কথা বলা প্লাগইন |
| **Resource** | Something Terraform creates & manages (`aws_s3_bucket`) | Terraform যা তৈরি ও পরিচালনা করে |
| **Data source** | Something Terraform only **reads** (`aws_ami`) | শুধু **পড়ে** |
| **State** | JSON mapping your code to real resource IDs (Day 073) | কোড ↔ বাস্তব রিসোর্সের ম্যাপ |
| **Plan** | Diff between desired (code) and actual (state + refresh) | কাঙ্ক্ষিত বনাম বাস্তবের পার্থক্য |

**English:** Terraform builds a **dependency graph** from references (`aws_subnet.a.vpc_id = aws_vpc.main.id`), creates things in the right order, in parallel where possible, and destroys them in reverse.
**বাংলা:** Terraform রেফারেন্স থেকে **ডিপেন্ডেন্সি গ্রাফ** তৈরি করে — সঠিক ক্রমে (সম্ভব হলে সমান্তরালে) তৈরি করে, উল্টো ক্রমে মুছে ফেলে।

### Terraform vs alternatives | বিকল্পের সাথে তুলনা

| Tool | Notes |
|------|-------|
| **Terraform** (HashiCorp, BSL license) | Most popular, multi-cloud, huge ecosystem ⭐ |
| **OpenTofu** (Linux Foundation, MPL) | Open-source fork of Terraform; same HCL, `tofu` CLI, nearly drop-in |
| **CloudFormation / CDK** | AWS-only, native |
| **Pulumi** | IaC in real programming languages (TS, Python, Go) |
| **Ansible** | Configuration management; can provision, but Terraform is better at lifecycle/state (Day 056) |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Install | ধাপ ১: ইনস্টল

```bash
# Ubuntu / WSL: official HashiCorp apt repo | অফিসিয়াল রিপো
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
terraform version
terraform -install-autocomplete      # then restart your shell
```
> macOS: `brew tap hashicorp/tap && brew install hashicorp/tap/terraform`. To switch versions per project, use **tfenv** or **mise**.
> প্রজেক্টভেদে ভার্সন বদলাতে tfenv/mise ব্যবহার করুন।

**VS Code:** install the **HashiCorp Terraform** extension (syntax, completion, format on save).

### Step 2: First configuration | ধাপ ২: প্রথম কনফিগারেশন

```bash
mkdir -p ~/notes-infra/day71 && cd ~/notes-infra/day71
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
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

# Random suffix so the bucket name is globally unique | অনন্য নামের জন্য র‍্যান্ডম অংশ
resource "random_pet" "suffix" {
  length = 2
}

resource "aws_s3_bucket" "assets" {
  bucket = "notes-assets-${random_pet.suffix.id}"

  tags = {
    Project   = "course"
    ManagedBy = "terraform"
  }
}

resource "aws_s3_bucket_versioning" "assets" {
  bucket = aws_s3_bucket.assets.id     # reference → dependency | রেফারেন্স = নির্ভরতা
  versioning_configuration {
    status = "Enabled"
  }
}

output "bucket_name" {
  value = aws_s3_bucket.assets.bucket
}
```

### Step 3: The core workflow | ধাপ ৩: মূল ওয়ার্কফ্লো

```mermaid
flowchart LR
    W["✍️ write"] --> I["terraform init<br/>download providers"] --> F["fmt + validate"] --> P["terraform plan<br/>preview"] --> A["terraform apply<br/>make it so"] --> D["terraform destroy<br/>tear down"]
    A -- "edit code" --> P
```

```bash
terraform init          # downloads providers into .terraform/, creates .terraform.lock.hcl
terraform fmt           # canonical formatting | ফরম্যাট
terraform validate      # syntax & type check | যাচাই
terraform plan          # Plan: 3 to add, 0 to change, 0 to destroy
terraform apply         # review the plan, type "yes" | প্ল্যান দেখে "yes"
terraform output bucket_name
aws s3 ls | grep notes-assets
```

**Inspect | পরীক্ষা:**
```bash
terraform state list                     # random_pet.suffix, aws_s3_bucket.assets, ...
terraform state show aws_s3_bucket.assets
terraform graph | head                   # DOT format dependency graph
ls -la                                   # terraform.tfstate ← never edit by hand, never commit!
```

### Step 4: Read plans carefully | ধাপ ৪: প্ল্যান মনোযোগ দিয়ে পড়ুন

**A. Update in-place (`~`) | ইন-প্লেস আপডেট:** add a tag `Owner = "you"` and run `terraform plan`:
```
  ~ resource "aws_s3_bucket" "assets" {
      ~ tags = {
          + "Owner"     = "you"
```

**B. Replace (`-/+`) | প্রতিস্থাপন:** change `bucket = "notes-files-${...}"`:
```
-/+ resource "aws_s3_bucket" "assets" {
      ~ bucket = "notes-assets-…" -> "notes-files-…" # forces replacement
```
**English:** Some attributes can't be changed in place, so Terraform **destroys and recreates** the resource. For a bucket with data or a database, that's **data loss**. Always read for `forces replacement`!
**বাংলা:** কিছু অ্যাট্রিবিউট ইন-প্লেস বদলানো যায় না — Terraform **মুছে আবার তৈরি** করে। ডেটাসহ বাকেট বা ডেটাবেসে এর মানে **ডেটা হারানো**। সবসময় `forces replacement` খুঁজুন!

Revert the name change, then apply the tag only | নাম ফিরিয়ে শুধু ট্যাগ প্রয়োগ করুন:
```bash
terraform apply
```

**C. Drift | ড্রিফট:** change it outside Terraform, then look:
```bash
aws s3api put-bucket-tagging --bucket "$(terraform output -raw bucket_name)" \
  --tagging 'TagSet=[{Key=Project,Value=hacked}]'
terraform plan          # ~ tags: Project "hacked" -> "course"  (Terraform will put it back)
terraform apply -auto-approve
```

**D. Save a plan and apply exactly that (what CI does) | প্ল্যান সেভ করে হুবহু প্রয়োগ:**
```bash
terraform plan -out=tfplan
terraform show tfplan | head
terraform apply tfplan          # no prompt; applies exactly what was reviewed | যা রিভিউ হয়েছে তা-ই
```

### Step 5: Git hygiene | ধাপ ৫: Git পরিচ্ছন্নতা

`.gitignore`
```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash.log
*.tfvars          # if they contain secrets; commit non-secret example.tfvars | সিক্রেট থাকলে
override.tf
override.tf.json
```
> ✅ **Do commit** `.terraform.lock.hcl`. It pins exact provider versions and checksums (like `package-lock.json`).
> `.terraform.lock.hcl` **কমিট করুন** — প্রোভাইডারের হুবহু ভার্সন পিন করে।

### 🧹 Cleanup | ক্লিনআপ

```bash
terraform destroy       # Plan: 0 to add, 0 to change, 3 to destroy → yes
```

> 💡 If the bucket isn't empty, `destroy` fails. Add `force_destroy = true` to `aws_s3_bucket` for **lab** buckets only.
> বাকেট খালি না থাকলে destroy ব্যর্থ হয় — শুধু ল্যাব বাকেটে `force_destroy = true`।

---

## ✅ Exercises | অনুশীলন

1. Add `aws_s3_bucket_public_access_block` with all four settings `true`. | পাবলিক অ্যাক্সেস ব্লক যোগ করুন।
2. Add an `aws_s3_object` that uploads `index.html` (`source = "index.html"`, `etag = filemd5("index.html")`). Change the file. What does the plan show? | ফাইল আপলোড ও পরিবর্তন।
3. Install **OpenTofu** and run the same config with `tofu init && tofu plan`. | OpenTofu দিয়ে চালান।
4. Why is `terraform plan -out` + `apply tfplan` safer in CI than `apply -auto-approve`? | কেন নিরাপদ?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is Infrastructure as Code? What problems does it solve? | IaC কী?
2. Explain `init`, `plan`, `apply`, `destroy`. | ব্যাখ্যা করুন।
3. Resource vs data source? | রিসোর্স বনাম ডেটা সোর্স?
4. What does "forces replacement" mean in a plan, and why is it dangerous? | কেন বিপজ্জনক?
5. Terraform vs CloudFormation vs Ansible? | তুলনা করুন।
6. Why commit `.terraform.lock.hcl`? | কেন কমিট?

## 📚 Resources | রিসোর্স

- [Terraform docs](https://developer.hashicorp.com/terraform/docs)
- [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [OpenTofu](https://opentofu.org/)
- Yevgeniy Brikman: *Terraform: Up & Running*

---

[⬅️ Day 070](day-070-lambda-api-gateway.md) | [🏠 Home](../README.md) | [Day 072 ➡️](day-072-terraform-providers-variables.md)
