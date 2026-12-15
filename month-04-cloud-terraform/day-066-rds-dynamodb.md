# Day 066: RDS & DynamoDB | দিন ৬৬: RDS ও DynamoDB

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 065](day-065-s3-cloudfront.md) | [🏠 Home](../README.md) | [Day 067 ➡️](day-067-load-balancers-auto-scaling.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Know what a managed database gives you, and what it doesn't | ম্যানেজড ডেটাবেস কী দেয় ও কী দেয় না
- Understand RDS Multi-AZ, read replicas, backups and parameter groups | Multi-AZ, রিড রেপ্লিকা, ব্যাকআপ
- Launch a private RDS PostgreSQL with its password in Secrets Manager | Secrets Manager-এ পাসওয়ার্ডসহ প্রাইভেট RDS
- Model data in DynamoDB (partition/sort keys) | DynamoDB-তে ডেটা মডেলিং

---

## 🗄️ 1. Why a Managed Database? | কেন ম্যানেজড ডেটাবেস?

**English:** On Day 040 Postgres ran in a container on your VM. Then **you** own backups, patching, failover, monitoring and disk growth. **RDS** (Relational Database Service) runs PostgreSQL/MySQL/MariaDB/Oracle/SQL Server for you. **Aurora** is AWS's cloud-native MySQL/Postgres-compatible engine.
**বাংলা:** Day 040-এ Postgres আপনার VM-এর কন্টেইনারে চলত — ব্যাকআপ, প্যাচ, ফেইলওভার সব **আপনার** দায়িত্ব। **RDS** এগুলো আপনার হয়ে চালায়।

| Task | Self-managed (EC2/Docker) | RDS |
|------|---------------------------|-----|
| Install & patch engine/OS | 👤 You | ☁️ AWS (maintenance window) |
| Automated backups + point-in-time restore | 👤 You (cron + pg_dump + S3) | ☁️ Built-in (1–35 days) |
| Failover to standby | 👤 Hard | ☁️ **Multi-AZ**, ~1–2 min automatic |
| Read scaling | 👤 Configure replication | ☁️ **Read replicas** (one click) |
| Schema, queries, indexes, users | 👤 You | 👤 **Still you** |
| OS/SSH access | ✅ | ❌ None |

```mermaid
flowchart LR
    APP["🖥️ app (private subnets)"] -- "writes + reads<br/>notes-db.xxxx.rds.amazonaws.com" --> P
    subgraph AZA["AZ a"]
        P["🟢 Primary"]
    end
    subgraph AZB["AZ b"]
        S["⚪ Standby (Multi-AZ)<br/>synchronous, NOT readable"]
    end
    subgraph AZC["AZ c"]
        RR["📖 Read replica<br/>async, readable endpoint"]
    end
    P == "sync replication" ==> S
    P -. "async" .-> RR
    APP -- "reports / read-heavy" --> RR
```

| Feature | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|---------|--------------|------------------|
| **Multi-AZ** | **High availability**: same endpoint fails over to the standby | উচ্চ প্রাপ্যতা |
| **Read replica** | **Read scaling** (and cross-region DR) | পড়ার স্কেলিং |
| **Automated backups** | Daily snapshot + transaction logs → restore to any second | যেকোনো মুহূর্তে রিস্টোর |
| **Parameter group** | Engine settings (`max_connections`, `log_min_duration_statement`) | ইঞ্জিন সেটিং |
| **Subnet group** | Which (private!) subnets the DB may use | কোন সাবনেটে থাকবে |
| **RDS Proxy** | Connection pooling (great with Lambda) | কানেকশন পুলিং |

> ⚠️ **Interview classic:** Multi-AZ ≠ read scaling. The standby **can't serve reads** (for the classic single-standby deployment).
> Multi-AZ-এর স্ট্যান্ডবাই থেকে পড়া যায় না।

## ⚡ 2. DynamoDB | ডাইনামোডিবি

**English:** **DynamoDB** is a fully managed **NoSQL key-value/document** database. It has single-digit-millisecond latency at any scale, no servers or connections to manage, and pay-per-request pricing. The trade-off: you must **design for your access patterns** up front, because there are no joins and only limited ad-hoc queries.
**বাংলা:** **DynamoDB** সম্পূর্ণ ম্যানেজড **NoSQL** ডেটাবেস — যেকোনো স্কেলে মিলিসেকেন্ড ল্যাটেন্সি, সার্ভার নেই, অনুরোধপ্রতি বিল। শর্ত: **অ্যাক্সেস প্যাটার্ন** আগে থেকে ডিজাইন করতে হয় — join নেই।

| Concept | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **Partition key (PK)** | Hashed to choose the storage partition; must spread load evenly | লোড ছড়ানোর মূল কী |
| **Sort key (SK)** | Orders items within one PK; enables range queries | PK-এর ভেতরে ক্রম |
| **GSI** | Global secondary index: query by another attribute | অন্য অ্যাট্রিবিউটে কোয়েরি |
| **On-demand vs provisioned** | Pay per request vs pre-set capacity | অনুরোধপ্রতি বনাম পূর্বনির্ধারিত |
| **TTL** | Auto-delete items after a timestamp | স্বয়ংক্রিয় মুছে ফেলা |

### RDS or DynamoDB? | কোনটি?

| Choose **RDS/Aurora** when (EN) | Choose **DynamoDB** when (EN) |
|---------------------------------|-------------------------------|
| Relational data, joins, transactions across tables | Known key-based access patterns |
| Ad-hoc SQL queries, reporting | Massive scale, spiky traffic, serverless (Lambda) |
| Existing app expects Postgres (our notes-stack!) | Sessions, carts, leaderboards, IoT, feature flags |
| **বাংলা:** রিলেশনাল ডেটা, SQL | **বাংলা:** কী-ভিত্তিক, বিশাল স্কেল |

---

## 🛠️ Hands-on Lab 1: Private RDS PostgreSQL | হাতে-কলমে ১: প্রাইভেট RDS

> 💰 `db.t4g.micro` + 20 GB gp3, single-AZ (free-tier eligible on eligible accounts). Creating it takes ~10 minutes. **Delete it today.**
> তৈরি হতে ~১০ মিনিট লাগে। **আজই মুছুন।**

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID --query 'Subnets[].SubnetId' --output text)

# Security groups: app → db only | শুধু app থেকে db-তে
APP_SG=$(aws ec2 create-security-group --group-name notes-app-sg --description "notes app" --vpc-id $VPC_ID --query GroupId --output text)
DB_SG=$(aws ec2 create-security-group --group-name notes-db-sg --description "notes db" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $DB_SG --protocol tcp --port 5432 --source-group $APP_SG

aws rds create-db-subnet-group --db-subnet-group-name notes-db-subnets \
  --db-subnet-group-description "notes db" --subnet-ids $SUBNETS

aws rds create-db-instance \
  --db-instance-identifier notes-db \
  --engine postgres --engine-version 16 \
  --db-instance-class db.t4g.micro \
  --allocated-storage 20 --storage-type gp3 --storage-encrypted \
  --master-username notesadmin \
  --manage-master-user-password \
  --db-name notes \
  --db-subnet-group-name notes-db-subnets \
  --vpc-security-group-ids $DB_SG \
  --no-publicly-accessible \
  --backup-retention-period 1 \
  --tags Key=Project,Value=course

aws rds wait db-instance-available --db-instance-identifier notes-db     # ~10 min ☕
read DB_HOST SECRET_ARN < <(aws rds describe-db-instances --db-instance-identifier notes-db \
  --query 'DBInstances[0].[Endpoint.Address,MasterUserSecret.SecretArn]' --output text)
echo "$DB_HOST"
```

| Flag | Why (EN) | কেন (বাংলা) |
|------|----------|-------------|
| `--manage-master-user-password` | RDS generates the password and stores/rotates it in **Secrets Manager**. It never appears in your shell history | পাসওয়ার্ড Secrets Manager-এ |
| `--no-publicly-accessible` | No public IP: reachable only inside the VPC | শুধু VPC-র ভেতর থেকে |
| `--storage-encrypted` | KMS encryption at rest | এনক্রিপশন |
| `--source-group $APP_SG` | Only instances in `notes-app-sg` can connect | শুধু app SG |

### Connect from an app instance | অ্যাপ ইনস্ট্যান্স থেকে সংযোগ

```bash
# Allow the EC2 role to read this one secret | রোলকে শুধু এই সিক্রেট পড়ার অনুমতি
aws iam put-role-policy --role-name notes-ec2-role --policy-name read-db-secret --policy-document "{
  \"Version\":\"2012-10-17\",
  \"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"secretsmanager:GetSecretValue\",\"Resource\":\"$SECRET_ARN\"}]}"

APP_IID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --instance-type t3.micro --security-group-ids $APP_SG \
  --iam-instance-profile Name=notes-ec2-profile --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=notes-app},{Key=Project,Value=course}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids $APP_IID
echo "export DB_HOST=$DB_HOST SECRET_ARN=$SECRET_ARN AWS_DEFAULT_REGION=$AWS_REGION"   # copy this line
aws ssm start-session --target $APP_IID
```

Inside the session | সেশনের ভেতরে:
```bash
sudo -i
export DB_HOST=... SECRET_ARN=... AWS_DEFAULT_REGION=ap-south-1      # paste | পেস্ট করুন
snap install aws-cli --classic && apt-get update -qq && apt-get install -y -qq postgresql-client jq
PGPASSWORD=$(aws secretsmanager get-secret-value --secret-id "$SECRET_ARN" --query SecretString --output text | jq -r .password)
export PGPASSWORD
psql "host=$DB_HOST user=notesadmin dbname=notes sslmode=require" -c "select version();"
psql "host=$DB_HOST user=notesadmin dbname=notes sslmode=require" -c \
  "create table notes(id serial primary key, text text not null); insert into notes(text) values ('hello from RDS');"
```

**English:** To run the notes API against RDS, set `DATABASE_URL=postgresql://notesadmin:<password>@<DB_HOST>:5432/notes?sslmode=require` and remove the `db` service from compose. Day 080 does this with Terraform, Secrets Manager, and an ASG.
**বাংলা:** notes API-কে RDS-এ চালাতে `DATABASE_URL` সেট করে compose থেকে `db` সার্ভিস বাদ দিন — Day 080-এ Terraform দিয়ে করবেন।

### Snapshots & restore (concept) | স্ন্যাপশট ও রিস্টোর

```bash
aws rds create-db-snapshot --db-instance-identifier notes-db --db-snapshot-identifier notes-manual-1
# Restore always creates a NEW instance (new endpoint) | রিস্টোর সবসময় নতুন ইনস্ট্যান্স
# aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier notes-db \
#   --target-db-instance-identifier notes-db-restored --restore-time 2026-12-14T10:00:00Z ...
```

## 🛠️ Hands-on Lab 2: DynamoDB | হাতে-কলমে ২: DynamoDB

**Access patterns | অ্যাক্সেস প্যাটার্ন:** "get all notes of a user, newest first" and "get one note". So `PK = user_id`, `SK = created_at#note_id`.

```bash
aws dynamodb create-table --table-name notes \
  --attribute-definitions AttributeName=user_id,AttributeType=S AttributeName=sk,AttributeType=S \
  --key-schema AttributeName=user_id,KeyType=HASH AttributeName=sk,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST --tags Key=Project,Value=course
aws dynamodb wait table-exists --table-name notes

for i in 1 2 3; do
  aws dynamodb put-item --table-name notes --item "{
    \"user_id\": {\"S\": \"alice\"},
    \"sk\":      {\"S\": \"2026-12-1${i}T10:00:00Z#n$i\"},
    \"text\":    {\"S\": \"note $i\"}}"
done
aws dynamodb put-item --table-name notes --item '{"user_id":{"S":"bob"},"sk":{"S":"2026-12-12T09:00:00Z#n9"},"text":{"S":"bob note"}}'

# Query: alice's notes, newest first | alice-এর নোট, নতুনটি আগে
aws dynamodb query --table-name notes \
  --key-condition-expression "user_id = :u" \
  --expression-attribute-values '{":u":{"S":"alice"}}' \
  --no-scan-index-forward --query 'Items[].text.S'

# Range: alice's notes since Dec 12 | ১২ ডিসেম্বর থেকে
aws dynamodb query --table-name notes \
  --key-condition-expression "user_id = :u AND sk >= :d" \
  --expression-attribute-values '{":u":{"S":"alice"},":d":{"S":"2026-12-12"}}' --query 'Items[].text.S'
```

> ⚠️ **`scan`** reads the **whole table** and costs accordingly. In production, design keys/GSIs so you almost always `query`.
> `scan` পুরো টেবিল পড়ে — খরচ বেশি; প্রায় সবসময় `query` ব্যবহার করুন।

### 🧹 Cleanup | ক্লিনআপ

```bash
aws ec2 terminate-instances --instance-ids $APP_IID
aws rds delete-db-instance --db-instance-identifier notes-db --skip-final-snapshot --delete-automated-backups
aws rds delete-db-snapshot --db-snapshot-identifier notes-manual-1
aws rds wait db-instance-deleted --db-instance-identifier notes-db      # ~5-10 min
aws rds delete-db-subnet-group --db-subnet-group-name notes-db-subnets
aws ec2 wait instance-terminated --instance-ids $APP_IID
aws ec2 delete-security-group --group-id $DB_SG
aws ec2 delete-security-group --group-id $APP_SG
aws iam delete-role-policy --role-name notes-ec2-role --policy-name read-db-secret
aws dynamodb delete-table --table-name notes
# The RDS-managed secret is deleted with the instance | RDS-এর সিক্রেট ইনস্ট্যান্সের সাথে মুছে যায়
```

---

## ✅ Exercises | অনুশীলন

1. Modify the instance to Multi-AZ (`modify-db-instance --multi-az --apply-immediately`), then `reboot-db-instance --force-failover`. How long was the endpoint unavailable? (⚠️ doubles cost, so delete soon) | ফেইলওভার পরীক্ষা।
2. Create a custom parameter group that logs queries slower than 500 ms. | ধীর কোয়েরি লগ।
3. Add a GSI to the DynamoDB table to find notes by `tag`. | GSI যোগ করুন।
4. Add a TTL attribute so notes in a `trash#` sort-key prefix auto-delete after 30 days. | TTL দিয়ে স্বয়ংক্রিয় মুছে ফেলা।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Multi-AZ vs read replicas? | Multi-AZ বনাম রিড রেপ্লিকা?
2. How do you restore an RDS database to 10:42 yesterday? | গতকাল ১০:৪২-এ রিস্টোর কীভাবে?
3. How should an application get its database password on AWS? | অ্যাপ DB পাসওয়ার্ড কীভাবে পাবে?
4. When would you choose DynamoDB over PostgreSQL? | কখন DynamoDB?
5. What's a hot partition and how do you avoid it? | হট পার্টিশন কী?

## 📚 Resources | রিসোর্স

- [RDS user guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [RDS + Secrets Manager](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html)
- [DynamoDB best practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- Alex DeBrie: *The DynamoDB Book*

---

[⬅️ Day 065](day-065-s3-cloudfront.md) | [🏠 Home](../README.md) | [Day 067 ➡️](day-067-load-balancers-auto-scaling.md)
