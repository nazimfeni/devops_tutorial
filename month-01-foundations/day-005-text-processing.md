# Day 005: Text Processing — grep, sed, awk | দিন ০৫: টেক্সট প্রসেসিং — grep, sed, awk

> 🟢 **Level:** Beginner | **Time:** ~2 hours | **লেভেল:** শুরু | **সময়:** ~২ ঘণ্টা

[⬅️ Day 004](day-004-shell-scripting.md) | [🏠 Home](../README.md) | [Day 006 ➡️](day-006-advanced-bash.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Search text with `grep` and regular expressions | `grep` ও রেগুলার এক্সপ্রেশন দিয়ে খোঁজা
- Edit text in place with `sed` | `sed` দিয়ে টেক্সট পরিবর্তন
- Extract columns and build reports with `awk` | `awk` দিয়ে কলাম বের করা ও রিপোর্ট তৈরি
- Use `cut`, `sort`, `uniq`, `tr`, `xargs` | অন্যান্য সহায়ক টুল

---

## 📖 Why Text Processing? | কেন টেক্সট প্রসেসিং?

**English:** Logs, config files, CSV exports and command output are all just text. A DevOps engineer often has to answer questions like "Which IP caused the most 500 errors in the last hour?" in seconds, during an incident. `grep`, `sed` and `awk` make this possible without writing a full program.

**বাংলা:** লগ, কনফিগ ফাইল, CSV এবং কমান্ডের আউটপুট — সবই টেক্সট। ইনসিডেন্টের সময় একজন DevOps ইঞ্জিনিয়ারকে কয়েক সেকেন্ডে উত্তর দিতে হয়: "গত এক ঘণ্টায় কোন IP থেকে সবচেয়ে বেশি 500 error এসেছে?" `grep`, `sed` ও `awk` দিয়ে পুরো প্রোগ্রাম না লিখেই এটা সম্ভব।

```mermaid
flowchart LR
    L["📄 Raw log"] --> G["grep<br/>🔍 FILTER lines<br/>লাইন বাছাই"]
    G --> S["sed<br/>✏️ TRANSFORM text<br/>টেক্সট পরিবর্তন"]
    S --> A["awk<br/>📊 EXTRACT & CALCULATE<br/>কলাম ও হিসাব"]
    A --> R["📈 Report"]
```

---

## 🛠️ Setup: Create a Sample Log | একটি নমুনা লগ তৈরি করুন

```bash
mkdir -p ~/textlab && cd ~/textlab
cat > access.log <<'EOF'
192.168.1.10 - - [14/Dec/2026:10:00:01] "GET /index.html HTTP/1.1" 200 512
192.168.1.11 - - [14/Dec/2026:10:00:02] "GET /api/users HTTP/1.1" 500 128
10.0.0.5 - - [14/Dec/2026:10:00:03] "POST /api/login HTTP/1.1" 401 64
192.168.1.10 - - [14/Dec/2026:10:00:04] "GET /about.html HTTP/1.1" 200 1024
10.0.0.5 - - [14/Dec/2026:10:00:05] "POST /api/login HTTP/1.1" 401 64
172.16.0.2 - - [14/Dec/2026:10:00:06] "GET /api/orders HTTP/1.1" 500 256
192.168.1.11 - - [14/Dec/2026:10:00:07] "GET /index.html HTTP/1.1" 200 512
10.0.0.5 - - [14/Dec/2026:10:00:08] "POST /api/login HTTP/1.1" 200 64
EOF
```

## 🔍 1. grep: Find Lines | লাইন খোঁজা

```bash
grep "500" access.log              # Lines containing 500 | 500 আছে এমন লাইন
grep -c "500" access.log           # Count matches | কতগুলো মিলেছে
grep -v "200" access.log           # Invert: lines WITHOUT 200 | 200 নেই এমন লাইন
grep -i "get" access.log           # Case-insensitive | বড়/ছোট হাতের অক্ষর উপেক্ষা
grep -n "login" access.log         # Show line numbers | লাইন নম্বরসহ
grep -E "401|500" access.log       # Extended regex: OR | একাধিক প্যাটার্ন
grep -o "[0-9]\+\.[0-9]\+\.[0-9]\+\.[0-9]\+" access.log   # Only the matched part (IPs)
grep -A2 -B1 "500" access.log      # 2 lines after, 1 before (context) | আশেপাশের লাইন
```

### Regex Cheat Sheet | রেগুলার এক্সপ্রেশন চিটশিট

| Pattern | Meaning (EN) | অর্থ (বাংলা) |
|---------|--------------|--------------|
| `^abc` | Line starts with abc | abc দিয়ে লাইন শুরু |
| `abc$` | Line ends with abc | abc দিয়ে লাইন শেষ |
| `.` | Any single character | যেকোনো একটি অক্ষর |
| `*` | 0 or more of previous | আগেরটি ০ বা বেশি বার |
| `+` | 1 or more (with `-E`) | ১ বা বেশি বার |
| `[0-9]` | Any digit | যেকোনো সংখ্যা |
| `[^a]` | Anything except a | a ছাড়া যেকোনো |
| `\b` | Word boundary | শব্দের সীমানা |

## ✏️ 2. sed: Stream Editor | স্ট্রিম এডিটর

**English:** `sed` edits text line by line. It is most often used for **find-and-replace** in config files, which makes it common in automation scripts.
**বাংলা:** `sed` লাইন ধরে ধরে টেক্সট পরিবর্তন করে। কনফিগ ফাইলে **খুঁজে-প্রতিস্থাপন** করতে এটি সবচেয়ে বেশি ব্যবহৃত হয় — অটোমেশন স্ক্রিপ্টে খুবই কমন।

```bash
sed 's/GET/FETCH/' access.log             # Replace first match per line | প্রথমটি বদলাও
sed 's/10.0.0.5/BLOCKED/g' access.log     # Replace all (g = global) | সবগুলো বদলাও
sed -n '2,4p' access.log                  # Print lines 2 to 4 | ২-৪ নম্বর লাইন
sed '/200/d' access.log                   # Delete lines with 200 | 200 আছে এমন লাইন মুছো
sed -i.bak 's/HTTP\/1.1/HTTP\/2/g' access.log   # Edit file in-place, keep .bak backup
```

**Real DevOps use | বাস্তব ব্যবহার:** change a config value in a script.

```bash
echo "port=8080" > app.conf
sed -i 's/^port=.*/port=9090/' app.conf
cat app.conf    # port=9090
```

## 📊 3. awk: Column Processor | কলাম প্রসেসর

**English:** `awk` splits every line into fields: `$1`, `$2` and so on (`$0` = whole line, `NF` = number of fields, `NR` = line number). It can filter, calculate and print reports.
**বাংলা:** `awk` প্রতিটি লাইনকে ফিল্ডে ভাগ করে: `$1`, `$2`... (`$0` = পুরো লাইন, `NF` = ফিল্ড সংখ্যা, `NR` = লাইন নম্বর)। এটি ফিল্টার, হিসাব ও রিপোর্ট তৈরি করতে পারে।

```text
192.168.1.11 - - [14/Dec/2026:10:00:02] "GET /api/users HTTP/1.1" 500 128
    $1      $2 $3          $4             $5     $6       $7     $8  $9
```

```bash
awk '{print $1}' access.log                       # IP column | IP কলাম
awk '{print $1, $9}' access.log                   # IP and status | IP ও স্ট্যাটাস
awk '$9 == 500 {print $1, $7}' access.log         # Filter: only 500 errors
awk '{sum += $10} END {print "Total bytes:", sum}' access.log   # Sum a column | যোগফল
awk -F: '{print $1}' /etc/passwd                  # Custom separator ":" | ভিন্ন সেপারেটর
awk '{count[$9]++} END {for (c in count) print c, count[c]}' access.log  # Group by status
```

## 🧰 4. Other Helpers | অন্যান্য সহায়ক

```bash
cut -d' ' -f1 access.log              # Cut field 1 by space | ফিল্ড কাটা
sort file.txt                         # Sort | সাজানো
sort -rn                              # Reverse numeric sort | বড় থেকে ছোট
uniq -c                               # Count duplicates (needs sorted input) | ডুপ্লিকেট গণনা
tr 'a-z' 'A-Z'                        # Translate characters | অক্ষর পরিবর্তন
xargs                                 # Build commands from input | ইনপুট থেকে কমান্ড
find . -name "*.bak" | xargs rm -f    # Delete all .bak files
```

## 🏆 5. The Famous One-Liner | বিখ্যাত ওয়ান-লাইনার

**Top IPs by request count | সবচেয়ে বেশি রিকোয়েস্ট পাঠানো IP:**

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
```

```mermaid
flowchart LR
    A["awk print $1<br/>extract IPs"] --> B["sort<br/>group same IPs"] --> C["uniq -c<br/>count"] --> D["sort -rn<br/>biggest first"] --> E["head -5<br/>top 5"]
```

---

## 🛠️ Hands-on Lab: Log Analyzer Script | হাতে-কলমে: লগ অ্যানালাইজার

Create `analyze.sh` | `analyze.sh` তৈরি করুন:

```bash
#!/bin/bash
set -euo pipefail
LOG="${1:-access.log}"

echo "===== Log Report: $LOG ====="
echo "Total requests : $(wc -l < "$LOG")"
echo "Unique IPs     : $(awk '{print $1}' "$LOG" | sort -u | wc -l)"
echo
echo "--- Requests by status code | স্ট্যাটাস কোড অনুযায়ী ---"
awk '{print $9}' "$LOG" | sort | uniq -c | sort -rn
echo
echo "--- Top 3 IPs ---"
awk '{print $1}' "$LOG" | sort | uniq -c | sort -rn | head -3
echo
echo "--- Failed logins (401) | ব্যর্থ লগইন ---"
awk '$9 == 401 {print $1}' "$LOG" | sort | uniq -c
echo
echo "--- Server errors (5xx) ---"
grep -E '" 5[0-9]{2} ' "$LOG" || echo "None 🎉"
```

```bash
chmod +x analyze.sh && ./analyze.sh access.log
```

---

## ✅ Exercises | অনুশীলন

1. Print only the URLs (field 7) that returned 500. | যেসব URL 500 দিয়েছে শুধু সেগুলো দেখান।
2. Replace every IP starting with `192.168.` with `INTERNAL`. | `192.168.` দিয়ে শুরু IP গুলো `INTERNAL` দিয়ে বদলান।
3. Calculate the average response size (field 10). | গড় রেসপন্স সাইজ বের করুন।
4. List all usernames in `/etc/passwd` whose shell is `/bin/bash`. | যেসব ইউজারের শেল `/bin/bash` তাদের নাম দেখান।

<details>
<summary>✔️ Solutions | সমাধান</summary>

```bash
awk '$9 == 500 {print $7}' access.log
sed -E 's/192\.168\.[0-9]+\.[0-9]+/INTERNAL/g' access.log
awk '{s+=$10} END {print s/NR}' access.log
awk -F: '$7 == "/bin/bash" {print $1}' /etc/passwd
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How would you find the top 10 IP addresses in an Nginx access log? | Nginx লগে শীর্ষ ১০ IP কীভাবে খুঁজবেন?
2. What does `sed -i` do, and why is it risky? | `sed -i` কী করে এবং কেন ঝুঁকিপূর্ণ?
3. Why must input be sorted before `uniq`? | `uniq` এর আগে কেন sort করতে হয়? *(uniq only removes **adjacent** duplicates | uniq শুধু পাশাপাশি ডুপ্লিকেট সরায়)*
4. What is the difference between `grep -E` and `grep`? | `grep -E` ও `grep` এর পার্থক্য?

## 📚 Resources | রিসোর্স

- [regex101.com](https://regex101.com/): test regular expressions
- [The AWK Programming Language (free)](https://awk.dev/)
- [GNU sed manual](https://www.gnu.org/software/sed/manual/sed.html)

---

[⬅️ Day 004](day-004-shell-scripting.md) | [🏠 Home](../README.md) | [Day 006 ➡️](day-006-advanced-bash.md)
