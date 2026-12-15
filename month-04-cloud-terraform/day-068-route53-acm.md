# Day 068: Route 53 & Certificate Manager | দিন ৬৮: Route 53 ও সার্টিফিকেট ম্যানেজার

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 067](day-067-load-balancers-auto-scaling.md) | [🏠 Home](../README.md) | [Day 069 ➡️](day-069-cloudwatch-sns.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Host DNS zones in Route 53 and delegate a domain | Route 53-এ DNS জোন ও ডেলিগেশন
- Use alias records and routing policies (weighted, latency, failover) | অ্যালিয়াস ও রাউটিং পলিসি
- Issue free TLS certificates with ACM (DNS validation) | ACM দিয়ে ফ্রি TLS সার্টিফিকেট
- Put HTTPS on an ALB with an HTTP→HTTPS redirect | ALB-তে HTTPS

---

## 🌐 1. Route 53 Basics | Route 53-এর মূল বিষয়

**English:** **Route 53** is AWS's DNS service (port 53 → "Route 53"). It's a domain registrar, an authoritative DNS host and a health-checker in one. You learned DNS on Day 012. Today you operate it.
**বাংলা:** **Route 53** AWS-এর DNS সার্ভিস — ডোমেইন রেজিস্ট্রার, অথরিটেটিভ DNS ও হেলথ-চেকার একসাথে। Day 012-এ DNS শিখেছেন; আজ চালাবেন।

```mermaid
sequenceDiagram
    participant B as 🌐 Browser
    participant R as Resolver (ISP / 1.1.1.1)
    participant TLD as .com servers
    participant R53 as Route 53 (your hosted zone)
    B->>R: notes.example.com?
    R->>TLD: who is authoritative for example.com?
    TLD-->>R: NS ns-123.awsdns-45.com ... (set at your registrar)
    R->>R53: notes.example.com A?
    R53-->>R: ALIAS → ALB IPs (TTL 60)
    R-->>B: 13.x.x.x
```

| Concept | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **Hosted zone** | Container for a domain's records (public or private/VPC-only), ~$0.50/month | ডোমেইনের রেকর্ডের পাত্র |
| **NS delegation** | At your registrar, set the 4 Route 53 name servers | রেজিস্ট্রারে NS সেট |
| **Alias record** | Route 53-only "A/AAAA" pointing at AWS resources (ALB, CloudFront, S3); works at the zone apex, free queries | AWS রিসোর্সের দিকে বিশেষ রেকর্ড |
| **CNAME** | Name → name. **Not allowed at the apex** (`example.com`) | apex-এ চলে না |
| **TTL** | How long resolvers cache. Lower it **before** migrations | ক্যাশের সময় |

### Routing policies | রাউটিং পলিসি

| Policy | What it does (EN) | কাজ (বাংলা) | Use case |
|--------|-------------------|-------------|----------|
| **Simple** | One answer | একটি উত্তর | Single endpoint |
| **Weighted** | Split by weight (90/10) | ওজন অনুযায়ী ভাগ | Canary between stacks/regions (Day 052) |
| **Latency** | Lowest-latency region for the user | কম ল্যাটেন্সির রিজিয়ন | Multi-region apps |
| **Failover** | Primary, or secondary if health check fails | প্রাইমারি না চললে সেকেন্ডারি | DR / maintenance page |
| **Geolocation / Geoproximity** | By user's country/location | দেশ/অবস্থান অনুযায়ী | Compliance, localization |
| **Multivalue** | Up to 8 healthy random answers | ৮টি সুস্থ উত্তর | Simple client-side LB |

```mermaid
flowchart LR
    U["👤 user"] --> R53{"Route 53<br/>failover policy"}
    R53 -- "PRIMARY (health ✅)" --> A["⚖️ ALB ap-south-1"]
    R53 -. "SECONDARY (if primary ❌)" .-> B["🪣 S3/CloudFront<br/>'we'll be right back' page"]
    HC["🩺 Health check /health every 30s"] --> A
```

## 🔒 2. AWS Certificate Manager (ACM) | ACM

**English:** **ACM** issues **free**, auto-renewing public TLS certificates for use on **ALB, CloudFront and API Gateway**. You can't download the private key (so they won't work on a plain EC2 Nginx; use Let's Encrypt there, Day 022). Validation by **DNS record** is recommended: it renews forever automatically.
**বাংলা:** **ACM** ALB, CloudFront ও API Gateway-তে ব্যবহারের জন্য **ফ্রি**, স্বয়ংক্রিয়ভাবে নবায়নযোগ্য সার্টিফিকেট দেয়। প্রাইভেট কী ডাউনলোড করা যায় না (EC2-এর Nginx-এ Let's Encrypt ব্যবহার করুন)। **DNS ভ্যালিডেশন** সুপারিশকৃত।

> ⚠️ **CloudFront certificates must be in `us-east-1`**, whatever region your app is in. ALB certificates must be in the **ALB's region**.
> CloudFront-এর সার্টিফিকেট অবশ্যই `us-east-1`-এ; ALB-এর সার্টিফিকেট ALB-এর রিজিয়নে।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

> 📌 **You need a domain** for the full lab. Buy a cheap one (Route 53 Registrar or any registrar; some TLDs cost a few dollars per year), or use a **subdomain** of a domain you already have (`aws.yourdomain.com`), delegated to Route 53. No domain? Do Part 4 (private hosted zone) and read the rest.
> সম্পূর্ণ ল্যাবে ডোমেইন লাগবে — সস্তা ডোমেইন কিনুন বা বিদ্যমান ডোমেইনের সাবডোমেইন ব্যবহার করুন। না থাকলে Part 4 করুন।

```bash
export AWS_PROFILE=course AWS_REGION=ap-south-1
DOMAIN=aws.example.com          # 👈 your (sub)domain | আপনার ডোমেইন
```

### Part 1: Hosted zone & delegation | পর্ব ১: হোস্টেড জোন ও ডেলিগেশন

```bash
ZONE_ID=$(aws route53 create-hosted-zone --name $DOMAIN --caller-reference "lab-$(date +%s)" \
  --query 'HostedZone.Id' --output text | cut -d/ -f3)
aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers' --output text
```

**Delegate | ডেলিগেট করুন:**
- **Whole domain:** set these 4 NS at your **registrar**. | রেজিস্ট্রারে ৪টি NS
- **Subdomain** `aws.example.com`: in the **parent** zone (wherever `example.com` DNS is hosted), add an **NS record** for `aws` with these 4 values. | প্যারেন্ট জোনে `aws`-এর NS রেকর্ড

```bash
dig +short NS $DOMAIN         # should show awsdns servers (may take minutes) | awsdns দেখাবে
```

### Part 2: ACM certificate (DNS validation) | পর্ব ২: ACM সার্টিফিকেট

```bash
CERT_ARN=$(aws acm request-certificate --domain-name "notes.$DOMAIN" \
  --subject-alternative-names "*.$DOMAIN" --validation-method DNS --query CertificateArn --output text)
sleep 10
aws acm describe-certificate --certificate-arn $CERT_ARN \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord' > val.json
cat val.json        # {"Name": "_abc.notes.aws.example.com.", "Type": "CNAME", "Value": "_xyz.acm-validations.aws."}

cat > change.json <<EOF
{ "Changes": [{ "Action": "UPSERT", "ResourceRecordSet": {
    "Name": "$(jq -r .Name val.json)", "Type": "CNAME", "TTL": 300,
    "ResourceRecords": [{ "Value": "$(jq -r .Value val.json)" }] } }] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://change.json
aws acm wait certificate-validated --certificate-arn $CERT_ARN       # usually 1–5 min ✅
```

> 💡 The wildcard `*.domain` and `notes.domain` share the same validation CNAME here, so one record is enough. If ACM shows two different records, create both.
> দুটি আলাদা রেকর্ড দেখালে দুটোই তৈরি করুন।

### Part 3: HTTPS on the ALB + alias record | পর্ব ৩: ALB-তে HTTPS ও অ্যালিয়াস

Recreate the Day 067 ALB lab (Steps 1–4), then | Day 067-এর ALB আবার তৈরি করে:

```bash
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 443 --cidr 0.0.0.0/0

# HTTPS listener with a modern TLS policy | আধুনিক TLS পলিসিসহ HTTPS লিসেনার
aws elbv2 create-listener --load-balancer-arn $ALB_ARN --protocol HTTPS --port 443 \
  --certificates CertificateArn=$CERT_ARN \
  --ssl-policy ELBSecurityPolicy-TLS13-1-2-2021-06 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN

# Turn :80 into a redirect | :80 কে রিডাইরেক্ট বানান
HTTP_LISTENER=$(aws elbv2 describe-listeners --load-balancer-arn $ALB_ARN \
  --query 'Listeners[?Port==`80`].ListenerArn' --output text)
aws elbv2 modify-listener --listener-arn $HTTP_LISTENER --default-actions \
  'Type=redirect,RedirectConfig={Protocol=HTTPS,Port=443,StatusCode=HTTP_301}'

# Alias record notes.$DOMAIN → ALB | অ্যালিয়াস রেকর্ড
ALB_ZONE=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN --query 'LoadBalancers[0].CanonicalHostedZoneId' --output text)
cat > alias.json <<EOF
{ "Changes": [{ "Action": "UPSERT", "ResourceRecordSet": {
    "Name": "notes.$DOMAIN", "Type": "A",
    "AliasTarget": { "HostedZoneId": "$ALB_ZONE", "DNSName": "dualstack.$ALB_DNS", "EvaluateTargetHealth": true } } }] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://alias.json

curl -sI "http://notes.$DOMAIN" | head -3       # 301 → https ✅
curl -s  "https://notes.$DOMAIN"                 # 🔒 valid certificate ✅
```

### Part 4: Weighted routing (works with a private zone too) | পর্ব ৪: ওজনভিত্তিক রাউটিং

```bash
# Two records with the same name, different weights | একই নাম, ভিন্ন ওজন
cat > weighted.json <<EOF
{ "Changes": [
  { "Action": "UPSERT", "ResourceRecordSet": { "Name": "app.$DOMAIN", "Type": "A", "TTL": 10,
    "SetIdentifier": "blue",  "Weight": 90, "ResourceRecords": [{ "Value": "192.0.2.10" }] } },
  { "Action": "UPSERT", "ResourceRecordSet": { "Name": "app.$DOMAIN", "Type": "A", "TTL": 10,
    "SetIdentifier": "green", "Weight": 10, "ResourceRecords": [{ "Value": "192.0.2.20" }] } }
] }
EOF
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://weighted.json

# Ask Route 53 directly 100 times (bypass caches) | সরাসরি Route 53-কে ১০০ বার জিজ্ঞেস
NS1=$(aws route53 get-hosted-zone --id $ZONE_ID --query 'DelegationSet.NameServers[0]' --output text)
for i in $(seq 100); do dig +short @$NS1 app.$DOMAIN; done | sort | uniq -c
#   ~90 192.0.2.10   ~10 192.0.2.20   🐤 DNS canary
```

> 💡 **DNS-based canary caveat:** clients and resolvers cache answers (TTL), so the split is approximate and rollback isn't instant. For precise canaries, use ALB weighted target groups (Day 052/067).
> DNS ক্যানারি আনুমানিক; নিখুঁত ক্যানারির জন্য ALB weighted target group ব্যবহার করুন।

**No domain? Private hosted zone | ডোমেইন নেই? প্রাইভেট জোন:**
```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
aws route53 create-hosted-zone --name course.internal --caller-reference "priv-$(date +%s)" \
  --vpc VPCRegion=$AWS_REGION,VPCId=$VPC_ID --hosted-zone-config PrivateZone=true
# Records resolve only inside the VPC, e.g. db.course.internal → RDS endpoint (CNAME)
# শুধু VPC-র ভেতরে রিজলভ হয়
```

### 🧹 Cleanup | ক্লিনআপ

```bash
# 1. Delete the ALB lab resources (Day 067 cleanup) | ALB ল্যাব মুছুন
# 2. Delete all non-NS/SOA records, then the zone | NS/SOA ছাড়া সব রেকর্ড, তারপর জোন
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Type!='NS' && Type!='SOA']" --output json > rr.json
jq '{Changes: map({Action:"DELETE", ResourceRecordSet: .})}' rr.json > del.json
[ "$(jq '.Changes|length' del.json)" -gt 0 ] && aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID --change-batch file://del.json
aws route53 delete-hosted-zone --id $ZONE_ID
aws acm delete-certificate --certificate-arn $CERT_ARN
# (Remove the NS delegation from the parent zone/registrar too) | প্যারেন্ট থেকে NS ডেলিগেশন সরান
```

> 💡 If you'll do **Day 080** soon, keep the hosted zone ($0.50/month) and certificate (free). The project can use them.
> Day 080 শিগগির করলে জোন ও সার্টিফিকেট রেখে দিতে পারেন।

---

## ✅ Exercises | অনুশীলন

1. Create a Route 53 health check on `https://notes.$DOMAIN/health` and a **failover** record pair (primary ALB, secondary S3 static "maintenance" site). | ফেইলওভার রেকর্ড।
2. Why can't you put a CNAME at `example.com`? How does an alias solve it? | apex-এ CNAME কেন নয়?
3. You'll migrate DNS to a new load balancer tomorrow. What do you do with TTL today? | TTL নিয়ে আজ কী করবেন?
4. Request a certificate in `us-east-1` and attach it to the Day 065 CloudFront distribution with an alternate domain name. | CloudFront-এ কাস্টম ডোমেইন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What's an alias record and how is it different from a CNAME? | অ্যালিয়াস বনাম CNAME?
2. Explain weighted, latency and failover routing. | রাউটিং পলিসি ব্যাখ্যা।
3. How does ACM DNS validation work, and why is it preferred? | DNS ভ্যালিডেশন কেন?
4. Where must a certificate for CloudFront live? | CloudFront সার্টিফিকেট কোথায়?
5. How do you redirect HTTP to HTTPS on an ALB? | ALB-তে HTTP→HTTPS?

## 📚 Resources | রিসোর্স

- [Route 53 routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [Alias vs CNAME](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html)
- [ACM DNS validation](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html)

---

[⬅️ Day 067](day-067-load-balancers-auto-scaling.md) | [🏠 Home](../README.md) | [Day 069 ➡️](day-069-cloudwatch-sns.md)
