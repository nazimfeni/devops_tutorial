# Day 070: Serverless: Lambda & API Gateway | দিন ৭০: সার্ভারলেস: Lambda ও API Gateway

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 069](day-069-cloudwatch-sns.md) | [🏠 Home](../README.md) | [Day 071 ➡️](day-071-terraform-intro.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand serverless: event-driven, pay-per-use, scale-to-zero | সার্ভারলেস বোঝা
- Know Lambda limits, cold starts and pricing | Lambda-র সীমা, কোল্ড স্টার্ট ও মূল্য
- Build a Notes API with Lambda + API Gateway (HTTP API) + DynamoDB | Lambda দিয়ে Notes API
- Decide when serverless is (and isn't) the right choice | কখন সার্ভারলেস উপযুক্ত

---

## ⚡ 1. What is Serverless? | সার্ভারলেস কী?

**English:** "Serverless" doesn't mean there are no servers. It means **you don't manage them**. You upload code, AWS runs it **in response to events**, scales from 0 to thousands of parallel executions, and bills **per request + per millisecond**. When idle, it costs **$0**.
**বাংলা:** "সার্ভারলেস" মানে সার্ভার নেই তা নয় — **আপনাকে সামলাতে হয় না**। কোড আপলোড করুন, AWS **ইভেন্টে** চালায়, ০ থেকে হাজারো সমান্তরালে স্কেল করে, **অনুরোধ + মিলিসেকেন্ড** হিসেবে বিল করে। অলস থাকলে খরচ **$০**।

```mermaid
flowchart LR
    subgraph EV["⚡ Event sources | ইভেন্ট উৎস"]
        API["🌐 API Gateway<br/>HTTP request"]
        S3["🪣 S3<br/>object uploaded"]
        SCH["⏰ EventBridge<br/>schedule (cron)"]
        Q["📨 SQS / SNS / DynamoDB Streams"]
    end
    EV --> L["λ Lambda function<br/>handler(event, context)"]
    L --> DDB["⚡ DynamoDB"] & S3B["🪣 S3"] & CW["📜 CloudWatch Logs (automatic)"]
```

| Lambda fact | Value / note |
|-------------|--------------|
| Runtimes | Python, Node.js, Java, .NET, Ruby, custom (Go/Rust via `provided.al2023`), container images (up to 10 GB) |
| Max duration | **15 minutes** |
| Memory | 128 MB – 10 GB (CPU scales with memory) |
| Concurrency | Default account limit 1,000 parallel per region (raisable) |
| Pricing | Per request + GB-seconds; a monthly free allowance exists |
| **Cold start** | First request on a new execution environment adds latency (~100 ms–1 s+; Java higher). Mitigate with small packages, provisioned concurrency, or SnapStart |

### Serverless vs Containers vs VMs | তুলনা

| | EC2 (VM) | ECS/EKS (containers) | Lambda |
|--|----------|----------------------|--------|
| You manage | OS + runtime + app | Container image (+cluster for EKS) | Function code |
| Scaling | ASG (minutes) | Tasks/pods (seconds–minutes) | Per request (ms) |
| Idle cost | 💰 Always | 💰 Usually | **$0** |
| Long-running / websockets / GPUs | ✅ | ✅ | ❌ (15 min max) |
| Steady high traffic | ✅ cheapest | ✅ | 💸 can get expensive |
| Best for (EN) | Legacy, full control | Microservices, steady services | Glue, events, spiky/low traffic APIs, cron |
| বাংলা | পূর্ণ নিয়ন্ত্রণ | মাইক্রোসার্ভিস | ইভেন্ট, অনিয়মিত ট্রাফিক |

---

## 🛠️ Hands-on Lab: Serverless Notes API | হাতে-কলমে: সার্ভারলেস Notes API

```mermaid
flowchart LR
    C["curl"] -- "GET/POST /notes" --> GW["🌐 API Gateway HTTP API"] -- "proxy event v2.0" --> F["λ notes-fn (Python 3.12)"] --> T["⚡ DynamoDB: notes-sls"]
```

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
mkdir -p ~/sls-notes && cd ~/sls-notes
```

### Step 1: DynamoDB table | ধাপ ১: টেবিল

```bash
aws dynamodb create-table --table-name notes-sls \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST --tags Key=Project,Value=course
```

### Step 2: Function code | ধাপ ২: ফাংশন কোড

`app.py`
```python
"""Serverless Notes API: same contract as notes-stack /api/notes.
সার্ভারলেস Notes API: notes-stack-এর মতো একই কন্ট্র্যাক্ট।"""
import json
import os
import time
import uuid

import boto3  # included in the Lambda Python runtime | Lambda রানটাইমে আছে

TABLE = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])  # created once per container (warm reuse)
MAX_LEN = 500


def _resp(status, body):
    return {"statusCode": status, "headers": {"Content-Type": "application/json"}, "body": json.dumps(body)}


def validate_note(data):
    if not isinstance(data, dict):
        return "body must be a JSON object"
    text = data.get("text")
    if not isinstance(text, str) or not text.strip():
        return "text is required"
    if len(text) > MAX_LEN:
        return f"text must be at most {MAX_LEN} characters"
    return None


def handler(event, context):
    method = event["requestContext"]["http"]["method"]
    print(json.dumps({"method": method, "path": event.get("rawPath"), "request_id": context.aws_request_id}))

    if method == "GET":
        items = TABLE.scan(Limit=100).get("Items", [])     # fine for a demo; use query in production
        items.sort(key=lambda n: n["created"])
        return _resp(200, [{"id": n["id"], "text": n["text"]} for n in items])

    if method == "POST":
        try:
            data = json.loads(event.get("body") or "")
        except json.JSONDecodeError:
            return _resp(400, {"error": "invalid JSON"})
        err = validate_note(data)
        if err:
            return _resp(400, {"error": err})
        note = {"id": str(uuid.uuid4()), "text": data["text"].strip(), "created": int(time.time() * 1000)}
        TABLE.put_item(Item=note)
        return _resp(201, {"id": note["id"], "text": note["text"]})

    return _resp(405, {"error": "method not allowed"})
```

### Step 3: Execution role (least privilege) | ধাপ ৩: এক্সিকিউশন রোল

```bash
aws iam create-role --role-name notes-fn-role --assume-role-policy-document '{
  "Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
aws iam attach-role-policy --role-name notes-fn-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole     # CloudWatch Logs
aws iam put-role-policy --role-name notes-fn-role --policy-name notes-table --policy-document "{
  \"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",
  \"Action\":[\"dynamodb:Scan\",\"dynamodb:PutItem\",\"dynamodb:GetItem\"],
  \"Resource\":\"arn:aws:dynamodb:$AWS_REGION:$ACCOUNT_ID:table/notes-sls\"}]}"
sleep 10    # IAM is eventually consistent | IAM-এ একটু সময় লাগে
```

### Step 4: Create the function | ধাপ ৪: ফাংশন তৈরি

```bash
zip -q fn.zip app.py
FN_ARN=$(aws lambda create-function --function-name notes-fn \
  --runtime python3.12 --architectures arm64 \
  --handler app.handler --zip-file fileb://fn.zip \
  --role arn:aws:iam::$ACCOUNT_ID:role/notes-fn-role \
  --memory-size 256 --timeout 10 \
  --environment "Variables={TABLE_NAME=notes-sls}" \
  --tags Project=course --query FunctionArn --output text)
aws lambda wait function-active-v2 --function-name notes-fn

# Invoke directly with a fake API Gateway event | নকল ইভেন্ট দিয়ে সরাসরি চালান
cat > ev.json <<'EOF'
{"requestContext":{"http":{"method":"POST"}},"rawPath":"/notes","body":"{\"text\":\"hello serverless\"}"}
EOF
aws lambda invoke --function-name notes-fn --payload fileb://ev.json out.json && cat out.json
```

### Step 5: HTTP API in front | ধাপ ৫: সামনে HTTP API

```bash
read API_ID API_URL < <(aws apigatewayv2 create-api --name notes-http-api --protocol-type HTTP \
  --target "$FN_ARN" --query '[ApiId,ApiEndpoint]' --output text)
# "Quick create": a default route ($default) + integration + auto-deployed stage
# Let API Gateway invoke the function | API Gateway-কে ফাংশন চালানোর অনুমতি
aws lambda add-permission --function-name notes-fn --statement-id apigw \
  --action lambda:InvokeFunction --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$AWS_REGION:$ACCOUNT_ID:$API_ID/*"

curl -s -X POST "$API_URL/notes" -H 'Content-Type: application/json' -d '{"text":"first note ☁️"}'
curl -s -X POST "$API_URL/notes" -H 'Content-Type: application/json' -d '{"text":""}'     # 400 ✅
curl -s "$API_URL/notes" | jq
```

### Step 6: Observe cold vs warm | ধাপ ৬: কোল্ড বনাম ওয়ার্ম

```bash
for i in 1 2 3; do curl -s -o /dev/null -w "%{time_total}s\n" "$API_URL/notes"; done
aws logs tail /aws/lambda/notes-fn --since 10m | grep REPORT
# REPORT ... Duration: 85 ms  Billed Duration: 86 ms  Memory Size: 256 MB  Max Memory Used: 78 MB  Init Duration: 412 ms  ← cold start
# REPORT ... Duration: 9 ms   ...                                                                    ← warm
```

**English:** `Init Duration` appears only on **cold starts**. That's when the module-level code (`boto3.resource(...)`) runs, which is why expensive setup belongs outside the handler.
**বাংলা:** `Init Duration` শুধু **কোল্ড স্টার্টে** দেখা যায় — তখন মডিউল-স্তরের কোড চলে; তাই ভারী সেটআপ হ্যান্ডলারের বাইরে রাখুন।

### Step 7: Deploy a new version | ধাপ ৭: নতুন ভার্সন ডিপ্লয়

```bash
sed -i 's/MAX_LEN = 500/MAX_LEN = 280/' app.py && zip -q fn.zip app.py
aws lambda update-function-code --function-name notes-fn --zip-file fileb://fn.zip --publish \
  --query Version --output text
```

> 💡 **In real projects** use a framework instead of raw CLI: **AWS SAM**, Serverless Framework, or **Terraform** (Day 071+). Use **aliases** (`live` → version N) with weighted traffic shifting for canary deploys of functions (Day 052 again!).
> বাস্তবে SAM/Terraform ব্যবহার করুন; alias + weighted traffic দিয়ে ফাংশনেও ক্যানারি।

### 🧹 Cleanup | ক্লিনআপ

```bash
aws apigatewayv2 delete-api --api-id $API_ID
aws lambda delete-function --function-name notes-fn
aws logs delete-log-group --log-group-name /aws/lambda/notes-fn
aws iam delete-role-policy --role-name notes-fn-role --policy-name notes-table
aws iam detach-role-policy --role-name notes-fn-role --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name notes-fn-role
aws dynamodb delete-table --table-name notes-sls
```

---

## ✅ Exercises | অনুশীলন

1. Add `DELETE /notes/{id}` (hint: `event["rawPath"]`, `dynamodb:DeleteItem`). | DELETE যোগ করুন।
2. Create a second function triggered by **S3 uploads** that logs each new object's key and size. | S3 ট্রিগার ফাংশন।
3. Schedule a function with EventBridge to delete notes older than 7 days every night. | রাতের ক্লিনআপ ফাংশন।
4. Estimate monthly cost for 1M requests/month at 50 ms, 256 MB vs a `t3.small` running 24/7. Where's the break-even? | খরচ তুলনা।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is a cold start and how can you reduce it? | কোল্ড স্টার্ট কী ও কীভাবে কমাবেন?
2. What are Lambda's main limits? | Lambda-র প্রধান সীমা?
3. When would you NOT use Lambda? | কখন Lambda নয়?
4. How does a Lambda function get permissions to DynamoDB? | DynamoDB-র অনুমতি কীভাবে?
5. How do you do canary deployments for Lambda? | Lambda-তে ক্যানারি?

## 📚 Resources | রিসোর্স

- [AWS Lambda developer guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [HTTP APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
- [AWS SAM](https://docs.aws.amazon.com/serverless-application-model/)
- [Serverless Land patterns](https://serverlessland.com/patterns)

---

[⬅️ Day 069](day-069-cloudwatch-sns.md) | [🏠 Home](../README.md) | [Day 071 ➡️](day-071-terraform-intro.md)
