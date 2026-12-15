# Day 017: Branching, Merging & Rebasing | দিন ১৭: ব্রাঞ্চিং, মার্জিং ও রিবেস

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 016](day-016-git-basics.md) | [🏠 Home](../README.md) | [Day 018 ➡️](day-018-github-workflow.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Create and switch branches | ব্রাঞ্চ তৈরি ও পরিবর্তন
- Merge branches (fast-forward and 3-way) | ব্রাঞ্চ মার্জ (ফাস্ট-ফরওয়ার্ড ও ৩-ওয়ে)
- Resolve merge conflicts confidently | আত্মবিশ্বাসের সাথে কনফ্লিক্ট সমাধান
- Understand rebase and when to use it | রিবেস কী ও কখন ব্যবহার করবেন

---

## 🌿 1. What is a Branch? | ব্রাঞ্চ কী?

**English:** A branch is a **lightweight movable pointer** to a commit. It lets you work on a feature or fix in isolation without breaking `main`. `HEAD` points to the branch you're currently on.

**বাংলা:** ব্রাঞ্চ হলো একটি কমিটের দিকে নির্দেশকারী **হালকা, সরানো যায় এমন পয়েন্টার**। এর মাধ্যমে `main` নষ্ট না করে আলাদাভাবে ফিচার বা ফিক্সে কাজ করা যায়। `HEAD` নির্দেশ করে আপনি বর্তমানে কোন ব্রাঞ্চে আছেন।

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "C: login form"
    commit id: "D: validation"
    checkout main
    commit id: "E: hotfix"
    merge feature/login id: "M: merge"
```

```bash
git branch                       # list | তালিকা
git switch -c feature/alerts     # create + switch | তৈরি ও পরিবর্তন
git switch main                  # switch back | ফিরে যাওয়া
git branch -d feature/alerts     # delete (merged) | ডিলিট
git branch -D feature/alerts     # force delete (unmerged) | জোর করে ডিলিট
```

## 🔀 2. Merging | মার্জিং

### Fast-forward merge | ফাস্ট-ফরওয়ার্ড

**English:** If `main` hasn't changed since you branched, Git just moves the `main` pointer forward. No merge commit is created.
**বাংলা:** ব্রাঞ্চ তৈরির পর `main` না বদলালে Git শুধু `main` পয়েন্টারটি সামনে সরিয়ে দেয় — নতুন মার্জ কমিট হয় না।

```text
Before:  main → B           feature → D (B → C → D)
After:   main → D  (just moved forward | শুধু সামনে সরেছে)
```

### 3-way merge | ৩-ওয়ে মার্জ

**English:** If both branches have new commits, Git combines them using the common ancestor and creates a **merge commit** (M in the diagram above).
**বাংলা:** দুই ব্রাঞ্চেই নতুন কমিট থাকলে Git কমন পূর্বপুরুষ ব্যবহার করে মিলিয়ে একটি **মার্জ কমিট** তৈরি করে (উপরের ডায়াগ্রামে M)।

## 💥 3. Merge Conflicts | মার্জ কনফ্লিক্ট

**English:** A conflict happens when two branches change **the same lines** of the same file. Git can't decide which version is right, so you decide.
**বাংলা:** দুই ব্রাঞ্চ একই ফাইলের **একই লাইন** পরিবর্তন করলে কনফ্লিক্ট হয়। Git ঠিক করতে পারে না কোনটা সঠিক — সিদ্ধান্ত আপনার।

```text
<<<<<<< HEAD
PORT=8080
=======
PORT=9090
>>>>>>> feature/new-port
```

```mermaid
flowchart LR
    A["git merge → CONFLICT"] --> B["Open file, find <<<<<<< markers"]
    B --> C["Edit: keep correct version,<br/>remove markers"]
    C --> D["git add file"]
    D --> E["git commit"]
    A -. "change your mind?" .-> F["git merge --abort"]
```

## 📏 4. Rebase | রিবেস

**English:** `git rebase main` **replays** your branch's commits on top of the latest `main`. The result is a clean, linear history with no merge commits. But it **rewrites** commit IDs.
**বাংলা:** `git rebase main` আপনার ব্রাঞ্চের কমিটগুলোকে সর্বশেষ `main`-এর উপর **আবার বসায়** — ফলে মার্জ কমিট ছাড়া পরিষ্কার, সরলরেখার ইতিহাস। কিন্তু এটি কমিট ID **পুনর্লিখন** করে।

```text
Before rebase | রিবেসের আগে:
main:     A — B — E
feature:       \— C — D

After `git rebase main` (on feature) | রিবেসের পরে:
main:     A — B — E
feature:              \— C' — D'    (new IDs | নতুন ID)
```

| | Merge | Rebase |
|--|-------|--------|
| History | True history, with merge commits | Linear, clean |
| Safe on shared branches? | ✅ Yes | ❌ Only on **your own** unpushed/private branch |
| বাংলা | আসল ইতিহাস রাখে | পরিষ্কার ইতিহাস, কিন্তু শেয়ার্ড ব্রাঞ্চে নয় |

> 🥇 **Golden rule | সোনালি নিয়ম:** Never rebase commits that others have already pulled.
> অন্যরা যে কমিট pull করেছে সেগুলো কখনো রিবেস করবেন না।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Lab 1: Feature branch + fast-forward | ফিচার ব্রাঞ্চ

```bash
cd ~/devops-scripts
git switch -c feature/greeting
echo 'echo "Welcome, $USER"' > greet.sh
git add greet.sh && git commit -m "Add greeting script"
git switch main
git merge feature/greeting          # "Fast-forward"
git log --oneline --graph
git branch -d feature/greeting
```

### Lab 2: Create & resolve a conflict | কনফ্লিক্ট তৈরি ও সমাধান

```bash
echo "PORT=8080" > app.conf
git add app.conf && git commit -m "Add app config"

git switch -c feature/port
sed -i 's/8080/9090/' app.conf
git commit -am "Change port to 9090"

git switch main
sed -i 's/8080/3000/' app.conf
git commit -am "Change port to 3000"

git merge feature/port              # 💥 CONFLICT
git status                          # both modified: app.conf
cat app.conf                        # see the markers | মার্কার দেখুন

# Resolve: choose 9090 | সমাধান: 9090 রাখুন
echo "PORT=9090" > app.conf
git add app.conf
git commit -m "Merge feature/port: use port 9090"
git log --oneline --graph --all
```

> 💡 VS Code shows conflicts with buttons: **Accept Current / Accept Incoming / Accept Both**.
> VS Code-এ বাটন দিয়ে সহজেই কনফ্লিক্ট সমাধান করা যায়।

### Lab 3: Rebase | রিবেস

```bash
git switch -c feature/logging
echo 'log(){ echo "[$(date +%T)] $*"; }' > lib.sh
git add lib.sh && git commit -m "Add logging lib"

git switch main
echo "## Usage" >> README.md && git commit -am "Add usage section"

git switch feature/logging
git rebase main                     # replay on top of latest main
git log --oneline --graph --all     # linear! | সরলরেখা!
git switch main && git merge feature/logging   # fast-forward
```

### Lab 4: Interactive rebase: clean up before sharing | ইন্টারঅ্যাক্টিভ রিবেস

```bash
git switch -c feature/messy
for i in 1 2 3; do echo "step $i" >> notes.txt; git add notes.txt; git commit -m "wip $i"; done
git rebase -i HEAD~3
# In the editor change | এডিটরে পরিবর্তন করুন:
#   pick  abc wip 1      →  pick   abc wip 1
#   pick  def wip 2      →  squash def wip 2
#   pick  ghi wip 3      →  squash ghi wip 3
# Save, then write one good message: "Add setup notes"
git log --oneline     # 3 commits became 1 ✨
```

---

## ✅ Exercises | অনুশীলন

1. Create two branches that edit different files and merge both into `main`. No conflict should happen. Why? | ভিন্ন ফাইল এডিট করা দুটি ব্রাঞ্চ মার্জ করুন — কনফ্লিক্ট হলো না কেন?
2. Create a conflict in a 3-line file where both branches change line 2. Resolve it by keeping both changes. | দুটো পরিবর্তনই রেখে কনফ্লিক্ট সমাধান করুন।
3. Use `git merge --no-ff` and compare the graph with a fast-forward merge. | `--no-ff` দিয়ে মার্জ করে গ্রাফ তুলনা করুন।
4. Play levels 1–8 on [learngitbranching.js.org](https://learngitbranching.js.org/). | ইন্টারঅ্যাক্টিভ গেমটি খেলুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Difference between `git merge` and `git rebase`? | merge ও rebase এর পার্থক্য?
2. What is a fast-forward merge? | ফাস্ট-ফরওয়ার্ড মার্জ কী?
3. How do you resolve a merge conflict? | মার্জ কনফ্লিক্ট কীভাবে সমাধান করবেন?
4. When should you NOT rebase? | কখন রিবেস করা উচিত নয়?
5. What does `HEAD` mean? | `HEAD` মানে কী?

## 📚 Resources | রিসোর্স

- [Atlassian: Merging vs Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
- [Pro Git: Branching](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

---

[⬅️ Day 016](day-016-git-basics.md) | [🏠 Home](../README.md) | [Day 018 ➡️](day-018-github-workflow.md)
