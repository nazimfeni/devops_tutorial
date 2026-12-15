# Day 016: Git Fundamentals | দিন ১৬: গিট এর মূল বিষয়

> 🟢 **Level:** Beginner | **Time:** ~2 hours | **লেভেল:** শুরু | **সময়:** ~২ ঘণ্টা

[⬅️ Day 015](day-015-load-balancers-proxies.md) | [🏠 Home](../README.md) | [Day 017 ➡️](day-017-git-branching-merging.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand version control and why Git is everywhere | ভার্সন কন্ট্রোল ও Git কেন সর্বত্র
- Understand the three areas: working dir, staging, repository | তিনটি এলাকা বোঝা
- Use `init`, `add`, `commit`, `status`, `log`, `diff` | মূল কমান্ডগুলো ব্যবহার
- Undo mistakes safely and use `.gitignore` | নিরাপদে ভুল সংশোধন ও `.gitignore`

---

## 📖 1. What is Version Control? | ভার্সন কন্ট্রোল কী?

**English:** Without version control you end up with `final.sh`, `final_v2.sh`, `final_REAL.sh`... **Git** records every change: who changed what, when and why. You can go back in time, work in parallel with others and review changes. In DevOps, **everything** goes in Git: app code, scripts, Dockerfiles, Terraform, Kubernetes YAML and pipelines. This is the foundation of **GitOps** (Month 5).

**বাংলা:** ভার্সন কন্ট্রোল ছাড়া ফাইলের নাম হয় `final.sh`, `final_v2.sh`, `final_REAL.sh`... **Git** প্রতিটি পরিবর্তন রেকর্ড করে — কে, কী, কখন ও কেন বদলেছে। আগের অবস্থায় ফেরা যায়, অন্যদের সাথে সমান্তরালে কাজ করা যায়, পরিবর্তন রিভিউ করা যায়। DevOps-এ **সবকিছু** Git-এ থাকে: কোড, স্ক্রিপ্ট, Dockerfile, Terraform, Kubernetes YAML, পাইপলাইন — এটাই **GitOps**-এর ভিত্তি (মাস ৫)।

**Git vs GitHub | গিট বনাম গিটহাব:** Git is the tool (on your computer). GitHub/GitLab/Bitbucket are websites that host Git repositories and add collaboration features.
Git হলো টুল (আপনার কম্পিউটারে); GitHub/GitLab হলো Git রিপো হোস্ট করার ওয়েবসাইট।

## 🗂️ 2. The Three Areas | তিনটি এলাকা

```mermaid
flowchart LR
    W["📝 Working Directory<br/>your files<br/>আপনার ফাইল"] -- "git add" --> S["📋 Staging Area (Index)<br/>next commit preview<br/>পরের কমিটের প্রস্তুতি"]
    S -- "git commit" --> R["🗄️ Local Repository (.git)<br/>permanent history<br/>স্থায়ী ইতিহাস"]
    R -- "git push" --> GH["☁️ Remote (GitHub)"]
    GH -- "git pull / clone" --> W
    R -- "git restore / checkout" --> W
```

**English:** The staging area lets you choose **exactly** which changes go into a commit, so each commit is small and focused.
**বাংলা:** স্টেজিং এরিয়া দিয়ে ঠিক কোন পরিবর্তনগুলো কমিটে যাবে তা বেছে নেওয়া যায় — ফলে প্রতিটি কমিট ছোট ও নির্দিষ্ট হয়।

## 🔐 3. What is a Commit? | কমিট কী?

**English:** A commit is a **snapshot** of your project with an ID (SHA hash like `a1b2c3d`), an author, a date, a message and a pointer to its parent commit. Commits form a chain, which is the history.
**বাংলা:** কমিট হলো প্রজেক্টের একটি **স্ন্যাপশট** — একটি ID (SHA হ্যাশ যেমন `a1b2c3d`), লেখক, তারিখ, মেসেজ ও আগের কমিটের পয়েন্টারসহ। কমিটগুলো মিলে চেইন তৈরি হয় — এটাই ইতিহাস।

```mermaid
gitGraph
    commit id: "Initial commit"
    commit id: "Add backup script"
    commit id: "Fix disk check"
    commit id: "Add README"
```

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: One-time setup | একবারের সেটআপ

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"   # or nano / vim
git config --list
```

### Step 2: Create a repository | রিপোজিটরি তৈরি

```bash
mkdir ~/devops-scripts && cd ~/devops-scripts
git init
ls -la                    # see the hidden .git folder | লুকানো .git ফোল্ডার
git status
```

### Step 3: First commits | প্রথম কমিট

```bash
echo "# DevOps Scripts" > README.md
cp ~/backup.sh . 2>/dev/null || echo 'echo backup' > backup.sh
git status                     # untracked files (red) | ট্র্যাক হয়নি
git add README.md
git status                     # staged (green) | স্টেজড
git commit -m "Add README"
git add backup.sh
git commit -m "Add backup script"
git log --oneline
```

### Step 4: See changes | পরিবর্তন দেখা

```bash
echo "Scripts for my DevOps journey" >> README.md
git diff                       # unstaged changes | আনস্টেজড পরিবর্তন
git add README.md
git diff --staged              # staged changes | স্টেজড পরিবর্তন
git commit -m "Describe repo purpose"

git log --oneline --graph --all
git show HEAD                  # last commit details | সর্বশেষ কমিটের বিস্তারিত
git blame README.md            # who wrote each line | কে কোন লাইন লিখেছে
```

### Step 5: .gitignore | .gitignore

**English:** Some files must **never** be committed: secrets, logs, build output, dependencies.
**বাংলা:** কিছু ফাইল **কখনো** কমিট করা যাবে না: সিক্রেট, লগ, বিল্ড আউটপুট, ডিপেন্ডেন্সি।

`.gitignore`
```gitignore
# Secrets | গোপন তথ্য — NEVER COMMIT!
.env
*.pem
*.key
# Logs & temp | লগ ও অস্থায়ী
*.log
tmp/
# Dependencies & builds
node_modules/
__pycache__/
dist/
# Terraform
.terraform/
*.tfstate*
# OS / editor
.DS_Store
.vscode/
```

```bash
echo "SECRET=abc" > .env
git status          # .env is NOT shown ✅
git add .gitignore && git commit -m "Add .gitignore"
```

> 🚨 **If you accidentally commit a secret, rotate it immediately** (change the password or key). Deleting it in a new commit does NOT remove it from history!
> ভুল করে সিক্রেট কমিট করলে **সাথে সাথে পরিবর্তন (rotate) করুন** — নতুন কমিটে মুছলেও ইতিহাসে থেকে যায়!

## ↩️ 4. Undoing Things | ভুল সংশোধন

| Situation (EN) | পরিস্থিতি (বাংলা) | Command |
|----------------|-------------------|---------|
| Discard changes in a file | ফাইলের পরিবর্তন বাতিল | `git restore file` |
| Unstage a file | স্টেজ থেকে সরানো | `git restore --staged file` |
| Fix the last commit message | শেষ কমিটের মেসেজ ঠিক করা | `git commit --amend -m "new msg"` |
| Add a forgotten file to last commit | ভুলে যাওয়া ফাইল যোগ | `git add f && git commit --amend --no-edit` |
| Undo a pushed commit safely | পুশ করা কমিট নিরাপদে বাতিল | `git revert <sha>` |
| Undo local commits, keep changes | লোকাল কমিট বাতিল, পরিবর্তন রাখা | `git reset --soft HEAD~1` |
| ⚠️ Throw away local commits & changes | ⚠️ সব মুছে ফেলা | `git reset --hard HEAD~1` |

> **Rule | নিয়ম:** Never rewrite history (`amend`, `reset`, `rebase`) on commits you've already **pushed** to a shared branch. Use `revert` instead.
> শেয়ার্ড ব্রাঞ্চে **পুশ করা** কমিটের ইতিহাস কখনো পরিবর্তন করবেন না — `revert` ব্যবহার করুন।

```bash
echo "oops" >> backup.sh
git restore backup.sh           # gone ✅
git revert HEAD --no-edit       # creates a new "undo" commit
git log --oneline
```

## ☁️ 5. Push to GitHub | GitHub-এ পুশ

```bash
# 1. Create an EMPTY repo "devops-scripts" on github.com (no README)
# 2. Connect & push (uses the SSH key from Day 013) | SSH কী দিয়ে
git remote add origin git@github.com:<your-username>/devops-scripts.git
git push -u origin main
git remote -v
```

## ✍️ 6. Good Commit Messages | ভালো কমিট মেসেজ

```text
❌ "update"   ❌ "fix stuff"   ❌ "asdf"
✅ "Add disk usage alert to healthcheck"
✅ "Fix backup script failing when folder has spaces"
✅ feat: add webhook alerts      (Conventional Commits style)
✅ fix: handle missing config file
```

**English:** Use the imperative mood ("Add", not "Added"), keep the subject under about 50 characters, and explain **why** in the body when needed.
**বাংলা:** আদেশসূচক ভাষা ব্যবহার করুন ("Add", "Added" নয়), বিষয় ~৫০ অক্ষরের মধ্যে রাখুন, প্রয়োজনে বডিতে **কেন** ব্যাখ্যা করুন।

---

## ✅ Exercises | অনুশীলন

1. Commit all your scripts from Days 004–010 into `devops-scripts`, one commit per script with a good message. | Day 004–010-এর সব স্ক্রিপ্ট আলাদা কমিটে যোগ করুন।
2. Make a change, stage it, then unstage it. Then make a bad commit and revert it. | স্টেজ/আনস্টেজ ও revert অনুশীলন করুন।
3. Use `git log --author`, `--since="2 days ago"` and `-p`. | বিভিন্ন `git log` অপশন ব্যবহার করুন।
4. Push to GitHub and view the commit history in the browser. | GitHub-এ পুশ করে ব্রাউজারে ইতিহাস দেখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is the staging area and why does Git have it? | স্টেজিং এরিয়া কী এবং কেন?
2. `git revert` vs `git reset`? | `revert` ও `reset` এর পার্থক্য?
3. You committed an AWS key to a public repo. What do you do? | পাবলিক রিপোতে AWS কী কমিট করেছেন — কী করবেন?
4. Git vs GitHub? | Git ও GitHub এর পার্থক্য?

## 📚 Resources | রিসোর্স

- [Pro Git book (free)](https://git-scm.com/book/en/v2)
- [Learn Git Branching (interactive)](https://learngitbranching.js.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [gitignore templates](https://github.com/github/gitignore)

---

[⬅️ Day 015](day-015-load-balancers-proxies.md) | [🏠 Home](../README.md) | [Day 017 ➡️](day-017-git-branching-merging.md)
