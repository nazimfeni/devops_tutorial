# Day 064: VPC Networking | দিন ৬৪: VPC নেটওয়ার্কিং

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3-4 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 063](day-063-ec2-ami-ebs.md) | [🏠 Home](../README.md) | [Day 065 ➡️](day-065-s3-cloudfront.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Design a VPC with CIDR blocks, public and private subnets across AZs | CIDR, পাবলিক ও প্রাইভেট সাবনেট
- Understand Internet Gateway, NAT Gateway and route tables | IGW, NAT ও রাউট টেবিল
- Compare security groups and NACLs | সিকিউরিটি গ্রুপ বনাম NACL
- Know VPC endpoints, peering, Transit Gateway and flow logs | এন্ডপয়েন্ট, পিয়ারিং ও ফ্লো লগ

---

## 🏗️ 1. The Standard VPC Layout | স্ট্যান্ডার্ড VPC কাঠামো

**English:** A **VPC** (Virtual Private Cloud) is your own isolated network in a region. This layout is used by almost every production workload and is what you'll build in Terraform on Day 080:
**বাংলা:** **VPC** হলো রিজিয়নের ভেতরে আপনার নিজস্ব বিচ্ছিন্ন নেটওয়ার্ক। প্রায় সব প্রোডাকশন এই কাঠামো ব্যবহার করে — Day 080-এ Terraform দিয়ে এটিই বানাবেন:

```mermaid
flowchart TB
    INET(("🌐 Internet")) <--> IGW["🚪 Internet Gateway"]
    subgraph VPC["VPC 10.0.0.0/16"]
        IGW
        subgraph AZA["AZ a"]
            PUBA["🟢 public 10.0.1.0/24<br/>ALB, NAT GW"]
            PRIA["🔒 private 10.0.11.0/24<br/>app EC2"]
            DBA["🗄️ db 10.0.21.0/24<br/>RDS"]
        end
        subgraph AZB["AZ b"]
            PUBB["🟢 public 10.0.2.0/24"]
            PRIB["🔒 private 10.0.12.0/24"]
            DBB["🗄️ db 10.0.22.0/24"]
        end
        NAT["🔁 NAT Gateway<br/>(in public subnet)"]
    end
    PUBA & PUBB -- "rt-public: 0.0.0.0/0 → IGW" --> IGW
    PRIA & PRIB -- "rt-private: 0.0.0.0/0 → NAT" --> NAT --> IGW
```

| Piece | What it does (EN) | কাজ (বাংলা) |
|-------|-------------------|-------------|
| **CIDR** `10.0.0.0/16` | VPC address range (65,536 IPs) | VPC-এর ঠিকানার পরিসর |
| **Subnet** | A slice of the CIDR **in one AZ** | একটি AZ-এ CIDR-এর অংশ |
| **Internet Gateway (IGW)** | Two-way door to the internet | ইন্টারনেটের দ্বিমুখী দরজা |
| **Route table** | Rules: "traffic to X goes via Y" | ট্রাফিক কোন পথে যাবে |
| **Public subnet** | Route table has `0.0.0.0/0 → IGW` | IGW-তে রাউট আছে |
| **Private subnet** | No route to IGW; outbound via **NAT** only | সরাসরি ইন্টারনেট নেই |
| **NAT Gateway** | Lets private instances reach out (updates, GHCR) but blocks inbound | বাইরে যাওয়া যায়, ভেতরে আসা যায় না |

> 💡 "Public" vs "private" is **only about the route table**. A subnet is public because its route table points to an IGW.
> পাবলিক/প্রাইভেট শুধু **রাউট টেবিল** দিয়ে নির্ধারিত।

### CIDR refresher (Day 011) | CIDR পুনরালোচনা

| CIDR | IPs | AWS usable (reserves 5 per subnet) |
|------|-----|-----------------------------------|
| `/16` | 65,536 | VPC |
| `/24` | 256 | 251 |
| `/28` | 16 | 11 (smallest subnet) |

**English:** Plan non-overlapping ranges per VPC/environment (`10.0.0.0/16` dev, `10.1.0.0/16` prod…) so you can peer them or connect them to an office later.
**বাংলা:** প্রতিটি VPC/এনভায়রনমেন্টে আলাদা, অ-ওভারল্যাপিং পরিসর রাখুন, যাতে পরে সংযোগ দেওয়া যায়।

## 🛡️ 2. Security Groups vs NACLs | সিকিউরিটি গ্রুপ বনাম NACL

| | **Security group** | **Network ACL** |
|--|--------------------|-----------------|
| Level | Instance / ENI | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (must allow return ports 1024-65535) |
| Rules | Allow only | Allow **and** Deny, numbered order |
| Typical use | Main firewall ⭐ | Coarse block (e.g. deny a bad IP range) |

**Layered SG design for 3-tier (use SG references!) | ৩-স্তরের SG নকশা:**
```mermaid
flowchart LR
    I["🌐 0.0.0.0/0"] -- "443, 80" --> ALB["alb-sg"]
    ALB -- "8080 from alb-sg" --> APP["app-sg"]
    APP -- "5432 from app-sg" --> DB["db-sg"]
```

## 💸 3. NAT Gateway: Cost Warning | খরচ সতর্কতা

**English:** A NAT Gateway costs **per hour + per GB processed** (roughly $30+/month each before data). Production uses **one per AZ** for HA. Cheaper options:
- **VPC endpoints** for AWS services (an S3 **gateway** endpoint is free)
- A single NAT for dev
- IPv6 with an egress-only IGW
- No NAT at all if private instances don't need the internet

**বাংলা:** NAT Gateway-এর খরচ **ঘণ্টা + প্রতি GB** (ডেটা ছাড়াই মাসে ~$৩০+)। প্রোডাকশনে HA-র জন্য প্রতি AZ-এ একটি। সস্তা বিকল্প: AWS সার্ভিসের জন্য **VPC endpoint** (S3 gateway endpoint ফ্রি), ডেভে একটি NAT, বা দরকার না হলে NAT ছাড়াই।

## 🔗 4. Connecting VPCs & More | VPC সংযোগ

| Feature | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|---------|--------------|------------------|
| **VPC endpoint (gateway)** | Private route to S3/DynamoDB, free | S3/DynamoDB-তে প্রাইভেট পথ |
| **VPC endpoint (interface / PrivateLink)** | Private ENI for other AWS services (SSM, ECR, Secrets Manager) | অন্য সার্ভিসে প্রাইভেট সংযোগ |
| **VPC peering** | Connect 2 VPCs (non-transitive) | ২টি VPC সংযোগ |
| **Transit Gateway** | Hub connecting many VPCs + VPN | অনেক VPC-র হাব |
| **Site-to-Site VPN / Direct Connect** | Office/data center ↔ AWS | অফিস ↔ AWS |
| **Flow logs** | Record accepted/rejected traffic for debugging & security | ট্রাফিক লগ |

---

## 🛠️ Hands-on Lab: Build a VPC by Hand (CLI) | হাতে-কলমে: হাতে VPC তৈরি

**English:** We'll build a 2-AZ VPC with public and private subnets **without** a NAT Gateway, to save money. The private instance reaches AWS through endpoints. Doing it by hand once makes Terraform (Day 071+) feel wonderful.
**বাংলা:** খরচ বাঁচাতে NAT **ছাড়া** ২-AZ VPC বানাব; প্রাইভেট ইনস্ট্যান্স এন্ডপয়েন্ট দিয়ে AWS-এ পৌঁছাবে। একবার হাতে করলে Terraform-এর মূল্য বুঝবেন।

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
tag() { echo "ResourceType=$1,Tags=[{Key=Name,Value=$2},{Key=Project,Value=course}]"; }

# 1. VPC | ভিপিসি
VPC=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 --tag-specifications "$(tag vpc course-vpc)" --query Vpc.VpcId --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC --enable-dns-hostnames '{"Value":true}'

# 2. Subnets in two AZs | দুই AZ-এ সাবনেট
read AZ1 AZ2 < <(aws ec2 describe-availability-zones --query 'AvailabilityZones[0:2].ZoneName' --output text)
PUB1=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.1.0/24  --availability-zone $AZ1 --tag-specifications "$(tag subnet public-a)"  --query Subnet.SubnetId --output text)
PUB2=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.2.0/24  --availability-zone $AZ2 --tag-specifications "$(tag subnet public-b)"  --query Subnet.SubnetId --output text)
PRI1=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.11.0/24 --availability-zone $AZ1 --tag-specifications "$(tag subnet private-a)" --query Subnet.SubnetId --output text)
PRI2=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.12.0/24 --availability-zone $AZ2 --tag-specifications "$(tag subnet private-b)" --query Subnet.SubnetId --output text)
for s in $PUB1 $PUB2; do aws ec2 modify-subnet-attribute --subnet-id $s --map-public-ip-on-launch; done

# 3. Internet Gateway | ইন্টারনেট গেটওয়ে
IGW=$(aws ec2 create-internet-gateway --tag-specifications "$(tag internet-gateway course-igw)" --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW --vpc-id $VPC

# 4. Public route table | পাবলিক রাউট টেবিল
RT_PUB=$(aws ec2 create-route-table --vpc-id $VPC --tag-specifications "$(tag route-table rt-public)" --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $RT_PUB --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW
for s in $PUB1 $PUB2; do aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $s; done

# 5. Private route table (no internet route!) | প্রাইভেট রাউট টেবিল
RT_PRI=$(aws ec2 create-route-table --vpc-id $VPC --tag-specifications "$(tag route-table rt-private)" --query RouteTable.RouteTableId --output text)
for s in $PRI1 $PRI2; do aws ec2 associate-route-table --route-table-id $RT_PRI --subnet-id $s; done

# 6. Free S3 gateway endpoint for private subnets | ফ্রি S3 এন্ডপয়েন্ট
S3EP=$(aws ec2 create-vpc-endpoint --vpc-id $VPC --service-name com.amazonaws.$AWS_REGION.s3 \
  --route-table-ids $RT_PRI --query VpcEndpoint.VpcEndpointId --output text)

echo "VPC=$VPC PUB=$PUB1,$PUB2 PRI=$PRI1,$PRI2 IGW=$IGW" | tee vpc-ids.txt
```

### Test: public vs private | পরীক্ষা: পাবলিক বনাম প্রাইভেট

```bash
SG=$(aws ec2 create-security-group --group-name lab-sg --description lab --vpc-id $VPC --query GroupId --output text)
AMI=resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id

PUBVM=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro --subnet-id $PUB1 --security-group-ids $SG \
  --iam-instance-profile Name=notes-ec2-profile --metadata-options HttpTokens=required \
  --tag-specifications "$(tag instance pub-vm)" --query 'Instances[0].InstanceId' --output text)
PRIVM=$(aws ec2 run-instances --image-id $AMI --instance-type t3.micro --subnet-id $PRI1 --security-group-ids $SG \
  --iam-instance-profile Name=notes-ec2-profile --metadata-options HttpTokens=required \
  --tag-specifications "$(tag instance pri-vm)" --query 'Instances[0].InstanceId' --output text)
aws ec2 describe-instances --instance-ids $PUBVM $PRIVM \
  --query 'Reservations[].Instances[].[Tags[?Key==`Name`]|[0].Value,PrivateIpAddress,PublicIpAddress]' --output table
```

**English:** `pri-vm` has **no public IP and no internet route**. Session Manager won't reach it either (the SSM agent needs HTTPS to SSM endpoints). Connect to `pub-vm` with `aws ssm start-session --target $PUBVM` and try:
**বাংলা:** `pri-vm`-এর পাবলিক IP বা ইন্টারনেট রাউট নেই। `pub-vm`-এ Session Manager দিয়ে ঢুকে চেষ্টা করুন:

```bash
curl -sI https://example.com | head -1         # on pub-vm: HTTP/2 200 ✅
```

> 🧪 **Challenge | চ্যালেঞ্জ:** make Session Manager work for `pri-vm` **without NAT** by adding interface endpoints `ssm`, `ssmmessages`, `ec2messages` (private DNS on, SG allows 443 from the VPC). ⚠️ Interface endpoints cost per hour each. Delete them right after.
> NAT ছাড়া `pri-vm`-এ Session Manager চালাতে ইন্টারফেস এন্ডপয়েন্ট যোগ করুন (প্রতি ঘণ্টা খরচ আছে)।

### Flow logs (optional) | ফ্লো লগ (ঐচ্ছিক)

```bash
aws logs create-log-group --log-group-name /course/vpc-flow
# needs an IAM role for delivery; easiest via console: VPC → Flow logs → Create → CloudWatch Logs
```

### 🧹 Cleanup (order matters!) | ক্লিনআপ (ক্রম গুরুত্বপূর্ণ!)

```bash
aws ec2 terminate-instances --instance-ids $PUBVM $PRIVM
aws ec2 wait instance-terminated --instance-ids $PUBVM $PRIVM
aws ec2 delete-security-group --group-id $SG
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $S3EP
for s in $PUB1 $PUB2 $PRI1 $PRI2; do aws ec2 delete-subnet --subnet-id $s; done
aws ec2 delete-route-table --route-table-id $RT_PUB
aws ec2 delete-route-table --route-table-id $RT_PRI
aws ec2 detach-internet-gateway --internet-gateway-id $IGW --vpc-id $VPC
aws ec2 delete-internet-gateway --internet-gateway-id $IGW
aws ec2 delete-vpc --vpc-id $VPC
```

**English:** ~20 commands to create, ~10 to delete, and you must remember the order and every ID. **Terraform does all of this from one file**, and `terraform destroy` knows the order. That's Week 15.
**বাংলা:** তৈরিতে ~২০টি, মুছতে ~১০টি কমান্ড, ক্রম ও ID মনে রাখতে হয়। **Terraform এক ফাইলে সব করে**, আর `terraform destroy` ক্রম নিজেই জানে।

---

## ✅ Exercises | অনুশীলন

1. Design CIDRs for dev, staging and prod VPCs, each with 3 AZs × (public, private, db) subnets. No overlaps. | তিন এনভায়রনমেন্টের CIDR নকশা।
2. Add a NAT Gateway to the lab (Elastic IP + `create-nat-gateway` in `$PUB1` + route in `rt-private`), test from `pri-vm`, then **delete it immediately**. | NAT যোগ করে পরীক্ষা ও মুছে ফেলুন।
3. Write NACL rules that block `198.51.100.0/24` from the public subnets but allow everything else. Remember the ephemeral ports. | NACL নিয়ম লিখুন।
4. Why can't VPC peering be used transitively (A↔B↔C)? What solves that? | কেন transitive নয়?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What makes a subnet public vs private? | সাবনেট পাবলিক/প্রাইভেট কীসে?
2. Internet Gateway vs NAT Gateway? | IGW বনাম NAT?
3. Security group vs NACL? | SG বনাম NACL?
4. How can private instances access S3 without the internet? | ইন্টারনেট ছাড়া S3?
5. How would you connect 20 VPCs and an on-prem network? | ২০টি VPC ও অন-প্রেম কীভাবে সংযুক্ত করবেন?

## 📚 Resources | রিসোর্স

- [VPC user guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC with public and private subnets example](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html)
- [CIDR calculator](https://www.davidc.net/sites/default/subnets/subnets.html)

---

[⬅️ Day 063](day-063-ec2-ami-ebs.md) | [🏠 Home](../README.md) | [Day 065 ➡️](day-065-s3-cloudfront.md)
