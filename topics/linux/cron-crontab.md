# Cron & Crontab: Schedule Tasks in Linux | ক্রন ও ক্রনট্যাব: লিনাক্সে কাজ শিডিউল করা

> 🟢 **Level:** Beginner | **Time:** ~1 hour | **লেভেল:** শুরু | **সময়:** ~১ ঘণ্টা

[📚 Back to Topics](../README.md) | [🏠 Home](../../README.md)

**Related lessons | সম্পর্কিত পাঠ:** [Day 004: Bash Shell Scripting](../../month-01-foundations/day-004-shell-scripting.md) · [Day 007: systemd timers](../../month-01-foundations/day-007-packages-systemd.md)

---

## 🎯 What You'll Learn | যা শিখবেন

- What cron is and why DevOps engineers use it | ক্রন কী এবং DevOps-এ কেন ব্যবহার হয়
- How to read and write the 5 time fields | ৫টি সময়ের ঘর পড়া ও লেখা
- How to create, list and remove cron jobs | ক্রন জব তৈরি, দেখা ও মুছে ফেলা
- How to log output and debug a job that doesn't run | আউটপুট লগ করা ও না চলা জব ডিবাগ করা

---

## 🕰️ 1. What is cron? | ক্রন কী?

**English:** **cron** is a Linux service that runs commands **automatically on a schedule**: every minute, every night at 2 AM, every Monday, and so on. You write your schedule in a file called a **crontab** ("cron table"). The cron service checks it every minute and runs whatever is due.

**বাংলা:** **cron** হলো লিনাক্সের একটি সার্ভিস, যা নির্দিষ্ট **সময়সূচি অনুযায়ী স্বয়ংক্রিয়ভাবে** কমান্ড চালায়: প্রতি মিনিটে, প্রতি রাত ২টায়, প্রতি সোমবার ইত্যাদি। সময়সূচিটি লেখা হয় **crontab** ("cron table") নামের একটি ফাইলে। cron সার্ভিস প্রতি মিনিটে ফাইলটি দেখে এবং যে কাজের সময় হয়েছে তা চালায়।

| Common DevOps use | উদাহরণ (বাংলা) |
|-------------------|----------------|
| Nightly database or file backups | রাতে ডাটাবেস/ফাইল ব্যাকআপ |
| Delete old logs every week | প্রতি সপ্তাহে পুরোনো লগ মুছে ফেলা |
| Health check every 5 minutes | প্রতি ৫ মিনিটে হেলথ চেক |
| Renew SSL certificates | SSL সার্টিফিকেট রিনিউ করা |

> 💡 **Words to know | যে শব্দগুলো জানা দরকার:**
> - **cron** = the service (background program) that runs jobs | জব চালানোর সার্ভিস
> - **crontab** = the file with your schedule, and also the command to edit it | সময়সূচির ফাইল, আবার এডিট করার কমান্ডও
> - **cron job** = one line in the crontab: a schedule + a command | ক্রনট্যাবের একটি লাইন: সময় + কমান্ড

---

## ✅ 2. Check that cron is running | ক্রন চলছে কিনা দেখুন

```bash
systemctl status cron        # Ubuntu/Debian
systemctl status crond       # RHEL/CentOS/Amazon Linux
```

Look for `active (running)`. If cron isn't installed or not running: | `active (running)` দেখুন। ইনস্টল না থাকলে বা বন্ধ থাকলে:

```bash
sudo apt update && sudo apt install -y cron    # Install | ইনস্টল
sudo systemctl enable --now cron               # Start now + on every boot | এখন ও প্রতি বুটে চালু
```

> WSL tip: if `systemctl` doesn't work, run `sudo service cron start` instead.
> WSL-এ `systemctl` না চললে `sudo service cron start` চালান।

---

## ⏰ 3. The schedule: 5 time fields | সময়সূচি: ৫টি ঘর

Every cron job is **one line**: 5 time fields, then the command. | প্রতিটি ক্রন জব **একটি লাইন**: ৫টি সময়ের ঘর, তারপর কমান্ড।

```text
┌───────────── minute        মিনিট          (0-59)
│ ┌─────────── hour          ঘণ্টা           (0-23, 0 = midnight | মধ্যরাত)
│ │ ┌───────── day of month  মাসের দিন       (1-31)
│ │ │ ┌─────── month         মাস            (1-12)
│ │ │ │ ┌───── day of week   সপ্তাহের দিন    (0-6, 0 = Sunday | রবিবার)
│ │ │ │ │
* * * * *  command-to-run
```

**Special characters | বিশেষ চিহ্ন:**

| Symbol | Meaning (EN) | অর্থ (বাংলা) | Example | Means |
|--------|--------------|--------------|---------|-------|
| `*` | Every value | প্রতিটি মান | `*` in hour | every hour |
| `,` | A list | তালিকা | `1,15` in day | on the 1st and 15th |
| `-` | A range | পরিসর | `1-5` in weekday | Monday to Friday |
| `/` | Every N steps | প্রতি N ধাপে | `*/10` in minute | every 10 minutes |

**Examples, read from left to right | উদাহরণ, বাম থেকে ডানে পড়ুন:**

| Schedule | Runs (EN) | কখন চলে (বাংলা) |
|----------|-----------|-----------------|
| `* * * * *` | Every minute | প্রতি মিনিটে |
| `*/5 * * * *` | Every 5 minutes | প্রতি ৫ মিনিটে |
| `0 * * * *` | Every hour, at minute 0 | প্রতি ঘণ্টার শুরুতে |
| `0 2 * * *` | Every day at 2:00 AM | প্রতিদিন রাত ২:০০টায় |
| `30 18 * * 1-5` | 6:30 PM, Monday to Friday | সোম–শুক্র সন্ধ্যা ৬:৩০-এ |
| `0 9 * * 0` | Every Sunday at 9:00 AM | প্রতি রবিবার সকাল ৯টায় |
| `0 0 1 * *` | Midnight on the 1st of every month | প্রতি মাসের ১ তারিখ মধ্যরাতে |
| `0 3 * * 6` | Every Saturday at 3:00 AM | প্রতি শনিবার রাত ৩টায় |

**Shortcuts | শর্টকাট:**

| Shortcut | Same as | Meaning (EN) | অর্থ (বাংলা) |
|----------|---------|--------------|--------------|
| `@reboot` | (none) | Once, when the server boots | সার্ভার চালু হলে একবার |
| `@hourly` | `0 * * * *` | Every hour | প্রতি ঘণ্টায় |
| `@daily` | `0 0 * * *` | Every day at midnight | প্রতিদিন মধ্যরাতে |
| `@weekly` | `0 0 * * 0` | Every Sunday at midnight | প্রতি রবিবার মধ্যরাতে |
| `@monthly` | `0 0 1 * *` | 1st of every month | প্রতি মাসের ১ তারিখে |

> 💡 Not sure about a schedule? Paste it into [crontab.guru](https://crontab.guru/), which explains it in plain English.
> সময়সূচি নিয়ে নিশ্চিত না হলে [crontab.guru](https://crontab.guru/)-তে পেস্ট করুন, সহজ ভাষায় বুঝিয়ে দেবে।

---

## 🛠️ 4. Your first cron job, step by step | প্রথম ক্রন জব, ধাপে ধাপে

We'll make a job that writes the time into a file **every minute**, so you can see it working quickly.
আমরা এমন একটি জব বানাব যা **প্রতি মিনিটে** একটি ফাইলে সময় লিখবে, যাতে দ্রুত কাজ করতে দেখা যায়।

**Step 1: Create a script | ধাপ ১: একটি স্ক্রিপ্ট তৈরি করুন**

```bash
mkdir -p ~/scripts && cd ~/scripts
cat > ~/scripts/heartbeat.sh << 'EOF'
#!/bin/bash
# heartbeat.sh: write the current time to a log file | বর্তমান সময় লগ ফাইলে লেখে
echo "Cron is working: $(date)" >> "$HOME/heartbeat.log"
EOF
chmod +x ~/scripts/heartbeat.sh
~/scripts/heartbeat.sh && cat ~/heartbeat.log   # Test it by hand first | আগে নিজে চালিয়ে দেখুন
```

**Step 2: Open your crontab | ধাপ ২: ক্রনট্যাব খুলুন**

```bash
crontab -e
```

The first time, it asks you to choose an editor. Type `1` for **nano** (the easiest) and press `Enter`.
প্রথমবার এডিটর বাছাই করতে বলবে। **nano**-র জন্য `1` লিখে `Enter` চাপুন (সবচেয়ে সহজ)।

**Step 3: Add this line at the bottom | ধাপ ৩: একদম নিচে এই লাইনটি যোগ করুন**

```bash
* * * * * /home/YOUR_USER/scripts/heartbeat.sh
```

Replace `YOUR_USER` with your username (run `whoami` to see it). Then save: `Ctrl + O`, `Enter`, `Ctrl + X`.
`YOUR_USER`-এর জায়গায় আপনার ইউজারনেম দিন (`whoami` চালিয়ে দেখুন)। তারপর সেভ করুন: `Ctrl + O`, `Enter`, `Ctrl + X`।

You should see: | এই মেসেজ দেখা উচিত:

```text
crontab: installing new crontab
```

**Step 4: Check it | ধাপ ৪: যাচাই করুন**

```bash
crontab -l               # List your cron jobs | আপনার ক্রন জবগুলো দেখুন
sleep 120                # Wait 2 minutes | ২ মিনিট অপেক্ষা করুন
cat ~/heartbeat.log      # New lines should appear every minute | প্রতি মিনিটে নতুন লাইন আসবে
```

```text
Cron is working: Thu Dec 17 10:00:05 UTC 2026
Cron is working: Thu Dec 17 10:01:01 UTC 2026
Cron is working: Thu Dec 17 10:02:01 UTC 2026
```

**Step 5: Remove the test job | ধাপ ৫: টেস্ট জবটি মুছে ফেলুন**

Run `crontab -e` again, delete the line, and save. Otherwise it keeps running every minute forever.
আবার `crontab -e` চালিয়ে লাইনটি মুছে সেভ করুন। না হলে এটি প্রতি মিনিটে চলতেই থাকবে।

---

## 📋 5. crontab commands | crontab কমান্ড

| Command | What it does (EN) | কী করে (বাংলা) |
|---------|-------------------|----------------|
| `crontab -e` | Edit your cron jobs | আপনার ক্রন জব এডিট |
| `crontab -l` | List your cron jobs | আপনার ক্রন জব দেখা |
| `crontab -r` | ⚠️ **Delete ALL** your cron jobs, without asking! | ⚠️ কিছু না জিজ্ঞেস করেই **সব** ক্রন জব মুছে ফেলে! |
| `sudo crontab -e` | Edit **root's** cron jobs | **root**-এর ক্রন জব এডিট |
| `sudo crontab -u alice -l` | List another user's jobs | অন্য ইউজারের জব দেখা |

> ⚠️ `-r` and `-e` are next to each other on the keyboard. Back up first: `crontab -l > ~/crontab-backup.txt`. Restore with `crontab ~/crontab-backup.txt`.
> কিবোর্ডে `-r` ও `-e` পাশাপাশি। আগে ব্যাকআপ রাখুন: `crontab -l > ~/crontab-backup.txt`। ফেরত আনতে: `crontab ~/crontab-backup.txt`।

**Each user has their own crontab | প্রত্যেক ইউজারের নিজস্ব ক্রনট্যাব:** a job runs as the user who owns the crontab, with that user's permissions. A job in `alice`'s crontab can't write to files only root can write. (See [Day 003: Users & Groups](../../month-01-foundations/day-003-linux-permissions-processes.md).)
জব চলে ক্রনট্যাবের মালিক ইউজার হিসেবে, তার পারমিশন নিয়ে। `alice`-এর জব root-এর ফাইলে লিখতে পারবে না।

**System-wide cron files | সিস্টেমের ক্রন ফাইল:** besides personal crontabs, Linux has these (you'll see them on servers):

| Location | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|----------|--------------|-----------------|
| `/etc/crontab`, `/etc/cron.d/` | System jobs. These have an **extra user field** before the command: `0 2 * * * root /opt/backup.sh` | সিস্টেম জব। কমান্ডের আগে **বাড়তি একটি ইউজার ঘর** থাকে |
| `/etc/cron.daily/`, `cron.hourly/`, `cron.weekly/`, `cron.monthly/` | Drop an executable script here and it runs on that schedule | এখানে স্ক্রিপ্ট রাখলেই ওই সময়সূচিতে চলে |

---

## 📝 6. Save the output (logging) | আউটপুট সংরক্ষণ (লগিং)

**English:** cron runs in the background, so there is no screen to show output or errors. If you don't save them, you'll never know whether the job failed. Redirect both into a log file:

**বাংলা:** cron ব্যাকগ্রাউন্ডে চলে, তাই আউটপুট বা এরর দেখানোর কোনো স্ক্রিন নেই। সংরক্ষণ না করলে জব ফেইল করলেও জানতে পারবেন না। দুটোই লগ ফাইলে পাঠান:

```bash
0 2 * * * /home/alice/scripts/backup.sh >> /home/alice/backup.log 2>&1
```

| Part | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| `>> file` | Append normal output to the file | সাধারণ আউটপুট ফাইলের শেষে যোগ করে |
| `2>&1` | Send errors (stream 2) to the same place as output (stream 1) | এরর (২) আউটপুটের (১) একই জায়গায় পাঠায় |
| `> /dev/null 2>&1` | Throw everything away (only for jobs you trust) | সব আউটপুট ফেলে দেয় (শুধু বিশ্বস্ত জবের জন্য) |

---

## ⚠️ 7. Common mistakes: "My cron job doesn't run!" | সাধারণ ভুল: "ক্রন জব চলছে না!"

| Problem | Why (EN) | কেন (বাংলা) | Fix |
|---------|----------|-------------|-----|
| Works by hand, fails in cron | cron has a very small `PATH`, so it can't find commands like `docker`, `aws` or `node` | cron-এর `PATH` খুব ছোট, তাই অনেক কমান্ড খুঁজে পায় না | Use **full paths** (`which docker` → `/usr/bin/docker`), or add `PATH=/usr/local/bin:/usr/bin:/bin` at the top of the crontab |
| Relative path like `./backup.sh` | cron starts in your home dir, not your script's folder | cron হোম ডিরেক্টরি থেকে শুরু করে | Always use absolute paths: `/home/alice/scripts/backup.sh` |
| `~` or `$HOME` not working in some places | Shell shortcuts aren't always expanded | শর্টকাট সবসময় কাজ করে না | Write the full path `/home/alice/...` |
| `Permission denied` | Script isn't executable | স্ক্রিপ্টে execute পারমিশন নেই | `chmod +x script.sh` |
| `%` in the command breaks it | cron treats `%` as a newline | cron `%`-কে নতুন লাইন হিসেবে ধরে | Escape it: `date +\%F` |
| Runs at the "wrong" time | The server uses UTC, not your local time (Bangladesh = UTC+6) | সার্ভার সাধারণত UTC-তে চলে, বাংলাদেশ সময় UTC+6 | Check with `timedatectl`. 2 AM in Dhaka = `0 20 * * *` in UTC (previous day) |
| Last line ignored | The crontab must end with a newline | ক্রনট্যাবের শেষে একটি খালি লাইন লাগে | Press `Enter` after the last line |

**How to debug | কীভাবে ডিবাগ করবেন:**

```bash
grep CRON /var/log/syslog | tail      # Ubuntu: did cron start the job? | cron কি জবটি চালিয়েছে?
sudo journalctl -u cron --since "1 hour ago"   # Same, using systemd logs
cat /home/alice/backup.log            # Your job's own output/errors | জবের নিজের আউটপুট/এরর
```

---

## 🧪 8. Real DevOps example: nightly backup | বাস্তব উদাহরণ: রাতের ব্যাকআপ

Using the `backup.sh` script from [Day 004](../../month-01-foundations/day-004-shell-scripting.md):
[Day 004](../../month-01-foundations/day-004-shell-scripting.md)-এর `backup.sh` স্ক্রিপ্ট ব্যবহার করে:

```bash
crontab -e
```

```bash
# Use a full PATH so commands are found | কমান্ড খুঁজে পেতে পূর্ণ PATH
PATH=/usr/local/bin:/usr/bin:/bin

# Backup every night at 2:00 AM | প্রতি রাত ২টায় ব্যাকআপ
0 2 * * * /home/alice/scripts/backup.sh >> /home/alice/logs/backup.log 2>&1

# Disk check every 15 minutes | প্রতি ১৫ মিনিটে ডিস্ক চেক
*/15 * * * * /home/alice/scripts/disk_check.sh >> /home/alice/logs/disk.log 2>&1

# Delete logs older than 30 days, every Sunday 3:00 AM | প্রতি রবিবার ৩০ দিনের পুরোনো লগ মুছে ফেলা
0 3 * * 0 find /home/alice/logs -name "*.log" -mtime +30 -delete
```

> 💡 Lines starting with `#` are comments. Use them to explain each job, because you'll forget why you added it. Make sure `/home/alice/logs` exists first: `mkdir -p ~/logs`.
> `#` দিয়ে শুরু লাইনগুলো কমেন্ট। প্রতিটি জব ব্যাখ্যা করতে লিখুন। আগে লগ ফোল্ডার তৈরি করুন: `mkdir -p ~/logs`।

---

## 🆚 9. cron vs systemd timers | cron বনাম systemd টাইমার

| | cron | systemd timer |
|---|------|---------------|
| Setup (EN) | One line, very simple | Two files (`.service` + `.timer`) |
| সেটআপ (বাংলা) | এক লাইন, খুব সহজ | দুটি ফাইল |
| Logs | You must redirect them yourself | Automatic in `journalctl` |
| Missed runs (server was off) | Skipped | Can catch up with `Persistent=true` |
| Best for | Simple jobs, quick setups | Production services needing logs and dependencies |

Learn systemd timers in [Day 007](../../month-01-foundations/day-007-packages-systemd.md). In Kubernetes, the same idea is a **CronJob** ([Day 091](../../month-05-kubernetes-gitops/day-091-statefulsets-daemonsets-jobs.md)), which uses the same 5-field schedule.
systemd টাইমার শিখুন Day 007-এ। Kubernetes-এ একই ধারণা হলো **CronJob**, যা একই ৫-ঘরের সময়সূচি ব্যবহার করে।

---

## ✅ Exercises | অনুশীলন

1. Write the schedule for "every day at 11:30 PM". | "প্রতিদিন রাত ১১:৩০-এ" এর সময়সূচি লিখুন।
2. Write the schedule for "every 30 minutes, Monday to Friday only". | "সোম–শুক্র, প্রতি ৩০ মিনিটে" লিখুন।
3. Add a job that saves `df -h` output to `~/logs/disk-report.log` every hour, with errors logged too. | প্রতি ঘণ্টায় `df -h` আউটপুট লগ ফাইলে সেভ করার জব যোগ করুন।
4. Back up your crontab to a file, then list it to check. | ক্রনট্যাবের ব্যাকআপ নিয়ে যাচাই করুন।

<details>
<summary>✔️ Solutions | সমাধান</summary>

```bash
# 1
30 23 * * * command

# 2
*/30 * * * 1-5 command

# 3 (in crontab -e)
0 * * * * /usr/bin/df -h >> /home/alice/logs/disk-report.log 2>&1

# 4
crontab -l > ~/crontab-backup.txt
cat ~/crontab-backup.txt
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What do the 5 fields in `*/10 9-17 * * 1-5` mean? | এই সময়সূচির ৫টি ঘরের অর্থ কী?
2. A script works when you run it by hand but fails in cron. What do you check? | হাতে চললেও cron-এ ফেইল করে, কী কী চেক করবেন?
3. What does `2>&1` do, and why is it important in cron? | `2>&1` কী করে, cron-এ কেন গুরুত্বপূর্ণ?
4. What is the difference between `crontab -e` and `/etc/crontab`? | `crontab -e` ও `/etc/crontab`-এর পার্থক্য কী?
5. When would you choose a systemd timer over cron? | কখন cron-এর বদলে systemd টাইমার বেছে নেবেন?

## 📚 Resources | রিসোর্স

- [crontab.guru](https://crontab.guru/): check any schedule in plain English
- `man 5 crontab`: the official crontab format manual

---

[📚 Back to Topics](../README.md) | [🏠 Home](../../README.md)
