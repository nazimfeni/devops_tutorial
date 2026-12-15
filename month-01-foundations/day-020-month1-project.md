# Day 020: 🏆 Month 1 Project — DevOps Toolkit Repo | দিন ২০: মাস ১ প্রজেক্ট — DevOps টুলকিট রিপো

> 🔵 **Level:** Intermediate | **Time:** ~4-6 hours (+ weekend) | **লেভেল:** মধ্যম | **সময়:** ~৪-৬ ঘণ্টা (+ সপ্তাহান্ত)

[⬅️ Day 019](day-019-git-advanced.md) | [🏠 Home](../README.md) | [Day 021 ➡️](../month-02-web-python-docker/day-021-nginx-web-servers.md)

---

## 🎉 Congratulations! | অভিনন্দন!

**English:** You finished Month 1! You now know Linux administration, Bash scripting, networking and Git. That's the foundation that every later tool (Docker, Kubernetes, Terraform, CI/CD) is built on. Today you'll create a **portfolio-quality GitHub repository** that shows recruiters these skills.

**বাংলা:** আপনি মাস ১ শেষ করেছেন! এখন আপনি Linux অ্যাডমিনিস্ট্রেশন, Bash স্ক্রিপ্টিং, নেটওয়ার্কিং ও Git জানেন — পরের সব টুলের (Docker, Kubernetes, Terraform, CI/CD) ভিত্তি এটাই। আজ আপনি একটি **পোর্টফোলিও-মানের GitHub রিপোজিটরি** তৈরি করবেন যা রিক্রুটারদের আপনার দক্ষতা দেখাবে।

## 🎯 Project Goal | প্রজেক্টের লক্ষ্য

Build **`devops-toolkit`**, a well-organized, documented and protected Git repository of reusable ops scripts, built with a professional workflow.
**`devops-toolkit`** তৈরি করুন — পুনঃব্যবহারযোগ্য অপস স্ক্রিপ্টের একটি সুসংগঠিত, ডকুমেন্টেড ও সুরক্ষিত রিপো, পেশাদার ওয়ার্কফ্লো মেনে।

```mermaid
flowchart TB
    subgraph Repo["📦 devops-toolkit (GitHub)"]
        S1["🩺 healthcheck/<br/>Day 010"]
        S2["💾 backup/<br/>Day 004"]
        S3["📊 log-analyzer/<br/>Day 005"]
        S4["🌐 net-tools/<br/>portcheck, certcheck<br/>Day 012-014"]
        S5["🧰 server-setup/<br/>NEW: bootstrap a server"]
    end
    PC["🪝 pre-commit<br/>shellcheck + gitleaks"] --> Repo
    BP["🛡️ Branch protection<br/>PRs only"] --> Repo
    TAG["🏷️ v1.0.0 release"] --> Repo
```

## 📁 Required Structure | প্রয়োজনীয় কাঠামো

```text
devops-toolkit/
├── README.md                     # overview, usage, screenshots | ব্যবহারবিধি
├── LICENSE
├── .gitignore
├── .pre-commit-config.yaml
├── .github/
│   ├── CODEOWNERS
│   └── pull_request_template.md
├── healthcheck/                  # Day 010
│   ├── healthcheck.sh
│   ├── config.env.example        # example config, no real secrets!
│   └── README.md
├── backup/backup.sh              # Day 004
├── log-analyzer/analyze.sh       # Day 005
├── net-tools/
│   ├── portcheck.sh              # Day 014
│   └── certcheck.sh              # Day 012
└── server-setup/
    └── bootstrap.sh              # 🆕 today
```

---

## 🛠️ Part 1: New Script: `bootstrap.sh` | পর্ব ১: নতুন স্ক্রিপ্ট

**English:** Write a script that prepares a fresh Ubuntu server. This is exactly what you'd do on a new cloud VM, and later you'll replace it with Ansible (Month 3), so you'll appreciate why config management exists.

**বাংলা:** একটি নতুন Ubuntu সার্ভার প্রস্তুত করার স্ক্রিপ্ট লিখুন — নতুন ক্লাউড VM-এ ঠিক এটাই করতে হয়। পরে মাস ৩-এ Ansible দিয়ে এটা প্রতিস্থাপন করবেন — তখন বুঝবেন কনফিগ ম্যানেজমেন্ট কেন দরকার।

**Requirements | প্রয়োজনীয়তা:**

| # | Task (EN) | কাজ (বাংলা) | Skill from |
|---|-----------|-------------|------------|
| 1 | Must run as root, `set -euo pipefail`, `trap` on error | root হিসেবে চলবে, নিরাপদ স্ক্রিপ্টিং | Day 006 |
| 2 | Options: `-u <user>` `-k <pubkey-file>` `-p <ports>` | কমান্ড-লাইন অপশন | Day 006 |
| 3 | Update packages, install `curl git htop ufw fail2ban` | প্যাকেজ আপডেট ও ইনস্টল | Day 007 |
| 4 | Create a sudo user with the given SSH public key | SSH কী সহ sudo ইউজার তৈরি | Day 003, 013 |
| 5 | Harden SSH (no root, no passwords) and validate with `sshd -t` | SSH হার্ডেনিং | Day 013 |
| 6 | Configure ufw: allow SSH + given ports, deny rest | ফায়ারওয়াল কনফিগ | Day 014 |
| 7 | **Idempotent**: running twice must not break anything | দুবার চালালেও কিছু ভাঙবে না | 🆕 |
| 8 | Log everything to `/var/log/bootstrap.log` | সব লগ রাখা | Day 009 |

### 💡 What is Idempotency? | আইডেমপোটেন্সি কী?

**English:** An idempotent script produces the same result no matter how many times you run it. Check before you act: "create user **if it doesn't exist**", "add line **if not present**". This is a core DevOps principle. Ansible, Terraform and Kubernetes are all built around it.

**বাংলা:** আইডেমপোটেন্ট স্ক্রিপ্ট যতবারই চালান, ফলাফল একই থাকে। কাজের আগে চেক করুন: "ইউজার **না থাকলে** তৈরি করো", "লাইন **না থাকলে** যোগ করো"। এটি DevOps-এর একটি মূল নীতি — Ansible, Terraform, Kubernetes সবই এর উপর তৈরি।

```bash
# ❌ Not idempotent | আইডেমপোটেন্ট নয়
useradd deploy                              # fails on 2nd run
echo "PermitRootLogin no" >> sshd_config    # duplicates line

# ✅ Idempotent | আইডেমপোটেন্ট
id deploy &>/dev/null || useradd -m -s /bin/bash deploy
grep -q "^PermitRootLogin no" /etc/ssh/sshd_config || echo "PermitRootLogin no" >> /etc/ssh/sshd_config
```

### Starter template | শুরুর টেমপ্লেট

```bash
#!/bin/bash
# bootstrap.sh: prepare a fresh Ubuntu server | নতুন সার্ভার প্রস্তুত
set -euo pipefail

LOG=/var/log/bootstrap.log
USERNAME="deploy"
PUBKEY_FILE=""
PORTS="80,443"

log()  { echo "[$(date '+%F %T')] $*" | tee -a "$LOG"; }
fail() { log "❌ ERROR on line $1"; exit 1; }
trap 'fail $LINENO' ERR

usage() { echo "Usage: sudo $0 -k <pubkey-file> [-u user] [-p 80,443]"; exit 1; }

while getopts ":u:k:p:h" opt; do
  case $opt in
    u) USERNAME=$OPTARG ;;
    k) PUBKEY_FILE=$OPTARG ;;
    p) PORTS=$OPTARG ;;
    *) usage ;;
  esac
done

[ "$EUID" -eq 0 ] || { echo "Run as root"; exit 1; }
[ -f "$PUBKEY_FILE" ] || usage

install_packages() {
  log "📦 Installing packages"
  apt-get update -qq
  DEBIAN_FRONTEND=noninteractive apt-get install -y -qq curl git htop ufw fail2ban
}

create_user() {
  if id "$USERNAME" &>/dev/null; then
    log "👤 User $USERNAME exists, skipping"
  else
    log "👤 Creating $USERNAME"
    useradd -m -s /bin/bash -G sudo "$USERNAME"
  fi
  # TODO: install SSH key into /home/$USERNAME/.ssh/authorized_keys
  #       (mkdir, chmod 700/600, chown, no duplicates!)
}

harden_ssh() {
  log "🔐 Hardening SSH"
  # TODO: write /etc/ssh/sshd_config.d/99-hardening.conf
  #       validate with: sshd -t  → then: systemctl reload ssh
}

setup_firewall() {
  log "🔥 Configuring ufw"
  # TODO: default deny incoming, allow OpenSSH, loop over ${PORTS//,/ }, enable with --force
}

main() {
  install_packages
  create_user
  harden_ssh
  setup_firewall
  log "✅ Bootstrap complete"
}
main
```

> 🧪 **Test safely | নিরাপদে পরীক্ষা:** use a throwaway VM such as [Multipass](https://multipass.run/) (`multipass launch -n test` and `multipass shell test`), a free-tier cloud VM, or a WSL instance you can reset. **Do not** test SSH hardening on your only remote server without a backup session open!

---

## 🛠️ Part 2: Professional Repository Setup | পর্ব ২: পেশাদার রিপো সেটআপ

Do everything through **branches and PRs**, not direct pushes to `main`. | সব কাজ **ব্রাঞ্চ ও PR** দিয়ে করুন।

- [ ] Create the `devops-toolkit` repo with README, MIT license and `.gitignore` | রিপো তৈরি
- [ ] Enable branch protection on `main` (require PR, block force-push) | ব্রাঞ্চ প্রোটেকশন
- [ ] Add `.pre-commit-config.yaml` with shellcheck + gitleaks + detect-private-key | pre-commit
- [ ] Add `CODEOWNERS` and a PR template | CODEOWNERS ও PR টেমপ্লেট
- [ ] Create one **Issue per script**, and one **PR per Issue** (`Closes #N`) | প্রতি স্ক্রিপ্টে ইস্যু ও PR
- [ ] Every script passes `shellcheck` with zero warnings | কোনো shellcheck সতর্কতা নেই
- [ ] Every script supports `-h` (help) | সব স্ক্রিপ্টে `-h`
- [ ] Each folder has a short README with an example | প্রতি ফোল্ডারে README
- [ ] Tag the release `v1.0.0` and create a **GitHub Release** with notes | `v1.0.0` রিলিজ

```bash
gh repo create devops-toolkit --public --clone --license mit
cd devops-toolkit
git switch -c feat/healthcheck
# ... copy files, commit ...
git push -u origin feat/healthcheck
gh pr create --fill
gh pr merge --squash --delete-branch
# ... repeat for each tool ...
git switch main && git pull
git tag -a v1.0.0 -m "DevOps Toolkit v1.0.0"
git push origin v1.0.0
gh release create v1.0.0 --generate-notes
```

## 📝 Part 3: A Great README | পর্ব ৩: চমৎকার README

**English:** Recruiters spend about 30 seconds on your repo. Your README should have: a one-line description, a list of tools with what each does, quick usage examples, a screenshot (the health report HTML!), an architecture diagram (Mermaid) and "What I learned".
**বাংলা:** রিক্রুটাররা রিপোতে ~৩০ সেকেন্ড দেন। README-তে রাখুন: এক লাইনের বিবরণ, প্রতিটি টুলের কাজ, দ্রুত ব্যবহারের উদাহরণ, স্ক্রিনশট (হেলথ রিপোর্ট HTML!), আর্কিটেকচার ডায়াগ্রাম (Mermaid) এবং "যা শিখেছি" অংশ।

---

## ✅ Self-Assessment: Month 1 Checklist | স্ব-মূল্যায়ন: মাস ১ চেকলিস্ট

Can you do these **without looking anything up**? | এগুলো **কিছু না দেখে** করতে পারেন?

- [ ] Navigate the filesystem, find files and search logs with grep/awk | ফাইলসিস্টেম ও লগ সার্চ
- [ ] Explain and set file permissions (`chmod 640`) | পারমিশন
- [ ] Write a Bash script with functions, options, `trap` and exit codes | Bash স্ক্রিপ্ট
- [ ] Create a systemd service and timer | systemd সার্ভিস ও টাইমার
- [ ] Mount a disk and extend an LVM volume | ডিস্ক মাউন্ট ও LVM
- [ ] Diagnose high CPU / memory / disk with the right tools | রিসোর্স সমস্যা নির্ণয়
- [ ] Calculate a subnet (/24, /26) and explain public vs private IPs | সাবনেট গণনা
- [ ] Explain DNS resolution and what happens when you load a URL | DNS ও URL লোড
- [ ] Set up SSH keys, a config file and a jump host | SSH সেটআপ
- [ ] Debug "can't connect" layer by layer | স্তরভিত্তিক ডিবাগ
- [ ] Configure Nginx as a load balancer | Nginx লোড ব্যালান্সার
- [ ] Branch, merge, resolve conflicts, rebase and open PRs | Git ওয়ার্কফ্লো

**English:** If you checked 10+, you're ready for Month 2 🚀. Otherwise, spend the weekend redoing the labs for the unchecked items.
**বাংলা:** ১০টির বেশি টিক দিলে মাস ২-এর জন্য প্রস্তুত 🚀। না হলে সপ্তাহান্তে বাকিগুলোর ল্যাব আবার করুন।

## 🧠 Mock Interview: Month 1 | মক ইন্টারভিউ

1. Walk me through what happens when you type a URL into the browser. | URL টাইপ করলে কী ঘটে?
2. A Linux server is slow. What do you check first? | সার্ভার ধীর — প্রথমে কী দেখবেন?
3. How do you secure a new Linux server exposed to the internet? | নতুন সার্ভার কীভাবে সুরক্ষিত করবেন?
4. What is idempotency and why does it matter? | আইডেমপোটেন্সি কী এবং কেন জরুরি?
5. Merge vs rebase: which do you use, and when? | merge বনাম rebase কখন কোনটা?
6. Your app returns 502. How do you troubleshoot it? | অ্যাপ 502 দিচ্ছে — কীভাবে ট্রাবলশুট করবেন?

## 📣 Share Your Progress | অগ্রগতি শেয়ার করুন

**English:** Post on LinkedIn: "Completed Month 1 of my DevOps journey: Linux, Bash, Networking & Git. Here's my toolkit: <link>". Learning in public builds your network and motivation!
**বাংলা:** LinkedIn-এ পোস্ট করুন — শেখার যাত্রা প্রকাশ্যে শেয়ার করলে নেটওয়ার্ক ও অনুপ্রেরণা দুটোই বাড়ে!

---

## 🔜 Next: Month 2 Preview | পরবর্তী: মাস ২-এর ঝলক

**Web servers, Python automation and Docker.** You'll serve sites with Nginx and HTTPS, automate with Python, and containerize a 3-tier application.
**ওয়েব সার্ভার, পাইথন অটোমেশন ও Docker** — Nginx ও HTTPS দিয়ে সাইট চালাবেন, পাইথনে অটোমেশন করবেন এবং একটি ৩-স্তরের অ্যাপ কন্টেইনারাইজ করবেন।

---

[⬅️ Day 019](day-019-git-advanced.md) | [🏠 Home](../README.md) | [Day 021 ➡️](../month-02-web-python-docker/day-021-nginx-web-servers.md)
