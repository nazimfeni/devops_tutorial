# Day 018: GitHub Workflow & Pull Requests | দিন ১৮: গিটহাব ওয়ার্কফ্লো ও পুল রিকোয়েস্ট

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 017](day-017-git-branching-merging.md) | [🏠 Home](../README.md) | [Day 019 ➡️](day-019-git-advanced.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Work with remotes: clone, fetch, pull, push | রিমোট নিয়ে কাজ: clone, fetch, pull, push
- Use the Pull Request (PR) workflow | পুল রিকোয়েস্ট ওয়ার্কফ্লো ব্যবহার
- Do good code reviews | ভালো কোড রিভিউ করা
- Protect branches and use CODEOWNERS, templates and Issues | ব্রাঞ্চ সুরক্ষা, CODEOWNERS, টেমপ্লেট ও ইস্যু
- Contribute to open source with forks | fork দিয়ে ওপেন সোর্সে অবদান

---

## 🌐 1. Working with Remotes | রিমোট নিয়ে কাজ

```mermaid
flowchart LR
    subgraph Local["💻 Your computer | আপনার কম্পিউটার"]
        WD["Working dir"]
        LR["Local repo<br/>main"]
        RT["origin/main<br/>(remote-tracking)"]
    end
    GH["☁️ GitHub<br/>origin"]
    LR -- "git push" --> GH
    GH -- "git fetch" --> RT
    RT -- "git merge / rebase" --> LR
    GH -- "git pull = fetch + merge" --> WD
```

```bash
git clone git@github.com:user/repo.git    # Copy a remote repo | রিমোট রিপো কপি
git remote -v                             # Show remotes | রিমোট দেখুন
git fetch                                 # Download changes, don't merge | ডাউনলোড, মার্জ নয়
git log main..origin/main --oneline       # What's new on remote? | রিমোটে নতুন কী?
git pull                                  # fetch + merge
git pull --rebase                         # fetch + rebase (cleaner history)
git push -u origin feature/x              # Push a new branch | নতুন ব্রাঞ্চ পুশ
```

## 🔁 2. The Pull Request Workflow (GitHub Flow) | পুল রিকোয়েস্ট ওয়ার্কফ্লো

**English:** In a team, nobody pushes directly to `main`. You work on a branch, open a **Pull Request**, CI runs tests automatically, a teammate reviews, and then it is merged. This is called **GitHub Flow**.

**বাংলা:** টিমে কেউ সরাসরি `main`-এ পুশ করে না। আপনি ব্রাঞ্চে কাজ করেন, **পুল রিকোয়েস্ট** খোলেন, CI স্বয়ংক্রিয়ভাবে টেস্ট চালায়, সহকর্মী রিভিউ করেন, তারপর মার্জ হয়। একে বলে **GitHub Flow**।

```mermaid
sequenceDiagram
    participant Dev as 👩‍💻 Developer
    participant GH as ☁️ GitHub
    participant CI as 🤖 CI (Actions)
    participant Rev as 👨‍💻 Reviewer
    Dev->>Dev: git switch -c feature/x, commit
    Dev->>GH: git push + open PR
    GH->>CI: Trigger checks (lint, test)
    CI-->>GH: ✅ All checks passed
    GH->>Rev: Review requested
    Rev-->>GH: 💬 Comments / ✅ Approve
    Dev->>GH: Push fixes (PR updates automatically)
    GH->>GH: Merge to main (squash)
    GH->>CI: Deploy main 🚀
```

### Merge options on GitHub | GitHub-এ মার্জের অপশন

| Option | Result (EN) | ফলাফল (বাংলা) |
|--------|-------------|---------------|
| **Create a merge commit** | Keeps all commits + a merge commit | সব কমিট + মার্জ কমিট |
| **Squash and merge** | All PR commits become 1 commit on main (popular) | সব কমিট মিলে ১টি কমিট (জনপ্রিয়) |
| **Rebase and merge** | Commits replayed linearly | সরলরেখায় কমিট |

## 👀 3. Code Review | কোড রিভিউ

**English, as an author:** Keep PRs small (under ~400 lines). Write a clear description of what changed, why and how to test it. Review your own diff first.
**বাংলা — লেখক হিসেবে:** PR ছোট রাখুন (~৪০০ লাইনের কম)। পরিষ্কার বিবরণ লিখুন: কী, কেন, কীভাবে টেস্ট করবেন। আগে নিজের diff নিজে দেখুন।

**English, as a reviewer:** Be kind and specific. Check correctness, security (secrets? injections?), readability and tests. Use "suggestion" blocks. Approve when it's good enough, not perfect.
**বাংলা — রিভিউয়ার হিসেবে:** ভদ্র ও নির্দিষ্ট হোন। সঠিকতা, নিরাপত্তা (সিক্রেট?), পাঠযোগ্যতা, টেস্ট দেখুন। "suggestion" ব্লক ব্যবহার করুন। যথেষ্ট ভালো হলে অনুমোদন দিন — নিখুঁত হওয়ার দরকার নেই।

## 🛡️ 4. Protecting `main` | `main` সুরক্ষা

**GitHub → Settings → Branches (or Rulesets) → Add rule for `main`:**

- ✅ Require a pull request before merging | মার্জের আগে PR বাধ্যতামূলক
- ✅ Require approvals (1+) | অন্তত ১ জনের অনুমোদন
- ✅ Require status checks to pass (CI) | CI পাস বাধ্যতামূলক
- ✅ Block force pushes | ফোর্স পুশ বন্ধ
- ✅ Require conversation resolution | সব কমেন্ট সমাধান বাধ্যতামূলক

### CODEOWNERS | কোড-মালিক

`.github/CODEOWNERS`, which automatically requests reviews from the right people | স্বয়ংক্রিয়ভাবে সঠিক রিভিউয়ার যুক্ত করে:
```text
*               @team-lead
/terraform/     @infra-team
/.github/       @devops-team
*.sh            @alice
```

### PR template | PR টেমপ্লেট

`.github/pull_request_template.md`
```markdown
## What | কী পরিবর্তন
<!-- Short description -->

## Why | কেন
<!-- Link issue: Closes #12 -->

## How to test | কীভাবে টেস্ট করবেন
- [ ] Ran `shellcheck`
- [ ] Tested locally

## Checklist
- [ ] No secrets committed | কোনো সিক্রেট নেই
- [ ] Docs updated | ডকুমেন্টেশন আপডেট
```

## 📋 5. Issues & Projects | ইস্যু ও প্রজেক্ট

**English:** Track work with **Issues** (bugs, tasks), labels and milestones. Link a PR to an issue with `Closes #12` in the PR description, and the issue closes automatically when the PR merges. **GitHub Projects** gives you a Kanban board.
**বাংলা:** **Issues** দিয়ে কাজ ট্র্যাক করুন (বাগ, টাস্ক), লেবেল ও মাইলস্টোনসহ। PR বিবরণে `Closes #12` লিখলে মার্জ হলে ইস্যু স্বয়ংক্রিয়ভাবে বন্ধ হয়। **GitHub Projects** দিয়ে Kanban বোর্ড পাবেন।

## 🍴 6. Fork Workflow (Open Source) | ফর্ক ওয়ার্কফ্লো

```mermaid
flowchart LR
    U["🏛️ upstream<br/>original/repo"] -- "1. Fork (GitHub UI)" --> F["🍴 origin<br/>you/repo"]
    F -- "2. clone" --> L["💻 local"]
    L -- "3. push branch" --> F
    F -- "4. Pull Request" --> U
    U -- "5. git fetch upstream<br/>(stay in sync)" --> L
```

```bash
git clone git@github.com:YOU/repo.git && cd repo
git remote add upstream https://github.com/ORIGINAL/repo.git
git fetch upstream
git switch -c fix/typo upstream/main
# ... edit, commit ...
git push -u origin fix/typo      # then open PR on GitHub
```

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

**Option A: GitHub CLI (`gh`), the fast way | দ্রুত পদ্ধতি:**

```bash
# Install: https://cli.github.com
gh auth login
cd ~/devops-scripts
git switch -c feature/disk-alert
echo 'df -h | awk "NR>1 && \$5+0 > 80"' > disk-alert.sh
git add disk-alert.sh && git commit -m "Add disk alert one-liner"
git push -u origin feature/disk-alert
gh pr create --title "Add disk alert script" --body "Alerts when disk > 80%. Closes #1"
gh pr list
gh pr view --web                 # open in browser | ব্রাউজারে খুলুন
gh pr merge --squash --delete-branch
git switch main && git pull
```

**Option B: GitHub web UI | ওয়েব UI:** push a branch, then click **"Compare & pull request"**, fill in the template, review the "Files changed" tab, then **Squash and merge**.

**Then | তারপর:**
1. Add branch protection to `main` in your repo. | `main`-এ ব্রাঞ্চ প্রোটেকশন দিন।
2. Try `git push origin main` directly. It should be **rejected** ✅. | সরাসরি পুশ চেষ্টা করুন — প্রত্যাখ্যাত হবে।
3. Add the PR template and CODEOWNERS files. | PR টেমপ্লেট ও CODEOWNERS যোগ করুন।

---

## ✅ Exercises | অনুশীলন

1. Create an Issue "Add log rotation", open a PR that fixes it, and close it using `Closes #N`. | ইস্যু তৈরি করে PR দিয়ে বন্ধ করুন।
2. Ask a friend to review your PR, or review your own using comments and a "suggestion". | বন্ধুকে দিয়ে PR রিভিউ করান।
3. Fork [firstcontributions/first-contributions](https://github.com/firstcontributions/first-contributions) and make your first open-source PR! | প্রথম ওপেন-সোর্স PR দিন!
4. Simulate a teammate: edit a file directly on GitHub, then run `git pull --rebase` locally. | GitHub-এ এডিট করে লোকালি pull --rebase করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. `git fetch` vs `git pull`? | `fetch` ও `pull` এর পার্থক্য?
2. Describe your team's PR / code review process. | আপনার টিমের PR প্রক্রিয়া বর্ণনা করুন।
3. What is branch protection and why use it? | ব্রাঞ্চ প্রোটেকশন কী ও কেন?
4. Squash merge vs merge commit: pros and cons? | স্কোয়াশ মার্জ বনাম মার্জ কমিট?
5. What is a fork and how is it different from a branch? | ফর্ক কী ও ব্রাঞ্চ থেকে কীভাবে আলাদা?

## 📚 Resources | রিসোর্স

- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub CLI manual](https://cli.github.com/manual/)
- [Google: Code Review Developer Guide](https://google.github.io/eng-practices/review/)

---

[⬅️ Day 017](day-017-git-branching-merging.md) | [🏠 Home](../README.md) | [Day 019 ➡️](day-019-git-advanced.md)
