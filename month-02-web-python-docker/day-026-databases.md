# Day 026: Databases for DevOps (PostgreSQL) | দিন ২৬: DevOps-এর জন্য ডেটাবেস (PostgreSQL)

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 025](day-025-yaml-json-apis.md) | [🏠 Home](../README.md) | [Day 027 ➡️](day-027-caching-queues.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Know SQL vs NoSQL and when to use each | SQL বনাম NoSQL ও কখন কোনটা
- Install PostgreSQL, create users/databases and grant permissions | PostgreSQL ইনস্টল, ইউজার/ডেটাবেস তৈরি ও পারমিশন
- Write basic SQL | বেসিক SQL লেখা
- Back up and restore databases (the #1 DBA duty for DevOps) | ব্যাকআপ ও রিস্টোর
- Connect the Notes app to PostgreSQL | Notes অ্যাপকে PostgreSQL-এ যুক্ত করা

---

## 📖 1. Why DevOps Engineers Need Databases | কেন DevOps-এর ডেটাবেস জানা দরকার

**English:** You probably won't design schemas, but you **will** provision databases, manage users and access, configure backups, restore after incidents, monitor performance, run migrations in pipelines and handle replication and failover. Data is the one thing you can't just "redeploy".

**বাংলা:** হয়তো স্কিমা ডিজাইন করবেন না, কিন্তু অবশ্যই ডেটাবেস তৈরি, ইউজার ও অ্যাক্সেস ব্যবস্থাপনা, ব্যাকআপ কনফিগ, ইনসিডেন্টের পর রিস্টোর, পারফরম্যান্স মনিটর, পাইপলাইনে মাইগ্রেশন এবং রেপ্লিকেশন/ফেইলওভার সামলাবেন। ডেটা এমন জিনিস যা "আবার ডিপ্লয়" করে ফেরানো যায় না।

## 🗄️ 2. SQL vs NoSQL | SQL বনাম NoSQL

| Type | Examples | Best for (EN) | কোথায় ভালো (বাংলা) |
|------|----------|---------------|---------------------|
| **Relational (SQL)** | PostgreSQL, MySQL, AWS RDS/Aurora | Structured data, transactions, joins | কাঠামোবদ্ধ ডেটা, ট্রানজ্যাকশন |
| **Key-Value** | Redis, DynamoDB | Caching, sessions, very fast lookups | ক্যাশ, সেশন, দ্রুত খোঁজা |
| **Document** | MongoDB, Firestore | Flexible JSON-like documents | নমনীয় JSON ডকুমেন্ট |
| **Time-series** | Prometheus, InfluxDB | Metrics over time | সময়ভিত্তিক মেট্রিক্স |
| **Search** | Elasticsearch, OpenSearch | Full-text search, logs | টেক্সট সার্চ, লগ |

```mermaid
flowchart LR
    A["🐍 App"] -- "SQL over TCP :5432" --> P[("🐘 PostgreSQL")]
    P --> D["💾 Data files<br/>/var/lib/postgresql"]
    P -- "WAL streaming" --> R[("🐘 Replica<br/>(read-only)")]
    P -- "pg_dump nightly" --> B["🗃️ Backup<br/>(S3)"]
```

---

## 🛠️ Hands-on Lab 1: Install & Secure PostgreSQL | হাতে-কলমে ১: ইনস্টল ও সুরক্ষা

```bash
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql
sudo -u postgres psql -c "SELECT version();"
```

**Create an app user & database (least privilege) | অ্যাপ ইউজার ও ডেটাবেস (ন্যূনতম অধিকার):**

```bash
sudo -u postgres psql <<'EOF'
CREATE USER notes WITH PASSWORD 'notes_pw_change_me';
CREATE DATABASE notes OWNER notes;
-- read-only user for reporting | রিপোর্টিং-এর জন্য রিড-অনলি ইউজার
CREATE USER reporter WITH PASSWORD 'report_pw';
GRANT CONNECT ON DATABASE notes TO reporter;
EOF
```

**English:** The app connects as `notes`, not as the `postgres` superuser. If the app is hacked, the damage is limited to its own database.
**বাংলা:** অ্যাপ `postgres` সুপারইউজার নয়, `notes` হিসেবে কানেক্ট করে। অ্যাপ হ্যাক হলেও ক্ষতি তার নিজের ডেটাবেসেই সীমাবদ্ধ।

| Config file | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|-------------|--------------|------------------|
| `postgresql.conf` | `listen_addresses`, memory, connections | কোথায় লিসেন, মেমরি |
| `pg_hba.conf` | **Who** can connect from **where** and **how** | কে, কোথা থেকে, কীভাবে কানেক্ট করবে |

```bash
sudo -u postgres psql -c "SHOW config_file;"
sudo -u postgres psql -c "SHOW hba_file;"
```

## 📝 2. SQL Crash Course | SQL দ্রুত শিক্ষা

```bash
psql "postgresql://notes:notes_pw_change_me@localhost:5432/notes"
```

```sql
-- Create a table | টেবিল তৈরি
CREATE TABLE notes (
    id         SERIAL PRIMARY KEY,
    text       TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Insert | যোগ
INSERT INTO notes (text) VALUES ('Learn SQL'), ('Back up the DB'), ('Learn Docker');

-- Query | কোয়েরি
SELECT * FROM notes;
SELECT id, text FROM notes WHERE text ILIKE '%docker%' ORDER BY created_at DESC LIMIT 5;
SELECT count(*) FROM notes;

-- Update & delete | আপডেট ও ডিলিট
UPDATE notes SET text = 'Learn PostgreSQL' WHERE id = 1;
DELETE FROM notes WHERE id = 2;

-- Index for speed | গতির জন্য ইনডেক্স
CREATE INDEX idx_notes_created ON notes (created_at);
EXPLAIN ANALYZE SELECT * FROM notes WHERE created_at > now() - interval '1 day';
```

**Useful psql commands | দরকারি psql কমান্ড:**

| Command | Meaning |
|---------|---------|
| `\l` | List databases | 
| `\dt` | List tables |
| `\d notes` | Describe table |
| `\du` | List users/roles |
| `\x` | Toggle expanded output |
| `\q` | Quit |

**Grant the reporter read access | রিপোর্টারকে পড়ার অনুমতি:**
```sql
GRANT SELECT ON ALL TABLES IN SCHEMA public TO reporter;
```

## 💾 3. Backup & Restore | ব্যাকআপ ও রিস্টোর

> **"A backup you haven't restored is not a backup, it's a hope."**
> **"যে ব্যাকআপ কখনো রিস্টোর করে দেখেননি, সেটা ব্যাকআপ নয় — আশা মাত্র।"**

| Method | How (EN) | কীভাবে (বাংলা) | Use when |
|--------|----------|-----------------|----------|
| **Logical** `pg_dump` | SQL/archive export of one DB | একটি DB-র SQL এক্সপোর্ট | Small–medium DBs, migrations |
| **Physical** `pg_basebackup` + WAL | Copy data files + transaction log | ডেটা ফাইল + লগ কপি | Large DBs, point-in-time recovery |
| **Managed snapshots** | AWS RDS automated backups | ক্লাউডের স্বয়ংক্রিয় ব্যাকআপ | In the cloud (Month 4) |

```bash
# Backup (custom compressed format) | ব্যাকআপ
pg_dump -Fc "postgresql://notes:notes_pw_change_me@localhost/notes" -f notes_$(date +%F).dump
ls -lh notes_*.dump

# 💥 Disaster! | দুর্যোগ!
psql "postgresql://notes:notes_pw_change_me@localhost/notes" -c "DROP TABLE notes;"

# Restore | রিস্টোর
pg_restore -d "postgresql://notes:notes_pw_change_me@localhost/notes" notes_$(date +%F).dump
psql "postgresql://notes:notes_pw_change_me@localhost/notes" -c "SELECT * FROM notes;"   # back! ✅
```

**English:** Automate it: reuse your Day 004 backup pattern (timestamp + keep 7 days) with a systemd timer (Day 007), then upload to S3 (Month 4).
**বাংলা:** অটোমেট করুন: Day 004-এর ব্যাকআপ প্যাটার্ন (টাইমস্ট্যাম্প + ৭ দিন রাখা) + systemd টাইমার (Day 007), পরে S3-তে আপলোড (মাস ৪)।

## 🔐 4. Connection Strings & Secrets | কানেকশন স্ট্রিং ও সিক্রেট

```text
postgresql://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require
```

**English:** Pass this to apps as an environment variable such as `DATABASE_URL`. Never commit it.
**বাংলা:** এটি `DATABASE_URL` এর মতো এনভায়রনমেন্ট ভেরিয়েবল হিসেবে অ্যাপে দিন — কখনো কমিট করবেন না।

---

## 🛠️ Hands-on Lab 2: Notes App → PostgreSQL | হাতে-কলমে ২: Notes অ্যাপ → PostgreSQL

```bash
cd ~/notes-app && source .venv/bin/activate
pip install "psycopg[binary]"
pip freeze > requirements.txt
```

Replace `app.py` | `app.py` পরিবর্তন করুন:

```python
import os, socket
import psycopg
from flask import Flask, jsonify, request

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://notes:notes_pw_change_me@localhost:5432/notes")
app = Flask(__name__)


def db():
    return psycopg.connect(DATABASE_URL, autocommit=True)


def init_db():
    with db() as conn:
        conn.execute("""CREATE TABLE IF NOT EXISTS notes (
            id SERIAL PRIMARY KEY, text TEXT NOT NULL, created_at TIMESTAMPTZ DEFAULT now())""")


@app.get("/health")
def health():
    try:
        with db() as conn:
            conn.execute("SELECT 1")
        return {"status": "ok", "db": "up", "host": socket.gethostname()}
    except psycopg.OperationalError:
        return {"status": "error", "db": "down"}, 503


@app.get("/api/notes")
def list_notes():
    with db() as conn:
        rows = conn.execute("SELECT id, text FROM notes ORDER BY id").fetchall()
    return jsonify([{"id": r[0], "text": r[1]} for r in rows])


@app.post("/api/notes")
def add_note():
    data = request.get_json(silent=True) or {}
    if not data.get("text"):
        return {"error": "text is required"}, 400
    with db() as conn:
        # Parameterized query, which prevents SQL injection | SQL ইনজেকশন প্রতিরোধ
        row = conn.execute("INSERT INTO notes (text) VALUES (%s) RETURNING id", (data["text"],)).fetchone()
    return {"id": row[0], "text": data["text"]}, 201


init_db()

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=int(os.getenv("PORT", 8000)))
```

```bash
python app.py &
curl -s -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d '{"text":"Stored in Postgres!"}'
curl -s localhost:8000/api/notes | jq
kill %1 && python app.py &            # restart: data survives ✅ | ডেটা থেকে যায়
curl -s localhost:8000/api/notes | jq
sudo systemctl stop postgresql
curl -s localhost:8000/health         # 503: health check detects DB down 🎯
sudo systemctl start postgresql; kill %1
```

---

## ✅ Exercises | অনুশীলন

1. Write `pg_backup.sh` that dumps the `notes` DB daily and keeps the last 7 dumps. | দৈনিক ব্যাকআপ স্ক্রিপ্ট লিখুন।
2. Connect as `reporter` and confirm you can `SELECT` but not `INSERT`. | reporter ইউজারের অনুমতি যাচাই করুন।
3. Add `DELETE /api/notes/<id>` that returns 404 if the note doesn't exist. | DELETE এন্ডপয়েন্ট যোগ করুন।
4. Check active connections: `SELECT * FROM pg_stat_activity;` | সক্রিয় কানেকশন দেখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Logical vs physical backups? | লজিক্যাল বনাম ফিজিক্যাল ব্যাকআপ?
2. How do you know your backups actually work? | কীভাবে জানবেন ব্যাকআপ কাজ করে?
3. What is SQL injection and how do you prevent it? | SQL ইনজেকশন কী ও কীভাবে প্রতিরোধ?
4. What does `pg_hba.conf` control? | `pg_hba.conf` কী নিয়ন্ত্রণ করে?
5. What is a read replica used for? | রিড রেপ্লিকা কী কাজে লাগে?

## 📚 Resources | রিসোর্স

- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)
- [PostgreSQL docs: Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- [SQLBolt (interactive SQL)](https://sqlbolt.com/)

---

[⬅️ Day 025](day-025-yaml-json-apis.md) | [🏠 Home](../README.md) | [Day 027 ➡️](day-027-caching-queues.md)
