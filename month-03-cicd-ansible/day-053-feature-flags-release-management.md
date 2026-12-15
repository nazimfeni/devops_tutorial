# Day 053: Feature Flags & Release Management | দিন ৫৩: ফিচার ফ্ল্যাগ ও রিলিজ ম্যানেজমেন্ট

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 052](day-052-deployment-strategies.md) | [🏠 Home](../README.md) | [Day 054 ➡️](day-054-cd-to-vm.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Separate **deploy** from **release** with feature flags | ফিচার ফ্ল্যাগ দিয়ে deploy ও release আলাদা করা
- Implement flags with percentage rollouts and a kill switch | শতাংশভিত্তিক রোলআউট ও কিল সুইচ
- Automate versioning, changelogs and GitHub Releases (release-please) | স্বয়ংক্রিয় ভার্সনিং, চেঞ্জলগ ও রিলিজ
- Handle hotfixes, rollback vs roll-forward | হটফিক্স, রোলব্যাক বনাম রোল-ফরওয়ার্ড

---

## 🚩 1. Deploy ≠ Release | ডিপ্লয় ≠ রিলিজ

**English:** **Deploy** means putting new code on servers. **Release** means letting users see the new behaviour. A **feature flag** (toggle) is an `if` around new code, controlled at runtime **without redeploying**. Unfinished features can be merged to `main` safely, which is what makes trunk-based development (Day 019) work.

**বাংলা:** **ডিপ্লয়** = নতুন কোড সার্ভারে রাখা। **রিলিজ** = ইউজারদের নতুন আচরণ দেখতে দেওয়া। **ফিচার ফ্ল্যাগ** হলো নতুন কোডের চারপাশে একটি `if`, যা **রিডিপ্লয় ছাড়াই** রানটাইমে নিয়ন্ত্রিত হয়। অসম্পূর্ণ ফিচারও নিরাপদে `main`-এ মার্জ করা যায় — trunk-based development (Day 019) এভাবেই কাজ করে।

```mermaid
flowchart LR
    D["🚀 Monday: deploy v1.5<br/>(flag OFF, users see nothing new)"] --> I["👩‍💻 Tuesday: ON for internal staff"]
    I --> P["🐤 Wednesday: ON for 10% of users"]
    P --> A["🌍 Friday: ON for 100%"]
    P -. "errors ↑" .-> K["🛑 Kill switch: OFF in 1 second<br/>(no redeploy, no rollback)"]
```

| Flag type | Purpose (EN) | উদ্দেশ্য (বাংলা) | Lifetime |
|-----------|--------------|------------------|----------|
| **Release** | Hide unfinished/new features | অসম্পূর্ণ ফিচার লুকানো | Days–weeks, then **delete** |
| **Ops / kill switch** | Turn off expensive or risky features under load | চাপের সময় ফিচার বন্ধ | Long-lived |
| **Experiment** | A/B test business metrics | A/B টেস্ট | Weeks |
| **Permission** | Premium/beta users only | বিশেষ ইউজারদের জন্য | Long-lived |

> ⚠️ **Flag debt:** old release flags clutter code and create untested paths. Give each flag an owner and an expiry date, and remove it after full rollout.
> পুরনো ফ্ল্যাগ কোড জটিল করে — প্রতিটি ফ্ল্যাগের মালিক ও মেয়াদ রাখুন, পূর্ণ রোলআউটের পর মুছে দিন।

---

## 🛠️ Hands-on Lab 1: Flags in the Notes API | হাতে-কলমে ১: Notes API-তে ফ্ল্যাগ

**English:** We'll store flags in **Redis** (already in our stack) so they change instantly for every API replica. New feature: **note search** (`GET /api/notes?q=...`), behind flag `search`.
**বাংলা:** ফ্ল্যাগ রাখব **Redis**-এ (আগে থেকেই স্ট্যাকে আছে), যাতে সব API রেপ্লিকায় সাথে সাথে বদলায়। নতুন ফিচার: **নোট সার্চ**, ফ্ল্যাগ `search`-এর পেছনে।

Add to `api/app.py` | `app.py`-তে যোগ করুন:

```python
import hashlib

def flag_enabled(name: str, user: str = "anonymous") -> bool:
    """Flag value in Redis: 'on', 'off', or a percentage '0'-'100'.
    Redis-এ ফ্ল্যাগের মান: 'on', 'off' বা শতাংশ।"""
    try:
        value = cache.get(f"flag:{name}") or "off"
    except redis.RedisError:
        return False                       # fail safe: new features OFF | নিরাপদ ডিফল্ট
    if value in ("on", "off"):
        return value == "on"
    # Stable bucketing: the same user always gets the same answer | একই ইউজার সবসময় একই ফল
    bucket = int(hashlib.sha256(f"{name}:{user}".encode()).hexdigest(), 16) % 100
    return bucket < int(value)


@app.get("/api/flags/<name>")
def get_flag(name):
    user = request.headers.get("X-User", "anonymous")
    return {"flag": name, "user": user, "enabled": flag_enabled(name, user)}
```

Change `list_notes()` to support search when the flag is on | ফ্ল্যাগ চালু থাকলে সার্চ:

```python
@app.get("/api/notes")
def list_notes():
    q = request.args.get("q")
    user = request.headers.get("X-User", "anonymous")
    if q and flag_enabled("search", user):                       # 🚩 new feature
        with db() as conn:
            rows = conn.execute("SELECT id, text FROM notes WHERE text ILIKE %s ORDER BY id",
                                (f"%{q}%",)).fetchall()
        return jsonify([{"id": r[0], "text": r[1]} for r in rows])
    # ... existing cached listing unchanged | আগের ক্যাশ করা তালিকা অপরিবর্তিত
```

```bash
cd ~/notes-stack && make up
curl -s "localhost:8080/api/notes?q=docker" | jq length          # flag off → ignores q
docker compose exec cache redis-cli SET flag:search on           # ✅ release to everyone
curl -s "localhost:8080/api/notes?q=docker" | jq
docker compose exec cache redis-cli SET flag:search 20           # 🐤 20% of users
for u in alice bob carol dave erin frank gita hasan ira jamal; do
  echo "$u → $(curl -s -H "X-User: $u" localhost:8080/api/flags/search | jq .enabled)"
done
docker compose exec cache redis-cli SET flag:search off          # 🛑 kill switch
```

**Professional tools | পেশাদার টুল:** [OpenFeature](https://openfeature.dev/) (vendor-neutral SDK standard), Unleash and Flagsmith (open source, self-hostable), LaunchDarkly (SaaS). They add targeting rules, audit logs, UIs and SDK caching.

## 📦 2. Release Management | রিলিজ ম্যানেজমেন্ট

**English:** Release management answers: what's in this release, what version is it, who approved it, how do users learn about it, and how do we fix it fast?
**বাংলা:** রিলিজ ম্যানেজমেন্ট উত্তর দেয়: এই রিলিজে কী আছে? কোন ভার্সন? কে অনুমোদন দিল? ইউজাররা কীভাবে জানবে? দ্রুত কীভাবে ঠিক করব?

### Automate it with release-please | release-please দিয়ে অটোমেট

```mermaid
flowchart LR
    C["feat: add search<br/>fix: empty note crash"] -- "merged to main" --> RP["🤖 release-please<br/>opens/updates a Release PR"]
    RP --> PR["📄 PR: chore(main): release 1.3.0<br/>CHANGELOG.md updated"]
    PR -- "you merge it" --> T["🏷️ tag v1.3.0 + GitHub Release"]
    T --> CD["🚀 release.yml: build, approve, deploy prod"]
```

`.github/workflows/release-please.yml`
```yaml
name: release-please
on:
  push:
    branches: [main]
permissions:
  contents: write
  pull-requests: write
jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v4
        with:
          release-type: simple            # keeps version in version.txt + CHANGELOG.md
          token: ${{ secrets.RELEASE_PLEASE_TOKEN }}   # PAT so the created tag triggers other workflows
```

> 💡 Tags created with the default `GITHUB_TOKEN` **don't trigger** other workflows (to prevent loops). Use a fine-grained PAT or GitHub App token so the `v*` tag starts `release.yml`.
> `GITHUB_TOKEN` দিয়ে তৈরি ট্যাগ অন্য ওয়ার্কফ্লো চালায় না — PAT/GitHub App টোকেন ব্যবহার করুন।

**It relies on Conventional Commits (Day 019) | Conventional Commits-এর উপর নির্ভরশীল:**
- `fix:` → PATCH · `feat:` → MINOR · `feat!:` or `BREAKING CHANGE:` → MAJOR

### Good release notes | ভালো রিলিজ নোট

```markdown
## v1.3.0 (2026-12-20)
### ✨ Features
- Search notes with `?q=` (behind flag `search`) (#42)
### 🐛 Fixes
- Empty notes no longer return 500 (#45)
### ⚠️ Upgrade notes
- New env var `SEARCH_LIMIT` (default 50)
```

## 🚑 3. Hotfixes: Roll Back or Roll Forward? | হটফিক্স: রোলব্যাক না রোল-ফরওয়ার্ড?

| | **Roll back** | **Roll forward** |
|--|---------------|------------------|
| What | Redeploy the previous version (`VERSION=v1.2.0`) | Ship a new fix version (`v1.3.1`) |
| Speed | ⚡ Fastest, already tested | Needs a code change + full pipeline |
| Use when (EN) | Any serious production problem → **stop the bleeding first** | Rollback impossible (irreversible DB migration), or fix is tiny |
| বাংলা | প্রথমে ক্ষতি থামান | রোলব্যাক অসম্ভব হলে |

```mermaid
flowchart TD
    A["🚨 Incident after v1.3.0"] --> B{"Flag-guarded feature?"}
    B -- yes --> C["🛑 Turn flag OFF (seconds)"]
    B -- no --> D{"Previous version compatible<br/>with current DB?"}
    D -- yes --> E["⏪ Roll back to v1.2.0"]
    D -- no --> F["⏩ Hotfix: branch from tag v1.3.0 → fix → v1.3.1"]
    C & E & F --> G["📝 Postmortem (Day 112)"]
```

**Hotfix flow (trunk-based) | হটফিক্স প্রবাহ:**
```bash
git switch -c hotfix/empty-note main      # fix on main first | আগে main-এ ঠিক করুন
# ... fix + test, PR, merge "fix: …" → release-please proposes v1.3.1 → merge → deploy
# If main has moved on with unreleased risky work: branch from the tag instead
git switch -c release/1.3 v1.3.0 && git cherry-pick <fix-sha>   # Day 019
```

---

## ✅ Exercises | অনুশীলন

1. Add an `X-Flags` response header listing enabled flags for the current user. | সক্রিয় ফ্ল্যাগ হেডারে দেখান।
2. Add release-please to `notes-stack`, merge a `feat:` commit and watch it propose `v1.x.0`. | release-please যোগ করে পরীক্ষা করুন।
3. Write a unit test for `flag_enabled` percentages (hint: mock `cache.get`). Check that 20% ≈ 20 of 100 users. | শতাংশের ইউনিট টেস্ট লিখুন।
4. Write your team's "release checklist" (≤ 10 items). | রিলিজ চেকলিস্ট লিখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What's the difference between deploying and releasing? | ডিপ্লয় ও রিলিজের পার্থক্য?
2. What are feature flags? What risks do they introduce? | ফিচার ফ্ল্যাগ কী? ঝুঁকি কী?
3. How do you do a percentage rollout so each user gets a consistent experience? | ইউজারভিত্তিক স্থির শতাংশ রোলআউট কীভাবে?
4. Rollback vs roll-forward: when do you use each? | কখন কোনটা?
5. How do you generate changelogs automatically? | স্বয়ংক্রিয়ভাবে চেঞ্জলগ কীভাবে?

## 📚 Resources | রিসোর্স

- [Martin Fowler: Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
- [OpenFeature](https://openfeature.dev/) · [Unleash](https://www.getunleash.io/)
- [release-please](https://github.com/googleapis/release-please)
- [Keep a Changelog](https://keepachangelog.com/)

---

[⬅️ Day 052](day-052-deployment-strategies.md) | [🏠 Home](../README.md) | [Day 054 ➡️](day-054-cd-to-vm.md)
