# Day 039: Testing in DevOps (Test Pyramid) | দিন ৩৯: DevOps-এ টেস্টিং

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 038](day-038-build-tools-versioning.md) | [🏠 Home](../README.md) | [Day 040 ➡️](day-040-month2-project.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand the test pyramid and types of tests | টেস্ট পিরামিড ও টেস্টের ধরন
- Write unit tests with pytest and measure coverage | pytest দিয়ে ইউনিট টেস্ট ও কভারেজ
- Run integration tests against real containers | আসল কন্টেইনারের বিরুদ্ধে ইন্টিগ্রেশন টেস্ট
- Add linting and smoke tests, all ready for CI | লিন্টিং ও স্মোক টেস্ট — CI-এর জন্য প্রস্তুত

---

## 📖 1. Why DevOps Cares About Tests | DevOps কেন টেস্ট নিয়ে চিন্তা করে

**English:** Continuous Delivery means you can deploy any commit at any time. That's only safe if **automated tests** catch problems before users do. Tests are the brakes that let you drive fast. DevOps engineers make sure tests **run automatically, quickly and reliably** in every pipeline.

**বাংলা:** কন্টিনিউয়াস ডেলিভারি মানে যেকোনো সময় যেকোনো কমিট ডিপ্লয় করা যায় — এটা নিরাপদ কেবল তখনই, যখন **স্বয়ংক্রিয় টেস্ট** ইউজারের আগে সমস্যা ধরে ফেলে। টেস্ট হলো ব্রেক — যা দ্রুত চালাতে দেয়। DevOps ইঞ্জিনিয়াররা নিশ্চিত করেন টেস্ট প্রতিটি পাইপলাইনে **স্বয়ংক্রিয়ভাবে, দ্রুত ও নির্ভরযোগ্যভাবে** চলে।

## 🔺 2. The Test Pyramid | টেস্ট পিরামিড

```mermaid
flowchart TB
    E2E["🔺 End-to-End / UI<br/>few · slow · brittle · realistic<br/>কম · ধীর · ভঙ্গুর"]
    INT["🔶 Integration<br/>some · real DB/cache/APIs<br/>কিছু · আসল DB"]
    UNIT["🟩 Unit<br/>many · milliseconds · isolated<br/>অনেক · মিলিসেকেন্ড · বিচ্ছিন্ন"]
    E2E --- INT --- UNIT
```

| Type | Tests (EN) | পরীক্ষা করে (বাংলা) | Speed | Tool examples |
|------|-----------|---------------------|-------|---------------|
| **Static / lint** | Style, obvious bugs, without running code | কোড না চালিয়ে স্টাইল ও বাগ | ⚡⚡⚡ | ruff, eslint, shellcheck, hadolint |
| **Unit** | One function/class in isolation | একটি ফাংশন আলাদাভাবে | ⚡⚡⚡ | pytest, JUnit, Jest |
| **Integration** | Components together (app + real DB) | উপাদানগুলো একসাথে | ⚡⚡ | pytest + Docker, Testcontainers |
| **End-to-end** | Whole system as a user sees it | পুরো সিস্টেম ইউজারের চোখে | ⚡ | Playwright, Cypress |
| **Smoke** | "Is the deployment alive?" after deploy | ডিপ্লয়ের পর "চলছে কি?" | ⚡⚡⚡ | curl, health checks |
| **Performance / Security** | Load, vulnerabilities | লোড, দুর্বলতা | varies | k6 (Day 114), Trivy |

**English:** Shift left: run the fastest, cheapest checks first and earliest, ideally on the developer's machine via pre-commit (Day 019).
**বাংলা:** শিফট লেফট: সবচেয়ে দ্রুত ও সস্তা চেকগুলো আগে চালান — সম্ভব হলে ডেভেলপারের মেশিনেই, pre-commit দিয়ে (Day 019)।

```mermaid
flowchart LR
    A["💻 pre-commit<br/>lint (seconds)"] --> B["🤖 CI: unit tests<br/>(< 2 min)"] --> C["🐳 CI: integration<br/>(< 10 min)"] --> D["🎭 staging: E2E + smoke"] --> E["🚀 prod: smoke + monitoring"]
```

---

## 🛠️ Hands-on Lab 1: Make the App Testable | হাতে-কলমে ১: অ্যাপকে টেস্টযোগ্য করা

**English:** Pure logic (no DB, no network) is easy to unit test. Let's extract validation into a function.
**বাংলা:** বিশুদ্ধ লজিক (DB বা নেটওয়ার্ক নেই) ইউনিট টেস্ট করা সহজ। ভ্যালিডেশনকে আলাদা ফাংশনে নিই।

Add to `api/app.py` and use it in `add_note()` | `app.py`-তে যোগ করে `add_note()`-এ ব্যবহার করুন:

```python
MAX_NOTE_LENGTH = 500


def validate_note(data) -> str | None:
    """Return an error message, or None if valid. | ত্রুটির বার্তা, বা বৈধ হলে None"""
    if not isinstance(data, dict):
        return "body must be a JSON object"
    text = data.get("text")
    if not isinstance(text, str) or not text.strip():
        return "text is required"
    if len(text) > MAX_NOTE_LENGTH:
        return f"text must be at most {MAX_NOTE_LENGTH} characters"
    return None
```

```python
@app.post("/api/notes")
def add_note():
    data = request.get_json(silent=True)
    error = validate_note(data)
    if error:
        return {"error": error}, 400
    # ... rest unchanged | বাকিটা আগের মতো
```

## 🛠️ Hands-on Lab 2: Unit Tests with pytest | হাতে-কলমে ২: pytest দিয়ে ইউনিট টেস্ট

```bash
cd ~/notes-stack/api
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt pytest pytest-cov ruff
mkdir -p tests
```

`api/pytest.ini`: lets tests in `tests/` import `app.py` | `tests/` থেকে `app.py` ইমপোর্ট করতে দেয়:
```ini
[pytest]
pythonpath = .
testpaths = tests
```

`api/tests/test_unit.py`
```python
import pytest
from app import validate_note, MAX_NOTE_LENGTH


@pytest.mark.parametrize("data", [
    {"text": "Learn testing"},
    {"text": "a"},
    {"text": "x" * MAX_NOTE_LENGTH},
])
def test_valid_notes(data):
    assert validate_note(data) is None


@pytest.mark.parametrize("data, expected", [
    (None, "body must be a JSON object"),
    ([], "body must be a JSON object"),
    ({}, "text is required"),
    ({"text": "   "}, "text is required"),
    ({"text": 123}, "text is required"),
    ({"text": "x" * (MAX_NOTE_LENGTH + 1)}, "at most"),
])
def test_invalid_notes(data, expected):
    assert expected in validate_note(data)
```

> ⚠️ `app.py` calls `init_db()` on import, which needs a database. For pure unit tests, guard it: replace `init_db()` with
> ```python
> if os.getenv("SKIP_DB_INIT") != "1":
>     init_db()
> ```
> `app.py` ইমপোর্টে DB লাগে — ইউনিট টেস্টের জন্য উপরের মতো গার্ড দিন।

```bash
SKIP_DB_INIT=1 pytest tests/test_unit.py -v
SKIP_DB_INIT=1 pytest tests/test_unit.py --cov=app --cov-report=term-missing
```

## 🛠️ Hands-on Lab 3: Integration Tests with Real Containers | হাতে-কলমে ৩: আসল কন্টেইনারে ইন্টিগ্রেশন টেস্ট

**English:** Don't mock the database for integration tests. Spin up **real** Postgres and Redis in Docker, run the tests, then tear them down. CI does exactly the same.
**বাংলা:** ইন্টিগ্রেশন টেস্টে ডেটাবেস mock করবেন না — Docker-এ **আসল** Postgres ও Redis চালান, টেস্ট চালান, তারপর মুছে ফেলুন। CI-ও ঠিক এটাই করে।

`compose.test.yaml` (in `notes-stack/`)
```yaml
name: notes-test
services:
  db:
    image: postgres:16
    environment: { POSTGRES_USER: test, POSTGRES_PASSWORD: test, POSTGRES_DB: test }
    ports: ["55432:5432"]
    tmpfs: [/var/lib/postgresql/data]       # RAM: fast & throwaway | দ্রুত ও অস্থায়ী
    healthcheck: { test: ["CMD-SHELL", "pg_isready -U test"], interval: 2s, retries: 15 }
  cache:
    image: redis:7-alpine
    ports: ["56379:6379"]
```

`api/tests/test_integration.py`
```python
import os
import pytest

os.environ.setdefault("DATABASE_URL", "postgresql://test:test@localhost:55432/test")
os.environ.setdefault("REDIS_URL", "redis://localhost:56379/0")
os.environ.pop("SKIP_DB_INIT", None)

from app import app, db, cache  # noqa: E402


@pytest.fixture
def client():
    with db() as conn:
        conn.execute("TRUNCATE notes RESTART IDENTITY")
    cache.flushdb()
    return app.test_client()


def test_health(client):
    r = client.get("/health")
    assert r.status_code == 200
    assert r.json["db"] == "up"


def test_create_and_list(client):
    r = client.post("/api/notes", json={"text": "integration!"})
    assert r.status_code == 201
    r = client.get("/api/notes")
    assert [n["text"] for n in r.json] == ["integration!"]


def test_cache_hit_then_invalidate(client):
    assert client.get("/api/notes").headers["X-Cache"] == "MISS"
    assert client.get("/api/notes").headers["X-Cache"] == "HIT"
    client.post("/api/notes", json={"text": "new"})
    assert client.get("/api/notes").headers["X-Cache"] == "MISS"


def test_rejects_bad_input(client):
    assert client.post("/api/notes", json={}).status_code == 400
```

```bash
cd ~/notes-stack
docker compose -f compose.test.yaml up -d --wait     # --wait = until healthy | সুস্থ হওয়া পর্যন্ত
(cd api && pytest tests/ -v)
docker compose -f compose.test.yaml down
```

## 🛠️ Hands-on Lab 4: Lint + Smoke Test | হাতে-কলমে ৪: লিন্ট + স্মোক টেস্ট

```bash
cd ~/notes-stack/api && ruff check . && ruff format --check .
```

`scripts/smoke.sh`: run right after every deploy | প্রতিটি ডিপ্লয়ের পর চালান:
```bash
#!/bin/bash
set -euo pipefail
BASE="${1:-http://localhost:8080}"
check() { local code; code=$(curl -s -o /dev/null -w "%{http_code}" "$BASE$1"); [ "$code" = "$2" ] && echo "✅ $1 → $code" || { echo "❌ $1 → $code (want $2)"; exit 1; }; }
check /health 200
check /api/notes 200
check / 200
echo "🎉 Smoke test passed for $BASE"
```

Add to the `Makefile` | Makefile-এ যোগ করুন:
```makefile
.PHONY: lint test-unit test-int test smoke
lint:        ## Lint code & Dockerfiles | লিন্ট
	cd api && ruff check . && ruff format --check .
	docker run --rm -i hadolint/hadolint < api/Dockerfile
test-unit:   ## Unit tests | ইউনিট টেস্ট
	cd api && SKIP_DB_INIT=1 pytest tests/test_unit.py -q
test-int:    ## Integration tests with real containers | ইন্টিগ্রেশন টেস্ট
	docker compose -f compose.test.yaml up -d --wait
	cd api && pytest tests/test_integration.py -q ; status=$$?; cd .. ; docker compose -f compose.test.yaml down ; exit $$status
test: lint test-unit test-int   ## Everything CI will run | CI যা চালাবে
smoke:       ## Smoke test a running stack | স্মোক টেস্ট
	bash scripts/smoke.sh
```

```bash
make test        # 🟢 this is exactly what your CI pipeline will run in Month 3
make up && make smoke
```

---

## ✅ Exercises | অনুশীলন

1. Raise unit test coverage of `app.py` to 80%+. Which lines are hard to cover and why? | কভারেজ ৮০%+ করুন।
2. Write an integration test proving the API still works when Redis is down (stop the cache container inside the test). | Redis বন্ধ থাকলেও API কাজ করে প্রমাণ করুন।
3. Break `validate_note` on purpose and confirm `make test` fails with a non-zero exit code. | ইচ্ছাকৃত ভুল করে দেখুন টেস্ট ফেল করে।
4. Write a Playwright E2E test that adds a note via the UI (optional, advanced). | Playwright দিয়ে E2E টেস্ট (ঐচ্ছিক)।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Explain the test pyramid. Why more unit tests than E2E tests? | টেস্ট পিরামিড ব্যাখ্যা করুন।
2. Unit vs integration vs smoke test? | তিনটির পার্থক্য?
3. How do you run integration tests that need a database in CI? | CI-তে ডেটাবেসসহ ইন্টিগ্রেশন টেস্ট কীভাবে?
4. What does "shift left" mean? | "শিফট লেফট" মানে কী?
5. How do you handle flaky tests? | অনিয়মিত ফেল করা টেস্ট কীভাবে সামলাবেন?

## 📚 Resources | রিসোর্স

- [Martin Fowler: The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [pytest docs](https://docs.pytest.org/)
- [Testcontainers](https://testcontainers.com/)
- [Ruff](https://docs.astral.sh/ruff/)

---

[⬅️ Day 038](day-038-build-tools-versioning.md) | [🏠 Home](../README.md) | [Day 040 ➡️](day-040-month2-project.md)
