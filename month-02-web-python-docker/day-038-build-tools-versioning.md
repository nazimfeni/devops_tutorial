# Day 038: Build Tools, Artifacts & Semantic Versioning | দিন ৩৮: বিল্ড টুল, আর্টিফ্যাক্ট ও সিমান্টিক ভার্সনিং

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 037](day-037-project-3tier-app.md) | [🏠 Home](../README.md) | [Day 039 ➡️](day-039-testing-in-devops.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand what "build" means for different languages | বিভিন্ন ভাষায় "বিল্ড" মানে কী
- Know the common build tools and lock files | কমন বিল্ড টুল ও লক ফাইল
- Understand artifacts and reproducible builds | আর্টিফ্যাক্ট ও পুনরুৎপাদনযোগ্য বিল্ড
- Version software with SemVer and embed version info in images | SemVer ভার্সনিং ও ইমেজে ভার্সন তথ্য

---

## 🔨 1. What is a "Build"? | "বিল্ড" কী?

**English:** A build turns **source code** into something runnable and shippable, an **artifact**. As a DevOps engineer you'll write CI pipelines for many languages, so you need to know how each one builds.
**বাংলা:** বিল্ড **সোর্স কোডকে** চালানো ও পাঠানোর যোগ্য কিছুতে — একটি **আর্টিফ্যাক্টে** — রূপান্তর করে। DevOps ইঞ্জিনিয়ার হিসেবে অনেক ভাষার CI পাইপলাইন লিখবেন, তাই প্রতিটি কীভাবে বিল্ড হয় জানা দরকার।

```mermaid
flowchart LR
    S["📄 Source code"] --> D["📦 Resolve dependencies<br/>(lock file)"] --> C["⚙️ Compile / bundle"] --> T["🧪 Test"] --> A["🎁 Artifact<br/>.jar / binary / wheel / image"]
    A --> R["🏪 Artifact repository<br/>Nexus / Artifactory / registry"]
```

| Language | Build tool | Dependency file | Lock file | Artifact |
|----------|-----------|-----------------|-----------|----------|
| **Python** | pip / poetry / uv | `pyproject.toml`, `requirements.in` | `requirements.txt` (pinned), `poetry.lock`, `uv.lock` | wheel `.whl` |
| **JavaScript/TS** | npm / yarn / pnpm | `package.json` | `package-lock.json` | bundle `dist/` |
| **Java** | Maven / Gradle | `pom.xml` / `build.gradle` | (versions in pom) | `.jar` / `.war` |
| **Go** | `go build` | `go.mod` | `go.sum` | single binary |
| **.NET** | `dotnet` | `.csproj` | `packages.lock.json` | `.dll` |
| **Any** | Docker | `Dockerfile` | base image digest | **container image** |

### Common commands for CI | CI-এর কমন কমান্ড

```bash
# Node.js: `npm ci` (not `npm install`) uses the lock file exactly | লক ফাইল হুবহু মেনে চলে
npm ci && npm test && npm run build

# Java (Maven)
mvn -B clean verify              # compile + test + package → target/app.jar
mvn -B package -DskipTests

# Go
go test ./... && CGO_ENABLED=0 go build -o app .

# Python
pip install -r requirements.txt && pytest && python -m build   # → dist/*.whl
```

## 🔒 2. Lock Files & Reproducible Builds | লক ফাইল ও পুনরুৎপাদনযোগ্য বিল্ড

**English:** `flask>=3` today may install 3.1. Next month it may install 3.2 with a breaking change, and your build breaks without any change to your code. **Lock files pin exact versions** (and hashes) so every build, on every machine, is identical. Always commit lock files.

**বাংলা:** `flask>=3` আজ 3.1 ইনস্টল করে, পরের মাসে হয়তো ভাঙন-সহ 3.2 — আপনার কোড না বদলালেও বিল্ড ভেঙে যায়। **লক ফাইল সঠিক ভার্সন** (ও হ্যাশ) নির্দিষ্ট করে, তাই প্রতিটি মেশিনে প্রতিটি বিল্ড একই হয়। লক ফাইল সবসময় কমিট করুন।

**Python with pip-tools | pip-tools দিয়ে পাইথন:**

```bash
pip install pip-tools
cat > requirements.in <<'EOF'
flask
gunicorn
psycopg[binary]
redis
EOF
pip-compile --generate-hashes requirements.in      # → requirements.txt with exact versions + hashes
pip install --require-hashes -r requirements.txt   # tamper-proof install | টেম্পার-প্রুফ
```

**Reproducibility checklist | পুনরুৎপাদনযোগ্যতার চেকলিস্ট:**
- ✅ Lock files committed | লক ফাইল কমিট
- ✅ Base images pinned (`python:3.12.7-slim` or `@sha256:...`) | বেস ইমেজ পিন
- ✅ Build tools pinned in CI (Node 20.x, JDK 21) | বিল্ড টুল পিন
- ✅ Build in containers/CI, not on someone's laptop | ল্যাপটপে নয়, CI-তে বিল্ড
- ✅ **Build once, deploy many**: the same artifact goes to dev → staging → prod | একবার বিল্ড, বারবার ডিপ্লয়

```mermaid
flowchart LR
    B["🔨 Build ONCE<br/>notes-api:1.4.0"] --> D["🧪 dev"]
    B --> S["🎭 staging"]
    B --> P["🚀 prod"]
    X["❌ Rebuilding per environment<br/>= prod runs untested bits"]
```

## 🏷️ 3. Semantic Versioning in Practice | বাস্তবে SemVer

Recap from Day 019: `MAJOR.MINOR.PATCH`. | Day 019-এর পুনরালোচনা।

| Change | Commit type | Version bump |
|--------|-------------|--------------|
| Bug fix | `fix: handle empty note` | `1.4.0 → 1.4.1` |
| New feature | `feat: add note tags` | `1.4.1 → 1.5.0` |
| Breaking API change | `feat!: rename /api/notes to /api/v2/notes` | `1.5.0 → 2.0.0` |
| Pre-release | — | `2.0.0-rc.1` |

**English:** Where does the version live? Pick **one source of truth**. A common one is the **Git tag** (`v1.5.0`): CI reads it and stamps it on every artifact.
**বাংলা:** ভার্সন কোথায় থাকবে? **একটিই উৎস** বেছে নিন — কমন হলো **Git ট্যাগ** (`v1.5.0`); CI সেটি পড়ে প্রতিটি আর্টিফ্যাক্টে বসায়।

```bash
git describe --tags --always --dirty     # e.g. v1.4.0-3-ga1b2c3d-dirty
#                                          tag   commits-since  sha  uncommitted changes
```

## 🧾 4. Embed Version Info in Images | ইমেজে ভার্সন তথ্য

**English:** When something breaks at 3 AM, you must know **exactly** what's running. Stamp version, commit and build time into the image as OCI labels **and** expose them in the app.
**বাংলা:** রাত ৩টায় কিছু ভাঙলে ঠিক কী চলছে **নিশ্চিতভাবে** জানতে হবে। ভার্সন, কমিট ও বিল্ড-টাইম OCI লেবেল হিসেবে ইমেজে বসান **এবং** অ্যাপে দেখান।

Add to `api/Dockerfile` (runtime stage) | রানটাইম স্টেজে যোগ করুন:
```dockerfile
ARG VERSION=dev
ARG GIT_SHA=unknown
ARG BUILD_DATE=unknown
LABEL org.opencontainers.image.title="notes-api" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      org.opencontainers.image.created="${BUILD_DATE}" \
      org.opencontainers.image.source="https://github.com/<you>/notes-stack"
ENV APP_VERSION=${VERSION} GIT_SHA=${GIT_SHA}
```

Add to `api/app.py` | `app.py`-তে যোগ করুন:
```python
@app.get("/version")
def version():
    return {"version": os.getenv("APP_VERSION", "dev"), "commit": os.getenv("GIT_SHA", "unknown")}
```

---

## 🛠️ Hands-on Lab: Versioned Builds with Make | হাতে-কলমে: Make দিয়ে ভার্সনযুক্ত বিল্ড

Add to the `notes-stack/Makefile` | Makefile-এ যোগ করুন:

```makefile
VERSION    ?= $(shell git describe --tags --always --dirty 2>/dev/null || echo dev)
GIT_SHA    := $(shell git rev-parse --short HEAD 2>/dev/null || echo unknown)
BUILD_DATE := $(shell date -u +%Y-%m-%dT%H:%M:%SZ)
REGISTRY   ?= ghcr.io/<your-github-user>

.PHONY: build-api version
build-api:       ## Build a versioned API image | ভার্সনসহ ইমেজ বিল্ড
	docker build \
	  --build-arg VERSION=$(VERSION) --build-arg GIT_SHA=$(GIT_SHA) --build-arg BUILD_DATE=$(BUILD_DATE) \
	  -t $(REGISTRY)/notes-api:$(VERSION) -t $(REGISTRY)/notes-api:sha-$(GIT_SHA) ./api

version:         ## Print version info | ভার্সন দেখান
	@echo "VERSION=$(VERSION) GIT_SHA=$(GIT_SHA) BUILD_DATE=$(BUILD_DATE)"
```

```bash
cd ~/notes-stack
git add . && git commit -m "feat: add version endpoint and labels"
git tag -a v1.0.0 -m "First release"
make version                         # VERSION=v1.0.0
make build-api
docker inspect ghcr.io/<you>/notes-api:v1.0.0 --format '{{json .Config.Labels}}' | jq
docker run --rm -e DATABASE_URL=postgresql://x:y@nowhere/db ghcr.io/<you>/notes-api:v1.0.0 printenv APP_VERSION

echo "# tweak" >> api/app.py
make version                         # VERSION=v1.0.0-dirty ⚠️ uncommitted changes detected
git checkout api/app.py
```

> 🔜 **Month 3:** a CI pipeline will run exactly these steps on every push and every tag. No laptop builds!
> **মাস ৩:** CI পাইপলাইন প্রতিটি push ও ট্যাগে ঠিক এই ধাপগুলো চালাবে — ল্যাপটপে বিল্ড নয়!

---

## ✅ Exercises | অনুশীলন

1. Convert `api/requirements.txt` to pip-tools (`requirements.in` + hashed lock file) and rebuild the image. | pip-tools-এ রূপান্তর করুন।
2. Create a tiny Node.js app with `npm init -y` and `npm i express`, and explain `package.json` vs `package-lock.json`. | পার্থক্য ব্যাখ্যা করুন।
3. Decide the next version for each: (a) fix typo in API error message; (b) add `GET /api/notes?search=`; (c) remove `/api/notes` in favour of `/api/v2/notes`. | পরের ভার্সন কী হবে?
4. Add `location = /version { proxy_pass http://api:8000/version; }` to `web/nginx.conf` and show the version in the UI footer. | UI-তে ভার্সন দেখান।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is a build artifact? Give examples. | বিল্ড আর্টিফ্যাক্ট কী? উদাহরণ দিন।
2. Why commit lock files? `npm ci` vs `npm install`? | লক ফাইল কেন কমিট করবেন?
3. What does "build once, deploy many" mean, and why is it important? | এর মানে কী ও কেন জরুরি?
4. How do you find which commit is running in production? | প্রোডাকশনে কোন কমিট চলছে কীভাবে জানবেন?
5. Explain SemVer with examples. | উদাহরণসহ SemVer ব্যাখ্যা করুন।

## 📚 Resources | রিসোর্স

- [semver.org](https://semver.org/)
- [OCI image annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md)
- [pip-tools](https://github.com/jazzband/pip-tools) · [uv](https://docs.astral.sh/uv/)
- [reproducible-builds.org](https://reproducible-builds.org/)

---

[⬅️ Day 037](day-037-project-3tier-app.md) | [🏠 Home](../README.md) | [Day 039 ➡️](day-039-testing-in-devops.md)
