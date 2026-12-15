# Day 080: 🏆 Month 4 Project — AWS 3-Tier Infrastructure with Terraform | দিন ৮০: মাস ৪ প্রজেক্ট

> 🟠 **Level:** Advanced | **Time:** ~6-8 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৬-৮ ঘণ্টা

[⬅️ Day 079](day-079-cloud-security-well-architected.md) | [🏠 Home](../README.md) | [Day 081 ➡️](../month-05-kubernetes-gitops/day-081-k8s-architecture.md)

---

## 🎯 Project Goal | প্রজেক্টের লক্ষ্য

**English:** Deploy `notes-stack` to AWS as a **highly available, secure, fully codified 3-tier architecture**:
- Terraform modules for network, load balancer, app (Auto Scaling) and data (RDS + Redis)
- Remote state, CI with OIDC, plan on PR, approval before apply
- Releasing a new app version = **changing one variable**, which triggers a zero-downtime rolling instance refresh

**বাংলা:** `notes-stack`-কে AWS-এ **উচ্চ প্রাপ্যতাসম্পন্ন, নিরাপদ, সম্পূর্ণ কোডকৃত ৩-স্তরের আর্কিটেকচারে** ডিপ্লয় করুন — network, load balancer, app (Auto Scaling) ও data (RDS + Redis)-এর Terraform মডিউল; রিমোট স্টেট; OIDC-সহ CI; নতুন ভার্সন রিলিজ = **একটি ভেরিয়েবল বদলানো** → শূন্য ডাউনটাইমে রোলিং রিফ্রেশ।

## 🏗️ Architecture | আর্কিটেকচার

```mermaid
flowchart TB
    U(("👥 Users")) -- "HTTPS (ACM, Day 068)" --> ALB
    subgraph VPC["VPC 10.20.0.0/16 · 2 AZs"]
        subgraph PUB["🟢 Public subnets"]
            ALB["⚖️ ALB<br/>sg: 80/443 from internet"]
            NAT["🔁 NAT GW"]
        end
        subgraph PRIV["🔒 Private subnets"]
            subgraph ASG["📈 ASG notes-app (2–4)"]
                A1["🖥️ EC2 AZ-a<br/>web :80 → api :8000<br/>(Docker)"]
                A2["🖥️ EC2 AZ-b"]
            end
            RDS[("🗄️ RDS PostgreSQL<br/>sg: 5432 from app only")]
            RED[("⚡ ElastiCache Redis<br/>sg: 6379 from app only")]
        end
    end
    ALB -- "80 (sg ref)" --> A1 & A2
    A1 & A2 --> RDS & RED
    A1 & A2 -- "pull images via NAT" --> GHCR["☁️ GHCR"]
    SM["🔐 Secrets Manager<br/>(RDS-managed password)"] -. "GetSecretValue (instance role)" .-> A1 & A2
    CW["📊 CloudWatch alarms → SNS"] -.-> ALB
```

## 📋 Requirements | প্রয়োজনীয়তা

| # | Requirement (EN) | প্রয়োজনীয়তা (বাংলা) | Day |
|---|------------------|----------------------|-----|
| 1 | VPC across 2 AZs: public + private subnets, single NAT | ২ AZ-এ VPC | 064, 074 |
| 2 | ALB in public subnets; HTTP→HTTPS redirect if a certificate is provided | ALB, HTTPS | 067, 068 |
| 3 | App instances **only in private subnets**, no SSH; access via SSM | প্রাইভেট সাবনেটে অ্যাপ | 063 |
| 4 | ASG min 2 / max 4, target tracking, ELB health checks, **instance refresh** on new version | ASG ও রোলিং রিফ্রেশ | 067 |
| 5 | RDS PostgreSQL, encrypted, password **managed by RDS in Secrets Manager** | RDS ও Secrets Manager | 066 |
| 6 | ElastiCache Redis in private subnets | Redis | 027, 066 |
| 7 | Security groups reference each other (no CIDRs internally) | SG রেফারেন্স | 064 |
| 8 | Remote state (S3 + lock), `default_tags`, modules, `terraform test` | স্টেট, মডিউল, টেস্ট | 073–076 |
| 9 | CI: plan on PR (comment), apply on main with environment approval via OIDC | CI/CD | 076 |
| 10 | Alarms: ALB 5xx, unhealthy hosts, RDS CPU → SNS email | অ্যালার্ম | 069 |
| 11 | Cost estimate in README + `terraform destroy` tested | খরচ ও destroy | 078 |

> 💰 **Cost warning | খরচ সতর্কতা:** NAT Gateway + ALB + RDS + ElastiCache + 2 small instances ≈ **a few dollars per day**. Build it, test it, screenshot it, **destroy it**. Rebuild any time in ~15 minutes. That's the power of IaC.
> দিনে কয়েক ডলার — তৈরি, পরীক্ষা, স্ক্রিনশট, তারপর **destroy**। যেকোনো সময় ~১৫ মিনিটে আবার তৈরি করা যায়।

---

## 📁 Repository Layout | রিপোজিটরি কাঠামো

```
notes-infra/
├── bootstrap/                  # Day 073 + 076: state bucket, OIDC roles
├── modules/
│   ├── network/                # Day 074 (+ tests)
│   ├── alb/                    # 🆕
│   ├── app/                    # 🆕 launch template + ASG + IAM
│   └── data/                   # 🆕 RDS + ElastiCache
├── envs/
│   └── demo/                   # 🆕 root module for this project
│       ├── backend.tf  versions.tf  variables.tf  main.tf  outputs.tf  terraform.tfvars
└── .github/workflows/terraform.yml   # Day 076 (WORKDIR: envs/demo)
```

---

## 🛠️ Part 1: `modules/alb` | পর্ব ১

`modules/alb/variables.tf`
```hcl
variable "name" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "public_subnet_ids" {
  type = list(string)
}

variable "certificate_arn" {
  description = "ACM cert ARN; null = HTTP only | null হলে শুধু HTTP"
  type        = string
  default     = null
}
```

`modules/alb/main.tf`
```hcl
resource "aws_security_group" "alb" {
  name_prefix = "${var.name}-alb-"
  vpc_id      = var.vpc_id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] #trivy:ignore:AVD-AWS-0107 public ALB by design
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] #trivy:ignore:AVD-AWS-0107 public ALB by design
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

resource "aws_lb" "this" {
  name                       = substr("${var.name}-alb", 0, 32)
  load_balancer_type         = "application"
  security_groups            = [aws_security_group.alb.id]
  subnets                    = var.public_subnet_ids
  drop_invalid_header_fields = true
}

resource "aws_lb_target_group" "web" {
  name_prefix          = "web-"
  port                 = 80
  protocol             = "HTTP"
  vpc_id               = var.vpc_id
  deregistration_delay = 30

  health_check {
    path                = "/"
    matcher             = "200"
    interval            = 15
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }

  lifecycle {
    create_before_destroy = true
  }
}

locals {
  https = var.certificate_arn != null
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.this.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = local.https ? "redirect" : "forward"
    target_group_arn = local.https ? null : aws_lb_target_group.web.arn

    dynamic "redirect" {
      for_each = local.https ? [1] : []
      content {
        port        = "443"
        protocol    = "HTTPS"
        status_code = "HTTP_301"
      }
    }
  }
}

resource "aws_lb_listener" "https" {
  count             = local.https ? 1 : 0
  load_balancer_arn = aws_lb.this.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = var.certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
}
```

`modules/alb/outputs.tf`
```hcl
output "dns_name" {
  value = aws_lb.this.dns_name
}

output "zone_id" {
  value = aws_lb.this.zone_id
}

output "arn_suffix" {
  value = aws_lb.this.arn_suffix
}

output "target_group_arn" {
  value = aws_lb_target_group.web.arn
}

output "target_group_arn_suffix" {
  value = aws_lb_target_group.web.arn_suffix
}

output "security_group_id" {
  value = aws_security_group.alb.id
}
```

## 🛠️ Part 2: `modules/data` | পর্ব ২

`modules/data/variables.tf`
```hcl
variable "name" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "subnet_ids" {
  type = list(string)
}

variable "app_security_group_id" {
  type = string
}

variable "db_instance_class" {
  type    = string
  default = "db.t4g.micro"
}

variable "multi_az" {
  type    = bool
  default = false
}

variable "deletion_protection" {
  description = "true in real prod! | আসল prod-এ true!"
  type        = bool
  default     = false
}
```

`modules/data/main.tf`
```hcl
resource "aws_security_group" "data" {
  name_prefix = "${var.name}-data-"
  vpc_id      = var.vpc_id

  ingress {
    description     = "Postgres from app"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [var.app_security_group_id]
  }

  ingress {
    description     = "Redis from app"
    from_port       = 6379
    to_port         = 6379
    protocol        = "tcp"
    security_groups = [var.app_security_group_id]
  }

  lifecycle {
    create_before_destroy = true
  }
}

# ---------- PostgreSQL ----------
resource "aws_db_subnet_group" "this" {
  name_prefix = "${var.name}-"
  subnet_ids  = var.subnet_ids
}

resource "aws_db_instance" "this" {
  identifier_prefix           = "${var.name}-"
  engine                      = "postgres"
  engine_version              = "16"
  instance_class              = var.db_instance_class
  allocated_storage           = 20
  max_allocated_storage       = 100 # storage autoscaling | স্টোরেজ অটোস্কেলিং
  storage_type                = "gp3"
  storage_encrypted           = true
  db_name                     = "notes"
  username                    = "notesadmin"
  manage_master_user_password = true # password lives in Secrets Manager | পাসওয়ার্ড Secrets Manager-এ
  db_subnet_group_name        = aws_db_subnet_group.this.name
  vpc_security_group_ids      = [aws_security_group.data.id]
  multi_az                    = var.multi_az
  backup_retention_period     = 7
  deletion_protection         = var.deletion_protection
  skip_final_snapshot         = !var.deletion_protection
  final_snapshot_identifier   = var.deletion_protection ? "${var.name}-final" : null
  apply_immediately           = true
  auto_minor_version_upgrade  = true
}

# ---------- Redis ----------
resource "aws_elasticache_subnet_group" "this" {
  name       = "${var.name}-cache"
  subnet_ids = var.subnet_ids
}

resource "aws_elasticache_cluster" "redis" {
  cluster_id         = substr("${var.name}-redis", 0, 40)
  engine             = "redis"
  node_type          = "cache.t4g.micro"
  num_cache_nodes    = 1
  port               = 6379
  subnet_group_name  = aws_elasticache_subnet_group.this.name
  security_group_ids = [aws_security_group.data.id]
}
```

`modules/data/outputs.tf`
```hcl
output "db_host" {
  value = aws_db_instance.this.address
}

output "db_name" {
  value = aws_db_instance.this.db_name
}

output "db_identifier" {
  value = aws_db_instance.this.identifier
}

output "db_secret_arn" {
  value = aws_db_instance.this.master_user_secret[0].secret_arn
}

output "redis_host" {
  value = aws_elasticache_cluster.redis.cache_nodes[0].address
}
```

## 🛠️ Part 3: `modules/app` | পর্ব ৩

`modules/app/variables.tf`
```hcl
variable "name" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "subnet_ids" {
  description = "PRIVATE subnets | প্রাইভেট সাবনেট"
  type        = list(string)
}

variable "alb_security_group_id" {
  type = string
}

variable "target_group_arn" {
  type = string
}

variable "image_registry" {
  description = "e.g. ghcr.io/your-user"
  type        = string
}

variable "app_version" {
  description = "Image tag to run (v1.4.0 or sha-abc1234) | চালানোর ইমেজ ট্যাগ"
  type        = string

  validation {
    condition     = can(regex("^(v[0-9]+\\.[0-9]+\\.[0-9]+|sha-[0-9a-f]{7})$", var.app_version))
    error_message = "app_version must look like v1.2.3 or sha-abc1234."
  }
}

variable "db_host" {
  type = string
}

variable "db_name" {
  type = string
}

variable "db_secret_arn" {
  type = string
}

variable "redis_host" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t3.small"
}

variable "min_size" {
  type    = number
  default = 2
}

variable "max_size" {
  type    = number
  default = 4
}
```

`modules/app/main.tf`
```hcl
data "aws_region" "current" {}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

# ---------- Network access: only from the ALB | শুধু ALB থেকে ----------
resource "aws_security_group" "app" {
  name_prefix = "${var.name}-app-"
  vpc_id      = var.vpc_id

  ingress {
    description     = "HTTP from ALB"
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
    security_groups = [var.alb_security_group_id]
  }

  egress {
    description = "Outbound (images via NAT, AWS APIs, DB, cache)"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  lifecycle {
    create_before_destroy = true
  }
}

# ---------- Instance identity | ইনস্ট্যান্স পরিচয় ----------
resource "aws_iam_role" "app" {
  name_prefix = "${var.name}-app-"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.app.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_role_policy" "read_db_secret" {
  name = "read-db-secret"
  role = aws_iam_role.app.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "secretsmanager:GetSecretValue"
      Resource = var.db_secret_arn
    }]
  })
}

resource "aws_iam_instance_profile" "app" {
  name_prefix = "${var.name}-app-"
  role        = aws_iam_role.app.name
}

# ---------- Launch template | লঞ্চ টেমপ্লেট ----------
resource "aws_launch_template" "app" {
  name_prefix            = "${var.name}-app-"
  image_id               = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  vpc_security_group_ids = [aws_security_group.app.id]
  update_default_version = true

  iam_instance_profile {
    arn = aws_iam_instance_profile.app.arn
  }

  metadata_options {
    http_tokens = "required"
  }

  block_device_mappings {
    device_name = "/dev/sda1"
    ebs {
      volume_size = 20
      volume_type = "gp3"
      encrypted   = true
    }
  }

  user_data = base64encode(templatefile("${path.module}/user-data.sh.tftpl", {
    region        = data.aws_region.current.region
    registry      = var.image_registry
    app_version   = var.app_version
    db_host       = var.db_host
    db_name       = var.db_name
    db_secret_arn = var.db_secret_arn
    redis_host    = var.redis_host
  }))

  tag_specifications {
    resource_type = "instance"
    tags          = { Name = "${var.name}-app" }
  }
}

# ---------- Auto Scaling group with rolling refresh | রোলিং রিফ্রেশসহ ASG ----------
resource "aws_autoscaling_group" "app" {
  name_prefix               = "${var.name}-app-"
  min_size                  = var.min_size
  max_size                  = var.max_size
  desired_capacity          = var.min_size
  vpc_zone_identifier       = var.subnet_ids
  target_group_arns         = [var.target_group_arn]
  health_check_type         = "ELB"
  health_check_grace_period = 300

  launch_template {
    id      = aws_launch_template.app.id
    version = aws_launch_template.app.latest_version
  }

  # New launch template version (e.g. new app_version) → rolling replacement
  # নতুন টেমপ্লেট ভার্সন → রোলিং প্রতিস্থাপন
  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
      instance_warmup        = 240
    }
  }

  tag {
    key                 = "Name"
    value               = "${var.name}-app"
    propagate_at_launch = true
  }

  lifecycle {
    ignore_changes = [desired_capacity] # owned by the scaling policy | স্কেলিং পলিসির মালিকানা
  }
}

resource "aws_autoscaling_policy" "cpu" {
  name                   = "cpu-target-50"
  autoscaling_group_name = aws_autoscaling_group.app.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 50
  }
}
```

> 📌 `data.aws_region.current.region` is the AWS provider v6 attribute (v5 used `.name`). | v6-এ `.region`।

`modules/app/user-data.sh.tftpl`
```bash
#!/bin/bash
# Boot script: install Docker, fetch DB secret, run notes-stack containers
# বুট স্ক্রিপ্ট: Docker ইনস্টল, DB সিক্রেট আনা, কন্টেইনার চালানো
set -euxo pipefail
exec > >(tee /var/log/notes-boot.log) 2>&1

curl -fsSL https://get.docker.com | sh
snap install aws-cli --classic

SECRET=$(/snap/bin/aws secretsmanager get-secret-value --region ${region} \
  --secret-id '${db_secret_arn}' --query SecretString --output text)
DB_USER=$(echo "$SECRET" | python3 -c 'import json,sys; print(json.load(sys.stdin)["username"])')
# URL-encode the generated password (it may contain : ? # etc.) | পাসওয়ার্ড URL-এনকোড
DB_PASS=$(echo "$SECRET" | python3 -c 'import json,sys,urllib.parse; print(urllib.parse.quote(json.load(sys.stdin)["password"], safe=""))')

docker network create notes || true

docker run -d --name api --network notes --restart unless-stopped \
  -e DATABASE_URL="postgresql://$DB_USER:$DB_PASS@${db_host}:5432/${db_name}?sslmode=require" \
  -e REDIS_URL="redis://${redis_host}:6379/0" \
  -e APP_VERSION="${app_version}" \
  --log-opt max-size=10m --log-opt max-file=3 \
  ${registry}/notes-api:${app_version}

docker run -d --name web --network notes --restart unless-stopped \
  -p 80:8080 \
  --log-opt max-size=10m --log-opt max-file=3 \
  ${registry}/notes-web:${app_version}
```

> 💡 The `web` image's Nginx proxies `/api/` to `http://api:8000`. Naming the container `api` on a user-defined Docker network keeps that working without Compose (Day 033).
> ইউজার-ডিফাইনড নেটওয়ার্কে কন্টেইনারের নাম `api` রাখলে Compose ছাড়াও কাজ করে।

> 🔓 Make your GHCR packages **public** for this project, or extend the script to `docker login ghcr.io` with a token from SSM Parameter Store (Day 079).
> GHCR প্যাকেজ পাবলিক করুন, বা SSM থেকে টোকেন নিয়ে লগইন করুন।

`modules/app/outputs.tf`
```hcl
output "security_group_id" {
  value = aws_security_group.app.id
}

output "asg_name" {
  value = aws_autoscaling_group.app.name
}
```

## 🛠️ Part 4: Root Module `envs/demo` | পর্ব ৪: রুট মডিউল

`envs/demo/versions.tf` + `backend.tf`: like Day 075, with key `notes/demo/terraform.tfstate` and `default_tags` (`Project = "notes"`, `Env = "demo"`, `ManagedBy = "terraform"`).

`envs/demo/variables.tf`
```hcl
variable "region" {
  type    = string
  default = "ap-south-1"
}

variable "image_registry" {
  type = string
}

variable "app_version" {
  type = string
}

variable "certificate_arn" {
  type    = string
  default = null
}

variable "alert_email" {
  type = string
}
```

`envs/demo/main.tf`
```hcl
locals {
  name = "notes-demo"
}

module "network" {
  source     = "../../modules/network"
  name       = local.name
  cidr       = "10.20.0.0/16"
  az_count   = 2
  enable_nat = true # private instances need to pull images | ইমেজ টানতে NAT লাগে
}

module "alb" {
  source            = "../../modules/alb"
  name              = local.name
  vpc_id            = module.network.vpc_id
  public_subnet_ids = module.network.public_subnet_ids
  certificate_arn   = var.certificate_arn
}

module "data" {
  source                = "../../modules/data"
  name                  = local.name
  vpc_id                = module.network.vpc_id
  subnet_ids            = module.network.private_subnet_ids
  app_security_group_id = module.app.security_group_id
}

module "app" {
  source                = "../../modules/app"
  name                  = local.name
  vpc_id                = module.network.vpc_id
  subnet_ids            = module.network.private_subnet_ids
  alb_security_group_id = module.alb.security_group_id
  target_group_arn      = module.alb.target_group_arn
  image_registry        = var.image_registry
  app_version           = var.app_version
  db_host               = module.data.db_host
  db_name               = module.data.db_name
  db_secret_arn         = module.data.db_secret_arn
  redis_host            = module.data.redis_host
}

# ---------- Alarms → SNS (Day 069) | অ্যালার্ম ----------
resource "aws_sns_topic" "alerts" {
  name = "${local.name}-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = var.alert_email
}

resource "aws_cloudwatch_metric_alarm" "alb_5xx" {
  alarm_name          = "${local.name}-alb-5xx"
  namespace           = "AWS/ApplicationELB"
  metric_name         = "HTTPCode_Target_5XX_Count"
  dimensions          = { LoadBalancer = module.alb.arn_suffix }
  statistic           = "Sum"
  period              = 60
  evaluation_periods  = 3
  threshold           = 10
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alerts.arn]
  ok_actions          = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "unhealthy_hosts" {
  alarm_name = "${local.name}-unhealthy-hosts"
  namespace  = "AWS/ApplicationELB"
  dimensions = {
    LoadBalancer = module.alb.arn_suffix
    TargetGroup  = module.alb.target_group_arn_suffix
  }
  metric_name         = "UnHealthyHostCount"
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 3
  threshold           = 0
  comparison_operator = "GreaterThanThreshold"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}

resource "aws_cloudwatch_metric_alarm" "rds_cpu" {
  alarm_name          = "${local.name}-rds-cpu"
  namespace           = "AWS/RDS"
  metric_name         = "CPUUtilization"
  dimensions          = { DBInstanceIdentifier = module.data.db_identifier }
  statistic           = "Average"
  period              = 300
  evaluation_periods  = 2
  threshold           = 80
  comparison_operator = "GreaterThanThreshold"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

> 🔁 `module.data` uses `module.app.security_group_id`, and `module.app` uses `module.data.db_host`. That's **not** a cycle: Terraform resolves dependencies **per resource** (data SG ← app SG; app launch template ← DB endpoint).
> এটি চক্র নয় — Terraform প্রতিটি রিসোর্স ধরে নির্ভরতা মেটায়।

`envs/demo/outputs.tf`
```hcl
output "url" {
  value = var.certificate_arn == null ? "http://${module.alb.dns_name}" : "https://${module.alb.dns_name}"
}

output "asg_name" {
  value = module.app.asg_name
}
```

`envs/demo/terraform.tfvars`
```hcl
image_registry = "ghcr.io/your-github-user"
app_version    = "v1.4.0"            # a tag that exists in GHCR | GHCR-এ থাকা ট্যাগ
alert_email    = "you@example.com"
# certificate_arn = "arn:aws:acm:ap-south-1:…"   # from Day 068 (optional)
```

## 🚀 Part 5: Deploy, Verify, Release, Destroy | পর্ব ৫: ডিপ্লয়, যাচাই, রিলিজ, মুছে ফেলা

```bash
cd ~/notes-infra/envs/demo
export AWS_PROFILE=course
terraform init -backend-config=../dev/backend.hcl
terraform plan -out=tfplan          # ~45 resources | ~৪৫টি রিসোর্স
terraform apply tfplan              # ~10–15 min (RDS + ElastiCache are slowest) ☕
URL=$(terraform output -raw url)

# Verify | যাচাই
curl -s "$URL/" | head -5
curl -s -X POST "$URL/api/notes" -H 'Content-Type: application/json' -d '{"text":"hello from AWS 3-tier ☁️"}'
curl -s "$URL/api/notes" | jq
curl -sI "$URL/api/notes" | grep -i x-cache        # MISS → HIT (Redis works) ✅
curl -s "$URL/version"                              # {"version":"v1.4.0", ...}
```

> 📌 `/version` through the ALB needs the Nginx `location = /version` proxy from **Day 038 exercise 4** in your `web` image. Add it now if you skipped it.
> ALB দিয়ে `/version` পেতে Day 038-এর অনুশীলন ৪-এর Nginx প্রক্সি লাগবে।

### Test scenarios | পরীক্ষার পরিস্থিতি

| # | Scenario (EN) | পরিস্থিতি (বাংলা) | Expected |
|---|---------------|-------------------|----------|
| 1 | Terminate one app instance | একটি ইনস্ট্যান্স মুছুন | ✅ Site stays up; ASG replaces it |
| 2 | `curl` the instance's private IP from the internet | ইন্টারনেট থেকে প্রাইভেট IP | ❌ Impossible (no public IP, private subnet) |
| 3 | `aws ssm start-session --target <instance>` | SSM সেশন | ✅ Shell without SSH |
| 4 | Change `app_version = "v1.5.0"` → `terraform apply` | ভার্সন বদলান | ✅ Instance refresh: rolling, zero downtime (`curl` loop) |
| 5 | Break the app (bad version tag) | ভাঙা ভার্সন | ❌ New instances fail health checks → refresh stops; old instances keep serving (enable `auto_rollback` in exercise 2) |
| 6 | `terraform plan` after apply | আবার plan | ✅ No changes |
| 7 | `terraform destroy` | ধ্বংস | ✅ Everything gone; `cost-hunt.sh` (Day 078) finds nothing |

```bash
# Watch a rolling release | রোলিং রিলিজ দেখুন
while true; do curl -s -m 2 "$URL/version" || echo "❌"; echo; sleep 1; done
aws autoscaling describe-instance-refreshes --auto-scaling-group-name "$(terraform output -raw asg_name)" \
  --query 'InstanceRefreshes[0].[Status,PercentageComplete]'
```

### Connect to the release pipeline (Day 055) | রিলিজ পাইপলাইনে সংযোগ

**English:** Your app repo's `release.yml` promotes `sha-abc1234 → v1.5.0`. Add a final job that triggers the infra repo's workflow with the new version (`gh workflow run terraform.yml -f app_version=v1.5.0`, or a `repository_dispatch`). The infra pipeline then runs plan → approval → apply → instance refresh. **App delivery and infrastructure are now one auditable flow.**
**বাংলা:** অ্যাপ রিপোর `release.yml` প্রমোশনের পর infra রিপোর ওয়ার্কফ্লো নতুন ভার্সন দিয়ে চালায় → plan → অনুমোদন → apply → instance refresh। **অ্যাপ ডেলিভারি ও অবকাঠামো এখন একটি অডিটযোগ্য প্রবাহ।**

### 🧹 Destroy | ধ্বংস করুন

```bash
terraform destroy          # ~10 min
cd ~/notes-infra && AWS_REGION=ap-south-1 ./cost-hunt.sh     # nothing left ✅
```

## 💰 Cost Estimate (README) | খরচের হিসাব

Run `infracost breakdown --path envs/demo` and paste the table into your README. Also write how you'd cut it for dev: no NAT (VPC endpoints + public subnets for dev), single instance, schedules (Day 078), Graviton.
`infracost breakdown` চালিয়ে README-তে টেবিল দিন, এবং dev-এ কীভাবে কমাবেন লিখুন।

---

## ✅ Stretch Exercises | অতিরিক্ত অনুশীলন

1. Add a Route 53 alias record + ACM certificate (Day 068) as resources in `envs/demo`. | Route 53 ও ACM যোগ করুন।
2. Set `instance_refresh.preferences.auto_rollback = true` and repeat scenario 5. | auto_rollback চালু করুন।
3. Move DB/cache into dedicated **db subnets** without internet routes (extend the network module). | আলাদা db সাবনেট।
4. Write `terraform test` files for `modules/alb` (HTTP-only vs HTTPS listeners). | alb মডিউলের টেস্ট।
5. Add AWS WAF (managed rules) to the ALB. | WAF যোগ করুন।

## 📋 Month 4 Self-Assessment | মাস ৪ আত্ম-মূল্যায়ন

| Skill | ✅ I can… (EN) | ✅ আমি পারি… (বাংলা) |
|-------|---------------|---------------------|
| Cloud concepts | Explain IaaS/PaaS/SaaS, regions/AZs, shared responsibility, pricing models | ক্লাউড ধারণা ব্যাখ্যা |
| IAM | Write least-privilege policies, use roles/SSO/OIDC, never long-lived keys | IAM পলিসি ও রোল |
| Compute | Launch EC2 with user data, IMDSv2, SSM; build ASGs behind ALBs | EC2, ASG, ALB |
| Networking | Design VPCs with public/private subnets, NAT, SG references, endpoints | VPC নকশা |
| Storage & data | Secure S3 + CloudFront, run RDS with managed secrets, model DynamoDB | S3, RDS, DynamoDB |
| DNS/TLS | Route 53 alias & routing policies, ACM DNS validation | DNS ও TLS |
| Observability | CloudWatch metrics, logs, alarms, SNS, EventBridge | CloudWatch |
| Serverless | Build Lambda + API Gateway APIs, explain trade-offs | সার্ভারলেস |
| Terraform | Variables, for_each, modules, remote state, import/moved, environments, tests, CI | Terraform |
| Cost & security | FinOps levers, cost-hunt automation, security baseline, Well-Architected | খরচ ও নিরাপত্তা |

**🎯 Goal | লক্ষ্য:** 8/10 or more confident before Month 5. | মাস ৫-এর আগে কমপক্ষে ৮/১০।

## 🎤 Mock Interview | মক ইন্টারভিউ

1. "Draw the architecture you'd use for a highly available web app on AWS, and explain each layer." | উচ্চ প্রাপ্যতার ওয়েব অ্যাপের আর্কিটেকচার আঁকুন।
2. "Walk me through what happens when you run `terraform apply` in your pipeline." | পাইপলাইনে `terraform apply` হলে কী হয়?
3. "How does your app get its database password? What if it rotates?" | অ্যাপ DB পাসওয়ার্ড কীভাবে পায়?
4. "An availability zone goes down. What happens to your system?" | একটি AZ বন্ধ হলে কী হয়?
5. "Your AWS bill doubled this month. How do you investigate?" | বিল দ্বিগুণ — কীভাবে তদন্ত করবেন?
6. "Someone changed a security group in the console. How would you know, and what happens next?" | কনসোলে SG পরিবর্তন — কীভাবে জানবেন?

## 🔭 Month 5 Preview | মাস ৫-এর ঝলক

**English:** Today each instance runs two containers with `docker run`, and rolling updates replace whole VMs. In **Month 5: Kubernetes & GitOps** you'll learn:
- **Kubernetes**: Pods, Deployments, Services, Ingress, ConfigMaps/Secrets, autoscaling
- **Helm** packaging, and running clusters on **EKS** (built with Terraform!)
- **GitOps** with Argo CD: Git becomes the single source of truth for what runs in the cluster

**বাংলা:** এখন প্রতিটি ইনস্ট্যান্সে `docker run` দিয়ে দুটি কন্টেইনার চলে, আর রোলিং আপডেট পুরো VM বদলায়। **মাস ৫: Kubernetes ও GitOps**-এ শিখবেন:
- **Kubernetes:** Pod, Deployment, Service, Ingress, ConfigMap/Secret, অটোস্কেলিং
- **Helm** ও **EKS** (Terraform দিয়ে তৈরি!)
- Argo CD দিয়ে **GitOps** — ক্লাস্টারে কী চলবে তার একমাত্র সত্য উৎস Git

```mermaid
flowchart LR
    M3["✅ Month 3<br/>CI/CD + Ansible"] --> M4["✅ Month 4<br/>AWS + Terraform"] --> M5["🔜 Month 5<br/>Kubernetes + GitOps"] --> M6["Month 6<br/>Observability & SRE"]
```

> 🎉 **Congratulations | অভিনন্দন!** You can now design, build, secure, cost and tear down real cloud infrastructure entirely as code. Put `notes-infra` on your GitHub profile next to `notes-stack`, with the architecture diagram and the Infracost table in the README.
> আপনি এখন সম্পূর্ণ কোড দিয়ে বাস্তব ক্লাউড অবকাঠামো নকশা, তৈরি, সুরক্ষা ও ধ্বংস করতে পারেন। `notes-infra` GitHub প্রোফাইলে রাখুন!

---

[⬅️ Day 079](day-079-cloud-security-well-architected.md) | [🏠 Home](../README.md) | [Day 081 ➡️](../month-05-kubernetes-gitops/day-081-k8s-architecture.md)
