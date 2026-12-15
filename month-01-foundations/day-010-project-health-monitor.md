# Day 010: 🧪 Project — Server Health Monitor | দিন ১০: প্রজেক্ট — সার্ভার হেলথ মনিটর

> 🔵 **Level:** Intermediate | **Time:** ~3-4 hours | **লেভেল:** মধ্যম | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 009](day-009-linux-troubleshooting.md) | [🏠 Home](../README.md) | [Day 011 ➡️](day-011-networking-fundamentals.md)

---

## 🎯 Project Goal | প্রজেক্টের লক্ষ্য

**English:** Combine everything from Weeks 1–2 (Linux, Bash, text processing, systemd, storage and troubleshooting) into a real tool: a **server health monitor**. It checks CPU, memory, disk and services, writes a log, generates an HTML report and sends an alert when thresholds are crossed. It runs automatically every 5 minutes with a systemd timer.

**বাংলা:** সপ্তাহ ১–২ এ যা শিখেছেন (Linux, Bash, টেক্সট প্রসেসিং, systemd, স্টোরেজ, ট্রাবলশুটিং) — সব মিলিয়ে একটি বাস্তব টুল বানান: **সার্ভার হেলথ মনিটর**। এটি CPU, মেমরি, ডিস্ক ও সার্ভিস চেক করবে, লগ লিখবে, HTML রিপোর্ট তৈরি করবে এবং সীমা অতিক্রম করলে অ্যালার্ট পাঠাবে — systemd টাইমারের মাধ্যমে প্রতি ৫ মিনিটে স্বয়ংক্রিয়ভাবে।

## 🏗️ Architecture | আর্কিটেকচার

```mermaid
flowchart LR
    T["⏰ systemd timer<br/>every 5 min"] --> S["🐚 healthcheck.sh"]
    C["⚙️ config.env<br/>thresholds"] --> S
    S --> M1["CPU load"]
    S --> M2["Memory %"]
    S --> M3["Disk %"]
    S --> M4["Services"]
    S --> L["📜 /var/log/healthcheck.log"]
    S --> H["🌐 report.html"]
    S -- "if threshold crossed" --> A["🚨 Alert<br/>(log + webhook)"]
```

## 📁 Project Structure | প্রজেক্ট কাঠামো

```text
health-monitor/
├── healthcheck.sh        # main script | মূল স্ক্রিপ্ট
├── config.env            # thresholds & settings | সেটিংস
├── install.sh            # installs systemd units | ইনস্টলার
├── systemd/
│   ├── healthcheck.service
│   └── healthcheck.timer
└── README.md
```

---

## 🛠️ Step 1: Config File | ধাপ ১: কনফিগ ফাইল

`config.env`
```bash
# Thresholds in percent | শতাংশে সীমা
CPU_THRESHOLD=80
MEM_THRESHOLD=85
DISK_THRESHOLD=85
# Services to check | যে সার্ভিসগুলো চেক হবে
SERVICES="ssh cron"
# Output locations | আউটপুটের অবস্থান
LOG_FILE=/var/log/healthcheck.log
REPORT_FILE=/var/www/html/health.html
# Optional: Slack/Discord/Teams webhook URL (leave empty to disable)
WEBHOOK_URL=""
```

## 🛠️ Step 2: Main Script | ধাপ ২: মূল স্ক্রিপ্ট

`healthcheck.sh`
```bash
#!/bin/bash
# Server Health Monitor | সার্ভার হেলথ মনিটর
set -uo pipefail

SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
CONFIG="${CONFIG:-$SCRIPT_DIR/config.env}"
# shellcheck source=/dev/null
source "$CONFIG"

HOST=$(hostname)
NOW=$(date '+%F %T')
ALERTS=()

log() { echo "[$NOW] [$1] $2" | tee -a "$LOG_FILE"; }

# ---- CPU: load average as % of cores | কোর অনুযায়ী লোড শতাংশ ----
check_cpu() {
    local cores load pct
    cores=$(nproc)
    load=$(awk '{print $1}' /proc/loadavg)
    pct=$(awk -v l="$load" -v c="$cores" 'BEGIN {printf "%d", (l/c)*100}')
    CPU_PCT=$pct
    if [ "$pct" -ge "$CPU_THRESHOLD" ]; then
        ALERTS+=("CPU load ${pct}% (load=$load, cores=$cores)")
        log WARN "CPU ${pct}%"
    else
        log INFO "CPU ${pct}%"
    fi
}

# ---- Memory | মেমরি ----
check_mem() {
    MEM_PCT=$(free | awk '/Mem:/ {printf "%d", ($2-$7)/$2*100}')
    if [ "$MEM_PCT" -ge "$MEM_THRESHOLD" ]; then
        ALERTS+=("Memory ${MEM_PCT}%")
        log WARN "Memory ${MEM_PCT}%"
    else
        log INFO "Memory ${MEM_PCT}%"
    fi
}

# ---- Disk: every real filesystem | সব আসল ফাইলসিস্টেম ----
check_disk() {
    DISK_ROWS=""
    while read -r mount pct; do
        pct=${pct%\%}
        DISK_ROWS+="<tr><td>$mount</td><td>${pct}%</td></tr>"
        if [ "$pct" -ge "$DISK_THRESHOLD" ]; then
            ALERTS+=("Disk $mount ${pct}%")
            log WARN "Disk $mount ${pct}%"
        fi
    done < <(df -P -x tmpfs -x devtmpfs -x squashfs -x overlay | awk 'NR>1 {print $6, $5}')
    log INFO "Disk check done"
}

# ---- Services | সার্ভিস ----
check_services() {
    SVC_ROWS=""
    for svc in $SERVICES; do
        if systemctl is-active --quiet "$svc"; then
            SVC_ROWS+="<tr><td>$svc</td><td class='ok'>running</td></tr>"
        else
            SVC_ROWS+="<tr><td>$svc</td><td class='bad'>DOWN</td></tr>"
            ALERTS+=("Service $svc is DOWN")
            log ERROR "Service $svc DOWN"
        fi
    done
}

# ---- Alert | অ্যালার্ট ----
send_alert() {
    [ ${#ALERTS[@]} -eq 0 ] && return
    local msg="🚨 $HOST health alert: $(IFS='; '; echo "${ALERTS[*]}")"
    log ALERT "$msg"
    if [ -n "$WEBHOOK_URL" ]; then
        curl -s -X POST -H 'Content-Type: application/json' \
             -d "{\"text\": \"$msg\"}" "$WEBHOOK_URL" > /dev/null || log ERROR "Webhook failed"
    fi
}

# ---- HTML report | HTML রিপোর্ট ----
write_report() {
    local status="✅ Healthy"
    [ ${#ALERTS[@]} -gt 0 ] && status="⚠️ ${#ALERTS[@]} issue(s)"
    mkdir -p "$(dirname "$REPORT_FILE")"
    cat > "$REPORT_FILE" <<EOF
<!DOCTYPE html>
<html><head><meta charset="utf-8"><meta http-equiv="refresh" content="60">
<title>Health: $HOST</title>
<style>body{font-family:sans-serif;margin:2rem}td,th{padding:.4rem 1rem;border-bottom:1px solid #ddd}
.ok{color:green}.bad{color:red;font-weight:bold}</style></head>
<body>
<h1>$HOST: $status</h1><p>Last check: $NOW</p>
<h2>Resources</h2>
<table><tr><th>CPU</th><td>${CPU_PCT}%</td></tr><tr><th>Memory</th><td>${MEM_PCT}%</td></tr></table>
<h2>Disks</h2><table><tr><th>Mount</th><th>Used</th></tr>$DISK_ROWS</table>
<h2>Services</h2><table><tr><th>Service</th><th>Status</th></tr>$SVC_ROWS</table>
</body></html>
EOF
}

main() {
    check_cpu
    check_mem
    check_disk
    check_services
    send_alert
    write_report
    exit ${#ALERTS[@]}     # 0 = healthy | 0 = সুস্থ
}
main
```

## 🛠️ Step 3: systemd Units | ধাপ ৩: systemd ইউনিট

`systemd/healthcheck.service`
```ini
[Unit]
Description=Server health check

[Service]
Type=oneshot
ExecStart=/opt/health-monitor/healthcheck.sh
SuccessExitStatus=0 1 2 3 4 5 6 7 8 9
```

`systemd/healthcheck.timer`
```ini
[Unit]
Description=Run health check every 5 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
```

## 🛠️ Step 4: Installer | ধাপ ৪: ইনস্টলার

`install.sh`
```bash
#!/bin/bash
set -euo pipefail
[ "$EUID" -eq 0 ] || { echo "Run as root: sudo $0"; exit 1; }

DEST=/opt/health-monitor
mkdir -p "$DEST"
cp healthcheck.sh config.env "$DEST/"
chmod +x "$DEST/healthcheck.sh"
cp systemd/healthcheck.* /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now healthcheck.timer
echo "✅ Installed. Check: systemctl list-timers | grep health"
```

## 🛠️ Step 5: Test | ধাপ ৫: পরীক্ষা

```bash
sudo apt install -y nginx            # to serve the HTML report | রিপোর্ট দেখাতে
sudo ./install.sh
sudo /opt/health-monitor/healthcheck.sh; echo "exit=$?"
tail /var/log/healthcheck.log
curl http://localhost/health.html    # or open in browser | ব্রাউজারে খুলুন

# Trigger an alert | অ্যালার্ট ট্রিগার করুন
sudo systemctl stop cron
sudo /opt/health-monitor/healthcheck.sh
sudo systemctl start cron
```

> 💡 **Webhook test:** get a free test URL at [webhook.site](https://webhook.site) and put it in `WEBHOOK_URL` to see alerts arrive.
> ফ্রি টেস্ট URL নিয়ে `WEBHOOK_URL`-এ বসালে অ্যালার্ট আসা দেখতে পাবেন।

---

## 🌟 Stretch Goals | অতিরিক্ত চ্যালেঞ্জ

1. Add a check that a URL returns HTTP 200 (`curl -w "%{http_code}"`). | URL হেলথ চেক যোগ করুন।
2. Avoid alert spam: only alert if the state changed since the last run (store state in `/var/lib/healthcheck/state`). | একই অ্যালার্ট বারবার না পাঠানো।
3. Add `-c <config>` and `-q` (quiet) options with `getopts`. | `getopts` দিয়ে অপশন যোগ।
4. Run `shellcheck healthcheck.sh` and fix every warning. | সব ShellCheck সতর্কতা ঠিক করুন।

## 📤 Submit | জমা দিন

**English:** Push the project to a new GitHub repo named `health-monitor`. You'll learn Git properly in Week 4, but for now this is enough: create the repo on GitHub and upload the files via the web UI. Add a screenshot of the HTML report to the README.

**বাংলা:** প্রজেক্টটি `health-monitor` নামে নতুন GitHub রিপোতে রাখুন। Git ঠিকমতো শিখবেন সপ্তাহ ৪-এ; আপাতত GitHub-এ রিপো বানিয়ে ওয়েব থেকে ফাইল আপলোড করলেই চলবে। README-তে HTML রিপোর্টের একটি স্ক্রিনশট দিন।

## 🧠 Reflection Questions | ভাবনার প্রশ্ন

1. Why does the script exit with the number of alerts? | স্ক্রিপ্ট কেন অ্যালার্ট সংখ্যা দিয়ে exit করে?
2. Why use a systemd timer instead of an infinite `while` loop? | অসীম `while` লুপের বদলে কেন systemd টাইমার?
3. What are the limitations of this tool compared to Prometheus (Month 6)? | Prometheus-এর তুলনায় এর সীমাবদ্ধতা কী?

---

[⬅️ Day 009](day-009-linux-troubleshooting.md) | [🏠 Home](../README.md) | [Day 011 ➡️](day-011-networking-fundamentals.md)
