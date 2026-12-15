# Day 069: CloudWatch & SNS | দিন ৬৯: CloudWatch ও SNS

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 068](day-068-route53-acm.md) | [🏠 Home](../README.md) | [Day 070 ➡️](day-070-lambda-api-gateway.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand CloudWatch metrics, namespaces, dimensions and statistics | মেট্রিক, নেমস্পেস, ডাইমেনশন
- Create alarms that notify via SNS email | SNS ইমেইলে অ্যালার্ম
- Ship container logs to CloudWatch Logs and query them with Logs Insights | লগ পাঠানো ও Logs Insights
- Publish custom metrics and react to events with EventBridge | কাস্টম মেট্রিক ও EventBridge

---

## 📊 1. CloudWatch Overview | CloudWatch পরিচিতি

**English:** **CloudWatch** is AWS's built-in observability service: **metrics** (numbers over time), **logs**, **alarms**, **dashboards**, and more (Synthetics, RUM, Application Signals). Month 6 goes deep on observability with Prometheus/Grafana. Today you learn the AWS-native basics every cloud engineer needs.
**বাংলা:** **CloudWatch** AWS-এর বিল্ট-ইন অবজার্ভেবিলিটি সার্ভিস — **মেট্রিক**, **লগ**, **অ্যালার্ম**, **ড্যাশবোর্ড**। মাস ৬-এ Prometheus/Grafana দিয়ে গভীরে যাবেন; আজ AWS-নেটিভ মৌলিক বিষয়।

```mermaid
flowchart LR
    subgraph SRC["Sources | উৎস"]
        EC2["🖥️ EC2 (CPU, network: free, 5 min)"]
        ALB["⚖️ ALB (5xx, latency)"]
        RDS["🗄️ RDS (connections, free storage)"]
        APP["🐳 App: docker awslogs / agent / put-metric-data"]
    end
    SRC --> M["📈 Metrics"] & L["📜 Logs"]
    M --> A{"🚨 Alarm<br/>CPU > 70% for 2×1 min"}
    L --> MF["🔎 Metric filter<br/>count 'ERROR'"] --> M
    L --> LI["🔍 Logs Insights queries"]
    A -- "ALARM / OK" --> SNS["📣 SNS topic"]
    SNS --> E["📧 Email"] & SL["💬 Slack/Chatbot"] & LA["λ Lambda (auto-remediate)"]
    EB["⚡ EventBridge rules<br/>(EC2 state change, schedules)"] --> SNS
```

| Concept | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **Namespace** | Group of metrics (`AWS/EC2`, `AWS/ApplicationELB`, `Notes/App`) | মেট্রিকের গ্রুপ |
| **Dimension** | Key/value identifying a series (`InstanceId=i-123`) | সিরিজ শনাক্তকারী |
| **Statistic** | Average, Sum, Min, Max, p99 | পরিসংখ্যান |
| **Period** | Aggregation window (60 s, 300 s) | সময়কাল |
| **Alarm states** | `OK`, `ALARM`, `INSUFFICIENT_DATA` | অ্যালার্মের অবস্থা |
| **Log group / stream** | App-level container / one source (e.g. container ID) | লগ গ্রুপ / স্ট্রিম |
| **Retention** | How long logs are kept. **Default = never expire** 💸 | কতদিন লগ রাখা হবে |

> ⚠️ **EC2 doesn't report memory or disk usage** by default (the hypervisor can't see inside the OS). You need the **CloudWatch agent** for that.
> EC2 ডিফল্টভাবে মেমরি/ডিস্ক রিপোর্ট করে না — **CloudWatch agent** লাগে।

## 📣 2. SNS (Simple Notification Service) | এসএনএস

**English:** **SNS** is pub/sub messaging. Publishers send to a **topic**, and every **subscriber** gets a copy: email, SMS, HTTPS webhooks, Lambda or SQS queues. It's the glue between alarms and humans or automation.
**বাংলা:** **SNS** pub/sub মেসেজিং — প্রকাশক **টপিকে** পাঠায়, প্রতিটি **সাবস্ক্রাইবার** কপি পায় (ইমেইল, SMS, webhook, Lambda, SQS)। অ্যালার্ম আর মানুষ/অটোমেশনের মধ্যে সংযোগ।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
EMAIL="you@example.com"
```

### Step 1: SNS topic + email | ধাপ ১: SNS টপিক ও ইমেইল

```bash
TOPIC=$(aws sns create-topic --name course-alerts --query TopicArn --output text)
aws sns subscribe --topic-arn $TOPIC --protocol email --notification-endpoint "$EMAIL"
# 📧 Click "Confirm subscription" in your inbox! | ইনবক্সে কনফার্ম করুন!
aws sns publish --topic-arn $TOPIC --subject "Test" --message "Hello from SNS 👋"
```

### Step 2: An instance that ships Docker logs | ধাপ ২: Docker লগ পাঠানো ইনস্ট্যান্স

```bash
# Allow the instance role to write logs & metrics | রোলকে লগ ও মেট্রিক লেখার অনুমতি
aws iam attach-role-policy --role-name notes-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
aws logs create-log-group --log-group-name /course/notes
aws logs put-retention-policy --log-group-name /course/notes --retention-in-days 7    # 💸 always set!

cat > cw-user-data.sh <<'EOF'
#!/bin/bash
set -eux
curl -fsSL https://get.docker.com | sh
apt-get install -y -qq stress-ng
REGION=$(curl -s -H "X-aws-ec2-metadata-token: $(curl -sX PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')" \
  http://169.254.169.254/latest/meta-data/placement/region)
docker run -d --name web -p 80:80 --restart unless-stopped \
  --log-driver awslogs \
  --log-opt awslogs-region=$REGION \
  --log-opt awslogs-group=/course/notes \
  --log-opt awslogs-stream=web-$(hostname) \
  nginx:1.27-alpine
EOF

VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SG=$(aws ec2 create-security-group --group-name cw-lab-sg --description cw --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 80 --cidr 0.0.0.0/0
IID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --instance-type t3.micro --security-group-ids $SG --iam-instance-profile Name=notes-ec2-profile \
  --metadata-options HttpTokens=required --monitoring Enabled=true \
  --user-data file://cw-user-data.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=cw-lab},{Key=Project,Value=course}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids $IID
IP=$(aws ec2 describe-instances --instance-ids $IID --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

# Generate traffic incl. 404 errors | ৪০৪ সহ ট্রাফিক তৈরি
for i in $(seq 50); do curl -s -o /dev/null "http://$IP/"; curl -s -o /dev/null "http://$IP/missing-$i"; done
aws logs tail /course/notes --since 10m | tail -5
```

> `--monitoring Enabled=true` = **detailed monitoring** (1-minute metrics, small extra cost). The default is 5-minute.
> ডিটেইলড মনিটরিং = ১ মিনিটের মেট্রিক (সামান্য খরচ)।

### Step 3: Logs Insights | ধাপ ৩: Logs Insights

```bash
QID=$(aws logs start-query --log-group-name /course/notes \
  --start-time $(( $(date +%s) - 3600 )) --end-time $(date +%s) \
  --query-string 'fields @timestamp, @message
    | parse @message /"(?<method>\w+) (?<path>\S+) HTTP\/[\d.]+" (?<status>\d{3})/
    | stats count() as hits by status
    | sort hits desc' --query queryId --output text)
sleep 5; aws logs get-query-results --query-id $QID --query 'results' --output json
#  status 200 → 50, status 404 → 50
```

### Step 4: Metric filter: turn log lines into a metric | ধাপ ৪: লগ থেকে মেট্রিক

```bash
aws logs put-metric-filter --log-group-name /course/notes --filter-name http-404 \
  --filter-pattern '" 404 "' \
  --metric-transformations metricName=Http404Count,metricNamespace=Notes/App,metricValue=1,defaultValue=0
```

### Step 5: Alarms → SNS | ধাপ ৫: অ্যালার্ম → SNS

```bash
# High CPU: average > 70% for 2 consecutive minutes | ২ মিনিট CPU > ৭০%
aws cloudwatch put-metric-alarm --alarm-name cw-lab-high-cpu \
  --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=$IID \
  --statistic Average --period 60 --evaluation-periods 2 --threshold 70 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions $TOPIC --ok-actions $TOPIC --treat-missing-data notBreaching

# Too many 404s: > 20 in 5 min | ৫ মিনিটে ২০টির বেশি ৪০৪
aws cloudwatch put-metric-alarm --alarm-name cw-lab-404-spike \
  --namespace Notes/App --metric-name Http404Count \
  --statistic Sum --period 300 --evaluation-periods 1 --threshold 20 \
  --comparison-operator GreaterThanThreshold --alarm-actions $TOPIC --treat-missing-data notBreaching

# Trigger the CPU alarm | CPU অ্যালার্ম চালু করুন
aws ssm send-command --instance-ids $IID --document-name AWS-RunShellScript \
  --parameters 'commands=["stress-ng --cpu 0 --timeout 300s >/dev/null 2>&1 &"]'
aws cloudwatch describe-alarms --alarm-names cw-lab-high-cpu --query 'MetricAlarms[0].StateValue'
# ~3 min later: ALARM → 📧 email; after stress ends: OK → 📧 email
```

### Step 6: Custom metric from your app/script | ধাপ ৬: কাস্টম মেট্রিক

```bash
# e.g. a cron job reporting the number of notes | যেমন নোটের সংখ্যা রিপোর্ট
aws cloudwatch put-metric-data --namespace Notes/App --metric-name NotesTotal \
  --dimensions Env=dev --value 42 --unit Count
aws cloudwatch list-metrics --namespace Notes/App
```

### Step 7: EventBridge: react to events | ধাপ ৭: EventBridge

```bash
# Notify when ANY instance stops or terminates | কোনো ইনস্ট্যান্স বন্ধ হলে নোটিফাই
aws events put-rule --name ec2-state-change --event-pattern '{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped", "terminated"] } }'
aws events put-targets --rule ec2-state-change --targets "Id=sns,Arn=$TOPIC"
# Allow EventBridge to publish to the topic | EventBridge-কে প্রকাশের অনুমতি
aws sns set-topic-attributes --topic-arn $TOPIC --attribute-name Policy --attribute-value "{
  \"Version\":\"2012-10-17\",\"Statement\":[
   {\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"events.amazonaws.com\"},\"Action\":\"sns:Publish\",\"Resource\":\"$TOPIC\"},
   {\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"cloudwatch.amazonaws.com\"},\"Action\":\"sns:Publish\",\"Resource\":\"$TOPIC\"}]}"
```

> Replacing the topic policy removes the default owner statement. That's fine for this lab, since your admin identity still has IAM permissions.
> টপিক পলিসি বদলালে ডিফল্ট স্টেটমেন্ট মুছে যায় — ল্যাবে সমস্যা নেই।

### Step 8: Dashboard (console) | ধাপ ৮: ড্যাশবোর্ড

CloudWatch → Dashboards → Create `course` → add **CPUUtilization (i-…)**, **Notes/App Http404Count**, and a **Logs Insights** widget with the Step 3 query. 🎨

### 🧹 Cleanup | ক্লিনআপ

```bash
aws ec2 terminate-instances --instance-ids $IID     # 📧 you'll get the EventBridge email 😄
aws cloudwatch delete-alarms --alarm-names cw-lab-high-cpu cw-lab-404-spike
aws events remove-targets --rule ec2-state-change --ids sns && aws events delete-rule --name ec2-state-change
aws logs delete-log-group --log-group-name /course/notes
aws ec2 wait instance-terminated --instance-ids $IID && aws ec2 delete-security-group --group-id $SG
aws cloudwatch delete-dashboards --dashboard-names course 2>/dev/null || true
# Keep the SNS topic for later days (free when idle) | SNS টপিক রাখুন
```

---

## ✅ Exercises | অনুশীলন

1. Install the **CloudWatch agent** and alarm on `mem_used_percent > 80` and `disk_used_percent > 85`. | মেমরি ও ডিস্ক অ্যালার্ম।
2. Create an ALB alarm on `HTTPCode_Target_5XX_Count` and `TargetResponseTime` p99 (Day 067 lab). | ALB অ্যালার্ম।
3. Use an EventBridge **schedule** to publish "Daily cost check reminder" every weekday at 9:00 Asia/Dhaka. | শিডিউলড রিমাইন্ডার।
4. Find all log groups in your account with **no retention** set, and fix them in a one-liner. | রিটেনশনহীন লগ গ্রুপ ঠিক করুন।

<details><summary>💡 Solution 4 | সমাধান ৪</summary>

```bash
aws logs describe-log-groups --query 'logGroups[?!retentionInDays].logGroupName' --output text | tr '\t' '\n' |
  xargs -r -I{} aws logs put-retention-policy --log-group-name {} --retention-in-days 30
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Why can't you see EC2 memory usage by default? | কেন মেমরি দেখা যায় না?
2. How do you alert on errors that only appear in logs? | শুধু লগে থাকা এরর-এ অ্যালার্ট কীভাবে?
3. What are alarm states and what does `treat-missing-data` control? | অ্যালার্মের অবস্থা?
4. SNS vs SQS? | SNS বনাম SQS?
5. How do you keep CloudWatch Logs costs under control? | লগ খরচ নিয়ন্ত্রণ কীভাবে?

## 📚 Resources | রিসোর্স

- [CloudWatch user guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Logs Insights query syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
- [Docker awslogs driver](https://docs.docker.com/engine/logging/drivers/awslogs/)
- [EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)

---

[⬅️ Day 068](day-068-route53-acm.md) | [🏠 Home](../README.md) | [Day 070 ➡️](day-070-lambda-api-gateway.md)
