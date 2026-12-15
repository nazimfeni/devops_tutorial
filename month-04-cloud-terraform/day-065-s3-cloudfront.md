# Day 065: S3 & CloudFront | দিন ৬৫: S3 ও CloudFront

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 064](day-064-vpc-networking.md) | [🏠 Home](../README.md) | [Day 066 ➡️](day-066-rds-dynamodb.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand S3 buckets, objects, keys and storage classes | S3 বাকেট, অবজেক্ট ও স্টোরেজ ক্লাস
- Secure buckets: Block Public Access, bucket policies, encryption | বাকেট সুরক্ষা
- Use versioning, lifecycle rules and presigned URLs | ভার্সনিং, লাইফসাইকেল ও presigned URL
- Serve a static site privately through CloudFront with OAC | CloudFront দিয়ে স্ট্যাটিক সাইট

---

## 🪣 1. S3 Fundamentals | S3-এর মূল বিষয়

**English:** **S3** (Simple Storage Service) is **object storage**. It stores files (objects) in **buckets** and is accessed over HTTP APIs, with practically unlimited size and 99.999999999% (11 nines) durability. It's used for backups, logs, static websites, data lakes, Terraform state (Day 073) and artifacts.
**বাংলা:** **S3** হলো **অবজেক্ট স্টোরেজ** — **বাকেটে** ফাইল (অবজেক্ট) রাখে, HTTP API দিয়ে ব্যবহার হয়; কার্যত অসীম আকার, ১১-নাইন টেকসইতা। ব্যাকআপ, লগ, স্ট্যাটিক সাইট, Terraform state ইত্যাদির জন্য।

| Concept | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **Bucket** | Container; name is **globally unique**; lives in one region | বিশ্বব্যাপী অনন্য নামের পাত্র |
| **Object** | File + metadata, up to 5 TB | ফাইল + মেটাডেটা |
| **Key** | Full "path" of an object: `logs/2026/12/app.log` (folders are just prefixes) | অবজেক্টের নাম/পাথ |
| **Block vs object storage** | EBS = disk for one server; S3 = HTTP API for many clients | EBS ডিস্ক; S3 API |

### Storage classes | স্টোরেজ ক্লাস

| Class | Use case (EN) | ব্যবহার (বাংলা) | Retrieval |
|-------|---------------|-----------------|-----------|
| **Standard** | Frequently accessed | ঘন ঘন ব্যবহৃত | Instant |
| **Intelligent-Tiering** | Unknown pattern, auto-moves | অজানা প্যাটার্ন | Instant |
| **Standard-IA / One Zone-IA** | Infrequent, but fast when needed | কম ব্যবহৃত | Instant (retrieval fee) |
| **Glacier Instant / Flexible / Deep Archive** | Archives, compliance | আর্কাইভ | ms → minutes → 12 h |

## 🔒 2. Security: Private by Default | সুরক্ষা: ডিফল্টভাবে প্রাইভেট

```mermaid
flowchart TD
    R["Request for s3://bucket/key"] --> BPA{"🛑 Block Public Access<br/>(account + bucket)"}
    BPA -- "public request & BPA on" --> X["❌ Denied"]
    BPA -- ok --> P{"IAM policy (caller)<br/>+ Bucket policy (resource)"}
    P -- "explicit allow, no deny" --> OK["✅ Allowed"]
    P -- otherwise --> X
```

| Control | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|---------|--------------|------------------|
| **Block Public Access** | Safety net that overrides any public policy/ACL. Keep it **ON** | পাবলিক হওয়া ঠেকানোর নিরাপত্তা জাল |
| **Bucket policy** | Resource-based JSON policy (cross-account, CloudFront, TLS-only) | রিসোর্স-ভিত্তিক পলিসি |
| **Object Ownership = Bucket owner enforced** | Disables ACLs (modern default) | ACL বন্ধ |
| **Default encryption** | SSE-S3 (default) or SSE-KMS | ডিফল্ট এনক্রিপশন |
| **Versioning** | Keep every version, protecting against overwrite/delete | প্রতিটি ভার্সন রাখা |
| **Presigned URL** | Temporary link to a private object | অস্থায়ী লিংক |

## 🌍 3. CloudFront (CDN) | CloudFront

**English:** **CloudFront** caches content at **edge locations** near users, which means lower latency, HTTPS, DDoS protection (AWS Shield Standard) and less load on your origin. With **Origin Access Control (OAC)**, the bucket stays **private** and only CloudFront can read it.
**বাংলা:** **CloudFront** ব্যবহারকারীর কাছের **এজ লোকেশনে** কনটেন্ট ক্যাশ করে — কম ল্যাটেন্সি, HTTPS, DDoS সুরক্ষা। **OAC** দিয়ে বাকেট **প্রাইভেট** থাকে, শুধু CloudFront পড়তে পারে।

```mermaid
flowchart LR
    U["👤 User in Dhaka"] -- "HTTPS" --> E["📍 Edge (cache)"]
    E -- "cache miss only<br/>(signed by OAC)" --> S3["🪣 Private S3 bucket"]
    X["👤 Direct S3 URL"] -. "❌ AccessDenied" .-> S3
```

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="notes-site-$ACCOUNT_ID"          # globally unique | বিশ্বব্যাপী অনন্য
```

### Part 1: Bucket basics | পর্ব ১: বাকেট বেসিক

```bash
aws s3 mb "s3://$BUCKET" --region $AWS_REGION
aws s3api get-public-access-block --bucket "$BUCKET"     # all true ✅ (default)
aws s3api put-bucket-versioning --bucket "$BUCKET" --versioning-configuration Status=Enabled

mkdir -p site && cat > site/index.html <<'EOF'
<!doctype html><meta charset="utf-8">
<h1>📝 Notes: static frontend on S3 + CloudFront</h1>
<p>v1</p>
EOF
aws s3 sync site/ "s3://$BUCKET/"                  # like rsync | rsync-এর মতো
aws s3 ls "s3://$BUCKET/"
curl -sI "https://$BUCKET.s3.$AWS_REGION.amazonaws.com/index.html" | head -1   # 403 Forbidden 🔒 (good!)
```

### Part 2: Versioning saves you | পর্ব ২: ভার্সনিং বাঁচায়

```bash
sed -i 's/v1/v2/' site/index.html && aws s3 sync site/ "s3://$BUCKET/"
aws s3 rm "s3://$BUCKET/index.html"                # "oops, deleted" | ভুলে মুছে ফেলা
aws s3api list-object-versions --bucket "$BUCKET" --prefix index.html \
  --query '{versions:Versions[].[VersionId,IsLatest],deletes:DeleteMarkers[].[VersionId,IsLatest]}'
# Restore = delete the delete marker | ডিলিট মার্কার মুছলেই ফেরত
DM=$(aws s3api list-object-versions --bucket "$BUCKET" --prefix index.html --query 'DeleteMarkers[0].VersionId' --output text)
aws s3api delete-object --bucket "$BUCKET" --key index.html --version-id "$DM"
aws s3 cp "s3://$BUCKET/index.html" - | grep v2    # back ✅
```

### Part 3: Presigned URL | পর্ব ৩: Presigned URL

```bash
URL=$(aws s3 presign "s3://$BUCKET/index.html" --expires-in 120)
curl -s "$URL" | head -2        # works for 2 minutes | ২ মিনিট কাজ করবে
```

### Part 4: Lifecycle rule | পর্ব ৪: লাইফসাইকেল নিয়ম

```bash
cat > lifecycle.json <<'EOF'
{
  "Rules": [{
    "ID": "expire-old-versions",
    "Status": "Enabled",
    "Filter": {},
    "NoncurrentVersionExpiration": { "NoncurrentDays": 30 },
    "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
  }, {
    "ID": "archive-logs",
    "Status": "Enabled",
    "Filter": { "Prefix": "logs/" },
    "Transitions": [{ "Days": 30, "StorageClass": "STANDARD_IA" }, { "Days": 90, "StorageClass": "GLACIER" }],
    "Expiration": { "Days": 365 }
  }]
}
EOF
aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET" --lifecycle-configuration file://lifecycle.json
```

### Part 5: CloudFront with OAC | পর্ব ৫: OAC সহ CloudFront

```bash
OAC_ID=$(aws cloudfront create-origin-access-control --origin-access-control-config \
  "{\"Name\":\"notes-oac\",\"SigningProtocol\":\"sigv4\",\"SigningBehavior\":\"always\",\"OriginAccessControlOriginType\":\"s3\"}" \
  --query OriginAccessControl.Id --output text)

cat > dist.json <<EOF
{
  "CallerReference": "notes-$(date +%s)",
  "Comment": "notes static site",
  "Enabled": true,
  "DefaultRootObject": "index.html",
  "Origins": { "Quantity": 1, "Items": [{
    "Id": "s3origin",
    "DomainName": "$BUCKET.s3.$AWS_REGION.amazonaws.com",
    "OriginAccessControlId": "$OAC_ID",
    "S3OriginConfig": { "OriginAccessIdentity": "" }
  }]},
  "DefaultCacheBehavior": {
    "TargetOriginId": "s3origin",
    "ViewerProtocolPolicy": "redirect-to-https",
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
    "Compress": true
  },
  "PriceClass": "PriceClass_200"
}
EOF
# 658327ea-… = AWS managed "CachingOptimized" policy | AWS ম্যানেজড ক্যাশ পলিসি
read DIST_ID DIST_DOMAIN < <(aws cloudfront create-distribution --distribution-config file://dist.json \
  --query 'Distribution.[Id,DomainName]' --output text)
echo "$DIST_ID $DIST_DOMAIN"
```

**Allow only this distribution to read the bucket | শুধু এই ডিস্ট্রিবিউশনকে পড়ার অনুমতি:**
```bash
cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowCloudFrontOAC",
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::$BUCKET/*",
    "Condition": { "StringEquals": {
      "AWS:SourceArn": "arn:aws:cloudfront::$ACCOUNT_ID:distribution/$DIST_ID"
    }}
  }, {
    "Sid": "DenyInsecureTransport",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::$BUCKET", "arn:aws:s3:::$BUCKET/*"],
    "Condition": { "Bool": { "aws:SecureTransport": "false" } }
  }]
}
EOF
aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://bucket-policy.json

aws cloudfront wait distribution-deployed --id "$DIST_ID"     # ~5 min
curl -s "https://$DIST_DOMAIN/" | grep h1          # ✅ served by CloudFront
curl -sI "https://$DIST_DOMAIN/" | grep -i x-cache # Miss → run again → Hit from cloudfront
```

### Part 6: Deploying new versions = invalidate cache | পর্ব ৬: নতুন ভার্সন = ক্যাশ ইনভ্যালিডেশন

```bash
sed -i 's/v2/v3/' site/index.html && aws s3 sync site/ "s3://$BUCKET/" --delete
aws cloudfront create-invalidation --distribution-id "$DIST_ID" --paths "/index.html"
```

> 💡 **Production pattern | প্রোডাকশন প্যাটার্ন:** fingerprinted assets (`app.3f9a2c.js`) cached for a year (`Cache-Control: max-age=31536000, immutable`), and `index.html` with a short TTL. Then you rarely need invalidations. This is how a CI/CD job deploys a frontend.
> ফিঙ্গারপ্রিন্টেড অ্যাসেট দীর্ঘ ক্যাশ, `index.html` ছোট TTL — তাহলে ইনভ্যালিডেশন খুব কম লাগে।

### 🧹 Cleanup | ক্লিনআপ

```bash
# 1. Disable, wait, then delete the distribution | ডিস্ট্রিবিউশন নিষ্ক্রিয় → মুছুন
ETAG=$(aws cloudfront get-distribution-config --id "$DIST_ID" --query ETag --output text)
aws cloudfront get-distribution-config --id "$DIST_ID" --query DistributionConfig | jq '.Enabled = false' > cfg.json
aws cloudfront update-distribution --id "$DIST_ID" --if-match "$ETAG" --distribution-config file://cfg.json
aws cloudfront wait distribution-deployed --id "$DIST_ID"
ETAG=$(aws cloudfront get-distribution-config --id "$DIST_ID" --query ETag --output text)
aws cloudfront delete-distribution --id "$DIST_ID" --if-match "$ETAG"
OAC_ETAG=$(aws cloudfront get-origin-access-control --id "$OAC_ID" --query ETag --output text)
aws cloudfront delete-origin-access-control --id "$OAC_ID" --if-match "$OAC_ETAG"

# 2. Empty a VERSIONED bucket (all versions + delete markers), then delete it
#    ভার্সনযুক্ত বাকেট খালি করুন (সব ভার্সন + মার্কার), তারপর মুছুন
for kind in Versions DeleteMarkers; do
  OBJS=$(aws s3api list-object-versions --bucket "$BUCKET" \
    --query "{Objects: $kind[].{Key:Key,VersionId:VersionId}}" --output json)
  echo "$OBJS" | grep -q '"Key"' && aws s3api delete-objects --bucket "$BUCKET" --delete "$OBJS"
done
aws s3 rb "s3://$BUCKET"
```

> `aws s3 rb --force` only deletes **current** versions, so a versioned bucket needs the loop above (up to 1000 objects per call).
> ভার্সনযুক্ত বাকেটে `rb --force` যথেষ্ট নয় — উপরের লুপ লাগে।

---

## ✅ Exercises | অনুশীলন

1. Write a bucket policy allowing only your account's role `notes-ec2-role` to `PutObject` under `backups/`. | রোলকে শুধু `backups/`-এ লেখার অনুমতি।
2. From an EC2 instance with `notes-ec2-role`, upload a `pg_dump` backup to S3 (add the needed policy to the role). | EC2 থেকে S3-এ ব্যাকআপ।
3. Add a GitHub Actions job that `aws s3 sync`s a `web/dist` folder and invalidates CloudFront using **OIDC** (Day 045). | GHA থেকে ফ্রন্টএন্ড ডিপ্লয়।
4. Compare the monthly cost of storing 1 TB in Standard vs Glacier Deep Archive. | খরচ তুলনা করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you make sure an S3 bucket is never public? | বাকেট কখনো পাবলিক না হওয়া কীভাবে নিশ্চিত?
2. What's the difference between object storage and block storage? | অবজেক্ট বনাম ব্লক স্টোরেজ?
3. How does versioning protect against deletion? | ভার্সনিং কীভাবে রক্ষা করে?
4. What is OAC and why use it with CloudFront? | OAC কী?
5. How do you deploy a static frontend without stale cache issues? | পুরনো ক্যাশ সমস্যা ছাড়া ফ্রন্টএন্ড ডিপ্লয়?

## 📚 Resources | রিসোর্স

- [S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)

---

[⬅️ Day 064](day-064-vpc-networking.md) | [🏠 Home](../README.md) | [Day 066 ➡️](day-066-rds-dynamodb.md)
