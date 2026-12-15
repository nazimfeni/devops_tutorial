# Day 024: Python Automation Scripts | দিন ২৪: পাইথন অটোমেশন স্ক্রিপ্ট

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 023](day-023-python-basics.md) | [🏠 Home](../README.md) | [Day 025 ➡️](day-025-yaml-json-apis.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Call HTTP APIs with `requests` (timeouts, retries, auth) | `requests` দিয়ে API কল
- Use logging, environment variables and config files | লগিং, এনভায়রনমেন্ট ভেরিয়েবল ও কনফিগ
- Run tasks concurrently | একসাথে একাধিক কাজ চালানো
- Build a small Flask app (we'll containerize it later!) | ছোট Flask অ্যাপ বানানো (পরে কন্টেইনারাইজ করব!)

---

## 🌐 1. Calling APIs with requests | requests দিয়ে API কল

**English:** DevOps work is full of APIs: GitHub, Slack, cloud providers, Kubernetes, monitoring tools. The `requests` library makes HTTP easy. **Always set a timeout**, because without one a script can hang forever.

**বাংলা:** DevOps কাজ API-তে ভরা: GitHub, Slack, ক্লাউড, Kubernetes, মনিটরিং। `requests` লাইব্রেরি HTTP সহজ করে। **সবসময় timeout দিন** — নইলে স্ক্রিপ্ট চিরকাল আটকে থাকতে পারে।

```python
import requests

r = requests.get("https://api.github.com/repos/kubernetes/kubernetes", timeout=10)
r.raise_for_status()                  # raise error on 4xx/5xx | এরর হলে exception
data = r.json()                        # JSON → dict
print(data["stargazers_count"], "⭐")

# POST with JSON + auth header | JSON ও অথেনটিকেশনসহ POST
import os
headers = {"Authorization": f"Bearer {os.environ['API_TOKEN']}"}
r = requests.post("https://httpbin.org/post", json={"service": "web"}, headers=headers, timeout=10)
```

### Retries with backoff | ব্যাকঅফসহ পুনরায় চেষ্টা

```mermaid
flowchart LR
    A["Request"] --> B{"Success?"}
    B -- "✅" --> Done
    B -- "❌ 503 / timeout" --> W1["wait 1s"] --> A2["Retry 1"] --> B2{"OK?"}
    B2 -- "❌" --> W2["wait 2s"] --> A3["Retry 2"] --> B3{"OK?"}
    B3 -- "❌" --> W3["wait 4s"] --> Fail["Give up ❌"]
    B2 -- "✅" --> Done
    B3 -- "✅" --> Done
```

```python
import time, requests

def get_with_retry(url: str, attempts: int = 4) -> requests.Response:
    for i in range(attempts):
        try:
            r = requests.get(url, timeout=5)
            if r.status_code < 500:
                return r
        except requests.RequestException as e:
            print(f"attempt {i+1} failed: {e}")
        time.sleep(2 ** i)            # 1, 2, 4, 8 seconds | এক্সপোনেনশিয়াল ব্যাকঅফ
    raise RuntimeError(f"{url} failed after {attempts} attempts")
```

## 📝 2. Logging (not print) | লগিং (print নয়)

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)-7s %(message)s",
)
log = logging.getLogger("healthcheck")

log.debug("hidden unless level=DEBUG")
log.info("Checking 3 services")
log.warning("Disk at 85%")
log.error("Service nginx is down")
```

**English:** Logging gives you timestamps, levels and the ability to send output to files or systems like Loki (Month 6). Use `print` for user-facing output and `logging` for operational messages.
**বাংলা:** লগিং টাইমস্ট্যাম্প, লেভেল দেয় এবং ফাইল বা Loki-এর মতো সিস্টেমে পাঠানো যায় (মাস ৬)। ইউজারকে দেখানোর জন্য `print`, অপারেশনাল মেসেজের জন্য `logging`।

## 🔐 3. Config & Secrets from Environment | এনভায়রনমেন্ট থেকে কনফিগ ও সিক্রেট

**English:** Never hard-code passwords or tokens in code. Read them from **environment variables**. This is one of the **12-Factor App** rules (Day 028), and it works the same in Docker, Kubernetes and CI.
**বাংলা:** কোডে কখনো পাসওয়ার্ড বা টোকেন লিখবেন না। **এনভায়রনমেন্ট ভেরিয়েবল** থেকে পড়ুন — এটি **12-Factor App**-এর নিয়ম (Day 028), এবং Docker, Kubernetes ও CI-তে একইভাবে কাজ করে।

```python
import os

DB_HOST = os.getenv("DB_HOST", "localhost")         # with default | ডিফল্টসহ
DB_PASSWORD = os.environ["DB_PASSWORD"]             # required: KeyError if missing | বাধ্যতামূলক
DEBUG = os.getenv("DEBUG", "false").lower() == "true"
```

## ⚡ 4. Doing Things in Parallel | সমান্তরালে কাজ

```python
from concurrent.futures import ThreadPoolExecutor
import requests

URLS = ["https://github.com", "https://google.com", "https://example.com", "https://httpbin.org/status/503"]

def check(url):
    try:
        return url, requests.get(url, timeout=5).status_code
    except requests.RequestException as e:
        return url, f"ERROR {type(e).__name__}"

with ThreadPoolExecutor(max_workers=10) as pool:
    for url, status in pool.map(check, URLS):
        print(f"{status}  {url}")
```

**English:** 100 URLs at 1 second each take 100 seconds sequentially, but about 10 seconds with 10 threads.
**বাংলা:** ১০০টি URL ক্রমানুসারে ১০০ সেকেন্ড, ১০টি থ্রেডে ~১০ সেকেন্ড।

---

## 🛠️ Hands-on Lab 1: Uptime Checker with Slack-style Alerts | হাতে-কলমে ১: আপটাইম চেকার

`uptime_checker.py`
```python
#!/usr/bin/env python3
"""Check URLs concurrently and alert on failures. | URL চেক করে ব্যর্থ হলে অ্যালার্ট।"""
import argparse, logging, os, sys
from concurrent.futures import ThreadPoolExecutor
import requests

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("uptime")
WEBHOOK = os.getenv("WEBHOOK_URL")       # optional | ঐচ্ছিক

def check(url: str) -> tuple[str, bool, str]:
    try:
        r = requests.get(url, timeout=5)
        return url, r.ok, f"{r.status_code} in {r.elapsed.total_seconds():.2f}s"
    except requests.RequestException as e:
        return url, False, type(e).__name__

def alert(message: str) -> None:
    log.error(message)
    if WEBHOOK:
        requests.post(WEBHOOK, json={"text": message}, timeout=5)

def main() -> int:
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("file", help="file with one URL per line")
    args = p.parse_args()
    urls = [u.strip() for u in open(args.file) if u.strip() and not u.startswith("#")]

    with ThreadPoolExecutor(max_workers=20) as pool:
        results = list(pool.map(check, urls))

    down = [(u, info) for u, ok, info in results if not ok]
    for u, ok, info in results:
        log.info("%s %s (%s)", "✅" if ok else "❌", u, info)
    if down:
        alert("🚨 DOWN: " + ", ".join(f"{u} [{i}]" for u, i in down))
    return len(down)

if __name__ == "__main__":
    sys.exit(main())
```

```bash
cd ~/pyops && source .venv/bin/activate
printf "https://github.com\nhttps://example.com\nhttps://httpbin.org/status/500\n" > urls.txt
python uptime_checker.py urls.txt; echo "exit=$?"
WEBHOOK_URL=https://webhook.site/<your-id> python uptime_checker.py urls.txt
```

## 🛠️ Hands-on Lab 2: Your First Flask App | হাতে-কলমে ২: প্রথম Flask অ্যাপ

**English:** We'll build a tiny **Notes API**. We'll reuse it all month: we'll add a database (Day 026), Redis (Day 027) and Docker (Days 030–037).
**বাংলা:** আমরা একটি ছোট **Notes API** বানাব — পুরো মাস এটাই ব্যবহার করব: ডেটাবেস (Day 026), Redis (Day 027), Docker (Day 030–037) যোগ করব।

```bash
mkdir -p ~/notes-app && cd ~/notes-app
python3 -m venv .venv && source .venv/bin/activate
pip install flask gunicorn
pip freeze > requirements.txt
```

`app.py`
```python
import os, socket
from flask import Flask, jsonify, request

app = Flask(__name__)
NOTES: list[dict] = []          # in-memory for now | আপাতত মেমরিতে

@app.get("/health")
def health():
    return {"status": "ok", "host": socket.gethostname()}

@app.get("/api/notes")
def list_notes():
    return jsonify(NOTES)

@app.post("/api/notes")
def add_note():
    data = request.get_json(silent=True) or {}
    if not data.get("text"):
        return {"error": "text is required"}, 400
    note = {"id": len(NOTES) + 1, "text": data["text"]}
    NOTES.append(note)
    return note, 201

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=int(os.getenv("PORT", 8000)), debug=True)
```

```bash
python app.py &                                         # dev server | ডেভ সার্ভার
curl localhost:8000/health
curl -X POST localhost:8000/api/notes -H "Content-Type: application/json" -d '{"text":"Learn Docker"}'
curl localhost:8000/api/notes
kill %1

# Production server: Gunicorn with 4 workers | প্রোডাকশন সার্ভার
gunicorn -w 4 -b 127.0.0.1:8000 app:app
```

> 💡 Point your Day 022 Nginx `app.local` config at this Gunicorn and you have a real production setup: **Nginx → Gunicorn → Flask**.
> Day 022-এর Nginx কনফিগ এই Gunicorn-এ নির্দেশ করুন — এটাই বাস্তব প্রোডাকশন সেটআপ।

---

## ✅ Exercises | অনুশীলন

1. Write a script that lists your GitHub repos and their star counts using `https://api.github.com/users/<you>/repos`. | GitHub API দিয়ে রিপো ও স্টার দেখান।
2. Add retry with backoff to `uptime_checker.py`. | রিট্রাই যোগ করুন।
3. Add `DELETE /api/notes/<id>` to the Flask app. | নোট মুছে ফেলার এন্ডপয়েন্ট যোগ করুন।
4. Run `uptime_checker.py` every 5 minutes with a systemd timer (Day 007). | systemd টাইমার দিয়ে চালান।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Why should every HTTP call have a timeout? | প্রতিটি HTTP কলে কেন timeout?
2. What is exponential backoff and why use it? | এক্সপোনেনশিয়াল ব্যাকঅফ কী ও কেন?
3. How should an application get its secrets? | অ্যাপ কীভাবে সিক্রেট পাবে?
4. Why run Flask with Gunicorn instead of `app.run()` in production? | প্রোডাকশনে কেন Gunicorn?

## 📚 Resources | রিসোর্স

- [requests docs](https://requests.readthedocs.io/)
- [Flask Quickstart](https://flask.palletsprojects.com/quickstart/)
- [boto3 (AWS SDK for Python)](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html): used in Month 4

---

[⬅️ Day 023](day-023-python-basics.md) | [🏠 Home](../README.md) | [Day 025 ➡️](day-025-yaml-json-apis.md)
