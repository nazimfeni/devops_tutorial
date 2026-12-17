# Day 007: Packages, systemd & Services | দিন ০৭: প্যাকেজ, systemd ও সার্ভিস

> 🟢 **Level:** Beginner → Intermediate | **Time:** ~2 hours | **লেভেল:** শুরু → মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 006](day-006-advanced-bash.md) | [🏠 Home](../README.md) | [Day 008 ➡️](day-008-disk-storage-lvm.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand how package managers and repositories work | প্যাকেজ ম্যানেজার ও রিপোজিটরি কীভাবে কাজ করে
- Add third-party repositories safely | নিরাপদে থার্ড-পার্টি রিপো যোগ করা
- Write your own systemd service and timer | নিজের systemd সার্ভিস ও টাইমার লেখা
- Read logs with `journalctl` | `journalctl` দিয়ে লগ পড়া

---

## 📦 1. How Package Management Works | প্যাকেজ ম্যানেজমেন্ট কীভাবে কাজ করে

**English:** A **package** is a compressed bundle of a program plus metadata (version, dependencies). A **repository** is a server that hosts packages. The **package manager** (`apt`, `dnf`) downloads packages, verifies their signatures, resolves dependencies and installs them.

**বাংলা:** **প্যাকেজ** হলো একটি প্রোগ্রাম ও তার মেটাডেটা (ভার্সন, ডিপেন্ডেন্সি) এর সংকুচিত বান্ডল। **রিপোজিটরি** হলো প্যাকেজ রাখার সার্ভার। **প্যাকেজ ম্যানেজার** (`apt`, `dnf`) প্যাকেজ ডাউনলোড করে, সিগনেচার যাচাই করে, ডিপেন্ডেন্সি মিলিয়ে ইনস্টল করে।

```mermaid
flowchart LR
    U["👤 sudo apt install nginx"] --> A["apt"]
    A -- "1. read sources" --> L["/etc/apt/sources.list.d/"]
    A -- "2. download index + .deb" --> R["🌐 Repository server"]
    A -- "3. verify GPG signature" --> K["🔑 /etc/apt/keyrings/"]
    A -- "4. install + dependencies" --> D["dpkg → /usr/sbin/nginx"]
```

| Distro family | Package format | Low-level tool | High-level tool |
|---------------|---------------|----------------|-----------------|
| Debian / Ubuntu | `.deb` | `dpkg` | `apt` |
| RHEL / Fedora / Amazon Linux | `.rpm` | `rpm` | `dnf` / `yum` |
| Alpine (Docker images) | `.apk` | — | `apk` |

```bash
apt list --installed | head          # Installed packages | ইনস্টল করা প্যাকেজ
apt show nginx                       # Package details | প্যাকেজের তথ্য
apt-cache policy nginx               # Which version from which repo | কোন রিপো থেকে কোন ভার্সন
dpkg -L nginx                        # Files installed by package | প্যাকেজের ফাইলসমূহ
sudo apt install nginx=1.24.*        # Pin a version | নির্দিষ্ট ভার্সন
sudo apt-mark hold nginx             # Prevent upgrades | আপগ্রেড বন্ধ রাখা
sudo apt autoremove                  # Remove unused deps | অব্যবহৃত ডিপেন্ডেন্সি সরানো
```

## 🔑 2. Adding a Third-Party Repository | থার্ড-পার্টি রিপো যোগ করা

**English:** Many DevOps tools (Docker, Terraform, Kubernetes) provide their own apt repos. The modern, safe way is to store the GPG key in `/etc/apt/keyrings` and reference it with `signed-by`. Here is the example for HashiCorp (Terraform):

**বাংলা:** অনেক DevOps টুল (Docker, Terraform, Kubernetes) নিজস্ব apt রিপো দেয়। আধুনিক ও নিরাপদ পদ্ধতি হলো GPG কী `/etc/apt/keyrings`-এ রেখে `signed-by` দিয়ে উল্লেখ করা। উদাহরণ — HashiCorp (Terraform):

```bash
sudo install -m 0755 -d /etc/apt/keyrings
wget -qO- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/hashicorp.gpg
echo "deb [signed-by=/etc/apt/keyrings/hashicorp.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y terraform
terraform -version
```

> ⚠️ Only add repos from vendors you trust. A repo can install anything as root.
> শুধু বিশ্বস্ত ভেন্ডরের রিপো যোগ করুন — রিপো root হিসেবে যেকোনো কিছু ইনস্টল করতে পারে।

## ⚙️ 3. systemd Deep Dive | systemd গভীরে

**English:** `systemd` is the init system (PID 1). It starts services, restarts them when they crash, manages dependencies between them and collects their logs. Everything it manages is a **unit**: `.service`, `.timer`, `.socket`, `.mount` and others.

**বাংলা:** `systemd` হলো init সিস্টেম (PID 1)। এটি সার্ভিস চালু করে, ক্র্যাশ করলে রিস্টার্ট করে, সার্ভিসগুলোর মধ্যে ডিপেন্ডেন্সি সামলায় এবং লগ সংগ্রহ করে। এটি যা পরিচালনা করে তার প্রতিটি একটি **unit**: `.service`, `.timer`, `.socket`, `.mount` ইত্যাদি।

```mermaid
stateDiagram-v2
    [*] --> inactive
    inactive --> activating: systemctl start
    activating --> active: started OK
    activating --> failed: error
    active --> deactivating: systemctl stop
    deactivating --> inactive
    active --> failed: crash 💥
    failed --> activating: Restart=on-failure 🔁
```

| File location | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|---------------|--------------|------------------|
| `/lib/systemd/system/` | Units installed by packages | প্যাকেজের দেওয়া ইউনিট |
| `/etc/systemd/system/` | **Your** custom units / overrides | **আপনার** নিজের ইউনিট |

---

## 🛠️ Hands-on Lab 1: Run Your Own App as a Service | হাতে-কলমে ১: নিজের অ্যাপকে সার্ভিস বানান

**Step 1: create a tiny app | ছোট একটি অ্যাপ তৈরি:**

```bash
sudo mkdir -p /opt/hello
sudo tee /opt/hello/app.sh > /dev/null <<'EOF'
#!/bin/bash
while true; do
  echo "Hello from my service at $(date)"
  sleep 10
done
EOF
sudo chmod +x /opt/hello/app.sh
```

**Step 2: create the unit file | ইউনিট ফাইল তৈরি:** `/etc/systemd/system/hello.service`

```ini
[Unit]
Description=Hello demo service
After=network.target

[Service]
Type=simple
ExecStart=/opt/hello/app.sh
Restart=on-failure
RestartSec=5
User=nobody
# Environment variables | এনভায়রনমেন্ট ভেরিয়েবল
Environment=APP_ENV=dev

[Install]
WantedBy=multi-user.target
```

**Step 3: start and test | চালু ও পরীক্ষা:**

```bash
sudo systemctl daemon-reload            # Reload unit files | ইউনিট ফাইল রিলোড
sudo systemctl enable --now hello       # Enable at boot + start now | বুটে চালু + এখনই চালু
systemctl status hello
journalctl -u hello -f                  # Watch logs | লগ দেখুন

# Test auto-restart | অটো-রিস্টার্ট পরীক্ষা
sudo kill -9 $(systemctl show -p MainPID --value hello)
sleep 6 && systemctl status hello       # It came back! | আবার চালু হয়ে গেছে!
```

## 🛠️ Hands-on Lab 2: systemd Timer (modern cron) | হাতে-কলমে ২: systemd টাইমার

> 📖 New to cron? Read the [Cron & Crontab guide](../topics/linux/cron-crontab.md) first, including when to use cron vs a timer. | cron নতুন হলে আগে এই গাইডটি পড়ুন।

`/etc/systemd/system/cleanup.service`
```ini
[Unit]
Description=Clean old files in /tmp

[Service]
Type=oneshot
ExecStart=/usr/bin/find /tmp -type f -mtime +3 -delete
```

`/etc/systemd/system/cleanup.timer`
```ini
[Unit]
Description=Run cleanup daily

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cleanup.timer
systemctl list-timers               # See next run time | পরবর্তী রান টাইম দেখুন
```

**English:** Timers are better than cron for services: they log to the journal, can catch up on missed runs (`Persistent=true`) and can depend on other units.
**বাংলা:** টাইমার cron-এর চেয়ে ভালো: journal-এ লগ রাখে, মিস হওয়া রান পরে চালায় (`Persistent=true`), এবং অন্য ইউনিটের উপর নির্ভর করতে পারে।

## 📜 4. journalctl Cheat Sheet | journalctl চিটশিট

```bash
journalctl -u nginx                   # Logs for a unit | নির্দিষ্ট ইউনিটের লগ
journalctl -u nginx --since "1 hour ago"
journalctl -p err -b                  # Errors since last boot | শেষ বুট থেকে এরর
journalctl -f                         # Follow all logs | সব লগ লাইভ
journalctl --disk-usage               # Journal size | জার্নালের আকার
sudo journalctl --vacuum-time=7d      # Keep only 7 days | ৭ দিনের লগ রাখা
systemctl --failed                    # All failed units | সব ফেল হওয়া ইউনিট
```

---

## ✅ Exercises | অনুশীলন

1. Install Docker using Docker's official apt repository (follow [docs.docker.com](https://docs.docker.com/engine/install/ubuntu/)). | Docker-এর অফিসিয়াল রিপো দিয়ে Docker ইনস্টল করুন।
2. Modify `hello.service` to read variables from `/etc/hello.env` (`EnvironmentFile=`). | `EnvironmentFile=` দিয়ে env ফাইল থেকে ভেরিয়েবল পড়ান।
3. Create a timer that runs your Day 004 `backup.sh` every 6 hours. | Day 004-এর ব্যাকআপ স্ক্রিপ্ট প্রতি ৬ ঘণ্টায় চালানোর টাইমার বানান।

<details>
<summary>✔️ Hints | ইঙ্গিত</summary>

- #2: Add `EnvironmentFile=/etc/hello.env` under `[Service]`, then `daemon-reload` and `restart`.
- #3: `OnCalendar=*-*-* 00/6:00:00`. Check with `systemd-analyze calendar "*-*-* 00/6:00:00"`.
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is the difference between `systemctl enable` and `systemctl start`? | `enable` ও `start` এর পার্থক্য?
2. Why do you need `daemon-reload`? | `daemon-reload` কেন লাগে?
3. How does systemd restart a crashed service? | ক্র্যাশ করা সার্ভিস systemd কীভাবে রিস্টার্ট করে?
4. systemd timer vs cron: which do you prefer and why? | systemd টাইমার বনাম cron — কোনটি এবং কেন?
5. How do you prevent a package from being upgraded? | প্যাকেজ আপগ্রেড হওয়া কীভাবে আটকাবেন?

## 📚 Resources | রিসোর্স

- [systemd.service man page](https://www.freedesktop.org/software/systemd/man/systemd.service.html)
- [ArchWiki: systemd](https://wiki.archlinux.org/title/Systemd)

---

[⬅️ Day 006](day-006-advanced-bash.md) | [🏠 Home](../README.md) | [Day 008 ➡️](day-008-disk-storage-lvm.md)
