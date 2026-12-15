# Day 067: Load Balancers & Auto Scaling | দিন ৬৭: লোড ব্যালান্সার ও অটো স্কেলিং

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3-4 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 066](day-066-rds-dynamodb.md) | [🏠 Home](../README.md) | [Day 068 ➡️](day-068-route53-acm.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Compare ALB, NLB and GWLB | ALB, NLB ও GWLB তুলনা
- Configure listeners, target groups and health checks | লিসেনার, টার্গেট গ্রুপ ও হেলথ চেক
- Build launch templates and Auto Scaling groups with target tracking | লঞ্চ টেমপ্লেট ও অটো স্কেলিং গ্রুপ
- Watch self-healing and scale-out happen live | স্বয়ংক্রিয় নিরাময় ও স্কেল-আউট দেখা

---

## ⚖️ 1. Elastic Load Balancing | ইলাস্টিক লোড ব্যালান্সিং

**English:** On Day 015 you ran your own HAProxy/Nginx load balancer. AWS **ELB** is a managed, highly available version that spans multiple AZs, scales automatically and integrates with Auto Scaling, ACM certificates and WAF.
**বাংলা:** Day 015-এ নিজে HAProxy/Nginx চালিয়েছিলেন। AWS **ELB** হলো ম্যানেজড সংস্করণ — একাধিক AZ জুড়ে, স্বয়ংক্রিয় স্কেল, Auto Scaling, ACM ও WAF-এর সাথে যুক্ত।

| Type | Layer | Best for (EN) | উপযুক্ত (বাংলা) |
|------|-------|---------------|-----------------|
| **ALB** (Application) | L7 HTTP/HTTPS/gRPC | Web apps, path/host routing, microservices | ওয়েব অ্যাপ ⭐ |
| **NLB** (Network) | L4 TCP/UDP/TLS | Extreme performance, static IPs, non-HTTP | উচ্চ পারফরম্যান্স, TCP |
| **GWLB** (Gateway) | L3 | Inline firewalls/appliances | ফায়ারওয়াল অ্যাপ্লায়েন্স |

```mermaid
flowchart LR
    U["👥 Users"] --> L
    subgraph ALB["⚖️ ALB (in public subnets, 2+ AZs)"]
        L["Listener :80 / :443"] --> R{"Rules"}
    end
    R -- "path /api/*" --> TG1["🎯 TG api :8000<br/>health: /health"]
    R -- "default" --> TG2["🎯 TG web :8080<br/>health: /"]
    TG1 --> A1["api i-1"] & A2["api i-2"]
    TG2 --> W1["web i-3"] & W2["web i-4"]
```

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| **Listener** | Port + protocol the LB accepts (80, 443) | LB কোন পোর্টে শোনে |
| **Rule** | Condition (path, host, header) → action (forward, redirect, fixed response) | শর্ত → কাজ |
| **Target group** | Set of targets (instances, IPs, Lambda) + health check | টার্গেটের দল + হেলথ চেক |
| **Health check** | Unhealthy targets get no traffic | অসুস্থ টার্গেটে ট্রাফিক যায় না |
| **Deregistration delay** | Connection draining before removing a target (default 300 s) | সরানোর আগে কানেকশন শেষ করা |

## 📈 2. Auto Scaling Groups (ASG) | অটো স্কেলিং গ্রুপ

```mermaid
flowchart TB
    LT["📄 Launch template v3<br/>AMI, type, SG, role, user data"] --> ASG
    subgraph ASG["📈 ASG notes-web: min 2 · desired 2 · max 4 · 2 AZs"]
        I1["i-a (AZ a)"] & I2["i-b (AZ b)"]
    end
    CW["📊 CloudWatch: avg CPU"] --> POL{"🎯 Target tracking<br/>keep CPU ≈ 50%"}
    POL -- "CPU 80% → +instances" --> ASG
    POL -- "CPU 10% → −instances" --> ASG
    ELB["⚖️ ALB health checks"] -- "unhealthy → replace" --> ASG
```

| Feature | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **Launch template** | Versioned recipe for instances | ইনস্ট্যান্সের রেসিপি (ভার্সনযুক্ত) |
| **min / desired / max** | Capacity bounds | ক্ষমতার সীমা |
| **Self-healing** | Replaces failed/unhealthy instances automatically | স্বয়ংক্রিয় প্রতিস্থাপন |
| **Target tracking** | "Keep metric at X" (CPU 50%, requests/target 1000) ⭐ | মেট্রিক X-এ রাখা |
| **Step / scheduled / predictive** | Other scaling policy types | অন্যান্য পলিসি |
| **Instance refresh** | Rolling replacement after a template change (Day 052!) | রোলিং প্রতিস্থাপন |
| **Mixed instances + Spot** | Cheaper capacity (Day 078) | সস্তা ক্ষমতা |

**English:** With an ASG, servers are **cattle, not pets**. Any instance can die, and a new one boots from the template. That only works if instances are **stateless**: data lives in RDS/S3, sessions in Redis/DynamoDB, and config in user data, SSM or the image.
**বাংলা:** ASG-তে সার্ভার "**পোষা প্রাণী নয়, পশুপাল**" — যেকোনোটি মরে যেতে পারে, টেমপ্লেট থেকে নতুনটি আসে। এজন্য ইনস্ট্যান্স **stateless** হতে হবে — ডেটা RDS/S3-এ, সেশন Redis-এ।

---

## 🛠️ Hands-on Lab: Self-healing, Auto-scaling Web Tier | হাতে-কলমে: স্বয়ংক্রিয় স্কেলিং ওয়েব স্তর

> 💰 ALB (~$0.02+/h + LCU) + 2–4 × `t3.micro`. **About 1–2 hours of lab time, then clean up.**
> ল্যাব শেষে অবশ্যই ক্লিনআপ।

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID Name=default-for-az,Values=true \
  --query 'Subnets[0:3].SubnetId' --output text)
```

### Step 1: Security groups (layered) | ধাপ ১: স্তরভিত্তিক SG

```bash
ALB_SG=$(aws ec2 create-security-group --group-name lab-alb-sg --description alb --vpc-id $VPC_ID --query GroupId --output text)
WEB_SG=$(aws ec2 create-security-group --group-name lab-web-sg --description web --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $WEB_SG --protocol tcp --port 80 --source-group $ALB_SG  # only from ALB
```

### Step 2: Launch template | ধাপ ২: লঞ্চ টেমপ্লেট

`web-user-data.sh`
```bash
#!/bin/bash
set -eux
apt-get update -qq && apt-get install -y -qq nginx stress-ng
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
md() { curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/$1"; }
echo "<h1>$(md instance-id) · $(md placement/availability-zone)</h1>" > /var/www/html/index.html
echo ok > /var/www/html/health
```

```bash
cat > lt.json <<EOF
{
  "ImageId": "resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id",
  "InstanceType": "t3.micro",
  "SecurityGroupIds": ["$WEB_SG"],
  "IamInstanceProfile": { "Name": "notes-ec2-profile" },
  "MetadataOptions": { "HttpTokens": "required" },
  "UserData": "$(base64 -w0 web-user-data.sh)",
  "TagSpecifications": [{ "ResourceType": "instance",
    "Tags": [{ "Key": "Name", "Value": "asg-web" }, { "Key": "Project", "Value": "course" }] }]
}
EOF
aws ec2 create-launch-template --launch-template-name web-lt --launch-template-data file://lt.json
```

### Step 3: Target group + ALB + listener | ধাপ ৩: টার্গেট গ্রুপ, ALB ও লিসেনার

```bash
TG_ARN=$(aws elbv2 create-target-group --name web-tg --protocol HTTP --port 80 --vpc-id $VPC_ID \
  --health-check-path /health --health-check-interval-seconds 10 --healthy-threshold-count 2 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)
aws elbv2 modify-target-group-attributes --target-group-arn $TG_ARN \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30

read ALB_ARN ALB_DNS < <(aws elbv2 create-load-balancer --name web-alb --type application \
  --subnets $SUBNETS --security-groups $ALB_SG \
  --query 'LoadBalancers[0].[LoadBalancerArn,DNSName]' --output text)
aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN
echo "http://$ALB_DNS"
```

### Step 4: Auto Scaling group + target tracking | ধাপ ৪: ASG ও টার্গেট ট্র্যাকিং

```bash
aws autoscaling create-auto-scaling-group --auto-scaling-group-name web-asg \
  --launch-template LaunchTemplateName=web-lt,Version='$Latest' \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$(echo $SUBNETS | tr ' ' ',')" \
  --target-group-arns $TG_ARN \
  --health-check-type ELB --health-check-grace-period 120 \
  --tags Key=Project,Value=course,PropagateAtLaunch=true

aws autoscaling put-scaling-policy --auto-scaling-group-name web-asg \
  --policy-name cpu50 --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ASGAverageCPUUtilization"},
    "TargetValue": 50.0
  }'
```

### Step 5: Watch load balancing | ধাপ ৫: লোড ব্যালান্সিং দেখুন

```bash
aws elbv2 describe-target-health --target-group-arn $TG_ARN \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]' --output table    # wait for "healthy"
for i in $(seq 10); do curl -s "http://$ALB_DNS/"; echo; done      # alternates between instances/AZs ✅
```

### Step 6: Self-healing | ধাপ ৬: স্বয়ংক্রিয় নিরাময়

```bash
VICTIM=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].Instances[0].InstanceId' --output text)
aws ec2 terminate-instances --instance-ids $VICTIM          # 💥 simulate a crash | ক্র্যাশ অনুকরণ
watch -n 10 "aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].Instances[].[InstanceId,LifecycleState,HealthStatus]' --output text"
# → a replacement launches within ~1 minute | ~১ মিনিটে নতুন ইনস্ট্যান্স
```

**English:** In another terminal, keep the `curl` loop running. The site never goes down, because the ALB stops routing to the dead instance immediately.
**বাংলা:** অন্য টার্মিনালে `curl` লুপ চালু রাখুন — সাইট কখনো বন্ধ হয় না; ALB মৃত ইনস্ট্যান্সে ট্রাফিক পাঠানো বন্ধ করে।

### Step 7: Scale out under load | ধাপ ৭: লোডে স্কেল-আউট

```bash
# Burn CPU on all current instances for 10 minutes | সব ইনস্ট্যান্সে ১০ মিনিট CPU লোড
IDS=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names web-asg \
  --query 'AutoScalingGroups[0].Instances[].InstanceId' --output text)
aws ssm send-command --instance-ids $IDS --document-name AWS-RunShellScript \
  --parameters 'commands=["stress-ng --cpu 0 --timeout 600s >/dev/null 2>&1 &"]'

aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-items 5 \
  --query 'Activities[].[StartTime,Description]' --output table
# After ~3-5 min: "Launching a new EC2 instance" (desired 2 → 3/4) 📈
# After stress ends + cooldown (~15 min): scale-in back to 2 📉
```

### Step 8 (bonus): Instance refresh = rolling deploy | বোনাস: রোলিং ডিপ্লয়

```bash
sed -i 's|<h1>|<h1>v2 · |' web-user-data.sh
aws ec2 create-launch-template-version --launch-template-name web-lt --source-version 1 \
  --launch-template-data "{\"UserData\":\"$(base64 -w0 web-user-data.sh)\"}"
aws autoscaling start-instance-refresh --auto-scaling-group-name web-asg \
  --preferences '{"MinHealthyPercentage": 50, "InstanceWarmup": 120}'
# curl loop: v2 appears gradually, with zero downtime | ধীরে ধীরে v2, শূন্য ডাউনটাইম
```

### 🧹 Cleanup | ক্লিনআপ

```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name web-asg --force-delete
aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN
aws elbv2 wait load-balancers-deleted --load-balancer-arns $ALB_ARN
sleep 30; aws elbv2 delete-target-group --target-group-arn $TG_ARN
aws ec2 delete-launch-template --launch-template-name web-lt
# wait until ASG instances are terminated, then | ইনস্ট্যান্স মুছে গেলে
aws ec2 delete-security-group --group-id $WEB_SG
aws ec2 delete-security-group --group-id $ALB_SG
```

---

## ✅ Exercises | অনুশীলন

1. Add a listener rule: `/api/*` → a second target group. | `/api/*`-এর জন্য দ্বিতীয় টার্গেট গ্রুপ।
2. Replace the CPU policy with `ALBRequestCountPerTarget` (needs `ResourceLabel`). Which is better for a web app? | রিকোয়েস্ট-ভিত্তিক স্কেলিং।
3. Add a **scheduled action** that sets min=0 at night for a dev environment. | রাতে ডেভ বন্ধ।
4. Make the ASG use a mixed instances policy with 50% Spot. | ৫০% Spot।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. ALB vs NLB: when do you use each? | ALB বনাম NLB?
2. What happens when an instance in an ASG fails its ELB health check? | হেলথ চেক ফেল করলে?
3. Explain target tracking scaling. | টার্গেট ট্র্যাকিং ব্যাখ্যা করুন।
4. Why must instances in an ASG be stateless? | কেন stateless?
5. How do you roll out a new AMI to an ASG with zero downtime? | শূন্য ডাউনটাইমে নতুন AMI?

## 📚 Resources | রিসোর্স

- [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html)

---

[⬅️ Day 066](day-066-rds-dynamodb.md) | [🏠 Home](../README.md) | [Day 068 ➡️](day-068-route53-acm.md)
