# Day 025: YAML, JSON, REST APIs, curl & jq | দিন ২৫: YAML, JSON, REST API, curl ও jq

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 024](day-024-python-automation.md) | [🏠 Home](../README.md) | [Day 026 ➡️](day-026-databases.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Read and write JSON and YAML fluently | JSON ও YAML সাবলীলভাবে পড়া ও লেখা
- Avoid common YAML traps | YAML-এর কমন ফাঁদ এড়ানো
- Understand REST API design and authentication | REST API ডিজাইন ও অথেনটিকেশন
- Query JSON with `jq` and YAML with `yq` | `jq` ও `yq` দিয়ে কোয়েরি

---

## 📖 Why This Matters | কেন জরুরি

**English:** Almost every DevOps tool is configured with **YAML**: Docker Compose, Kubernetes, GitHub Actions, Ansible and Helm. Almost every API speaks **JSON**: AWS CLI output, Kubernetes API, GitHub API. If you can read and transform these quickly, you'll be very productive.

**বাংলা:** প্রায় সব DevOps টুল **YAML** দিয়ে কনফিগার হয়: Docker Compose, Kubernetes, GitHub Actions, Ansible, Helm। প্রায় সব API **JSON** ব্যবহার করে: AWS CLI, Kubernetes API, GitHub API। এগুলো দ্রুত পড়তে ও রূপান্তর করতে পারলে আপনি অনেক বেশি দক্ষ হবেন।

## 🔣 1. JSON vs YAML | JSON বনাম YAML

**Same data, two formats | একই ডেটা, দুই ফরম্যাট:**

```json
{
  "app": "notes",
  "replicas": 3,
  "debug": false,
  "ports": [80, 443],
  "database": {
    "host": "db.internal",
    "port": 5432
  }
}
```

```yaml
# YAML allows comments! | YAML-এ কমেন্ট দেওয়া যায়!
app: notes
replicas: 3
debug: false
ports:
  - 80
  - 443
database:
  host: db.internal
  port: 5432
```

| | JSON | YAML |
|--|------|------|
| Comments | ❌ | ✅ `#` |
| Structure | `{}` `[]` and quotes | **Indentation** (spaces only!) |
| Used by | APIs, machine output | Config files written by humans |
| Note | YAML is a superset of JSON: valid JSON is valid YAML | |

## ⚠️ 2. YAML Gotchas | YAML-এর ফাঁদ

```yaml
# ❌ TABS are not allowed, use 2 spaces | ট্যাব নিষিদ্ধ, ২টি স্পেস দিন

# ❌ The "Norway problem" (YAML 1.1 parsers) | "নরওয়ে সমস্যা"
country: NO          # may become boolean false! | বুলিয়ান false হয়ে যেতে পারে!
country: "NO"        # ✅ quote it | কোট দিন

version: 1.10        # ❌ becomes float 1.1 | ফ্লোট 1.1 হয়ে যায়
version: "1.10"      # ✅

port: 08080          # ❌ may be parsed as octal | অক্টাল হতে পারে
time: 12:30          # ❌ may become a number (sexagesimal) in YAML 1.1
```

### Multi-line strings | বহু-লাইনের স্ট্রিং

```yaml
script: |            # | keeps newlines (good for scripts) | নতুন লাইন রাখে
  echo "line 1"
  echo "line 2"
description: >       # > folds into one line | এক লাইনে ভাঁজ করে
  This is a long
  sentence.
```

### Anchors & aliases (reuse) | পুনঃব্যবহার

```yaml
defaults: &defaults
  restart: always
  memory: 256M
web:
  <<: *defaults        # merge defaults | ডিফল্ট মিশিয়ে দিন
  image: nginx
```

### Multiple documents in one file | এক ফাইলে একাধিক ডকুমেন্ট

```yaml
kind: Deployment
---
kind: Service        # common in Kubernetes | Kubernetes-এ কমন
```

## 🌐 3. REST APIs | REST API

**English:** REST APIs use **resources** (nouns in URLs) and **HTTP methods** (verbs).
**বাংলা:** REST API **রিসোর্স** (URL-এ বিশেষ্য) ও **HTTP মেথড** (ক্রিয়া) ব্যবহার করে।

| Action | Method + URL | Status |
|--------|--------------|--------|
| List notes | `GET /api/notes` | 200 |
| Get one | `GET /api/notes/5` | 200 / 404 |
| Create | `POST /api/notes` | 201 |
| Update | `PUT /api/notes/5` / `PATCH` | 200 |
| Delete | `DELETE /api/notes/5` | 204 |
| Filter / page | `GET /api/notes?tag=docker&page=2` | 200 |

**Authentication types | অথেনটিকেশনের ধরন:**

| Type | Header example | Used by |
|------|----------------|---------|
| API key | `X-API-Key: abc123` | Many SaaS tools |
| Bearer token | `Authorization: Bearer eyJ...` | GitHub, OAuth/JWT |
| Basic auth | `Authorization: Basic base64(user:pass)` | Jenkins, registries |
| Signed request | AWS SigV4 | AWS (CLI/SDK does it) |

---

## 🛠️ Hands-on Lab 1: jq | হাতে-কলমে ১: jq

```bash
sudo apt install -y jq
curl -s https://api.github.com/repos/docker/compose > repo.json

jq '.' repo.json                          # pretty print | সুন্দর করে দেখান
jq '.stargazers_count' repo.json          # one field | একটি ফিল্ড
jq -r '.owner.login' repo.json            # -r = raw string (no quotes)
jq '{name, stars: .stargazers_count, lang: .language}' repo.json   # new object

# Arrays | অ্যারে
curl -s "https://api.github.com/orgs/kubernetes/repos?per_page=10" > repos.json
jq 'length' repos.json
jq -r '.[].name' repos.json                                # all names
jq -r '.[] | select(.stargazers_count > 1000) | .name' repos.json   # filter
jq -r 'sort_by(.stargazers_count) | reverse | .[:3][] | "\(.name): \(.stargazers_count)"' repos.json
jq -r '.[] | [.name, .language] | @csv' repos.json         # to CSV
```

```mermaid
flowchart LR
    A["curl API"] -- "JSON" --> B["jq '.[]'"] --> C["select(.stars > 1000)"] --> D[".name"] --> E["📋 list"]
```

## 🛠️ Hands-on Lab 2: yq for YAML | হাতে-কলমে ২: YAML-এর জন্য yq

```bash
sudo wget -qO /usr/local/bin/yq https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
sudo chmod +x /usr/local/bin/yq

cat > deploy.yaml <<'EOF'
app: notes
replicas: 2
image:
  name: notes
  tag: "1.0.0"
env:
  - name: DEBUG
    value: "false"
EOF

yq '.image.tag' deploy.yaml               # read | পড়া
yq -i '.image.tag = "1.1.0"' deploy.yaml  # update in place (CI uses this!) | সরাসরি আপডেট
yq -i '.replicas = 5' deploy.yaml
yq -o=json deploy.yaml                    # YAML → JSON
cat deploy.yaml
```

> 💡 **Real use | বাস্তব ব্যবহার:** CI pipelines use `yq -i` to bump the image tag in Kubernetes manifests. That's the heart of GitOps (Day 098)!
> CI পাইপলাইন `yq -i` দিয়ে Kubernetes ম্যানিফেস্টে ইমেজ ট্যাগ বদলায় — এটাই GitOps-এর মূল!

## 🛠️ Hands-on Lab 3: Talk to Your Notes API | হাতে-কলমে ৩: Notes API

```bash
cd ~/notes-app && source .venv/bin/activate && python app.py &
for t in "Learn YAML" "Learn jq" "Learn Docker"; do
  curl -s -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d "{\"text\":\"$t\"}" > /dev/null
done
curl -s localhost:8000/api/notes | jq -r '.[] | "\(.id). \(.text)"'
curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8000/api/notes -H 'Content-Type: application/json' -d '{}'   # 400
kill %1
```

### Validate YAML/JSON in Python | Python-এ যাচাই

```python
import json, yaml   # pip install pyyaml
cfg = yaml.safe_load(open("deploy.yaml"))   # ⚠️ always safe_load, never load | সবসময় safe_load
print(cfg["image"]["tag"])
print(json.dumps(cfg, indent=2))
```

---

## ✅ Exercises | অনুশীলন

1. Convert the JSON example at the top to YAML by hand, then check it with `yq -o=json`. | হাতে JSON → YAML রূপান্তর করে যাচাই করুন।
2. With jq: list the 5 most recently updated repos of the `hashicorp` org on GitHub. | hashicorp-এর সাম্প্রতিক ৫টি রিপো দেখান।
3. Find and fix 3 errors in this YAML: | এই YAML-এর ৩টি ভুল ঠিক করুন:
   ```yaml
   app: web
   ports:
   	- 80
   version: 2.10
   country: NO
   ```
4. Write a `yq` command that adds a new env var `{name: LOG_LEVEL, value: info}` to `deploy.yaml`. | নতুন env var যোগ করুন।

<details>
<summary>✔️ Solutions | সমাধান</summary>

```bash
# 2
curl -s "https://api.github.com/orgs/hashicorp/repos?sort=updated&per_page=5" | jq -r '.[].name'
# 3: tab → spaces, version: "2.10", country: "NO"
# 4
yq -i '.env += [{"name": "LOG_LEVEL", "value": "info"}]' deploy.yaml
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Differences between YAML and JSON? | YAML ও JSON-এর পার্থক্য?
2. What's the difference between `|` and `>` in YAML? | YAML-এ `|` ও `>` এর পার্থক্য?
3. Which HTTP methods are idempotent? | কোন HTTP মেথডগুলো আইডেমপোটেন্ট? *(GET, PUT, DELETE: yes. POST: no)*
4. How would you extract all instance IDs from AWS CLI JSON output? | AWS CLI JSON থেকে ইনস্ট্যান্স ID কীভাবে বের করবেন?
5. Why `yaml.safe_load` instead of `yaml.load`? | কেন `safe_load`?

## 📚 Resources | রিসোর্স

- [jq manual](https://jqlang.github.io/jq/manual/) · [jq playground](https://jqplay.org/)
- [yq docs](https://mikefarah.gitbook.io/yq/)
- [YAML Multiline Strings](https://yaml-multiline.info/)

---

[⬅️ Day 024](day-024-python-automation.md) | [🏠 Home](../README.md) | [Day 026 ➡️](day-026-databases.md)
