# Day 051: Artifact Repositories (Nexus / Artifactory) | দিন ৫১: আর্টিফ্যাক্ট রিপোজিটরি

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 050](day-050-code-quality-sonarqube.md) | [🏠 Home](../README.md) | [Day 052 ➡️](day-052-deployment-strategies.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand why companies run their own artifact repository | কেন কোম্পানি নিজস্ব আর্টিফ্যাক্ট রিপোজিটরি চালায়
- Know hosted, proxy and group repositories | hosted, proxy ও group রিপোজিটরি
- Run Sonatype Nexus, publish and consume a Python package | Nexus চালিয়ে পাইথন প্যাকেজ প্রকাশ ও ব্যবহার
- Apply promotion and cleanup policies | প্রমোশন ও ক্লিনআপ পলিসি

---

## 📖 1. Why an Artifact Repository? | কেন আর্টিফ্যাক্ট রিপোজিটরি?

**English:** Builds produce **artifacts** (Day 038): wheels, JARs, npm packages, Helm charts, container images, binaries. They also **consume** thousands of public dependencies. An artifact repository is the central, controlled place for both.

**বাংলা:** বিল্ড **আর্টিফ্যাক্ট** তৈরি করে (Day 038): wheel, JAR, npm প্যাকেজ, Helm চার্ট, ইমেজ, বাইনারি — এবং হাজারো পাবলিক ডিপেন্ডেন্সি **ব্যবহার** করে। আর্টিফ্যাক্ট রিপোজিটরি দুটোর জন্যই কেন্দ্রীয়, নিয়ন্ত্রিত জায়গা।

| Problem without it (EN) | এটি ছাড়া সমস্যা (বাংলা) | How a repo manager helps |
|--------------------------|--------------------------|--------------------------|
| PyPI/npm/Docker Hub down or rate-limited → all builds fail | পাবলিক রেজিস্ট্রি বন্ধ হলে সব বিল্ড ফেল | **Proxy cache** keeps copies |
| A package version is deleted upstream (`left-pad`) | আপস্ট্রিমে প্যাকেজ মুছে গেলে | Cached copy stays forever |
| Internal libraries have nowhere to live | ইন্টারনাল লাইব্রেরির জায়গা নেই | **Hosted** private repos |
| No control over what enters the company | কী ঢুকছে নিয়ন্ত্রণ নেই | Firewall/vulnerability policies |
| Slow downloads from abroad | বিদেশ থেকে ধীর ডাউনলোড | Local LAN cache |
| Air-gapped/regulated environments (banks) | ইন্টারনেট-বিচ্ছিন্ন পরিবেশ | Single approved source |

## 🏗️ 2. Repository Types | রিপোজিটরির ধরন

```mermaid
flowchart LR
    DEV["💻 pip / npm / mvn / docker<br/>(one URL)"] --> G["📚 GROUP: pypi-all<br/>single endpoint"]
    G --> H["🏠 HOSTED: pypi-internal<br/>our own packages"]
    G --> P["🔁 PROXY: pypi-proxy<br/>cache of pypi.org"]
    P -- "first request only" --> UP["🌐 pypi.org"]
    CI["🤖 CI publishes"] -- "twine upload" --> H
```

| Type | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|------|--------------|------------------|
| **Hosted** | Store artifacts you publish | নিজেদের প্রকাশিত আর্টিফ্যাক্ট |
| **Proxy** | Cache a remote public registry | পাবলিক রেজিস্ট্রির ক্যাশ |
| **Group** | Combine several repos behind one URL | একাধিক রিপো এক URL-এ |

**Popular tools | জনপ্রিয় টুল:** Sonatype **Nexus** (free OSS edition), JFrog **Artifactory**, GitHub Packages, GitLab Package Registry, AWS CodeArtifact, Harbor (images & Helm).

---

## 🛠️ Hands-on Lab 1: Run Nexus | হাতে-কলমে ১: Nexus চালান

```bash
docker volume create nexus-data
docker run -d --name nexus -p 8081:8081 -v nexus-data:/nexus-data sonatype/nexus3
docker logs -f nexus          # wait for "Started Sonatype Nexus" (~2 min, needs ~2-3 GB RAM)
docker exec nexus cat /nexus-data/admin.password; echo
```

**English:** Open **http://localhost:8081**, sign in as `admin` with that password, complete the wizard (new password; for the lab you may enable anonymous access).
**বাংলা:** **http://localhost:8081** খুলুন, `admin` হিসেবে লগইন করে উইজার্ড সম্পূর্ণ করুন।

**Create repositories | রিপোজিটরি তৈরি** (⚙️ → Repositories → Create repository):

| Recipe | Name | Settings |
|--------|------|----------|
| `pypi (hosted)` | `pypi-internal` | Deployment policy: **Disable redeploy** (immutable versions!) |
| `pypi (proxy)` | `pypi-proxy` | Remote storage: `https://pypi.org/` |
| `pypi (group)` | `pypi-all` | Members: `pypi-internal`, `pypi-proxy` (in that order) |

## 🛠️ Hands-on Lab 2: Publish an Internal Library | হাতে-কলমে ২: ইন্টারনাল লাইব্রেরি প্রকাশ

**English:** Imagine several teams need the same note-text validation. Package it once as `notes-utils`.
**বাংলা:** ধরুন কয়েকটি টিমের একই নোট-ভ্যালিডেশন দরকার — একবার `notes-utils` প্যাকেজ বানান।

```bash
mkdir -p ~/notes-utils/src/notes_utils && cd ~/notes-utils
cat > src/notes_utils/__init__.py <<'EOF'
"""Shared helpers for notes services. | নোট সার্ভিসের শেয়ার্ড হেল্পার।"""
__version__ = "0.1.0"
MAX_NOTE_LENGTH = 500

def validate_note(data):
    if not isinstance(data, dict):
        return "body must be a JSON object"
    text = data.get("text")
    if not isinstance(text, str) or not text.strip():
        return "text is required"
    if len(text) > MAX_NOTE_LENGTH:
        return f"text must be at most {MAX_NOTE_LENGTH} characters"
    return None
EOF
cat > pyproject.toml <<'EOF'
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "notes-utils"
version = "0.1.0"
requires-python = ">=3.10"
description = "Shared helpers for notes services"
EOF

python3 -m venv .venv && source .venv/bin/activate
pip install build twine
python -m build                     # → dist/notes_utils-0.1.0-py3-none-any.whl + .tar.gz
ls dist/

# Publish to the HOSTED repo | hosted রিপোতে প্রকাশ
twine upload --repository-url http://localhost:8081/repository/pypi-internal/ -u admin -p '<password>' dist/*

# Try publishing the same version again | একই ভার্সন আবার প্রকাশের চেষ্টা
twine upload --repository-url http://localhost:8081/repository/pypi-internal/ -u admin -p '<password>' dist/*
# ❌ 400: redeploy disabled. Good! Versions are immutable. | ভার্সন অপরিবর্তনীয় ✅
```

### Consume via the GROUP | গ্রুপ দিয়ে ব্যবহার

```bash
deactivate; cd /tmp && python3 -m venv consumer && source consumer/bin/activate
pip install --index-url http://localhost:8081/repository/pypi-all/simple \
            --trusted-host localhost notes-utils flask
#                                         ↑ internal       ↑ public, via the proxy cache
python -c "import notes_utils; print(notes_utils.validate_note({'text': ''}))"
```

**English:** Open **Browse → pypi-proxy** in Nexus. You'll see `flask` and its dependencies cached. Builds now work even if pypi.org is down.
**বাংলা:** Nexus-এ **Browse → pypi-proxy** খুলুন — `flask` ও তার ডিপেন্ডেন্সি ক্যাশ হয়েছে। এখন pypi.org বন্ধ থাকলেও বিল্ড চলবে।

**Make it permanent for a machine/CI | স্থায়ী করুন:** `~/.config/pip/pip.conf`
```ini
[global]
index-url = http://localhost:8081/repository/pypi-all/simple
trusted-host = localhost
```

> In Docker builds: `RUN pip install --index-url "$PIP_INDEX_URL" -r requirements.txt`, passing credentials through a **BuildKit secret** (Day 036), never `ARG`.
> Docker বিল্ডে ক্রেডেনশিয়াল BuildKit secret দিয়ে দিন, `ARG` নয়।

## 🛠️ Hands-on Lab 3: Generic (raw) Artifacts | হাতে-কলমে ৩: সাধারণ আর্টিফ্যাক্ট

Create a `raw (hosted)` repo named `releases`, then | তারপর:
```bash
tar czf notes-stack-v1.0.0.tar.gz -C ~/notes-stack compose.yaml compose.prod.yaml Makefile
curl -u admin:'<password>' --upload-file notes-stack-v1.0.0.tar.gz \
  http://localhost:8081/repository/releases/notes-stack/v1.0.0/notes-stack-v1.0.0.tar.gz
curl -O http://localhost:8081/repository/releases/notes-stack/v1.0.0/notes-stack-v1.0.0.tar.gz
```

## 🤖 4. Publishing from CI | CI থেকে প্রকাশ

```yaml
# GitHub Actions: publish on tag | ট্যাগে প্রকাশ
publish:
  if: startsWith(github.ref, 'refs/tags/v')
  runs-on: ubuntu-latest           # (Nexus must be reachable from the runner: self-hosted runner or public URL)
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with: { python-version: "3.12" }
    - run: pip install build twine && python -m build
    - run: twine upload --repository-url "$NEXUS_URL/repository/pypi-internal/" dist/*
      env:
        NEXUS_URL: ${{ vars.NEXUS_URL }}
        TWINE_USERNAME: ${{ secrets.NEXUS_USER }}
        TWINE_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}
```

## 🚀 5. Promotion & Cleanup | প্রমোশন ও ক্লিনআপ

```mermaid
flowchart LR
    B["🔨 CI build"] --> S["📦 *-snapshots / dev repo<br/>every commit, auto-cleaned after 14 days"]
    S -- "tests pass in staging" --> R["🏷️ *-releases repo<br/>immutable, kept long-term"]
    R --> P["🚀 Production pulls only from releases"]
```

| Policy | Why (EN) | কেন (বাংলা) |
|--------|----------|-------------|
| **Immutable releases** (disable redeploy) | `1.2.0` must always mean the same bytes | একই ভার্সন সবসময় একই বাইট |
| **Cleanup policies** (Nexus: Tasks + Cleanup) | Snapshots/dev builds fill disks fast | ডিস্ক দ্রুত ভরে যায় |
| **Promotion** (copy, don't rebuild) | "Build once, deploy many" (Day 038) | একবার বিল্ড |
| **Dedicated CI user** with publish-only rights | Least privilege | ন্যূনতম অধিকার |
| **Back up** the blob store | The repo is now critical infrastructure | এটি এখন গুরুত্বপূর্ণ অবকাঠামো |

---

## ✅ Exercises | অনুশীলন

1. Make `notes-stack/api` depend on `notes-utils==0.1.0` from Nexus and remove the duplicated `validate_note`. | API-তে `notes-utils` ব্যবহার করুন।
2. Create a `docker (proxy)` repo for Docker Hub on its own HTTP port (e.g. 8082) and pull `alpine` through it. | Docker Hub-এর প্রক্সি তৈরি করুন।
3. Create a cleanup policy that deletes components not downloaded for 30 days, attach it to `pypi-proxy`. | ক্লিনআপ পলিসি তৈরি করুন।
4. Compare Nexus with GitHub Packages. When is each the better choice? | তুলনা করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Why use an artifact repository like Nexus or Artifactory? | কেন Nexus/Artifactory?
2. Hosted vs proxy vs group repository? | তিনটির পার্থক্য?
3. Why should release artifacts be immutable? | রিলিজ আর্টিফ্যাক্ট কেন অপরিবর্তনীয়?
4. What is artifact promotion? | আর্টিফ্যাক্ট প্রমোশন কী?
5. How do you protect builds from public registry outages? | পাবলিক রেজিস্ট্রি বন্ধ হলে বিল্ড কীভাবে রক্ষা করবেন?

## 📚 Resources | রিসোর্স

- [Sonatype Nexus Repository docs](https://help.sonatype.com/en/sonatype-nexus-repository.html)
- [JFrog Artifactory](https://jfrog.com/artifactory/)
- [Python Packaging User Guide](https://packaging.python.org/en/latest/tutorials/packaging-projects/)

---

[⬅️ Day 050](day-050-code-quality-sonarqube.md) | [🏠 Home](../README.md) | [Day 052 ➡️](day-052-deployment-strategies.md)
