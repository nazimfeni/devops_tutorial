# Day 112: Incident Management & Postmortems | দিন ১১২: ইনসিডেন্ট ম্যানেজমেন্ট ও পোস্টমর্টেম

> 🔴 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 111](day-111-sre-slo-error-budgets.md) | [🏠 Home](../README.md) | [Day 113 ➡️](day-113-chaos-engineering.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Run an incident: severity, roles, communication, timeline | ইনসিডেন্ট পরিচালনা
- **Mitigate first**, investigate second | আগে প্রশমন, পরে তদন্ত
- Set up healthy on-call practices | সুস্থ অন-কল অনুশীলন
- Write a **blameless postmortem** with actionable follow-ups | **দোষারোপহীন পোস্টমর্টেম**
- Practice with a realistic game day on notes-prod | notes-prod-এ গেম ডে

---

## 🚨 1. The Incident Lifecycle | ইনসিডেন্টের জীবনচক্র

```mermaid
flowchart LR
    D["🔔 Detect<br/>alert / user report"] --> T["🩺 Triage<br/>severity? declare?"]
    T --> M["🩹 Mitigate<br/>stop the bleeding:<br/>rollback, failover, scale"]
    M --> R["✅ Resolve<br/>root cause fixed /<br/>stable"]
    R --> P["📝 Postmortem<br/>blameless, actions"]
    P --> F["🔧 Follow-ups<br/>tracked to done"]
    F -. "fewer, shorter incidents" .-> D
```

| Metric | Meaning (EN) | অর্থ (বাংলা) |
|--------|--------------|--------------|
| **MTTD** | Mean time to **detect** | শনাক্ত করতে গড় সময় |
| **MTTA** | Mean time to **acknowledge** (someone owns it) | স্বীকার করতে গড় সময় |
| **MTTR** | Mean time to **restore** service (the one users feel) | পুনরুদ্ধারে গড় সময় |

> 🩹 **Mitigate before you understand.** If a deploy happened 10 minutes before the errors started, **roll back first** and debug afterwards. Users don't care about root causes during an outage. In GitOps that's `git revert` + sync.
> কারণ বোঝার আগেই প্রশমন — ডিপ্লয়ের পরে সমস্যা হলে আগে রোলব্যাক।

### Severity levels | গুরুত্বের স্তর

| Sev | Definition (example) | Response |
|-----|----------------------|----------|
| **SEV1** | Full outage or data loss/security breach; all users affected | Page immediately, IC + comms, status page, exec update |
| **SEV2** | Major feature broken or heavy degradation; many users | Page, IC, status page |
| **SEV3** | Minor/partial impact; workaround exists | Business hours, ticket |
| **SEV4** | No user impact (internal tooling, near miss) | Ticket |

### Roles | ভূমিকা

| Role | Does (EN) | কাজ (বাংলা) |
|------|-----------|-------------|
| **Incident Commander (IC)** | Coordinates, decides, delegates. **Does not debug.** | সমন্বয় ও সিদ্ধান্ত, নিজে ডিবাগ নয় |
| **Ops / Subject-matter lead** | Investigates and applies fixes | তদন্ত ও সমাধান |
| **Communications lead** | Status page, stakeholder updates on a schedule | যোগাযোগ |
| **Scribe** | Keeps the timeline (timestamps, actions, findings) | টাইমলাইন লেখা |

**English:** In a small team one person may hold several roles, but **name them explicitly**. The most common incident failure is five engineers debugging in parallel with nobody deciding.
**বাংলা:** ছোট টিমে একজন একাধিক ভূমিকা নিতে পারে, কিন্তু **স্পষ্টভাবে নাম দিন** — সবাই ডিবাগ করছে কিন্তু কেউ সিদ্ধান্ত নিচ্ছে না, এটাই সবচেয়ে সাধারণ ব্যর্থতা।

## 📟 2. Healthy On-Call | সুস্থ অন-কল

| Practice (EN) | অনুশীলন (বাংলা) |
|---------------|-----------------|
| Rotation of ≥ 5-8 people per schedule; primary + secondary | যথেষ্ট মানুষ নিয়ে রোটেশন |
| Every page has a **runbook**; every page is actionable (Day 103) | প্রতি পেজে রানবুক |
| Track pages per shift; > 2 per night is a reliability bug | পেজের সংখ্যা ট্র্যাক করুন |
| Handoff notes at shift change | শিফট হস্তান্তর নোট |
| Compensation/time off after heavy shifts | ভারী শিফটের পরে বিশ্রাম |
| Tools: PagerDuty, incident.io, Rootly, Grafana IRM, Jira Service Management, FireHydrant | টুল |

## 📝 3. Blameless Postmortems | দোষারোপহীন পোস্টমর্টেম

**English:** People don't cause incidents; **systems allow them**. If one engineer's command took down prod, the questions are *"why was that command possible? why wasn't it caught? why did it take 40 minutes to notice?"*. Blame makes people hide information, and that makes the next incident worse.
**বাংলা:** মানুষ ঘটনা ঘটায় না; **সিস্টেম সুযোগ দেয়**। প্রশ্ন হলো — কমান্ডটি সম্ভব হলো কেন? ধরা পড়ল না কেন? দোষারোপ তথ্য লুকাতে শেখায়।

| Technique | Use |
|-----------|-----|
| **Timeline** | Facts with timestamps: alerts, actions, decisions |
| **5 Whys** | Dig past the trigger to systemic causes (there's usually more than one!) |
| **Contributing factors** | Technical, process, and organizational |
| **What went well** | Keep doing it |
| **Action items** | Owner + due date + ticket; prioritize prevention **and** detection |

---

## 🛠️ Hands-on Lab: Game Day | হাতে-কলমে: গেম ডে

> 🎭 Ideally with a partner: one person breaks things secretly (the "game master"), the other responds. Solo? Do the break, wait 10 minutes, then respond using **only** alerts and dashboards.
> সঙ্গী থাকলে একজন ভাঙবে, অন্যজন সাড়া দেবে। একা হলে ভেঙে ১০ মিনিট অপেক্ষা করুন।

### Step 1: Prepare | ধাপ ১: প্রস্তুতি

```bash
mkdir -p ~/notes-gitops/docs/incidents ~/notes-gitops/docs/postmortems
kubectl -n monitoring logs deploy/alert-sink -f &          # your "pager" | আপনার পেজার
```
Open the **Notes API** / SLO dashboards (`$namespace = notes-prod`) and Alertmanager. | ড্যাশবোর্ড খুলুন।

### Step 2: The game master breaks prod (via a "harmless" PR) | ধাপ ২: prod ভাঙা

**English:** A realistic trigger: someone "tidies up" network policies for prod and removes the api's egress to the database. It passes review because the diff looks small.
**বাংলা:** বাস্তবসম্মত কারণ: কেউ prod-এর NetworkPolicy "পরিষ্কার" করতে গিয়ে api → db egress মুছে ফেলল।

`apps/notes/overlays/prod/kustomization.yaml`: add under `patches:` | `patches:`-এর নিচে:
```yaml
  - target: { kind: NetworkPolicy, name: api }
    patch: |-
      - op: remove
        path: /spec/egress/0          # "unused rule" (it was api → db) 💥
```
```bash
cd ~/notes-gitops && git commit -am "chore(prod): tidy network policies" && git push && argocd app sync notes-prod
date -u +"%H:%M:%SZ  change merged"      # the game master notes the time privately | গোপনে সময় লিখে রাখুন
```

### Step 3: Respond | ধাপ ৩: সাড়া দিন

**Expected signals | প্রত্যাশিত সংকেত:** api `/health` → 503 (DB unreachable) → readiness fails → no ready pods → Traefik/nginx 502/503 → `NotesApiNoReadyPods` (critical), then `NotesProdErrorBudgetBurnFast`.

Open `docs/incidents/2026-12-xx-notes-prod-outage.md` and keep the timeline **live** | লাইভ টাইমলাইন রাখুন:
```markdown
# INC: notes-prod returning 5xx (SEV1)
IC: you · Ops: you · Comms: you · Scribe: you
Status: 🔴 investigating

| Time (UTC) | Event |
|------------|-------|
| 10:02 | 🔔 NotesApiNoReadyPods fired (critical) for notes-prod |
| 10:03 | Declared SEV1. Dashboard: 100% 5xx at edge since ~10:00 |
| 10:05 | api logs (Loki): "connection timeout" to db; db-0 Running & Ready |
| 10:06 | Argo CD history: commit "tidy network policies" synced at 09:59 → suspect |
| 10:07 | MITIGATION: git revert + sync |
| 10:09 | api pods Ready, 5xx → 0%. Monitoring |
| 10:20 | Resolved. Alerts resolved. Status: 🟢 |
```

Useful commands during triage | ট্রায়াজে কাজের কমান্ড:
```bash
kubectl -n notes-prod get pods                                       # api 0/1 Ready, db fine
kubectl -n notes-prod logs deploy/api --tail=20 | grep -i -E "error|timeout"
argocd app history notes-prod | tail -3                              # what changed recently? | সম্প্রতি কী বদলেছে?
kubectl -n notes-prod get networkpolicy api -o yaml | grep -A8 egress
```

Mitigate | প্রশমন:
```bash
git revert --no-edit HEAD && git push && argocd app sync notes-prod
kubectl -n notes-prod rollout status deploy/api
```

Status-page style update (comms) | স্ট্যাটাস আপডেট:
```text
[10:04] Investigating: Notes is currently unavailable for all users. We're investigating and will update within 15 minutes.
[10:10] Monitoring: A configuration change was rolled back and Notes is working again. We're monitoring.
[10:20] Resolved: Notes was unavailable from 10:00 to 10:09 UTC due to a network configuration change. We're sorry. A full review will follow.
```

### Step 4: Write the postmortem | ধাপ ৪: পোস্টমর্টেম লিখুন

`docs/postmortems/2026-12-xx-netpol-outage.md`
```markdown
# Postmortem: notes-prod outage after network policy change
**Date:** 2026-12-xx · **Severity:** SEV1 · **Duration:** 9 min (10:00–10:09 UTC) · **Status:** actions in progress
**Authors:** … · **Blameless:** yes

## Summary
A pull request removed the NetworkPolicy rule allowing api → db egress in prod. All api pods failed
readiness, and users received 502/503 for 9 minutes. Rolled back via git revert.

## Impact
- ~100% of requests failed for 9 min (≈ N requests, from the edge metrics); error budget consumed = N ÷ (0.001 × monthly requests) → fill in yours.
- No data loss.

## Timeline
(copy from the incident doc)

## Root cause & contributing factors (5 whys)
1. Why did requests fail? No api pods were ready.
2. Why? /health failed: the DB was unreachable.
3. Why? The egress rule api → db was removed.
4. Why was it removed? It was believed unused; nothing documented its purpose.
5. Why wasn't it caught before prod? No automated connectivity test runs after sync; dev was
   unaffected (the patch was prod-only), and the reviewer saw a "-5 line" YAML diff.

## What went well
- Alert fired within 2 min; burn-rate alert followed. GitOps history made the trigger obvious; revert took 2 min.

## What went poorly
- Prod-only patches bypass dev testing. No smoke test after Argo CD sync.

## Action items
| # | Action | Type | Owner | Due |
|---|--------|------|-------|-----|
| 1 | Post-sync smoke test (Argo CD PostSync hook: curl /health via Traefik) | detect | … | … |
| 2 | Comment every NetworkPolicy rule with its purpose | prevent | … | … |
| 3 | CI check: render prod overlay and run the Day 094 connectivity matrix in a kind cluster | prevent | … | … |
| 4 | CODEOWNERS on overlays/prod requiring 2 reviewers | process | … | … |
```

```bash
cd ~/notes-gitops && git add docs && git commit -m "docs: incident + postmortem for netpol outage" && git push
```

---

## ✅ Exercises | অনুশীলন

1. Implement action item 1: an Argo CD **PostSync** hook Job that fails the sync if `/health` isn't 200. | PostSync স্মোক টেস্ট।
2. Run a second game day where the game master breaks something you haven't seen (ideas: wrong `REDIS_URL`, CPU limit `10m` on api, a bad image tag). Measure MTTD and MTTR. | দ্বিতীয় গেম ডে।
3. Write a one-page **on-call policy** for a 4-person team: rotation, escalation, handoffs, compensation. | অন-কল নীতি।
4. Read two public postmortems (e.g. from the "Postmortem Index" or a cloud provider's status history) and list their action-item categories. | পাবলিক পোস্টমর্টেম পড়ুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Walk me through how you handle a production incident. | প্রোডাকশন ইনসিডেন্ট কীভাবে সামলান?
2. What does the incident commander do? | IC কী করে?
3. Why mitigate before finding the root cause? | কেন আগে প্রশমন?
4. What makes a postmortem blameless? Why does it matter? | দোষারোপহীন কেন?
5. Tell me about an outage you caused or handled and what changed afterwards. | একটি আউটেজের গল্প বলুন।

## 📚 Resources | রিসোর্স

- [Google SRE book: Managing Incidents](https://sre.google/sre-book/managing-incidents/) · [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/)
- [PagerDuty Incident Response docs](https://response.pagerduty.com/)
- [Atlassian incident handbook](https://www.atlassian.com/incident-management/handbook)
- [Postmortem Index](https://postmortems.app/)

---

[⬅️ Day 111](day-111-sre-slo-error-budgets.md) | [🏠 Home](../README.md) | [Day 113 ➡️](day-113-chaos-engineering.md)
