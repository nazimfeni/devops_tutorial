# Day 061: Cloud Computing Concepts | দিন ৬১: ক্লাউড কম্পিউটিং ধারণা

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 060](../month-03-cicd-ansible/day-060-month3-project.md) | [🏠 Home](../README.md) | [Day 062 ➡️](day-062-aws-iam-cli.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain what "the cloud" is and why companies use it | ক্লাউড কী ও কেন কোম্পানি এটি ব্যবহার করে
- Compare IaaS, PaaS, SaaS and serverless | IaaS, PaaS, SaaS ও সার্ভারলেস তুলনা
- Understand regions, Availability Zones and edge locations | রিজিয়ন, AZ ও এজ লোকেশন
- Know the shared responsibility model and cloud pricing models | শেয়ার্ড রেসপনসিবিলিটি ও প্রাইসিং মডেল

---

## ☁️ 1. What is Cloud Computing? | ক্লাউড কম্পিউটিং কী?

**English:** Cloud computing is **renting** computing resources (servers, storage, databases, networks) **on demand over the internet**, paying only for what you use. Someone else runs the data centers, and you get them through an **API**.

**বাংলা:** ক্লাউড কম্পিউটিং হলো ইন্টারনেটের মাধ্যমে **চাহিদামতো** কম্পিউটিং রিসোর্স (সার্ভার, স্টোরেজ, ডেটাবেস, নেটওয়ার্ক) **ভাড়া** নেওয়া — যতটুকু ব্যবহার, ততটুকু বিল। ডেটা সেন্টার চালায় অন্য কেউ; আপনি পান একটি **API**।

**NIST's 5 essential characteristics | NIST-এর ৫টি বৈশিষ্ট্য:**

| # | Characteristic (EN) | বৈশিষ্ট্য (বাংলা) |
|---|---------------------|-------------------|
| 1 | **On-demand self-service:** create a server in seconds, no ticket | নিজে নিজে, কয়েক সেকেন্ডে |
| 2 | **Broad network access:** reach it from anywhere | যেকোনো জায়গা থেকে |
| 3 | **Resource pooling:** many customers share huge hardware pools | বিশাল শেয়ার্ড হার্ডওয়্যার |
| 4 | **Rapid elasticity:** scale up/down automatically | দ্রুত বাড়ানো/কমানো |
| 5 | **Measured service:** pay per second/GB/request | ব্যবহার অনুযায়ী বিল |

### On-premises vs Cloud | অন-প্রেমিস বনাম ক্লাউড

| | 🏢 On-premises | ☁️ Cloud |
|--|----------------|----------|
| Cost model | **CapEx**: buy servers upfront | **OpEx**: pay monthly for usage |
| New server | Weeks (order, ship, rack) | Seconds (API call) |
| Capacity | Guess peak, often idle | Scale with demand |
| Global reach | Build your own data centers | Pick a region |
| Control | Full | Shared (provider manages hardware) |
| বাংলা | আগে কিনতে হয়, সপ্তাহ লাগে | মাসিক বিল, সেকেন্ডে সার্ভার |

```mermaid
xychart-beta
    title "Capacity vs demand | ক্ষমতা বনাম চাহিদা"
    x-axis ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug"]
    y-axis "Servers" 0 --> 12
    line [10,10,10,10,10,10,10,10]
    line [3,4,3,5,9,4,3,4]
```

> The flat line is on-prem capacity bought for the peak. Most months it sits idle, which is wasted money. In the cloud, capacity can **follow the demand line**.
> সমান লাইন = পিক অনুযায়ী কেনা অন-প্রেম ক্ষমতা, বেশিরভাগ মাসে অলস। ক্লাউডে ক্ষমতা চাহিদার সাথে চলে।

## 🍕 2. Service Models: IaaS, PaaS, SaaS | সার্ভিস মডেল

```mermaid
flowchart LR
    subgraph ON["🏢 On-prem"]
        direction TB
        o1["App"] --- o2["Data"] --- o3["Runtime"] --- o4["OS"] --- o5["Virtualization"] --- o6["Servers/Network"]
    end
    subgraph IA["IaaS (EC2)"]
        direction TB
        i1["App"] --- i2["Data"] --- i3["Runtime"] --- i4["OS"] --- i5["☁️ Virtualization"] --- i6["☁️ Servers/Network"]
    end
    subgraph PA["PaaS (Elastic Beanstalk, RDS)"]
        direction TB
        p1["App"] --- p2["Data"] --- p3["☁️ Runtime"] --- p4["☁️ OS"] --- p5["☁️ Virtualization"] --- p6["☁️ Servers"]
    end
    subgraph SA["SaaS (Gmail, Slack)"]
        direction TB
        s1["☁️ App"] --- s2["☁️ everything"]
    end
```

> Items without ☁️ are **your** responsibility. ☁️ = managed by the provider. | ☁️ ছাড়া অংশ **আপনার** দায়িত্ব।

| Model | You manage (EN) | আপনি সামলান (বাংলা) | AWS examples |
|-------|-----------------|---------------------|--------------|
| **IaaS** | OS, patches, runtime, app | OS থেকে অ্যাপ | EC2, EBS, VPC |
| **PaaS** | App + data only | শুধু অ্যাপ ও ডেটা | Elastic Beanstalk, RDS, App Runner |
| **CaaS** | Containers | কন্টেইনার | ECS, EKS, Fargate |
| **FaaS / Serverless** | Function code only | শুধু ফাংশন কোড | Lambda (Day 070) |
| **SaaS** | Nothing, just use it | কিছুই না | WorkMail, Gmail |

**Rule of thumb | মূলনীতি:** the higher you go, the **less ops work** but the **less control**. Most companies mix all of them.

## 🏢 3. Deployment Models | ডিপ্লয়মেন্ট মডেল

| Model | Meaning (EN) | অর্থ (বাংলা) |
|-------|--------------|--------------|
| **Public cloud** | AWS/Azure/GCP shared infrastructure | পাবলিক ক্লাউড |
| **Private cloud** | Cloud-like platform in your own DC (OpenStack, VMware) | নিজস্ব DC-তে ক্লাউড |
| **Hybrid** | On-prem + public cloud connected (VPN / Direct Connect) | অন-প্রেম + ক্লাউড সংযুক্ত |
| **Multi-cloud** | Several public clouds (Day 077) | একাধিক ক্লাউড |

## 🌍 4. AWS Global Infrastructure | AWS গ্লোবাল অবকাঠামো

```mermaid
flowchart TB
    subgraph R["🌏 Region: ap-south-1 (Mumbai)"]
        subgraph AZ1["🏢 AZ ap-south-1a<br/>(1+ data centers)"]
            D1["servers"]
        end
        subgraph AZ2["🏢 AZ ap-south-1b"]
            D2["servers"]
        end
        subgraph AZ3["🏢 AZ ap-south-1c"]
            D3["servers"]
        end
        AZ1 <-- "low-latency private fiber" --> AZ2 <--> AZ3
    end
    E["📍 Edge locations (CloudFront, Route 53)<br/>hundreds worldwide, incl. Dhaka"] -.-> R
```

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| **Region** | Geographic area with 3+ AZs, fully independent (`ap-south-1`) | ভৌগোলিক এলাকা, ৩+ AZ |
| **Availability Zone (AZ)** | One or more isolated data centers with separate power/network | আলাদা পাওয়ার/নেটওয়ার্কের ডেটা সেন্টার |
| **Edge location** | CDN/DNS point of presence near users | ব্যবহারকারীর কাছে CDN পয়েন্ট |

**Choosing a region | রিজিয়ন বাছাই:**
1. **Compliance/data residency:** must data stay in a country? | ডেটা কোন দেশে থাকতে হবে?
2. **Latency:** close to your users (for Bangladesh: `ap-south-1` Mumbai or `ap-southeast-1` Singapore) | ব্যবহারকারীর কাছে
3. **Service availability:** new services launch in `us-east-1` first | নতুন সার্ভিস আগে us-east-1-এ
4. **Price:** differs by region (often cheapest in `us-east-1`) | দাম রিজিয়নভেদে ভিন্ন

> 🛡️ **High availability rule:** always spread across **at least 2 AZs**. A single AZ *will* fail eventually.
> সবসময় কমপক্ষে **২টি AZ**-এ ছড়িয়ে রাখুন।

## 🤝 5. Shared Responsibility Model | শেয়ার্ড রেসপনসিবিলিটি মডেল

```mermaid
flowchart TB
    subgraph YOU["👤 YOU: security IN the cloud | আপনার দায়িত্ব"]
        Y1["Data & encryption choices"] --- Y2["IAM users, passwords, MFA"] --- Y3["OS patches (EC2), firewall rules (SGs)"] --- Y4["App code & config"]
    end
    subgraph AWS["☁️ AWS: security OF the cloud | AWS-এর দায়িত্ব"]
        A1["Physical data centers"] --- A2["Hardware, network"] --- A3["Hypervisor"] --- A4["Managed service internals (RDS engine patching…)"]
    end
    YOU --> AWS
```

**English:** Almost every famous "cloud breach" was the **customer's** side: public S3 buckets, leaked access keys, open security groups. AWS's data centers weren't hacked.
**বাংলা:** প্রায় সব বিখ্যাত "ক্লাউড ব্রিচ" ছিল **গ্রাহকের** ভুল — পাবলিক S3 বাকেট, ফাঁস হওয়া কী, খোলা সিকিউরিটি গ্রুপ।

## 💰 6. Pricing Models | প্রাইসিং মডেল

| Model | Discount | Commitment | Best for (EN) | উপযুক্ত (বাংলা) |
|-------|----------|------------|---------------|-----------------|
| **On-Demand** | 0% | None | Dev, unpredictable load | অনিশ্চিত লোড |
| **Savings Plans / Reserved** | up to ~72% | 1 or 3 years | Steady 24/7 baseline | স্থির বেসলাইন |
| **Spot** | up to ~90% | None, but can be **interrupted** with 2-minute notice | Batch, CI runners, stateless | বাধাযোগ্য কাজ |
| **Free plan / Free Tier** | Free (limits) | — | Learning! 🎓 | শেখা |

> 💸 **The 3 classic surprise bills | ৩টি ক্লাসিক অপ্রত্যাশিত বিল:**
> 1. Forgotten resources (NAT Gateway, load balancers, RDS) left running overnight or for a month
> 2. **Data transfer out** to the internet (ingress is free, egress isn't)
> 3. Public IPv4 addresses (charged hourly since 2024)
>
> From tomorrow, you'll set a **budget alert** before creating anything. Every lab in this month ends with a 🧹 **cleanup** section. **Never skip it.**
> আগামীকাল থেকে কিছু তৈরির আগে **বাজেট অ্যালার্ট** সেট করবেন; প্রতিটি ল্যাবের 🧹 ক্লিনআপ কখনো বাদ দেবেন না।

## 🏆 7. The Big Three | বড় তিন

| | AWS | Azure | GCP |
|--|-----|-------|-----|
| Market share | #1 | #2 | #3 |
| Strength | Breadth of services, maturity | Microsoft/enterprise integration | Data/ML, Kubernetes, networking |
| VM | EC2 | Virtual Machines | Compute Engine |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Managed K8s | EKS | AKS | GKE |

**English:** We learn **AWS** in depth (the most job postings), then map the concepts to Azure and GCP on Day 077. The concepts transfer: a VM is a VM.
**বাংলা:** আমরা গভীরভাবে **AWS** শিখব (সবচেয়ে বেশি চাকরি), তারপর Day 077-এ Azure ও GCP-তে ম্যাপ করব — ধারণাগুলো একই।

---

## 🛠️ Hands-on Lab: Region Latency & Cost Estimate | হাতে-কলমে: রিজিয়ন ল্যাটেন্সি ও খরচ হিসাব

### Part 1: Which region is closest to you? | কোন রিজিয়ন সবচেয়ে কাছে?

```bash
for r in ap-south-1 ap-southeast-1 ap-northeast-1 eu-west-1 us-east-1; do
  t=$(curl -s -o /dev/null -w "%{time_connect}" "https://ec2.$r.amazonaws.com/ping")
  awk -v r="$r" -v t="$t" 'BEGIN { printf "%-16s %6.0f ms\n", r, t * 1000 }'
done | sort -k2 -n
```

**English:** `time_connect` is roughly one TCP round trip. Pick the fastest region allowed by your compliance needs. We'll use **`ap-south-1`** in examples. Change it if another is better for you.
**বাংলা:** `time_connect` ≈ একটি TCP রাউন্ড ট্রিপ। আমরা উদাহরণে **`ap-south-1`** ব্যবহার করব — আপনার জন্য অন্যটি ভালো হলে বদলান।

### Part 2: Estimate the cost of `notes-stack` on AWS | AWS-এ `notes-stack`-এর খরচ হিসাব

Open the **[AWS Pricing Calculator](https://calculator.aws/)** and estimate the monthly cost of | এর মাসিক খরচ হিসাব করুন:

| Component | Option A: one VM | Option B: managed (Day 080 design) |
|-----------|------------------|------------------------------------|
| Compute | 1 × `t3.small` EC2 (24/7) | 2 × `t3.small` in an Auto Scaling group |
| Database | Postgres in Docker on the VM | RDS PostgreSQL `db.t4g.micro`, 20 GB |
| Load balancer | — | 1 × Application Load Balancer |
| Network | 1 public IPv4 | NAT Gateway × 1 |
| Storage | 20 GB gp3 | 2 × 20 GB gp3 + RDS storage |

**English:** Write down both totals. What costs the most in Option B? (Spoiler: often the NAT Gateway and ALB, not the servers.)
**বাংলা:** দুটি মোট খরচ লিখুন। Option B-তে সবচেয়ে বেশি খরচ কোথায়? (প্রায়ই NAT Gateway ও ALB, সার্ভার নয়!)

---

## ✅ Exercises | অনুশীলন

1. Classify: Gmail, EC2, RDS, Lambda, Heroku, Kubernetes on EC2. Which are IaaS, PaaS, SaaS or FaaS? | শ্রেণিবদ্ধ করুন।
2. For a Bangladeshi bank whose data must stay in-country, what options exist? (Hint: hybrid, local DCs, sovereign/local zones.) | দেশের ভেতরে ডেটা রাখতে হলে বিকল্প?
3. In the shared responsibility model, who patches the OS on EC2? On RDS? On Lambda? | কে OS প্যাচ করে?
4. A CI pipeline runs 200 short jobs per day. Which pricing model fits its runners? Why? | CI রানারের জন্য কোন প্রাইসিং?

<details><summary>💡 Solutions | সমাধান</summary>

1. Gmail = SaaS; EC2 = IaaS; RDS = PaaS (DBaaS); Lambda = FaaS; Heroku = PaaS; K8s on EC2 = IaaS (you run the platform).
2. On-prem/private cloud, a local data center + hybrid connection, or a provider with an in-country region or local zone (check current availability).
3. EC2: **you**. RDS: **AWS** (you choose the maintenance window). Lambda: **AWS**.
4. **Spot** (cheap, and interruptions just retry a job) or on-demand autoscaling runners. Savings Plans only for a steady baseline.
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What are IaaS, PaaS and SaaS? Give AWS examples. | উদাহরণসহ ব্যাখ্যা করুন।
2. What's the difference between a region and an Availability Zone? | রিজিয়ন বনাম AZ?
3. Explain the shared responsibility model. | শেয়ার্ড রেসপনসিবিলিটি ব্যাখ্যা করুন।
4. On-demand vs reserved vs spot instances? | পার্থক্য?
5. CapEx vs OpEx: why do CFOs care about cloud? | CapEx বনাম OpEx?

## 📚 Resources | রিসোর্স

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [NIST definition of cloud computing (SP 800-145)](https://csrc.nist.gov/pubs/sp/800/145/final)

---

[⬅️ Day 060](../month-03-cicd-ansible/day-060-month3-project.md) | [🏠 Home](../README.md) | [Day 062 ➡️](day-062-aws-iam-cli.md)
