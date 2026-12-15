# Day 060: 🏆 Month 3 Project — Automated Delivery with CI/CD + Ansible | দিন ৬০: মাস ৩ প্রজেক্ট

> 🟠 **Level:** Advanced | **Time:** ~5-6 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৫-৬ ঘণ্টা

[⬅️ Day 059](day-059-ansible-roles-vault.md) | [🏠 Home](../README.md) | [Month 4: Day 061 ➡️](../month-04-cloud-terraform/day-061-cloud-computing-concepts.md)

---

## 🎯 Project Goal | প্রজেক্টের লক্ষ্য

**English:** Combine everything from Month 3 into one system. **Ansible** builds servers from scratch (`common` + `docker` + `notes_app` roles), and **GitHub Actions** runs CI on every PR and runs the **same Ansible playbook** to deploy releases. A brand-new VM goes from "empty Ubuntu" to "serving notes-stack" with **one command**.

**বাংলা:** মাস ৩-এর সবকিছু একত্র করুন: **Ansible** শূন্য থেকে সার্ভার তৈরি করে (`common` + `docker` + `notes_app` রোল), আর **GitHub Actions** প্রতিটি PR-এ CI চালায় এবং রিলিজ ডিপ্লয় করতে **একই Ansible প্লেবুক** চালায়। নতুন VM "খালি Ubuntu" থেকে "notes-stack চালু" পর্যন্ত যায় **একটি কমান্ডে**।

## 🏗️ Architecture | আর্কিটেকচার

```mermaid
flowchart TB
    DEV["👩‍💻 git tag v1.5.0"] --> GHA
    subgraph GHA["🐙 GitHub Actions"]
        CI["CI: lint, test, scan"] --> IMG["image: build once → GHCR"] --> PRO["promote sha → v1.5.0"]
        PRO --> ANS["▶️ ansible-playbook deploy.yml<br/>-e notes_version=v1.5.0<br/>(environment: production + approval)"]
    end
    ANS -- "SSH" --> S1 & S2
    subgraph S1["🖥️ app1"]
        R1["common → docker → notes_app"]
    end
    subgraph S2["🖥️ app2"]
        R2["common → docker → notes_app"]
    end
    GHCR["☁️ GHCR"] -- pull --> S1 & S2
    LB["⚖️ Load balancer / DNS (Month 4)"] --> S1 & S2
```

## 📁 Repository Layout | রিপোজিটরি কাঠামো

Add an `infra/` folder to `notes-stack` (move your Day 059 work there) | `notes-stack`-এ `infra/` ফোল্ডার যোগ করুন:

```
notes-stack/
├── api/  web/  compose*.yaml  Makefile         # (Month 2)
├── .github/workflows/
│   ├── ci.yml  _docker-image.yml  release.yml  # (Days 042–055)
│   └── deploy-ansible.yml                      # 🆕
└── infra/                                      # 🆕
    ├── ansible.cfg
    ├── requirements.yml
    ├── inventory/
    │   ├── staging.ini
    │   └── production.ini
    ├── group_vars/
    │   └── all/
    │       ├── vars.yml
    │       └── vault.yml        # 🔒 encrypted
    ├── site.yml                 # full server build | পূর্ণ সার্ভার তৈরি
    ├── deploy.yml               # app-only deploy | শুধু অ্যাপ ডিপ্লয়
    └── roles/
        ├── common/              # Day 059
        ├── docker/              # Day 059
        └── notes_app/           # 🆕 today
```

## 📋 Requirements | প্রয়োজনীয়তা

| # | Requirement (EN) | প্রয়োজনীয়তা (বাংলা) | Day |
|---|------------------|----------------------|-----|
| 1 | `site.yml` builds a fresh VM end-to-end; 2nd run `changed=0` | নতুন VM সম্পূর্ণ তৈরি; idempotent | 056–059 |
| 2 | `notes_app` role: dirs, compose files, `.env` from Vault, `deploy.sh`, start stack | `notes_app` রোল | 054, 059 |
| 3 | Rolling deploy across ≥2 hosts (`serial: 1`) with health check; stop on failure | রোলিং ডিপ্লয় | 052, 058 |
| 4 | Secrets only in Vault / GitHub environment secrets | সিক্রেট শুধু Vault-এ | 044, 059 |
| 5 | GHA: PR → CI; tag → promote → **approval** → `ansible-playbook deploy.yml` | GHA থেকে Ansible | 044, 055 |
| 6 | `ansible-lint` + `--syntax-check` run in CI for `infra/**` changes | CI-তে ansible-lint | 059 |
| 7 | README: architecture diagram, "new server" runbook, "release" runbook | ডকুমেন্টেশন | — |

---

## 🛠️ Part 1: The `notes_app` Role | পর্ব ১: `notes_app` রোল

```bash
cd ~/notes-stack/infra && ansible-galaxy role init roles/notes_app
```

`roles/notes_app/defaults/main.yml`
```yaml
notes_user: "{{ common_admin_user | default('deploy') }}"
notes_dir: "/home/{{ notes_user }}/notes"
notes_version: "v1.0.0"                       # overridden by CI with -e | CI থেকে -e দিয়ে
notes_web_port: 80
notes_postgres_user: notes
notes_postgres_db: notes
notes_postgres_password: "{{ vault_postgres_password }}"
```

`roles/notes_app/meta/main.yml` (dependency part | নির্ভরতার অংশ)
```yaml
dependencies:
  - role: docker
```

`roles/notes_app/tasks/main.yml`
```yaml
---
- name: Create app directory | অ্যাপ ডিরেক্টরি
  ansible.builtin.file:
    path: "{{ notes_dir }}"
    state: directory
    owner: "{{ notes_user }}"
    group: "{{ notes_user }}"
    mode: "0750"

- name: Copy compose files from the repo | কম্পোজ ফাইল কপি
  ansible.builtin.copy:
    src: "{{ playbook_dir }}/../{{ item }}"
    dest: "{{ notes_dir }}/{{ item }}"
    owner: "{{ notes_user }}"
    mode: "0644"
  loop: [compose.yaml, compose.prod.yaml]

- name: Render .env from Vault secrets | Vault থেকে .env
  ansible.builtin.template:
    src: env.j2
    dest: "{{ notes_dir }}/.env"
    owner: "{{ notes_user }}"
    mode: "0600"
  no_log: true

- name: Install deploy.sh (Day 054 script) | deploy.sh বসান
  ansible.builtin.copy:
    src: deploy.sh
    dest: "{{ notes_dir }}/deploy.sh"
    owner: "{{ notes_user }}"
    mode: "0755"

- name: Log in to GHCR (only if a token is configured)
  community.docker.docker_login:
    registry_url: ghcr.io
    username: "{{ vault_ghcr_user }}"
    password: "{{ vault_ghcr_token }}"
  become: true
  become_user: "{{ notes_user }}"
  when: vault_ghcr_token is defined
  no_log: true

- name: Deploy version {{ notes_version }} | ভার্সন ডিপ্লয়
  ansible.builtin.command: "{{ notes_dir }}/deploy.sh {{ notes_version }}"
  become: true
  become_user: "{{ notes_user }}"
  register: deploy_out
  changed_when: "'already running' not in deploy_out.stdout"

- name: Show deploy output
  ansible.builtin.debug:
    var: deploy_out.stdout_lines
```

`roles/notes_app/templates/env.j2`
```jinja
# {{ ansible_managed }}
POSTGRES_USER={{ notes_postgres_user }}
POSTGRES_PASSWORD={{ notes_postgres_password }}
POSTGRES_DB={{ notes_postgres_db }}
WEB_PORT={{ notes_web_port }}
VERSION={{ notes_version }}
```

`roles/notes_app/files/deploy.sh`: copy the Day 054 script and add an "already running" short-circuit near the top so re-runs are idempotent | Day 054-এর স্ক্রিপ্ট কপি করে শুরুতে এটি যোগ করুন:

```bash
if [ "$(cat .current_version 2>/dev/null)" = "$NEW" ] && curl -fsS -m 3 http://localhost/health >/dev/null; then
  echo "✅ $NEW already running"; exit 0
fi
```

> 💡 **Why keep `deploy.sh` instead of pure Ansible tasks?** It gives one tested code path for every way of deploying (Ansible, SSH from CI, a human during an incident), and the rollback logic stays next to the app.
> সব ডিপ্লয় পদ্ধতির জন্য একটাই পরীক্ষিত কোড পাথ।

## 🛠️ Part 2: Playbooks & Inventory | পর্ব ২: প্লেবুক ও ইনভেন্টরি

`inventory/production.ini`
```ini
[app]
app1 ansible_host=203.0.113.10
app2 ansible_host=203.0.113.11

[app:vars]
ansible_user=ansible
```

`group_vars/all/vars.yml`
```yaml
common_admin_user: deploy
common_admin_pubkey: "ssh-ed25519 AAAA...your-public-key... you@laptop"   # literal: CI has no ~/.ssh/*.pub
common_allowed_ports: [22, 80]
```

`site.yml`: full build (new servers, monthly hardening) | পূর্ণ বিল্ড
```yaml
---
- name: Build notes-stack servers | সার্ভার তৈরি
  hosts: app
  become: true
  roles:
    - notes_app          # → docker → common (via meta dependencies)
```

`deploy.yml`: fast app-only rolling deploy | দ্রুত শুধু-অ্যাপ রোলিং ডিপ্লয়
```yaml
---
- name: Rolling deploy of notes-stack | রোলিং ডিপ্লয়
  hosts: app
  become: true
  serial: 1                       # one server at a time | একবারে একটি
  max_fail_percentage: 0          # any failure stops the rollout | যেকোনো ব্যর্থতায় থামুন
  tasks:
    - name: Apply the app role (notes_version comes from -e) | অ্যাপ রোল প্রয়োগ
      ansible.builtin.include_role:
        name: notes_app

    - name: Verify from the control node | বাইরে থেকে যাচাই
      ansible.builtin.uri:
        url: "http://{{ ansible_host }}/version"
        return_content: true
      delegate_to: localhost
      become: false
      register: v
      failed_when: notes_version not in v.content
```

> ⚠️ `include_role` still runs the meta dependencies (`docker` → `common`). That's fine because they're idempotent (`ok`), just slower. To skip them in `deploy.yml`, move the dependency list out of `meta/main.yml` and list all three roles in `site.yml` instead. **Try both** and measure!
> `include_role` meta নির্ভরতাও চালায় — idempotent বলে নিরাপদ, শুধু ধীর।

> 📌 `/version` on port 80 is served through the `web` container's Nginx, so it requires the `location = /version` proxy from **Day 038 exercise 4**.
> পোর্ট ৮০-তে `/version`-এর জন্য Day 038-এর অনুশীলন ৪ লাগবে।

> 📌 **Promoted images and `/version`:** the API's `APP_VERSION` was baked in at build time on `main` (Day 038), so after promotion (retag, no rebuild) it would still report the `sha-` build. Let the runtime tell the truth: add this to the `api` service in `compose.prod.yaml`:
> ```yaml
>   api:
>     environment:
>       APP_VERSION: ${VERSION}      # the tag actually deployed | আসলে ডিপ্লয় হওয়া ট্যাগ
> ```
> প্রমোশনের পর `/version` সঠিক ট্যাগ দেখাতে `compose.prod.yaml`-এ রানটাইমে `APP_VERSION` সেট করুন।

```bash
cd ~/notes-stack/infra
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/production.ini site.yml --check --diff
ansible-playbook -i inventory/production.ini site.yml                     # 🆕 servers built
ansible-playbook -i inventory/production.ini site.yml                     # changed=0 ✅
ansible-playbook -i inventory/production.ini deploy.yml -e notes_version=v1.1.0
```

## 🛠️ Part 3: GitHub Actions Runs Ansible | পর্ব ৩: GitHub Actions থেকে Ansible

**Secrets (environment `production`) | সিক্রেট:**

| Secret | Value |
|--------|-------|
| `ANSIBLE_SSH_KEY` | Private key for user `ansible` |
| `ANSIBLE_KNOWN_HOSTS` | `ssh-keyscan` output for all hosts (verify fingerprints!) |
| `ANSIBLE_VAULT_PASSWORD` | Contents of `~/.vault_pass` |

`.github/workflows/deploy-ansible.yml`
```yaml
name: Deploy with Ansible

on:
  workflow_call:
    inputs:
      environment: { type: string, required: true }
      version:     { type: string, required: true }
  workflow_dispatch:                       # manual deploy / rollback | ম্যানুয়াল ডিপ্লয়/রোলব্যাক
    inputs:
      environment:
        type: choice
        options: [staging, production]
      version:
        description: "Version to deploy (e.g. v1.4.0)"
        required: true

permissions:
  contents: read

jobs:
  ansible:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    concurrency:
      group: deploy-${{ inputs.environment }}
      cancel-in-progress: false
    defaults:
      run:
        working-directory: infra
    steps:
      - uses: actions/checkout@v4

      - name: Validate version input | ভার্সন যাচাই
        env:
          VERSION: ${{ inputs.version }}        # env, never inline (script injection, Day 045)
        run: '[[ "$VERSION" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]] || { echo "invalid version"; exit 1; }'

      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }

      - name: Install Ansible
        run: |
          pip install ansible-core==2.17.* ansible-lint
          ansible-galaxy collection install -r requirements.yml

      - name: Configure SSH & Vault
        env:
          SSH_KEY: ${{ secrets.ANSIBLE_SSH_KEY }}
          KNOWN_HOSTS: ${{ secrets.ANSIBLE_KNOWN_HOSTS }}
          VAULT_PASS: ${{ secrets.ANSIBLE_VAULT_PASSWORD }}
        run: |
          install -m 700 -d ~/.ssh
          echo "$SSH_KEY" > ~/.ssh/ansible_lab && chmod 600 ~/.ssh/ansible_lab
          echo "$KNOWN_HOSTS" > ~/.ssh/known_hosts
          echo "$VAULT_PASS" > ~/.vault_pass && chmod 600 ~/.vault_pass

      - name: Rolling deploy ${{ inputs.version }}
        env:
          ANSIBLE_HOST_KEY_CHECKING: "True"     # CI uses pinned known_hosts | পিন করা known_hosts
          ANSIBLE_FORCE_COLOR: "1"
          VERSION: ${{ inputs.version }}
        run: |
          ansible-playbook -i "inventory/${{ inputs.environment }}.ini" deploy.yml \
            -e "notes_version=$VERSION"

      - name: Clean up secrets
        if: always()
        run: rm -f ~/.ssh/ansible_lab ~/.vault_pass
```

In `release.yml` (Day 055), replace the production deploy job | `release.yml`-এ প্রোডাকশন ডিপ্লয় জব বদলান:
```yaml
  deploy-production:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: promote
    uses: ./.github/workflows/deploy-ansible.yml
    with:
      environment: production
      version: ${{ github.ref_name }}
    secrets: inherit
```

Add Ansible checks to `ci.yml` | `ci.yml`-এ Ansible চেক যোগ করুন:
```yaml
  ansible-lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ansible/ansible-lint@v25
        with:
          working_directory: infra
```

> 💡 `ansible.cfg` sets `private_key_file = ~/.ssh/ansible_lab` and `vault_password_file = ~/.vault_pass`, which is why CI writes the secrets to exactly those paths. Remember to set `host_key_checking = True` for production (the env var above overrides the lab setting).
> CI ঠিক ওই পাথেই সিক্রেট লেখে, কারণ `ansible.cfg` সেগুলো আশা করে।

## 🧪 Test Scenarios | পরীক্ষার পরিস্থিতি

| # | Scenario (EN) | পরিস্থিতি (বাংলা) | Expected |
|---|---------------|-------------------|----------|
| 1 | Destroy a VM, create a new empty one, run `site.yml` | নতুন খালি VM-এ `site.yml` | ✅ Serving notes in < 10 min |
| 2 | Re-run `site.yml` | আবার চালান | ✅ `changed=0` |
| 3 | SSH in, change `/etc/ssh/sshd_config.d/99-hardening.conf` by hand, re-run | ম্যানুয়াল ড্রিফট | ✅ Drift reverted (`changed=1`) |
| 4 | Tag a release | ট্যাগ রিলিজ | ⏸️ Approval → app1 then app2 updated |
| 5 | Tag a broken release | ভাঙা রিলিজ | ❌ app1 rolls back via `deploy.sh`, **app2 untouched** (`serial` + `max_fail_percentage`) |
| 6 | `workflow_dispatch` with an older version | পুরনো ভার্সনে ম্যানুয়াল | ✅ Rollback done |

---

## 📋 Month 3 Self-Assessment | মাস ৩ আত্ম-মূল্যায়ন

| Skill | ✅ I can… (EN) | ✅ আমি পারি… (বাংলা) |
|-------|---------------|---------------------|
| CI/CD concepts | Explain CI vs continuous delivery vs deployment, DORA metrics | পার্থক্য ও DORA মেট্রিক ব্যাখ্যা |
| GitHub Actions | Write workflows with matrix, cache, services, environments, reusable workflows | ওয়ার্কফ্লো লিখতে |
| Supply chain | Use OIDC, pin actions, least-privilege tokens, Dependabot, Trivy | সাপ্লাই চেইন সুরক্ষা |
| Jenkins | Run Jenkins with JCasC, write declarative pipelines & shared libraries | Jenkins পাইপলাইন |
| GitLab CI | Write `.gitlab-ci.yml` with rules, needs, DinD, manual prod | GitLab CI |
| Quality | Enforce SonarQube quality gates, pre-commit | কোয়ালিটি গেট |
| Artifacts | Run Nexus, publish/consume packages, promote images | আর্টিফ্যাক্ট ম্যানেজমেন্ট |
| Releases | Blue-green, canary, feature flags, release-please, rollback | রিলিজ কৌশল |
| CD | Deploy over SSH with auto-rollback, build once & promote | CD ও অটো-রোলব্যাক |
| Ansible | Inventory, playbooks, templates, handlers, roles, Vault, lint | Ansible |

**🎯 Goal | লক্ষ্য:** 8/10 or more confident before Month 4. | মাস ৪-এর আগে কমপক্ষে ৮/১০।

## 🎤 Mock Interview | মক ইন্টারভিউ

Answer out loud in under 2 minutes each | প্রতিটি ২ মিনিটে মুখে উত্তর দিন:

1. "Walk me through your CI/CD pipeline from commit to production." | কমিট থেকে প্রোডাকশন পর্যন্ত পাইপলাইন ব্যাখ্যা করুন।
2. "A deploy broke production. What happens automatically, and what do you do?" | প্রোডাকশন ভেঙেছে — স্বয়ংক্রিয়ভাবে কী হয়, আপনি কী করবেন?
3. "How do you keep secrets out of Git and logs in your pipeline?" | সিক্রেট কীভাবে Git ও লগের বাইরে রাখেন?
4. "Why Ansible? Why not just Bash? Why not Puppet?" | কেন Ansible?
5. "GitHub Actions vs Jenkins vs GitLab CI: which would you choose for a new startup, and why?" | নতুন স্টার্টআপে কোনটি?
6. "How do you guarantee the image in production is the one you tested?" | প্রোডাকশনের ইমেজ পরীক্ষিত কিনা কীভাবে নিশ্চিত?

## 🔭 Month 4 Preview | মাস ৪-এর ঝলক

**English:** So far your servers came from "somewhere" (Multipass or a manually created cloud VM). In **Month 4: AWS Cloud & Terraform** you'll learn:
- AWS fundamentals (IAM, VPC, EC2, S3, RDS, ELB, Route 53)
- How to create **all** of it as code with **Terraform** (state, modules, workspaces, remote backends)
- How to plug Terraform → Ansible → CI/CD into one fully automated platform

**বাংলা:** এতদিন সার্ভার এসেছে "কোথাও থেকে" (Multipass বা হাতে তৈরি VM)। **মাস ৪: AWS ক্লাউড ও Terraform**-এ শিখবেন:
- AWS-এর মৌলিক বিষয় (IAM, VPC, EC2, S3, RDS, ELB, Route 53)
- **Terraform** দিয়ে সবকিছু কোড হিসেবে তৈরি (state, module, workspace, remote backend)
- Terraform → Ansible → CI/CD মিলিয়ে সম্পূর্ণ স্বয়ংক্রিয় প্ল্যাটফর্ম

```mermaid
flowchart LR
    M3["✅ Month 3<br/>CI/CD + Ansible<br/>(configure & deliver)"] --> M4["🔜 Month 4<br/>AWS + Terraform<br/>(provision)"] --> M5["Month 5<br/>Kubernetes"] --> M6["Month 6<br/>Observability & SRE"]
```

> 🎉 **Congratulations | অভিনন্দন!** You've finished half of the course. Your `notes-stack` repo now shows a complete, automated software delivery system, which makes it a strong portfolio piece. Pin it on your GitHub profile!
> আপনি কোর্সের অর্ধেক শেষ করেছেন! `notes-stack` এখন একটি সম্পূর্ণ স্বয়ংক্রিয় ডেলিভারি সিস্টেম — GitHub প্রোফাইলে পিন করুন!

---

[⬅️ Day 059](day-059-ansible-roles-vault.md) | [🏠 Home](../README.md) | [Month 4: Day 061 ➡️](../month-04-cloud-terraform/day-061-cloud-computing-concepts.md)
