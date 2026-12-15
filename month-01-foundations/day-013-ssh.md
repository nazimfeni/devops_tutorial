# Day 013: SSH & Remote Access | দিন ১৩: SSH ও রিমোট অ্যাক্সেস

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 012](day-012-dns-http-tls.md) | [🏠 Home](../README.md) | [Day 014 ➡️](day-014-firewalls-network-tools.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand how SSH key authentication works | SSH কী অথেনটিকেশন কীভাবে কাজ করে
- Generate keys and log in without passwords | কী তৈরি ও পাসওয়ার্ড ছাড়া লগইন
- Use `~/.ssh/config`, `scp`, `rsync`, jump hosts and tunnels | SSH কনফিগ, ফাইল কপি, জাম্প হোস্ট ও টানেল
- Harden an SSH server | SSH সার্ভার সুরক্ষিত করা

---

## 📖 1. What is SSH? | SSH কী?

**English:** **SSH (Secure Shell)** gives you an encrypted terminal on a remote server, usually on port 22. Every DevOps tool uses it under the hood: Ansible, Git (`git@github.com`), CI/CD deploys and cloud servers.

**বাংলা:** **SSH (Secure Shell)** দিয়ে রিমোট সার্ভারে এনক্রিপ্টেড টার্মিনাল পাওয়া যায় (সাধারণত পোর্ট ২২)। প্রায় সব DevOps টুল ভেতরে SSH ব্যবহার করে: Ansible, Git (`git@github.com`), CI/CD ডিপ্লয়, ক্লাউড সার্ভার।

## 🔑 2. Key-Based Authentication | কী-ভিত্তিক অথেনটিকেশন

**English:** You create a **key pair**. The **private key** stays secret on your laptop and never leaves it. The **public key** is copied to the server's `~/.ssh/authorized_keys`. The server sends a challenge that only the private key can sign. Keys are much safer than passwords.

**বাংলা:** আপনি একটি **কী পেয়ার** তৈরি করেন। **প্রাইভেট কী** আপনার ল্যাপটপে গোপন থাকে — কখনো বাইরে যায় না। **পাবলিক কী** সার্ভারের `~/.ssh/authorized_keys`-এ কপি হয়। সার্ভার একটি চ্যালেঞ্জ পাঠায় যা শুধু প্রাইভেট কী দিয়েই সাইন করা সম্ভব। পাসওয়ার্ডের চেয়ে অনেক নিরাপদ।

```mermaid
sequenceDiagram
    participant L as 💻 Laptop (private key 🔐)
    participant S as 🖥️ Server (authorized_keys 🔓)
    L->>S: Connect, offer public key
    S->>S: Is this key in authorized_keys? ✅
    S->>L: Challenge (random data)
    L->>L: Sign with PRIVATE key
    L->>S: Signature
    S->>S: Verify with PUBLIC key ✅
    S-->>L: Welcome! 🎉 Shell opened
```

> 🏠 **Analogy | উপমা:** The public key is a **padlock** you can give to anyone. The private key is the only **key** that opens it.
> পাবলিক কী হলো **তালা** — যে কাউকে দেওয়া যায়; প্রাইভেট কী হলো একমাত্র **চাবি**।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

> **No server? | সার্ভার নেই?** Practice on your own machine: `sudo apt install -y openssh-server && sudo systemctl start ssh` then connect to `localhost`. Or use a free cloud VM, or Docker later.
> নিজের মেশিনেই `localhost`-এ অনুশীলন করুন।

### Step 1: Generate a key | কী তৈরি

```bash
ssh-keygen -t ed25519 -C "my-laptop"
# Press Enter for default path ~/.ssh/id_ed25519
# Set a passphrase (recommended!) | পাসফ্রেজ দিন (প্রস্তাবিত!)

ls -l ~/.ssh/
# id_ed25519      ← PRIVATE 🔐 (permissions 600). NEVER share. কখনো শেয়ার করবেন না
# id_ed25519.pub  ← PUBLIC  🔓 safe to share
```

### Step 2: Copy the public key to the server | পাবলিক কী সার্ভারে কপি

```bash
ssh-copy-id user@SERVER_IP          # easiest way | সবচেয়ে সহজ
# Manual alternative | ম্যানুয়াল বিকল্প:
cat ~/.ssh/id_ed25519.pub | ssh user@SERVER_IP 'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'

ssh user@SERVER_IP                  # No password now! | এখন পাসওয়ার্ড লাগবে না!
```

### Step 3: ssh-agent (type passphrase once) | একবার পাসফ্রেজ

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

### Step 4: SSH config file | SSH কনফিগ ফাইল

`~/.ssh/config`
```text
Host web
    HostName 203.0.113.10
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    Port 22

Host db
    HostName 10.0.11.20         # private IP
    User ubuntu
    ProxyJump web               # go through "web" first | আগে web হয়ে যাও

Host *
    ServerAliveInterval 60      # keep connection alive | কানেকশন সচল রাখো
```

```bash
ssh web              # instead of ssh -i ... ubuntu@203.0.113.10
ssh db               # automatically jumps via web | স্বয়ংক্রিয়ভাবে web হয়ে যায়
```

### Step 5: Run commands & copy files | কমান্ড চালানো ও ফাইল কপি

```bash
ssh web 'uptime && df -h /'                     # Remote command | রিমোট কমান্ড
ssh web 'bash -s' < healthcheck.sh              # Run a local script remotely
scp app.tar.gz web:/tmp/                        # Copy file to server
scp web:/var/log/nginx/access.log .             # Copy from server
rsync -avz --delete ./site/ web:/var/www/html/  # Sync folder (only changes) | শুধু পরিবর্তন
```

## 🏰 3. Bastion / Jump Host | বাস্টিয়ন / জাম্প হোস্ট

**English:** Private servers (databases, app servers) should **not** be reachable from the internet. You reach them through one hardened public server, the **bastion**.
**বাংলা:** প্রাইভেট সার্ভার (ডেটাবেস, অ্যাপ) ইন্টারনেট থেকে সরাসরি পৌঁছানো **উচিত নয়**। একটি সুরক্ষিত পাবলিক সার্ভার — **বাস্টিয়ন** — হয়ে যেতে হয়।

```mermaid
flowchart LR
    You["💻 You"] -- "SSH :22" --> B["🏰 Bastion<br/>public subnet"]
    subgraph Private["🔒 Private subnet"]
        A["App server"]
        D["DB server"]
    end
    B -- "SSH" --> A
    B -- "SSH" --> D
```

```bash
ssh -J ubuntu@bastion ubuntu@10.0.11.20     # one-off jump | এককালীন জাম্প
```

> Modern alternative: **AWS SSM Session Manager**, which needs no open port 22 at all (Month 4).

## 🚇 4. SSH Tunnels (Port Forwarding) | SSH টানেল

```bash
# Local forward: access a private DB on your laptop at localhost:5433
# লোকাল ফরওয়ার্ড: প্রাইভেট DB-কে ল্যাপটপের localhost:5433-এ আনুন
ssh -L 5433:10.0.11.20:5432 web
psql -h localhost -p 5433 -U app

# Access a remote-only web UI (e.g. Grafana on :3000) | রিমোট ওয়েব UI
ssh -L 3000:localhost:3000 web    → open http://localhost:3000
```

## 🛡️ 5. Harden the SSH Server | SSH সার্ভার সুরক্ষিত করা

`/etc/ssh/sshd_config` (or a file in `/etc/ssh/sshd_config.d/`)
```text
PermitRootLogin no              # No direct root login | সরাসরি root লগইন নয়
PasswordAuthentication no       # Keys only | শুধু কী
PubkeyAuthentication yes
MaxAuthTries 3
AllowUsers ubuntu deploy        # Whitelist users | নির্দিষ্ট ইউজার
```

```bash
sudo sshd -t                    # ⚠️ Test config FIRST | আগে কনফিগ টেস্ট
sudo systemctl reload ssh
```

> ⚠️ **Keep your current session open** while testing in a **second** terminal. If you made a mistake, you can still fix it. Otherwise you may lock yourself out!
> পরীক্ষার সময় বর্তমান সেশন খোলা রেখে **দ্বিতীয়** টার্মিনালে লগইন চেষ্টা করুন — নইলে নিজেকেই লক করে ফেলতে পারেন!

**Bonus:** `sudo apt install fail2ban` automatically bans IPs after repeated failed logins. | বারবার ব্যর্থ লগইনে IP ব্লক করে।

---

## 🔧 Troubleshooting | সমস্যা সমাধান

| Error | Likely cause (EN) | সম্ভাব্য কারণ (বাংলা) |
|-------|-------------------|-----------------------|
| `Permission denied (publickey)` | Wrong key/user, bad permissions on `~/.ssh` | ভুল কী/ইউজার, পারমিশন ভুল |
| `UNPROTECTED PRIVATE KEY FILE` | Key is not `600` → `chmod 600 key` | কী-এর পারমিশন ৬০০ নয় |
| `Connection timed out` | Firewall/security group blocks 22 | ফায়ারওয়াল ২২ ব্লক করছে |
| `Connection refused` | sshd not running / wrong port | sshd চলছে না |
| `Host key verification failed` | Server was rebuilt → `ssh-keygen -R host` | সার্ভার নতুন করে বানানো হয়েছে |

```bash
ssh -vvv web        # Verbose debug, your best friend | বিস্তারিত ডিবাগ
```

---

## ✅ Exercises | অনুশীলন

1. Generate a key, add it to **GitHub** (Settings → SSH keys), and test with `ssh -T git@github.com`. | GitHub-এ SSH কী যোগ করে পরীক্ষা করুন।
2. Create `~/.ssh/config` with an alias `local` for `localhost`. | `localhost`-এর জন্য `local` নামে alias বানান।
3. Use `rsync` to sync a folder to `localhost:/tmp/sync-test` twice and notice the second run is instant. | `rsync` দুবার চালিয়ে পার্থক্য দেখুন।
4. Harden your local sshd (no password auth) and confirm passwords are rejected. | লোকাল sshd হার্ডেন করে পাসওয়ার্ড লগইন বন্ধ করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Explain how SSH key authentication works. | SSH কী অথেনটিকেশন কীভাবে কাজ করে?
2. What is a bastion host and why use it? | বাস্টিয়ন হোস্ট কী এবং কেন?
3. How do you access a database in a private subnet from your laptop? | প্রাইভেট সাবনেটের DB ল্যাপটপ থেকে কীভাবে অ্যাক্সেস করবেন?
4. List 3 ways to harden SSH. | SSH সুরক্ষিত করার ৩টি উপায় বলুন।
5. `Permission denied (publickey)`: how do you debug it? | এই এরর কীভাবে ডিবাগ করবেন?

## 📚 Resources | রিসোর্স

- [SSH Academy](https://www.ssh.com/academy/ssh)
- [GitHub: Connecting with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

---

[⬅️ Day 012](day-012-dns-http-tls.md) | [🏠 Home](../README.md) | [Day 014 ➡️](day-014-firewalls-network-tools.md)
