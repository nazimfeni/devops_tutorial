# Day 023: Python for DevOps — Basics | দিন ২৩: DevOps-এর জন্য পাইথন — বেসিক

> 🟢 **Level:** Beginner → Intermediate | **Time:** ~3 hours | **লেভেল:** শুরু → মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 022](day-022-nginx-reverse-proxy-https.md) | [🏠 Home](../README.md) | [Day 024 ➡️](day-024-python-automation.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Know when to use Python instead of Bash | কখন Bash-এর বদলে Python
- Set up virtual environments and pip | ভার্চুয়াল এনভায়রনমেন্ট ও pip সেটআপ
- Learn core syntax: types, lists, dicts, loops, functions | মূল সিনট্যাক্স
- Handle files, errors and command-line arguments | ফাইল, এরর ও কমান্ড-লাইন আর্গুমেন্ট

---

## 🐍 1. Why Python for DevOps? | DevOps-এ কেন পাইথন?

**English:** Bash is great for gluing commands together. When logic gets complex (parsing JSON, calling APIs, data structures, error handling, tests), **Python** is cleaner and safer. Ansible, many AWS tools (boto3, AWS CLI), SaltStack and countless internal tools are written in Python.

**বাংলা:** কমান্ড জোড়া লাগাতে Bash দারুণ। কিন্তু লজিক জটিল হলে (JSON পার্স, API কল, ডেটা স্ট্রাকচার, এরর হ্যান্ডলিং, টেস্ট) **Python** পরিষ্কার ও নিরাপদ। Ansible, AWS টুল (boto3, AWS CLI) এবং অসংখ্য ইন্টারনাল টুল Python-এ লেখা।

| Use Bash when… | Use Python when… |
|----------------|------------------|
| < ~50 lines, mostly running commands | Complex logic, > ~100 lines |
| Simple file/text plumbing | JSON/YAML/APIs, data structures |
| Startup scripts, Dockerfile `RUN` | Need tests, reusable modules, cross-platform |
| বাংলা: ছোট, কমান্ড-নির্ভর কাজ | বাংলা: জটিল লজিক, API, টেস্ট দরকার |

## 📦 2. Setup: Virtual Environments | ভার্চুয়াল এনভায়রনমেন্ট

**English:** Never `sudo pip install` into the system Python. Each project gets its own isolated **virtual environment** with its own packages listed in `requirements.txt`.
**বাংলা:** কখনো সিস্টেম Python-এ `sudo pip install` করবেন না। প্রতিটি প্রজেক্টের নিজস্ব আলাদা **ভার্চুয়াল এনভায়রনমেন্ট** থাকবে, প্যাকেজের তালিকা `requirements.txt`-এ।

```mermaid
flowchart LR
    SYS["🐍 System Python<br/>(don't touch!)"]
    SYS --> V1["📦 project-a/.venv<br/>requests==2.32"]
    SYS --> V2["📦 project-b/.venv<br/>requests==2.28"]
```

```bash
sudo apt install -y python3 python3-venv python3-pip
mkdir ~/pyops && cd ~/pyops
python3 -m venv .venv
source .venv/bin/activate          # prompt shows (.venv) | প্রম্পটে (.venv) দেখাবে
pip install requests pyyaml
pip freeze > requirements.txt      # lock versions | ভার্সন লক
deactivate
# Later / on another machine | পরে / অন্য মেশিনে:
pip install -r requirements.txt
```

## 🧱 3. Core Syntax in 15 Minutes | ১৫ মিনিটে মূল সিনট্যাক্স

```python
# Variables & types | ভেরিয়েবল ও টাইপ
name = "web-01"            # str
cpu = 4                    # int
load = 0.75                # float
healthy = True             # bool
print(f"{name} has {cpu} CPUs, load={load:.0%}")   # f-string → web-01 has 4 CPUs, load=75%

# List | লিস্ট
servers = ["web-01", "web-02", "db-01"]
servers.append("cache-01")
print(servers[0], len(servers))
web = [s for s in servers if s.startswith("web")]   # list comprehension | ফিল্টার

# Dict (key → value), just like JSON | ডিকশনারি — JSON-এর মতো
server = {"name": "web-01", "ip": "10.0.1.5", "ports": [80, 443]}
print(server["ip"], server.get("region", "unknown"))
server["env"] = "prod"
for key, value in server.items():
    print(key, "=", value)

# Conditions & loops | শর্ত ও লুপ
for s in servers:
    if "db" in s:
        print(f"🗄️ {s} is a database")
    elif s.startswith("web"):
        print(f"🌐 {s} is a web server")
    else:
        print(f"❓ {s}")

# Functions | ফাংশন
def disk_status(percent: int, threshold: int = 80) -> str:
    """Return a status string for disk usage. | ডিস্কের অবস্থা ফেরত দেয়"""
    return "CRITICAL" if percent >= threshold else "OK"

print(disk_status(91))          # CRITICAL
print(disk_status(50, 40))      # CRITICAL
```

## 📄 4. Files & Errors | ফাইল ও এরর

```python
from pathlib import Path

# Write & read files | ফাইল লেখা ও পড়া
Path("servers.txt").write_text("web-01\nweb-02\ndb-01\n")

with open("servers.txt") as f:        # 'with' closes file automatically | স্বয়ংক্রিয়ভাবে বন্ধ
    for line in f:
        print(line.strip())

# Handle errors | এরর সামলানো
try:
    config = Path("/etc/myapp.conf").read_text()
except FileNotFoundError:
    print("⚠️ Config missing, using defaults")
    config = ""
except PermissionError as e:
    print(f"❌ No permission: {e}")
    raise SystemExit(1)              # exit code 1 for CI | CI-এর জন্য exit code
```

## 🖥️ 5. Running Shell Commands | শেল কমান্ড চালানো

```python
import subprocess

result = subprocess.run(["df", "-h", "/"], capture_output=True, text=True, check=True)
print(result.stdout)

# ⚠️ Avoid shell=True with user input (command injection risk!)
# ইউজার ইনপুটসহ shell=True এড়িয়ে চলুন (কমান্ড ইনজেকশন ঝুঁকি!)
```

## 🎛️ 6. Command-Line Arguments with argparse | argparse দিয়ে আর্গুমেন্ট

```python
import argparse

parser = argparse.ArgumentParser(description="Check disk usage | ডিস্ক চেক")
parser.add_argument("--path", default="/", help="Mount point to check")
parser.add_argument("--threshold", type=int, default=80)
parser.add_argument("-v", "--verbose", action="store_true")
args = parser.parse_args()
print(args.path, args.threshold, args.verbose)
```

**English:** `argparse` gives you `--help` for free, plus type checking and default values. It is much better than `getopts` in Bash.
**বাংলা:** `argparse` স্বয়ংক্রিয়ভাবে `--help`, টাইপ চেক ও ডিফল্ট মান দেয় — Bash-এর `getopts`-এর চেয়ে অনেক ভালো।

---

## 🛠️ Hands-on Lab: Rewrite the Disk Checker in Python | হাতে-কলমে: পাইথনে ডিস্ক চেকার

`diskcheck.py`
```python
#!/usr/bin/env python3
"""Check disk usage for mount points. | মাউন্ট পয়েন্টের ডিস্ক ব্যবহার চেক।"""
import argparse
import shutil
import sys


def usage_percent(path: str) -> int:
    total, used, _free = shutil.disk_usage(path)
    return round(used / total * 100)


def main() -> int:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("paths", nargs="*", default=["/"], help="mount points")
    parser.add_argument("-t", "--threshold", type=int, default=80)
    args = parser.parse_args()

    problems = 0
    for path in args.paths:
        try:
            pct = usage_percent(path)
        except FileNotFoundError:
            print(f"❓ {path}: not found")
            problems += 1
            continue
        icon = "🔴" if pct >= args.threshold else "🟢"
        print(f"{icon} {path:<15} {pct:>3}%")
        if pct >= args.threshold:
            problems += 1
    return problems           # exit code = number of problems | সমস্যার সংখ্যা


if __name__ == "__main__":
    sys.exit(main())
```

```bash
chmod +x diskcheck.py
./diskcheck.py --help
./diskcheck.py / /home /nope -t 50
echo "exit code: $?"
```

---

## ✅ Exercises | অনুশীলন

1. Given `servers = [{"name": "web-01", "cpu": 85}, {"name": "db-01", "cpu": 30}]`, print only the servers with cpu > 80. | cpu > 80 এমন সার্ভার দেখান।
2. Read `/etc/passwd` and print usernames with UID ≥ 1000. | UID ≥ 1000 ইউজারদের নাম দেখান।
3. Add `--json` to `diskcheck.py` to output JSON (`import json; print(json.dumps(...))`). | JSON আউটপুট যোগ করুন।
4. Write `count_status.py` that counts HTTP status codes in the Day 005 `access.log` using a dict. | dict দিয়ে স্ট্যাটাস কোড গণনা করুন।

<details>
<summary>✔️ Solutions | সমাধান</summary>

```python
# 1
print([s["name"] for s in servers if s["cpu"] > 80])

# 2
for line in open("/etc/passwd"):
    parts = line.split(":")
    if int(parts[2]) >= 1000:
        print(parts[0])

# 4
from collections import Counter
codes = Counter(line.split()[8] for line in open("access.log"))
for code, n in codes.most_common():
    print(code, n)
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Why use a virtual environment? | ভার্চুয়াল এনভায়রনমেন্ট কেন?
2. When would you choose Python over Bash? | কখন Bash-এর বদলে Python?
3. What does `if __name__ == "__main__":` do? | এটি কী করে?
4. Why is `subprocess.run(..., shell=True)` risky? | `shell=True` কেন ঝুঁকিপূর্ণ?
5. List vs dict vs tuple? | লিস্ট, ডিক্ট ও টাপলের পার্থক্য?

## 📚 Resources | রিসোর্স

- [Official Python Tutorial](https://docs.python.org/3/tutorial/)
- [Automate the Boring Stuff with Python (free)](https://automatetheboringstuff.com/)
- [Real Python](https://realpython.com/)

---

[⬅️ Day 022](day-022-nginx-reverse-proxy-https.md) | [🏠 Home](../README.md) | [Day 024 ➡️](day-024-python-automation.md)
