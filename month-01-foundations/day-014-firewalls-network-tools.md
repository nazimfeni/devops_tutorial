# Day 014: Firewalls & Network Troubleshooting | দিন ১৪: ফায়ারওয়াল ও নেটওয়ার্ক ট্রাবলশুটিং

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 013](day-013-ssh.md) | [🏠 Home](../README.md) | [Day 015 ➡️](day-015-load-balancers-proxies.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand how firewalls filter traffic | ফায়ারওয়াল কীভাবে ট্রাফিক ফিল্টার করে
- Configure `ufw` and read `iptables`/`nftables` rules | `ufw` কনফিগার ও `iptables` রুল পড়া
- Use a layered method to debug "can't connect" problems | "কানেক্ট হচ্ছে না" সমস্যা স্তরভিত্তিকভাবে ডিবাগ
- Master `ss`, `nc`, `curl`, `tcpdump`, `mtr` | প্রয়োজনীয় নেটওয়ার্ক টুল আয়ত্ত

---

## 🧱 1. What is a Firewall? | ফায়ারওয়াল কী?

**English:** A firewall decides which network traffic is **allowed** or **denied**, based on rules such as source IP, destination port and protocol. There are many layers of firewalls, and a packet must pass **all** of them:

**বাংলা:** ফায়ারওয়াল নিয়ম অনুযায়ী (সোর্স IP, ডেস্টিনেশন পোর্ট, প্রোটোকল) সিদ্ধান্ত নেয় কোন নেটওয়ার্ক ট্রাফিক **অনুমোদিত** আর কোনটা **নিষিদ্ধ**। ফায়ারওয়ালের অনেক স্তর থাকে, এবং একটি প্যাকেটকে **সবগুলো** পার হতে হয়:

```mermaid
flowchart LR
    U["🌐 User"] --> NACL["☁️ Cloud Network ACL<br/>(subnet level)"]
    NACL --> SG["🛡️ Security Group<br/>(instance level)"]
    SG --> HF["🐧 Host firewall<br/>(ufw / iptables)"]
    HF --> APP["⚙️ App listening<br/>on 0.0.0.0:8080?"]
```

> 💡 If any layer blocks the traffic, the connection fails. Debug layer by layer!
> যেকোনো একটি স্তর ব্লক করলেই কানেকশন ব্যর্থ। স্তর ধরে ধরে ডিবাগ করুন!

### Stateful vs Stateless | স্টেটফুল বনাম স্টেটলেস

| | Stateful (ufw, AWS Security Group) | Stateless (AWS NACL) |
|--|-----------------------------------|----------------------|
| EN | Remembers connections, so reply traffic is allowed automatically | Each packet checked alone, so you must allow return traffic too |
| বাংলা | কানেকশন মনে রাখে — রিপ্লাই স্বয়ংক্রিয়ভাবে অনুমোদিত | প্রতিটি প্যাকেট আলাদাভাবে যাচাই — রিটার্ন ট্রাফিকও অনুমোদন দিতে হয় |

## 🔥 2. ufw: Uncomplicated Firewall | ufw

```bash
sudo ufw status verbose
sudo ufw default deny incoming        # Block everything in by default | ডিফল্টে সব ইনকামিং বন্ধ
sudo ufw default allow outgoing
sudo ufw allow OpenSSH                # ⚠️ ALLOW SSH BEFORE ENABLING! | চালুর আগে SSH অনুমতি দিন!
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow from 10.0.0.0/16 to any port 5432   # DB only from VPC | শুধু VPC থেকে DB
sudo ufw deny from 203.0.113.50       # Block an IP | একটি IP ব্লক
sudo ufw enable
sudo ufw status numbered
sudo ufw delete 3                     # Delete rule #3
```

## ⛓️ 3. iptables / nftables (under the hood) | ভেতরের কাঠামো

**English:** `ufw`, Docker and Kubernetes (kube-proxy) all write **iptables/nftables** rules in the Linux kernel's **netfilter**. You don't need to write them by hand often, but you must be able to **read** them when debugging.

**বাংলা:** `ufw`, Docker, Kubernetes (kube-proxy) — সবাই Linux কার্নেলের **netfilter**-এ **iptables/nftables** রুল লেখে। হাতে লেখার দরকার কম, কিন্তু ডিবাগের সময় **পড়তে** পারা জরুরি।

```mermaid
flowchart LR
    IN["📥 Packet in"] --> PRE["PREROUTING<br/>(nat: DNAT)"]
    PRE --> D{"For this host?"}
    D -- yes --> INPUT["INPUT<br/>(filter)"] --> P["Local process"]
    D -- no --> FWD["FORWARD<br/>(filter — Docker!)"] --> POST["POSTROUTING<br/>(nat: SNAT/masquerade)"]
    P --> OUT["OUTPUT"] --> POST
    POST --> X["📤 Packet out"]
```

```bash
sudo iptables -L -n -v --line-numbers       # Filter table | ফিল্টার টেবিল
sudo iptables -t nat -L -n -v               # NAT table (Docker port mappings!)
sudo nft list ruleset                       # nftables view
# Example rule | উদাহরণ রুল:
sudo iptables -A INPUT -p tcp --dport 8080 -s 10.0.0.0/16 -j ACCEPT
```

## 🕵️ 4. The Layered Debugging Method | স্তরভিত্তিক ডিবাগ পদ্ধতি

**"I can't reach my app at `http://server:8080`" | "সার্ভারের ৮০৮০ পোর্টে অ্যাপ পাচ্ছি না"**

```mermaid
flowchart TD
    A["1️⃣ DNS: does the name resolve?<br/>dig +short server"] --> B["2️⃣ Route: is the host reachable?<br/>ping / mtr"]
    B --> C["3️⃣ Port: is TCP port open from client?<br/>nc -zv server 8080"]
    C --> D["4️⃣ On server: is app LISTENING?<br/>ss -tlnp | grep 8080"]
    D --> E["5️⃣ Bind address: 0.0.0.0 or 127.0.0.1?"]
    E --> F["6️⃣ Firewall: ufw / SG / NACL"]
    F --> G["7️⃣ App: curl localhost:8080 on server, check logs"]
```

| Tool | Command | Answers (EN) | উত্তর দেয় (বাংলা) |
|------|---------|--------------|--------------------|
| `dig` | `dig +short api.example.com` | Does DNS resolve? | DNS কাজ করছে? |
| `ping` | `ping -c3 host` | Is host up? (ICMP may be blocked!) | হোস্ট সচল? |
| `mtr` | `mtr -rw google.com` | Where on the path is packet loss? | পথের কোথায় সমস্যা? |
| `nc` | `nc -zv host 5432` | Is the TCP port open? | পোর্ট খোলা? |
| `ss` | `ss -tlnp` | What is listening locally? | কে লিসেন করছে? |
| `curl` | `curl -v host:8080/health` | Does HTTP work? | HTTP কাজ করছে? |
| `tcpdump` | `sudo tcpdump -i any port 8080 -n` | Are packets actually arriving? | প্যাকেট আসছে কিনা? |

### ⭐ The #1 Gotcha: Bind Address | সবচেয়ে কমন ভুল: বাইন্ড অ্যাড্রেস

```text
$ ss -tlnp | grep 8080
LISTEN 0 128  127.0.0.1:8080   ← ❌ Only reachable from the server itself!
LISTEN 0 128    0.0.0.0:8080   ← ✅ Reachable from outside
```

**English:** If the app listens on `127.0.0.1`, no firewall change will help. You must configure the app to bind to `0.0.0.0`. This happens a lot with Docker containers too!
**বাংলা:** অ্যাপ `127.0.0.1`-এ লিসেন করলে ফায়ারওয়াল যতই খুলুন কাজ হবে না — অ্যাপকে `0.0.0.0`-এ বাইন্ড করতে হবে। Docker কন্টেইনারেও এটা প্রায়ই ঘটে!

### Timeout vs Refused | টাইমআউট বনাম রিফিউজড

| Symptom | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| **Connection refused** (instant) | Host reached, but nothing listening on that port | হোস্টে পৌঁছেছে কিন্তু পোর্টে কেউ নেই |
| **Connection timed out** (slow) | Packets dropped, almost always a **firewall** | প্যাকেট ড্রপ — প্রায় সবসময় **ফায়ারওয়াল** |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
sudo apt install -y ufw netcat-openbsd tcpdump mtr-tiny

# 1. Start a test app on 127.0.0.1 only | শুধু localhost-এ অ্যাপ
python3 -m http.server 8080 --bind 127.0.0.1 &
ss -tlnp | grep 8080
curl -s localhost:8080 > /dev/null && echo "local OK"
IP=$(hostname -I | awk '{print $1}')
curl -m 3 http://$IP:8080 || echo "❌ Not reachable via $IP — why?"
kill %1

# 2. Fix: bind to 0.0.0.0 | ঠিক করুন
python3 -m http.server 8080 --bind 0.0.0.0 &
curl -s http://$IP:8080 > /dev/null && echo "✅ reachable via $IP"

# 3. Watch packets live (terminal 2) | লাইভ প্যাকেট দেখুন
sudo tcpdump -i any port 8080 -n -c 10
# (terminal 1)  curl http://$IP:8080

# 4. Port checks | পোর্ট চেক
nc -zv $IP 8080
nc -zv $IP 9999          # refused (nothing listening)
nc -zv -w 3 10.255.255.1 80   # timeout (unreachable)
kill %1
```

**Optional: ufw practice (on a VM, not over remote SSH unless port 22 is allowed!)**
```bash
sudo ufw allow OpenSSH && sudo ufw enable
python3 -m http.server 8080 &
# from another machine: nc -zv <IP> 8080  → timeout ⏳
sudo ufw allow 8080/tcp
# again: nc -zv <IP> 8080                 → succeeded ✅
```

---

## ✅ Exercises | অনুশীলন

1. Write `portcheck.sh host port1 port2 ...` that reports open/closed for each port with `nc`. | একাধিক পোর্ট চেক করার স্ক্রিপ্ট লিখুন।
2. Configure ufw: deny all incoming, allow SSH and HTTP, and allow 5432 only from `192.168.1.0/24`. | উপরের নিয়ম অনুযায়ী ufw কনফিগার করুন।
3. Use `sudo tcpdump -i any port 53 -n` and run `dig example.com` to see DNS packets on UDP. | DNS প্যাকেট দেখুন।
4. Run `sudo iptables -t nat -L -n` after installing Docker later and find the port mapping rules. | Docker-এর NAT রুল খুঁজুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. "Connection refused" vs "connection timed out": what does each tell you? | দুইটির অর্থ কী?
2. An app works on `curl localhost:8080` on the server but not from outside. What could be wrong? | সার্ভারে কাজ করে কিন্তু বাইরে থেকে না — কী সমস্যা?
3. Difference between stateful and stateless firewalls? | স্টেটফুল ও স্টেটলেস ফায়ারওয়ালের পার্থক্য?
4. Walk through debugging "users can't reach our website". | "ইউজাররা ওয়েবসাইটে ঢুকতে পারছে না" — কীভাবে ডিবাগ করবেন?

## 📚 Resources | রিসোর্স

- [DigitalOcean: UFW Essentials](https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands)
- [tcpdump tutorial](https://danielmiessler.com/p/tcpdump/)

---

[⬅️ Day 013](day-013-ssh.md) | [🏠 Home](../README.md) | [Day 015 ➡️](day-015-load-balancers-proxies.md)
