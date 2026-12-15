# Day 027: Caching & Message Queues (Redis, RabbitMQ) | দিন ২৭: ক্যাশিং ও মেসেজ কিউ

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 026](day-026-databases.md) | [🏠 Home](../README.md) | [Day 028 ➡️](day-028-app-architecture.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand why and where to cache | কেন ও কোথায় ক্যাশ করবেন
- Use Redis: data types, TTL, eviction | Redis: ডেটা টাইপ, TTL, ইভিকশন
- Implement the cache-aside pattern in the Notes app | Notes অ্যাপে cache-aside প্যাটার্ন
- Understand message queues and async processing | মেসেজ কিউ ও অ্যাসিঙ্ক প্রসেসিং

---

## ⚡ 1. Why Cache? | কেন ক্যাশ?

**English:** Reading from RAM (Redis) takes about **0.1–1 ms**. A database query can take **5–500 ms**. Caching frequently read data makes apps faster and protects the database from overload. Caches exist at many layers:

**বাংলা:** RAM (Redis) থেকে পড়তে ~**০.১–১ ms**, ডেটাবেস কোয়েরিতে **৫–৫০০ ms**। বারবার পড়া ডেটা ক্যাশ করলে অ্যাপ দ্রুত হয় এবং ডেটাবেস অতিরিক্ত চাপ থেকে বাঁচে। ক্যাশ অনেক স্তরে থাকে:

```mermaid
flowchart LR
    U["👤 Browser cache"] --> CDN["🌍 CDN cache"] --> N["🟩 Nginx cache"] --> A["🐍 App"] --> R[("⚡ Redis<br/>app cache")]
    A --> DB[("🐘 PostgreSQL")]
```

## 🔁 2. Cache-Aside Pattern | Cache-Aside প্যাটার্ন

```mermaid
sequenceDiagram
    participant A as 🐍 App
    participant R as ⚡ Redis
    participant D as 🐘 Database
    A->>R: GET notes:all
    alt Cache HIT ✅
        R-->>A: data (fast!)
    else Cache MISS ❌
        R-->>A: nil
        A->>D: SELECT * FROM notes
        D-->>A: rows
        A->>R: SET notes:all data EX 60
    end
    Note over A,R: On write: DELETE notes:all (invalidate) | লেখার সময় ক্যাশ মুছুন
```

> 😅 *"There are only two hard things in Computer Science: cache invalidation and naming things."* — Phil Karlton

| Concept | English | বাংলা |
|---------|---------|-------|
| **TTL** | Key auto-expires after N seconds | N সেকেন্ড পর কী নিজে মুছে যায় |
| **Invalidation** | Delete stale cache when data changes | ডেটা বদলালে পুরনো ক্যাশ মোছা |
| **Eviction** | When memory is full, remove keys (e.g. `allkeys-lru`) | মেমরি ভরলে পুরনো কী সরানো |
| **Hit ratio** | % of reads served from cache (aim > 80%) | কত % রিড ক্যাশ থেকে আসে |

## 🧰 3. Redis Basics | Redis বেসিক

**English:** Redis is an in-memory data store. It's used for caching, sessions, rate limiting, counters, leaderboards and simple queues.
**বাংলা:** Redis একটি ইন-মেমরি ডেটা স্টোর — ক্যাশ, সেশন, রেট লিমিট, কাউন্টার, লিডারবোর্ড ও সহজ কিউ-এর জন্য ব্যবহৃত।

```bash
sudo apt install -y redis-server
sudo systemctl enable --now redis-server
redis-cli ping                      # PONG
```

```bash
redis-cli
SET greeting "hello"                # string | স্ট্রিং
GET greeting
SET session:42 "user=rahim" EX 30   # expires in 30s | ৩০ সেকেন্ডে মুছে যাবে
TTL session:42
INCR page:views                     # atomic counter | অ্যাটমিক কাউন্টার
INCR page:views
LPUSH jobs "email:1" "email:2"      # list (queue) | লিস্ট (কিউ)
RPOP jobs
HSET user:1 name "Karim" city "Dhaka"   # hash | হ্যাশ
HGETALL user:1
KEYS *                              # ⚠️ never in production (blocks!), use SCAN | প্রোডাকশনে নয়
INFO memory
```

**Production notes | প্রোডাকশন নোট:**
- Set `maxmemory` and `maxmemory-policy allkeys-lru` in `/etc/redis/redis.conf` | মেমরি সীমা দিন
- Require a password (`requirepass`) or ACLs, and never expose port 6379 to the internet | পাসওয়ার্ড দিন, ইন্টারনেটে খোলা রাখবেন না
- Persistence: RDB snapshots and/or AOF, or treat it as a pure cache | পারসিস্টেন্স বেছে নিন

---

## 🛠️ Hands-on Lab 1: Add Redis Cache to Notes | হাতে-কলমে ১: Notes-এ Redis ক্যাশ

```bash
cd ~/notes-app && source .venv/bin/activate
pip install redis && pip freeze > requirements.txt
```

Update `app.py` (changes from Day 026 are marked 🆕) | Day 026 থেকে পরিবর্তনগুলো 🆕 চিহ্নিত:

```python
import json, os, socket
import psycopg
import redis                                                   # 🆕
from flask import Flask, jsonify, request

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://notes:notes_pw_change_me@localhost:5432/notes")
REDIS_URL = os.getenv("REDIS_URL", "redis://localhost:6379/0")  # 🆕
CACHE_KEY, CACHE_TTL = "notes:all", 60                          # 🆕

app = Flask(__name__)
cache = redis.Redis.from_url(REDIS_URL, decode_responses=True)  # 🆕


def db():
    return psycopg.connect(DATABASE_URL, autocommit=True)


def init_db():
    with db() as conn:
        conn.execute("""CREATE TABLE IF NOT EXISTS notes (
            id SERIAL PRIMARY KEY, text TEXT NOT NULL, created_at TIMESTAMPTZ DEFAULT now())""")


@app.get("/health")
def health():
    status = {"host": socket.gethostname()}
    try:
        with db() as conn:
            conn.execute("SELECT 1")
        status["db"] = "up"
    except psycopg.OperationalError:
        status["db"] = "down"
    try:
        cache.ping()
        status["cache"] = "up"
    except redis.RedisError:
        status["cache"] = "down"                                # degraded, not fatal | ক্ষতিগ্রস্ত, মারাত্মক নয়
    ok = status["db"] == "up"
    status["status"] = "ok" if ok else "error"
    return status, 200 if ok else 503


@app.get("/api/notes")
def list_notes():
    try:                                                        # 🆕 cache-aside
        cached = cache.get(CACHE_KEY)
        if cached:
            return app.response_class(cached, mimetype="application/json", headers={"X-Cache": "HIT"})
    except redis.RedisError:
        pass                                                    # cache down → fall back to DB
    with db() as conn:
        rows = conn.execute("SELECT id, text FROM notes ORDER BY id").fetchall()
    body = json.dumps([{"id": r[0], "text": r[1]} for r in rows])
    try:
        cache.set(CACHE_KEY, body, ex=CACHE_TTL)
    except redis.RedisError:
        pass
    return app.response_class(body, mimetype="application/json", headers={"X-Cache": "MISS"})


@app.post("/api/notes")
def add_note():
    data = request.get_json(silent=True) or {}
    if not data.get("text"):
        return {"error": "text is required"}, 400
    with db() as conn:
        row = conn.execute("INSERT INTO notes (text) VALUES (%s) RETURNING id", (data["text"],)).fetchone()
    try:
        cache.delete(CACHE_KEY)                                 # 🆕 invalidate | ক্যাশ বাতিল
    except redis.RedisError:
        pass
    return {"id": row[0], "text": data["text"]}, 201


init_db()

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=int(os.getenv("PORT", 8000)))
```

```bash
python app.py &
curl -si localhost:8000/api/notes | grep X-Cache     # MISS
curl -si localhost:8000/api/notes | grep X-Cache     # HIT ⚡
curl -s -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d '{"text":"cached!"}'
curl -si localhost:8000/api/notes | grep X-Cache     # MISS (invalidated) | বাতিল হয়েছে
redis-cli TTL notes:all
sudo systemctl stop redis-server
curl -s localhost:8000/api/notes | jq length         # still works (graceful degradation) ✅
sudo systemctl start redis-server; kill %1
```

## 📬 4. Message Queues | মেসেজ কিউ

**English:** Some work is slow: sending emails, resizing images, generating reports. Don't make users wait. Put a **message** on a **queue** and return immediately. **Workers** process messages in the background. If traffic spikes, the queue absorbs it, and you just add more workers.

**বাংলা:** কিছু কাজ ধীর: ইমেইল পাঠানো, ছবি রিসাইজ, রিপোর্ট তৈরি। ইউজারকে অপেক্ষা করাবেন না — **কিউ**-তে একটি **মেসেজ** রেখে সাথে সাথে উত্তর দিন। **ওয়ার্কার** ব্যাকগ্রাউন্ডে মেসেজ প্রসেস করে। ট্রাফিক হঠাৎ বাড়লে কিউ সেটা ধরে রাখে — শুধু ওয়ার্কার বাড়ান।

```mermaid
flowchart LR
    API["🐍 API<br/>(producer)"] -- "publish 'send welcome email'" --> Q["📬 Queue<br/>RabbitMQ / SQS / Redis"]
    Q --> W1["👷 Worker 1"]
    Q --> W2["👷 Worker 2"]
    Q --> W3["👷 Worker N"]
    W1 --> E["📧 Email service"]
```

| Tool | Type | Notes (EN) |
|------|------|-----------|
| **RabbitMQ** | Message broker | Routing, acknowledgments, classic choice |
| **AWS SQS** | Managed queue | No servers to run, very common in AWS |
| **Apache Kafka** | Event streaming log | Huge throughput, replayable events |
| **Redis lists/streams** | Lightweight | Simple jobs (Celery, RQ, Sidekiq) |

**Key concepts | মূল ধারণা:** producer/consumer, **acknowledgment** (delete only after success), **retries**, **dead-letter queue** (messages that keep failing), and **idempotent consumers** (a message may arrive twice!).

## 🛠️ Hands-on Lab 2: A Tiny Redis Job Queue | হাতে-কলমে ২: ছোট Redis জব কিউ

`worker.py`
```python
import time, redis
r = redis.Redis(decode_responses=True)
print("👷 Worker waiting for jobs... | জবের অপেক্ষায়")
while True:
    _, job = r.brpop("jobs")          # blocks until a job arrives | জব না আসা পর্যন্ত অপেক্ষা
    print(f"processing {job} ...")
    time.sleep(2)                      # simulate slow work | ধীর কাজ
    print(f"✅ done {job}")
```

```bash
python worker.py &                    # start 2 workers | ২টি ওয়ার্কার চালু
python worker.py &
for i in $(seq 6); do redis-cli LPUSH jobs "email-$i" > /dev/null; done
sleep 8; kill %1 %2                   # 6 jobs done in ~6s, not 12s 🎉
```

---

## ✅ Exercises | অনুশীলন

1. Add a visit counter to `/health` using `INCR`. | `INCR` দিয়ে ভিজিট কাউন্টার যোগ করুন।
2. Implement simple rate limiting: max 5 POSTs per minute per IP using `INCR` + `EXPIRE`. | Redis দিয়ে রেট লিমিটিং।
3. Configure Redis `maxmemory 50mb` with `allkeys-lru` and verify with `CONFIG GET maxmemory*`. | মেমরি সীমা কনফিগ করুন।
4. Explain what happens to queued jobs if a worker crashes mid-job in our simple design. How does RabbitMQ's "ack" fix this? | ওয়ার্কার ক্র্যাশ করলে কী হয়?

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is cache-aside and how do you invalidate the cache? | cache-aside কী এবং ক্যাশ বাতিল কীভাবে?
2. What happens if Redis goes down? How should the app behave? | Redis বন্ধ হলে অ্যাপ কেমন আচরণ করবে?
3. Why use a message queue instead of doing the work in the API request? | কেন মেসেজ কিউ?
4. What is a dead-letter queue? | ডেড-লেটার কিউ কী?
5. Kafka vs RabbitMQ vs SQS? | তিনটির পার্থক্য?

## 📚 Resources | রিসোর্স

- [Redis University (free)](https://university.redis.io/)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials)
- [AWS: Caching best practices](https://aws.amazon.com/caching/best-practices/)

---

[⬅️ Day 026](day-026-databases.md) | [🏠 Home](../README.md) | [Day 028 ➡️](day-028-app-architecture.md)
