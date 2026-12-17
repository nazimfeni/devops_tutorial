# Day 004: Bash Shell Scripting | দিন ০৪: ব্যাশ শেল স্ক্রিপ্টিং

> 🟢 **Level:** Beginner | **Time:** ~2-3 hours | **লেভেল:** শুরু | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 003](day-003-linux-permissions-processes.md) | [🏠 Home](../README.md) | [Day 005 ➡️](day-005-text-processing.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Write and run Bash scripts | Bash স্ক্রিপ্ট লেখা ও চালানো
- Use variables, conditions, loops and functions | ভেরিয়েবল, কন্ডিশন, লুপ ও ফাংশন ব্যবহার
- Automate a real DevOps task | একটি বাস্তব DevOps কাজ অটোমেট করা

---

## 📖 Why Scripting? | কেন স্ক্রিপ্টিং?

**English:** DevOps means **automation**. If you do something twice, script it. Bash scripts automate backups, deployments, health checks, log cleanup and server setup.

**বাংলা:** DevOps মানেই **অটোমেশন**। কোনো কাজ দুবার করলে সেটার স্ক্রিপ্ট লিখুন। Bash স্ক্রিপ্ট দিয়ে ব্যাকআপ, ডিপ্লয়মেন্ট, হেলথ চেক, লগ ক্লিনআপ ও সার্ভার সেটআপ অটোমেট করা যায়।

## 🧱 1. First Script | প্রথম স্ক্রিপ্ট

**Step 1: Create a folder for your scripts and go into it | ধাপ ১: স্ক্রিপ্টের জন্য একটি ফোল্ডার তৈরি করে তার ভেতরে যান**

```bash
mkdir -p ~/scripts      # Create folder "scripts" in your home directory | হোম ডিরেক্টরিতে "scripts" ফোল্ডার তৈরি
cd ~/scripts            # Go into the folder | ফোল্ডারের ভেতরে যান
pwd                     # Check where you are, e.g. /home/alice/scripts | আপনি কোথায় আছেন দেখুন
```

**Step 2: Create the file `hello.sh` and open it in an editor | ধাপ ২: `hello.sh` ফাইল তৈরি করে এডিটরে খুলুন**

```bash
nano hello.sh           # Creates the file (if missing) and opens it | ফাইল তৈরি করে খোলে
```

**Step 3: Type (or paste) these lines into the editor | ধাপ ৩: এডিটরে নিচের লাইনগুলো লিখুন (বা পেস্ট করুন)**

```bash
#!/bin/bash
# hello.sh: my first script | আমার প্রথম স্ক্রিপ্ট
echo "Hello, DevOps! Today is $(date +%A)"
```

**Step 4: Save and exit nano | ধাপ ৪: সেভ করে nano থেকে বের হন**

- Press `Ctrl + O`, then `Enter` to save | সেভ করতে `Ctrl + O`, তারপর `Enter`
- Press `Ctrl + X` to exit | বের হতে `Ctrl + X`

```bash
cat hello.sh            # Check the file content | ফাইলের কনটেন্ট দেখুন
```

> 💡 Don't want to use an editor? This one command creates the same file: | এডিটর ছাড়া এক কমান্ডেও একই ফাইল তৈরি করা যায়:
> ```bash
> cat > hello.sh << 'EOF'
> #!/bin/bash
> # hello.sh: my first script | আমার প্রথম স্ক্রিপ্ট
> echo "Hello, DevOps! Today is $(date +%A)"
> EOF
> ```

**Step 5: Make it executable and run it | ধাপ ৫: চালানোর অনুমতি দিয়ে রান করুন**

```bash
chmod +x hello.sh   # Make executable | চালানোর অনুমতি দিন
./hello.sh          # Run | চালান
```

Expected output (the day will be today's day) | প্রত্যাশিত আউটপুট (দিনটি আজকের দিন হবে):

```text
Hello, DevOps! Today is Thursday
```

> ⚠️ `Permission denied`? You skipped `chmod +x`. `No such file or directory`? Run `cd ~/scripts` first. The `./` means "in this folder", so it's required.
> `Permission denied` এলে `chmod +x` বাদ পড়েছে। `No such file or directory` এলে আগে `cd ~/scripts` চালান। `./` মানে "এই ফোল্ডারে", তাই এটি দিতেই হবে।

> 💡 **Why English output? | আউটপুট ইংরেজিতে কেন?** Many terminals (Windows Terminal, WSL, PuTTY, server consoles) can't join Bangla letters correctly, so text like আজ looks broken. Your script isn't wrong; it's the terminal's display. That's why we print English in scripts and keep Bangla in `#` comments. Real servers also print logs in English.
> অনেক টার্মিনাল বাংলা যুক্তাক্ষর ঠিকভাবে দেখাতে পারে না, তাই "আজ" ভাঙা দেখায়। স্ক্রিপ্টে ভুল নেই, সমস্যা টার্মিনালের ডিসপ্লেতে। তাই স্ক্রিপ্টের আউটপুট ইংরেজিতে রাখি, আর বাংলা রাখি `#` কমেন্টে।

> `#!/bin/bash` is the **shebang**. It tells Linux which interpreter to use. | এটি **shebang** — Linux-কে বলে কোন ইন্টারপ্রেটার ব্যবহার করবে।

## 📦 2. Variables & Input | ভেরিয়েবল ও ইনপুট

```bash
#!/bin/bash
NAME="Rahim"                # No spaces around = | = এর দুপাশে স্পেস নয়
TODAY=$(date +%F)           # Command substitution | কমান্ডের আউটপুট ভেরিয়েবলে
echo "Hi $NAME, today is $TODAY"

read -p "Enter your city: " CITY   # User input | ইউজার ইনপুট
echo "You live in $CITY"

echo "Script name: $0"      # Special variables | বিশেষ ভেরিয়েবল
echo "First arg: $1"
echo "All args: $@"
echo "Arg count: $#"
echo "Last exit code: $?"   # 0 = success, non-zero = error
```

## 🔀 3. Conditions | শর্ত

```mermaid
flowchart TD
    A[Start] --> B{"Disk usage > 80%?"}
    B -- Yes / হ্যাঁ --> C["⚠️ Send alert"]
    B -- No / না --> D["✅ All good"]
```

```bash
#!/bin/bash
USAGE=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$USAGE" -gt 80 ]; then
    echo "⚠️ Disk usage is ${USAGE}% — clean up!"
elif [ "$USAGE" -gt 60 ]; then
    echo "🟡 Disk usage is ${USAGE}% — watch it"
else
    echo "✅ Disk usage is ${USAGE}%"
fi
```

**How it works | কীভাবে কাজ করে:**

**Line 2** gets the disk usage of `/` as a plain number. It's a **pipeline** (`|`): each command passes its output to the next. | **লাইন ২** `/`-এর ডিস্ক ব্যবহার একটি সাধারণ সংখ্যা হিসেবে বের করে। এটি একটি **পাইপলাইন** (`|`): প্রতিটি কমান্ড তার আউটপুট পরের কমান্ডকে দেয়।

```text
df /                     →  Filesystem  1K-blocks  Used     Available  Use%  Mounted on
                            /dev/sda1   50000000   36000000 14000000   72%   /
awk 'NR==2 {print $5}'   →  72%     (row 2, column 5 | ২য় লাইন, ৫ম কলাম)
tr -d '%'                →  72      (delete the % sign | % চিহ্ন মুছে ফেলে)
USAGE=$( ... )           →  USAGE=72 (save the result in a variable | ফলাফল ভেরিয়েবলে রাখে)
```

| Part | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| `$( ... )` | Run the command inside and use its output | ভেতরের কমান্ড চালিয়ে তার আউটপুট ব্যবহার করে |
| `if [ "$USAGE" -gt 80 ]` | If usage is **greater than** 80 | যদি ব্যবহার ৮০-এর **বেশি** হয় |
| `elif [ ... -gt 60 ]` | Otherwise, if greater than 60 (so 61–80) | না হলে, যদি ৬০-এর বেশি হয় (অর্থাৎ ৬১–৮০) |
| `else` | Everything else (60 or less) | বাকি সব ক্ষেত্রে (৬০ বা কম) |
| `${USAGE}` | Insert the variable's value into the text | টেক্সটের মধ্যে ভেরিয়েবলের মান বসায় |
| `fi` | End of the `if` block (`if` spelled backwards) | `if` ব্লকের শেষ (`if` উল্টো করে লেখা) |

> ⚠️ Spaces matter: write `[ "$USAGE" -gt 80 ]`, not `["$USAGE" -gt 80]`. Bash needs a space after `[` and before `]`. Also, `-gt` works only on whole numbers, which is why we removed the `%` with `tr`.
> স্পেস গুরুত্বপূর্ণ: `[` এর পরে ও `]` এর আগে স্পেস দিতে হবে। আর `-gt` শুধু পূর্ণসংখ্যার সাথে কাজ করে, তাই `tr` দিয়ে `%` মুছে ফেলা হয়েছে।

| Test | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| `-eq -ne -gt -lt -ge -le` | Number compare | সংখ্যা তুলনা |
| `==  !=` | String compare | স্ট্রিং তুলনা |
| `-f file` | File exists | ফাইল আছে |
| `-d dir` | Directory exists | ডিরেক্টরি আছে |
| `-z "$var"` | String is empty | স্ট্রিং খালি |

## 🔁 4. Loops | লুপ

```bash
# for loop
for server in web1 web2 db1; do
    echo "Pinging $server..."
done

for i in {1..5}; do echo "Count $i"; done

# while loop: retry until a service is up | সার্ভিস চালু না হওয়া পর্যন্ত চেষ্টা
COUNT=0
while ! curl -s http://localhost > /dev/null; do
    COUNT=$((COUNT+1))
    echo "Waiting for app... attempt $COUNT"
    [ $COUNT -ge 10 ] && { echo "Giving up"; exit 1; }
    sleep 2
done
echo "App is up!"
```

## 🧩 5. Functions | ফাংশন

```bash
log() {
    echo "[$(date '+%F %T')] [$1] $2"
}

check_service() {
    if systemctl is-active --quiet "$1"; then
        log INFO "$1 is running"
    else
        log ERROR "$1 is DOWN"
        return 1
    fi
}

check_service nginx
check_service ssh
```

## 🛡️ 6. Safe Scripting Best Practices | নিরাপদ স্ক্রিপ্টিং

```bash
#!/bin/bash
set -euo pipefail
# -e : exit on error | ত্রুটি হলে থেমে যাও
# -u : error on undefined variable | অসংজ্ঞায়িত ভেরিয়েবলে ত্রুটি
# -o pipefail : fail if any command in a pipe fails | পাইপের যেকোনো অংশ ফেল করলে ফেল
```

**English:** Always quote variables (`"$VAR"`) and use `set -euo pipefail`. Check your scripts with **ShellCheck** (`sudo apt install shellcheck`).
**বাংলা:** সবসময় ভেরিয়েবল কোট করুন (`"$VAR"`) এবং `set -euo pipefail` ব্যবহার করুন। **ShellCheck** দিয়ে স্ক্রিপ্ট যাচাই করুন।

---

## 🛠️ Hands-on Lab: Automated Backup Script | হাতে-কলমে: স্বয়ংক্রিয় ব্যাকআপ স্ক্রিপ্ট

```mermaid
flowchart LR
    A["📁 Source folder"] --> B["🗜️ tar.gz archive<br/>with timestamp"] --> C["💾 /backup"]
    C --> D["🧹 Delete backups<br/>older than 7 days"]
```

Create `backup.sh` | `backup.sh` তৈরি করুন:

```bash
#!/bin/bash
set -euo pipefail

SOURCE="${1:-$HOME/devops-lab}"      # Default if no arg | আর্গুমেন্ট না দিলে ডিফল্ট
DEST="$HOME/backups"
KEEP_DAYS=7
STAMP=$(date +%Y%m%d_%H%M%S)
FILE="$DEST/backup_$STAMP.tar.gz"

log() { echo "[$(date '+%F %T')] $*"; }

[ -d "$SOURCE" ] || { log "ERROR: $SOURCE not found"; exit 1; }
mkdir -p "$DEST"

log "Backing up $SOURCE → $FILE"
tar -czf "$FILE" -C "$(dirname "$SOURCE")" "$(basename "$SOURCE")"

log "Removing backups older than $KEEP_DAYS days"
find "$DEST" -name "backup_*.tar.gz" -mtime +$KEEP_DAYS -delete

log "Done ✅ Size: $(du -h "$FILE" | cut -f1)"
```

**Schedule it with cron | cron দিয়ে শিডিউল করুন:**

```bash
crontab -e
# Run every day at 2:00 AM | প্রতিদিন রাত ২টায় চালাও
0 2 * * * /home/youruser/backup.sh >> /home/youruser/backup.log 2>&1
```

```text
┌───── minute (0-59)       মিনিট
│ ┌─── hour (0-23)         ঘণ্টা
│ │ ┌─ day of month (1-31) মাসের দিন
│ │ │ ┌ month (1-12)        মাস
│ │ │ │ ┌ day of week (0-6) সপ্তাহের দিন
* * * * *  command
```

> 📖 **Deep dive | বিস্তারিত:** [Cron & Crontab guide](../topics/linux/cron-crontab.md): schedules, logging and why jobs fail. | সময়সূচি, লগিং ও জব কেন ফেইল করে।

---

## ✅ Exercises | অনুশীলন

1. Write `health.sh` that checks if a list of URLs returns HTTP 200. | URL তালিকা HTTP 200 দিচ্ছে কিনা চেক করার স্ক্রিপ্ট লিখুন।
2. Write a script that creates 5 users from a file `users.txt`. | `users.txt` থেকে ৫ জন ইউজার তৈরির স্ক্রিপ্ট লিখুন।
3. Write a script that prints the top 5 IPs in an Nginx access log. | Nginx লগে শীর্ষ ৫ IP দেখানোর স্ক্রিপ্ট লিখুন।

<details>
<summary>✔️ Solution for #1 | সমাধান #১</summary>

```bash
#!/bin/bash
URLS=("https://google.com" "https://github.com" "https://example.com/404")
for url in "${URLS[@]}"; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "$url")
  if [ "$code" -eq 200 ]; then echo "✅ $url"; else echo "❌ $url ($code)"; fi
done
```

#3: `awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -5`
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What does `set -e` do? | `set -e` কী করে?
2. What is `$?`? | `$?` কী?
3. Difference between `$@` and `$*`? | `$@` ও `$*` এর পার্থক্য?
4. How do you schedule a script to run every 15 minutes? | প্রতি ১৫ মিনিটে স্ক্রিপ্ট চালাতে কী করবেন? *(`*/15 * * * *`)*

## 📚 Resources | রিসোর্স

- [ShellCheck](https://www.shellcheck.net/)
- [crontab.guru](https://crontab.guru/)
- [Bash Guide for Beginners](https://tldp.org/LDP/Bash-Beginners-Guide/html/)

---

[⬅️ Day 003](day-003-linux-permissions-processes.md) | [🏠 Home](../README.md) | [Day 005 ➡️](day-005-text-processing.md)
