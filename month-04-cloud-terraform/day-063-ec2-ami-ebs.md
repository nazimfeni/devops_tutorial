# Day 063: EC2, AMIs & EBS | দিন ৬৩: EC2, AMI ও EBS

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 062](day-062-aws-iam-cli.md) | [🏠 Home](../README.md) | [Day 064 ➡️](day-064-vpc-networking.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Choose EC2 instance types and AMIs | EC2 ইনস্ট্যান্স টাইপ ও AMI বাছাই
- Launch instances with security groups, IAM roles and user data | সিকিউরিটি গ্রুপ, রোল ও ইউজার ডেটাসহ লঞ্চ
- Connect with SSH **and** SSM Session Manager (no open port 22!) | SSH ও Session Manager
- Manage EBS volumes, snapshots and custom AMIs | EBS ভলিউম, স্ন্যাপশট ও কাস্টম AMI

---

## 🖥️ 1. EC2 Basics | EC2-এর মূল বিষয়

**English:** **EC2** (Elastic Compute Cloud) gives you virtual machines, called **instances**. You choose the CPU/RAM (**instance type**), the disk image (**AMI**), the disk (**EBS**), the firewall (**security group**), and the network (**VPC subnet**, Day 064).
**বাংলা:** **EC2** ভার্চুয়াল মেশিন (**ইনস্ট্যান্স**) দেয় — আপনি বেছে নেন CPU/RAM (**টাইপ**), ডিস্ক ইমেজ (**AMI**), ডিস্ক (**EBS**), ফায়ারওয়াল (**সিকিউরিটি গ্রুপ**) ও নেটওয়ার্ক।

```mermaid
flowchart LR
    AMI["💿 AMI<br/>Ubuntu 24.04"] --> I
    subgraph I["🖥️ EC2 instance t3.micro"]
        UD["📜 user data<br/>(runs at first boot)"]
        MD["🔑 IMDSv2<br/>role credentials"]
    end
    SG["🛡️ Security group<br/>allow 80 from 0.0.0.0/0"] --> I
    I --- EBS["💾 EBS gp3 20 GB<br/>(network disk, survives stop)"]
    ROLE["🎭 IAM role"] --> MD
    EBS -- "snapshot" --> S3["📸 Snapshot (stored in S3)"]
```

### Instance types | ইনস্ট্যান্স টাইপ

**Naming | নামকরণ:** `t3.micro` → family **t** · generation **3** · size **micro**. Suffix `g` = AWS Graviton (ARM, cheaper), e.g. `t4g`.

| Family | For (EN) | উপযুক্ত (বাংলা) | Example |
|--------|----------|-----------------|---------|
| **t** (burstable) | Low average CPU with spikes: dev, small web | ছোট ওয়েব, ডেভ | `t3.micro`, `t4g.small` |
| **m** (general) | Balanced apps | সাধারণ অ্যাপ | `m7i.large` |
| **c** (compute) | CPU-heavy: CI builds, encoding | CPU-ভারী | `c7g.xlarge` |
| **r** (memory) | Databases, caches | মেমরি-ভারী | `r7i.large` |
| **g/p** (GPU) | ML training/inference | GPU | `g5.xlarge` |

> ⚠️ **Burstable `t` instances** earn CPU credits when idle and spend them under load. Sustained 100% CPU throttles them (or costs extra in "unlimited" mode).
> `t` ইনস্ট্যান্সে টানা ১০০% CPU চালালে ধীর হয়ে যায় বা বাড়তি খরচ হয়।

### Instance lifecycle | জীবনচক্র

| State | Billing (compute) | EBS | Public IP |
|-------|-------------------|-----|-----------|
| running | ✅ billed | ✅ billed | kept |
| stopped | ❌ not billed | ✅ still billed | **released** (new one on start) |
| terminated | ❌ | deleted (if `DeleteOnTermination`) | released |

## 💾 2. Storage: EBS vs Instance Store | স্টোরেজ

| | **EBS** | **Instance store** |
|--|---------|-------------------|
| What | Network-attached block disk | Physical disk on the host |
| Survives stop | ✅ Yes | ❌ No (ephemeral) |
| Snapshots | ✅ | ❌ |
| Types | `gp3` (default, general SSD), `io2` (high IOPS), `st1`/`sc1` (HDD) | NVMe, very fast |
| AZ-bound | Yes, attaches only within its AZ | — |

**EBS snapshots | স্ন্যাপশট:** incremental backups stored in S3. You can copy them across regions and create volumes or AMIs from them.

**AMI (Amazon Machine Image) | AMI:** a template of root volume snapshot + launch settings. **Golden AMI** = your pre-hardened image (Packer, Day 076 mention). This is the immutable infrastructure idea from Day 056.

## 🛡️ 3. Security Groups | সিকিউরিটি গ্রুপ

**English:** A **stateful** virtual firewall attached to instances (actually to their network interfaces). It contains **allow rules only**, and return traffic is automatically allowed. You can reference **other security groups** as a source, e.g. "allow 5432 from the `app-sg`". That's much better than IPs.
**বাংলা:** ইনস্ট্যান্সে যুক্ত **stateful** ফায়ারওয়াল — শুধু **allow** নিয়ম, রিটার্ন ট্রাফিক স্বয়ংক্রিয়ভাবে অনুমোদিত। সোর্স হিসেবে **অন্য সিকিউরিটি গ্রুপ** উল্লেখ করা যায় — IP-এর চেয়ে অনেক ভালো।

## 🔌 4. Connecting: SSH vs SSM Session Manager | সংযোগ

| | SSH (key pair) | **SSM Session Manager** ⭐ |
|--|----------------|---------------------------|
| Open port | 22 inbound | **None** |
| Credentials | Private key file | IAM (+ MFA, SSO) |
| Audit | Server logs | CloudTrail + optional session logging |
| Requirement | Public IP or bastion | SSM agent (preinstalled on Ubuntu/Amazon Linux AMIs) + role `AmazonSSMManagedInstanceCore` + outbound HTTPS |

---

## 🛠️ Hands-on Lab: Launch notes-stack on EC2 | হাতে-কলমে: EC2-এ notes-stack চালান

> 💰 **Cost:** `t3.micro` (free-tier eligible) + 8–20 GB gp3 + one public IPv4. Run the 🧹 cleanup today!
> আজই 🧹 ক্লিনআপ চালান!

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
aws sts get-caller-identity
```

### Step 1: Security group in the default VPC | ধাপ ১: ডিফল্ট VPC-তে সিকিউরিটি গ্রুপ

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SG_ID=$(aws ec2 create-security-group --group-name notes-web-sg \
  --description "notes-stack web" --vpc-id "$VPC_ID" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0
MYIP=$(curl -s https://checkip.amazonaws.com)
aws ec2 authorize-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 22 --cidr "$MYIP/32"   # only your IP!
echo "$SG_ID"
```

### Step 2: Key pair | ধাপ ২: কী পেয়ার

```bash
aws ec2 import-key-pair --key-name course-key \
  --public-key-material fileb://$HOME/.ssh/id_ed25519.pub
```

### Step 3: User data: install Docker and run notes-stack | ধাপ ৩: ইউজার ডেটা

`user-data.sh`
```bash
#!/bin/bash
# Runs once as root at first boot | প্রথম বুটে root হিসেবে একবার চলে
set -euxo pipefail
exec > >(tee /var/log/user-data.log) 2>&1

curl -fsSL https://get.docker.com | sh
usermod -aG docker ubuntu

mkdir -p /opt/notes && cd /opt/notes
# Minimal single-file stack using public images (replace with your GHCR images) | GHCR ইমেজ দিয়ে বদলান
cat > compose.yaml <<'EOF'
services:
  web:
    image: nginx:1.27-alpine
    ports: ["80:80"]
    volumes: ["./index.html:/usr/share/nginx/html/index.html:ro"]
    restart: unless-stopped
EOF
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
IID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
echo "<h1>Hello from $IID in $AZ ☁️</h1>" > index.html
docker compose up -d
```

> 📝 To run your real `notes-stack`: copy `compose.yaml` + `compose.prod.yaml` and run `VERSION=v1.x.x docker compose ... up -d` as on Day 040. Make your GHCR packages public, or log in with a token stored in **SSM Parameter Store** (Day 079).
> আসল notes-stack চালাতে Day 040-এর মতো compose ফাইল কপি করুন।

### Step 4: Launch | ধাপ ৪: লঞ্চ

```bash
IID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --instance-type t3.micro \
  --key-name course-key \
  --security-group-ids "$SG_ID" \
  --iam-instance-profile Name=notes-ec2-profile \
  --metadata-options HttpTokens=required \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=20,VolumeType=gp3,Encrypted=true}' \
  --user-data file://user-data.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=notes-web},{Key=Project,Value=course}]' \
  --query 'Instances[0].InstanceId' --output text)
echo "$IID"

aws ec2 wait instance-status-ok --instance-ids "$IID"     # ~2-3 min
IP=$(aws ec2 describe-instances --instance-ids "$IID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
curl -s "http://$IP"           # Hello from i-0abc… in ap-south-1a ☁️
```

| Flag | Why (EN) | কেন (বাংলা) |
|------|----------|-------------|
| `resolve:ssm:…` | Always the latest official Ubuntu AMI. No hard-coded AMI IDs (they differ per region) | সর্বশেষ অফিসিয়াল AMI |
| `HttpTokens=required` | Enforce **IMDSv2**, which blocks SSRF credential theft | IMDSv2 বাধ্যতামূলক |
| `Encrypted=true` | Encrypt the disk at rest (free) | ডিস্ক এনক্রিপশন |
| tags | Find & bill by project (Day 078) | ট্যাগ দিয়ে খরচ ট্র্যাক |

### Step 5: Connect two ways | ধাপ ৫: দুইভাবে সংযোগ

```bash
ssh ubuntu@"$IP" 'sudo tail -3 /var/log/user-data.log; docker ps'

# Session Manager: needs the plugin: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html
aws ssm start-session --target "$IID"       # a shell with NO port 22 needed 🎉
```

**English:** Now **remove** the SSH rule. Session Manager still works, so you've removed an attack surface.
**বাংলা:** এখন SSH নিয়ম **মুছে** দিন — Session Manager তবুও কাজ করবে।
```bash
aws ec2 revoke-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 22 --cidr "$MYIP/32"
```

### Step 6: EBS volume & snapshot | ধাপ ৬: EBS ভলিউম ও স্ন্যাপশট

```bash
AZ=$(aws ec2 describe-instances --instance-ids "$IID" --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' --output text)
VOL=$(aws ec2 create-volume --availability-zone "$AZ" --size 5 --volume-type gp3 --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Project,Value=course}]' --query VolumeId --output text)
aws ec2 wait volume-available --volume-ids "$VOL"
aws ec2 attach-volume --volume-id "$VOL" --instance-id "$IID" --device /dev/sdf

# On the instance (NVMe shows it as /dev/nvme1n1) | ইনস্ট্যান্সে
aws ssm start-session --target "$IID"
#   lsblk
#   sudo mkfs.ext4 /dev/nvme1n1 && sudo mkdir -p /data && sudo mount /dev/nvme1n1 /data
#   echo "important" | sudo tee /data/file.txt

SNAP=$(aws ec2 create-snapshot --volume-id "$VOL" --description "course data" --query SnapshotId --output text)
aws ec2 wait snapshot-completed --snapshot-ids "$SNAP"
```

### Step 7: Create a custom AMI | ধাপ ৭: কাস্টম AMI

```bash
AMI=$(aws ec2 create-image --instance-id "$IID" --name "notes-web-$(date +%Y%m%d%H%M)" --query ImageId --output text)
aws ec2 wait image-available --image-ids "$AMI"
echo "Launch new copies from $AMI: Docker already installed, boots in seconds"
```

### 🧹 Cleanup | ক্লিনআপ (do it! | অবশ্যই করুন!)

```bash
aws ec2 terminate-instances --instance-ids "$IID"
aws ec2 wait instance-terminated --instance-ids "$IID"
aws ec2 delete-volume --volume-id "$VOL"
aws ec2 delete-snapshot --snapshot-id "$SNAP"
SNAPS=$(aws ec2 describe-images --image-ids "$AMI" --query 'Images[0].BlockDeviceMappings[].Ebs.SnapshotId' --output text)
aws ec2 deregister-image --image-id "$AMI"
for s in $SNAPS; do aws ec2 delete-snapshot --snapshot-id "$s"; done   # AMI snapshots cost money too!
aws ec2 delete-security-group --group-id "$SG_ID"
# keep key pair + notes-ec2-profile for later days | কী পেয়ার ও প্রোফাইল রাখুন

# Double-check nothing is left | কিছু বাকি আছে কিনা দেখুন
aws ec2 describe-instances --filters Name=tag:Project,Values=course Name=instance-state-name,Values=running,stopped --query 'Reservations[].Instances[].InstanceId'
aws ec2 describe-volumes --filters Name=tag:Project,Values=course --query 'Volumes[].VolumeId'
```

---

## ✅ Exercises | অনুশীলন

1. Launch the same instance on **Graviton** (`t4g.micro` + the `arm64` AMI parameter). Does the user data still work? | Graviton-এ লঞ্চ করুন।
2. From inside the instance, run `aws sts get-caller-identity`. Which identity appears, and where did the credentials come from? | কোন পরিচয় দেখায়?
3. Try `curl http://169.254.169.254/latest/meta-data/` **without** a token. Why does it fail? | টোকেন ছাড়া কেন ব্যর্থ?
4. Stop and start the instance. What changed (public IP? data on `/data`?) | stop/start করে কী বদলাল?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What's the difference between stopping and terminating an instance? | stop বনাম terminate?
2. EBS vs instance store? | পার্থক্য?
3. What is IMDSv2 and why enforce it? | IMDSv2 কেন?
4. Security groups are stateful. What does that mean? | stateful মানে কী?
5. How do you access a private instance without SSH or a bastion? | SSH ছাড়া প্রবেশ কীভাবে?

## 📚 Resources | রিসোর্স

- [EC2 instance types](https://aws.amazon.com/ec2/instance-types/)
- [Find Ubuntu AMIs via SSM](https://documentation.ubuntu.com/aws/en/latest/aws-how-to/instances/find-ubuntu-images/)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)

---

[⬅️ Day 062](day-062-aws-iam-cli.md) | [🏠 Home](../README.md) | [Day 064 ➡️](day-064-vpc-networking.md)
