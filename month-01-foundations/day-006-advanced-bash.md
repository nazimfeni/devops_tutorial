# Day 006: Advanced Bash Scripting | দিন ০৬: অ্যাডভান্সড ব্যাশ স্ক্রিপ্টিং

> 🟢 **Level:** Beginner → Intermediate | **Time:** ~2-3 hours | **লেভেল:** শুরু → মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 005](day-005-text-processing.md) | [🏠 Home](../README.md) | [Day 007 ➡️](day-007-packages-systemd.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Use arrays and associative arrays | অ্যারে ও অ্যাসোসিয়েটিভ অ্যারে ব্যবহার
- Parse command-line options with `getopts` | `getopts` দিয়ে কমান্ড-লাইন অপশন পার্স
- Handle errors and cleanup with `trap` | `trap` দিয়ে এরর ও ক্লিনআপ হ্যান্ডেল
- Use `case`, here-docs, exit codes and logging | `case`, here-doc, exit code ও লগিং

---

## 📖 Why Go Further? | কেন আরও গভীরে?

**English:** Day 004 scripts worked, but production scripts must be **robust**. They should accept options, validate input, log clearly, clean up temporary files even when they fail, and return correct exit codes so CI/CD tools know whether they succeeded.

**বাংলা:** Day 004-এর স্ক্রিপ্টগুলো কাজ করেছে, কিন্তু প্রোডাকশন স্ক্রিপ্টকে **মজবুত** হতে হয়। সেগুলো অপশন নেবে, ইনপুট যাচাই করবে, পরিষ্কার লগ দেবে, ফেল করলেও অস্থায়ী ফাইল মুছবে এবং সঠিক exit code দেবে — যাতে CI/CD টুল বুঝতে পারে কাজ সফল হয়েছে কিনা।

## 📚 1. Arrays | অ্যারে

```bash
SERVERS=("web1" "web2" "db1")          # Indexed array | ইনডেক্সড অ্যারে
echo "${SERVERS[0]}"                   # web1
echo "${SERVERS[@]}"                   # All items | সব আইটেম
echo "${#SERVERS[@]}"                  # Length = 3 | দৈর্ঘ্য
SERVERS+=("cache1")                    # Append | যোগ করা

for s in "${SERVERS[@]}"; do echo "→ $s"; done

declare -A PORTS                       # Associative array (map) | কী-ভ্যালু ম্যাপ
PORTS[nginx]=80
PORTS[ssh]=22
PORTS[postgres]=5432
for svc in "${!PORTS[@]}"; do
    echo "$svc runs on port ${PORTS[$svc]}"
done
```

## 🔀 2. case Statement | case স্টেটমেন্ট

```bash
ACTION="${1:-help}"
case "$ACTION" in
    start)   echo "Starting app..." ;;
    stop)    echo "Stopping app..." ;;
    restart) echo "Restarting..." ;;
    status|st) echo "Checking status..." ;;
    *)       echo "Usage: $0 {start|stop|restart|status}"; exit 1 ;;
esac
```

## 🎛️ 3. Command-Line Options with getopts | getopts দিয়ে অপশন

```bash
#!/bin/bash
usage() { echo "Usage: $0 -e <env> [-v] [-n <count>]"; exit 1; }

VERBOSE=false
COUNT=1
while getopts ":e:n:vh" opt; do
    case $opt in
        e) ENV="$OPTARG" ;;
        n) COUNT="$OPTARG" ;;
        v) VERBOSE=true ;;
        h) usage ;;
        \?) echo "Invalid option: -$OPTARG"; usage ;;
        :)  echo "Option -$OPTARG needs a value"; usage ;;
    esac
done

[ -z "${ENV:-}" ] && usage
echo "Deploying to $ENV x$COUNT (verbose=$VERBOSE)"
```

```bash
./deploy.sh -e staging -n 3 -v
```

## 🧹 4. trap: Cleanup on Exit | trap: বের হওয়ার সময় ক্লিনআপ

```mermaid
sequenceDiagram
    participant S as Script
    participant T as trap cleanup
    S->>S: Create temp file /tmp/xyz
    S->>S: Do work...
    S--xS: ❌ Error / Ctrl+C
    S->>T: EXIT signal fires
    T->>T: rm /tmp/xyz 🧹
```

```bash
#!/bin/bash
set -euo pipefail

TMP=$(mktemp)
cleanup() {
    echo "Cleaning up $TMP"
    rm -f "$TMP"
}
trap cleanup EXIT                 # Always runs on exit | সবসময় বের হওয়ার সময় চলবে
trap 'echo "Error on line $LINENO"' ERR   # Show failing line | কোন লাইনে এরর

echo "data" > "$TMP"
false                             # Simulate failure | ফেল সিমুলেট
echo "never reached"
```

**English:** `trap ... EXIT` makes sure cleanup runs whether the script succeeds, fails or is interrupted.
**বাংলা:** `trap ... EXIT` নিশ্চিত করে যে স্ক্রিপ্ট সফল হোক, ফেল করুক বা বন্ধ করা হোক — ক্লিনআপ চলবেই।

## 🚦 5. Exit Codes | এক্সিট কোড

| Code | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| `0` | Success | সফল |
| `1` | General error | সাধারণ ত্রুটি |
| `2` | Misuse / bad arguments | ভুল ব্যবহার |
| `126` | Not executable | চালানোর অনুমতি নেই |
| `127` | Command not found | কমান্ড পাওয়া যায়নি |
| `130` | Stopped by Ctrl+C | Ctrl+C দিয়ে বন্ধ |

```bash
mkdir /root/test 2>/dev/null || echo "Failed with code $?"
command -v docker >/dev/null || { echo "docker not installed"; exit 127; }
```

## 📝 6. Here-docs & Colored Logging | হিয়ার-ডক ও রঙিন লগ

```bash
# Generate a config file from a template | টেমপ্লেট থেকে কনফিগ তৈরি
APP_PORT=8080
cat > app.env <<EOF
APP_NAME=myapp
APP_PORT=$APP_PORT
CREATED=$(date +%F)
EOF

# Colored log functions | রঙিন লগ ফাংশন
RED='\033[0;31m'; GREEN='\033[0;32m'; YELLOW='\033[1;33m'; NC='\033[0m'
info()  { echo -e "${GREEN}[INFO]${NC}  $*"; }
warn()  { echo -e "${YELLOW}[WARN]${NC}  $*"; }
error() { echo -e "${RED}[ERROR]${NC} $*" >&2; }
```

## 🔣 7. String Manipulation | স্ট্রিং ম্যানিপুলেশন

```bash
FILE="backup_2026-12-14.tar.gz"
echo "${FILE%.tar.gz}"        # backup_2026-12-14 (remove suffix) | শেষাংশ বাদ
echo "${FILE#backup_}"        # 2026-12-14.tar.gz (remove prefix) | শুরুর অংশ বাদ
echo "${FILE/backup/bkp}"     # bkp_2026-12-14.tar.gz (replace) | প্রতিস্থাপন
echo "${#FILE}"               # Length | দৈর্ঘ্য
echo "${FILE^^}"              # UPPERCASE | বড় হাতের অক্ষর
NAME="${NAME:-default}"       # Default value | ডিফল্ট মান
```

---

## 🛠️ Hands-on Lab: Service Manager Script | হাতে-কলমে: সার্ভিস ম্যানেজার স্ক্রিপ্ট

Create `svc.sh`. It is a reusable tool that checks multiple services and can restart failed ones.
`svc.sh` তৈরি করুন — একাধিক সার্ভিস চেক করে এবং বন্ধগুলো রিস্টার্ট করতে পারে।

```bash
#!/bin/bash
set -euo pipefail

GREEN='\033[0;32m'; RED='\033[0;31m'; NC='\033[0m'
SERVICES=("ssh" "cron")
FIX=false

usage() {
    cat <<EOF
Usage: $0 [-s svc1,svc2] [-f] [-h]
  -s  Comma-separated services (default: ${SERVICES[*]})
  -f  Restart services that are down
  -h  Show help
EOF
    exit 1
}

while getopts ":s:fh" opt; do
    case $opt in
        s) IFS=',' read -ra SERVICES <<< "$OPTARG" ;;
        f) FIX=true ;;
        *) usage ;;
    esac
done

FAILED=0
for svc in "${SERVICES[@]}"; do
    if systemctl is-active --quiet "$svc"; then
        echo -e "${GREEN}✔${NC} $svc is running"
    else
        echo -e "${RED}✘${NC} $svc is DOWN"
        FAILED=$((FAILED+1))
        if $FIX; then
            echo "  → restarting $svc"
            sudo systemctl restart "$svc" && echo "  → $svc restarted"
        fi
    fi
done

echo "Summary: $FAILED service(s) down"
exit $FAILED     # Non-zero = some failed (useful for CI/monitoring)
```

```bash
chmod +x svc.sh
./svc.sh -h
./svc.sh -s ssh,cron,nginx
./svc.sh -s nginx -f
```

---

## ✅ Exercises | অনুশীলন

1. Add a `-l <logfile>` option to `svc.sh` that also writes output to a log file (*hint: `tee -a`*). | `svc.sh`-এ লগ ফাইলে লেখার অপশন যোগ করুন।
2. Write `rename.sh` that renames all `*.txt` files in a folder to `*.md`. | সব `.txt` ফাইলকে `.md`-তে রিনেম করার স্ক্রিপ্ট লিখুন।
3. Write a script with a `trap` that prints "Interrupted!" when you press Ctrl+C. | Ctrl+C চাপলে "Interrupted!" দেখাবে এমন স্ক্রিপ্ট লিখুন।

<details>
<summary>✔️ Solutions | সমাধান</summary>

```bash
# 2
for f in *.txt; do mv -- "$f" "${f%.txt}.md"; done

# 3
trap 'echo "Interrupted!"; exit 130' INT
while true; do sleep 1; done
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you make sure temporary files are deleted even if a script fails? | স্ক্রিপ্ট ফেল করলেও কীভাবে টেম্প ফাইল মুছবেন?
2. What is the difference between `$(command)` and backticks? | `$(command)` ও ব্যাকটিকের পার্থক্য?
3. Why should scripts return non-zero exit codes on failure? | ফেল করলে কেন non-zero exit code দেওয়া উচিত?
4. How do you parse flags like `-e prod -v` in Bash? | Bash-এ ফ্ল্যাগ কীভাবে পার্স করবেন?

## 📚 Resources | রিসোর্স

- [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)

---

[⬅️ Day 005](day-005-text-processing.md) | [🏠 Home](../README.md) | [Day 007 ➡️](day-007-packages-systemd.md)
