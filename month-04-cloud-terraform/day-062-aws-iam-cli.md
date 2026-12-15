# Day 062: AWS Account, IAM & CLI | দিন ৬২: AWS অ্যাকাউন্ট, IAM ও CLI

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 061](day-061-cloud-computing-concepts.md) | [🏠 Home](../README.md) | [Day 063 ➡️](day-063-ec2-ami-ebs.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Create and secure an AWS account (root MFA, budget alerts) | AWS অ্যাকাউন্ট তৈরি ও সুরক্ষা
- Understand IAM users, groups, roles and policies | IAM ইউজার, গ্রুপ, রোল ও পলিসি
- Read and write IAM policy JSON (least privilege) | IAM পলিসি JSON পড়া ও লেখা
- Install AWS CLI v2 and use profiles / SSO safely | AWS CLI v2 ও প্রোফাইল

---

## 🔐 1. Secure the Account First | প্রথমে অ্যাকাউন্ট সুরক্ষিত করুন

**English:** The **root user** (the email you signed up with) can do *everything*, including closing the account. Use it **only** for a few billing/account tasks. Lock it down today:
**বাংলা:** **রুট ইউজার** (সাইন-আপের ইমেইল) *সবকিছু* করতে পারে — অ্যাকাউন্ট বন্ধ করাও। শুধু কয়েকটি বিলিং কাজে ব্যবহার করুন। আজই সুরক্ষিত করুন:

| # | Step (EN) | ধাপ (বাংলা) |
|---|-----------|-------------|
| 1 | Sign up at aws.amazon.com (card required; new accounts get a free plan/credits, so read the current offer) | সাইন আপ (কার্ড লাগে) |
| 2 | Root user → Security credentials → **Assign MFA** (authenticator app or passkey) | রুটে **MFA** |
| 3 | **Never** create access keys for root | রুটের অ্যাক্সেস কী কখনো নয় |
| 4 | Billing → **Budgets** → create a "Zero spend" + a "$10 monthly" budget with email alerts | বাজেট অ্যালার্ট |
| 5 | Create an admin identity for daily work (IAM Identity Center user, or an IAM user with MFA) | দৈনিক কাজের জন্য আলাদা অ্যাডমিন |
| 6 | Sign out of root. Use the admin identity from now on | রুট থেকে সাইন আউট |

## 👥 2. IAM Building Blocks | IAM-এর মূল উপাদান

```mermaid
flowchart LR
    subgraph WHO["WHO (principals) | কে"]
        U["👤 IAM User<br/>long-term credentials"]
        G["👥 Group<br/>(bundle of users)"]
        R["🎭 Role<br/>temporary credentials,<br/>assumed by users, EC2, Lambda, CI (OIDC)"]
    end
    P["📜 Policy (JSON)<br/>Allow/Deny · Action · Resource · Condition"]
    U --> G
    P -- "attached to" --> G & R & U
    R -- "sts:AssumeRole → temp keys (1h)" --> S["☁️ AWS APIs"]
```

| Concept | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **User** | A person or app with permanent credentials | স্থায়ী ক্রেডেনশিয়ালসহ ব্যক্তি/অ্যাপ |
| **Group** | Collection of users; attach policies once | ইউজারের সমষ্টি |
| **Role** | Identity **assumed** temporarily, no permanent keys | অস্থায়ীভাবে **ধারণ** করা পরিচয় |
| **Policy** | JSON document that allows/denies actions | অনুমতির JSON ডকুমেন্ট |
| **Trust policy** | On a role: **who** may assume it | রোল কে ধারণ করতে পারবে |

> ⭐ **Modern best practice | আধুনিক সেরা চর্চা:** humans use **IAM Identity Center (SSO)** with short-lived credentials. EC2/Lambda/ECS use **roles**. CI uses **OIDC roles** (Day 045). **Long-lived access keys should be rare.**
> মানুষ → Identity Center; সার্ভিস → রোল; CI → OIDC। দীর্ঘমেয়াদি অ্যাক্সেস কী যত কম তত ভালো।

## 📜 3. Policy Anatomy | পলিসির গঠন

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadNotesBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::notes-assets-123",
        "arn:aws:s3:::notes-assets-123/*"
      ],
      "Condition": {
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
      }
    }
  ]
}
```

| Field | Meaning (EN) | অর্থ (বাংলা) |
|-------|--------------|--------------|
| `Effect` | `Allow` or `Deny` | অনুমতি বা নিষেধ |
| `Action` | API calls: `service:Operation` (wildcards allowed) | API কল |
| `Resource` | **ARN**s the actions apply to | কোন রিসোর্সে |
| `Condition` | Extra rules (IP, MFA, tags, time…) | অতিরিক্ত শর্ত |

**ARN format | ARN-এর গঠন:** `arn:aws:<service>:<region>:<account-id>:<resource>` (S3 and IAM leave region/account empty).

### How AWS decides | AWS কীভাবে সিদ্ধান্ত নেয়

```mermaid
flowchart TD
    A["Request"] --> B{"Explicit DENY<br/>anywhere?"}
    B -- yes --> X["❌ DENY"]
    B -- no --> C{"Explicit ALLOW?"}
    C -- yes --> OK["✅ ALLOW"]
    C -- no --> Y["❌ DENY (implicit default)"]
```

**English:** Everything is **denied by default**. An explicit `Deny` always wins. (Organizations SCPs and permission boundaries add more layers, Day 079.)
**বাংলা:** ডিফল্টভাবে সব **নিষেধ**; স্পষ্ট `Deny` সবসময় জেতে।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Install AWS CLI v2 | ধাপ ১: CLI ইনস্টল

```bash
# Linux / WSL (x86_64)
curl -sSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscliv2.zip
cd /tmp && unzip -q awscliv2.zip && sudo ./aws/install
aws --version          # aws-cli/2.x
```
> macOS: `brew install awscli`. Windows: the MSI installer, but we use WSL in this course.

### Step 2: Log in | ধাপ ২: লগইন

**Option A: IAM Identity Center (recommended) | সুপারিশকৃত**

Console → IAM Identity Center → Enable → create user `you`, assign the `AdministratorAccess` permission set to your account. Then:
```bash
aws configure sso
#   SSO session name: course
#   SSO start URL:   https://d-xxxxxxxxxx.awsapps.com/start
#   SSO region:      ap-south-1
#   → browser opens, approve → pick account & role
#   CLI default region: ap-south-1, output: json, profile name: course
aws sso login --profile course     # when the session expires | মেয়াদ শেষে
export AWS_PROFILE=course
```

**Option B: IAM user with access keys (simpler, less secure) | সহজ কিন্তু কম নিরাপদ**
```bash
aws configure --profile course     # access key, secret, region ap-south-1, json
export AWS_PROFILE=course
```
> ⚠️ Access keys in `~/.aws/credentials` are long-lived. Enable MFA on the user, never commit the file, and rotate keys. **Leaked keys get abused by crypto-miners within minutes.**
> ফাঁস হওয়া কী কয়েক মিনিটের মধ্যে ক্রিপ্টো-মাইনাররা অপব্যবহার করে!

```bash
aws sts get-caller-identity          # "Who am I?" (run this constantly) | "আমি কে?"
cat ~/.aws/config
```

### Step 3: Budget alert from the CLI | ধাপ ৩: CLI দিয়ে বাজেট অ্যালার্ট

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
EMAIL="you@example.com"     # your email | আপনার ইমেইল

aws budgets create-budget --account-id "$ACCOUNT_ID" \
  --budget '{"BudgetName":"monthly-10usd","BudgetLimit":{"Amount":"10","Unit":"USD"},"TimeUnit":"MONTHLY","BudgetType":"COST"}' \
  --notifications-with-subscribers "[
    {\"Notification\":{\"NotificationType\":\"ACTUAL\",\"ComparisonOperator\":\"GREATER_THAN\",\"Threshold\":50,\"ThresholdType\":\"PERCENTAGE\"},
     \"Subscribers\":[{\"SubscriptionType\":\"EMAIL\",\"Address\":\"$EMAIL\"}]},
    {\"Notification\":{\"NotificationType\":\"FORECASTED\",\"ComparisonOperator\":\"GREATER_THAN\",\"Threshold\":100,\"ThresholdType\":\"PERCENTAGE\"},
     \"Subscribers\":[{\"SubscriptionType\":\"EMAIL\",\"Address\":\"$EMAIL\"}]}
  ]"
aws budgets describe-budgets --account-id "$ACCOUNT_ID" --query 'Budgets[].BudgetName'
```

### Step 4: Group + least-privilege policy | ধাপ ৪: গ্রুপ ও ন্যূনতম-অধিকার পলিসি

```bash
cat > readonly-ec2.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ec2:Describe*"],
    "Resource": "*"
  }]
}
EOF
aws iam create-policy --policy-name EC2ReadOnlyCustom --policy-document file://readonly-ec2.json
aws iam create-group --group-name auditors
aws iam attach-group-policy --group-name auditors \
  --policy-arn "arn:aws:iam::$ACCOUNT_ID:policy/EC2ReadOnlyCustom"
aws iam create-user --user-name alice
aws iam add-user-to-group --user-name alice --group-name auditors
```

**Test it with the policy simulator (no credentials needed for alice) | পলিসি সিমুলেটর দিয়ে পরীক্ষা:**
```bash
aws iam simulate-principal-policy \
  --policy-source-arn "arn:aws:iam::$ACCOUNT_ID:user/alice" \
  --action-names ec2:DescribeInstances ec2:TerminateInstances \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output table
#  ec2:DescribeInstances   allowed     ✅
#  ec2:TerminateInstances  implicitDeny ❌
```

### Step 5: A role that EC2 can assume | ধাপ ৫: EC2-এর জন্য রোল

```bash
cat > ec2-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF
aws iam create-role --role-name notes-ec2-role --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name notes-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore     # Session Manager (Day 063)
aws iam create-instance-profile --instance-profile-name notes-ec2-profile
aws iam add-role-to-instance-profile --instance-profile-name notes-ec2-profile --role-name notes-ec2-role
```

**English:** Tomorrow's EC2 instance uses this profile. Apps on it get **auto-rotating temporary credentials** from instance metadata, so you never copy keys onto servers.
**বাংলা:** আগামীকালের EC2 এই প্রোফাইল ব্যবহার করবে — অ্যাপ মেটাডেটা থেকে **স্বয়ংক্রিয়ভাবে নবায়নকৃত অস্থায়ী ক্রেডেনশিয়াল** পায়; সার্ভারে কখনো কী কপি করতে হয় না।

### CLI power tips | CLI টিপস

```bash
aws ec2 describe-regions --query 'Regions[].RegionName' --output text
aws iam list-users --query 'Users[].[UserName,CreateDate]' --output table   # JMESPath --query
aws s3 ls --profile course --region ap-south-1
aws ec2 describe-instances --dry-run      # permission check without doing anything
aws <service> <command> help              # built-in docs
```

### 🧹 Cleanup | ক্লিনআপ (IAM is free, but keep things tidy | IAM বিনামূল্যে, তবু পরিষ্কার রাখুন)

```bash
aws iam remove-user-from-group --user-name alice --group-name auditors
aws iam delete-user --user-name alice
aws iam detach-group-policy --group-name auditors --policy-arn "arn:aws:iam::$ACCOUNT_ID:policy/EC2ReadOnlyCustom"
aws iam delete-group --group-name auditors
aws iam delete-policy --policy-arn "arn:aws:iam::$ACCOUNT_ID:policy/EC2ReadOnlyCustom"
# Keep notes-ec2-role / notes-ec2-profile for Day 063 | Day 063-এর জন্য রোল রাখুন
```

---

## ✅ Exercises | অনুশীলন

1. Write a policy that allows `s3:*` only on bucket `notes-dev-*` and **denies** everything if MFA isn't present (`aws:MultiFactorAuthPresent`). | MFA শর্তসহ পলিসি।
2. Use the simulator to prove an explicit Deny beats an Allow. | Deny জেতে প্রমাণ করুন।
3. Turn on **IAM Access Analyzer** and review its findings. | Access Analyzer চালু করুন।
4. Explain why `"Action": "*", "Resource": "*"` on a CI user is dangerous, even in a dev account. | কেন বিপজ্জনক?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. IAM user vs role: when do you use each? | ইউজার বনাম রোল?
2. How does AWS evaluate policies (explicit deny, implicit deny)? | পলিসি মূল্যায়ন কীভাবে?
3. How should an app on EC2 get AWS credentials? | EC2-এর অ্যাপ ক্রেডেনশিয়াল কীভাবে পাবে?
4. How do you secure the root account? | রুট অ্যাকাউন্ট কীভাবে সুরক্ষিত করবেন?
5. What's a trust policy? | ট্রাস্ট পলিসি কী?

## 📚 Resources | রিসোর্স

- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS CLI v2 install](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

---

[⬅️ Day 061](day-061-cloud-computing-concepts.md) | [🏠 Home](../README.md) | [Day 063 ➡️](day-063-ec2-ami-ebs.md)
