# Day 003: Linux Users, Permissions & Processes | দিন ০৩: লিনাক্স ইউজার, পারমিশন ও প্রসেস

> 🟢 **Level:** Beginner | **Time:** ~2 hours | **লেভেল:** শুরু | **সময়:** ~২ ঘণ্টা

[⬅️ Day 002](day-002-linux-basics.md) | [🏠 Home](../README.md) | [Day 004 ➡️](day-004-shell-scripting.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Manage users and groups | ইউজার ও গ্রুপ পরিচালনা
- Understand and change file permissions | ফাইল পারমিশন বোঝা ও পরিবর্তন
- Manage processes, services and packages | প্রসেস, সার্ভিস ও প্যাকেজ পরিচালনা

---

## 👥 1. Users & Groups | ইউজার ও গ্রুপ

**English:** Linux is multi-user. Every file and process belongs to a **user** and a **group**. The **root** user is the superuser who can do anything. Normal users use `sudo` to run admin commands temporarily.

**বাংলা:** Linux একাধিক ইউজার সমর্থন করে। প্রতিটি ফাইল ও প্রসেস একজন **ইউজার** ও একটি **গ্রুপ**-এর মালিকানাধীন। **root** হলো সুপারইউজার — সব করতে পারে। সাধারণ ইউজাররা `sudo` দিয়ে সাময়িকভাবে অ্যাডমিন কমান্ড চালায়।

### 🏢 1.1 A simple analogy: an office building | সহজ উদাহরণ: একটি অফিস ভবন

**English:** Think of a Linux server as an office building:
- A **user** is one employee with their own ID card. Each user has a name, a number (**UID**), a password and a private room (**home directory**, e.g. `/home/alice`).
- A **group** is a department, such as "DevOps" or "Finance". Instead of giving access to each employee one by one, you give access to the department, and everyone in it gets that access.
- **root** is the building owner, with a master key that opens every door.
- **sudo** is like borrowing the master key for one task. It's logged, and you give it back right away.

**বাংলা:** একটি Linux সার্ভারকে একটি অফিস ভবন হিসেবে ভাবুন:
- **ইউজার** = একজন কর্মী, যার নিজের আইডি কার্ড আছে। প্রত্যেক ইউজারের একটি নাম, একটি নম্বর (**UID**), পাসওয়ার্ড এবং নিজের রুম (**হোম ডিরেক্টরি**, যেমন `/home/alice`) থাকে।
- **গ্রুপ** = একটি বিভাগ, যেমন "DevOps" বা "Finance"। প্রত্যেক কর্মীকে আলাদাভাবে অনুমতি না দিয়ে পুরো বিভাগকে অনুমতি দেওয়া হয়। বিভাগের সবাই সেই অনুমতি পায়।
- **root** = ভবনের মালিক, যার কাছে সব দরজার মাস্টার চাবি আছে।
- **sudo** = একটি কাজের জন্য মাস্টার চাবি ধার নেওয়া। এটি লগে রেকর্ড থাকে এবং কাজ শেষে চাবি ফেরত যায়।

### 🔢 1.2 Three kinds of users | তিন ধরনের ইউজার

**English:** Linux identifies users by **number (UID)**, not by name. The name is just a label for humans.
**বাংলা:** Linux ইউজারকে **নম্বর (UID)** দিয়ে চেনে, নাম দিয়ে নয়। নামটা শুধু মানুষের সুবিধার জন্য।

| Type | UID | Example | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|------|-----|---------|--------------|-----------------|
| **root** (superuser) | `0` | `root` | Full control of the system | পুরো সিস্টেমের পূর্ণ নিয়ন্ত্রণ |
| **System users** | `1–999` | `www-data`, `mysql`, `sshd` | Run services (Nginx, databases). Usually can't log in. | সার্ভিস চালানোর জন্য (Nginx, ডাটাবেস)। সাধারণত লগইন করা যায় না। |
| **Normal users** | `1000+` | `alice`, `ubuntu`, `devuser` | Real people who log in | যারা আসলে লগইন করে |

> 💡 **Why do services get their own user? | সার্ভিসের আলাদা ইউজার কেন?**
> If Nginx runs as `www-data` and gets hacked, the attacker only has `www-data`'s limited rights, not root's. This is the **principle of least privilege**, a core DevOps security idea.
> Nginx যদি `www-data` হিসেবে চলে এবং হ্যাক হয়, হ্যাকার শুধু `www-data`-এর সীমিত অধিকার পাবে, root-এর নয়। একে বলে **ন্যূনতম অধিকারের নীতি (least privilege)**।

### 👥 1.3 Primary group vs secondary groups | প্রাইমারি বনাম সেকেন্ডারি গ্রুপ

**English:**
- Every user has exactly **one primary group**. When the user creates a file, the file belongs to this group. On Ubuntu, creating user `alice` also creates a primary group named `alice`.
- A user can also be in **many secondary (supplementary) groups**. These give extra access, for example `sudo` (can run admin commands) or `docker` (can run Docker without sudo).

**বাংলা:**
- প্রত্যেক ইউজারের ঠিক **একটি প্রাইমারি গ্রুপ** থাকে। ইউজার কোনো ফাইল তৈরি করলে ফাইলটি এই গ্রুপের হয়। Ubuntu-তে `alice` ইউজার তৈরি করলে `alice` নামে একটি প্রাইমারি গ্রুপও তৈরি হয়।
- একজন ইউজার **একাধিক সেকেন্ডারি গ্রুপে** থাকতে পারে। এগুলো বাড়তি অনুমতি দেয়, যেমন `sudo` (অ্যাডমিন কমান্ড চালাতে পারে) বা `docker` (sudo ছাড়া Docker চালাতে পারে)।

```bash
$ id alice
uid=1001(alice) gid=1001(alice) groups=1001(alice),27(sudo),1002(devops)
#   └─ user ID     └─ primary group    └─ all groups (primary + secondary)
#      ইউজার আইডি     প্রাইমারি গ্রুপ       সব গ্রুপ (প্রাইমারি + সেকেন্ডারি)
```

### 📁 1.4 Where Linux stores this information | তথ্য কোথায় থাকে

| File | Contains (EN) | কী থাকে (বাংলা) | Who can read |
|------|---------------|-----------------|--------------|
| `/etc/passwd` | One line per user: name, UID, GID, home, shell | প্রতি ইউজারের একটি লাইন: নাম, UID, GID, হোম, শেল | Everyone |
| `/etc/group` | One line per group, with its members | প্রতি গ্রুপের একটি লাইন, সদস্যসহ | Everyone |
| `/etc/shadow` | Encrypted (hashed) passwords | এনক্রিপ্টেড (হ্যাশ করা) পাসওয়ার্ড | root only |

```bash
$ grep alice /etc/passwd
alice:x:1001:1001:Alice:/home/alice:/bin/bash
# name : x(password is in /etc/shadow) : UID : GID : comment : home : shell
# নাম  : x(পাসওয়ার্ড shadow ফাইলে)      : UID : GID : মন্তব্য : হোম : শেল

$ grep devops /etc/group
devops:x:1002:alice,devuser
# group name : x : GID : members | গ্রুপের নাম : x : GID : সদস্যরা
```

> ⚠️ Don't edit these files by hand. Use the commands below (`useradd`, `usermod`, `groupadd`). A typo in `/etc/passwd` can lock everyone out.
> এই ফাইলগুলো হাতে এডিট করবেন না। নিচের কমান্ডগুলো ব্যবহার করুন। `/etc/passwd`-এ ভুল হলে কেউই লগইন করতে পারবে না।

### 🔑 1.5 root, sudo and su | root, sudo ও su

| Command | What it does (EN) | কী করে (বাংলা) |
|---------|-------------------|----------------|
| `sudo <command>` | Runs **one** command as root. Asks for **your own** password. Only works if you're in the `sudo` group (Ubuntu) or `wheel` group (RHEL). | **একটি** কমান্ড root হিসেবে চালায়। **আপনার নিজের** পাসওয়ার্ড চায়। শুধু `sudo` (Ubuntu) বা `wheel` (RHEL) গ্রুপে থাকলে কাজ করে। |
| `su - <user>` | Switches to another user. Asks for **that user's** password. | অন্য ইউজারে চলে যায়। **সেই ইউজারের** পাসওয়ার্ড চায়। |
| `sudo -i` | Opens a root shell. Type `exit` to leave. | root শেল খোলে। বের হতে `exit` লিখুন। |

> 💡 How to tell who you are: the prompt ends with `$` for a normal user and `#` for root. Avoid staying logged in as root; use `sudo` for each admin command instead.
> প্রম্পটের শেষে `$` থাকলে সাধারণ ইউজার, `#` থাকলে root। root হিসেবে বসে থাকবেন না; প্রতিটি অ্যাডমিন কমান্ডে `sudo` ব্যবহার করুন।

### 🛠️ 1.6 Commands step by step | ধাপে ধাপে কমান্ড

```bash
whoami                          # Current user | বর্তমান ইউজার
id                              # UID, GID, groups
sudo useradd -m -s /bin/bash devuser   # Create user | ইউজার তৈরি
#   -m = create home dir /home/devuser | হোম ডিরেক্টরি তৈরি
#   -s = login shell | লগইন শেল
sudo passwd devuser             # Set password | পাসওয়ার্ড সেট
sudo groupadd devops            # Create group | গ্রুপ তৈরি
sudo usermod -aG devops devuser # Add user to group | গ্রুপে যোগ
#   -G = secondary group, -a = APPEND (keep existing groups) | আগের গ্রুপ রেখে যোগ
groups devuser                  # Show groups | গ্রুপ দেখান
su - devuser                    # Switch user (exit to come back) | ইউজার পরিবর্তন
sudo gpasswd -d devuser devops  # Remove user from group | গ্রুপ থেকে বাদ
sudo userdel -r devuser         # Delete user + home dir | ইউজার ও হোম মুছুন
sudo groupdel devops            # Delete group | গ্রুপ মুছুন
```

> 💡 On Ubuntu, `sudo adduser devuser` is a friendlier, interactive alternative: it creates the home directory and asks for a password for you.
> Ubuntu-তে `sudo adduser devuser` সহজ বিকল্প: এটি নিজেই হোম ডিরেক্টরি তৈরি করে পাসওয়ার্ড চায়।

### ⚠️ 1.7 Common beginner mistakes | নতুনদের সাধারণ ভুল

| Mistake | What happens (EN) | কী হয় (বাংলা) | Fix |
|---------|-------------------|----------------|-----|
| `usermod -G devops alice` (forgot `-a`) | Alice is **removed from all other secondary groups**, including `sudo`. She may lose admin access! | Alice **অন্য সব সেকেন্ডারি গ্রুপ থেকে বাদ পড়ে**, `sudo` সহ। অ্যাডমিন অধিকার হারাতে পারে! | Always use `-aG` |
| Added to a group, but `groups` doesn't show it | Group changes apply only to **new login sessions** | গ্রুপ পরিবর্তন শুধু **নতুন লগইনে** কাজ করে | Log out and back in, or run `newgrp devops` |
| `useradd` without `-m` | User has no home directory | ইউজারের হোম ডিরেক্টরি থাকে না | Use `useradd -m` or `adduser` |
| Doing everything as root | One wrong command (e.g. `rm -rf`) can destroy the system | একটি ভুল কমান্ডে পুরো সিস্টেম নষ্ট হতে পারে | Use a normal user + `sudo` |

### 🔗 1.8 How this connects to permissions | পারমিশনের সাথে সম্পর্ক

**English:** Every file has **one owner (user)** and **one group**. When you open a file, Linux checks in this order:
1. Are you the **owner**? Use the owner's permissions.
2. If not, are you in the file's **group**? Use the group's permissions.
3. If not, use the **others** permissions.

That's why groups matter: put the whole team in group `devops`, make `devops` the group of the project folder, and everyone on the team gets access. The next section shows how to read and set these permissions.

**বাংলা:** প্রতিটি ফাইলের **একজন মালিক (ইউজার)** ও **একটি গ্রুপ** থাকে। ফাইল খুললে Linux এই ক্রমে দেখে:
1. আপনি কি **মালিক**? তাহলে মালিকের পারমিশন।
2. না হলে, আপনি কি ফাইলের **গ্রুপে** আছেন? তাহলে গ্রুপের পারমিশন।
3. তাও না হলে, **অন্যদের (others)** পারমিশন।

এজন্যই গ্রুপ গুরুত্বপূর্ণ: পুরো টিমকে `devops` গ্রুপে রাখুন, প্রজেক্ট ফোল্ডারের গ্রুপ `devops` করুন, টিমের সবাই অ্যাক্সেস পাবে। পরের অংশে দেখবেন কীভাবে পারমিশন পড়তে ও সেট করতে হয়।

## 🔐 2. File Permissions | ফাইল পারমিশন

```bash
$ ls -l script.sh
-rwxr-xr-- 1 alice devops 120 Dec 14 10:00 script.sh
```

```mermaid
flowchart LR
    A["-"] --- B["rwx<br/>👤 Owner (u)<br/>মালিক"] --- C["r-x<br/>👥 Group (g)<br/>গ্রুপ"] --- D["r--<br/>🌍 Others (o)<br/>অন্যরা"]
```

| Symbol | Meaning (EN) | অর্থ (বাংলা) | Number |
|--------|--------------|--------------|--------|
| `r` | Read | পড়া | 4 |
| `w` | Write | লেখা | 2 |
| `x` | Execute | চালানো | 1 |

**English:** Add the numbers for each group. `rwx` = 4+2+1 = **7**, `r-x` = 4+1 = **5**, `r--` = **4**. So `rwxr-xr--` = **754**.
**বাংলা:** প্রতিটি অংশের সংখ্যা যোগ করুন। `rwx` = ৭, `r-x` = ৫, `r--` = ৪। তাই `rwxr-xr--` = **754**।

```bash
chmod 755 script.sh             # rwxr-xr-x
chmod u+x script.sh             # Add execute for owner | মালিককে execute দিন
chmod go-w file.txt             # Remove write from group & others
chmod 600 ~/.ssh/id_rsa         # Private key: only owner read/write (required by SSH!)
sudo chown alice:devops app/    # Change owner & group | মালিক পরিবর্তন
sudo chown -R www-data /var/www # Recursive | রিকার্সিভ
```

| Common value | Use case (EN) | ব্যবহার (বাংলা) |
|--------------|---------------|-----------------|
| `755` | Scripts, directories | স্ক্রিপ্ট, ডিরেক্টরি |
| `644` | Normal files | সাধারণ ফাইল |
| `600` | Secrets, SSH keys | গোপন ফাইল, SSH কী |
| `777` | ❌ Never in production! | ❌ প্রোডাকশনে কখনো নয়! |

## ⚙️ 3. Processes | প্রসেস

**English:** A **process** is a running program. Each has a **PID** (Process ID).
**বাংলা:** **প্রসেস** হলো চলমান প্রোগ্রাম। প্রতিটির একটি **PID** (প্রসেস আইডি) থাকে।

```bash
ps aux                          # All processes | সব প্রসেস
ps aux | grep nginx             # Find a process | প্রসেস খোঁজা
top                             # Live view (q to quit) | লাইভ ভিউ
htop                            # Better top (sudo apt install htop)
kill 1234                       # Gracefully stop PID 1234 (SIGTERM)
kill -9 1234                    # Force kill (SIGKILL), last resort | জোর করে বন্ধ
sleep 300 &                     # Run in background | ব্যাকগ্রাউন্ডে চালান
jobs; fg %1                     # List jobs, bring to foreground
nohup ./long-task.sh &          # Keep running after logout
```

## 🧰 4. Services with systemd | systemd দিয়ে সার্ভিস

```mermaid
flowchart LR
    boot["🔌 Boot"] --> systemd["systemd (PID 1)"]
    systemd --> nginx["nginx.service"]
    systemd --> ssh["ssh.service"]
    systemd --> docker["docker.service"]
```

```bash
sudo systemctl status nginx     # Check status | স্ট্যাটাস দেখা
sudo systemctl start nginx      # Start | চালু
sudo systemctl stop nginx       # Stop | বন্ধ
sudo systemctl restart nginx    # Restart | রিস্টার্ট
sudo systemctl enable nginx     # Start on boot | বুটে চালু হবে
journalctl -u nginx -f          # Service logs live | সার্ভিসের লাইভ লগ
```

## 📦 5. Package Management | প্যাকেজ ম্যানেজমেন্ট

| Task | Ubuntu/Debian (`apt`) | RHEL/CentOS/Amazon Linux (`dnf`/`yum`) |
|------|----------------------|----------------------------------------|
| Update index | `sudo apt update` | `sudo dnf check-update` |
| Install | `sudo apt install nginx` | `sudo dnf install nginx` |
| Remove | `sudo apt remove nginx` | `sudo dnf remove nginx` |
| Search | `apt search nginx` | `dnf search nginx` |

## 📊 6. System Monitoring | সিস্টেম মনিটরিং

```bash
df -h          # Disk usage | ডিস্ক ব্যবহার
du -sh /var/*  # Folder sizes | ফোল্ডারের আকার
free -h        # Memory | মেমরি
uptime         # Load average | লোড
uname -a       # Kernel info | কার্নেল তথ্য
```

---

## 🛠️ Hands-on Lab: Install & Manage Nginx | হাতে-কলমে: Nginx ইনস্টল ও পরিচালনা

```bash
sudo apt update && sudo apt install -y nginx
sudo systemctl start nginx
sudo systemctl status nginx
curl http://localhost            # You should see the Nginx welcome HTML
ps aux | grep nginx              # See master & worker processes
sudo systemctl stop nginx
curl http://localhost            # Connection refused, as expected
```

> WSL tip: if `systemctl` doesn't work, enable systemd in `/etc/wsl.conf` with `[boot]` and `systemd=true`, then run `wsl --shutdown`.
> WSL-এ `systemctl` না চললে উপরের মতো systemd চালু করুন।

---

## ✅ Exercises | অনুশীলন

1. Create user `deploy`, add it to group `devops`, give it a home directory. | `deploy` ইউজার তৈরি করে `devops` গ্রুপে যোগ করুন।
2. Create `secret.txt` that only the owner can read and write. | এমন ফাইল তৈরি করুন যা শুধু মালিক পড়তে/লিখতে পারবে।
3. Start `sleep 1000` in the background, find its PID and kill it. | ব্যাকগ্রাউন্ডে `sleep 1000` চালিয়ে PID খুঁজে বন্ধ করুন।
4. Find which folder in `/var` uses the most disk space. | `/var`-এর কোন ফোল্ডার সবচেয়ে বেশি জায়গা নিচ্ছে বের করুন।

<details>
<summary>✔️ Solutions | সমাধান</summary>

```bash
sudo useradd -m -G devops deploy
touch secret.txt && chmod 600 secret.txt
sleep 1000 &
pgrep sleep
kill $(pgrep sleep)
sudo du -sh /var/* 2>/dev/null | sort -h | tail -1
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What does `chmod 644` mean? | `chmod 644` এর অর্থ কী?
2. Difference between `kill` and `kill -9`? | `kill` ও `kill -9` এর পার্থক্য?
3. How do you make a service start automatically at boot? | সার্ভিস কীভাবে বুটে অটো চালু করবেন?
4. A disk is 100% full. How do you find what is using the space? | ডিস্ক ১০০% ভর্তি — কীভাবে খুঁজবেন কী জায়গা নিচ্ছে?

## 📚 Resources | রিসোর্স

- [chmod calculator](https://chmod-calculator.com/)
- [systemd docs](https://systemd.io/)

---

[⬅️ Day 002](day-002-linux-basics.md) | [🏠 Home](../README.md) | [Day 004 ➡️](day-004-shell-scripting.md)
