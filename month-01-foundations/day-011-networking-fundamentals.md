# Day 011: Networking Fundamentals — OSI, TCP/IP & Subnets | দিন ১১: নেটওয়ার্কিং মূল বিষয়

> 🟢 **Level:** Beginner | **Time:** ~2-3 hours | **লেভেল:** শুরু | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 010](day-010-project-health-monitor.md) | [🏠 Home](../README.md) | [Day 012 ➡️](day-012-dns-http-tls.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand the OSI and TCP/IP models | OSI ও TCP/IP মডেল বোঝা
- Understand IP addresses, CIDR and subnetting | IP অ্যাড্রেস, CIDR ও সাবনেটিং বোঝা
- Know TCP vs UDP and common ports | TCP বনাম UDP ও কমন পোর্ট জানা
- Inspect your machine's network configuration | নিজের মেশিনের নেটওয়ার্ক কনফিগারেশন দেখা

---

## 📖 Why Networking Matters | নেটওয়ার্কিং কেন জরুরি

**English:** "The app can't connect to the database." "The site is down." "Pods can't talk to each other." Most production issues are **network issues**. Cloud VPCs, Kubernetes services, load balancers and firewalls are all built on these basics.

**বাংলা:** "অ্যাপ ডেটাবেসে কানেক্ট হচ্ছে না", "সাইট ডাউন", "পডগুলো একে অপরের সাথে কথা বলতে পারছে না" — বেশিরভাগ প্রোডাকশন সমস্যাই **নেটওয়ার্ক সমস্যা**। ক্লাউড VPC, Kubernetes সার্ভিস, লোড ব্যালান্সার, ফায়ারওয়াল — সব এই মূল বিষয়গুলোর উপর তৈরি।

## 🧅 1. OSI & TCP/IP Models | OSI ও TCP/IP মডেল

```mermaid
flowchart TB
    subgraph OSI["OSI Model (7 layers)"]
        L7["7 Application — HTTP, DNS, SSH"]
        L6["6 Presentation — TLS, encoding"]
        L5["5 Session"]
        L4["4 Transport — TCP, UDP (ports)"]
        L3["3 Network — IP (routing)"]
        L2["2 Data Link — Ethernet, MAC"]
        L1["1 Physical — cables, Wi-Fi"]
        L7 --- L6 --- L5 --- L4 --- L3 --- L2 --- L1
    end
```

| OSI Layer | TCP/IP Layer | Unit | DevOps example (EN) | DevOps উদাহরণ (বাংলা) |
|-----------|-------------|------|---------------------|-----------------------|
| 7, 6, 5 | Application | Data | Nginx, HTTP API, DNS | ওয়েব সার্ভার, API |
| 4 | Transport | Segment | Port 443, AWS NLB (L4) | পোর্ট, L4 লোড ব্যালান্সার |
| 3 | Internet | Packet | IP, routing, VPC route tables | IP, রাউটিং |
| 2, 1 | Link | Frame | MAC address, switch | MAC অ্যাড্রেস |

**English:** Why it matters: an "L4 load balancer" works with IPs and ports, while an "L7 load balancer" can read HTTP paths and headers. You'll hear "layer 4" and "layer 7" daily.
**বাংলা:** কেন জরুরি: "L4 লোড ব্যালান্সার" শুধু IP ও পোর্ট দেখে; "L7 লোড ব্যালান্সার" HTTP পাথ ও হেডার পড়তে পারে। "লেয়ার ৪", "লেয়ার ৭" কথাগুলো প্রতিদিন শুনবেন।

## 🏠 2. IP Addresses | IP অ্যাড্রেস

**English:** An IPv4 address has 32 bits written as 4 numbers (0–255), for example `192.168.1.10`. Some ranges are **private** (used inside networks and VPCs, not routable on the internet):

**বাংলা:** IPv4 অ্যাড্রেস ৩২ বিটের, ৪টি সংখ্যায় (০–২৫৫) লেখা হয়, যেমন `192.168.1.10`। কিছু রেঞ্জ **প্রাইভেট** (নেটওয়ার্ক ও VPC-এর ভেতরে ব্যবহৃত, ইন্টারনেটে রাউট হয় না):

| Private range | CIDR | Common use |
|---------------|------|------------|
| 10.0.0.0 – 10.255.255.255 | `10.0.0.0/8` | AWS VPCs, enterprises |
| 172.16.0.0 – 172.31.255.255 | `172.16.0.0/12` | Docker default networks |
| 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` | Home routers |
| 127.0.0.1 | `127.0.0.0/8` | **localhost**, this machine | 

## ✂️ 3. CIDR & Subnetting | CIDR ও সাবনেটিং

**English:** CIDR notation `10.0.1.0/24` means the first **24 bits** are the network part and the remaining **8 bits** are for hosts. 2⁸ = 256 addresses.
**বাংলা:** CIDR নোটেশন `10.0.1.0/24` মানে প্রথম **২৪ বিট** নেটওয়ার্ক অংশ, বাকি **৮ বিট** হোস্টের জন্য। 2⁸ = ২৫৬টি অ্যাড্রেস।

```text
10.0.1.0/24
00001010.00000000.00000001 | 00000000
└──── network (24 bits) ───┘ └ hosts ┘
```

| CIDR | Addresses | Subnet mask | Typical use |
|------|-----------|-------------|-------------|
| `/32` | 1 | 255.255.255.255 | Single host (security group rule) |
| `/28` | 16 | 255.255.255.240 | Tiny subnet |
| `/24` | 256 | 255.255.255.0 | Standard subnet |
| `/16` | 65,536 | 255.255.0.0 | Whole VPC |
| `/0` | All | 0.0.0.0 | "Anywhere" (`0.0.0.0/0`) |

**Formula | সূত্র:** addresses = 2^(32 − prefix). In AWS, **5 addresses per subnet are reserved**. | AWS-এ প্রতি সাবনেটে ৫টি অ্যাড্রেস সংরক্ষিত।

**Example: split a VPC into subnets | উদাহরণ: VPC-কে সাবনেটে ভাগ**

```mermaid
flowchart TB
    VPC["VPC 10.0.0.0/16<br/>65,536 IPs"] --> P1["Public subnet A<br/>10.0.1.0/24"]
    VPC --> P2["Public subnet B<br/>10.0.2.0/24"]
    VPC --> R1["Private subnet A<br/>10.0.11.0/24"]
    VPC --> R2["Private subnet B<br/>10.0.12.0/24"]
```

## 🚚 4. TCP vs UDP | TCP বনাম UDP

| | TCP | UDP |
|--|-----|-----|
| Connection | Yes (3-way handshake) | No |
| Reliable / নির্ভরযোগ্য | ✅ Guaranteed order & delivery | ❌ Best effort |
| Speed / গতি | Slower | Faster |
| Used by | HTTP, SSH, databases | DNS, video streaming, VoIP |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP 3-way handshake | ৩-ধাপের হ্যান্ডশেক
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: ✅ Connection established — data flows
```

## 🔌 5. Ports to Memorize | মনে রাখার মতো পোর্ট

| Port | Service | Port | Service |
|------|---------|------|---------|
| 22 | SSH | 3306 | MySQL |
| 53 | DNS | 5432 | PostgreSQL |
| 80 | HTTP | 6379 | Redis |
| 443 | HTTPS | 27017 | MongoDB |
| 25 / 587 | SMTP | 6443 | Kubernetes API |
| 8080 | Alt HTTP / Jenkins | 9090 / 3000 | Prometheus / Grafana |

**English:** Ports 0–1023 are "well-known" ports, and only root can bind to them.
**বাংলা:** ০–১০২৩ হলো "well-known" পোর্ট — শুধু root এগুলোতে বাইন্ড করতে পারে।

## 🧭 6. Gateway, Routing & NAT | গেটওয়ে, রাউটিং ও NAT

```mermaid
flowchart LR
    PC["💻 10.0.11.5<br/>(private)"] --> GW["🚪 Default gateway<br/>10.0.11.1"]
    GW --> NAT["🔁 NAT<br/>private → public IP"]
    NAT --> NET["🌐 Internet"]
```

**English:** If the destination is not in your subnet, packets go to the **default gateway** (router). **NAT** translates private IPs into a public IP so private machines can reach the internet. In AWS this is the **NAT Gateway** (Month 4).
**বাংলা:** গন্তব্য নিজের সাবনেটে না থাকলে প্যাকেট যায় **ডিফল্ট গেটওয়ে** (রাউটার)-তে। **NAT** প্রাইভেট IP-কে পাবলিক IP-তে রূপান্তর করে, যাতে প্রাইভেট মেশিন ইন্টারনেটে যেতে পারে। AWS-এ এটি **NAT Gateway** (মাস ৪)।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
ip addr show                 # Your IPs & interfaces | আপনার IP ও ইন্টারফেস
ip route                     # Routing table, find "default via" | রাউটিং টেবিল
curl -s ifconfig.me; echo    # Your public IP | আপনার পাবলিক IP
ping -c 4 8.8.8.8            # Reachability (ICMP) | পৌঁছানো যায় কিনা
traceroute google.com        # Path hops (sudo apt install traceroute)
sudo ss -tulpn               # Listening ports + process | চালু পোর্ট ও প্রসেস
cat /etc/hosts               # Local name overrides | লোকাল নাম

# Subnet calculator | সাবনেট ক্যালকুলেটর
sudo apt install -y ipcalc
ipcalc 10.0.1.0/24
ipcalc 10.0.0.0/16 -s 250 250 250   # split into subnets of 250 hosts
```

**Mini challenge | ছোট চ্যালেঞ্জ:** start a server and connect to it via TCP:
```bash
python3 -m http.server 8000 &          # Terminal 1
ss -tlnp | grep 8000                   # It's LISTENING
curl -v http://127.0.0.1:8000 | head   # Watch the TCP connection & HTTP request
```

---

## ✅ Exercises | অনুশীলন

1. How many usable IPs does a `/26` subnet have in AWS? | AWS-এ `/26` সাবনেটে কতটি ব্যবহারযোগ্য IP?
2. Is `172.32.0.5` a private IP? | `172.32.0.5` কি প্রাইভেট IP?
3. Split `10.0.0.0/16` into four `/18` subnets and write their ranges. | `10.0.0.0/16` কে চারটি `/18`-এ ভাগ করুন।
4. Which layer does a firewall rule "allow TCP 443" work at? | "allow TCP 443" নিয়ম কোন লেয়ারে কাজ করে?

<details>
<summary>✔️ Solutions | সমাধান</summary>

1. 2^6 = 64 − 5 reserved = **59**
2. **No.** Private is only 172.16–172.31.
3. `10.0.0.0/18`, `10.0.64.0/18`, `10.0.128.0/18`, `10.0.192.0/18`
4. **Layer 4** (transport, using ports)
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Explain the TCP 3-way handshake. | TCP ৩-ধাপের হ্যান্ডশেক ব্যাখ্যা করুন।
2. What's the difference between TCP and UDP? Give examples. | TCP ও UDP-র পার্থক্য উদাহরণসহ।
3. What does `0.0.0.0/0` mean in a firewall rule? | ফায়ারওয়াল রুলে `0.0.0.0/0` মানে কী?
4. What is NAT and why do we need it? | NAT কী এবং কেন দরকার?
5. What is the difference between an L4 and an L7 load balancer? | L4 ও L7 লোড ব্যালান্সারের পার্থক্য?

## 📚 Resources | রিসোর্স

- [Subnet Calculator](https://www.subnet-calculator.com/cidr.php)
- [Julia Evans: Networking zines](https://wizardzines.com/)
- [Computer Networking: A Top-Down Approach (book)](https://gaia.cs.umass.edu/kurose_ross/index.php)

---

[⬅️ Day 010](day-010-project-health-monitor.md) | [🏠 Home](../README.md) | [Day 012 ➡️](day-012-dns-http-tls.md)
