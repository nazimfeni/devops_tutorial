# Day 059: Ansible Roles, Collections, Vault & Testing | দিন ৫৯: Ansible রোল, কালেকশন, ভল্ট ও টেস্টিং

> 🟠 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 058](day-058-ansible-playbooks-templates.md) | [🏠 Home](../README.md) | [Day 060 ➡️](day-060-month3-project.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Organize automation into reusable **roles** | পুনঃব্যবহারযোগ্য **রোল**
- Use **collections** from Ansible Galaxy (`community.docker`, `community.general`) | Galaxy কালেকশন
- Protect secrets with **Ansible Vault** | **Vault** দিয়ে সিক্রেট সুরক্ষা
- Lint and test roles (`ansible-lint`, Molecule) | লিন্ট ও টেস্ট
- Rewrite the Day 020 `bootstrap.sh` as `common` + `docker` roles | `bootstrap.sh`-কে রোলে রূপান্তর

---

## 📦 1. Roles | রোল

**English:** A **role** is a standard folder structure that bundles tasks, handlers, templates, files and default variables for **one responsibility** ("install Docker", "harden a server"). Playbooks become short lists of roles, and roles can be shared across projects and teams.
**বাংলা:** **রোল** হলো একটি নির্দিষ্ট ফোল্ডার কাঠামো, যা **একটি দায়িত্বের** (যেমন "Docker ইনস্টল") টাস্ক, হ্যান্ডলার, টেমপ্লেট, ফাইল ও ডিফল্ট ভেরিয়েবল একসাথে রাখে। প্লেবুক হয়ে যায় রোলের ছোট তালিকা।

```
roles/common/
├── defaults/main.yml    # default variables (lowest precedence, meant to be overridden) | ডিফল্ট
├── vars/main.yml        # internal constants (high precedence) | অভ্যন্তরীণ ধ্রুবক
├── tasks/main.yml       # entry point | প্রবেশবিন্দু
├── handlers/main.yml
├── templates/           # *.j2
├── files/               # static files
├── meta/main.yml        # metadata + dependencies | নির্ভরতা
└── README.md
```

```mermaid
flowchart LR
    SITE["📜 site.yml"] --> C["🧱 role: common<br/>users, SSH, ufw, fail2ban"]
    SITE --> D["🐳 role: docker<br/>engine + compose"]
    SITE --> N["📝 role: notes_app<br/>(Day 060)"]
    D -. "meta dependency" .-> C
```

---

## 🛠️ Hands-on Lab 1: Collections & Role Skeletons | হাতে-কলমে ১: কালেকশন ও রোল কাঠামো

```bash
mkdir -p ~/infra && cd ~/infra
cp ~/ansible-lab/ansible.cfg . && mkdir -p inventory group_vars roles
cp ~/ansible-lab/inventory/hosts.ini inventory/
sed -i 's|^\[defaults\]|[defaults]\nroles_path = ./roles|' ansible.cfg
```

`requirements.yml` (pin versions | ভার্সন পিন করুন)
```yaml
collections:
  - name: community.general
    version: ">=9.0.0"
  - name: community.docker
    version: ">=4.0.0"
  - name: ansible.posix
    version: ">=1.5.0"
```

```bash
ansible-galaxy collection install -r requirements.yml
ansible-galaxy role init roles/common
ansible-galaxy role init roles/docker
tree roles -L 2
```

## 🛠️ Hands-on Lab 2: The `common` Role (bootstrap.sh → Ansible) | হাতে-কলমে ২: `common` রোল

`roles/common/defaults/main.yml`
```yaml
common_admin_user: deploy
common_admin_pubkey: "{{ lookup('ansible.builtin.file', lookup('ansible.builtin.env', 'HOME') + '/.ssh/id_ed25519.pub') }}"
common_packages: [curl, git, htop, ufw, fail2ban, unattended-upgrades, acl]   # acl: needed for become_user to non-root
common_allowed_ports: [22, 80, 443]
common_timezone: Asia/Dhaka
```

`roles/common/tasks/main.yml`
```yaml
---
- name: Install base packages | বেস প্যাকেজ
  ansible.builtin.apt:
    name: "{{ common_packages }}"
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Set timezone
  community.general.timezone:
    name: "{{ common_timezone }}"

- name: Create admin user | অ্যাডমিন ইউজার
  ansible.builtin.user:
    name: "{{ common_admin_user }}"
    groups: sudo
    append: true
    shell: /bin/bash

- name: Authorize admin SSH key
  ansible.posix.authorized_key:
    user: "{{ common_admin_user }}"
    key: "{{ common_admin_pubkey }}"

- name: Harden SSH | SSH হার্ডেনিং
  ansible.builtin.template:
    src: 99-hardening.conf.j2
    dest: /etc/ssh/sshd_config.d/99-hardening.conf
    mode: "0644"
    validate: /usr/sbin/sshd -t -f %s       # never lock yourself out | নিজেকে লক আউট করবেন না
  notify: Restart ssh

- name: Allow ports in ufw
  community.general.ufw:
    rule: allow
    port: "{{ item | string }}"
    proto: tcp
  loop: "{{ common_allowed_ports }}"

- name: Enable ufw (default deny incoming)
  community.general.ufw:
    state: enabled
    policy: deny
    direction: incoming

- name: Ensure fail2ban is running
  ansible.builtin.service:
    name: fail2ban
    state: started
    enabled: true
```

`roles/common/templates/99-hardening.conf.j2`
```jinja
# {{ ansible_managed }}
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers {{ common_admin_user }} {{ ansible_user | default('ansible') }}
```

> 💡 `sshd -t -f %s` checks the drop-in file on its own. It passes because these directives are valid in any sshd config. Keep `ansible_user` in `AllowUsers` or Ansible will lock **itself** out!
> `AllowUsers`-এ `ansible_user` রাখুন, নইলে Ansible নিজেই লক আউট হবে!

`roles/common/handlers/main.yml`
```yaml
---
- name: Restart ssh
  ansible.builtin.service:
    name: ssh
    state: restarted
```

## 🛠️ Hands-on Lab 3: The `docker` Role | হাতে-কলমে ৩: `docker` রোল

`roles/docker/defaults/main.yml`
```yaml
docker_users: ["{{ common_admin_user | default('deploy') }}"]
docker_log_max_size: 10m
```

`roles/docker/meta/main.yml` (just the dependency part | শুধু নির্ভরতার অংশ)
```yaml
dependencies:
  - role: common
```

`roles/docker/tasks/main.yml`
```yaml
---
- name: Install prerequisites
  ansible.builtin.apt:
    name: [ca-certificates, curl]
    state: present

- name: Add Docker GPG key
  ansible.builtin.get_url:
    url: https://download.docker.com/linux/ubuntu/gpg
    dest: /etc/apt/keyrings/docker.asc
    mode: "0644"

- name: Add Docker apt repository | Docker রিপোজিটরি
  ansible.builtin.apt_repository:
    repo: >-
      deb [arch={{ 'amd64' if ansible_architecture == 'x86_64' else 'arm64' }}
      signed-by=/etc/apt/keyrings/docker.asc]
      https://download.docker.com/linux/ubuntu {{ ansible_distribution_release }} stable
    filename: docker
    state: present

- name: Install Docker Engine + Compose plugin
  ansible.builtin.apt:
    name: [docker-ce, docker-ce-cli, containerd.io, docker-buildx-plugin, docker-compose-plugin]
    state: present
    update_cache: true

- name: Configure log rotation (Day 036) | লগ রোটেশন
  ansible.builtin.copy:
    dest: /etc/docker/daemon.json
    content: "{{ {'log-driver': 'json-file', 'log-opts': {'max-size': docker_log_max_size, 'max-file': '3'}} | to_nice_json }}"
    mode: "0644"
  notify: Restart docker

- name: Add users to docker group
  ansible.builtin.user:
    name: "{{ item }}"
    groups: docker
    append: true
  loop: "{{ docker_users }}"

- name: Ensure Docker is running
  ansible.builtin.service:
    name: docker
    state: started
    enabled: true
```

`roles/docker/handlers/main.yml`
```yaml
---
- name: Restart docker
  ansible.builtin.service:
    name: docker
    state: restarted
```

### `site.yml` & run | চালান

```yaml
---
- name: Base + Docker for all servers | সব সার্ভারে বেস + Docker
  hosts: all
  become: true
  roles:
    - docker            # pulls in common via meta dependency | meta দিয়ে common আসে
```

```bash
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
ansible-playbook site.yml           # changed=0 ✅
ansible all -m command -a "docker --version"
```

**English:** Compare this to `bootstrap.sh`: it is declarative, idempotent, runs on N hosts in parallel, supports dry-run with diff, and has a reusable structure.
**বাংলা:** `bootstrap.sh`-এর সাথে তুলনা করুন — ডিক্লারেটিভ, idempotent, N হোস্টে সমান্তরাল, dry-run ও diff, পুনঃব্যবহারযোগ্য।

## 🔐 2. Ansible Vault | অ্যানসিবল ভল্ট

**English:** Vault encrypts files or single values with AES-256 so secrets can live **in Git**. Decryption happens only at runtime, with a password you supply.
**বাংলা:** Vault AES-256 দিয়ে ফাইল বা একক মান এনক্রিপ্ট করে, তাই সিক্রেট **Git-এ** রাখা যায় — রানটাইমে পাসওয়ার্ড দিয়ে ডিক্রিপ্ট হয়।

```bash
# Password file (NEVER commit) | পাসওয়ার্ড ফাইল (কখনো কমিট নয়)
openssl rand -base64 32 > ~/.vault_pass && chmod 600 ~/.vault_pass
echo "vault_password_file = ~/.vault_pass" >> ansible.cfg     # under [defaults]

mkdir -p group_vars/all
ansible-vault create group_vars/all/vault.yml
#   vault_postgres_password: "S3cure-Generated-Value"
#   vault_ghcr_token: "ghp_xxx"

cat group_vars/all/vault.yml           # $ANSIBLE_VAULT;1.1;AES256 ... 🔒
ansible-vault view group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
ansible-vault rekey group_vars/all/vault.yml

# Encrypt a single value | একটি মান এনক্রিপ্ট
ansible-vault encrypt_string 'hunter2' --name 'smtp_password'
```

**Best practice: the `vault_` indirection pattern | সেরা চর্চা:**
```yaml
# group_vars/all/vars.yml (plain, greppable | সাধারণ, খোঁজা যায়)
postgres_password: "{{ vault_postgres_password }}"
```
```yaml
# Use it, never print it | ব্যবহার করুন, প্রিন্ট নয়
- name: Write env file
  ansible.builtin.template: { src: env.j2, dest: /opt/notes/.env, mode: "0600" }
  no_log: true
```

> 📌 In CI, store the vault password as a secret and write it to a temp file (Day 060). For larger setups, consider HashiCorp Vault or a cloud secrets manager (Month 4/6) with the `community.hashi_vault` lookup.
> CI-তে vault পাসওয়ার্ড সিক্রেট হিসেবে রাখুন।

## 🧪 3. Lint & Test | লিন্ট ও টেস্ট

```bash
ansible-lint                     # best practices: FQCN, names, no `command` when a module exists...
ansible-playbook site.yml --syntax-check
```

**Molecule** spins up throwaway containers/VMs, applies the role, checks **idempotence** (2nd run must report `changed=0`), and runs verifications.
**Molecule** অস্থায়ী কন্টেইনার/VM-এ রোল প্রয়োগ করে, **idempotence** যাচাই করে (দ্বিতীয় রানে `changed=0`)।

```bash
pipx inject ansible molecule molecule-plugins[docker]
cd roles/common && molecule init scenario --driver-name docker
molecule test        # create → converge → idempotence → verify → destroy
```

```mermaid
flowchart LR
    A["create<br/>container"] --> B["converge<br/>apply role"] --> C["idempotence<br/>apply again → changed=0?"] --> D["verify<br/>assertions"] --> E["destroy"]
```

> ⚠️ Roles that manage systemd/ufw need a systemd-enabled test image (e.g. `geerlingguy/docker-ubuntu2404-ansible`) with `privileged: true`. Testing system roles is easier on VMs.
> systemd/ufw রোল টেস্টে systemd-সমর্থিত ইমেজ লাগে।

## 🌐 4. Ansible Galaxy | অ্যানসিবল গ্যালাক্সি

**English:** [galaxy.ansible.com](https://galaxy.ansible.com) hosts thousands of community roles and collections (e.g. `geerlingguy.docker`, `geerlingguy.postgresql`). Read the code before you use them, pin their versions, and prefer well-maintained ones. They're third-party code that runs as **root**.
**বাংলা:** Galaxy-তে হাজারো রোল আছে — ব্যবহারের আগে কোড পড়ুন, ভার্সন পিন করুন; এরা **root** হিসেবে চলে।

---

## ✅ Exercises | অনুশীলন

1. Add a `common_swap_size_mb` variable and tasks that create a swap file idempotently (`creates:` on the `command`). | idempotent swap ফাইল।
2. Add `unattended-upgrades` configuration via a template in `common`. | স্বয়ংক্রিয় নিরাপত্তা আপডেট।
3. Run `ansible-lint` and fix every warning. | সব সতর্কতা ঠিক করুন।
4. Write `roles/common/README.md` documenting every variable in `defaults/main.yml`. | README লিখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What is an Ansible role? What's in `defaults/` vs `vars/`? | রোল কী? `defaults/` বনাম `vars/`?
2. Role vs collection? | রোল বনাম কালেকশন?
3. How do you manage secrets in Ansible? | Ansible-এ সিক্রেট কীভাবে?
4. What is Molecule and what does the idempotence test check? | Molecule কী?
5. How do you avoid locking yourself out when changing SSH config with Ansible? | SSH কনফিগ বদলাতে লক আউট এড়াবেন কীভাবে?

## 📚 Resources | রিসোর্স

- [Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html)
- [ansible-lint](https://ansible.readthedocs.io/projects/lint/) · [Molecule](https://ansible.readthedocs.io/projects/molecule/)
- [Jeff Geerling: *Ansible for DevOps*](https://www.ansiblefordevops.com/)

---

[⬅️ Day 058](day-058-ansible-playbooks-templates.md) | [🏠 Home](../README.md) | [Day 060 ➡️](day-060-month3-project.md)
