# Day 078: Cloud Cost Management (FinOps) | দিন ৭৮: ক্লাউড খরচ ব্যবস্থাপনা (FinOps)

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 077](day-077-azure-gcp.md) | [🏠 Home](../README.md) | [Day 079 ➡️](day-079-cloud-security-well-architected.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand FinOps: inform → optimize → operate | FinOps বোঝা
- Read your bill with Cost Explorer and allocate it with tags | Cost Explorer ও ট্যাগ দিয়ে খরচ বণ্টন
- Find waste: idle, unattached, oversized and forgotten resources | অপচয় খোঁজা
- Apply savings levers: rightsizing, Graviton, Spot, Savings Plans, schedules | সাশ্রয়ের কৌশল
- Show cost in pull requests (Infracost) | PR-এ খরচ দেখানো

---

## 💰 1. What is FinOps? | FinOps কী?

**English:** In the cloud, **every engineer is a buyer**. A `terraform apply` can spend thousands of dollars. **FinOps** is the practice of making engineering, finance and business **share responsibility** for cloud spend. The goal is **value per dollar**, not just lower bills.
**বাংলা:** ক্লাউডে **প্রতিটি ইঞ্জিনিয়ারই ক্রেতা** — একটি `terraform apply` হাজার ডলার খরচ করতে পারে। **FinOps** হলো ইঞ্জিনিয়ারিং, ফাইন্যান্স ও ব্যবসাকে ক্লাউড খরচে **যৌথভাবে দায়িত্বশীল** করার চর্চা — লক্ষ্য শুধু কম বিল নয়, **প্রতি ডলারে মূল্য**।

```mermaid
flowchart LR
    I["👁️ INFORM<br/>visibility, tags, allocation,<br/>budgets, unit cost"] --> O["⚙️ OPTIMIZE<br/>rightsizing, commitments,<br/>Spot, cleanup"] --> P["🔁 OPERATE<br/>policies, automation,<br/>cost in CI, reviews"] --> I
```

**Unit economics | একক অর্থনীতি:** track cost **per business unit**, e.g. "$ per 1,000 notes created" or "$ per active user". If cost grows but cost-per-user falls, that's healthy growth.
**বাংলা:** খরচ বাড়লেও প্রতি-ইউজার খরচ কমলে সেটি সুস্থ প্রবৃদ্ধি।

## 🔎 2. Where Cloud Money Goes | ক্লাউডের টাকা কোথায় যায়

| Category | Typical waste (EN) | সাধারণ অপচয় (বাংলা) | Fix |
|----------|--------------------|----------------------|-----|
| **Compute** | Oversized/idle instances, dev running 24/7 | বড়/অলস ইনস্ট্যান্স | Rightsize, schedules, Graviton, Spot, Savings Plans |
| **Storage** | Unattached EBS, old snapshots/AMIs, gp2, no lifecycle | অব্যবহৃত ডিস্ক | Delete, gp3, S3 lifecycle |
| **Network** | **NAT Gateway data**, cross-AZ & internet egress, public IPv4 | NAT ও ডেটা ট্রান্সফার | VPC endpoints, CDN, keep traffic in-AZ |
| **Databases** | Oversized RDS, Multi-AZ on dev | বড় RDS | Rightsize, single-AZ dev, Aurora Serverless |
| **Logs/observability** | Logs kept forever, debug logging in prod | চিরকাল লগ রাখা | Retention, sampling, levels |
| **Forgotten** | Lab resources, old load balancers, test accounts | ভুলে যাওয়া রিসোর্স | Tags + TTL + cleanup automation |

### Savings levers | সাশ্রয়ের কৌশল

| Lever | Savings | Effort | Risk |
|-------|---------|--------|------|
| Delete waste | 100% of that item | Low | Low (verify first!) |
| Schedules (stop dev nights/weekends) | ~65% of dev compute | Low | Low |
| Rightsizing (Compute Optimizer) | 20–50% | Medium | Medium (test performance) |
| Graviton (`t4g`, `m7g`, `c7g`) | ~20% price-performance | Low–Medium (ARM images, Day 035 multi-arch!) | Low |
| Spot | up to ~90% | Medium (interruption-tolerant) | Medium |
| Savings Plans / Reserved | up to ~72% | Low (but it's a commitment) | Financial: buy for the **steady baseline** only |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
```

### Part 1: Read the bill | পর্ব ১: বিল পড়ুন

```bash
# Cost by service, this month (Cost Explorer API: ~$0.01 per request) | সার্ভিস অনুযায়ী খরচ
START=$(date +%Y-%m-01); END=$(date -d tomorrow +%F)
aws ce get-cost-and-usage --time-period Start=$START,End=$END \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --query 'ResultsByTime[0].Groups[].[Keys[0],Metrics.UnblendedCost.Amount]' --output text |
  awk '$NF>0.001' | sort -t$'\t' -k2 -nr | head -15

# Daily trend | দৈনিক প্রবণতা
aws ce get-cost-and-usage --time-period Start=$START,End=$END --granularity DAILY --metrics UnblendedCost \
  --query 'ResultsByTime[].[TimePeriod.Start,Total.UnblendedCost.Amount]' --output text
```

Also explore the console: **Billing → Cost Explorer** (group by Service, Usage type, Region, Tag). | কনসোলেও দেখুন।

### Part 2: Cost allocation tags | পর্ব ২: কস্ট অ্যালোকেশন ট্যাগ

**English:** Your Terraform `default_tags` (`Project`, `Env`, `ManagedBy`) only appear in billing **after you activate them**.
**বাংলা:** Terraform-এর `default_tags` বিলিং-এ দেখা যায় শুধু **অ্যাক্টিভেট করার পরে**।

```bash
aws ce list-cost-allocation-tags --status Inactive --query 'CostAllocationTags[].TagKey'
aws ce update-cost-allocation-tags-status --cost-allocation-tags-status \
  TagKey=Project,Status=Active TagKey=Env,Status=Active
# Data appears within ~24h → group Cost Explorer by tag "Env" | ~২৪ ঘণ্টায় ডেটা আসে
```

**Tagging policy (write it down, enforce it in Terraform/CI) | ট্যাগিং নীতি:**

| Tag | Example | Why |
|-----|---------|-----|
| `Project` | `notes` | Who pays | কে খরচ বহন করবে |
| `Env` | `dev` / `prod` | Separate prod from experiments |
| `Owner` | `team-platform` | Who to ask before deleting |
| `ManagedBy` | `terraform` | Don't hand-edit |
| `ExpiresOn` | `2026-12-31` | Auto-cleanup of temporary things |

### Part 3: Waste hunter script | পর্ব ৩: অপচয় খোঁজার স্ক্রিপ্ট

`cost-hunt.sh`
```bash
#!/bin/bash
# Find common waste in one region | একটি রিজিয়নে সাধারণ অপচয় খুঁজুন
set -euo pipefail
R=${AWS_REGION:-ap-south-1}
echo "🔎 Region: $R"

echo -e "\n💾 Unattached EBS volumes | অসংযুক্ত EBS:"
aws ec2 describe-volumes --region $R --filters Name=status,Values=available \
  --query 'Volumes[].[VolumeId,Size,VolumeType,CreateTime]' --output table

echo -e "\n🐢 gp2 volumes (switch to gp3: ~20% cheaper) | gp2 → gp3:"
aws ec2 describe-volumes --region $R --filters Name=volume-type,Values=gp2 \
  --query 'Volumes[].[VolumeId,Size]' --output text

echo -e "\n🌐 Unassociated Elastic IPs | অব্যবহৃত EIP:"
aws ec2 describe-addresses --region $R --query 'Addresses[?AssociationId==null].[PublicIp,AllocationId]' --output text

echo -e "\n📸 Snapshots older than 90 days | ৯০ দিনের পুরনো স্ন্যাপশট:"
CUTOFF=$(date -d '-90 days' +%F)
aws ec2 describe-snapshots --region $R --owner-ids self \
  --query "Snapshots[?StartTime<'$CUTOFF'].[SnapshotId,VolumeSize,StartTime]" --output text

echo -e "\n🛑 Stopped instances (EBS still billed) | বন্ধ ইনস্ট্যান্স:"
aws ec2 describe-instances --region $R --filters Name=instance-state-name,Values=stopped \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,Tags[?Key==`Name`]|[0].Value]' --output text

echo -e "\n⚖️ Load balancers (check for zero healthy targets) | লোড ব্যালান্সার:"
aws elbv2 describe-load-balancers --region $R --query 'LoadBalancers[].[LoadBalancerName,CreatedTime]' --output text

echo -e "\n🔁 NAT gateways (~\$30+/month each) | NAT গেটওয়ে:"
aws ec2 describe-nat-gateways --region $R --filter Name=state,Values=available \
  --query 'NatGateways[].[NatGatewayId,SubnetId,CreateTime]' --output text

echo -e "\n🏷️ Running instances missing an Owner tag | Owner ট্যাগ নেই:"
aws ec2 describe-instances --region $R --filters Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[?!not_null(Tags[?Key==`Owner`].Value | [0])].InstanceId' --output text

echo -e "\n📜 Log groups without retention | রিটেনশনহীন লগ গ্রুপ:"
aws logs describe-log-groups --region $R --query 'logGroups[?!retentionInDays].[logGroupName,storedBytes]' --output text
```

```bash
chmod +x cost-hunt.sh && ./cost-hunt.sh
# Run it across all regions you use | ব্যবহৃত সব রিজিয়নে চালান
for r in ap-south-1 us-east-1; do AWS_REGION=$r ./cost-hunt.sh; done
```

> 🧪 Make it a scheduled GitHub Action (OIDC read-only role from Day 076) that posts results weekly. That's FinOps "operate".
> সাপ্তাহিক GitHub Action বানান — এটাই FinOps "operate"।

### Part 4: Cost anomaly detection | পর্ব ৪: অস্বাভাবিক খরচ শনাক্তকরণ

```bash
MON=$(aws ce create-anomaly-monitor --anomaly-monitor \
  '{"MonitorName":"services","MonitorType":"DIMENSIONAL","MonitorDimension":"SERVICE"}' --query MonitorArn --output text)
aws ce create-anomaly-subscription --anomaly-subscription "{
  \"SubscriptionName\":\"daily-anomalies\",\"MonitorArnList\":[\"$MON\"],
  \"Subscribers\":[{\"Type\":\"EMAIL\",\"Address\":\"you@example.com\"}],
  \"Frequency\":\"DAILY\",
  \"ThresholdExpression\":{\"Dimensions\":{\"Key\":\"ANOMALY_TOTAL_IMPACT_ABSOLUTE\",\"Values\":[\"5\"],\"MatchOptions\":[\"GREATER_THAN_OR_EQUAL\"]}}}"
```

### Part 5: Cost in pull requests (Infracost) | পর্ব ৫: PR-এ খরচ

```bash
curl -fsSL https://raw.githubusercontent.com/infracost/infracost/master/scripts/install.sh | sh
infracost auth login                       # free API key | ফ্রি API কী
cd ~/notes-infra/envs/dev
infracost breakdown --path .
#  module.network.aws_nat_gateway.this[0]   $32.85/mo + data   ← when enable_nat = true
#  module.web.aws_instance.web[0]           $8.47/mo
infracost diff --path . --compare-to infracost-base.json    # "+$41/month" in a PR comment
```

### Part 6: Dev schedules | পর্ব ৬: ডেভ সময়সূচি

```hcl
# Stop dev web servers at night: ASG scheduled actions (Asia/Dhaka) | রাতে ডেভ বন্ধ
resource "aws_autoscaling_schedule" "night" {
  scheduled_action_name  = "night-off"
  autoscaling_group_name = aws_autoscaling_group.app.name
  recurrence             = "0 21 * * MON-FRI"
  time_zone              = "Asia/Dhaka"
  min_size               = 0
  max_size               = 0
  desired_capacity       = 0
}

resource "aws_autoscaling_schedule" "morning" {
  scheduled_action_name  = "morning-on"
  autoscaling_group_name = aws_autoscaling_group.app.name
  recurrence             = "0 8 * * MON-FRI"
  time_zone              = "Asia/Dhaka"
  min_size               = 1
  max_size               = 2
  desired_capacity       = 1
}
```
> 9 PM–8 AM on weekdays plus weekends off ≈ **65% fewer dev compute hours**. | ডেভ কম্পিউটে ~৬৫% সাশ্রয়।

### 🧹 Cleanup | ক্লিনআপ

```bash
SUB=$(aws ce get-anomaly-subscriptions --query 'AnomalySubscriptions[0].SubscriptionArn' --output text)
aws ce delete-anomaly-subscription --subscription-arn "$SUB"
aws ce delete-anomaly-monitor --monitor-arn "$MON"
# Keep the cost allocation tags active (free) | ট্যাগ সক্রিয় রাখুন
```

---

## ✅ Exercises | অনুশীলন

1. Add a CI check (`conftest`/OPA or a simple `jq` on `terraform show -json`) that fails if any resource lacks `Owner`. | Owner ট্যাগ না থাকলে CI ফেল।
2. Enable **AWS Compute Optimizer** and read its recommendations after a few days. | Compute Optimizer চালু করুন।
3. Calculate the monthly cost of the Day 080 design in Pricing Calculator, then find three ways to cut it by 30% for a dev environment. | ৩০% কমানোর ৩টি উপায়।
4. Write a Lambda (Day 070) + EventBridge schedule that stops instances tagged `Env=dev` at 9 PM. | ডেভ ইনস্ট্যান্স বন্ধের Lambda।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is FinOps? | FinOps কী?
2. How would you reduce a cloud bill by 30% without hurting reliability? | নির্ভরযোগ্যতা না কমিয়ে ৩০% কমাবেন কীভাবে?
3. Savings Plans vs Spot: when do you use each? | কখন কোনটি?
4. Why are NAT Gateways often a surprise cost? How do you reduce it? | NAT কেন অপ্রত্যাশিত খরচ?
5. How do you allocate cloud costs to teams? | টিমে খরচ বণ্টন কীভাবে?

## 📚 Resources | রিসোর্স

- [FinOps Foundation](https://www.finops.org/introduction/what-is-finops/)
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
- [Infracost](https://www.infracost.io/docs/)

---

[⬅️ Day 077](day-077-azure-gcp.md) | [🏠 Home](../README.md) | [Day 079 ➡️](day-079-cloud-security-well-architected.md)
