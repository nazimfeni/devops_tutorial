# Day 057: Ansible Basics — Inventory, Ad-hoc & Modules | দিন ৫৭: Ansible বেসিক

> 🔵 **Level:** Intermediate | **Time:** ~3 hours | **লেভেল:** মধ্যম | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 056](day-056-config-management-concepts.md) | [🏠 Home](../README.md) | [Day 058 ➡️](day-058-ansible-playbooks-templates.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Install Ansible and create lab VMs | Ansible ইনস্টল ও ল্যাব VM তৈরি
- Write inventories (INI & YAML), groups and host variables | ইনভেন্টরি, গ্রুপ ও হোস্ট ভেরিয়েবল
- Configure `ansible.cfg` | `ansible.cfg` কনফিগার
- Run ad-hoc commands with core modules | কোর মডিউল দিয়ে অ্যাড-হক কমান্ড

---

## 🏗️ 1. How Ansible Works | Ansible কীভাবে কাজ করে

```mermaid
flowchart LR
    subgraph CN["💻 Control node (Linux/macOS/WSL)"]
        INV["📋 inventory<br/>which hosts"] --> ANS["⚙️ ansible / ansible-playbook"]
        PB["📜 playbook / module<br/>what to do"] --> ANS
    end
    ANS -- "SSH: copy small Python module → run → JSON result → delete" --> W1["🖥️ web1"] & W2["🖥️ web2"] & D1["🖥️ db1"]
```

**English:** Ansible is **agentless**. The managed nodes only need **SSH + Python**. For each task, Ansible copies a small Python module to the node, runs it, reads the JSON result, and cleans up. Ansible runs on Linux and macOS. On **Windows, use WSL** as the control node.
**বাংলা:** Ansible **এজেন্টবিহীন** — ম্যানেজড নোডে শুধু **SSH + Python** লাগে। প্রতিটি টাস্কে ছোট Python মডিউল কপি করে চালায়, JSON ফল পড়ে, মুছে দেয়। কন্ট্রোল নোড Linux/macOS; **Windows-এ WSL** ব্যবহার করুন।

| Term | Meaning (EN) | অর্থ (বাংলা) |
|------|--------------|--------------|
| Control node | Where Ansible runs | যেখানে Ansible চলে |
| Managed node | Servers being configured | যে সার্ভার কনফিগার হয় |
| Inventory | List of hosts & groups | হোস্ট ও গ্রুপের তালিকা |
| Module | Unit of work (`apt`, `copy`, `service`…) | কাজের একক |
| Task | One module call with arguments | একটি মডিউল কল |
| Playbook | YAML file of plays → tasks (Day 058) | প্লে ও টাস্কের YAML ফাইল |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Install Ansible | ধাপ ১: ইনস্টল

```bash
# Recommended: pipx (isolated, latest) | সুপারিশকৃত
sudo apt install -y pipx && pipx ensurepath
pipx install --include-deps ansible
pipx inject ansible ansible-lint     # for Day 059
ansible --version
```

### Step 2: Create 3 Lab VMs with Multipass | ধাপ ২: Multipass দিয়ে ৩টি VM

```bash
# Key used only for the lab | শুধু ল্যাবের জন্য কী
ssh-keygen -t ed25519 -f ~/.ssh/ansible_lab -N "" -C ansible-lab

cat > /tmp/cloud-init.yaml <<EOF
#cloud-config
users:
  - default
  - name: ansible
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys:
      - $(cat ~/.ssh/ansible_lab.pub)
EOF

for vm in web1 web2 db1; do
  multipass launch 24.04 --name "$vm" --memory 1G --disk 8G --cloud-init /tmp/cloud-init.yaml
done
multipass list          # note the IPs | IP লিখে রাখুন
```

> 💡 **No Multipass?** Use any 2–3 VMs (VirtualBox/Vagrant, cloud free tier), or Docker containers with SSH for a quick test. The playbooks are identical.
> Multipass না থাকলে যেকোনো ২-৩টি VM ব্যবহার করুন — প্লেবুক একই।

### Step 3: Project Layout & ansible.cfg | ধাপ ৩: প্রজেক্ট কাঠামো

```bash
mkdir -p ~/ansible-lab/{inventory,group_vars,host_vars} && cd ~/ansible-lab
```

`ansible.cfg` (Ansible reads `./ansible.cfg` first | প্রথমে বর্তমান ডিরেক্টরিরটি পড়ে)
```ini
[defaults]
inventory          = inventory/hosts.ini
remote_user        = ansible
private_key_file   = ~/.ssh/ansible_lab
host_key_checking  = False      ; lab only! In production keep True | শুধু ল্যাবে!
forks              = 10
stdout_callback    = yaml
retry_files_enabled = False
interpreter_python = auto_silent

[privilege_escalation]
become_method = sudo
```

> ⚠️ Ansible **ignores** `ansible.cfg` in a world-writable directory (e.g. some `/mnt/c/...` WSL paths). Keep the project inside your Linux home.
> world-writable ডিরেক্টরিতে `ansible.cfg` উপেক্ষিত হয় — প্রজেক্ট Linux home-এ রাখুন।

### Step 4: Inventory | ধাপ ৪: ইনভেন্টরি

`inventory/hosts.ini` (replace IPs | IP বদলান)
```ini
[web]
web1 ansible_host=10.10.10.11
web2 ansible_host=10.10.10.12

[db]
db1  ansible_host=10.10.10.13

[prod:children]      ; group of groups | গ্রুপের গ্রুপ
web
db
```

The same in YAML (`inventory/hosts.yml`) | একই ইনভেন্টরি YAML-এ:
```yaml
all:
  children:
    web:
      hosts:
        web1: { ansible_host: 10.10.10.11 }
        web2: { ansible_host: 10.10.10.12 }
    db:
      hosts:
        db1: { ansible_host: 10.10.10.13 }
    prod:
      children: { web: {}, db: {} }
```

`group_vars/web.yml` and `host_vars/db1.yml`:
```yaml
# group_vars/web.yml (applies to every host in [web] | web গ্রুপের সব হোস্টে)
http_port: 80
app_env: production
```
```yaml
# host_vars/db1.yml (only db1 | শুধু db1)
postgres_max_connections: 200
```

```bash
ansible-inventory --graph
ansible-inventory --host web1          # merged variables for web1 | web1-এর সব ভেরিয়েবল
```

### Step 5: Ad-hoc Commands | ধাপ ৫: অ্যাড-হক কমান্ড

Pattern | গঠন: `ansible <hosts> -m <module> -a "<args>" [-b]`

```bash
ansible all -m ping                                  # SSH + Python check → "pong" 🏓
ansible web -m command -a "uptime"
ansible all -m shell -a "df -h / | tail -1"          # shell = pipes, redirects allowed
ansible db1 -m setup -a "filter=ansible_distribution*"   # gather facts | ফ্যাক্ট সংগ্রহ

# Package (needs root → -b = become) | প্যাকেজ (root লাগে)
ansible web -b -m apt -a "name=nginx state=present update_cache=yes"
ansible web -b -m apt -a "name=nginx state=present"    # run again → "changed": false ✅ idempotent!

# Service | সার্ভিস
ansible web -b -m service -a "name=nginx state=started enabled=yes"
curl -s http://10.10.10.11 | head -5

# Files | ফাইল
ansible web -b -m copy -a "content='Hello from {{ inventory_hostname }}\n' dest=/var/www/html/index.html"
curl -s http://10.10.10.11 http://10.10.10.12     # different content per host! | প্রতিটি হোস্টে আলাদা
ansible all -b -m file -a "path=/opt/notes state=directory owner=ansible mode=0755"
ansible all -b -m user -a "name=deploy groups=sudo append=yes shell=/bin/bash"
ansible all -b -m lineinfile -a "path=/etc/hosts line='10.10.10.13 db.internal'"

# Dry run + diff | ড্রাই রান + diff
ansible web -b -m lineinfile -a "path=/etc/motd line='Managed by Ansible'" --check --diff

# Limit & patterns | সীমিত করা
ansible prod --limit web1 -m ping
ansible 'web:!web2' -m ping                          # web except web2 | web2 বাদে
```

### Output colors | আউটপুটের রং

| Color | Meaning (EN) | অর্থ (বাংলা) |
|-------|--------------|--------------|
| 🟢 green `ok` / `SUCCESS` | Already in desired state | ইতোমধ্যে সঠিক অবস্থায় |
| 🟡 yellow `CHANGED` | Ansible changed something | পরিবর্তন করেছে |
| 🔴 red `FAILED` / `UNREACHABLE` | Error or no SSH | এরর বা SSH নেই |

## 📦 2. Essential Modules | জরুরি মডিউল

| Module | Use (EN) | ব্যবহার (বাংলা) |
|--------|----------|-----------------|
| `ping`, `setup` | Connectivity, facts | সংযোগ, তথ্য |
| `apt` / `dnf` / `package` | Packages | প্যাকেজ |
| `service` / `systemd` | Services | সার্ভিস |
| `copy`, `template`, `file` | Files, templates, dirs/permissions | ফাইল |
| `lineinfile`, `blockinfile` | Edit one line/block | লাইন/ব্লক এডিট |
| `user`, `group`, `authorized_key` | Accounts & keys | অ্যাকাউন্ট |
| `command` / `shell` | Run commands (**last resort**, not idempotent) | শেষ উপায় |
| `get_url`, `unarchive`, `git` | Downloads, archives, repos | ডাউনলোড |
| `ufw` (community.general) | Firewall | ফায়ারওয়াল |

```bash
ansible-doc apt                 # full docs + examples | পূর্ণ ডক
ansible-doc -l | grep docker    # search modules
```

> 💡 **`command` vs `shell`:** `command` doesn't use a shell (no `|`, `>`, `$VAR`) and is safer. Prefer a **real module** over either whenever one exists.
> সম্ভব হলে সবসময় আসল মডিউল ব্যবহার করুন।

---

## ✅ Exercises | অনুশীলন

1. Add a `[web:vars]` section in INI that sets `http_port=8080`. Which wins: that or `group_vars/web.yml`? (Check with `ansible-inventory --host web1`.) | কোন মান জেতে?
2. With one ad-hoc command, find which hosts have less than 2 GB of free RAM (hint: `setup` filter `ansible_memfree_mb`). | কম RAM-এর হোস্ট খুঁজুন।
3. Use ad-hoc commands to make `deploy` able to log in with your public key (`authorized_key` module). | ডিপ্লয় ইউজারে কী যোগ করুন।
4. Remove nginx from `web2` only, and confirm with `curl`. | শুধু web2 থেকে nginx সরান।

<details><summary>💡 Solutions | সমাধান</summary>

```bash
# 1: group_vars/ files override inventory-file group vars | group_vars/ জেতে
# 2:
ansible all -m setup -a "filter=ansible_memfree_mb"
# 3:
ansible all -b -m authorized_key -a "user=deploy key='$(cat ~/.ssh/id_ed25519.pub)'"
# 4:
ansible web2 -b -m apt -a "name=nginx state=absent purge=yes"
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Why is Ansible called agentless? What does a managed node need? | কেন এজেন্টবিহীন? নোডে কী লাগে?
2. What is an inventory? Static vs dynamic inventory? | ইনভেন্টরি কী? স্ট্যাটিক বনাম ডাইনামিক?
3. `command` vs `shell` module? | পার্থক্য?
4. What does `become` do? | `become` কী করে?
5. What do `--check` and `--diff` do? | এরা কী করে?

## 📚 Resources | রিসোর্স

- [Ansible docs: Getting started](https://docs.ansible.com/ansible/latest/getting_started/index.html)
- [Inventory guide](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)
- [Multipass](https://multipass.run/)

---

[⬅️ Day 056](day-056-config-management-concepts.md) | [🏠 Home](../README.md) | [Day 058 ➡️](day-058-ansible-playbooks-templates.md)
