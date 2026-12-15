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

```bash
whoami                          # Current user | বর্তমান ইউজার
id                              # UID, GID, groups
sudo useradd -m -s /bin/bash devuser   # Create user with home | ইউজার তৈরি
sudo passwd devuser             # Set password | পাসওয়ার্ড সেট
sudo groupadd devops            # Create group | গ্রুপ তৈরি
sudo usermod -aG devops devuser # Add user to group | গ্রুপে যোগ
groups devuser                  # Show groups | গ্রুপ দেখান
su - devuser                    # Switch user | ইউজার পরিবর্তন
sudo userdel -r devuser         # Delete user | ইউজার মুছুন
```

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
