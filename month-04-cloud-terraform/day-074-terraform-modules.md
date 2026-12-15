# Day 074: Terraform Modules | দিন ৭৪: Terraform মডিউল

> 🟠 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 073](day-073-terraform-state-backend.md) | [🏠 Home](../README.md) | [Day 075 ➡️](day-075-terraform-workspaces-environments.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand modules as reusable, versioned building blocks | মডিউল = পুনঃব্যবহারযোগ্য, ভার্সনযুক্ত ব্লক
- Write `network` and `web` modules with clean inputs/outputs | `network` ও `web` মডিউল লেখা
- Refactor existing code into modules with `moved` blocks (no downtime) | `moved` দিয়ে নিরাপদ রিফ্যাক্টর
- Use and pin public registry modules (`terraform-aws-modules/vpc`) | পাবলিক রেজিস্ট্রি মডিউল

---

## 🧩 1. What is a Module? | মডিউল কী?

**English:** Every directory of `.tf` files **is** a module. The one you run is the **root module**. A **child module** is called with a `module` block. Think of modules as **functions**: inputs (variables) → resources → return values (outputs).
**বাংলা:** `.tf` ফাইলের প্রতিটি ডিরেক্টরিই একটি মডিউল; যেটি চালান সেটি **root module**। `module` ব্লক দিয়ে **child module** কল করা হয়। মডিউলকে **ফাংশন** ভাবুন: ইনপুট → রিসোর্স → আউটপুট।

```mermaid
flowchart LR
    subgraph ROOT["📁 root (envs/dev)"]
        M1["module network<br/>cidr=10.0.0.0/16, azs=2"]
        M2["module web<br/>subnet_ids = module.network.public_subnet_ids"]
    end
    M1 -- "outputs: vpc_id, public_subnet_ids" --> M2
    M1 -.-> NM["📦 modules/network<br/>VPC, subnets, IGW, NAT, routes"]
    M2 -.-> WM["📦 modules/web<br/>SG, instances / ASG"]
```

| Good module (EN) | ভালো মডিউল (বাংলা) |
|------------------|---------------------|
| One clear purpose ("a network", "a web tier") | একটি স্পষ্ট উদ্দেশ্য |
| Sensible defaults, few required inputs | যুক্তিসঙ্গত ডিফল্ট |
| Typed + validated + documented variables | টাইপ, যাচাই ও ডকুমেন্টেশন |
| Outputs everything callers may need (IDs, ARNs) | প্রয়োজনীয় সব আউটপুট |
| No provider blocks inside (the caller configures providers) | ভেতরে provider ব্লক নয় |
| Versioned (git tags / registry) | ভার্সনযুক্ত |

> ⚠️ **Don't over-modularize.** A module that just wraps one resource with the same arguments adds indirection and no value.
> একটি রিসোর্সকে শুধু মুড়ে দেওয়া মডিউল মূল্যহীন।

### Module sources | মডিউলের উৎস

```hcl
source = "../../modules/network"                                    # local path
source = "terraform-aws-modules/vpc/aws"                            # public registry (+ version = "~> 6.0")
source = "git::https://github.com/acme/tf-modules.git//network?ref=v1.4.0"  # git tag ✅ pin it!
source = "app.terraform.io/acme/network/aws"                        # private registry
```

---

## 🛠️ Hands-on Lab: Refactor Day 072 into Modules | হাতে-কলমে: Day 072-কে মডিউলে রিফ্যাক্টর

**Target layout | লক্ষ্য কাঠামো:**
```
~/notes-infra/
├── bootstrap/                 # Day 073 (state bucket)
├── modules/
│   ├── network/  main.tf variables.tf outputs.tf
│   └── web/      main.tf variables.tf outputs.tf user-data.sh.tftpl
└── envs/
    └── dev/      main.tf backend.tf backend.hcl terraform.tfvars versions.tf
```

```bash
cd ~/notes-infra && mkdir -p modules/network modules/web envs/dev
cp day72/{versions.tf,backend.tf,backend.hcl,terraform.tfvars} envs/dev/
```

### `modules/network/variables.tf`
```hcl
variable "name" {
  description = "Name prefix | নামের উপসর্গ"
  type        = string
}

variable "cidr" {
  type = string
}

variable "az_count" {
  type    = number
  default = 2

  validation {
    condition     = var.az_count >= 2 && var.az_count <= 3
    error_message = "Use 2 or 3 AZs."
  }
}

variable "enable_nat" {
  description = "Create one NAT gateway for private subnets (costs money!) | NAT তৈরি (খরচ আছে!)"
  type        = bool
  default     = false
}
```

### `modules/network/main.tf`
```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

locals {
  azs             = slice(data.aws_availability_zones.available.names, 0, var.az_count)
  public_subnets  = { for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i + 1) }
  private_subnets = { for i, az in local.azs : az => cidrsubnet(var.cidr, 8, i + 11) }
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_hostnames = true
  tags                 = { Name = var.name }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = var.name }
}

resource "aws_subnet" "public" {
  for_each                = local.public_subnets
  vpc_id                  = aws_vpc.this.id
  availability_zone       = each.key
  cidr_block              = each.value
  map_public_ip_on_launch = true
  tags                    = { Name = "${var.name}-public-${each.key}", Tier = "public" }
}

resource "aws_subnet" "private" {
  for_each          = local.private_subnets
  vpc_id            = aws_vpc.this.id
  availability_zone = each.key
  cidr_block        = each.value
  tags              = { Name = "${var.name}-private-${each.key}", Tier = "private" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
  tags = { Name = "${var.name}-public" }
}

resource "aws_route_table_association" "public" {
  for_each       = aws_subnet.public
  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}

# ---- Optional NAT (single, for cost) | ঐচ্ছিক NAT ----
resource "aws_eip" "nat" {
  count  = var.enable_nat ? 1 : 0
  domain = "vpc"
  tags   = { Name = "${var.name}-nat" }
}

resource "aws_nat_gateway" "this" {
  count         = var.enable_nat ? 1 : 0
  allocation_id = aws_eip.nat[0].id
  subnet_id     = values(aws_subnet.public)[0].id
  tags          = { Name = var.name }
  depends_on    = [aws_internet_gateway.this]
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.this.id

  dynamic "route" {
    for_each = var.enable_nat ? [1] : []
    content {
      cidr_block     = "0.0.0.0/0"
      nat_gateway_id = aws_nat_gateway.this[0].id
    }
  }

  tags = { Name = "${var.name}-private" }
}

resource "aws_route_table_association" "private" {
  for_each       = aws_subnet.private
  subnet_id      = each.value.id
  route_table_id = aws_route_table.private.id
}
```

### `modules/network/outputs.tf`
```hcl
output "vpc_id" {
  value = aws_vpc.this.id
}

output "vpc_cidr" {
  value = aws_vpc.this.cidr_block
}

output "public_subnet_ids" {
  value = [for s in aws_subnet.public : s.id]
}

output "private_subnet_ids" {
  value = [for s in aws_subnet.private : s.id]
}
```

### `modules/web/variables.tf`
```hcl
variable "name" {
  type = string
}

variable "env" {
  description = "Environment label shown on the page | পেজে দেখানো এনভায়রনমেন্ট"
  type        = string
}

variable "vpc_id" {
  type = string
}

variable "subnet_ids" {
  type = list(string)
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
  type    = list(string)
  default = ["0.0.0.0/0"]
}

variable "message" {
  type    = string
  default = "Hello from the web module"
}
```

### `modules/web/main.tf`
```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

resource "aws_security_group" "http" {
  name        = "${var.name}-web"
  description = "HTTP in, all out"
  vpc_id      = var.vpc_id

  dynamic "ingress" {
    for_each = var.allowed_http_cidrs
    content {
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
    create_before_destroy = true
  }
}

resource "aws_instance" "web" {
  count = var.instance_count

  ami                         = data.aws_ami.ubuntu.id
  instance_type               = var.instance_type
  subnet_id                   = var.subnet_ids[count.index % length(var.subnet_ids)]
  vpc_security_group_ids      = [aws_security_group.http.id]
  user_data                   = templatefile("${path.module}/user-data.sh.tftpl", { env = var.env, message = var.message })
  user_data_replace_on_change = true

  metadata_options {
    http_tokens = "required"
  }

  root_block_device {
    volume_size = 20
    volume_type = "gp3"
    encrypted   = true
  }

  tags = { Name = "${var.name}-web-${count.index}" }

  lifecycle {
    ignore_changes = [ami]
  }
}
```

`modules/web/outputs.tf`
```hcl
output "urls" {
  value = [for i in aws_instance.web : "http://${i.public_ip}"]
}

output "security_group_id" {
  value = aws_security_group.http.id
}
```

```bash
cp day72/user-data.sh.tftpl modules/web/
```

### `envs/dev/main.tf`: the root module | রুট মডিউল

```hcl
module "network" {
  source = "../../modules/network"

  name       = "notes-${var.env}"
  cidr       = var.vpc_cidr
  az_count   = 2
  enable_nat = false
}

module "web" {
  source = "../../modules/web"

  name           = "notes-${var.env}"
  env            = var.env
  vpc_id         = module.network.vpc_id
  subnet_ids     = module.network.public_subnet_ids
  instance_count = var.instance_count
  message        = var.message
}

output "web_urls" {
  value = module.web.urls
}

# ---- Refactor safely: tell Terraform where things moved | নিরাপদ রিফ্যাক্টর ----
moved {
  from = aws_vpc.this
  to   = module.network.aws_vpc.this
}
moved {
  from = aws_internet_gateway.this
  to   = module.network.aws_internet_gateway.this
}
moved {
  from = aws_subnet.public
  to   = module.network.aws_subnet.public
}
moved {
  from = aws_route_table.public
  to   = module.network.aws_route_table.public
}
moved {
  from = aws_route_table_association.public
  to   = module.network.aws_route_table_association.public
}
moved {
  from = aws_security_group.http
  to   = module.web.aws_security_group.http
}
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.web
}
```

`envs/dev/variables.tf`: copy `region`, `env`, `vpc_cidr`, `instance_count`, `message` from Day 072 | Day 072 থেকে কপি করুন।

### Run: the refactor must show NO replacements | রিফ্যাক্টরে কোনো প্রতিস্থাপন থাকবে না

```bash
cd ~/notes-infra/day72 && terraform apply -auto-approve      # make sure Day 72 stack exists (remote state)
cd ~/notes-infra/envs/dev
terraform init -backend-config=backend.hcl                    # same key notes/dev → same state
terraform plan
# ✅ "has moved to module.network..." for each resource
# Plan: 5 to add (2 private subnets + private route table + 2 associations), 0 to change, 0 to destroy
terraform apply
```

**English:** The `moved` blocks let you restructure code **without destroying a single server**. Keep them for a while, so everyone's state catches up, then delete them.
**বাংলা:** `moved` ব্লক দিয়ে **একটি সার্ভারও না মুছে** কোড পুনর্গঠন করা যায়। কিছুদিন রেখে পরে মুছে দিন।

> 🔎 If the plan shows `-/+` for anything, **stop**. A `moved` block or a renamed argument is missing.
> প্ল্যানে `-/+` দেখলে **থামুন** — কোনো `moved` বাদ পড়েছে।

## 🌐 2. Public Registry Modules | পাবলিক রেজিস্ট্রি মডিউল

**English:** For common building blocks, battle-tested community modules save weeks. Compare your network module with:
**বাংলা:** সাধারণ জিনিসের জন্য পরীক্ষিত কমিউনিটি মডিউল সপ্তাহের কাজ বাঁচায়:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0" # ALWAYS pin | সবসময় পিন করুন

  name = "notes-dev"
  cidr = "10.0.0.0/16"

  azs             = ["ap-south-1a", "ap-south-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true
}
```

| Write your own when (EN) | Use a registry module when (EN) |
|--------------------------|----------------------------------|
| Learning (like today!) | Standard infra (VPC, EKS, RDS) |
| Company-specific conventions | You want features you'd never build (flow logs, IPv6, endpoints…) |
| Simple & small | You can read its code & pin a version |

> 🛡️ Registry modules are third-party code that creates resources in your account. Check stars/maintainers, **pin versions**, and read the plan.
> রেজিস্ট্রি মডিউল তৃতীয় পক্ষের কোড — ভার্সন পিন করুন ও প্ল্যান পড়ুন।

### 🧹 Cleanup | ক্লিনআপ

```bash
cd ~/notes-infra/envs/dev && terraform destroy
```

---

## ✅ Exercises | অনুশীলন

1. Add a `README.md` to each module with an inputs/outputs table (try `terraform-docs markdown table .`). | মডিউল ডকুমেন্টেশন।
2. Push `modules/` to a Git repo, tag `v1.0.0`, and switch `envs/dev` to the `git::...?ref=v1.0.0` source. | git সোর্স ও ভার্সন।
3. Replace your `network` module with `terraform-aws-modules/vpc/aws`. What `moved` blocks would you need? (Is it worth it?) | রেজিস্ট্রি মডিউলে বদল।
4. Add a `tags` map variable to both modules and merge it with `merge(var.tags, { Name = ... })`. | ট্যাগ ভেরিয়েবল।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is a Terraform module? Root vs child module? | মডিউল কী?
2. What makes a good, reusable module? | ভালো মডিউলের বৈশিষ্ট্য?
3. How do you version and pin modules? | ভার্সন ও পিন কীভাবে?
4. How do you refactor resources into a module without recreating them? | পুনঃতৈরি ছাড়া মডিউলে সরানো?
5. Should modules contain provider blocks? Why not? | মডিউলে provider ব্লক?

## 📚 Resources | রিসোর্স

- [Modules overview](https://developer.hashicorp.com/terraform/language/modules)
- [Module development best practices](https://developer.hashicorp.com/terraform/language/modules/develop)
- [terraform-aws-modules](https://github.com/terraform-aws-modules)
- [terraform-docs](https://terraform-docs.io/)

---

[⬅️ Day 073](day-073-terraform-state-backend.md) | [🏠 Home](../README.md) | [Day 075 ➡️](day-075-terraform-workspaces-environments.md)
