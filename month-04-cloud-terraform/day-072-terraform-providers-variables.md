# Day 072: Providers, Resources, Variables & Outputs | দিন ৭২: প্রোভাইডার, রিসোর্স, ভেরিয়েবল ও আউটপুট

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3-4 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 071](day-071-terraform-intro.md) | [🏠 Home](../README.md) | [Day 073 ➡️](day-073-terraform-state-backend.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Structure a Terraform project into files | Terraform প্রজেক্টকে ফাইলে সাজানো
- Use variables (types, validation, sensitive), tfvars, locals and outputs | ভেরিয়েবল, tfvars, locals ও আউটপুট
- Use data sources, `count`, `for_each`, `dynamic` blocks and functions | ডেটা সোর্স, লুপ ও ফাংশন
- Control lifecycle (`create_before_destroy`, `prevent_destroy`, `ignore_changes`) | লাইফসাইকেল নিয়ন্ত্রণ
- Rebuild the Day 064 VPC + a web server in ~100 lines of HCL | HCL-এ VPC ও ওয়েব সার্ভার

---

## 📁 1. Project Layout | প্রজেক্ট কাঠামো

```
~/notes-infra/day72/
├── versions.tf         # terraform {} + provider config
├── variables.tf        # inputs | ইনপুট
├── main.tf             # resources | রিসোর্স
├── outputs.tf          # outputs | আউটপুট
├── user-data.sh.tftpl  # template | টেমপ্লেট
└── terraform.tfvars    # values for this environment | এই এনভায়রনমেন্টের মান
```

**English:** Terraform loads **all `*.tf` files in a directory** as one configuration. File names are only a convention for humans.
**বাংলা:** Terraform একটি ডিরেক্টরির **সব `*.tf` ফাইল** একসাথে লোড করে — ফাইলের নাম শুধু মানুষের সুবিধার জন্য।

## 🔢 2. Variables, Locals, Outputs | ভেরিয়েবল, লোকাল, আউটপুট

```mermaid
flowchart LR
    IN["📥 variables<br/>(inputs from tfvars, -var, TF_VAR_*)"] --> L["🧮 locals<br/>(computed names, maps)"] --> R["🧱 resources / data"] --> OUT["📤 outputs<br/>(printed, used by other configs/modules)"]
```

**Variable value precedence (low → high) | ভেরিয়েবলের অগ্রাধিকার:**
`default` → `TF_VAR_name` env → `terraform.tfvars` → `*.auto.tfvars` → `-var-file=` → `-var` (strongest)

---

## 🛠️ Hands-on Lab: VPC + Web Server in Terraform | হাতে-কলমে: Terraform-এ VPC ও ওয়েব সার্ভার

```bash
mkdir -p ~/notes-infra/day72 && cd ~/notes-infra/day72
export AWS_PROFILE=course
```

### `versions.tf`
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
  region = var.region

  # Tags added to EVERY resource automatically | সব রিসোর্সে স্বয়ংক্রিয় ট্যাগ
  default_tags {
    tags = {
      Project   = "notes"
      Env       = var.env
      ManagedBy = "terraform"
    }
  }
}
```

### `variables.tf`
```hcl
variable "region" {
  description = "AWS region | AWS রিজিয়ন"
  type        = string
  default     = "ap-south-1"
}

variable "env" {
  description = "Environment name | এনভায়রনমেন্টের নাম"
  type        = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.env)
    error_message = "env must be dev, staging or prod."
  }
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"

  validation {
    condition     = can(cidrhost(var.vpc_cidr, 0))
    error_message = "vpc_cidr must be a valid CIDR block."
  }
}

variable "az_count" {
  type    = number
  default = 2
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "instance_count" {
  type    = number
  default = 1
}

variable "allowed_http_cidrs" {
  description = "Who may reach port 80 | কে পোর্ট ৮০-তে আসতে পারবে"
  type        = list(string)
  default     = ["0.0.0.0/0"]
}

variable "message" {
  type    = string
  default = "Hello from Terraform"
}
```

### `main.tf`
```hcl
# ---------- Data sources: read, don't create | পড়ে, তৈরি করে না ----------
data "aws_availability_zones" "available" {
  state = "available"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

# ---------- Locals: computed values | গণনাকৃত মান ----------
locals {
  name = "notes-${var.env}"
  azs  = slice(data.aws_availability_zones.available.names, 0, var.az_count)

  # { "ap-south-1a" = "10.0.1.0/24", "ap-south-1b" = "10.0.2.0/24" }
  public_subnets = { for i, az in local.azs : az => cidrsubnet(var.vpc_cidr, 8, i + 1) }
}

# ---------- Network | নেটওয়ার্ক ----------
resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  tags                 = { Name = local.name }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = local.name }
}

resource "aws_subnet" "public" {
  for_each = local.public_subnets # one subnet per AZ | প্রতি AZ-এ একটি

  vpc_id                  = aws_vpc.this.id
  availability_zone       = each.key
  cidr_block              = each.value
  map_public_ip_on_launch = true
  tags                    = { Name = "${local.name}-public-${each.key}" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }

  tags = { Name = "${local.name}-public" }
}

resource "aws_route_table_association" "public" {
  for_each = aws_subnet.public

  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

# ---------- Security group with a dynamic block | ডাইনামিক ব্লক ----------
resource "aws_security_group" "web" {
  name        = "${local.name}-web"
  description = "HTTP in, all out"
  vpc_id      = aws_vpc.this.id

  dynamic "ingress" {
    for_each = var.allowed_http_cidrs
    content {
      description = "HTTP from ${ingress.value}"
      from_port   = 80
      to_port     = 80
      protocol    = "tcp"
      cidr_blocks = [ingress.value]
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  lifecycle {
    create_before_destroy = true # new SG first, then delete old | আগে নতুন, পরে পুরনো মুছুন
  }
}

# ---------- Instances with count | count দিয়ে ইনস্ট্যান্স ----------
resource "aws_instance" "web" {
  count = var.instance_count

  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  subnet_id              = values(aws_subnet.public)[count.index % length(aws_subnet.public)].id
  vpc_security_group_ids = [aws_security_group.web.id]

  user_data = templatefile("${path.module}/user-data.sh.tftpl", {
    env     = var.env
    message = var.message
  })
  user_data_replace_on_change = true

  metadata_options {
    http_tokens = "required" # IMDSv2
  }

  root_block_device {
    volume_size = 20
    volume_type = "gp3"
    encrypted   = true
  }

  tags = { Name = "${local.name}-web-${count.index}" }

  lifecycle {
    ignore_changes = [ami] # don't replace servers every time Canonical publishes a new AMI
  }
}
```

### `user-data.sh.tftpl`
```bash
#!/bin/bash
apt-get update -qq && apt-get install -y -qq nginx
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
IID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
echo "<h1>${message}</h1><p>env=${env} · $IID</p>" > /var/www/html/index.html
```
> In `.tftpl` files, `${...}` is **Terraform** interpolation. Shell variables without braces (`$IID`) pass through untouched. Write a literal `${` as `$${`.
> `.tftpl`-এ `${...}` Terraform-এর; শেলের `$IID` অপরিবর্তিত থাকে।

### `outputs.tf`
```hcl
output "vpc_id" {
  value = aws_vpc.this.id
}

output "public_subnet_ids" {
  value = [for s in aws_subnet.public : s.id]
}

output "web_urls" {
  description = "Open these | এগুলো খুলুন"
  value       = [for i in aws_instance.web : "http://${i.public_ip}"]
}
```

### `terraform.tfvars`
```hcl
env            = "dev"
instance_count = 2
message        = "Notes infra, built by Terraform 🚀"
```

### Run | চালান

```bash
terraform init
terraform fmt -recursive && terraform validate
terraform plan              # ~11 resources to add | ~১১টি রিসোর্স
terraform apply
terraform output web_urls
sleep 60 && for u in $(terraform output -json web_urls | jq -r '.[]'); do curl -s "$u"; echo; done
```

### Experiments | পরীক্ষা

```bash
# 1. Validation | যাচাই
terraform plan -var env=qa                    # ❌ env must be dev, staging or prod.

# 2. Scale | স্কেল
terraform apply -var instance_count=3         # + 1 instance

# 3. Change user data → replace (because user_data_replace_on_change) | প্রতিস্থাপন
terraform plan -var 'message=v2'              # -/+ aws_instance.web[0..2]

# 4. Interactive console: try functions! | ইন্টারঅ্যাকটিভ কনসোল
terraform console
> cidrsubnet("10.0.0.0/16", 8, 11)
"10.0.11.0/24"
> local.public_subnets
> [for az in local.azs : upper(az)]
> length(aws_instance.web)
> exit
```

## 🔁 3. `count` vs `for_each` | `count` বনাম `for_each`

| | `count = 3` | `for_each = { a = …, b = … }` |
|--|-------------|-------------------------------|
| Address | `aws_instance.web[0]`, `[1]`, `[2]` | `aws_subnet.public["ap-south-1a"]` |
| Remove the middle item | ⚠️ Items **shift**, so `[2]` becomes `[1]` → unexpected replacements | ✅ Only that key is destroyed |
| Use for (EN) | N identical things, or on/off (`count = var.enabled ? 1 : 0`) | Distinct things with stable keys |
| বাংলা | একই রকম N টি / চালু-বন্ধ | স্থির কী-সহ ভিন্ন জিনিস |

## 🔒 4. Lifecycle & Sensitive Values | লাইফসাইকেল ও সংবেদনশীল মান

| Setting | Effect (EN) | প্রভাব (বাংলা) |
|---------|-------------|----------------|
| `create_before_destroy` | New resource first, then delete the old one (less downtime) | আগে নতুন, পরে পুরনো মুছুন |
| `prevent_destroy` | Plan **errors** if this would be destroyed (databases, state buckets) | মুছতে চাইলে এরর |
| `ignore_changes = [x]` | Don't fight changes to `x` made elsewhere (ASG desired count, AMI) | বাইরের পরিবর্তন উপেক্ষা |
| `replace_triggered_by` | Replace when another resource changes | অন্যটি বদলালে প্রতিস্থাপন |
| `sensitive = true` (variable/output) | Hidden in plan/output. ⚠️ **Still stored in plain text in state** | প্ল্যানে লুকানো, কিন্তু state-এ সাধারণ লেখা |

### 🧹 Cleanup | ক্লিনআপ

```bash
terraform destroy
```

**English:** Compare this to Day 064's 10-step cleanup. Terraform worked out the order from the dependency graph.
**বাংলা:** Day 064-এর ১০ ধাপের ক্লিনআপের সাথে তুলনা করুন — Terraform গ্রাফ থেকে ক্রম নিজেই বের করেছে।

---

## ✅ Exercises | অনুশীলন

1. Add **private subnets** (`cidrsubnet(var.vpc_cidr, 8, i + 11)`) and a private route table, using `for_each`. | প্রাইভেট সাবনেট যোগ করুন।
2. Add a variable `enable_nat` (bool) that creates a NAT Gateway + EIP only when `true` (`count = var.enable_nat ? 1 : 0`). | শর্তসাপেক্ষ NAT।
3. Add an output `ssh_commands` that is a **map** of instance name → `ssh ubuntu@IP`. | ম্যাপ আউটপুট।
4. Change `count` to `for_each = toset(["a", "b"])` for instances. What does the plan do to existing instances, and why? | `count` থেকে `for_each`-এ বদল।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. `count` vs `for_each`: why is `for_each` usually safer? | কেন `for_each` নিরাপদ?
2. What's the order of variable precedence? | ভেরিয়েবল অগ্রাধিকার?
3. What does `sensitive = true` protect, and what doesn't it? | কী রক্ষা করে, কী করে না?
4. What is a `dynamic` block? | `dynamic` ব্লক কী?
5. How do you stop Terraform from deleting a production database by accident? | প্রোডাকশন DB মুছে যাওয়া কীভাবে ঠেকাবেন?

## 📚 Resources | রিসোর্স

- [Input variables](https://developer.hashicorp.com/terraform/language/values/variables)
- [Built-in functions](https://developer.hashicorp.com/terraform/language/functions)
- [The `lifecycle` meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)

---

[⬅️ Day 071](day-071-terraform-intro.md) | [🏠 Home](../README.md) | [Day 073 ➡️](day-073-terraform-state-backend.md)
