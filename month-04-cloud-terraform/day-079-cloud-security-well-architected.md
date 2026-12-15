# Day 079: Cloud Security & the Well-Architected Framework | দিন ৭৯: ক্লাউড সিকিউরিটি ও Well-Architected ফ্রেমওয়ার্ক

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 078](day-078-finops-cost.md) | [🏠 Home](../README.md) | [Day 080 ➡️](day-080-month4-project.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Know the six pillars of the AWS Well-Architected Framework | Well-Architected-এর ছয় স্তম্ভ
- Build security in layers: identity, network, data, detection, response | স্তরে স্তরে নিরাপত্তা
- Use multi-account guardrails (Organizations, SCPs) | মাল্টি-অ্যাকাউন্ট গার্ডরেল
- Turn on CloudTrail, GuardDuty and Access Analyzer; scan with Prowler | CloudTrail, GuardDuty ও Prowler
- Manage secrets and encryption with Secrets Manager / Parameter Store / KMS | সিক্রেট ও এনক্রিপশন

---

## 🏛️ 1. The Well-Architected Framework | Well-Architected ফ্রেমওয়ার্ক

**English:** AWS's checklist of **six pillars** for reviewing any architecture. Azure and GCP have near-identical frameworks. Interviewers love it, and it's a great structure for design discussions.
**বাংলা:** যেকোনো আর্কিটেকচার পর্যালোচনার জন্য AWS-এর **ছয় স্তম্ভের** চেকলিস্ট — Azure ও GCP-রও প্রায় একই। ইন্টারভিউ ও ডিজাইন আলোচনার দারুণ কাঠামো।

| Pillar | Key question (EN) | মূল প্রশ্ন (বাংলা) | Course days |
|--------|-------------------|--------------------|-------------|
| 🛠️ **Operational Excellence** | Can we change and run it safely? (IaC, CI/CD, runbooks) | নিরাপদে পরিবর্তন ও চালানো যায়? | 041–060, 071–076 |
| 🔐 **Security** | Is access minimal, data encrypted, threats detected? | ন্যূনতম অ্যাক্সেস, এনক্রিপশন, শনাক্তকরণ? | 062, 079 |
| 🛡️ **Reliability** | Does it survive failures and recover? (multi-AZ, backups) | ব্যর্থতায় টিকে থাকে? | 066, 067 |
| ⚡ **Performance Efficiency** | Right resource types, scaling, caching? | সঠিক রিসোর্স, স্কেলিং? | 063, 065, 067 |
| 💰 **Cost Optimization** | Paying only for needed value? | শুধু প্রয়োজনীয় মূল্য? | 078 |
| 🌱 **Sustainability** | Minimizing environmental impact (utilization, Graviton) | পরিবেশগত প্রভাব কমানো | 078 |

## 🧅 2. Defense in Depth on AWS | স্তরভিত্তিক নিরাপত্তা

```mermaid
flowchart TB
    subgraph ORG["🏢 Organization guardrails | গার্ডরেল"]
        SCP["SCPs: deny leaving regions, deny disabling CloudTrail,<br/>deny root usage"]
    end
    subgraph ID["👤 Identity"]
        IAM["SSO + MFA · roles, not keys · least privilege · Access Analyzer"]
    end
    subgraph NET["🌐 Network"]
        N["Private subnets · SG references · WAF on ALB/CloudFront · Shield · no SSH (SSM)"]
    end
    subgraph DATA["🗄️ Data"]
        D["KMS encryption at rest · TLS in transit · Secrets Manager · S3 Block Public Access · backups"]
    end
    subgraph DET["🔍 Detect & respond"]
        T["CloudTrail · GuardDuty · Security Hub · Config rules · Inspector · alerts → runbooks"]
    end
    ORG --> ID --> NET --> DATA --> DET
```

### Security services cheat sheet | সিকিউরিটি সার্ভিস চিটশিট

| Service | What it does (EN) | কী করে (বাংলা) |
|---------|-------------------|----------------|
| **Organizations + SCPs** | Multi-account structure; guardrails that even admins can't bypass | অ্যাডমিনও এড়াতে পারে না এমন গার্ডরেল |
| **IAM Identity Center** | SSO for humans, short-lived credentials | মানুষের জন্য SSO |
| **IAM Access Analyzer** | Finds resources shared outside your account; unused access | বাইরে শেয়ার হওয়া রিসোর্স খোঁজে |
| **CloudTrail** | Audit log of **every API call** (who did what, when, from where) | প্রতিটি API কলের অডিট লগ |
| **AWS Config** | Resource inventory + configuration history + compliance rules | কনফিগারেশন ইতিহাস ও নিয়ম |
| **GuardDuty** | ML threat detection (crypto-mining, leaked credential use, recon) | হুমকি শনাক্তকরণ |
| **Security Hub** | Aggregates findings + CIS/AWS best-practice checks | ফাইন্ডিং একত্রীকরণ |
| **Inspector** | Vulnerability scanning of EC2, ECR images, Lambda | দুর্বলতা স্ক্যান |
| **KMS** | Encryption keys, with key policies and audit | এনক্রিপশন কী |
| **Secrets Manager / SSM Parameter Store** | Store secrets; rotation (SM); free tier for standard parameters (PS) | সিক্রেট সংরক্ষণ |
| **WAF / Shield** | L7 filtering (SQLi, bots, rate limits) / DDoS protection | ওয়েব ফায়ারওয়াল / DDoS সুরক্ষা |
| **Macie** | Finds sensitive data (PII) in S3 | S3-এ সংবেদনশীল ডেটা খোঁজে |

### The most common real-world AWS incidents | বাস্তবের সবচেয়ে সাধারণ ঘটনা

| Incident (EN) | Prevention |
|---------------|------------|
| Access keys committed to GitHub → crypto-miners within minutes | No long-lived keys (SSO/OIDC/roles), secret scanning (Day 045), GuardDuty |
| Public S3 bucket with customer data | Account-level Block Public Access, Access Analyzer, Macie |
| SSRF → instance metadata → stolen role credentials | **IMDSv2 required** (Day 063), least-privilege instance roles |
| SSH/RDP/DB open to `0.0.0.0/0` | SG references, SSM Session Manager, Config rules |
| Compromised admin → deletes everything | MFA, SCPs, backups in a separate account, CloudTrail |
| **বাংলা:** ফাঁস হওয়া কী, পাবলিক বাকেট, SSRF, খোলা পোর্ট, অ্যাডমিন হ্যাক | উপরের প্রতিরোধ |

### Example SCP (Organizations) | উদাহরণ SCP

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideApprovedRegions",
      "Effect": "Deny",
      "NotAction": ["iam:*", "organizations:*", "sts:*", "support:*", "budgets:*", "cloudfront:*", "route53:*", "ce:*"],
      "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1", "us-east-1"] } }
    },
    {
      "Sid": "ProtectAuditTrail",
      "Effect": "Deny",
      "Action": ["cloudtrail:StopLogging", "cloudtrail:DeleteTrail", "guardduty:DeleteDetector"],
      "Resource": "*"
    }
  ]
}
```
**English:** SCPs **limit** what an account can do. They never grant permissions. Even the account's root user is bound by them.
**বাংলা:** SCP শুধু **সীমিত** করে, কখনো অনুমতি দেয় না — অ্যাকাউন্টের root-ও এর অধীন।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

> 💰 The first CloudTrail management-events trail is free (S3 storage costs a little). GuardDuty has a 30-day free trial. **Disable it after the lab** unless you want to keep it.
> GuardDuty ৩০ দিন ফ্রি — চাইলে ল্যাবের পর বন্ধ করুন।

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

### Part 1: CloudTrail: who did what? | পর্ব ১: CloudTrail

```bash
# Event history (last 90 days of management events) works without any setup | কোনো সেটআপ ছাড়াই
aws cloudtrail lookup-events --max-results 10 \
  --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances \
  --query 'Events[].[EventTime,Username,EventName]' --output table

# A durable multi-region trail into S3 (as Terraform, your new habit) | Terraform দিয়ে টেকসই ট্রেইল
mkdir -p ~/notes-infra/security && cd ~/notes-infra/security
```

`main.tf`
```hcl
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

data "aws_caller_identity" "me" {}

resource "aws_s3_bucket" "trail" {
  bucket        = "cloudtrail-${data.aws_caller_identity.me.account_id}"
  force_destroy = true # lab only
}

resource "aws_s3_bucket_public_access_block" "trail" {
  bucket                  = aws_s3_bucket.trail.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_policy" "trail" {
  bucket = aws_s3_bucket.trail.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "AWSCloudTrailAclCheck"
        Effect    = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action    = "s3:GetBucketAcl"
        Resource  = aws_s3_bucket.trail.arn
      },
      {
        Sid       = "AWSCloudTrailWrite"
        Effect    = "Allow"
        Principal = { Service = "cloudtrail.amazonaws.com" }
        Action    = "s3:PutObject"
        Resource  = "${aws_s3_bucket.trail.arn}/AWSLogs/${data.aws_caller_identity.me.account_id}/*"
        Condition = { StringEquals = { "s3:x-amz-acl" = "bucket-owner-full-control" } }
      }
    ]
  })
}

resource "aws_cloudtrail" "main" {
  name                          = "org-audit"
  s3_bucket_name                = aws_s3_bucket.trail.id
  is_multi_region_trail         = true
  include_global_service_events = true
  enable_log_file_validation    = true # tamper detection | টেম্পার শনাক্তকরণ
  depends_on                    = [aws_s3_bucket_policy.trail]
}

resource "aws_guardduty_detector" "main" {
  enable = true
}

resource "aws_accessanalyzer_analyzer" "account" {
  analyzer_name = "account-analyzer"
  type          = "ACCOUNT"
}

resource "aws_s3_account_public_access_block" "account" {
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_ebs_encryption_by_default" "on" {
  enabled = true # every new EBS volume encrypted | প্রতিটি নতুন EBS এনক্রিপ্টেড
}
```

```bash
terraform init && terraform apply
```

**English:** Six resources give you an account-wide audit trail, threat detection, an external-access analyzer, a public-bucket kill switch and default disk encryption. This is your **security baseline**. In real organizations it's applied to every account automatically (Control Tower / Account Factory for Terraform).
**বাংলা:** ছয়টি রিসোর্সে পেলেন অডিট ট্রেইল, হুমকি শনাক্তকরণ, বাহ্যিক অ্যাক্সেস বিশ্লেষক, পাবলিক বাকেট ব্লক ও ডিফল্ট ডিস্ক এনক্রিপশন — এটাই **সিকিউরিটি বেসলাইন**।

### Part 2: GuardDuty sample findings | পর্ব ২: GuardDuty নমুনা ফাইন্ডিং

```bash
DET=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)
aws guardduty create-sample-findings --detector-id $DET \
  --finding-types "CryptoCurrency:EC2/BitcoinTool.B!DNS" "UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS"
aws guardduty list-findings --detector-id $DET --max-results 5
# Console → GuardDuty → Findings: read what each one means and its remediation
# 💡 Wire findings → EventBridge → SNS (Day 069) to get alerted | এলার্ট পেতে EventBridge → SNS
```

### Part 3: Access Analyzer | পর্ব ৩: Access Analyzer

```bash
aws accessanalyzer list-findings --analyzer-arn \
  "arn:aws:access-analyzer:$AWS_REGION:$ACCOUNT_ID:analyzer/account-analyzer" \
  --query 'findings[].[resourceType,resource,status]' --output table
# Shows e.g. the OIDC roles from Day 076 (trusted by an external identity provider): review & archive if intended
```

### Part 4: Secrets the right way | পর্ব ৪: সঠিকভাবে সিক্রেট

| Option | Cost | Rotation | Use for |
|--------|------|----------|---------|
| **SSM Parameter Store** `SecureString` | Standard tier free | Manual / custom | Config + simple secrets |
| **Secrets Manager** | Per secret per month + API calls | ✅ Built-in (RDS, etc.) | DB credentials, API keys needing rotation |

```bash
aws ssm put-parameter --name /notes/dev/ghcr_token --type SecureString --value "ghp_example_not_real"
aws ssm get-parameter --name /notes/dev/ghcr_token --with-decryption --query Parameter.Value --output text
# Grant an instance role: ssm:GetParameter on arn:aws:ssm:REGION:ACCOUNT:parameter/notes/dev/*
aws ssm delete-parameter --name /notes/dev/ghcr_token
```

### Part 5: Scan your account with Prowler | পর্ব ৫: Prowler দিয়ে স্ক্যান

```bash
pipx install prowler
prowler aws --region ap-south-1 --severity critical high --output-formats html
# Opens: output/prowler-output-*.html, hundreds of CIS / AWS FSBP checks with remediation
```

**English:** Pick the **top 5** critical/high findings and fix them (or document why they're accepted). Re-run to prove it.
**বাংলা:** শীর্ষ ৫টি critical/high ফাইন্ডিং ঠিক করুন (বা কেন গ্রহণযোগ্য তা লিখুন) — আবার চালিয়ে প্রমাণ করুন।

### Part 6: Well-Architected review of notes-stack | পর্ব ৬: notes-stack-এর Well-Architected পর্যালোচনা

**English:** Open **AWS Well-Architected Tool** → Define workload "notes-stack" → answer the **Security** and **Reliability** pillar questions for your Day 040 single-VM design. Note the "high risk issues" it reports. Tomorrow's project fixes most of them.
**বাংলা:** **Well-Architected Tool**-এ "notes-stack" ওয়ার্কলোড তৈরি করে Day 040-এর একক-VM ডিজাইনের জন্য Security ও Reliability প্রশ্নের উত্তর দিন — "high risk" সমস্যাগুলো লিখুন; আগামীকালের প্রজেক্ট বেশিরভাগ ঠিক করবে।

### 🧹 Cleanup (optional: the baseline is worth keeping) | ক্লিনআপ (ঐচ্ছিক)

```bash
cd ~/notes-infra/security
# Keep: CloudTrail, Access Analyzer, Block Public Access, EBS encryption (≈ free)
# Remove GuardDuty after the trial if on a tight budget | বাজেট কম হলে GuardDuty সরান
terraform destroy -target=aws_guardduty_detector.main
```

---

## ✅ Exercises | অনুশীলন

1. Add an EventBridge rule: GuardDuty finding with severity ≥ 7 → SNS email (Terraform). | উচ্চ তীব্রতার ফাইন্ডিং-এ ইমেইল।
2. Add an AWS Config managed rule `restricted-ssh` and `s3-bucket-public-read-prohibited`. | Config নিয়ম যোগ করুন।
3. Put **AWS WAF** with the AWS managed Core Rule Set in front of the Day 067 ALB. | ALB-এর সামনে WAF।
4. Write a one-page incident runbook: "AWS access key leaked on GitHub". | কী ফাঁসের রানবুক লিখুন।

<details><summary>💡 Hint for 4 | ৪-এর ইঙ্গিত</summary>

1. **Deactivate** the key immediately (`aws iam update-access-key --status Inactive`), then delete it
2. Check **CloudTrail** for actions by that key since the leak (`lookup-events --lookup-attributes AttributeKey=AccessKeyId,...`)
3. Look for new IAM users/keys/roles, EC2 in unusual regions, Lambda functions. Remove them
4. Rotate any secrets the key could read
5. Check the bill and open an AWS Support case
6. Remove the key from Git history (`git filter-repo`) and enable secret scanning / push protection
7. Postmortem: why was a long-lived key used at all?
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Name the six pillars of the Well-Architected Framework. | ছয় স্তম্ভের নাম বলুন।
2. What is an SCP and how is it different from an IAM policy? | SCP বনাম IAM পলিসি?
3. What does CloudTrail record, and how do you protect the logs? | CloudTrail কী রেকর্ড করে?
4. Secrets Manager vs Parameter Store? | পার্থক্য?
5. A developer's access key was leaked. What do you do in the first 15 minutes? | প্রথম ১৫ মিনিটে কী করবেন?

## 📚 Resources | রিসোর্স

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [Prowler](https://github.com/prowler-cloud/prowler)
- [SCP examples](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_examples.html)

---

[⬅️ Day 078](day-078-finops-cost.md) | [🏠 Home](../README.md) | [Day 080 ➡️](day-080-month4-project.md)
