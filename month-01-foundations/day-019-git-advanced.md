# Day 019: Advanced Git & Branching Strategies | দিন ১৯: অ্যাডভান্সড গিট ও ব্রাঞ্চিং কৌশল

> 🔵 **Level:** Intermediate → Advanced | **Time:** ~2-3 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 018](day-018-github-workflow.md) | [🏠 Home](../README.md) | [Day 020 ➡️](day-020-month1-project.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Use `stash`, `cherry-pick`, `tag`, `reflog` and `bisect` | দরকারি অ্যাডভান্সড কমান্ড
- Automate checks with Git hooks and pre-commit | Git hook ও pre-commit দিয়ে অটোমেশন
- Compare branching strategies: GitHub Flow, Git Flow, Trunk-Based | ব্রাঞ্চিং কৌশল তুলনা
- Version releases with Semantic Versioning tags | সিমান্টিক ভার্সনিং দিয়ে রিলিজ

---

## 🧰 1. Power Tools | শক্তিশালী টুল

### `git stash`: put work aside | কাজ সাময়িক সরিয়ে রাখা

**English:** You're mid-feature and an urgent bug comes in. Stash your uncommitted changes, fix the bug, then bring them back.
**বাংলা:** ফিচারের মাঝপথে জরুরি বাগ এলো? অসম্পূর্ণ পরিবর্তন stash করুন, বাগ ঠিক করুন, তারপর ফিরিয়ে আনুন।

```bash
git stash push -m "half-done alerts"   # save & clean working dir | সংরক্ষণ
git stash list
git switch main   # ... fix bug, commit ...
git switch -       # back to feature | ফিচারে ফিরে যান
git stash pop      # restore changes | পরিবর্তন ফিরিয়ে আনুন
```

### `git cherry-pick`: copy one commit | একটি কমিট কপি

```bash
# Apply a hotfix commit from main onto the release branch
# main-এর একটি হটফিক্স কমিট release ব্রাঞ্চে প্রয়োগ
git switch release/1.2
git cherry-pick a1b2c3d
```

### `git tag`: mark releases | রিলিজ চিহ্নিত করা

```bash
git tag -a v1.0.0 -m "First stable release"   # annotated tag | অ্যানোটেটেড ট্যাগ
git tag                                       # list
git push origin v1.0.0                        # tags are NOT pushed by default!
git push origin --tags
git checkout v1.0.0                           # view code at that release
```

### `git reflog`: the safety net | নিরাপত্তা জাল

**English:** Did you `reset --hard` and lose commits? `reflog` records **every** position HEAD has been at in the last ~90 days. You can almost always recover.
**বাংলা:** `reset --hard` করে কমিট হারিয়েছেন? `reflog` গত ~৯০ দিনে HEAD যেখানে যেখানে ছিল **সব** রেকর্ড রাখে — প্রায় সবসময় উদ্ধার সম্ভব।

```bash
git reset --hard HEAD~3        # 😱 oops
git reflog                     # find the SHA before the reset | রিসেটের আগের SHA খুঁজুন
git reset --hard HEAD@{1}      # 😌 recovered | উদ্ধার
```

### `git bisect`: find the bad commit | কোন কমিটে বাগ এলো

**English:** Binary search through history to find which commit introduced a bug. With 1000 commits it takes about 10 steps.
**বাংলা:** বাইনারি সার্চ করে খুঁজে বের করে কোন কমিটে বাগ ঢুকেছে — ১০০০ কমিটেও ~১০ ধাপ।

```bash
git bisect start
git bisect bad                 # current version is broken | বর্তমানটা খারাপ
git bisect good v1.0.0         # this version worked | এটা ভালো ছিল
# Git checks out a middle commit → test → mark good/bad → repeat
git bisect run ./test.sh       # 🤖 or automate with a test script!
git bisect reset
```

## 🪝 2. Git Hooks & pre-commit | গিট হুক ও pre-commit

**English:** Hooks are scripts Git runs at certain events (`pre-commit`, `commit-msg`, `pre-push`). Use them to stop bad code **before** it is committed: lint errors, secrets, large files.
**বাংলা:** হুক হলো নির্দিষ্ট ইভেন্টে (`pre-commit`, `commit-msg`, `pre-push`) Git যে স্ক্রিপ্ট চালায়। খারাপ কোড কমিটের **আগেই** আটকাতে ব্যবহার করুন: লিন্ট এরর, সিক্রেট, বড় ফাইল।

```mermaid
flowchart LR
    A["git commit"] --> B{"pre-commit hook<br/>shellcheck, secret scan"}
    B -- "❌ fail" --> C["Commit blocked 🚫<br/>fix & retry"]
    B -- "✅ pass" --> D["Commit created"]
```

**The [pre-commit](https://pre-commit.com) framework (industry standard) | ইন্ডাস্ট্রি স্ট্যান্ডার্ড:**

```bash
pip install pre-commit        # or: sudo apt install pre-commit
```

`.pre-commit-config.yaml`
```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: detect-private-key          # blocks committed SSH/TLS keys 🔑
  - repo: https://github.com/shellcheck-py/shellcheck-py
    rev: v0.10.0.1
    hooks:
      - id: shellcheck
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks                    # blocks API keys & passwords 🔐
```

```bash
pre-commit install                # activate for this repo | রিপোতে চালু
pre-commit run --all-files        # run on everything now | এখনই সব ফাইলে চালান
```

## 🌳 3. Branching Strategies | ব্রাঞ্চিং কৌশল

### GitHub Flow (simple) | সহজ

```mermaid
gitGraph
    commit
    branch feature-a
    commit
    commit
    checkout main
    merge feature-a
    branch feature-b
    commit
    checkout main
    merge feature-b
    commit id: "deploy"
```

### Git Flow (structured, for scheduled releases) | কাঠামোবদ্ধ

```mermaid
gitGraph
    commit id: "v1.0" tag: "v1.0"
    branch develop
    commit
    branch feature/x
    commit
    commit
    checkout develop
    merge feature/x
    branch release/1.1
    commit id: "bump version"
    checkout main
    merge release/1.1 tag: "v1.1"
    checkout develop
    merge release/1.1
```

### Trunk-Based Development (high-performing teams) | উচ্চ-দক্ষ টিম

**English:** Everyone merges small changes into `main` (the trunk) **at least daily**. Short-lived branches (< 1–2 days). Unfinished features hide behind **feature flags**. This needs strong CI and automated tests.
**বাংলা:** সবাই **প্রতিদিন অন্তত একবার** `main`-এ ছোট পরিবর্তন মার্জ করে। ব্রাঞ্চ স্বল্পস্থায়ী (১–২ দিনের কম)। অসম্পূর্ণ ফিচার **ফিচার ফ্ল্যাগ** দিয়ে লুকানো থাকে। শক্তিশালী CI ও অটোমেটেড টেস্ট দরকার।

| Strategy | Best for (EN) | কাদের জন্য (বাংলা) | Complexity |
|----------|---------------|---------------------|------------|
| **GitHub Flow** | Web apps, continuous deployment | ওয়েব অ্যাপ, নিয়মিত ডিপ্লয় | ⭐ Low |
| **Git Flow** | Versioned products, mobile apps, scheduled releases | ভার্সনভিত্তিক প্রোডাক্ট, মোবাইল অ্যাপ | ⭐⭐⭐ High |
| **Trunk-Based** | Mature teams with strong CI, elite DORA performers | পরিপক্ব টিম, শক্তিশালী CI | ⭐⭐ Medium (needs discipline) |

## 🏷️ 4. Semantic Versioning (SemVer) | সিমান্টিক ভার্সনিং

```text
v MAJOR . MINOR . PATCH        e.g.  v2.4.1
    │       │       └─ bug fixes (compatible)       | বাগ ফিক্স
    │       └───────── new features (compatible)    | নতুন ফিচার
    └───────────────── breaking changes             | পুরনো সামঞ্জস্য ভাঙে
```

**English:** With Conventional Commits (`fix:`, `feat:`, `feat!:`) tools like *release-please* or *semantic-release* can bump versions and write changelogs automatically. You'll use them in CI (Month 3).
**বাংলা:** Conventional Commits (`fix:`, `feat:`, `feat!:`) ব্যবহার করলে *release-please* বা *semantic-release* স্বয়ংক্রিয়ভাবে ভার্সন বাড়ায় ও চেঞ্জলগ লেখে — মাস ৩-এ CI-তে ব্যবহার করবেন।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

```bash
cd ~/devops-scripts

# 1. pre-commit with shellcheck + secret detection
cat > .pre-commit-config.yaml <<'EOF'
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: detect-private-key
  - repo: https://github.com/shellcheck-py/shellcheck-py
    rev: v0.10.0.1
    hooks:
      - id: shellcheck
EOF
pre-commit install
echo 'echo $UNQUOTED_VAR' > bad.sh
git add bad.sh && git commit -m "test hook"      # ❌ blocked by shellcheck
echo 'echo "${UNQUOTED_VAR:-}"' > bad.sh
git add bad.sh && git commit -m "Add example script"   # ✅

# 2. Tag a release | রিলিজ ট্যাগ
git tag -a v0.1.0 -m "First toolkit release"
git push origin main --tags

# 3. Reflog rescue | reflog দিয়ে উদ্ধার
git reset --hard HEAD~1
git reflog | head -3
git reset --hard HEAD@{1}

# 4. Bisect demo | bisect ডেমো
for i in 1 2 3 4 5 6 7 8; do echo "v$i" > version.txt; [ $i -eq 6 ] && echo "BUG" >> version.txt; git add version.txt; git commit -qm "version $i"; done
git bisect start HEAD HEAD~8
git bisect run sh -c '! grep -q BUG version.txt'
git bisect reset
```

---

## ✅ Exercises | অনুশীলন

1. Stash work, switch branches, create a fix, and pop the stash back. | stash ব্যবহার করে কাজ করুন।
2. Cherry-pick one commit from a feature branch into `main`. | ফিচার ব্রাঞ্চ থেকে একটি কমিট cherry-pick করুন।
3. Add a `commit-msg` hook that rejects messages shorter than 10 characters. | ছোট কমিট মেসেজ প্রত্যাখ্যানের হুক লিখুন।
4. Which branching strategy would you pick for (a) a startup SaaS, (b) a banking mobile app? Why? | কোন কৌশল বেছে নেবেন এবং কেন?

<details>
<summary>✔️ Solution #3 | সমাধান #৩</summary>

`.git/hooks/commit-msg` (then `chmod +x .git/hooks/commit-msg`)
```bash
#!/bin/bash
MSG=$(head -1 "$1")
if [ ${#MSG} -lt 10 ]; then
  echo "❌ Commit message too short (min 10 chars) | মেসেজ খুব ছোট"
  exit 1
fi
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How would you recover a branch you accidentally deleted? | ভুলে ডিলিট হওয়া ব্রাঞ্চ কীভাবে উদ্ধার করবেন?
2. Compare Git Flow and trunk-based development. | Git Flow ও trunk-based তুলনা করুন।
3. What is `git bisect` used for? | `git bisect` কী কাজে লাগে?
4. How do you prevent secrets from being committed? | সিক্রেট কমিট হওয়া কীভাবে আটকাবেন?
5. Explain semantic versioning. When do you bump MAJOR? | SemVer ব্যাখ্যা করুন।

## 📚 Resources | রিসোর্স

- [pre-commit.com](https://pre-commit.com/)
- [trunkbaseddevelopment.com](https://trunkbaseddevelopment.com/)
- [semver.org](https://semver.org/)
- [Oh Shit, Git!?!](https://ohshitgit.com/): fixes for common Git mistakes

---

[⬅️ Day 018](day-018-github-workflow.md) | [🏠 Home](../README.md) | [Day 020 ➡️](day-020-month1-project.md)
