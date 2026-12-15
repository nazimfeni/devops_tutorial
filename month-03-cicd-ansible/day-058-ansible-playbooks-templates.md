# Day 058: Ansible Playbooks, Variables & Templates | দিন ৫৮: Ansible প্লেবুক, ভেরিয়েবল ও টেমপ্লেট

> 🟠 **Level:** Intermediate → Advanced | **Time:** ~3-4 hours | **লেভেল:** মধ্যম → অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 057](day-057-ansible-basics.md) | [🏠 Home](../README.md) | [Day 059 ➡️](day-059-ansible-roles-vault.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Write playbooks with plays, tasks and handlers | প্লে, টাস্ক ও হ্যান্ডলারসহ প্লেবুক
- Use variables, facts, `register`, loops and conditionals | ভেরিয়েবল, ফ্যাক্ট, লুপ ও শর্ত
- Generate config files with Jinja2 templates | Jinja2 টেমপ্লেট
- Use tags, check mode and rolling updates (`serial`) | ট্যাগ, চেক মোড ও রোলিং আপডেট

---

## 📜 1. Playbook Anatomy | প্লেবুকের গঠন

```mermaid
flowchart TD
    PB["📜 site.yml (playbook)"] --> P1["▶️ Play 1: hosts: web"]
    PB --> P2["▶️ Play 2: hosts: db"]
    P1 --> V["vars / vars_files"]
    P1 --> T["tasks: 1 → 2 → 3 (in order, on all hosts in parallel)"]
    P1 --> H["handlers: run ONCE at the end, only if notified"]
    T -- "notify: restart nginx<br/>(only if changed)" --> H
```

**English:** A **playbook** is a list of **plays**. Each play maps a group of **hosts** to an ordered list of **tasks**. Tasks run **one at a time, across all hosts in parallel** (up to `forks`). If a host fails a task, it's removed from the rest of the play.
**বাংলা:** **প্লেবুক** হলো **প্লে**-র তালিকা; প্রতিটি প্লে একদল **হোস্ট**-কে ক্রমিক **টাস্ক**-এর সাথে যুক্ত করে। টাস্ক **একটি করে, সব হোস্টে সমান্তরালে** চলে। কোনো হোস্ট ফেল করলে প্লের বাকি অংশ থেকে বাদ পড়ে।

---

## 🛠️ Hands-on Lab: Nginx Playbook | হাতে-কলমে: Nginx প্লেবুক

Continue in `~/ansible-lab` from Day 057 | Day 057-এর `~/ansible-lab`-এ চালিয়ে যান।

```bash
mkdir -p templates files
```

### `group_vars/web.yml`
```yaml
http_port: 80
server_name: notes.local
app_env: production
site_title: "Notes Stack"
upstreams:
  - { name: api1, host: 127.0.0.1, port: 8000 }
extra_packages: [curl, htop, jq]
```

### `templates/nginx-site.conf.j2` (Jinja2)
```jinja
# {{ ansible_managed }}
# Host: {{ inventory_hostname }} ({{ ansible_default_ipv4.address }}) | env: {{ app_env }}

upstream notes_api {
{% for u in upstreams %}
    server {{ u.host }}:{{ u.port }};   # {{ u.name }}
{% endfor %}
}

server {
    listen {{ http_port }};
    server_name {{ server_name }};
    root /var/www/notes;

    location / { try_files $uri /index.html; }

    location /api/ {
        proxy_pass http://notes_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
{% if app_env == "production" %}
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
{% endif %}
}
```

### `templates/index.html.j2`
```jinja
<!doctype html>
<h1>{{ site_title }}</h1>
<p>Served by <b>{{ inventory_hostname }}</b> running {{ ansible_distribution }} {{ ansible_distribution_version }}
   with {{ ansible_processor_vcpus }} vCPU / {{ ansible_memtotal_mb }} MB RAM.</p>
```

### `web.yml` (the playbook | প্লেবুক)
```yaml
---
- name: Configure Nginx web servers | Nginx ওয়েব সার্ভার কনফিগার
  hosts: web
  become: true
  serial: 1                      # rolling: one host at a time (Day 052!) | একটি করে
  vars:
    site_path: /etc/nginx/sites-available/notes

  pre_tasks:
    - name: Update apt cache (if older than 1 hour)
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600
      tags: [packages]

  tasks:
    - name: Install nginx and extras | nginx ও অতিরিক্ত প্যাকেজ
      ansible.builtin.apt:
        name: "{{ ['nginx'] + extra_packages }}"
        state: present
      tags: [packages]

    - name: Create web root
      ansible.builtin.file:
        path: /var/www/notes
        state: directory
        owner: www-data
        mode: "0755"

    - name: Deploy index page from template
      ansible.builtin.template:
        src: index.html.j2
        dest: /var/www/notes/index.html
        mode: "0644"
      tags: [content]

    - name: Deploy site config | সাইট কনফিগ
      ansible.builtin.template:
        src: nginx-site.conf.j2
        dest: "{{ site_path }}"
        mode: "0644"
        backup: true               # keep the previous file | আগের ফাইল রাখুন
      notify: Reload nginx
      tags: [config]

    - name: Enable site
      ansible.builtin.file:
        src: "{{ site_path }}"
        dest: /etc/nginx/sites-enabled/notes
        state: link
      notify: Reload nginx
      tags: [config]

    - name: Disable default site
      ansible.builtin.file:
        path: /etc/nginx/sites-enabled/default
        state: absent
      notify: Reload nginx
      tags: [config]

    - name: Validate full nginx config BEFORE any reload | রিলোডের আগে যাচাই
      ansible.builtin.command: nginx -t
      changed_when: false
      tags: [config]

    - name: Ensure nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded

  post_tasks:
    - name: Flush handlers before checking | চেকের আগে হ্যান্ডলার চালান
      ansible.builtin.meta: flush_handlers

    - name: Smoke test | স্মোক টেস্ট
      ansible.builtin.uri:
        url: "http://{{ ansible_default_ipv4.address }}:{{ http_port }}/"
        return_content: true
      register: page
      failed_when: site_title not in page.content
      delegate_to: localhost
      become: false
```

> 💡 Handlers run at the **end** of the play, so `nginx -t` runs **before** the reload. If the template is broken, the play fails and nginx keeps serving the old config from memory. Fix the template and re-run (`backup: true` keeps the previous file). For files that are complete configs on their own (e.g. `sudoers`, a full `nginx.conf`), use the module's `validate:` option (`validate: visudo -cf %s`) to test **before** the file is replaced.
> হ্যান্ডলার প্লের **শেষে** চলে, তাই রিলোডের আগে `nginx -t` চলে — টেমপ্লেট ভাঙা হলে প্লে ফেল করে আর nginx পুরনো কনফিগেই চলতে থাকে।

### Run it | চালান

```bash
ansible-playbook web.yml --syntax-check
ansible-playbook web.yml --check --diff         # dry run | ড্রাই রান
ansible-playbook web.yml                         # 🟡 changed=N
ansible-playbook web.yml                         # 🟢 changed=0 ✅ idempotent
curl -s http://10.10.10.11 http://10.10.10.12

ansible-playbook web.yml --tags config           # only config tasks | শুধু কনফিগ
ansible-playbook web.yml --limit web2 --start-at-task "Deploy site config"
ansible-playbook web.yml -e "site_title='Hello CLI'"   # extra vars (highest precedence)
ansible-playbook web.yml --list-tasks --list-tags
```

**English:** Now edit `site_title` and re-run. Only the template task shows `changed`, and the handler runs **once per host** at the end. Change nothing, and the handler doesn't run at all.
**বাংলা:** `site_title` বদলে আবার চালান — শুধু টেমপ্লেট টাস্ক `changed`, আর হ্যান্ডলার প্রতিটি হোস্টে শেষে **একবার** চলে। কিছু না বদলালে হ্যান্ডলার চলেই না।

## 🔢 2. Variables & Precedence | ভেরিয়েবল ও অগ্রাধিকার

**English:** There are 22 levels of precedence. Remember the practical order, **low → high**:
**বাংলা:** ২২টি স্তর আছে — ব্যবহারিক ক্রম মনে রাখুন (**কম → বেশি**):

```mermaid
flowchart LR
    A["role defaults/<br/>(weakest)"] --> B["inventory vars"] --> C["group_vars/all"] --> D["group_vars/&lt;group&gt;"] --> E["host_vars/&lt;host&gt;"] --> F["play vars /<br/>vars_files"] --> G["set_fact /<br/>register"] --> H["-e extra vars<br/>(strongest) 💪"]
```

**Rule of thumb | মূলনীতি:** put defaults in **role defaults**, environment differences in **group_vars**, and one-off overrides in **host_vars**. Use `-e` only for CI/emergencies.

### Facts, register & debug | ফ্যাক্ট, register ও debug

```yaml
- name: Check disk
  ansible.builtin.command: df -h /
  register: disk
  changed_when: false               # read-only command → never "changed"

- name: Show it
  ansible.builtin.debug:
    msg: "{{ inventory_hostname }}: {{ disk.stdout_lines[1] }} | OS={{ ansible_distribution }}"
```

## 🔁 3. Loops & Conditionals | লুপ ও শর্ত

```yaml
- name: Create users | ইউজার তৈরি
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    append: true
  loop:
    - { name: alice, groups: sudo }
    - { name: bob,   groups: www-data }
  loop_control:
    label: "{{ item.name }}"          # cleaner output | পরিষ্কার আউটপুট

- name: Only on Ubuntu 24.04 | শুধু Ubuntu 24.04-এ
  ansible.builtin.debug:
    msg: "Noble!"
  when:
    - ansible_distribution == "Ubuntu"
    - ansible_distribution_version is version("24.04", ">=")

- name: Warn when memory is low
  ansible.builtin.debug:
    msg: "⚠️ only {{ ansible_memtotal_mb }} MB"
  when: ansible_memtotal_mb < 2048
```

## 🧯 4. Error Handling | এরর হ্যান্ডলিং

```yaml
- name: Deploy with rollback | রোলব্যাকসহ ডিপ্লয়
  block:
    - name: Pull & start new version
      ansible.builtin.command: /opt/notes/deploy.sh {{ version }}
  rescue:
    - name: Report failure
      ansible.builtin.debug:
        msg: "❌ deploy failed on {{ inventory_hostname }}"
  always:
    - name: Record attempt
      ansible.builtin.lineinfile:
        path: /var/log/deploys.log
        line: "{{ now(utc=true) }} {{ version }}"
        create: true
```

Also: `ignore_errors: true`, `failed_when`, `changed_when`, `any_errors_fatal: true`, `max_fail_percentage: 25` (stop a rolling update when too many hosts fail | বেশি হোস্ট ফেল করলে থামুন).

---

## ✅ Exercises | অনুশীলন

1. Add a play for `db` hosts that installs `postgresql` and sets `max_connections` from `host_vars/db1.yml` with `lineinfile` + a `Restart postgresql` handler. | db প্লে লিখুন।
2. Add a second upstream to `upstreams` and re-run. Check the rendered config on the server. | দ্বিতীয় আপস্ট্রিম যোগ করুন।
3. Make the smoke test fail on purpose and observe how `serial: 1` stops before touching `web2`. | ইচ্ছাকৃতভাবে স্মোক টেস্ট ফেল করান।
4. Run with `-e app_env=staging` and confirm the security headers disappear. | স্টেজিং-এ হেডার নেই তা যাচাই করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What are handlers and when do they run? | হ্যান্ডলার কী ও কখন চলে?
2. Explain Ansible variable precedence (simplified). | ভেরিয়েবল অগ্রাধিকার।
3. `template` vs `copy` module? | পার্থক্য?
4. How do you do a rolling update with Ansible? | রোলিং আপডেট কীভাবে?
5. How do you make a `command` task idempotent? (`creates:`, `changed_when`) | `command` টাস্ক idempotent কীভাবে?

## 📚 Resources | রিসোর্স

- [Playbook guide](https://docs.ansible.com/ansible/latest/playbook_guide/index.html)
- [Variable precedence](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence)
- [Jinja2 templating](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_templating.html)

---

[⬅️ Day 057](day-057-ansible-basics.md) | [🏠 Home](../README.md) | [Day 059 ➡️](day-059-ansible-roles-vault.md)
