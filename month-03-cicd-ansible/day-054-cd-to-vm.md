# Day 054: Continuous Deployment to a VM | দিন ৫৪: VM-এ কন্টিনিউয়াস ডিপ্লয়মেন্ট

> 🟠 **Level:** Advanced | **Time:** ~3-4 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩-৪ ঘণ্টা

[⬅️ Day 053](day-053-feature-flags-release-management.md) | [🏠 Home](../README.md) | [Day 055 ➡️](day-055-project-cicd-pipeline.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Deploy from CI to a server over SSH securely | CI থেকে SSH দিয়ে নিরাপদে সার্ভারে ডিপ্লয়
- Write a deploy script with health checks and automatic rollback | হেলথ চেক ও অটো-রোলব্যাকসহ ডিপ্লয় স্ক্রিপ্ট
- Use GitHub Environments for staging and production servers | স্টেজিং ও প্রোডাকশনের জন্য Environments
- Understand push vs pull deployment models | পুশ বনাম পুল ডিপ্লয়মেন্ট মডেল

---

## 🏗️ 1. Architecture | আর্কিটেকচার

```mermaid
flowchart LR
    subgraph GH["🐙 GitHub Actions"]
        B["build & push image<br/>sha-abc1234"] --> D["deploy job<br/>environment: staging"]
    end
    D -- "SSH (deploy key, pinned host key)" --> S
    subgraph S["🖥️ Staging VM"]
        DS["~/notes/deploy.sh sha-abc1234"] --> P["docker compose pull"] --> U["up -d"] --> H{"smoke test OK?"}
        H -- "✅" --> OK["record .current_version"]
        H -- "❌" --> RB["⏪ redeploy previous version<br/>exit 1 → CI red"]
    end
    REG["☁️ GHCR"] -- "pull" --> P
```

**English:** CI only runs **one command** on the server. All the deploy logic lives in a versioned `deploy.sh` that you can also run by hand in an emergency.
**বাংলা:** CI সার্ভারে শুধু **একটি কমান্ড** চালায় — ডিপ্লয়ের পুরো লজিক ভার্সনযুক্ত `deploy.sh`-এ থাকে, যা জরুরি অবস্থায় হাতেও চালানো যায়।

## 🔐 2. Secure SSH from CI | CI থেকে নিরাপদ SSH

| Practice (EN) | অনুশীলন (বাংলা) |
|---------------|-----------------|
| Dedicated **deploy user** (`deploy`), not root, member of `docker` | আলাদা deploy ইউজার, root নয় |
| A **new SSH key just for CI**, one per environment | শুধু CI-এর জন্য নতুন SSH কী |
| Restrict the key in `authorized_keys` (`from=`, `command=`, `restrict`) | কী-এর ক্ষমতা সীমিত করুন |
| **Pin the host key** (`known_hosts` secret). Never `StrictHostKeyChecking=no` | হোস্ট কী পিন করুন |
| Store the key as an **environment secret** (staging/production separately) | Environment সিক্রেটে রাখুন |
| Firewall: allow SSH only from where needed, or use a bastion/VPN/SSM | ফায়ারওয়ালে SSH সীমিত |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

> **Prerequisite | পূর্বশর্ত:** a Linux VM reachable from the internet via SSH (cloud free tier), hardened with your Day 020 `bootstrap.sh`, with Docker installed and `~/notes` set up as in Day 040. A local Multipass VM can't be reached from GitHub-hosted runners. Use a cloud VM or a **self-hosted runner** (Section 4).
> ইন্টারনেট থেকে SSH করা যায় এমন একটি VM দরকার (ক্লাউড ফ্রি টিয়ার)।

### Step 1: Deploy key | ধাপ ১: ডিপ্লয় কী

```bash
# On your laptop | ল্যাপটপে
ssh-keygen -t ed25519 -f ~/.ssh/notes_staging_deploy -N "" -C "gha-staging-deploy"

# Install it on the server with restrictions | সীমাবদ্ধতাসহ সার্ভারে বসান
PUB=$(cat ~/.ssh/notes_staging_deploy.pub)
ssh deploy@STAGING_IP "echo 'restrict,command=\"/home/deploy/notes/deploy.sh \$SSH_ORIGINAL_COMMAND\" $PUB' >> ~/.ssh/authorized_keys"
```

**English:** `command="…"` means this key can **only** run `deploy.sh`. Even if the key leaks, the attacker can't get a shell. `restrict` also disables port forwarding, agent forwarding and PTY.
**বাংলা:** `command="…"` মানে এই কী দিয়ে **শুধু** `deploy.sh` চালানো যাবে — কী ফাঁস হলেও শেল পাবে না। `restrict` পোর্ট ফরওয়ার্ডিং ইত্যাদি বন্ধ করে।

### Step 2: The deploy script (on the server) | ধাপ ২: ডিপ্লয় স্ক্রিপ্ট (সার্ভারে)

`~/notes/deploy.sh`
```bash
#!/bin/bash
# Usage (via SSH forced command): deploy.sh <version>   e.g. sha-abc1234 or v1.3.0
set -euo pipefail
cd "$(dirname "$0")"

NEW="${1:-}"
[[ "$NEW" =~ ^(v[0-9]+\.[0-9]+\.[0-9]+|sha-[0-9a-f]{7})$ ]] || { echo "❌ invalid version '$NEW'"; exit 2; }

exec 9>/tmp/notes-deploy.lock
flock -n 9 || { echo "❌ another deploy is running"; exit 3; }   # one deploy at a time | একবারে একটি

COMPOSE="docker compose -f compose.yaml -f compose.prod.yaml"
PREV="$(cat .current_version 2>/dev/null || true)"
log() { echo "[$(date '+%F %T')] $*" | tee -a deploy.log; }

smoke() {
  for i in $(seq 1 20); do
    if curl -fsS -m 3 http://localhost/health >/dev/null && curl -fsS -m 3 http://localhost/api/notes >/dev/null; then
      return 0
    fi
    sleep 3
  done
  return 1
}

log "🚀 Deploying $NEW (previous: ${PREV:-none})"
export VERSION="$NEW"
$COMPOSE pull --quiet
$COMPOSE up -d --remove-orphans

if smoke; then
  echo "$NEW" > .current_version
  log "✅ $NEW is healthy"
  docker image prune -f --filter "until=168h" >/dev/null   # clean images older than 7 days
  exit 0
fi

log "❌ Smoke test failed for $NEW"
if [ -n "$PREV" ]; then
  log "⏪ Rolling back to $PREV"
  export VERSION="$PREV"
  $COMPOSE up -d --remove-orphans
  smoke && log "✅ Rollback to $PREV healthy" || log "🔥 Rollback ALSO unhealthy: page a human!"
fi
exit 1
```

```bash
chmod +x ~/notes/deploy.sh
~/notes/deploy.sh v1.1.0        # test by hand first | আগে হাতে পরীক্ষা
cat ~/notes/.current_version
```

> The version regex is a **security control**: the forced command receives attacker-controllable input, so we accept only well-formed versions. | ভার্সন regex একটি নিরাপত্তা ব্যবস্থা।

### Step 3: GitHub Environment secrets | ধাপ ৩: Environment সিক্রেট

```bash
cd ~/notes-stack
gh secret set SSH_PRIVATE_KEY --env staging < ~/.ssh/notes_staging_deploy
ssh-keyscan -t ed25519 STAGING_IP > /tmp/kh && gh secret set SSH_KNOWN_HOSTS --env staging < /tmp/kh
gh variable set SSH_HOST --env staging --body "STAGING_IP"
gh variable set APP_URL  --env staging --body "http://STAGING_IP"
```

> ✅ Verify the `ssh-keyscan` fingerprint against the server's real key (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the server). Otherwise you might pin an attacker's key.
> `ssh-keyscan`-এর ফিঙ্গারপ্রিন্ট সার্ভারের আসল কী-এর সাথে মিলিয়ে নিন।

### Step 4: Reusable deploy workflow | ধাপ ৪: রিইউজেবল ডিপ্লয় ওয়ার্কফ্লো

`.github/workflows/_deploy.yml`
```yaml
name: Reusable deploy
on:
  workflow_call:
    inputs:
      environment: { type: string, required: true }
      version:     { type: string, required: true }

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: ${{ inputs.environment }}
      url: ${{ vars.APP_URL }}
    concurrency:
      group: deploy-${{ inputs.environment }}     # never two deploys to one env | একসাথে দুটি নয়
      cancel-in-progress: false
    timeout-minutes: 15
    steps:
      - name: Configure SSH | SSH কনফিগার
        run: |
          install -m 700 -d ~/.ssh
          echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_ed25519 && chmod 600 ~/.ssh/id_ed25519
          echo "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          SSH_KNOWN_HOSTS: ${{ secrets.SSH_KNOWN_HOSTS }}

      - name: Deploy ${{ inputs.version }}
        run: ssh deploy@${{ vars.SSH_HOST }} "${{ inputs.version }}"   # forced command → deploy.sh

      - name: External smoke test | বাইরে থেকে স্মোক টেস্ট
        run: |
          curl -fsS --retry 5 --retry-delay 3 "${{ vars.APP_URL }}/health"
          curl -fsS "${{ vars.APP_URL }}/version"

      - name: Summary
        if: always()
        run: echo "### ${{ job.status == 'success' && '✅' || '❌' }} ${{ inputs.environment }} → ${{ inputs.version }}" >> "$GITHUB_STEP_SUMMARY"
```

Call it from `release.yml` (replace the placeholder deploy jobs from Day 044) | `release.yml` থেকে কল করুন:
```yaml
  deploy-staging:
    needs: image
    if: github.ref == 'refs/heads/main'
    uses: ./.github/workflows/_deploy.yml
    with:
      environment: staging
      version: sha-${{ github.sha }}          # ⚠️ see note | নোট দেখুন
    secrets: inherit
```

> ⚠️ `docker/metadata-action` `type=sha` produces a **7-character** SHA tag. Compute it in a small job output (`echo "short=${GITHUB_SHA::7}" >> $GITHUB_OUTPUT`) and pass `sha-${{ needs.vars.outputs.short }}`. You'll wire this fully on Day 055.
> metadata-action ৭ অক্ষরের SHA দেয় — Day 055-এ পুরোপুরি সংযুক্ত করবেন।

### Step 5: Prove automatic rollback | ধাপ ৫: অটো-রোলব্যাক প্রমাণ

```bash
# Ship a deliberately broken API (e.g. /health returns 500), merge to main | ইচ্ছাকৃত ভাঙা রিলিজ
# → deploy job ❌, server log shows "⏪ Rolling back", site keeps working ✅
ssh deploy@STAGING_IP 'tail -5 ~/notes/deploy.log'   # (needs a normal admin key, not the forced one)
```

## 🔁 3. Push vs Pull Deployments | পুশ বনাম পুল

| | **Push** (today) | **Pull** (GitOps, Month 5) |
|--|------------------|---------------------------|
| How | CI connects to servers and deploys | An agent on the target watches Git/registry and updates itself |
| Credentials | CI holds server access | Targets hold read-only access; CI never touches prod |
| Examples | SSH scripts, Ansible from CI | Argo CD, Flux, Watchtower |
| বাংলা | CI সার্ভারে ঢুকে ডিপ্লয় করে | টার্গেট নিজেই Git দেখে আপডেট হয় |

## 🖥️ 4. Alternative: Self-hosted Runner on the Target | বিকল্প: টার্গেটে সেলফ-হোস্টেড রানার

**English:** If the server isn't reachable from the internet (private network, on-prem), install a GitHub **self-hosted runner** inside that network (Settings → Actions → Runners). The runner makes **outbound** connections to GitHub, so no inbound SSH is needed. Use it **only for private repos**, and give it a label like `staging-deployer`.
**বাংলা:** সার্ভার ইন্টারনেট থেকে পৌঁছানো না গেলে সেই নেটওয়ার্কে **সেলফ-হোস্টেড রানার** বসান — রানার নিজেই GitHub-এ **আউটবাউন্ড** সংযোগ করে, ইনবাউন্ড SSH লাগে না। **শুধু প্রাইভেট রিপোতে** ব্যবহার করুন।

---

## ✅ Exercises | অনুশীলন

1. Create a `production` environment with its own VM, key and **required reviewer**, and deploy a `v*` tag to it. | প্রোডাকশন এনভায়রনমেন্ট তৈরি করে ডিপ্লয় করুন।
2. Add a Slack/webhook notification with the deployed version and the person who approved it. | নোটিফিকেশন যোগ করুন।
3. Add a manual `workflow_dispatch` "rollback" workflow that takes an environment and a version. | ম্যানুয়াল রোলব্যাক ওয়ার্কফ্লো তৈরি করুন।
4. Write the Jenkins equivalent using the `sshagent` step. | Jenkins-এ সমতুল্য লিখুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. How do you deploy securely from CI to a server over SSH? | CI থেকে নিরাপদে SSH ডিপ্লয় কীভাবে?
2. How does your pipeline roll back automatically? | পাইপলাইন কীভাবে স্বয়ংক্রিয়ভাবে রোলব্যাক করে?
3. Why use `concurrency` on deploy jobs? | ডিপ্লয় জবে কেন `concurrency`?
4. What does an SSH forced command do? | SSH forced command কী করে?
5. Push-based vs pull-based deployment? | পুশ বনাম পুল?

## 📚 Resources | রিসোর্স

- [sshd authorized_keys options](https://man.openbsd.org/sshd#AUTHORIZED_KEYS_FILE_FORMAT)
- [Self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners)
- [Deploying with GitHub Actions](https://docs.github.com/en/actions/use-cases-and-examples/deploying)

---

[⬅️ Day 053](day-053-feature-flags-release-management.md) | [🏠 Home](../README.md) | [Day 055 ➡️](day-055-project-cicd-pipeline.md)
