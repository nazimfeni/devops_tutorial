# 📖 DevOps Glossary | DevOps শব্দকোষ

> Key terms explained in English and Bangla. Grows each month as new topics are published.
> গুরুত্বপূর্ণ শব্দগুলো ইংরেজি ও বাংলায় ব্যাখ্যা করা হয়েছে। প্রতি মাসে নতুন বিষয়ের সাথে বাড়বে।

[🏠 Home](README.md)

---

## Month 1: Linux, Networking & Git | মাস ১

| Term | English | বাংলা | Day |
|------|---------|-------|-----|
| **DevOps** | Culture + practices + tools uniting development and operations to deliver software faster and more reliably | ডেভেলপমেন্ট ও অপারেশনসকে একত্র করে দ্রুত ও নির্ভরযোগ্যভাবে সফটওয়্যার ডেলিভারির সংস্কৃতি, অনুশীলন ও টুল | 001 |
| **CALMS** | Culture, Automation, Lean, Measurement, Sharing | সংস্কৃতি, অটোমেশন, লিন, পরিমাপ, শেয়ারিং | 001 |
| **DORA metrics** | Deployment frequency, lead time, change failure rate, time to restore | ডিপ্লয় ফ্রিকোয়েন্সি, লিড টাইম, ফেইলিউর রেট, পুনরুদ্ধারের সময় | 001 |
| **Kernel** | Core of the OS that controls hardware | হার্ডওয়্যার নিয়ন্ত্রণকারী OS-এর কেন্দ্র | 002 |
| **Shell** | Program that reads your commands (bash, zsh) | কমান্ড গ্রহণকারী প্রোগ্রাম | 002 |
| **Pipe (`\|`)** | Sends one command's output into another | এক কমান্ডের আউটপুট আরেকটিতে পাঠায় | 002 |
| **root / sudo** | Superuser / run a command as superuser | সুপারইউজার / সুপারইউজার হিসেবে কমান্ড চালানো | 003 |
| **PID** | Process ID, the unique number of a running process | চলমান প্রসেসের অনন্য নম্বর | 003 |
| **Daemon / Service** | Background program (e.g. nginx, sshd) | ব্যাকগ্রাউন্ডে চলা প্রোগ্রাম | 003 |
| **systemd** | Linux init system (PID 1) that manages services | সার্ভিস পরিচালনাকারী Linux init সিস্টেম | 007 |
| **Shebang** | `#!/bin/bash`, the first line choosing the interpreter | ইন্টারপ্রেটার নির্ধারণকারী প্রথম লাইন | 004 |
| **Exit code** | Number a program returns; 0 = success | প্রোগ্রামের ফেরত সংখ্যা; ০ = সফল | 006 |
| **cron** | Time-based job scheduler | সময়ভিত্তিক কাজ নির্ধারক | 004 |
| **Regex** | Pattern for matching text | টেক্সট মেলানোর প্যাটার্ন | 005 |
| **Repository (package)** | Server that hosts software packages | সফটওয়্যার প্যাকেজ রাখার সার্ভার | 007 |
| **Mount** | Attach a filesystem to a directory | ফাইলসিস্টেমকে ডিরেক্টরিতে যুক্ত করা | 008 |
| **LVM** | Logical Volume Manager, for flexible, resizable storage | নমনীয়, আকার পরিবর্তনযোগ্য স্টোরেজ | 008 |
| **inode** | Metadata record of a file | ফাইলের মেটাডেটা রেকর্ড | 008 |
| **Load average** | Avg. number of processes running/waiting | চলমান/অপেক্ষমাণ প্রসেসের গড় সংখ্যা | 009 |
| **OOM killer** | Kernel feature that kills processes when RAM runs out | RAM শেষ হলে প্রসেস বন্ধ করে দেয় এমন কার্নেল ফিচার | 009 |
| **Log rotation** | Compressing and deleting old logs automatically | পুরনো লগ স্বয়ংক্রিয়ভাবে কম্প্রেস ও মুছে ফেলা | 009 |
| **Idempotent** | Same result no matter how many times you run it | যতবার চালানো হোক, ফলাফল একই | 020 |
| **OSI model** | 7-layer model of network communication | নেটওয়ার্ক যোগাযোগের ৭-স্তরের মডেল | 011 |
| **CIDR** | IP range notation, e.g. `10.0.0.0/16` | IP রেঞ্জ লেখার পদ্ধতি | 011 |
| **Subnet** | A smaller network inside a bigger one | বড় নেটওয়ার্কের ভেতরের ছোট নেটওয়ার্ক | 011 |
| **NAT** | Translates private IPs to a public IP | প্রাইভেট IP-কে পাবলিক IP-তে রূপান্তর | 011 |
| **TCP / UDP** | Reliable connection / fast connectionless transport | নির্ভরযোগ্য কানেকশন / দ্রুত কানেকশনবিহীন পরিবহন | 011 |
| **Port** | Number identifying a service on a host (e.g. 443) | হোস্টে সার্ভিস চিহ্নিতকারী নম্বর | 011 |
| **DNS** | Translates domain names to IP addresses | ডোমেইন নামকে IP-তে রূপান্তর | 012 |
| **TTL** | How long a DNS record is cached | DNS রেকর্ড কতক্ষণ ক্যাশ থাকবে | 012 |
| **TLS / HTTPS** | Encryption for network traffic / HTTP over TLS | নেটওয়ার্ক ট্রাফিক এনক্রিপশন / TLS সহ HTTP | 012 |
| **Certificate Authority (CA)** | Trusted entity that signs certificates | সার্টিফিকেট স্বাক্ষরকারী বিশ্বস্ত প্রতিষ্ঠান | 012 |
| **SSH** | Secure remote shell protocol | নিরাপদ রিমোট শেল প্রোটোকল | 013 |
| **Bastion / Jump host** | Hardened gateway server to reach private servers | প্রাইভেট সার্ভারে যাওয়ার সুরক্ষিত গেটওয়ে | 013 |
| **Firewall** | Allows/denies network traffic by rules | নিয়ম অনুযায়ী ট্রাফিক অনুমোদন/নিষেধ | 014 |
| **Security Group** | AWS stateful instance-level firewall | AWS-এর ইনস্ট্যান্স-স্তরের স্টেটফুল ফায়ারওয়াল | 014 |
| **Reverse proxy** | Server in front of backends (Nginx, ALB) | ব্যাকএন্ডের সামনের সার্ভার | 015 |
| **Load balancer** | Distributes traffic across servers | সার্ভারগুলোর মধ্যে ট্রাফিক বণ্টন | 015 |
| **Health check** | Periodic probe to test if a server is healthy | সার্ভার সুস্থ কিনা নিয়মিত পরীক্ষা | 015 |
| **CDN** | Network of edge caches near users | ইউজারের কাছাকাছি এজ ক্যাশের নেটওয়ার্ক | 015 |
| **Git** | Distributed version control system | ডিস্ট্রিবিউটেড ভার্সন কন্ট্রোল সিস্টেম | 016 |
| **Commit** | A snapshot of the project in history | ইতিহাসে প্রজেক্টের একটি স্ন্যাপশট | 016 |
| **Staging area** | Area where you prepare the next commit | পরের কমিট প্রস্তুতের জায়গা | 016 |
| **Branch** | Movable pointer to a line of commits | কমিটের ধারার দিকে সরানো যায় এমন পয়েন্টার | 017 |
| **Merge conflict** | Two branches changed the same lines | দুই ব্রাঞ্চ একই লাইন বদলেছে | 017 |
| **Rebase** | Replay commits on top of another base | অন্য ভিত্তির উপর কমিট পুনরায় বসানো | 017 |
| **Pull Request (PR)** | Request to review & merge a branch | ব্রাঞ্চ রিভিউ ও মার্জের অনুরোধ | 018 |
| **Fork** | Your own server-side copy of someone's repo | অন্যের রিপোর নিজস্ব কপি | 018 |
| **Git hook** | Script run automatically on Git events | Git ইভেন্টে স্বয়ংক্রিয়ভাবে চলা স্ক্রিপ্ট | 019 |
| **Trunk-based development** | Everyone merges small changes to main daily | সবাই প্রতিদিন main-এ ছোট পরিবর্তন মার্জ করে | 019 |
| **SemVer** | MAJOR.MINOR.PATCH versioning | MAJOR.MINOR.PATCH ভার্সনিং | 019 |

## Month 2: Web, Python & Docker | মাস ২

| Term | English | বাংলা | Day |
|------|---------|-------|-----|
| **Web server** | Serves HTTP responses (Nginx, Apache) | HTTP রেসপন্স দেয় এমন সার্ভার | 021 |
| **Virtual host / server block** | Many sites on one server, chosen by `Host` header | এক সার্ভারে অনেক সাইট | 021 |
| **TLS termination** | Proxy decrypts HTTPS, forwards plain HTTP inside | প্রক্সিতে HTTPS ডিক্রিপ্ট করা | 022 |
| **Let's Encrypt / certbot** | Free automated CA / its client tool | ফ্রি স্বয়ংক্রিয় CA / তার টুল | 022 |
| **Rate limiting** | Limit requests per client per time | সময় প্রতি রিকোয়েস্ট সীমিত করা | 022 |
| **Virtual environment (venv)** | Isolated Python packages per project | প্রজেক্টভিত্তিক আলাদা পাইথন প্যাকেজ | 023 |
| **Exponential backoff** | Retry with growing waits (1s, 2s, 4s…) | ক্রমবর্ধমান বিরতিতে পুনরায় চেষ্টা | 024 |
| **REST API** | HTTP API using resources + methods | রিসোর্স ও মেথডভিত্তিক HTTP API | 025 |
| **jq / yq** | Command-line JSON / YAML processors | JSON / YAML প্রসেসর | 025 |
| **SQL injection** | Attack via unsanitized input in SQL | অপরিশোধিত ইনপুট দিয়ে SQL আক্রমণ | 026 |
| **pg_dump** | PostgreSQL logical backup tool | PostgreSQL ব্যাকআপ টুল | 026 |
| **Cache-aside** | App checks cache, falls back to DB, fills cache | আগে ক্যাশ, না পেলে DB | 027 |
| **Message queue** | Buffer of messages for async workers | অ্যাসিঙ্ক ওয়ার্কারের জন্য মেসেজ বাফার | 027 |
| **Dead-letter queue** | Where repeatedly failing messages go | বারবার ব্যর্থ মেসেজের জায়গা | 027 |
| **Monolith / Microservices** | One deployable app / many small services | এক অ্যাপ / অনেক ছোট সার্ভিস | 028 |
| **12-Factor App** | Methodology for cloud-native apps | ক্লাউড-নেটিভ অ্যাপের পদ্ধতি | 028 |
| **Stateless** | Keeps no important local state; any instance can serve | লোকাল স্টেট রাখে না | 028 |
| **Hypervisor** | Software that runs virtual machines | ভার্চুয়াল মেশিন চালানোর সফটওয়্যার | 029 |
| **Namespaces / cgroups** | Kernel isolation / resource limits for processes | কার্নেলের বিচ্ছিন্নতা / রিসোর্স সীমা | 029 |
| **Image / Container** | Read-only template / running instance of it | টেমপ্লেট / তার চলমান রূপ | 029 |
| **Dockerfile** | Instructions to build an image | ইমেজ তৈরির নির্দেশনা | 031 |
| **Layer / build cache** | Image filesystem slice / reuse of unchanged layers | ইমেজের স্তর / অপরিবর্তিত স্তরের পুনঃব্যবহার | 031 |
| **Multi-stage build** | Build in one stage, ship a minimal final stage | এক স্টেজে বিল্ড, ছোট ফাইনাল স্টেজ | 032 |
| **Distroless** | Images with only the app, no shell/package manager | শুধু অ্যাপসহ ইমেজ | 032 |
| **Volume / bind mount** | Docker-managed storage / host folder mounted in | Docker-এর স্টোরেজ / হোস্ট ফোল্ডার | 033 |
| **User-defined network** | Docker network with name-based DNS | নামভিত্তিক DNS সহ নেটওয়ার্ক | 033 |
| **Docker Compose** | Define multi-container apps in YAML | YAML-এ মাল্টি-কন্টেইনার অ্যাপ | 034 |
| **Registry** | Server storing images (Docker Hub, GHCR, ECR) | ইমেজ সংরক্ষণের সার্ভার | 035 |
| **Tag / Digest** | Mutable label / immutable content hash of an image | পরিবর্তনযোগ্য লেবেল / অপরিবর্তনীয় হ্যাশ | 035 |
| **CVE** | Publicly known vulnerability identifier | পরিচিত দুর্বলতার আইডি | 036 |
| **Trivy** | Vulnerability & misconfiguration scanner | দুর্বলতা স্ক্যানার | 036 |
| **Linux capabilities** | Fine-grained pieces of root privilege | root ক্ষমতার ছোট ছোট অংশ | 036 |
| **Artifact** | Build output that gets deployed | ডিপ্লয়যোগ্য বিল্ড আউটপুট | 038 |
| **Lock file** | Exact pinned dependency versions | নির্দিষ্ট ডিপেন্ডেন্সি ভার্সন | 038 |
| **Build once, deploy many** | Same artifact promoted across environments | একই আর্টিফ্যাক্ট সব পরিবেশে | 038 |
| **Test pyramid** | Many unit, some integration, few E2E tests | অনেক ইউনিট, কিছু ইন্টিগ্রেশন, কম E2E | 039 |
| **Smoke test** | Quick "is it alive?" check after deploy | ডিপ্লয়ের পর দ্রুত "চলছে কি?" | 039 |
| **Shift left** | Test & secure earlier in the lifecycle | জীবনচক্রের আগেই টেস্ট ও সুরক্ষা | 039 |

## Month 3: CI/CD & Ansible | মাস ৩

| Term | English | বাংলা | Day |
|------|---------|-------|-----|
| **CI** | Continuous Integration: merge often, build & test every change automatically | প্রতিটি পরিবর্তন স্বয়ংক্রিয়ভাবে বিল্ড ও টেস্ট | 041 |
| **Continuous Delivery** | Every change is releasable; production deploy needs a human click | প্রতিটি পরিবর্তন রিলিজযোগ্য; প্রোডাকশনে মানুষের অনুমোদন | 041 |
| **Continuous Deployment** | Every passing change goes to production automatically | পাস করা প্রতিটি পরিবর্তন স্বয়ংক্রিয়ভাবে প্রোডাকশনে | 041 |
| **Pipeline** | Automated sequence of stages from commit to deploy | কমিট থেকে ডিপ্লয় পর্যন্ত স্বয়ংক্রিয় ধাপ | 041 |
| **Workflow / Job / Step** | GitHub Actions units: file → parallel jobs → sequential steps | GitHub Actions-এর একক | 042 |
| **Runner** | Machine that executes CI jobs (hosted or self-hosted) | CI জব চালানোর মেশিন | 042 |
| **Matrix build** | Run one job across many parameter combinations | একাধিক কম্বিনেশনে একই জব | 043 |
| **Service container** | Temporary DB/cache running alongside a CI job | CI জবের পাশে অস্থায়ী DB/ক্যাশ | 043 |
| **Environment (GHA)** | Named deploy target with its own secrets & approval rules | নিজস্ব সিক্রেট ও অনুমোদনসহ ডিপ্লয় টার্গেট | 044 |
| **Reusable workflow** | Workflow called by other workflows (`workflow_call`) | অন্য ওয়ার্কফ্লো থেকে কল করা যায় | 045 |
| **Composite action** | Bundle of steps reused as one action | কয়েকটি স্টেপ একসাথে একটি অ্যাকশন | 045 |
| **OIDC** | Short-lived cloud credentials for CI without stored keys | সংরক্ষিত কী ছাড়া স্বল্পমেয়াদি ক্রেডেনশিয়াল | 045 |
| **Jenkinsfile** | Pipeline-as-code file for Jenkins | Jenkins-এর পাইপলাইন কোড ফাইল | 047 |
| **JCasC** | Jenkins Configuration as Code (YAML) | Jenkins কনফিগারেশন কোড হিসেবে | 048 |
| **Shared library** | Reusable Groovy pipeline code for many Jenkinsfiles | অনেক Jenkinsfile-এর জন্য পুনঃব্যবহারযোগ্য কোড | 048 |
| **DinD** | Docker-in-Docker: building images inside a CI container | কন্টেইনারের ভেতরে Docker | 049 |
| **Quality gate** | Pass/fail rule on code quality metrics (coverage, bugs) | কোড কোয়ালিটির পাস/ফেল নিয়ম | 050 |
| **Artifact repository** | Central store for build outputs & cached dependencies | বিল্ড আউটপুট ও ডিপেন্ডেন্সির কেন্দ্রীয় ভাণ্ডার | 051 |
| **Hosted / Proxy / Group repo** | Own artifacts / cache of public registry / single combined URL | নিজস্ব / পাবলিকের ক্যাশ / একত্রিত URL | 051 |
| **Promotion** | Moving the same tested artifact to the next stage without rebuilding | রিবিল্ড ছাড়া একই আর্টিফ্যাক্ট পরের ধাপে | 051, 055 |
| **Rolling deployment** | Replace instances a few at a time | কয়েকটি করে ইনস্ট্যান্স বদলানো | 052 |
| **Blue-green** | Two environments; switch all traffic at once | দুটি পরিবেশ; একবারে ট্রাফিক সুইচ | 052 |
| **Canary** | Send a small % of traffic to the new version first | প্রথমে অল্প % ট্রাফিক নতুন ভার্সনে | 052 |
| **Blast radius** | How many users are affected if something goes wrong | সমস্যা হলে কতজন প্রভাবিত | 052 |
| **Expand/contract** | Backward-compatible DB migration pattern | পিছনে-সামঞ্জস্যপূর্ণ DB মাইগ্রেশন | 052 |
| **Feature flag** | Runtime toggle that separates deploy from release | রানটাইম টগল; ডিপ্লয় ও রিলিজ আলাদা | 053 |
| **Kill switch** | Flag that instantly disables a feature | তাৎক্ষণিক ফিচার বন্ধের ফ্ল্যাগ | 053 |
| **Roll back / Roll forward** | Return to previous version / ship a new fix | আগের ভার্সনে ফেরা / নতুন ফিক্স | 053 |
| **Forced command** | SSH key restricted to running one command | একটি কমান্ডে সীমাবদ্ধ SSH কী | 054 |
| **Push vs pull deploy** | CI pushes to servers / servers pull desired state | CI পাঠায় / সার্ভার নিজে টানে | 054, 056 |
| **Configuration management** | Defining server state as code and applying it repeatably | সার্ভারের অবস্থা কোড হিসেবে | 056 |
| **Idempotency** | Running once or many times gives the same result | একবার বা বহুবার চালালেও একই ফল | 056 |
| **Configuration drift** | Actual state diverging from defined state | সংজ্ঞায়িত অবস্থা থেকে সরে যাওয়া | 056 |
| **Immutable infrastructure** | Replace servers instead of changing them | পরিবর্তনের বদলে প্রতিস্থাপন | 056 |
| **Inventory** | Ansible's list of hosts and groups | Ansible-এর হোস্ট ও গ্রুপের তালিকা | 057 |
| **Module** | Ansible unit of work (`apt`, `copy`, `service`) | Ansible-এর কাজের একক | 057 |
| **Playbook / Play / Task** | YAML file → host-to-tasks mapping → one module call | প্লেবুক → প্লে → টাস্ক | 058 |
| **Handler** | Task run once at the end, only when notified | নোটিফাই হলে শেষে একবার চলে | 058 |
| **Facts** | System info Ansible gathers from hosts | হোস্ট থেকে সংগৃহীত তথ্য | 058 |
| **Jinja2** | Templating language used by Ansible | Ansible-এর টেমপ্লেটিং ভাষা | 058 |
| **Role** | Reusable bundle of tasks, handlers, templates, defaults | পুনঃব্যবহারযোগ্য টাস্ক-বান্ডল | 059 |
| **Collection** | Distributable package of modules, roles & plugins | মডিউল ও রোলের প্যাকেজ | 059 |
| **Ansible Vault** | Encrypts secrets so they can be stored in Git | সিক্রেট এনক্রিপ্ট করে Git-এ রাখা | 059 |
| **Molecule** | Framework for testing Ansible roles | Ansible রোল টেস্টের ফ্রেমওয়ার্ক | 059 |

## Month 4: AWS Cloud & Terraform | মাস ৪

| Term | English | বাংলা | Day |
|------|---------|-------|-----|
| **IaaS / PaaS / SaaS / FaaS** | You manage OS+app / app only / nothing / function code only | অবকাঠামো / প্ল্যাটফর্ম / সফটওয়্যার / ফাংশন সার্ভিস | 061 |
| **Region / Availability Zone** | Geographic area / isolated data center(s) within it | ভৌগোলিক এলাকা / বিচ্ছিন্ন ডেটা সেন্টার | 061 |
| **Shared responsibility model** | Provider secures the cloud; you secure what's in it | প্রোভাইডার ক্লাউড, আপনি ভেতরের অংশ সুরক্ষিত করেন | 061 |
| **Spot / Savings Plans** | Interruptible cheap capacity / discount for 1–3 year commitment | বাধাযোগ্য সস্তা ক্ষমতা / প্রতিশ্রুতিতে ছাড় | 061, 078 |
| **IAM role** | Identity assumed for temporary credentials | অস্থায়ী ক্রেডেনশিয়ালের জন্য ধারণকৃত পরিচয় | 062 |
| **Trust policy** | Defines who may assume a role | কে রোল ধারণ করতে পারবে | 062 |
| **ARN** | Amazon Resource Name: unique ID of an AWS resource | AWS রিসোর্সের অনন্য নাম | 062 |
| **AMI** | Machine image used to launch EC2 instances | EC2 চালুর ইমেজ | 063 |
| **EBS / Snapshot** | Network block disk / incremental backup in S3 | নেটওয়ার্ক ডিস্ক / ব্যাকআপ | 063 |
| **IMDSv2** | Token-based instance metadata service (blocks SSRF theft) | টোকেনভিত্তিক মেটাডেটা সার্ভিস | 063 |
| **Session Manager (SSM)** | Shell access via IAM, no open SSH port | SSH পোর্ট ছাড়া শেল | 063 |
| **VPC / Subnet** | Private network / slice of it in one AZ | প্রাইভেট নেটওয়ার্ক / একটি AZ-এর অংশ | 064 |
| **Internet Gateway / NAT Gateway** | Two-way internet door / outbound-only for private subnets | দ্বিমুখী দরজা / শুধু বাইরে যাওয়া | 064 |
| **VPC endpoint** | Private path to AWS services without internet | ইন্টারনেট ছাড়া AWS সার্ভিসে পথ | 064 |
| **NACL** | Stateless subnet-level firewall | স্টেটলেস সাবনেট ফায়ারওয়াল | 064 |
| **S3 / Bucket / Object** | Object storage / container / file + metadata | অবজেক্ট স্টোরেজ | 065 |
| **Presigned URL** | Temporary link to a private object | প্রাইভেট অবজেক্টের অস্থায়ী লিংক | 065 |
| **CloudFront / OAC** | CDN / lets only CloudFront read a private bucket | CDN / শুধু CloudFront পড়তে পারে | 065 |
| **RDS Multi-AZ / Read replica** | Standby for failover / readable copy for scaling | ফেইলওভার স্ট্যান্ডবাই / পড়ার কপি | 066 |
| **Partition key / Sort key** | DynamoDB keys for distribution / ordering | DynamoDB-র বিতরণ / ক্রম কী | 066 |
| **ALB / NLB** | Layer 7 HTTP / Layer 4 TCP load balancer | L7 / L4 লোড ব্যালান্সার | 067 |
| **Target group** | Set of targets + health check behind a load balancer | টার্গেটের দল + হেলথ চেক | 067 |
| **Auto Scaling group / Launch template** | Self-healing, scaling instance fleet / its recipe | স্বয়ংক্রিয় ইনস্ট্যান্স দল / রেসিপি | 067 |
| **Target tracking** | Scaling policy that keeps a metric at a target value | মেট্রিক লক্ষ্যমানে রাখার পলিসি | 067 |
| **Instance refresh** | Rolling replacement of ASG instances | ASG ইনস্ট্যান্সের রোলিং প্রতিস্থাপন | 067 |
| **Hosted zone / Alias record** | Container for DNS records / Route 53 pointer to AWS resources | DNS রেকর্ডের পাত্র / AWS রিসোর্সের পয়েন্টার | 068 |
| **ACM** | Free managed TLS certificates for AWS services | ফ্রি ম্যানেজড TLS সার্টিফিকেট | 068 |
| **CloudWatch metric / alarm** | Time series / rule that changes state on a threshold | সময়-সিরিজ / থ্রেশহোল্ডে অবস্থা বদলের নিয়ম | 069 |
| **Logs Insights** | Query language over CloudWatch Logs | CloudWatch লগে কোয়েরি | 069 |
| **SNS / EventBridge** | Pub/sub notifications / event routing & schedules | নোটিফিকেশন / ইভেন্ট রাউটিং | 069 |
| **Lambda / Cold start** | Serverless function / first-invocation init latency | সার্ভারলেস ফাংশন / প্রথম চালুর বিলম্ব | 070 |
| **Infrastructure as Code (IaC)** | Defining infrastructure in version-controlled files | ভার্সন-নিয়ন্ত্রিত ফাইলে অবকাঠামো | 071 |
| **Provider (Terraform)** | Plugin that talks to an API (aws, azurerm, google) | API-র সাথে যোগাযোগের প্লাগইন | 071 |
| **Plan / Apply** | Preview of changes / making them real | পরিবর্তনের পূর্বরূপ / বাস্তবায়ন | 071 |
| **Data source** | Read-only lookup in Terraform | Terraform-এ শুধু পড়া | 072 |
| **count / for_each** | Create multiple instances by number / by stable key | সংখ্যা / স্থির কী দিয়ে একাধিক | 072 |
| **Terraform state** | JSON mapping code to real resources | কোড ↔ বাস্তব রিসোর্সের ম্যাপ | 073 |
| **Remote backend / State lock** | Shared state storage / one writer at a time | শেয়ার্ড স্টেট / একবারে একজন | 073 |
| **import / moved block** | Adopt existing resource / rename without recreating | বিদ্যমান রিসোর্স গ্রহণ / পুনঃতৈরি ছাড়া রিনেম | 073 |
| **Module** | Reusable directory of Terraform code with inputs/outputs | পুনঃব্যবহারযোগ্য Terraform কোড | 074 |
| **Workspace** | Multiple named states for one configuration | এক কনফিগের একাধিক স্টেট | 075 |
| **terraform test / Mock provider** | Built-in testing / fake provider for credential-free tests | বিল্ট-ইন টেস্ট / নকল প্রোভাইডার | 076 |
| **Resource group / Project** | Azure lifecycle container / GCP billing & API boundary | Azure-এর পাত্র / GCP-র সীমানা | 077 |
| **FinOps** | Shared accountability for cloud spend and value | ক্লাউড খরচে যৌথ দায়িত্ব | 078 |
| **Cost allocation tag** | Tag activated to group the bill by team/env | বিল ভাগ করার ট্যাগ | 078 |
| **Rightsizing** | Matching instance size to real usage | ব্যবহার অনুযায়ী আকার | 078 |
| **SCP** | Organizations guardrail that limits account permissions | অ্যাকাউন্টের অনুমতি সীমিত করার গার্ডরেল | 079 |
| **CloudTrail / GuardDuty** | API audit log / threat detection | API অডিট লগ / হুমকি শনাক্তকরণ | 079 |
| **KMS / Secrets Manager** | Encryption keys / secret storage with rotation | এনক্রিপশন কী / সিক্রেট সংরক্ষণ | 079 |
| **Well-Architected Framework** | Six-pillar architecture review guide | ছয় স্তম্ভের আর্কিটেকচার গাইড | 079 |

## Month 5: Kubernetes & GitOps | মাস ৫

| Term | English | বাংলা | Day |
|------|---------|-------|-----|
| **Container orchestration** | Automating deployment, scaling and healing of containers across machines | একাধিক মেশিনে কন্টেইনার স্বয়ংক্রিয় পরিচালনা | 081 |
| **Control plane / Node** | Cluster brain (API server, etcd, scheduler, controllers) / worker machine running pods | ক্লাস্টারের মস্তিষ্ক / পড চালানো মেশিন | 081 |
| **etcd** | Consistent key-value store holding all cluster state | ক্লাস্টারের সব অবস্থা রাখা কী-ভ্যালু স্টোর | 081 |
| **Reconciliation loop** | Controllers continuously drive actual state toward desired state | প্রকৃত অবস্থাকে কাঙ্ক্ষিত অবস্থার দিকে নেওয়া | 081 |
| **kubelet / kube-proxy** | Node agent that runs pods / node component implementing Services | নোড এজেন্ট / Service বাস্তবায়নকারী | 081 |
| **kind / kubectl / context** | K8s-in-Docker local cluster / CLI / saved cluster+user+namespace | লোকাল ক্লাস্টার / CLI / সংরক্ষিত সংযোগ | 082 |
| **Pod** | Smallest deployable unit: one or more containers sharing network & volumes | সবচেয়ে ছোট ডিপ্লয়যোগ্য একক | 083 |
| **Init container / Sidecar** | Runs to completion before app / helper container alongside app | অ্যাপের আগে চলে / পাশে সহায়ক কন্টেইনার | 083 |
| **Label / Selector** | Key-value tag / query that groups objects by labels | কী-ভ্যালু ট্যাগ / লেবেল দিয়ে নির্বাচন | 083 |
| **ReplicaSet / Deployment** | Keeps N identical pods / manages ReplicaSets for rolling updates & rollback | N পড রাখে / রোলিং আপডেট ও রোলব্যাক | 084 |
| **maxSurge / maxUnavailable** | Extra / missing pods allowed during a rolling update | রোলিং আপডেটে অতিরিক্ত / অনুপস্থিত পড | 084 |
| **Service (ClusterIP / NodePort / LoadBalancer)** | Stable virtual IP + DNS for a set of pods, internal / node port / cloud LB | পডের স্থির IP ও DNS | 085 |
| **EndpointSlice** | List of ready pod IPs behind a Service | Service-এর পেছনের প্রস্তুত পড IP | 085 |
| **Headless Service** | `clusterIP: None`; DNS returns pod IPs directly | DNS সরাসরি পড IP দেয় | 091 |
| **ConfigMap / Secret** | Non-sensitive config / sensitive data (base64, not encrypted) | কনফিগ / সংবেদনশীল ডেটা | 086 |
| **Sealed Secrets** | Controller that decrypts Git-safe encrypted SealedSecrets into Secrets | Git-নিরাপদ এনক্রিপ্টেড সিক্রেট | 086 |
| **PV / PVC / StorageClass** | Piece of storage / request for storage / template for dynamic provisioning | স্টোরেজ / স্টোরেজ অনুরোধ / ডায়নামিক প্রভিশনিং | 087 |
| **CSI driver** | Plugin that lets Kubernetes use a storage system (e.g. EBS) | স্টোরেজ সিস্টেম ব্যবহারের প্লাগইন | 087 |
| **Ingress / Ingress controller** | HTTP routing rules / proxy that implements them (Traefik) | HTTP রাউটিং নিয়ম / বাস্তবায়নকারী প্রক্সি | 088 |
| **Gateway API** | Successor to Ingress: GatewayClass, Gateway, HTTPRoute | Ingress-এর উত্তরসূরি | 088 |
| **Namespace** | Virtual cluster for grouping and isolating objects | অবজেক্ট গোষ্ঠীবদ্ধ করার ভার্চুয়াল ক্লাস্টার | 089 |
| **Requests / Limits** | Guaranteed resources for scheduling / hard ceiling | নিশ্চিত রিসোর্স / সর্বোচ্চ সীমা | 089 |
| **QoS class** | Guaranteed / Burstable / BestEffort, decides eviction order | উচ্ছেদের ক্রম নির্ধারণ | 089 |
| **OOMKilled / CPU throttling** | Killed for exceeding memory limit / slowed at CPU limit | মেমরি সীমা পেরিয়ে বন্ধ / CPU সীমায় ধীর | 089 |
| **LimitRange / ResourceQuota** | Per-pod defaults & bounds / per-namespace totals | প্রতি পডের সীমা / প্রতি namespace-এর মোট | 089 |
| **Startup / Readiness / Liveness probe** | Wait for boot / gate traffic / restart if stuck | চালু অপেক্ষা / ট্রাফিক / আটকে গেলে রিস্টার্ট | 090 |
| **PodDisruptionBudget (PDB)** | Minimum pods kept during voluntary disruptions (drain) | স্বেচ্ছা বিঘ্নে ন্যূনতম পড | 090 |
| **Drain / Cordon** | Evict pods from a node / mark node unschedulable | নোড খালি করা / নতুন পড বন্ধ | 090 |
| **StatefulSet** | Pods with stable names, DNS and per-pod storage | স্থির নাম, DNS ও স্টোরেজসহ পড | 091 |
| **DaemonSet** | One pod per (matching) node | প্রতি নোডে একটি পড | 091 |
| **Job / CronJob** | Run to completion / on a schedule | শেষ পর্যন্ত চলে / সময়সূচিতে | 091 |
| **Operator / CRD** | Controller encoding operational knowledge / custom resource type | অপারেশনাল জ্ঞানের কন্ট্রোলার / কাস্টম রিসোর্স | 091 |
| **HPA / VPA** | Scale pod count / right-size pod resources | পডের সংখ্যা / রিসোর্স স্কেল | 092 |
| **Cluster Autoscaler / Karpenter** | Add/remove nodes for pending pods | নোড যোগ/বাদ | 092 |
| **KEDA** | Event-driven autoscaling, including to zero | ইভেন্ট-চালিত অটোস্কেলিং | 092 |
| **RBAC (Role / ClusterRole / Binding)** | Permissions in a namespace / cluster-wide / granted to subjects | অনুমতি ও প্রদান | 093 |
| **ServiceAccount** | Identity for pods and automation inside the cluster | পড ও অটোমেশনের পরিচয় | 093 |
| **securityContext** | Pod/container security settings (non-root, read-only FS, capabilities) | নিরাপত্তা সেটিং | 093 |
| **Pod Security Admission** | Enforces privileged / baseline / restricted via namespace labels | namespace লেবেল দিয়ে পড নিরাপত্তা | 093 |
| **NetworkPolicy** | Pod-level firewall rules enforced by the CNI | পড-স্তরের ফায়ারওয়াল | 094 |
| **CNI** | Plugin providing pod networking (kindnet, Calico, Cilium, VPC CNI) | পড নেটওয়ার্কিং প্লাগইন | 094 |
| **Helm chart / release / values** | Package of templates / installed instance / configuration inputs | প্যাকেজ / ইনস্টল / কনফিগ ইনপুট | 095 |
| **Kustomize base / overlay** | Shared plain YAML / per-environment patches | সাধারণ YAML / এনভায়রনমেন্ট প্যাচ | 096 |
| **EKS** | AWS-managed Kubernetes control plane | AWS ম্যানেজড Kubernetes | 097 |
| **Pod Identity / IRSA** | Ways to give pods IAM roles without keys | কী ছাড়া পডকে IAM রোল | 097 |
| **Access entry** | Maps IAM principals to EKS cluster permissions | IAM → EKS অনুমতি | 097 |
| **GitOps** | Git as single source of truth, pulled & reconciled by an in-cluster agent | Git-ই একমাত্র সত্য উৎস | 098 |
| **Argo CD Application / app-of-apps** | Git path → cluster mapping / one app that manages other apps | Git → ক্লাস্টার ম্যাপিং / অ্যাপের অ্যাপ | 098 |
| **Sync / Self-heal / Prune / Drift** | Apply Git state / revert manual changes / delete removed objects / difference Git↔cluster | প্রয়োগ / ফেরানো / মুছে ফেলা / পার্থক্য | 098 |
| **Sync wave / hook** | Ordering of resources / Jobs run before/during/after a sync | ক্রম / সিঙ্কের সময় চলা Job | 098 |
| **Service mesh** | Proxy layer adding mTLS, traffic control and telemetry between services | সার্ভিসের মধ্যে mTLS ও ট্রাফিক নিয়ন্ত্রণ | 099 |
| **mTLS** | Both sides authenticate with certificates | দুই পক্ষই সার্টিফিকেটে প্রমাণিত | 099 |
| **Sidecar / Ambient mesh** | Proxy per pod / per-node proxy without sidecars | প্রতি পডে / প্রতি নোডে প্রক্সি | 099 |

## Month 6: Observability, DevSecOps & SRE | মাস ৬

| Term | English | বাংলা | Day |
|------|---------|-------|-----|
| **Observability** | Ability to understand a system's internal state from its outputs | আউটপুট থেকে সিস্টেমের অবস্থা বোঝার ক্ষমতা | 101 |
| **Metrics / Logs / Traces** | Numeric time series / event records / request journeys across services | সংখ্যা / ঘটনার রেকর্ড / অনুরোধের যাত্রা | 101 |
| **RED / USE / Golden signals** | Rate-Errors-Duration / Utilization-Saturation-Errors / latency-traffic-errors-saturation | পর্যবেক্ষণের পদ্ধতি | 101 |
| **Cardinality** | Number of unique label combinations (time series) | অনন্য লেবেল সমন্বয়ের সংখ্যা | 101 |
| **Counter / Gauge / Histogram** | Only-increasing / up-and-down / bucketed distribution metric | শুধু বাড়ে / ওঠানামা / বিতরণ | 101 |
| **Prometheus / PromQL** | Pull-based metrics TSDB / its query language | পুল-ভিত্তিক মেট্রিক ডেটাবেস / কোয়েরি ভাষা | 102 |
| **Exporter / ServiceMonitor** | Exposes metrics for a system / CRD telling Prometheus what to scrape | মেট্রিক প্রকাশক / স্ক্র্যাপ নির্দেশনা | 102 |
| **Recording rule** | Precomputes an expensive query into a new series | ব্যয়বহুল কোয়েরি আগে গণনা | 102 |
| **Alertmanager** | Groups, routes, silences and inhibits alerts | অ্যালার্ট গোষ্ঠী, রাউটিং ও নীরবকরণ | 103 |
| **Runbook** | Step-by-step guide for responding to an alert | অ্যালার্টে সাড়া দেওয়ার নির্দেশিকা | 103 |
| **Structured logging** | Logs as machine-parseable fields (JSON) | যন্ত্রপাঠ্য লগ | 104 |
| **Loki / LogQL / Alloy** | Label-indexed log store / its query language / telemetry collector agent | লগ স্টোর / কোয়েরি ভাষা / সংগ্রাহক | 104 |
| **Span / Trace context** | One timed operation / IDs propagated across services | একটি সময়বদ্ধ অপারেশন / প্রসারিত ID | 105 |
| **OpenTelemetry (OTel) / OTLP** | Vendor-neutral telemetry standard & SDKs / its protocol | নিরপেক্ষ টেলিমেট্রি মান / প্রোটোকল | 105 |
| **Sampling** | Keeping only a fraction of traces (head / tail) | ট্রেসের অংশ রাখা | 105 |
| **DevSecOps / Shift left** | Security built into every stage / move checks earlier | প্রতিটি ধাপে নিরাপত্তা / আগেভাগে যাচাই | 106 |
| **Threat model (STRIDE)** | Structured analysis of what can go wrong and controls | কী ভুল হতে পারে তার বিশ্লেষণ | 106 |
| **SAST / DAST / SCA** | Static code analysis / testing the running app / dependency vulnerability scanning | স্ট্যাটিক / চলমান / ডিপেন্ডেন্সি বিশ্লেষণ | 107 |
| **CVE / CVSS** | Public vulnerability ID / severity score | দুর্বলতার ID / তীব্রতার স্কোর | 107 |
| **Secret scanning** | Detecting credentials in code and history (gitleaks) | কোডে ক্রেডেনশিয়াল খোঁজা | 107 |
| **SBOM** | Inventory of all components in an artifact (SPDX / CycloneDX) | আর্টিফ্যাক্টের উপাদান তালিকা | 108 |
| **Keyless signing (cosign / Sigstore)** | Signing with short-lived certs tied to an OIDC identity | OIDC পরিচয়ে স্বল্পমেয়াদি স্বাক্ষর | 108 |
| **Provenance / SLSA / Attestation** | Record of how an artifact was built / supply-chain levels / signed statement | তৈরির রেকর্ড / স্তর / স্বাক্ষরিত বিবৃতি | 108 |
| **VEX** | Statement whether a CVE actually affects a product | CVE প্রযোজ্য কিনা বিবৃতি | 108 |
| **Vault / Dynamic secrets** | Secrets manager / short-lived credentials generated on demand | সিক্রেট ম্যানেজার / চাহিদামতো স্বল্পমেয়াদি ক্রেডেনশিয়াল | 109 |
| **External Secrets Operator (ESO)** | Syncs secrets from external stores into Kubernetes Secrets | বাহ্যিক স্টোর থেকে সিক্রেট সিঙ্ক | 109 |
| **Admission controller / Policy as code** | Intercepts API requests / policies written & versioned as code | API অনুরোধ যাচাই / কোড হিসেবে পলিসি | 110 |
| **Kyverno / OPA Gatekeeper** | Kubernetes policy engines (YAML / Rego) | Kubernetes পলিসি ইঞ্জিন | 110 |
| **ValidatingAdmissionPolicy** | Built-in CEL-based admission policies | বিল্ট-ইন CEL পলিসি | 110 |
| **Falco** | Runtime threat detection via syscalls | রানটাইম হুমকি শনাক্তকরণ | 110 |
| **SRE** | Applying software engineering to operations | অপারেশনে সফটওয়্যার প্রকৌশল | 111 |
| **SLI / SLO / SLA** | Measured indicator / internal target / contractual promise | পরিমাপ / লক্ষ্য / চুক্তি | 111 |
| **Error budget / Burn rate** | Allowed unreliability (1 − SLO) / how fast it's consumed | অনুমোদিত অনির্ভরযোগ্যতা / খরচের গতি | 111 |
| **Toil** | Manual, repetitive, automatable operational work | হাতে করা পুনরাবৃত্ত কাজ | 111 |
| **Incident commander** | Person coordinating an incident response | ইনসিডেন্ট সমন্বয়কারী | 112 |
| **MTTD / MTTR** | Mean time to detect / to restore | শনাক্ত / পুনরুদ্ধারের গড় সময় | 112 |
| **Blameless postmortem** | Incident review focused on systems, not individuals | দোষারোপহীন পর্যালোচনা | 112 |
| **Chaos engineering / Blast radius** | Controlled failure experiments / scope of impact | নিয়ন্ত্রিত ব্যর্থতা পরীক্ষা / প্রভাবের পরিধি | 113 |
| **Game day** | Planned exercise practicing failure response | ব্যর্থতা মহড়ার দিন | 112, 113 |
| **Load / Stress / Spike / Soak test** | Expected load / beyond limits / sudden burst / long duration | বিভিন্ন লোড টেস্ট | 114 |
| **Percentile (p95/p99)** | Value below which 95%/99% of measurements fall | শতাংশিক মান | 114 |
| **RPO / RTO** | Max acceptable data loss / downtime | সর্বোচ্চ ডেটা ক্ষতি / ডাউনটাইম | 115 |
| **Backup / Restore test / DR** | Copy of data / proving it restores / disaster recovery | ডেটার কপি / পুনরুদ্ধার প্রমাণ / দুর্যোগ পুনরুদ্ধার | 115 |
| **Pilot light / Warm standby / Active-active** | DR strategies of increasing cost and speed | DR কৌশল | 115 |
| **Platform engineering / IDP** | Building internal self-service platforms / internal developer platform | স্ব-সেবা প্ল্যাটফর্ম | 116 |
| **Golden path** | Opinionated, supported way to build & ship a service | সমর্থিত আদর্শ পথ | 116 |
| **Backstage / Software catalog** | Developer portal / inventory of services & owners | ডেভেলপার পোর্টাল / সার্ভিস তালিকা | 116 |
| **ApplicationSet** | Argo CD generator creating many Applications from a template | অনেক Application তৈরি | 116 |
| **DORA metrics** | Deploy frequency, lead time, change failure rate, recovery time | ডেলিভারি কর্মক্ষমতার মেট্রিক | 116 |
| **MLOps / Model registry** | DevOps practices for ML / versioned model store | ML-এর DevOps / মডেল সংরক্ষণাগার | 117 |
| **Model drift** | Model quality degrading as real data changes | ডেটা বদলে মডেলের মান কমা | 117 |
| **LLMOps / Prompt injection** | Operating LLM apps / malicious input hijacking an LLM | LLM অ্যাপ পরিচালনা / ক্ষতিকর ইনপুট | 117 |
| **ADR** | Architecture Decision Record: one decision, context, consequences | স্থাপত্য সিদ্ধান্তের রেকর্ড | 118 |
| **STAR** | Situation-Task-Action-Result interview answer structure | ইন্টারভিউ উত্তরের কাঠামো | 120 |

---

*That's all 120 days. Found a missing term? Open a PR (see [CONTRIBUTING.md](CONTRIBUTING.md)).*
*১২০ দিন সম্পূর্ণ। কোনো শব্দ বাদ পড়েছে? PR খুলুন।*
