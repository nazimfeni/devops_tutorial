# Day 009: Logs & Linux Troubleshooting | দিন ০৯: লগ ও লিনাক্স ট্রাবলশুটিং

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 008](day-008-disk-storage-lvm.md) | [🏠 Home](../README.md) | [Day 010 ➡️](day-010-project-health-monitor.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Follow a structured troubleshooting method | একটি কাঠামোবদ্ধ ট্রাবলশুটিং পদ্ধতি অনুসরণ
- Diagnose CPU, memory, disk I/O and network issues | CPU, মেমরি, ডিস্ক I/O ও নেটওয়ার্ক সমস্যা নির্ণয়
- Know where important logs live and rotate them | গুরুত্বপূর্ণ লগ কোথায় থাকে ও কীভাবে রোটেট হয়

---

## 🧭 1. A Troubleshooting Mindset | ট্রাবলশুটিং মানসিকতা

**English:** In a production incident, don't guess randomly. Follow a method: **observe → hypothesize → test → fix → verify → document**. Check the simplest things first (is it running? is the disk full? did something just change?).

**বাংলা:** প্রোডাকশন ইনসিডেন্টে এলোমেলো অনুমান করবেন না। একটি পদ্ধতি মেনে চলুন: **পর্যবেক্ষণ → অনুমান → পরীক্ষা → সমাধান → যাচাই → ডকুমেন্ট**। আগে সবচেয়ে সহজ জিনিস চেক করুন (চলছে কি? ডিস্ক ফুল কি? সম্প্রতি কিছু পরিবর্তন হয়েছে কি?)।

```mermaid
flowchart LR
    A["👀 Observe<br/>পর্যবেক্ষণ"] --> B["💭 Hypothesis<br/>অনুমান"] --> C["🧪 Test<br/>পরীক্ষা"]
    C -- "wrong / ভুল" --> B
    C -- "confirmed / নিশ্চিত" --> D["🔧 Fix<br/>সমাধান"] --> E["✅ Verify<br/>যাচাই"] --> F["📝 Document<br/>লিখে রাখা"]
```

## ⏱️ 2. The 60-Second Checklist | ৬০ সেকেন্ডের চেকলিস্ট

**English:** This checklist is inspired by Brendan Gregg's (Netflix) famous checklist. Run these commands first on any slow server:
**বাংলা:** Brendan Gregg (Netflix)-এর বিখ্যাত চেকলিস্ট থেকে অনুপ্রাণিত — যেকোনো ধীর সার্ভারে প্রথমে এগুলো চালান:

```bash
uptime                 # 1. Load average trend | লোড অ্যাভারেজ
dmesg -T | tail        # 2. Kernel errors (OOM kills!) | কার্নেল এরর
vmstat 1 5             # 3. CPU, memory, swap, run queue
mpstat -P ALL 1 3      # 4. Per-CPU usage (sysstat package)
pidstat 1 3            # 5. Per-process CPU
iostat -xz 1 3         # 6. Disk I/O (look at %util, await)
free -h                # 7. Memory | মেমরি
sar -n DEV 1 3         # 8. Network throughput
ss -s                  # 9. Socket summary | সকেট সারাংশ
top / htop             # 10. Overview | সামগ্রিক চিত্র
```

> Install tools: `sudo apt install -y sysstat htop iotop lsof strace`

## 📈 3. Understanding Load Average | লোড অ্যাভারেজ বোঝা

```text
$ uptime
 10:15:01 up 12 days,  load average: 3.50, 2.10, 1.20
                                      1min  5min  15min
```

**English:** Load average is the average number of processes running or waiting (for CPU or disk). Compare it to the number of CPU cores (`nproc`). On a 4-core machine, a load of 4 means 100% busy. Load > cores means work is queuing. The trend matters: 3.5 > 2.1 > 1.2 means the load is **increasing**.

**বাংলা:** লোড অ্যাভারেজ = গড়ে কতগুলো প্রসেস চলছে বা অপেক্ষা করছে (CPU বা ডিস্কের জন্য)। এটিকে CPU কোর সংখ্যার (`nproc`) সাথে তুলনা করুন। ৪ কোরে লোড ৪ মানে ১০০% ব্যস্ত; কোরের চেয়ে বেশি হলে কাজ জমছে। ট্রেন্ড গুরুত্বপূর্ণ: 3.5 > 2.1 > 1.2 মানে লোড **বাড়ছে**।

## 🧠 4. Diagnosing by Resource | রিসোর্স অনুযায়ী নির্ণয়

| Symptom | Command | What to look for (EN) | কী দেখবেন (বাংলা) |
|---------|---------|-----------------------|-------------------|
| High CPU | `top` → press `P` | Process with highest %CPU | সর্বোচ্চ %CPU প্রসেস |
| Memory | `free -h`, `top` → `M` | Low `available`, swap growing | `available` কম, swap বাড়ছে |
| OOM killer | `dmesg -T \| grep -i oom` | "Killed process" lines | কোন প্রসেস মারা হয়েছে |
| Disk I/O | `iostat -xz 1`, `iotop` | `%util` ≈ 100, high `await` | ডিস্ক পুরো ব্যস্ত |
| `wa` in top | `top` header | High `wa` = waiting for disk | ডিস্কের অপেক্ষা |
| Open files | `lsof -p PID`, `ulimit -n` | "Too many open files" | ফাইল লিমিট শেষ |
| Network | `ss -tulpn`, `ss -s` | Listening ports, many TIME_WAIT | পোর্ট, কানেকশন |
| Hung process | `strace -p PID` | Which syscall is blocking | কোথায় আটকে আছে |

## 📜 5. Important Log Locations | গুরুত্বপূর্ণ লগের অবস্থান

| Log | Ubuntu/Debian | RHEL/Amazon Linux | Contains (EN / বাংলা) |
|-----|---------------|-------------------|-----------------------|
| System | `/var/log/syslog` | `/var/log/messages` | General system events / সাধারণ সিস্টেম ইভেন্ট |
| Auth | `/var/log/auth.log` | `/var/log/secure` | Logins, sudo, SSH / লগইন ও sudo |
| Kernel | `dmesg`, `/var/log/kern.log` | `dmesg` | Hardware, OOM / হার্ডওয়্যার, OOM |
| Nginx | `/var/log/nginx/` | `/var/log/nginx/` | Access & errors / অ্যাক্সেস ও এরর |
| systemd | `journalctl` | `journalctl` | All units / সব ইউনিট |

```bash
sudo grep "Failed password" /var/log/auth.log | tail      # SSH brute-force attempts
sudo journalctl -p warning --since today                  # Today's warnings
last -n 10                                                # Recent logins | সাম্প্রতিক লগইন
```

## 🔄 6. Log Rotation | লগ রোটেশন

**English:** Logs grow forever unless you rotate them. `logrotate` compresses old logs and deletes very old ones. It runs daily via a timer.
**বাংলা:** রোটেট না করলে লগ অসীমভাবে বাড়তে থাকে। `logrotate` পুরনো লগ কম্প্রেস করে ও অনেক পুরনোগুলো মুছে দেয়। এটি টাইমারের মাধ্যমে প্রতিদিন চলে।

`/etc/logrotate.d/myapp`
```text
/var/log/myapp/*.log {
    daily               # rotate every day | প্রতিদিন রোটেট
    rotate 14           # keep 14 old files | ১৪টি পুরনো ফাইল রাখো
    compress            # gzip old logs | কম্প্রেস
    delaycompress
    missingok
    notifempty
    copytruncate        # safe for apps that keep the file open
}
```

```bash
sudo logrotate -d /etc/logrotate.d/myapp   # Dry run / debug | পরীক্ষামূলক রান
sudo logrotate -f /etc/logrotate.d/myapp   # Force rotate now | এখনই রোটেট
```

---

## 🛠️ Hands-on Lab: Break & Fix | হাতে-কলমে: ভাঙুন ও ঠিক করুন

**English:** Create problems on purpose, then find them using only the tools above.
**বাংলা:** ইচ্ছাকৃতভাবে সমস্যা তৈরি করুন, তারপর শুধু উপরের টুল দিয়ে খুঁজে বের করুন।

### Scenario 1: CPU hog | CPU খেয়ে ফেলা প্রসেস
```bash
sudo apt install -y stress-ng
stress-ng --cpu 2 --timeout 120s &
# 🕵️ Now find it: uptime → top (press P) → note PID → kill it
```

### Scenario 2: Memory pressure | মেমরি চাপ
```bash
stress-ng --vm 1 --vm-bytes 80% --timeout 60s &
# 🕵️ free -h, vmstat 1 → watch 'free' and 'si/so' (swap in/out)
```

### Scenario 3: Disk I/O | ডিস্ক I/O
```bash
stress-ng --hdd 1 --timeout 60s &
# 🕵️ top (watch 'wa'), iostat -xz 1, sudo iotop
```

### Scenario 4: Port already in use | পোর্ট ইতোমধ্যে ব্যবহৃত
```bash
python3 -m http.server 8080 &
python3 -m http.server 8080      # ❌ Address already in use
# 🕵️ sudo ss -tulpn | grep 8080  → find PID → kill
```

### Scenario 5: Service won't start | সার্ভিস চালু হচ্ছে না
```bash
sudo sed -i 's/listen 80/listen 80 BROKEN/' /etc/nginx/sites-enabled/default
sudo systemctl restart nginx     # ❌ fails
# 🕵️ systemctl status nginx → journalctl -xeu nginx → sudo nginx -t
# Fix: sudo sed -i 's/ BROKEN//' /etc/nginx/sites-enabled/default && sudo systemctl restart nginx
```

---

## ✅ Exercises | অনুশীলন

1. Write down which command revealed each problem in the lab. | ল্যাবে কোন কমান্ডে কোন সমস্যা ধরা পড়ল লিখুন।
2. Find how many failed SSH login attempts your machine has had today. | আজ কতবার SSH লগইন ব্যর্থ হয়েছে বের করুন।
3. Create a logrotate config for `~/backups/backup.log` from Day 004. | Day 004-এর ব্যাকআপ লগের জন্য logrotate কনফিগ বানান।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. A server is slow. Walk me through your first 5 commands. | সার্ভার ধীর — আপনার প্রথম ৫টি কমান্ড কী?
2. What does a load average of 8 mean on a 4-core server? | ৪ কোরে লোড ৮ মানে কী?
3. What is the OOM killer? How do you know it ran? | OOM killer কী? কীভাবে বুঝবেন এটি চলেছে?
4. What does high `%wa` in `top` indicate? | `top`-এ উচ্চ `%wa` কী নির্দেশ করে?
5. A service fails to start. How do you investigate? | সার্ভিস চালু হচ্ছে না — কীভাবে তদন্ত করবেন?

## 📚 Resources | রিসোর্স

- [Linux Performance Analysis in 60s (Netflix)](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55)
- [Brendan Gregg: Linux Performance](https://www.brendangregg.com/linuxperf.html)

---

[⬅️ Day 008](day-008-disk-storage-lvm.md) | [🏠 Home](../README.md) | [Day 010 ➡️](day-010-project-health-monitor.md)
