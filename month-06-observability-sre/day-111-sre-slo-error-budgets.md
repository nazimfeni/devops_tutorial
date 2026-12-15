# Day 111: SRE Principles: SLI, SLO, SLA & Error Budgets | দিন ১১১: SRE নীতিমালা

> 🔴 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 110](day-110-k8s-security-policy.md) | [🏠 Home](../README.md) | [Day 112 ➡️](day-112-incident-management.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Explain what SRE is and how it relates to DevOps | SRE কী ও DevOps-এর সাথে সম্পর্ক
- Define good **SLIs** and **SLOs**; know how they differ from **SLAs** | ভালো SLI ও SLO
- Calculate and spend an **error budget**; write an error budget policy | এরর বাজেট
- Implement SLO recording rules and **multi-window burn-rate alerts** | বার্ন-রেট অ্যালার্ট
- Reduce **toil** | টয়েল কমানো

---

## 🧑‍🚒 1. What is SRE? | SRE কী?

**English:** **Site Reliability Engineering** is *"what happens when you ask a software engineer to design an operations team"* (Google). Reliability is treated as a **feature with a measurable target**. Operations work is automated, and teams make **data-driven trade-offs** between shipping fast and staying stable. DevOps describes a culture and set of practices; SRE is one concrete way to implement them: *"class SRE implements interface DevOps"*.
**বাংলা:** **SRE** = সফটওয়্যার ইঞ্জিনিয়ার দিয়ে অপারেশন টিম ডিজাইন। নির্ভরযোগ্যতা একটি **মাপযোগ্য লক্ষ্যসহ ফিচার**; অপারেশনের কাজ স্বয়ংক্রিয়; দ্রুত রিলিজ বনাম স্থিতিশীলতার মধ্যে **ডেটা-ভিত্তিক** সিদ্ধান্ত। DevOps একটি সংস্কৃতি; SRE তার একটি বাস্তব রূপ।

| Principle (EN) | নীতি (বাংলা) |
|----------------|--------------|
| 100% is the wrong target: users can't tell 99.99% from 100%, but it costs 10× more | ১০০% ভুল লক্ষ্য |
| Measure reliability **from the user's perspective** | ব্যবহারকারীর দৃষ্টিকোণ থেকে মাপুন |
| An **error budget** balances velocity and reliability | এরর বাজেট ভারসাম্য রাখে |
| Cap **toil** (manual, repetitive, automatable work) at ~50% of time | টয়েল সীমিত রাখুন |
| **Blameless** postmortems: fix systems, not people | দোষারোপহীন পোস্টমর্টেম |

## 📏 2. SLI, SLO, SLA | পার্থক্য

| Term | Definition (EN) | সংজ্ঞা (বাংলা) | notes-stack example |
|------|-----------------|-----------------|---------------------|
| **SLI** (indicator) | A measured ratio: **good events / valid events** | মাপা অনুপাত | Non-5xx responses at Traefik ÷ all responses |
| **SLO** (objective) | Target for an SLI over a window | লক্ষ্য | 99.9% of requests succeed, rolling 30 days |
| **SLA** (agreement) | **Contract** with consequences (credits, refunds), usually looser than the SLO | চুক্তি (জরিমানাসহ) | 99.5% monthly or 10% credit |
| **Error budget** | `1 − SLO`: how much unreliability you may "spend" | ব্যয়যোগ্য অনির্ভরযোগ্যতা | 0.1% of requests ≈ **43 min** of full outage / 30 d |

```text
SLO 99%     → budget 1%     → 7 h 12 m / 30 days
SLO 99.9%   → budget 0.1%   →    43 m / 30 days
SLO 99.95%  → budget 0.05%  →    22 m / 30 days
SLO 99.99%  → budget 0.01%  →   4.3 m / 30 days   (no human can respond that fast → full automation)
```

**Good SLIs | ভালো SLI:**

| Type | SLI | Measured where |
|------|-----|----------------|
| Availability | Share of requests not returning 5xx (or timeouts) | **Edge** (load balancer/ingress), closest to the user |
| Latency | Share of requests faster than a threshold (e.g. 300 ms) | Edge |
| Freshness | Share of reads with data < N minutes old | Pipeline output |
| Correctness | Share of jobs producing the right result | Probes, checks |

> 💡 Latency SLIs are ratios too ("99% of requests < 300 ms"), not "p99 < 300 ms". Ratios add up cleanly over time and feed error budgets.
> লেটেন্সি SLI-ও অনুপাত — এরর বাজেটে সহজে যোগ হয়।

## 💰 3. Error Budgets & Burn Rate | এরর বাজেট ও বার্ন রেট

```mermaid
flowchart LR
    B["💰 Error budget<br/>43 min / 30 days"] --> H{"Budget left?"}
    H -- "yes ✅" --> SHIP["🚀 Ship features,<br/>experiment, take risks"]
    H -- "exhausted ❌" --> FREEZE["🧊 Feature freeze:<br/>only reliability work<br/>until budget recovers"]
```

**English:** **Burn rate** = how fast you're consuming budget relative to plan. Burn rate 1 means you'd use exactly 100% of the budget over the 30-day window. Burn rate **14.4** means 2% of the monthly budget gone **in 1 hour**, so page someone now. Alerting on burn rate over **two windows** (a long one for significance, a short one to stop as soon as it's fixed) gives few false alarms and fast detection.
**বাংলা:** **বার্ন রেট** = পরিকল্পনার তুলনায় বাজেট খরচের গতি। ১ = ৩০ দিনে ঠিক ১০০%; **১৪.৪** = এক ঘণ্টায় মাসিক বাজেটের ২% — এখনই পেজ। **দুই উইন্ডো** (লম্বা ও ছোট) ব্যবহার করলে মিথ্যা অ্যালার্ম কম, শনাক্তকরণ দ্রুত।

| Severity | Long window | Short window | Burn rate | Budget used when it fires |
|----------|-------------|--------------|-----------|---------------------------|
| 📟 Page | 1 h | 5 m | 14.4 | 2% |
| 📟 Page | 6 h | 30 m | 6 | 5% |
| 🎫 Ticket | 1 d | 2 h | 3 | 10% |
| 🎫 Ticket | 3 d | 6 h | 1 | 10% |

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### Step 1: Write the SLO document | ধাপ ১: SLO ডকুমেন্ট

`~/notes-gitops/docs/slo.md`
```markdown
# notes-prod SLOs

| SLI | Definition | SLO | Window |
|-----|------------|-----|--------|
| Availability | Traefik responses for prod.notes.localtest.me with code != 5xx ÷ all responses | 99.9% | 30 days rolling |
| Latency | Responses faster than 300 ms ÷ all responses | 99% | 30 days rolling |

Excluded: synthetic load tests tagged `X-Load-Test: true` (future), planned maintenance announced 48 h ahead.
Owner: notes team. Reviewed: quarterly.

## Error budget policy
- Budget > 25% left: normal releases.
- Budget < 25%: releases need a rollback plan; prioritize the top reliability issue.
- Budget exhausted: feature freeze for notes-prod. Only fixes, reliability and security work ship until
  the 30-day SLI is back above the SLO. Exceptions need the engineering manager's approval.
- Any single incident consuming > 20% of the budget gets a postmortem (Day 112).
```

### Step 2: SLI recording rules | ধাপ ২: SLI রেকর্ডিং রুল

**English:** Measure at the **edge** (Traefik, Day 102) so outages where the api never sees the request (no ready pods → 503 from Traefik/nginx) still count.
**বাংলা:** **এজে** মাপুন — api রিকোয়েস্ট না পেলেও (পড প্রস্তুত নেই) আউটেজ গণনা হয়।

`~/notes-gitops/platform/monitoring/notes-slo.yaml`
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: notes-slo
  namespace: monitoring
spec:
  groups:
    - name: notes-slo.sli
      interval: 30s
      rules:
        # error ratio over several windows | বিভিন্ন উইন্ডোতে এরর অনুপাত
        - record: slo:notes_prod_errors:ratio_rate5m
          expr: (sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*",code=~"5.."}[5m])) or vector(0)) / sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*"}[5m]))
        - record: slo:notes_prod_errors:ratio_rate30m
          expr: (sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*",code=~"5.."}[30m])) or vector(0)) / sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*"}[30m]))
        - record: slo:notes_prod_errors:ratio_rate1h
          expr: (sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*",code=~"5.."}[1h])) or vector(0)) / sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*"}[1h]))
        - record: slo:notes_prod_errors:ratio_rate2h
          expr: (sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*",code=~"5.."}[2h])) or vector(0)) / sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*"}[2h]))
        - record: slo:notes_prod_errors:ratio_rate6h
          expr: (sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*",code=~"5.."}[6h])) or vector(0)) / sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*"}[6h]))
        - record: slo:notes_prod_errors:ratio_rate1d
          expr: (sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*",code=~"5.."}[1d])) or vector(0)) / sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*"}[1d]))
        - record: slo:notes_prod_errors:ratio_rate3d
          expr: (sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*",code=~"5.."}[3d])) or vector(0)) / sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*"}[3d]))
        # latency SLI: share of requests SLOWER than 300 ms | ৩০০ ms-এর বেশি সময় নেওয়া অংশ
        - record: slo:notes_prod_slow:ratio_rate1h
          expr: 1 - (sum(rate(traefik_service_request_duration_seconds_bucket{service=~"notes-prod-web-.*",le="0.3"}[1h])) / sum(rate(traefik_service_request_duration_seconds_count{service=~"notes-prod-web-.*"}[1h])))

    - name: notes-slo.alerts
      rules:
        - alert: NotesProdErrorBudgetBurnFast
          expr: |
            (slo:notes_prod_errors:ratio_rate1h > (14.4 * 0.001) and slo:notes_prod_errors:ratio_rate5m > (14.4 * 0.001))
            or
            (slo:notes_prod_errors:ratio_rate6h > (6 * 0.001) and slo:notes_prod_errors:ratio_rate30m > (6 * 0.001))
          for: 2m
          labels: { severity: critical, slo: notes-prod-availability }
          annotations:
            summary: "notes-prod is burning its error budget fast (1h error ratio {{ $value | humanizePercentage }})"
            runbook_url: "https://github.com/your-github-user/notes-gitops/blob/main/docs/runbooks.md#error-budget-burn"
        - alert: NotesProdErrorBudgetBurnSlow
          expr: |
            (slo:notes_prod_errors:ratio_rate1d > (3 * 0.001) and slo:notes_prod_errors:ratio_rate2h > (3 * 0.001))
            or
            (slo:notes_prod_errors:ratio_rate3d > 0.001 and slo:notes_prod_errors:ratio_rate6h > 0.001)
          for: 15m
          labels: { severity: warning, slo: notes-prod-availability }
          annotations:
            summary: "notes-prod error budget is being consumed steadily; open a ticket"
```

```bash
cd ~/notes-gitops && git add docs platform && git commit -m "sre: notes-prod SLOs, burn-rate alerts" && git push
```

> 📝 If no traffic reaches `notes-prod`, the ratios are `NaN` and alerts can't fire. The Day 103 loadgen keeps traffic flowing. Also check your Traefik `service` label value in Prometheus (`traefik_service_requests_total`) and adjust the regex if needed.
> ট্রাফিক না থাকলে অনুপাত NaN — loadgen চালু রাখুন; Traefik-এর `service` লেবেল যাচাই করুন।

### Step 3: Budget panels in Grafana | ধাপ ৩: Grafana-তে বাজেট প্যানেল

Add to the **Notes API** dashboard (or a new **notes-prod SLO** dashboard) | ড্যাশবোর্ডে যোগ করুন:

| Panel | Type | Query |
|-------|------|-------|
| Availability (1 d) | Stat, thresholds 99.9% | `1 - slo:notes_prod_errors:ratio_rate1d` |
| Error budget remaining (1 d window, lab) | Gauge 0–100% | `1 - (slo:notes_prod_errors:ratio_rate1d / 0.001)` |
| Burn rate (1 h) | Time series, threshold line at 14.4 | `slo:notes_prod_errors:ratio_rate1h / 0.001` |
| Requests slower than 300 ms | Time series, threshold 1% | `slo:notes_prod_slow:ratio_rate1h` |

> 🧪 **Lab limitation | ল্যাবের সীমাবদ্ধতা:** our Prometheus keeps only 3 days of data (Day 102). Real SLOs use a **30-day** window, which needs `retention: 35d` and persistent storage (or Mimir/Thanos). The maths is identical.
> ল্যাবে ৩ দিনের ডেটা; বাস্তবে ৩০ দিনের উইন্ডো লাগে।

### Step 4: Generate SLOs instead of hand-writing them | ধাপ ৪: SLO জেনারেট করুন

**English:** Writing these rules by hand is error-prone. Tools like **Sloth** and **Pyrra** generate all recording and alert rules from a short spec (based on the OpenSLO idea):
**বাংলা:** হাতে লেখা ভুলপ্রবণ — **Sloth** বা **Pyrra** ছোট স্পেক থেকে সব রুল তৈরি করে:

```yaml
# sloth spec (concept) | ধারণা
version: prometheus/v1
service: notes-prod
slos:
  - name: availability
    objective: 99.9
    sli:
      events:
        error_query: sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*",code=~"5.."}[{{.window}}]))
        total_query: sum(rate(traefik_service_requests_total{service=~"notes-prod-web-.*"}[{{.window}}]))
    alerting:
      page_alert: { labels: { severity: critical } }
      ticket_alert: { labels: { severity: warning } }
```

### Step 5: Toil audit | ধাপ ৫: টয়েল অডিট

List everything you did by hand in Months 4–6 that you'd hate to do weekly. For each, score *frequency × minutes* and pick the top item to automate. | হাতে করা কাজের তালিকা করে সবচেয়ে বড়টি স্বয়ংক্রিয় করুন।

| Task | Frequency | Minutes | Automate how? |
|------|-----------|---------|---------------|
| Re-seal secrets per environment | monthly | 20 | ESO + Vault/ASM (Day 109) |
| Check backups actually restore | rarely (!) | 30 | Scheduled restore-test Job + alert (Day 115) |
| … | | | |

---

## ✅ Exercises | অনুশীলন

1. Add the **latency** SLO (99% < 300 ms) with its own burn-rate alerts. | লেটেন্সি SLO।
2. Your SLO is 99.9% and you serve 2 million requests a month. How many failed requests can you afford? An incident caused 100% errors for 12 minutes at 50 req/s. What % of the budget did it burn? | হিসাব করুন।
3. Write SLOs for the `db-backup` CronJob (freshness: a successful backup within the last 26 h, 99% of the time). | ব্যাকআপের SLO।
4. Deploy **Pyrra** and point it at the same SLI. Compare its UI with your Grafana panels. | Pyrra।

<details>
<summary>💡 Solution: Exercise 2 | সমাধান</summary>

Budget = 0.1% × 2,000,000 = **2,000** failed requests/month.
Incident = 12 min × 60 s × 50 req/s = **36,000** failed requests → **1,800%** of the monthly budget. The SLO is blown for the month: freeze features, postmortem, fix root cause.
বাজেট ২,০০০; ঘটনায় ৩৬,০০০ ব্যর্থ — মাসিক বাজেটের ১৮ গুণ।
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. SLI vs SLO vs SLA? Give examples. | পার্থক্য?
2. Why not aim for 100% availability? | কেন ১০০% নয়?
3. What is an error budget and what happens when it runs out? | এরর বাজেট কী?
4. Explain multi-window, multi-burn-rate alerting. | বার্ন-রেট অ্যালার্ট ব্যাখ্যা করুন।
5. What is toil? How do you reduce it? | টয়েল কী?
6. SRE vs DevOps vs Platform Engineering? | পার্থক্য?

## 📚 Resources | রিসোর্স

- [Google SRE book](https://sre.google/sre-book/table-of-contents/) · [SRE workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Sloth](https://sloth.dev/) · [Pyrra](https://github.com/pyrra-dev/pyrra) · [OpenSLO](https://openslo.com/)

---

[⬅️ Day 110](day-110-k8s-security-policy.md) | [🏠 Home](../README.md) | [Day 112 ➡️](day-112-incident-management.md)
