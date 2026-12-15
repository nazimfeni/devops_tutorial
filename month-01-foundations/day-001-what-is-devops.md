# Day 001: What is DevOps? | দিন ০১: DevOps কী?

> 🟢 **Level:** Beginner | **Time:** ~1 hour | **লেভেল:** শুরু | **সময়:** ~১ ঘণ্টা

[🏠 Home](../README.md) | [Next ➡️ Day 002](day-002-linux-basics.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand what DevOps is and why it exists | DevOps কী এবং কেন এটি এসেছে তা বোঝা
- Learn the DevOps lifecycle and the CALMS model | DevOps লাইফসাইকেল ও CALMS মডেল শেখা
- Know the main DevOps tools and roles | প্রধান DevOps টুল ও রোল সম্পর্কে জানা

---

## 📖 1. The Problem Before DevOps | DevOps-এর আগের সমস্যা

**English:** Traditionally, **Developers (Dev)** wrote code and **Operations (Ops)** ran it on servers. These teams worked separately. Developers wanted to ship new features fast. Ops wanted stability and no change. The result: slow releases, blame games ("It works on my machine!") and frequent failures in production.

**বাংলা:** আগে **ডেভেলপাররা (Dev)** কোড লিখত, আর **অপারেশনস টিম (Ops)** সেই কোড সার্ভারে চালাত। দুই টিম আলাদাভাবে কাজ করত। ডেভেলপাররা চাইত দ্রুত নতুন ফিচার রিলিজ করতে, আর Ops চাইত স্থিতিশীলতা — কোনো পরিবর্তন নয়। ফলাফল: ধীর রিলিজ, একে অপরকে দোষারোপ ("আমার মেশিনে তো চলে!") এবং প্রোডাকশনে বারবার সমস্যা।

```mermaid
flowchart LR
    Dev["💻 Developers<br/>Want: change & speed"] -->|"throw code"| Wall{{"🧱 The Wall<br/>(separate teams)"}}
    Wall -->|"over the wall"| Ops["🔧 Operations<br/>Want: stability"]
    Ops -.->|"bugs & blame"| Dev
```

## 📖 2. What is DevOps? | DevOps কী?

**English:** **DevOps** is a **culture + set of practices + tools** that brings Development and Operations together. The goal is to deliver software **faster, more reliably and more often**. DevOps is not a single tool or job title. It is a way of working built on collaboration, automation and continuous feedback.

**বাংলা:** **DevOps** হলো একটি **সংস্কৃতি + কিছু অনুশীলন + টুলস**, যা Development ও Operations কে একসাথে নিয়ে আসে। লক্ষ্য হলো সফটওয়্যার **দ্রুত, নির্ভরযোগ্যভাবে ও বারবার** ডেলিভার করা। DevOps কোনো একক টুল বা পদবি নয় — এটি একটি কাজের পদ্ধতি, যার মূলে আছে সহযোগিতা, অটোমেশন ও ক্রমাগত ফিডব্যাক।

## 🔄 3. The DevOps Lifecycle (Infinity Loop) | DevOps লাইফসাইকেল

```mermaid
flowchart TB
    subgraph DEV["Dev side / ডেভ অংশ"]
        direction LR
        P[📝 Plan] --> C[💻 Code] --> B[🔨 Build] --> T[🧪 Test]
    end
    subgraph OPS["Ops side / অপস অংশ"]
        direction RL
        R[📦 Release] --> D[🚀 Deploy] --> O[⚙️ Operate] --> M[📊 Monitor]
    end
    DEV -->|"ship / রিলিজ"| OPS
    OPS -->|"feedback / ফিডব্যাক"| DEV
```

| Stage | English | বাংলা | Example Tools |
|-------|---------|-------|---------------|
| Plan | Decide what to build | কী বানাতে হবে তা ঠিক করা | Jira, GitHub Issues |
| Code | Write and version code | কোড লেখা ও ভার্সন রাখা | Git, GitHub |
| Build | Compile and package | কম্পাইল ও প্যাকেজ করা | Maven, npm, Docker |
| Test | Automated testing | স্বয়ংক্রিয় টেস্টিং | JUnit, PyTest, Selenium |
| Release | Prepare a versioned artifact | ভার্সনসহ রিলিজ প্রস্তুত | GitHub Actions, Jenkins |
| Deploy | Ship to servers | সার্ভারে পাঠানো | Kubernetes, Argo CD |
| Operate | Run and manage infra | ইনফ্রা চালানো ও পরিচালনা | Terraform, Ansible |
| Monitor | Watch health and metrics | স্বাস্থ্য ও মেট্রিক্স দেখা | Prometheus, Grafana |

## 🧩 4. CALMS Model | CALMS মডেল

| Letter | English | বাংলা |
|--------|---------|-------|
| **C** – Culture | Shared responsibility, no blame | যৌথ দায়িত্ব, দোষারোপ নয় |
| **A** – Automation | Automate repetitive work | পুনরাবৃত্ত কাজ স্বয়ংক্রিয় করা |
| **L** – Lean | Small batches, remove waste | ছোট ছোট পরিবর্তন, অপচয় কমানো |
| **M** – Measurement | Measure everything | সবকিছু পরিমাপ করা |
| **S** – Sharing | Share knowledge and tools | জ্ঞান ও টুল শেয়ার করা |

## 📏 5. DORA Metrics: How to Measure DevOps | DORA মেট্রিক্স

**English:** Google's DORA research measures DevOps success with 4 key metrics:
**বাংলা:** Google-এর DORA গবেষণা DevOps সফলতা মাপে ৪টি মেট্রিক দিয়ে:

1. **Deployment Frequency:** how often you deploy | কত ঘন ঘন ডিপ্লয় হয়
2. **Lead Time for Changes:** time from commit to production | কমিট থেকে প্রোডাকশন পর্যন্ত সময়
3. **Change Failure Rate:** % of deployments that cause failures | কত % ডিপ্লয়মেন্টে সমস্যা হয়
4. **Time to Restore Service (MTTR):** how fast you recover | কত দ্রুত সমস্যা থেকে ফিরে আসা যায়

## 👷 6. What Does a DevOps Engineer Do? | DevOps ইঞ্জিনিয়ার কী করেন?

**English:** A DevOps engineer builds and maintains CI/CD pipelines, automates infrastructure (IaC), manages containers and Kubernetes, sets up monitoring and alerting, improves security and helps developers ship safely.

**বাংলা:** একজন DevOps ইঞ্জিনিয়ার CI/CD পাইপলাইন তৈরি ও রক্ষণাবেক্ষণ করেন, কোড দিয়ে ইনফ্রাস্ট্রাকচার অটোমেট করেন (IaC), কন্টেইনার ও Kubernetes পরিচালনা করেন, মনিটরিং ও অ্যালার্ট সেটআপ করেন, সিকিউরিটি উন্নত করেন এবং ডেভেলপারদের নিরাপদে রিলিজ করতে সাহায্য করেন।

---

## 🛠️ Hands-on Lab: Set Up Your Environment | হাতে-কলমে: পরিবেশ প্রস্তুত করা

**English:** Today, prepare your machine for the next 6 months.
**বাংলা:** আজ পরবর্তী ৬ মাসের জন্য আপনার কম্পিউটার প্রস্তুত করুন।

**Windows users | Windows ব্যবহারকারীরা:** install WSL2 (Ubuntu) by running this in PowerShell as Administrator:

```powershell
wsl --install -d Ubuntu
```

**Then in Linux/WSL/macOS terminal | তারপর টার্মিনালে:**

```bash
# Update packages | প্যাকেজ আপডেট
sudo apt update && sudo apt upgrade -y

# Install basic tools | বেসিক টুল ইনস্টল
sudo apt install -y git curl wget vim tree unzip

# Verify | যাচাই করুন
git --version
curl --version
```

**Also | এছাড়াও:**
- Install [VS Code](https://code.visualstudio.com/) | VS Code ইনস্টল করুন
- Create a [GitHub](https://github.com) account | GitHub অ্যাকাউন্ট খুলুন

---

## ✅ Exercises | অনুশীলন

1. Write in your own words (EN or BN) what DevOps means. | নিজের ভাষায় DevOps-এর সংজ্ঞা লিখুন।
2. Draw the DevOps infinity loop on paper and name one tool for each stage. | কাগজে DevOps লুপ এঁকে প্রতিটি ধাপে একটি টুলের নাম লিখুন।
3. Find 3 DevOps job posts and list the common skills. | ৩টি DevOps চাকরির বিজ্ঞাপন দেখে কমন স্কিলগুলো লিখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is DevOps and how is it different from Agile? | DevOps কী এবং Agile থেকে এটি কীভাবে আলাদা?
2. Explain the CALMS framework. | CALMS ফ্রেমওয়ার্ক ব্যাখ্যা করুন।
3. What are the four DORA metrics? | DORA-এর চারটি মেট্রিক কী কী?

<details>
<summary>💡 Hint: DevOps vs Agile | ইঙ্গিত</summary>

**EN:** Agile improves collaboration between business and developers (how we *build*). DevOps extends that to operations (how we *ship and run*).
**BN:** Agile ব্যবসা ও ডেভেলপারদের মধ্যে সহযোগিতা বাড়ায় (কীভাবে *বানাই*)। DevOps সেটাকে Operations পর্যন্ত বিস্তৃত করে (কীভাবে *রিলিজ ও চালাই*)।
</details>

## 📚 Resources | রিসোর্স

- [The Phoenix Project (book)](https://itrevolution.com/product/the-phoenix-project/)
- [DORA Research](https://dora.dev/)
- [roadmap.sh/devops](https://roadmap.sh/devops)

---

[🏠 Home](../README.md) | [Next ➡️ Day 002](day-002-linux-basics.md)
