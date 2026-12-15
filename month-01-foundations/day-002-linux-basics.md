# Day 002: Linux Basics & File System | দিন ০২: লিনাক্স বেসিক ও ফাইল সিস্টেম

> 🟢 **Level:** Beginner | **Time:** ~2 hours | **লেভেল:** শুরু | **সময়:** ~২ ঘণ্টা

[⬅️ Day 001](day-001-what-is-devops.md) | [🏠 Home](../README.md) | [Day 003 ➡️](day-003-linux-permissions-processes.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand why Linux matters for DevOps | DevOps-এ Linux কেন গুরুত্বপূর্ণ তা বোঝা
- Navigate the Linux file system | Linux ফাইল সিস্টেমে চলাফেরা করা
- Create, view, copy, move and delete files | ফাইল তৈরি, দেখা, কপি, মুভ ও ডিলিট করা

---

## 📖 1. Why Linux? | কেন Linux?

**English:** Over 90% of cloud servers run Linux. Docker containers, Kubernetes nodes and most CI runners are Linux. As a DevOps engineer you will live in the Linux terminal every day.

**বাংলা:** ক্লাউডের ৯০%-এর বেশি সার্ভার Linux-এ চলে। Docker কন্টেইনার, Kubernetes নোড এবং বেশিরভাগ CI রানার Linux। একজন DevOps ইঞ্জিনিয়ার হিসেবে প্রতিদিন আপনাকে Linux টার্মিনালে কাজ করতে হবে।

## 🏗️ 2. Linux Architecture | Linux আর্কিটেকচার

```mermaid
flowchart TB
    U["👤 User / ব্যবহারকারী"] --> S["🐚 Shell (bash, zsh)"]
    S --> K["🧠 Kernel / কার্নেল"]
    K --> H["💻 Hardware (CPU, RAM, Disk)"]
```

**English:** You type commands in the **shell**. The shell asks the **kernel** to do work, and the kernel controls the **hardware**.
**বাংলা:** আপনি **শেল**-এ কমান্ড লেখেন। শেল **কার্নেল**-কে কাজ করতে বলে, আর কার্নেল **হার্ডওয়্যার** নিয়ন্ত্রণ করে।

## 📂 3. File System Hierarchy | ফাইল সিস্টেম কাঠামো

**English:** Everything in Linux starts from the root `/`. There are no drive letters like `C:`.
**বাংলা:** Linux-এ সবকিছু রুট `/` থেকে শুরু হয়। Windows-এর মতো `C:` ড্রাইভ নেই।

```mermaid
flowchart TB
    R["/ (root)"] --> bin["/bin<br/>basic commands"]
    R --> etc["/etc<br/>config files"]
    R --> home["/home<br/>user folders"]
    R --> var["/var<br/>logs, data"]
    R --> tmp["/tmp<br/>temp files"]
    R --> usr["/usr<br/>programs"]
    R --> opt["/opt<br/>3rd-party apps"]
    R --> rootdir["/root<br/>root user home"]
    home --> alice["/home/alice"]
    var --> log["/var/log"]
```

| Directory | English | বাংলা |
|-----------|---------|-------|
| `/etc` | Configuration files | কনফিগারেশন ফাইল |
| `/var/log` | Log files (very important for debugging!) | লগ ফাইল (ডিবাগিং-এর জন্য খুব গুরুত্বপূর্ণ!) |
| `/home` | Users' personal folders | ইউজারদের ব্যক্তিগত ফোল্ডার |
| `/tmp` | Temporary files, cleared on reboot | অস্থায়ী ফাইল, রিবুটে মুছে যায় |
| `/usr/bin` | Installed programs | ইনস্টল করা প্রোগ্রাম |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Lab 1: Navigation | চলাফেরা

```bash
pwd                 # Print current directory | বর্তমান ডিরেক্টরি দেখায়
ls                  # List files | ফাইল তালিকা
ls -la              # List all (hidden too) with details | লুকানো সহ বিস্তারিত তালিকা
cd /etc             # Go to /etc | /etc এ যান
cd ~                # Go to home | হোম ডিরেক্টরিতে যান
cd ..               # Go up one level | এক ধাপ উপরে যান
cd -                # Go to previous directory | আগের ডিরেক্টরিতে ফিরে যান
```

> 💡 **Absolute vs Relative path | পরম বনাম আপেক্ষিক পাথ:**
> `/home/alice/docs` is **absolute** (starts at `/`). `docs/notes` is **relative** (starts from where you are).
> `/` দিয়ে শুরু হলে **absolute**, বর্তমান অবস্থান থেকে হলে **relative**।

### Lab 2: Files & Directories | ফাইল ও ডিরেক্টরি

```bash
mkdir devops-lab                 # Create directory | ডিরেক্টরি তৈরি
mkdir -p project/src/app         # Create nested dirs | নেস্টেড ডিরেক্টরি
cd devops-lab
touch app.log                    # Create empty file | খালি ফাইল তৈরি
echo "Hello DevOps" > hello.txt  # Write to file (overwrite) | ফাইলে লেখা
echo "Line 2" >> hello.txt       # Append to file | ফাইলে যোগ করা
cat hello.txt                    # Show file | ফাইল দেখান
cp hello.txt backup.txt          # Copy | কপি
mv backup.txt old.txt            # Move/Rename | মুভ/নাম পরিবর্তন
rm old.txt                       # Delete file | ফাইল ডিলিট
rm -r ../project                 # Delete directory | ডিরেক্টরি ডিলিট
tree ~                           # Show tree view | ট্রি আকারে দেখান
```

> ⚠️ **Warning | সতর্কতা:** `rm -rf /` destroys the whole system. Linux has no Recycle Bin! Always double-check `rm -rf`.
> `rm -rf` ব্যবহারের আগে সবসময় দুবার চেক করুন — Linux-এ রিসাইকেল বিন নেই!

### Lab 3: Viewing & Searching | দেখা ও খোঁজা

```bash
less /etc/passwd                 # Scroll a big file (q to quit) | বড় ফাইল স্ক্রল করে দেখা
head -n 5 /etc/passwd            # First 5 lines | প্রথম ৫ লাইন
tail -n 5 /etc/passwd            # Last 5 lines | শেষ ৫ লাইন
tail -f /var/log/syslog          # Follow live logs (Ctrl+C to stop) | লাইভ লগ দেখা
grep "root" /etc/passwd          # Search text | টেক্সট খোঁজা
grep -rn "error" /var/log 2>/dev/null   # Recursive search with line numbers
find / -name "*.conf" 2>/dev/null       # Find files by name | নাম দিয়ে ফাইল খোঁজা
wc -l /etc/passwd                # Count lines | লাইন গণনা
```

### Lab 4: Pipes & Redirection | পাইপ ও রিডাইরেকশন

**English:** The pipe `|` sends the output of one command into another. This is the superpower of Linux.
**বাংলা:** পাইপ `|` একটি কমান্ডের আউটপুট আরেকটি কমান্ডে পাঠায় — এটাই Linux-এর আসল শক্তি।

```mermaid
flowchart LR
    A["cat access.log"] -- "|" --> B["grep 404"] -- "|" --> C["wc -l"] --> D["📊 Count of 404 errors"]
```

```bash
cat /etc/passwd | grep bash | wc -l      # How many users use bash?
ls -l /etc | sort -k5 -n | tail -5       # 5 largest files in /etc
history | grep apt                       # Find previous apt commands
command > out.txt 2> err.txt             # stdout to one file, stderr to another
```

### Lab 5: Text editor (vim basics) | টেক্সট এডিটর

```text
vim notes.txt     → open file | ফাইল খুলুন
i                 → insert mode | লেখা শুরু
Esc               → back to normal mode | নরমাল মোডে ফিরুন
:wq               → save & quit | সেভ করে বের হন
:q!               → quit without saving | সেভ না করে বের হন
```

> Prefer something easier? Use `nano notes.txt` (Ctrl+O save, Ctrl+X exit).
> সহজ কিছু চাইলে `nano` ব্যবহার করুন।

---

## ✅ Exercises | অনুশীলন

1. Create this structure with one command: `~/shop/{frontend,backend,db}/logs`. *(Hint: `mkdir -p` + brace expansion)*
   একটি কমান্ডে উপরের ফোল্ডার কাঠামো তৈরি করুন।
2. Count how many `.conf` files exist under `/etc`. | `/etc`-এ কতগুলো `.conf` ফাইল আছে গণনা করুন।
3. Show the 3 most recently modified files in `/var/log`. | `/var/log`-এ সর্বশেষ পরিবর্তিত ৩টি ফাইল দেখান।

<details>
<summary>✔️ Solutions | সমাধান</summary>

```bash
mkdir -p ~/shop/{frontend,backend,db}/logs
find /etc -name "*.conf" 2>/dev/null | wc -l
ls -lt /var/log | head -4
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is the difference between `>` and `>>`? | `>` ও `>>` এর পার্থক্য কী?
2. Where are logs stored in Linux? | Linux-এ লগ কোথায় থাকে?
3. What is the difference between the kernel and the shell? | কার্নেল ও শেলের পার্থক্য কী?
4. How do you follow a log file in real time? | রিয়েল-টাইমে লগ কীভাবে দেখবেন?

## 📚 Resources | রিসোর্স

- [Linux Journey](https://linuxjourney.com/)
- [OverTheWire Bandit (game)](https://overthewire.org/wargames/bandit/)
- [explainshell.com](https://explainshell.com/): paste any command to see what it does

---

[⬅️ Day 001](day-001-what-is-devops.md) | [🏠 Home](../README.md) | [Day 003 ➡️](day-003-linux-permissions-processes.md)
